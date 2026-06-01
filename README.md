# CYBERDECK v1.0

> A purpose-built portable terminal. Not a laptop replacement. Something else entirely.

---

## WHAT THIS IS

A hand-built cyberdeck based on the Raspberry Pi Zero 2W, designed around a terminal-first philosophy with a modular hot-swap expansion system.

The chassis is the long-term investment. The compute board is a current limitation — swappable later for a Pi 4 or Pi 5 without changing anything else.

```
┌──────────────────────────────────────────────┐
│  [5" SCREEN 800×480]   │  [MODULE BAY]       │
│                        │  pogo pin hot-swap  │
├────────────────────────┴─────────────────────┤
│              [60% KEYBOARD]                  │
├──────────────────────────────────────────────┤
│ [USB-C][USB-A×3][HDMI][GPIO]      [HANDLE]  │
└──────────────────────────────────────────────┘
```

---

## DESIGN PHILOSOPHY

Most cyberdecks fail because they try to be practical laptops. A Pi Zero 2W with a 5" screen will never compete with a cheap laptop.

This deck is not trying to.

Instead it is a **specialized portable terminal** with capabilities no laptop ships with by default:

- Off-grid mesh radio communications via LoRa
- GPS dead drop messaging
- FM broadcast and receive
- Software-defined radio via USB dongle
- RFID/NFC field toolkit
- Wardriving with GPS-tagged network mapping
- Magnetic hot-swap expansion modules
- Swappable keyboard trays including a drone controller variant

---

## QUICK REFERENCE

| Thing | Choice |
|---|---|
| Compute | Pi Zero 2W (→ Pi 4 later) |
| Display | Waveshare 5" HDMI 800×480 capacitive |
| Keyboard | Salvaged 60% mechanical, hot-swap tray |
| Power | IP5306 + dual 18650 (~5-6hrs) |
| Radio | LoRa RA-02 internal |
| GPS | BN-220 internal |
| Camera | Pi Camera v3 12MP |
| Audio | I2S DAC + speaker + mic |
| Fingerprint | Waveshare Round Capacitive (handle-mounted) |
| OS | Raspberry Pi OS Lite, terminal only |

---

## DOCUMENTATION STRUCTURE

```
docs/
├── TODO.md                      ← master checklist
├── README.md                    ← this file
│
├── hardware/
│   ├── overview.md              ← full hardware list + specs
│   ├── compute.md               ← Pi Zero 2W + upgrade path
│   ├── display.md               ← 5" screen setup
│   ├── keyboard.md              ← 60% salvage + tray system
│   ├── power.md                 ← IP5306, batteries, wiring
│   ├── chassis.md               ← physical design + dimensions
│   └── modules/
│       ├── pogo-system.md       ← pogo pin rail design
│       ├── internal.md          ← LoRa, GPS, audio, camera, fingerprint
│       └── hotswap.md           ← all hot-swap modules
│
├── software/
│   ├── overview.md              ← full software stack
│   ├── os-setup.md              ← OS + boot + display config
│   ├── launcher.md              ← TUI launcher design + code
│   └── tools/
│       ├── network.md           ← nmap, bettercap, aircrack, etc.
│       ├── radio.md             ← LoRa, FM, SDR, IR, Zigbee
│       ├── recon.md             ← RFID, NFC, Bluetooth, fingerprint
│       ├── comms.md             ← LoRa chat, GPS dead drop, SMS
│       ├── field.md             ← GPS, wardriving, camera tools
│       └── games.md             ← RetroArch, DOSBox, Pico-8
│
├── build/
│   ├── phases.md                ← build order phases 1-5
│   ├── bom.md                   ← bill of materials, India pricing
│   └── wiring.md                ← wiring diagrams
│
└── upgrade/
    └── pi4-upgrade.md           ← Pi 4 swap procedure
```

---

## BUILD PHASES

| Phase | Focus | Status |
|---|---|---|
| 1 | Core deck — Pi, screen, keyboard, power | ⬜ |
| 2 | Radio + field — LoRa, GPS, camera, USB ports | ⬜ |
| 3 | Modules — pogo system + first modules | ⬜ |
| 4 | Software — full TUI launcher + all tools | ⬜ |
| 5 | Compute upgrade — Pi 4 drop-in | ⬜ |

---

## AESTHETIC REFERENCE

Nostromo terminal from Alien (1979). Weathered, functional, purpose-built. Not clean. Not consumer. Something that looks like it has been used in the field.

Green phosphor text on black. Status LEDs. Engraved module faces. Battle-worn painted chassis.
