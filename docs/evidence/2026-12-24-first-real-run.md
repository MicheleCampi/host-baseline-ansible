# First real run: a new Hetzner VM, 2026-12-24

What: `playbooks/soak-host.yml` from the working VM (ansible-core 2.21.7,
Python 3.12) to a new Hetzner Cloud VM (CPX12, Ubuntu 24.04, no cloud-init
user data, one SSH key), created for this test only. Times are UTC.
Addresses are left out on purpose.

| Step | Result |
|---|---|
| `playbooks/audit.yml`, 13:20 | no file in `sshd_config.d`; `passwordauthentication yes`, `x11forwarding yes`, `maxauthtries 6`; no fail2ban |
| `--check --diff`, first try | **failed**: `No package matching 'fail2ban' is available`. The VM had no apt package lists and `--check` does not fetch them; the CI image had them, so CI was green. Fixed in #5, and the test image now has no lists either |
| `--check --diff` after the fix | ok=26 changed=10 failed=0 |
| Real run, 14:05 | ok=36 changed=11 failed=0 |
| Second run | ok=32 **changed=0** failed=0 |

Then a reboot (new boot id), and a check over plain SSH, without Ansible:

- a login without the key: `Permission denied (publickey)`;
- `sshd -T`: passwordauthentication no, kbdinteractiveauthentication no,
  permitrootlogin without-password, x11forwarding no, maxauthtries 3;
- `ssh`, `docker`, `fail2ban`: active;
- inotify limits: 524288 watches, 512 instances;
- fail2ban: 4 addresses banned, all from the internet, within minutes of the
  jail starting;
- apt: no automatic reboot, docker, containerd and runc held back;
- `docker run hello-world`: `Hello from Docker!`

## What it does not prove

- The soak itself did not run on this VM: 1 vCPU and 2 GB, and the soak needs
  16 vCPU. `run.sh tools` was not run either.
- The trap of ADR 0001 (a `50-cloud-init.conf` that allows passwords) was not
  on this image: a new Hetzner Ubuntu 24.04 VM with no user data has no
  drop-in at all. It is reproduced only in Molecule.
- The working VM has still seen only `--check`.
