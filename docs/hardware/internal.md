# INTERNAL MODULES

Permanent modules wired inside the chassis. Not hot-swappable.

---

## LORA — RA-02 (SX1278)

**Why internal:** Core feature. Powers GPS dead drop, deck-to-deck comms, mesh network. Should always be available.

```
Chip          SX1278
Frequency     433MHz
Interface     SPI
Range         1-2km urban / 10-15km line of sight
```

**Wiring (SPI0):**
```
RA-02 NSS  → GPIO 8  (SPI CE0)
RA-02 SCK  → GPIO 11 (SPI SCLK)
RA-02 MOSI → GPIO 10 (SPI MOSI)
RA-02 MISO → GPIO 9  (SPI MISO)
RA-02 RST  → GPIO 25
RA-02 DIO0 → GPIO 24
RA-02 3.3V → Pi 3.3V (do NOT use 5V)
RA-02 GND  → GND
```

**Antenna:** ~17.3cm wire antenna for 433MHz, routed to a small SMA connector on chassis or just coiled inside.

**Python library:** `RPi.GPIO` + `spidev` or use `pyLoRa` library.

---

## GPS — BN-220

**Why internal:** Pairs with LoRa for dead drops. Wardriving requires continuous GPS. Always-on makes sense.

```
Chip          u-blox M8030
Interface     UART (9600 baud default)
Accuracy      2.5m CEP
Fix time      Cold ~26s, Hot ~1s
Dims          22mm × 20mm (compact)
```

**Wiring (UART0):**
```
BN-220 TX → GPIO 15 (UART RX)
BN-220 RX → GPIO 14 (UART TX)
BN-220 VCC → 3.3V
BN-220 GND → GND
```

**Enable UART in config.txt:**
```ini
enable_uart=1
dtoverlay=disable-bt   # free up UART0 from Bluetooth
```

**Library:** `gpsd` + `python-gps` or parse NMEA directly with `pynmea2`.

**Live display output:**
```
LAT:  23.022505
LON:  72.571362
ALT:  54m
SPD:  0.0 km/h
SAT:  9
FIX:  3D
```

---

## AUDIO — I2S DAC + SPEAKER + MIC

### MAX98357A (DAC + Amplifier)

```
Interface     I2S
Output        3.2W at 4Ω, 1.8W at 8Ω
```

**Wiring:**
```
MAX98357A BCLK  → GPIO 18
MAX98357A LRCLK → GPIO 19
MAX98357A DIN   → GPIO 21
MAX98357A VIN   → 5V
MAX98357A GND   → GND
MAX98357A SD    → 3.3V (to enable, or GPIO for software mute)
```

**config.txt:**
```ini
dtoverlay=hifiberry-dac
```

### INMP441 (MEMS Microphone)

```
Interface     I2S (separate from DAC)
SNR           61dB
```

**Wiring:**
```
INMP441 SCK  → GPIO 18 (shared BCLK)
INMP441 WS   → GPIO 19 (shared LRCLK)
INMP441 SD   → GPIO 20 (PCM_DIN — separate data line)
INMP441 VDD  → 3.3V
INMP441 GND  → GND
INMP441 L/R  → GND (left channel)
```

**config.txt addition:**
```ini
dtoverlay=googlevoicehat-soundcard
# or configure custom I2S mic overlay
```

**Speaker:** Small 8Ω driver, mount behind a grille cut into the top panel. Glue or press-fit into chassis.

---

## FINGERPRINT SENSOR — WAVESHARE ROUND CAPACITIVE (D)

```
Type          Capacitive optical
Processor     Cortex-M onboard (self-contained)
Interface     UART
Verification  360° any-angle recognition
Capacity      100 fingerprints stored onboard
```

**Mounting:** Flush in the handle face. Thumb lands on it naturally when gripping the deck.

**Wiring (UART1 via software serial or second UART):**
```
Sensor TX → Pi RX (GPIO 1 via mini UART or USB-serial adapter)
Sensor RX → Pi TX
Sensor VCC → 3.3V or 5V (check datasheet)
Sensor GND → GND
```

**Note:** Pi Zero has limited UART ports. If UART0 is used for GPS, use a USB-UART adapter for fingerprint sensor, connected to internal hub.

**Use cases:**
- Boot authentication — deck boots to locked screen, unlocks on verified print
- Encrypted notes unlock — private partition only accessible after auth
- Quick action trigger — enroll different fingers for different launcher shortcuts

**Enrollment:** Done via Python script using Waveshare's UART command protocol. Store up to 100 prints onboard the sensor's own memory.

---

## CAMERA — PI CAMERA MODULE V3

```
Sensor        Sony IMX708
Resolution    12MP
Features      Phase-detect autofocus, HDR, wide angle
Interface     CSI (22-pin, 0.5mm pitch — Zero compatible ribbon)
Overlay       dtoverlay=imx708
```

**Mounting:** Small porthole in chassis top panel, or recessed in handle bar. Porthole aesthetic fits the Nostromo reference.

**CSI ribbon:** Use Zero-compatible thin ribbon (~15cm). Route internally through chassis.

**libcamera commands:**
```bash
libcamera-still -o photo.jpg          # capture still
libcamera-vid -o video.h264 -t 10000  # 10 second video
libcamera-hello --qt-preview          # live preview
```

**Software tools built on top:**
- OCR: `libcamera-still | tesseract`
- QR decode: `libcamera-still | zbarimg`
- Stream: `libcamera-vid | mediamtx` (RTSP)
- Object detect: lightweight YOLO or MobileNet via tflite
