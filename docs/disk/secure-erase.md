# Secure Erase

Secure Erase overwrites a whole disk. Select the disk and click the red **Secure Erase** at the
right of its toolbar.

!!! danger "Everything on the disk is lost"
    There is no undo. Stopping an erase does not bring back what was already overwritten.

The system disk, image files, virtual disks, and a disk that a case or a test holds are not
offered.

## Erasing a disk

1. Check that the right disk is chosen, and click **Erase**.
2. Compare the name, size and serial number in the window with the disk's label.
3. Choose what to overwrite with:

    | Pattern | Writes |
    |---|---|
    | **00** | Every byte 00: the disk reads as empty |
    | **FF** | Every byte FF: as an erased flash page reads |
    | **LBA number** | Each sector filled with its own number, so a sector written to the wrong place can be told later |

4. Tick **Verify by reading** to read the whole disk back and check every sector. It takes
   about twice the time.
5. Type `ERASE` and click **Erase**.

## When a sector cannot be written

The erase waits and asks:

- **Continue** leaves the sector and asks again at the next one that fails.
- **Continue, don't ask again** goes on to the end.
- **Stop** ends the erase there.

Every sector that could not be overwritten is in the log, with its LBA. It may still hold its
old data. Save the log if you need a record.

If the disk disconnects, the erase stops there.

## SSDs and flash cards

Overwriting reaches only the sectors the disk shows. An SSD or a flash card also has spare
blocks out of its reach, and these can hold old data. On such a disk this is NIST SP 800-88
**Clear**, not **Purge**. Where a purge is required, use another method.
