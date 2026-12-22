# Enterprise Ansible: VMware on-premises three-tier application

This is a **reference implementation**, not a ready-to-run production deployment. Replace example IPs, Vault URL, application artifact URL, repositories, roles and monitoring integrations. Targets assume RHEL 9, SSH key authentication, sudo, NGINX, Java 17 and a DBA-managed PostgreSQL service.

## Deployment flow

`PR -> validate -> merge main -> DEV -> UAT approval -> UAT -> PROD approval -> PROD`

GitHub **Settings > Environments**: create `dev`, `uat`, `prod`. Set required reviewers for `uat` and `prod`, restrict deployment branches to `main`, prevent self-approval where supported, and restrict environment access. The `environment:` declaration in the reusable workflow enforces the configured protection rules. Without these settings, **there are no approval gates**.

Create an on-prem self-hosted Linux runner with labels `self-hosted`, `linux`, `ansible` and outbound access to GitHub, Vault, internal repositories and SSH to targets. Use an ephemeral runner or clean isolated worker; do not run untrusted pull requests on this runner. Pull request validation uses GitHub-hosted runner and never retrieves Vault credentials.

Set GitHub environment variable `VAULT_ADDR` (e.g. `https://vault.example.internal:8200`) separately for each environment. The runner must trust the Vault CA. The job uses GitHub OIDC to request a short-lived Vault token, then fetches an SSH private key and accesses KV v2 secrets via Ansible lookup. Secrets are **not stored in inventory**: inventory contains only Vault references. No static Vault token is stored in GitHub.

## Vault bootstrap (run by authorized Vault administrator)

```bash
vault secrets enable -path=kv -version=2 kv
vault auth enable jwt
vault write auth/jwt/config oidc_discovery_url=https://token.actions.githubusercontent.com bound_issuer=https://token.actions.githubusercontent.com
for env in dev uat prod; do
  vault policy write "ansible-$env" "vault/policies/$env.hcl"
  vault write "auth/jwt/role/ansible-$env" \
    role_type=jwt user_claim=repository bound_audiences=vault.workflows \
    bound_claims="{\"repository\":\"YOUR_ORG/YOUR_REPO\",\"sub\":\"repo:YOUR_ORG/YOUR_REPO:environment:$env\"}" \
    policies="ansible-$env" token_ttl=20m
  vault kv put "kv/ansible/$env/ssh" private_key=@/secure/location/svc_ansible_key
  vault kv put "kv/ansible/$env/database" password='REPLACE_WITH_REAL_SECRET'
done
```

**Important:** Replace `YOUR_ORG/YOUR_REPO` and populate secrets using a secure administrative channel, not shell history. Review Vault JWT role claim matching in your installed Vault version. Vault OIDC `sub` binds each role to its GitHub Environment, preventing a DEV job from reading PROD secrets. Vault tokens are short-lived; adjust TTL and token renewal strategy for longer jobs. Configure target host SSH host keys on the runner before deployment; never disable host-key checking.

## Operations

- Pull request: lint and syntax checks only.
- Merge to `main`: sequential DEV, UAT and PROD promotion of configuration.
- Manual `workflow_dispatch`: choose `configure`, `deploy`, `patch`, or `health`.
- `deploy` requires an immutable HTTPS artifact and its SHA-256 digest.
- `patch` applies approved repository updates to web/app nodes one at a time. **Integrate load-balancer drain, maintenance windows, backup verification, prechecks and rollback before using in production.**
- `configure-db` verifies a DBA-managed PostgreSQL instance; it does not install/initialize a database or manage HA.
- Application initial installation: run `configure` before `deploy`. `configure` does not start the app service without an artifact.

## Local validation

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt ansible-lint
ansible-galaxy collection install -r collections/requirements.yml
ansible-lint playbooks/ roles/
ansible-playbook -i inventories/dev/hosts.yml playbooks/configure-web.yml --syntax-check
```

## Important production follow-ups

1. Pin GitHub actions to audited commit SHAs, pin package versions and collections and use a private approved execution environment.
2. Add Molecule/integration tests, firewall and SELinux policy, TLS termination, approved CA bundles, and monitoring/backup verification.
3. Add load balancer drain/rejoin, DB migration/replication procedures, failure handling, rollback and incident/change record integration.
4. Restrict production runner groups and enforce GitHub branch protection/CODEOWNERS; ensure approved reviewers are not bypassed.
5. Replace sample inventory addresses, application service health endpoint and node_exporter package with your actual environment.
6. This example runs Ansible directly on a self-hosted runner. For AAP-based operations, replace the execution step with an authenticated AAP job-template API call and configure AAP credential injection and RBAC.

## Official references

- https://docs.github.com/actions/using-workflows/reusing-workflows
- https://docs.github.com/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-hashicorp-vault
- https://docs.ansible.com/projects/ansible/latest/collections/community/hashi_vault/vault_kv2_get_lookup.html
