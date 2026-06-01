# POWER SYSTEM

---

## ARCHITECTURE

```
[USB-C IN] ──→ [IP5306] ──→ [5V OUT] ──→ [Pi GPIO 5V]
                  ↕                    ──→ [USB Hub]
              [18650 ×2]               ──→ [Screen]
              in parallel              ──→ [Modules]
```

One chip handles everything: charge, boost, protection, button, LEDs.

---

## IP5306

Available at robu.in, evelta.in. Search "IP5306 module". ~₹150-300.

**What it does:**
- Charges 18650 cells from USB-C input (up to 2.1A charge rate)
- Boosts 3.7V battery to stable 5V output
- Over-discharge protection (cuts off at ~3.0V per cell)
- Over-charge protection (stops at 4.2V per cell)
- Short circuit protection
- Physical power button with hold-to-power-on/off
- 4 LED battery indicators

**No separate BMS needed. No separate boost converter needed. This is the whole power system.**

---

## BATTERIES

**Cell type:** 18650 lithium-ion, protected cells recommended.

**Configuration:** 2 cells in parallel (not series).

```
Cell 1 (+) ──┬──→ IP5306 BAT+
Cell 2 (+) ──┘

Cell 1 (-) ──┬──→ IP5306 BAT-
Cell 2 (-) ──┘
```

Parallel = same voltage (3.7V nominal), doubled capacity.

**Capacity:** ~5000-6000mAh combined (depends on cell brand/age).

**Sourcing India:** Buy new cells from reputable sellers. Samsung INR18650-25R or Panasonic NCR18650B. Alternatively pull from old laptop battery packs — check cell voltage first (should read 3.5-4.2V if healthy).

---

## WIRING

**Critical: Power Pi through GPIO pins, NOT micro USB.**

The micro USB port on Pi Zero has a polyfuse that limits current. Bypassing it via GPIO pins allows full current delivery.

```
IP5306 OUT+  ──→  Pi GPIO Pin 2 (5V)
IP5306 OUT-  ──→  Pi GPIO Pin 6 (GND)
```

**USB Hub power:**
```
IP5306 OUT+  ──→  Hub VCC
IP5306 OUT-  ──→  Hub GND
```

Hub upstream data goes to Pi's micro USB OTG via adapter cable.

---

## POWER TRACES

All wiring must handle **3A continuous** — rated for Pi 4 upgrade.

- Use **24 AWG minimum** for power lines
- Solder all connections, no crimp connectors on power rails
- Keep power traces short and direct

---

## CHARGING PORT

USB-C panel mount on chassis side connects directly to IP5306 input pins.

Deck charges while in use if input current > current draw. At idle this is true with any standard 5V/2A USB-C charger.

---

## BATTERY MONITORING

IP5306 has I2C register readout on some variants. Check your specific module.

If I2C readout is available:
```python
import smbus2

bus = smbus2.SMBus(1)
# IP5306 I2C address: 0x75
data = bus.read_byte_data(0x75, 0x78)
battery_level = (data >> 4) & 0x0F
# maps to 0=empty, 4=25%, 8=50%, C=75%, F=100% (approximate)
```

Display battery % permanently in tmux status bar.

---

## RUNTIME ESTIMATES

| Load level | Draw | Runtime (5200mAh) |
|---|---|---|
| Idle (screen + Pi) | ~500mA | ~10hrs |
| Normal use | ~900mA | ~5.8hrs |
| Full load (all modules active) | ~1200mA | ~4.3hrs |
| Pi 4 full load (future) | ~2500mA | ~2hrs |

---

## FUTURE: PI 4 POWER UPGRADE

When swapping to Pi 4:
- IP5306 stays the same
- Replace 18650 cells with higher capacity (consider 3× parallel or larger flat LiPo)
- Consider upgrading to a 3A-capable charging circuit (CN3795 or similar)
- Pi 4 should still be powered via GPIO 5V pins directly
