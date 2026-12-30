# Wiring

![Wiring diagram](images/wiring.svg)

**Do all wiring with the 12 V supply unplugged.** Strip 10 mm for the Wago lever
connectors, and tug every wire to test it.

## Connections

### 12 V power

| From | To |
|---|---|
| Jack, red (+) | 12V IN connector |
| 12V IN connector | Fuse holder |
| Fuse holder | 12V + connector |
| Jack, black (−) | 12V − connector |
| 12V + connector | Converter red, and MOSFET board VIN + |
| 12V − connector | Converter black, and MOSFET board VIN − |

Check the jack with a meter: red should read about +12 V against black.

### ESP32

With the USB-C port facing right, count the terminals from the left.

| ESP32 terminal | Row | Position | Goes to |
|---|---|---|---|
| P4 | Back | 13th | 1 kΩ resistor, then the HINGE connector |
| P25 | Front | 9th | MOSFET board TRIG/PWM |
| GND | Front | 14th, between P12 and P13 | MOSFET board GND |
| USB-C | – | – | Converter's USB-C lead |

Go by the printed names if the count looks off.

- Don't use the terminal marked **CND**, next to 5V. It is not a ground.
- Never connect 12 V to any ESP32 terminal.

### Lights

| Connector | Hole 1 | Hole 2 | Hole 3 |
|---|---|---|---|
| LIGHTS + | MOSFET board OUT + | Set 1 red | Set 2 red |
| LIGHTS − | MOSFET board OUT − | Set 1 white | Set 2 white |

> [!WARNING]
> Never join LIGHTS − to 12V −. The MOSFET board dims the lights by switching
> their negative side. Joined to 12V −, they stay at full brightness.

### Hinge

The hinge wire and one end of the resistor go in the HINGE connector. The
resistor's other end goes to P4. It is there to limit static shocks and noise
reaching the ESP32. Insulate its bare legs.

Keep the hinge wire away from the light cables, inside the case and outside.

## MOSFET board terminals

With the board in the case, its green end on the left:

| Terminal | Position |
|---|---|
| OUT | Back blue block |
| VIN | Front blue block |
| + of each block | Right screw, farthest from the green end |
| TRIG/PWM | Green block, back screw |
| GND | Green block, front screw |

The names are printed on the underside. Trust the printing if yours differs.

## Coming from the XD-613B

| Old box wire | Now |
|---|---|
| Red (+), to the lights | LIGHTS + |
| Blue (L1), to the lights' white wire | LIGHTS − |
| Yellow (SW), to the hinge | HINGE connector |
| Red and black, from the supply | Replaced by the power jack |

Remove the old box completely. Left on the yellow wire, it can interfere with
the touch sensing.

## Shortest wire lengths

Measured along the routes in the CAD model, with no slack. Allow about 20 mm
extra.

| Wire | Length |
|---|---|
| Jack red, to 12V IN | 27 mm |
| Jack black, to 12V − | 136 mm |
| Fuse holder, to 12V IN / 12V + | 32 / 42 mm |
| Converter red / black | 101 / 80 mm |
| 12V connectors to MOSFET VIN | 45 mm |
| ESP32 to MOSFET board | 103 mm |
| MOSFET OUT to LIGHTS connectors | 98 mm |
| Resistor, with its legs | 42 mm |
| USB-C lead | 173 mm |
