# Tools available for the project

The current tool set is sufficient for several useful non-destructive experiments before buying a dedicated debugger.

## Available

- DT9205A digital multimeter
- MuseLab nanoDLA v1.2, 8 channels, up to 24 MHz, with PulseView on Windows
- FT232RL USB-UART board
- CH341A SPI/I2C programmer
- 1.8 V flash adapter
- SOP clips / adapters

## Best use of each tool

### Multimeter

[Bench measurements](../hardware/2026-12-21/measurements.csv) cover DC voltage, continuity checks and in-circuit resistance. Disconnect all sources before resistance or continuity measurements. The pad-to-pin map remains open.

### Logic analyzer

Configured at 1 MHz for 5 M samples in the [first bench session](../docs/07-bench-log-2026-12-21.md). Verify the input against known levels and establish stable contact before looking for activity at power-up.

### FT232RL

Potentially useful for UART boot experiments after the relevant pins and voltage levels are confidently identified.

### CH341A

Useful only if a compatible external serial flash/EEPROM is actually identified. It does not replace an SWD debugger.

### 1.8 V adapter

Only useful for compatible low-voltage memory devices. It is not a DA14531 SWD adapter.

## Possible future purchase

If SWD becomes necessary, prefer a supported low-cost SEGGER-compatible or DA14531 development/debug route before buying an expensive full J-Link.
