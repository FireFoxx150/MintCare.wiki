# Development

The code, tests and release notes live in the repository. This page lists the everyday commands. The full notes are in [docs/development.md](https://github.com/FireFoxx150/MintCare/blob/main/docs/development.md) and [RELEASING.md](https://github.com/FireFoxx150/MintCare/blob/main/RELEASING.md).

## Run and test

```bash
./mintcare.py                  # the GUI
./mintcare.py hardware         # any CLI command
./run-tests.sh                 # stdlib unittest tests; never need root or change the system
```

On a headless machine, as CI runs them: `MINTCARE_SKIP_SYSTEM_TESTS=1 xvfb-run -a ./run-tests.sh`

## Translations

```bash
po/update-pot.sh               # refresh the translation template after changing UI strings
```

See `po/README.md` in the repository to add a language.

## Adding checks or tweaks

- A `Check` in `mintcare/checks.py`.
- A `Tweak` (or `sysctl_tweak`) in `mintcare/tweaks.py`.
- A `CleanItem` in `mintcare/cleaner.py`.

The GUI and the CLI pick them up automatically.

## Packages

```bash
./build-deb.sh                 # writes dist/mintcare_<version>_all.deb
```
