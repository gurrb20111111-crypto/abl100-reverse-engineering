# Hardware notes

## 21 December 2026 · Power and contact tests

[Bench log](../docs/07-bench-log-2026-12-21.md) · [한국어 실험 기록](../docs/07-bench-log-2026-12-21.ko.md) · [Measurement log](2026-12-21/measurements.csv)

| Session artifact | What it shows |
| --- | --- |
| [Temporary contacts](2026-12-21/temporary-contacts.jpg) | Wire placement on round P1 and rectangular P2. Both pad functions are provisional. |
| [FX2 setup](2026-12-21/pulseview-fx2-setup.webp) | Eight channels visible with 5 M samples at 1 MHz. |
| [Disconnected D0 capture](2026-12-21/pulseview-unconnected-d0.webp) | HIGH with no watch connection. Excluded from target measurements. |

The CSV follows the order of the session. A blank unit means a qualitative indication or an unresolved unit. Grouped readings are recorded once. The source column distinguishes displays seen in photos from values reported during the session. The three public images cover only a subset of the observations.

## Key visible elements

- Separate BLE/RF subsystem based on Renesas/Dialog DA14531
- Main Casio watch-control region driving LCD/time/buttons
- Multiple exposed gold factory test pads
- LCD contact combs and zebra connectors
- Small unidentified six-pin device marked `M02`

## Image naming plan

For future overview images, use stable names such as the following.

```text
hardware/
  pcb-front.jpg
  pcb-back.jpg
  da14531-closeup.jpg
  m02-closeup.jpg
  lcd-stack.jpg
  teardown-overview.jpg
  pads/
    pads-overview.jpg
    pad-map-v1.jpg
```

## Annotation rule

For every annotation, distinguish:

- **observed** — directly visible/measured
- **identified** — matched to vendor documentation with strong evidence
- **candidate** — plausible but not verified

Do not label test pads as SWD/UART until continuity or signal measurements confirm them.
