# SO-101 gripper with RealSense D405 mount and Seeed-style servo pocket

English | [简体中文](README.zh-CN.md)

This is a replacement fixed jaw (`Wrist_Roll_Follower`) for the SO-101 follower arm.

- It carries an Intel RealSense D405 wrist camera on TheRobotStudio's D405 bracket. The camera pose is unchanged.
- Everything except the servo pocket and the bracket is the official SO-101 part.
- The servo pocket is 0.20 mm larger on the faces the servo touches, following Seeed Studio's tuned SO-101 part. The STS3215 servo slides in instead of being forced.

![Assembly render](preview/renders/hero.png)

> **Status:** verified in CAD only: geometry comparison, servo insertion sweep, moving-jaw sweep and slicing. The part has not been printed or assembled yet. Print the fit-test ring first, and please report fit results in Issues.

## Why

- TheRobotStudio's `Wrist_Roll_D405_Holder` is built on the SO-100 fixed jaw (`Wrist_Roll_08c`), not the SO-101 one. Its screw ledge on the connector side meets the servo before it is seated. An insertion sweep shows 1.4 mm of interference 3.1 mm before the servo is fully in, which is why the servo is hard to fit.
- The official SO-101 fixed jaw has 0.05 mm of interference across the servo width. Seeed Studio's tuned SO-101 part opens the pocket by 0.2 mm and fits well, but it has no D405 bracket.

## What changed

Everything not listed here is identical to the official `Wrist_Roll_Follower_SO101`.

1. **Servo pocket** (orange in the viewer): five faces are moved outward by 0.200 mm. One 45° chamfer edge moves with them; otherwise a 0.2 mm ridge would remain in the corner.

   | Face (servo frame) | Area (mm²) | Gap before → after (mm) |
   |---|---|---|
   | Width −Y (cable-clip side) | 1005 | −0.001 → 0.199 |
   | Width +Y | 280 | −0.049 → 0.151 |
   | Top +Z (horn side) | 272 | 0.101 → 0.301 |
   | Bottom −Z, two steps | 178 / 176 | 0.199 → 0.399 / 0.299 → 0.499 |

   Faces move only where the servo can touch them. Seeed's file also shaves 0.2 mm off the cable clip, which is coplanar with the −Y wall. This part keeps the clip exactly as on SO-101.

2. **D405 bracket** (light grey): TheRobotStudio's D405 holder minus its SO-100 body, placed in the servo frame. SO-101 moved the pocket and this wall by 0.95 mm relative to SO-100, and the bracket moves with them. Relative to the servo and the moving jaw, the camera therefore sits where it does on TheRobotStudio's holder.

3. **Bracket root** (cyan):
   - The root is extended 3.9 mm down so it sits on SO-101's lower, sloped wall top.
   - A notch over SO-101's cable clip (open toward +x, r 2.5 corner) keeps the clip and its keyhole unchanged. The cable is pressed in from the side, with no threading.
   - A 1.5 mm inner rib runs beside the notch, 0.65 mm clear of the M2 counterbore. The root's section modulus is about 111 % of the original bracket plate's.

## Verification (CAD)

| Check | Result |
|---|---|
| Servo insertion sweep along the whole stroke | Width play 0 (official −0.05, Seeed 0). Height play 0.40 mm (official 0.20, Seeed 0.40). No binding |
| Same sweep on TheRobotStudio's D405 holder | 1.4 mm interference 3.1 mm before seated |
| Servo model vs part overlap | None (official part: 0.02–0.05 mm) |
| vs official SO-101 part | Only the five faces differ (0.2 mm; 0.3 mm at the chamfer). Cable clip within 0.0013 mm |
| vs Seeed Studio part | Same pocket faces; insertion curves overlap. Seeed's clip shave and its small fill blocks on the horn side (about 140 mm³) are not adopted |
| Holes and edges | All holes kept. The servo's two bottom M2 holes are 0.2 mm shorter, as on Seeed's part. An r3 outer edge round on the wall top is covered by the bracket root, as on TheRobotStudio's holder |
| Thinnest pocket wall | 1.1 mm (official 1.3 mm) |
| Moving jaw, −10° to 100° | ≥ 6 mm from the bracket, ≥ 26 mm from the D405 envelope |
| STL export | Closed, single body, within 0.013 mm of the STEP |

Plots: [insertion sweep](preview/insertion_check.png) and [cable-clip sections](preview/clip_compare_official_seeed_ours.png). The raw data is in [`checks/`](checks/).

## Printing

1. **Print the fit-test ring first:** [`print/FitTest_Ring_0p20_print.stl`](print/FitTest_Ring_0p20_print.stl) takes about 21 min and 4 g, with no supports. Use the same material and settings as for the part.
   - If the servo slides in by hand and does not rattle, print the 0.20 part.
   - If it is too tight, print `FitTest_Ring_0p30_print.stl`. If that fits, use the 0.30 part.
   - The 0.30 variant adds 0.1 mm on the same five faces, so height play becomes 0.50 mm. The tightest width spot is a small face near the bottom of the pocket that Seeed does not move either, so 0.30 helps little when the width is tight. In that case, calibrate flow or add 0.05 mm of X-Y hole compensation in the slicer instead.
2. **The part:** [`print/SO101_Gripper_D405_SeeedFit_0p20_print.stl`](print/SO101_Gripper_D405_SeeedFit_0p20_print.stl) is already oriented with +X up and the pocket opening up, the way TheRobotStudio and Seeed print it. Footprint 112.5 × 110 mm, height 65.2 mm.
   - Material: PETG-CF.
   - Supports: on, tree, 30° threshold. They are needed under the bracket's downward side edge and under the cable clip's right block. The second one is an island of about 9 mm² inside the keyhole slot; push it out along the slot with tweezers. The pocket walls are vertical and need no support.
   - Bambu Studio estimates:
     - Supports in PETG-CF: about 2.3 h and 39 g. Recommended, since no supported face mates with another part.
     - Support interface in Support for PLA/PETG: about 3.8 h and 60 g, of which 17 g is the prime tower.

## Assembly

1. Servo: push it in through the pocket opening, oriented as on SO-101, and fix it with the original servo screws. Hole positions and sizes are unchanged.
2. Servo cable: press it in from the +x side of the bracket notch, down into the clip's keyhole. The routing is the same as on SO-101.
3. D405: mount it with two M3 screws. The holes and counterbores are the same as on TheRobotStudio's bracket.
4. Moving jaw and wrist interface: use the official SO-101 parts, which are unchanged.

## Files

| Path | Content |
|---|---|
| `print/SO101_Gripper_D405_SeeedFit_0p20_print.stl` | Main part (recommended), print-oriented |
| `print/SO101_Gripper_D405_SeeedFit_0p30_print.stl` | Alternative with +0.30 mm pocket faces |
| `print/FitTest_Ring_0p20_print.stl`, `print/FitTest_Ring_0p30_print.stl` | Fit-test rings: a 7 mm slice of the pocket containing every fit face |
| `cad/*.step`, `cad/*.stl` | Parts in the SO-101 assembly frame; use the STEP files for further CAD work. `*_no_bracket` is the SO-101 part with the Seeed-style pocket and no D405 bracket |
| `preview/SO101_D405_SeeedFit_3D.html` | Interactive 3D assembly with a moving-jaw slider and toggles to compare with the official SO-101 part and TheRobotStudio's D405 holder. GitHub does not render HTML: download the file and open it in a browser. It works offline |
| `preview/print_plate_3D.html` | Print-plate preview |
| `preview/contact_sheet.png`, `preview/renders/` | Renders |
| `checks/` | Raw data: insertion sweep, Seeed comparison, slicing, STL export checks |

![Renders](preview/contact_sheet.png)

## Credits and license

- Derived from [TheRobotStudio SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100) (Apache-2.0): `Wrist_Roll_Follower_SO101` and `Wrist_Roll_D405_Holder`. [NOTICE](NOTICE) lists the upstream files and the changes.
- The servo-pocket clearance follows Seeed Studio's tuned SO-101 part, measured face by face from the STL on the Seeed Studio wiki. No Seeed Studio files are included.
- The HTML viewers embed [three.js](https://threejs.org) r149 under the MIT License ([LICENSES/three.js-MIT.txt](LICENSES/three.js-MIT.txt)).
- This project is licensed under the [Apache License 2.0](LICENSE).
- Intel and RealSense are trademarks of Intel Corporation. This project is not affiliated with or endorsed by TheRobotStudio, Seeed Studio, Hugging Face or Intel.
