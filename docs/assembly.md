# Printing and assembly

## Print

| Part | Files | Filament | Walls | Infill |
|---|---|---|---|---|
| Base | [`base.3mf`](../case/base.3mf), [`base.stl`](../case/base.stl) | about 104 g | 3 | 25% |
| Lid | [`lid.3mf`](../case/lid.3mf), [`lid.stl`](../case/lid.stl) | about 105 g | 3 | 15% |

- Use PETG, with no supports. The files are already turned the right way up.
- The 3MF files carry the wall and infill settings. The STLs don't.
- The closed case is 184 × 134 × 38 mm.
- To edit the case, use the STEP files.

## Layout

Seen from above with the lid off. The back wall is at the top.

![Parts in the base](images/layout.png)

## Fit the parts

Install the [software](software.md) first, and keep the supply unplugged.

1. **Power jack.** Feed its leads in through the round hole from outside. Inside,
   add the lock washer and nut, and snug them gently.
2. **Converter.** Label up, leads toward the back, USB-C lead on the left. Two
   M3 × 8 screws.
3. **ESP32 base.** USB-C port facing right, 3V3 at the front left. Four M3 × 8
   screws.
4. **MOSFET board.** Green end to the left. Tilt it under the two small hooks,
   lower it onto the pegs, then press the blue end down until it clicks.
5. **Wago lever connectors.** Close the levers and press each one straight down until
   both arms click.
   - Front right: 12V − on the left, 12V + on the right, holes facing back
   - Behind the MOSFET board: LIGHTS − on the left, LIGHTS + on the right, holes
     facing back
   - Beside the fuse holder: 2-way for 12V IN, holes facing the jack
   - Behind the ESP32: 2-way for the hinge, holes facing right
6. **Fuse holder.** Leave the fuse out. Rest its thick middle on the two clips,
   with the raised ring between them, and press until it clicks.

The screws cut their own thread in the plastic, so stop when they are snug.

## Wire it

Follow [wiring.md](wiring.md). All cables leave through the back wall: HINGE,
LIGHTS 1 and LIGHTS 2. Zip tie each one at its slots, so a tug can't reach the
connectors.

## Check, then power up

1. Leave the USB-C lead unplugged from the ESP32, and look for stray strands.
2. With a meter on continuity, these pairs must not stay beeping: 12V + and
   12V −, and 12V − and LIGHTS −.
3. Fit the 2 A fuse and plug in the supply. The 12V + connector should read about
   +12 V against 12V −.
4. Unplug the supply. Run the USB-C lead into the open middle bay, make one wide
   loop, and plug it into the ESP32. Hold it loosely with a zip tie.
5. Plug the supply back in, and test the lights from Home Assistant.
6. Connect the hinge if you haven't, and [tune the touch](software.md#tune-the-touch).

Unplug it at once if the fuse blows, or if anything smells or gets hot.

## Close and mount

1. Unplug the supply and tuck the wires clear of the rim and corner posts.
2. Lower the lid and drive the four M3 × 12 screws, corner to corner.
3. Clean the case and cabinet with rubbing alcohol, and let them dry.
4. Stick the case up with foam tape. Leave the zip tie channels clear, and about
   60 mm free behind the back wall for the plug.
5. Press for 30 seconds, and give the tape a day before anything pulls on it.
6. Clip the cables to the cabinet close to the case, so none hangs from it.
