# Pages guide

This page describes each page in the sidebar, what it shows, and what its buttons change. The Beginner level hides some pages; see [Getting started](Getting-Started). The full list of checks, tweaks and cleaning items is on the [Reference](Reference) page.

## Dashboard

The overview. It shows the health score and its trend, live CPU, RAM and disk gauges, live performance and network charts, system details, and the buttons **Fix all issues**, **Recommended tweaks** and **Quick clean** (see [Getting started](Getting-Started)).

Graphics cards appear when MintCare can read their load. NVIDIA cards are read with `nvidia-smi`, and AMD cards through the kernel's counters. Intel graphics are not read. The first card, the one with the most video memory, shows its load, VRAM use and temperature, with a history chart. Other cards get their own gauges for load and temperature. A row above the cards shows, hides and reorders them. That row is hidden at the Beginner level.

## Diagnose & Fix

The health checks: 44 of them, in seven areas: Network, Packages, Storage, Memory, Hardware, Security and System. Each result has a status:

- **OK**: nothing to do.
- **TIP**: an optional suggestion. It does not lower the score.
- **WARN**: something to look at. Each warning takes 5 points off the score.
- **FAIL**: a problem. Each failure takes 15 points off the score.

Where a safe fix exists, a **Fix** button applies it. The button's kind tells you what it does:

- an administrator command, run after the password prompt,
- a command run as you,
- a tweak from the Optimise page,
- a Mint tool, such as Timeshift or Driver Manager, opened for you,
- another page of MintCare, such as the cleaner.

Click a check to see the command behind its result and the live output. You can copy the output or open it in a terminal. If a check cannot run, it shows a TIP that says "Could not check" with the error.

Tips can be hidden one at a time with **Hide this tip**. Warnings and problems are never hidden.

## Optimise

Four profiles, and a list of individual tweaks. Switching a tweak off reverts it. A tweak that is already active on your system shows as already active and is left alone.

The profiles:

- **Everyday desktop** (`desktop`) applies the eleven base tweaks: BBR, network stack tuning, zram, SSD TRIM, the journal cap, automatic old-kernel removal, faster shutdown, the firewall, microcode updates, the faster boot menu and the disk I/O scheduler.
- **Gaming** (`gaming`) applies the base tweaks, plus the memory-map limit, GameMode, the GameMode performance profile, MangoHud, Steam with Proton, ProtonUp-Qt and full-screen games skipping the compositor.
- **Laptop battery** (`laptop`) applies the base tweaks, plus the TLP conflict fix, the battery charge limit, power saver on battery, PCIe power saving and smoother disk writeback.
- **Developer** (`developer`) applies the base tweaks, plus larger file-watcher limits, Nala and the essential build tools.

There are 31 individual tweaks in nine groups: Network, Memory, Storage, Boot & Services, Security, Gaming, Desktop, Developer and Laptop. The Reference page says what each one changes. At the Intermediate level, the most technical ones are hidden.

Some tweaks install software. The firewall, microcode updates, GameMode and the developer tools install packages with apt. Steam and ProtonUp-Qt install from Flathub.

## Clean

Measures junk, shows how much each item would free, and removes the items you tick. Each item starts ticked or unticked according to its default. The [Reference](Reference) page lists them.

- Items marked "moved to the Trash" can be restored from the Trash.
- Browser caches are skipped while that browser is open.
- **Empty Trash** is permanent.
- Items that need administrator rights ask for your password once for the batch.

## Disk space

A clickable map of a folder, or of the whole system, showing the largest files. Other tools on this page:

- **Old files:** lists big files, 10 MB or more, that have not been opened or changed for 90 days. It looks in Downloads, or in any folder you choose. It shows the space used by each type of file: video, image, audio, archive, disk and other.
- **Duplicates:** finds identical files by content (BLAKE2 hashes) and keeps the oldest copy in each group.
- **Snapshots:** lists Timeshift snapshots, cleans up old ones, and restores single files from a snapshot. The file that a restore would replace is kept as `NAME.~1~`.

Deleted files go to the Trash, so they can be restored.

## Software & updates

- **MintCare updates:** checks GitHub for a newer release, at most every six hours, if the setting is on. A download is checked against the signed `SHA256SUMS` file and its SHA-256 before it is installed.
- **Sources:** checks your APT sources without a password. It looks for sources that have never downloaded, sources built for another Ubuntu release, duplicates and missing signing keys. **Test sources** runs `apt-get update` with administrator rights, and links any errors to the source that caused them. Third-party sources can be disabled and enabled again.

## Packages

- The largest packages, the packages you installed by hand, and held packages, with the reason each one is held.
- **apt history:** lists package operations. **Undo** shows what it would remove, then removes it.
- The kernel manager lists the installed kernels.
- **Mirror speed test:** times the package mirrors for your country and the defaults. Switching mirror rewrites your official sources and keeps a backup of the old ones in `/var/lib/mintcare`.
- **Mint upgrade check:** looks for a newer Linux Mint release and shows a readiness list: disk space, a snapshot, pending updates, PPAs, held and half-installed packages, DKMS drivers and power.

## Flatpak apps

Every Flatpak app, with its size, its origin and a sandbox rating: strong, moderate or weak, based on what the app can reach. The permission switches (network, home folder, the whole filesystem, Downloads, devices, sound and X11) are saved as per-user overrides. They need no password, and **Reset** undoes them. You can also update, repair or uninstall each app.

## Processes

A live list of the programs using the most CPU and RAM. **What is this?** says what a program is and which package owns it. You can end your own programs, or force-end them. You cannot end other users' programs.

- **Lower priority** makes one of your programs less urgent. It needs no password.
- **Restore priority** puts a program back to its earlier priority. It asks for your password.

The list also shows which programs are holding NVIDIA graphics memory.

## Hardware

- **Firmware:** lists the devices fwupd knows, and any firmware updates waiting for them, from the LVFS.
- **Drive health:** a verdict for each drive, from UDisks2. NVMe drives show wear, spare capacity and errors. Hard drives show reallocated, pending and CRC errors. Error counts are recorded once a day, or when they change, and MintCare warns when they grow over 30 days.
- **Self-tests:** starts a short or a long SMART self-test on each drive. A long test reads the whole drive and can take hours. This needs `smartmontools`.
- **Full report:** the complete `smartctl -x` output. This needs `smartmontools`.
- **Temperatures and throttling:** temperature readings, and whether the CPU or GPU is throttling.
- **Battery** (laptops): health, charge cycles and, once the battery has lost capacity over a week or more, a trend line.
- **Memory:** the RAM type and speed, from an administrator read that MintCare saves.
- **Benchmarks:** a sequential read and write test for each drive, and a CPU test that measures SHA-256 speed. The results are kept as history.

## Security

- **Listening services:** every service that accepts connections, with its scope (this PC only, the local network, or other computers), the firewall status and advice. Risky services such as SSH, Samba, RDP and databases can be turned off when they can be reached from the network. That needs administrator rights.
- **Firewall:** the UFW status and its rules. Reading them needs administrator rights.
- **Login audit:** failed password attempts in the last seven days. Repeated SSH failures produce a warning. The audit also covers SSH settings, AppArmor, automatic login and the screen lock.
  - **Harden SSH** (administrator rights) turns off root login, limits password attempts to three, and shortens the login window. Your own logins keep working.
  - **Turn on screen lock** turns on the screen lock.
- **System items:** the Secure Boot state, and the programs that run with their owner's rights (setuid).
- **Malware scan (ClamAV):** **Scan home folder** scans your home folder. Press the button again to cancel. Infected files can be moved to a quarantine folder, `/var/lib/mintcare/quarantine`, which only root can read. **Install ClamAV** installs it and updates its virus database.
- **Rootkit check (rkhunter):** runs `rkhunter --check` and writes its warnings to the Activity log. **Install rkhunter** installs it.
- **Hardening audit (Lynis):** a read-only audit that gives a hardening index, warnings and suggestions. MintCare changes nothing here. Findings that could break something if you change them are marked.
- **Devices on your network:** devices that have recently sent traffic to this PC, from the neighbour table. Nothing is scanned. New devices are flagged, and you can mark a device as known.
- **Connections right now:** the connections to other computers, per program.
- **Real-time protection** (optional, off until you turn it on here):
  - **Decoy files:** three files named "!MintCare decoy … - do not edit.txt" in your Documents folder. Software that encrypts files often reaches them early, because they sort first. If one changes, goes missing or is renamed, MintCare warns you.
  - **Downloads:** each finished download is checked with ClamAV. Nothing is deleted or moved.

## Troubleshoot

Troubleshooters for common problems, each with one-click fixes where one exists. Fixes that touch only your session, such as the volume, the default output, restarting PipeWire or your default printer, run as you. Restarting a service runs as root.

- **Sound:** the output and input devices, the default device, and the fixes for problems found.
- **Network and Wi-Fi:** the interfaces, the Wi-Fi details, latency and DNS timing, and any problems found.
- **Internet speed test:** measures latency, download and upload speeds, using Cloudflare's speed-test servers.
- **Compare DNS servers:** times four public DNS servers, 1.1.1.1, 8.8.8.8, 9.9.9.9 and 208.67.222.222, and lists them fastest first.
- **Printers** and **Bluetooth:** their status and fixes.
- **Crash reports:** recent crash dumps, newest first. The Clean page removes them under "Crash reports".

## Boot & Startup

- **Boot timeline:** the time spent in the firmware, the bootloader, the kernel, the initial RAM disk and the services.
- **Boot history:** the times of past boots.
- **Slowest services:** the services on the critical path. Those that block boot are marked. Known-safe services can be disabled and enabled again, with administrator rights.
- **Startup apps:** a switch for each app that starts at login. An app can be delayed by 10 seconds, 30 seconds or one minute. Switching an app off changes only your account.

## Backup

Copies the folders you choose to another drive, with rsync. Each backup is a dated folder, and files that have not changed are hard-linked to the previous backup, so each new backup takes little extra space. The layout is `<destination>/MintCare-backups/<computer>/<date and time>/`.

- **Destination:** a folder on another drive, or an rclone remote written as `rclone:remote:path`.
- **Schedule:** every day, every Sunday at 12:00, or on the 1st of each month at 12:00. A backup that was missed runs at the next start.
- **How many to keep:** either the newest N backups (the default is 8), or daily, weekly and monthly copies: 7 days, 4 weeks and 12 months.
- **Encrypted copy (restic):** a second copy that only your password can open. It can go to a folder, a network share or an rclone remote, and it runs with the automatic backup. Install restic first; it is in Ubuntu's repositories. Without the password, the copy cannot be opened, so keep the password somewhere safe.
- **Verify latest backup:** reads a random sample of files to check that they can be read. It does not compare them with the originals.
- **Check against originals:** compares every file in the latest backup with its original, by checksum. It reads every file twice, so it can take a long time.
- **Restore:** files, folders or a whole snapshot. A file that a restore would replace is kept beside it as `NAME.before-restore`.
- **Export and import:** saves your MintCare settings, the optimisations it applied and your startup-app choices to a file, so you can move them to another PC. Imported tweaks are selected, but they still need **Apply** on the Optimise page.

Timeshift covers system files. This page covers your personal folders. Backups run as you, and need no administrator rights.

## Maintenance

- **Scheduled check-up:** runs every check on a schedule: daily, weekly on Monday at 10:00 (the default), or monthly on the 1st at 10:00. It can also clean items you choose under **Also clean**. By default those are thumbnails and the stale application cache, which is cache that no app has touched for 30 days. Browser caches can be added; they are skipped while a browser is open.
- **When to notify you:** only when something needs attention (the default), or after every check-up.
- **Save a health report after each check-up:** saves a dated report, as PDF (the default) or HTML, in the reports folder. **Open reports folder** opens it.
- **Threshold alerts:** checked every 15 minutes, even when MintCare is closed. A desktop notification tells you once when a problem starts, and again only after it has cleared. The alerts cover a drive that is 90% full or more (the system drive or the home drive), a battery at 15% or less that is not charging, and a CPU, GPU or drive that is running hot.
- **Safety snapshots:** choose whether MintCare asks first (the default), always takes one, or never does. See [Safety and Undo](Safety-and-Undo). **Take snapshot now** makes one at once.
- **Undo…:** lists the changes MintCare made that can still be reverted. You choose which ones to keep.
- **History:** every change MintCare has made. **Clear history** only clears the list, and undoes nothing.
- A weekly summary records what changed, and how the health score moved.

## Activity log

The full output of every command MintCare has run. Use it to see exactly what a fix did.
