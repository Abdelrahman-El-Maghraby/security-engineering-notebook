# Linux System Maintenance & Audit Tool

> This didn't start as a security tool. It started as 86 lines that ran `apt upgrade` and rebooted my machine. This page is the story of how it became something I'd trust to run on a server — across **three rewrites**.

[![Repository](https://img.shields.io/badge/Source-GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Abdelrahman-El-Maghraby/linux-maintain)
[![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)](https://github.com/Abdelrahman-El-Maghraby/linux-maintain)

## The journey in one line

```text
v1: 86-line apt wrapper  →  v2: 600-line environment-aware maintainer  →  v3: safe-by-default security auditor
        (naive)                    (powerful, but unsafe)                       (reversible + audited + tested)
```

Each rewrite happened because the previous version *failed me in a specific way*. That's the part worth reading.

---

## Stage 1 — The 86-line apt wrapper

The first version did exactly what every beginner's maintenance script does: it ran the commands I was tired of typing, top to bottom.

```bash
sudo apt-get update
sudo apt-get full-upgrade -y
sudo apt-get dist-upgrade -y
# ...detect arch, install kernel, autoremove, update-grub...
sudo reboot          # <- the line that taught me the most
```

**What was wrong with it (everything that matters):**

* **No error handling.** No `set -e`, no checks. If `apt update` failed on a bad mirror, the script happily kept going and "upgraded" nothing — silently.
* **It rebooted my machine with no confirmation.** `sudo reboot` was hardcoded as the last line. Run it over SSH at the wrong moment and you've just kicked yourself off the box.
* **Blind driver installs.** It installed a specific Realtek Wi-Fi driver and VMware tools whether or not the hardware was actually there.
* **No record of what it did.** No logs, no backups. If something broke, I had no idea what changed.

The day it bit me, I ran it over SSH on a box I actually cared about, and the hardcoded `sudo reboot` cut the session out from under me — no prompt, no warning, just a dead connection. I sat there waiting on a machine that wasn't coming back, with no log to tell me whether the upgrade had finished or left `dpkg` half-configured. That was the lesson: a script that makes irreversible changes and then reboots, while keeping no record of what it did, isn't a convenience. It's a way to brick a machine politely.

**The lesson that forced Stage 2:** a maintenance script that can't tell the difference between *my laptop*, *a VM*, and *a server* — and reboots all of them blindly — is more dangerous than doing nothing.

---

## Stage 2 — The "Final Edition": making it environment-aware

The second rewrite (~600 lines) stopped being a list of commands and became a *program*. The header even called it the "Universal A+ Maintenance & Auto-Driver — Final Edition." (Spoiler: it wasn't final.)

**What changed:**

* **It refused to fail silently** — `set -euo pipefail`, plus a full per-run log written to `/var/log` via `tee`, so every run left a paper trail.
* **It learned where it was running.** Using `systemd-detect-virt` (with a `/proc/version` fallback for WSL/Hyper-V), it now branched for **bare-metal vs. VM vs. WSL** — installing GPU drivers and CPU microcode *only* on bare metal, VM tools *only* in a VM.
* **It stopped trusting the network blindly** — a `smart_mirror_auto_repair` routine and an apt update with retry/fallback, after backing up `sources.list` non-destructively.
* **It got reversible-ish** — a `backup_file` helper copied important files before touching them.
* **The reboot became a question, not a command:**

```bash
read -rp "Reboot now to apply kernel/driver changes? (y/N): " REBOOT_ANS
[[ "${REBOOT_ANS,,}" =~ ^y ]] && shutdown -r now || echo "Reboot skipped."
```

I added the environment detection after the script tried to install GPU drivers and CPU microcode inside a VM that had neither — and would just as happily try to load VM tools on bare metal. On the wrong target that's noise at best and a broken package state at worst. The fix wasn't more packages, it was teaching the script to ask *where am I running* — `systemd-detect-virt`, with a `/proc/version` fallback for WSL and Hyper-V — before it touched any hardware-specific work, and branch on the answer. A maintenance tool that can't tell a laptop from a VM from a server has no business making hardware decisions on any of them.

**The lesson that forced Stage 3:** this version was *powerful* — but "powerful" and "safe" aren't the same thing. It still made changes you couldn't preview, it had no way to roll back a bad upgrade, and **nothing tested that any of it actually worked.** A tool you can't preview and can't prove is a tool you can't trust on a machine that matters.

---

## Stage 3 — Safe-by-default, and a security tool in its own right

The current version (on GitHub) is a different philosophy: **boring and reversible first, clever second.** This is where it stopped being "my maintenance script" and became something defensible in an interview.

**Safety became the default, not an option:**

| Principle | How |
| --- | --- |
| Fail fast *and* clean | `set -Eeuo pipefail` **plus an `ERR` trap** that reports where it died |
| See before you do | a real `--dry-run` that previews every action and changes nothing |
| Always reversible | timestamped **per-file backups** + pre-upgrade **Timeshift/snapper snapshots** |
| Prove it works | an automated **test suite of 80+ assertions** |
| No surprises | every high-risk operation gated behind an explicit opt-in flag |

**And it grew a second job — defensive security audit:**

* SUID/SGID and world-writable file detection (privilege-escalation footholds)
* SSH configuration posture checks
* a live attack-surface summary: what's *listening*, what *failed*
* optional Discord/Telegram **webhook alerts** so an unattended run can tell you it finished — or broke

This is also where the tool started reflecting how I think as an attacker. The audit half — hunting SUID/SGID and world-writable files, reading the SSH config for weak posture, mapping what's listening and what failed — is the exact enumeration I run in the first ten minutes inside a compromised box, looking for the next pivot. Writing the defender's checklist made me faster at the attacker's, because now I know what a clean baseline looks like and precisely where people leave the gaps.

---

## What three rewrites taught me

At v1, I thought good code was code that did the job: if it ran the commands and the machine came back up, it worked. By v3 I'd inverted that completely. Good code assumes it *will* fail, and makes that failure loud and reversible — `set -Eeuo pipefail` with an `ERR` trap so it dies where it breaks instead of limping on (the `-E` is what makes the trap fire inside functions, which the earlier versions silently got wrong), a real `--dry-run` so nothing happens that I haven't previewed, and snapshots plus per-file backups so every change has an undo. That shift — reversible and previewable first, clever second — is the same instinct I bring to a target now: map the blast radius before you pull the trigger, and never make a change you can't walk back.

---

## Questions reviewers ask

### 1. Which SUID binaries are the most dangerous, and how do you tell a normal one from a suspicious one?

A SUID binary runs with its owner's privileges, usually root. It becomes a privilege-escalation path when the program can be made to do something its author never intended: spawn a shell, run a command, or read or write an arbitrary file. [GTFOBins](https://gtfobins.github.io/) catalogues these. The classic examples, if they ever carry the SUID bit:

| Binary | Why it's dangerous with SUID |
|---|---|
| `bash`, `sh` | `bash -p` keeps the elevated effective UID, which gives an instant root shell |
| `find` | `find . -exec /bin/sh -p \;` runs a shell as the owner |
| `vim`, `less`, `more` | Shell escapes (`:!sh`, `!sh`) and arbitrary file read or write |
| `python`, `perl` | Reset the UID and `exec` a shell in one line |
| `cp`, `tar`, `env` | Overwrite `/etc/passwd` or `sudoers`, or run a program with the inherited privileges |

On a clean Debian or Ubuntu system none of these are SUID. Normal SUID binaries are a short, well-known list: `passwd`, `su`, `sudo`, `mount`, `umount`, `chsh`, `newgrp`, `gpasswd`, plus a few helpers such as `pkexec` and `dbus-daemon-launch-helper`.

**Telling normal from suspicious** comes down to four questions:

1. **Location.** SUID or SGID in `/tmp`, `/var/tmp`, `/dev/shm`, `/home`, `/root`, `/srv`, `/mnt` or `/media` is almost never legitimate. `--audit-perms` flags these automatically.
2. **Ownership.** Does a package own the file (`dpkg -S /path`), and does it still match the packaged checksum (`dpkg --verify`, `debsums -c`)? An unowned or modified SUID binary is a red flag.
3. **Baseline.** Compare the full SUID/SGID list with a known-good install of the same release. `--audit-perms` writes the complete list to the report, so two runs can be diffed.
4. **Context.** A recent modification time, an owner that isn't root, or a binary that appears on GTFOBins deserves immediate review.

What the tool does today: it lists every SUID/SGID file under the standard system paths (`-xdev`, one filesystem each), flags those in unusual writable locations, and reports world-writable files and world-writable directories that lack the sticky bit. Package-ownership verification and GTFOBins matching are the natural next additions.

### 2. Why `--dry-run` and backups, and which SSH setting is most likely to lock you out of a server?

On a production server a maintenance mistake isn't a bug report. It's an outage, and sometimes it costs you your only way back in. So the tool is designed around three rules:

- **Preview first.** `--dry-run` prints every command and changes nothing. Aggressive repairs are opt-in flags you can rehearse before running them for real.
- **Every change has an undo.** Each file is backed up to `<file>.bak_<timestamp>` before it's touched. `--backup-etc` archives `/etc` first, and `--snapshot` is fail-closed: if no snapshot tool works, the run stops **before** any package change.
- **Stop at the first failure.** `set -Eeuo pipefail` with an `ERR` trap stops at the exact failing line instead of continuing on a half-changed system, and the alert hook reports it.

**The SSH settings that cause lockouts:**

| Change | How it locks you out |
|---|---|
| `PasswordAuthentication no` | Applied before a working key is in `authorized_keys`, or while that file has the wrong ownership or permissions (`StrictModes`) |
| `PermitRootLogin no` | Applied when root is the only account that can log in or use `sudo` |
| New `Port` | sshd moves to a port that the firewall (`ufw`, `nftables`, a cloud security group) still blocks |
| `AllowUsers` / `AllowGroups` | A typo or a missing group silently excludes every administrator |
| Any syntax error | `sshd` fails to start on the next restart |

The safe procedure: validate with `sshd -t`, then **reload** instead of restarting so existing sessions survive. Test a new login from a second terminal while the first session stays open, and keep console or out-of-band access available.

That risk is exactly why this tool **audits SSH but never edits `sshd_config`**. It reports `PermitRootLogin yes`, `PermitEmptyPasswords yes` and password authentication, and leaves the change to an administrator holding an open session.

**Known limitation and planned fix:** the audit reads the last value of each directive in `/etc/ssh/sshd_config`. OpenSSH uses the first value it reads, and many Debian and Ubuntu installs set values in `/etc/ssh/sshd_config.d/*.conf` drop-in files. The planned fix is to read the effective configuration from `sshd -T`, which resolves both.

---

🔗 **Current version, full docs, and tests:** [github.com/Abdelrahman-El-Maghraby/linux-maintain](https://github.com/Abdelrahman-El-Maghraby/linux-maintain)
