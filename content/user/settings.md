# Settings: uconsole.txt

**Audience:** user. You want to change how the image starts - before the first boot, from another computer, or later on the uConsole.

The card's small FAT partition (p2, labelled `R01_EFI`) holds one text file, `uconsole.txt`. FAT is the one partition Windows, macOS, Linux and most phones can open when the card is in a reader, so you can edit the file anywhere, much like `config.txt` on a Raspberry Pi. As the image ships it, the file sets nothing: every setting is there, commented out, with a line explaining it.

## The format

- One setting per line: `name=value`. Spaces around either side are ignored, and so are double quotes around the value.
- A line that starts with `#` is a comment. Remove the `#` in front of a setting to use it.
- Names are not case-sensitive. When a name is set twice, the last line counts.
- Line endings from Windows (Notepad) are fine.
- A value the image does not understand is ignored, the default is used, and a line goes to the kernel log (`sudo dmesg | grep uconsole-console-generator` shows what the last boot decided). A typo cannot stop the uConsole from booting.

The file is read, never executed.

## The settings

| setting | values | read | what it does |
|---|---|---|---|
| `console` | `kernel` (default), `kmscon` | every boot | the text console on the screen ([below](#console-kernel-or-kmscon)) |
| `hostname` | letters, digits and hyphens, at most 63, not starting with a hyphen | first boot only | the uConsole's name on the network |
| `timezone` | a name under `/usr/share/zoneinfo`, such as `Europe/Berlin` | first boot only | the time zone |

`hostname` and `timezone` are read once, at the first boot. Changing them later does nothing; use `hostnamectl set-hostname <name>` and `timedatectl set-timezone <Region/City>` instead. The older file `r01-firstboot.conf` (`HOSTNAME=`, `TIMEZONE=`) still works; where both files set a value, `uconsole.txt` wins ([First boot](first-boot.md)).

## console: kernel or kmscon

`console=kernel` is the kernel's own console with the Terminus font and a login on `tty1`. It is the default.

`console=kmscon` runs kmscon on `tty1` instead. kmscon draws with a TrueType font (CommitMono Nerd Font), so box-drawing, block and symbol characters line up in their cells. Terminal picture and map viewers need that, including the image's own `r01-image` and `r01-map --raster`: the kernel console's font has almost none of the block characters they draw with. kmscon and its font are installed in the image, so turning it on needs no network.

If kmscon fails, its own service starts the kernel console's login on `tty1` instead (`OnFailure=` in `kmsconvt@.service`; that fallback has not been seen happen). `tty2` (Ctrl+Alt+F2) is always a login on the kernel console, and so is the USB console ([Recovery](../recovery/recovery.md)).

To go back, delete the line or set `console=kernel`. Because the setting is applied fresh at every boot, the next boot is back on the kernel console.

## On the uConsole: uconsole-config

`uconsole-config` reads and changes the same file, so there is one place a setting lives:

```sh
sudo uconsole-config                         # what the file sets, and what tty1 runs now
sudo uconsole-config set console kmscon      # from the next boot
sudo uconsole-config set console kmscon --now   # now (this ends a login on the screen)
sudo uconsole-config set console kernel
sudo uconsole-config edit                    # the whole file, in $EDITOR
```

### If you manage tty1 with systemctl

Running `systemctl enable getty@tty1` or `systemctl enable kmsconvt@tty1` puts a choice in `/etc`, and a choice in `/etc` wins over `uconsole.txt`. The image enables neither, so out of the box the file decides. Arch's `systemd` package enables `getty@tty1` when it is installed, and again on some upgrades; if `console=kmscon` stops working after an update, `sudo uconsole-config` says so, and `sudo uconsole-config set console kmscon` removes the enable from `/etc` again.

## Evidence

- The reader, the console generator and `uconsole-config`, and their tests (T13 to T15): `overlay/usr/lib/uconsole-r01/uconsole-txt`, `overlay/usr/lib/systemd/system-generators/uconsole-console-generator`, `overlay/usr/bin/uconsole-config` and `tests/run-tests.sh` in the board repository. Its README has the design.
- The file on p2, and the image check that it sets nothing, that no login on `tty1` is enabled in `/etc`, and that kmscon, its font and mtools are installed: `scripts/make-image.sh` step 9 and `scripts/verify-image.sh` in the Arch image repository.
- kmscon's configuration (font, rotation): `overlay/etc/kmscon/kmscon.conf` in the board repository.

## Not yet tested

- `console=kmscon` on a uConsole's screen from this image. kmscon ran on the lab board's panel in November 2026, with the same configuration file, but on a card set up by hand. Every nightly boots its image a second time in QEMU with `console=kmscon` and a virtual display (`qemu-boot-kmscon.txt` in the release): kmscon owns `tty1` and holds the display's DRM device. That is not the panel, and nothing checks what kmscon draws.
