> **Generated mirror.** The canonical source is in the DragonPWR repository. Edit the repository docs, not this wiki copy.

# DragonPWR documentation index

This directory is the canonical technical record for DragonPWR. The GitHub Wiki
is a generated reading surface; edit these source documents in the repository,
not the generated wiki copies.

## Current product status

DragonPWR has a bench-verified Phase 1 baseline on original Panda PWR **V1
(ESP32-C2)** hardware:

*   ESP8684 / ESP32-C2 target boots and provisions through dragon-core.
*   Mains relay and USB1 switching are verified.
*   Safe boot and power-restore policy are implemented.
*   Product API, stock-compatible routes, control-token authorization, event log,
    browser OTA, maintenance routes, shared DragonPWR dashboard and permanent
    product-owned `/power` control/recovery UI are implemented.
*   The HLW8112 metering hardware and stock metering algorithm are recovered, but
    `dp_meter` is not implemented yet.
*   Printer integration and the print-aware power interlock are not implemented yet.

On **V2 (ESP32-C3)**, merged [#42](https://github.com/danielbrownjr/DragonPWR/pull/42)
and [#43](https://github.com/danielbrownjr/DragonPWR/pull/43) provide an opt-in
laboratory GPIO7 pulse path, a non-actuating software power model/service,
software-only status and maintenance coordination. **Normal V2 power switching
is disabled; physical relay/contact state and reset-under-HIGH behavior remain
unverified.** No production activation or electrical qualification is implied.

Open hardware questions remain intentionally recorded. They are not documentation
gaps: where a component or trace is unverified, the docs say so.

## Read by task

| Need | Canonical document |
|---|---|
| Set up native IDF and build either board | [Native ESP-IDF development](https://github.com/danielbrownjr/DragonPWR/blob/fa4236dfbfe71ece9eec7556d5a1f2d26f018053/docs/NATIVE_IDF.md) |
| Compare IDF versions and inspect build evidence | [2026-11-18 native validation](https://github.com/danielbrownjr/DragonPWR/blob/fa4236dfbfe71ece9eec7556d5a1f2d26f018053/docs/validation/2026-11-18-native-idf.md) |
| Install DragonPWR, back up stock, recover a unit | [Installation & Recovery](Installation-and-Recovery) |
| Understand boot order and component boundaries | [Architecture](Architecture) |
| Integrate against the HTTP surface | [API](API) |
| See the hardware pin map and teardown evidence | [Hardware Analysis](Hardware-Analysis) |
| Implement or review metering | [Metering Reverse Engineering](Metering-Reverse-Engineering) |
| Follow real bench evidence chronologically | [Bench Notes](Bench-Notes) |
| See V1 planned work and deliberate non-goals | [V1 roadmap](Roadmap) |
| Follow the separate provisional V2 planning track | [V2 roadmap](https://github.com/danielbrownjr/DragonPWR/blob/fa4236dfbfe71ece9eec7556d5a1f2d26f018053/docs/V2_ROADMAP.md) |
| Understand merged V2 power-control software and outstanding gates | [V2 PWR integration](https://github.com/danielbrownjr/DragonPWR/blob/fa4236dfbfe71ece9eec7556d5a1f2d26f018053/docs/V2_PWR_INTEGRATION.md) |
| Understand the manual opt-in GPIO7 lab experiment | [V2 experimental switching](https://github.com/danielbrownjr/DragonPWR/blob/fa4236dfbfe71ece9eec7556d5a1f2d26f018053/docs/V2_EXPERIMENTAL_SWITCHING.md) |
| Evaluate V2 startup, reset and restore safety questions | [V2 safe boot and recovery](https://github.com/danielbrownjr/DragonPWR/blob/fa4236dfbfe71ece9eec7556d5a1f2d26f018053/docs/V2_SAFE_BOOT_RECOVERY.md) |
| Reproduce stock-firmware analysis | [analysis/README.md](Stock-Firmware-Analysis-Tools) |
| Maintain the GitHub Wiki mirror | [Wiki publishing](https://github.com/danielbrownjr/DragonPWR/blob/fa4236dfbfe71ece9eec7556d5a1f2d26f018053/docs/WIKI.md) |
| Cut and package firmware releases | [Releasing](https://github.com/danielbrownjr/DragonPWR/blob/fa4236dfbfe71ece9eec7556d5a1f2d26f018053/docs/RELEASING.md) |
| Read the first release candidate notes | [0.0.1rc1](https://github.com/danielbrownjr/DragonPWR/blob/fa4236dfbfe71ece9eec7556d5a1f2d26f018053/docs/releases/0.0.1rc1.md) |

## Authority and chronology

*   **README.md** is the project front door and quick-start.
*   **Architecture/API/Installation** describe current DragonPWR behavior.
*   **Hardware Analysis** is the consolidated hardware reverse-engineering record.
*   **Metering Reverse Engineering** is the consolidated stock-HLW8112 behavior
    record and the implementation contract for the future `dp_meter`.
*   **Bench Notes** are chronological lab notes. Later sessions supersede earlier
    hypotheses where the two conflict.
*   **Roadmap** distinguishes shipped behavior from future phases.

Do not promote an inference from the bench log into a confirmed hardware fact
without updating the consolidated document that owns that fact.
