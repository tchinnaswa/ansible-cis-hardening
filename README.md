# ansible-cis-hardening 🛡️

**Check-first, rollback-safe CIS benchmark hardening for RHEL/OEL and Ubuntu — built for fleets, not single boxes.**

[![CI](https://github.com/YOUR-HANDLE/ansible-cis-hardening/actions/workflows/ci.yml/badge.svg)](https://github.com/YOUR-HANDLE/ansible-cis-hardening/actions)

This role encodes what it takes to harden **700+ production Linux servers** without an outage. Applying CIS controls is the easy part — the hard part is doing it across a mixed RHEL/OEL/Ubuntu fleet, spanning prod/dev/DR, *without* locking yourself out of every machine at once. That operational discipline is the whole point of this repo.

> The hardening logic here is reconstructed and generic. It reflects methods and lessons from real fleet-scale work — no employer or client data is included.

## The core idea: never apply a control you can't undo or preview

Three guarantees are baked into the role:

1. **Audit-first.** Run in `cis_audit_only=true` (or Ansible `--check --diff`) to see exactly what *would* change on every host — zero state modified — before you enforce anything.
2. **Every control is a toggle.** Nothing is all-or-nothing. Enable a section, a single tag (e.g. `--tags ssh`), or a single sysctl. Risky controls (IP forwarding, disabling SSH password auth) default to *safe* and must be opted into per environment.
3. **SSH can't lock you out.** The SSH drop-in is validated with `sshd -t` *before* it's written, the service is **reloaded not restarted** (existing sessions survive), and a preflight guard *refuses to run* if you try to disable password auth on a host with no SSH keys staged.

## What it hardens

| CIS area | Controls | Tag |
|---|---|---|
| Filesystem & modules (1.x) | disable unused FS modules, warning banners | `filesystem` |
| Services (2.x) | remove telnet, rsh, tftp, ypbind, talk … | `services` |
| Network (3.x) | ~13 sysctl controls: syncookies, rp_filter, redirects, martians | `network` |
| Logging & audit (4.x) | auditd install, rotation, space policy | `audit` |
| Access & auth (5.x) | SSH hardening, password aging, idle TMOUT | `ssh` |
| Maintenance (6.x) | passwd/shadow/cron permissions & ownership | `permissions` |

## Fleet rollout, the way it's actually done

```bash
# 0. Install collection deps
ansible-galaxy collection install -r requirements.yml

# 1. See what would change — nothing is touched
ansible-playbook playbooks/harden.yml --check --diff
#    …or the role's own audit mode:
ansible-playbook playbooks/harden.yml -e cis_audit_only=true

# 2. Score compliance BEFORE (OpenSCAP)
ansible-playbook playbooks/compliance_scan.yml -e scan_phase=before

# 3. Enforce — rolled out in waves (serial), halts if a wave fails
ansible-playbook playbooks/harden.yml

# 4. Score compliance AFTER and compare the HTML reports
ansible-playbook playbooks/compliance_scan.yml -e scan_phase=after
```

The playbook uses `serial: 10-20%` and `max_fail_percentage: 15`, so a bad change hits one wave — not all 700 hosts — and the run stops before it spreads. That single pattern is the difference between a controlled rollout and a fleet-wide incident.

## Environment-aware by design

Role defaults stay conservative; environments layer on top via `group_vars`:

- **production** → CIS Level 2, root SSH login off, small 10% waves
- **development** → Level 1, X11 allowed for GUI debugging, 50% waves
- **routers / container hosts** → `cis_net_ip_forward: true` (an override, never a default)

See `inventories/sample/` for the full pattern.

## Tested, not just written

- **Molecule** scenario converges the role in RHEL 9 and Ubuntu 22.04 containers and asserts **idempotence** — a second run must report **0 changed**. A role that isn't idempotent can't be trusted to run unattended.
- **CI** runs `yamllint`, `ansible-lint` (production profile), and syntax checks on every push.

```bash
pip install molecule molecule-plugins[docker] ansible-lint
cd roles/cis_hardening
molecule test
```

## Why this matters (the story behind it)

Across a 700+ server estate I moved CIS compliance from roughly **65% to 95%** using automation like this — Ansible for enforcement, OpenSCAP for scoring, and Foreman for scheduled fleet execution. The scores are the headline; the *reason* it was safe to do at that scale is everything in this repo: audit-first, toggles, `sshd -t` validation, reload-not-restart, and waved rollout.

## Repo layout

```
ansible-cis-hardening/
├── playbooks/
│   ├── harden.yml            # waved rollout + completion marker
│   └── compliance_scan.yml   # OpenSCAP before/after scoring
├── roles/cis_hardening/
│   ├── defaults/main.yml     # every control, safe defaults
│   ├── tasks/                # preflight + one file per CIS section
│   ├── handlers/main.yml     # reload sshd (not restart), restart auditd
│   ├── templates/            # validated sshd drop-in
│   └── molecule/default/     # idempotence + verify tests
├── inventories/sample/       # prod/dev/DR split with group_vars
└── .github/workflows/ci.yml
```

## License

MIT
