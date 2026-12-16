# RT1320 speaker investigation — paused 2026-12-16

Tracking: [Issue #1](https://github.com/sstewart207/msi-raider-linux-mic/issues/1). Preserve working microphone configuration; no fan/EC work. No driver or mixer modifications made during this investigation.

## Environment
MSI Raider 16 HX B2WH, MS-2651, SKU 2651.3, EndeavourOS, kernel 7.3.8-arch1-1, upstream audio test initramfs. PipeWire 1.6.12. Microphone validated and released at v1.0.0.

## Findings
- PipeWire speaker sink: hw:sofsoundwire,2; stereo FL/FR, 48 kHz; both channels 67%, -10.45 dB, balance 0.00; unmuted. ALSA components cfg-amp:2, spk:rt1320, mic:rt713.
- ALSA mixer: pre/post speaker playback volumes 45,45 (0 dB); both RT1320 FU21 playback volumes 87,87 (0 dB); output switches on; brownout protection on; RX select amp 1 L,L, amp 2 R,R; R0 load mode and temperature controls 0,0 on both; calibration and firmware update controls off. Speaker FIR/IIR EQ byte controls present, DRC enabled. Coefficients not inspected. Do not disable protection or initiate calibration blindly.
- SOF IPC4 firmware intel/sof-ipc4/arl-s/sof-arl-s.ri, version 2.15.0.1. Function topologies: sof-sdca-jack-id0.tplg, sof-sdca-mic-id4.tplg, sof-sdca-1amp-id2.tplg, sof-hdmi-pcm5-id5.tplg. Topology ABI 3:29:1, kernel ABI 3:23:1. No explicit RT1320 initialization errors in filtered dmesg. HDMI converter 3 no PCM warning. The 1amp name alone does not prove an incorrect topology.
- Both SoundWire RT1320 devices enumerate on link 2: sdw:0:2:025d:1320:01:0 and :1. Both bind rt1320-sdca, modalias sdw:m025Dp1320v03c01, runtime suspended at idle.
- Listening test `speaker-test -D default -c 2 -t pink -l 1`: right sounds different and weaker than left.
- Listening test `speaker-test -D default -c 2 -t sine -f 250 -l 1`: left audible, right reported inaudible. This is subjective evidence of possible frequency-dependent imbalance, not proof of a missing woofer, filtering, or hardware fault. Default output routing should be confirmed if needed.

## Resume here
Next command, at low comfortable volume:

```sh
speaker-test -D default -c 2 -t sine -f 1000 -l 1
```

Compare left/right audibility and loudness. Then consider controlled frequency-response measurements, explicit speaker routing, DSP coefficient inspection, and comparison with a known-good boot configuration. No kernel patch until cause is better established. Work one terminal command at a time; ChatGPT guides, Shane operates CLI, Codex not required.
