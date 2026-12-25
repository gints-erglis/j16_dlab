# Partitions

The Partitions tab shows how a disk is divided, checks its partition table and what it boots
from, and repairs what the checks find wrong. Select a disk and click **Partitions** on its
toolbar.

J16 Data Lab reads the table from the disk itself, not from Windows' list, so it also shows
partitions Windows does not.

!!! warning "Repair and Restore write to the disk"
    Everything else on this tab only reads. When the disk's data matters, image the disk
    first.

## Table

Whether the disk uses MBR or GPT, its sector size, and the size it reports. For GPT, both
copies of the table with their checksums, the disk GUID and the protective MBR.

**Partition data** says whether everything could be read. If a sector cannot be read, the
reading stops and asks whether to go on. A disk with read errors is best imaged first; then
read the partitions of the copy.

If the table was written for a larger disk than this one reports, the disk may be a clone to
a smaller one, or a USB bridge or a Host Protected Area may be hiding its end. What lies past
the reported end cannot be read until the disk reports its full size.

## Partitions

Every entry, where it starts and ends, its type and name, the file system found in it, and
the gaps between entries.

- **Double-click** a partition to open it in Files, also one Windows does not list.
- **Right-click** for *Open in Files* and *Show in Hex*.
- **Open LVM volumes**, on an LVM2 partition, opens each logical volume as a disk.

A row marked **found, no table entry** is a file system in space that no partition covers:
its entry was removed. **Restore table entry** in its menu puts the entry back. This writes
to the disk straight away, without a further question, and keeps an undo file.

## Health: the table

| Check | Passes when |
|---|---|
| Protective MBR | A GPT disk's first sector has the one 0xEE entry over the disk |
| GPT CRCs | Each copy's header and entries match their checksums |
| Backup GPT | The second copy is at the disk's last sector and says what the first says. It is misplaced after a clone to a larger disk |
| Disk size | Nothing lies past the end of the disk. It does after a clone to a smaller disk, or on a fake card |
| Overlap | No two partitions share sectors |
| Alignment | Partitions start on 1 MiB, or on a physical sector. The disk is slow when they do not |
| File system size | Each file system fits in its partition |
| Missing entries | No file system lies in space without an entry |
| Unused space | No stretch of 128 MiB or more is outside the partitions. One can be a deleted partition, worth a scan, or the sign of a clone to a larger disk |
| Same GUIDs | No other attached disk has the same GUIDs. A clone does, and Windows sets one of the two offline |

## Health: boot

| Check | Passes when | If not |
|---|---|---|
| EFI partition | The disk has one EFI system partition | With none, and no active partition, it is not a boot disk |
| ESP file system | It is FAT and opens | The firmware reads nothing else |
| Boot loaders | The systems' loaders are there, and the fallback `EFI\BOOT\BOOTX64.EFI` | Without the fallback the disk may not start in another computer |
| Windows BCD | The partitions it names are on this disk | Error `0xc000000e`, typical of a clone with new GUIDs |
| GRUB | The file system it looks for is on this disk | The `grub rescue>` prompt |
| Storage drivers | Windows starts its NVMe and AHCI drivers at boot | Stop error `0x7B` after a move to another controller |
| Legacy boot | The disk does not depend on legacy (CSM) boot | New firmware has dropped it |

Under each check is what was read (facts), then what it means (inference).

## Repair

**Repair** offers only what this disk's checks ask for:

- the backup GPT, written from the primary; on a larger disk, the table is grown to it
- the primary GPT, written from the backup
- the protective MBR
- the GUIDs, or the MBR signature, that the Windows BCD names
- a fallback loader, copied into the EFI partition

Each repair first says which sectors change and which checks pass afterwards. **Cancel** is
the default. The old sectors go to an undo file, the new ones are read back, and the checks
run again. The Log has it all.

Repair is not available on:

- the system disk
- an image file or a virtual disk
- a disk held by a case or a test
- a disk with read errors: image it and repair the copy

## Save and Restore

**Save** writes the sectors the table lives in to a `.j16table` file. It works on any disk or
image, and is worth doing before you change anything.

**Restore** takes either kind of file:

- `.j16table` puts back a saved table
- `.j16undo` undoes a repair

Only the sectors that differ are written. Restore warns when the file came from another disk.
An undo file is refused when the disk no longer holds what that repair wrote.
