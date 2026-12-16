# MSI Raider Linux Microphone Fix

Linux kernel ASoC SoundWire microphone support for the MSI Raider 16 HX B2WH.

**Status: microphone functionality validated; historical patch retained for reference.** The tested upstream-style implementation already provides the required microphone endpoint on the B2WH. Do not apply the historical patch on top of that implementation.

See the [hardware validation report](docs/hardware-validation.md) for test evidence and limitations.

## Validated hardware

- Motherboard: MSI MS-2651
- Processor: Intel Core Ultra 9 275HX
- Audio codec: Realtek RT713
- Distribution: EndeavourOS
- Tested kernel: 7.3.8-arch1-1

## Problem

The internal microphone was not exposed as an ALSA capture device because the RT713 configuration declared only one endpoint.

## Historical solution

The original independently developed patch enables a second RT713 endpoint in `soc-acpi-intel-arl-match.c`, allowing the internal microphone to enumerate.

## Hardware validation

- Custom kernel module: PASS
- ALSA microphone enumeration: PASS
- Microphone recording: PASS
- Browser microphone functionality: PASS
- Persistent boot configuration: PASS

## Dependencies

The patch was validated against an existing speaker-enabled kernel configuration. Standalone compatibility with stock Linux remains to be verified.

Speaker amplifier tuning is outside the scope of this project.

## Upstream status

Related RT713 and dual RT1320 support was previously developed upstream by JJ Gault for the MSI Raider B2WI. Our independently developed microphone fix is hardware-validated on the B2WH using kernel 7.3.8-arch1-1. On 2026-12-16, the Raider Upstream Audio Test boot image was successfully tested on the B2WH. ALSA exposed the internal microphone as `plughw:1,4`; PipeWire exposed SoundWire Microphones as the default input. A five-second stereo capture at 48 kHz, S16_LE completed without errors, and audible recorded music was confirmed during playback. Loaded-module provenance was verified by matching the compiled test module and running module `srcversion`: `96E3F8974D14799508D3BFA`. The installed stock module reported `592D2666F460DB90671721B`. The running kernel command line identified `initrd-raider-upstream` and `rd.driver.pre=snd_soc_acpi_intel_match`. Standalone stock-kernel compatibility remains to be verified. No upstream submission or acceptance is claimed.

## Upstream test reproduction

```bash
arecord -l && wpctl status
arecord -D plughw:1,4 -f S16_LE -r 48000 -c 2 -d 5 /tmp/upstream-mic-test.wav && aplay /tmp/upstream-mic-test.wav
```

## Credits

- **Shane Stewart** — Project author, maintainer, kernel development and physical hardware validation.
- **ChatGPT (OpenAI)** — AI-assisted kernel debugging, patch development, deployment and documentation.

Developed collaboratively using an AI-first software engineering workflow.

JJ Gault is credited for the existing upstream RT713 VB and dual RT1320 implementation. The exact upstream source revision used for our local test build has not been recovered.

Original Linux kernel contributors retain their respective copyright and attribution.

## License

The kernel patch is licensed under GPL-2.0-only.

Original source copyright (c) 2023 Intel Corporation. Existing contributor attribution is retained.
