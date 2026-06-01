# COMPUTE — Pi Zero 2W + Upgrade Path

---

## CURRENT BOARD — PI ZERO 2W

```
CPU       RP3A0 — Cortex-A53 quad core 1GHz (64-bit)
RAM       512MB LPDDR2
USB       1× micro USB (OTG)
Video     1× mini HDMI
Camera    22-pin CSI (0.5mm pitch, thin ribbon)
GPIO      40-pin header (same as full Pi)
WiFi      2.4GHz 802.11 b/g/n
BT        Bluetooth 4.2 + BLE
Dims      65mm × 30mm
```

Enough for: all CLI tools, LoRa/GPS/module comms, RetroArch up to PS1/SNES, camera tools, terminal workflow.

Not enough for: desktop environment, heavy object detection models, fast hashcat, N64 emulation.

---

## CHASSIS DESIGN CONSTRAINT

**Compute bay must be sized for Pi 4 from day one.**

```
Pi Zero 2W    65mm × 30mm
Pi 4          85mm × 56mm   ← size the bay for this
```

The Zero 2W sits in the Pi 4 bay with a 3D printed spacer/bracket. On upgrade day, pull spacer, drop Pi 4 in. Nothing else changes.

---

## USB LIMITATION

The Zero 2W has one micro USB OTG port. Everything goes through it:

```
micro USB OTG → internal FE1.1s hub → 3× USB-A ports on chassis
                                     → keyboard tray pogo connection
                                     → display touch USB
```

All on USB 2.0, shared bandwidth. Adequate for the use case — rarely running high-bandwidth operations simultaneously.

---

## UPGRADE PATH

### Pi Zero 2W → Pi 4

**What changes:**
- Compute board (obvious)
- CSI ribbon: Pi 4 uses standard 15-pin CSI, need an adapter ribbon (Zero CSI to standard CSI)
- Power: Pi 4 needs up to 3A — power wiring already rated for this
- HDMI: Pi 4 has micro-HDMI, same as Zero — no change to chassis HDMI port

**What stays identical:**
- Chassis, handle, all mounting
- 5" display (HDMI is HDMI)
- Keyboard tray system
- All pogo modules
- All internal modules (LoRa, GPS, audio, fingerprint)
- GPIO pinout (identical on both boards)
- All software

**Boot config update needed:**
```ini
# Pi 4 config.txt — HDMI for 5" Waveshare
hdmi_group=2
hdmi_mode=87
hdmi_cvt=800 480 60 6 0 0 0
hdmi_drive=2
```

**Estimated upgrade time: 15-20 minutes**

---

### Pi 4 → Pi 5 (future)

Same chassis, same HDMI. GPIO pinout compatible. Even faster. Power draw similar to Pi 4.

---

## DISPLAY CONFIG FOR PI ZERO 2W

`/boot/config.txt`:

```ini
hdmi_group=2
hdmi_mode=87
hdmi_cvt=800 480 60 6 0 0 0
hdmi_drive=2
display_rotate=0
dtoverlay=imx708        # Pi Camera v3
```

---

## GPIO PIN ALLOCATION

```
SPI0 (LoRa RA-02)
  GPIO 10   MOSI
  GPIO 9    MISO
  GPIO 11   SCLK
  GPIO 8    CE0 (LoRa CS)
  GPIO 25   LoRa RESET
  GPIO 24   LoRa DIO0

I2S (Audio)
  GPIO 18   PCM_CLK (BCLK)
  GPIO 19   PCM_FS  (LRCLK)
  GPIO 20   PCM_DIN (data from mic INMP441)
  GPIO 21   PCM_DOUT (data to DAC MAX98357A)

UART0 (GPS BN-220)
  GPIO 14   TX
  GPIO 15   RX

UART1 (Fingerprint)
  GPIO 0    TX  (or secondary UART via dtoverlay)
  GPIO 1    RX

I2C1 (modules + rotary encoder)
  GPIO 2    SDA
  GPIO 3    SCL

Rotary encoder
  GPIO 17   CLK
  GPIO 27   DT
  GPIO 22   SW (button)

Camera
  CSI connector (dedicated, not GPIO)
```
