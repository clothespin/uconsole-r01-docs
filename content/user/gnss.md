# GNSS

**Audience:** user, and anyone deciding whether the GNSS on this board can be relied on.

Short version: **the receiver works, it is given assistance data so that it can find weak
satellites, and the software keeps it running unattended. With the improvised antenna on the lab
board a position fix comes and goes; a proper antenna has not been tried.** This page states the
measured position rather than the intended one, because the intended one has been wrong before.

## What happens when you start it

GNSS is part of the 4G stack - the receiver is inside the SIM7600G-H modem - and starts with it:

```sh
r01-4g-on
```

1. The engine is started once the module is past its first minute (started earlier, the session
   dies), and is told the time, which the module does not tell it by itself.
2. It gets **assistance data**, so that it searches for the satellites that are actually overhead
   instead of for all of them. Two kinds, described below.
3. `gpsd` reads the receiver's stream (`/dev/sim7600/nmea`) and serves it. Use any gpsd client:
   `cgps`, `gpspipe -w`, or a program that speaks to gpsd.
4. A watcher keeps a one-line state in `/run/uconsole-4g/gnss-state` and deals with the two ways
   this modem stops delivering (next section).

## Two things the modem does, and what the image does about them

**It switches its GNSS engine off 50 minutes after starting it** - 3000 s, to the second - and
after that the engine cannot be started again until the module is power-cycled. Stopping and
restarting the engine earlier does not reset that timer. What does work is having the engine
switched off at the moment the timer runs out, so the watcher stops it 30 s before and starts it
15 s after. **Expect about 50 seconds without a position stream every 50 minutes.**

**It can go silent while claiming to be on.** If `gpsd` reports nothing for three samples in a
row, a recovery unit checks the receiver's port and, if the engine is on and silent, power-cycles
the module. That takes a few minutes and briefly drops cellular data as well.

## Assistance: what is fetched, from whom, and how to switch it off

| what | from whom | when | to switch it off |
|---|---|---|---|
| Satellite data and a rough position, fetched by the modem itself over its **cellular** connection (SUPL). The request tells the server which cell the modem is on | `supl.google.com` by default | at each GNSS session | `GPS_SUPL_HOST=` (empty) |
| A file of predicted satellite orbits, valid for a week, downloaded by the board over **any** connection, Wi-Fi included. The request says nothing about where the device is | Qualcomm (`xtrapath*.izatcloud.net`, plain HTTP) | at most once a day while the stack runs; loaded into the engine at a later start | `GPS_XTRA=0` |
| The place of the last fix, rounded to a tenth of a degree (about 10 km), kept in `/var/lib/uconsole-r01/gnss-seed`, readable by root only | stays on the device | given to the engine together with the orbit file | `GPS_SEED=0` |

Settings are `NAME=value` lines in `/etc/uconsole-r01/gnss.conf` (the file does not exist until
you create it). Nothing in this table happens while the 4G stack is off.

Why two kinds: the first needs a SIM with working data. The second does not - with the orbit
file, the time and a rough position the engine goes straight to a targeted search with no network
at all.

Loading the orbit file has a cost. This modem only accepts it in its other USB personality, so on
a start where a newer file is waiting (at most every two days) the module is switched over, given
the file, and switched back, and **that start takes about two minutes longer**. The engine keeps
the orbit data when the module is powered off, but not its position: that is why a position is
only useful at the start it is given, and why, without a SIM or with the first kind switched off,
the image makes the detour at every start (`GPS_SEED_AT_START=auto`; `never` and `always` are the
other choices).

## What to expect

Measured on the lab board, whose antenna is two short wires on a pigtail (next section):

- With assistance the engine acquires satellites at 15-26 dB-Hz within seconds of starting, and
  reports a 3D fix; the first was on 2026-11-26.
- Over seven hours that day a fix was held in 199 of 804 samples - about a quarter of the time.
  Those hours still included an hourly power cycle that has since been removed.
- Without assistance the engine searched blind and, on this antenna, found nothing.

A known-good reference point for a healthy antenna: 8-12 satellites at 40-45 dB-Hz indoors by a
window. This board has never been there.

## The antenna

The GNSS connector is populated and its u.FL port has a bias tee; the radiator currently attached
on the lab board is improvised from two 5 mm conductors either side of a u.FL pigtail - a thirtieth
of a wavelength at 1575.42 MHz, where a quarter-wave element is 47.5 mm.

What would improve reception, in order of effort. This is arithmetic, not measurement:

1. **An active 25 mm ceramic patch** on the existing u.FL. The board's bias tee supplies it.
2. A passive patch - gives up the amplifier gain.
3. A quarter-wave wire: 45 mm over a ground plane of at least 45 x 45 mm.

The GNSS port is DC-connected to 3.3 V through a 10 ohm resistor and a 47 nH inductor (the bias
tee), with a 10 pF series capacitor into the module, and every one of those parts is fitted. So an
active antenna works with no extra parts, a passive one is harmless, and a shorted connector or
pigtail is electrically invisible and kills the signal. The bias path has not been measured with a
meter.

## Looking at it

```sh
r01-4g-status                      # the whole stack on one screen, GNSS included
r01-gnss-status                    # what the receiver hears: satellites and signal levels
cat /run/uconsole-4g/gnss-state    # fix | ok | weak | no-sats | no-stream, with numbers
cgps                               # gpsd's own live view
journalctl -u uconsole-4g-assist -u uconsole-4g-gps -u uconsole-gnss-watch
sudo /usr/lib/uconsole-r01/4g-assist.py --status   # orbit file cached / loaded, seed kept or not
```

`weak` means satellites are tracked but below what a fix normally takes; `no-stream` means `gpsd`
is not reporting at all and is the only state the image acts on.

## Evidence

- The 3000 s limit: 15 of 15 sessions ended at it; 18 of 19 earlier restarts did not prevent it;
  with the engine off across the limit the stream outlived it on 2026-11-27 at 07:17 and 08:08 UTC
  (lab notes, not published).
- Network assistance: with the server given as an IPv4 address the modem connects in 1.5 s and
  the engine's search changes from blind to targeted (2026-11-26; lab notes, not published).
- The orbit file: the modem refuses a file whose internal week number is not the current one, and
  Qualcomm's servers serve some files with that number 1024 too low, so every file is checked by
  its header before use; loaded by QMI it was accepted and, with time and a position stated at
  30 km, gave a targeted deep search and a tracked satellite within a minute (2026-11-26/27).
  Positions stated at 130 km or more gave no benefit; one stated at 30 km but 1500 km wrong cost
  about a minute before the engine widened its search by itself (lab notes, not published).
- Start-up with the orbit step: the unit took 1 min 49 s and the engine started 181 s after
  `r01-4g-on` (2026-11-27; lab notes, not published).
- The 199 of 804 figure: a seven-hour log of gpsd reports, 2026-11-26 (lab notes, not published).
- Bias network on the GNSS port: the 4G carrier's schematic.

The session limit, the assistance server and the orbit file are also written up, with their
measurements, in the header comments of the two scripts that act on them:
`/usr/lib/uconsole-r01/4g-gps-enable.py` and `/usr/lib/uconsole-r01/4g-assist.py`, which ship in
the image.

## Not verified

- **No fix has been obtained with a proper antenna.** Everything about reception here is from the
  improvised one.
- Time to first fix, position accuracy, and cold versus warm start times: not measured.
- How much of the missing fix time is the antenna and how much is the 50 s gap every 50 minutes.
- The bias tee has never been measured with a meter.
- The orbit-file path has run on one module, with one firmware version (`LE20B04SIM7600G22`), over
  two days. Which server carries a usable file has not been stable between servers; the image
  tries six URLs and checks each file, but a day on which none is usable has not occurred yet.
- A start from a module that has never had a fix, with no SIM: the image has no position to give
  it, and the engine then searches blind until it finds satellites by itself.
- An external USB GNSS receiver would be picked up by the same `gpsd` setup (the image names it
  `/dev/gnss-usb`); this page reports no measurement with one.
