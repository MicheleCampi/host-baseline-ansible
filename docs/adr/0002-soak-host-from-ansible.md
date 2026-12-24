# ADR 0002: the next soak VM is set up by this repository, not by cloud-init

Status: proposed (2026-12-24). Decides: Michele Campi.

## Context

The first soak of eks-llm-inference-platform (`experiments/soak`) runs on a
Hetzner VM set up by `host/cloud-init.yaml`: packages (docker.io, git, jq,
curl, python3-venv, python3-yaml, unattended-upgrades), inotify limits for
kind in `/etc/sysctl.d/90-kind.conf`, no automatic reboot, an sshd drop-in
named `90-soak.conf`, docker enabled, `/srv/soak`. Then `run.sh tools`
installs kind, kubectl, cosign, helm and kustomize, each checked against its
SHA-256 in `versions.env`.

That cloud-init file has no test, no fail2ban, and its sshd drop-in can lose
to a `50-cloud-init.conf` (see ADR 0001). A second soak needs a new VM.

## Decision

`playbooks/soak-host.yml` = the baseline of ADR 0001 + a role `soak_host`
that does what cloud-init does today, with the same values:

1. **Same packages, same sysctl values, same directory.** Nothing new on the
   host that the soak does not use.
2. **The pinned binaries stay with `run.sh tools`.** Installing them here too
   would put each version and SHA-256 in two repositories that can drift.
   The role only checks that what `run.sh` calls first (curl, sha256sum, jq,
   git, Python venv) is there.
3. **Docker from Ubuntu (`docker.io`), as today**, held back from unattended
   upgrades with containerd and runc, so a soak never sees its runtime change
   under it.
4. **Proof, not only writing:** the role reads `/proc/sys` after loading the
   sysctl file and asks docker for its version; Molecule runs a container
   inside the converged host.

## Consequences

- The next soak VM can be created with no `user_data` beyond the SSH key
  Terraform already passes, then `ansible-playbook playbooks/soak-host.yml`
  from the working VM. That change to `experiments/soak/host` is made in the
  EKS repository after the first soak ends, not before.
- The soak host that is running now is not touched, not even read, until its
  soak ends.
- Tested in CI, and applied to a throwaway Hetzner VM on 2026-12-24
  ([evidence](../evidence/2026-12-24-first-real-run.md)). The soak itself has
  not run yet on a host set up this way.
