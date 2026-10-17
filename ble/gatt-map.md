# BLE GATT map

Initial observations from the ABL-100WE using a generic BLE client.

## Standard services observed

| UUID | Service |
|---|---|
| `0x1800` | Generic Access |
| `0x1801` | Generic Attribute |
| `0x1804` | Tx Power |

## Casio proprietary service

`26EB000D-B012-49A8-B1F8-394FB2032B0F`

Observed characteristic suffixes:

- `0023`
- `0024`
- `002C`
- `002D`
- `002E`
- `002F`

The exact semantic meaning of every characteristic has not yet been independently verified for the ABL-100WE. Public Casio reverse-engineering projects are used only as comparative evidence.

## Notification-related note

Some notification-capable Casio implementations appear to expose a `0030`-family characteristic. That characteristic was not observed during the initial ABL-100WE enumeration.

This is evidence against — but not proof against — a hidden stock application-notification path.

## To collect next

- properties for each characteristic (read/write/notify/indicate)
- raw reads where permitted
- write/notification traffic during official-app operations
- reconnect/handshake sequence
- timestamped captures

Future packet captures should be stored separately from interpreted notes so that assumptions can be revisited later.
