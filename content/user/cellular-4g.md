# Cellular data (4G)

**Audience:** user. You want cellular data on a card with no wired network, and you are willing to
run four commands.

## What is in the box

A SIMCom SIM7600G-H module on the ClockworkPi carrier. It connects over USB 2.0, and it is switched
by two GPIOs the kernel exposes as named lines on `gpiochip0`:

| line | function | note |
|---|---|---|
| `r01-4g-power` | PWRKEY | driving it high pulls the module's key signal low |
| `r01-4g-reset` | RESET | pulsed, not held |

The power line's pin is multiplexed with a UART, so the helper releases it from the serial driver
before driving the line. That is why everything here goes through the shipped scripts rather than
raw `gpioset` calls.

## Off by default

The module costs about **300 mA while powered**, so nothing about it is enabled at boot:
`uconsole-4g-power`, `uconsole-4g-data`, `clatd`, `uconsole-4g-gps`, `gpsd` and the supervision
timers are all disabled, and `uconsole-4g.target` is not enabled either. The selftest asserts this
(`quiescence` row) instead of trusting the build scripts.

Turn it on and off with the wrappers:

```sh
r01-4g-on            # power the module, bring up data + CLAT + GNSS
r01-4g-status        # units, module, wwan0, CLAT address, forced IPv4 request
r01-4g-off           # stop the stack and switch the module off
sudo r01-4g-power-cycle   # hard power cycle: long press, then short press
```

Measured timings on 2026-11-22: `r01-4g-on` takes **51–53 s** (3 s key press, ~10 s enumeration,
the QMI call, then CLAT) and `r01-4g-off` takes **46 s** (the module answers the software power-off
command with `ERROR`, so the script presses the key for 4.5 s and waits for the device to leave USB;
the module was gone after 8 s and the unit reported `success`).

`systemctl stop uconsole-4g.target` is **not** a power-off. It returns immediately and leaves the
module powered. Use `r01-4g-off`, or the power cycle, before putting the device away.

If you want it at every boot, `systemctl enable uconsole-4g.target` — nothing else needs enabling,
because the target pulls the rest of the stack.

## Why this is QMI and not PPP

The mobile data context on the APNs tested is **IPv6-only**: the modem returns a 16-byte IPv6
address and no IPv4 field at all. PPP has nothing to negotiate, and it fails in a specific way —
`AT+CGDATA="PPP",1` answers `CONNECT`, CHAP succeeds, and the modem hangs up immediately after
pppd's first IPCP request. No chat script fixes that; the carrier's context has no IPv4 leg.

So the data path is QMI over the module's `cdc-wdm` endpoint, bringing up `wwan0` with an IPv6
address, and IPv4 applications are served by 464XLAT (next section). The PPP packages are not
installed.

Four details make the QMI path work, and each one cost time to find:

1. The dial must ask for IPv6: `qmicli --wds-start-network=ip-type=6`.
2. `wwan0` must be told the link is raw-IP before it is brought up, or the interface transmits and
   never receives: `ip link set wwan0 down; echo Y > /sys/class/net/wwan0/qmi/raw_ip`.
3. The carrier's gateway does not answer a ping, so the default route has to be installed `onlink`.
4. The module also sends IPv6 router advertisements. Accept them and the interface gets a second,
   unusable address, so `accept_ra` and `autoconf` are turned off on `wwan0` before it comes up.

`uconsole-4g-data.service` and `/usr/lib/uconsole-r01/4g-data.sh` implement all four; that is why
`r01-4g-status` is the thing to run when data does not come up, rather than a hand-typed
`qmicli` command.

Registration is not instant: the module needs roughly 30–60 s before the network reports it as
registered. Dialling earlier fails with `QMI protocol error (14): CallFailed` /
`call end reason (3): generic-no-service`. The script waits for the serving-system state to say
registered and retries the dial up to three times, which is the difference between a cold boot that
works and one that does not.

## IPv4 applications: 464XLAT

The carrier runs NAT64 on `64:ff9b::/96` with a DNS64 resolver, so IPv6-capable applications work
directly. IPv4-only applications need a CLAT: a local address, a translation in the kernel, and a
route that sends the translated packets at the modem rather than at the Wi-Fi router.

The image ships `clatd` 2.1.0 plus `tayga`, configured as:

| setting | value | why |
|---|---|---|
| `clat-dev` | `clat` | the TUN interface IPv4 applications see |
| `clat-v4-addr` | `192.0.0.1` | the CLAT's own IPv4 address |
| `plat-dev` | `wwan0` | the IPv6-only uplink |
| `plat-prefix` | `64:ff9b::/96` | the carrier's NAT64 prefix |
| `tayga-v4-addr` | `192.0.0.2` | tayga's side of the link |
| `route-table` / `ctmark` | `49607` | **decimal**; the parser rejects hexadecimal |
| `v4-conncheck-enable` | `0` | otherwise clatd exits whenever the LAN supplies an IPv4 default route |

Two pieces are not obvious and both are required:

- The CLAT address must be **local** — assigned to `wwan0`. The translation sends from it, and the
  kernel drops a packet whose source is not a local address.
- `64:ff9b::/96` must be routed **via the modem**. With the LAN up, its IPv6 default route wins,
  and the LAN router has no path to the carrier's NAT64 gateway.

Two helper scripts do that (`clat-setup.py` derives `<wwan0 /64 prefix>:c1a7::1`, assigns it and
adds the prefix route; `clat-preclean.sh` removes the rule, table, nft table, TUN, prefix route and
address on start and stop), and `clatd.service` is `PartOf=uconsole-4g-data.service` so a
reconnect re-runs them against the new prefix.

Measured on build #89, with Wi-Fi up and the CLAT forced by hand:

```
# curl -4 --interface clat https://example.com/   -> 200, ip=172.66.147.243
# ping -4 -I clat 8.8.8.8                          -> 2/2, rtt ~42 ms
```

and with Wi-Fi down, cellular only:

```
# ip -4 route show default      -> default dev clat scope link metric 2048
# ping -4 8.8.8.8               -> 3/3, 41-145 ms
# curl -4 https://example.com/  -> 200
# nft counters: ct mark 0xc1c7, 63 packets / 10653 B on clat, 56 / 18713 on wwan0
```

## DNS

The carrier's advertised DNS64 resolvers never answered, so the image uses a public DNS64 pair
(`2001:4860:4860::6464` and `…::64`) for the cellular link. While a LAN default route exists, the
cellular interface is set `DefaultRoute=no` so the LAN's resolver keeps answering; when the LAN is
gone, the cellular resolvers take over. Per-link DNS is configured with `resolvectl`, not in a
global file.

## Evidence

- GPIO lines, the UART-multiplex conflict, and the working `gpioset` recipe:
  `docs/12-4g-modem.md`, capture `evidence/4g-modem/vendor-order-gpioset-86.txt`.
- Timings and wrapper behaviour: `docs/12-4g-modem.md` ("Timings measured 2026-11-22"),
  power-off measurement "module powered down (gone from USB after 8s)".
- The module enumerates as a SIMCom USB serial device with four `ttyUSB` ports, `ttyUSB3`
  being the AT port; `AT+CPIN?` → `READY`,
  `AT+CSQ` → 17, `AT+COPS?` → act 7 (LTE): `evidence/4g-modem/at-status-86.txt`.
- IPv6-only context and the PPP failure: `docs/12-4g-modem.md` (measured 2026-11-21), the
  `AT+CGCONTRDP` output showing an IPv6 address and no IPv4 field.
- The four QMI details, unit names and boot retry behaviour: `docs/12-4g-modem.md`,
  `evidence/4g-modem/boot-autostart.txt` (the failing cold boot before the retry was added).
- CLAT configuration, verification commands and counters: `docs/12-4g-modem.md`,
  `evidence/4g-modem/clat-89.txt`, `evidence/4g-modem/build-89.log`.
- "Off by default" and the unit list: `docs/12-4g-modem.md`; asserted by the selftest's
  `quiescence` row in the image contract (`docs/design-image.md` §5).

Captures are held privately; the quoted lines are from the files named above.

## Not verified

- **One carrier, one APN.** The IPv6-only behaviour, the NAT64 prefix and the DNS64 resolvers are
  measured on the APNs this project had. Another carrier may hand out IPv4, in which case the CLAT
  is unnecessary — and no other carrier has been tried.
- Long-run stability of the QMI link and of `clatd` (hours, and across reconnects).
- The modem's own audio path (it has a codec and a speaker interface) is unused and unmeasured.
- Data on a **released** image: the stack is present and disabled, as described, but the release
  card has not been taken through `r01-4g-on`.
- The 51–53 s and 46 s timings are single measurements on one device, with no spread recorded.
