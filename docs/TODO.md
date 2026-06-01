# CYBERDECK PROJECT — MASTER TODO

> Track: ⬜ not started | 🔄 in progress | ✅ done

---

## HARDWARE — INTERNAL (PERMANENT)

- ⬜ Pi Zero 2W — source unit, mount in chassis
- ⬜ Waveshare 5" HDMI LCD (H) 800×480 capacitive — source + mount
- ⬜ 60% mechanical keyboard — source from Amazon, teardown
- ⬜ IP5306 power module — source from robu.in/evelta.in
- ⬜ Dual 18650 cells — source, wire in parallel
- ⬜ MAX98357A I2S DAC — source + wire
- ⬜ Speaker — source small 8Ω driver, mount in chassis
- ⬜ INMP441 MEMS mic — source + wire
- ⬜ Pi Camera v3 12MP — source, route CSI ribbon internally
- ⬜ LoRa RA-02 (SX1278) — source + wire SPI
- ⬜ GPS BN-220 — source + wire UART
- ⬜ Waveshare Round Capacitive Fingerprint Sensor (D) — mount in handle
- ⬜ Rotary encoder — source + aluminum cap
- ⬜ USB hub chip (FE1.1s or GL850G bare PCB) — source, wire internally

---

## HARDWARE — CHASSIS INTERFACES

- ⬜ USB-C panel mount (charging + data passthrough)
- ⬜ USB-A ×3 panel mount (external devices)
- ⬜ HDMI panel mount passthrough (mini HDMI → HDMI female)
- ⬜ GPIO header exposed on chassis
- ⬜ Handle (right side, structural, hollow, fingerprint mounted)
- ⬜ Pogo pin module bay (top-right of screen area)

---

## HARDWARE — HOT-SWAP POGO MODULES

- ⬜ LED Matrix module — MAX7219 8×8, I2C
- ⬜ IR module — blaster + receiver
- ⬜ FM Transceiver module — RDA5807M (RX) + QN8027 (TX)
- ⬜ Environmental module — BME280 (temp/humidity/pressure)
- ⬜ GSM module — SIM800L (SMS + GPRS)
- ⬜ Zigbee module — CC2531
- ⬜ NRF module — nRF24L01+
- ⬜ RFID/NFC module — PN532 (LOWEST PRIORITY)

---

## KEYBOARD TRAY SYSTEM

- ⬜ Tear down 60% keyboard, extract PCB + switches
- ⬜ Desolder stock USB cable from PCB
- ⬜ Design tray PCB with 4-pin pogo contacts (VBUS, D+, D-, GND)
- ⬜ Design chassis pogo pin receiver rail
- ⬜ Build tray variants:
  - ⬜ Tray 1 — Standard 60% (salvaged PCB)
  - ⬜ Tray 2 — Gaming layout
  - ⬜ Tray 3 — Macro pad
  - ⬜ Tray 4 — Drone controller (dual thumbsticks + ADS1115 ADC)
  - ⬜ Tray 5 — Blank panel

---

## CHASSIS / PHYSICAL BUILD

- ⬜ CAD all components (measure everything before modeling)
- ⬜ Model chassis in FreeCAD / Fusion 360
  - ⬜ Top panel (screen + module bay)
  - ⬜ Bottom panel
  - ⬜ Side rails
  - ⬜ Handle (right, structural, hollow)
  - ⬜ Keyboard tray slot
- ⬜ Compute bay sized for Pi 4 (85×56mm) even with Zero installed
- ⬜ 3D print sections
- ⬜ Weathering pass (sand → prime → paint → wash → dry brush)

---

## POWER SYSTEM

- ⬜ Wire IP5306 to dual 18650 cells
- ⬜ Wire IP5306 output to Pi GPIO 5V + GND (not micro USB)
- ⬜ USB-C charging input to IP5306
- ⬜ Power traces rated for 3A (Pi 4 future-proof)
- ⬜ Validate runtime (~5-6hrs at full load)

---

## DISPLAY SETUP

- ⬜ Wire mini-HDMI (Pi) → HDMI (screen)
- ⬜ Configure /boot/config.txt for 800×480
- ⬜ Wire USB from screen to internal hub (capacitive touch)
- ⬜ Test touch input

---

## SOFTWARE

### OS + Boot
- ⬜ Install Raspberry Pi OS Lite (64-bit)
- ⬜ Configure display resolution in /boot/config.txt
- ⬜ Custom ASCII boot splash (green on black)
- ⬜ Disable desktop environment
- ⬜ Auto-launch TUI launcher on boot via .bashrc / systemd

### TUI Launcher
- ⬜ Build custom launcher (Python or bash select)
- ⬜ Sections: Terminal, Network, Radio, Recon, Comms, Field, Games, System

### Network Tools
- ⬜ Install nmap
- ⬜ Install bettercap
- ⬜ Install aircrack-ng
- ⬜ Install tshark
- ⬜ Install scapy
- ⬜ Configure WireGuard client
- ⬜ Install tor + torify

### Radio
- ⬜ LoRa mesh — Meshtastic or custom Python stack
- ⬜ FM receiver — RDA5807M Python driver + RDS decoder
- ⬜ FM transmitter — QN8027 driver
- ⬜ SDR — gqrx, dump1090, rtl_fm (via USB dongle)
- ⬜ IR control — LIRC or custom GPIO driver
- ⬜ Zigbee — zigbee2mqtt or passive capture

### Recon
- ⬜ RFID toolkit — libnfc + mfoc
- ⬜ NFC read/write — nfcpy
- ⬜ Bluetooth — bluetoothctl, btmon, BLE scanner
- ⬜ Fingerprint auth — enrollment + boot unlock via UART driver

### Comms
- ⬜ LoRa chat — deck-to-deck direct messaging
- ⬜ GPS dead drop — leave/retrieve messages bound to coordinates
- ⬜ SMS — via SIM800L AT commands
- ⬜ IRC client — irssi or weechat
- ⬜ SSH client

### Field Tools
- ⬜ GPS live display — gpsd + python-gps
- ⬜ Wardriving — Kismet + GPS tagging → KML export
- ⬜ OCR — tesseract via camera
- ⬜ QR scanner — zbarimg via camera
- ⬜ Object detection — lightweight YOLO via camera
- ⬜ Weather — NOAA via SDR or API fallback
- ⬜ Environmental — BME280 readout (module)
- ⬜ Battery monitor — IP5306 I2C readout → % + runtime estimate

### Games
- ⬜ Install RetroArch + cores (NES, SNES, GBA, Genesis, PS1, DOS)
- ⬜ Install DOSBox (DOOM, Quake, Duke3D)
- ⬜ Install Pico-8 (or LÖVE + Pico-8 player)
- ⬜ Install roguelikes (Nethack, Cataclysm DDA, Angband)
- ⬜ Install terminal games (Ninvaders, Moon Buggy, Bastet)

### System
- ⬜ Configure tmux as default shell environment
- ⬜ Install ranger (terminal file manager)
- ⬜ Set up GPG encrypted notes
- ⬜ Set up pass (offline password manager)
- ⬜ Minimal HTTP server (python3 -m http.server wrapper)
- ⬜ htop, neofetch, fastfetch

---

## UPGRADE PATH

- ⬜ Document Pi 4 swap procedure
- ⬜ Verify chassis fit (compute bay already Pi 4 sized)
- ⬜ Verify power wiring handles 3A
- ⬜ Update display config for Pi 4 HDMI
- ⬜ Test all modules post-swap

---

## CONTENT / DOCUMENTATION

- ⬜ README — project overview
- ⬜ Hardware docs — all components
- ⬜ Software docs — all tools + setup
- ⬜ Build guide — phases + wiring
- ⬜ BOM — India pricing
- ⬜ Upgrade guide — Pi 4 swap
