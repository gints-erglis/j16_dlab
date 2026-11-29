# J16 Data Lab

A Windows workbench for forensic data recovery: image and scan drives, recover files from
damaged or deleted filesystems, inspect disk and file structures, read S.M.A.R.T. health,
and work through it all in cases. Plugins add heavier recovery tools.

## Install

1. Download the newest version from the
   [Releases](https://github.com/gints-erglis/j16_dlab/releases) page:
    - `J16_DataLab-v<version>-setup.exe`, the installer, or
    - `J16_DataLab-v<version>-win64.zip`, the portable build: unzip anywhere and run.
2. Start **J16 Data Lab**. Reading physical drives needs administrator rights, so it asks
   for them on start.

The application checks for a newer release on its own (**Help ▸ About**; turn it off in
**View ▸ Preferences ▸ Updates**). It sends nothing about the computer or its cases.

## Where to start

| You want to | Read |
|---|---|
| Find bytes, go to a sector or an offset | [Hex](hex.md) |
| Attach evidence without Windows mounting it | [Mount Protection](tools/mount-protection.md) |
| See what changed in a version | [Changelog](https://github.com/gints-erglis/j16_dlab/blob/main/CHANGELOG.md) |

Each tab's ⓘ button gives a short reference inside the application; these pages say more.
