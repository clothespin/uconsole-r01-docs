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

- The codec patch, its OpenWrt 25.12 provenance, and the two GPIOs (PE1 speaker enable, PB2
  `AUD_SWITCH`): the audio section of the battery/audio follow-up,
  `evidence/battery-audio-mainline/README.md`, with the schematics
  `evidence/battery-audio-mainline/clockwork_Mainboard_V3.14_Schematic.pdf` and the local patch
  `patches/mainline-d1-uconsole-audio.patch`.
- Both speakers audible, and the mixer state at that moment: `speaker-test-stereo-84.txt` in the
  same directory; boot ID and build recorded there.
- The silent scripted tests at −24 dB / −20.88 dB and their successful `aplay` exits:
  `speaker-tone-84.txt`, `analog-path-84.txt`, `vendor-speaker-tone.txt`, `vendor-speaker-tone-replay.txt`
  (the vendor boot's tests were silent too, until levels were raised in `alsamixer`).
- PCM/DMA and clock figures, `hw:Codec,0` in the card list: `pcm-dma-84.txt`, `audio-probe-84.txt`.
- Mixer restore through `alsactl`: `mixer-restore-84.txt`; initial quiet values:
  `audio-mixer-initial-84.txt`.

Captures are held privately; the numbers above are from the files named.

## Not verified

- **Headphone jack output and jack detection.** Not measured; the operator's listening test was on
  the speakers.
- **Microphone capture**, including the headset microphone route. The card exposes a capture device,
  but nothing has been recorded and played back.
- Per-application volume and any PulseAudio/PipeWire layer: the tests went straight to ALSA.
- Audio over Bluetooth: the adapter is functional, but no audio profile has been exercised.
