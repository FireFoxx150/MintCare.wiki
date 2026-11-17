# Getting started

## The first run

Open MintCare from the menu. The **Dashboard** is the first page. It shows:

- your health score and its trend,
- live CPU, RAM and disk gauges, with live performance and network charts,
- system details, and
- graphics card load, when MintCare can read a card.

Three buttons on the Dashboard do most of the work:

- **Fix all issues** applies the automatic fixes for the checks that warn or fail. It lists them first and asks you to confirm. It includes only fixes that run a command, apply a tweak or run a script as you. A check whose fix only opens another page, such as the cleaner, is left out.
- **Recommended tweaks** applies the tweaks marked as recommended that are still off. There are ten of them; the [Reference](Reference) page marks them.
- **Quick clean** opens the Clean page and removes the items ticked there. The ticks start on the items that are on by default, so this removes the safe junk unless you changed them.

Nothing that needs administrator rights runs without a password prompt. Each batch of changes goes through one prompt. See [Safety and Undo](Safety-and-Undo) for how changes are made and reversed.

## The health score

The score starts at 100. Each failing check takes off 15 points, and each warning takes off 5. Tips do not count. The score never goes below 0.

## Choose an experience level

The header menu (☰) holds the appearance options, the experience level, the tray option and report export. The level decides how much MintCare shows:

- **Beginner** shows the essentials: Dashboard, Diagnose & Fix, Optimise, Clean, Disk space, Security, Troubleshoot, Backup, Maintenance and the Activity log. It hides Software & updates, Packages, Flatpak apps, Processes, Hardware and Boot & Startup. It offers only the recommended tweaks. It also shows a **Start here** card with three steps for new users, until you dismiss it.
- **Intermediate** (the default) shows every page. It hides the most technical tweaks: encrypted DNS, low swappiness, smoother disk writeback, skip "wait for network", the disk I/O scheduler and PCIe power saving.
- **Advanced** shows every page and every tweak.

## Choose a theme

The header menu (☰) sets the theme:

- **Follow system** uses the light or dark setting of your desktop.
- **Dark** is the default.
- **Light** uses a light background.
- **High contrast** uses a stronger palette for text and status colours.
- **Colour-blind friendly** uses blue, orange and vermilion for the status colours, so they do not rely on red and green.

## Find things quickly

- **Ctrl+F** searches the pages, checks, tweaks, profiles, cleaners and settings, and jumps to the row you pick.
- **Ctrl+1** to **Ctrl+9** jump to the sidebar pages. **Ctrl+Page Up** and **Ctrl+Page Down** step through them.
- **F5** refreshes the current page.
- **Ctrl+E** exports a health report.
- **Ctrl+?** lists every shortcut.

Switches, gauges and charts have names and live values for screen readers, and the disk-space map works with the arrow keys.

## Tips

On **Diagnose & Fix**, some results show a tip. Tips are optional. Click **Hide this tip** to hide one. Warnings and problems are never hidden.

## Small windows

The window reflows down to about 760 pixels wide. The sidebar then collapses to icons.

## Next steps

- [Pages guide](Pages-Guide) explains each page in the sidebar.
- [Reference](Reference) lists every check, tweak and cleaning item.
- [Safety and Undo](Safety-and-Undo) explains how to reverse a change.
