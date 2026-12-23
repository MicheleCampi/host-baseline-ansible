# First run on a real machine

Goal: see what the baseline WOULD change, without changing anything. This
runbook runs Ansible on the machine itself (`ansible_connection: local`), so
no extra SSH path is opened. Every command is complete: copy and paste.

## 0. Preconditions (read only)

```bash
df -h / && python3 --version && python3 -c "import apt" && echo python3-apt-ok
```

Stop and ask if: less than 1 GB free, Python below 3.12, or
`python3-apt-ok` is not printed. ansible-core 2.22 needs Python 3.13; Ubuntu
24.04 ships 3.12, so this runbook installs 2.21.7, the version CI tests on
Python 3.12.

## 1. Get the code and a private Ansible

```bash
cd ~ && git clone https://github.com/MicheleCampi/host-baseline-ansible.git && cd host-baseline-ansible && python3 -m venv ~/.venvs/hba && ~/.venvs/hba/bin/pip install --quiet --no-cache-dir ansible-core==2.21.7 && ~/.venvs/hba/bin/ansible --version | head -1
```

## 2. Local inventory (git-ignored, never pushed)

```bash
cd ~/host-baseline-ansible && printf 'all:\n  hosts:\n    localhost:\n      ansible_connection: local\n      ssh_hardening_login_user: root\n' > inventory/hosts.yml && cat inventory/hosts.yml
```

## 3. Audit (read only)

```bash
cd ~/host-baseline-ansible && ~/.venvs/hba/bin/ansible-playbook playbooks/audit.yml && ls reports/
```

The report in `reports/` describes the real machine: read it, do not commit
or paste it in public places.

## 4. Check mode (changes nothing)

```bash
cd ~/host-baseline-ansible && ~/.venvs/hba/bin/ansible-playbook playbooks/site.yml --check --diff 2>&1 | tee reports/check-$(date -u +%Y%m%dT%H%MZ).log | tail -40
```

What to look for:

- `Show the keywords sshd would use differently`: on a host already hardened
  as on 2026-11-15 it should say `sshd already uses every wanted value`;
- the diff of `00-hardening.conf`: expected to differ only in the comment
  lines at the top (the file was written by hand);
- `fail2ban`, `unattended_upgrades`: what would be installed or written.

## 5. Real run: not part of this runbook

Only after the check output has been read and a change has been approved,
never while the soak runs (until 2026-12-25 22:00 UTC), and with a second SSH
session open until the run ends and a new login has worked.
