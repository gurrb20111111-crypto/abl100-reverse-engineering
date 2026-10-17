# Open questions

The project is currently blocked by a small set of high-value unknowns.

## Firmware origin

Where does the DA14531 application code come from on every boot?

Candidates:

- OTP-resident application
- host-loaded RAM image
- external serial memory
- hybrid configuration

The fastest discriminating experiment is boot-time logic analysis on likely host-interface pins.

## Debug access

Is SWD enabled on the production watch?

This should not be tested until SWDIO/SWCLK are mapped confidently to exposed pads.

## Main-controller interface

How does the main Casio logic communicate with DA14531?

Candidates include UART, SPI, GPIO signaling, or another serial arrangement.

## `M02` component

What is the actual identity/function of the small six-pin device marked `M02`?

Do not classify it as flash, regulator, level shifter, or another part without electrical or datasheet evidence.

## Stock notification capability

Is there any undocumented stock command path that can trigger buzzer/backlight behavior from BLE, even if full notification support is absent?

## Product direction

If stock firmware modification is not practical, which external form factor best preserves the ABL-100 aesthetic?

- strap module
- buckle module
- bracelet / cuff
- pendant

## Research direction

Could this project become a reproducible embedded-security / reverse-engineering education case study?

A useful educational framing would focus on evidence collection, protocol observation, hardware identification, boot-path reasoning, and non-destructive experimentation rather than exploit development.
