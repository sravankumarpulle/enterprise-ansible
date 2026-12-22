# Ansible Interview Questions and Answers: Basic to Advanced

> Interview-ready answers for DevOps / SRE / Platform Engineer roles. Examples use an on-prem VMware three-tier application, RHEL Linux, NGINX, Java, PostgreSQL, GitHub Actions, and HashiCorp Vault.

## How to use
- Read each answer aloud in 20–40 seconds.
- For scenario questions, state **impact → checks → mitigation → validation → RCA**.
- Code examples and values are illustrative; do not claim a particular tool is deployed in your company unless it is.

## Basics: Ansible fundamentals

### Q1. What is Ansible?
**Answer:** An agentless automation tool for configuration management, provisioning, application deployment and orchestration. I use YAML playbooks and SSH for Linux or WinRM/PSRP for Windows.

### Q2. What is the control node?
**Answer:** The system that runs Ansible and connects to managed hosts. In our CI/CD design it is an authorized self-hosted GitHub runner; with AAP(Ansible Automation Platform), execution nodes run jobs.

### Q3. What is an inventory?
**Answer:** A list or dynamic source of managed hosts, organized into groups such as web, app and db; we keep separate DEV, UAT and PROD inventories.

### Q4. Static vs dynamic inventory?
**Answer:** Static is maintained YAML/INI. Dynamic inventory discovers hosts from sources such as VMware vCenter; use dynamic discovery for changing fleets and reconcile with CMDB.

### Q5. What is a playbook?
**Answer:** A YAML document containing plays that map hosts to ordered tasks, roles, variables and handlers.

### Q6. What is a module?
**Answer:** A unit of automation such as ansible.builtin.dnf, copy, template, uri, user or systemd_service.

### Q7. What is a role?
**Answer:** A reusable convention for tasks, handlers, templates, files, defaults and vars. We separate common, nginx, application, database, hardening and monitoring.

### Q8. What is a handler?
**Answer:** A task notified by changes, typically executed at the end of a play or when handlers are flushed. Example: reload NGINX after its config changes.

### Q9. What is idempotency?
**Answer:** Repeated runs converge on the same desired state without unnecessary changes. Modules like dnf and template support this better than ad hoc shell scripts.

### Q10. What does become do?
**Answer:** Privilege escalation, usually sudo for Linux. We use a dedicated service account with scoped permissions rather than hardcoded root credentials.

### Q11. What are facts?
**Answer:** Host information collected by gather_facts, such as OS family and interfaces. Disable fact gathering when unnecessary for faster read-only checks.

### Q12. Difference between command and shell?
**Answer:** command executes without a shell; shell supports pipes, redirection and expansion. Prefer purpose-built modules, then command, and shell only when required.

### Q13. What is a template?
**Answer:** A Jinja2 file rendered with variables, such as an NGINX upstream config built from app inventory hosts.

### Q14. What is ansible.cfg?
**Answer:** A project configuration file for settings such as roles_path, inventory and host-key checking. Never disable host-key verification in production.

### Q15. What is Ansible Galaxy?
**Answer:** A way to install and distribute roles and collections; pin and scan approved versions for enterprise execution environments.

## Intermediate: execution, variables and reliability

### Q16. What is variable precedence?
**Answer:** Ansible has documented precedence rules. Extra vars have high precedence; avoid conflicting values and keep environment configuration clear.

### Q17. group_vars vs host_vars?
**Answer:** group_vars applies settings to a group; host_vars overrides host-specific details. Keep secrets in Vault, not either file.

### Q18. What is --limit?
**Answer:** It restricts a playbook to selected inventory hosts. For retrying failed NGINX servers: --limit prod-web03,prod-web07.

### Q19. What does serial: 1 do?
**Answer:** Runs a play against one host per batch. Useful for rolling upgrades where we drain, patch, validate and rejoin each load-balanced instance.

### Q20. What is forks?
**Answer:** Maximum parallel worker processes, controlled by configuration or -f; serial also limits batch size.

### Q21. What is any_errors_fatal?
**Answer:** Stops subsequent execution after a fatal host failure, respecting batch behavior. We use it for fail-fast NGINX version upgrades.

### Q22. What is max_fail_percentage?
**Answer:** A threshold for terminating execution when failures exceed the specified percentage within a batch. It is not a success override.

### Q23. What is check mode?
**Answer:** A dry-run attempt with --check. Not all modules predict changes reliably, so still test in DEV.

### Q24. What is diff mode?
**Answer:** --diff shows supported file/template changes. Avoid it when secrets could appear in output.

### Q25. What are tags?
**Answer:** Labels used to select or skip tasks, e.g. --tags nginx; avoid making a partial execution look like full compliance.

### Q26. What are blocks, rescue and always?
**Answer:** Blocks group tasks; rescue runs after a rescuable failure; always runs cleanup. Unreachable hosts and controller crashes need separate handling.

### Q27. How do you protect passwords?
**Answer:** Use GitHub OIDC to authenticate to HashiCorp Vault, retrieve short-lived tokens and read KV v2 secrets. Use no_log for sensitive tasks.

### Q28. What is the difference between Ansible Vault and HashiCorp Vault?
**Answer:** Ansible Vault encrypts data files; HashiCorp Vault is an external secrets service with policies, authentication, rotation and audit. Our design uses HashiCorp Vault.

### Q29. How do you handle multiple environments?
**Answer:** One codebase and reusable playbooks; distinct inventories, Vault policies, GitHub Environments and approval gates.

### Q30. How do you debug a failed playbook?
**Answer:** Read the first fatal task and host in job logs, inspect PLAY RECAP, rerun targeted diagnostics, check SSH/sudo, DNF, service and journal logs.

### Q31. How do you test Ansible?
**Answer:** YAML parse, ansible-lint, syntax-check, Molecule role tests, integration tests in DEV and health validation in UAT before PROD.

### Q32. How do you manage dependencies?
**Answer:** Pin ansible-core, collections, Python dependencies and execution-environment image digests; promote a tested artifact across stages.

### Q33. What is an execution environment?
**Answer:** A container image bundling Ansible, collections and dependencies for consistent execution, commonly used with Ansible Automation Platform.

### Q34. How do you manage Windows servers?
**Answer:** Use WinRM HTTPS or PSRP with domain/service credentials, firewall access and Windows modules such as ansible.windows.win_updates.

## Advanced: enterprise architecture and CI/CD

### Q35. Describe an enterprise Ansible architecture.
**Answer:** GitHub stores code, CI validates, GitHub Environments enforce approvals, a self-hosted runner or AAP execution node authenticates to Vault and manages on-prem VMware-hosted Linux VMs over SSH.

### Q36. Ansible Core vs Ansible Automation Platform?
**Answer:** Core is the CLI automation engine. AAP adds enterprise controller, RBAC, workflows, execution environments, inventories, scheduling and audit capabilities.

### Q37. What is Automation Mesh?
**Answer:** AAP distributed execution architecture that places execution nodes near target environments while the controller coordinates jobs.

### Q38. Why a reusable GitHub Actions workflow?
**Answer:** It centralizes checkout, validation, Vault OIDC authentication, inventory selection, Ansible execution and reporting while operations remain separate playbooks.

### Q39. How do approvals work?
**Answer:** The reusable job declares environment: ${{ inputs.target_env }}. Required reviewers are configured in GitHub repository Settings > Environments, not as email addresses in YAML.

### Q40. How do you enforce DEV -> UAT -> PROD?
**Answer:** Use jobs with needs: validate -> dev -> uat -> prod; each called workflow job references its matching GitHub Environment.

### Q41. How does Vault OIDC work?
**Answer:** GitHub issues a job identity JWT; Vault validates issuer, audience and bound repository/environment claims, then issues a scoped short-lived token.

### Q42. How do you prevent DEV from accessing PROD secrets?
**Answer:** Separate Vault policies and JWT roles bound to the GitHub Environment subject; restrict runners, inventory and GitHub environment permissions.

### Q43. How do you upgrade NGINX across 10 VMs?
**Answer:** Approve an exact RPM version, precheck, drain one F5 pool member, back up config, upgrade, nginx -t, restart, verify version/HTTP health, rejoin and continue.

### Q44. Why serial: 1 for NGINX upgrades?
**Answer:** It limits blast radius to one web server and preserves capacity when the load balancer has healthy peers.

### Q45. How do you upgrade only two failed hosts?
**Answer:** After repair, trigger a protected PROD-only workflow with validated target_hosts=prod-web03,prod-web07 and pass --limit; do not rerun the full fleet blindly.

### Q46. What if two of ten VMs fail?
**Answer:** The successful eight remain changed. With fail-fast, later batches may not start; with ordinary host failures others may continue. The job should fail and report host-level results.

### Q47. Does GitHub Re-run failed jobs retry failed hosts only?
**Answer:** No. It reruns the failed GitHub job, usually with its original inventory. Implement a validated --limit input for host-level retries.

### Q48. How do you distinguish success from failure?
**Answer:** Capture per-host patch task result, installed RPM version, reboot result and health check. A recap with failed=0 alone does not prove compliance.

### Q49. How do you collect per-VM logs?
**Answer:** Store Ansible callback JSON/CSV and console logs as GitHub artifacts with if: always(); inspect dnf history and journalctl on failed RHEL VMs.

### Q50. What is your rollback approach?
**Answer:** Stop further batches, keep failed pool member drained, inspect actual RPM state, restore approved package/config if safe, validate service and rejoin only after health passes.

### Q51. How do you avoid concurrent production changes?
**Answer:** Use GitHub concurrency groups per environment, protected runners, maintenance windows and change approval; avoid canceling an active patch mid-transaction.

### Q52. How do you integrate ServiceNow?
**Answer:** Validate approved change and CI scope before PROD, record workflow run ID, target hosts and results, and update change/incident records via authorized API.

### Q53. How do you handle unreachable hosts?
**Answer:** Mark them separately from task failures, verify power/network/DNS/SSH and retry only after connectivity is restored; do not claim they were patched.

### Q54. How do you manage database tier patching?
**Answer:** Coordinate with DBAs, check backup and replication health, patch replicas one at a time and use controlled switchover; do not treat a database HA cluster like stateless web VMs.

### Q55. How do you prevent drift?
**Answer:** Run periodic check-mode/configuration audits, compare desired configuration in Git with actual state, alert on deviations and remediate through approved changes.

### Q56. How do you secure the supply chain?
**Answer:** Protected branches, CODEOWNERS, pinned action SHAs, scanned collections and EE images, minimal token permissions, OIDC, runner isolation and auditable approvals.

## Real-time troubleshooting scenarios

### Q57. Scenario: NGINX package update succeeded but service will not start.
**Answer:** Check nginx -t, systemctl status nginx and journalctl -u nginx. Keep host out of F5, restore config or approved RPM if needed, then verify local and external health.

### Q58. Scenario: One VM powered off during upgrade.
**Answer:** Mark unreachable/pending, allow or stop other batches according to policy, power on and verify SSH, inspect actual package state, then targeted retry after approval.

### Q59. Scenario: DNF fails due to repository timeout.
**Answer:** Check repository URL, proxy, DNS, TLS trust, disk and DNF logs; repair repo access and retry selected hosts. Do not disable TLS validation.

### Q60. Scenario: Vault permission denied only in PROD.
**Answer:** Inspect GitHub Environment name, OIDC sub/audience, Vault JWT bound claims, KV mount/path and policy. Never bypass by using DEV credentials.

### Q61. Scenario: UAT succeeds but PROD approval never appears.
**Answer:** Check prod environment name, Required reviewers, repo permissions, deployment branch restrictions and whether the job is waiting on needs or a protection rule.

### Q62. Scenario: Nine VMs upgraded, one failed. Should pipeline be green?
**Answer:** No. Report 9 success/1 failed and mark the rollout incomplete; upload evidence and open remediation work. Targeted retry can later pass independently.

### Q63. Scenario: A retry targets two PROD hosts but DEV stage fails.
**Answer:** The original caller always runs DEV first. Add explicit target_environment routing with PROD environment approval and inventory host validation.

### Q64. Scenario: NGINX upgrade causes 502 errors.
**Answer:** Check upstream connectivity, app health, NGINX config and F5 pool health; stop rollout, isolate bad host, restore known-good configuration/version and verify traffic.

### Q65. Scenario: SSH works manually but Ansible fails.
**Answer:** Compare service account, private key, sudo rights, host-key trust, Python interpreter, connection vars and runner network path.

### Q66. Scenario: Pipeline shows SUCCESS but a host is old version.
**Answer:** A task may have skipped or targeted wrong hosts. Add explicit rpm -q version assertions per inventory host and a final full-fleet compliance scan.

## Practical code snippets

### A. Inventory groups
```yaml
all:
  children:
    web:
      hosts:
        prod-web01: {ansible_host: 10.10.41.11}
        prod-web02: {ansible_host: 10.10.41.12}
```

### B. Rolling NGINX upgrade core
```yaml
---
- name: Rolling NGINX update
  hosts: web
  become: true
  serial: 1
  any_errors_fatal: true
  tasks:
    - name: Install approved version
      ansible.builtin.dnf:
        name: "nginx-{{ nginx_target_version }}"
        state: present
    - name: Validate configuration
      ansible.builtin.command: nginx -t
      changed_when: false
    - name: Restart service
      ansible.builtin.systemd_service:
        name: nginx
        state: restarted
    - name: Verify health
      ansible.builtin.uri:
        url: http://127.0.0.1/health
        status_code: 200
```
**Production prerequisite:** implement real F5 drain/rejoin, backup, rollback and exact RPM version validation; this is only the core example.

### C. Reusable workflow approval gate
```yaml
on:
  workflow_call:
    inputs:
      target_env:
        required: true
        type: string
jobs:
  deploy:
    environment: ${{ inputs.target_env }}
    runs-on: [self-hosted, linux, ansible]
    steps:
      - uses: actions/checkout@v4
      - run: echo "Environment protection rules must be configured in GitHub Settings"
```

### D. Targeted retry
```bash
ansible-playbook -i inventories/prod/hosts.yml playbooks/upgrade-nginx.yml \
  --limit "prod-web03,prod-web07" \
  -e "nginx_target_version=1.26.3-1.el9"
```
The target RPM is illustrative and must be available in approved repositories.

### E. Debugging commands
```bash
ansible-inventory -i inventories/prod/hosts.yml --graph
ansible-playbook -i inventories/dev/hosts.yml playbooks/configure-web.yml --syntax-check
ansible-playbook -i inventories/dev/hosts.yml playbooks/health-check.yml -vv
sudo rpm -q nginx
sudo dnf history
sudo journalctl -u nginx --since "1 hour ago"
sudo nginx -t
```

## End-to-end interview story (60 seconds)
> "For our reference three-tier on-premises architecture, we manage Linux web, application and database VMs with Ansible roles and environment-specific inventories. We store code in GitHub Enterprise and use a reusable GitHub Actions workflow for validation, Vault OIDC authentication, execution and logging. GitHub Environment required reviewers gate UAT and PROD. For NGINX upgrades, we use rolling execution, drain each load-balancer member, upgrade to an approved RPM, validate configuration and health, and rejoin the member. If a host fails, the job reports failure; after fixing the issue, we use a validated host limit to retry only that server and verify the full fleet before closing the change."

## Quick revision: 10 key distinctions
1. **Inventory** = targets; **playbook** = procedure; **role** = reusable procedure.
2. **Module** = task implementation; **handler** = change-triggered task.
3. **Idempotent** = repeated runs converge without unnecessary changes.
4. **serial** = hosts per batch; **forks** = concurrent worker limit.
5. **--limit** = selected hosts; **tags** = selected tasks.
6. **Ansible Vault** = encrypted files; **HashiCorp Vault** = external secrets manager.
7. **GitHub Environment** = approval/protection boundary; **workflow_call** = reusable workflow.
8. **Pipeline failure** does not undo successful VM changes.
9. **Job retry** is not automatically a **failed-host retry**.
10. **Package installed** does not imply **service healthy**.

## Reference documentation
- [Ansible playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/index.html)
- [Ansible execution strategies](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_strategies.html)
- [GitHub reusable workflows](https://docs.github.com/actions/using-workflows/reusing-workflows)
- [GitHub deployment environments](https://docs.github.com/actions/reference/workflows-and-actions/deployments-and-environments)
- [GitHub OIDC with HashiCorp Vault](https://docs.github.com/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-hashicorp-vault)
