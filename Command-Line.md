# Command line

The `mintcare` command runs the same checks and changes as the window, without opening it. Changes that need administrator rights ask for your password through `pkexec`, as the window does.

Run `mintcare` with no arguments to open the window. From the source tree, use `./mintcare.py` in the same way.

## Commands

```bash
mintcare --version                         # show the version
mintcare --tray                            # start the window hidden in the tray

mintcare scan                              # run the health checks and print the results
mintcare scan --fix                        # also apply the fixes that are safe to apply

mintcare tweaks                            # list the tweaks, their IDs and the profiles
mintcare tweaks --apply recommended        # apply the recommended tweaks that are off
mintcare tweaks --apply profile:gaming     # apply a profile: desktop, gaming, laptop or developer
mintcare tweaks --apply ID [ID ...]        # apply the listed tweaks
mintcare tweaks --revert ID [ID ...]       # revert the listed tweaks

mintcare clean                             # show the junk that could be removed
mintcare clean --run                       # remove the items that are on by default
mintcare clean --run ID [ID ...]           # remove the listed items

mintcare hardware                          # drives, temperatures and boot time
mintcare space [PATH]                      # the biggest folders and files (default: your home)

mintcare backup                            # back up your folders now
mintcare maintain [--no-notify]            # the scheduled check-up: scan, safe clean, notify
mintcare alerts                            # announce disk, battery and temperature problems that are new
mintcare guard                             # watch the decoy files and check new downloads

mintcare report [-o FILE] [--personal]     # HTML health report
mintcare support-bundle [-o FILE]          # zip of the report, hardware and activity, for asking for help
```

## Notes

- `mintcare tweaks` lists every tweak with its ID, and marks the recommended ones. The [Reference](Reference) page has the same IDs and says what each tweak changes.
- `mintcare clean` lists the cleaning items with their IDs. The Reference page shows which ones are on by default.
- `mintcare backup` is what the backup timer runs. `mintcare maintain` is what the scheduled check-up runs. `mintcare alerts` runs every 15 minutes from a timer. `mintcare guard` runs as a user service when real-time protection is on. You can run any of them yourself.
- Reports and support bundles remove personal details by default. `--personal` keeps the host name, the user name and the serial numbers. See [Privacy](Privacy).
