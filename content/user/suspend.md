# Suspend and resume

**Audience:** user. You want the device to sleep, or you've resumed from sleep and the network doesn't work.

## One suspend cycle measured working; savings unknown

Suspend is s2idle: `/sys/power/state` contains `freeze mem`, `mem_sleep` is `[s2idle]`, no hibernation (no swap or zram).

The Wi-Fi card doesn't resume correctly on its own; a resume hook re-initializes it. With the hook I measured one suspend cycle on 2026-11-22: suspend, resume from RTC alarm, network working 13 seconds after resume. That's the extent of the evidence: one cycle, 69 seconds duration, while the pack was charging. No measurement of whether suspending saves energy.

Nothing in the image will suspend by itself: no idle policy, no lid switch. Use `systemctl suspend` to suspend.

## Without the hook, Wi-Fi doesn't work after resume

First real test: `rtcwake -m mem -s 45` returned 0, `/sys/power/suspend_stats/success` incremented to 1, wall clock matched the alarm (45s), SoC resumed with console working. Then: SDIO data errors, `wlan0` disappeared, and the board didn't respond to IPv4 or IPv6. Had to power cycle.

## With the hook

Rebinding the SDIO functions to `brcmfmac` after resume fails with `ETIMEDOUT` (card no longer responding at the bus level). What works is resetting the **controller** so the bus re-enumerates, then requesting a lease again. That's what `/usr/lib/systemd/system-sleep/50-wifi-reset.sh` does. Measured on 2026-11-22:

```
14:49:46  PM: suspend entry (s2idle)
14:50:55  System returned from sleep
14:50:55  wlan0 before       <address>
14:50:56  reset controller 4021000.mmc
14:51:08  wlan0 after        <address> metric 10
```

Thirteen seconds to working interface after resume without rebooting, successful ping. Bluetooth (`hci0`) survived untouched. RTC alarm woke the board as scheduled.

## `rtcwake -m mem` doesn't use the hook

`rtcwake -m mem` bypasses systemd: **no systemd sleep hook will run**. You won't get the resume hook, and your network will be dead after resume. Testing suspend with `rtcwake -m mem` will always produce the same results as the previous section, no matter how good the hook is. If you're testing the hook use `systemctl suspend`.

## Unmeasured

**Whether s2idle saves any current.** Every suspend test was done while the pack was charging, so the current reading was for charging not suspend. Until someone measures that on battery (no charger) we don't know whether suspending saves energy. Don't mistake "suspend works" for "suspend is worthwhile".

## Evidence

- `/sys/power/state` and `mem_sleep` as above, `rtcwake -m mem -s 45` return code, `/sys/power/suspend_stats/success`, SDIO data errors and the lost interface: measured on lab card 2026-11-22.
- Failed rebind of SDIO functions (`ETIMEDOUT`) and successful controller reset: same day.
- Suspend cycle with hook: log excerpt (from the hook's log and kernel journal for one boot) 2026-11-22. Suspend entry 14:49:46, resume 14:50:55, `wlan0` usable 14:51:08, ping successful without reboot.
- `rtcwake -m mem` not running the hook: the test that showed that had no `Reached target Sleep` or `Starting System Suspend` in the journal. Same thing in the comment header of the hook.
- Charging during the tests: battery reported `Charging` every time. That's why the savings are unmeasured.

## Not verified

- **Current while suspended.** The only measurement that would show suspend is worthwhile.
- More than one cycle, or a suspend longer than 69s.
- Hook on a released image: it's in the overlay the image is built from but there's no released image and the test was on a lab card.
- Suspend with 4G module on, or an open SSH session (test was detached for that reason).
