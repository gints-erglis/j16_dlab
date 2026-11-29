# Mount Protection

**Tools ▸ Mount Protection** stops Windows from mounting the disks you attach, so an
evidence disk comes up with no volume mounted and no drive letter, while J16 Data Lab still
reads it raw.

!!! warning "It changes Windows settings for the whole computer"
    The settings stay until you switch Mount Protection off, also after a restart, and they
    apply to every disk you attach, your own included. While it is on, nothing can be
    written to a USB disk, an image you are making included. Switch it off before
    uninstalling J16 Data Lab.

## Switching it on

Click the switch so it shows **ON**. Windows asks nothing; the application runs with
administrator rights already. It sets:

| Setting | Becomes | Effect |
|---|---|---|
| SAN policy | Offline All | A disk attached afterwards comes up offline: no volume mounted |
| Automount | Off | No drive letter for a new volume |
| USB write protection | On | USB storage attached afterwards is mounted read-only |

USB write protection is there because Windows mounts a USB stick or card reader whatever
the SAN policy says, and so is a disk Windows has seen before.

Switching it on also makes Windows forget the drive letters of disks that are not attached
(`mountvol /R`), so a disk it knows does not get its old letter back. While it is on, a disk
that comes up online anyway is taken offline as soon as J16 Data Lab sees it.

The switch shows a third state, **partly on**, when only some of the three settings are
set, for example after one was changed outside the application. Hover it to see which.

## Switching it off

Click the switch so it shows **OFF**. The three settings go back to what the computer had
before Mount Protection was switched on.

## The disk list

The list shows every physical disk:

| Column | Shows |
|---|---|
| Windows | **Online** (Windows may mount it; in the warning colour) or **Offline** |
| Read-only | **Yes** (the disk's read-only attribute), **USB policy** (USB write protection covers it), or **No** |
| Note | *System disk*, the drive letters it is mounted on, and who holds it (a case, a Read test) |

For a selected disk:

- **Online** lets Windows mount it. For your own disks, never for evidence.
- **Offline** makes Windows dismount its volumes and leave it alone. It still reads raw in
  J16 Data Lab.
- **Read-only** / **Writable** sets the disk's read-only attribute. Windows then refuses
  writes to it.

The system disk cannot be taken offline: Windows runs from it.

## What it does not do

!!! danger "It protects a disk attached after it is turned on"
    Windows writes to a disk as it mounts it: the NTFS log, the dirty bit,
    *System Volume Information*. A disk that was already mounted has been written to, and
    taking it offline writes again as it dismounts. **Switch Mount Protection on first,
    then attach the evidence.**

- It is software, not a hardware write blocker. Where the rules of your work need a write
  blocker, use one.
- It does not stop other programs that open the raw disk for writing.

## Checking it on your computer

Before relying on it, test it once with a USB stick that is not evidence:

1. With Mount Protection off, take the stick's MD5 (for example by imaging it in a case).
2. Switch Mount Protection **ON**, then attach the stick. It gets no drive letter, and the
   list shows it **Offline**.
3. Take the MD5 again. It is the same.
4. Switch it **OFF**. The stick can be written to again once it is reattached.
5. Optionally, switch it **ON**, restart the computer, and check that the switch still shows
   **ON**.
