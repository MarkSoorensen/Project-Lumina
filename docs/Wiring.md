# Wiring

Use the factory front LED strip cable (part number **14A 971 014**) only as a PWM trigger source and ground reference. The HW-517 must be powered from a separate fused 12V supply. Do not power the illuminated emblem directly from the factory LED strip.

## HW-517 connections

### Power supply
- **VIN+:** Dedicated vehicle 12V supply through an inline fuse.
- **VIN-:** Vehicle/chassis ground.

### Trigger and ground reference
- **PWM:** Trigger signal tapped from the factory front LED strip cable.
- **GND reference:** Ground reference tapped from the same factory cable, Pin 1.

### Output to illuminated emblem
- **VOUT+:** Switched positive output to the emblem.
- **VOUT-:** Switched ground output to the emblem.

## Documented vehicle pin configurations

The trigger pin is different on the two vehicles documented so far. These are alternative configurations, not pins to connect together.

| Vehicle | Trigger | Ground reference | Notes |
|---|---|---|---|
| 2024 ID.7 Pro Fastback (Mark) | Pin 4 | Pin 1 | Configuration tested on the project vehicle. |
| June 2024 ID.7 Tourer Pro (Evgenij Repin) | Pin 2 (green/blue wire) | Pin 1 (white/blue wire) | Identified using a Volkswagen technical drawing and multimeter measurements. Pin 4 was not used on this vehicle. |

## Important

Do not assume that Pin 4 or Pin 2 is universal across all ID.7 vehicles. Confirm the pin assignment using the correct vehicle-specific wiring diagram and measurements before connecting the HW-517. Wire colours above are the colours reported on Evgenij's Tourer and should not be used as the sole identification method.

Evgenij reported the following emblem output wiring on his installation:
- White wire: VOUT+
- Brown wire: VOUT-

Always disconnect the 12V supply before modifying or testing wiring. Protect all connections against vibration, abrasion and moisture, and verify polarity before powering the emblem.
