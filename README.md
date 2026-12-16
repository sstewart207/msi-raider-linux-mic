# MSI Raider Linux Microphone Fix

Linux kernel ASoC SoundWire microphone support for the MSI Raider 16 HX B2WH.

## Validated hardware

- Motherboard: MSI MS-2651
- Processor: Intel Core Ultra 9 275HX
- Audio codec: Realtek RT713
- Distribution: EndeavourOS
- Tested kernel: 7.3.8-arch1-1

## Problem

The internal microphone was not exposed as an ALSA capture device because the RT713 configuration declared only one endpoint.

## Solution

Enable a second RT713 endpoint in `soc-acpi-intel-arl-match.c`, allowing the internal microphone to enumerate.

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

Related RT713 and dual RT1320 support was previously developed upstream by JJ Gault for the MSI Raider B2WI. Our independently developed microphone fix is hardware-validated on the B2WH using kernel 7.3.8-arch1-1. Compatibility with the official upstream implementation remains to be tested.

## Credits

- **Shane Stewart** — Project author, maintainer, kernel development and physical hardware validation.
- **ChatGPT (OpenAI)** — AI-assisted kernel debugging, patch development, deployment and documentation.

Developed collaboratively using an AI-first software engineering workflow.

Original Linux kernel contributors retain their respective copyright and attribution.

## License

The kernel patch is licensed under GPL-2.0-only.

Original source copyright (c) 2023 Intel Corporation. Existing contributor attribution is retained.
