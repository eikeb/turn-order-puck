# Turn Order Puck – Features

A set of wireless, 3D-printed pucks, one per player, that keep track of whose
turn it is at the board game table. The pucks work on their own, with one puck
acting as **host**. An optional companion app adds statistics and settings.

**Target:** a working prototype for our own game group, 2–8 players
(usually 4–5).

> **Legend**
> ★ = from the original idea list · ☆ = new idea from brainstorming
>
> **Priority**
> **P1** = first version (MVP) · **P2** = next iteration · **P3** = later / maybe · **✗** = dropped

---

## Version 1 at a glance

**Pucks (work without the app)**
- Identical pucks with simple hardware: one push button with a built-in LED ring.
  Player colors and the LED ring come in P2.
- Any puck can start a game and becomes the host. Others join by pressing their button.
  Players are numbered by join order.
- Random start player with a roulette animation.
- End turn, pass for the rest of the round, undo an accidental press.
- New round starts automatically when everyone has passed.
- Change the turn order mid-game (reorder mode).
- The active puck pulses; waiting pucks glow dimly; passed pucks go dark.
- Battery powered, USB-C charging. No power switch: hold the button to turn a puck on; it sleeps by itself, or the host sends the whole set to sleep.

**Web app (minimal)**
- Live view: turn order, active player, passed players, current turn time.
- Player names for each player number (join order).
- Turn duration stats per player, recorded by the host so nothing is lost
  when no phone is connected.

---

## Decisions

| Topic | Decision |
|-------|----------|
| Controls | One button with short, long and double presses. Rarely used actions are in a host-only menu. See [Controls for version 1](#controls-for-version-1). |
| Player count | 2–8 pucks per set. Typical game: 4–5. |
| Simple hardware first | Version 1 uses one illuminated panel-mount push button (LED ring around the cap), to get a working set quickly. The LED ring and the whole-lid button follow in P2. |
| Player color | v1: none. Every puck has the same single-color LED; players are numbered by join order, and the app shows names by number. P2: set in firmware with RGB LEDs (the ring). All pucks stay identical and interchangeable. Colored housings are optional decoration. |
| Feedback | v1: one LED, no display. P2: LED ring. |
| LED (v1) | The blue LED ring built into the push button (5–12 V version, resistor built in), driven directly from a 3.3 V pin. PWM pulses and dims it. If it's too dim at 3.3 V, a transistor powers it from the battery instead (see [PARTS.md](PARTS.md), LED ring test). |
| Button (v1) | A 12 mm metal momentary push button with a built-in LED ring (bought), screwed into the top cover. Its depth behind the panel partly decides the puck's height. |
| Button (P2) | The whole lid is the button: a flat, printed lid floating above the 16-LED ring and pressing a switch underneath (MX-style keyboard switch recommended). Arcade and metal buttons were rejected for this design: arcade buttons make the puck bigger, and both kinds would need extra work to keep the ring's segments and colors. |
| LED ring (P2) | Generic 16-LED WS2812B ring, about 45 mm outside and 32 mm inside (check the exact size of the ring we buy). Powered directly from the battery (3.7–4.2 V), because the XIAO's 5 V pin only works on USB power. At battery voltage, the XIAO's 3.3 V data signal drives the LEDs reliably. The button can sit in the middle of the ring. Order a few spare rings, since quality varies. |
| Battery | 3000 mAh LiPo, 65 × 35 × 10 mm (ordered). Lasts several game evenings; charging from empty takes long (see NF-01). |
| Puck shape and size | A rounded rectangle of about 78 × 58 mm, following the rectangular battery so little space is wasted (a round puck would need about 86 mm). The height is about 20 mm plus the button's depth, so roughly 47 mm with the bought button (to be measured). See [SHELL.md](SHELL.md). |
| Housing | Two printed parts: a body (top and side wall) and a bottom plate held on by 4 pairs of magnets, so it opens without tools. The battery sits on the plate; everything else is in the body. Details in [SHELL.md](SHELL.md). |
| Power | No power switch. The XIAO goes into deep sleep instead and the button wakes it. Hold ≈ 1 s to turn on; auto-sleep after a few minutes outside a game; "Sleep all" in the host menu. See [Power](#controls-for-version-1) and [PARTS.md](PARTS.md#power-no-switch). |
| Microcontroller | Seeed XIAO ESP32-S3 in every puck. It has ESP-NOW, Wi-Fi and Bluetooth, plus a built-in LiPo charger. |
| Antenna | The included flexible sticker antenna goes inside every puck's housing, not just the host's. ESP-NOW, Wi-Fi and Bluetooth all use the same radio, and without the antenna the range is only centimeters. |
| App | Web app that runs on Android and iOS. |
| Phone connection (v1) | The host opens its own Wi-Fi hotspot and serves the web app. No install needed, it works on every phone and anywhere. The phone has no internet while connected. The hotspot and ESP-NOW share one Wi-Fi channel. A DNS redirect makes phones open the app when they join. Rejected for v1: joining the home Wi-Fi (pucks need its password) and Bluetooth (no support in iOS Safari, so iPhones would need a hybrid app). |
| Stats recording | The host keeps a log of every turn. The app reads it when it connects. |
| Scope | Prototype for our own group. Cost, polish and publishing are secondary. |

---

## Controls for version 1

Draft; we'll tune it once we can hold a prototype.

While a button is held, the LED shows which action will happen on release:
it **blinks once** when the press becomes long (≈ 1 s) and **twice** when it
becomes very long (≈ 3 s, host only). With the ring in P2, it fills up
instead.

**Power**

Draft timeouts; we'll tune them on the prototype.

| Situation | What happens |
|-----------|--------------|
| Puck asleep, button held ≈ 1 s | Turns on; the ring fades in. A shorter press (a bump in the box) wakes the chip only for a moment, and it goes straight back to sleep. The press that turns a puck on does nothing else. |
| Not in a game (idle, lobby, game ended) | Sleeps after ≈ 5 min without a press. |
| Lost contact with the host | Sleeps after ≈ 5 min. |
| Game running, no press on any puck for ≈ 60 min | The host sends the whole set to sleep (a forgotten game). |
| Host menu → Sleep all | The whole set goes to sleep at once, e.g. at the end of the evening. |
| Battery below ≈ 3.4 V | The puck goes to sleep and won't wake until it's charged. |

There is no "off" gesture on a single puck: long presses already mean
pass, start game and host menu. A single puck just sleeps by itself.

**Lobby (no game running)**

| Who | Gesture | Action |
|-----|---------|--------|
| Any puck, idle | Long press | Start a new game: this puck becomes the host and opens the lobby. It joins as the first player. |
| Other puck | Short press | Join the game. Press order = turn order. Press again to leave. |
| Host | Long press | Start the game with a **random start player** (roulette). |
| Host | Double press | Start the game; the first player to join starts. |

**In the game**

| Who | Gesture | Action |
|-----|---------|--------|
| Active puck | Short press | End my turn. |
| Active puck | Long press | Pass: I'm out until the round ends. |
| Previous player | Double press | Undo: my last turn end or pass was a mistake. Allowed until the next player ends their turn. |
| Inactive puck | Short press | Ignored (maybe a "not your turn" flash). |
| Host | Very long press | Open the host menu. |

**Host menu** (the LED blinks the option number: 1 blink = Reorder,
2 blinks = End game, 3 blinks = Sleep all; with the ring in P2, colors or segments. Short press =
next option, long press = choose, double press = leave)

- **Reorder:** all players press their pucks again in the new order; the host
  confirms with a long press. The current player keeps the turn.
- **End game:** ends the session and keeps the turn log for the app.
- **Sleep all:** ends the game (if one is running) and sends every puck to
  sleep.
- Later: reverse direction, pause, skip a player, …

**Rounds:** when every player has passed, a new round begins. The start
player moves one seat clockwise (configurable later).

---

## 1. Puck hardware

| ID | Feature | Notes | Src | Priority |
|----|---------|-------|-----|----------|
| HW-01 | Dedicated player color per puck | Set in firmware via RGB LEDs (the ring, HW-03). v1 has a single-color LED, so pucks have no color yet. | ★ | P2 |
| HW-02 | One large button | v1: a 12 mm illuminated push button in the top cover. P2: the whole top is the button, so it is easy to hit without looking: a mechanical switch under a floating lid. | ★ | **P1** (push button) / P2 (lid) |
| HW-03 | "Your turn" indicator | v1: the push button's LED ring, bright and pulsing on the active puck. P2: 16-LED WS2812B ring under a translucent diffuser. | ★ | **P1** (LED) / P2 (ring) |
| HW-04 | Show whose turn it is on every puck | Other pucks glow dimly in the active player's color. Needs RGB LEDs (HW-01). | ★ | P2 |
| HW-05 | "You're next" hint | The next player's puck shows a subtle marker. Firmware only. | ☆ | P2 |
| HW-06 | Battery + USB-C charging | 3000 mAh LiPo cell; a dev board with built-in charging keeps it simple. The USB-C port is reachable from outside. | ☆ | **P1** |
| HW-07 | Charging dock | One tray that charges all pucks via pogo pins or magnets. | ☆ | P3 |
| HW-08 | Battery level indicator | v1: the firmware reads the battery voltage and won't wake below ≈ 3.4 V, because there is no power switch. Later: show charge on startup and warn when low. | ☆ | **P1** (cutoff) / P2 (display) |
| HW-09 | Power switch or auto sleep | No switch. Deep sleep, wake by holding the button, auto-sleep timeouts and "Sleep all" in the host menu (see [Power](#controls-for-version-1)). | ☆ | **P1** |
| HW-10 | Vibration motor | Haptic "your turn" signal. | ☆ | P3 |
| HW-11 | Buzzer / speaker | Audio feedback for turn change, timer, roulette. | ☆ | P3 |
| HW-12 | Accelerometer | Gestures such as flip to pass or shake to randomize. Short, long and double presses are enough. | ☆ | ✗ |
| HW-13 | Small display | LEDs are enough. | ☆ | ✗ |
| HW-14 | Weighted base + anti-slip feet | Puck shouldn't slide when pressed. Rubber feet are cheap; weight later. | ☆ | P2 |
| HW-15 | Print-friendly housing | Printable without supports. The bottom plate is held on by magnets, so the housing opens easily for debugging (charging works from outside). Translucent PETG diffuser once the ring is added (P2). Needs a flat spot for the sticker antenna, away from the battery and any metal, ideally near the edge or top. | ★ | **P1** |
| HW-16 | Swappable tops / player tokens | Lids with icons or game themes. | ☆ | P3 |

## 2. Wireless & host puck

| ID | Feature | Notes | Src | Priority |
|----|---------|-------|-----|----------|
| NET-01 | Works without the app | All core game flows run on the pucks alone. | ★ | **P1** |
| NET-02 | One puck is the host | The host holds the game state and sends it to the others. | ★ | **P1** |
| NET-03 | Any puck can be host | Identical firmware; the puck that starts a game is the host. | ☆ | **P1** |
| NET-04 | Router-free radio | e.g. ESP-NOW on ESP32: low latency, no Wi-Fi network needed. | ☆ | **P1** |
| NET-05 | Pairing / joining a game | Join through the lobby (see controls). Remembering a fixed set: later. | ☆ | **P1** (lobby) |
| NET-06 | Reconnect after dropout | The host broadcasts the full state on every change, so a rebooted puck catches up automatically. | ☆ | **P1** |
| NET-07 | Host failover | Another puck takes over if the host dies. Complex; for v1 the host must stay charged. | ☆ | P3 |
| NET-08 | Connection status indicator | A puck shows when it has lost the host. | ☆ | P2 |
| NET-09 | Multiple sets nearby | Group ID to avoid interference. We only build one set. | ☆ | P3 |
| NET-10 | Firmware updates | v1: via USB. OTA later. | ☆ | P2 (OTA) |

## 3. Game setup

| ID | Feature | Notes | Src | Priority |
|----|---------|-------|-----|----------|
| SET-01 | Start a new game | Long press on any idle puck. | ☆ | **P1** |
| SET-02 | Join by pressing | Join order = turn order. This covers seating order as well (SET-06). | ☆ | **P1** |
| SET-03 | Variable player count | 2–8 pucks. | ☆ | **P1** |
| SET-04 | Randomize the starting player | Roulette animation that stops on one puck. | ★ | **P1** |
| SET-05 | Randomize the whole turn order | Shuffle all seats and show the new order. | ☆ | P2 |
| SET-06 | Seating order vs. turn order | Covered by SET-02. | ☆ | — |
| SET-07 | Game presets | Rule sets per game (pass rules, timers, start player), chosen in the app. | ☆ | P2 |

## 4. During the game

| ID | Feature | Notes | Src | Priority |
|----|---------|-------|-----|----------|
| GAME-01 | End turn | Short press on the active puck. | ★ | **P1** |
| GAME-02 | Ignore presses from inactive pucks | Prevents accidental turn changes. | ☆ | **P1** |
| GAME-03 | Undo last turn change | Double press by the previous player. | ☆ | **P1** |
| GAME-04 | Pass (out for this round) | Long press; puck shows a "passed" state (LED off). | ★ | **P1** |
| GAME-05 | Round ends when all have passed | New round starts automatically. | ☆ | **P1** |
| GAME-06 | Start player of the next round | v1: fixed rule, start player rotates clockwise. Configurable (first to pass, same, random) later. | ☆ | **P1** (fixed) / P2 (configurable) |
| GAME-07 | Round counter | Shown in the app. | ☆ | P2 |
| GAME-08 | Change the turn order mid-game | Reorder mode in the host menu. | ★ | **P1** |
| GAME-09 | Reverse direction | Host menu option. | ☆ | P2 |
| GAME-10 | Snake order (1-2-3-3-2-1) | Setup and draft phases. | ☆ | P3 |
| GAME-11 | Skip a player once | Game effects like "lose a turn". | ☆ | P3 |
| GAME-12 | Jump to a player | Hand the turn to anyone (interrupts, mistakes). Easiest from the app. | ☆ | P2 |
| GAME-13 | Eliminate a player | Permanently out. | ☆ | P3 |
| GAME-14 | Simultaneous phase | Everyone plays at once; the phase ends when all have pressed. | ☆ | P3 |
| GAME-15 | Turn timer (soft) | Puck color shifts after X minutes. | ☆ | P2 |
| GAME-16 | Turn timer (hard) / chess clock | Time limit or time bank per player. | ☆ | P3 |
| GAME-17 | Pause | Freezes timers. | ☆ | P2 |
| GAME-18 | End game | Host menu; the turn log stays available for the app. | ☆ | **P1** |

## 5. Companion app

| ID | Feature | Notes | Src | Priority |
|----|---------|-------|-----|----------|
| APP-01 | Connect to the host | Web app served by the host over its own Wi-Fi hotspot. | ★ | **P1** |
| APP-02 | Live view | Whose turn it is, turn order, passed players, current turn time. | ☆ | **P1** |
| APP-03 | Player names | Assign names to player numbers (join order). Names per color once pucks have colors (P2). | ☆ | **P1** |
| APP-04 | Track turn duration | Per player: average, longest, total thinking time. | ★ | **P1** |
| APP-05 | Track game data | Game duration, rounds, start player, pass order. Already in the host's turn log; only needs display. | ☆ | P2 |
| APP-06 | Game history | Saved sessions with game name, date, players, stats (stored on the phone). | ☆ | P2 |
| APP-07 | Fun statistics | "Slowest thinker", charts, trends across sessions. | ☆ | P3 |
| APP-08 | Export | CSV / JSON. | ☆ | P3 |
| APP-09 | Control the game from the app | Drag-and-drop reorder, randomize, skip, undo, pause. | ★ | P2 |
| APP-10 | Configure presets & settings | Pass rules, timers, brightness, colors. | ☆ | P2 |
| APP-11 | Connect mid-game | App gets the full state and turn log from the host. Follows from host-side logging. | ☆ | **P1** |
| APP-12 | Multiple phones | Several players watch the live view at the same time. | ☆ | P2 |

## 6. Feedback & fun

| ID | Feature | Notes | Src | Priority |
|----|---------|-------|-----|----------|
| FUN-01 | Start-player roulette animation | Slows down before it stops. Part of SET-04. | ☆ | **P1** |
| FUN-02 | Idle animation | Light pattern in the lobby. | ☆ | P2 |
| FUN-03 | "Hurry up" nudge | Others press to nudge the active player. Would conflict with GAME-02. | ☆ | P3 |
| FUN-04 | Game end animation | Rainbow sweep across all pucks. | ☆ | P3 |
| FUN-05 | Adjustable brightness | v1: fixed, sensible brightness. Adjustable via app later. | ☆ | P2 |

## 7. Non-functional goals

| ID | Goal | Notes | Src | Priority |
|----|------|-------|-----|----------|
| NF-01 | Battery life | At least one long game evening (≥ 6 h active). Asleep, a puck draws only about 35 µA (see [PARTS.md](PARTS.md#power-no-switch)). Rough estimate for v1 (single LED): ~85–100 mA for a regular puck, ~95–130 mA for the host with the hotspot, so the 3000 mAh battery lasts about 23–35 h, several game evenings. The P2 ring adds more: its 16 WS2812B LEDs draw ~1 mA each even when dark (~16 mA), plus the light itself. The XIAO's charger is slow (~100 mA): charging from empty takes ~30 h, but recharging after one evening (~0.6–0.8 Ah) takes ~6–8 h, so overnight is enough. **First prototype test:** run one puck with ESP-NOW and the hotspot for a few hours and measure the current. | ☆ | **P1** |
| NF-02 | Low latency | Turn change visible on all pucks in < 200 ms. | ☆ | **P1** |
| NF-03 | Cost per puck | Nice to keep low, but not a goal for the prototype. | ☆ | P3 |
| NF-04 | Easy to build | Off-the-shelf parts (XIAO ESP32-S3 + sticker antenna, an illuminated panel-mount push button, LiPo; the WS2812B ring in P2), hand-soldered. No custom PCB for v1. | ☆ | **P1** |
| NF-05 | Intuitive without a manual | End turn and pass must be obvious to guests; blink feedback while holding the button helps. | ☆ | **P1** |
| NF-06 | Open source | Publish firmware, app and print files. | ☆ | P3 |

---

## Open questions

1. **Push button (v1):** bought a 12 mm metal button with an LED ring.
   Still to check: its depth behind the panel (sets the puck's height) and
   whether its blue 5–12 V ring is bright enough at 3.3 V (see [PARTS.md](PARTS.md)). The lid switch for the P2 lid button is postponed; current recommendation
   there: an MX-style keyboard switch, with a lid skirt that slides inside
   the housing.
2. **Charging time:** with the 3000 mAh battery and the XIAO's slow charger, is
   overnight charging after each evening good enough? Check after measuring current
   on the first prototype.
