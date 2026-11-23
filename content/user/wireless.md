# Wi-Fi and Bluetooth

**Audience:** user. You want the radio up, and you want to know why it needs a firmware file at all.

## The hardware

An AP6256 module (Broadcom BCM43456) behind SDIO, driven by upstream `brcmfmac`. Bluetooth is on the
same module, driven by `btusb`/`btbcm` over the board's USB.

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
`brcmfmac: brcm_fw_alloc_request: using brcm/brcmfmac43456-sdio for chip BCM4345/9`, and twenty
seconds later `wlan0` does not exist. Reverting to the vendor file brought it back, reporting
`version 7.45.96.61`. A firmware that loads is not a firmware that works.

### Why the NVRAM file has that name

`brcmfmac` builds the NVRAM filename from the device tree's first `compatible` string when the
device tree carries no `brcm,board-type`. This board's compatible is `clockwork,r-01-uconsole`, so
the only NVRAM name it will ever ask for is
`brcmfmac43456-sdio.clockwork,r-01-uconsole.txt`. A differently-named file is silently ignored.

## Wi-Fi

`iwd` is the supplicant and the only network manager on the image. A fresh image ships no profile,
so join an access point from the panel console:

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

Two behaviours worth knowing:

- `iwd`'s sandbox has to be relaxed on this kernel. The stock `rfkill-regulatory` drop-in makes
  `iwd` loop trying to set a regulatory domain, and the loop is severe enough to reboot the board.
  The image removes it; do not add it back.
- Losing the interface does not fix itself on the lab image unless the netcheck timer is running
  (three bad samples restart `iwd`). If `wlan0` disappears, restart the supplicant by hand first.

## Bluetooth

Bluetooth needs the patch file listed above, and it is loaded by filename convention: the driver
maps the chip's LMP subversion to `BCM4345C5` and tries `brcm/BCM4345C5.<board>.hcd`, then
`brcm/BCM4345C5.hcd`. The kernel log on the lab card names the file it took:

```
hci0: BCM4345C5 'brcm/BCM4345C5.hcd' Patch
hci0: BCM43456 37.4MHz Raspberry Pi BT5.0 [Version: 1052.1108] build 1108
```

`btmgmt info` then reports the adapter powered and answering over HCI. Registration alone is not
function, which is why the selftest checks `btmgmt`, not `hci0`'s existence.

Pairing a device but hearing nothing is an audio-route question, not a Bluetooth one — see
[Audio](audio.md).

## Evidence

- The three files, their sizes and checksums, and the derivation of the NVRAM name: the lab
  wireless audit (`docs/17-wireless.md`), which also records that all six `.txt` files on the card
  are byte-identical, so the provenance of the shipped name is name-proven, not byte-proven.
- The failed 43455 substitution: `evidence/firmware/upstream-43455-test.log`, quoted above
  (`wlan0 present after 20s: NO`), plus the driver line and the revert's `version 7.45.96.61`.
- Bluetooth patch selection and the two kernel log lines: `docs/17-wireless.md`; live on the card
  as the selftest's `bt-fw` INFO row and `bt`/`bt-hci` PASS rows
  (`evidence/boot-mainline-2026-11-20/`).
- `iwd` sandbox drop-in and the regulatory-domain reboot loop: `docs/05-device-runtime.md`.
- Wi-Fi pass rows: `evidence/boot-mainline-2026-11-20/` (`wlan0 present, driver=brcmfmac`,
  gateway answering ping).

Captures are held privately; the decisive lines are quoted above.

## Not verified

- Wi-Fi on a **released** image: the release ships no profile, and the join flow has not been
  walked through from a release card.
- Bluetooth pairing, A2DP, HID and BLE. Only "the adapter answers over HCI" has been measured.
- Roaming between access points, and behaviour after suspend — see [Suspend](suspend.md), where the
  Wi-Fi card is the part that does not survive.
- The NVRAM file's contents are those of the vendor image; no setting in it has been individually
  changed and re-measured.
