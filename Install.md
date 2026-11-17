# Install

MintCare needs only what Linux Mint ships: Python 3, GTK 3 (`python3-gi`) and `pkexec`.

## Option 1: the .deb package (recommended)

```bash
git clone https://github.com/FireFoxx150/MintCare.git
cd MintCare
./build-deb.sh
sudo apt install ./dist/mintcare_<version>_all.deb
```

Use the file name that `build-deb.sh` writes to `dist/`. The build needs `fakeroot`; if it stops with "fakeroot: command not found", run `sudo apt install fakeroot` and try again.

The package installs a polkit action (`org.mintcare.run`) and a small root helper (`/usr/lib/mintcare/mintcare-root`), so the password prompt names MintCare.

## Option 2: Launchpad PPA

Built for Linux Mint 22. Updates then arrive through Mint's Update Manager.

```bash
sudo add-apt-repository ppa:matty1234/mintcare
sudo apt update
sudo apt install mintcare
```

## Option 3: run from source

```bash
./install.sh     # adds MintCare to the menu and ~/.local/bin/mintcare
./mintcare.py    # or run it straight from the checkout
```

Run from source, admin steps fall back to `pkexec /bin/bash`, so the password prompt does not name MintCare.
