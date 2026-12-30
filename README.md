# ESP32 under-cabinet lights

Dims two sets of 12 V under-cabinet LED lights from Home Assistant, and keeps
the touch control on the metal cabinet hinge. An ESP32 running ESPHome replaces
the original XD-613B touch dimmer. Everything sits in a 3D-printed case, with
screw and lever terminals.

![The case with its lid lifted off, showing the parts inside](docs/images/case.png)

## What it does

- **Tap the hinge:** off, low (35%), medium (65%), high (100%), then off again
- **Hold the hinge for about a second:** off
- **Home Assistant:** a dimmable light, plus a Level picker with Off, Low, Medium and High

Both light sets share one dimmer, so they always switch and dim together.

## The finished build

| Installed by the hinge | Inside |
|---|---|
| ![The closed case taped inside the cabinet, next to the hinge](docs/images/installed.jpg) | ![The open case with all parts wired](docs/images/inside.jpg) |

In this build, the + and − Wagos of each pair sit in each other's places, so they
don't match the names on the case floor. The connections are the same. Follow the
[wiring tables](docs/wiring.md), not the positions in the photo.

## What's here

| Path | What it is |
|---|---|
| [`esphome/cabinet-lights.yaml`](esphome/cabinet-lights.yaml) | ESPHome configuration |
| [`esphome/secrets.yaml.example`](esphome/secrets.yaml.example) | Template for your Wi-Fi details and keys |
| [`case/`](case) | Base and lid: STL and 3MF to print, STEP to edit |
| [`docs/wiring.md`](docs/wiring.md) | Wiring diagram and connection tables |
| [`docs/assembly.md`](docs/assembly.md) | Printing and assembly, step by step |
| [`docs/software.md`](docs/software.md) | Installing ESPHome and tuning the touch |

Start with the software, on the bench with nothing wired. Then print, assemble
and wire.

## Parts

| Qty | Part | Notes |
|---|---|---|
| 1 | [ESP32 38-pin board with screw-terminal base](https://www.amazon.com/dp/B0F5GJWPPZ) | DIYables, ESP-WROOM-32. Must be an original ESP32, not S2, S3, C3 or C6. |
| 1 | [PWM MOSFET board, 5–36 V, screw terminals](https://www.amazon.com/dp/B0HL7NMKM4) | DIYables |
| 1 | [12/24 V to 5 V 3 A converter with USB-C lead](https://www.amazon.com/dp/B09DGDQ48H) | PlusRoc, 200 mm lead |
| 1 | 12 V 2 A DC supply | |
| 1 | [Threaded panel-mount power jack with leads](https://www.amazon.com/dp/B091PS6XQ4) | Fits an 11.2 mm hole |
| 1 | [Inline fuse holder with a 2 A, 5 × 20 mm fuse](https://www.amazon.com/dp/B0DSBT9FL6) | Sold as a set. Use the 2 A fuse. |
| 4 | [3-way Wago lever connector, grey 222 style](https://www.amazon.com/dp/B09CKDWK4Q) | 12V +, 12V −, LIGHTS +, LIGHTS − |
| 2 | [2-way Wago lever connector, grey 222 style](https://www.amazon.com/dp/B09CKDWK4Q) | 12V IN, HINGE |
| 1 | [1 kΩ resistor, 1/2 W](https://www.amazon.com/dp/B0BR69B7GN) | In line with the hinge wire. 1/4 W is fine too. |
| 6 | M3 × 8 pan head screw | 4 for the ESP32 base, 2 for the converter. Heads 6 mm or smaller. |
| 4 | M3 × 12 countersunk screw | Lid |
| – | 18–20 AWG red and black wire, 22 AWG signal wire | |
| – | Small zip ties, heavy-duty double-sided foam tape | |
| – | PETG, about 210 g | |

Links go to the Amazon listings used for this build. Listings can change, so check
the details before you order.

The holders fit these exact parts. Measure yours before printing if you use
different ones.

## Limits

- **Keep both light sets under about 18 W combined.** They share the 2 A supply
  and fuse with the ESP32. Don't fit a larger fuse to get around this.
- This is for **12 V DC only**. No mains voltage goes in the case.
- **Never join LIGHTS − to 12V −.** The lights would stay at full brightness.

## Status

Built, installed and working. The YAML compiles with ESPHome 2026.11.2 and runs on
the board. The combined wattage of the light sets hasn't been measured. This is a
hobby project, so have someone qualified check it before you rely on it.
