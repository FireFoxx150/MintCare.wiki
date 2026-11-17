# Development

MintCare is a GTK 3 application written in Python 3. It uses only the standard library, plus PyGObject for the window.

The code, tests and release notes live in the repository. This page lists the everyday commands. The full notes are in `docs/development.md`, `RELEASING.md`, `CONTRIBUTING.md`, `SECURITY.md` and `CODE_OF_CONDUCT.md`.

## Repository layout

- `mintcare.py`: the entry point. It opens the window, or runs the command line when given a command.
- `mintcare/`: the application.
  - `gui.py`: the window and its pages. The larger pages are in `gui_backup.py`, `gui_clean.py`, `gui_maintenance.py` and `gui_space.py`.
  - `cli.py`: the command line.
  - `checks.py`, `tweaks.py` and `cleaner.py`: the health checks, the optimisation tweaks and the cleaning items.
  - `runner.py`: runs the steps that need administrator rights, through one password prompt.
  - `maintenance.py`: settings, history, Undo and the scheduled check-up. `alerts.py`: the threshold alerts. `guard.py`: real-time protection. `backup.py`: backups and restores.
  - `report.py`: the health report and the support bundle. `selfupdate.py`: MintCare's own updates from GitHub.
  - Data behind the pages: `hardware.py`, `boot.py`, `firmware.py`, `bench.py`, `flatpaks.py`, `packages.py`, `sources.py`, `space.py`, `processes.py`, `ports.py`, `lan.py`, `secaudit.py`, `journal.py`, `troubleshoot.py`, `dnsbench.py`, `autostart.py`, `powerprof.py` and `stats.py`.
  - Shared helpers: `util.py`, `theme.py`, `widgets.py` and `i18n.py`.
- `tests/`: the unit tests. `run-tests.sh` runs them. `tests/gui_probe.py` runs the window tests in their own process.
- `po/`: translation sources. See `po/README.md`.
- `debian/` and `packaging/`: the package files, the polkit policy, the root helper, the install script, the man page and the PPA script.
- `.github/workflows/`: `ci.yml` runs the tests, builds the package and lints it on every push. `release.yml` publishes tagged releases.
- `docs/screenshots/`: the screenshots used in the README.

## Running from source

```bash
./mintcare.py          # the window
./mintcare.py scan     # any command line command
```

## Tests

```bash
./run-tests.sh                                            # the full suite
python3 -m unittest tests.test_scripts -v                 # one module
python3 -m unittest tests.test_scripts.TestUntrustedText.test_title_and_quarantine_path   # one test
MINTCARE_SKIP_SYSTEM_TESTS=1 xvfb-run -a ./run-tests.sh   # headless, as CI runs it
```

- The tests never need root and never change the real system. `tests/__init__.py` points the XDG config, state, data and cache folders at a temporary directory before any module loads. Keep that in place when you add tests.
- `tests/test_system.py` needs a real Mint desktop. It is skipped when `MINTCARE_SKIP_SYSTEM_TESTS` is set.

## Building the package

```bash
./build-deb.sh                                                      # writes dist/mintcare_<version>_all.deb
lintian --fail-on error,warning dist/mintcare_<version>_all.deb     # the same check CI runs
```

The build needs `fakeroot`. CI treats lintian warnings as failures.

## Coding rules

- Use gettext for every user-visible string: `_("...")` for text, `ngettext(singular, plural, n)` for counts, and `N_()` for strings defined at module level and translated later.
- Use `{0}`, `{1}` placeholders with `.format()`, not f-strings, so translators can reorder them.
- A `_()` string that contains `%` needs `# xgettext:no-python-format` on the line before it.
- Steps that run as root go through `runner.run_steps`, built with `shlex.quote` or `q()`. Never place a value from outside MintCare, such as a process name, file name or package name, into shell text unquoted. Keep it out of the script if you can.
- Tweaks write only MintCare-owned files, and record a marker so they can be reverted. A step that runs as the user must not use root.
- Health checks and report output must not expose personal details. New output that leaves the machine goes through `report._scrub`.
- Add a test for new logic that is more than a trivial change.

## Translations

```bash
po/update-pot.sh                        # refresh po/mintcare.pot and merge it into every po/*.po
msgfmt --check -o /dev/null po/fr.po    # check one catalogue
po/compile.sh                           # compile the catalogues into locale/
```

Fuzzy entries count as untranslated. When UI strings change, keep the five translations (Spanish, French, German, Portuguese and Italian) complete.

## Adding checks, tweaks and cleaning items

- A health check: add a `Check(id, title, category, probe)` to the `CHECKS` list in `mintcare/checks.py`. The probe returns a `Result`, which can carry a `Fix`.
- A tweak: add a `Tweak`, or a `sysctl_tweak`, to `mintcare/tweaks.py`. The same file lists the profiles that include it.
- A cleaning item: add a `CleanItem` to `mintcare/cleaner.py`.

The window and the command line pick these up automatically. Then update the [Reference](Reference) page, which lists them.

## Releases

The steps are in `RELEASING.md` in the repository. In short:

1. Bump `__version__` in `mintcare/__init__.py`.
2. Add an entry to `debian/changelog`, and update the version in `packaging/mintcare.1` and the install line in `README.md`.
3. Run `./run-tests.sh` and `./build-deb.sh`, then commit and tag `vX.Y.Z`.
4. Pushing the tag runs `release.yml`, which publishes the `.deb`, `SHA256SUMS` and a provenance attestation.

The Launchpad PPA is built with `packaging/ppa.sh`. Uploading to it needs the maintainer's GPG key and Launchpad account.

## The wiki

The wiki is a separate repository, `MintCare.wiki.git`. When a check, tweak, cleaning item, command or page changes, update the matching wiki page and push to that repository's `master` branch. The wiki pages are written by hand, so they can fall behind the code.
