# 01. Project goal

## Target

- Device: Casio ABL-100WE
- Module: 3565
- Purchase price: approximately KRW 94,000

## Desired behavior

The original goal was to keep the retro Casio appearance while adding minimal smartphone-notification awareness.

Examples:

- incoming phone call -> long haptic / buzzer pattern
- KakaoTalk -> two short patterns
- SMS -> three short patterns

Displaying full Korean notification text on the original segment LCD was never a requirement.

## Design paths considered

### Path A — hidden stock capability

Investigate whether the existing Casio BLE protocol already contains a notification command that is simply unused by the official app.

### Path B — firmware modification

If stock notification support does not exist, identify the BLE MCU, obtain or observe firmware, and determine whether safe modification is possible.

### Path C — external coprocessor

Keep the original watch module mostly untouched and add a low-power BLE board such as an nRF52840-based module to receive iPhone ANCS notifications and drive a vibration motor / buzzer / backlight interface.

This remains the most practical product-oriented fallback.

## Research principle

The project is treated as reverse engineering, not as a one-shot modification attempt. Each stage should distinguish:

- observed fact
- inference
- hypothesis
- disproven / weakened hypothesis

That distinction became increasingly important as the hardware was physically exposed.
