# Casio ABL-100WE Reverse Engineering

Reverse engineering and modification research on the **Casio ABL-100WE (Module 3565)**, a retro digital watch with a Bluetooth Low Energy (BLE) radio.

> Goal: keep the retro digital-watch experience while finding out whether phone notifications (call / KakaoTalk / SMS) can be told apart through BLE, custom firmware, or an external low-power coprocessor.

## Summary

| | |
|---|---|
| **Question** | Can a stock Casio ABL-100WE signal different kinds of phone notifications without losing its retro design? |
| **Approach** | External BLE reconnaissance first, then physical teardown, then chip identification from datasheets, with every claim tracked as observation, inference, or hypothesis |
| **Main finding so far** | The BLE SoC is a **Renesas/Dialog DA14531** (Arm Cortex-M0+), not the Nordic nRF52 I first assumed. The stock GATT table shows no notification characteristic of the kind used by notification-capable Casio models. |
| **Status** | Hardware architecture identified. Firmware boot path and debug (SWD) accessibility are still unknown. |
| **Next step** | Non-destructive test-pad mapping and logic-analyzer capture of boot-time traffic before any debugger connection |

## What I did

- **BLE reconnaissance:** enumerated the watch's GATT services and characteristics with a BLE client on iPhone (nRF Connect), found the Casio proprietary service `26EB000D-...`, and compared it with public Casio protocol work (`gshock_api`, Gadgetbridge). See [`docs/02-ble-recon.md`](docs/02-ble-recon.md) and [`ble/gatt-map.md`](ble/gatt-map.md).
- **Teardown:** opened the watch down to the PCB and LCD stack, documented the zebra-connector LCD contact and the mechanical stack-up, and worked through reassembly failures. See [`docs/03-teardown.md`](docs/03-teardown.md).
- **Chip identification:** read the package marking `531 / 549 / AE` on the PCB and matched marking, package, and crystal layout to the DA14531 datasheet. See [`docs/04-chip-identification.md`](docs/04-chip-identification.md).
- **Hypothesis tracking:** kept a log of seven hypotheses and how each was strengthened, weakened, or disproven by new evidence. See [`docs/05-hypothesis-log.md`](docs/05-hypothesis-log.md).
- **Safe next-step plan:** ordered the remaining experiments from least to most invasive and excluded irreversible operations (mass erase, OTP writes) until the original state is documented. See [`docs/06-next-steps.md`](docs/06-next-steps.md).

Tools on hand: iPhone BLE client, multimeter, 8-channel 24 MHz logic analyzer, FT232RL USB-UART board, CH341A programmer with 1.8 V adapter.

A Korean write-up of the first stage is in [`blog/episode-01.md`](blog/episode-01.md) and on my blog (https://blog.naver.com/useryim/224397729672).

*All observations, measurements, teardown, and photographs are my own. The English documentation was organized from my notes with the help of an AI assistant.*

## Project status

**Current phase:** hardware architecture identified; firmware boot path and debug accessibility remain unknown.

### Confirmed / strongly supported

- Target device: **Casio ABL-100WE, Module 3565**
- BLE exposes Casio proprietary service family `26EB...`
- Observed characteristics include `0023`, `0024`, `002C`, `002D`, `002E`, `002F`
- No obvious notification characteristic was observed during the initial GATT reconnaissance
- PCB teardown exposed a BLE SoC marked `531 / 549 / AE`
- Marking, package, crystal placement, and vendor documentation strongly identify the BLE SoC as **Renesas/Dialog DA14531 SmartBond TINY**
- DA14531 is an **Arm Cortex-M0+ BLE SoC** with SWD support, ROM/RAM/OTP architecture, and serial boot options
- LCD is connected through pressure-contact zebra connectors; mechanical stack-up matters as much as electronics during reassembly

### Still unknown

- Where the production BLE firmware actually comes from: OTP, host-loaded RAM, or another serial source
- Whether SWD/debug is enabled on the production watch
- Which exposed factory pads map to SWDIO / SWCLK / reset / serial boot pins
- Whether the main Casio controller loads code or commands into the DA14531 at boot
- Whether stock firmware can be extended safely without replacing the BLE subsystem

## Original idea

The first idea was intentionally modest:

```text
iPhone
  |
  | BLE / ANCS
  v
ABL-100WE
  |
  +-- Call      -> long vibration
  +-- KakaoTalk -> two short vibrations
  +-- SMS       -> three short vibrations
```

The goal was **not** to turn the ABL-100 into a full smartwatch with message text on the segment LCD. The goal was to keep the retro appearance and add minimal, glance-free notification awareness.

## Investigation path

1. **BLE reconnaissance before disassembly**
2. Compare the observed GATT layout with public Casio reverse-engineering projects
3. Search certification / teardown material to narrow down candidate BLE silicon
4. Physical teardown and PCB photography
5. Identify the BLE SoC from package marking
6. Re-evaluate earlier assumptions against the DA14531 documentation
7. Plan non-destructive pad mapping and boot-traffic observation
8. Only then consider SWD / UART experiments

## Repository map

```text
docs/
  01-project-goal.md
  02-ble-recon.md
  03-teardown.md
  04-chip-identification.md
  05-hypothesis-log.md
  06-next-steps.md
research/
  known-facts.md
  open-questions.md
  references.md
blog/
  episode-01.md
hardware/
  README.md
ble/
  gatt-map.md
```

## Key lesson

This project repeatedly changed direction as better evidence appeared.

Early assumptions included "probably nRF52", "maybe mask ROM / OTP", "no visible DFU means no bootloader", and "disconnects probably mean a battery limitation". Several of those were unsupported or too strong.

The most useful rule so far has been:

> **Separate observation, inference, and speculation. Update the model when new physical evidence appears.**

## Safety / scope

This repository documents reverse engineering of personally owned hardware for learning, interoperability, modification, and research. Destructive steps are avoided where possible. Debug-write, OTP-write, mass-erase, or irreversible operations should never be the first experiment.

## References

See [`research/references.md`](research/references.md).

---

Work in progress. The next milestone is mapping candidate test pads and observing boot-time activity around the DA14531 before attempting any debugger connection.
