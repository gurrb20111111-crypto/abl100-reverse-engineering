# Hardware notes

This directory is reserved for board photos, annotated close-ups, pad maps, and mechanical stack-up notes.

## Key visible elements

- Separate BLE/RF subsystem based on Renesas/Dialog DA14531
- Main Casio watch-control region driving LCD/time/buttons
- Multiple exposed gold factory test pads
- LCD contact combs and zebra connectors
- Small unidentified six-pin device marked `M02`

## Image naming plan

When photos are added, use stable names instead of phone-generated filenames:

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
