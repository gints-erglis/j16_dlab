# Disk Test

Disk Test measures how a disk reads and writes, finds its weak places, and checks that it is
as large as it says. Select a disk and click **Disk test** on its toolbar. For one partition,
right-click it and choose **Read test**.

!!! danger "Some tests write to the disk"
    Sequential write, the SMR check and the full capacity check **destroy what they write
    over**, also when stopped early. The quick capacity check puts back what it wrote, but
    data can be lost if the disk is unplugged or the computer loses power or sleeps while it
    runs. Never run any of them on evidence.

## Which test

| You want to know | Test | Disk's data |
|---|---|---|
| Are there bad or weak sectors? | Sequential read | Only read |
| How fast does it reach scattered data? | Random access | Only read |
| Is the port, cable or adapter the bottleneck? | Burst rate | Only read |
| How fast does it write, and when does its cache fill? | Sequential write | **Lost** |
| Is it as large as it says? | Capacity check (quick) | Put back afterwards |
| Is it as large as it says, with proof? | Capacity check (full) | **Lost** |
| Is it a shingled (SMR) hard disk? | SMR check | **Lost** in the first 64 GiB |

The tests that write run only on a whole physical disk that is not the system disk, and only
after a question. Those that destroy data ask you to type `ERASE`.

## Running a test

Choose the test and click **Start**. While it runs it has the disk to itself: Hex, Files,
cases and Secure Erase leave it alone.

Each run is a row in **Runs**. Its checkbox shows or hides its lines on the chart, so runs can
be compared. Select a run to see its details. **Save** writes every run to a text file.

**Stop** keeps the result so far. The quick capacity check still puts back what it wrote.

If the disk disconnects, the test stops there and marks nothing as bad. Connect it and run the
test again.

## Sequential read

Reads the disk or partition from start to end and times every read.

| Chart | Shows |
|---|---|
| Speed | MB/s along the disk. A hard disk slopes down, flash stays flat. A dip is a weak or remapped zone, a red dot a read error |
| Response | Each stretch in the colour of its slowest read, from under 5 ms to 500 ms or more |
| Entropy | What the bytes are: black for zeros, blue for low, red for near-random (encrypted, compressed or wiped) |

The list has the read errors and the reads of 500 ms or more. Click the graph, or double-click
a row, to open the place in [Hex](../hex.md).

## Random access

Reads 4 KiB at random places for 30 seconds and shows the access time and IOPS. Each dot is
one read: where on the disk across, how long it took up. The histogram at the right counts
them, with a dashed line at the median.

A hard disk typically takes 8–15 ms, flash under 1 ms. Reads of 100 ms or more are listed: a
hard disk that is retrying, or a controller that stalls.

## Burst rate

Reads one place again and again, so the data comes from the disk's cache. The result is what
the link carries, and takes seconds.

| Link | Typical |
|---|---|
| USB 2.0 | about 40 MB/s |
| USB 5 Gb/s | about 400 MB/s |
| SATA 1.5 / 3 / 6 Gb/s | about 140 / 280 / 550 MB/s |

Run it before a long image. If it is too slow, try another port (USB 3, not through a hub),
cable or adapter.

## Sequential write

Writes the disk from its start and times every write. Flash is fast while its cache takes the
writes, then falls to what the flash itself sustains. A dotted mark shows where the speed
falls for good, with the speed before and after. Once it has fallen, you can stop.

Writes of 500 ms or more are listed.

## Capacity check

Finds fake cards and disks that report more than they hold.

- **Quick** writes 1 MiB at up to 250 places, reads them back, then puts back what was there.
  It takes minutes. It is a sample, so some fakes can pass.
- **Full** writes every sector with its own marker and reads them all back. This is the proof,
  and takes as long as writing and reading the whole disk.

| Colour | Means |
|---|---|
| Green | The place kept its own data |
| Red | Not real: it holds what was written to a lower address |
| Orange | It kept nothing written to it |
| Grey | Full check: written, not read back yet |

A dashed line shows where the real capacity ends.

## SMR check

!!! note "Experimental"
    The numbers it judges by have not yet been measured on real disks. Read its verdict as a
    hint.

A drive-managed SMR disk cannot rewrite 4 KiB in place. It is fine for archives, but slow for
a RAID rebuild or for imaging onto it.

The check writes 4 KiB at random places in the first 64 GiB for 5 minutes. It weighs what it
sees with the makers' lists of SMR models and with TRIM on a rotating disk. A large cache can
hide SMR for that long, and flash is not judged.
