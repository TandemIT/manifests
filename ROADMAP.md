# Roadmap: from working setup to managed platform

**Status: draft, 2026-12-24.** Based on `master` and the unpublished `monitoring-proposal` branch.

## Goal and scope

Make this platform (Gitea and runners on K3s) maintainable by someone other than
its author, and auditable against the standards a Dutch university of applied
sciences works with.

A repository cannot be "ISO certified". Certification applies to an
organisation's management system. What this repository can do is implement
technical controls and hold the evidence for them.

### Which standards

| Standard | Use here |
|---|---|
| [SURF Normenkader IBHO / SURFaudit](https://sec.surf.nl/surfaudit-faq/) | Primary, **if** this runs under a higher-education institution. It is based on the ISO 27000 series. SURF announced a review of the framework; check the current version first. |
| NEN-EN-ISO/IEC 27001 and 27002:2022 | Control catalogue referenced below (the numbers are 27002 controls). |
| AVG (GDPR) | Applies as soon as student accounts or data are on the platform. |
| ISO/IEC 25010 | Optional: vocabulary for quality goals (reliability, maintainability, security). |
| NEN 7510 | Healthcare only. Not applicable unless health data is processed. |

The control mapping is indicative. It was not checked against the licensed text
of the standards or the SURF framework.

## Phase 0: Decisions and ownership

Nothing below is auditable without these.

| Action | Control | Done when |
|---|---|---|
| Name an owner and a deputy for the platform | 5.2 | Both named in `README.md` |
| Agree which framework and level apply, with the institution's security officer | 5.1, 5.36 | Written down in `docs/adr/` |
| Classify the data (source code, accounts, student work) and check AVG duties | 5.12, 5.34 | Data inventory and retention periods exist |
| Choose a licence | 5.32 | `LICENSE` present |
| Add `SECURITY.md` with a way to report vulnerabilities | 5.24 | File present |

## Phase 1: Close the largest risks

| Action | Current state | Control | Done when |
|---|---|---|---|
| Protect `master`: pull request, one review, required checks, no force-push | Unprotected. Argo CD deploys `master` with prune and self-heal, so a push changes the cluster | 8.4, 8.32 | Direct and forced pushes are rejected |
| Keep secret scanning and push protection on | Enabled 2026-12-24; gitleaks history scan found only false positives | 8.4, 8.12 | No open alerts |
| Copy backups outside the cluster | Backups go to Garage in the same cluster | 8.13 | A copy survives loss of the cluster |
| Back up `gitea-app-secrets` and the state passphrase | Single copy of the Gitea key; no job captures it | 8.13, 8.24 | Stored in an agreed vault with two people having access |
| Restore test of PostgreSQL, Gitea data and object storage | Never tested | 8.13, 5.30 | Restore runbook written and executed, result recorded |
| Verify TLS to Proxmox | `pm_tls_insecure = true` | 8.20, 8.24 | Trusted certificate, flag removed |
| Verify SSH host keys | `StrictHostKeyChecking=no` in `deploy.sh` and the inventory | 8.20 | Host keys recorded and checked |
| Lower Proxmox provider logging | Debug level written to a log file | 8.12, 8.15 | Debug only when troubleshooting |

## Phase 2: Quality gates and supply chain

| Action | Current state | Control | Done when |
|---|---|---|---|
| CI on every pull request: `tofu fmt`/`validate`, `ansible-lint`, `shellcheck`, `yamllint`, `kubeconform`, `gitleaks`, Trivy config scan | `.github/workflows/ci.yml` added; not yet required | 8.25, 8.28, 8.29 | Required for merge |
| Automated dependency updates (Renovate) | Versions bumped by hand | 8.8 | Update pull requests appear |
| Upgrade K3s | v1.32 is past upstream end of life (February 2026) | 8.8 | On a supported minor |
| Replace `bitnamilegacy/*` images | Frozen, no security updates | 8.8 | No legacy images left |
| Pin images by digest | Mostly tags | 8.9 | All images pinned |
| Restore or remove the deploy workflow | `.gitea/workflows/deploy.yml` is fully commented out | 8.32 | One documented way to deploy |

## Phase 3: Operations

| Action | Current state | Control | Done when |
|---|---|---|---|
| Deploy monitoring and alerting | Proposal drafted, not yet on `master` | 8.15, 8.16 | Alerts reach a person; certificate expiry is covered |
| Central log collection with a retention period | None in this repository | 8.15 | Logs survive loss of a node |
| Default-deny NetworkPolicy per namespace | Policies cover selected pods only | 8.20, 8.22 | Every namespace has one |
| Set a Valkey password | None | 8.5 | Authentication required |
| Move secrets to SOPS or External Secrets | Created by scripts, partly only in the cluster | 5.17, 8.24 | A rebuild needs no manual secret recreation |
| Periodic access review (Gitea admins, Cloud-Infra org, Proxmox token) | Not recorded | 5.15, 5.18, 8.2 | Review recorded each semester |
| Narrow the Argo CD allowlist to the VPN range | All of RFC1918 | 8.3, 8.20 | Only the VPN range |

## Phase 4: Continuity and documentation

| Action | Current state | Control | Done when |
|---|---|---|---|
| Set RPO and RTO and test a full rebuild against them | Not defined | 5.29, 5.30 | Rebuild drill meets the targets |
| Move the OpenTofu state outside the cluster it manages | State lives in Gitea | 8.14 | Rebuild does not depend on Gitea |
| Resolve single points of failure (one Gitea replica, `local-path` volumes, two-node PostgreSQL) | Accepted implicitly | 8.14 | Fixed, or accepted in writing by the owner |
| Test environment separate from production | None | 8.31 | Changes are tried before `master` |
| Architecture decision records in `docs/adr/` | Reasons live in comments | 5.37 | Main choices recorded |
| Incident procedure and runbooks | `COMMANDS.md` only | 5.24, 5.26, 5.37 | Runbooks for outage, restore and key rotation |
| Fix documentation drift | README describes the default of 3 workers, the committed settings deploy 5; scripts refer to a `CLAUDE.md` that is not in git | 5.37 | Docs match the code |

## Comparable projects

No ready-made equivalent (a school Git platform with this stack and a standards
mapping) turned up. This was a short search, not an exhaustive one. These are
worth borrowing from:

| Project | What it is | Borrow | Difference |
|---|---|---|---|
| [khuedoan/homelab](https://github.com/khuedoan/homelab) | Automated self-hosting platform, empty disks to services (about 9.8k stars, GPL-3.0) | Structure, documentation, one-command bootstrap | Homelab, no compliance focus. Check GPL-3.0 before copying code |
| [onedr0p/cluster-template](https://github.com/onedr0p/cluster-template) | Talos and Flux cluster template (MIT) | Renovate and CI setup | Other OS and GitOps tool |
| [timothystewart6/k3s-ansible](https://github.com/timothystewart6/k3s-ansible) | HA K3s with kube-vip and MetalLB (Apache-2.0) | Replacement for `scripts/01`-`03`, playbook testing | Cluster only |
| [k3s-io/k3s-ansible](https://github.com/k3s-io/k3s-ansible) | K3s project's own playbooks (Apache-2.0) | Same, with less custom code | Cluster only |
| [gabrielstein/homelab-gitops](https://github.com/gabrielstein/homelab-gitops) | Proxmox, Terraform, Ansible, RKE2 (CIS), Argo CD (MIT) | Its CI and scanning workflows, a good model for phase 2 | Very young; its README says it has not run end to end |
