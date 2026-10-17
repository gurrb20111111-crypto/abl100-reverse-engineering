# Tools available for the project

The current tool set is sufficient for several useful non-destructive experiments before buying a dedicated debugger.

## Available

- multimeter
- 8-channel 24 MHz logic analyzer
- FT232RL USB-UART board
- CH341A SPI/I2C programmer
- 1.8 V flash adapter
- SOP clips / adapters

## Best use of each tool

### Multimeter

First priority. Use continuity mode to map exposed pads to DA14531 package pins and known rails.

### Logic analyzer

High-value next step. Observe candidate lines during power-up to detect UART/SPI-like traffic and possible host-loaded firmware transfer.

### FT232RL

Potentially useful for UART boot experiments after the relevant pins and voltage levels are confidently identified.

### CH341A

Useful only if a compatible external serial flash/EEPROM is actually identified. It does not replace an SWD debugger.

### 1.8 V adapter

Only useful for compatible low-voltage memory devices. It is not a DA14531 SWD adapter.

## Possible future purchase

If SWD becomes necessary, prefer a supported low-cost SEGGER-compatible or DA14531 development/debug route before buying an expensive full J-Link.
