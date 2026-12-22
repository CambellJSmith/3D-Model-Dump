# SnapHexapod

A six-legged camera robot that snaps together, with poseable legs. Designed for the Snapmaker U1 with 0.4 mm nozzles.

![Render of the robot](preview.png)

**Not printed yet.** The snap fits and joint grip are estimates, so print and try one leg before the rest.

- Size: about 170 mm long and 230 mm across the legs
- Joints: hips click every 15 degrees, knees click every 20 degrees, and each leg swings forward and back
- No glue, screws or bought parts
- Small parts: keep away from young children

## Files

- `hexapod-snapmaker-u1-all-pla.3mf`: OrcaSlicer project with every PLA part on one plate for the U1's 270 mm bed, with supports and brims set up
- `stl/`: one STL of each part, with the number to print in its name
- `hexapod-assembled.step`: the whole robot, assembled, for CAD programs
- `source/`: the editable 3D Builds (Partdown) design, with its assembly steps in `build_it.tab.txt`

### PLA parts (in the 3MF)

| Slot | Filament | Parts |
|---|---|---|
| 1 | White PLA | Shell, 6 thigh armors, 6 shin armors, all supports |
| 2 | Orange PLA | Stripe, orange marks on the shin armors |
| 3 | Dark gray PLA | Body core, camera head, lens barrel |

OrcaSlicer estimates about 12 hours and 327 g of PLA at 0.2 mm layers, including supports and the prime tower.

### PETG parts (print from `stl/`)

| Filament | Parts | Walls | Infill |
|---|---|---|---|
| Dark gray PETG | 6 thigh frames, 6 shins, 6 hip links | 4 | 40% |
| Dark gray PETG | Leg tray | 4 | 30% |
| Dark gray PETG | Antenna | 4 | 100% |
| Amber PETG | Lens glow, 2 lamps | 3 | 100% |

About 233 g of PETG in total.

## Printing

- The 3MF has tree supports on the shell, shin armors and thigh armors, which are tall and stand on small footprints. They also have brims. The other parts are designed to print without supports.
- If you print the shell or armor from the STLs instead, add a brim and tree supports in the slicer.
- The two shin armor STLs share one origin. Load them together as a single object with two colors, and stand it upright. Every other STL is already turned the way it prints.

### Test leg

Print one hip link, thigh frame, shin, thigh armor and shin armor.

- Joints too loose: raise the thigh frame's `Click bump height` a little.
- Parts won't snap on: lower `Snap lip` on the hip link and shin.

## Assembly

1. Remove the supports, then trim strings and brims, above all inside the split rings and on the pins.
2. Snap the thigh frame's larger ring onto the hip link's pin. Line up the ring's two inner bumps with the notches in the pin's lip.
3. Turn the leg over and snap the shin's pin through the smaller ring, lining up the bumps and notches again.
4. Clip on the thigh armor, then the shin armor with the orange mark toward the foot. Build all six legs this way.
5. Rest the tray on a mug or box at least 76 mm tall. Press each leg's lower peg into the tray, feet out. The front is the end where the leg holes are farther apart. On the right side the pins face the front, and on the left they face the back.
6. Press the body core down over the leg pegs and tray posts until it clicks, with its upright rail at the front.
7. Drop the amber glow into the camera head, ring facing out. Click in the lens barrel with its slit at the bottom, then the two lamps.
8. Slide the head down onto the core's rail.
9. Hook the stripe's rear tongue into the slit in the shell's roof, then click its front end under the nose.
10. Press the shell down over the body until all six nubs click.
11. Plug the antenna into the hole at the right rear, leaning back.

## Known limits

- It should stand on six legs, but may sag on three if the joints print loose.
- The forward and back swing is the loosest joint and may drift.
- Neighboring legs can bump if swung toward each other.
