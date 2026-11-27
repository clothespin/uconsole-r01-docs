# Audio

**Audience:** user. You want sound out of the built-in speakers, and you want to know what the
levels are.

## The hardware path

The D1's internal codec drives the board's headphone signal. ClockworkPi's design takes that same
signal through external amplifiers to the two built-in speakers, and uses two GPIOs to select the
route:

| signal | pin | role |
|---|---|---|
| speaker enable | PE1 | active-high enable of the speaker amplifiers |
| `AUD_SWITCH` | PB2 | selects the D1 headphone signal at the mainboard analog mux, upstream of both the headphone jack and the speaker amplifiers |

Both were unclaimed by any driver in the lab image before the audio patch landed, so neither could
work by accident. The audio route, the pinmux and the mux are all part of the shipped patch.

## Verified: both speakers work

On the lab card, running `speaker-test -t sine -c 2 -l 1` on the default PCM, the operator heard
**both left and right** channels from the built-in speakers. The same snapshot shows what the mixer
looked like at that moment: headphone and DAC at 0 dB, the speaker switch on, DAC Front at unity
for both channels, and the PCM running.

## Levels: the reason your first test sounded silent

The generic ALSA initialisation set the path up quietly — Headphone at **−24 dB**, DAC at
**−20.88 dB**. Two scripted tone tests at those levels produced nothing audible even though `aplay`
exited successfully and the PCM reached `RUNNING`. That is the trap: the software can look perfect
while the analog gain is far too low.

For ordinary playback the shipped state file uses:

| control | value |
|---|---|
| Headphone | **−6 dB** |
| DAC | **0 dB** |
| DAC Front | unity |
| Speaker switch | on |

`/var/lib/alsa/asound.state` holds those values and `alsactl` restores them without a reboot. Check
what you have:

```sh
alsamixer                 # look at Headphone, DAC, DAC Front, Speaker
speaker-test -t sine -c 2 -l 1
```

If a card was configured by something else and the speakers are quiet, raise Headphone and DAC
before concluding anything is broken.

## What "the PCM is running" proves

A clean `aplay` exit and an advancing hardware pointer prove PCM and DMA operation: two seconds of
stereo at 48 kHz and at 44.1 kHz both reached `RUNNING` with the DAC clocks at 24.576 MHz and
22.5792 MHz and a clean exit. They do **not** prove that a waveform reached the speaker — only a
person listening does. That distinction is why the audio row in this book's status table is marked
verified by an operator observation, not by a log line.

## Evidence

- The codec patches and their origin in OpenWrt 25.12's D1/T113s codec series: patches 0006 to
  0010 of the patch series, and `NOTICE-inheritance.md` in the patch repository.
- The two GPIOs: the `codec` node of the board device tree (patch 0018 of the series), which
  names PE1 and PB2, read against ClockworkPi's mainboard v3.14 schematic.
- Both speakers audible, and the mixer state at that moment: `speaker-test -t sine -c 2 -l 1` on
  the lab card, 2026-11-20, with the operator listening and the mixer captured in the same run
  (lab notes, not published).
- The silent scripted tests at −24 dB / −20.88 dB with successful `aplay` exits: a scripted tone
  test on the lab card the same day, which the operator could not hear, with a snapshot of the
  analog path during playback. The same test under the vendor's kernel, and a replay of it, were
  silent too, until the levels were raised in `alsamixer` (lab notes, not published).
- PCM, DMA and clock figures, and `hw:Codec,0` in the card list: a playback test of two seconds
  of stereo at each rate, same day (lab notes, not published).
- The initial quiet values, and the restore through `alsactl` without a reboot: mixer dumps
  before and after, same day (lab notes, not published).

## Not verified

- **Headphone jack output and jack detection.** Not measured; the operator's listening test was on
  the speakers.
- **Microphone capture**, including the headset microphone route. The card exposes a capture device,
  but nothing has been recorded and played back.
- Per-application volume and any PulseAudio/PipeWire layer: the tests went straight to ALSA.
- Audio over Bluetooth: the adapter is functional, but no audio profile has been exercised.
