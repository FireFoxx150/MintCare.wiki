# Install

## What MintCare needs

- Linux Mint with its desktop session. MintCare is developed and tested on Linux Mint 22.
- Python 3.10 or newer, `python3-gi` and `gir1.2-gtk-3.0` (GTK 3).
- `pkexec` (from `policykit-1`), which shows the password prompt for administrator changes.
- `openssl`, which checks the signature on MintCare's own updates.

The Debian package also recommends or suggests these packages. Install any of them later if you want the feature:

| Package | Used for |
|---|---|
| `timeshift` | safety snapshots, and snapshot clean-up on the Disk space page |
| `ufw` | the firewall tweak and the firewall check |
| `udisks2` | drive health (SMART) on the Hardware page |
| `smartmontools` | the full SMART report and self-tests on the Hardware page |
| `flatpak` | the Flatpak apps page |
| `gir1.2-xapp-1.0` | the optional tray icon |
| `gir1.2-webkit2-4.1` | PDF health reports |
| `libnotify-bin` | desktop notifications from the check-up and the threshold alerts |

## Option 1: install the Debian package (recommended)

Download the `.deb` from the [Releases page](https://github.com/FireFoxx150/MintCare/releases), or build it from the source tree:

```bash
git clone https://github.com/FireFoxx150/MintCare.git
cd MintCare
./build-deb.sh                                       # writes dist/mintcare_<version>_all.deb
sudo apt install ./dist/mintcare_<version>_all.deb   # or the .deb you downloaded
```

The build needs `fakeroot`. If it stops with "fakeroot: command not found", run `sudo apt install fakeroot` and try again.

The package adds MintCare to the menu and installs a polkit policy (`org.mintcare.run`) and a small root helper (`/usr/lib/mintcare/mintcare-root`). With them installed, the password prompt names MintCare.

## Option 2: Launchpad PPA

On Linux Mint 22, add the PPA. Updates then arrive through Mint's Update Manager.

```bash
sudo add-apt-repository ppa:matty1234/mintcare
sudo apt update
sudo apt install mintcare
```

## Option 3: run from the source tree

```bash
./mintcare.py     # opens the window
./install.sh      # optional: adds a menu entry and ~/.local/bin/mintcare
```

From the source tree, the password prompt falls back to `pkexec /bin/bash`, so it names bash instead of MintCare. The package avoids this.

## Other distributions

MintCare is developed and tested on Linux Mint 22. The other systems below have not been tested. The steps should work, but the Mint-only features won't apply.

### Ubuntu, Debian, LMDE and Linux Mint 21

Install the `.deb` as in Option 1:

```bash
sudo apt install ./mintcare_<version>_all.deb
```

apt installs the dependencies. The Mint upgrade check, the Update Manager shortcuts and the Mint mirror list don't apply here.

### Fedora, Arch and openSUSE

These have no `.deb`, so run from the source tree (Option 3) after installing the packages it needs.

**1. Install the packages**

Fedora:

```bash
sudo dnf install git python3 python3-gobject gtk3 polkit openssl
```

Arch:

```bash
sudo pacman -S --needed git python python-gobject gtk3 polkit openssl
```

openSUSE:

```bash
sudo zypper install git polkit openssl-3 typelib-1_0-Gtk-3_0
sudo zypper install python314-gobject
```

The GObject package name includes your Python 3 version, so use `python313-gobject` for Python 3.13 and so on. Check with `python3 --version`, which must report 3.10 or newer.

For the optional features, also install `ufw`, `udisks2`, `smartmontools`, `flatpak`, `timeshift` and `libnotify` (`libnotify-tools` on openSUSE), using the same command.

**2. Get the code and add the menu entry (no root)**

```bash
git clone https://github.com/FireFoxx150/MintCare.git
cd MintCare && ./install.sh
```

**3. Install the helper and polkit policy (recommended)**

Without these, the password prompt falls back to `pkexec /bin/bash`. Run both from the MintCare folder:

```bash
sudo install -Dm755 packaging/mintcare-root /usr/lib/mintcare/mintcare-root
sudo install -Dm644 packaging/org.mintcare.policy /usr/share/polkit-1/actions/org.mintcare.policy
```

Run them again after a `git pull` that changes either file.

**4. Run it**

```bash
./mintcare.py
```

Or run `mintcare` once `~/.local/bin` is on your PATH.

Notes:

- The apt and dpkg checks, the Mint-only features and the Mint upgrade check don't apply. The firewall checks use ufw.
- A bare window manager needs a polkit authentication agent, or the password prompt won't appear. GNOME, KDE and Cinnamon provide one.
- Keep the clone where it is. The menu entry points at it.
- To remove a source install, choose **Undo…** on the Maintenance page first (see Removing MintCare). Then run `./uninstall.sh` in the clone, and delete the two files from step 3 if you installed them:

```bash
./uninstall.sh
sudo rm /usr/lib/mintcare/mintcare-root /usr/share/polkit-1/actions/org.mintcare.policy
```

## Upgrading

Install the new package over the old one:

```bash
sudo apt install ./mintcare_<new version>_all.deb
```

If the new package has a lower version number than the installed one, apt treats the change as a downgrade. Add `--allow-downgrades` to install it.

## Removing MintCare

Open **Maintenance** and choose **Undo…** first. Tweaks are only reverted from inside MintCare, so removing the package does not undo them.

```bash
sudo apt remove mintcare     # removes the program and keeps MintCare's saved state
sudo apt purge mintcare      # removes the package too; /var/lib/mintcare is left in place
```

MintCare's saved state is in `/var/lib/mintcare`. Your settings and history are in `~/.config/mintcare/` and `~/.local/state/mintcare/`. Delete those folders yourself if you want them gone too.

## Languages

MintCare is translated into English, Spanish, French, German, Portuguese and Italian. It follows your system language.
