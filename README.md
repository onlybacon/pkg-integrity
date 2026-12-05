# pkg-integrity

A weekly integrity check for **Arch Linux** that emails you only when something looks wrong:

1. **Changed package files:** every file installed by pacman is checked against its package's SHA-256 checksum, size, permissions, owner and modification time.
2. **New files no package owns** in `/usr`, `/etc`, `/opt`, `/boot` and `/srv` (for example a program dropped into `/usr/bin`, or anything new in `/usr/local`).
3. **New risky permissions:** any new set-UID or set-GID program, world-writable file, or world-writable folder without the sticky bit.

Checks 2 and 3 compare against a baseline you approve, so you're only told about what's *new*.

## Why this script exists

I wanted to know if anything had tampered with my system files: a rootkit replacing a system program, a trojan dropped into `/usr/bin`, or something quietly making itself set-UID root. The usual tools didn't fit:

- **rkhunter** is noisy and relies on its own signature lists.
- **AIDE** isn't in Arch's official repositories (AUR only).

pacman already knows the correct checksum of every file it installed, and `paccheck` (from the official `pacutils` package) can verify them all. This script builds on that and adds the two things pacman can't see: files no package owns, and new dangerous permissions. It runs once a week at low priority and stays silent unless something is flagged.

## Requirements

- **Arch Linux** (or an Arch-based distribution) with **systemd**
- **pacutils** for `paccheck`: `sudo pacman -S pacutils`
- A **`mail` command** that works for root, e.g. **s-nail** with **msmtp** set up for your email provider, if you want emailed reports. Without it, reports are still saved to `/var/log/pkg-integrity/`.

## Setup

**1. Install**

```bash
sudo install -Dm 755 pkg-integrity /usr/local/sbin/pkg-integrity
sudo install -Dm 644 systemd/pkg-integrity.service systemd/pkg-integrity.timer -t /etc/systemd/system/
sudo install -Dm 644 examples/pkg-integrity.conf /etc/pkg-integrity/pkg-integrity.conf
sudo install -Dm 644 examples/ignore             /etc/pkg-integrity/ignore
sudo install -Dm 644 examples/mailto             /etc/pkg-integrity/mailto
```

**2. Settings**
- Put your email address in `/etc/pkg-integrity/mailto` (one line). If that file doesn't exist and you use maldet, its `email_addr` is used instead.
- Add any extra drives to `PERM_ROOTS` in `/etc/pkg-integrity/pkg-integrity.conf`.

**3. First run** (records the baselines; takes a few minutes):

```bash
sudo pkg-integrity --no-mail
```

The first run records today's unowned files and permissions as the baseline. Look over the package-file results it prints: most systems show a few harmless changes (see Maintenance). Run it again to make sure it ends `clean`, or that only expected items remain.

**4. Turn on the weekly timer** (Wednesdays 4:00 AM; change `OnCalendar=` in the timer if you like):

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now pkg-integrity.timer
```

## Usage

| Command (as root) | What it does |
| --- | --- |
| `pkg-integrity` | Run all checks, save a report, email if anything is flagged |
| `pkg-integrity --no-mail` | Same, but print the results instead of emailing |
| `pkg-integrity --accept-unowned` | Accept today's unowned files as the new baseline |
| `pkg-integrity --accept-perms` | Accept today's SUID / world-writable list as the new baseline |
| `pkg-integrity --help` | Show the built-in help |

Reports: `/var/log/pkg-integrity/YYYY-MM-DD.txt` (the last 12 are kept).

## Reading a report

| Report line | Usually means | What to do |
| --- | --- | --- |
| `… sha256 digest mismatch` on a program or library | **A package file was modified.** Possible tampering, or a disk error. | Reinstall the package (`sudo pacman -S <pkg>`); if it comes back, investigate. Find the package with `pacman -Qo <file>` |
| Modification time or permission changed | Often harmless (a tool touched the file) | Check which package owns it; reinstall if unsure |
| `new unowned file: …` | Something added a file pacman doesn't know about | If you put it there (your own script, a manual install), accept it with `--accept-unowned` |
| `new suid/sgid …` | A new program that runs with its owner's rights | Expected after installing some packages; a new SUID file outside `/usr`, or in a temp folder, needs a close look |
| `new world-writable …` | Anyone on the system can change this file or folder | Fix with `chmod o-w <path>` unless it's meant to be shared |

## Maintenance

- **After installing software by hand or changing permissions yourself,** the next report will list them. Once you've checked them, run `--accept-unowned` or `--accept-perms`.
- **Harmless hits that come back every week:** add a narrow regex to `/etc/pkg-integrity/ignore`. Keep them narrow, so the same kind of change in a different file is still reported.
- **Edited config files in `/etc` are not flagged:** paccheck skips files pacman marks as "backup" (user-editable) files.
- **Changed your email password?** Many providers cancel app passwords when you change your main password; update your mail setup, then test with `echo test | sudo mail -s test you@example.com`.
- **Updating the script:** replace `/usr/local/sbin/pkg-integrity`; baselines in `/var/lib/pkg-integrity` and settings in `/etc/pkg-integrity` are kept.

## Troubleshooting

- **"paccheck not found":** `sudo pacman -S pacutils`.
- **No email, but the journal says items were flagged:** check `/etc/pkg-integrity/mailto` and that `mail` works for root. The report is still in `/var/log/pkg-integrity/`.
- **Hundreds of unowned files after a big change** (new desktop environment, a large manual install): review a sample, then `--accept-unowned`.
- **It takes long:** checking every package file reads the whole system. It runs at idle CPU and disk priority, so it shouldn't get in your way.

## Files

| Path | Contents |
| --- | --- |
| `/usr/local/sbin/pkg-integrity` | The script |
| `/etc/pkg-integrity/pkg-integrity.conf` | Optional settings |
| `/etc/pkg-integrity/mailto`, `ignore` | Email address; regexes for harmless hits |
| `/var/lib/pkg-integrity/unowned.baseline`, `perms.baseline` | Approved baselines |
| `/var/log/pkg-integrity/` | Weekly reports |

## About this code

- **Written with Claude**, Anthropic's AI assistant, for my own Arch Linux machine, then tested and used there before being shared.
- **Personal details have been removed:** my usernames, email addresses, passwords and API keys are not in these files. Anything that needs your own details (email address, user name, folders, keys) is a setting you fill in yourself.
- Read the script before running it, as you should with any script from the internet, especially one that runs as root.

## License

GPL-3.0-or-later. See `LICENSE`.
