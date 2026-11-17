# Safety

## How changes are made safely

- Everything runs unprivileged except the actual change, which goes through a **single pkexec prompt per batch**.
- Tweaks write only MintCare-owned drop-ins (`/etc/sysctl.d/99-mintcare-*.conf`, `/etc/systemd/*.conf.d/99-mintcare*.conf`, …). sysctl tweaks save the previous values to `/var/lib/mintcare/` and restore them on revert.
- A tweak is marked applied (`/var/lib/mintcare/applied/<id>`) only if every command in it succeeded.
- Settings that are already active on your system (for example BBR set by something else) show as *already active* and are left alone.

## Safety net

- **Safety snapshots:** before repairs, optimisations, boot-service changes and Undo, MintCare can take a Timeshift snapshot first. It won't take another if one was made in the last 30 minutes.
- **Undo all:** reverts any MintCare optimisation, re-enables boot services it disabled, restores startup apps and resets Flatpak permissions it changed. You pick what to keep.
- **History:** every change is appended to `~/.local/state/mintcare/history.jsonl`.
- Settings live in `~/.config/mintcare/settings.json`.
