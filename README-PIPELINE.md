# README 2: GitHub Actions Pipeline, Approvals and Execution

## 1. Purpose

This document describes the enterprise Ansible pipeline for VMware on-premises DEV, UAT and PROD. It uses **one orchestration workflow**, **one reusable execution workflow**, and **one playbook per operation**. Do not create separate NGINX pipelines for each environment.

## 2. Pipeline files

| File | Responsibility |
|---|---|
| `.github/workflows/pipeline.yml` | PR validation, sequential DEV -> UAT -> PROD promotion, manual dispatch |
| `.github/workflows/reusable-deploy.yml` | environment gate, self-hosted runner, Vault OIDC, Ansible execution |
| `playbooks/*.yml` | configuration, patching, app deployment, health checks, NGINX upgrade |
| `inventories/<env>/` | target hosts and environment variables |
| `vault/policies/<env>.hcl` | per-environment read permissions |

## 3. Execution flow

```text
Pull request -> lint + syntax checks (no production secrets)
Merge to protected main -> DEV execution
  -> DEV success -> UAT required reviewer approval -> UAT execution
  -> UAT success -> PROD required reviewer approval -> PROD execution
  -> job logs, recap and optional report artifact
```

The original workflow promotes DEV/UAT/PROD on merges and manual dispatches. A **PROD-only targeted retry** needs an additional environment-selection enhancement; do not assume it exists in the initial ZIP.

## 4. How approval gates are configured

The reusable workflow uses:

```yaml
jobs:
  run:
    environment: ${{ inputs.target_env }}
    runs-on: [self-hosted, linux, ansible]
```

This references the GitHub Environment; it **does not declare reviewer identities**. Configure them in the repository UI:

1. Repository **Settings -> Environments**.
2. Create `dev`, `uat`, `prod` (names must match YAML).
3. `dev`: usually no manual reviewers.
4. `uat`: enable **Required reviewers**, choose approved QA/application GitHub users or teams.
5. `prod`: enable **Required reviewers**, choose SRE/release GitHub users or teams.
6. Enable **Prevent self-review** and restrict deployment branches to protected `main`.
7. Disable admin bypass if your governance requires it.

GitHub supports up to six users/teams in the required-reviewer list; **one** of the listed reviewers can approve. Email addresses are not written in the YAML. Reviewers approve from **Actions -> workflow run -> Review deployments -> Approve and deploy**. GitHub notifications (possibly email, depending on preferences) are distinct from the approval action. Verify your GitHub Enterprise plan/version supports required reviewers for the repository visibility.

## 5. Required configuration

- GitHub repository with protected `main` and mandatory PR reviews.
- On-prem self-hosted runner labeled `[self-hosted, linux, ansible]` with GitHub/Vault/target access.
- GitHub Environment variable `VAULT_ADDR` for each environment.
- HashiCorp Vault KV v2 mount `kv` and paths `ansible/dev`, `ansible/uat`, `ansible/prod`.
- Vault JWT auth trusts GitHub OIDC, with roles `ansible-dev`, `ansible-uat`, `ansible-prod` bound to the repository and matching GitHub Environment subject.
- Per-environment SSH keys at `kv/ansible/<env>/ssh`, field `private_key`.
- Approved package repositories, SSH host keys, sudo privileges, CA trust and maintenance windows.

The reusable workflow requests GitHub OIDC (`id-token: write`) and uses `hashicorp/vault-action@v3` to retrieve short-lived Vault credentials and SSH key material. The Ansible Vault KV v2 lookup uses the temporary token; no persistent Vault token should be committed.

## 6. Available operations

| Operation | Playbook(s) | Behavior |
|---|---|---|
| `configure` | configure-web/app/db | Apply tier configuration |
| `deploy` | deploy-application | Requires HTTPS artifact URL + SHA-256 |
| `patch` | linux-patching | Rolling OS updates on web/app |
| `health` | health-check | HTTP and database listener validation |
| `upgrade-nginx` | upgrade-nginx | **Proposed enhancement**: exact RPM upgrade and validation |

To add `upgrade-nginx`, update the manual operation choices, reusable workflow input and case statement, and commit `playbooks/upgrade-nginx.yml`. Supply `nginx_version` as an exact approved RPM version-release. The original ZIP did not contain this enhancement.

## 7. Example workflow inputs and validation

```yaml
on:
  workflow_dispatch:
    inputs:
      operation:
        type: choice
        options: [configure, deploy, patch, health, upgrade-nginx]
        required: true
      nginx_version:
        description: Approved RPM VERSION-RELEASE for NGINX
        type: string
        required: false
      target_environment:
        description: Deployment scope (requires job condition changes)
        type: choice
        options: [all, dev, uat, prod]
        default: all
      target_hosts:
        description: Inventory hostnames, comma-separated, or all
        type: string
        default: all
```

**These inputs are a design extension, not a drop-in patch:** wire them into `workflow_call` and every caller job, validate operation/version/host names, and implement job conditions for single-environment runs. Reject unknown hosts and hosts outside the selected `web` group. Restrict PROD-only runs to protected `main` and retain the PROD approval gate.

Reusable workflow execution branch for a validated NGINX request:

```bash
upgrade-nginx)
  .venv/bin/ansible-playbook \
    -i "$INVENTORY" \
    playbooks/upgrade-nginx.yml \
    --limit "$HOST_LIMIT" \
    -e "nginx_target_version=$NGINX_VERSION"
  ;;
```

`HOST_LIMIT` must come from validated inventory selection. `--limit web` means all web hosts; `--limit 'prod-web03,prod-web07'` means only those hosts. **Do not use arbitrary unchecked user input for inventory patterns.**

## 8. How to run

### Normal promotion

1. Open a PR, review and merge to protected `main`.
2. CI lint and syntax checks run.
3. DEV executes.
4. UAT reviewer approves pending environment job.
5. UAT executes and validates.
6. PROD reviewer approves pending environment job.
7. PROD executes and validates.

### Manual NGINX upgrade

After implementing `upgrade-nginx` support, go to **Actions -> Enterprise Ansible promotion -> Run workflow**, select `upgrade-nginx`, supply the approved `nginx_version`, and run on protected `main`. For the baseline promotion flow, the same operation goes through DEV -> UAT -> PROD.

### Retry two failed production hosts

Example: `prod-web03,prod-web07` failed, were repaired and restarted. Add the `target_environment=prod` and `target_hosts=prod-web03,prod-web07` support described above. The workflow should validate both hostnames, require PROD approval and run only those two hosts. The **GitHub 'Re-run failed jobs' button does not inherently filter failed Ansible hosts**. After the targeted retry, run a read-only compliance check against **all ten** web hosts before closing the change.

## 9. Failure handling and reports

- `serial: 1` processes one host at a time.
- `any_errors_fatal: true` for NGINX upgrade stops later batches after a failure; already upgraded hosts remain changed.
- The Ansible command normally exits nonzero on failed required hosts, so the GitHub job is FAILED.
- Subsequent `needs` jobs are skipped if the previous environment job fails.
- GitHub logs show task-level host results and PLAY RECAP; they do not prove a package-level audit.

Recommended log artifact step:

```yaml
- name: Upload logs
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: ansible-logs-${{ inputs.target_env }}
    path: reports/
    if-no-files-found: warn
```

The playbook or callback must actually populate `reports/`. The baseline pipeline does not generate per-host JSON/CSV automatically. Protect logs from secret exposure and configure artifact retention.

## 10. Governance and safety

- Treat production approvals as **GitHub Environment rules**, not YAML email fields.
- Prefer separate protected runner groups and ephemeral runners for PROD.
- Pin action SHAs, Python dependencies and Ansible collections after validation.
- Validate ServiceNow change approval and maintenance window before PROD if required.
- For NGINX upgrades, implement actual F5 drain/rejoin and fail-safe recovery; comments alone do not drain traffic.
- For targeted retries, verify failed hosts are reachable and their current RPM/service state before reapplying changes.
- Never use `continue-on-error: true` to hide a failed production upgrade.

## 11. Troubleshooting

| Symptom | Likely cause / action |
|---|---|
| No approval prompt | Required reviewers not configured for exact environment name |
| Approver cannot approve | No repo access, self-review disabled, wrong reviewer/team |
| Job waits indefinitely | Approval pending or protection rule not satisfied |
| Vault JWT rejected | Wrong repository/environment OIDC claim, role or audience |
| DEV succeeds, UAT skipped | DEV job failed or `needs`/job condition prevents promotion |
| PROD-only retry fails in DEV | Original pipeline always starts DEV; add environment-selection routing |
| Some VMs remain unpatched | Inspect recap, logs and actual package versions; use validated `--limit` retry |

## Official references

- https://docs.github.com/actions/using-workflows/reusing-workflows
- https://docs.github.com/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments
- https://docs.github.com/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments
- https://docs.github.com/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-hashicorp-vault
