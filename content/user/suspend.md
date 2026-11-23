# Suspend and resume

**Audience:** user. You want the device to sleep, or you have resumed it and found the network gone.

## Status: suspend resumes, the Wi-Fi card does not survive it

This is a known defect, recorded rather than fixed.

What the kernel offers: `/sys/power/state` advertises `freeze mem`, `mem_sleep` is `[s2idle]`, and
there is no hibernation (no swap, no zram). So "suspend" here means s2idle.

The first real test — `rtcwake -m mem -s 45` — returned 0, `/sys/power/suspend_stats/success`
incremented to 1, the wall clock matched the 45-second alarm, and the SoC resumed with the console
intact. And then the SDIO bus reported data errors, `wlan0` disappeared, and the board answered
neither IPv4 nor IPv6. The only way out was a power cycle.

## Why the Wi-Fi card dies

Rebinding the SDIO functions to `brcmfmac` after resume fails with `ETIMEDOUT`: the card is no
longer answering at the bus level. What works is resetting the **controller** and letting the bus
re-enumerate, then asking for a lease again. That is what
`/usr/lib/systemd/system-sleep/50-wifi-reset.sh` does, and it was verified on 2026-11-22:

```
14:49:46  PM: suspend entry (s2idle)
14:50:55  System returned from sleep
14:50:55  wlan0 before       <address>
14:50:56  reset controller 4021000.mmc
14:51:08  wlan0 after        <address> metric 10
```

Thirteen seconds from resume to a usable interface, with no reboot and a successful ping. Bluetooth
(`hci0`) survived untouched, and the RTC alarm woke the board on time.

## The trap that makes this look unfixable

`rtcwake -m mem` bypasses systemd entirely, so **no systemd sleep hook runs** — the resume hook is
never called and the network stays dead. Testing suspend with `rtcwake` on this board will always
show the broken behaviour, however correct the hook is. Use `systemctl suspend` when you are testing
the hook.

## What is still unmeasured

**Whether s2idle saves any current.** The pack was charging during every suspend test, so the
current reading was that of charging, not of suspend. Until someone repeats the test on battery with
the charger disconnected, there is no evidence that suspending saves energy at all. Do not treat
"suspend works" as "suspend is worth using".

Nothing on the image starts a suspend on its own: there is no idle policy and no lid switch.

## Evidence

- `/sys/power/state`, `mem_sleep`, the `rtcwake` test result, the SDIO errors and the lost
  interfaces: `docs/14-battery-runtime.md` ("Suspend" section).
- The resume-hook log above, including the timestamps, the controller reset and the 13 s figure:
  `docs/14-battery-runtime.md`. The hook itself is
  `/usr/lib/systemd/system-sleep/50-wifi-reset.sh`.
- The failed SDIO rebind (`ETIMEDOUT`) and the working controller reset: same section.
- `rtcwake` skipping systemd hooks: `docs/07-traps.md` #125 ("`rtcwake -m mem` skips every
  systemd-sleep hook").
- Charging during the tests (why the saving is unmeasured): `docs/14-battery-runtime.md`.

Captures are held privately; the log excerpt above is quoted from the document named.

## Not verified

- **Current draw while suspended.** Meaningful number missing; the one measurement that would make
  suspend useful.
- Resume from a suspend longer than 45 seconds, and repeated suspend/resume cycles.
- Whether the reset hook is included in the release image as described here — it is in the lab
  rootfs overlay; the release's rootfs has not been built or booted.
- Suspend with the 4G module powered, and with an open SSH session (the test was detached for that
  reason).
