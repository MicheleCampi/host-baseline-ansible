# ADR 0001: one tested baseline instead of hardening each host by hand

Status: proposed (2026-12-23). Decides: Michele Campi.

## Context

Two hosts were hardened by hand, each its own way:

- the working VM, on 2026-11-15: `/etc/ssh/sshd_config.d/00-hardening.conf`
  (PasswordAuthentication no, KbdInteractiveAuthentication no,
  PermitRootLogin prohibit-password, X11Forwarding no, MaxAuthTries 3) and a
  fail2ban sshd jail (systemd backend, maxretry 5, findtime 10m, bantime 1h).
  Ansible was considered then and postponed ("one personal VM");
- the soak host, by cloud-init: `/etc/ssh/sshd_config.d/90-soak.conf`
  (PasswordAuthentication no, PermitRootLogin prohibit-password), daily
  unattended upgrades without reboot, no fail2ban.

Two hosts, two standards, no test of either. The second one also has a
latent defect: sshd keeps the FIRST value it reads for each keyword, and the
drop-ins are read in lexical order, so `90-soak.conf` loses to any
`50-cloud-init.conf` that says `PasswordAuthentication yes`. Whether that
file exists on the soak host is not known; it is checked after the soak ends
(read-only `sshd -T`), never during it.

## Decision

One Ansible baseline, three small roles, to be applied the same way on every host:

1. **Drop-in named `00-`**, so it is read first and wins. Proved in Molecule
   on a host built with the trap (a `50-cloud-init.conf` that says yes and a
   `90-` file that says no): before the role a password login succeeds, after
   it the same login is refused.
2. **Validate before load, reload never restart.** `sshd -t -f` on the new
   file before it is moved in place, `sshd -t` on the whole configuration
   after, `rescue` to the previous file if it fails, then `systemctl reload`
   (SIGHUP keeps open sessions; proved by the unchanged sshd PID).
3. **Lockout guard before any change.** The run stops unless the login user
   has a public key in `authorized_keys`, root is not locked out by
   `PermitRootLogin no`, and `sshd_config` really includes the drop-in
   directory. Proved by running the role for a user without keys.
4. **Proof from the daemon, not from the file.** After the run the role reads
   `sshd -T` and fails if any wanted value is not the effective one. A file
   on disk is not evidence that sshd uses it. In `--check` the same
   comparison prints what would change.
5. **`--check` first on every real host**, tested in CI on an unconverged
   host. The test found three things that would have broken a first
   `--check` on a real machine: the apt module needs `python3-apt` in check
   mode (now a clear early stop); a service that is not installed yet cannot
   be started or reloaded in check mode (task and handler now skip); apt
   lists are not refreshed in check mode.
6. **fail2ban counts, not only runs.** The test makes three failed logins and
   requires `Total failed: 3`. Values stay moderate (5 tries, 10 minutes,
   1 hour) because the admin's IP is mobile and cannot be allow-listed; key
   logins never count as failures. While writing the test, a jail that showed
   0 failures turned out to be fail2ban's `ignoreself` (the host never bans
   its own addresses), not a broken journal match: the test turns
   `ignoreself` off, real hosts keep it on.
7. **Updates without surprises.** Daily security upgrades, never an
   automatic reboot, and the container runtime (docker.io / docker-ce,
   containerd, runc) held back: its upgrade restarts the Docker daemon and
   with it every kind node on the host. It is upgraded by hand, at a chosen
   time.

## Alternatives considered

- **Keep hand edits plus notes.** Cheapest, but two hosts already diverged
  and nothing detects drift. Rejected.
- **cloud-init only.** Fine at creation, blind afterwards: it does not
  report drift and cannot be re-run safely on a living host. Kept for the
  first boot of short-lived hosts; the baseline runs after it.
- **A large community role (for example devsec.hardening's ssh role).** The
  enterprise reference, but it sets dozens of keywords (ciphers, MACs,
  KexAlgorithms, AllowTcpForwarding...) on a VM used daily for port
  forwards and kind; each one is a lockout or a broken workflow to explain.
  Rejected for now: five keywords, each one explainable.
- **A firewall role now.** Not while the working VM is the only path to the
  soak host; later, with console access ready as the fallback.

## Consequences

- The first run on the working VM is `--check --diff` only (runbook); a real
  run needs Michele's explicit go-ahead, a second SSH session open, and is not
  done while the soak runs (it ends 2026-12-25 22:00 UTC).
- A new host gets the same baseline with one inventory line.
- Rollback of a real run: `rm /etc/ssh/sshd_config.d/00-hardening.conf &&
  systemctl reload ssh`; `rm /etc/fail2ban/jail.d/sshd.local && systemctl
  reload fail2ban`; `rm /etc/apt/apt.conf.d/52host-baseline`.
