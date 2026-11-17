# Features

| Diagnose & Fix | Optimise | Clean |
|---|---|---|
| ![Diagnose & Fix](https://raw.githubusercontent.com/FireFoxx150/MintCare/main/docs/screenshots/diagnose.png) | ![Optimise](https://raw.githubusercontent.com/FireFoxx150/MintCare/main/docs/screenshots/optimise.png) | ![Clean](https://raw.githubusercontent.com/FireFoxx150/MintCare/main/docs/screenshots/clean.png) |

## Pages

| Page | What it does |
|---|---|
| **Dashboard** | Update banner, backup reminder, health-score trend, live CPU / RAM / disk ring gauges, live performance and network charts, health score, system details, one-click *Fix all / Recommended tweaks / Quick clean* |
| **Diagnose & Fix** | 44 checks with a Fix button where a safe fix exists; click any check to see the command behind it and its live output (copy it or open it in a terminal) |
| **Optimise** | 4 one-click profiles (Everyday desktop, Gaming, Laptop battery, Developer) and 29 toggleable tweaks; switching one off reverts it |
| **Disk space** | Clickable treemap of any folder (or the whole system) with the largest files, a content-based duplicate finder (BLAKE2, oldest copy kept) and Timeshift snapshot clean-up. Files go to the Trash; an Old files tab lists big files untouched for 3 months in any folder you choose, with the space used by each type; restore single files from a Timeshift snapshot (the current one is kept as NAME.~1~) |
| **Software & updates** | MintCare self-update from GitHub (SHA-256 verified); APT source health — never downloaded, wrong Ubuntu series, duplicates, missing keys, apt test run — with disable/enable for third-party sources |
| **Packages** | Largest packages, what you installed, held packages; apt history with *Undo*; kernel manager; mirror speed test and switch (backed up); Mint upgrade check with a readiness list; the upgrade checklist covers disk space, snapshot, updates, PPAs, held and half-installed packages, DKMS drivers and power |
| **Flatpak apps** | Every Flatpak with size, origin and a sandbox rating; Flatseal-style switches (network, home, whole filesystem, Downloads, devices, sound, X11) via per-user overrides; update, repair, uninstall |
| **Clean** | Measures and removes junk |
| **Processes** | Live CPU/RAM list, *What is this?* (with the owning package), end or force-end, and *Lower priority* for your own programs (*Restore priority* asks for your password) |
| **Hardware** | Firmware updates via fwupd/LVFS; SMART health per drive (NVMe wear/spare/errors, HDD reallocated/pending/CRC), live temperature tiles, CPU/GPU throttling, full `smartctl -x` report and buttons for short and long self-tests; error counters tracked over time, with a warning when they grow |
| **Security** | Every listening service, whether other computers can reach it, firewall state and rules (admin), program identification, and *Turn off* for risky services (SSH, Samba, RDP, databases…); login audit (failed logins, SSH settings, AppArmor, auto-login, screen lock), disk encryption and auditd checks, and a read-only Lynis hardening audit whose WARN labels flag findings that might break something if changed; ClamAV and rkhunter scans with quarantine; unknown listeners explained (program, package, service) with a keep-or-turn-off suggestion; connections right now per program; devices on your network from the neighbour table, with new ones flagged; real-time protection with decoy files and ClamAV checks of downloads (both optional) |
| **Troubleshoot** | Sound, network and Wi-Fi (with an internet speed test), printers, Bluetooth, crash reports and maintenance tasks, each with one-click fixes |
| **Boot & Startup** | Boot timeline (firmware/loader/kernel/services), boot-time history, slowest units with *blocks boot* markers and Disable/Enable for known-safe services, startup-app switches; delay startup apps (10 s, 30 s, 1 min) so the desktop is ready sooner |
| **Backup** | rsync snapshots of chosen folders to another drive (unchanged files hard-linked), schedule, keep N or daily/weekly/monthly copies, check against the originals by checksum; export/import MintCare settings to move to another PC; restore files, folders or a whole snapshot, keeping anything replaced as NAME.before-restore |
| **Maintenance** | Scheduled check-up (systemd user timer, daily/weekly/monthly) with optional safe cleaning and a desktop notification when something needs attention; safety-snapshot preference (ask / always / never); *Undo all* for every MintCare change; a persistent history timeline; threshold alerts every 15 minutes for a full disk, a low battery or a hot processor or drive |
| **Activity log** | Full output of every command that ran |

## Interface

- **Themes:** Dark (default), Light, High contrast, or follow the system. Choose in the header menu (☰).
- **Experience level:** Beginner (essentials and recommended tweaks only), Intermediate or Advanced.
- **Search (Ctrl+F):** finds pages, checks, tweaks, profiles, cleaners and settings, and jumps to the row.
- **Responsive:** the layout reflows down to about 760 px wide; the sidebar collapses to icons.
- **Tray icon:** an optional XApp status icon with check-up and quick clean; it can start in the tray at login.
- **Health report:** export as PDF or HTML, with personal details removed by default.
- **Languages:** English, Spanish, French, German, Portuguese and Italian. The app follows your system language. To add one, see `po/README.md` in the repository.
- **Reduced motion:** gauges stop animating when animations are turned off in System Settings.
- **Keyboard:** Ctrl+1…9 jump to sidebar pages, Ctrl+Page Up/Down step through them, F5 refreshes the page, Ctrl+E exports a report, and Ctrl+? lists every shortcut. Switches, gauges and charts have names and live values for screen readers, and the disk-space map works with the arrow keys.

## Checks, tweaks and cleaner

### Diagnostics

- **Network:** internet, DNS, **TCP BBR + fq qdisc**, hostname in /etc/hosts.
- **Packages:** interrupted dpkg, broken deps, pending updates, reboot/kernel mismatch, kernel count, leftover configs.
- **Storage:** disk and /boot space, SSD TRIM, journal size, Timeshift schedule.
- **Memory:** swap/zram, RAM use.
- **Hardware:** CPU microcode, NVIDIA driver (nouveau / none), TLP vs power-profiles-daemon.
- **Security:** UFW, home folder permissions.
- **System:** NTP sync, failed system/user services, disk SMART health, temperatures and throttling, boot time, errors since boot (ignoring sudo password noise), Bluetooth SAP plugin errors, unused ecryptfs login module, inotify limit.

### Tweaks

- BBR, network stack tuning, encrypted DNS, zram, low swappiness, writeback tuning, SSD TRIM timer, journal cap, Mint auto-removal of old kernels, faster shutdown, skip wait-online, UFW firewall, automatic updates, microcode, vm.max_map_count for gaming, inotify for IDEs, Nala, essential tools, TLP conflict fix.
- **Gaming:** vm.max_map_count, GameMode (+ group fix), GameMode performance profile, MangoHud + GOverlay, Steam (Flatpak) with controller rules, ProtonUp-Qt.
- **Laptop:** TLP conflict fix, 80% charge limit, power saver on battery, PCIe ASPM.
- **Storage:** per-drive I/O scheduler (none / mq-deadline / BFQ).
- **Boot:** shorter GRUB menu and 5 s instead of 30 s after a crash (drop-in, grub.cfg backed up).
- **Desktop (your account, no password):** turn off Cinnamon effects and animations; full-screen games skip the compositor.

### Cleaner

APT cache, old kernels and orphans, leftover configs, journal older than 7 days, rotated logs, crash reports, unused Flatpak runtimes, per-browser caches (Firefox, Brave, Chrome, Chromium, Vivaldi, Edge, Opera, LibreWolf; skipped while the browser is open), thumbnails, stale ~/.cache files, recent-files list and broken links or launchers (both off by default), developer caches (opt-in), data left by removed Flatpak apps and removed apt apps (opt-in), unused Cinnamon add-ons (opt-in, moved to the Trash), and the Trash (opt-in).
