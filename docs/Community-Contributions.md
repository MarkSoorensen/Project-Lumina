# Community Contributions

This page records user-submitted findings that expand Project Lumina beyond the original project vehicle. Each contribution is attributed to its author and kept separate from findings independently tested by the project owner.

---

## Evgenij Repin — VW ID.7 Tourer Pro (June 2024)

**Vehicle:** Volkswagen ID.7 Tourer Pro  
**Production:** June 2024  
**Factory equipment:** IQ.LIGHT  
**Contributor:** Evgenij Repin

Evgenij successfully retrofitted the illuminated front VW emblem on his Tourer using the Project Lumina electrical concept. He gave permission for his findings and photos to be included in this documentation.

### Electrical findings

Evgenij consulted an original Volkswagen technical drawing and carried out multimeter measurements. He reported this working pin configuration on his vehicle's front LED strip cable (part number **14A 971 014**):

| Pin | Wire colour (as reported) | Function |
|---|---|---|
| Pin 2 | Green/blue | Trigger signal |
| Pin 1 | White/blue | Ground reference |
| Pin 4 | — | Not used |

His reported HW-517 wiring was:

| HW-517 connection | Connection |
|---|---|
| VIN+ | Separate 12V supply protected by a 1A fuse |
| VIN- | Chassis ground |
| PWM/Trigger | Pin 2 of the front LED strip cable |
| GND reference | Pin 1 of the front LED strip cable |
| VOUT+ | White wire to illuminated emblem |
| VOUT- | Brown wire to illuminated emblem |

Evgenij used T-tap connectors to connect to the signal wires without cutting the original vehicle wiring.

**Important:** This Pin 2 configuration is reported for Evgenij's June 2024 Tourer only. Mark's 2024 ID.7 Pro Fastback uses Pin 4 as the trigger and Pin 1 as the ground reference. These are vehicle-specific findings. Always verify the pinout against the correct vehicle wiring diagram and with measurements before making connections. Do not assume the wire colours or pin assignments are universal.

### Enclosure and cable routing

Evgenij reported that he:

- Installed the MOSFET module in an IP68-rated plastic enclosure with cable glands.
- Routed the additional wiring alongside the original vehicle wiring harness.
- Wrapped the added wiring with automotive fabric wiring harness tape.

### Mechanical installation

Evgenij reported the following mechanical approach:

- Used the original Volkswagen emblem holder, part number **14A 807 231 C**.
- Removed the two outermost retaining clips from the holder, one on each side.
- Retained the original front light bar.
- Used a Dremel to remove the upper and lower plastic sections underneath the original emblem to create sufficient clearance for the illuminated emblem.
- Used black PETEC PlastBond two-component plastic adhesive to create a clean transition between the emblem and bumper.

The holder reportedly fitted the existing mounting points and could be secured with the original screws after the clip modification.

### Operating behaviour

Evgenij reported that:

- The illuminated emblem switches on shortly before the front light bar.
- When switching off, the emblem turns off a few seconds after the light bar.
- No additional coding or software modifications were required.
- The installation was working correctly at the time of his report.

Long-term durability had not yet been tested at the time of his contribution.

### Photos and permission

Evgenij has explicitly permitted Project Lumina to publish his findings and installation photos, with credit. The text findings are included in this update. The photo files are not included in this commit and can be added when the image files are available.

---

Community contributions describe individual vehicles and installations. They are valuable reference information but are not a guarantee that the same parts, pin assignments or mechanical modifications will apply to every ID.7.
