# Cellular data (4G)

**Audience:** user. You want cellular data on a card with no wired network, and you are willing to
run one command.

## What is in the box

A SIMCom SIM7600G-H module on the ClockworkPi carrier. It connects over USB 2.0, and it is switched
by two GPIOs on `gpiochip0`, which the shipped helper drives by line number:

| line | pin | function | note |
|---|---|---|---|
| 141 | PE13 | PWRKEY | driving it high pulls the module's key signal low; it is a key, so it is pressed and released, never held |
| 41 | PB9 | RESET | pulsed high for about 5 s |

The reset line's pin is also the receive pad of a UART (`uart0`), and the kernel does not hand a
pin to GPIO while another function owns it, so the helper unbinds that UART before it drives the
line. That is why everything here goes through the shipped scripts rather than raw `gpioset` calls.

## Off by default

The module costs about **300 mA while powered**, so nothing about it is enabled at boot: every unit
of the stack (`uconsole-4g-power`, `uconsole-4g-assist`, `uconsole-4g-data`, `uconsole-4g-gps`,
`gpsd` and the supervision units) is disabled, and so is `uconsole-4g.target`, which pulls them all.

```sh
r01-4g-on            # power the module, bring up data and GNSS
r01-4g-status        # units, module, the cellular interface, a forced IPv4 request
r01-4g-off           # stop the stack and switch the module off
sudo r01-4g-power-cycle   # hard power cycle: long press, then short press
```

`r01-4g-on` returns when the whole stack is up, which takes **about three minutes**, and about five
on the occasional start that also loads satellite orbit data into the GNSS engine
([GNSS](gnss.md)). Most of that is waiting on the module: it must not be asked to start its GNSS
engine in its first minute, and the stack confirms the stream once the module has been up for
150 s. Data is usually there well before the command returns.

`r01-4g-off`, and `systemctl stop uconsole-4g.target`, power the module down with a 4.5 s press of
its power key.

If you want it at every boot, `systemctl enable uconsole-4g.target` - nothing else needs enabling.

## How the data path works

The module runs in its **RNDIS** USB personality (USB id `1e0e:9011`). In that mode it is a small
router on a USB cable: it makes the cellular connection itself, and presents the board with an
Ethernet interface, `usb0`, on which it hands out an IPv4 lease and an IPv6 prefix. The board's
side is one `systemd-networkd` file - DHCP and router advertisements on `usb0` - and nothing else.

| | |
|---|---|
| IPv4 | a lease from the module (`192.168.225.x`); the module NATs it onto the carrier's IPv4 |
| IPv6 | a global `/64` on the same interface |
| default route | metric 100, so Wi-Fi (metric 10) is preferred while both are up |
| APN | nothing to configure: the module finds the SIM's APN by itself |
| inbound connections | none - the module NATs, and so does the carrier |

A link watchdog runs once a minute while the stack is up. It restarts the data unit if the lease
or the route goes away, and power-cycles the module if it has left USB.

### The module's two USB personalities

A factory-fresh SIM7600G-H comes in a different personality, `1e0e:9001`, which exposes a QMI
modem instead of the router. The stack does not run in it. At every start `uconsole-4g-assist`
looks at which one the module is in and switches it to `1e0e:9011` if needed (one command to the
module, about 20 s, and the module remembers it), so a new module needs no preparation. The same
unit takes the module through `1e0e:9001` and back, briefly, when it has orbit data to load for
GNSS - that is the only thing the QMI side is used for.

### Why not QMI, and why no translation layer

Earlier versions of this project dialled the module over QMI and ran a 464XLAT translator (CLAT,
`tayga`, DNS64) to get IPv4, in the belief that the SIM's data connection was IPv6-only. It was
not: the IPv6-only connection belongs to the profile the module's firmware carries for the
network it registers on, and the SIM used here has an APN of its own, which is dual-stack. Named
explicitly, that APN gives native IPv4 and IPv6 over QMI with no translation at all.

RNDIS is used because of the word *named*. Under QMI the image would have to be told the APN for
each carrier; in the RNDIS personality the module works it out. Nothing is translated on the
board in either case, and there is no PPP, no CLAT and no DNS64 in the image.

## If it does not work

`r01-4g-status` is the first thing to run: it prints the units, the module's USB id, the lease on
`usb0` and the result of an IPv4 request forced over that interface. [Troubleshooting](troubleshooting.md)
has the symptoms that have actually occurred.

## Evidence

- GPIO lines, the UART-multiplex conflict, and the working `gpioset` recipe: decoded from the
  vendor's pin table and the schematics, then run on the lab card, after which the module
  enumerated on USB and answered AT commands (lab notes, not published). The line numbers, the
  press lengths and the polarity measurement of 2026-11-22 are in the header of
  `/usr/lib/uconsole-r01/4g-power.sh`, which ships in the image.
- The RNDIS data path - the lease, the `/64`, route metrics, a fetch forced over `usb0` returning
  200 for IPv4 and for IPv6: measured on every start of the stack, last on 2026-11-27 (lab notes,
  not published).
- That the board's IPv4 is not translated: the carrier-internal resolvers of the SIM's dual-stack
  connection answer through `usb0` and not through Wi-Fi, and a 1500-byte packet passes unfragmented
  (2026-11-27; lab notes, not published).
- The QMI personality without a translator - native IPv4 and IPv6 together once the APN is named,
  and no IPv4 without it: measured 2026-11-27 with the stack stopped (lab notes, not published).
- Start-up time: `r01-4g-on` returned after 292 s and 299 s on two starts that included the orbit
  data step (2026-11-27); about three minutes without it (lab notes, not published).
- "Off by default" and the unit list: the image builder's list of installed-and-disabled units,
  `parts/units.sh` in the image repository.

## Not verified

- **One SIM, one carrier.** Everything here is measured with a single MVNO SIM on one network.
  That the module finds the APN by itself is a property of its firmware, but no other SIM has been
  tried.
- A SIM whose only connection really is IPv6-only: untested. The module would then have no IPv4
  to share, and this image has no translator to add one.
- Roaming, a SIM with a PIN, and switching SIMs: untested.
- Long-run stability of the link (days), and behaviour across loss of coverage.
- The modem's own audio path (it has a codec and a speaker interface) is unused and unmeasured.
- Data on a **released** image: the stack has only run on lab cards.
- The 300 mA figure is a single measurement on one device.
