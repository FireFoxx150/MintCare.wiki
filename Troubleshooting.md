# Troubleshooting

## The password prompt says "bash", not MintCare

You are running MintCare from the source tree. Without the installed package, the prompt falls back to `pkexec /bin/bash`. Install the package, or the helper and polkit policy, as described on [Install](Install).

## The Dashboard shows no graphics card

MintCare reads graphics cards in two ways:

- **NVIDIA:** through `nvidia-smi`, which comes with the NVIDIA driver. If `nvidia-smi` does not run, the card is not shown.
- **AMD:** through the load counters the kernel exposes for the amdgpu driver.

Intel integrated graphics are not read.

## The Hardware page shows no drive health

Drive health comes from UDisks2, so install `udisks2`. The full SMART report and the self-tests need `smartmontools`. Some USB enclosures and virtual disks do not report SMART data at all, so MintCare cannot show it for them.

## Snapshots are not taken

Install `timeshift` and create at least one snapshot in Timeshift. MintCare uses Timeshift for its safety snapshots and for the snapshot clean-up on the Disk space page. If Timeshift is not set up, the System snapshots check says so. See [Safety and Undo](Safety-and-Undo).

## The malware or rootkit scan does not run

The scans need ClamAV (`clamscan`) and rkhunter. The Security page can install either one, with **Install ClamAV** or **Install rkhunter**. You can also install them yourself:

```bash
sudo apt install clamav clamav-freshclam rkhunter
```

## The Flatpak apps page is empty

Install `flatpak`. The page lists the Flatpak apps on your computer, so it stays empty until Flatpak is present.

## There is no tray icon

Install `gir1.2-xapp-1.0`, which provides the XApp status icon. Then start MintCare with `mintcare --tray`, or turn on the tray option in the header menu (☰). See [Command line](Command-Line).

## Check-up notifications do not appear

Install `libnotify-bin`, which provides `notify-send`. Then check that the timers are running:

```bash
systemctl --user list-timers 'mintcare-*'
```

This lists the check-up, alerts and backup timers, with the time each one runs next.

## A check says "Could not check"

The check's own probe failed, and the error follows the words. This does not mean your system has a problem. Click the check to see the command it ran and its output.

## A check reports something you do not expect

Click the check on the Diagnose & Fix page. It shows the command behind the result and the live output. You can copy the output or open it in a terminal. The Activity log keeps the output of every command MintCare has run.

## The health score is lower than expected

The score starts at 100. Each failing check takes off 15 points, and each warning takes off 5. Tips do not count. The Diagnose & Fix page shows which checks are failing or warning.

## Errors since boot keep appearing

The "Errors since boot" check groups the errors logged since the last boot, by program, and explains them. You can hide a kind of error with its hide button. It comes back if it happens again after you hid it. Serious errors cannot be hidden.

## Reporting a problem

Open an issue at https://github.com/FireFoxx150/MintCare/issues. Include the version (`mintcare --version`), what you did, and what you expected. If it helps, attach a support bundle: `mintcare support-bundle` writes a zip with personal details removed. Look through the zip before you attach it. See [Privacy](Privacy).
