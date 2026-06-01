# KEYBOARD SYSTEM

---

## APPROACH

Salvage a generic 60% mechanical keyboard from Amazon India. Extract the PCB and switches. Rewire USB output to the tray pogo pin contacts. Drop into the hot-swap tray system.

Cheaper than buying a purpose-built 40% or 60%. Dimensions are fixed to the tray anyway so a custom-spec PCB would be overkill for the initial build.

---

## SOURCING

**Target:** Generic mechanical 60% keyboard on Amazon India, ₹1500-3000.

**Brands to look for:** Redragon, Cosmic Byte mechanical variants.

**What to check before buying:**
- Mechanical switches (not membrane)
- USB cable is detachable OR the PCB has accessible USB solder points
- 60% standard layout (61 keys)

**Hotswap model is a bonus** — lets you swap switches per tray without soldering.

---

## TEARDOWN PROCESS

1. Remove all keycaps
2. Unscrew bottom case
3. Lift PCB + switch plate assembly out
4. Locate USB cable solder points on PCB (VBUS, D+, D-, GND — usually labeled or follow the cable)
5. Desolder stock USB cable
6. Solder 4 thin wires to those same pads
7. Route wires to pogo pin contact pads at PCB bottom edge

---

## TRAY SYSTEM

The keyboard PCB mounts in a 3D printed tray. The tray slides into the chassis tray slot and makes USB contact via spring-loaded pogo pins.

### Electrical Connection

4 pogo pins only. USB 2.0 needs nothing more.

```
Chassis side (pogo pins, spring loaded):
  ○    ○    ○    ○
 VBUS  D-   D+  GND

Tray side (exposed copper pads on PCB edge):
  ▬    ▬    ▬    ▬
 VBUS  D-   D+  GND
```

Pogo pins press against bare copper pads on the tray PCB. No connector on the tray — just 4 gold-plated pads at the correct pitch.

### Physical Attachment

- 4× neodymium disc magnets (6×2mm) countersunk into chassis slot corners
- 4× matching magnets in tray corners with opposite polarity facing out
- Magnets align the tray, pogo pins make contact, assembly locks firmly
- Release: push button latch or chamfered slide-out mechanism

### Tray Dimensions

Dictated by the 60% PCB:
```
Width     ~285mm
Depth     ~95mm
Height    ~35mm (includes switch plate + switch height)
```

This sets **chassis width at ~290-300mm**.

---

## TRAY VARIANTS

### Tray 1 — Standard 60% (Primary)
Salvaged PCB. Standard QWERTY 60% layout. Daily driver for terminal work.

```
` 1 2 3 4 5 6 7 8 9 0 - = [BKSP]
[TAB] Q W E R T Y U I O P [ ] \
[CAPS] A S D F G H J K L ; ' [ENTER]
[SHIFT] Z X C V B N M , . / [SHIFT]
[CTRL][ALT]    [    SPACE    ]  [ALT][FN][CTRL]
```

### Tray 2 — Gaming
Custom PCB (simple matrix). WASD cluster + action buttons. Optimized for RetroArch and Pico-8. Thinner profile.

### Tray 3 — Macro Pad
All reprogrammable keys. Translucent keycaps with backlight. Every key is a macro or shortcut. For terminal tool launching.

### Tray 4 — Drone Controller
```
[L-STICK]  [L1][L2]          [R1][R2]  [R-STICK]
                 [SELECT] [START]
```
Dual Hall-effect analog thumbsticks (better than potentiometer — no drift). ADS1115 ADC reads analog values (Pi GPIO is digital only). Connects via GPIO header, not USB. Software detects this tray and switches input mode.

Used for: MAVLink drone control, FPV feed on screen, RC rover/car, RetroArch with proper analog input.

### Tray 5 — Blank Panel
Flat plate, same dimensions. Closes the tray slot cleanly when using an external USB keyboard. For desk use.

---

## IF BUILDING CUSTOM PCB LATER

If the salvaged PCB approach proves limiting, building a custom keyboard PCB is straightforward:

**Stack:**
- WeAct RP2040 (QMK compatible, ~₹300, USB-C, available on AliExpress India)
- 1N4148 diodes (one per key for matrix)
- Hotswap sockets (optional)
- MX-compatible switch footprints

**Layout recommendation: Ortholinear 60%**
Grid layout, all keys aligned. Cleaner routing, matches terminal aesthetic, easier PCB design in KiCad.

**Cost estimate (custom build):**
```
WeAct RP2040        ₹300
Switches ×61        ₹3050  (₹50 avg)
Diodes ×61          ₹120
Hotswap sockets     ₹750
Keycaps             ₹800
PCB (JLCPCB 5pcs)  ₹400
────────────────────────
Total               ~₹5400
```

**QMK benefits over salvaged PCB:**
- Programmable layers (tool shortcuts, vim navigation, gaming, macros)
- Per-key RGB
- Custom keycodes for deck-specific functions
- Full remapping without software
