# Reference

Every health check, tweak and cleaning item in MintCare, taken from the code. The IDs are the ones the [command line](Command-Line) uses.

## Health checks (Diagnose & Fix)

The **Fix** column names the button that appears when a check finds a problem. "Open …" buttons jump to another page of MintCare or open a Mint tool. A dash means the check has no fix.

| Check | Area | What it looks at | Fix |
|---|---|---|---|
| Internet connection | Network | Connects to 1.1.1.1, 9.9.9.9 or 8.8.8.8 | Restart networking |
| DNS resolution | Network | Name lookups, after a connection test | Repair DNS |
| TCP BBR congestion control | Network | The congestion control algorithm and its queue discipline | Enable (BBR tweak) |
| Hostname resolution | Network | Whether your computer's name is in `/etc/hosts` | Add entry |
| Wi-Fi security | Network | The security type of the Wi-Fi network you use (needs NetworkManager) | — |
| Interrupted package installs | Packages | Half-installed or unconfigured packages | Repair packages |
| Broken dependencies | Packages | Packages apt reports as having broken dependencies | Repair |
| Pending updates | Packages | Updates waiting, according to the last package list | Install updates |
| Flatpak app updates | Packages | Flatpak app and runtime updates, checked at most every six hours | Open Flatpak apps |
| Restart needed | Packages | A restart is needed to finish updates, or a newer kernel is installed | — |
| Installed kernels | Packages | More than one kernel installed | Open cleaner |
| Leftover package config | Packages | Config files left behind by removed packages | Open cleaner |
| Software sources | Packages | Sources with problems (see [Pages guide](Pages-Guide#software--updates)) | Review sources |
| MintCare updates | Packages | A newer MintCare release on GitHub, or GitHub cannot be reached | Update |
| Disk space | Storage | How full the root filesystem is | Free space |
| /boot space | Storage | How full `/boot` is | Remove old kernels |
| SSD TRIM | Storage | Whether weekly TRIM is on for your SSDs | Enable (TRIM tweak) |
| Log size | Storage | How big the systemd journal is | Cap logs (journal tweak) |
| System snapshots | Storage | Whether Timeshift is set up and scheduled | Set up Timeshift, or Open Timeshift |
| Personal file backup | Storage | Whether your personal folders are backed up, and how recently | Set up backup, or Back up now |
| Swap / zram | Memory | Whether swap exists, and whether zram is active | Enable zram (zram tweak) |
| Memory usage | Memory | How much RAM is in use | — |
| CPU microcode | Hardware | Whether your CPU's vendor microcode package is installed | Install (microcode tweak) |
| Graphics driver | Hardware | An NVIDIA card with no driver loaded, or the open nouveau driver in use | Open Driver Manager |
| Laptop power management | Hardware | TLP and power-profiles-daemon both installed, which fight each other | Resolve (TLP tweak) |
| Disk health (SMART) | Hardware | A health verdict for each drive | View drives |
| Temperatures & throttling | Hardware | Sensor temperatures, and whether the CPU or GPU is throttling | View sensors |
| Firmware updates | Hardware | Firmware updates available through fwupd | View firmware |
| Battery health | Hardware | The battery's capacity compared with its original (laptops) | View battery |
| Firewall | Security | Whether UFW is enabled | Enable firewall (firewall tweak) |
| Disk encryption | Security | Whether the system disk is encrypted (LUKS). Normally chosen when Mint is installed | — |
| Audit logging (auditd) | Security | Whether auditd is installed and running. It is optional | — |
| Home folder privacy | Security | Whether other users can read your home folder | Make private |
| Open network ports | Security | Services that other computers can reach | Enable firewall, or Review |
| Clock sync | System | Whether the clock is synchronised with internet time | Sync clock |
| Failed services | System | Failed system services | Restart them |
| Failed user services | System | Failed services in your session | Restart them |
| Boot time | System | How long the last boot took, and which services delay it | Review boot |
| Boot menu timeout | System | How long the GRUB menu waits, including after a failed boot | Shorten (GRUB tweak) |
| GameMode permissions | System | GameMode is installed, but you are not in its group | Fix (GameMode tweak) |
| Errors since boot | System | Errors logged since the last boot, grouped by program and explained | — (you can hide a kind of error) |
| Bluetooth plugin errors | System | The SIM Access plugin error that Bluetooth logs at each boot | Disable SAP |
| Unused ecryptfs login module | System | ecryptfs is installed but not used | Remove ecryptfs |
| File watcher limit | System | The inotify limit that IDEs use to watch files | Raise (inotify tweak) |

## Tweaks (Optimise)

Tweaks are reversible. Switching one off reverts it. The **Recommended** column shows the ten tweaks that **Recommended tweaks** applies. The four profiles are described on the [Pages guide](Pages-Guide).

| Tweak | ID | Group | What it does | Recommended |
|---|---|---|---|---|
| TCP BBR congestion control | `bbr` | Network | BBR with the fq queue: higher throughput and lower latency on most connections, especially on lossy Wi-Fi | Yes |
| Network stack tuning | `network` | Network | TCP Fast Open, MTU probing and 16 MB socket buffers for fast links | Yes |
| Encrypted DNS (Cloudflare + Quad9) | `dns` | Network | Uses 1.1.1.1 and 9.9.9.9, with opportunistic DNS-over-TLS through systemd-resolved | No |
| Compressed RAM swap (zram) | `zram` | Memory | A zstd-compressed swap device in RAM, up to 50% of memory. Reduces SSD writes | Yes |
| Low swappiness (disk swap only) | `swappiness` | Memory | Prefers RAM: swappiness 10 and cache pressure 50. Use it if you keep a disk swap instead of zram | No |
| Smoother disk writeback | `dirty` | Memory | Flushes dirty pages earlier (64 MB in the background, 256 MB at most), so large copies do not stall the desktop | No |
| Weekly SSD TRIM | `fstrim` | Storage | Enables `fstrim.timer`, which trims SSDs weekly | Yes |
| Cap system logs at 200 MB | `journal` | Storage | Limits the systemd journal to 200 MB and one month | Yes |
| Automatic old-kernel/orphan removal | `autoremove` | Storage | Turns on Mint Update's weekly removal of obsolete kernels and orphaned packages | Yes |
| Best I/O scheduler per drive | `iosched` | Storage | NVMe: none. SATA SSD: mq-deadline. Hard drives: BFQ, which keeps the desktop responsive while a hard drive is busy | No |
| Faster shutdown | `shutdown` | Boot & Services | Waits at most 10 seconds, not 90, for hung services at shutdown | Yes |
| Skip 'wait for network' at boot | `waitonline` | Boot & Services | Disables NetworkManager-wait-online. Leave it on if you mount network shares in `/etc/fstab` | No |
| Faster boot menu (GRUB) | `grub` | Boot & Services | After a crash or power cut, the menu waits 5 seconds instead of 30. The normal menu stays short | Yes |
| Firewall (UFW) | `ufw` | Security | Blocks all incoming connections and allows outgoing ones. Installs `ufw` | Yes |
| Automatic updates | `autoupdate` | Security | Lets Mint Update install updates in the background. A Timeshift snapshot is recommended first | No |
| CPU microcode updates | `microcode` | Security | Installs your CPU vendor's microcode package, which fixes CPU bugs and security issues | Yes |
| Raise vm.max_map_count | `mapcount` | Gaming | Raises the memory-map limit to SteamOS's value. Prevents crashes in some Proton games | No |
| Feral GameMode | `gamemode` | Gaming | Boosts CPU and GPU performance while a game runs. Adds you to the `gamemode` group, so you must log out and back in | No |
| GameMode performance profile | `gamemodecfg` | Gaming | While gaming: performance CPU governor, higher priority, screensaver blocked. Writes `/etc/gamemode.ini`, backing up any file it replaces | No |
| MangoHud + GOverlay | `mangohud` | Gaming | An in-game overlay for FPS, frame times, temperatures and load. Launch a game with `mangohud %command%` | No |
| Steam (with Proton) | `steam` | Gaming | Installs Steam from Flathub, with controller rules. Proton runs most Windows games | No |
| ProtonUp-Qt (Proton-GE manager) | `protonup` | Gaming | Installs and updates community Proton builds, such as Proton-GE | No |
| Full-screen games skip the compositor | `unredirect` | Desktop | Sets Cinnamon's `unredirect-fullscreen-windows` option for your account | No |
| Turn off desktop effects | `effects` | Desktop | Turns off Cinnamon's effects and animations for your account. No password needed | No |
| More file watchers | `inotify` | Developer | Raises the inotify limits, so IDEs and dev servers can watch large projects | No |
| Install Nala (faster apt front-end) | `nala` | Developer | Installs Nala, which downloads packages in parallel | No |
| Install essential tools | `essentials` | Developer | Installs build-essential, curl, git, htop, btop, unzip and fastfetch | No |
| Remove TLP / power-profiles conflict | `tlpconflict` | Laptop | Removes TLP and keeps power-profiles-daemon | No |
| Battery charge limit | `chargelimit` | Laptop | Stops charging at 80%, to help the battery last when the laptop stays on the charger | No |
| Power saver on battery | `autopower` | Laptop | Switches to the power-saver profile when you unplug, and back to balanced when you plug in | No |
| PCIe power saving (ASPM) | `aspm` | Laptop | Lets PCIe devices drop into low-power states when idle. Typically saves 0.5 to 2 W. Turn it off if a device misbehaves | No |

Profile contents:

- **Everyday desktop** (`desktop`): bbr, network, zram, fstrim, journal, autoremove, shutdown, ufw, microcode, grub and iosched.
- **Gaming** (`gaming`): the list above, plus mapcount, gamemode, gamemodecfg, mangohud, steam, protonup and unredirect.
- **Laptop battery** (`laptop`): the list above, plus tlpconflict, chargelimit, autopower, aspm and dirty.
- **Developer** (`developer`): the list above, plus inotify, nala and essentials.

## Cleaning items (Clean)

The **On by default** column shows which items start ticked. **Quick clean** removes the ticked items, and `mintcare clean --run` with no IDs removes the same default items.

| Item | ID | On by default | What it removes |
|---|---|---|---|
| Package download cache | `apt` | Yes | Downloaded `.deb` files for packages that are already installed. Needs administrator rights |
| Old kernels & orphaned packages | `autoremove` | Yes | Dependencies that are no longer needed, and kernels older than the current fallback. Needs administrator rights |
| Leftover package configs | `residual` | Yes | Config files of packages that have already been removed. Needs administrator rights |
| System journal older than 7 days | `journal` | Yes | Old systemd log entries. Needs administrator rights |
| Rotated log files | `oldlogs` | Yes | Compressed, rotated logs in `/var/log`. Needs administrator rights |
| Crash reports | `crash` | Yes | Saved crash dumps in `/var/crash`. Needs administrator rights |
| Unused Flatpak runtimes | `flatpak` | Yes | Runtimes left behind after apps were removed |
| Thumbnail cache | `thumbs` | Yes | Cached file previews |
| Stale application cache | `usercache` | Yes | Cache files that no app has touched in 30 days |
| Browser caches | `browser-…` | Yes | Each browser's disk cache. Skipped while that browser is open. Covers Firefox, Brave, Chrome, Chromium, Vivaldi, Edge, Opera and LibreWolf |
| Recent files list | `recent` | No | The list of recently opened files. Your files are not touched |
| Data of removed Flatpak apps | `flatpakdata` | No | Settings and files that removed Flatpak apps left in `~/.var/app`. Moved to the Trash |
| Unused Cinnamon add-ons | `spices` | No | Applets, desklets and extensions you downloaded but do not use. Moved to the Trash |
| Developer caches | `devcache` | No | Download caches for pip, npm, yarn, Go and Cargo |
| Unused Docker images and build cache | `docker` | No | Dangling images and the build cache. Containers, volumes and images in use are kept. Needs administrator rights |
| AI model downloads | `aimodels` | No | Hugging Face and Ollama models. They download again when you need them. Moved to the Trash |
| Unused project folders | `stale` | No | `node_modules`, Rust `target` and Python virtual-environment folders of projects with no changed files for 90 days. Moved to the Trash; your code is kept |
| Broken links and launchers | `broken` | No | Symbolic links and app launchers whose target is gone, in your home folder. Links to unplugged drives are listed too. Moved to the Trash |
| Data of removed apt apps | `leftovers` | No | Settings and caches that removed packages left in `~/.config`, `~/.local/share` and `~/.cache`. Moved to the Trash |
| Empty Trash | `trash` | No | Permanently deletes everything in the Trash |
