# Terminal

**Tools ▸ Terminal** is a serial terminal for a drive's diagnostic port, such as a Seagate's
F3 terminal. It can also run scripts and receive files from the drive.

!!! danger "A command can destroy the drive's data"
    Commands sent to a diagnostic port can erase the drive's firmware tables or its data for
    good. Run only what you know, and image the disk first when its data matters.

## Connecting a drive

You need a USB-TTL adapter that works at **3.3 V**, for example one with a CP2102, CH340 or
FT232 chip.

1. Wire the adapter to the drive's diagnostic pins. On a Seagate these are among the 4 pins
   beside the SATA connector.

    | Adapter | Drive |
    |---|---|
    | TX | RX |
    | RX | TX |
    | Ground | Ground |

    Never connect the adapter's 5 V or VCC pin.

2. Plug in the adapter. If its port is not in the list, click ⟳ to look again.
3. Set the speed and format. A Seagate uses 38400 and 8N1; older drives use 9600.
4. Power the drive and click **Connect**.
5. On a Seagate, press ++ctrl+z++. The drive answers with its `F3 T>` prompt.

While a drive is in diagnostic mode it does not answer Windows, so it can be shown as *Not
responding* in the drive list. The list is read again after ++ctrl+z++ and ++ctrl+r++.

## Typing

Click the screen and type. Each key goes to the drive at once.

| Key | Does |
|---|---|
| ++enter++ | Sends the line end: CR, or as set in Settings |
| ++ctrl++ and a letter | Sends that control character |
| ++ctrl+c++ | Copies when text is selected, otherwise goes to the drive |
| ++ctrl+v++ | Sends the clipboard's text to the drive |

What you type shows when the drive echoes it. For a device that does not, turn on **Local
echo** in Settings, where you also set the font size, the colours, and what ++enter++ and
++backspace++ send. Local echo is off again each time the Terminal is opened.

What the terminal itself has to say, such as *connected*, a script's steps or an error, goes to
the Log tab below, not to the screen.

## Keeping what the drive sends

- **Log** writes everything the drive sends to a file, byte for byte, until you press it again.
- **Receive** takes a file by YMODEM into a folder you choose, under the name the drive gives.
  Start the transfer on the drive, then click **Receive** when it says it is ready to send.
- **Save screen…**, in the screen's right-click menu, saves the text on the screen.

## Scripts

A script sends commands and waits for the answers. Select one and click **Run**, or
double-click it. It connects first when needed. If a step fails, the script stops and the
reason is a red line in the Log.

Look at a script with the eye button before you run it for the first time. One marked with a
warning sign says that it writes to the drive; it shows what it sends and asks first.

!!! warning "The mark is the author's word"
    The Terminal does not check what a script's commands do. A script without the mark can
    still write to the drive.

The scripts that come with the application are read-only. **Copy to my scripts** in their menu
makes a copy you can change. Add your own with **+**, or copy `.j16t` or `.txt` files into the
scripts folder. A sub-folder shows as a group.

### Writing a script

A script is a text file with one command on a line:

```text
#! name: Seagate F3: enter the terminal
#! description: Ctrl+Z until the drive answers with its prompt
#! baud: 38400

# The drive must be powered and wired.
echo Asking for the prompt
ctrl Z
wait "T>" 5
echo The drive answered.
```

The `#!` lines describe it:

| Line | Sets |
|---|---|
| `#! name:` | Its name in the list |
| `#! description:` | What it does |
| `#! baud:` | The speed it connects at |
| `#! writes: yes` | It changes the drive: the Terminal asks before running it |

The commands:

| Command | Does |
|---|---|
| `send TEXT` | Sends TEXT and the line end |
| `sendraw TEXT` | Sends TEXT alone |
| `ctrl Z` | Sends a control character |
| `wait "T>" 5` | Waits until `T>` has come since the last send, at most 5 seconds |
| `timeout 20` | Sets how long `wait` waits when it does not say; 10 seconds at first |
| `sleep 500` | Waits 500 ms |
| `baud 115200` | Changes the port's speed, after a command that changed the drive's |
| `lineend crlf` | Sets what `send` adds: `cr`, `lf`, `crlf` or `none` |
| `echo TEXT` | Writes a line in the Log tab |
| `confirm TEXT` | Asks before going on; Cancel stops the script |
| `# …` | A comment |

Put TEXT in quotes to keep spaces at its ends. `\r`, `\n`, `\t`, `\\`, `\"` and `\xHH` are
escapes.
