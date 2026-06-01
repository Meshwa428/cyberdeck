# HARDWARE OVERVIEW

Complete hardware list with specs and sourcing notes for India.

---

## COMPUTE

| Component | Spec | Notes |
|---|---|---|
| Pi Zero 2W | Cortex-A53 quad 1GHz, 512MB LPDDR2 | Current board |
| → Pi 4 (future) | Cortex-A72 quad 1.8GHz, 2GB LPDDR4 | Drop-in upgrade |

Chassis compute bay is sized for Pi 4 (85×56mm) from day one.

---

## DISPLAY

| Component | Spec |
|---|---|
| Waveshare 5inch HDMI LCD (H) | 800×480, capacitive touch, HDMI + USB |

---

## INPUT

| Component | Spec | Notes |
|---|---|---|
| 60% keyboard PCB | Salvaged from generic Amazon mechanical | Teardown + rewire |
| Rotary encoder | Generic EC11 | Aluminum cap for premium feel |
| Fingerprint sensor | Waveshare Round Capacitive (D), Cortex onboard, 360° | Handle-mounted, UART |

---

## AUDIO

| Component | Spec |
|---|---|
| MAX98357A | I2S DAC + amplifier |
| Speaker | Small 8Ω driver, chassis-mounted |
| INMP441 | MEMS microphone, I2S |

---

## CAMERA

| Component | Spec |
|---|---|
| Pi Camera Module v3 | Sony IMX708, 12MP, autofocus, HDR, CSI |

Uses `dtoverlay=imx708` on Pi OS. Thin 22-pin CSI ribbon internally routed.

---

## RADIO

| Component | Interface | Notes |
|---|---|---|
| LoRa RA-02 (SX1278) | SPI | Internal permanent, 433MHz |
| GPS BN-220 | UART | Internal permanent, compact form |

---

## POWER

| Component | Spec |
|---|---|
| IP5306 module | Charge + boost + protection + button + LEDs |
| 18650 cells ×2 | In parallel, ~5000-6000mAh combined |

Power wiring rated for 3A (Pi 4 future-proof). Pi powered via GPIO 5V pins directly.

---

## USB + CONNECTIVITY

| Component | Spec | Location |
|---|---|---|
| FE1.1s USB hub PCB | 4-port USB 2.0 hub | Internal, hidden |
| USB-C panel mount | Charging input + data | Chassis side |
| USB-A ×3 panel mount | External devices | Chassis side |
| HDMI panel mount | mini-HDMI → HDMI female passthrough | Chassis side/bottom |
| GPIO header | Raw Pi GPIO pins | Chassis panel |

---

## INTERNAL PERMANENT MODULES

| Module | Chip | Interface |
|---|---|---|
| LoRa | SX1278 / RA-02 | SPI |
| GPS | BN-220 (u-blox) | UART |
| Audio DAC | MAX98357A | I2S |
| Microphone | INMP441 | I2S |
| Fingerprint | Waveshare Round Cap (D) | UART |

---

## HOT-SWAP POGO MODULES

All modules communicate via I2C unless noted. See `modules/hotswap.md` for full specs.

| Module | Chip | Priority |
|---|---|---|
| LED Matrix | MAX7219 | High |
| IR blaster + receiver | TSOP + IR LED | High |
| FM Transceiver | RDA5807M + QN8027 | High |
| Environmental | BME280 | Medium |
| GSM | SIM800L | Medium |
| NRF radio | nRF24L01+ | Medium |
| Zigbee sniffer | CC2531 | Low |
| RFID/NFC | PN532 | Lowest |

---

## KEYBOARD TRAY VARIANTS

| Tray | Input | Notes |
|---|---|---|
| Standard 60% | Salvaged keyboard PCB | Daily driver |
| Gaming | Custom WASD cluster | RetroArch + Pico-8 |
| Macro pad | All programmable keys | Tool shortcuts |
| Drone controller | Dual Hall-effect thumbsticks + ADS1115 | MAVLink, RC control |
| Blank panel | None | External keyboard via USB |

---

## POWER BUDGET

| Component | Draw |
|---|---|
| Pi Zero 2W | ~350mA |
| 5" display | ~300mA |
| USB hub + devices | ~200mA |
| Camera | ~150mA |
| Misc modules | ~150mA |
| **Total** | **~1150mA @ 5V** |

Dual 18650 (~5200mAh) → approximately **4.5 hours** at full load.
Pi 4 draw is ~2-3A — power system already rated for this.
