# 04. BLE SoC identification

The most important hardware finding came from the actual PCB.

## Package marking

The BLE-side IC was photographed with the marking:

```text
531
549
AE
```

The package, marking scheme, and surrounding RF/crystal layout are consistent with the **Renesas/Dialog DA14531 SmartBond TINY**.

## Why this matters

This changed the project significantly.

Earlier, an nRF52-family part had been considered plausible based on the product category and modern BLE use. Physical evidence contradicted that assumption.

The DA14531 gives a much more specific investigation path because it is a documented BLE SoC based on Arm Cortex-M0+.

Relevant properties include:

- Arm Cortex-M0+
- Bluetooth Low Energy
- internal ROM / RAM / OTP architecture
- SWD debug interface
- multiple boot options including serial boot modes

## Important terminology correction

`APPROTECT` is Nordic terminology and should not be applied to the DA14531.

For this device, the correct question is simply whether SWD/debug access has been enabled or disabled through the DA14531's own production configuration / security mechanisms.

## SWD signals of interest

From DA14531 documentation:

- `P0_10` — SWDIO
- `P0_2` — SWCLK

These become priority targets for continuity mapping from package pins to exposed factory test pads.

## Date/lot marking caution

The middle code `549` follows the vendor's `yww`-style marking convention, but it should not be casually expanded to a specific full calendar year without additional product context.

## Other unidentified component

A small six-pin component marked `M02` is visible on the PCB.

It is **not** safe to label it as SPI flash from package/marking alone.

Likewise, the absence of an obvious 8-pin flash package does **not** prove that the entire DA14531 application image resides in OTP.
