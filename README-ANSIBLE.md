# README 1: Enterprise Ansible Code and Architecture

## 1. Purpose and assumptions

This repository is a **reference implementation** for a VMware-based on-premises three-tier application: RHEL 9 web servers (NGINX), Java application servers (systemd), and DBA-managed PostgreSQL. DEV, UAT, and PROD are isolated by inventory and Vault paths. Replace example addresses, service names, package repositories and health endpoints before deployment. Do not interpret this as a certified production-ready stack.

## 2. End-to-end architecture

```text
GitHub Enterprise (playbooks / roles / inventory)
  -> GitHub Actions reusable workflow (approvals and validation)
  -> on-prem self-hosted Linux runner
  -> HashiCorp Vault (GitHub OIDC -> short-lived token -> SSH key / KV v2)
  -> SSH + sudo to selected RHEL VMs
       web (NGINX) -> app (Java) -> db (PostgreSQL)
  -> validation / job logs / incident or change evidence
```

Ansible runs from the runner, not from the managed servers. SSH TCP 22 and controlled sudo access are required. The runner also needs HTTPS connectivity to GitHub, Vault and approved repositories. No Ansible agent is needed on Linux targets.

## 3. Repository layout

```text
enterprise-ansible/
├── .github/workflows/
│   ├── pipeline.yml                # validation and DEV -> UAT -> PROD orchestration
│   └── reusable-deploy.yml         # shared Vault authentication and Ansible execution
├── inventories/
│   ├── dev/{hosts.yml,group_vars/all.yml}
│   ├── uat/{hosts.yml,group_vars/all.yml}
│   └── prod/{hosts.yml,group_vars/all.yml}
├── playbooks/
│   ├── configure-web.yml           # common, hardening, nginx, monitoring roles
│   ├── configure-app.yml           # common, hardening, application, monitoring
│   ├── configure-db.yml            # common, hardening, DB check, monitoring
│   ├── linux-patching.yml          # rolling updates for web and app hosts
│   ├── deploy-application.yml      # checksum-verified application release
│   ├── health-check.yml            # HTTP and DB listener checks
│   └── upgrade-nginx.yml           # proposed addition: rolling NGINX version upgrade
├── roles/
│   ├── common/tasks/main.yml
│   ├── nginx/{tasks,templates,handlers}/
│   ├── application/{tasks,templates,handlers}/
│   ├── database/tasks/main.yml
│   ├── security-hardening/{tasks,handlers}/
│   └── monitoring-agent/tasks/main.yml
├── collections/requirements.yml
├── vault/policies/{dev,uat,prod}.hcl
├── requirements.txt
├── execution-environment.yml
├── ansible.cfg
└── README.md
```

`upgrade-nginx.yml` and targeted-retry workflow inputs were discussed as enhancements after the initial ZIP. Verify they are committed before using the commands below.

## 4. Inventory and variables

`inventories/prod/hosts.yml` declares groups `web`, `app`, `db` with per-host `ansible_host`. Example:

```yaml
all:
  children:
    web:
      hosts:
        prod-web01: {ansible_host: 10.10.41.11}
        prod-web02: {ansible_host: 10.10.41.12}
    app:
      hosts:
        prod-app01: {ansible_host: 10.10.42.11}
    db:
      hosts:
        prod-db01: {ansible_host: 10.10.43.11}
```

`group_vars/all.yml` stores non-secret settings (`ansible_user`, `app_port`, `environment_name`) and Vault lookup expressions. **Never store actual passwords, private keys or Vault tokens in Git.** Use `community.hashi_vault.vault_kv2_get` to read `kv/ansible/<environment>/database`, with `VAULT_ADDR` and short-lived `VAULT_TOKEN` supplied to the runner. Secret variables are resolved only when referenced; use `no_log: true` for tasks consuming them.

## 5. What each role does

| Role | Function | Caution |
|---|---|---|
| `common` | chrony, CA certs, basic tools | use approved internal repositories |
| `nginx` | install package, render NGINX config, enable service | template assumes application upstreams exist |
| `application` | Java runtime, service user, systemd unit | first deploy JAR before starting application |
| `database` | PostgreSQL client and listener verification | does **not** install DB or manage replication |
| `security-hardening` | restrict SSH root login | test access and sudo before rollout |
| `monitoring-agent` | install and enable node_exporter | RPM must exist in approved repository |

## 6. Playbooks and execution

- `configure-web.yml`: apply web tier roles, one host per batch.
- `configure-app.yml`: provision Java runtime and systemd configuration.
- `configure-db.yml`: validate an already managed PostgreSQL service.
- `deploy-application.yml`: fetch artifact by HTTPS and verify SHA-256; restart and check health.
- `linux-patching.yml`: DNF update and conditional reboot for web/app; no database patching.
- `health-check.yml`: validate local HTTP endpoints and database listener.
- `upgrade-nginx.yml`: proposed rolling exact-version RPM upgrade, pre/post checks, configuration backup and service health check. **F5 drain/rejoin must be implemented before production use.**

Local examples (run only from an authorized management host):

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt ansible-lint
ansible-galaxy collection install -r collections/requirements.yml
ansible-inventory -i inventories/dev/hosts.yml --graph
ansible-playbook -i inventories/dev/hosts.yml playbooks/configure-web.yml --syntax-check
ansible-playbook -i inventories/dev/hosts.yml playbooks/health-check.yml --limit web
```

Targeted NGINX retry (only after `upgrade-nginx.yml` is present and change approval is granted):

```bash
ansible-playbook -i inventories/prod/hosts.yml playbooks/upgrade-nginx.yml \
  --limit 'prod-web03,prod-web07' \
  -e 'nginx_target_version=1.26.3-1.el9'
```

The version is illustrative. Verify the full RPM `VERSION-RELEASE` in the approved repository with `dnf list --showduplicates nginx` and `rpm -q nginx`.

## 7. Rolling execution and failure behavior

`serial: 1` processes one VM at a time. Ordinary Ansible failures normally remove that VM from further tasks while allowing other eligible VMs to continue. `any_errors_fatal: true` on the NGINX upgrade is a **fail-fast policy**: stop later batches if a VM fails. Successful earlier VMs are not rolled back automatically. The playbook generally exits nonzero if required hosts fail, making the GitHub job fail.

**Do not equate `failed=0` with patched.** Confirm package version, restart status, and application health. A failure after RPM installation can leave the new package installed but the service unhealthy.

## 8. Per-VM logs and audit

- GitHub Actions: run -> job -> `Run approved playbooks` -> console log and PLAY RECAP.
- Target RHEL VM: `sudo dnf history`, `sudo dnf history info <id>`, `sudo journalctl -u nginx --since '1 hour ago'`, `sudo rpm -q nginx`, `sudo nginx -t`.
- For durable per-host reports, implement an Ansible callback or result-collection tasks to write JSON/CSV and upload via `actions/upload-artifact` with `if: always()`. The baseline project does **not** yet implement a full per-host report.
- Do not include credentials or unredacted secrets in logs. Protect artifact retention and access.

## 9. Production readiness checklist

- [ ] Verified target inventory and SSH host keys
- [ ] Approved RPM versions, pinned dependencies and repositories
- [ ] GitHub OIDC bound to repo **and** environment; least-privilege Vault policies
- [ ] DEV/UAT tested before PROD
- [ ] F5 drain, connection quiescence, rejoin, health check, rollback
- [ ] Database maintenance handled by DBA-approved HA procedures
- [ ] Backup/restore verified and monitoring alerts checked
- [ ] Change ticket, maintenance window, approvals and audit retention
- [ ] No hardcoded secrets, protected runner, restricted sudo

## 10. Troubleshooting

| Symptom | Check |
|---|---|
| SSH unreachable | VM powered on, route/firewall, DNS, known_hosts, key permissions |
| Vault permission denied | GitHub OIDC `sub`, Vault JWT role, policy and KV v2 path |
| DNF package unavailable | enabled repos, RPM version-release, module streams, proxy |
| NGINX config test fails | `/etc/nginx/nginx.conf`, includes, `nginx -t` |
| Health check fails | `systemctl status nginx`, `journalctl -u nginx`, backend health |
| Only some hosts updated | Ansible recap, `serial`, fail-fast policy, explicit `--limit` |

## Official references

- https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_strategies.html
- https://docs.ansible.com/projects/ansible/latest/collections/community/hashi_vault/vault_kv2_get_lookup.html
- https://docs.github.com/actions/using-workflows/reusing-workflows
