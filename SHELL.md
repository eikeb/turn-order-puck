# Turn Order Puck – Shell Design Brief (version 1)

This brief describes the 3D-printed housing of one puck, as input for a
parametric CAD model. It is self-contained: all dimensions needed are here.

## 1. What the puck is

A rectangular, battery-powered puck with rounded corners. It sits on a board
game table, one per player. On top it has one illuminated metal push button
in the center: a 12 mm momentary button with a built-in LED ring around its
cap, so the button is also the puck's light. Inside are a small
microcontroller board (Seeed XIAO ESP32-S3), a flat LiPo battery and a
flexible sticker antenna. There is no power switch: the puck sleeps and
wakes by the button. It charges through the board's USB-C port, reachable
from outside.

The shape follows the rectangular battery, so little space is wasted.

The housing has **two printed parts**:

| Part | Description |
|------|-------------|
| **Body** | Top wall and four side walls in one piece, open at the bottom. Holds the illuminated button, XIAO board and antenna. |
| **Bottom plate** | A flat plate that fits into the open bottom of the body. Carries the battery and the rubber feet. Held on by 4 pairs of disc magnets, so it comes off without tools. |

Only the two battery wires run between plate and body (with slack), so the
plate can be lifted off for repairs.

## 2. Coordinate system and units

- Units: millimeters.
- Origin: center of the puck's outline, on the bottom face (z = 0 is the
  underside of the bottom plate and the bottom rim of the body).
- +z points up. The top surface of the puck is at z = H.
- **x runs along the long side.** +x is the "back" (the short wall with the
  USB-C port); −x is the "front" (the short wall with the pry notch).
- **y runs along the short side.** −y is the long wall with the antenna inside.

## 3. Parameters

All of these must be named variables in the model. Values marked
**measure** are typical values; the real parts will be measured with
calipers and the values updated before printing.

### Housing

| Name | Value | Meaning |
|------|-------|---------|
| `L_out` | 78.0 | Outer length (x) of the body |
| `W_out` | 58.0 | Outer width (y) of the body |
| `t_wall` | 2.0 | Side wall thickness → inside 74.0 × 54.0 |
| `r_corner` | 8.0 | Outer radius of the four vertical corners (inside: `r_corner − t_wall`) |
| `t_top` | 2.4 | Top wall thickness |
| `t_plate` | 2.0 | Bottom plate thickness |
| `clr_slide` | 0.25 | Gap per side between plate and body wall |
| `clr_hole` | 0.2 | Extra diameter for holes that parts pass through |
| `r_top_edge` | 3.0 | Fillet along the outer top edge |
| `c_bottom_edge` | 0.6 | Chamfer along the outer bottom edge |
| `z_clear` | 15.0 | Lowest z for any body feature above the battery (see §5.1) |
| `H` | `18 + D_btn + t_top` | Total height (47.4 with the default `D_btn`) |

### Components

| Name | Value | Meaning |
|------|-------|---------|
| `bat_L`, `bat_W`, `bat_T` | 65.0, 35.0, 10.0 | LiPo battery. Wires leave at the center of one short end. |
| `foam_T` | 1.0 | Foam tape under the battery |
| `pcb_L`, `pcb_W`, `pcb_T` | 21.0, 17.8, 1.2 | XIAO ESP32-S3 board (**measure**) |
| `pcb_top_h` | 3.3 | Tallest part on the board's top side: the USB-C socket (**measure**) |
| `usb_overhang` | 1.2 | How far the USB-C socket sticks out past the board edge (**measure**) |
| `usb_open_W`, `usb_open_H` | 12.5, 7.0 | Opening for the USB-C cable plug (fits the plug's overmold) |
| `d_btn` | 12.0 | Mounting hole of the illuminated button (thread M12 × 0.75) |
| `d_bezel` | 14.0 | Front bezel of the button, which rests on the top surface |
| `D_btn` | 27.0 | Depth of the button below the panel, solder tabs included (**measure**). Wires are soldered straight to the tabs; the supplied push-on plug would add about 13 mm. |
| `t_panel_max` | 8.0 | Thickest panel the button's nut can clamp |
| `d_nut` | 18.0 | Button nut, across corners (**measure**) |
| `d_btn_body` | 14.0 | Largest diameter of the button body below the panel, usually the plastic terminal base (**measure**) |
| `ant_L`, `ant_W` | 40.0, 14.0 | Space for the sticker antenna (**measure** the antenna; keep ~3 mm extra) |
| `mag_d`, `mag_t` | 6.0, 2.0 | Disc magnets |
| `mag_pocket_d`, `mag_pocket_t` | 6.2, 2.1 | Magnet pockets (magnets are glued in) |
| `mag_boss_d` | 8.6 | Diameter of the magnet bosses (1.2 mm wall around the pocket) |
| `mag_x`, `mag_y` | 22.0, 22.4 | Magnet positions: (±`mag_x`, ±`mag_y`) |
| `foot_d` | 10.0 | Self-adhesive rubber feet |

### Why 78 × 58

- **Length:** battery tray 67.2 (battery, play and the front end wall) +
  6.3 behind the battery for the wires + 0.5 clearance → 74.0 inside.
- **Width:** battery 35 + play 1 → 36. The magnets can't go under the
  battery, so they sit beside it: one boss (8.6) on each side → 53.2,
  rounded up to 54.0 inside.

## 4. Layout overview

Top view (not to scale):

```
          +y
   ╭──────────────────────────────────────────╮
   │   ○ magnet                     ○ magnet  │
   │                                           │
   │              ( button )       [ XIAO ]══╡ USB-C
 front                                       back
 (−x)                                        (+x)
   │                                           │
   │   ○ magnet   antenna on wall  ○ magnet   │
   ╰──────────────────────────────────────────╯
          −y  (long wall with the antenna inside)
```

Side section through y = 0 (not to scale; heights with default values):

```
 z
47.4 ┌──────────────────────────────────────────┐  top surface (button bezel sits on it)
45.0 │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│  top wall (underside at 18 + D_btn)
     │                ███ nut ███                │
     │                  █████                    │
     │                  █████ button             │
     │                  █████                    │
     │                  █████         ┌──XIAO──┐ ═ USB-C opening
18.0 │              ███████████       └────────┘ │  XIAO board underside
15.0 │- - - - - - - - - - - - - - - - - - - - - -│  z_clear
13.0 │ ┌───────────── battery ─────────────┐     │
 3.0 │ └───────────────────────────────────┘ wires
 2.0 │═══════════════ bottom plate ══════════════│
 0.0 └──────────────────────────────────────────┘
    front                                      back
```

The battery lies flat on the bottom plate, pushed toward the front, with its
wire end toward the back. The button hangs down from the top wall in the
center, above the battery. The XIAO sits above the battery's back end, with
its USB-C socket at the back wall.

## 5. Body

### 5.1 Basic shape

- A rounded rectangle, `L_out` × `W_out`, vertical corner radius
  `r_corner`, height `H`. Side walls `t_wall`, top wall `t_top`, open at the
  bottom.
- Fillet `r_top_edge` along the outer top edge, chamfer `c_bottom_edge`
  along the outer bottom edge.
- **Keep-out:** below `z_clear`, nothing on the body may enter the battery
  tray: x from −36.5 to +30.7, y from −19.2 to +19.2. The only exception is
  the magnet bosses (§5.6), which reach the tray's sides where the rails
  have gaps. Behind the tray (x > 30.7) the battery wires bend upward; keep
  that space free except for the locating rib (§5.7).

### 5.2 Illuminated push button (center of the top wall)

- A metal momentary button, 12 mm mounting hole, thread M12 × 0.75, with
  an LED ring around its cap. It is pushed through from above: its bezel
  (`d_bezel`) rests on the top surface, and a nut clamps it from inside.
  There is no separate LED any more; the button's ring is the puck's light.
- Through hole, diameter `d_btn + clr_hole` (12.2), at (0, 0). Plain hole:
  no printed thread.
- If the measured button has a key or flat on its thread, add the matching
  feature.
- The top surface around the hole stays flat for at least `d_bezel + 4`, so
  the bezel sits evenly.
- Around the hole, the top wall must not be thicker than `t_panel_max`.
- Keep-out below the top wall:
  - a cylinder of diameter `d_nut + 4` and 6 mm high, for tightening the nut by hand
  - below it, down to `z_clear`, a cylinder of diameter `d_btn_body + 4`, for the button body and the four wires soldered to its tabs (switch C and NO, LED + and −)

### 5.3 XIAO board cradle

- The board lies flat, component side up, long axis along x, centered on
  y = 0. The USB-C socket points to +x.
- Board position: outer short edge at x = 35.3, so the front of the USB-C
  socket is about 0.5 mm behind the inner surface of the back wall. Underside
  of the board at z = 18.0.
- The cradle hangs down from the top wall and/or attaches to the back wall.
  It must:
  - hold the board in x, y and z, and in **both** x directions. Plugging in
    the cable pushes the board inward, and pulling the cable out pulls it
    toward the wall.
  - let the board go in from below (the body is upside down during
    assembly) and hold it with snap hooks or a small clip. Hot glue as a
    backup is acceptable.
  - leave the board's long edges free. Wires are soldered to the 7 edge pads
    on each long side.
  - leave about 2.5 mm free under the board. The battery wires are soldered
    to pads on its underside.
  - keep the two small buttons next to the USB-C socket (BOOT and RESET)
    reachable with a toothpick. With no power switch they matter more:
    RESET restarts a hung puck, and BOOT is needed to flash firmware while
    the board sleeps.

### 5.4 USB-C opening (back wall)

- In the back wall (+x), centered on y = 0, center height z = 18 + `pcb_T`
  + `pcb_top_h` / 2 (20.85 by default).
- Slot `usb_open_W` × `usb_open_H` with fully rounded short ends, through
  the wall. It must line up with the board's USB-C socket.
- 0.5 mm chamfer on the outside edge.

### 5.5 Antenna zone (inside of the −y long wall)

- A flat, smooth rectangle on the inside of the −y wall: x from −20 to +20,
  z from 19 to 33 (`ant_L` × `ant_W`, long side along x).
- No ribs, text or other features inside it. The sticker antenna is stuck
  here: above the battery, away from the magnets and at least 10 mm from the
  button body, which is metal.
- If `D_btn` is made smaller, the zone may move down to z = 16. If it still
  doesn't fit, a flat area on the underside of the top wall is the second
  choice.

### 5.6 Magnet bosses

- Four bosses at (±`mag_x`, ±`mag_y`), diameter `mag_boss_d`. Each one is
  joined to its long wall by a web of the same height.
- Each boss runs from z = 4.0 (its bottom face) up to z = 9.0. Above that, a
  45° gusset blends it into the wall, so it prints without supports. The
  gusset ends below z = 19, under the antenna zone.
- A magnet pocket, `mag_pocket_d` × `mag_pocket_t`, opens downward in each
  boss's bottom face. The magnet face ends flush at z = 4.0.
- The bosses also stop the plate: the plate's bosses press against them.

### 5.7 Locating rib and pry notch

- **Locating rib:** on the inside of the back wall at y = −15. 3.0 wide,
  1.5 deep, from z = 0 to z = 8. It fits a notch in the plate, so the plate
  only fits with the battery's wire end at the back. It is off-center to
  keep the wire path at y = 0 free.
- **Pry notch:** in the bottom rim of the front wall, centered on y = 0.
  16 wide, 3 high, with a rounded top. It shows the plate's edge, so it can
  be levered out with a fingernail or a coin.

## 6. Bottom plate

### 6.1 Basic shape

- A rounded rectangle that fits inside the body:
  (`L_out − 2·t_wall − 2·clr_slide`) × (`W_out − 2·t_wall − 2·clr_slide`),
  which is 73.5 × 53.5 by default. Corner radius
  `r_corner − t_wall − clr_slide`, thickness `t_plate`. Its underside is
  flush with the body's bottom rim (both at z = 0).
- Back edge at y = −15: a notch for the body's locating rib, 3.6 wide and
  2.0 deep.
- Front edge at y = 0: a groove across the top face at the edge, 10 wide,
  1.5 deep (in x) and 1.0 deep (in z), for prying the plate out through the
  body's notch.

### 6.2 Battery tray (top face)

- Tray inside: x from −35.3 to +30.7 and y from −18.0 to +18.0 (66 × 36).
- **Side rails:** 1.2 thick and 4.0 high (z = 2 to 6), along both long
  sides of the tray (outer faces at y = ±19.2). Each rail has a gap from
  x = ±(`mag_x` − 5.5) to ±(`mag_x` + 5.5) where the magnet bosses are.
- **Front end wall:** inner face at x = −35.3, 1.2 thick (outer face at
  x = −36.5), 4.0 high.
- The back end (+x) stays open for the battery wires.
- The battery (`bat_L` × `bat_W` × `bat_T`) lies on foam tape (`foam_T`)
  inside the tray, wire end toward +x. It fills z = 3 to 13.

### 6.3 Magnet bosses

- Four bosses on the top face at (±`mag_x`, ±`mag_y`): diameter
  `mag_boss_d`, from z = 2 to z = 4. They fill the rail gaps, and their outer
  side merges with the plate edge.
- A magnet pocket, `mag_pocket_d` × `mag_pocket_t`, opens upward in each
  one. The magnet face ends flush at z = 4.0, against the body magnet.

### 6.4 Feet

- On the underside: four shallow recesses, diameter `foot_d + 0.5` and 0.4
  deep, at (±28, ±18). The self-adhesive rubber feet go in them.

## 7. Printing requirements

- FDM printer, 0.4 mm nozzle, PLA or PETG.
- **No supports.**
  - **Body:** printed upside down, with the top surface on the bed. All
    inner features hang from the top wall or the side walls, so they grow
    upward in the print.
  - The horizontal opening in the back wall (USB-C) must bridge
    cleanly. A flat bridge of up to 13 mm is fine; a teardrop top is
    allowed if needed.
- **Bottom plate:** printed with its underside on the bed.
- Minimum feature thickness 1.2 mm (3 lines). Walls of 2.0 mm or more where
  hands press: the top and the side walls.
- Holes for parts to pass through get `clr_hole`. Magnet pockets are a glue
  fit.

## 8. Assembly order (for reference)

1. Glue the magnets into the body and the plate. Test the polarity first:
   every pair must attract.
2. Push the button through the top wall from above and tighten its nut
   from inside.
3. Snap the XIAO into its cradle. Stick the antenna onto its zone.
4. Solder the wiring, including the four wires on the button's tabs.
5. Tape the battery into the plate's tray. Connect its wires to the XIAO
   (optionally through a small JST-PH plug), leaving about 8 cm of slack.
6. Set the plate in place: the rib aligns it and the magnets hold it.

## 9. Deliverables

- A parametric model in which every value in §3 is a named variable.
  Derived positions update when a measured value changes (`D_btn` changes
  `H`, for example).
- Two parts, each exported as **STEP** and **STL**: `body`,
  `bottom_plate`.
- Optional: two small test pieces for checking fits before a full print:
  - a short piece of the back wall with the USB-C opening
  - a corner of the plate with a magnet boss and the rib notch, plus the matching corner of the body
- A short list of any requirement that could not be met, and how it was
  solved instead.

## 10. Checks

- [ ] The battery (65 × 35 × 10) fits in the tray with about 0.5 mm play.
- [ ] Nothing on the body reaches into the battery tray below `z_clear` (§5.1).
- [ ] The USB-C opening lines up with the socket when the board is in its cradle.
- [ ] The button nut can be tightened with fingers.
- [ ] The antenna zone is flat and clear.
- [ ] The plate fits only one way round, and all four magnet pairs meet face to face.
- [ ] Both parts print without supports.

## Out of scope

The WS2812B LED ring and the "whole lid is the button" design are planned for a
later version, with a new body. This model doesn't need to prepare for them.
