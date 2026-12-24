# Changelog

All notable changes to J16 Data Lab are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com), and the
project uses [Semantic Versioning](https://semver.org) (`vMAJOR.MINOR.PATCH`).

## [0.11.1] - 2026-12-24

### Fixed
- A disk that disconnects while it is read or written is no longer taken for bad sectors:
  Disk tests, Quick scan, Full scan and Secure Erase stop there, mark nothing, and log a red
  "Disconnected at LBA …" line.
- Copy and Submap copy stop when the source disconnects and continue once it is back
  (matched by serial, also at another disk number).
- SMART no longer runs PowerShell: temperature, hours, cycles and wear come from the disk
  (NVMe health log, ATA device statistics, the driver's temperature); a running self-test
  is polled for its progress only. An NVMe critical warning marks the disk Critical.
- Mount Protection reads and sets the SAN policy through the Storage API directly, not
  PowerShell.

## [0.11.0] - 2026-12-18

### Added
- Terminal (built-in plugin): a classic terminal for a drive's serial diagnostic port; control
  keys (Ctrl+A, Ctrl+Z…) go to the drive; Settings: port, speed, what Enter sends, local echo,
  font size, colours.
- Terminal scripts in folders; bundled ones read-only (Copy to my scripts), View shows a
  script; a failed step is a red Log line.
- Terminal Capture (to a file) and Y-Modem Receive; the terminal's notes go to the Log.
- The drive list is read again after the terminal switches a drive offline or back
  (plugin API 1.13).
- Partitions: the first read error stops the read and asks whether to go on; a red
  "<disk> - Read error (LBA …)" Log line, "Partition data" in the Table, Repair off for a disk
  with bad sectors.

### Changed
- A started copy asks Continue (skip what was tried) or Repeat.
- Copy and scan do not run at the same time.
- Lock Source is red and reads Unlock Source while locked.
- Scans read the case's copy where the source fails; a failed read no longer marks a good
  range bad.
- Sector map auto scroll follows the sector being read and stays on when scrolling.
- A disk that does not answer no longer holds up the drive list; it is listed as Not
  responding and cannot be opened until it answers.
- Partitions: no false protective-MBR warning for a maximum-size 0xEE entry; shorter EFI
  findings; tables without their own scroll bar.

## [0.10.0] - 2026-12-16

### Added
- **Partitions tab** (the Drive view's Partitions button): the MBR or GPT as written on the
  disk, both GPT copies, gaps, space past the end of the disk, and what each partition holds.
  A file system with no table entry is found and listed ("found, no table entry").
- Health checks of the table: protective MBR, GPT CRCs and backup, disk size, overlap,
  alignment, file system size, missing entries, unused space, GUIDs shared with another disk.
- Boot checks: the EFI partition and its loaders, the fallback loader, the Windows BCD
  (0xc000000e after a clone), GRUB's search UUID (grub rescue>), Legacy boot, and the storage
  drivers in Windows' registry (0x7B after SATA to NVMe or RAID/VMD to AHCI).
- Repair (only what the checks found wrong): backup GPT from the primary (also grown to a
  larger disk), primary from the backup, protective MBR, the old GUIDs / MBR signature for
  the BCD, a fallback loader in the EFI partition; a lost entry given back. Save and Restore
  of the whole table. Each write asks first, keeps an undo file and is read back.
- Partitions Help (the i button).
- LVM: Open LVM volumes on an LVM2 partition opens each logical volume (linear or striped,
  across disks) as a disk; its Disk tab shows the physical and logical volumes and the
  metadata history. Close volume closes it.
- Artefact Analyzer reads Linux systems (accounts, logons, networks, disks and USB devices,
  browsers, recent files, shell history, Trash) and boot partitions (EFI and /boot: loaders,
  BCD entries, kernels, GRUB's menu).

### Changed
- Partition cards show the file system (Ext4, FAT32, LVM) where there is no label, always in
  the same place.
- Image files and virtual disks get their partitions from the table on them.

## [0.9.2] - 2026-12-05

### Added
- Plugins can show the same help window as the application's views (plugin API 1.12).

### Changed
- A plugin made for an older application version installs; one that needs a newer
  application is refused with "update J16 Data Lab first".
- Buttons that open a menu show a chevron after their label.
- Number fields can have − and + at their sides (a stepper).

## [JPEG Repair 0.4.0] - 2026-12-05

Plugin update; requires J16 Data Lab 0.9.2.

### Added
- Repair finds single flipped bits and puts them back; each is listed with its byte and bit.
- Exif tab: every EXIF field with its place in the file, and the camera's thumbnail.
- Cuts the camera made before writing a whole file are found, with what proves it
  (one pixel line, off the block grid, also in the EXIF thumbnail).
- Save repaired: JPEG or PNG, the picture alone, or (expert) with a marked copy or a mask and
  a report; bits only put back are saved as the file itself.

- Help (the toolbar's i button): what the view shows and what its words mean.
- Missing data stays black and is named (rows, pixel rows, about how much data);
  Fill gaps interpolates it instead.
- Tools tab: set where the picture breaks, shift what follows it and set its colour by hand;
  the repair runs again and the report says what was set by hand.

### Changed
- Hex shows the bytes on its own background, no longer tinted.
- Repaired MCUs are unchanged, substituted, guessed or lost.
- The Info tab is in sections (File, Repair, Defects, Notes); the facts are a table.
- The Exif tab scrolls; the thumbnail is shown pixel for pixel.
- Opening files selects the first one opened.

### Fixed
- A block missing in the middle no longer leaves a repeated or sideways-shifted band;
  the colour below it may be off and the repair says so.
- A picture whose end is missing is kept as the file has it, the bottom black and named.

## [0.9.1] - 2026-12-04

### Fixed
- Hex search on a disk over 32 GB: the 2nd and later hits, and Go to, land on screen.
- The mouse wheel in Hex scrolls 3 rows on every disk.
- USB sticks and memory cards say SMART support: No; the SMART button only for drives
  that have SMART (not sticks, cards, images or virtual disks).

### Changed
- Structure colours: only the selected fields are coloured in the hex viewers, each in its
  chip's colour; Ctrl/Shift+click for more than one. The show/hide colours button is gone.

### Added
- Preferences > Hex: read the disk only when the scroll bar stops (off by default).

## [0.9.0] - 2026-11-30

### Added
- **Disk test** replaces Read test on the drive toolbar: several tests of one disk, each run
  a row in *Runs* in its own colour, shown or hidden on one chart; *Save* writes every run;
  **Disk Test Help** explains each test. A partition's *Read test* opens the read-only tests.
- **Sequential read**: the v0.8.0 read test under its new name.
- **Random access**: 4 KiB reads at random places for 30 s; access time, IOPS, a dot chart
  and a histogram; reads of 100 ms or more listed. Read-only.
- **Burst rate**: one place re-read from the disk's cache; what the link carries (USB 2.0,
  SATA 1.5 Gb/s and so on) and the least time a full image can take. Read-only.
- **Capacity check** for fake cards and disks: quick (1 MiB at up to 250 places, put back
  afterwards) and full (every sector written and read back; ERASE typed first).
- **Sequential write**: every write timed; where a disk's SLC/DRAM cache ends, with the
  speed before and after; stalls listed. ERASE typed first.
- **SMR check** (experimental): random 4 KiB writes in the first 64 GiB for 5 minutes,
  weighed with the makers' SMR model lists and TRIM on a rotating disk. ERASE typed first.

### Safety
- Tests that write run only on a whole physical disk that is not the system disk, ask
  first (Cancel by default), and hold the disk so nothing else reads it meanwhile.

### Changed
- Menus: View removed; Preferences under File, Manage Plugins at the end of Tools.
- The bottom panel (Log, Tasks) collapses to its tab bar.
- A mask with a spinner over the drive list while it scans.
- Drive letters as badges on the drive and partition cards.
- New logo and icon; smaller window buttons; quieter Log and status bar; About's legal
  notice in a scrolling box; one button style in every dialog.

## [0.8.1] - 2026-11-29

### Added
- **Hex Help**: the info button at the right of Hex's toolbar opens a short reference to
  Go to (hex offset, `#250` / `LBA 250` for a sector, `+` / `-` steps from the cursor),
  the kinds of Find, the search buttons and the status bar.

### Changed
- Secure Erase is red and at the right edge of the drive toolbar, apart from the buttons
  that only read.
- Read test's graph: the speed line is green, and the unit sits in front of the top
  number of the scale.
- Artefact Analyzer's source takes the width it needs instead of the whole page.

## [0.8.0] - 2026-11-28

### Upgrade note
- **Mount Protection changes Windows settings for the whole computer** (SAN policy,
  automount, USB write protection) and they stay set, also after a restart, until it is
  switched off. While it is on, nothing can be written to a USB disk. Switch it off in
  *Tools > Mount Protection* before uninstalling.
- The v0.7.0 plugins work with this version. Only JPEG Repair has a new version (0.3.1).

### Added
- **Tools > Artefact Analyzer**: what a Windows computer remembers about its users, read
  from a partition, an image, a folder of copied files or a single registry hive, without
  mounting or writing anything. Profiles with last logon and logoff; Microsoft, OneDrive,
  Office, Outlook and local accounts (with password hints); browser accounts and the user
  names saved for sites (not the passwords); OneDrive, Google Drive, Dropbox, iCloud,
  iPhone backups, File History, the Recycle Bin and shadow copies; folders opened in
  Explorer (ShellBags), USB devices, recent files, BitLocker and disks from the event
  logs. Each finding says where it was found and whether it is a stored value or a
  conclusion. *Export report..* writes one HTML file.
- **Read test**: a disk or a partition read end to end, from the drive toolbar or a
  partition's menu. A speed graph (dips are weak or remapped zones, read errors red dots),
  strips of the slowest read and of what the bytes are (zeros to near-random), and a list
  of errors and reads of 500 ms or more with their LBA, each opening the place in Hex.
  While it runs it holds the disk, as a case does, so the timing is the disk's own.
- **Tools > Mount Protection**: Windows stops mounting the disks attached afterwards. *ON*
  sets the SAN policy to Offline All, turns automount off, turns USB write protection on
  and makes Windows forget the drive letters of disks not attached; *OFF* puts back what
  the computer had before. It protects a disk attached **after** it is turned on, and is
  software, not a hardware write blocker.
- **Secure Erase** on the drive toolbar, for a disk that is not the system disk: zeros,
  FF or each sector's own LBA, an optional read-back, and a list of every sector that
  could not be overwritten. On an SSD or a flash card it is NIST SP 800-88 *Clear*, not
  *Purge*.

### Changed
- **Find in Hex pauses after the first hits** (5, set in *View > Preferences > Hex*, or
  *Never*); play finds as many more, the down arrow past the last hit finds the next one,
  pause holds a search without losing its hits, and play searches from the cursor if it
  was moved further on. No more stop at 1000 hits: all are counted, the first 100 000 kept.
- Hex's status bar shows the search's progress and speed at the right, and the LBA and
  byte offset from the start of the disk as plain numbers; the partition and file-system
  names are gone from it. Other Find hits are in a sand colour, the current one in the
  accent colour. The Hex refresh button is gone.
- The Tools menu is in groups; Preferences has its sections as tabs down the left.

### Fixed
- **JPEG Repair 0.3.1: a photo that has lost its first two bytes is no longer shown as its
  thumbnail.** A file whose start-of-image marker (FF D8) is gone, but whose header is
  intact, was decoded from the EXIF thumbnail's FF D8 and called whole at 160 x 120. Now
  the photo itself is decoded, the verdict says the marker is missing, and *Save
  repaired..* writes the whole picture.

## [0.7.0] - 2026-11-20

### Upgrade note
- **The plugins need a licence file and a new version.** Video Assembler, NAND
  Reconstructor, RAID and JPEG Repair each need a licence file for the computer they run
  on. The plugin interface changed: the v0.6.0 plugins do not install on this version.
  Use Video Assembler 2.3.0, NAND Reconstructor 1.4.0, RAID 0.2.0 and JPEG Repair 0.3.0,
  from *Plugins > Install..* after upgrading.

### Added
- **Licensed plugins.** Without a licence file a plugin's view shows the computer's code;
  enter it on the licence's downloads page, download the licence file and load it (or
  drop it on the view). A licence covers the versions released until its updates end;
  those keep working afterwards. The check runs on the computer and sends nothing.
  *View > Plugins* shows whom each licence is for and until when updates are included.
- **JPEG Repair plugin, first version (0.3.0):** decodes a damaged photograph MCU by MCU
  and shows which parts came from the file, where decoding broke and what is missing.
  Restart markers let decoding pick up after the damage. *Repair* puts back what follows
  the damage, also without restart markers, corrects the colour shift, fixes single-bit
  errors and a wrong picture size in the header, and saves a PNG with a mask of where
  each part came from. Reads baseline and progressive JPEG.
- **Structure Viewer reads video files**: MP4/MOV, AVI, MPEG-TS/M2TS, MKV/WebM and raw
  H.264/H.265 streams, as a tree beside the bytes, the template picked by the file's
  signature. Files of any size open at once (only what is shown is read). Each tree
  marks what a recovery needs to know: a box or chunk cut at the end, an index that
  points outside the file's media data, a missing moov or Cues, a partial TS packet,
  and the first NAL units of the video. The templates are in [`templates/`](templates/).
- **Structure Viewer reads images**: JPEG, PNG and BMP. JPEG: Exif camera, serial number,
  dates, GPS position and thumbnail; restart markers out of order or missing, no end of
  image, another JPEG inside the scan, an MPF second image or a motion-photo video after
  it. PNG: every chunk's CRC checked, so the damaged chunk is named. BMP: in a cut file,
  how many pixel rows are left and which part of the picture they are.
- **A disk in a USB enclosure shows its own model, serial number and firmware** instead of
  the enclosure bridge's, in the drive list and in a new case (SATA through most
  enclosures; NVMe through Realtek, JMicron and ASMedia bridges). A case made with the
  bridge's serial number still finds its disk.

### Changed
- Every list and table selects the same way: the whole row in the accent colour.

### Fixed
- **Copying from an attached Windows disk copied this computer's files.** Links in a
  Windows disk's user folders (*Application Data*, *My Documents*, a redirected
  *Desktop*) point at `C:`, and the filesystem browser followed them to the examiner's own
  disk. Links are now shown as *(link)* with their target, never opened or copied, and
  listed in the log. `.lnk` shortcuts are copied as files.

## [0.6.0] - 2026-10-31

### Upgrade note
- NAND Reconstructor: a *solution* is now a *project* (`<name>.j16prj`, the *Project*
  menu). An older `card.json` still opens and is kept as `card.json.bak` on the next save;
  a saved solution opens with *Project > Open project..*. The plugin interface did not
  change: v0.5.0 plugins still install, and the new ones install on v0.5.0.

### Added
- **J16 Timeline Viewer** (`TimelineViewer.exe`, Start menu): what happened to every file
  of a FAT32 card - made, rewritten, deleted, moved - ordered by the card's own evidence
  rather than its clocks. Each event is a fact or an inference and says where its bytes
  are. *Lanes* and *Table* views, HTML/CSV report. *Build from image..* reads a card's
  image file; *Open..* takes the timeline a NAND reconstruction wrote; in a case, a FAT32
  finding's *Timeline JSON..* writes one and opens it in the viewer. No administrator
  rights needed; a timeline is a file of its own, not part of a case.
- Recordings grouped by the camera's counter number; *unfinished* and *atypical* recordings
  and counter gaps marked against the form the card's recordings usually take; PC writes
  told from the camera's.
- Contradiction events (a creation time that changed, a write time that went back) and
  *Flash ahead* events (the flash holds a newer, larger copy of an entry than the image).
- **NAND Reconstructor 1.3.0:**
  - *Find recipe..* tests every known recipe on a card's own dumps (markers, key, chip)
    and puts each dump in its role. About 0.2 s; the right recipe scored 0.83, the others
    0.00.
  - The first *Assemble* derives the card's file-system checks from the image instead of
    needing a hand-written file.
  - Every video is assembled from one version of its data, and laid out by its own sample
    table: fragments, a file past the end of the volume, shared clusters, a stretch whose
    right version is another flash copy. 99.7 % of the video samples on the reference
    card came out right.
  - *Run > Timeline JSON..* writes a unit-mapped card's timeline for the Timeline Viewer.
  - The page table shows each sector as Data / SA / ECC.
- **Video Assembler 2.2.0:**
  - Finds a **recording without a header** - a card pulled while the camera recorded -
    by its H.264 frames alone, including runs with audio chunks between them.
  - *Repair using a reference file..* rebuilds on the reference's own index and **keeps
    the sound** (PCM); a Canon `.MOV` stays a `.MOV`.
  - *Join with its media (mdat)..* / *Join all headers with their media..* put a finished
    clip's header and media back together when they lie apart (Canon `.MOV` + `.DAT`).
    The media is picked by checking frames spread over the clip; all tracks are kept.

### Changed
- SD cards in USB card readers appear in the drive list, and the list still fills when
  the Windows storage service does not answer. Bus names for SD, MMC, SAS, RAID, iSCSI
  and virtual disks.
- NAND Reconstructor: *Date blocks* is now *Sort blocks (write order)..*.

### Fixed
- Writing an image to a card that came formatted wrote only the sectors before its
  partition and still reported success. The target's volumes are now locked and taken
  offline for the write, and a failed write stops the copy with the sector and the reason.
- The video scan joined a Canon header to the next clip's media and called it complete;
  a header is now kept with the media behind it only if its own frames are there.
- A header with an index but no media was labelled *no index*.

### Known limits
- The timeline reads FAT32 only. NAND layout by sample table covers MP4/MOV with the
  index at the start, on FAT32.
- Reference repair rebuilds PCM sound only (AAC is left out, video kept); B-frame streams
  lose their display order; H.265 references are refused.

## [0.5.0] - 2026-10-12

### Upgrade note
- **Update the plugins together with the application.** The plugin interface changed and
  *Plugins > Install..* refuses a package built for the old one. Use
  `VideoAssembler-plugin-v2.1.0.zip` and `NANDReconstructor-plugin-v1.1.0.zip` with this
  version; 2.0.0 and 1.0.0 are for v0.4.0 and earlier.

### Added
- **Repair and extraction of damaged Apple (APFS) filesystems inside a case.** A new
  **Repair** tab lists the container and its volumes, rebuilds a file tree that will not
  walk, and writes the result out - on a disk, an image or an assembled array. It opens
  with a map of how each part of the filesystem is known: read in place, taken from a
  surviving copy, computed, assembled from fragments, or gone.
- **FileVault unlock** in the case's Encryption tab. The key is held for the session and
  used by repair, extraction and scanning alike.
- *Parse filesystem* falls through to the repair engine when the normal reader cannot open
  an Apple filesystem, and lists its volumes in the same tree as everything else.
- A Full scan can read an encrypted Apple volume through the unlocked key, as a second
  reading of the same source, so deleted files inside it can be carved.
- Transparently compressed Apple files (LZVN) are decoded on extraction instead of being
  written out as an undecoded `.decmpfs` payload.
- **RAID plugin, first public version (0.1.0):** binds image files and physical drives into
  one virtual disk. First shape: an Apple Fusion Drive.
- **Edit map** on the case's Map tab: *Change status..* re-labels sectors over a range, and
  *Import bad sectors..* reads a ddrescue mapfile or plain start/length lines.
- **Tick boxes in recovered file trees** with *Export checked..* / *Extract checked..*; the
  folder layout is kept at the destination.
- Folders can be exported from a filesystem parsed in a case. The export measures the
  selection first and shows a percentage; the status bar names the file being written.
- **Resolve extents..** on a scan re-measures where carved files end without reading the
  medium again to find them.
- The Tasks tab shows a speed for scans.

### Changed
- A Full scan of an assembled array reads where the array's content actually is, and steps
  over ranges the source declares unreadable instead of failing through them.
- Full scan always records APFS structures; the option is gone from the scan dialog.
- The structure viewer is a tab of its own beside Hex, opened with *Parse structure* from a
  disk, partition or file.
- The Encryption tab appears only when the case has an Apple filesystem or an unlocked key.
- Carved files from a Quick scan are not offered for export until their ends are measured.
- Tasks tab: denser rows, Speed ahead of Progress, columns resize normally, speed averaged
  over three seconds.
- A damaged file extracted on its own goes to the same `!Problem` folder as the rest and is
  named in `extraction.log`.
- Refreshed look: framed panels, visible divider handles, file-type icons. Both themes.

### Fixed
- A Full scan asked to look for no file types was looking for all of them.
- The application no longer crashes when it is closed, or when a plugin is disabled.
- A scan no longer writes each finding to the case separately, which stalled the window on
  scans that found a great deal.
- Copying one large file from the filesystem browser reports progress and can be cancelled
  part way.
- A reverse copy shows its speed.

### Known limits
- *Import bad sectors..* does not read PC-3000's own map format yet.
- LZFSE and LZBITMAP compression are not decoded; such a file is written as its `.decmpfs`
  payload and named in `extraction.log`.
- The RAID plugin assembles Apple Fusion Drives only.

## [0.4.0] - 2026-09-07

### Added
- **Reassembly of fragmented JPEG photographs.** *Reassemble fragmented JPEGs..* on the
  findings tree's JPEG row. JPEG carries neither a checksum nor an index, so a join is
  accepted only when the whole reassembled file decodes from the start, across the join,
  to its last MCU and ends at EOI.
- Photographs whose catalogued length was too short are corrected in place: the decoder
  knows how many MCUs the image owes and can run past a marker the extent walk refused.
- **Reassembled (n)** group under each carved type, listing the files an assembler put
  back together with their size, piece count and the method that proved each one.
- **Validate..** on a carved file or a recovered file, answered by whatever the format
  allows: a ZIP by its CRC32s, an MP4 by its box tree and sample table, a JPEG by decoding
  it. A carved file is read through its fragments, so a rejoined photograph is checked as
  the file it would be exported as.
- Export subfolders **by type, then state** (`JPG/Continued`, `JPG/Fragmented`,
  `JPG/Damaged`), now the default. Every file lands in exactly one.
- **Case > recent cases**: the last ten, newest first. A case on a drive that is not
  attached is greyed rather than dropped.

### Fixed
- Photographs are no longer reported as damaged for three ordinary things a JPEG may do:
  ending with a restart marker before EOI, ending with a stuffed padding byte
  (`FF 00 FF D9`), or carrying more than 64 KB of headers as EXIF with a thumbnail does.
  On one 57 GB card these three accounted for roughly four thousand files.
- The SOURCE and DESTINATION cards in Case Info draw their border again; their style had
  been written for a selector that could not match.

### Changed
- Reassembly reads the medium once rather than once per file, and skips photographs already
  proved whole - on a photo library, most of the medium.
- Where a filesystem is known, its allocation unit may make the search finer, never
  coarser: a carver recovers what a filesystem has forgotten, and on a reformatted card the
  data predates its current geometry.

### Known limits
- **Progressive JPEG is not judged** - about one photograph in twenty. It is reported as
  not judged, never as damaged. Arithmetic-coded and lossless JPEG likewise.
- Two fragments remain the limit, and a second fragment that was overwritten is gone.

## [0.3.0] - 2026-09-05

### Upgrade note
- Update the Video Assembler plugin to **2.0.0**. An older copy still loads but registers
  a command the application no longer shows, so it appears to do nothing.

### Added
- Reassembly of bifragmented files: **Reassemble fragmented ZIP..** and **Reassemble
  fragmented MP4s..** on the findings tree's type rows. A ZIP join is proved by the
  archive's own CRC32; an MP4 join is checked against its sample table (which proves the
  layout, not the content).
- Verification of carved archives and video against their own indexes, which also reports
  a file whose structure is intact but whose data was overwritten.
- Export subfolders **by confidence** (`1-assembled` ... `6-unrated`), numbered so the
  trustworthy set sorts first. `manifest.csv` gained a `fragments` column.
- Full scan reports filesystem records when the Filesystems branch is selected.
- Update notice: a link in the status bar only when a newer release exists, an answer on
  demand in **Help > About**, and a toggle in **View > Preferences > Updates**. It sends
  nothing about the machine or its cases.

### Changed
- **Plugins no longer add commands to the case.** Everything the Video Assembler does is
  now in one view under **Tools**, over a drive or image chosen in the drive list. A case
  looks the same whether a plugin is installed or not.
- The video recovery engines moved into the plugin itself, so without the plugin the
  capability is absent rather than hidden.
- Tasks panel: Progress is a fixed-width column; Status takes the remaining space.

### Fixed
- The Filesystems checkbox in the scan dialog can be clicked in both scan modes; it was
  disabled in Full mode and showed a tick that could not be cleared.
- Stop now works for both reassembly tasks.

## [0.2.0] - 2026-09-02

### Added
- Full scan

### Changed
- Plugins UI

### Fixed
- SMART: Exit status is a bit mask, not an enum. Values combining "device open failed" with useful data were being discarded - which mostly affected dying drives behind USB bridges, exactly the ones that matter. The reader now judges the payload, not the status word, and treats smartctl's own DISK FAILING bit as a failure signal.
- SMART: Capabilities come from the device. Polling times and self-test support are read from the SMART data buffer the app already holds, so the Self-Tests tab works on USB bridges that smartctl cannot open at all.

## [0.1.1] - 2026-07-12

User-interface polish for the main window.

### Added
- Collapsible left navigation panel: a chevron button (next to Refresh) collapses
  it to a slim strip; click the strip's chevron to restore it.

### Changed
- The detail tabs (Drive, Hex, Preferences, Case) now share a single flat row.
  Opening Preferences or a Case no longer creates a nested second row of tabs.

### Fixed
- The main splitter no longer lets the left panel be dragged over the detail
  region and hide it — both sides keep a sensible minimum width, and the divider
  shows hover feedback.

## [0.1.0] - 2026-07-11

First public release (Windows x64, portable).

### Added
- Disk imaging (device → image/device) with a live sector status map.
- Quick scan: filesystem detection, file-type carving, and TSK-based
  filesystem recovery (browse and recover files/folders).
- Case workflow (`.j16case`): findings tree, hex + structure inspection,
  submap (targeted range imaging to a destination).
- S.M.A.R.T. health reading (via bundled smartctl) and disk info.
- Open a raw `.img` as a pseudo-disk; mount / unmount.
- Preferences (theme + configurable font sizes), persisted.
- **Structure Viewer** plugin (bundled): disk-structure templates (MBR/GPT).
- **Video Assembler** plugin (separate download): carve, classify, validate and
  reassemble fragmented MP4/MOV and CCTV/DVR footage, including orphan
  moov/mdat header↔body matching and reassembly.
