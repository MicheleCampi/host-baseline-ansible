# host-baseline-ansible

[![ci](https://github.com/MicheleCampi/host-baseline-ansible/actions/workflows/ci.yml/badge.svg)](https://github.com/MicheleCampi/host-baseline-ansible/actions/workflows/ci.yml)

One baseline, as code, for the Linux hosts around my platform repositories:
key-only SSH, a fail2ban jail on the journal, and daily security updates
without automatic reboots. It is written to replace two hardenings done by
hand, in two different ways, on two machines: my working VM (a drop-in written
by hand on 2026-11-15) and the short-lived soak host of
[eks-llm-inference-platform](https://github.com/MicheleCampi/eks-llm-inference-platform)
(a drop-in written by cloud-init).

Status (2026-12-24): tested in CI, and applied to a real VM once:
`playbooks/soak-host.yml` set up a new Hetzner VM created for the test
(changed=11, then changed=0 on the second run), and every setting still held
after a reboot. Results, and the bug that run found:
[first real run](docs/evidence/2026-12-24-first-real-run.md). On my working
VM only `--check --diff` has run (no SSH drift), nothing is applied there yet.

How it is built: the code is written by an AI agent (Claude); I design,
decide, review and merge every change, and I run it on my machines.

## What it proves, and how

| Claim | Proved by |
|---|---|
| A drop-in named `90-*.conf` that says `PasswordAuthentication no` does **not** turn passwords off when cloud-init's `50-cloud-init.conf` says `yes`: sshd keeps the first value it reads | `molecule/default/prepare.yml`: builds exactly that host, then a password login **succeeds** and `sshd -T` shows `passwordauthentication yes` |
| The role turns passwords off on that same host | `verify.yml`: `sshd -T` shows the five wanted values; the same password login gets `Permission denied (publickey)`; a key login as root works |
| `--check` on an untouched host changes no configuration and lists what would change | the `check` step runs before `converge` on the hand-made host and prints, from `sshd -T`, `PasswordAuthentication now yes, wanted no` (and the other two keywords) |
| A second run changes nothing | Molecule `idempotence` |
| sshd is reloaded, never restarted (open sessions survive) | `verify.yml`: same sshd PID before and after the run |
| The role refuses to run if the login user has no key | `verify.yml`: runs the role for a user without `authorized_keys`; it stops at the preflight and the drop-in checksum is unchanged |
| A bad sshd configuration is never loaded | `template ... validate: sshd -t -f %s`, then `sshd -t` on the whole configuration inside a `block`; the `rescue` puts the previous file back before any reload |
| fail2ban counts failed logins, not just "runs" | `verify.yml`: three logins as a user that does not exist; the jail shows `Total failed: 3`, `Currently banned: 0` (maxretry 5) |
| apt reads the update settings that were written | `apt-config dump` shows the daily upgrade, `Automatic-Reboot "false"` and the held-back container runtime |

### A fresh VM to a soak host

`playbooks/soak-host.yml` is the baseline above plus the role `soak_host`:
what the soak of eks-llm-inference-platform (`experiments/soak`) gets today
from cloud-init, so that the next soak VM is set up by this code instead.

| Claim | Proved by |
|---|---|
| On a fresh VM where `90-soak.conf` says `no` and a `50-cloud-init.conf` says `yes`, passwords end up off | `molecule/soak-host/prepare.yml` builds that VM and shows `passwordauthentication yes`; `verify.yml` shows `no` and a root key login working. A new Hetzner VM has no 50- file (read on 2026-12-24), so this is the worst case, not the usual one; the running soak host is read only after its soak ends |
| Docker is installed, enabled at boot, and runs containers (kind's nodes are containers) | `verify.yml`: the docker unit is `enabled` and `active`; `docker run` of `hello-world` pinned by digest prints its greeting |
| The inotify limits kind needs are in force, not only written | the role reads `/proc/sys` after loading the file; `verify.yml`: `sysctl -n` shows 524288 and 512 |
| What `run.sh` calls before its own installs is there | `verify.yml`: curl, sha256sum, jq, git, Python `yaml`, and a venv made in `/srv/soak` |
| Updates never reboot the host during a soak, and leave docker and containerd alone | `apt-config dump` as in the baseline |
| `--check` on the fresh VM and a second run | the same `check` and `idempotence` steps as the default scenario. The test VM has no apt package lists, like a new Hetzner VM: the first real `--check` (2026-12-24) stopped there with `No package matching 'fail2ban'`, which CI had missed. The playbook now fetches the lists when a host has none, also in `--check`: that writes apt's cache, nothing else |

The pinned binaries (kind, kubectl, cosign, helm, kustomize) are not
installed here: `run.sh tools` installs them with their SHA-256, from
`versions.env`, so each version lives in one place only.
[ADR 0002](docs/adr/0002-soak-host-from-ansible.md) says why.

All of it runs in CI on every pull request (`.github/workflows/ci.yml`):
yamllint, ansible-lint with the `production` profile, and `molecule test` on
Ubuntu 24.04 containers with systemd as PID 1 (two scenarios: a
hand-hardened host, and a fresh VM to a soak host), with two controllers:
ansible-core 2.22.1 on Python 3.13, and 2.21.7 on Python 3.12 (what an
Ubuntu 24.04 host runs with its own Python). The default scenario was also
run by hand with ansible-core 2.17.14 on Python 3.12 (check, converge,
idempotence, verify).

## Layout

```
playbooks/site.yml        apply the baseline (roles below)
playbooks/audit.yml       read-only report of what a host really runs
playbooks/soak-host.yml   baseline + soak_host: a fresh VM ready for the soak
roles/ssh_hardening       00-hardening.conf, lockout guard, sshd -T proof
roles/fail2ban            sshd jail on the systemd journal
roles/unattended_upgrades daily security updates, no reboot, runtime held back
roles/soak_host           docker, inotify limits for kind, /srv/soak
molecule/default          throwaway hand-hardened host and its checks
molecule/soak-host        throwaway fresh VM, converged to a soak host
docs/adr/                 why each choice
docs/evidence/            what happened on real machines
docs/runbook-first-run.md first run on a real machine: audit, then --check only
```

## Use

```bash
pip install -r requirements-dev.txt
cp inventory/hosts.example.yml inventory/hosts.yml   # git-ignored: aliases only
ansible-playbook playbooks/audit.yml                  # read-only
ansible-playbook playbooks/site.yml --check --diff    # shows, changes no configuration
molecule test                                         # the full test, needs Docker
molecule test -s soak-host                            # fresh VM to soak host
```

On a real machine, follow [docs/runbook-first-run.md](docs/runbook-first-run.md):
the first real run happens only after the `--check` output has been read, with
a second SSH session open.

No address, user name or key of a real machine is in this repository: the
inventory holds aliases resolved by your own `~/.ssh/config`, and audit
reports are written under `reports/`, which git ignores.

## Not here, on purpose

- **A firewall role.** The admin's IP is mobile, so SSH cannot be limited by
  source address; and on the working VM a firewall mistake would also cut
  the only path to other hosts that accept SSH from it. It comes later, with
  its own ADR and a console-access fallback, not as a default.
- **Pinned tools** (kind, kubectl, cosign, helm, Terraform...). Their
  versions and SHA-256 are pinned per experiment in the platform
  repositories; Docker comes from Ubuntu, as on the soak host today.
- **The first run on the soak host that is running now.** It is not touched
  until its soak ends; the playbook is for the next soak VM.

License: Apache-2.0.
