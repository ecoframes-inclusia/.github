<p align="center"><img src="https://raw.githubusercontent.com/ecoframes-inclusia/inclusia-hub-hardware/main/images/inclusia-hub-cover.jpg" alt="Inclusia Hub, cinema accessibility, one screening for everyone. A black box with an 8-inch screen showing live sound levels for 16 channels and four upright antennas." width="720"></p>

# Inclusia Hub

**One screening, for every person.** Inclusia Hub is an open-source box for the cinema's projection booth. The film plays
once; every person in the hall chooses the version they need: the original sound, a dub in their language, audio
description, an easier version, subtitles read aloud, or their own volume. The sound reaches Auracast™-ready earbuds,
hearing aids and headsets over Bluetooth® LE Audio, and smartphones over the venue's Wi-Fi.

By [EcoFrames non-profit organisation](https://ecoframes.gr), Greece. Made for EasyEDA Spark 2027.

> **Project under development.** The boards are release candidates (v1.0.0-rc.1; the HALL Board and the P4 Card v1.0.0-rc.2, the Motherboard v1.0.0-rc.3). Nothing is
> certified: we make no claim of Bluetooth qualification or Auracast certification, and there is no EMC, radio or safety
> approval. The firmware runs today on the Inclusia Hub development prototype
> (Waveshare ESP32-P4-Module-DEV-KIT and Espressif ESP32-S31 boards).

## Repositories

| Repository | What | Licence |
|---|---|---|
| [inclusia-hub-hardware](https://github.com/ecoframes-inclusia/inclusia-hub-hardware) | The boards (Power, HALL, S31, P4, Audio IN, Audio OUT, Motherboard), documents and the test report | CERN-OHL-S-2.0; documents CC BY-SA 4.0 |
| [inclusia-hub-enclosure](https://github.com/ecoframes-inclusia/inclusia-hub-enclosure) | The case: 18 parts with their STEP, STL and drawings, the parts to buy, assembly and safety notes | CERN-OHL-S-2.0; documents CC BY-SA 4.0 |
| [inclusia-hub-firmware](https://github.com/ecoframes-inclusia/inclusia-hub-firmware) | The firmware of the hub (ESP32-P4), the radios (ESP32-S31), the encoder and the touch screen | Apache-2.0 |
| [ecoframes-show-player](https://github.com/ecoframes-inclusia/ecoframes-show-player) | The Show Player Windows software: plays the film and sends its sound versions to the hub (alpha 0.57.8) | MIT |
| [ecoframes-listen](https://github.com/ecoframes-inclusia/ecoframes-listen) | The EcoFrames Listen Android app: the audience's smartphone app, made to be used with a screen reader (alpha 1.0.0) | MIT |

## Follow and contact

- Videos, with captions and audio description: [YouTube @inclusiahub](https://www.youtube.com/@inclusiahub)
- Website, the whole project, the boards and the firmware in your browser: [inclusia.ecoframes.gr](https://inclusia.ecoframes.gr/)
- Project page: [EasyEDA Spark 2027](https://oshwlab.com/info765/project_vvfmarmk)
- Questions, venues and festivals, accessibility feedback: [Discussions](https://github.com/orgs/ecoframes-inclusia/discussions)
- Contact: info@ecoframes.gr

<sub>Bluetooth® and Auracast™ are trademarks of Bluetooth SIG, Inc. This open-source project is not qualified or licensed by the Bluetooth SIG. Espressif and ESP32 are trademarks of Espressif Systems. "Inclusia", "Inclusia Hub" and "EcoFrames" and their logos are not licensed for use by others.</sub>
