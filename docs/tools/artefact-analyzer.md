# Artefact Analyzer

**Tools ▸ Artefact Analyzer** reads what a Windows or Linux computer recorded about its users
and itself: accounts, connected disks, opened files, networks. It only reads: nothing is
mounted, and nothing is written to the source.

## Running it

1. Choose the source:

    | Source | Use it for |
    |---|---|
    | **Disk** | A partition of a disk or image in the drive list. The usual choice: profiles from another computer open despite their permissions |
    | **Folder** | Files already copied out: a volume's root, `Users`, one profile, or registry hives side by side |
    | **File** | One registry hive, such as an `NTUSER.DAT` |

2. Choose the topics in **Settings…**.
3. Click **Analyze**. The Log tab says which system was found and what each topic can read.

When you copy registry hives out yourself, take their `.LOG1` and `.LOG2` files too. They can
hold the newest changes.

## Topics

| Topic | Finds on Windows |
|---|---|
| **Accounts** | Profiles with their last logon and logoff; Microsoft, OneDrive, Office and Outlook accounts; local accounts with their password hints |
| **Device & networks** | Windows version and install date, computer name, time zone, last shutdown; every network joined, with first and last connection |
| **Browser accounts** | Accounts signed in to in Chrome, Edge, Brave, Vivaldi, Opera and Firefox; user names saved for sites |
| **Backups & cloud** | OneDrive, Google Drive, Dropbox and iCloud; iPhone backups; File History; the Recycle Bin; shadow copies |
| **Disks & encryption** | Every disk connected, with its serial number; disk errors; unexpected shutdowns; BitLocker events |
| **Folders opened** | Folders opened in Explorer, also on USB disks, phones and network shares, and folders deleted since |
| **USB devices** | USB disks, phones and cameras, with serial number and first and last connection; which user mounted which disk |
| **Recent files** | Files each user opened, with full path and the disk they were on, also files deleted since |

On **Linux** the same topics read the system's own files: accounts and logons, disks and USB
devices, networks, browsers, recent files, shell history and the Trash.

On an **EFI partition** or a Linux **`/boot`**, *Device & networks* shows the boot loaders,
Windows' boot entries, the installed kernels and GRUB's menu.

## Reading the results

Each row says where it was found and what kind of finding it is:

- **fact**: a value stored on the computer
- **inference**: a conclusion drawn from it. Hover the row to see why

Times are in UTC. An address found under *Address in a value* is a lead worth a look, not proof
of an account. What a cloud holds is as of its last sync on this computer.

## Questions it can answer

| Question | Look at |
|---|---|
| Which account is this Office licensed to? | Accounts: the Office licence |
| Who used the computer, and until when? | Accounts: the profiles |
| Are the files anywhere else? | Backups & cloud |
| Which external disk was it? | USB devices, Disks & encryption |
| When did the disk start failing? | Disks & encryption: the disk errors |
| Which files should be recovered first? | Recent files, Folders opened |

## The report

**Export report…** writes one HTML file: a summary, the findings, everything with a date in
order, and every file read with its MD5. It opens offline. It holds personal data, so
handle it as you handle the case.

## What it does not read

- Passwords. For browsers, only the site and the user name are shown.
- The contents of a shadow copy or an encrypted phone backup.
- Deleted registry keys and deleted rows of a browser's database.
- macOS: the system is recognised, but nothing is read from it.
- On Linux, the systemd journal and compressed logs. Newer systems keep most of their log there.
