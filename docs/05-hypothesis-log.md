# 05. Hypothesis log

This file records ideas that were strengthened, weakened, or corrected as new evidence appeared.

## H1 — The stock watch may already contain hidden notification support

**Status:** weakened, not fully disproven.

Reason: the observed GATT table did not show the characteristic pattern associated with notification-capable Casio models in public reverse-engineering projects.

## H2 — The BLE MCU is probably Nordic nRF52

**Status:** disproven by physical evidence.

The actual PCB marking strongly identifies the BLE SoC as Renesas/Dialog DA14531.

## H3 — No visible external flash means firmware must live in OTP

**Status:** unsupported / too strong.

DA14531 supports several boot arrangements. The main Casio controller could potentially load code into DA14531 RAM at boot, or another serial source could be involved.

## H4 — No standard DFU service means there is no bootloader path

**Status:** unsupported.

Normal GATT visibility and boot/debug interfaces are different questions.

## H5 — Generic BLE disconnect proves always-connected operation is impossible because of battery life

**Status:** weakened.

Disconnects may have protocol, timeout, or client-behavior causes. More evidence is needed before making a power-budget conclusion.

## H6 — A small six-pin `M02` device is external flash

**Status:** unconfirmed.

Package and marking alone are insufficient for functional identification.

## H7 — Full teardown made the original watch permanently unusable

**Status:** not established.

The reassembly problems observed so far are consistent with mechanical alignment and LCD pressure/contact issues. No irreversible electrical failure has been demonstrated.

**21 December 2026 update.** A reported 0.00 V prompted separate checks at the holder, free leads and board. The later reading was about 3 V at the candidate board contacts. The analyzer had no connection to the watch during the recorded HIGH. Neither result settles H7. See the [bench log](07-bench-log-2026-12-21.md).

## Current architecture hypothesis

The strongest working model is:

```text
+--------------------------+
| Main Casio watch logic   |
| time / LCD / buttons     |
+------------+-------------+
             |
      UART / SPI / ?
             |
+------------v-------------+
| Renesas DA14531 BLE SoC  |
+------------+-------------+
             |
            BLE
             |
          smartphone
```

A particularly important possibility is that the main watch controller may load the BLE application into DA14531 RAM during startup. This is only a hypothesis until boot traffic is observed.

## Research lesson

The project reinforced one rule repeatedly:

> Reverse engineering is not proving the first guess. It is discarding explanations that no longer fit the evidence.
