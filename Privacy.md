# Privacy

MintCare keeps its records on your computer. It has no account system and sends no usage statistics. Everything it sends over the network is listed below. Each item happens only when you use that feature, unless the table says otherwise.

## When MintCare contacts the internet

| Who | Why | When |
|---|---|---|
| GitHub (`api.github.com` and `github.com`) | Looks for a newer MintCare release, and downloads it | At most every six hours, while **Check GitHub for new MintCare versions** is on. It is on by default. Untick it in the header menu (☰) to stop it |
| 1.1.1.1, 9.9.9.9 and 8.8.8.8 | Connection checks. These are plain connection tests, and nothing is sent | Each time the health checks run |
| Flatpak remotes, normally Flathub | Pending Flatpak app updates | During the health checks, and when you open the Flatpak apps page |
| Your apt mirrors | `apt-get update`, installing and upgrading packages | When you press **Test sources**, or install or upgrade packages |
| Linux Mint and Ubuntu package servers | The Mint upgrade check and the mirror speed test | When you run them on the Packages page |
| Cloudflare speed-test servers | The internet speed test | When you run it on the Troubleshoot page |
| 1.1.1.1, 8.8.8.8, 9.9.9.9 and 208.67.222.222 | Times how quickly each one answers a DNS lookup | When you press **Compare DNS servers** |
| ClamAV's update servers | Virus database updates (`freshclam`) | When you install ClamAV, and then through ClamAV's own update service |
| LVFS, through fwupd | Firmware update information | When fwupd refreshes its firmware list |

Other tools that MintCare runs, such as apt, Flatpak and fwupd, contact their own servers in the usual way.

## Things that stay on your computer

- **The scans of your files:** the decoy-file check, the download check and the malware scans all run locally. Nothing is uploaded.
- **The devices on your network:** this list comes from your computer's neighbour table. MintCare does not scan your network.
- **Your settings:** `~/.config/mintcare/settings.json` is readable only by your account, because it can hold the address of an encrypted-backup repository.
- **Your history and records:** see [Safety and Undo](Safety-and-Undo) for where they are kept.

## Personal details in reports

The **health report** (HTML, from Ctrl+E or `mintcare report`) removes personal details by default:

- your user name and computer name, which are replaced by `user` and `this-pc`,
- your home folder path, which is replaced by `~`,
- IP addresses (shown as `[ip]`) and MAC addresses (shown as `[mac]`),
- passwords in URLs, such as the credentials in an apt source,
- drive serial numbers.

The command-line option `--personal` keeps the computer name, the user name and the serial numbers.

The **support bundle** (`mintcare support-bundle`) is a zip of the health report, a hardware list and recent activity, with the same details removed. Open the zip and look through it before you send it to anyone.
