# GNSS

**Audience:** user; anyone who wants to know if they can rely on this board's GNSS.

Summary: **It works, it's helped with data so it can find weak satellites, and it's kept running unattended. With the improvised antenna on the lab board a position fix comes and goes; a real antenna hasn't been tested.** This page gives the measured state, not the intended one, because the intended one has been wrong before.

## Starting GNSS

GNSS is in the 4G stack (inside the SIM7600G-H modem) and starts with it:

```sh
r01-4g-on
```

1. Starts the GNSS engine after the module has run for a minute (it dies if started sooner) and tells it the time (the module doesn't tell it).
2. It gets **assistance data**. Rather than looking for all the satellites in orbit, it looks for the ones that are in the sky above it. There are two kinds, described later.
3. `gpsd` reads the GNSS stream (`/dev/sim7600/nmea`) and serves it to any program that asks (`cgps`, `gpspipe -w`, or one that talks to gpsd).
4. A watcher stores one line of state in `/run/uconsole-4g/gnss-state` and fixes the two problems this modem has (below).

## The two things the modem does

**After 50 minutes it turns its GNSS engine off.** Exactly 3000 s. It can't be turned back on until the module is power cycled. Turning the engine off and back on before then doesn't reset the timer. If the engine is off when the timer expires, it lasts longer than that, so the watcher turns it off 30 s before then and back on 15 s after. **Expect about 50 s without a position stream every 50 minutes.**

**It can be silent while it thinks it's on.** If `gpsd` hasn't received data for 3 samples, a recovery unit looks at the GNSS receiver's port. If the engine is on and silent, it power-cycles the module. That takes a few minutes and interrupts cellular data for a moment.

## Assistance: What, from where, and how to turn it off

| What | From where | When | How to turn it off |
|---|---|---|---|
| Satellite data + a rough position. The modem fetches these over its **cellular** connection (SUPL). The request includes the cell it's connected to. | `supl.google.com` (default) | Every GNSS session | `GPS_SUPL_HOST=` (empty) |
| Predicted satellite orbits for the next week. The board fetches them over any connection, including Wi-Fi. The request doesn't include any location. | Qualcomm (`xtrapath*.izatcloud.net`, HTTP) | At most once per day, while the 4G stack is running. Loaded into the engine at a later start. | `GPS_XTRA=0` |
| The last position fix, rounded to 0.1 degree (about 10km). Stored in `/var/lib/uconsole-r01/gnss-seed`, which only root can read. | Stays on the device | Given to the engine with the orbit file. | `GPS_SEED=0` |

`/etc/uconsole-r01/gnss.conf` has `NAME=value` lines (it doesn't exist until you make it). None of these things happen when the 4G stack is off.

The first kind of assistance requires a SIM with working data. The second kind doesn't: given the orbit file, the time and a rough position, the engine does a targeted search without any network.

The orbit file costs extra time to start the engine. This modem will only accept it in another USB mode, so when the unit starts with a newer file it switches the module over, loads it and switches back. **That takes about 2 minutes more** (once every 2 days at most). The engine remembers the orbits but not the position when the module is powered off, so a position is only useful at the start it's given. Without a SIM, or if the first kind of assistance is disabled, the image makes this detour every start (`GPS_SEED_AT_START=auto`; you can choose `never` or `always`).

## What you can expect

Measured on the lab board, whose antenna is two short wires on a pigtail (below):

- With assistance, the engine finds satellites with 15-26 dB-Hz signal strength within seconds of starting, and says it has a 3D position fix (first one on 2026-11-26).
- It held a position fix in 199 of 804 samples over 7 hours that day (25% of the time). (This included an hourly power cycle that has since been removed.)
- Without assistance, the engine searched blind and found nothing (with this antenna).

Reference point for a healthy antenna: 8-12 satellites, 40-45 dB-Hz indoors by a window. This board hasn't managed that yet.

## The antenna

The GNSS connector is fitted, and its u.FL port has a bias tee. The antenna I've rigged to it consists of 5 mm of conductor on each side of a u.FL pigtail. 1575.42 MHz has a wavelength of 190.3 mm; a quarter-wave element would be 47.5 mm long.

Things I would try that would probably improve reception, in order of least effort. This is arithmetic, not measurement:

1. An active 25mm ceramic patch antenna with a u.FL connector (the board will power it).
2. A passive patch (sacrificing the amplifier gain).
3. A quarter-wave wire: 45 mm above a ground plane at least 45x45mm.

The GNSS port is DC-connected to 3.3V via a 10 ohm resistor and a 47 nH inductor (the bias tee), with a 10 pF series capacitor into the module. All parts fitted. An active antenna will work without extra parts; a passive one won't hurt. A shorted connector or pigtail will be electrically invisible and kill the signal. I haven't measured the bias path with a meter.

## Viewing

```sh
r01-4g-status                      # the whole stack on one screen, GNSS included
r01-gnss-status                    # what the receiver hears: satellites and signal levels
cat /run/uconsole-4g/gnss-state    # fix | ok | weak | no-sats | no-stream, with numbers
cgps                               # gpsd's own live view
journalctl -u uconsole-4g-assist -u uconsole-4g-gps -u uconsole-gnss-watch
sudo /usr/lib/uconsole-r01/4g-assist.py --status   # orbit file cached / loaded, seed kept or not
```

`weak` means it's tracking satellites but the signal is below the level it usually needs to fix. `no-stream` means `gpsd` isn't reporting anything, and it's the only state the image will take action on.

## Evidence

- The 3000s limit: 15/15 sessions ended at it; 18/19 previous restarts didn't prevent it; with the engine off across the limit the stream lasted longer than 3000s (2026-11-27 07:17 and 08:08 UTC).
- Network assistance: with the server given as an IPv4 address the modem connects in 1.5s and the engine changes from blind to targeted search (2026-11-26).
- Orbit file: the modem won't accept one whose internal week number isn't the current week's. Qualcomm's servers have been serving some files with that number 1024 too low, so the image checks every file by its header before using it. Loaded by QMI it was accepted, and with the time and position (30km accuracy) it did a targeted deep search and found a satellite it tracked within a minute (2026-11-26/27). No benefit from positions given with 130km or more accuracy; one given as 30km accurate but 1500km out took about a minute longer until the engine widened its search on its own.
- Start with orbit step: unit took 1m 49s; engine started 181s after `r01-4g-on` (2026-11-27).
- The 199/804 figure: log of gpsd reports over 7h (2026-11-26).
- Bias network on GNSS port: 4G carrier's schematic.

The session limit, assistance server and orbit file are also described, with measurements, in the header comments of the scripts that use them (`/usr/lib/uconsole-r01/4g-gps-enable.py` and `/usr/lib/uconsole-r01/4g-assist.py`; both ship with the image).

## Not verified

- **No fix has been obtained with a real antenna.** All reception results are with the improvised one.
- Time to first fix, position accuracy, and times for cold and warm starts: unmeasured.
- The relative contribution of the antenna and 50s gap every 50 minutes to the lack of fixes.
- The bias tee hasn't been measured with a meter.
- The orbit file path has run on one module, one firmware version (`LE20B04SIM7600G22`), over 2 days. Which server has a usable file changes between servers; the image tries 6 URLs and checks the file each time, but hasn't encountered a day when none are usable.
- Starting from a module that has never had a fix, with no SIM. The image won't have a position to give it. The engine will search blindly until it finds satellites.
- An external USB GNSS receiver would be found by the same `gpsd` setup (`/dev/gnss-usb` is the name the image gives it); I have no measurements with one.
