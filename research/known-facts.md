# Known facts and evidence levels

This file keeps observation separate from interpretation.

## Directly observed

- The target watch is a Casio ABL-100WE, Module 3565.
- The watch exposes a Casio proprietary BLE service in the `26EB...` family.
- Characteristics with suffixes including `0023`, `0024`, `002C`, `002D`, `002E`, and `002F` were observed.
- The PCB contains an IC marked:

```text
531
549
AE
```

- The LCD assembly uses long elastomeric zebra connectors between LCD electrodes and PCB contact combs.
- Multiple exposed gold test pads are present around the BLE-side circuitry.

## Strongly supported inference

The `531` device is a Renesas/Dialog **DA14531 SmartBond TINY**.

Support comes from:

- package marking format
- package type / pin count
- surrounding crystal/RF layout
- consistency with Renesas documentation

## Not yet established

- full production firmware storage location
- production SWD state
- exact function of all test pads
- exact role of the `M02` six-pin part
- exact transport between main Casio logic and DA14531
- whether stock firmware can be modified without replacing the BLE subsystem

## Architecture interpretation

The visible board suggests a split architecture in which the main Casio controller handles the traditional watch functions while a separate DA14531 handles BLE.

The exact coupling between them remains to be measured.
