# Suspend and resume

**Audience:** user. You want the device to sleep, or you have resumed it and found the network gone.

## Status: one cycle measured working; the saving is not measured

Suspend here means s2idle: `/sys/power/state` advertises `freeze mem`, `mem_sleep` is `[s2idle]`,
and there is no hibernation (no swap, no zram).

The Wi-Fi card does not survive a suspend by itself. A resume hook re-initialises it, and with the
hook one full cycle was measured on 2026-11-22: suspend, wake on the RTC alarm, network back
13 seconds after resume. That is all the evidence there is: one cycle, 69 seconds asleep, on a
pack that was charging. Whether suspending saves any energy has not been measured.

Nothing on the image starts a suspend on its own: there is no idle policy and no lid switch. To
suspend, run `systemctl suspend`.

## Without the hook, the Wi-Fi card is dead after resume

The first real test — `rtcwake -m mem -s 45` — returned 0, `/sys/power/suspend_stats/success`
incremented to 1, the wall clock matched the 45-second alarm, and the SoC resumed with the console
intact. And then the SDIO bus reported data errors, `wlan0` disappeared, and the board answered
neither IPv4 nor IPv6. The only way out was a power cycle.

## With the hook, it comes back

Rebinding the SDIO functions to `brcmfmac` after resume fails with `ETIMEDOUT`: the card is no
longer answering at the bus level. What works is resetting the **controller** and letting the bus
re-enumerate, then asking for a lease again. That is what
`/usr/lib/systemd/system-sleep/50-wifi-reset.sh` does. The measured run, 2026-11-22:

```
14:49:46  PM: suspend entry (s2idle)
14:50:55  System returned from sleep
14:50:55  wlan0 before       <address>
14:50:56  reset controller 4021000.mmc
14:51:08  wlan0 after        <address> metric 10
```

Thirteen seconds from resume to a usable interface, with no reboot and a successful ping. Bluetooth
(`hci0`) survived untouched, and the RTC alarm woke the board on time.

## `rtcwake -m mem` never runs the hook

`rtcwake -m mem` bypasses systemd entirely, so **no systemd sleep hook runs** — the resume hook is
never called and the network stays dead. Testing suspend with `rtcwake -m mem` on this board will
always show the behaviour of the previous section, however correct the hook is. Use
`systemctl suspend` when you are testing the hook.

## What is still unmeasured

**Whether s2idle saves any current.** The pack was charging during every suspend test, so the
current reading was that of charging, not of suspend. Until someone repeats the test on battery with
the charger disconnected, there is no evidence that suspending saves energy at all. Do not treat
"suspend works" as "suspend is worth using".

## Evidence

- `/sys/power/state` and `mem_sleep` as quoted; the `rtcwake -m mem -s 45` test with its return
  code, the `suspend_stats` counter, the SDIO data errors and the lost interface: measured on the
  lab card, 2026-11-22 (lab notes, not published).
- The failed rebind of the SDIO functions (`ETIMEDOUT`) and the working controller reset: same
  day (lab notes, not published).
- The run with the hook: the log excerpt above, from the hook's own log and the kernel journal
  of one boot, 2026-11-22. Suspend entry 14:49:46, resume 14:50:55, `wlan0` usable 14:51:08, the
  board answering ping with no reboot (lab notes, not published).
- `rtcwake -m mem` skipping the hook: on the test that showed it, the journal had no
  `Reached target Sleep` and no `Starting System Suspend` (lab notes, not published). The hook's
  own header comment says the same.
- Charging during the tests: the battery reported `Charging` in every one, which is why the
  saving is unmeasured (lab notes, not published).

## Not verified

- **Current draw while suspended.** Meaningful number missing; the one measurement that would make
  suspend useful.
- More than one cycle, and a suspend longer than the 69 seconds above.
- The hook on a released image. It is part of the overlay the image is built from, but no
  released image exists and the run above was on a lab card.
- Suspend with the 4G module powered, and with an open SSH session (the test was detached for that
  reason).
