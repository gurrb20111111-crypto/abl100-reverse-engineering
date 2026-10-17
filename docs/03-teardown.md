# 03. Physical teardown

The watch was eventually disassembled far enough to expose the PCB and the LCD stack.

## Mechanical findings

The teardown showed that reverse engineering this watch is not only an electronics problem.

Important mechanical elements include:

- front white frame
- LCD glass
- transparent light-guide-like plate
- white reflector sheet
- PCB
- rear / battery frame
- two long elastomeric zebra connectors

The zebra connectors bridge the LCD edge electrodes to the long gold comb/contact rows on the PCB. Alignment and compression are critical.

## Reassembly issues encountered

### Recessed / non-responsive buttons

After partial reassembly, external buttons became recessed and stopped behaving normally. The leading explanation is mechanical misalignment of the module/button spring-contact geometry rather than confirmed electronic failure.

### Blank LCD

After the LCD stack came apart, the display did not immediately return. The two long elastomer strips were identified as zebra connectors whose position and pressure are essential for restoring segment contact.

Approximate stack from the watch front toward the back:

1. front white frame
2. LCD glass
3. transparent light guide
4. white reflector
5. PCB, with the contact side facing the LCD
6. rear / battery frame

The zebra connectors sit along the LCD/PCB contact edges rather than simply being layered through the center of the stack.

## Battery reset note

The battery sticker indicates an AC reset procedure after battery replacement: briefly bridge the AC contact to battery negative / rear metal as directed by the module instructions.

## Lesson from teardown

A key realization was:

> Embedded reverse engineering is also mechanical reverse engineering.

On a compact watch, contact pressure, spring geometry, and LCD stack-up can stop progress before the MCU or firmware becomes the limiting factor.
