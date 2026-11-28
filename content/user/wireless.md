# Wi-Fi and Bluetooth

**Audience:** user. You want the radio up, and you want to know why it needs a firmware file at all.

## The hardware

An AP6256 module (Broadcom BCM43456) behind SDIO, driven by upstream `brcmfmac`. Bluetooth is on the
same module, wired to a UART and driven by `hci_uart` (`hci_bcm`) with `btbcm`.

## Why the image carries firmware files

Upstream `linux-firmware` does not contain the firmware this board needs. Arch's
`linux-firmware-broadcom` package carries 119 files for other Broadcom parts and **neither** of the
two images this chip requires, so the image ships them:

| file (under `/usr/lib/firmware/brcm/`) | size | where it comes from |
|---|---|---|
| `brcmfmac43456-sdio.bin` | 585 884 B | the vendor's own image |
| `BCM4345C5.hcd` | 55 676 B | the Bluetooth patch file the chip actually loads |
| `brcmfmac43456-sdio.clockwork,r-01-uconsole.txt` | 2 099 B | the vendor image's NVRAM settings, under the only name this board's device tree produces |

Without them there is no `wlan0` and no working HCI. The image build fails loudly if any of the
three is missing.

### The near-miss worth knowing about

The tempting fix — rename the `43455` firmware Arch does ship to the `43456` name — loads and then
fails. Measured on 2026-11-22: the driver prints
`brcmfmac: brcmf_fw_alloc_request: using brcm/brcmfmac43456-sdio for chip BCM4345/9`, and twenty
seconds later `wlan0` does not exist. Reverting to the vendor file brought it back, reporting
`version 7.45.96.61`. A firmware that loads is not a firmware that works.

### Why the NVRAM file has that name

`brcmfmac` builds the NVRAM filename from the device tree's first `compatible` string when the
device tree carries no `brcm,board-type`. This board's compatible is `clockwork,r-01-uconsole`, so
the only NVRAM name it will ever ask for is
`brcmfmac43456-sdio.clockwork,r-01-uconsole.txt`. A differently-named file is silently ignored.

## Wi-Fi

`iwd` joins the network and `systemd-networkd` configures the address. A fresh image ships no
profile, so join an access point from the panel console:

```sh
iwctl
  station wlan0 scan
  station wlan0 get-networks
  station wlan0 connect <SSID>
  exit
```

Expected result, from the lab card:

```
wlan0 present, driver=brcmfmac
iwd station: connected, default gateway answers ping
```

Two behaviours worth knowing, both from the lab cards:

- The stock `rfkill-regulatory` drop-in for `iwd` made it loop trying to set a regulatory domain,
  and the loop was severe enough to reboot the board. The lab cards have it removed (do not add
  it back), and carry a drop-in that relaxes `iwd`'s sandbox. Both date from the board's time on
  the vendor's kernel. The image has neither: it runs Arch's `iwd` service as packaged, with no
  drop-in at all, and a card written from it joined the network on the kernel the image ships
  (2026-11-28).
- A lost interface did not come back by itself. The lab card of 2026-11-20 ran a timer that
  restarted `iwd` after three bad samples; that timer is not in the overlay the image is built
  from. If `wlan0` disappears, restart `iwd` by hand first.

## Bluetooth

Bluetooth needs the patch file listed above, and it is loaded by filename convention: the driver
maps the chip's LMP subversion to `BCM4345C5` and tries `brcm/BCM4345C5.<board>.hcd`, then
`brcm/BCM4345C5.hcd`. The kernel log on the lab card names the file it took:

```
hci0: BCM4345C5 'brcm/BCM4345C5.hcd' Patch
hci0: BCM43456 37.4MHz Raspberry Pi BT5.0 [Version: 1052.1108] build 1108
```

`btmgmt info` then reports the adapter powered and answering over HCI. Registration alone is not
function, which is why the lab's selftest checked `btmgmt`, not `hci0`'s existence.

Pairing a device but hearing nothing is an audio-route question, not a Bluetooth one — see
[Audio](audio.md).

## Evidence

- The three files, their sizes and checksums, and the derivation of the NVRAM name:
  `NOTICE-firmware.md` and `firmware/SHA256SUMS` in the board repository, `uconsole-r01-board`.
- Neither file in Arch's firmware package: `linux-firmware-broadcom` 20261019-1 listed with
  `pacman -Fl` on 2026-11-22, 119 files, no `brcmfmac43456-sdio.bin` and no `BCM4345C5.hcd`.
- The NVRAM name: all six `.txt` files that were on the lab card were byte-identical, so what
  the measurement proves is which *name* is loaded, not which contents.
- The failed 43455 substitution: a test on the lab card on 2026-11-22 with an automatic revert.
  The driver line quoted above, then `wlan0 present after 20s: NO`; after the revert the
  interface returned and reported `version 7.45.96.61`.
- Bluetooth patch selection: the two kernel log lines quoted above, and `btmgmt info` returning
  a powered controller, on the lab card on 2026-11-22. The lab's selftest of 2026-11-20 has the
  rows `bt` and `bt-hci` passing.
- The regulatory-domain reboot loop and the sandbox drop-in for `iwd`: found and worked around
  while the board ran the vendor's kernel. No `iwd` drop-in in the image: none in a root filesystem
  built 2026-11-28. The card written from the image joining the network, and `iwd` on the lab card
  without the sandbox drop-ins: [First boot](first-boot.md), "Evidence", both 2026-11-28.
- Wi-Fi up: the lab's selftest of 2026-11-20, with `wlan0 present, driver=brcmfmac`,
  an address assigned and the gateway answering ping. The same run shows the `iwd`-restart timer
  enabled.
- `iwd` and `systemd-networkd` sharing the work: `/etc/iwd/main.conf` and
  `/etc/systemd/network/80-wlan.network` in the overlay the image is built from.
- Bluetooth on a UART: the `uart1` node of the board device tree in the patch series, and the
  kernel repository's `config/r01.config`, which builds `hci_uart` with the Broadcom protocol
  and leaves `btusb` out.

## Not verified

- Wi-Fi on a **released** image: the release ships no profile, and the join flow has not been
  walked through from a release card.
- **`iwd` over time on an image built from the repositories.** One card written from such an image
  joined the network with Arch's `iwd` as packaged (2026-11-28), and on the lab card, which runs
  the same kernel, `iwd` ran without its sandbox drop-ins until they were put back. A lost
  interface coming back by itself, without the lab card's restart timer, has not been measured.
- Bluetooth pairing, A2DP, HID and BLE. Only "the adapter answers over HCI" has been measured.
- Roaming between access points, and behaviour after suspend beyond the one cycle on
  [Suspend](suspend.md), where the Wi-Fi card is the part a resume hook has to re-initialise.
- The NVRAM file's contents are those of the vendor image; no setting in it has been individually
  changed and re-measured.
