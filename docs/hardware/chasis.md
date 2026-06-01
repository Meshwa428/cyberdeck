# CHASSIS

---

## AESTHETIC REFERENCE

Nostromo terminal from Alien (1979). Weyland-Yutani field equipment. Weathered, functional, purpose-built. Not consumer. Not clean. Something that looks like it has seen use.

- Muted grey/beige base
- Rust and grime wash
- Green phosphor display
- Engraved/recessed labels on panels
- Utilitarian geometry, no curves for curves' sake

---

## DIMENSIONS

Chassis width is dictated by the 60% keyboard PCB (~285mm). Everything else fits within that.

```
Overall chassis:
  Width     ~300mm
  Depth     ~180mm  (screen top half ~80mm + keyboard ~95mm + frame)
  Height    ~45mm   (keyboard switch height is the limiting factor)

Top panel (screen + module bay):
  Width     ~300mm
  Depth     ~80mm

Keyboard tray slot:
  Width     ~290mm
  Depth     ~100mm
  Height    ~38mm
```

---

## LAYOUT

```
TOP VIEW:
┌─────────────────────────────────────────────────┐
│                                                 │ ← top frame
│  ┌──────────────┐  ┌─────────────────────────┐  │
│  │              │  │                         │  │
│  │  5" SCREEN   │  │     MODULE BAY          │  │
│  │  800×480     │  │     pogo pin rail       │  │
│  │              │  │     ~150mm × 70mm       │  │
│  └──────────────┘  └─────────────────────────┘  │
├─────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────┐    │
│  │                                         │    │
│  │           60% KEYBOARD TRAY             │    │
│  │                                         │    │
│  └─────────────────────────────────────────┘    │
├─────────────────────────────────────────────────┤
│  [USB-C][USB-A][USB-A][USB-A][HDMI][GPIO]  [■]  │
└──────────────────────────────────────────────[HANDLE]
```

```
RIGHT SIDE VIEW:
┌────────────────┐
│                │  ← top section (screen + modules height)
│  [FINGERPRINT] │  ← handle, flush mounted sensor
│                │
└────────────────┘  ← handle curves into chassis
```

---

## SECTIONS (PRINT SEPARATELY)

Print chassis in modular sections for easier reprinting when iterating:

1. **Top panel** — holds screen bezel, module bay rail, speaker grille
2. **Bottom panel** — structural base, battery housing, Pi mount
3. **Left side rail** — USB-C, USB-A, HDMI, GPIO ports
4. **Right side + handle** — structural handle, fingerprint sensor mount
5. **Keyboard tray slot frame** — the receiver for keyboard trays
6. **Keyboard trays** — each tray is its own print

Sections join with M3 screws + brass heat-set inserts.

---

## HANDLE

Right side of chassis. Structural — not decorative.

- Hollow interior channels cables from module bay to mainboard area
- Fingerprint sensor mounted flush on the grip face
- 3D printed with M3 threaded rod running through interior for rigidity
- Thick walls (4mm+)
- Thumb rests naturally on fingerprint sensor when gripping

```
HANDLE CROSS SECTION:
┌──────────────┐
│  [FP SENSOR] │  ← flush, thumb contact
│  ╔════════╗  │
│  ║ cables ║  │  ← hollow interior, wire channel
│  ╚════════╝  │
└──────────────┘
```

---

## COMPUTE BAY

Sized for Pi 4 (85×56mm). Pi Zero 2W (65×30mm) mounts with a printed bracket/spacer.

Mounting: M2.5 standoffs. Pi Zero uses only 2 mounting holes — add printed guide rails to hold it square.

Thermal: Pi Zero 2W runs cool enough without active cooling. Pi 4 upgrade will need a low-profile heatsink. Leave 10mm clearance above compute bay for this.

---

## MODULE BAY

Top-right panel area, approximately 150×70mm.

Pogo pin rail: 5 spring-loaded pins in a row, recessed into the panel surface. Pin pitch: 2.54mm.

```
POGO RAIL (top view, recessed into panel):
┌──────────────────────────────┐
│    ○   ○   ○   ○   ○        │
│   GND 3V3 SDA SCL GPIO      │
│                              │
│   [magnets at corners]       │
└──────────────────────────────┘
```

Module sits flat against panel surface, magnets hold it, pogo pins make I2C contact.

---

## PORT PANEL (LEFT SIDE)

Left rail or bottom edge:

```
[USB-C] [USB-A] [USB-A] [USB-A] [HDMI] [GPIO HEADER]
```

All panel-mount components. Recess slightly so cables don't protrude awkwardly.

USB-A ports: 3× USB-A female panel mount connectors wired to internal FE1.1s hub.
USB-C: panel mount wired to IP5306 charging input and hub upstream.
HDMI: mini-HDMI female to HDMI female panel mount passthrough.
GPIO: 2×20 pin header exposed through chassis wall.

---

## MATERIALS + FINISHING

**Print material:** PETG preferred over PLA for durability. PLA is fine for prototyping.
**Wall thickness:** 3mm minimum structural, 4mm on handle.
**Infill:** 40% gyroid for structural sections, 20% for cosmetic panels.

**Weathering process:**
1. Sand all surfaces with 220 grit
2. Prime with grey spray primer
3. Base coat: matte beige/grey (Tamiya or Rustoleum)
4. Wash: thinned brown + black acrylic, brush into recesses, wipe high points
5. Dry brush: light grey/silver on edges and corners
6. Optional: rust spots with orange-brown stippling on a torn sponge
7. Matte varnish to seal

This process gives the Nostromo-terminal worn equipment look in 2-3 hours.
