# Assembly

These steps were worked out from the CAD model and have not yet been tried on a
physical build. The [Poseidon build video](https://www.youtube.com/watch?v=7YSiO6usR1M)
shows the original pump, which goes together in a similar way but has longer
rods and a different plunger holder.

You need the parts in the [BOM](BOM.md) and hex keys for the M3 screws and the
coupling. The "motor end" is the end with the square motor mount.

## 1. Carriage

1. Clean up the bearing seats, nut pocket and paddle pocket. Slide each guide
   rod through its LM6UU bearing to check that it moves freely.
2. Press an M5 nut into the pocket in the middle of the carriage.
3. Fit one bearing in the seat on each side of the carriage.

## 2. Guide rods

1. Put an M3 nut in each of the four rod-clamp slots, two at each end of the
   base.
2. Hold the carriage in the base with its flat clamp face toward the syringe
   end.
3. From the motor end, slide each 150 mm rod through the base, through a
   bearing, and into the far support until it stops.
4. Slide the carriage end to end. It should move freely. If it binds, fix that
   before continuing.
5. Start an M3 × 20 screw down into each of the four nuts and tighten gently
   until it holds the rod. The screw heads may sit about 2 mm proud. Check that
   the carriage still slides freely.

## 3. Lead screw and motor

1. Thread the 120 mm lead screw through the carriage nut. Turn it by hand
   along its length to check for tight spots.
2. Fit the coupling to the motor shaft and tighten that side.
3. Put the motor against its mount with the coupling inside the base, and guide
   the end of the lead screw into the coupling.
4. Fix the motor with four M3 × 20 screws from inside the mount. In the CAD the
   upper two reach about 7 mm into the motor and the lower two about 4 mm.
   Check your motor's thread depth, and add washers under any screw that
   bottoms out before it is tight.
5. Tighten the coupling on the lead screw. The motor shaft and lead screw
   should not press against each other.
6. Turn the coupling by hand and run the carriage along its travel. Do not wind
   it into the coupling.

## 4. Syringe

1. Put the second M5 nut in its pocket under the sloped face at the syringe
   end, and thread the knob through it.
2. Place the syringe brace under the tip of the knob, where it will press on
   the barrel.
3. Take off the upper clamp. Lay the syringe in the base with its barrel flange
   in the slot.
4. Turn the plunger until its cross-shaped stem lines up vertically and
   horizontally with the slots in the lower clamp.
5. Move the carriage until the paddle drops into the round pocket and the stem
   sits in the lower clamp.
6. Fit the upper clamp over the stem. Secure it with two M3 × 16 screws and
   nuts, with a washer under each head and nut.
   Put the heads on the syringe side, where they take up less travel. Tighten until snug; the plastic
   is only 3 mm and 5 mm thick here.
7. Tighten the knob until the barrel cannot slide.

To change syringes, loosen the knob, remove the two clamp screws, lift off the
upper clamp and lift the syringe out.

## 5. First run

1. With power off, wire the motor using the
   [pinout](../../README.md#hardware-motor-pinout), and set the A4988 current
   limit no higher than the motor's rating (1.0 A for the BOM motor). Never connect or disconnect a motor while it is powered.
2. Remove the syringe and put the carriage mid-travel. Make a small move and
   check the direction: `dispense` must move the carriage toward the syringe
   end. If it goes the wrong way, power off and swap the two wires of one coil.
3. Measure the safe travel in both directions with the syringe fitted. There are
   no end stops.
4. Test with water, and weigh what is dispensed to check the volume. Set
   `syringe_radius` to your syringe's inner radius: the software default is for
   a 30 mL syringe, not the 60 mL one this clamp fits.
