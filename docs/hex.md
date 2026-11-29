# Hex

The Hex tab shows the bytes of the selected disk, partition or image file. It only reads:
nothing in Hex writes to the source.

The ⓘ button at the right of the toolbar opens **Hex Help**, a short version of this page.

## Go to

Type where to go in **Go to** and press ++enter++.

| Type | Goes to |
|---|---|
| `1F400` · `0x1F400` · `1F400h` | A byte offset, in hex, as in the address column |
| `#250` · `LBA 250` | Sector 250, in decimal, counted from the start of the disk |
| `+200` · `-0x10` | A step from the cursor, in bytes (hex) |
| `+#1` · `-LBA 8` | A step from the cursor, in sectors |

Spaces and commas in the number are ignored. The field turns red when what was typed is not
a number or lies past the end.

!!! note "An LBA is always the disk's"
    In a partition, the address column counts from the start of the partition, but an LBA
    still counts from the start of the disk, as the partition table and other tools do.
    `#2048` on a partition that starts at sector 2048 goes to the partition's first byte.

## Find

Type what to find, choose its kind in the field's menu, and press ++enter++. The search runs
from the cursor (or the top row, when nothing is selected) to the end.

| Kind | Example | Finds |
|---|---|---|
| **Hex** | `FF D8 FF` | These bytes; the spaces are optional |
| **Text** | `ntfs` | ASCII / UTF-8 text; A–Z in any case |
| **UTF-16** | `Users` | Text as Windows stores names (UTF-16 little-endian); A–Z in any case |

The first hit is shown as soon as it is found. The toolbar keeps only the count,
for example *14 / 371*; how far the search has got and how fast are at the right of the
status bar (*Searching… 37% · 120 MB/s*).

### Pause and go on

A short pattern can match everywhere, and often the first few hits are all that was wanted.
So a search **pauses after 5 hits**:

- **Play** finds 5 more;
- **Next** past the last hit finds just one more;
- **Pause** holds a running search at any time, keeping its hits;
- **×** clears the search.

To search from somewhere else, put the cursor further on while the search is paused:
**Play** then searches from the cursor instead of where the search stopped.

How many hits before it pauses is set in **View ▸ Preferences ▸ Hex** (1 to 100, or
*Never*). There is no limit on hits: all are counted, and the arrows step through the first
100 000.

The current hit is in the accent colour, the other hits in sand.

### When a search stops early

A search stops where the source cannot be read. The status bar then says
*Search stopped: unreadable at 0x…*, and the hits before it stay.

## Status bar

| Shows | Meaning |
|---|---|
| **LBA** | The sector of the cursor (or of the top row), in decimal, from the start of the disk |
| **Offset** | The byte of the cursor, in decimal, from the start of the disk |
| **Selection** · **Length** | Where the selection starts (hex, as in the address column) and how many bytes it holds |
| right side | A search's progress, or why it stopped |

For an image file that is not a disk, only the offset is shown.

## Other

| | |
|---|---|
| `??` | A byte that could not be read. It is never shown as `00`. |
| ++ctrl+c++ | Copies the selected bytes as hex, `??` for unreadable ones |
