# Wi-Fi and Bluetooth

**Audience:** user. You want the radio up and to know why there's a firmware file at all.

## Hardware

AP6256 module (Broadcom BCM43456) on SDIO, using upstream `brcmfmac`. Bluetooth is on the same module but on a UART (`hci_uart` (`hci_bcm`), `btbcm`).

## Why the image carries firmware files

Upstream `linux-firmware` doesn't have the firmware this board uses. Arch's `linux-firmware-broadcom` package has 119 files for other Broadcom parts and **not** the two this chip needs. The image ships them:

| file (in `/usr/lib/firmware/brcm/`) | size | source |
|---|---|---|
| `brcmfmac43456-sdio.bin` | 585884B | vendor image |
| `BCM4345C5.hcd` | 55676B | BT patch file actually used by the chip |
| `brcmfmac43456-sdio.clockwork,r-01-uconsole.txt` | 2099B | NVRAM settings from vendor image (the only name this board's device tree makes) |

No `wlan0`, no working HCI without these. The image build fails if any of the three is missing.

### A near-miss worth knowing

The obvious solution of renaming the `43455` firmware that Arch does ship to a `43456` name fails (measured on 2026-11-22): the driver says

```
brcmfmac: brcmf_fw_alloc_request: using brcm/brcmfmac43456-sdio for chip BCM4345/9
```

and 20s later there's no `wlan0`. Reverting to the vendor firmware brought it back (`version 7.45.96.61`). A firmware that loads is not a firmware that works.

### Why the NVRAM file is named like that

`brcmfmac` builds the NVRAM filename from the first `compatible` string in the device tree (when the device tree doesn't have a `brcm,board-type`). The board's compatible is `clockwork,r-01-uconsole` so it will only look for `brcmfmac43456-sdio.clockwork,r-01-uconsole.txt`. Other names are silently ignored.

## Wi-Fi

`iwd` joins networks, `systemd-networkd` sets the address. Fresh images don't have a profile, so connect to an access point from the panel console:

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

Two things to know (lab cards):

- The stock `rfkill-regulatory` drop-in for `iwd` made it loop trying to set a regulatory domain, and it looped hard enough to reboot the board. The lab cards have it removed (don't add it back) and a drop-in that loosens `iwd`'s sandbox. Both were from the board's time on the vendor kernel. The image has neither: it runs Arch's `iwd` service as packaged, with no drop-in at all, and a card written from it joined the network on the kernel the image ships (2026-11-28).
- When the interface was lost it didn't come back by itself. The lab card 2026-11-20 had a timer restarting `iwd` after 3 bad samples; that's not in the overlay the image is built from. If `wlan0` is gone, restart `iwd` manually first.

## Bluetooth

Bluetooth needs the patch file listed above. It's loaded by filename convention: the driver maps the chip's LMP subversion to `BCM4345C5` and tries `brcm/BCM4345C5.<board>.hcd` then `brcm/BCM4345C5.hcd`. The kernel log on the lab card names the one it loaded:

```
hci0: BCM4345C5 'brcm/BCM4345C5.hcd' Patch
hci0: BCM43456 37.4MHz Raspberry Pi BT5.0 [Version: 1052.1108] build 1108
```

`btmgmt info` reports the adapter powered and responding over HCI. Registration isn't function: the lab selftest tested `btmgmt`, not `hci0` existing.

If you've paired a device but don't have sound, it's the audio route ([Audio](audio.md)).

## Evidence

- The three files, sizes, checksums, and where the NVRAM name comes from: `NOTICE-firmware.md`, `firmware/SHA256SUMS` in `uconsole-r01-board`.
- Neither in Arch firmware package: `pacman -Fl linux-firmware-broadcom` 20261019-1 on 2026-11-22 (119 files, no `brcmfmac43456-sdio.bin`, no `BCM4345C5.hcd`).
- NVRAM name: all six `.txt` files on the lab card were identical bytes (so this measurement proves the name loaded, not contents).
- Failed 43455 substitution: lab card test 2026-11-22 (automatic revert). Driver line as above, then `wlan0 present after 20s: NO`; back after revert with `version 7.45.96.61`.
- BT patch selection: the two kernel log lines above, `btmgmt info` returning a powered controller (lab card, 2026-11-22). Lab selftest 2026-11-20 had `bt` and `bt-hci` passing.
- `rfkill-regulatory` reboot loop, `iwd` sandbox drop-in: found and worked around while running vendor kernel. No `iwd` drop-in in the image: none in a root filesystem built 2026-11-28. The card written from the image joining the network, and `iwd` on the lab card without the sandbox drop-ins: [First boot](first-boot.md), "Evidence", both 2026-11-28.
- Wi-Fi up: lab selftest 2026-11-20, `wlan0 present, driver=brcmfmac`, address assigned, gateway answered ping. Same run: `iwd`-restart timer enabled.
- `iwd`, `systemd-networkd`: `/etc/iwd/main.conf`, `/etc/systemd/network/80-wlan.network` in the overlay the image is built from.
- Bluetooth on UART: `uart1` node in board device tree in the patch series; `config/r01.config` in the kernel repo (builds `hci_uart` with Broadcom protocol, no `btusb`).

## Not verified

- Wi-Fi on a **released** image: release has no profile, no join flow tested from a release card.
- **`iwd` over time on an image built from the repositories.** One card written from such an image joined the network with Arch's `iwd` as packaged (2026-11-28), and on the lab card, which runs the same kernel, `iwd` ran without its sandbox drop-ins until they were put back. A lost interface coming back by itself, without the lab card's restart timer, has not been measured.
- Bluetooth pairing, A2DP, HID, BLE. Only "adapter responds over HCI" measured.
- Roaming between access points, behavior after suspend (other than the one cycle on [Suspend](suspend.md); Wi-Fi card is the thing a resume hook re-initializes).
- NVRAM file contents from vendor image; no setting changed individually and retested.
