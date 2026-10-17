# 02. BLE reconnaissance

Before opening the watch, the BLE surface was enumerated using a generic BLE client on iPhone.

## Observed services

Standard BLE services were present, including examples such as:

- `0x1800` Generic Access
- `0x1801` Generic Attribute
- `0x1804` Tx Power

A Casio proprietary service was also observed:

`26EB000D-B012-49A8-B1F8-394FB2032B0F`

Observed proprietary characteristics included:

- `0023`
- `0024`
- `002C`
- `002D`
- `002E`
- `002F`

## Initial interpretation

Public Casio reverse-engineering work such as `gshock_api` / Gadgetbridge provided useful comparison points. Notification-capable Casio models appear to expose additional protocol elements, including a `0030`-family notification characteristic in some implementations.

That characteristic was not observed on this ABL-100WE during the initial enumeration.

This weakened the easiest hypothesis:

> "The watch already supports application notifications and the official app merely hides them."

However, absence from one GATT observation is not proof that no equivalent capability exists anywhere in the protocol.

## Disconnect behavior

Generic GATT sessions sometimes disconnected shortly after service discovery.

An early explanation was that continuous BLE would simply be too expensive for the coin-cell power budget. That explanation was later treated as too strong.

Other plausible causes include:

- protocol/session handshake requirements
- idle timeout
- client-specific behavior
- Casio connection policy

The official watch behavior also allows phone-connection timeouts of several minutes, so a short disconnect by itself is not enough to prove a hard power limitation.

## DFU observation

No obvious standard DFU service was visible in the normal GATT table.

Important correction:

> No DFU service in normal mode does **not** prove that the device has no bootloader, no serial boot path, or no service/debug mode.

The physical hardware investigation therefore remained necessary.
