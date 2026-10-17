# 06. Next experiments

The next steps are intentionally ordered from least destructive to most invasive.

## 1. Continuity-map exposed test pads

Use a multimeter in continuity mode to map accessible gold test pads to DA14531 pins of interest.

Priority signals:

- SWDIO (`P0_10`)
- SWCLK (`P0_2`)
- reset / boot-related pins
- likely UART / serial-boot pins
- ground and supply references

Record each candidate pad with a photo and stable label.

## 2. Observe boot-time activity with a logic analyzer

A low-cost 8-channel 24 MHz logic analyzer is already available.

Capture candidate digital lines from power-up onward.

Questions:

- Does a large burst occur immediately after reset?
- Are there UART-like or SPI-like transactions between the main Casio logic and DA14531?
- Does activity suggest that application code is being loaded into RAM?

If a substantial transfer occurs at every boot, the host-loaded-firmware hypothesis becomes much stronger.

## 3. UART boot experiments only after pin mapping

An FT232RL USB-UART board is available and may be useful if the relevant serial boot path can be safely reached.

Do not blindly inject signals into unidentified pads.

## 4. Identify external serial memory only if evidence supports it

A CH341A programmer and 1.8 V adapter are available.

These are useful only if an actual compatible serial memory device is identified. They are not substitutes for a DA14531 SWD probe.

## 5. SWD read-only investigation

If continuity mapping identifies SWDIO/SWCLK and the production configuration allows debug access, attempt the least invasive read-only checks first.

Avoid:

- mass erase
- OTP programming
- debug-configuration writes
- any operation that changes the original state before it is documented

A supported low-cost SEGGER / J-Link-compatible path or DA14531 development/debug kit may be preferable to buying an expensive full J-Link immediately.

## 6. Product fallback: external BLE coprocessor

If stock firmware modification proves impractical, build the useful product anyway.

Candidate architecture:

```text
iPhone
  |
  | ANCS
  v
nRF52840 module
  |
  +-- haptic motor / DRV2605L
  +-- buzzer or LED pattern
  +-- optional electronic button emulation
  |
stock ABL-100 module
```

Possible physical locations:

- watch strap
- buckle
- bracelet/cuff
- pendant

This preserves the original retro display while moving the power-hungry or space-intensive smart subsystem outside the watch case.
