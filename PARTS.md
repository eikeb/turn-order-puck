# Turn Order Puck – Parts List (one puck)

Parts for one puck of the version 1 prototype (see [FEATURES.md](FEATURES.md)).
Version 1 keeps the hardware simple: one push button with a built-in LED ring.
Prices are rough estimates for small quantities from typical online shops.
Expect them to vary.

## Electronics

| # | Part | Qty | Spec / what to look for | ≈ Price | Notes |
|---|------|-----|-------------------------|---------|-------|
| E1 | Seeed XIAO ESP32-S3 | 1 | The plain version, not "Sense". Ideally without pre-soldered headers. | 7–8 € | Comes with the flexible sticker antenna (E2). The battery is soldered to the BAT+ / BAT− pads on the underside. |
| E2 | Flexible sticker antenna (U.FL) | 1 | Included with E1. | – | Required in every puck. Stick it inside the housing, away from the battery and any metal. |
| E4 | LiPo battery, 1 cell (3.7 V) | 1 | **Ordered:** 3000 mAh, **65 × 35 × 10 mm**. | 8–12 € | Check that it has a protection circuit and check the wire polarity before soldering. It sets the puck's size: a rounded rectangle of about 78 × 58 mm (see [SHELL.md](SHELL.md)). The XIAO charges at only about 100 mA, so an empty battery takes about 30 h to fill. Topping up overnight after a game evening is fine. |
| E5 | Illuminated metal push button | 1 | **Bought:** momentary, normally open (NO), 12 mm mounting hole (M12 × 0.75), 14 mm bezel, LED ring around the cap, panels up to 8 mm. 4 solder tabs: switch C + NO, LED + and −. Comes with a push-on plug with 19 cm leads. **Ordered version: blue ring, 5–12 V** (resistor built in). | 1–3 € | Replaces the separate LED: the ring is the puck's light. Screwed through the top cover. Its **depth behind the panel** decides the puck's height: measure it. Solder thin wires straight to the tabs; the plug would make the puck about 13 mm taller. The ring is rated for 5–12 V, but buyers report that it also lights at 3 V. Whether it's bright enough from a 3.3 V pin has to be tested: see [LED ring test](#led-ring-test). |
| E7 | NPN transistor (BC547 or BC337) + resistors 1 kΩ and 100 kΩ | 1 + 2 | **Only if the LED ring test fails.** | < 0.1 € | Powers the LED ring from the battery instead of the 3.3 V pin (see [Wiring](#wiring)). No series resistor is needed for the ring, because it has one built in. The 100 kΩ keeps the transistor off while the XIAO sleeps. |
| E8 | 2 × resistor 100 kΩ | 2 | Voltage divider from the battery to an analog pin. | < 0.1 € | Needed in v1: without a power switch, the firmware reads the battery voltage to stop the puck from draining it (see [Power](#power-no-switch)). Later also the battery level display (HW-08). Draws about 20 µA all the time, which is fine; 1 MΩ + 1 MΩ with 100 nF across the lower one would cut that to 2 µA. |
| E9 | Thin silicone wire | ~30 cm | 26–30 AWG, several colors. | – | Silicone insulation stays flexible and survives soldering heat. |
| E10 | JST-PH 2-pin plug and socket (optional) | 1 | With pre-crimped leads. | 0.1 € | Between the battery and the XIAO. Without a power switch, this is the way to really disconnect the battery for storage or repairs. Many LiPo batteries already come with a JST-PH plug: check the polarity, since it isn't standard. |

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
| P1 | Body (top + side wall, open at the bottom) | PLA or PETG, any color | Holds the illuminated button, XIAO and antenna. Opening for USB-C in the back wall. |
| P2 | Bottom plate | PLA or PETG, any color | Carries the battery and the rubber feet. Held on by the magnets (M2). |

## Wiring

```
Battery + ──┬──► XIAO BAT+
            └──[100k]──┬──[100k]── GND      (E8 divider)
                       └──► XIAO A0 / D0 (GPIO1)

Battery − ──────────────────────────► XIAO BAT−

XIAO D3 (GPIO4) ──────────────────► E5 LED +       (no resistor: built into E5)
                                    E5 LED − ──► GND
XIAO D1 (GPIO2) ──[ E5 switch C–NO ]── GND      (internal pull-up)
XIAO U.FL       ──► E2 sticker antenna
```

GND here means the XIAO's GND pin.

**Fallback, if the LED ring test fails:** the ring runs from the battery
and the transistor (E7) switches it. The firmware stays the same:
D3 high = on, and PWM still dims it.

```
Battery + ──────────────► E5 LED +
                         E5 LED − ──► E7 collector
XIAO D3 (GPIO4) ──[1k]──┬► E7 base
                        └─[100k]── GND
                         E7 emitter ──► GND
```

The ring then gets somewhat dimmer as the battery runs down.

The battery sits on the bottom plate, so its two wires are the only ones
that run between plate and body. Leave about 8 cm of slack so the plate can
be lifted off.

**Pin choice:**
- **Avoid D2 (GPIO3).** The chip reads that pin during startup to decide how to boot, so a switch or LED on it can cause boot problems.
- **LED on D3.** The firmware uses PWM to pulse and dim the LED.
- **Battery level on D0.** GPIO1 has an analog input that still works while Wi-Fi is active.
- **Button on D1.** GPIO2 can wake the chip from deep sleep, so the button also turns the puck on (HW-09).

Please check the pin labels against Seeed's XIAO ESP32-S3 pinout before soldering.

## Power (no switch)

There is no power switch. The puck turns itself off by going into deep
sleep, and the button wakes it (D1). The gestures and timeouts are in
[FEATURES.md](FEATURES.md#controls-for-version-1).

- **Asleep:** the XIAO draws about 14 µA and the battery divider (E8)
  about 20 µA. A full battery would last years like that; the LiPo's own
  self-discharge is faster.
- **Charging** works asleep or awake, because the XIAO's charger works on
  its own.
- **Low battery:** below about 3.4 V the firmware goes back to sleep and
  won't wake. The battery's protection circuit is the last safeguard.
- **No hard off:** a firmware bug that keeps the radio on would empty the
  battery in about a day. A watchdog in the firmware and the RESET button
  help. Unplug E10 for long storage.
- **Flashing:** USB disappears while the XIAO sleeps. Hold BOOT and press
  RESET to put it into flashing mode.
- **LED pin:** the firmware holds D3 low during sleep.

## LED ring test

Do this with the first button, before wiring a puck. It takes 5 minutes and
can't damage anything.

1. Connect LED + to the XIAO's 3V3 pin and LED − to GND. If nothing lights,
   swap them.
2. Look at it under normal room light, at the angle you'd see it from at
   the table.
3. Optional: put a multimeter (mA range) in series and note the current.

- **Bright enough:** keep the standard wiring (D3 straight to LED +).
- **Too dim:** use the fallback with the transistor (E7). Try step 1 with
  the battery instead of 3V3 to check that it's bright enough then. If even
  the battery is too dim, the options are a small 5 V boost module for the
  ring, or the 3 V version of the button.

## Cost per puck

| Group | ≈ Price |
|-------|---------|
| Electronics | 16–24 € |
| Mechanical | ~1 € |
| Filament (~50 g) | ~1–2 € |
| **Total** | **~18–27 €** |

## For a full set

For an 8-player set, order 8 × everything above, plus spares:
1 extra XIAO, a few extra buttons, and a pack of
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
