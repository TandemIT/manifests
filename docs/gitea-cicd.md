# Deploying through Gitea Actions

Handover for whoever (person or agent) configures the internal Gitea.

## How it fits together

- **GitHub `TandemIT/manifests` is the source.** `master` is protected: change
  it through a pull request with green checks. Never push to the mirror.
- The `Cloud-Infra` organisation on `git.open-ict.hu` holds a pull mirror.
- Argo CD syncs `apps/` and `argocd/` from GitHub by itself. Gitea Actions is
  only needed for what `deploy.sh` does: VMs, node setup, login providers.
- `.gitea/workflows/deploy-image.yml` builds the job image,
  `.gitea/workflows/deploy.yml` runs `deploy.sh` in it.

## Protect the secrets

The `master` check in both workflows only prevents accidents: a branch can
carry its own edited copy of a workflow. The protection has to come from Gitea
and GitHub:

- Mirror from GitHub only; nobody pushes to the Cloud-Infra repo.
- Mirror only `master` (branch filter on the mirror) if your Gitea offers it.
- `deploy-image` reuses `STATE_TOKEN`, which also reaches the state. A separate
  registry-only token under another owner would be better.
- Give Actions and write access on that repo only to people who may control the
  cluster.
- If other branches get mirrored, anyone who can create a branch on GitHub can
  reach these secrets. Keep that group equally small.

## Settings in the Cloud-Infra repo (Settings, Actions)

| Name | Kind | Value |
|---|---|---|
| `STATE_USER` | variable | owner of `STATE_TOKEN` |
| `STATE_TOKEN` | secret | token with `write:package` (state backend and image registry) |
| `STATE_PASSPHRASE` | secret | the existing OpenTofu state passphrase; a new one cannot read the state |
| `VM_PASSWORD` | secret | `TF_VAR_vm_password`, at least 12 characters |
| `PROXMOX_API_TOKEN_ID` | secret | `TF_VAR_proxmox_api_token_id` |
| `PROXMOX_API_TOKEN_SECRET` | secret | `TF_VAR_proxmox_api_token_secret` |
| `GITEA_OIDC_PROVIDERS` | secret | HCL map, `{}` for none |
| `GITEA_LDAP_PROVIDERS` | secret | HCL map, `{}` for none |
| `SSH_PRIVATE_KEY` | secret | private half of `ssh_public_key` in `terraform/cluster.auto.tfvars` |

The provider maps must be complete: `scripts/06-auth-providers.sh` deletes the
Secrets of any provider missing from them. Copy the values from the existing
`terraform/terraform.tfvars`. Never commit any of these.

## Steps

1. Check that the mirror is up to date and Actions is enabled, and that the
   infra runner (label `infra`) is online.
2. Fill in the settings above.
3. Run the `deploy-image` workflow by hand. It prints an image digest.
4. Put that digest in `container.image` in `deploy.yml`, through a pull request
   on GitHub. Wait for the mirror to sync.
5. Run `deploy` with `plan_only` ticked. Read the plan. A first run may show a
   change to `local_file.ansible_inventory`; anything that touches a VM needs
   an explanation before continuing.
6. Run `deploy` with `plan_only` unticked, during a maintenance window.

## Deploy on push (optional, after step 6 works)

Add to `on:` in `deploy.yml`:

```yaml
  push:
    branches: [master]
    paths: [terraform/**, ansible/**, scripts/**, deploy.sh]
```

A push run does not set `plan_only`, so it applies. Only enable this when
everyone who can change `master` may also change the infrastructure.

## Do not

- Do not set `ALLOW_VM_DESTROY`. Replace nodes by hand, one at a time.
- Do not change backup settings; backups are handled on Proxmox/SAN.
- Do not print secrets in job logs.
