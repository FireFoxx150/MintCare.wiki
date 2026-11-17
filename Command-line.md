# Command line

Each command runs from a terminal or a script. The timers and services in the app call some of them too.

```bash
mintcare scan [--fix]
mintcare tweaks [--apply ID... | --apply recommended | --apply profile:gaming | --revert ID...]
mintcare clean [--run [ID...]]
mintcare hardware                # drives, temperatures, boot time
mintcare space [PATH]            # biggest folders/files and snapshot count
mintcare maintain [--no-notify]  # what the scheduled check-up runs
mintcare alerts                  # announce new disk, battery and temperature problems (the alerts timer runs this)
mintcare guard                   # watch the decoy files and check new downloads (the guard service runs this)
mintcare backup                  # back up your folders now (what the backup timer runs)
mintcare report [-o FILE] [--personal]  # HTML health report
mintcare --tray                  # start the GUI hidden in the tray
```
