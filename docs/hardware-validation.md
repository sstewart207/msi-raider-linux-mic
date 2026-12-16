# B2WH hardware validation — 2026-12-16

Tester: Shane Stewart. MSI Raider 16 HX B2WH, MS-2651, SKU 2651.3, Intel Core Ultra 9 275HX, EndeavourOS, Linux 7.3.8-arch1-1.

The custom initramfs `initrd-raider-upstream` preloaded `snd_soc_acpi_intel_match`. The tested source contains the RT713 VB jack/DMIC configuration on link 0 and dual RT1320 amplifiers on link 2, as developed upstream for the B2WI by JJ Gault. The exact upstream Git revision used for the local build has not been recovered.

## Observations

- ALSA card 1, device 4: Microphone; device 1: Jack In.
- PipeWire 1.6.12: SoundWire Microphones selected as default input.
- Five-second S16_LE stereo recording at 48 kHz and playback completed without errors; tester confirmed audible captured music.
- Tester subsequently confirmed using the internal microphone for ChatGPT browser voice input.
- Compiled and running module `srcversion` both reported `96E3F8974D14799508D3BFA`; installed module reported `592D2666F460DB90671721B`.

## Reproduction on the tested boot image

```sh
uname -r
arecord -l
wpctl status
arecord -D plughw:1,4 -f S16_LE -r 48000 -c 2 -d 5 /tmp/upstream-mic-test.wav && aplay /tmp/upstream-mic-test.wav
cat /sys/module/snd_soc_acpi_intel_match/srcversion
```

Card and device numbers may vary; inspect ALSA enumeration before recording. The historical patch is not required on the tested upstream configuration. This report does not establish stock-kernel compatibility, exact upstream commit identity, speaker balance, or formal upstream acceptance. No upstream report has been submitted.
