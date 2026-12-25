# Install

1. Download the newest version from the
   [Releases](https://github.com/gints-erglis/j16_dlab/releases) page:
    - `J16_DataLab-v<version>-setup.exe`, the installer, or
    - `J16_DataLab-v<version>-win64.zip`, the portable build: unzip anywhere and run.
2. Start **J16 Data Lab**. Reading physical drives needs administrator rights, so it asks
   for them on start.

The application checks for a newer release on its own (**Help ▸ About**; turn it off in
**File ▸ Preferences ▸ Updates**). It sends nothing about the computer or its cases.

## If Windows blocks it

J16 Data Lab is not digitally signed yet, so Windows does not know its publisher. SmartScreen
may warn about it, and Microsoft Defender may block it or remove its files.

!!! warning "Only for a copy you trust"
    Do this only for files downloaded from the
    [Releases](https://github.com/gints-erglis/j16_dlab/releases) page. On a computer managed
    by an organisation, ask its administrator first.

### SmartScreen: "Windows protected your PC"

Click **More info**, check that the file name is the one you downloaded, and click
**Run anyway**.

### Add the program to Defender's exclusions

Defender does not check what is in an excluded folder, so exclude only the program's own
folder, never *Downloads* or a whole drive.

1. Open **Windows Security** from the Start menu.
2. Go to **Virus & threat protection**, and under *Virus & threat protection settings* click
   **Manage settings**.
3. Under **Exclusions**, click **Add or remove exclusions**.
4. Add an exclusion of the type **Folder** and choose the program's folder:
    - installed: `C:\Program Files\J16 Data Lab`, unless you chose another
    - portable: the folder you unzipped it to

To take it back, select the folder in the same list and click **Remove**.

### If Defender has already removed a file

1. In **Windows Security**, open **Protection history** and select the entry.
2. Check that the file it names is from J16 Data Lab.
3. Under **Actions**, choose **Restore** or **Allow on device**, whichever is offered.
4. Add the exclusion above. If the program still does not start, install or unzip it again.

### If SMART data or writing to a folder is blocked

*Controlled folder access* is a separate protection with its own list; the exclusion above does
not cover it. If it is on:

1. In **Virus & threat protection**, click **Manage ransomware protection**.
2. Click **Allow an app through Controlled folder access**.
3. Add `J16_DataLab.exe` from the program's folder.

## What next

| You want to | Read |
|---|---|
| Find bytes, go to a sector or an offset | [Hex](../hex.md) |
| See how a disk is partitioned, why it does not boot, or repair its table | [Partitions](../disk/partitions.md) |
| Find weak zones, or check that a disk is as large and as fast as it says | [Disk Test](../disk/disk-test.md) |
| Overwrite a whole disk | [Secure Erase](../disk/secure-erase.md) |
| Attach evidence without Windows mounting it | [Mount Protection](../tools/mount-protection.md) |
| Talk to a drive's diagnostic port | [Terminal](../tools/terminal.md) |
| Learn who used a computer, and what was connected to it | [Artefact Analyzer](../tools/artefact-analyzer.md) |
| See what changed in a version | [Changelog](https://github.com/gints-erglis/j16_dlab/blob/main/CHANGELOG.md) |

Where a view has an ⓘ button, it opens a short reference inside the application; these pages
say more.
