# Turn Order Puck – Parts List (one puck)

Parts for one puck of the version 1 prototype (see [FEATURES.md](FEATURES.md)).
Version 1 keeps the hardware simple: one single-color LED and one push button.
Prices are rough estimates for small quantities from typical online shops.
Expect them to vary.

## Electronics

| # | Part | Qty | Spec / what to look for | ≈ Price | Notes |
|---|------|-----|-------------------------|---------|-------|
| E1 | Seeed XIAO ESP32-S3 | 1 | The plain version, not "Sense". Ideally without pre-soldered headers. | 7–8 € | Comes with the flexible sticker antenna (E2). The battery is soldered to the BAT+ / BAT− pads on the underside. |
| E2 | Flexible sticker antenna (U.FL) | 1 | Included with E1. | – | Required in every puck. Stick it inside the housing, away from the battery and any metal. |
| E3 | LED, 5 mm, single color | 1 | **Diffused**, in **red, orange or yellow**. | < 0.1 € | Driven straight from a 3.3 V pin. Red, orange and yellow LEDs need about 2 V; white, blue and bright green need about 3 V and would be dim. Diffused LEDs are visible from the side too. Long leg = + (anode). |
| E4 | LiPo battery, 1 cell (3.7 V) | 1 | **Ordered:** 3000 mAh, **65 × 35 × 10 mm**. | 8–12 € | Check that it has a protection circuit and check the wire polarity before soldering. It sets the puck's size: a rounded rectangle of about 78 × 58 mm (see [SHELL.md](SHELL.md)). The XIAO charges at only about 100 mA, so an empty battery takes about 30 h to fill. Topping up overnight after a game evening is fine. |
| E5 | Panel-mount push button | 1 | Momentary, normally open (NO), **12 or 16 mm** mounting hole, with a nut. Plastic (e.g. PBS-33B) or metal ("anti-vandal" style). | 0.3–3 € | Screwed through a hole in the top cover. Check two numbers before designing the housing: the **maximum panel thickness** and the **depth behind the panel**, which partly decides the puck's height. |
| E6 | Power slide switch | 1 | Small slide switch, e.g. SS12D00 or MSK-12C02. | 0.2 € | Sits in the battery + line and cuts power to everything. **Note:** the battery only charges while this switch is on. |
| E7 | Resistor 100–150 Ω | 1 | In series with the LED. | < 0.1 € | Limits the LED current to about 10–13 mA. |
| E8 | 2 × resistor 100 kΩ | 2 | Voltage divider from the battery to an analog pin. | < 0.1 € | For the battery level reading (HW-08, P2). Cheap to add now, so the puck needn't be opened again. |
| E9 | Thin silicone wire | ~30 cm | 26–30 AWG, several colors. | – | Silicone insulation stays flexible and survives soldering heat. |

## Mechanical

| # | Part | Qty | Spec | ≈ Price | Notes |
|---|------|-----|------|---------|-------|
| M1 | Self-adhesive rubber feet | 3–4 | about 8–10 mm wide | 0.2 € | Anti-slip (HW-14). |
| M2 | Neodymium disc magnets | 8 (4 pairs) | **6 × 2 mm**, N35 or stronger | 0.5 € | Hold the bottom plate on the body, so it comes off without tools. Four go in the body and four in the plate. **Polarity:** before gluing, check that every pair attracts. Glue all body magnets with the same pole facing down and mark that side with a marker. Packs of 50–100 are cheap; buy one for the whole set. |
| M3 | Superglue or 2-component epoxy | some | – | – | Glues the magnets into their pockets. |
| M4 | Double-sided foam tape / Kapton tape | some | – | – | Foam tape holds the battery on the bottom plate; Kapton insulates the soldering points. |

## 3D-printed parts

| # | Part | Material | Notes |
|---|------|----------|-------|
Full description for the CAD model: [SHELL.md](SHELL.md).

| # | Part | Material | Notes |
|---|------|----------|-------|
| P1 | Body (top + side wall, open at the bottom) | PLA or PETG, any color | Holds the button, LED, XIAO, power switch and antenna. Openings for USB-C and the power switch in the side wall. |
| P2 | Bottom plate | PLA or PETG, any color | Carries the battery and the rubber feet. Held on by the magnets (M2). |

## Wiring

```
Battery + ──[ E6 power switch ]──┬──► XIAO BAT+
                                 └──[100k]──┬──[100k]── GND      (E8 divider)
                                            └──► XIAO A0 / D0 (GPIO1)

Battery − ──────────────────────────► XIAO BAT−

XIAO D3 (GPIO4) ──[ E7 100–150 Ω ]──► LED + (long leg)
                                      LED − (short leg) ──► GND
XIAO D1 (GPIO2) ──[ E5 push button ]── GND      (internal pull-up)
XIAO U.FL       ──► E2 sticker antenna
```

GND here means the XIAO's GND pin.

The battery sits on the bottom plate, so its two wires are the only ones
that run between plate and body. Leave about 8 cm of slack so the plate can
be lifted off.

**Pin choice:**
- **Avoid D2 (GPIO3).** The chip reads that pin during startup to decide how to boot, so a switch or LED on it can cause boot problems.
- **LED on D3.** The firmware uses PWM to pulse and dim the LED.
- **Battery level on D0.** GPIO1 has an analog input that still works while Wi-Fi is active.
- **Button on D1.** GPIO2 can later wake the puck from deep sleep (HW-09, P2).

Please check the pin labels against Seeed's XIAO ESP32-S3 pinout before soldering.

## Cost per puck

| Group | ≈ Price |
|-------|---------|
| Electronics | 16–24 € |
| Mechanical | ~1 € |
| Filament (~50 g) | ~1–2 € |
| **Total** | **~18–27 €** |

## For a full set

For an 8-player set, order 8 × everything above, plus spares:
1 extra XIAO, a few extra LEDs, resistors and buttons, and a pack of
magnets. Build **one puck first** and measure the current draw (NF-01).

## Postponed to P2

These parts were planned for version 1 and come back with the LED ring and
the lid button (HW-01 to HW-04):

- Generic 16-LED WS2812B ring (about 45 mm outside, 32 mm inside), powered
  from the battery, with a 330 Ω resistor in the data line and a
  100–470 µF capacitor across its power pins.
- MX-style keyboard switch under a floating lid. The lid has a skirt that
  slides inside the housing, so a press at the edge also works.
- Printed parts: inner frame, translucent PETG diffuser rim, lid and light
  shield.

## Tools

Soldering iron, solder, flux, wire stripper, multimeter (for checking
polarity and measuring the current draw), calipers (for measuring the parts
before the CAD model is made).
