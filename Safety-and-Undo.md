# Safety and Undo

MintCare explains each change before it makes it, and reverses it where it can.

## How changes are made

- MintCare runs as you. Only the change itself needs administrator rights, and those changes go through one password prompt per batch (`pkexec`).
- Tweaks write only files that MintCare owns. Their names contain `mintcare`, for example `/etc/sysctl.d/99-mintcare-*.conf` and `/etc/systemd/*.conf.d/99-mintcare*.conf`.
- Before a kernel setting changes, MintCare saves its previous value in `/var/lib/mintcare/`. Reverting the tweak restores that value. The same applies to the disk I/O scheduler. MintCare also backs up `/etc/gamemode.ini` and the GRUB configuration before it changes them.
- A tweak counts as applied only if every command in it succeeded. MintCare records this with a marker in `/var/lib/mintcare/applied/`.
- A setting that is already active on your system, such as BBR set by something else, shows as already active and is left alone.

## Safety snapshots

Before repairs, optimisations, boot-service changes and Undo, MintCare can take a Timeshift snapshot first. It does not take another one if it made one in the last 30 minutes.

On the Maintenance page, choose **Ask me** (the default), **Always take a snapshot** or **Never**. Snapshots need Timeshift; see [Install](Install). **Take snapshot now** makes one at once.

## Undo

On the Maintenance page, **Undo…** lists everything MintCare changed that can still be reverted. You choose which of these to keep:

- the optimisations (tweaks) it applied,
- the boot services it disabled,
- the startup apps it switched off, and
- the Flatpak permissions it changed, which go back to their defaults.

If nothing is left to revert, Undo says so.

## Undo for packages

The **Packages** page keeps the apt history. Its **Undo** shows which packages would be removed before it removes anything.

## Undo for files

- A restore from a backup keeps each file it would replace beside it, as `NAME.before-restore`.
- A restore from a Timeshift snapshot, on the Disk space page, keeps the current file as `NAME.~1~`.
- Deleted files go to the Trash, so they can be restored.

## Where MintCare keeps its records

| What | Where |
|---|---|
| Settings | `~/.config/mintcare/settings.json`. Only your account can read it, because it can hold a backup repository address |
| History of every change | `~/.local/state/mintcare/history.jsonl` |
| Change records for Undo | `~/.local/state/mintcare/changes.json` |
| Last check-up | `~/.local/state/mintcare/last-maintenance.json` |
| Saved values, applied markers and copies of replaced system files | `/var/lib/mintcare/` |
| Quarantined malware (readable by root only) | `/var/lib/mintcare/quarantine/` |

The scheduled jobs are systemd user timers: `mintcare-maintenance` runs the check-up, `mintcare-alerts` runs the threshold alerts, and `mintcare-backup` runs the backup.

## Before you remove MintCare

Run **Undo…** first. Tweaks are only reverted from inside MintCare, so removing the package does not undo them. See [Install](Install).
