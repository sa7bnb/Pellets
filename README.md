# Pellets – Battery-Powered Pellet Level & Burner Alarm Monitor

A small, battery-powered monitor for pellet heating systems. It measures the fill level of the pellet hopper with an ultrasonic sensor, watches the burner's alarm output, and sends **email notifications** over Wi‑Fi when something needs your attention — all while running for a long time on a single 18650 cell.

![PCB](https://raw.githubusercontent.com/sa7bnb/Pellets/main/Pellets.png)

## What it does

- **Pellet level monitoring** – Wakes up once per hour, measures the distance to the pellet surface with an HC‑SR04 ultrasonic sensor and sends an email when the level is low.
- **Burner alarm input** – Connects to the burner's alarm relay output via a 3.5 mm jack. A change on the contact instantly wakes the device from deep sleep and an alarm email is sent (and optionally a "cleared" email when the alarm resets).
- **Low battery warning** – Measures the battery voltage at every wake-up and emails you before the battery runs flat.
- **Ultra-low power** – The ESP32 spends almost all of its time in deep sleep, and the 5 V sensor supply is completely switched off when not measuring.

## Features

| Feature | Details |
|---|---|
| MCU | Seeed Studio **XIAO ESP32‑C5** (Wi‑Fi, deep sleep, built-in Li‑ion charger via USB‑C) |
| Power | 1 × **18650** Li‑ion cell in an on-board holder |
| Reverse battery protection | P‑MOSFET ideal-diode style circuit (AO3401A + AO3400A) – inserting the cell backwards cannot damage anything |
| Sensor supply | MT3608 boost converter (≈5 V), fully switched off by a high-side P‑MOSFET when idle (0 µA) |
| Level sensor | HC‑SR04 ultrasonic sensor, mounted on the **bottom side** of the PCB via a 4‑pin header |
| Level shifting | 1 kΩ series resistor on TRIG, 10 k/20 k divider on ECHO (5 V → 3.3 V) |
| Alarm input | 3.5 mm jack for a **potential-free (dry) NO or NC contact**, 1 MΩ pull-up, RC filter and ESD protection; wakes the MCU from deep sleep |
| Battery measurement | Uses the XIAO ESP32‑C5's built-in battery voltage divider |
| Factory reset | On-board push button (also usable as a wake-up source) |
| PCB | 2 layers, 82.8 × 55.9 mm, 4 × M3 mounting holes, mostly JLCPCB Basic parts |

## How it works

1. The device sleeps in deep sleep.
2. It wakes up when:
   - the **hourly timer** expires,
   - the **burner alarm contact changes state**, or
   - the **reset button** is pressed.
3. On wake-up it:
   - switches on the 5 V sensor supply and measures the pellet level,
   - reads the battery voltage,
   - checks the alarm input,
   - connects to Wi‑Fi and sends an email if any threshold is reached or an alarm is active,
   - switches everything off and returns to deep sleep.

With the NC (normally closed) alarm wiring, an unplugged or broken cable is also reported as an alarm – a fail-safe behaviour.

## Pin mapping (XIAO ESP32‑C5)

| XIAO pin | GPIO | Function |
|---|---|---|
| D0 | GPIO1 | Factory reset button (active low, wake-up capable) |
| D1 | GPIO0 | Burner alarm input (wake-up capable) |
| D4 | GPIO23 | HC‑SR04 TRIG |
| D5 | GPIO24 | HC‑SR04 ECHO (via divider) |
| D8 | GPIO8 | SENS_EN – enables the 5 V sensor supply |
| – | GPIO6 | Battery voltage ADC (internal, ×2 divider) |
| – | GPIO26 | Battery measurement enable (internal) |
| BAT+ / BAT− | – | 18650 cell (through the reverse-polarity protection) |

## Connecting the burner alarm

- Use a **mono 3.5 mm plug**: **Tip** = alarm contact, **Sleeve** = GND.
- The input is intended for a **potential-free relay contact only**. Check your burner's manual. If the alarm output carries a voltage (e.g. 24 V or 230 V), use an external relay or optocoupler.
- Both **NO** and **NC** contacts are supported – select the type in the firmware.
- Quiescent current with a closed NC contact is approx. 3.3 µA.

## Battery measurement example

```cpp
const int BAT_ADC = 6;
const int BAT_EN  = 26;

float readBattery() {
  pinMode(BAT_EN, OUTPUT);
  digitalWrite(BAT_EN, HIGH);
  delay(10);
  uint32_t mv = 0;
  for (int i = 0; i < 16; i++) mv += analogReadMilliVolts(BAT_ADC);
  digitalWrite(BAT_EN, LOW);
  return (mv / 16) * 2 / 1000.0;   // volts
}
```

## Building

- The PCB is designed in **EasyEDA Pro** and can be ordered from JLCPCB with SMT assembly (most passives and transistors are JLCPCB Basic parts).
- Hand-solder the through-hole parts:
  - the battery holder,
  - the 3.5 mm jack,
  - the HC‑SR04 header (bottom side),
  - the reset button.
- The XIAO module is soldered on top; large plated holes under its battery pads make the battery connection easy to solder from below.
- Mount the board above the pellet hopper with the HC‑SR04 facing down towards the pellets.

## Repository

Scan the QR code on the back of the PCB or visit: **https://github.com/sa7bnb/Pellets**

## License

© A. Isaksson 2026
