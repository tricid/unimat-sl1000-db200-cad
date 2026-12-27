# Unimat SL1000 / DB200 CAD models

![The Unimat SL1000 model with the chuck turning](images/unimat_lathe_running.gif)

**[Turn the whole lathe around in 3D](assemblies/unimat_lathe.stl)**

CAD models of the stock Emco Unimat SL1000 (also sold as the DB200 and Unimat-SL) and its factory accessories. They come as one file per part, plus assemblies that put the parts together.

This is my own hobby project. It isn't connected with or endorsed by Emco.

## Start here

| To see | Open |
|---|---|
| The whole lathe | `assemblies/unimat_lathe` |
| The headstock on the vertical column, for milling | `assemblies/unimat_milling_setup` |
| One part | its file under `parts/` |
| An attachment | its folder under `accessories/` |

Every model comes as three files:

- **`.stl`** is for a quick look. Click one here on GitHub and turn it around in your browser, or [try one on this page](#try-one-here). It also works for 3D printing.
- **`.step`** is the accurate one to work from. It opens in almost any CAD program (FreeCAD, Fusion, SolidWorks, Onshape and so on).
- **`.sc`** is the editable [SolidCraft](#opening-the-sc-files) original, with named sizes and notes on where each size came from.

All sizes are in millimeters.

## How these models were made

I reverse engineered these from my own Unimat lathes and accessories. I 3D scanned the parts to capture their shape, then verified key dimensions by hand with micrometers and calipers. Where Emco published a dimension, I compared against that too.

No single source was trusted on its own. Scans are great for shape but can be a few tenths of a millimeter off, especially on shiny parts, so I checked them against careful hand measurements and published figures wherever I could. Most castings follow the scans to within about 0.1 mm. Surfaces that should be flat, square or in line are modeled that way, even where a decades-old casting is a little off.

A few details couldn't be measured, and one accessory, the power feed, was drawn from published drawings instead of a real part. Those are listed under [How accurate it is](#how-accurate-it-is), so check them before you make a replacement part.

## Folders

```
assemblies/              the lathe and the milling setup, built from the parts below
parts/
  bed/                   base casting, bed bars, leadscrew
  headstock/             casting, feed lever and pinion
  spindle/               everything inside the headstock
  motor-and-drive/       motor, bracket, pulleys, belts
  cross-slide/           saddle, table, toolpost
  tailstock/
  handwheel/             one handwheel, used in three places
  three-jaw-chuck/       with its own small assembly
  drill-chuck/           with its own small assembly
  name-plate/
  vertical-column/       the milling column
accessories/             one folder per attachment, named by catalog number
```

## Parts

<!-- parts -->
Click a picture to see every part in that group.

<table>
<tr>
<td align="center" width="25%"><a href="parts/bed"><img src="parts/bed/unimat_base.png" width="200" alt="Bed"></a><br><sub>Bed</sub></td>
<td align="center" width="25%"><a href="parts/headstock"><img src="parts/headstock/unimat_headstock.png" width="200" alt="Headstock"></a><br><sub>Headstock</sub></td>
<td align="center" width="25%"><a href="parts/spindle"><img src="parts/spindle/spindle.png" width="200" alt="Spindle"></a><br><sub>Spindle</sub></td>
<td align="center" width="25%"><a href="parts/motor-and-drive"><img src="parts/motor-and-drive/round_motor_body.png" width="200" alt="Motor and drive"></a><br><sub>Motor and drive</sub></td>
</tr>
<tr>
<td align="center" width="25%"><a href="parts/cross-slide"><img src="parts/cross-slide/saddle.png" width="200" alt="Cross slide"></a><br><sub>Cross slide</sub></td>
<td align="center" width="25%"><a href="parts/tailstock"><img src="parts/tailstock/tailstock_casting.png" width="200" alt="Tailstock"></a><br><sub>Tailstock</sub></td>
<td align="center" width="25%"><a href="parts/handwheel"><img src="parts/handwheel/handwheel.png" width="200" alt="Handwheels"></a><br><sub>Handwheels</sub></td>
<td align="center" width="25%"><a href="parts/three-jaw-chuck"><img src="parts/three-jaw-chuck/chuck_assembly.png" width="200" alt="Three-jaw chuck"></a><br><sub>Three-jaw chuck</sub></td>
</tr>
<tr>
<td align="center" width="25%"><a href="parts/drill-chuck"><img src="parts/drill-chuck/drill_chuck_assembly.png" width="200" alt="Drill chuck"></a><br><sub>Drill chuck</sub></td>
<td align="center" width="25%"><a href="parts/name-plate"><img src="parts/name-plate/unimat_nameplate.png" width="200" alt="Name plates"></a><br><sub>Name plates</sub></td>
<td align="center" width="25%"><a href="parts/vertical-column"><img src="parts/vertical-column/vertical_column.png" width="200" alt="Milling column"></a><br><sub>Milling column</sub></td>
</tr>
</table>
<!-- /parts -->

**Qty** is how many the assembled lathe uses.

### `parts/bed`

| File | Part | Qty |
|---|---|---|
| unimat_base | Base casting | 1 |
| unimat_bed_bar | Bed bar, 12 mm | 2 |
| bed_bar_screw | Bed bar screw, M5 x 25 | 4 |
| bed_bar_nut | Bed bar nut, M5 | 4 |
| leadscrew | Leadscrew, M8 x 1 left-hand | 1 |
| headstock_clamp_screw | Clamps the headstock post in the base, M12 x 1 | 1 |
| alignment_pin | Sets the headstock square to the bed | 1 |
| alignment_pin_nut | Cap nut on the alignment pin, M4 | 1 |

### `parts/headstock`

| File | Part | Qty |
|---|---|---|
| unimat_headstock | Headstock casting with its post | 1 |
| pinion | Feed pinion, module 1, 10 teeth | 1 |
| pinion_lever | Feed lever | 1 |
| lever_ball | Ball on the feed lever | 1 |
| bore_clamp_screw | M6 x 30 socket screw. Two clamp the headstock bore, one holds the tailstock clamp plate | 3 |
| sleeve_guide_screw | M6 x 8 dog point screw. One guides the spindle sleeve, one the tailstock ram | 2 |
| nameplate_rivet | Name plate rivet | 2 |

### `parts/spindle`

| File | Part | Qty |
|---|---|---|
| spindle | Spindle, M12 x 1 nose | 1 |
| sleeve | Spindle sleeve with rack, 35 mm | 1 |
| bearing_e13 | Bearing E13, 13 x 30 x 7 | 2 |
| bearing_spacer | Spacer tube between the bearings | 1 |
| bearing_cup_spring | Cup spring that preloads the bearings | 2 |
| nose_washer | Washer behind the spindle nose | 1 |
| spindle_nut | Spindle nut, M12 x 1 | 1 |
| spindle_pulley | Three-step pulley, 65 / 75 / 85 mm | 1 |
| return_spring | Sleeve return spring. Set `spring_length` to switch between loose and installed | 1 |
| return_spring_cup | Cup under the return spring | 1 |
| spindle_center | Center for the headstock or tailstock. The tailstock one is hidden in the assembly because the drill chuck is fitted | 2 |

### `parts/motor-and-drive`

The motor is the older round type, modeled from the outside only.

| File | Part | Qty |
|---|---|---|
| motor_bracket | Standard bracket with one idler | 1 |
| round_motor_body | Motor | 1 |
| motor_shaft | Motor shaft | 1 |
| motor_cross_pin | Pin that drives the motor pulley | 1 |
| motor_pulley | Three-step pulley, 18 / 30 / 42 mm | 1 |
| motor_pulley_screw | M4 x 8 | 1 |
| motor_pulley_washer | Washer under that screw | 1 |
| motor_mount_screw | M5 x 15 countersunk | 2 |
| motor_brush_cap | Brush cap | 2 |
| motor_cable_grommet | Cable grommet | 1 |
| sleeve_clamp_screw | Clamps the bracket to the sleeve, M6 x 25 | 1 |
| direct_belt | Belt straight from motor to spindle, 1100 rpm | 1 |

These are for the slowest standard speed, 365 rpm. They are in the lathe assembly but hidden. Show them and hide `direct_belt` to see that setup.

| File | Part | Qty |
|---|---|---|
| motor_belt | Belt, motor to idler | 1 |
| spindle_belt | Belt, idler to spindle | 1 |
| idler_pulley | Three-step idler pulley | 1 |
| idler_bearing | Bearing, 6 x 19 x 6 | 2 |
| idler_bolt | Idler shaft bolt, M6 | 1 |
| idler_nut | Nut, M6 | 1 |
| idler_washer | Washer | 2 |
| idler_cover_disc | Cover disc | 1 |
| idler_clamp_screw | M6 x 20 | 1 |

### `parts/cross-slide`

| File | Part | Qty |
|---|---|---|
| saddle | Saddle casting | 1 |
| saddle_lock_screw | M6 x 20 socket screw. One locks the saddle, one clamps the tailstock ram | 2 |
| cross_slide_bar | Cross-slide bar, 8 mm | 2 |
| bar_grub_screw | Holds a cross-slide bar, M4 x 10 | 2 |
| cross_slide_table | Table with T-slot | 1 |
| table_lock_screw | M6 x 12 | 1 |
| cross_feed_screw | Cross-feed screw, M8 x 1 left-hand | 1 |
| toolpost | Toolpost | 1 |
| toolpost_t_bolt | One-piece T-bolt, M6, 52 long. Its square plate sits in the table slot | 1 |
| toolpost_washer | Washer, 14 x 1.5 | 1 |
| toolpost_nut | M6 hex nut | 1 |
| toolpost_screw | M6 x 30. The factory list shows this screw and a separate T-nut (not modeled) instead of the T-bolt, washer and nut | 0 |
| tool_clamp_screw | M6 x 16 | 2 |

### `parts/tailstock`

| File | Part | Qty |
|---|---|---|
| tailstock_casting | Tailstock casting | 1 |
| tailstock_clamp_plate | Clamps the tailstock to the bed bars | 1 |
| tailstock_clamp_washer | Washer under the clamp plate screw | 1 |
| tailstock_ram | Ram, M12 x 1 nose | 1 |
| tailstock_drive_screw | Drive screw, M8 x 1 left-hand | 1 |
| tailstock_bushing | Bushing that holds the drive screw | 1 |
| bushing_grub_screw | M6 x 6 | 1 |

### `parts/handwheel`

| File | Part | Qty |
|---|---|---|
| handwheel | Handwheel. Used on the leadscrew, cross slide and tailstock | 3 |
| crank_handle | Crank handle | 3 |
| dome_nut | Dome nut, M5 | 3 |

### `parts/three-jaw-chuck`

Open `chuck_assembly` to see it put together.

| File | Part | Qty |
|---|---|---|
| chuck_body | Body | 1 |
| chuck_scroll | Scroll | 1 |
| chuck_flange | Mounting flange, M12 x 1 | 1 |
| chuck_jaw_1, chuck_jaw_2, chuck_jaw_3 | Jaws. Each one is different | 1 each |
| chuck_screw | M4 x 25 | 3 |
| snap_ring | Snap ring, 30 x 1.5 | 1 |
| disc_spring | Disc spring | 1 |
| tommy_bar | Tommy bar. Not in the assembly; the chuck needs two | 0 |

### `parts/drill-chuck`

Open `drill_chuck_assembly` to see it put together. It fits the tailstock ram or the spindle.

| File | Part | Qty |
|---|---|---|
| drill_chuck_body | Body | 1 |
| drill_chuck_sleeve | Sleeve | 1 |
| drill_chuck_nut_half_1, drill_chuck_nut_half_2 | The two halves of the split nut | 1 each |
| drill_chuck_jaw_1, drill_chuck_jaw_2, drill_chuck_jaw_3 | Jaws. Each one is different | 1 each |

### `parts/name-plate`

| File | Part | Qty |
|---|---|---|
| unimat_nameplate | UNIMAT-SL plate, model DB 200 | 1 |
| unimat_nameplate_SL1000 | The same plate, model SL 1000 | 0 |
| nameplate_blank | Plain plate, no lettering | 0 |

### `parts/vertical-column`

Used in `assemblies/unimat_milling_setup`, not on the lathe. That assembly shows the base, column and headstock, without the motor, slides or tailstock.

| File | Part | Qty |
|---|---|---|
| vertical_column | Column, 25 mm | 1 |
| column_adaptor | Holds the headstock on the column | 1 |
| column_clamp_screw | M6 x 20 | 1 |
| adaptor_clamp_screw | M12 x 1 | 1 |

## Accessories

Folders start with the 1969 US catalog number, where there is one. Click a picture to open its 3D view.

<table>
<tr>
<td align="center" width="25%"><a href="accessories/1060-jointer/jointer_assembly.stl"><img src="accessories/1060-jointer/jointer_assembly.png" width="200" alt="Jointer"></a><br><sub>Jointer</sub></td>
<td align="center" width="25%"><a href="accessories/1080-jigsaw/jigsaw_assembly.stl"><img src="accessories/1080-jigsaw/jigsaw_assembly.png" width="200" alt="Jigsaw"></a><br><sub>Jigsaw</sub></td>
<td align="center" width="25%"><a href="accessories/1115-grinding-wheel-guard/guard_assembly.stl"><img src="accessories/1115-grinding-wheel-guard/guard_assembly.png" width="200" alt="Grinding wheel guard"></a><br><sub>Grinding wheel guard</sub></td>
<td align="center" width="25%"><a href="accessories/1210-milling-table/milling_table.stl"><img src="accessories/1210-milling-table/milling_table.png" width="200" alt="Milling table"></a><br><sub>Milling table</sub></td>
</tr>
<tr>
<td align="center" width="25%"><a href="accessories/1240-circular-saw/saw_assembly.stl"><img src="accessories/1240-circular-saw/saw_assembly.png" width="200" alt="Circular saw"></a><br><sub>Circular saw</sub></td>
<td align="center" width="25%"><a href="accessories/1280-slow-speed-bracket/motor_bracket_two_idler.stl"><img src="accessories/1280-slow-speed-bracket/motor_bracket_two_idler.png" width="200" alt="Slow speed bracket"></a><br><sub>Slow speed bracket</sub></td>
<td align="center" width="25%"><a href="accessories/1290-power-feed/power_feed_assembly.stl"><img src="accessories/1290-power-feed/power_feed_assembly.png" width="200" alt="Power feed"></a><br><sub>Power feed</sub></td>
<td align="center" width="25%"><a href="accessories/1311-raising-block/raising_block.stl"><img src="accessories/1311-raising-block/raising_block.png" width="200" alt="Raising block"></a><br><sub>Raising block</sub></td>
</tr>
<tr>
<td align="center" width="25%"><a href="accessories/grinding-wheel-arbor/arbor_assembly.stl"><img src="accessories/grinding-wheel-arbor/arbor_assembly.png" width="200" alt="Grinding wheel arbor"></a><br><sub>Grinding wheel arbor</sub></td>
<td align="center" width="25%"><a href="accessories/1210-milling-table/milling_clamp_assembly.stl"><img src="accessories/1210-milling-table/milling_clamp_assembly.png" width="200" alt="Milling table clamp"></a><br><sub>Milling table clamp</sub></td>
<td align="center" width="25%"><a href="accessories/lathe-dog/lathe_dog_assembly.stl"><img src="accessories/lathe-dog/lathe_dog_assembly.png" width="200" alt="Lathe dog"></a><br><sub>Lathe dog</sub></td>
</tr>
</table>

| Folder | What it is | Modeled |
|---|---|---|
| `1060-jointer` | Jointer (Moulding Spindle). It works as a small shaper on the vertical column | Table, fence, cutter, screws, washers and badge |
| `1080-jigsaw` | Jigsaw (Fret and Sabre Saw) | Everything except the blade |
| `1115-grinding-wheel-guard` | Guard for grinding wheels up to 2-1/2 in. It clamps on the end of the spindle sleeve | Guard, plus a stand-in clamp screw |
| `1210-milling-table` | Milling table with three T-slots, and its hold-down clamp | Table and clamp with its screw. The bolt, washer and nut in the clamp assembly are the toolpost's, as stand-ins |
| `1240-circular-saw` | Circular saw attachment, with a rip fence and guard | Whole attachment except the blade |
| `1280-slow-speed-bracket` | Motor bracket with two idlers | Bracket only, no belts |
| `1290-power-feed` | Power feed (automatic feed) | Whole attachment. **Not measured from a real one**, except the spindle nut. See [How accurate it is](#how-accurate-it-is) |
| `1311-raising-block` | Raising block that goes between the base and the headstock to lift the spindle 20 mm | Whole part |
| `grinding-wheel-arbor` | Holds a grinding wheel on the spindle nose (factory parts 40, 41 and 42) | Body, clamp washer and hollow screw |
| `lathe-dog` | Lathe dog, for turning between centers. It came with the lathe | Dog and its screw |

| Folder | Files |
|---|---|
| `1060-jointer` | jointer_assembly (open this to see it put together), jointer_table, jointer_fence, jointer_cutter, jointer_fence_screw (2), jointer_clamp_screw, jointer_washer (2), jointer_badge |
| `1080-jigsaw` | jigsaw_assembly (open this to see it put together), jigsaw_table, jigsaw_table_crosshatch (the same table with the cast cross-hatch pattern drawn), jigsaw_bow, jigsaw_guide_rod, jigsaw_guide_sleeve, jigsaw_brass_guide, jigsaw_clamp_plate, jigsaw_bracket, jigsaw_saw_bar, jigsaw_clamp_block, jigsaw_connecting_rod, jigsaw_eccentric, jigsaw_bearing_6000, jigsaw_snap_ring_26, jigsaw_pin_6x22, jigsaw_pin_4x60, jigsaw_screw_m6x10, jigsaw_screw_m6x20 (2), jigsaw_screw_m6x25 (5), jigsaw_screw_m6x30 |
| `1115-grinding-wheel-guard` | guard_assembly (open this to see it put together), grinding_wheel_guard, guard_clamp_screw |
| `1210-milling-table` | milling_table, milling_clamp_assembly (open this to see the clamp put together), milling_clamp. It also uses jigsaw_screw_m6x20 and the toolpost's T-bolt, washer and nut |
| `1240-circular-saw` | saw_assembly (open this to see it put together), saw_table, saw_table_crosshatch (the same table with the cast cross-hatch pattern drawn), saw_fence, saw_fence_screw, saw_guard, saw_guard_strip, saw_guard_pin, saw_arbor, saw_arbor_screw, saw_bracket, saw_t_nut (2). It also uses the grinding wheel arbor's washer and a few of the lathe's screws and nuts, and jigsaw_pin_4x60 locks the arbor on the spindle |
| `1280-slow-speed-bracket` | motor_bracket_two_idler |
| `1290-power-feed` | power_feed_assembly (open this to see it put together), power_feed_nut, feed_base_plate_left, feed_base_plate_right, feed_bearing_block (2), feed_bushing (2), feed_oiler (2), feed_shaft, feed_shaft_pin (2), feed_pulley, feed_belt, feed_worm, feed_worm_wheel_shaft, feed_pinion_gear, feed_swing_arm, feed_arm_spring, feed_disc_spring, feed_cam_stud, feed_cam_lever, feed_ball_knob, feed_handwheel_toothed, feed_ring_8, feed_ring_14, feed_roll_pin (2), feed_screw_m4x8 (2), feed_screw_m6x16 (2), feed_washer_m4 (2) |
| `1311-raising-block` | raising_block |
| `grinding-wheel-arbor` | arbor_assembly (open this to see it put together), arbor_body, arbor_washer, arbor_screw |
| `lathe-dog` | lathe_dog_assembly (open this to see it put together), lathe_dog, lathe_dog_screw |

`power_feed_assembly` uses the same zero point as `unimat_lathe`, so it lines up without moving. It also uses four of the lathe's `saddle_lock_screw`, and its `dome_nut` and `crank_handle`. On the lathe it replaces the leadscrew handwheel, and `power_feed_nut` replaces the plain spindle nut.

To add an accessory, make a folder named `number-name`, such as `1040-steady-rest`. Put each part in it as `.sc`, `.step` and `.stl`, plus a `name_assembly` file if it has more than one part, and add a row to the table above.

## Replacement parts

Off-the-shelf parts that may stand in for originals. I haven't tested all of these, so treat them as leads and measure your own part before buying.

| Replaces | Part | Where |
|---|---|---|
| Quill feed pinion (`parts/headstock/pinion`), the teeth only | Kozelo spur pinion gear, module 1, 10 teeth, 5 mm bore, 20 mm long, stainless steel, set screw, pack of 2 | [Amazon B0CZ8T6TVF](https://www.amazon.com/clp/B0CZ8T6TVF) |

**Quill feed pinion:** the module and tooth count match the original. I haven't tried it yet.

| | Original | This gear |
|---|---|---|
| Module | 1 | 1 |
| Teeth | 10 | 10 |
| Diameter over the teeth | 12.0 mm | Not listed, measure it |
| Length | 60 mm in one piece, about 34 mm toothed | 20 mm |
| Bore | None | 5 mm |

It replaces only the gear. You still have to make the rest of the handle: a 5 mm shaft to carry the gear and the feed lever. Check that the gear, its plain collar and the set screw turn freely in the headstock's 12.1 mm pinion hole.

To add a part, put a row in the first table and say whether it has been tried.

## Opening the .sc files

- Keep the folder layout. The assemblies find their parts by relative path, such as `../parts/bed/unimat_base.sc`.
- After changing a part, open the assembly and run Update Links to bring the change in.
- The lathe assembly moves. The headstock swivels, the spindle and chuck turn, the slides travel and the tailstock ram advances.

## How accurate it is

**Fully checked** means every size comes from a real part, a figure Emco published, or a standard size, with nothing estimated or hidden. **Not fully checked** doesn't mean the part is wrong. It means at least one detail couldn't be measured, and most of those are small.

| | Fully checked | Not fully checked, and what's left |
|---|---|---|
| **Bed** | Bed bar screws, headstock clamp screw | Base: leadscrew hole, inside of the tailstock-end foot ([#2](https://github.com/tricid/unimat-sl1000-db200-cad/issues/2)), mounting hole spacing ([not confirmed](open_checks.md#base-leadscrew-hole-and-the-inside-of-the-tailstock-end-foot))<br>Bed bars: overall length ([#2](https://github.com/tricid/unimat-sl1000-db200-cad/issues/2))<br>Leadscrew: plain end, two lengths ([#2](https://github.com/tricid/unimat-sl1000-db200-cad/issues/2))<br>Alignment pin and its nut: all of it ([#5](https://github.com/tricid/unimat-sl1000-db200-cad/issues/5)) |
| **Headstock** | Feed pinion, bore clamp screws, guide screw | Casting: seats under the clamp screws ([#5](https://github.com/tricid/unimat-sl1000-db200-cad/issues/5))<br>Feed lever and ball: hidden ends ([#5](https://github.com/tricid/unimat-sl1000-db200-cad/issues/5))<br>Name plate rivets: hidden shank ([#11](https://github.com/tricid/unimat-sl1000-db200-cad/issues/11)) |
| **Spindle** | Center, sleeve, pulley, spindle nut, nose washer, bearing spacer, cup springs, return spring and its cup | Spindle: the hole at each end and in the middle ([#1](https://github.com/tricid/unimat-sl1000-db200-cad/issues/1))<br>Bearings: ball size and count ([#5](https://github.com/tricid/unimat-sl1000-db200-cad/issues/5)) |
| **Motor and drive** | Belts, sleeve clamp screw, motor pulley screw and washer, idler nut | Motor, bracket, brush caps, grommet: lower half, mounting holes ([#6](https://github.com/tricid/unimat-sl1000-db200-cad/issues/6))<br>Motor shaft and pulley: hidden stub, slot depth ([#6](https://github.com/tricid/unimat-sl1000-db200-cad/issues/6))<br>Idler pulley, bearings, bolt, washers, disc, clamp screw: most hidden sizes ([#7](https://github.com/tricid/unimat-sl1000-db200-cad/issues/7)) |
| **Cross slide** | Cross-slide bars, feed screw, all lock and clamp screws | Saddle: parts of the underside ([#3](https://github.com/tricid/unimat-sl1000-db200-cad/issues/3))<br>Table: feed screw thread, top height ([#3](https://github.com/tricid/unimat-sl1000-db200-cad/issues/3))<br>Toolpost, T-bolt, washer, nut: hold-down hole, hidden thread ([#4](https://github.com/tricid/unimat-sl1000-db200-cad/issues/4)) |
| **Tailstock** | Casting, clamp plate and washer, drive screw | Ram and bushing: length, inside thread, notch ([#8](https://github.com/tricid/unimat-sl1000-db200-cad/issues/8))<br>Bushing grub screw: slot size, taken from the standard ([#8](https://github.com/tricid/unimat-sl1000-db200-cad/issues/8)) |
| **Handwheels** | None | Handwheel, crank handle, dome nut: dial lines, knurling, hidden thread ([#9](https://github.com/tricid/unimat-sl1000-db200-cad/issues/9)) |
| **Three-jaw chuck** | Mounting flange, jaws, snap ring, screws | Body, scroll, disc spring, tommy bar: hidden back, spiral, bar length ([#10](https://github.com/tricid/unimat-sl1000-db200-cad/issues/10)) |
| **Drill chuck** | None | All of it: everything inside the sleeve ([#10](https://github.com/tricid/unimat-sl1000-db200-cad/issues/10)) |
| **Name plates** | None | All three: thickness, rivet holes, exact lettering ([#11](https://github.com/tricid/unimat-sl1000-db200-cad/issues/11)) |
| **Milling column** | Both clamp screws | Column and adaptor: center drill hole, hidden chamber ([#12](https://github.com/tricid/unimat-sl1000-db200-cad/issues/12)) |
| **Jointer** | Table, fence, fence screws, badge | Clamp screw, washers, cutter: length, holes, thread depth ([#13](https://github.com/tricid/unimat-sl1000-db200-cad/issues/13)) |
| **Jigsaw** | Bracket, clamp plate, brass guide, connecting rod, saw bar, pins, bearing, screws | Table, bow, guide rod and sleeve, eccentric, clamp block: a few hidden details ([#15](https://github.com/tricid/unimat-sl1000-db200-cad/issues/15)) |
| **Milling table** | Table, except one small blind hole | Clamp: width, edge rounding, screw hole ([details](open_checks.md#lathe-dog-and-milling-table-clamp-a-few-small-details)) |
| **Circular saw** | Bracket | Table, fence, thumbscrew, guard, guard strip and pin, arbor and its screw, T-nut: hidden threads and holes ([#16](https://github.com/tricid/unimat-sl1000-db200-cad/issues/16)) |
| **Raising block** | All of it | Nothing |
| **Grinding wheel guard** | Everything but the screw hole | Clamp screw: the original was missing ([#14](https://github.com/tricid/unimat-sl1000-db200-cad/issues/14)) |
| **Grinding wheel arbor** | None | All three parts: edge roundings, one hidden hole ([#14](https://github.com/tricid/unimat-sl1000-db200-cad/issues/14)) |
| **Slow speed bracket** | None | Bracket: idler bore, slit ([#6](https://github.com/tricid/unimat-sl1000-db200-cad/issues/6)) |
| **Power feed** | Nut | Everything else: drawn from Emco's drawing ([#17](https://github.com/tricid/unimat-sl1000-db200-cad/issues/17)) |
| **Lathe dog** | None | Dog and its screw: threaded hole, screw tip ([details](open_checks.md#lathe-dog-and-milling-table-clamp-a-few-small-details)) |

The numbers link to the [issue](https://github.com/tricid/unimat-sl1000-db200-cad/issues) for each check. They are all on the [open checks](open_checks.md) page too, with the size in the model, what I know so far, and what to measure. If you have one of these parts apart, a reading in its issue helps a lot. The notes on each size inside the `.sc` files say where it came from, and guesses are marked ESTIMATE or NOT MEASURED.

### Where my parts differ from the manuals

- **Milling column:** the 1969 catalog and 1971 manual say 12 in long. Mine measures about 11 1/8 in and scans at 283 mm, so the model is 283 mm. Another owner's is 285 mm.
- **Handwheel dome nuts:** the 1976 manual calls for a 9 mm wrench. All of mine are 8 mm, and so is the model.
- **Raising block:** the manual says 3/4 in (19 mm). Mine is 20.0 mm thick.

### Made simple on purpose

- **Threads:** most are plain cylinders, so screws overlap their threaded holes slightly. Cut threads are on the leadscrew, cross-feed screw and tailstock drive screw, the saddle, table and ram they run in, the nose of the ram, the grinding wheel arbor, and inside the drill chuck.
- **Motor:** only the outside is modeled. It's the older round type.
- **Bent and worn castings:** faces and holes that are meant to be flat, square or in line are modeled that way. The jigsaw bow leans slightly on the real one, and the grinding wheel guard's cup sits about 0.2 mm off center.
- **Raising block:** take the headstock alignment pin out to fit it, because the block has no hole for the pin.
- **Power feed:** the shaft sits about 0.5 mm lower than Emco drew it, so that it clears the saddle.
- **Grinding wheel arbor:** the assembly leaves a 6.35 mm gap for the wheel.

Lathes differ too. Mine has the older round motor, but not the early cast-iron bed, which used some different screws.

## Sources

My own scans and measurements come first. These filled the gaps and served as checks:

- Emco Unimat SL manual and exploded parts view
- Sears Multi Purpose Precision Lathe manual, 1971
- American Edelstaal accessory catalog, 1969, for the accessory numbers
- Drawings and sketches shared by other Unimat owners
- Standard sizes for screws, bearings, springs and snap rings

None of those documents are included here. Emco and Unimat are names of their owners.

## License

[CC0 1.0](LICENSE): use, change, share or sell these models however you like, with no credit needed.

This covers only my own work in these models. It does not cover Emco's names, logos or designs.

## Try one here

This is the headstock body, the casting that holds the spindle. Drag it to turn it around. It's a simplified copy so the page loads quickly. The [full model](parts/headstock/unimat_headstock.stl) has smoother curves.

```stl
solid headstock
facet normal 0.25 0.97 0.08
outer loop
vertex 26.19 28.63 8.89
vertex 25.29 27.09 29.6
vertex 26.23 26.86 29.46
endloop
endfacet
facet normal 0.31 0.95 0.08
outer loop
vertex 27.4 28.29 8.27
vertex 26.19 28.63 8.89
vertex 26.23 26.86 29.46
endloop
endfacet
facet normal 0.54 0.84 0.09
outer loop
vertex 27.4 28.29 8.27
vertex 26.23 26.86 29.46
vertex 27.01 26.27 30.28
endloop
endfacet
facet normal 0.64 0.76 0.08
outer loop
vertex 28.27 28.01 4.04
vertex 27.4 28.29 8.27
vertex 27.01 26.27 30.28
endloop
endfacet
facet normal 0.53 0.85 0.05
outer loop
vertex 28.27 28.01 4.04
vertex 26.73 28.96 4.15
vertex 27.4 28.29 8.27
endloop
endfacet
facet normal 0.8 0.59 0.08
outer loop
vertex 28.27 28.01 4.04
vertex 27.01 26.27 30.28
vertex 27.78 25.29 29.79
endloop
endfacet
facet normal 0.84 0.53 0.07
outer loop
vertex 28.8 27.16 4.15
vertex 28.27 28.01 4.04
vertex 27.78 25.29 29.79
endloop
endfacet
facet normal 0.97 0.22 0.05
outer loop
vertex 29.03 26.13 4.19
vertex 28.8 27.16 4.15
vertex 27.78 25.29 29.79
endloop
endfacet
facet normal 0.97 0.22 0.05
outer loop
vertex 29.03 26.13 4.19
vertex 27.78 25.29 29.79
vertex 28.01 24.31 29.56
endloop
endfacet
facet normal 0.27 -0.96 0.06
outer loop
vertex 25.32 -40.22 51.15
vertex 25.16 -41.43 33.3
vertex 26.15 -41.15 33.3
endloop
endfacet
facet normal 0.22 -0.97 0.06
outer loop
vertex 25.32 -40.22 51.15
vertex 24.32 -40.42 51.61
vertex 25.16 -41.43 33.3
endloop
endfacet
facet normal 0.57 -0.82 0.07
outer loop
vertex 25.94 -39.75 52.06
vertex 26.15 -41.15 33.3
vertex 26.99 -40.56 33.3
endloop
endfacet
facet normal 0.54 -0.84 0.07
outer loop
vertex 25.94 -39.75 52.06
vertex 25.32 -40.22 51.15
vertex 26.15 -41.15 33.3
endloop
endfacet
facet normal 0.68 -0.73 0.07
outer loop
vertex 26.5 -39.32 51.15
vertex 25.94 -39.75 52.06
vertex 26.99 -40.56 33.3
endloop
endfacet
facet normal 0.81 -0.58 0.06
outer loop
vertex 26.5 -39.32 51.15
vertex 26.99 -40.56 33.3
vertex 27.57 -39.74 33.3
endloop
endfacet
facet normal 0.88 -0.47 0.06
outer loop
vertex 26.93 -38.39 52.09
vertex 26.5 -39.32 51.15
vertex 27.57 -39.74 33.3
endloop
endfacet
facet normal 0.96 -0.28 0.05
outer loop
vertex 26.93 -38.39 52.09
vertex 27.57 -39.74 33.3
vertex 27.86 -38.76 33.3
endloop
endfacet
facet normal 0.97 -0.22 0.05
outer loop
vertex 27.14 -37.64 51.36
vertex 26.93 -38.39 52.09
vertex 27.86 -38.76 33.3
endloop
endfacet
facet normal 0.2 0 -0.98
outer loop
vertex 26.46 -38.09 1.23
vertex 26.01 12 1.18
vertex 27.19 12 1.42
endloop
endfacet
facet normal 0.23 0 -0.97
outer loop
vertex 27.04 -37.39 1.37
vertex 26.46 -38.09 1.23
vertex 27.19 12 1.42
endloop
endfacet
facet normal 0.53 0 -0.85
outer loop
vertex 27.71 -37.41 1.71
vertex 27.19 12 1.42
vertex 28.02 12 1.94
endloop
endfacet
facet normal 0.45 0 -0.89
outer loop
vertex 27.71 -37.41 1.71
vertex 27.04 -37.39 1.37
vertex 27.19 12 1.42
endloop
endfacet
facet normal 0.76 0 -0.65
outer loop
vertex 28.38 -37.37 2.33
vertex 28.02 12 1.94
vertex 28.52 12 2.53
endloop
endfacet
facet normal 0.68 0 -0.73
outer loop
vertex 28.38 -37.37 2.33
vertex 27.71 -37.41 1.71
vertex 28.02 12 1.94
endloop
endfacet
facet normal 0.89 0 -0.46
outer loop
vertex 28.86 -38.44 3.18
vertex 28.52 12 2.53
vertex 28.87 12 3.21
endloop
endfacet
facet normal 0.87 0 -0.49
outer loop
vertex 28.86 -38.44 3.18
vertex 28.38 -37.37 2.33
vertex 28.52 12 2.53
endloop
endfacet
facet normal 0.98 0 -0.2
outer loop
vertex 29.04 -37.49 4.04
vertex 28.87 12 3.21
vertex 29.01 12 3.9
endloop
endfacet
facet normal 0.98 0 -0.2
outer loop
vertex 29.04 -37.49 4.04
vertex 28.86 -38.44 3.18
vertex 28.87 12 3.21
endloop
endfacet
facet normal 1 0 -0.09
outer loop
vertex 29.04 -37.49 4.04
vertex 29.01 12 3.9
vertex 29.03 26.13 4.19
endloop
endfacet
facet normal 0.66 -0.42 -0.62
outer loop
vertex 26.02 -39.18 1.5
vertex 26.46 -38.09 1.23
vertex 27.04 -37.39 1.37
endloop
endfacet
facet normal 0.34 -0.93 -0.17
outer loop
vertex 27.48 -42.48 6.98
vertex 26.22 -42.9 6.78
vertex 25.94 -42.79 5.61
endloop
endfacet
facet normal 0.32 -0.4 -0.86
outer loop
vertex 27.98 -39.46 2.36
vertex 26.01 -40.29 2.01
vertex 26.02 -39.18 1.5
endloop
endfacet
facet normal 0.44 -0.22 -0.87
outer loop
vertex 27.98 -39.46 2.36
vertex 27.04 -37.39 1.37
vertex 27.71 -37.41 1.71
endloop
endfacet
facet normal 0.68 -0.14 -0.72
outer loop
vertex 27.98 -39.46 2.36
vertex 27.71 -37.41 1.71
vertex 28.38 -37.37 2.33
endloop
endfacet
facet normal 0.35 -0.27 -0.9
outer loop
vertex 27.98 -39.46 2.36
vertex 26.02 -39.18 1.5
vertex 27.04 -37.39 1.37
endloop
endfacet
facet normal 0.32 -0.61 -0.73
outer loop
vertex 27.84 -40.97 3.39
vertex 26 -41.48 3
vertex 26.01 -40.29 2.01
endloop
endfacet
facet normal 0.33 -0.79 -0.52
outer loop
vertex 27.84 -40.97 3.39
vertex 25.98 -42.35 4.29
vertex 26 -41.48 3
endloop
endfacet
facet normal 0.36 -0.55 -0.75
outer loop
vertex 27.84 -40.97 3.39
vertex 26.01 -40.29 2.01
vertex 27.98 -39.46 2.36
endloop
endfacet
facet normal 0.3 -0.91 -0.29
outer loop
vertex 27.78 -42 5.08
vertex 25.94 -42.79 5.61
vertex 25.98 -42.35 4.29
endloop
endfacet
facet normal 0.34 -0.92 -0.18
outer loop
vertex 27.78 -42 5.08
vertex 27.48 -42.48 6.98
vertex 25.94 -42.79 5.61
endloop
endfacet
facet normal 0.69 -0.72 -0.07
outer loop
vertex 27.78 -42 5.08
vertex 28.41 -41.58 6.97
vertex 27.48 -42.48 6.98
endloop
endfacet
facet normal 0.36 -0.8 -0.48
outer loop
vertex 27.78 -42 5.08
vertex 25.98 -42.35 4.29
vertex 27.84 -40.97 3.39
endloop
endfacet
facet normal 0.76 -0.16 -0.63
outer loop
vertex 28.86 -38.44 3.18
vertex 27.98 -39.46 2.36
vertex 28.38 -37.37 2.33
endloop
endfacet
facet normal 0.82 -0.36 -0.44
outer loop
vertex 28.67 -40.87 4.79
vertex 27.98 -39.46 2.36
vertex 28.86 -38.44 3.18
endloop
endfacet
facet normal 0.81 -0.38 -0.45
outer loop
vertex 28.67 -40.87 4.79
vertex 27.84 -40.97 3.39
vertex 27.98 -39.46 2.36
endloop
endfacet
facet normal 0.99 -0.1 -0.09
outer loop
vertex 28.86 -38.44 3.18
vertex 29.04 -37.49 4.04
vertex 28.97 -39.72 5.83
endloop
endfacet
facet normal 0.98 -0.15 -0.11
outer loop
vertex 28.67 -40.87 4.79
vertex 28.86 -38.44 3.18
vertex 28.97 -39.72 5.83
endloop
endfacet
facet normal 0.69 -0.63 -0.36
outer loop
vertex 28.67 -40.87 4.79
vertex 27.78 -42 5.08
vertex 27.84 -40.97 3.39
endloop
endfacet
facet normal 0.77 -0.63 -0.11
outer loop
vertex 28.67 -40.87 4.79
vertex 28.41 -41.58 6.97
vertex 27.78 -42 5.08
endloop
endfacet
facet normal 0.98 -0.22 -0.04
outer loop
vertex 28.67 -40.87 4.79
vertex 28.97 -39.72 5.83
vertex 28.82 -40.65 7.13
endloop
endfacet
facet normal 0.92 -0.4 -0.02
outer loop
vertex 28.67 -40.87 4.79
vertex 28.82 -40.65 7.13
vertex 28.41 -41.58 6.97
endloop
endfacet
facet normal 0.3 -0.18 0.94
outer loop
vertex 24.71 -38.62 53.77
vertex 25.43 -37.68 53.72
vertex 24.5 -37.93 53.97
endloop
endfacet
facet normal 0.32 -0.9 0.31
outer loop
vertex 24.67 -39.92 52.71
vertex 24.32 -40.42 51.61
vertex 25.32 -40.22 51.15
endloop
endfacet
facet normal 0.21 -0.62 0.76
outer loop
vertex 24.67 -39.92 52.71
vertex 24.71 -38.62 53.77
vertex 24.11 -39.33 53.35
endloop
endfacet
facet normal 0.27 -0.92 0.29
outer loop
vertex 24.67 -39.92 52.71
vertex 25.32 -40.22 51.15
vertex 25.94 -39.75 52.06
endloop
endfacet
facet normal 0.66 -0.5 0.56
outer loop
vertex 26.93 -38.39 52.09
vertex 26.28 -38.14 53.08
vertex 25.94 -39.75 52.06
endloop
endfacet
facet normal 0.79 -0.58 0.21
outer loop
vertex 26.93 -38.39 52.09
vertex 25.94 -39.75 52.06
vertex 26.5 -39.32 51.15
endloop
endfacet
facet normal 0.43 -0.58 0.69
outer loop
vertex 24.71 -38.62 53.77
vertex 24.67 -39.92 52.71
vertex 25.94 -39.75 52.06
endloop
endfacet
facet normal 0.46 -0.31 0.83
outer loop
vertex 24.71 -38.62 53.77
vertex 26.28 -38.14 53.08
vertex 25.43 -37.68 53.72
endloop
endfacet
facet normal 0.47 -0.54 0.7
outer loop
vertex 24.71 -38.62 53.77
vertex 25.94 -39.75 52.06
vertex 26.28 -38.14 53.08
endloop
endfacet
facet normal 0.05 -0.09 0.99
outer loop
vertex 24.5 -37.93 53.97
vertex 24.21 -30.91 54.62
vertex 24.22 -32.34 54.49
endloop
endfacet
facet normal 0.01 -0.09 1
outer loop
vertex 24.3 -4.07 57.09
vertex 24.21 -30.91 54.62
vertex 24.5 -37.93 53.97
endloop
endfacet
facet normal 0.28 -0.09 0.96
outer loop
vertex 25.29 -4.06 56.82
vertex 24.5 -37.93 53.97
vertex 25.43 -37.68 53.72
endloop
endfacet
facet normal 0.26 -0.09 0.96
outer loop
vertex 25.29 -4.06 56.82
vertex 24.3 -4.07 57.09
vertex 24.5 -37.93 53.97
endloop
endfacet
facet normal 0.57 -0.07 0.82
outer loop
vertex 26.08 -3.99 56.29
vertex 25.43 -37.68 53.72
vertex 26.28 -38.14 53.08
endloop
endfacet
facet normal 0.56 -0.07 0.83
outer loop
vertex 26.08 -3.99 56.29
vertex 25.29 -4.06 56.82
vertex 25.43 -37.68 53.72
endloop
endfacet
facet normal 0.83 -0.05 0.56
outer loop
vertex 26.58 -3.93 55.66
vertex 26.28 -38.14 53.08
vertex 26.93 -38.39 52.09
endloop
endfacet
facet normal 0.78 -0.05 0.62
outer loop
vertex 26.58 -3.93 55.66
vertex 26.08 -3.99 56.29
vertex 26.28 -38.14 53.08
endloop
endfacet
facet normal 0.9 -0.04 0.43
outer loop
vertex 26.89 -3.87 55.01
vertex 26.58 -3.93 55.66
vertex 26.93 -38.39 52.09
endloop
endfacet
facet normal 0.97 -0.02 0.26
outer loop
vertex 26.89 -3.87 55.01
vertex 26.93 -38.39 52.09
vertex 27.14 -37.64 51.36
endloop
endfacet
facet normal 0.99 -0.01 0.15
outer loop
vertex 27.02 -2.49 54.26
vertex 26.89 -3.87 55.01
vertex 27.14 -37.64 51.36
endloop
endfacet
facet normal 0.26 0.04 0.96
outer loop
vertex 25.29 -4.06 56.82
vertex 24.02 -2.76 57.11
vertex 24.3 -4.07 57.09
endloop
endfacet
facet normal 0.33 0.12 0.93
outer loop
vertex 24.03 -1.45 56.94
vertex 24.02 -2.76 57.11
vertex 25.29 -4.06 56.82
endloop
endfacet
facet normal 0.89 0.15 0.44
outer loop
vertex 27.02 -2.49 54.26
vertex 26.58 -3.93 55.66
vertex 26.89 -3.87 55.01
endloop
endfacet
facet normal 0.4 0.45 0.8
outer loop
vertex 25.33 2.92 54.33
vertex 24.28 2.5 55.09
vertex 24.05 1.01 56.05
endloop
endfacet
facet normal 0.3 0.25 0.92
outer loop
vertex 25.78 -0.4 56.07
vertex 24.04 -0.19 56.59
vertex 24.03 -1.45 56.94
endloop
endfacet
facet normal 0.31 0.39 0.87
outer loop
vertex 25.78 -0.4 56.07
vertex 24.05 1.01 56.05
vertex 24.04 -0.19 56.59
endloop
endfacet
facet normal 0.37 0.14 0.92
outer loop
vertex 25.78 -0.4 56.07
vertex 24.03 -1.45 56.94
vertex 25.29 -4.06 56.82
endloop
endfacet
facet normal 0.37 0.47 0.8
outer loop
vertex 25.78 -0.4 56.07
vertex 25.33 2.92 54.33
vertex 24.05 1.01 56.05
endloop
endfacet
facet normal 0.54 0.16 0.83
outer loop
vertex 26.62 -0.75 55.29
vertex 25.29 -4.06 56.82
vertex 26.08 -3.99 56.29
endloop
endfacet
facet normal 0.78 0.06 0.62
outer loop
vertex 26.62 -0.75 55.29
vertex 26.08 -3.99 56.29
vertex 26.58 -3.93 55.66
endloop
endfacet
facet normal 0.95 0.03 0.32
outer loop
vertex 26.62 -0.75 55.29
vertex 26.58 -3.93 55.66
vertex 27.02 -2.49 54.26
endloop
endfacet
facet normal 0.69 0.05 0.72
outer loop
vertex 26.62 -0.75 55.29
vertex 25.78 -0.4 56.07
vertex 25.29 -4.06 56.82
endloop
endfacet
facet normal 0.97 0.08 0.22
outer loop
vertex 26.82 1.48 53.69
vertex 27.02 -2.49 54.26
vertex 27.09 1.09 52.62
endloop
endfacet
facet normal 0.4 0.01 0.92
outer loop
vertex 26.82 1.48 53.69
vertex 26.09 2.54 54
vertex 25.33 2.92 54.33
endloop
endfacet
facet normal 0.71 0.37 0.6
outer loop
vertex 26.82 1.48 53.69
vertex 25.78 -0.4 56.07
vertex 26.62 -0.75 55.29
endloop
endfacet
facet normal 0.97 0.08 0.24
outer loop
vertex 26.82 1.48 53.69
vertex 26.62 -0.75 55.29
vertex 27.02 -2.49 54.26
endloop
endfacet
facet normal 0.67 0.41 0.62
outer loop
vertex 26.82 1.48 53.69
vertex 25.33 2.92 54.33
vertex 25.78 -0.4 56.07
endloop
endfacet
facet normal 0.23 0.68 0.69
outer loop
vertex 25.32 26.42 31.17
vertex 24.28 2.5 55.09
vertex 25.33 2.92 54.33
endloop
endfacet
facet normal 0.26 0.68 0.69
outer loop
vertex 26.3 26.03 31.18
vertex 25.32 26.42 31.17
vertex 25.33 2.92 54.33
endloop
endfacet
facet normal 0.55 0.58 0.6
outer loop
vertex 26.3 26.03 31.18
vertex 25.33 2.92 54.33
vertex 26.09 2.54 54
endloop
endfacet
facet normal 0.56 0.57 0.6
outer loop
vertex 27.01 26.27 30.28
vertex 26.3 26.03 31.18
vertex 26.09 2.54 54
endloop
endfacet
facet normal 0.79 0.41 0.45
outer loop
vertex 27.47 25.28 30.55
vertex 26.09 2.54 54
vertex 26.82 1.48 53.69
endloop
endfacet
facet normal 0.72 0.47 0.5
outer loop
vertex 27.47 25.28 30.55
vertex 27.01 26.27 30.28
vertex 26.09 2.54 54
endloop
endfacet
facet normal 0.87 0.33 0.36
outer loop
vertex 27.78 25.29 29.79
vertex 27.47 25.28 30.55
vertex 26.82 1.48 53.69
endloop
endfacet
facet normal 0.97 0.15 0.19
outer loop
vertex 28.01 24.31 29.56
vertex 26.82 1.48 53.69
vertex 27.09 1.09 52.62
endloop
endfacet
facet normal 0.96 0.18 0.21
outer loop
vertex 28.01 24.31 29.56
vertex 27.78 25.29 29.79
vertex 26.82 1.48 53.69
endloop
endfacet
facet normal 0.39 0.85 0.35
outer loop
vertex 25.29 27.09 29.6
vertex 25.01 26.89 30.39
vertex 25.32 26.42 31.17
endloop
endfacet
facet normal 0.34 0.85 0.4
outer loop
vertex 26.23 26.86 29.46
vertex 25.32 26.42 31.17
vertex 26.3 26.03 31.18
endloop
endfacet
facet normal 0.27 0.89 0.37
outer loop
vertex 26.23 26.86 29.46
vertex 25.29 27.09 29.6
vertex 25.32 26.42 31.17
endloop
endfacet
facet normal 0.81 0.47 0.34
outer loop
vertex 27.78 25.29 29.79
vertex 27.01 26.27 30.28
vertex 27.47 25.28 30.55
endloop
endfacet
facet normal 0.23 0.88 0.42
outer loop
vertex 27.01 26.27 30.28
vertex 26.23 26.86 29.46
vertex 26.3 26.03 31.18
endloop
endfacet
facet normal -0.21 0.52 0.83
outer loop
vertex -25.36 2.37 54.85
vertex -24.05 1.01 56.05
vertex -24.07 2.12 55.34
endloop
endfacet
facet normal -0.17 0.61 0.77
outer loop
vertex -25.36 2.37 54.85
vertex -24.07 2.12 55.34
vertex -24.34 3.09 54.51
endloop
endfacet
facet normal -0.65 0.42 0.63
outer loop
vertex -25.58 0.33 55.98
vertex -25.36 2.37 54.85
vertex -26.25 2.4 53.91
endloop
endfacet
facet normal -0.26 0.49 0.83
outer loop
vertex -25.58 0.33 55.98
vertex -24.05 1.01 56.05
vertex -25.36 2.37 54.85
endloop
endfacet
facet normal -0.22 0.4 0.89
outer loop
vertex -25.58 0.33 55.98
vertex -24.04 -0.19 56.59
vertex -24.05 1.01 56.05
endloop
endfacet
facet normal -0.25 0.26 0.93
outer loop
vertex -25.56 -1.61 56.57
vertex -24.03 -1.45 56.94
vertex -24.04 -0.19 56.59
endloop
endfacet
facet normal -0.66 0.21 0.72
outer loop
vertex -25.56 -1.61 56.57
vertex -25.58 0.33 55.98
vertex -26.41 -0.62 55.5
endloop
endfacet
facet normal -0.27 0.28 0.92
outer loop
vertex -25.56 -1.61 56.57
vertex -24.04 -0.19 56.59
vertex -25.58 0.33 55.98
endloop
endfacet
facet normal -0.68 0.04 0.73
outer loop
vertex -25.56 -1.61 56.57
vertex -26.42 -3.97 55.91
vertex -25.68 -4.1 56.6
endloop
endfacet
facet normal -0.52 0.04 0.86
outer loop
vertex -24.75 -2.84 57.11
vertex -25.56 -1.61 56.57
vertex -25.68 -4.1 56.6
endloop
endfacet
facet normal -0.25 0.25 0.94
outer loop
vertex -24.75 -2.84 57.11
vertex -24.03 -1.45 56.94
vertex -25.56 -1.61 56.57
endloop
endfacet
facet normal -0.73 0.34 0.59
outer loop
vertex -26.83 1.19 53.92
vertex -26.41 -0.62 55.5
vertex -25.58 0.33 55.98
endloop
endfacet
facet normal -0.92 0.12 0.38
outer loop
vertex -26.83 1.19 53.92
vertex -27.04 -0.75 54
vertex -26.41 -0.62 55.5
endloop
endfacet
facet normal -0.73 0.35 0.59
outer loop
vertex -26.83 1.19 53.92
vertex -25.58 0.33 55.98
vertex -26.25 2.4 53.91
endloop
endfacet
facet normal -0.75 0.07 0.66
outer loop
vertex -26.86 -2.65 55.2
vertex -25.56 -1.61 56.57
vertex -26.41 -0.62 55.5
endloop
endfacet
facet normal -0.76 0.1 0.65
outer loop
vertex -26.86 -2.65 55.2
vertex -26.42 -3.97 55.91
vertex -25.56 -1.61 56.57
endloop
endfacet
facet normal -0.92 0.15 0.37
outer loop
vertex -26.86 -2.65 55.2
vertex -26.41 -0.62 55.5
vertex -27.04 -0.75 54
endloop
endfacet
facet normal -0.47 0.82 -0.33
outer loop
vertex -28.27 28.01 4.04
vertex -26.72 28.96 4.17
vertex -28.36 27.46 2.81
endloop
endfacet
facet normal -0.85 0.51 -0.16
outer loop
vertex -28.8 27.16 4.15
vertex -28.27 28.01 4.04
vertex -28.36 27.46 2.81
endloop
endfacet
facet normal -0.94 0.21 -0.26
outer loop
vertex -28.8 27.16 4.15
vertex -28.36 27.46 2.81
vertex -29.03 26.18 4.2
endloop
endfacet
facet normal -0.03 -0.09 1
outer loop
vertex -24.53 -38.07 53.95
vertex -24.03 -33.2 54.41
vertex -24.26 -30.95 54.61
endloop
endfacet
facet normal -0.2 -0.09 0.98
outer loop
vertex -24.53 -38.07 53.95
vertex -24.3 -4.07 57.09
vertex -24.75 -2.84 57.11
endloop
endfacet
facet normal -0.01 -0.09 1
outer loop
vertex -24.53 -38.07 53.95
vertex -24.26 -30.95 54.61
vertex -24.3 -4.07 57.09
endloop
endfacet
facet normal -0.39 -0.08 0.92
outer loop
vertex -25.43 -37.68 53.72
vertex -24.75 -2.84 57.11
vertex -25.68 -4.1 56.6
endloop
endfacet
facet normal -0.28 -0.09 0.96
outer loop
vertex -25.43 -37.68 53.72
vertex -24.53 -38.07 53.95
vertex -24.75 -2.84 57.11
endloop
endfacet
facet normal -0.69 -0.06 0.72
outer loop
vertex -26.28 -38.14 53.08
vertex -25.68 -4.1 56.6
vertex -26.42 -3.97 55.91
endloop
endfacet
facet normal -0.57 -0.07 0.82
outer loop
vertex -26.28 -38.14 53.08
vertex -25.43 -37.68 53.72
vertex -25.68 -4.1 56.6
endloop
endfacet
facet normal -0.88 -0.04 0.47
outer loop
vertex -26.93 -38.39 52.09
vertex -26.42 -3.97 55.91
vertex -26.86 -2.65 55.2
endloop
endfacet
facet normal -0.83 -0.05 0.56
outer loop
vertex -26.93 -38.39 52.09
vertex -26.28 -38.14 53.08
vertex -26.42 -3.97 55.91
endloop
endfacet
facet normal -0.99 -0.01 0.14
outer loop
vertex -27.14 -37.64 51.36
vertex -26.86 -2.65 55.2
vertex -27.04 -0.75 54
endloop
endfacet
facet normal -0.97 -0.02 0.26
outer loop
vertex -27.14 -37.64 51.36
vertex -26.93 -38.39 52.09
vertex -26.86 -2.65 55.2
endloop
endfacet
facet normal -0.33 -0.22 0.92
outer loop
vertex -24.72 -38.67 53.74
vertex -24.53 -38.07 53.95
vertex -25.43 -37.68 53.72
endloop
endfacet
facet normal -0.79 -0.58 0.21
outer loop
vertex -26.93 -38.39 52.09
vertex -26.5 -39.32 51.15
vertex -25.94 -39.75 52.06
endloop
endfacet
facet normal -0.66 -0.5 0.56
outer loop
vertex -26.93 -38.39 52.09
vertex -25.94 -39.75 52.06
vertex -26.28 -38.14 53.08
endloop
endfacet
facet normal -0.26 -0.92 0.3
outer loop
vertex -24.68 -39.88 52.77
vertex -25.94 -39.75 52.06
vertex -25.32 -40.22 51.15
endloop
endfacet
facet normal -0.26 -0.92 0.3
outer loop
vertex -24.68 -39.88 52.77
vertex -25.32 -40.22 51.15
vertex -24.38 -40.43 51.32
endloop
endfacet
facet normal -0.19 -0.62 0.76
outer loop
vertex -24.68 -39.88 52.77
vertex -24.12 -39.27 53.4
vertex -24.72 -38.67 53.74
endloop
endfacet
facet normal -0.26 -0.92 0.3
outer loop
vertex -24.68 -39.88 52.77
vertex -24.38 -40.43 51.32
vertex -24.11 -40.27 52.05
endloop
endfacet
facet normal -0.45 -0.57 0.69
outer loop
vertex -24.72 -38.67 53.74
vertex -25.94 -39.75 52.06
vertex -24.68 -39.88 52.77
endloop
endfacet
facet normal -0.46 -0.31 0.83
outer loop
vertex -24.72 -38.67 53.74
vertex -25.43 -37.68 53.72
vertex -26.28 -38.14 53.08
endloop
endfacet
facet normal -0.48 -0.54 0.69
outer loop
vertex -24.72 -38.67 53.74
vertex -26.28 -38.14 53.08
vertex -25.94 -39.75 52.06
endloop
endfacet
facet normal -0.24 -0.97 0.06
outer loop
vertex -26.22 -42.88 7.01
vertex -25.19 -41.51 31.8
vertex -26.14 -41.27 31.8
endloop
endfacet
facet normal -0.18 -0.98 0.06
outer loop
vertex -26.71 -42.85 6.1
vertex -26.22 -42.88 7.01
vertex -26.14 -41.27 31.8
endloop
endfacet
facet normal -0.55 -0.83 0.07
outer loop
vertex -27.68 -42.32 7.11
vertex -26.14 -41.27 31.8
vertex -27 -40.7 31.8
endloop
endfacet
facet normal -0.43 -0.9 0.06
outer loop
vertex -27.68 -42.32 7.11
vertex -26.71 -42.85 6.1
vertex -26.14 -41.27 31.8
endloop
endfacet
facet normal -0.8 -0.59 0.07
outer loop
vertex -28.47 -41.6 5.88
vertex -27 -40.7 31.8
vertex -27.61 -39.87 31.8
endloop
endfacet
facet normal -0.73 -0.69 0.06
outer loop
vertex -28.47 -41.6 5.88
vertex -27.68 -42.32 7.11
vertex -27 -40.7 31.8
endloop
endfacet
facet normal -0.95 -0.29 0.06
outer loop
vertex -28.82 -40.65 7.1
vertex -27.61 -39.87 31.8
vertex -27.92 -38.86 31.8
endloop
endfacet
facet normal -0.91 -0.41 0.06
outer loop
vertex -28.82 -40.65 7.1
vertex -28.47 -41.6 5.88
vertex -27.61 -39.87 31.8
endloop
endfacet
facet normal -0.99 -0.09 0.04
outer loop
vertex -28.97 -39.71 5.69
vertex -28.82 -40.65 7.1
vertex -27.92 -38.86 31.8
endloop
endfacet
facet normal -0.96 -0.26 -0.07
outer loop
vertex -28.47 -41.6 5.88
vertex -28.82 -40.65 7.1
vertex -28.97 -39.71 5.69
endloop
endfacet
facet normal -0.95 -0.27 -0.16
outer loop
vertex -28.47 -41.6 5.88
vertex -28.97 -39.71 5.69
vertex -28.42 -40.54 3.81
endloop
endfacet
facet normal -0.21 -0.92 -0.35
outer loop
vertex -26.71 -42.85 6.1
vertex -26.05 -42.23 4.06
vertex -25.96 -42.68 5.2
endloop
endfacet
facet normal -0.57 -0.82 -0.11
outer loop
vertex -26.71 -42.85 6.1
vertex -27.68 -42.32 7.11
vertex -28.47 -41.6 5.88
endloop
endfacet
facet normal -0.55 -0.81 -0.21
outer loop
vertex -27.34 -41.89 4.05
vertex -26.71 -42.85 6.1
vertex -28.47 -41.6 5.88
endloop
endfacet
facet normal -0.24 -0.91 -0.35
outer loop
vertex -27.34 -41.89 4.05
vertex -26.05 -42.23 4.06
vertex -26.71 -42.85 6.1
endloop
endfacet
facet normal -0.71 -0.62 -0.34
outer loop
vertex -27.34 -41.89 4.05
vertex -28.47 -41.6 5.88
vertex -28.42 -40.54 3.81
endloop
endfacet
facet normal -0.62 -0.59 -0.51
outer loop
vertex -27.36 -40.49 2.46
vertex -27.34 -41.89 4.05
vertex -28.42 -40.54 3.81
endloop
endfacet
facet normal -0.2 -0.78 -0.59
outer loop
vertex -27.34 -41.89 4.05
vertex -26 -41.31 2.82
vertex -26.05 -42.23 4.06
endloop
endfacet
facet normal -0.97 -0.15 -0.19
outer loop
vertex -28.55 -39.09 2.85
vertex -29.03 -37.62 4.13
vertex -28.85 -37.46 3.11
endloop
endfacet
facet normal -0.97 -0.16 -0.18
outer loop
vertex -28.55 -39.09 2.85
vertex -28.97 -39.71 5.69
vertex -29.03 -37.62 4.13
endloop
endfacet
facet normal -0.96 -0.21 -0.19
outer loop
vertex -28.55 -39.09 2.85
vertex -28.42 -40.54 3.81
vertex -28.97 -39.71 5.69
endloop
endfacet
facet normal -0.84 -0.07 -0.54
outer loop
vertex -28.55 -39.09 2.85
vertex -28.85 -37.46 3.11
vertex -28.24 -37.43 2.16
endloop
endfacet
facet normal -0.27 -0.72 -0.63
outer loop
vertex -27.36 -40.49 2.46
vertex -26 -41.31 2.82
vertex -27.34 -41.89 4.05
endloop
endfacet
facet normal -0.7 -0.44 -0.57
outer loop
vertex -27.36 -40.49 2.46
vertex -28.42 -40.54 3.81
vertex -28.55 -39.09 2.85
endloop
endfacet
facet normal -0.15 -0.6 -0.79
outer loop
vertex -27.36 -40.49 2.46
vertex -26.03 -40.07 1.88
vertex -26 -41.31 2.82
endloop
endfacet
facet normal -0.61 -0.16 -0.77
outer loop
vertex -26.87 -38.62 1.33
vertex -28.24 -37.43 2.16
vertex -27.55 -37.41 1.61
endloop
endfacet
facet normal -0.63 -0.2 -0.75
outer loop
vertex -26.87 -38.62 1.33
vertex -28.55 -39.09 2.85
vertex -28.24 -37.43 2.16
endloop
endfacet
facet normal -0.59 -0.3 -0.75
outer loop
vertex -26.87 -38.62 1.33
vertex -27.36 -40.49 2.46
vertex -28.55 -39.09 2.85
endloop
endfacet
facet normal -0.23 -0.46 -0.86
outer loop
vertex -26.87 -38.62 1.33
vertex -26.03 -40.07 1.88
vertex -27.36 -40.49 2.46
endloop
endfacet
facet normal -0.82 0.47 0.34
outer loop
vertex -27.45 25.3 30.57
vertex -27.01 26.27 30.29
vertex -27.78 25.29 29.79
endloop
endfacet
facet normal -0.31 0.87 0.38
outer loop
vertex -25.31 26.47 31.12
vertex -25.26 27.09 29.72
vertex -26.23 26.86 29.46
endloop
endfacet
facet normal -0.36 0.85 0.4
outer loop
vertex -25.31 26.47 31.12
vertex -26.23 26.86 29.46
vertex -26.28 26.03 31.19
endloop
endfacet
facet normal -0.32 0.87 0.37
outer loop
vertex -25.02 26.86 30.46
vertex -25.26 27.09 29.72
vertex -25.31 26.47 31.12
endloop
endfacet
facet normal -0.22 0.88 0.42
outer loop
vertex -27.01 26.27 30.29
vertex -26.28 26.03 31.19
vertex -26.23 26.86 29.46
endloop
endfacet
facet normal -0.26 0.68 0.69
outer loop
vertex -25.36 2.37 54.85
vertex -25.31 26.47 31.12
vertex -26.28 26.03 31.19
endloop
endfacet
facet normal -0.25 0.68 0.69
outer loop
vertex -25.36 2.37 54.85
vertex -24.34 3.09 54.51
vertex -25.31 26.47 31.12
endloop
endfacet
facet normal -0.55 0.58 0.6
outer loop
vertex -25.36 2.37 54.85
vertex -26.28 26.03 31.19
vertex -27.01 26.27 30.29
endloop
endfacet
facet normal -0.72 0.47 0.5
outer loop
vertex -26.25 2.4 53.91
vertex -27.01 26.27 30.29
vertex -27.45 25.3 30.57
endloop
endfacet
facet normal -0.59 0.56 0.58
outer loop
vertex -26.25 2.4 53.91
vertex -25.36 2.37 54.85
vertex -27.01 26.27 30.29
endloop
endfacet
facet normal -0.81 0.39 0.43
outer loop
vertex -26.83 1.19 53.92
vertex -26.25 2.4 53.91
vertex -27.45 25.3 30.57
endloop
endfacet
facet normal -0.87 0.33 0.36
outer loop
vertex -26.83 1.19 53.92
vertex -27.45 25.3 30.57
vertex -27.78 25.29 29.79
endloop
endfacet
facet normal -0.96 0.18 0.21
outer loop
vertex -26.83 1.19 53.92
vertex -27.78 25.29 29.79
vertex -28.01 24.31 29.56
endloop
endfacet
facet normal -0.98 0.11 0.15
outer loop
vertex -27.04 -0.75 54
vertex -26.83 1.19 53.92
vertex -28.01 24.31 29.56
endloop
endfacet
facet normal 0 -0.33 0.94
outer loop
vertex 24.71 -38.62 53.77
vertex -24.53 -38.07 53.95
vertex -24.72 -38.67 53.74
endloop
endfacet
facet normal 0 -0.28 0.96
outer loop
vertex 24.71 -38.62 53.77
vertex 24.5 -37.93 53.97
vertex -24.53 -38.07 53.95
endloop
endfacet
facet normal 0 -0.49 0.87
outer loop
vertex 24.71 -38.62 53.77
vertex -24.72 -38.67 53.74
vertex -24.12 -39.27 53.4
endloop
endfacet
facet normal 0 -0.51 0.86
outer loop
vertex 24.11 -39.33 53.35
vertex 24.71 -38.62 53.77
vertex -24.12 -39.27 53.4
endloop
endfacet
facet normal 0 -0.72 0.7
outer loop
vertex 24.11 -39.33 53.35
vertex -24.12 -39.27 53.4
vertex -24.68 -39.88 52.77
endloop
endfacet
facet normal 0 -0.74 0.68
outer loop
vertex 24.67 -39.92 52.71
vertex 24.11 -39.33 53.35
vertex -24.68 -39.88 52.77
endloop
endfacet
facet normal 0 -0.88 0.48
outer loop
vertex 24.67 -39.92 52.71
vertex -24.68 -39.88 52.77
vertex -24.11 -40.27 52.05
endloop
endfacet
facet normal 0 -0.91 0.41
outer loop
vertex 24.32 -40.42 51.61
vertex 24.67 -39.92 52.71
vertex -24.11 -40.27 52.05
endloop
endfacet
facet normal 0 -0.98 0.21
outer loop
vertex 24.32 -40.42 51.61
vertex -24.11 -40.27 52.05
vertex -24.38 -40.43 51.32
endloop
endfacet
facet normal 0 0.65 0.76
outer loop
vertex -24.07 2.12 55.34
vertex -20.6 2.98 54.62
vertex -24.34 3.09 54.51
endloop
endfacet
facet normal 0 0.64 0.77
outer loop
vertex 20.6 2.98 54.62
vertex -20.6 2.98 54.62
vertex -24.07 2.12 55.34
endloop
endfacet
facet normal 0 0.54 0.84
outer loop
vertex 24.28 2.5 55.09
vertex -24.07 2.12 55.34
vertex -24.05 1.01 56.05
endloop
endfacet
facet normal 0 0.69 0.72
outer loop
vertex 24.28 2.5 55.09
vertex 20.6 2.98 54.62
vertex -24.07 2.12 55.34
endloop
endfacet
facet normal 0 0.41 0.91
outer loop
vertex 24.05 1.01 56.05
vertex -24.05 1.01 56.05
vertex -24.04 -0.19 56.59
endloop
endfacet
facet normal 0 0.54 0.84
outer loop
vertex 24.05 1.01 56.05
vertex 24.28 2.5 55.09
vertex -24.05 1.01 56.05
endloop
endfacet
facet normal 0 0.27 0.96
outer loop
vertex 24.04 -0.19 56.59
vertex -24.04 -0.19 56.59
vertex -24.03 -1.45 56.94
endloop
endfacet
facet normal 0 0.41 0.91
outer loop
vertex 24.04 -0.19 56.59
vertex 24.05 1.01 56.05
vertex -24.04 -0.19 56.59
endloop
endfacet
facet normal 0 0.27 0.96
outer loop
vertex 24.03 -1.45 56.94
vertex 24.04 -0.19 56.59
vertex -24.03 -1.45 56.94
endloop
endfacet
facet normal 0 0.12 0.99
outer loop
vertex 24.02 -2.76 57.11
vertex -24.03 -1.45 56.94
vertex -24.75 -2.84 57.11
endloop
endfacet
facet normal 0 -0.02 1
outer loop
vertex 24.02 -2.76 57.11
vertex -24.75 -2.84 57.11
vertex -24.3 -4.07 57.09
endloop
endfacet
facet normal 0 0.13 0.99
outer loop
vertex 24.02 -2.76 57.11
vertex 24.03 -1.45 56.94
vertex -24.03 -1.45 56.94
endloop
endfacet
facet normal 0 -0.02 1
outer loop
vertex 24.3 -4.07 57.09
vertex 24.02 -2.76 57.11
vertex -24.3 -4.07 57.09
endloop
endfacet
facet normal 0 0.95 0.3
outer loop
vertex 25.01 26.89 30.39
vertex -25.26 27.09 29.72
vertex -25.02 26.86 30.46
endloop
endfacet
facet normal 0 0.97 0.25
outer loop
vertex 25.01 26.89 30.39
vertex 25.29 27.09 29.6
vertex -25.26 27.09 29.72
endloop
endfacet
facet normal 0 0.86 0.51
outer loop
vertex 25.01 26.89 30.39
vertex -25.02 26.86 30.46
vertex -25.31 26.47 31.12
endloop
endfacet
facet normal 0 0.86 0.52
outer loop
vertex 25.32 26.42 31.17
vertex 25.01 26.89 30.39
vertex -25.31 26.47 31.12
endloop
endfacet
facet normal 0.49 0.83 -0.28
outer loop
vertex 28.27 28.01 4.04
vertex 28.21 27.59 2.69
vertex 26.73 28.96 4.15
endloop
endfacet
facet normal 0.84 0.5 -0.19
outer loop
vertex 28.8 27.16 4.15
vertex 28.21 27.59 2.69
vertex 28.27 28.01 4.04
endloop
endfacet
facet normal 0.93 0.19 -0.32
outer loop
vertex 29.03 26.13 4.19
vertex 28.21 27.59 2.69
vertex 28.8 27.16 4.15
endloop
endfacet
facet normal -0.22 0 -0.97
outer loop
vertex -26.79 12 1.29
vertex -26.39 -37.99 1.22
vertex -26.87 -38.62 1.33
endloop
endfacet
facet normal -0.11 0 -0.99
outer loop
vertex -26.79 12 1.29
vertex -26 12 1.2
vertex -26.39 -37.99 1.22
endloop
endfacet
facet normal -0.38 0 -0.92
outer loop
vertex -26.79 12 1.29
vertex -26.87 -38.62 1.33
vertex -27.55 -37.41 1.61
endloop
endfacet
facet normal -0.41 0 -0.91
outer loop
vertex -27.67 12 1.68
vertex -26.79 12 1.29
vertex -27.55 -37.41 1.61
endloop
endfacet
facet normal -0.62 0 -0.78
outer loop
vertex -27.67 12 1.68
vertex -27.55 -37.41 1.61
vertex -28.24 -37.43 2.16
endloop
endfacet
facet normal -0.68 0 -0.74
outer loop
vertex -28.38 12 2.33
vertex -27.67 12 1.68
vertex -28.24 -37.43 2.16
endloop
endfacet
facet normal -0.84 0 -0.54
outer loop
vertex -28.38 12 2.33
vertex -28.24 -37.43 2.16
vertex -28.85 -37.46 3.11
endloop
endfacet
facet normal -0.87 0 -0.5
outer loop
vertex -28.86 12 3.17
vertex -28.38 12 2.33
vertex -28.85 -37.46 3.11
endloop
endfacet
facet normal -0.98 0 -0.17
outer loop
vertex -29.01 12 3.9
vertex -28.85 -37.46 3.11
vertex -29.03 -37.62 4.13
endloop
endfacet
facet normal -0.98 0 -0.2
outer loop
vertex -29.01 12 3.9
vertex -28.86 12 3.17
vertex -28.85 -37.46 3.11
endloop
endfacet
facet normal -1 0 -0.07
outer loop
vertex -29.03 26.18 4.2
vertex -29.01 12 3.9
vertex -29.03 -37.62 4.13
endloop
endfacet
facet normal -0.25 0.96 0.08
outer loop
vertex -26.23 26.86 29.46
vertex -25.26 27.09 29.72
vertex -26.36 28.63 8.89
endloop
endfacet
facet normal -0.53 0.85 0.06
outer loop
vertex -28.27 28.01 4.04
vertex -27.49 28.21 8.27
vertex -26.72 28.96 4.17
endloop
endfacet
facet normal -0.39 0.92 0.08
outer loop
vertex -26.23 26.86 29.46
vertex -26.36 28.63 8.89
vertex -27.49 28.21 8.27
endloop
endfacet
facet normal -0.54 0.84 0.09
outer loop
vertex -27.01 26.27 30.29
vertex -26.23 26.86 29.46
vertex -27.49 28.21 8.27
endloop
endfacet
facet normal -0.64 0.77 0.08
outer loop
vertex -27.01 26.27 30.29
vertex -27.49 28.21 8.27
vertex -28.27 28.01 4.04
endloop
endfacet
facet normal -0.84 0.53 0.07
outer loop
vertex -27.78 25.29 29.79
vertex -28.27 28.01 4.04
vertex -28.8 27.16 4.15
endloop
endfacet
facet normal -0.8 0.59 0.08
outer loop
vertex -27.78 25.29 29.79
vertex -27.01 26.27 30.29
vertex -28.27 28.01 4.04
endloop
endfacet
facet normal -0.97 0.23 0.06
outer loop
vertex -27.78 25.29 29.79
vertex -28.8 27.16 4.15
vertex -29.03 26.18 4.2
endloop
endfacet
facet normal -0.97 0.22 0.06
outer loop
vertex -28.01 24.31 29.56
vertex -27.78 25.29 29.79
vertex -29.03 26.18 4.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -23.92 -34.95 1.2
vertex -22.55 -36.39 1.2
vertex -26.39 -37.99 1.22
endloop
endfacet
facet normal 0 -0.01 -1
outer loop
vertex -20.79 -37.29 1.2
vertex -26.39 -37.99 1.22
vertex -22.55 -36.39 1.2
endloop
endfacet
facet normal -0.01 0 -1
outer loop
vertex -24.73 -33.13 1.2
vertex -23.92 -34.95 1.2
vertex -26.39 -37.99 1.22
endloop
endfacet
facet normal -0.01 0 -1
outer loop
vertex -24.9 -31.15 1.2
vertex -24.73 -33.13 1.2
vertex -26.39 -37.99 1.22
endloop
endfacet
facet normal -0.01 0 -1
outer loop
vertex -26 -27.18 1.2
vertex -24.9 -31.15 1.2
vertex -26.39 -37.99 1.22
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -26 -27.18 1.2
vertex -24.57 -29.7 1.2
vertex -24.9 -31.15 1.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24.17 -28.8 1.2
vertex -24.57 -29.7 1.2
vertex -26 -27.18 1.2
endloop
endfacet
facet normal -0.05 0 -1
outer loop
vertex -26.39 -37.99 1.22
vertex -26 12 1.2
vertex -26 -27.18 1.2
endloop
endfacet
facet normal 0 1 0.07
outer loop
vertex 26.19 28.63 8.89
vertex -26.36 28.63 8.89
vertex -25.26 27.09 29.72
endloop
endfacet
facet normal 0 1 0.07
outer loop
vertex 25.29 27.09 29.6
vertex 26.19 28.63 8.89
vertex -25.26 27.09 29.72
endloop
endfacet
facet normal 0.66 0.75 -0.04
outer loop
vertex 23.56 31.58 1.49
vertex 26.73 28.96 4.15
vertex 28.21 27.59 2.69
endloop
endfacet
facet normal 0.66 0.75 -0.05
outer loop
vertex 23.56 31.58 1.49
vertex 28.21 27.59 2.69
vertex 28.34 27.4 1.5
endloop
endfacet
facet normal 0.64 0.77 0.02
outer loop
vertex 22.65 32.23 7.99
vertex 27.4 28.29 8.27
vertex 26.73 28.96 4.15
endloop
endfacet
facet normal 0.54 0.84 -0.01
outer loop
vertex 22.65 32.23 7.99
vertex 23.56 31.58 1.49
vertex 18.46 34.81 1.49
endloop
endfacet
facet normal 0.63 0.78 0.01
outer loop
vertex 22.65 32.23 7.99
vertex 26.73 28.96 4.15
vertex 23.56 31.58 1.49
endloop
endfacet
facet normal 0.51 0.86 0.02
outer loop
vertex 17.13 35.47 7.73
vertex 22.65 32.23 7.99
vertex 18.46 34.81 1.49
endloop
endfacet
facet normal 0.4 0.92 -0.01
outer loop
vertex 17.13 35.47 7.73
vertex 18.46 34.81 1.49
vertex 12.93 37.22 1.49
endloop
endfacet
facet normal 0.36 0.93 0.02
outer loop
vertex 11.14 37.79 7.45
vertex 17.13 35.47 7.73
vertex 12.93 37.22 1.49
endloop
endfacet
facet normal 0.26 0.97 -0.02
outer loop
vertex 11.14 37.79 7.45
vertex 12.93 37.22 1.49
vertex 7.1 38.76 1.49
endloop
endfacet
facet normal 0.1 0.99 0
outer loop
vertex 0.53 39.43 5.78
vertex 7.1 38.76 1.49
vertex 1.1 39.38 1.49
endloop
endfacet
facet normal 0.2 0.98 0.02
outer loop
vertex 4.92 39.09 7.38
vertex 11.14 37.79 7.45
vertex 7.1 38.76 1.49
endloop
endfacet
facet normal 0.09 1 -0.02
outer loop
vertex 4.92 39.09 7.38
vertex 7.1 38.76 1.49
vertex 0.53 39.43 5.78
endloop
endfacet
facet normal -0.1 0.99 0.01
outer loop
vertex -7.1 38.76 1.49
vertex -0.48 39.41 5.87
vertex -1.1 39.38 1.49
endloop
endfacet
facet normal 0.04 0.99 0.1
outer loop
vertex -1.51 39.35 7.36
vertex 4.92 39.09 7.38
vertex 0.53 39.43 5.78
endloop
endfacet
facet normal -0.02 1 0.03
outer loop
vertex -1.51 39.35 7.36
vertex 0.53 39.43 5.78
vertex -0.48 39.41 5.87
endloop
endfacet
facet normal -0.26 0.97 0
outer loop
vertex -7.47 38.68 7.41
vertex -7.1 38.76 1.49
vertex -12.93 37.22 1.49
endloop
endfacet
facet normal -0.1 0.99 0.01
outer loop
vertex -7.47 38.68 7.41
vertex -0.48 39.41 5.87
vertex -7.1 38.76 1.49
endloop
endfacet
facet normal -0.11 0.99 -0.04
outer loop
vertex -7.47 38.68 7.41
vertex -1.51 39.35 7.36
vertex -0.48 39.41 5.87
endloop
endfacet
facet normal -0.4 0.92 -0.01
outer loop
vertex -13.65 36.96 7.52
vertex -12.93 37.22 1.49
vertex -18.46 34.81 1.49
endloop
endfacet
facet normal -0.27 0.96 0.01
outer loop
vertex -13.65 36.96 7.52
vertex -7.47 38.68 7.41
vertex -12.93 37.22 1.49
endloop
endfacet
facet normal -0.54 0.84 -0.01
outer loop
vertex -19.4 34.29 7.8
vertex -18.46 34.81 1.49
vertex -23.56 31.58 1.49
endloop
endfacet
facet normal -0.42 0.91 0.01
outer loop
vertex -19.4 34.29 7.8
vertex -13.65 36.96 7.52
vertex -18.46 34.81 1.49
endloop
endfacet
facet normal -0.66 0.75 -0.05
outer loop
vertex -28.36 27.46 2.81
vertex -23.56 31.58 1.49
vertex -28.41 27.33 1.5
endloop
endfacet
facet normal -0.66 0.75 -0.04
outer loop
vertex -26.72 28.96 4.17
vertex -23.56 31.58 1.49
vertex -28.36 27.46 2.81
endloop
endfacet
facet normal -0.55 0.84 0
outer loop
vertex -23.72 31.45 8.03
vertex -19.4 34.29 7.8
vertex -23.56 31.58 1.49
endloop
endfacet
facet normal -0.64 0.77 0
outer loop
vertex -23.72 31.45 8.03
vertex -23.56 31.58 1.49
vertex -26.72 28.96 4.17
endloop
endfacet
facet normal -0.65 0.76 0.02
outer loop
vertex -27.49 28.21 8.27
vertex -23.72 31.45 8.03
vertex -26.72 28.96 4.17
endloop
endfacet
facet normal -0.93 0.38 0
outer loop
vertex -29.1 25.64 1.6
vertex -28.36 27.46 2.81
vertex -28.41 27.33 1.5
endloop
endfacet
facet normal -0.91 0.41 -0.06
outer loop
vertex -29.1 25.64 1.6
vertex -29.03 26.18 4.2
vertex -28.36 27.46 2.81
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -29.1 25.64 1.6
vertex -29.11 12 1.6
vertex -29.01 12 3.9
endloop
endfacet
facet normal -1 0 0.03
outer loop
vertex -29.03 26.18 4.2
vertex -29.1 25.64 1.6
vertex -29.01 12 3.9
endloop
endfacet
facet normal 1 0 0.03
outer loop
vertex 29.1 25.74 1.6
vertex 29.03 26.13 4.19
vertex 29.01 12 3.9
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 29.1 25.74 1.6
vertex 29.01 12 3.9
vertex 29.11 12 1.6
endloop
endfacet
facet normal 0.52 0 -0.85
outer loop
vertex 29.1 25.74 1.6
vertex 29.11 12 1.6
vertex 26.51 12 0
endloop
endfacet
facet normal 0.52 0 -0.85
outer loop
vertex 26.5 25.47 0
vertex 29.1 25.74 1.6
vertex 26.51 12 0
endloop
endfacet
facet normal 0.5 0.18 -0.85
outer loop
vertex 28.34 27.4 1.5
vertex 29.1 25.74 1.6
vertex 26.5 25.47 0
endloop
endfacet
facet normal -0.52 0 -0.85
outer loop
vertex -26.51 12 0
vertex -29.11 12 1.6
vertex -29.1 25.64 1.6
endloop
endfacet
facet normal -0.52 0 -0.85
outer loop
vertex -26.51 12 0
vertex -29.1 25.64 1.6
vertex -26.48 25.51 0
endloop
endfacet
facet normal -0.51 0.16 -0.85
outer loop
vertex -29.1 25.64 1.6
vertex -28.41 27.33 1.5
vertex -26.48 25.51 0
endloop
endfacet
facet normal 0.91 0.42 0.03
outer loop
vertex 28.21 27.59 2.69
vertex 29.1 25.74 1.6
vertex 28.34 27.4 1.5
endloop
endfacet
facet normal 0.89 0.45 -0.04
outer loop
vertex 29.03 26.13 4.19
vertex 29.1 25.74 1.6
vertex 28.21 27.59 2.69
endloop
endfacet
facet normal 0.24 0.4 0.88
outer loop
vertex 24.74 30.22 8.56
vertex 20.81 32.67 8.51
vertex 26.19 28.63 8.89
endloop
endfacet
facet normal 0.13 0.36 0.92
outer loop
vertex 15.42 36.03 7.97
vertex 15.27 35.32 8.27
vertex 20.81 32.67 8.51
endloop
endfacet
facet normal 0.33 0.9 0.29
outer loop
vertex 15.42 36.03 7.97
vertex 17.13 35.47 7.73
vertex 11.14 37.79 7.45
endloop
endfacet
facet normal 0.06 0.29 0.96
outer loop
vertex 10.08 37.71 7.9
vertex 7.17 37.89 8.04
vertex 15.27 35.32 8.27
endloop
endfacet
facet normal 0.01 0.28 0.96
outer loop
vertex 3.66 38.86 7.81
vertex -2.42 38.73 7.94
vertex 7.17 37.89 8.04
endloop
endfacet
facet normal 0 0.68 0.73
outer loop
vertex -2.42 38.73 7.94
vertex 3.66 38.86 7.81
vertex -1.51 39.35 7.36
endloop
endfacet
facet normal -0.05 0.36 0.93
outer loop
vertex -9.66 37.93 7.85
vertex -8.96 37.43 8.08
vertex -2.42 38.73 7.94
endloop
endfacet
facet normal -0.07 0.33 0.94
outer loop
vertex -9.66 37.93 7.85
vertex -15.12 35.67 8.24
vertex -8.96 37.43 8.08
endloop
endfacet
facet normal -0.15 0.35 0.93
outer loop
vertex -20.46 33.38 8.24
vertex -22.95 31.22 8.65
vertex -15.12 35.67 8.24
endloop
endfacet
facet normal -0.48 0.77 0.43
outer loop
vertex -20.46 33.38 8.24
vertex -19.4 34.29 7.8
vertex -23.72 31.45 8.03
endloop
endfacet
facet normal 0.49 0.28 -0.83
outer loop
vertex 24.74 30.22 8.56
vertex 26.19 28.63 8.89
vertex 22.65 32.23 7.99
endloop
endfacet
facet normal 0.35 0.57 0.74
outer loop
vertex 20.81 32.67 8.51
vertex 24.74 30.22 8.56
vertex 22.65 32.23 7.99
endloop
endfacet
facet normal 0.3 0.6 0.74
outer loop
vertex 20.81 32.67 8.51
vertex 17.13 35.47 7.73
vertex 15.42 36.03 7.97
endloop
endfacet
facet normal 0.1 0.37 0.92
outer loop
vertex 15.42 36.03 7.97
vertex 10.08 37.71 7.9
vertex 15.27 35.32 8.27
endloop
endfacet
facet normal 0.22 0.73 0.65
outer loop
vertex 11.14 37.79 7.45
vertex 10.08 37.71 7.9
vertex 15.42 36.03 7.97
endloop
endfacet
facet normal 0.07 0.47 0.88
outer loop
vertex 10.08 37.71 7.9
vertex 3.66 38.86 7.81
vertex 7.17 37.89 8.04
endloop
endfacet
facet normal 0.11 0.7 0.71
outer loop
vertex 10.08 37.71 7.9
vertex 4.92 39.09 7.38
vertex 3.66 38.86 7.81
endloop
endfacet
facet normal 0.03 0.84 0.54
outer loop
vertex 4.92 39.09 7.38
vertex -1.51 39.35 7.36
vertex 3.66 38.86 7.81
endloop
endfacet
facet normal -0.08 0.67 0.73
outer loop
vertex -2.42 38.73 7.94
vertex -7.47 38.68 7.41
vertex -9.66 37.93 7.85
endloop
endfacet
facet normal -0.22 0.65 0.72
outer loop
vertex -15.12 35.67 8.24
vertex -9.66 37.93 7.85
vertex -13.65 36.96 7.52
endloop
endfacet
facet normal -0.29 0.67 0.69
outer loop
vertex -15.12 35.67 8.24
vertex -19.4 34.29 7.8
vertex -20.46 33.38 8.24
endloop
endfacet
facet normal -0.39 0.59 0.71
outer loop
vertex -26.36 28.63 8.89
vertex -22.95 31.22 8.65
vertex -23.72 31.45 8.03
endloop
endfacet
facet normal 0.49 0.63 0.6
outer loop
vertex 27.4 28.29 8.27
vertex 22.65 32.23 7.99
vertex 26.19 28.63 8.89
endloop
endfacet
facet normal 0.35 0.65 0.68
outer loop
vertex 22.65 32.23 7.99
vertex 17.13 35.47 7.73
vertex 20.81 32.67 8.51
endloop
endfacet
facet normal 0.17 0.83 0.54
outer loop
vertex 11.14 37.79 7.45
vertex 4.92 39.09 7.38
vertex 10.08 37.71 7.9
endloop
endfacet
facet normal -0.08 0.74 0.67
outer loop
vertex -1.51 39.35 7.36
vertex -7.47 38.68 7.41
vertex -2.42 38.73 7.94
endloop
endfacet
facet normal -0.25 0.91 0.32
outer loop
vertex -7.47 38.68 7.41
vertex -13.65 36.96 7.52
vertex -9.66 37.93 7.85
endloop
endfacet
facet normal -0.29 0.7 0.65
outer loop
vertex -13.65 36.96 7.52
vertex -19.4 34.29 7.8
vertex -15.12 35.67 8.24
endloop
endfacet
facet normal -0.39 0.59 0.71
outer loop
vertex -23.72 31.45 8.03
vertex -22.95 31.22 8.65
vertex -20.46 33.38 8.24
endloop
endfacet
facet normal -0.53 0.66 0.53
outer loop
vertex -27.49 28.21 8.27
vertex -26.36 28.63 8.89
vertex -23.72 31.45 8.03
endloop
endfacet
facet normal 0 0.1 0.99
outer loop
vertex -0.3 36.51 8.16
vertex -2.42 38.73 7.94
vertex -1.53 35.85 8.23
endloop
endfacet
facet normal 0 0.1 1
outer loop
vertex -2.04 34.55 8.34
vertex -2.42 38.73 7.94
vertex -8.96 37.43 8.08
endloop
endfacet
facet normal -0.02 0.09 1
outer loop
vertex -2.04 34.55 8.34
vertex -1.53 35.85 8.23
vertex -2.42 38.73 7.94
endloop
endfacet
facet normal 0 0.1 1
outer loop
vertex -1.76 33.53 8.44
vertex -2.04 34.55 8.34
vertex -8.96 37.43 8.08
endloop
endfacet
facet normal 0 0.09 1
outer loop
vertex 7.17 37.89 8.04
vertex -0.3 36.51 8.16
vertex 1.14 36.2 8.19
endloop
endfacet
facet normal 0 0.1 1
outer loop
vertex 7.17 37.89 8.04
vertex -2.42 38.73 7.94
vertex -0.3 36.51 8.16
endloop
endfacet
facet normal 0 0.09 1
outer loop
vertex -1.76 33.53 8.44
vertex -8.96 37.43 8.08
vertex -15.12 35.67 8.24
endloop
endfacet
facet normal 0 0.09 1
outer loop
vertex -1.09 32.78 8.51
vertex -1.76 33.53 8.44
vertex -15.12 35.67 8.24
endloop
endfacet
facet normal 0 0.09 1
outer loop
vertex -1.09 32.78 8.51
vertex -15.12 35.67 8.24
vertex -22.95 31.22 8.65
endloop
endfacet
facet normal 0 0.09 1
outer loop
vertex 1.96 35.04 8.3
vertex 7.17 37.89 8.04
vertex 1.14 36.2 8.19
endloop
endfacet
facet normal 0 0.09 1
outer loop
vertex -1.09 32.78 8.51
vertex -22.95 31.22 8.65
vertex -26.36 28.63 8.89
endloop
endfacet
facet normal 0 0.1 1
outer loop
vertex 0.2 32.48 8.54
vertex -1.09 32.78 8.51
vertex -26.36 28.63 8.89
endloop
endfacet
facet normal 0 0.09 1
outer loop
vertex 7.17 37.89 8.04
vertex 1.95 33.98 8.4
vertex 1.39 33.02 8.49
endloop
endfacet
facet normal 0 0.09 1
outer loop
vertex 7.17 37.89 8.04
vertex 1.96 35.04 8.3
vertex 1.95 33.98 8.4
endloop
endfacet
facet normal 0 0.09 1
outer loop
vertex 15.27 35.32 8.27
vertex 7.17 37.89 8.04
vertex 1.39 33.02 8.49
endloop
endfacet
facet normal 0 0.09 1
outer loop
vertex 20.81 32.67 8.51
vertex 15.27 35.32 8.27
vertex 1.39 33.02 8.49
endloop
endfacet
facet normal 0 0.09 1
outer loop
vertex 26.19 28.63 8.89
vertex 1.39 33.02 8.49
vertex 0.2 32.48 8.54
endloop
endfacet
facet normal 0 0.09 1
outer loop
vertex 26.19 28.63 8.89
vertex 20.81 32.67 8.51
vertex 1.39 33.02 8.49
endloop
endfacet
facet normal 0 0.09 1
outer loop
vertex -26.36 28.63 8.89
vertex 26.19 28.63 8.89
vertex 0.2 32.48 8.54
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.6 -36.5 1.2
vertex 8.91 -36.6 1.2
vertex 14.08 -34.95 1.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 17.27 -37.31 1.2
vertex 8.91 -36.6 1.2
vertex 15.6 -36.5 1.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 17.27 -37.31 1.2
vertex 3.95 -37.39 1.2
vertex 8.91 -36.6 1.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -29.11 12 1.6
vertex -28.38 12 2.33
vertex -28.86 12 3.17
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -29.11 12 1.6
vertex -28.86 12 3.17
vertex -29.01 12 3.9
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -27.67 12 1.68
vertex -28.38 12 2.33
vertex -29.11 12 1.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -26.51 12 0
vertex -26 12 1.2
vertex -26.79 12 1.29
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -26.51 12 0
vertex -26.79 12 1.29
vertex -27.67 12 1.68
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -26.51 12 0
vertex -27.67 12 1.68
vertex -29.11 12 1.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -26 12 0
vertex -26 12 1.2
vertex -26.51 12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 26.51 12 0
vertex 27.19 12 1.42
vertex 26.01 12 1.18
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 26.51 12 0
vertex 26.01 12 1.18
vertex 26 12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 29.11 12 1.6
vertex 28.02 12 1.94
vertex 27.19 12 1.42
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 29.11 12 1.6
vertex 28.52 12 2.53
vertex 28.02 12 1.94
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 29.11 12 1.6
vertex 28.87 12 3.21
vertex 28.52 12 2.53
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 29.11 12 1.6
vertex 27.19 12 1.42
vertex 26.51 12 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 29.11 12 1.6
vertex 29.01 12 3.9
vertex 28.87 12 3.21
endloop
endfacet
facet normal 0.96 0.29 -0.03
outer loop
vertex 26 27.16 0.46
vertex 26.5 25.47 0
vertex 25.99 27.15 0
endloop
endfacet
facet normal 0.35 0.34 -0.87
outer loop
vertex 28.34 27.4 1.5
vertex 26.5 25.47 0
vertex 26 27.16 0.46
endloop
endfacet
facet normal 0.32 0.38 -0.87
outer loop
vertex 23.56 31.58 1.49
vertex 26 27.16 0.46
vertex 22.55 30.09 0.46
endloop
endfacet
facet normal 0.34 0.39 -0.86
outer loop
vertex 23.56 31.58 1.49
vertex 28.34 27.4 1.5
vertex 26 27.16 0.46
endloop
endfacet
facet normal 0.27 0.42 -0.87
outer loop
vertex 18.76 32.58 0.46
vertex 23.56 31.58 1.49
vertex 22.55 30.09 0.46
endloop
endfacet
facet normal 0.27 0.43 -0.86
outer loop
vertex 18.46 34.81 1.49
vertex 23.56 31.58 1.49
vertex 18.76 32.58 0.46
endloop
endfacet
facet normal 0.21 0.43 -0.88
outer loop
vertex 13.31 35.17 0.46
vertex 18.46 34.81 1.49
vertex 18.76 32.58 0.46
endloop
endfacet
facet normal 0.2 0.47 -0.86
outer loop
vertex 12.93 37.22 1.49
vertex 18.46 34.81 1.49
vertex 13.31 35.17 0.46
endloop
endfacet
facet normal 0.13 0.46 -0.88
outer loop
vertex 7.51 36.84 0.46
vertex 12.93 37.22 1.49
vertex 13.31 35.17 0.46
endloop
endfacet
facet normal 0.13 0.49 -0.86
outer loop
vertex 7.1 38.76 1.49
vertex 12.93 37.22 1.49
vertex 7.51 36.84 0.46
endloop
endfacet
facet normal 0.06 0.48 -0.87
outer loop
vertex 1.51 37.57 0.46
vertex 7.1 38.76 1.49
vertex 7.51 36.84 0.46
endloop
endfacet
facet normal 0.05 0.5 -0.86
outer loop
vertex 1.1 39.38 1.49
vertex 7.1 38.76 1.49
vertex 1.51 37.57 0.46
endloop
endfacet
facet normal 0 0.5 -0.87
outer loop
vertex 0 38.6 1.04
vertex 1.1 39.38 1.49
vertex 1.51 37.57 0.46
endloop
endfacet
facet normal -0.02 0.48 -0.88
outer loop
vertex -4.52 37.33 0.46
vertex -1.1 39.38 1.49
vertex 0 38.6 1.04
endloop
endfacet
facet normal -0.02 0.47 -0.88
outer loop
vertex -4.52 37.33 0.46
vertex 0 38.6 1.04
vertex 1.51 37.57 0.46
endloop
endfacet
facet normal -0.05 0.52 -0.85
outer loop
vertex -7.1 38.76 1.49
vertex -1.1 39.38 1.49
vertex -4.52 37.33 0.46
endloop
endfacet
facet normal -0.09 0.46 -0.88
outer loop
vertex -10.44 36.12 0.46
vertex -7.1 38.76 1.49
vertex -4.52 37.33 0.46
endloop
endfacet
facet normal -0.13 0.5 -0.86
outer loop
vertex -12.93 37.22 1.49
vertex -7.1 38.76 1.49
vertex -10.44 36.12 0.46
endloop
endfacet
facet normal -0.17 0.44 -0.88
outer loop
vertex -16.08 33.99 0.46
vertex -12.93 37.22 1.49
vertex -10.44 36.12 0.46
endloop
endfacet
facet normal -0.21 0.47 -0.86
outer loop
vertex -18.46 34.81 1.49
vertex -12.93 37.22 1.49
vertex -16.08 33.99 0.46
endloop
endfacet
facet normal -0.24 0.41 -0.88
outer loop
vertex -21.32 30.97 0.46
vertex -18.46 34.81 1.49
vertex -16.08 33.99 0.46
endloop
endfacet
facet normal -0.28 0.44 -0.86
outer loop
vertex -23.56 31.58 1.49
vertex -18.46 34.81 1.49
vertex -21.32 30.97 0.46
endloop
endfacet
facet normal -0.3 0.37 -0.88
outer loop
vertex -26 27.16 0.46
vertex -23.56 31.58 1.49
vertex -21.32 30.97 0.46
endloop
endfacet
facet normal -0.34 0.39 -0.86
outer loop
vertex -28.41 27.33 1.5
vertex -23.56 31.58 1.49
vertex -26 27.16 0.46
endloop
endfacet
facet normal -0.35 0.34 -0.87
outer loop
vertex -28.41 27.33 1.5
vertex -26 27.16 0.46
vertex -26.48 25.51 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22.88 -27.18 0
vertex 26 -27.19 0
vertex 24.16 -28.7 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21.13 -26.13 0
vertex 26 -27.19 0
vertex 22.88 -27.18 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.57 -36.61 0
vertex 13.13 -32.45 0
vertex 13.58 -33.98 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.57 -36.61 0
vertex 13.58 -33.98 0
vertex 14.06 -34.87 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.01 -34.18 0
vertex 8.57 -36.61 0
vertex 2.88 -37.49 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2 -35.04 0
vertex 3.01 -34.18 0
vertex 2.88 -37.49 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.71 -33 0
vertex 8.57 -36.61 0
vertex 3.01 -34.18 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.72 -35.52 0
vertex 2 -35.04 0
vertex 2.88 -37.49 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.94 -31.6 0
vertex 13.13 -32.45 0
vertex 8.57 -36.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.94 -31.6 0
vertex 13.21 -30.41 0
vertex 13.13 -32.45 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.94 -31.6 0
vertex 8.57 -36.61 0
vertex 3.71 -33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.65 -35.54 0
vertex 0.72 -35.52 0
vertex 2.88 -37.49 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.56 -16.75 0
vertex 21.13 -26.13 0
vertex 19.14 -25.73 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.56 -16.75 0
vertex 26 -27.19 0
vertex 21.13 -26.13 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.55 -19.58 0
vertex 19.14 -25.73 0
vertex 17.12 -26.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.55 -19.58 0
vertex 18.56 -16.75 0
vertex 19.14 -25.73 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.88 -37.49 0
vertex -0.65 -35.54 0
vertex 2.88 -37.49 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21 -13.56 0
vertex 26 -27.19 0
vertex 18.56 -16.75 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.69 -30.26 0
vertex 13.21 -30.41 0
vertex 3.94 -31.6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.98 -35.07 0
vertex -0.65 -35.54 0
vertex -2.88 -37.49 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12.02 -21.92 0
vertex 17.12 -26.04 0
vertex 15.33 -27 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12.02 -21.92 0
vertex 15.33 -27 0
vertex 13.97 -28.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12.02 -21.92 0
vertex 15.55 -19.58 0
vertex 17.12 -26.04 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.15 -23.64 0
vertex 12.02 -21.92 0
vertex 13.97 -28.52 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.15 -23.64 0
vertex 13.97 -28.52 0
vertex 13.21 -30.41 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.15 -23.64 0
vertex 13.21 -30.41 0
vertex 3.69 -30.26 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.02 -34.18 0
vertex -1.98 -35.07 0
vertex -2.88 -37.49 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.1 -24.66 0
vertex 3.69 -30.26 0
vertex 2.99 -29.09 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.1 -24.66 0
vertex 2.99 -29.09 0
vertex 1.92 -28.21 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.1 -24.66 0
vertex 8.15 -23.64 0
vertex 3.69 -30.26 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.57 -36.61 0
vertex -3.71 -33 0
vertex -3.02 -34.18 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.57 -36.61 0
vertex -3.02 -34.18 0
vertex -2.88 -37.49 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.94 -31.61 0
vertex -3.71 -33 0
vertex -8.57 -36.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.05 -25 0
vertex 1.92 -28.21 0
vertex 0.69 -27.77 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.05 -25 0
vertex 0.69 -27.77 0
vertex -0.64 -27.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.05 -25 0
vertex -0.64 -27.76 0
vertex -1.93 -28.21 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.05 -25 0
vertex 4.1 -24.66 0
vertex 1.92 -28.21 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4 -24.68 0
vertex 0.05 -25 0
vertex -1.93 -28.21 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4 -24.68 0
vertex -1.93 -28.21 0
vertex -2.99 -29.09 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4 -24.68 0
vertex -2.99 -29.09 0
vertex -3.69 -30.26 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.36 -33.47 0
vertex -8.57 -36.61 0
vertex -14.06 -34.87 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.08 -31.46 0
vertex -3.94 -31.61 0
vertex -8.57 -36.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.08 -31.46 0
vertex -8.57 -36.61 0
vertex -13.36 -33.47 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.49 -29.49 0
vertex -3.94 -31.61 0
vertex -13.08 -31.46 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.49 -29.49 0
vertex -3.69 -30.26 0
vertex -3.94 -31.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.05 -23.67 0
vertex -3.69 -30.26 0
vertex -13.49 -29.49 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.05 -23.67 0
vertex -4 -24.68 0
vertex -3.69 -30.26 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -14.47 -27.86 0
vertex -8.05 -23.67 0
vertex -13.49 -29.49 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -11.93 -21.97 0
vertex -14.47 -27.86 0
vertex -15.57 -26.85 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -11.93 -21.97 0
vertex -8.05 -23.67 0
vertex -14.47 -27.86 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.8 -26.15 0
vertex -11.93 -21.97 0
vertex -15.57 -26.85 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21 13.56 0
vertex 26 12 0
vertex 21 -13.56 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.47 -19.64 0
vertex -16.8 -26.15 0
vertex -18.76 -25.73 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.47 -19.64 0
vertex -11.93 -21.97 0
vertex -16.8 -26.15 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -26 -27.19 0
vertex -22.53 -26.9 0
vertex -24.09 -28.56 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.5 25.47 0
vertex 26 12 0
vertex 21 13.56 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.5 25.47 0
vertex 26.51 12 0
vertex 26 12 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.5 25.47 0
vertex 21 13.56 0
vertex 18.53 16.79 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -26 -27.19 0
vertex -20.74 -25.99 0
vertex -22.53 -26.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.53 -16.79 0
vertex -18.76 -25.73 0
vertex -20.74 -25.99 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.53 -16.79 0
vertex -15.47 -19.64 0
vertex -18.76 -25.73 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.53 -16.79 0
vertex -20.74 -25.99 0
vertex -26 -27.19 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.47 19.64 0
vertex 25.99 27.15 0
vertex 26.5 25.47 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.47 19.64 0
vertex 26.5 25.47 0
vertex 18.53 16.79 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -21 -13.56 0
vertex -18.53 -16.79 0
vertex -26 -27.19 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21.04 31.16 0
vertex 25.99 27.15 0
vertex 15.47 19.64 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21.04 31.16 0
vertex 15.47 19.64 0
vertex 11.93 21.97 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.48 34.27 0
vertex 21.04 31.16 0
vertex 11.93 21.97 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.48 34.27 0
vertex 11.93 21.97 0
vertex 8.05 23.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.47 36.39 0
vertex 15.48 34.27 0
vertex 8.05 23.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.47 36.39 0
vertex 8.05 23.67 0
vertex 4 24.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.54 33.17 0
vertex 9.47 36.39 0
vertex 4 24.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.36 32.5 0
vertex 1.54 33.17 0
vertex 4 24.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.36 32.5 0
vertex 4 24.68 0
vertex -0.05 25 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.02 34.32 0
vertex 9.47 36.39 0
vertex 1.54 33.17 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.99 32.72 0
vertex 0.36 32.5 0
vertex -0.05 25 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.99 32.72 0
vertex -0.05 25 0
vertex -4.1 24.66 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.19 37.46 0
vertex 9.47 36.39 0
vertex 2.02 34.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.19 37.46 0
vertex 2.02 34.32 0
vertex 1.81 35.39 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.97 36.29 0
vertex 3.19 37.46 0
vertex 1.81 35.39 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.72 33.47 0
vertex -0.99 32.72 0
vertex -4.1 24.66 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.41 36.5 0
vertex 3.19 37.46 0
vertex 0.97 36.29 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -26 12 0
vertex -21 13.56 0
vertex -21 -13.56 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.19 37.46 0
vertex -0.41 36.5 0
vertex -1.59 35.77 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.19 37.46 0
vertex 3.19 37.46 0
vertex -0.41 36.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.19 37.46 0
vertex -1.59 35.77 0
vertex -2.04 34.45 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.47 36.39 0
vertex -2.04 34.45 0
vertex -1.72 33.47 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.47 36.39 0
vertex -1.72 33.47 0
vertex -4.1 24.66 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.47 36.39 0
vertex -3.19 37.46 0
vertex -2.04 34.45 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.47 36.39 0
vertex -4.1 24.66 0
vertex -8.15 23.64 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.48 34.27 0
vertex -9.47 36.39 0
vertex -8.15 23.64 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.48 34.27 0
vertex -8.15 23.64 0
vertex -12.02 21.92 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -26.48 25.51 0
vertex -21 13.56 0
vertex -26 12 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -26.48 25.51 0
vertex -26 12 0
vertex -26.51 12 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -26.48 25.51 0
vertex -15.55 19.58 0
vertex -18.56 16.75 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -26.48 25.51 0
vertex -18.56 16.75 0
vertex -21 13.56 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -21.04 31.16 0
vertex -15.48 34.27 0
vertex -12.02 21.92 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -21.04 31.16 0
vertex -15.55 19.58 0
vertex -26.48 25.51 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -21.04 31.16 0
vertex -12.02 21.92 0
vertex -15.55 19.58 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -26 27.16 0
vertex -21.04 31.16 0
vertex -26.48 25.51 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -26 -27.19 0
vertex -26 12 0
vertex -21 -13.56 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26 12 0
vertex 26 -27.19 0
vertex 21 -13.56 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -26 -27.18 1.2
vertex -26 12 1.2
vertex -26 12 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -26 -27.18 1.2
vertex -26 12 0
vertex -26 -27.19 0
endloop
endfacet
facet normal -0.57 -0.8 -0.2
outer loop
vertex -24.17 -28.8 1.2
vertex -26 -27.19 0
vertex -24.09 -28.56 0
endloop
endfacet
facet normal -0.66 -0.75 0.01
outer loop
vertex -24.17 -28.8 1.2
vertex -26 -27.18 1.2
vertex -26 -27.19 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 26 12 0
vertex 26 -27.18 1.2
vertex 26 -27.19 0
endloop
endfacet
facet normal 1 0 -0.01
outer loop
vertex 26.01 12 1.18
vertex 26 -27.18 1.2
vertex 26 12 0
endloop
endfacet
facet normal 0.65 0.76 -0.03
outer loop
vertex 22.55 30.09 0.46
vertex 26 27.16 0.46
vertex 25.99 27.15 0
endloop
endfacet
facet normal 0.61 0.75 -0.25
outer loop
vertex 22.55 30.09 0.46
vertex 25.99 27.15 0
vertex 21.04 31.16 0
endloop
endfacet
facet normal 0.47 0.84 -0.26
outer loop
vertex 18.76 32.58 0.46
vertex 21.04 31.16 0
vertex 15.48 34.27 0
endloop
endfacet
facet normal 0.54 0.83 0.14
outer loop
vertex 18.76 32.58 0.46
vertex 22.55 30.09 0.46
vertex 21.04 31.16 0
endloop
endfacet
facet normal 0.32 0.91 -0.27
outer loop
vertex 13.31 35.17 0.46
vertex 15.48 34.27 0
vertex 9.47 36.39 0
endloop
endfacet
facet normal 0.42 0.87 0.25
outer loop
vertex 13.31 35.17 0.46
vertex 18.76 32.58 0.46
vertex 15.48 34.27 0
endloop
endfacet
facet normal 0.16 0.96 -0.24
outer loop
vertex 7.51 36.84 0.46
vertex 9.47 36.39 0
vertex 3.19 37.46 0
endloop
endfacet
facet normal 0.27 0.93 0.23
outer loop
vertex 7.51 36.84 0.46
vertex 13.31 35.17 0.46
vertex 9.47 36.39 0
endloop
endfacet
facet normal 0 0.97 -0.23
outer loop
vertex 1.51 37.57 0.46
vertex 3.19 37.46 0
vertex -3.19 37.46 0
endloop
endfacet
facet normal 0.12 0.97 0.2
outer loop
vertex 1.51 37.57 0.46
vertex 7.51 36.84 0.46
vertex 3.19 37.46 0
endloop
endfacet
facet normal -0.16 0.97 -0.2
outer loop
vertex -4.52 37.33 0.46
vertex -3.19 37.46 0
vertex -9.47 36.39 0
endloop
endfacet
facet normal -0.04 0.99 0.17
outer loop
vertex -4.52 37.33 0.46
vertex 1.51 37.57 0.46
vertex -3.19 37.46 0
endloop
endfacet
facet normal -0.33 0.93 -0.15
outer loop
vertex -10.44 36.12 0.46
vertex -9.47 36.39 0
vertex -15.48 34.27 0
endloop
endfacet
facet normal -0.2 0.97 0.15
outer loop
vertex -10.44 36.12 0.46
vertex -4.52 37.33 0.46
vertex -9.47 36.39 0
endloop
endfacet
facet normal -0.49 0.87 -0.1
outer loop
vertex -16.08 33.99 0.46
vertex -15.48 34.27 0
vertex -21.04 31.16 0
endloop
endfacet
facet normal -0.35 0.93 0.11
outer loop
vertex -16.08 33.99 0.46
vertex -10.44 36.12 0.46
vertex -15.48 34.27 0
endloop
endfacet
facet normal -0.63 0.78 -0.06
outer loop
vertex -21.32 30.97 0.46
vertex -21.04 31.16 0
vertex -26 27.16 0
endloop
endfacet
facet normal -0.5 0.87 0.05
outer loop
vertex -21.32 30.97 0.46
vertex -16.08 33.99 0.46
vertex -21.04 31.16 0
endloop
endfacet
facet normal -0.63 0.78 0
outer loop
vertex -26 27.16 0.46
vertex -21.32 30.97 0.46
vertex -26 27.16 0
endloop
endfacet
facet normal -0.96 0.28 0
outer loop
vertex -26.48 25.51 0
vertex -26 27.16 0.46
vertex -26 27.16 0
endloop
endfacet
facet normal 0.01 -0.28 -0.96
outer loop
vertex -4.53 -13.77 11.94
vertex -17.65 -17.07 12.8
vertex -19.2 -15.33 12.28
endloop
endfacet
facet normal -0.02 -0.26 -0.96
outer loop
vertex -4.53 -13.77 11.94
vertex -1.45 -14.41 12.05
vertex -1.45 -17.17 12.8
endloop
endfacet
facet normal 0 -0.25 -0.97
outer loop
vertex -4.53 -13.77 11.94
vertex -1.45 -17.17 12.8
vertex -17.65 -17.07 12.8
endloop
endfacet
facet normal 0 -0.2 -0.98
outer loop
vertex -7.26 -12.51 11.75
vertex -19.2 -15.33 12.28
vertex -20.59 -13.44 11.88
endloop
endfacet
facet normal -0.01 -0.16 -0.99
outer loop
vertex -7.26 -12.51 11.75
vertex -4.53 -13.77 11.94
vertex -19.2 -15.33 12.28
endloop
endfacet
facet normal -0.01 -0.08 -1
outer loop
vertex -9.79 -10.68 11.6
vertex -20.59 -13.44 11.88
vertex -20.59 -9.78 11.6
endloop
endfacet
facet normal 0 -0.09 -1
outer loop
vertex -9.79 -10.68 11.6
vertex -7.26 -12.51 11.75
vertex -20.59 -13.44 11.88
endloop
endfacet
facet normal 0 0.03 -1
outer loop
vertex -11.78 -8.4 11.66
vertex -9.79 -10.68 11.6
vertex -20.59 -9.78 11.6
endloop
endfacet
facet normal -0.01 0.1 -1
outer loop
vertex -12.85 -6.66 11.86
vertex -20.59 -9.78 11.6
vertex -20.58 -6.13 11.95
endloop
endfacet
facet normal -0.01 0.11 -0.99
outer loop
vertex -12.85 -6.66 11.86
vertex -11.78 -8.4 11.66
vertex -20.59 -9.78 11.6
endloop
endfacet
facet normal 0 0.24 -0.97
outer loop
vertex -13.97 -3.99 12.44
vertex -20.58 -6.13 11.95
vertex -20.56 -3.75 12.53
endloop
endfacet
facet normal 0 0.21 -0.98
outer loop
vertex -13.97 -3.99 12.44
vertex -12.85 -6.66 11.86
vertex -20.58 -6.13 11.95
endloop
endfacet
facet normal 0 0.35 -0.94
outer loop
vertex -13.97 -3.99 12.44
vertex -20.56 -3.75 12.53
vertex -20.53 -1.45 13.38
endloop
endfacet
facet normal 0 0.35 -0.94
outer loop
vertex -14.47 -1.45 13.38
vertex -13.97 -3.99 12.44
vertex -20.53 -1.45 13.38
endloop
endfacet
facet normal 0.67 -0.73 0.11
outer loop
vertex -13.34 20 28.21
vertex -15.23 18.5 29.7
vertex -17 16.88 29.7
endloop
endfacet
facet normal 0 -1 -0.07
outer loop
vertex -0.05 25 0
vertex 1.45 24.91 1.35
vertex -1.45 24.91 1.35
endloop
endfacet
facet normal 0.08 -1 0.02
outer loop
vertex -0.05 25 0
vertex -1.45 24.91 1.35
vertex -4.1 24.66 0
endloop
endfacet
facet normal -0.08 -1 0.02
outer loop
vertex 4 24.68 0
vertex 1.45 24.91 1.35
vertex -0.05 25 0
endloop
endfacet
facet normal 0.75 -0.66 -0.03
outer loop
vertex -15.89 18.4 19.8
vertex -19.96 13.26 29.7
vertex -21 13.56 0
endloop
endfacet
facet normal 0.74 -0.67 -0.02
outer loop
vertex -15.89 18.4 19.8
vertex -17 16.88 29.7
vertex -18.59 15.12 29.7
endloop
endfacet
facet normal 0.8 -0.59 0.02
outer loop
vertex -15.89 18.4 19.8
vertex -18.59 15.12 29.7
vertex -19.96 13.26 29.7
endloop
endfacet
facet normal 0.64 -0.77 -0.05
outer loop
vertex -15.89 18.4 19.8
vertex -13.34 20 28.21
vertex -17 16.88 29.7
endloop
endfacet
facet normal 0.14 -0.98 0.17
outer loop
vertex -10.08 22.12 19.8
vertex -1.45 24.12 24.08
vertex -4.72 23.71 24.49
endloop
endfacet
facet normal 0.29 -0.96 -0.01
outer loop
vertex -10.08 22.12 19.8
vertex -4.72 23.71 24.49
vertex -9.01 22.38 25.82
endloop
endfacet
facet normal 0.46 -0.89 -0.04
outer loop
vertex -10.08 22.12 19.8
vertex -9.01 22.38 25.82
vertex -13.34 20 28.21
endloop
endfacet
facet normal 0.54 -0.84 0
outer loop
vertex -10.08 22.12 19.8
vertex -13.34 20 28.21
vertex -15.89 18.4 19.8
endloop
endfacet
facet normal 0.75 -0.66 -0.03
outer loop
vertex -16.11 18.66 9.9
vertex -15.89 18.4 19.8
vertex -21 13.56 0
endloop
endfacet
facet normal 0.55 -0.83 -0.05
outer loop
vertex -16.11 18.66 9.9
vertex -15.55 19.58 0
vertex -12.02 21.92 0
endloop
endfacet
facet normal 0.68 -0.73 -0.03
outer loop
vertex -16.11 18.66 9.9
vertex -18.56 16.75 0
vertex -15.55 19.58 0
endloop
endfacet
facet normal 0.79 -0.61 -0.08
outer loop
vertex -16.11 18.66 9.9
vertex -21 13.56 0
vertex -18.56 16.75 0
endloop
endfacet
facet normal 0.24 -0.97 -0.07
outer loop
vertex -10.22 22.44 9.9
vertex -8.15 23.64 0
vertex -4.1 24.66 0
endloop
endfacet
facet normal 0.41 -0.91 -0.03
outer loop
vertex -10.22 22.44 9.9
vertex -12.02 21.92 0
vertex -8.15 23.64 0
endloop
endfacet
facet normal 0.24 -0.97 -0.03
outer loop
vertex -10.22 22.44 9.9
vertex -1.45 24.91 1.35
vertex -1.45 24.12 24.08
endloop
endfacet
facet normal 0.24 -0.97 -0.03
outer loop
vertex -10.22 22.44 9.9
vertex -1.45 24.12 24.08
vertex -10.08 22.12 19.8
endloop
endfacet
facet normal 0.54 -0.84 -0.03
outer loop
vertex -10.22 22.44 9.9
vertex -15.89 18.4 19.8
vertex -16.11 18.66 9.9
endloop
endfacet
facet normal 0.54 -0.84 -0.05
outer loop
vertex -10.22 22.44 9.9
vertex -16.11 18.66 9.9
vertex -12.02 21.92 0
endloop
endfacet
facet normal 0.16 -0.98 -0.12
outer loop
vertex -10.22 22.44 9.9
vertex -4.1 24.66 0
vertex -1.45 24.91 1.35
endloop
endfacet
facet normal 0.54 -0.84 -0.03
outer loop
vertex -10.22 22.44 9.9
vertex -10.08 22.12 19.8
vertex -15.89 18.4 19.8
endloop
endfacet
facet normal -0.23 -0.97 -0.02
outer loop
vertex 3.45 24.06 19.8
vertex 6.89 23.12 25.08
vertex 4.2 23.78 24.42
endloop
endfacet
facet normal -0.12 -0.99 -0.04
outer loop
vertex 3.45 24.06 19.8
vertex 4.2 23.78 24.42
vertex 1.45 24.12 24.08
endloop
endfacet
facet normal -0.46 -0.89 -0.04
outer loop
vertex 10.08 22.12 19.8
vertex 12.38 20.6 27.6
vertex 9.57 22.11 26.09
endloop
endfacet
facet normal -0.34 -0.94 -0.03
outer loop
vertex 10.08 22.12 19.8
vertex 9.57 22.11 26.09
vertex 6.89 23.12 25.08
endloop
endfacet
facet normal -0.28 -0.96 0.01
outer loop
vertex 10.08 22.12 19.8
vertex 6.89 23.12 25.08
vertex 3.45 24.06 19.8
endloop
endfacet
facet normal -0.1 -0.99 -0.03
outer loop
vertex 3.5 24.4 9.9
vertex 1.45 24.12 24.08
vertex 1.45 24.91 1.35
endloop
endfacet
facet normal -0.11 -0.99 -0.03
outer loop
vertex 3.5 24.4 9.9
vertex 1.45 24.91 1.35
vertex 4 24.68 0
endloop
endfacet
facet normal -0.24 -0.97 -0.04
outer loop
vertex 3.5 24.4 9.9
vertex 4 24.68 0
vertex 8.05 23.67 0
endloop
endfacet
facet normal -0.1 -0.99 -0.03
outer loop
vertex 3.5 24.4 9.9
vertex 3.45 24.06 19.8
vertex 1.45 24.12 24.08
endloop
endfacet
facet normal -0.28 -0.96 -0.03
outer loop
vertex 3.5 24.4 9.9
vertex 10.08 22.12 19.8
vertex 3.45 24.06 19.8
endloop
endfacet
facet normal -0.58 -0.82 -0.03
outer loop
vertex 15.89 18.4 19.8
vertex 15.23 18.5 29.7
vertex 12.38 20.6 27.6
endloop
endfacet
facet normal -0.8 -0.59 0.02
outer loop
vertex 15.89 18.4 19.8
vertex 19.96 13.26 29.7
vertex 18.59 15.12 29.7
endloop
endfacet
facet normal -0.74 -0.67 -0.02
outer loop
vertex 15.89 18.4 19.8
vertex 18.59 15.12 29.7
vertex 17 16.88 29.7
endloop
endfacet
facet normal -0.67 -0.74 -0.04
outer loop
vertex 15.89 18.4 19.8
vertex 17 16.88 29.7
vertex 15.23 18.5 29.7
endloop
endfacet
facet normal -0.75 -0.66 -0.03
outer loop
vertex 15.89 18.4 19.8
vertex 21 13.56 0
vertex 19.96 13.26 29.7
endloop
endfacet
facet normal -0.54 -0.84 -0.01
outer loop
vertex 15.89 18.4 19.8
vertex 12.38 20.6 27.6
vertex 10.08 22.12 19.8
endloop
endfacet
facet normal -0.4 -0.92 -0.03
outer loop
vertex 10.22 22.44 9.9
vertex 8.05 23.67 0
vertex 11.93 21.97 0
endloop
endfacet
facet normal -0.28 -0.96 -0.03
outer loop
vertex 10.22 22.44 9.9
vertex 10.08 22.12 19.8
vertex 3.5 24.4 9.9
endloop
endfacet
facet normal -0.28 -0.96 -0.06
outer loop
vertex 10.22 22.44 9.9
vertex 3.5 24.4 9.9
vertex 8.05 23.67 0
endloop
endfacet
facet normal -0.54 -0.84 -0.03
outer loop
vertex 16.11 18.66 9.9
vertex 10.08 22.12 19.8
vertex 10.22 22.44 9.9
endloop
endfacet
facet normal -0.54 -0.84 -0.05
outer loop
vertex 16.11 18.66 9.9
vertex 10.22 22.44 9.9
vertex 11.93 21.97 0
endloop
endfacet
facet normal -0.79 -0.61 -0.08
outer loop
vertex 16.11 18.66 9.9
vertex 18.53 16.79 0
vertex 21 13.56 0
endloop
endfacet
facet normal -0.68 -0.73 -0.03
outer loop
vertex 16.11 18.66 9.9
vertex 15.47 19.64 0
vertex 18.53 16.79 0
endloop
endfacet
facet normal -0.55 -0.83 -0.05
outer loop
vertex 16.11 18.66 9.9
vertex 11.93 21.97 0
vertex 15.47 19.64 0
endloop
endfacet
facet normal -0.54 -0.84 -0.03
outer loop
vertex 16.11 18.66 9.9
vertex 15.89 18.4 19.8
vertex 10.08 22.12 19.8
endloop
endfacet
facet normal -0.75 -0.66 -0.03
outer loop
vertex 16.11 18.66 9.9
vertex 21 13.56 0
vertex 15.89 18.4 19.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.45 -17.17 12.8
vertex -1.45 -24.51 12.8
vertex -5.06 -24.03 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.57 -23.01 12.8
vertex -1.45 -17.17 12.8
vertex -5.06 -24.03 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -11.88 -21.49 12.8
vertex -1.45 -17.17 12.8
vertex -8.57 -23.01 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -14.93 -19.49 12.8
vertex -1.45 -17.17 12.8
vertex -11.88 -21.49 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17.65 -17.07 12.8
vertex -1.45 -17.17 12.8
vertex -14.93 -19.49 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.45 -17.21 12.8
vertex 5.06 -24.03 12.8
vertex 1.45 -24.51 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.45 -17.21 12.8
vertex 8.57 -23.01 12.8
vertex 5.06 -24.03 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.45 -17.21 12.8
vertex 11.88 -21.49 12.8
vertex 8.57 -23.01 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.45 -17.21 12.8
vertex 14.93 -19.49 12.8
vertex 11.88 -21.49 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.45 -17.21 12.8
vertex 17.65 -17.07 12.8
vertex 14.93 -19.49 12.8
endloop
endfacet
facet normal 0 1 -0.06
outer loop
vertex 0.05 -25 0
vertex -1.45 -24.92 1.35
vertex 1.45 -24.91 1.35
endloop
endfacet
facet normal -0.08 1 0.02
outer loop
vertex 0.05 -25 0
vertex 1.45 -24.91 1.35
vertex 4.1 -24.66 0
endloop
endfacet
facet normal 0.08 1 0.03
outer loop
vertex -4 -24.68 0
vertex -1.45 -24.92 1.35
vertex 0.05 -25 0
endloop
endfacet
facet normal -0.55 0.84 -0.01
outer loop
vertex 16.19 -18.75 6.4
vertex 11.88 -21.49 12.8
vertex 14.93 -19.49 12.8
endloop
endfacet
facet normal -0.66 0.75 -0.04
outer loop
vertex 16.19 -18.75 6.4
vertex 14.93 -19.49 12.8
vertex 17.65 -17.07 12.8
endloop
endfacet
facet normal -0.55 0.83 -0.05
outer loop
vertex 16.19 -18.75 6.4
vertex 15.55 -19.58 0
vertex 12.02 -21.92 0
endloop
endfacet
facet normal -0.68 0.73 -0.03
outer loop
vertex 16.19 -18.75 6.4
vertex 18.56 -16.75 0
vertex 15.55 -19.58 0
endloop
endfacet
facet normal -0.79 0.6 -0.1
outer loop
vertex 16.19 -18.75 6.4
vertex 21 -13.56 0
vertex 18.56 -16.75 0
endloop
endfacet
facet normal -0.75 0.66 -0.03
outer loop
vertex 16.19 -18.75 6.4
vertex 20.59 -13.44 11.88
vertex 21 -13.56 0
endloop
endfacet
facet normal -0.8 0.6 0.06
outer loop
vertex 16.19 -18.75 6.4
vertex 19.2 -15.33 12.28
vertex 20.59 -13.44 11.88
endloop
endfacet
facet normal -0.75 0.66 0
outer loop
vertex 16.19 -18.75 6.4
vertex 17.65 -17.07 12.8
vertex 19.2 -15.33 12.28
endloop
endfacet
facet normal -0.42 0.91 -0.05
outer loop
vertex 10.27 -22.55 6.4
vertex 8.57 -23.01 12.8
vertex 11.88 -21.49 12.8
endloop
endfacet
facet normal -0.41 0.91 -0.02
outer loop
vertex 10.27 -22.55 6.4
vertex 12.02 -21.92 0
vertex 8.15 -23.64 0
endloop
endfacet
facet normal -0.54 0.84 -0.06
outer loop
vertex 10.27 -22.55 6.4
vertex 16.19 -18.75 6.4
vertex 12.02 -21.92 0
endloop
endfacet
facet normal -0.54 0.84 0
outer loop
vertex 10.27 -22.55 6.4
vertex 11.88 -21.49 12.8
vertex 16.19 -18.75 6.4
endloop
endfacet
facet normal -0.28 0.96 -0.01
outer loop
vertex 3.52 -24.53 6.4
vertex 8.57 -23.01 12.8
vertex 10.27 -22.55 6.4
endloop
endfacet
facet normal -0.13 0.99 -0.05
outer loop
vertex 3.52 -24.53 6.4
vertex 1.45 -24.51 12.8
vertex 5.06 -24.03 12.8
endloop
endfacet
facet normal -0.28 0.96 -0.01
outer loop
vertex 3.52 -24.53 6.4
vertex 5.06 -24.03 12.8
vertex 8.57 -23.01 12.8
endloop
endfacet
facet normal -0.1 0.99 -0.03
outer loop
vertex 3.52 -24.53 6.4
vertex 1.45 -24.91 1.35
vertex 1.45 -24.51 12.8
endloop
endfacet
facet normal -0.24 0.97 -0.04
outer loop
vertex 3.52 -24.53 6.4
vertex 8.15 -23.64 0
vertex 4.1 -24.66 0
endloop
endfacet
facet normal -0.11 0.99 -0.03
outer loop
vertex 3.52 -24.53 6.4
vertex 4.1 -24.66 0
vertex 1.45 -24.91 1.35
endloop
endfacet
facet normal -0.28 0.96 -0.07
outer loop
vertex 3.52 -24.53 6.4
vertex 10.27 -22.55 6.4
vertex 8.15 -23.64 0
endloop
endfacet
facet normal 0.1 0.99 -0.04
outer loop
vertex -3.52 -24.53 6.4
vertex -1.45 -24.51 12.8
vertex -1.45 -24.92 1.35
endloop
endfacet
facet normal 0.28 0.96 -0.01
outer loop
vertex -3.52 -24.53 6.4
vertex -8.57 -23.01 12.8
vertex -5.06 -24.03 12.8
endloop
endfacet
facet normal 0.13 0.99 -0.05
outer loop
vertex -3.52 -24.53 6.4
vertex -5.06 -24.03 12.8
vertex -1.45 -24.51 12.8
endloop
endfacet
facet normal 0.24 0.97 -0.04
outer loop
vertex -3.52 -24.53 6.4
vertex -4 -24.68 0
vertex -8.05 -23.67 0
endloop
endfacet
facet normal 0.11 0.99 -0.03
outer loop
vertex -3.52 -24.53 6.4
vertex -1.45 -24.92 1.35
vertex -4 -24.68 0
endloop
endfacet
facet normal 0.42 0.91 -0.05
outer loop
vertex -10.27 -22.55 6.4
vertex -11.88 -21.49 12.8
vertex -8.57 -23.01 12.8
endloop
endfacet
facet normal 0.4 0.92 -0.02
outer loop
vertex -10.27 -22.55 6.4
vertex -8.05 -23.67 0
vertex -11.93 -21.97 0
endloop
endfacet
facet normal 0.28 0.96 -0.01
outer loop
vertex -10.27 -22.55 6.4
vertex -8.57 -23.01 12.8
vertex -3.52 -24.53 6.4
endloop
endfacet
facet normal 0.28 0.96 -0.07
outer loop
vertex -10.27 -22.55 6.4
vertex -3.52 -24.53 6.4
vertex -8.05 -23.67 0
endloop
endfacet
facet normal 0.66 0.75 -0.04
outer loop
vertex -16.19 -18.75 6.4
vertex -17.65 -17.07 12.8
vertex -14.93 -19.49 12.8
endloop
endfacet
facet normal 0.55 0.84 -0.01
outer loop
vertex -16.19 -18.75 6.4
vertex -14.93 -19.49 12.8
vertex -11.88 -21.49 12.8
endloop
endfacet
facet normal 0.75 0.66 0
outer loop
vertex -16.19 -18.75 6.4
vertex -19.2 -15.33 12.28
vertex -17.65 -17.07 12.8
endloop
endfacet
facet normal 0.8 0.6 0.06
outer loop
vertex -16.19 -18.75 6.4
vertex -20.59 -13.44 11.88
vertex -19.2 -15.33 12.28
endloop
endfacet
facet normal 0.75 0.66 -0.03
outer loop
vertex -16.19 -18.75 6.4
vertex -21 -13.56 0
vertex -20.59 -13.44 11.88
endloop
endfacet
facet normal 0.79 0.6 -0.1
outer loop
vertex -16.19 -18.75 6.4
vertex -18.53 -16.79 0
vertex -21 -13.56 0
endloop
endfacet
facet normal 0.68 0.73 -0.03
outer loop
vertex -16.19 -18.75 6.4
vertex -15.47 -19.64 0
vertex -18.53 -16.79 0
endloop
endfacet
facet normal 0.55 0.83 -0.05
outer loop
vertex -16.19 -18.75 6.4
vertex -11.93 -21.97 0
vertex -15.47 -19.64 0
endloop
endfacet
facet normal 0.54 0.84 0
outer loop
vertex -16.19 -18.75 6.4
vertex -11.88 -21.49 12.8
vertex -10.27 -22.55 6.4
endloop
endfacet
facet normal 0.54 0.84 -0.06
outer loop
vertex -16.19 -18.75 6.4
vertex -10.27 -22.55 6.4
vertex -11.93 -21.97 0
endloop
endfacet
facet normal 0.02 -0.26 -0.97
outer loop
vertex 4.45 -13.8 11.96
vertex 1.45 -17.21 12.8
vertex 1.45 -14.41 12.05
endloop
endfacet
facet normal 0 -0.24 -0.97
outer loop
vertex 17.65 -17.07 12.8
vertex 1.45 -17.21 12.8
vertex 4.45 -13.8 11.96
endloop
endfacet
facet normal 0 -0.17 -0.99
outer loop
vertex 19.2 -15.33 12.28
vertex 4.45 -13.8 11.96
vertex 8.02 -12.1 11.69
endloop
endfacet
facet normal -0.01 -0.28 -0.96
outer loop
vertex 19.2 -15.33 12.28
vertex 17.65 -17.07 12.8
vertex 4.45 -13.8 11.96
endloop
endfacet
facet normal -0.01 -0.2 -0.98
outer loop
vertex 20.59 -13.44 11.88
vertex 19.2 -15.33 12.28
vertex 8.02 -12.1 11.69
endloop
endfacet
facet normal 0 -0.11 -0.99
outer loop
vertex 20.6 -10.76 11.58
vertex 20.59 -13.44 11.88
vertex 8.02 -12.1 11.69
endloop
endfacet
facet normal -0.01 -0.03 -1
outer loop
vertex 20.6 -10.76 11.58
vertex 8.02 -12.1 11.69
vertex 10.99 -9.45 11.59
endloop
endfacet
facet normal 0 0.11 -0.99
outer loop
vertex 20.59 -7.08 11.8
vertex 10.99 -9.45 11.59
vertex 13.16 -6.13 11.94
endloop
endfacet
facet normal 0.01 0.06 -1
outer loop
vertex 20.59 -7.08 11.8
vertex 20.6 -10.76 11.58
vertex 10.99 -9.45 11.59
endloop
endfacet
facet normal -0.01 0.25 -0.97
outer loop
vertex 20.57 -4.21 12.4
vertex 13.16 -6.13 11.94
vertex 14.13 -3.3 12.68
endloop
endfacet
facet normal 0.01 0.2 -0.98
outer loop
vertex 20.57 -4.21 12.4
vertex 20.59 -7.08 11.8
vertex 13.16 -6.13 11.94
endloop
endfacet
facet normal 0 0.35 -0.94
outer loop
vertex 20.53 -1.45 13.38
vertex 14.13 -3.3 12.68
vertex 14.47 -1.45 13.38
endloop
endfacet
facet normal 0.01 0.33 -0.94
outer loop
vertex 20.53 -1.45 13.38
vertex 20.57 -4.21 12.4
vertex 14.13 -3.3 12.68
endloop
endfacet
facet normal 0 0.59 -0.81
outer loop
vertex -14.2 3.72 16.57
vertex -14.53 1.45 14.92
vertex -20.48 1.45 14.92
endloop
endfacet
facet normal -0.01 0.61 -0.79
outer loop
vertex -14.2 3.72 16.57
vertex -20.48 1.45 14.92
vertex -20.4 4.38 17.16
endloop
endfacet
facet normal -0.01 0.73 -0.68
outer loop
vertex -13.61 5.72 18.48
vertex -20.4 4.38 17.16
vertex -20.31 6.89 19.86
endloop
endfacet
facet normal 0 0.69 -0.72
outer loop
vertex -13.61 5.72 18.48
vertex -14.2 3.72 16.57
vertex -20.4 4.38 17.16
endloop
endfacet
facet normal -0.01 0.84 -0.54
outer loop
vertex -12.86 7.43 20.59
vertex -20.31 6.89 19.86
vertex -20.2 8.9 22.96
endloop
endfacet
facet normal 0.01 0.78 -0.63
outer loop
vertex -12.86 7.43 20.59
vertex -13.61 5.72 18.48
vertex -20.31 6.89 19.86
endloop
endfacet
facet normal 0 0.92 -0.39
outer loop
vertex -12.05 8.86 22.89
vertex -20.2 8.9 22.96
vertex -20.08 10.3 26.23
endloop
endfacet
facet normal 0 0.85 -0.53
outer loop
vertex -12.05 8.86 22.89
vertex -12.86 7.43 20.59
vertex -20.2 8.9 22.96
endloop
endfacet
facet normal -0.01 0.91 -0.41
outer loop
vertex -11.27 9.99 25.36
vertex -12.05 8.86 22.89
vertex -20.08 10.3 26.23
endloop
endfacet
facet normal -0.01 0.97 -0.24
outer loop
vertex -10.75 10.68 27.48
vertex -20.08 10.3 26.23
vertex -19.96 11.14 29.7
endloop
endfacet
facet normal 0 0.95 -0.31
outer loop
vertex -10.75 10.68 27.48
vertex -11.27 9.99 25.36
vertex -20.08 10.3 26.23
endloop
endfacet
facet normal 0 0.98 -0.2
outer loop
vertex -10.41 11.14 29.7
vertex -10.75 10.68 27.48
vertex -19.96 11.14 29.7
endloop
endfacet
facet normal 0 0.59 -0.81
outer loop
vertex 20.48 1.45 14.92
vertex 14.53 1.45 14.92
vertex 14.2 3.72 16.57
endloop
endfacet
facet normal 0 0.69 -0.72
outer loop
vertex 20.4 4.38 17.16
vertex 14.2 3.72 16.57
vertex 13.61 5.72 18.48
endloop
endfacet
facet normal 0.01 0.61 -0.79
outer loop
vertex 20.4 4.38 17.16
vertex 20.48 1.45 14.92
vertex 14.2 3.72 16.57
endloop
endfacet
facet normal -0.01 0.78 -0.63
outer loop
vertex 20.31 6.89 19.86
vertex 13.61 5.72 18.48
vertex 12.86 7.43 20.59
endloop
endfacet
facet normal 0.01 0.73 -0.68
outer loop
vertex 20.31 6.89 19.86
vertex 20.4 4.38 17.16
vertex 13.61 5.72 18.48
endloop
endfacet
facet normal 0 0.85 -0.53
outer loop
vertex 20.2 8.9 22.96
vertex 12.86 7.43 20.59
vertex 12.05 8.86 22.89
endloop
endfacet
facet normal 0.01 0.84 -0.54
outer loop
vertex 20.2 8.9 22.96
vertex 20.31 6.89 19.86
vertex 12.86 7.43 20.59
endloop
endfacet
facet normal 0.01 0.91 -0.41
outer loop
vertex 20.08 10.3 26.23
vertex 12.05 8.86 22.89
vertex 11.27 9.99 25.36
endloop
endfacet
facet normal 0 0.95 -0.31
outer loop
vertex 20.08 10.3 26.23
vertex 11.27 9.99 25.36
vertex 10.75 10.68 27.48
endloop
endfacet
facet normal 0 0.92 -0.39
outer loop
vertex 20.08 10.3 26.23
vertex 20.2 8.9 22.96
vertex 12.05 8.86 22.89
endloop
endfacet
facet normal 0 0.98 -0.2
outer loop
vertex 19.96 11.14 29.7
vertex 10.75 10.68 27.48
vertex 10.41 11.14 29.7
endloop
endfacet
facet normal 0.01 0.97 -0.24
outer loop
vertex 19.96 11.14 29.7
vertex 20.08 10.3 26.23
vertex 10.75 10.68 27.48
endloop
endfacet
facet normal -1 0 -0.03
outer loop
vertex 20.6 -10.76 11.58
vertex 21 -13.56 0
vertex 20.59 -13.44 11.88
endloop
endfacet
facet normal -1 0 -0.03
outer loop
vertex 20.59 -7.08 11.8
vertex 20.95 -1.45 1.35
vertex 21 -13.56 0
endloop
endfacet
facet normal -1 0 -0.03
outer loop
vertex 20.59 -7.08 11.8
vertex 21 -13.56 0
vertex 20.6 -10.76 11.58
endloop
endfacet
facet normal -1 0 -0.03
outer loop
vertex 20.57 -4.21 12.4
vertex 20.95 -1.45 1.35
vertex 20.59 -7.08 11.8
endloop
endfacet
facet normal -1 0 -0.03
outer loop
vertex 20.53 -1.45 13.38
vertex 20.95 -1.45 1.35
vertex 20.57 -4.21 12.4
endloop
endfacet
facet normal -1 0 -0.04
outer loop
vertex 21 13.56 0
vertex 20.95 -1.45 1.35
vertex 20.95 1.45 1.35
endloop
endfacet
facet normal -1 0 -0.04
outer loop
vertex 21 13.56 0
vertex 21 -13.56 0
vertex 20.95 -1.45 1.35
endloop
endfacet
facet normal -1 0 -0.03
outer loop
vertex 20.48 1.45 14.92
vertex 21 13.56 0
vertex 20.95 1.45 1.35
endloop
endfacet
facet normal -1 0 -0.04
outer loop
vertex 20.4 4.38 17.16
vertex 21 13.56 0
vertex 20.48 1.45 14.92
endloop
endfacet
facet normal -1 0 -0.03
outer loop
vertex 20.31 6.89 19.86
vertex 21 13.56 0
vertex 20.4 4.38 17.16
endloop
endfacet
facet normal -1 0 -0.03
outer loop
vertex 20.2 8.9 22.96
vertex 21 13.56 0
vertex 20.31 6.89 19.86
endloop
endfacet
facet normal -1 0 -0.04
outer loop
vertex 19.96 13.26 29.7
vertex 20.2 8.9 22.96
vertex 20.08 10.3 26.23
endloop
endfacet
facet normal -1 0 -0.03
outer loop
vertex 19.96 13.26 29.7
vertex 20.08 10.3 26.23
vertex 19.96 11.14 29.7
endloop
endfacet
facet normal -1 0 -0.04
outer loop
vertex 19.96 13.26 29.7
vertex 21 13.56 0
vertex 20.2 8.9 22.96
endloop
endfacet
facet normal 1 0 -0.03
outer loop
vertex -20.31 6.89 19.86
vertex -20.4 4.38 17.16
vertex -21 13.56 0
endloop
endfacet
facet normal 1 0 -0.03
outer loop
vertex -20.48 1.45 14.92
vertex -20.95 1.45 1.35
vertex -21 13.56 0
endloop
endfacet
facet normal 1 0 -0.04
outer loop
vertex -20.48 1.45 14.92
vertex -21 13.56 0
vertex -20.4 4.38 17.16
endloop
endfacet
facet normal 1 0 -0.04
outer loop
vertex -21 -13.56 0
vertex -20.95 1.45 1.35
vertex -20.95 -1.45 1.35
endloop
endfacet
facet normal 1 0 -0.04
outer loop
vertex -21 -13.56 0
vertex -21 13.56 0
vertex -20.95 1.45 1.35
endloop
endfacet
facet normal 1 0 -0.03
outer loop
vertex -20.2 8.9 22.96
vertex -20.31 6.89 19.86
vertex -21 13.56 0
endloop
endfacet
facet normal 1 0 -0.03
outer loop
vertex -20.56 -3.75 12.53
vertex -20.95 -1.45 1.35
vertex -20.53 -1.45 13.38
endloop
endfacet
facet normal 1 0 -0.04
outer loop
vertex -19.96 13.26 29.7
vertex -20.08 10.3 26.23
vertex -20.2 8.9 22.96
endloop
endfacet
facet normal 1 0 -0.04
outer loop
vertex -19.96 13.26 29.7
vertex -20.2 8.9 22.96
vertex -21 13.56 0
endloop
endfacet
facet normal 1 0 -0.03
outer loop
vertex -20.58 -6.13 11.95
vertex -20.95 -1.45 1.35
vertex -20.56 -3.75 12.53
endloop
endfacet
facet normal 1 0 -0.03
outer loop
vertex -19.96 11.14 29.7
vertex -20.08 10.3 26.23
vertex -19.96 13.26 29.7
endloop
endfacet
facet normal 1 0 -0.04
outer loop
vertex -20.59 -9.78 11.6
vertex -21 -13.56 0
vertex -20.95 -1.45 1.35
endloop
endfacet
facet normal 1 0 -0.03
outer loop
vertex -20.59 -9.78 11.6
vertex -20.95 -1.45 1.35
vertex -20.58 -6.13 11.95
endloop
endfacet
facet normal 1 0 -0.03
outer loop
vertex -20.59 -13.44 11.88
vertex -21 -13.56 0
vertex -20.59 -9.78 11.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.45 18.5 29.7
vertex -1.45 15.18 29.7
vertex -3.91 14.74 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.26 13.9 29.7
vertex -1.45 18.5 29.7
vertex -3.91 14.74 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.59 15.12 29.7
vertex -19.96 11.14 29.7
vertex -19.96 13.26 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.59 15.12 29.7
vertex -10.41 11.14 29.7
vertex -19.96 11.14 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.23 18.5 29.7
vertex -6.26 13.9 29.7
vertex -8.45 12.69 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.23 18.5 29.7
vertex -8.45 12.69 29.7
vertex -10.41 11.14 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.23 18.5 29.7
vertex -1.45 18.5 29.7
vertex -6.26 13.9 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17 16.88 29.7
vertex -15.23 18.5 29.7
vertex -10.41 11.14 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17 16.88 29.7
vertex -10.41 11.14 29.7
vertex -18.59 15.12 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.59 15.12 29.7
vertex 19.96 13.26 29.7
vertex 19.96 11.14 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10.41 11.14 29.7
vertex 17 16.88 29.7
vertex 18.59 15.12 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10.41 11.14 29.7
vertex 18.59 15.12 29.7
vertex 19.96 11.14 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.23 18.5 29.7
vertex 17 16.88 29.7
vertex 10.41 11.14 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.45 12.69 29.7
vertex 15.23 18.5 29.7
vertex 10.41 11.14 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.26 13.9 29.7
vertex 15.23 18.5 29.7
vertex 8.45 12.69 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.45 18.5 29.7
vertex 6.26 13.9 29.7
vertex 3.91 14.74 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.45 18.5 29.7
vertex 3.91 14.74 29.7
vertex 1.45 15.18 29.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.45 18.5 29.7
vertex 15.23 18.5 29.7
vertex 6.26 13.9 29.7
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex -1.45 18.5 29.7
vertex -13.34 20 28.21
vertex -9.01 22.38 25.82
endloop
endfacet
facet normal 0 -0.7 -0.71
outer loop
vertex -1.45 18.5 29.7
vertex -15.23 18.5 29.7
vertex -13.34 20 28.21
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex -4.72 23.71 24.49
vertex -1.45 18.5 29.7
vertex -9.01 22.38 25.82
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex -1.45 24.12 24.08
vertex -1.45 18.5 29.7
vertex -4.72 23.71 24.49
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex 4.2 23.78 24.42
vertex 1.45 18.5 29.7
vertex 1.45 24.12 24.08
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex 6.89 23.12 25.08
vertex 1.45 18.5 29.7
vertex 4.2 23.78 24.42
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex 9.57 22.11 26.09
vertex 1.45 18.5 29.7
vertex 6.89 23.12 25.08
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex 12.38 20.6 27.6
vertex 15.23 18.5 29.7
vertex 1.45 18.5 29.7
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex 12.38 20.6 27.6
vertex 1.45 18.5 29.7
vertex 9.57 22.11 26.09
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.45 -17.17 12.8
vertex -1.45 -14.41 12.05
vertex -1.45 -13.94 1.35
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.45 -17.17 12.8
vertex -1.45 -13.94 1.35
vertex -1.45 -24.92 1.35
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.45 -24.51 12.8
vertex -1.45 -17.17 12.8
vertex -1.45 -24.92 1.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.45 -13.94 1.35
vertex 1.45 -24.91 1.35
vertex -1.45 -24.92 1.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.45 -13.94 1.35
vertex 1.45 -13.94 1.35
vertex -1.45 -24.92 1.35
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.45 -17.21 12.8
vertex 1.45 -24.51 12.8
vertex 1.45 -24.91 1.35
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.45 -17.21 12.8
vertex 1.45 -24.91 1.35
vertex 1.45 -13.94 1.35
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.45 -14.41 12.05
vertex 1.45 -17.21 12.8
vertex 1.45 -13.94 1.35
endloop
endfacet
facet normal 0.92 0 0.4
outer loop
vertex 13.94 1.45 1.35
vertex 13.94 -1.45 1.35
vertex 14.07 0.31 1.05
endloop
endfacet
facet normal 0.95 0.18 -0.26
outer loop
vertex 13.34 4.26 1.05
vertex 13.94 1.45 1.35
vertex 14.07 0.31 1.05
endloop
endfacet
facet normal 0.14 0.96 -0.25
outer loop
vertex 1.45 13.94 1.35
vertex 3.53 13.55 1.05
vertex 0.33 14.03 1.05
endloop
endfacet
facet normal 0 0.96 0.29
outer loop
vertex -1.45 13.94 1.35
vertex 1.45 13.94 1.35
vertex 0.33 14.03 1.05
endloop
endfacet
facet normal -0.1 0.95 -0.29
outer loop
vertex -2.83 13.71 1.05
vertex -1.45 13.94 1.35
vertex 0.33 14.03 1.05
endloop
endfacet
facet normal 0.62 0.78 -0.07
outer loop
vertex 8.45 12.69 29.7
vertex 10.41 11.14 29.7
vertex 10.75 10.68 27.48
endloop
endfacet
facet normal -0.95 0.09 -0.28
outer loop
vertex -14.03 -0.37 1.05
vertex -13.94 1.45 1.35
vertex -13.72 2.79 1.05
endloop
endfacet
facet normal -0.96 0 0.29
outer loop
vertex -13.94 -1.45 1.35
vertex -13.94 1.45 1.35
vertex -14.03 -0.37 1.05
endloop
endfacet
facet normal -0.96 -0.15 -0.24
outer loop
vertex -13.54 -3.56 1.05
vertex -13.94 -1.45 1.35
vertex -14.03 -0.37 1.05
endloop
endfacet
facet normal -0.62 0.78 -0.07
outer loop
vertex -10.41 11.14 29.7
vertex -8.45 12.69 29.7
vertex -10.75 10.68 27.48
endloop
endfacet
facet normal -0.2 -0.98 -0.09
outer loop
vertex -1.45 -13.94 1.35
vertex -4.22 -13.35 1.05
vertex -0.97 -14.01 1.05
endloop
endfacet
facet normal 0 -0.97 0.23
outer loop
vertex -0.97 -14.01 1.05
vertex 1.45 -13.94 1.35
vertex -1.45 -13.94 1.35
endloop
endfacet
facet normal 0.09 -0.83 -0.55
outer loop
vertex 3.87 -13.47 1.05
vertex 1.45 -13.94 1.35
vertex -0.97 -14.01 1.05
endloop
endfacet
facet normal 0.94 -0.13 -0.33
outer loop
vertex 13.94 -1.45 1.35
vertex 13.56 -3.49 1.05
vertex 14.07 0.31 1.05
endloop
endfacet
facet normal 0.97 0.22 -0.04
outer loop
vertex 13.45 4.9 8.21
vertex 14.53 1.45 14.92
vertex 13.94 1.45 1.35
endloop
endfacet
facet normal 0.92 0.38 -0.05
outer loop
vertex 13.45 4.9 8.21
vertex 13.34 4.26 1.05
vertex 12.46 6.39 1.05
endloop
endfacet
facet normal 0.98 0.21 -0.03
outer loop
vertex 13.45 4.9 8.21
vertex 13.94 1.45 1.35
vertex 13.34 4.26 1.05
endloop
endfacet
facet normal 0.85 0.53 -0.03
outer loop
vertex 10.96 9.2 8.21
vertex 12.46 6.39 1.05
vertex 11.2 8.4 1.05
endloop
endfacet
facet normal 0.74 0.67 -0.05
outer loop
vertex 10.96 9.2 8.21
vertex 11.2 8.4 1.05
vertex 9.61 10.18 1.05
endloop
endfacet
facet normal 0.87 0.5 -0.02
outer loop
vertex 10.96 9.2 8.21
vertex 13.45 4.9 8.21
vertex 12.46 6.39 1.05
endloop
endfacet
facet normal 0.95 0.31 -0.03
outer loop
vertex 13.74 5 15.38
vertex 13.61 5.72 18.48
vertex 14.2 3.72 16.57
endloop
endfacet
facet normal 0.97 0.22 -0.04
outer loop
vertex 13.74 5 15.38
vertex 14.53 1.45 14.92
vertex 13.45 4.9 8.21
endloop
endfacet
facet normal 0.86 0.5 -0.04
outer loop
vertex 13.74 5 15.38
vertex 13.45 4.9 8.21
vertex 10.96 9.2 8.21
endloop
endfacet
facet normal 0.96 0.23 -0.12
outer loop
vertex 13.74 5 15.38
vertex 14.2 3.72 16.57
vertex 14.53 1.45 14.92
endloop
endfacet
facet normal 0.62 0.78 -0.03
outer loop
vertex 7.15 12.4 8.17
vertex 9.61 10.18 1.05
vertex 7.74 11.67 1.05
endloop
endfacet
facet normal 0.48 0.88 -0.05
outer loop
vertex 7.15 12.4 8.17
vertex 7.74 11.67 1.05
vertex 5.68 12.8 1.05
endloop
endfacet
facet normal 0.33 0.94 -0.01
outer loop
vertex 7.15 12.4 8.17
vertex 5.68 12.8 1.05
vertex 3.53 13.55 1.05
endloop
endfacet
facet normal 0.19 0.98 0.06
outer loop
vertex 7.15 12.4 8.17
vertex 3.53 13.55 1.05
vertex 1.45 13.94 1.35
endloop
endfacet
facet normal 0.64 0.77 -0.02
outer loop
vertex 7.15 12.4 8.17
vertex 10.96 9.2 8.21
vertex 9.61 10.18 1.05
endloop
endfacet
facet normal 0.87 0.49 -0.09
outer loop
vertex 11.2 9.4 15.38
vertex 12.86 7.43 20.59
vertex 13.61 5.72 18.48
endloop
endfacet
facet normal 0.86 0.5 -0.08
outer loop
vertex 11.2 9.4 15.38
vertex 13.61 5.72 18.48
vertex 13.74 5 15.38
endloop
endfacet
facet normal 0.87 0.5 -0.04
outer loop
vertex 11.2 9.4 15.38
vertex 13.74 5 15.38
vertex 10.96 9.2 8.21
endloop
endfacet
facet normal 0.64 0.76 -0.04
outer loop
vertex 7.15 12.4 8.17
vertex 11.2 9.4 15.38
vertex 10.96 9.2 8.21
endloop
endfacet
facet normal 0.31 0.95 -0.04
outer loop
vertex 7.15 12.4 8.17
vertex 1.45 13.94 1.35
vertex 1.45 15.18 29.7
endloop
endfacet
facet normal 0.79 0.61 -0.1
outer loop
vertex 11.44 9.6 22.54
vertex 12.05 8.86 22.89
vertex 12.86 7.43 20.59
endloop
endfacet
facet normal 0.78 0.62 -0.04
outer loop
vertex 11.44 9.6 22.54
vertex 11.27 9.99 25.36
vertex 12.05 8.86 22.89
endloop
endfacet
facet normal 0.82 0.57 -0.04
outer loop
vertex 11.44 9.6 22.54
vertex 12.86 7.43 20.59
vertex 11.2 9.4 15.38
endloop
endfacet
facet normal 0.65 0.75 -0.09
outer loop
vertex 7.47 12.94 22.54
vertex 10.75 10.68 27.48
vertex 11.27 9.99 25.36
endloop
endfacet
facet normal 0.3 0.95 -0.04
outer loop
vertex 7.47 12.94 22.54
vertex 7.15 12.4 8.17
vertex 1.45 15.18 29.7
endloop
endfacet
facet normal 0.64 0.76 -0.07
outer loop
vertex 7.47 12.94 22.54
vertex 11.27 9.99 25.36
vertex 11.44 9.6 22.54
endloop
endfacet
facet normal 0.64 0.76 -0.04
outer loop
vertex 7.47 12.94 22.54
vertex 11.44 9.6 22.54
vertex 11.2 9.4 15.38
endloop
endfacet
facet normal 0.64 0.76 -0.04
outer loop
vertex 7.47 12.94 22.54
vertex 11.2 9.4 15.38
vertex 7.15 12.4 8.17
endloop
endfacet
facet normal 0.62 0.78 -0.06
outer loop
vertex 7.47 12.94 22.54
vertex 8.45 12.69 29.7
vertex 10.75 10.68 27.48
endloop
endfacet
facet normal 0.48 0.87 -0.04
outer loop
vertex 7.47 12.94 22.54
vertex 6.26 13.9 29.7
vertex 8.45 12.69 29.7
endloop
endfacet
facet normal 0.34 0.94 -0.07
outer loop
vertex 7.47 12.94 22.54
vertex 3.91 14.74 29.7
vertex 6.26 13.9 29.7
endloop
endfacet
facet normal 0.17 0.97 -0.16
outer loop
vertex 7.47 12.94 22.54
vertex 1.45 15.18 29.7
vertex 3.91 14.74 29.7
endloop
endfacet
facet normal -0.28 0.96 0.01
outer loop
vertex -7.15 12.4 8.17
vertex -2.83 13.71 1.05
vertex -4.99 13.08 1.05
endloop
endfacet
facet normal -0.43 0.9 -0.05
outer loop
vertex -7.15 12.4 8.17
vertex -4.99 13.08 1.05
vertex -7.09 12.07 1.05
endloop
endfacet
facet normal -0.58 0.82 -0.04
outer loop
vertex -7.15 12.4 8.17
vertex -7.09 12.07 1.05
vertex -9.03 10.7 1.05
endloop
endfacet
facet normal -0.18 0.98 0.07
outer loop
vertex -7.15 12.4 8.17
vertex -1.45 13.94 1.35
vertex -2.83 13.71 1.05
endloop
endfacet
facet normal -0.64 0.77 -0.01
outer loop
vertex -10.96 9.2 8.21
vertex -7.15 12.4 8.17
vertex -9.03 10.7 1.05
endloop
endfacet
facet normal -0.71 0.7 -0.04
outer loop
vertex -10.96 9.2 8.21
vertex -9.03 10.7 1.05
vertex -10.72 9 1.05
endloop
endfacet
facet normal -0.82 0.57 -0.04
outer loop
vertex -10.96 9.2 8.21
vertex -10.72 9 1.05
vertex -12.09 7.05 1.05
endloop
endfacet
facet normal -0.31 0.95 -0.04
outer loop
vertex -7.15 12.4 8.17
vertex -1.45 15.18 29.7
vertex -1.45 13.94 1.35
endloop
endfacet
facet normal -0.9 0.43 -0.04
outer loop
vertex -13.45 4.9 8.21
vertex -12.09 7.05 1.05
vertex -13.09 4.95 1.05
endloop
endfacet
facet normal -0.96 0.28 -0.05
outer loop
vertex -13.45 4.9 8.21
vertex -13.09 4.95 1.05
vertex -13.72 2.79 1.05
endloop
endfacet
facet normal -0.87 0.5 -0.01
outer loop
vertex -13.45 4.9 8.21
vertex -10.96 9.2 8.21
vertex -12.09 7.05 1.05
endloop
endfacet
facet normal -0.97 0.22 -0.04
outer loop
vertex -13.45 4.9 8.21
vertex -13.94 1.45 1.35
vertex -14.53 1.45 14.92
endloop
endfacet
facet normal -0.99 0.16 -0.01
outer loop
vertex -13.45 4.9 8.21
vertex -13.72 2.79 1.05
vertex -13.94 1.45 1.35
endloop
endfacet
facet normal -0.64 0.76 -0.04
outer loop
vertex -11.2 9.4 15.38
vertex -7.15 12.4 8.17
vertex -10.96 9.2 8.21
endloop
endfacet
facet normal -0.86 0.5 -0.04
outer loop
vertex -11.2 9.4 15.38
vertex -10.96 9.2 8.21
vertex -13.45 4.9 8.21
endloop
endfacet
facet normal -0.87 0.49 -0.09
outer loop
vertex -11.2 9.4 15.38
vertex -13.61 5.72 18.48
vertex -12.86 7.43 20.59
endloop
endfacet
facet normal -0.62 0.78 -0.06
outer loop
vertex -7.47 12.94 22.54
vertex -10.75 10.68 27.48
vertex -8.45 12.69 29.7
endloop
endfacet
facet normal -0.64 0.76 -0.04
outer loop
vertex -7.47 12.94 22.54
vertex -7.15 12.4 8.17
vertex -11.2 9.4 15.38
endloop
endfacet
facet normal -0.3 0.95 -0.04
outer loop
vertex -7.47 12.94 22.54
vertex -1.45 15.18 29.7
vertex -7.15 12.4 8.17
endloop
endfacet
facet normal -0.65 0.75 -0.09
outer loop
vertex -7.47 12.94 22.54
vertex -11.27 9.99 25.36
vertex -10.75 10.68 27.48
endloop
endfacet
facet normal -0.17 0.97 -0.16
outer loop
vertex -7.47 12.94 22.54
vertex -3.91 14.74 29.7
vertex -1.45 15.18 29.7
endloop
endfacet
facet normal -0.34 0.94 -0.07
outer loop
vertex -7.47 12.94 22.54
vertex -6.26 13.9 29.7
vertex -3.91 14.74 29.7
endloop
endfacet
facet normal -0.48 0.87 -0.04
outer loop
vertex -7.47 12.94 22.54
vertex -8.45 12.69 29.7
vertex -6.26 13.9 29.7
endloop
endfacet
facet normal -0.86 0.5 -0.08
outer loop
vertex -13.74 5 15.38
vertex -13.61 5.72 18.48
vertex -11.2 9.4 15.38
endloop
endfacet
facet normal -0.97 0.22 -0.04
outer loop
vertex -13.74 5 15.38
vertex -13.45 4.9 8.21
vertex -14.53 1.45 14.92
endloop
endfacet
facet normal -0.87 0.5 -0.04
outer loop
vertex -13.74 5 15.38
vertex -11.2 9.4 15.38
vertex -13.45 4.9 8.21
endloop
endfacet
facet normal -0.96 0.23 -0.12
outer loop
vertex -13.74 5 15.38
vertex -14.53 1.45 14.92
vertex -14.2 3.72 16.57
endloop
endfacet
facet normal -0.95 0.31 -0.03
outer loop
vertex -13.74 5 15.38
vertex -14.2 3.72 16.57
vertex -13.61 5.72 18.48
endloop
endfacet
facet normal -0.64 0.76 -0.04
outer loop
vertex -11.44 9.6 22.54
vertex -7.47 12.94 22.54
vertex -11.2 9.4 15.38
endloop
endfacet
facet normal -0.82 0.57 -0.04
outer loop
vertex -11.44 9.6 22.54
vertex -11.2 9.4 15.38
vertex -12.86 7.43 20.59
endloop
endfacet
facet normal -0.64 0.76 -0.07
outer loop
vertex -11.44 9.6 22.54
vertex -11.27 9.99 25.36
vertex -7.47 12.94 22.54
endloop
endfacet
facet normal -0.79 0.61 -0.1
outer loop
vertex -11.44 9.6 22.54
vertex -12.86 7.43 20.59
vertex -12.05 8.86 22.89
endloop
endfacet
facet normal -0.78 0.62 -0.04
outer loop
vertex -11.44 9.6 22.54
vertex -12.05 8.86 22.89
vertex -11.27 9.99 25.36
endloop
endfacet
facet normal -0.98 -0.18 -0.02
outer loop
vertex -13.45 -4.9 8.21
vertex -13.94 -1.45 1.35
vertex -13.54 -3.56 1.05
endloop
endfacet
facet normal -0.94 -0.33 -0.05
outer loop
vertex -13.45 -4.9 8.21
vertex -13.54 -3.56 1.05
vertex -12.78 -5.71 1.05
endloop
endfacet
facet normal -0.88 -0.48 -0.03
outer loop
vertex -13.45 -4.9 8.21
vertex -12.78 -5.71 1.05
vertex -11.65 -7.77 1.05
endloop
endfacet
facet normal -0.92 -0.38 -0.03
outer loop
vertex -13.45 -4.9 8.21
vertex -12.85 -6.66 11.86
vertex -13.97 -3.99 12.44
endloop
endfacet
facet normal -0.98 -0.16 -0.09
outer loop
vertex -13.45 -4.9 8.21
vertex -13.97 -3.99 12.44
vertex -14.47 -1.45 13.38
endloop
endfacet
facet normal -0.97 -0.22 -0.04
outer loop
vertex -13.45 -4.9 8.21
vertex -14.47 -1.45 13.38
vertex -13.94 -1.45 1.35
endloop
endfacet
facet normal -0.78 -0.62 -0.05
outer loop
vertex -10.96 -9.2 8.21
vertex -11.65 -7.77 1.05
vertex -10.15 -9.64 1.05
endloop
endfacet
facet normal -0.66 -0.75 -0.03
outer loop
vertex -10.96 -9.2 8.21
vertex -10.15 -9.64 1.05
vertex -8.36 -11.23 1.05
endloop
endfacet
facet normal -0.87 -0.5 -0.02
outer loop
vertex -10.96 -9.2 8.21
vertex -13.45 -4.9 8.21
vertex -11.65 -7.77 1.05
endloop
endfacet
facet normal -0.86 -0.5 -0.1
outer loop
vertex -10.96 -9.2 8.21
vertex -12.85 -6.66 11.86
vertex -13.45 -4.9 8.21
endloop
endfacet
facet normal -0.75 -0.66 -0.03
outer loop
vertex -10.96 -9.2 8.21
vertex -9.79 -10.68 11.6
vertex -11.78 -8.4 11.66
endloop
endfacet
facet normal -0.85 -0.52 -0.08
outer loop
vertex -10.96 -9.2 8.21
vertex -11.78 -8.4 11.66
vertex -12.85 -6.66 11.86
endloop
endfacet
facet normal -0.64 -0.76 -0.11
outer loop
vertex -7.16 -12.4 8.21
vertex -9.79 -10.68 11.6
vertex -10.96 -9.2 8.21
endloop
endfacet
facet normal -0.52 -0.85 -0.05
outer loop
vertex -7.16 -12.4 8.21
vertex -8.36 -11.23 1.05
vertex -6.35 -12.47 1.05
endloop
endfacet
facet normal -0.38 -0.92 -0.03
outer loop
vertex -7.16 -12.4 8.21
vertex -6.35 -12.47 1.05
vertex -4.22 -13.35 1.05
endloop
endfacet
facet normal -0.42 -0.91 -0.04
outer loop
vertex -7.16 -12.4 8.21
vertex -4.53 -13.77 11.94
vertex -7.26 -12.51 11.75
endloop
endfacet
facet normal -0.58 -0.81 -0.04
outer loop
vertex -7.16 -12.4 8.21
vertex -7.26 -12.51 11.75
vertex -9.79 -10.68 11.6
endloop
endfacet
facet normal -0.64 -0.76 -0.02
outer loop
vertex -7.16 -12.4 8.21
vertex -10.96 -9.2 8.21
vertex -8.36 -11.23 1.05
endloop
endfacet
facet normal -0.34 -0.94 -0.02
outer loop
vertex -2.49 -14.1 8.21
vertex -7.16 -12.4 8.21
vertex -4.22 -13.35 1.05
endloop
endfacet
facet normal -0.2 -0.98 -0.05
outer loop
vertex -2.49 -14.1 8.21
vertex -4.22 -13.35 1.05
vertex -1.45 -13.94 1.35
endloop
endfacet
facet normal -0.13 -0.99 -0.04
outer loop
vertex -2.49 -14.1 8.21
vertex -1.45 -13.94 1.35
vertex -1.45 -14.41 12.05
endloop
endfacet
facet normal -0.2 -0.98 -0.02
outer loop
vertex -2.49 -14.1 8.21
vertex -1.45 -14.41 12.05
vertex -4.53 -13.77 11.94
endloop
endfacet
facet normal -0.34 -0.93 -0.1
outer loop
vertex -2.49 -14.1 8.21
vertex -4.53 -13.77 11.94
vertex -7.16 -12.4 8.21
endloop
endfacet
facet normal 0.2 -0.98 -0.03
outer loop
vertex 2.49 -14.1 8.21
vertex 4.45 -13.8 11.96
vertex 1.45 -14.41 12.05
endloop
endfacet
facet normal 0.13 -0.99 -0.04
outer loop
vertex 2.49 -14.1 8.21
vertex 1.45 -14.41 12.05
vertex 1.45 -13.94 1.35
endloop
endfacet
facet normal 0.18 -0.98 -0.05
outer loop
vertex 2.49 -14.1 8.21
vertex 1.45 -13.94 1.35
vertex 3.87 -13.47 1.05
endloop
endfacet
facet normal 0.34 -0.94 -0.02
outer loop
vertex 7.16 -12.4 8.21
vertex 2.49 -14.1 8.21
vertex 3.87 -13.47 1.05
endloop
endfacet
facet normal 0.34 -0.93 -0.1
outer loop
vertex 7.16 -12.4 8.21
vertex 4.45 -13.8 11.96
vertex 2.49 -14.1 8.21
endloop
endfacet
facet normal 0.37 -0.93 -0.03
outer loop
vertex 7.16 -12.4 8.21
vertex 3.87 -13.47 1.05
vertex 6.43 -12.44 1.05
endloop
endfacet
facet normal 0.53 -0.85 -0.05
outer loop
vertex 7.16 -12.4 8.21
vertex 6.43 -12.44 1.05
vertex 8.43 -11.18 1.05
endloop
endfacet
facet normal 0.43 -0.9 -0.03
outer loop
vertex 7.16 -12.4 8.21
vertex 8.02 -12.1 11.69
vertex 4.45 -13.8 11.96
endloop
endfacet
facet normal 0.67 -0.74 -0.03
outer loop
vertex 10.96 -9.2 8.21
vertex 8.43 -11.18 1.05
vertex 10.21 -9.58 1.05
endloop
endfacet
facet normal 0.78 -0.62 -0.05
outer loop
vertex 10.96 -9.2 8.21
vertex 10.21 -9.58 1.05
vertex 11.69 -7.7 1.05
endloop
endfacet
facet normal 0.64 -0.76 -0.02
outer loop
vertex 10.96 -9.2 8.21
vertex 7.16 -12.4 8.21
vertex 8.43 -11.18 1.05
endloop
endfacet
facet normal 0.84 -0.54 -0.05
outer loop
vertex 10.96 -9.2 8.21
vertex 13.16 -6.13 11.94
vertex 10.99 -9.45 11.59
endloop
endfacet
facet normal 0.66 -0.75 -0.06
outer loop
vertex 10.96 -9.2 8.21
vertex 10.99 -9.45 11.59
vertex 8.02 -12.1 11.69
endloop
endfacet
facet normal 0.64 -0.76 -0.09
outer loop
vertex 10.96 -9.2 8.21
vertex 8.02 -12.1 11.69
vertex 7.16 -12.4 8.21
endloop
endfacet
facet normal 0.86 -0.5 -0.1
outer loop
vertex 13.45 -4.9 8.21
vertex 13.16 -6.13 11.94
vertex 10.96 -9.2 8.21
endloop
endfacet
facet normal 0.88 -0.48 -0.03
outer loop
vertex 13.45 -4.9 8.21
vertex 11.69 -7.7 1.05
vertex 12.81 -5.64 1.05
endloop
endfacet
facet normal 0.94 -0.33 -0.05
outer loop
vertex 13.45 -4.9 8.21
vertex 12.81 -5.64 1.05
vertex 13.56 -3.49 1.05
endloop
endfacet
facet normal 0.97 -0.22 -0.04
outer loop
vertex 13.45 -4.9 8.21
vertex 13.94 -1.45 1.35
vertex 14.47 -1.45 13.38
endloop
endfacet
facet normal 0.98 -0.14 -0.1
outer loop
vertex 13.45 -4.9 8.21
vertex 14.47 -1.45 13.38
vertex 14.13 -3.3 12.68
endloop
endfacet
facet normal 0.95 -0.32 -0.03
outer loop
vertex 13.45 -4.9 8.21
vertex 14.13 -3.3 12.68
vertex 13.16 -6.13 11.94
endloop
endfacet
facet normal 0.87 -0.5 -0.02
outer loop
vertex 13.45 -4.9 8.21
vertex 10.96 -9.2 8.21
vertex 11.69 -7.7 1.05
endloop
endfacet
facet normal 0.98 -0.18 -0.02
outer loop
vertex 13.45 -4.9 8.21
vertex 13.56 -3.49 1.05
vertex 13.94 -1.45 1.35
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -14.53 1.45 14.92
vertex -13.94 1.45 1.35
vertex -20.95 1.45 1.35
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -20.48 1.45 14.92
vertex -14.53 1.45 14.92
vertex -20.95 1.45 1.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -20.95 1.45 1.35
vertex -13.94 1.45 1.35
vertex -13.94 -1.45 1.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -20.95 1.45 1.35
vertex -13.94 -1.45 1.35
vertex -20.95 -1.45 1.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -14.47 -1.45 13.38
vertex -20.53 -1.45 13.38
vertex -20.95 -1.45 1.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -14.47 -1.45 13.38
vertex -20.95 -1.45 1.35
vertex -13.94 -1.45 1.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 14.47 -1.45 13.38
vertex 13.94 -1.45 1.35
vertex 20.95 -1.45 1.35
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 20.53 -1.45 13.38
vertex 14.47 -1.45 13.38
vertex 20.95 -1.45 1.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.51 -6.61 1.05
vertex 11.69 -7.7 1.05
vertex 10.21 -9.58 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.25 -7.81 1.05
vertex 10.21 -9.58 1.05
vertex 8.43 -11.18 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.25 -7.81 1.05
vertex 7.51 -6.61 1.05
vertex 10.21 -9.58 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.54 -5.2 1.05
vertex 12.81 -5.64 1.05
vertex 11.69 -7.7 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.54 -5.2 1.05
vertex 11.69 -7.7 1.05
vertex 7.51 -6.61 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.79 -8.78 1.05
vertex 8.43 -11.18 1.05
vertex 6.43 -12.44 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.79 -8.78 1.05
vertex 6.25 -7.81 1.05
vertex 8.43 -11.18 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.31 -3.64 1.05
vertex 13.56 -3.49 1.05
vertex 12.81 -5.64 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.31 -3.64 1.05
vertex 12.81 -5.64 1.05
vertex 8.54 -5.2 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.2 -9.48 1.05
vertex 6.43 -12.44 1.05
vertex 3.87 -13.47 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.2 -9.48 1.05
vertex 4.79 -8.78 1.05
vertex 6.43 -12.44 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.8 -1.97 1.05
vertex 13.56 -3.49 1.05
vertex 9.31 -3.64 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.8 -1.97 1.05
vertex 14.07 0.31 1.05
vertex 13.56 -3.49 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.5 -9.89 1.05
vertex 3.2 -9.48 1.05
vertex 3.87 -13.47 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.5 -9.89 1.05
vertex 3.87 -13.47 1.05
vertex -0.97 -14.01 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10 -0.24 1.05
vertex 14.07 0.31 1.05
vertex 9.8 -1.97 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.24 -10 1.05
vertex 1.5 -9.89 1.05
vertex -0.97 -14.01 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.89 1.5 1.05
vertex 13.34 4.26 1.05
vertex 14.07 0.31 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.89 1.5 1.05
vertex 14.07 0.31 1.05
vertex 10 -0.24 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.97 -9.8 1.05
vertex -0.24 -10 1.05
vertex -0.97 -14.01 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.97 -9.8 1.05
vertex -0.97 -14.01 1.05
vertex -4.22 -13.35 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.48 3.2 1.05
vertex 13.34 4.26 1.05
vertex 9.89 1.5 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12.46 6.39 1.05
vertex 13.34 4.26 1.05
vertex 9.48 3.2 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.64 -9.31 1.05
vertex -4.22 -13.35 1.05
vertex -6.35 -12.47 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.64 -9.31 1.05
vertex -1.97 -9.8 1.05
vertex -4.22 -13.35 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.78 4.79 1.05
vertex 12.46 6.39 1.05
vertex 9.48 3.2 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.2 -8.54 1.05
vertex -3.64 -9.31 1.05
vertex -6.35 -12.47 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.36 -11.23 1.05
vertex -5.2 -8.54 1.05
vertex -6.35 -12.47 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11.2 8.4 1.05
vertex 12.46 6.39 1.05
vertex 8.78 4.79 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.81 6.25 1.05
vertex 11.2 8.4 1.05
vertex 8.78 4.79 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.61 -7.51 1.05
vertex -5.2 -8.54 1.05
vertex -8.36 -11.23 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.15 -9.64 1.05
vertex -6.61 -7.51 1.05
vertex -8.36 -11.23 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.61 10.18 1.05
vertex 11.2 8.4 1.05
vertex 7.81 6.25 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.61 7.51 1.05
vertex 9.61 10.18 1.05
vertex 7.81 6.25 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.81 -6.25 1.05
vertex -6.61 -7.51 1.05
vertex -10.15 -9.64 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -11.65 -7.77 1.05
vertex -7.81 -6.25 1.05
vertex -10.15 -9.64 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.74 11.67 1.05
vertex 6.61 7.51 1.05
vertex 5.2 8.54 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.74 11.67 1.05
vertex 9.61 10.18 1.05
vertex 6.61 7.51 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.78 -4.79 1.05
vertex -7.81 -6.25 1.05
vertex -11.65 -7.77 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.78 -5.71 1.05
vertex -9.48 -3.2 1.05
vertex -8.78 -4.79 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.78 -5.71 1.05
vertex -8.78 -4.79 1.05
vertex -11.65 -7.77 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.68 12.8 1.05
vertex 5.2 8.54 1.05
vertex 3.64 9.31 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.68 12.8 1.05
vertex 7.74 11.67 1.05
vertex 5.2 8.54 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.54 -3.56 1.05
vertex -9.48 -3.2 1.05
vertex -12.78 -5.71 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.54 -3.56 1.05
vertex -9.89 -1.5 1.05
vertex -9.48 -3.2 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.53 13.55 1.05
vertex 3.64 9.31 1.05
vertex 1.97 9.8 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.53 13.55 1.05
vertex 5.68 12.8 1.05
vertex 3.64 9.31 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -14.03 -0.37 1.05
vertex -10 0.24 1.05
vertex -9.89 -1.5 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -14.03 -0.37 1.05
vertex -9.89 -1.5 1.05
vertex -13.54 -3.56 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.33 14.03 1.05
vertex 1.97 9.8 1.05
vertex 0.24 10 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.33 14.03 1.05
vertex 3.53 13.55 1.05
vertex 1.97 9.8 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -14.03 -0.37 1.05
vertex -9.8 1.97 1.05
vertex -10 0.24 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.33 14.03 1.05
vertex 0.24 10 1.05
vertex -1.5 9.89 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.72 2.79 1.05
vertex -9.8 1.97 1.05
vertex -14.03 -0.37 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.83 13.71 1.05
vertex 0.33 14.03 1.05
vertex -1.5 9.89 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.83 13.71 1.05
vertex -1.5 9.89 1.05
vertex -3.2 9.48 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.09 4.95 1.05
vertex -9.8 1.97 1.05
vertex -13.72 2.79 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.09 4.95 1.05
vertex -9.31 3.64 1.05
vertex -9.8 1.97 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.99 13.08 1.05
vertex -3.2 9.48 1.05
vertex -4.79 8.78 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.99 13.08 1.05
vertex -2.83 13.71 1.05
vertex -3.2 9.48 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.09 7.05 1.05
vertex -9.31 3.64 1.05
vertex -13.09 4.95 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.09 7.05 1.05
vertex -8.54 5.2 1.05
vertex -9.31 3.64 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.09 12.07 1.05
vertex -4.99 13.08 1.05
vertex -4.79 8.78 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.09 12.07 1.05
vertex -4.79 8.78 1.05
vertex -6.25 7.81 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.72 9 1.05
vertex -8.54 5.2 1.05
vertex -12.09 7.05 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.72 9 1.05
vertex -7.51 6.61 1.05
vertex -8.54 5.2 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.03 10.7 1.05
vertex -7.09 12.07 1.05
vertex -6.25 7.81 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.03 10.7 1.05
vertex -7.51 6.61 1.05
vertex -10.72 9 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.03 10.7 1.05
vertex -6.25 7.81 1.05
vertex -7.51 6.61 1.05
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.94 -1.45 1.35
vertex 20.95 1.45 1.35
vertex 20.95 -1.45 1.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.94 1.45 1.35
vertex 20.95 1.45 1.35
vertex 13.94 -1.45 1.35
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 14.53 1.45 14.92
vertex 20.48 1.45 14.92
vertex 20.95 1.45 1.35
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 14.53 1.45 14.92
vertex 20.95 1.45 1.35
vertex 13.94 1.45 1.35
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.45 24.12 24.08
vertex 1.45 18.5 29.7
vertex 1.45 15.18 29.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.45 24.12 24.08
vertex 1.45 15.18 29.7
vertex 1.45 13.94 1.35
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 1.45 24.12 24.08
vertex 1.45 13.94 1.35
vertex 1.45 24.91 1.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.45 24.91 1.35
vertex 1.45 13.94 1.35
vertex -1.45 13.94 1.35
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.45 24.91 1.35
vertex 1.45 24.91 1.35
vertex 1.45 13.94 1.35
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.45 24.12 24.08
vertex -1.45 24.91 1.35
vertex -1.45 13.94 1.35
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.45 15.18 29.7
vertex -1.45 18.5 29.7
vertex -1.45 24.12 24.08
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -1.45 15.18 29.7
vertex -1.45 24.12 24.08
vertex -1.45 13.94 1.35
endloop
endfacet
facet normal 0.83 0.55 0
outer loop
vertex 7.81 6.25 1.05
vertex 8.78 4.79 1.05
vertex 8.77 4.8 -7.46
endloop
endfacet
facet normal 0.83 0.55 0
outer loop
vertex 7.81 6.25 1.05
vertex 8.77 4.8 -7.46
vertex 7.81 6.25 -7.45
endloop
endfacet
facet normal 0.72 0.69 0
outer loop
vertex 6.61 7.51 1.05
vertex 7.81 6.25 -7.45
vertex 6.61 7.51 -7.46
endloop
endfacet
facet normal 0.59 0.81 0
outer loop
vertex 6.61 7.51 1.05
vertex 6.61 7.51 -7.46
vertex 5.2 8.54 -7.45
endloop
endfacet
facet normal 0.72 0.69 0
outer loop
vertex 6.61 7.51 1.05
vertex 7.81 6.25 1.05
vertex 7.81 6.25 -7.45
endloop
endfacet
facet normal 0.59 0.81 0
outer loop
vertex 5.2 8.54 1.05
vertex 6.61 7.51 1.05
vertex 5.2 8.54 -7.45
endloop
endfacet
facet normal 0.44 0.9 0
outer loop
vertex 3.64 9.31 1.05
vertex 5.2 8.54 -7.45
vertex 3.64 9.31 -7.46
endloop
endfacet
facet normal 0.44 0.9 0
outer loop
vertex 3.64 9.31 1.05
vertex 5.2 8.54 1.05
vertex 5.2 8.54 -7.45
endloop
endfacet
facet normal 0.28 0.96 0
outer loop
vertex 1.97 9.8 1.05
vertex 3.64 9.31 -7.46
vertex 1.97 9.8 -7.45
endloop
endfacet
facet normal 0.28 0.96 0
outer loop
vertex 1.97 9.8 1.05
vertex 3.64 9.31 1.05
vertex 3.64 9.31 -7.46
endloop
endfacet
facet normal 0.11 0.99 0
outer loop
vertex 0.24 10 1.05
vertex 1.97 9.8 -7.45
vertex 0.24 10 -7.45
endloop
endfacet
facet normal 0.11 0.99 0
outer loop
vertex 0.24 10 1.05
vertex 1.97 9.8 1.05
vertex 1.97 9.8 -7.45
endloop
endfacet
facet normal -0.06 1 0
outer loop
vertex -1.5 9.89 1.05
vertex 0.24 10 1.05
vertex 0.24 10 -7.45
endloop
endfacet
facet normal -0.06 1 0
outer loop
vertex -1.5 9.89 1.05
vertex 0.24 10 -7.45
vertex -1.5 9.89 -7.45
endloop
endfacet
facet normal -0.24 0.97 0
outer loop
vertex -1.5 9.89 1.05
vertex -1.5 9.89 -7.45
vertex -3.2 9.47 -7.46
endloop
endfacet
facet normal -0.23 0.97 0
outer loop
vertex -3.2 9.48 1.05
vertex -1.5 9.89 1.05
vertex -3.2 9.47 -7.46
endloop
endfacet
facet normal -0.4 0.92 0
outer loop
vertex -4.79 8.78 1.05
vertex -3.2 9.48 1.05
vertex -3.2 9.47 -7.46
endloop
endfacet
facet normal -0.4 0.92 0
outer loop
vertex -4.79 8.78 1.05
vertex -3.2 9.47 -7.46
vertex -4.79 8.78 -7.45
endloop
endfacet
facet normal -0.55 0.83 0
outer loop
vertex -4.79 8.78 1.05
vertex -4.79 8.78 -7.45
vertex -6.25 7.81 -7.45
endloop
endfacet
facet normal -0.55 0.83 0
outer loop
vertex -6.25 7.81 1.05
vertex -4.79 8.78 1.05
vertex -6.25 7.81 -7.45
endloop
endfacet
facet normal -0.69 0.72 0
outer loop
vertex -7.51 6.61 1.05
vertex -6.25 7.81 1.05
vertex -6.25 7.81 -7.45
endloop
endfacet
facet normal -0.69 0.72 0
outer loop
vertex -7.51 6.61 1.05
vertex -6.25 7.81 -7.45
vertex -7.51 6.61 -7.45
endloop
endfacet
facet normal -0.81 0.59 0
outer loop
vertex -7.51 6.61 1.05
vertex -7.51 6.61 -7.45
vertex -8.54 5.2 -7.46
endloop
endfacet
facet normal -0.81 0.59 0
outer loop
vertex -8.54 5.2 1.05
vertex -7.51 6.61 1.05
vertex -8.54 5.2 -7.46
endloop
endfacet
facet normal -0.9 0.44 0
outer loop
vertex -9.31 3.64 1.05
vertex -8.54 5.2 1.05
vertex -8.54 5.2 -7.46
endloop
endfacet
facet normal -0.9 0.44 0
outer loop
vertex -9.31 3.64 1.05
vertex -8.54 5.2 -7.46
vertex -9.31 3.64 -7.45
endloop
endfacet
facet normal -0.96 0.28 0
outer loop
vertex -9.31 3.64 1.05
vertex -9.31 3.64 -7.45
vertex -9.8 1.97 -7.45
endloop
endfacet
facet normal -0.96 0.28 0
outer loop
vertex -9.8 1.97 1.05
vertex -9.31 3.64 1.05
vertex -9.8 1.97 -7.45
endloop
endfacet
facet normal -0.99 0.11 0
outer loop
vertex -10 0.24 1.05
vertex -9.8 1.97 1.05
vertex -9.8 1.97 -7.45
endloop
endfacet
facet normal -0.99 0.11 0
outer loop
vertex -10 0.24 1.05
vertex -9.8 1.97 -7.45
vertex -10 0.24 -7.45
endloop
endfacet
facet normal -1 -0.06 0
outer loop
vertex -9.89 -1.5 1.05
vertex -10 0.24 1.05
vertex -10 0.24 -7.45
endloop
endfacet
facet normal -1 -0.07 0
outer loop
vertex -9.89 -1.5 1.05
vertex -10 0.24 -7.45
vertex -9.88 -1.51 -7.46
endloop
endfacet
facet normal -0.97 -0.23 0
outer loop
vertex -9.48 -3.2 1.05
vertex -9.89 -1.5 1.05
vertex -9.88 -1.51 -7.46
endloop
endfacet
facet normal -0.97 -0.23 0
outer loop
vertex -9.48 -3.2 1.05
vertex -9.88 -1.51 -7.46
vertex -9.48 -3.2 -7.45
endloop
endfacet
facet normal -0.92 -0.4 0
outer loop
vertex -8.78 -4.79 1.05
vertex -9.48 -3.2 1.05
vertex -9.48 -3.2 -7.45
endloop
endfacet
facet normal -0.92 -0.4 0
outer loop
vertex -8.78 -4.79 1.05
vertex -9.48 -3.2 -7.45
vertex -8.78 -4.79 -7.45
endloop
endfacet
facet normal -0.83 -0.55 0
outer loop
vertex -7.81 -6.25 1.05
vertex -8.78 -4.79 -7.45
vertex -7.81 -6.25 -7.45
endloop
endfacet
facet normal -0.83 -0.55 0
outer loop
vertex -7.81 -6.25 1.05
vertex -8.78 -4.79 1.05
vertex -8.78 -4.79 -7.45
endloop
endfacet
facet normal -0.72 -0.69 0
outer loop
vertex -6.61 -7.51 1.05
vertex -7.81 -6.25 -7.45
vertex -6.6 -7.51 -7.46
endloop
endfacet
facet normal -0.72 -0.69 0
outer loop
vertex -6.61 -7.51 1.05
vertex -7.81 -6.25 1.05
vertex -7.81 -6.25 -7.45
endloop
endfacet
facet normal -0.59 -0.81 0
outer loop
vertex -5.2 -8.54 1.05
vertex -6.6 -7.51 -7.46
vertex -5.2 -8.54 -7.45
endloop
endfacet
facet normal -0.44 -0.9 0
outer loop
vertex -5.2 -8.54 1.05
vertex -5.2 -8.54 -7.45
vertex -3.64 -9.31 -7.45
endloop
endfacet
facet normal -0.59 -0.81 0
outer loop
vertex -5.2 -8.54 1.05
vertex -6.61 -7.51 1.05
vertex -6.6 -7.51 -7.46
endloop
endfacet
facet normal -0.44 -0.9 0
outer loop
vertex -3.64 -9.31 1.05
vertex -5.2 -8.54 1.05
vertex -3.64 -9.31 -7.45
endloop
endfacet
facet normal -0.28 -0.96 0
outer loop
vertex -1.97 -9.8 1.05
vertex -3.64 -9.31 1.05
vertex -3.64 -9.31 -7.45
endloop
endfacet
facet normal -0.28 -0.96 0
outer loop
vertex -1.97 -9.8 1.05
vertex -3.64 -9.31 -7.45
vertex -1.97 -9.8 -7.45
endloop
endfacet
facet normal -0.11 -0.99 0
outer loop
vertex -0.24 -10 1.05
vertex -1.97 -9.8 -7.45
vertex -0.23 -10 -7.46
endloop
endfacet
facet normal -0.11 -0.99 0
outer loop
vertex -0.24 -10 1.05
vertex -1.97 -9.8 1.05
vertex -1.97 -9.8 -7.45
endloop
endfacet
facet normal 0.06 -1 0
outer loop
vertex 1.5 -9.89 1.05
vertex -0.23 -10 -7.46
vertex 1.5 -9.89 -7.45
endloop
endfacet
facet normal 0.06 -1 0
outer loop
vertex 1.5 -9.89 1.05
vertex -0.24 -10 1.05
vertex -0.23 -10 -7.46
endloop
endfacet
facet normal 0.23 -0.97 0
outer loop
vertex 3.2 -9.48 1.05
vertex 1.5 -9.89 -7.45
vertex 3.2 -9.48 -7.45
endloop
endfacet
facet normal 0.4 -0.92 0
outer loop
vertex 3.2 -9.48 1.05
vertex 3.2 -9.48 -7.45
vertex 4.79 -8.78 -7.45
endloop
endfacet
facet normal 0.23 -0.97 0
outer loop
vertex 3.2 -9.48 1.05
vertex 1.5 -9.89 1.05
vertex 1.5 -9.89 -7.45
endloop
endfacet
facet normal 0.4 -0.92 0
outer loop
vertex 4.79 -8.78 1.05
vertex 3.2 -9.48 1.05
vertex 4.79 -8.78 -7.45
endloop
endfacet
facet normal 0.56 -0.83 0
outer loop
vertex 6.25 -7.81 1.05
vertex 4.79 -8.78 -7.45
vertex 6.24 -7.81 -7.46
endloop
endfacet
facet normal 0.69 -0.73 0
outer loop
vertex 6.25 -7.81 1.05
vertex 6.24 -7.81 -7.46
vertex 7.51 -6.61 -7.45
endloop
endfacet
facet normal 0.55 -0.83 0
outer loop
vertex 6.25 -7.81 1.05
vertex 4.79 -8.78 1.05
vertex 4.79 -8.78 -7.45
endloop
endfacet
facet normal 0.69 -0.72 0
outer loop
vertex 7.51 -6.61 1.05
vertex 6.25 -7.81 1.05
vertex 7.51 -6.61 -7.45
endloop
endfacet
facet normal 0.81 -0.59 0
outer loop
vertex 8.54 -5.2 1.05
vertex 7.51 -6.61 -7.45
vertex 8.54 -5.2 -7.45
endloop
endfacet
facet normal 0.81 -0.59 0
outer loop
vertex 8.54 -5.2 1.05
vertex 7.51 -6.61 1.05
vertex 7.51 -6.61 -7.45
endloop
endfacet
facet normal 0.9 -0.44 0
outer loop
vertex 9.31 -3.64 1.05
vertex 8.54 -5.2 1.05
vertex 8.54 -5.2 -7.45
endloop
endfacet
facet normal 0.9 -0.44 0
outer loop
vertex 9.31 -3.64 1.05
vertex 8.54 -5.2 -7.45
vertex 9.31 -3.64 -7.45
endloop
endfacet
facet normal 0.96 -0.28 0
outer loop
vertex 9.31 -3.64 1.05
vertex 9.31 -3.64 -7.45
vertex 9.8 -1.97 -7.46
endloop
endfacet
facet normal 0.96 -0.28 0
outer loop
vertex 9.8 -1.97 1.05
vertex 9.31 -3.64 1.05
vertex 9.8 -1.97 -7.46
endloop
endfacet
facet normal 0.99 -0.11 0
outer loop
vertex 10 -0.24 1.05
vertex 9.8 -1.97 1.05
vertex 9.8 -1.97 -7.46
endloop
endfacet
facet normal 0.99 -0.11 0
outer loop
vertex 10 -0.24 1.05
vertex 9.8 -1.97 -7.46
vertex 10 -0.24 -7.45
endloop
endfacet
facet normal 1 0.06 0
outer loop
vertex 9.89 1.5 1.05
vertex 10 -0.24 1.05
vertex 10 -0.24 -7.45
endloop
endfacet
facet normal 1 0.06 0
outer loop
vertex 9.89 1.5 1.05
vertex 10 -0.24 -7.45
vertex 9.89 1.5 -7.45
endloop
endfacet
facet normal 0.97 0.23 0
outer loop
vertex 9.89 1.5 1.05
vertex 9.89 1.5 -7.45
vertex 9.48 3.2 -7.45
endloop
endfacet
facet normal 0.97 0.23 0
outer loop
vertex 9.48 3.2 1.05
vertex 9.89 1.5 1.05
vertex 9.48 3.2 -7.45
endloop
endfacet
facet normal 0.92 0.4 0
outer loop
vertex 8.78 4.79 1.05
vertex 9.48 3.2 1.05
vertex 9.48 3.2 -7.45
endloop
endfacet
facet normal 0.91 0.41 0
outer loop
vertex 8.78 4.79 1.05
vertex 9.48 3.2 -7.45
vertex 8.77 4.8 -7.46
endloop
endfacet
facet normal 0.41 0.27 -0.87
outer loop
vertex 8.77 4.8 -7.46
vertex 5.32 2.42 -9.8
vertex 4.22 4.03 -9.81
endloop
endfacet
facet normal 0.3 0.39 -0.87
outer loop
vertex 6.61 7.51 -7.46
vertex 4.22 4.03 -9.81
vertex 3.03 4.97 -9.8
endloop
endfacet
facet normal 0.39 0.31 -0.86
outer loop
vertex 6.61 7.51 -7.46
vertex 8.77 4.8 -7.46
vertex 4.22 4.03 -9.81
endloop
endfacet
facet normal 0.05 0.04 -1
outer loop
vertex 6.61 7.51 -7.46
vertex 7.81 6.25 -7.45
vertex 8.77 4.8 -7.46
endloop
endfacet
facet normal 0.21 0.44 -0.87
outer loop
vertex 3.64 9.31 -7.46
vertex 3.03 4.97 -9.8
vertex 1.73 5.58 -9.8
endloop
endfacet
facet normal 0.26 0.43 -0.86
outer loop
vertex 3.64 9.31 -7.46
vertex 6.61 7.51 -7.46
vertex 3.03 4.97 -9.8
endloop
endfacet
facet normal 0.03 0.06 -1
outer loop
vertex 3.64 9.31 -7.46
vertex 5.2 8.54 -7.45
vertex 6.61 7.51 -7.46
endloop
endfacet
facet normal 0.07 0.5 -0.86
outer loop
vertex 0.14 5.82 -9.79
vertex 3.64 9.31 -7.46
vertex 1.73 5.58 -9.8
endloop
endfacet
facet normal 0.13 0.46 -0.88
outer loop
vertex 0.14 5.82 -9.79
vertex 1.97 9.8 -7.45
vertex 3.64 9.31 -7.46
endloop
endfacet
facet normal 0.06 0.49 -0.87
outer loop
vertex 0.14 5.82 -9.79
vertex 0.24 10 -7.45
vertex 1.97 9.8 -7.45
endloop
endfacet
facet normal -0.03 0.49 -0.87
outer loop
vertex 0.14 5.82 -9.79
vertex -1.5 9.89 -7.45
vertex 0.24 10 -7.45
endloop
endfacet
facet normal -0.21 0.44 -0.87
outer loop
vertex -3.2 9.47 -7.46
vertex -1.46 5.66 -9.8
vertex -3.38 4.77 -9.79
endloop
endfacet
facet normal -0.05 0.51 -0.86
outer loop
vertex -3.2 9.47 -7.46
vertex 0.14 5.82 -9.79
vertex -1.46 5.66 -9.8
endloop
endfacet
facet normal -0.11 0.46 -0.88
outer loop
vertex -3.2 9.47 -7.46
vertex -1.5 9.89 -7.45
vertex 0.14 5.82 -9.79
endloop
endfacet
facet normal -0.2 0.44 -0.88
outer loop
vertex -3.38 4.77 -9.79
vertex -4.79 8.78 -7.45
vertex -3.2 9.47 -7.46
endloop
endfacet
facet normal -0.27 0.41 -0.87
outer loop
vertex -3.38 4.77 -9.79
vertex -6.25 7.81 -7.45
vertex -4.79 8.78 -7.45
endloop
endfacet
facet normal -0.34 0.35 -0.87
outer loop
vertex -3.38 4.77 -9.79
vertex -7.51 6.61 -7.45
vertex -6.25 7.81 -7.45
endloop
endfacet
facet normal -0.38 0.28 -0.88
outer loop
vertex -8.54 5.2 -7.46
vertex -7.51 6.61 -7.45
vertex -3.38 4.77 -9.79
endloop
endfacet
facet normal -0.44 0.21 -0.87
outer loop
vertex -8.54 5.2 -7.46
vertex -4.7 3.46 -9.81
vertex -5.64 1.57 -9.78
endloop
endfacet
facet normal -0.36 0.37 -0.86
outer loop
vertex -8.54 5.2 -7.46
vertex -3.38 4.77 -9.79
vertex -4.7 3.46 -9.81
endloop
endfacet
facet normal -0.47 0.14 -0.87
outer loop
vertex -5.64 1.57 -9.78
vertex -9.8 1.97 -7.45
vertex -9.31 3.64 -7.45
endloop
endfacet
facet normal -0.44 0.21 -0.87
outer loop
vertex -5.64 1.57 -9.78
vertex -9.31 3.64 -7.45
vertex -8.54 5.2 -7.46
endloop
endfacet
facet normal -0.48 0.06 -0.87
outer loop
vertex -5.64 1.57 -9.78
vertex -10 0.24 -7.45
vertex -9.8 1.97 -7.45
endloop
endfacet
facet normal -0.47 -0.12 -0.87
outer loop
vertex -9.88 -1.51 -7.46
vertex -5.83 -0.37 -9.81
vertex -5.34 -2.39 -9.79
endloop
endfacet
facet normal -0.51 0.06 -0.86
outer loop
vertex -9.88 -1.51 -7.46
vertex -5.64 1.57 -9.78
vertex -5.83 -0.37 -9.81
endloop
endfacet
facet normal -0.46 -0.03 -0.89
outer loop
vertex -9.88 -1.51 -7.46
vertex -10 0.24 -7.45
vertex -5.64 1.57 -9.78
endloop
endfacet
facet normal -0.47 -0.12 -0.87
outer loop
vertex -5.34 -2.39 -9.79
vertex -9.48 -3.2 -7.45
vertex -9.88 -1.51 -7.46
endloop
endfacet
facet normal -0.45 -0.2 -0.87
outer loop
vertex -5.34 -2.39 -9.79
vertex -8.78 -4.79 -7.45
vertex -9.48 -3.2 -7.45
endloop
endfacet
facet normal -0.41 -0.27 -0.87
outer loop
vertex -5.34 -2.39 -9.79
vertex -7.81 -6.25 -7.45
vertex -8.78 -4.79 -7.45
endloop
endfacet
facet normal -0.3 -0.38 -0.87
outer loop
vertex -6.6 -7.51 -7.46
vertex -4.29 -3.97 -9.8
vertex -3.03 -4.97 -9.8
endloop
endfacet
facet normal -0.43 -0.28 -0.86
outer loop
vertex -6.6 -7.51 -7.46
vertex -5.34 -2.39 -9.79
vertex -4.29 -3.97 -9.8
endloop
endfacet
facet normal -0.34 -0.32 -0.88
outer loop
vertex -6.6 -7.51 -7.46
vertex -7.81 -6.25 -7.45
vertex -5.34 -2.39 -9.79
endloop
endfacet
facet normal -0.22 -0.44 -0.87
outer loop
vertex -1.81 -5.56 -9.79
vertex -3.64 -9.31 -7.45
vertex -5.2 -8.54 -7.45
endloop
endfacet
facet normal -0.14 -0.47 -0.87
outer loop
vertex -1.81 -5.56 -9.79
vertex -1.97 -9.8 -7.45
vertex -3.64 -9.31 -7.45
endloop
endfacet
facet normal -0.27 -0.38 -0.88
outer loop
vertex -1.81 -5.56 -9.79
vertex -5.2 -8.54 -7.45
vertex -6.6 -7.51 -7.46
endloop
endfacet
facet normal -0.22 -0.47 -0.85
outer loop
vertex -1.81 -5.56 -9.79
vertex -6.6 -7.51 -7.46
vertex -3.03 -4.97 -9.8
endloop
endfacet
facet normal -0.06 -0.48 -0.87
outer loop
vertex -0.23 -10 -7.46
vertex -1.97 -9.8 -7.45
vertex -1.81 -5.56 -9.79
endloop
endfacet
facet normal -0.07 -0.48 -0.87
outer loop
vertex -0.23 -10 -7.46
vertex -1.81 -5.56 -9.79
vertex 0.29 -5.84 -9.8
endloop
endfacet
facet normal 0.11 -0.5 -0.86
outer loop
vertex 1.86 -5.52 -9.79
vertex -0.23 -10 -7.46
vertex 0.29 -5.84 -9.8
endloop
endfacet
facet normal 0.11 -0.48 -0.87
outer loop
vertex 1.86 -5.52 -9.79
vertex 3.2 -9.48 -7.45
vertex 1.5 -9.89 -7.45
endloop
endfacet
facet normal 0.2 -0.45 -0.87
outer loop
vertex 1.86 -5.52 -9.79
vertex 4.79 -8.78 -7.45
vertex 3.2 -9.48 -7.45
endloop
endfacet
facet normal 0.04 -0.47 -0.88
outer loop
vertex 1.86 -5.52 -9.79
vertex 1.5 -9.89 -7.45
vertex -0.23 -10 -7.46
endloop
endfacet
facet normal 0.35 -0.34 -0.87
outer loop
vertex 6.24 -7.81 -7.46
vertex 3.31 -4.82 -9.8
vertex 4.81 -3.33 -9.79
endloop
endfacet
facet normal 0.22 -0.46 -0.86
outer loop
vertex 6.24 -7.81 -7.46
vertex 1.86 -5.52 -9.79
vertex 3.31 -4.82 -9.8
endloop
endfacet
facet normal 0.26 -0.4 -0.88
outer loop
vertex 6.24 -7.81 -7.46
vertex 4.79 -8.78 -7.45
vertex 1.86 -5.52 -9.79
endloop
endfacet
facet normal 0.4 -0.29 -0.87
outer loop
vertex 4.81 -3.33 -9.79
vertex 8.54 -5.2 -7.45
vertex 7.51 -6.61 -7.45
endloop
endfacet
facet normal 0.44 -0.22 -0.87
outer loop
vertex 4.81 -3.33 -9.79
vertex 9.31 -3.64 -7.45
vertex 8.54 -5.2 -7.45
endloop
endfacet
facet normal 0.34 -0.35 -0.88
outer loop
vertex 4.81 -3.33 -9.79
vertex 7.51 -6.61 -7.45
vertex 6.24 -7.81 -7.46
endloop
endfacet
facet normal 0.49 -0.04 -0.87
outer loop
vertex 9.8 -1.97 -7.46
vertex 5.6 -1.64 -9.81
vertex 5.84 0.46 -9.78
endloop
endfacet
facet normal 0.46 -0.23 -0.86
outer loop
vertex 9.8 -1.97 -7.46
vertex 4.81 -3.33 -9.79
vertex 5.6 -1.64 -9.81
endloop
endfacet
facet normal 0.45 -0.14 -0.88
outer loop
vertex 9.8 -1.97 -7.46
vertex 9.31 -3.64 -7.45
vertex 4.81 -3.33 -9.79
endloop
endfacet
facet normal 0.5 0.12 -0.86
outer loop
vertex 5.84 0.46 -9.78
vertex 5.32 2.42 -9.8
vertex 8.77 4.8 -7.46
endloop
endfacet
facet normal 0.43 0.18 -0.88
outer loop
vertex 5.84 0.46 -9.78
vertex 8.77 4.8 -7.46
vertex 9.48 3.2 -7.45
endloop
endfacet
facet normal 0.49 0.03 -0.87
outer loop
vertex 5.84 0.46 -9.78
vertex 9.89 1.5 -7.45
vertex 10 -0.24 -7.45
endloop
endfacet
facet normal 0.47 0.11 -0.87
outer loop
vertex 5.84 0.46 -9.78
vertex 9.48 3.2 -7.45
vertex 9.89 1.5 -7.45
endloop
endfacet
facet normal 0.48 -0.05 -0.87
outer loop
vertex 5.84 0.46 -9.78
vertex 10 -0.24 -7.45
vertex 9.8 -1.97 -7.46
endloop
endfacet
facet normal 0.83 0.55 0
outer loop
vertex 5.32 2.42 -9.8
vertex 5.34 2.39 -17.66
vertex 4.24 4.04 -17.65
endloop
endfacet
facet normal 0.83 0.56 0
outer loop
vertex 4.22 4.03 -9.81
vertex 5.32 2.42 -9.8
vertex 4.24 4.04 -17.65
endloop
endfacet
facet normal 0.58 0.81 -0.01
outer loop
vertex 3.03 4.97 -9.8
vertex 4.24 4.04 -17.65
vertex 2.59 5.23 -17.64
endloop
endfacet
facet normal 0.62 0.78 0
outer loop
vertex 3.03 4.97 -9.8
vertex 4.22 4.03 -9.81
vertex 4.24 4.04 -17.65
endloop
endfacet
facet normal 0.32 0.95 -0.01
outer loop
vertex 1.73 5.58 -9.8
vertex 2.59 5.23 -17.64
vertex 1.15 5.71 -17.65
endloop
endfacet
facet normal 0.42 0.91 0.01
outer loop
vertex 1.73 5.58 -9.8
vertex 3.03 4.97 -9.8
vertex 2.59 5.23 -17.64
endloop
endfacet
facet normal 0.15 0.99 0.01
outer loop
vertex 0.14 5.82 -9.79
vertex 1.73 5.58 -9.8
vertex 1.15 5.71 -17.65
endloop
endfacet
facet normal 0.09 1 0
outer loop
vertex 0.14 5.82 -9.79
vertex 1.15 5.71 -17.65
vertex -0.33 5.84 -17.66
endloop
endfacet
facet normal -0.1 0.99 0.01
outer loop
vertex -1.46 5.66 -9.8
vertex 0.14 5.82 -9.79
vertex -0.33 5.84 -17.66
endloop
endfacet
facet normal -0.24 0.97 -0.01
outer loop
vertex -1.46 5.66 -9.8
vertex -0.33 5.84 -17.66
vertex -2.34 5.35 -17.64
endloop
endfacet
facet normal -0.52 0.85 -0.01
outer loop
vertex -3.38 4.77 -9.79
vertex -2.34 5.35 -17.64
vertex -3.64 4.55 -17.66
endloop
endfacet
facet normal -0.42 0.91 0.01
outer loop
vertex -3.38 4.77 -9.79
vertex -1.46 5.66 -9.8
vertex -2.34 5.35 -17.64
endloop
endfacet
facet normal -0.71 0.7 0
outer loop
vertex -3.38 4.77 -9.79
vertex -3.64 4.55 -17.66
vertex -4.71 3.47 -17.65
endloop
endfacet
facet normal -0.7 0.71 0
outer loop
vertex -4.7 3.46 -9.81
vertex -3.38 4.77 -9.79
vertex -4.71 3.47 -17.65
endloop
endfacet
facet normal -0.9 0.44 0
outer loop
vertex -5.64 1.57 -9.78
vertex -4.71 3.47 -17.65
vertex -5.6 1.64 -17.64
endloop
endfacet
facet normal -0.9 0.45 0
outer loop
vertex -5.64 1.57 -9.78
vertex -4.7 3.46 -9.81
vertex -4.71 3.47 -17.65
endloop
endfacet
facet normal -0.99 0.15 0
outer loop
vertex -5.64 1.57 -9.78
vertex -5.6 1.64 -17.64
vertex -5.82 0.14 -17.65
endloop
endfacet
facet normal -1 0.1 0.01
outer loop
vertex -5.83 -0.37 -9.81
vertex -5.64 1.57 -9.78
vertex -5.82 0.14 -17.65
endloop
endfacet
facet normal -1 -0.09 -0.01
outer loop
vertex -5.83 -0.37 -9.81
vertex -5.82 0.14 -17.65
vertex -5.69 -1.34 -17.66
endloop
endfacet
facet normal -0.97 -0.24 0.01
outer loop
vertex -5.34 -2.39 -9.79
vertex -5.83 -0.37 -9.81
vertex -5.69 -1.34 -17.66
endloop
endfacet
facet normal -0.91 -0.4 -0.01
outer loop
vertex -5.34 -2.39 -9.79
vertex -5.69 -1.34 -17.66
vertex -4.82 -3.31 -17.65
endloop
endfacet
facet normal -0.83 -0.55 0.01
outer loop
vertex -4.29 -3.97 -9.8
vertex -5.34 -2.39 -9.79
vertex -4.82 -3.31 -17.65
endloop
endfacet
facet normal -0.71 -0.7 -0.01
outer loop
vertex -4.29 -3.97 -9.8
vertex -4.82 -3.31 -17.65
vertex -3.4 -4.76 -17.65
endloop
endfacet
facet normal -0.62 -0.78 0.01
outer loop
vertex -3.03 -4.97 -9.8
vertex -4.29 -3.97 -9.8
vertex -3.4 -4.76 -17.65
endloop
endfacet
facet normal -0.46 -0.89 0
outer loop
vertex -1.81 -5.56 -9.79
vertex -3.4 -4.76 -17.65
vertex -2.12 -5.43 -17.66
endloop
endfacet
facet normal -0.44 -0.9 0
outer loop
vertex -1.81 -5.56 -9.79
vertex -3.03 -4.97 -9.8
vertex -3.4 -4.76 -17.65
endloop
endfacet
facet normal -0.24 -0.97 -0.01
outer loop
vertex -1.81 -5.56 -9.79
vertex -2.12 -5.43 -17.66
vertex -0.65 -5.8 -17.64
endloop
endfacet
facet normal 0.06 -1 -0.01
outer loop
vertex 0.29 -5.84 -9.8
vertex -0.65 -5.8 -17.64
vertex 1.42 -5.67 -17.66
endloop
endfacet
facet normal -0.13 -0.99 0.01
outer loop
vertex 0.29 -5.84 -9.8
vertex -1.81 -5.56 -9.79
vertex -0.65 -5.8 -17.64
endloop
endfacet
facet normal 0.4 -0.92 0
outer loop
vertex 1.86 -5.52 -9.79
vertex 1.42 -5.67 -17.66
vertex 3.17 -4.91 -17.65
endloop
endfacet
facet normal 0.2 -0.98 0.01
outer loop
vertex 1.86 -5.52 -9.79
vertex 0.29 -5.84 -9.8
vertex 1.42 -5.67 -17.66
endloop
endfacet
facet normal 0.43 -0.9 0
outer loop
vertex 3.31 -4.82 -9.8
vertex 1.86 -5.52 -9.79
vertex 3.17 -4.91 -17.65
endloop
endfacet
facet normal 0.66 -0.75 0
outer loop
vertex 3.31 -4.82 -9.8
vertex 3.17 -4.91 -17.65
vertex 4.37 -3.85 -17.65
endloop
endfacet
facet normal 0.7 -0.71 0.01
outer loop
vertex 4.81 -3.33 -9.79
vertex 3.31 -4.82 -9.8
vertex 4.37 -3.85 -17.65
endloop
endfacet
facet normal 0.83 -0.56 -0.01
outer loop
vertex 4.81 -3.33 -9.79
vertex 4.37 -3.85 -17.65
vertex 5.23 -2.59 -17.64
endloop
endfacet
facet normal 0.91 -0.42 0.01
outer loop
vertex 5.6 -1.64 -9.81
vertex 4.81 -3.33 -9.79
vertex 5.23 -2.59 -17.64
endloop
endfacet
facet normal 0.95 -0.32 -0.01
outer loop
vertex 5.6 -1.64 -9.81
vertex 5.23 -2.59 -17.64
vertex 5.71 -1.15 -17.66
endloop
endfacet
facet normal 0.99 -0.11 0.01
outer loop
vertex 5.84 0.46 -9.78
vertex 5.6 -1.64 -9.81
vertex 5.71 -1.15 -17.66
endloop
endfacet
facet normal 1 -0.08 0
outer loop
vertex 5.84 0.46 -9.78
vertex 5.71 -1.15 -17.66
vertex 5.83 0.37 -17.64
endloop
endfacet
facet normal 0.97 0.24 0
outer loop
vertex 5.84 0.46 -9.78
vertex 5.83 0.37 -17.64
vertex 5.34 2.39 -17.66
endloop
endfacet
facet normal 0.97 0.26 0
outer loop
vertex 5.32 2.42 -9.8
vertex 5.84 0.46 -9.78
vertex 5.34 2.39 -17.66
endloop
endfacet
facet normal 0.45 0.2 0.87
outer loop
vertex 9.48 3.2 -20
vertex 8.78 4.79 -20
vertex 5.34 2.39 -17.66
endloop
endfacet
facet normal 0.41 0.27 0.87
outer loop
vertex 8.78 4.79 -20
vertex 7.81 6.25 -20
vertex 5.34 2.39 -17.66
endloop
endfacet
facet normal 0.47 0.12 0.87
outer loop
vertex 9.89 1.5 -19.99
vertex 5.34 2.39 -17.66
vertex 5.83 0.37 -17.64
endloop
endfacet
facet normal 0.47 0.12 0.87
outer loop
vertex 9.89 1.5 -19.99
vertex 9.48 3.2 -20
vertex 5.34 2.39 -17.66
endloop
endfacet
facet normal 0.51 -0.05 0.86
outer loop
vertex 5.71 -1.15 -17.66
vertex 9.89 1.5 -19.99
vertex 5.83 0.37 -17.64
endloop
endfacet
facet normal 0.47 0.02 0.88
outer loop
vertex 5.71 -1.15 -17.66
vertex 10 -0.24 -20
vertex 9.89 1.5 -19.99
endloop
endfacet
facet normal 0.47 -0.14 0.87
outer loop
vertex 5.71 -1.15 -17.66
vertex 9.31 -3.64 -20
vertex 9.8 -1.97 -20
endloop
endfacet
facet normal 0.49 -0.06 0.87
outer loop
vertex 5.71 -1.15 -17.66
vertex 9.8 -1.97 -20
vertex 10 -0.24 -20
endloop
endfacet
facet normal 0.4 -0.28 0.87
outer loop
vertex 8.54 -5.2 -19.99
vertex 5.23 -2.59 -17.64
vertex 4.37 -3.85 -17.65
endloop
endfacet
facet normal 0.49 -0.15 0.86
outer loop
vertex 8.54 -5.2 -19.99
vertex 5.71 -1.15 -17.66
vertex 5.23 -2.59 -17.64
endloop
endfacet
facet normal 0.43 -0.21 0.88
outer loop
vertex 8.54 -5.2 -19.99
vertex 9.31 -3.64 -20
vertex 5.71 -1.15 -17.66
endloop
endfacet
facet normal 0.38 -0.33 0.86
outer loop
vertex 6.24 -7.81 -19.99
vertex 8.54 -5.2 -19.99
vertex 4.37 -3.85 -17.65
endloop
endfacet
facet normal 0.05 -0.04 1
outer loop
vertex 6.24 -7.81 -19.99
vertex 7.51 -6.61 -20
vertex 8.54 -5.2 -19.99
endloop
endfacet
facet normal 0.32 -0.36 0.87
outer loop
vertex 6.24 -7.81 -19.99
vertex 4.37 -3.85 -17.65
vertex 3.17 -4.91 -17.65
endloop
endfacet
facet normal 0.25 -0.39 0.88
outer loop
vertex 1.42 -5.67 -17.66
vertex 4.79 -8.78 -20
vertex 6.24 -7.81 -19.99
endloop
endfacet
facet normal 0.12 -0.48 0.87
outer loop
vertex 1.42 -5.67 -17.66
vertex 1.5 -9.89 -20
vertex 3.2 -9.48 -20
endloop
endfacet
facet normal 0.2 -0.45 0.87
outer loop
vertex 1.42 -5.67 -17.66
vertex 3.2 -9.48 -20
vertex 4.79 -8.78 -20
endloop
endfacet
facet normal 0.2 -0.48 0.86
outer loop
vertex 1.42 -5.67 -17.66
vertex 6.24 -7.81 -19.99
vertex 3.17 -4.91 -17.65
endloop
endfacet
facet normal 0.04 -0.48 0.87
outer loop
vertex -0.24 -10 -19.99
vertex 1.5 -9.89 -20
vertex 1.42 -5.67 -17.66
endloop
endfacet
facet normal 0.04 -0.49 0.87
outer loop
vertex -0.24 -10 -19.99
vertex 1.42 -5.67 -17.66
vertex -0.65 -5.8 -17.64
endloop
endfacet
facet normal -0.22 -0.44 0.87
outer loop
vertex -2.12 -5.43 -17.66
vertex -5.2 -8.54 -20
vertex -3.64 -9.31 -20
endloop
endfacet
facet normal -0.14 -0.47 0.87
outer loop
vertex -2.12 -5.43 -17.66
vertex -3.64 -9.31 -20
vertex -1.97 -9.8 -20
endloop
endfacet
facet normal -0.14 -0.49 0.86
outer loop
vertex -2.12 -5.43 -17.66
vertex -0.24 -10 -19.99
vertex -0.65 -5.8 -17.64
endloop
endfacet
facet normal -0.06 -0.47 0.88
outer loop
vertex -2.12 -5.43 -17.66
vertex -1.97 -9.8 -20
vertex -0.24 -10 -19.99
endloop
endfacet
facet normal -0.23 -0.46 0.86
outer loop
vertex -6.61 -7.51 -19.99
vertex -2.12 -5.43 -17.66
vertex -3.4 -4.76 -17.65
endloop
endfacet
facet normal -0.28 -0.39 0.88
outer loop
vertex -6.61 -7.51 -19.99
vertex -5.2 -8.54 -20
vertex -2.12 -5.43 -17.66
endloop
endfacet
facet normal -0.35 -0.34 0.87
outer loop
vertex -6.61 -7.51 -19.99
vertex -3.4 -4.76 -17.65
vertex -4.82 -3.31 -17.65
endloop
endfacet
facet normal -0.05 -0.04 1
outer loop
vertex -8.77 -4.79 -19.99
vertex -7.81 -6.25 -20
vertex -6.61 -7.51 -19.99
endloop
endfacet
facet normal -0.45 -0.19 0.87
outer loop
vertex -8.77 -4.79 -19.99
vertex -4.82 -3.31 -17.65
vertex -5.69 -1.34 -17.66
endloop
endfacet
facet normal -0.39 -0.31 0.86
outer loop
vertex -8.77 -4.79 -19.99
vertex -6.61 -7.51 -19.99
vertex -4.82 -3.31 -17.65
endloop
endfacet
facet normal -0.49 -0.03 0.87
outer loop
vertex -5.69 -1.34 -17.66
vertex -10 0.24 -20
vertex -9.89 -1.5 -20
endloop
endfacet
facet normal -0.48 -0.12 0.87
outer loop
vertex -5.69 -1.34 -17.66
vertex -9.89 -1.5 -20
vertex -9.48 -3.2 -20
endloop
endfacet
facet normal -0.45 -0.19 0.87
outer loop
vertex -5.69 -1.34 -17.66
vertex -9.48 -3.2 -20
vertex -8.77 -4.79 -19.99
endloop
endfacet
facet normal -0.48 0.07 0.87
outer loop
vertex -9.8 1.97 -19.99
vertex -5.82 0.14 -17.65
vertex -5.6 1.64 -17.64
endloop
endfacet
facet normal -0.46 0.05 0.89
outer loop
vertex -9.8 1.97 -19.99
vertex -10 0.24 -20
vertex -5.69 -1.34 -17.66
endloop
endfacet
facet normal -0.52 -0.05 0.85
outer loop
vertex -9.8 1.97 -19.99
vertex -5.69 -1.34 -17.66
vertex -5.82 0.14 -17.65
endloop
endfacet
facet normal -0.44 0.22 0.87
outer loop
vertex -8.54 5.2 -19.99
vertex -5.6 1.64 -17.64
vertex -4.71 3.47 -17.65
endloop
endfacet
facet normal -0.47 0.18 0.86
outer loop
vertex -8.54 5.2 -19.99
vertex -9.8 1.97 -19.99
vertex -5.6 1.64 -17.64
endloop
endfacet
facet normal -0.06 0.02 1
outer loop
vertex -8.54 5.2 -19.99
vertex -9.31 3.64 -20
vertex -9.8 1.97 -19.99
endloop
endfacet
facet normal -0.27 0.41 0.87
outer loop
vertex -3.64 4.55 -17.66
vertex -4.79 8.78 -20
vertex -6.25 7.81 -20
endloop
endfacet
facet normal -0.34 0.35 0.87
outer loop
vertex -3.64 4.55 -17.66
vertex -6.25 7.81 -20
vertex -7.51 6.61 -20
endloop
endfacet
facet normal -0.36 0.36 0.86
outer loop
vertex -3.64 4.55 -17.66
vertex -8.54 5.2 -19.99
vertex -4.71 3.47 -17.65
endloop
endfacet
facet normal -0.38 0.28 0.88
outer loop
vertex -3.64 4.55 -17.66
vertex -7.51 6.61 -20
vertex -8.54 5.2 -19.99
endloop
endfacet
facet normal -0.19 0.43 0.88
outer loop
vertex -3.19 9.47 -19.99
vertex -4.79 8.78 -20
vertex -3.64 4.55 -17.66
endloop
endfacet
facet normal -0.28 0.43 0.86
outer loop
vertex -3.19 9.47 -19.99
vertex -3.64 4.55 -17.66
vertex -2.34 5.35 -17.64
endloop
endfacet
facet normal -0.11 0.48 0.87
outer loop
vertex -3.19 9.47 -19.99
vertex -2.34 5.35 -17.64
vertex -0.33 5.84 -17.66
endloop
endfacet
facet normal 0.06 0.48 0.87
outer loop
vertex -0.33 5.84 -17.66
vertex 1.97 9.8 -20
vertex 0.24 10 -20
endloop
endfacet
facet normal -0.03 0.49 0.87
outer loop
vertex -0.33 5.84 -17.66
vertex 0.24 10 -20
vertex -1.5 9.89 -20
endloop
endfacet
facet normal -0.11 0.47 0.87
outer loop
vertex -0.33 5.84 -17.66
vertex -1.5 9.89 -20
vertex -3.19 9.47 -19.99
endloop
endfacet
facet normal 0.15 0.46 0.87
outer loop
vertex 3.64 9.31 -19.99
vertex 1.15 5.71 -17.65
vertex 2.59 5.23 -17.64
endloop
endfacet
facet normal 0.13 0.45 0.88
outer loop
vertex 3.64 9.31 -19.99
vertex 1.97 9.8 -20
vertex -0.33 5.84 -17.66
endloop
endfacet
facet normal 0.04 0.52 0.85
outer loop
vertex 3.64 9.31 -19.99
vertex -0.33 5.84 -17.66
vertex 1.15 5.71 -17.65
endloop
endfacet
facet normal 0.34 0.32 0.88
outer loop
vertex 6.61 7.5 -19.99
vertex 5.34 2.39 -17.66
vertex 7.81 6.25 -20
endloop
endfacet
facet normal 0.43 0.28 0.86
outer loop
vertex 6.61 7.5 -19.99
vertex 4.24 4.04 -17.65
vertex 5.34 2.39 -17.66
endloop
endfacet
facet normal 0.29 0.39 0.87
outer loop
vertex 6.61 7.5 -19.99
vertex 2.59 5.23 -17.64
vertex 4.24 4.04 -17.65
endloop
endfacet
facet normal 0.26 0.43 0.86
outer loop
vertex 6.61 7.5 -19.99
vertex 3.64 9.31 -19.99
vertex 2.59 5.23 -17.64
endloop
endfacet
facet normal 0.03 0.06 1
outer loop
vertex 6.61 7.5 -19.99
vertex 5.2 8.54 -20
vertex 3.64 9.31 -19.99
endloop
endfacet
facet normal 0.83 0.55 0
outer loop
vertex 7.81 6.25 -20
vertex 8.78 4.79 -20
vertex 8.78 4.79 -27.46
endloop
endfacet
facet normal 0.83 0.55 0
outer loop
vertex 7.81 6.25 -20
vertex 8.78 4.79 -27.46
vertex 7.81 6.25 -27.45
endloop
endfacet
facet normal 0.72 0.69 0
outer loop
vertex 6.61 7.5 -19.99
vertex 7.81 6.25 -27.45
vertex 6.6 7.51 -27.46
endloop
endfacet
facet normal 0.72 0.69 0
outer loop
vertex 6.61 7.5 -19.99
vertex 7.81 6.25 -20
vertex 7.81 6.25 -27.45
endloop
endfacet
facet normal 0.59 0.81 0
outer loop
vertex 5.2 8.54 -20
vertex 6.6 7.51 -27.46
vertex 5.2 8.54 -27.45
endloop
endfacet
facet normal 0.59 0.8 0
outer loop
vertex 5.2 8.54 -20
vertex 6.61 7.5 -19.99
vertex 6.6 7.51 -27.46
endloop
endfacet
facet normal 0.44 0.9 0
outer loop
vertex 3.64 9.31 -19.99
vertex 5.2 8.54 -27.45
vertex 3.64 9.31 -27.46
endloop
endfacet
facet normal 0.44 0.9 0
outer loop
vertex 3.64 9.31 -19.99
vertex 5.2 8.54 -20
vertex 5.2 8.54 -27.45
endloop
endfacet
facet normal 0.28 0.96 0
outer loop
vertex 1.97 9.8 -20
vertex 3.64 9.31 -27.46
vertex 1.97 9.8 -27.45
endloop
endfacet
facet normal 0.11 0.99 0
outer loop
vertex 1.97 9.8 -20
vertex 1.97 9.8 -27.45
vertex 0.24 10 -27.45
endloop
endfacet
facet normal 0.28 0.96 0
outer loop
vertex 1.97 9.8 -20
vertex 3.64 9.31 -19.99
vertex 3.64 9.31 -27.46
endloop
endfacet
facet normal 0.11 0.99 0
outer loop
vertex 0.24 10 -20
vertex 1.97 9.8 -20
vertex 0.24 10 -27.45
endloop
endfacet
facet normal -0.06 1 0
outer loop
vertex -1.5 9.89 -20
vertex 0.24 10 -20
vertex 0.24 10 -27.45
endloop
endfacet
facet normal -0.06 1 0
outer loop
vertex -1.5 9.89 -20
vertex 0.24 10 -27.45
vertex -1.5 9.89 -27.45
endloop
endfacet
facet normal -0.24 0.97 0
outer loop
vertex -3.19 9.47 -19.99
vertex -1.5 9.89 -27.45
vertex -3.2 9.47 -27.46
endloop
endfacet
facet normal -0.24 0.97 0
outer loop
vertex -3.19 9.47 -19.99
vertex -1.5 9.89 -20
vertex -1.5 9.89 -27.45
endloop
endfacet
facet normal -0.4 0.92 0
outer loop
vertex -4.79 8.78 -20
vertex -3.19 9.47 -19.99
vertex -3.2 9.47 -27.46
endloop
endfacet
facet normal -0.4 0.92 0
outer loop
vertex -4.79 8.78 -20
vertex -3.2 9.47 -27.46
vertex -4.79 8.78 -27.45
endloop
endfacet
facet normal -0.55 0.83 0
outer loop
vertex -6.25 7.81 -20
vertex -4.79 8.78 -27.45
vertex -6.25 7.81 -27.45
endloop
endfacet
facet normal -0.55 0.83 0
outer loop
vertex -6.25 7.81 -20
vertex -4.79 8.78 -20
vertex -4.79 8.78 -27.45
endloop
endfacet
facet normal -0.69 0.72 0
outer loop
vertex -7.51 6.61 -20
vertex -6.25 7.81 -27.45
vertex -7.51 6.61 -27.45
endloop
endfacet
facet normal -0.81 0.59 0
outer loop
vertex -7.51 6.61 -20
vertex -7.51 6.61 -27.45
vertex -8.54 5.2 -27.46
endloop
endfacet
facet normal -0.69 0.72 0
outer loop
vertex -7.51 6.61 -20
vertex -6.25 7.81 -20
vertex -6.25 7.81 -27.45
endloop
endfacet
facet normal -0.81 0.59 0
outer loop
vertex -8.54 5.2 -19.99
vertex -7.51 6.61 -20
vertex -8.54 5.2 -27.46
endloop
endfacet
facet normal -0.9 0.44 0
outer loop
vertex -9.31 3.64 -20
vertex -8.54 5.2 -27.46
vertex -9.31 3.64 -27.45
endloop
endfacet
facet normal -0.96 0.28 0
outer loop
vertex -9.31 3.64 -20
vertex -9.31 3.64 -27.45
vertex -9.8 1.97 -27.45
endloop
endfacet
facet normal -0.9 0.44 0
outer loop
vertex -9.31 3.64 -20
vertex -8.54 5.2 -19.99
vertex -8.54 5.2 -27.46
endloop
endfacet
facet normal -0.96 0.28 0
outer loop
vertex -9.8 1.97 -19.99
vertex -9.31 3.64 -20
vertex -9.8 1.97 -27.45
endloop
endfacet
facet normal -0.99 0.11 0
outer loop
vertex -10 0.24 -20
vertex -9.8 1.97 -27.45
vertex -10 0.24 -27.45
endloop
endfacet
facet normal -0.99 0.11 0
outer loop
vertex -10 0.24 -20
vertex -9.8 1.97 -19.99
vertex -9.8 1.97 -27.45
endloop
endfacet
facet normal -1 -0.07 0
outer loop
vertex -9.89 -1.5 -20
vertex -10 0.24 -27.45
vertex -9.88 -1.5 -27.46
endloop
endfacet
facet normal -0.97 -0.23 0
outer loop
vertex -9.89 -1.5 -20
vertex -9.88 -1.5 -27.46
vertex -9.48 -3.2 -27.45
endloop
endfacet
facet normal -1 -0.06 0
outer loop
vertex -9.89 -1.5 -20
vertex -10 0.24 -20
vertex -10 0.24 -27.45
endloop
endfacet
facet normal -0.92 -0.4 0
outer loop
vertex -9.48 -3.2 -20
vertex -9.48 -3.2 -27.45
vertex -8.78 -4.79 -27.45
endloop
endfacet
facet normal -0.97 -0.23 0
outer loop
vertex -9.48 -3.2 -20
vertex -9.89 -1.5 -20
vertex -9.48 -3.2 -27.45
endloop
endfacet
facet normal -0.91 -0.41 0
outer loop
vertex -8.77 -4.79 -19.99
vertex -9.48 -3.2 -20
vertex -8.78 -4.79 -27.45
endloop
endfacet
facet normal -0.83 -0.55 0
outer loop
vertex -7.81 -6.25 -20
vertex -8.78 -4.79 -27.45
vertex -7.81 -6.25 -27.45
endloop
endfacet
facet normal -0.72 -0.69 0
outer loop
vertex -7.81 -6.25 -20
vertex -7.81 -6.25 -27.45
vertex -6.61 -7.51 -27.46
endloop
endfacet
facet normal -0.84 -0.55 0
outer loop
vertex -7.81 -6.25 -20
vertex -8.77 -4.79 -19.99
vertex -8.78 -4.79 -27.45
endloop
endfacet
facet normal -0.72 -0.69 0
outer loop
vertex -6.61 -7.51 -19.99
vertex -7.81 -6.25 -20
vertex -6.61 -7.51 -27.46
endloop
endfacet
facet normal -0.59 -0.81 0
outer loop
vertex -5.2 -8.54 -20
vertex -6.61 -7.51 -27.46
vertex -5.2 -8.54 -27.45
endloop
endfacet
facet normal -0.59 -0.81 0
outer loop
vertex -5.2 -8.54 -20
vertex -6.61 -7.51 -19.99
vertex -6.61 -7.51 -27.46
endloop
endfacet
facet normal -0.44 -0.9 0
outer loop
vertex -3.64 -9.31 -20
vertex -5.2 -8.54 -27.45
vertex -3.64 -9.31 -27.45
endloop
endfacet
facet normal -0.28 -0.96 0
outer loop
vertex -3.64 -9.31 -20
vertex -3.64 -9.31 -27.45
vertex -1.97 -9.8 -27.45
endloop
endfacet
facet normal -0.44 -0.9 0
outer loop
vertex -3.64 -9.31 -20
vertex -5.2 -8.54 -20
vertex -5.2 -8.54 -27.45
endloop
endfacet
facet normal -0.28 -0.96 0
outer loop
vertex -1.97 -9.8 -20
vertex -3.64 -9.31 -20
vertex -1.97 -9.8 -27.45
endloop
endfacet
facet normal -0.11 -0.99 0
outer loop
vertex -0.24 -10 -19.99
vertex -1.97 -9.8 -27.45
vertex -0.23 -10 -27.46
endloop
endfacet
facet normal -0.11 -0.99 0
outer loop
vertex -0.24 -10 -19.99
vertex -1.97 -9.8 -20
vertex -1.97 -9.8 -27.45
endloop
endfacet
facet normal 0.06 -1 0
outer loop
vertex 1.5 -9.89 -20
vertex -0.23 -10 -27.46
vertex 1.5 -9.89 -27.45
endloop
endfacet
facet normal 0.06 -1 0
outer loop
vertex 1.5 -9.89 -20
vertex -0.24 -10 -19.99
vertex -0.23 -10 -27.46
endloop
endfacet
facet normal 0.23 -0.97 0
outer loop
vertex 3.2 -9.48 -20
vertex 1.5 -9.89 -27.45
vertex 3.2 -9.48 -27.45
endloop
endfacet
facet normal 0.23 -0.97 0
outer loop
vertex 3.2 -9.48 -20
vertex 1.5 -9.89 -20
vertex 1.5 -9.89 -27.45
endloop
endfacet
facet normal 0.4 -0.92 0
outer loop
vertex 4.79 -8.78 -20
vertex 3.2 -9.48 -27.45
vertex 4.79 -8.78 -27.45
endloop
endfacet
facet normal 0.4 -0.92 0
outer loop
vertex 4.79 -8.78 -20
vertex 3.2 -9.48 -20
vertex 3.2 -9.48 -27.45
endloop
endfacet
facet normal 0.55 -0.83 0
outer loop
vertex 6.24 -7.81 -19.99
vertex 4.79 -8.78 -27.45
vertex 6.25 -7.81 -27.46
endloop
endfacet
facet normal 0.56 -0.83 0
outer loop
vertex 6.24 -7.81 -19.99
vertex 4.79 -8.78 -20
vertex 4.79 -8.78 -27.45
endloop
endfacet
facet normal 0.69 -0.72 0
outer loop
vertex 7.51 -6.61 -20
vertex 6.25 -7.81 -27.46
vertex 7.51 -6.61 -27.45
endloop
endfacet
facet normal 0.69 -0.73 0
outer loop
vertex 7.51 -6.61 -20
vertex 6.24 -7.81 -19.99
vertex 6.25 -7.81 -27.46
endloop
endfacet
facet normal 0.81 -0.59 0
outer loop
vertex 8.54 -5.2 -19.99
vertex 7.51 -6.61 -27.45
vertex 8.54 -5.2 -27.45
endloop
endfacet
facet normal 0.9 -0.44 0
outer loop
vertex 8.54 -5.2 -19.99
vertex 8.54 -5.2 -27.45
vertex 9.31 -3.64 -27.45
endloop
endfacet
facet normal 0.81 -0.59 0
outer loop
vertex 8.54 -5.2 -19.99
vertex 7.51 -6.61 -20
vertex 7.51 -6.61 -27.45
endloop
endfacet
facet normal 0.9 -0.44 0
outer loop
vertex 9.31 -3.64 -20
vertex 8.54 -5.2 -19.99
vertex 9.31 -3.64 -27.45
endloop
endfacet
facet normal 0.96 -0.28 0
outer loop
vertex 9.31 -3.64 -20
vertex 9.31 -3.64 -27.45
vertex 9.8 -1.97 -27.46
endloop
endfacet
facet normal 0.96 -0.28 0
outer loop
vertex 9.8 -1.97 -20
vertex 9.31 -3.64 -20
vertex 9.8 -1.97 -27.46
endloop
endfacet
facet normal 0.99 -0.11 0
outer loop
vertex 10 -0.24 -20
vertex 9.8 -1.97 -20
vertex 9.8 -1.97 -27.46
endloop
endfacet
facet normal 0.99 -0.11 0
outer loop
vertex 10 -0.24 -20
vertex 9.8 -1.97 -27.46
vertex 10 -0.24 -27.45
endloop
endfacet
facet normal 1 0.06 0
outer loop
vertex 9.89 1.5 -19.99
vertex 10 -0.24 -20
vertex 10 -0.24 -27.45
endloop
endfacet
facet normal 1 0.06 0
outer loop
vertex 9.89 1.5 -19.99
vertex 10 -0.24 -27.45
vertex 9.89 1.5 -27.45
endloop
endfacet
facet normal 0.97 0.23 0
outer loop
vertex 9.48 3.2 -20
vertex 9.89 1.5 -19.99
vertex 9.89 1.5 -27.45
endloop
endfacet
facet normal 0.97 0.23 0
outer loop
vertex 9.48 3.2 -20
vertex 9.89 1.5 -27.45
vertex 9.48 3.2 -27.45
endloop
endfacet
facet normal 0.92 0.4 0
outer loop
vertex 9.48 3.2 -20
vertex 9.48 3.2 -27.45
vertex 8.78 4.79 -27.46
endloop
endfacet
facet normal 0.92 0.4 0
outer loop
vertex 8.78 4.79 -20
vertex 9.48 3.2 -20
vertex 8.78 4.79 -27.46
endloop
endfacet
facet normal 0.4 0.27 -0.87
outer loop
vertex 8.78 4.79 -27.46
vertex 5.32 2.42 -29.8
vertex 4.22 4.03 -29.81
endloop
endfacet
facet normal 0.3 0.39 -0.87
outer loop
vertex 6.6 7.51 -27.46
vertex 4.22 4.03 -29.81
vertex 3.03 4.97 -29.8
endloop
endfacet
facet normal 0.39 0.31 -0.86
outer loop
vertex 6.6 7.51 -27.46
vertex 8.78 4.79 -27.46
vertex 4.22 4.03 -29.81
endloop
endfacet
facet normal 0.05 0.04 -1
outer loop
vertex 6.6 7.51 -27.46
vertex 7.81 6.25 -27.45
vertex 8.78 4.79 -27.46
endloop
endfacet
facet normal 0.21 0.44 -0.87
outer loop
vertex 3.64 9.31 -27.46
vertex 3.03 4.97 -29.8
vertex 1.73 5.58 -29.8
endloop
endfacet
facet normal 0.26 0.43 -0.86
outer loop
vertex 3.64 9.31 -27.46
vertex 6.6 7.51 -27.46
vertex 3.03 4.97 -29.8
endloop
endfacet
facet normal 0.03 0.06 -1
outer loop
vertex 3.64 9.31 -27.46
vertex 5.2 8.54 -27.45
vertex 6.6 7.51 -27.46
endloop
endfacet
facet normal 0.07 0.5 -0.86
outer loop
vertex 0.14 5.82 -29.79
vertex 3.64 9.31 -27.46
vertex 1.73 5.58 -29.8
endloop
endfacet
facet normal 0.13 0.46 -0.88
outer loop
vertex 0.14 5.82 -29.79
vertex 1.97 9.8 -27.45
vertex 3.64 9.31 -27.46
endloop
endfacet
facet normal 0.06 0.49 -0.87
outer loop
vertex 0.14 5.82 -29.79
vertex 0.24 10 -27.45
vertex 1.97 9.8 -27.45
endloop
endfacet
facet normal -0.03 0.49 -0.87
outer loop
vertex 0.14 5.82 -29.79
vertex -1.5 9.89 -27.45
vertex 0.24 10 -27.45
endloop
endfacet
facet normal -0.21 0.44 -0.87
outer loop
vertex -3.2 9.47 -27.46
vertex -1.46 5.66 -29.8
vertex -3.38 4.77 -29.79
endloop
endfacet
facet normal -0.05 0.51 -0.86
outer loop
vertex -3.2 9.47 -27.46
vertex 0.14 5.82 -29.79
vertex -1.46 5.66 -29.8
endloop
endfacet
facet normal -0.11 0.46 -0.88
outer loop
vertex -3.2 9.47 -27.46
vertex -1.5 9.89 -27.45
vertex 0.14 5.82 -29.79
endloop
endfacet
facet normal -0.2 0.44 -0.88
outer loop
vertex -3.38 4.77 -29.79
vertex -4.79 8.78 -27.45
vertex -3.2 9.47 -27.46
endloop
endfacet
facet normal -0.27 0.41 -0.87
outer loop
vertex -3.38 4.77 -29.79
vertex -6.25 7.81 -27.45
vertex -4.79 8.78 -27.45
endloop
endfacet
facet normal -0.34 0.35 -0.87
outer loop
vertex -3.38 4.77 -29.79
vertex -7.51 6.61 -27.45
vertex -6.25 7.81 -27.45
endloop
endfacet
facet normal -0.38 0.28 -0.88
outer loop
vertex -8.54 5.2 -27.46
vertex -7.51 6.61 -27.45
vertex -3.38 4.77 -29.79
endloop
endfacet
facet normal -0.44 0.21 -0.87
outer loop
vertex -8.54 5.2 -27.46
vertex -4.7 3.46 -29.81
vertex -5.64 1.57 -29.78
endloop
endfacet
facet normal -0.36 0.37 -0.86
outer loop
vertex -8.54 5.2 -27.46
vertex -3.38 4.77 -29.79
vertex -4.7 3.46 -29.81
endloop
endfacet
facet normal -0.47 0.14 -0.87
outer loop
vertex -5.64 1.57 -29.78
vertex -9.8 1.97 -27.45
vertex -9.31 3.64 -27.45
endloop
endfacet
facet normal -0.48 0.06 -0.87
outer loop
vertex -5.64 1.57 -29.78
vertex -10 0.24 -27.45
vertex -9.8 1.97 -27.45
endloop
endfacet
facet normal -0.44 0.21 -0.87
outer loop
vertex -5.64 1.57 -29.78
vertex -9.31 3.64 -27.45
vertex -8.54 5.2 -27.46
endloop
endfacet
facet normal -0.47 -0.12 -0.87
outer loop
vertex -9.88 -1.5 -27.46
vertex -5.83 -0.37 -29.81
vertex -5.34 -2.39 -29.79
endloop
endfacet
facet normal -0.51 0.06 -0.86
outer loop
vertex -9.88 -1.5 -27.46
vertex -5.64 1.57 -29.78
vertex -5.83 -0.37 -29.81
endloop
endfacet
facet normal -0.46 -0.03 -0.89
outer loop
vertex -9.88 -1.5 -27.46
vertex -10 0.24 -27.45
vertex -5.64 1.57 -29.78
endloop
endfacet
facet normal -0.47 -0.12 -0.87
outer loop
vertex -5.34 -2.39 -29.79
vertex -9.48 -3.2 -27.45
vertex -9.88 -1.5 -27.46
endloop
endfacet
facet normal -0.45 -0.2 -0.87
outer loop
vertex -5.34 -2.39 -29.79
vertex -8.78 -4.79 -27.45
vertex -9.48 -3.2 -27.45
endloop
endfacet
facet normal -0.41 -0.27 -0.87
outer loop
vertex -5.34 -2.39 -29.79
vertex -7.81 -6.25 -27.45
vertex -8.78 -4.79 -27.45
endloop
endfacet
facet normal -0.3 -0.38 -0.87
outer loop
vertex -6.61 -7.51 -27.46
vertex -4.29 -3.97 -29.8
vertex -3.03 -4.97 -29.8
endloop
endfacet
facet normal -0.43 -0.28 -0.86
outer loop
vertex -6.61 -7.51 -27.46
vertex -5.34 -2.39 -29.79
vertex -4.29 -3.97 -29.8
endloop
endfacet
facet normal -0.34 -0.32 -0.88
outer loop
vertex -6.61 -7.51 -27.46
vertex -7.81 -6.25 -27.45
vertex -5.34 -2.39 -29.79
endloop
endfacet
facet normal -0.22 -0.44 -0.87
outer loop
vertex -1.81 -5.56 -29.79
vertex -3.64 -9.31 -27.45
vertex -5.2 -8.54 -27.45
endloop
endfacet
facet normal -0.14 -0.47 -0.87
outer loop
vertex -1.81 -5.56 -29.79
vertex -1.97 -9.8 -27.45
vertex -3.64 -9.31 -27.45
endloop
endfacet
facet normal -0.27 -0.38 -0.88
outer loop
vertex -1.81 -5.56 -29.79
vertex -5.2 -8.54 -27.45
vertex -6.61 -7.51 -27.46
endloop
endfacet
facet normal -0.22 -0.47 -0.85
outer loop
vertex -1.81 -5.56 -29.79
vertex -6.61 -7.51 -27.46
vertex -3.03 -4.97 -29.8
endloop
endfacet
facet normal -0.06 -0.48 -0.87
outer loop
vertex -0.23 -10 -27.46
vertex -1.97 -9.8 -27.45
vertex -1.81 -5.56 -29.79
endloop
endfacet
facet normal -0.07 -0.48 -0.87
outer loop
vertex -0.23 -10 -27.46
vertex -1.81 -5.56 -29.79
vertex 0.29 -5.84 -29.8
endloop
endfacet
facet normal 0.11 -0.5 -0.86
outer loop
vertex 1.86 -5.52 -29.79
vertex -0.23 -10 -27.46
vertex 0.29 -5.84 -29.8
endloop
endfacet
facet normal 0.11 -0.48 -0.87
outer loop
vertex 1.86 -5.52 -29.79
vertex 3.2 -9.48 -27.45
vertex 1.5 -9.89 -27.45
endloop
endfacet
facet normal 0.2 -0.45 -0.87
outer loop
vertex 1.86 -5.52 -29.79
vertex 4.79 -8.78 -27.45
vertex 3.2 -9.48 -27.45
endloop
endfacet
facet normal 0.04 -0.47 -0.88
outer loop
vertex 1.86 -5.52 -29.79
vertex 1.5 -9.89 -27.45
vertex -0.23 -10 -27.46
endloop
endfacet
facet normal 0.35 -0.34 -0.87
outer loop
vertex 6.25 -7.81 -27.46
vertex 3.31 -4.82 -29.8
vertex 4.81 -3.33 -29.79
endloop
endfacet
facet normal 0.22 -0.46 -0.86
outer loop
vertex 6.25 -7.81 -27.46
vertex 1.86 -5.52 -29.79
vertex 3.31 -4.82 -29.8
endloop
endfacet
facet normal 0.26 -0.4 -0.88
outer loop
vertex 6.25 -7.81 -27.46
vertex 4.79 -8.78 -27.45
vertex 1.86 -5.52 -29.79
endloop
endfacet
facet normal 0.4 -0.29 -0.87
outer loop
vertex 4.81 -3.33 -29.79
vertex 8.54 -5.2 -27.45
vertex 7.51 -6.61 -27.45
endloop
endfacet
facet normal 0.44 -0.22 -0.87
outer loop
vertex 4.81 -3.33 -29.79
vertex 9.31 -3.64 -27.45
vertex 8.54 -5.2 -27.45
endloop
endfacet
facet normal 0.34 -0.35 -0.88
outer loop
vertex 4.81 -3.33 -29.79
vertex 7.51 -6.61 -27.45
vertex 6.25 -7.81 -27.46
endloop
endfacet
facet normal 0.46 -0.23 -0.86
outer loop
vertex 9.8 -1.97 -27.46
vertex 4.81 -3.33 -29.79
vertex 5.6 -1.64 -29.81
endloop
endfacet
facet normal 0.49 -0.04 -0.87
outer loop
vertex 9.8 -1.97 -27.46
vertex 5.6 -1.64 -29.81
vertex 5.84 0.46 -29.78
endloop
endfacet
facet normal 0.45 -0.14 -0.88
outer loop
vertex 9.8 -1.97 -27.46
vertex 9.31 -3.64 -27.45
vertex 4.81 -3.33 -29.79
endloop
endfacet
facet normal 0.5 0.12 -0.86
outer loop
vertex 5.84 0.46 -29.78
vertex 5.32 2.42 -29.8
vertex 8.78 4.79 -27.46
endloop
endfacet
facet normal 0.43 0.18 -0.88
outer loop
vertex 5.84 0.46 -29.78
vertex 8.78 4.79 -27.46
vertex 9.48 3.2 -27.45
endloop
endfacet
facet normal 0.49 0.03 -0.87
outer loop
vertex 5.84 0.46 -29.78
vertex 9.89 1.5 -27.45
vertex 10 -0.24 -27.45
endloop
endfacet
facet normal 0.47 0.11 -0.87
outer loop
vertex 5.84 0.46 -29.78
vertex 9.48 3.2 -27.45
vertex 9.89 1.5 -27.45
endloop
endfacet
facet normal 0.48 -0.05 -0.87
outer loop
vertex 5.84 0.46 -29.78
vertex 10 -0.24 -27.45
vertex 9.8 -1.97 -27.46
endloop
endfacet
facet normal 0.83 0.55 0
outer loop
vertex 5.32 2.42 -29.8
vertex 5.34 2.39 -37.66
vertex 4.24 4.04 -37.65
endloop
endfacet
facet normal 0.83 0.56 0
outer loop
vertex 4.22 4.03 -29.81
vertex 5.32 2.42 -29.8
vertex 4.24 4.04 -37.65
endloop
endfacet
facet normal 0.58 0.81 -0.01
outer loop
vertex 3.03 4.97 -29.8
vertex 4.24 4.04 -37.65
vertex 2.59 5.23 -37.64
endloop
endfacet
facet normal 0.62 0.78 0
outer loop
vertex 3.03 4.97 -29.8
vertex 4.22 4.03 -29.81
vertex 4.24 4.04 -37.65
endloop
endfacet
facet normal 0.32 0.95 -0.01
outer loop
vertex 1.73 5.58 -29.8
vertex 2.59 5.23 -37.64
vertex 1.15 5.71 -37.65
endloop
endfacet
facet normal 0.42 0.91 0.01
outer loop
vertex 1.73 5.58 -29.8
vertex 3.03 4.97 -29.8
vertex 2.59 5.23 -37.64
endloop
endfacet
facet normal 0.15 0.99 0.01
outer loop
vertex 0.14 5.82 -29.79
vertex 1.73 5.58 -29.8
vertex 1.15 5.71 -37.65
endloop
endfacet
facet normal 0.09 1 0
outer loop
vertex 0.14 5.82 -29.79
vertex 1.15 5.71 -37.65
vertex -0.33 5.84 -37.66
endloop
endfacet
facet normal -0.1 0.99 0.01
outer loop
vertex -1.46 5.66 -29.8
vertex 0.14 5.82 -29.79
vertex -0.33 5.84 -37.66
endloop
endfacet
facet normal -0.24 0.97 -0.01
outer loop
vertex -1.46 5.66 -29.8
vertex -0.33 5.84 -37.66
vertex -2.34 5.35 -37.64
endloop
endfacet
facet normal -0.52 0.85 -0.01
outer loop
vertex -3.38 4.77 -29.79
vertex -2.34 5.35 -37.64
vertex -3.64 4.55 -37.66
endloop
endfacet
facet normal -0.42 0.91 0.01
outer loop
vertex -3.38 4.77 -29.79
vertex -1.46 5.66 -29.8
vertex -2.34 5.35 -37.64
endloop
endfacet
facet normal -0.71 0.7 0
outer loop
vertex -3.38 4.77 -29.79
vertex -3.64 4.55 -37.66
vertex -4.71 3.47 -37.65
endloop
endfacet
facet normal -0.7 0.71 0
outer loop
vertex -4.7 3.46 -29.81
vertex -3.38 4.77 -29.79
vertex -4.71 3.47 -37.65
endloop
endfacet
facet normal -0.9 0.44 0
outer loop
vertex -5.64 1.57 -29.78
vertex -4.71 3.47 -37.65
vertex -5.6 1.64 -37.64
endloop
endfacet
facet normal -0.9 0.45 0
outer loop
vertex -5.64 1.57 -29.78
vertex -4.7 3.46 -29.81
vertex -4.71 3.47 -37.65
endloop
endfacet
facet normal -0.99 0.15 0
outer loop
vertex -5.64 1.57 -29.78
vertex -5.6 1.64 -37.64
vertex -5.82 0.14 -37.65
endloop
endfacet
facet normal -1 0.1 0.01
outer loop
vertex -5.83 -0.37 -29.81
vertex -5.64 1.57 -29.78
vertex -5.82 0.14 -37.65
endloop
endfacet
facet normal -1 -0.09 -0.01
outer loop
vertex -5.83 -0.37 -29.81
vertex -5.82 0.14 -37.65
vertex -5.69 -1.34 -37.66
endloop
endfacet
facet normal -0.97 -0.24 0.01
outer loop
vertex -5.34 -2.39 -29.79
vertex -5.83 -0.37 -29.81
vertex -5.69 -1.34 -37.66
endloop
endfacet
facet normal -0.91 -0.4 -0.01
outer loop
vertex -5.34 -2.39 -29.79
vertex -5.69 -1.34 -37.66
vertex -4.82 -3.31 -37.65
endloop
endfacet
facet normal -0.83 -0.55 0.01
outer loop
vertex -4.29 -3.97 -29.8
vertex -5.34 -2.39 -29.79
vertex -4.82 -3.31 -37.65
endloop
endfacet
facet normal -0.71 -0.7 -0.01
outer loop
vertex -4.29 -3.97 -29.8
vertex -4.82 -3.31 -37.65
vertex -3.4 -4.76 -37.65
endloop
endfacet
facet normal -0.62 -0.78 0.01
outer loop
vertex -3.03 -4.97 -29.8
vertex -4.29 -3.97 -29.8
vertex -3.4 -4.76 -37.65
endloop
endfacet
facet normal -0.46 -0.89 0
outer loop
vertex -1.81 -5.56 -29.79
vertex -3.4 -4.76 -37.65
vertex -2.12 -5.43 -37.66
endloop
endfacet
facet normal -0.44 -0.9 0
outer loop
vertex -1.81 -5.56 -29.79
vertex -3.03 -4.97 -29.8
vertex -3.4 -4.76 -37.65
endloop
endfacet
facet normal -0.24 -0.97 -0.01
outer loop
vertex -1.81 -5.56 -29.79
vertex -2.12 -5.43 -37.66
vertex -0.65 -5.8 -37.64
endloop
endfacet
facet normal 0.06 -1 -0.01
outer loop
vertex 0.29 -5.84 -29.8
vertex -0.65 -5.8 -37.64
vertex 1.42 -5.67 -37.66
endloop
endfacet
facet normal -0.13 -0.99 0.01
outer loop
vertex 0.29 -5.84 -29.8
vertex -1.81 -5.56 -29.79
vertex -0.65 -5.8 -37.64
endloop
endfacet
facet normal 0.4 -0.92 0
outer loop
vertex 1.86 -5.52 -29.79
vertex 1.42 -5.67 -37.66
vertex 3.17 -4.91 -37.65
endloop
endfacet
facet normal 0.2 -0.98 0.01
outer loop
vertex 1.86 -5.52 -29.79
vertex 0.29 -5.84 -29.8
vertex 1.42 -5.67 -37.66
endloop
endfacet
facet normal 0.43 -0.9 0
outer loop
vertex 3.31 -4.82 -29.8
vertex 1.86 -5.52 -29.79
vertex 3.17 -4.91 -37.65
endloop
endfacet
facet normal 0.66 -0.75 0
outer loop
vertex 3.31 -4.82 -29.8
vertex 3.17 -4.91 -37.65
vertex 4.37 -3.85 -37.65
endloop
endfacet
facet normal 0.7 -0.71 0.01
outer loop
vertex 4.81 -3.33 -29.79
vertex 3.31 -4.82 -29.8
vertex 4.37 -3.85 -37.65
endloop
endfacet
facet normal 0.83 -0.56 -0.01
outer loop
vertex 4.81 -3.33 -29.79
vertex 4.37 -3.85 -37.65
vertex 5.23 -2.59 -37.64
endloop
endfacet
facet normal 0.91 -0.42 0.01
outer loop
vertex 5.6 -1.64 -29.81
vertex 4.81 -3.33 -29.79
vertex 5.23 -2.59 -37.64
endloop
endfacet
facet normal 0.95 -0.32 -0.01
outer loop
vertex 5.6 -1.64 -29.81
vertex 5.23 -2.59 -37.64
vertex 5.71 -1.15 -37.66
endloop
endfacet
facet normal 0.99 -0.11 0.01
outer loop
vertex 5.84 0.46 -29.78
vertex 5.6 -1.64 -29.81
vertex 5.71 -1.15 -37.66
endloop
endfacet
facet normal 1 -0.08 0
outer loop
vertex 5.84 0.46 -29.78
vertex 5.71 -1.15 -37.66
vertex 5.83 0.37 -37.64
endloop
endfacet
facet normal 0.97 0.24 0
outer loop
vertex 5.84 0.46 -29.78
vertex 5.83 0.37 -37.64
vertex 5.34 2.39 -37.66
endloop
endfacet
facet normal 0.97 0.26 0
outer loop
vertex 5.32 2.42 -29.8
vertex 5.84 0.46 -29.78
vertex 5.34 2.39 -37.66
endloop
endfacet
facet normal 0.45 0.2 0.87
outer loop
vertex 9.48 3.2 -40
vertex 8.78 4.79 -40
vertex 5.34 2.39 -37.66
endloop
endfacet
facet normal 0.41 0.27 0.87
outer loop
vertex 8.78 4.79 -40
vertex 7.81 6.25 -40
vertex 5.34 2.39 -37.66
endloop
endfacet
facet normal 0.47 0.12 0.87
outer loop
vertex 9.89 1.5 -39.99
vertex 5.34 2.39 -37.66
vertex 5.83 0.37 -37.64
endloop
endfacet
facet normal 0.47 0.12 0.87
outer loop
vertex 9.89 1.5 -39.99
vertex 9.48 3.2 -40
vertex 5.34 2.39 -37.66
endloop
endfacet
facet normal 0.51 -0.05 0.86
outer loop
vertex 5.71 -1.15 -37.66
vertex 9.89 1.5 -39.99
vertex 5.83 0.37 -37.64
endloop
endfacet
facet normal 0.47 0.02 0.88
outer loop
vertex 5.71 -1.15 -37.66
vertex 10 -0.24 -40
vertex 9.89 1.5 -39.99
endloop
endfacet
facet normal 0.47 -0.14 0.87
outer loop
vertex 5.71 -1.15 -37.66
vertex 9.31 -3.64 -40
vertex 9.8 -1.97 -40
endloop
endfacet
facet normal 0.49 -0.06 0.87
outer loop
vertex 5.71 -1.15 -37.66
vertex 9.8 -1.97 -40
vertex 10 -0.24 -40
endloop
endfacet
facet normal 0.4 -0.28 0.87
outer loop
vertex 8.54 -5.2 -39.99
vertex 5.23 -2.59 -37.64
vertex 4.37 -3.85 -37.65
endloop
endfacet
facet normal 0.49 -0.15 0.86
outer loop
vertex 8.54 -5.2 -39.99
vertex 5.71 -1.15 -37.66
vertex 5.23 -2.59 -37.64
endloop
endfacet
facet normal 0.43 -0.21 0.88
outer loop
vertex 8.54 -5.2 -39.99
vertex 9.31 -3.64 -40
vertex 5.71 -1.15 -37.66
endloop
endfacet
facet normal 0.38 -0.33 0.86
outer loop
vertex 6.24 -7.81 -39.99
vertex 8.54 -5.2 -39.99
vertex 4.37 -3.85 -37.65
endloop
endfacet
facet normal 0.05 -0.04 1
outer loop
vertex 6.24 -7.81 -39.99
vertex 7.51 -6.61 -40
vertex 8.54 -5.2 -39.99
endloop
endfacet
facet normal 0.32 -0.36 0.87
outer loop
vertex 6.24 -7.81 -39.99
vertex 4.37 -3.85 -37.65
vertex 3.17 -4.91 -37.65
endloop
endfacet
facet normal 0.25 -0.39 0.88
outer loop
vertex 1.42 -5.67 -37.66
vertex 4.79 -8.78 -40
vertex 6.24 -7.81 -39.99
endloop
endfacet
facet normal 0.12 -0.48 0.87
outer loop
vertex 1.42 -5.67 -37.66
vertex 1.5 -9.89 -40
vertex 3.2 -9.48 -40
endloop
endfacet
facet normal 0.2 -0.45 0.87
outer loop
vertex 1.42 -5.67 -37.66
vertex 3.2 -9.48 -40
vertex 4.79 -8.78 -40
endloop
endfacet
facet normal 0.2 -0.48 0.86
outer loop
vertex 1.42 -5.67 -37.66
vertex 6.24 -7.81 -39.99
vertex 3.17 -4.91 -37.65
endloop
endfacet
facet normal 0.04 -0.48 0.87
outer loop
vertex -0.24 -10 -39.99
vertex 1.5 -9.89 -40
vertex 1.42 -5.67 -37.66
endloop
endfacet
facet normal 0.04 -0.49 0.87
outer loop
vertex -0.24 -10 -39.99
vertex 1.42 -5.67 -37.66
vertex -0.65 -5.8 -37.64
endloop
endfacet
facet normal -0.22 -0.44 0.87
outer loop
vertex -2.12 -5.43 -37.66
vertex -5.2 -8.54 -40
vertex -3.64 -9.31 -40
endloop
endfacet
facet normal -0.14 -0.47 0.87
outer loop
vertex -2.12 -5.43 -37.66
vertex -3.64 -9.31 -40
vertex -1.97 -9.8 -40
endloop
endfacet
facet normal -0.14 -0.49 0.86
outer loop
vertex -2.12 -5.43 -37.66
vertex -0.24 -10 -39.99
vertex -0.65 -5.8 -37.64
endloop
endfacet
facet normal -0.06 -0.47 0.88
outer loop
vertex -2.12 -5.43 -37.66
vertex -1.97 -9.8 -40
vertex -0.24 -10 -39.99
endloop
endfacet
facet normal -0.23 -0.46 0.86
outer loop
vertex -6.61 -7.51 -39.99
vertex -2.12 -5.43 -37.66
vertex -3.4 -4.76 -37.65
endloop
endfacet
facet normal -0.28 -0.39 0.88
outer loop
vertex -6.61 -7.51 -39.99
vertex -5.2 -8.54 -40
vertex -2.12 -5.43 -37.66
endloop
endfacet
facet normal -0.35 -0.34 0.87
outer loop
vertex -6.61 -7.51 -39.99
vertex -3.4 -4.76 -37.65
vertex -4.82 -3.31 -37.65
endloop
endfacet
facet normal -0.05 -0.04 1
outer loop
vertex -8.77 -4.79 -39.99
vertex -7.81 -6.25 -40
vertex -6.61 -7.51 -39.99
endloop
endfacet
facet normal -0.45 -0.19 0.87
outer loop
vertex -8.77 -4.79 -39.99
vertex -4.82 -3.31 -37.65
vertex -5.69 -1.34 -37.66
endloop
endfacet
facet normal -0.39 -0.31 0.86
outer loop
vertex -8.77 -4.79 -39.99
vertex -6.61 -7.51 -39.99
vertex -4.82 -3.31 -37.65
endloop
endfacet
facet normal -0.49 -0.03 0.87
outer loop
vertex -5.69 -1.34 -37.66
vertex -10 0.24 -40
vertex -9.89 -1.5 -40
endloop
endfacet
facet normal -0.48 -0.12 0.87
outer loop
vertex -5.69 -1.34 -37.66
vertex -9.89 -1.5 -40
vertex -9.48 -3.2 -40
endloop
endfacet
facet normal -0.45 -0.19 0.87
outer loop
vertex -5.69 -1.34 -37.66
vertex -9.48 -3.2 -40
vertex -8.77 -4.79 -39.99
endloop
endfacet
facet normal -0.48 0.07 0.87
outer loop
vertex -9.8 1.97 -39.99
vertex -5.82 0.14 -37.65
vertex -5.6 1.64 -37.64
endloop
endfacet
facet normal -0.46 0.05 0.89
outer loop
vertex -9.8 1.97 -39.99
vertex -10 0.24 -40
vertex -5.69 -1.34 -37.66
endloop
endfacet
facet normal -0.52 -0.05 0.85
outer loop
vertex -9.8 1.97 -39.99
vertex -5.69 -1.34 -37.66
vertex -5.82 0.14 -37.65
endloop
endfacet
facet normal -0.06 0.02 1
outer loop
vertex -8.54 5.2 -39.99
vertex -9.31 3.64 -40
vertex -9.8 1.97 -39.99
endloop
endfacet
facet normal -0.44 0.22 0.87
outer loop
vertex -8.54 5.2 -39.99
vertex -5.6 1.64 -37.64
vertex -4.71 3.47 -37.65
endloop
endfacet
facet normal -0.47 0.18 0.86
outer loop
vertex -8.54 5.2 -39.99
vertex -9.8 1.97 -39.99
vertex -5.6 1.64 -37.64
endloop
endfacet
facet normal -0.27 0.41 0.87
outer loop
vertex -3.64 4.55 -37.66
vertex -4.79 8.78 -40
vertex -6.25 7.81 -40
endloop
endfacet
facet normal -0.34 0.35 0.87
outer loop
vertex -3.64 4.55 -37.66
vertex -6.25 7.81 -40
vertex -7.51 6.61 -40
endloop
endfacet
facet normal -0.38 0.28 0.88
outer loop
vertex -3.64 4.55 -37.66
vertex -7.51 6.61 -40
vertex -8.54 5.2 -39.99
endloop
endfacet
facet normal -0.36 0.36 0.86
outer loop
vertex -3.64 4.55 -37.66
vertex -8.54 5.2 -39.99
vertex -4.71 3.47 -37.65
endloop
endfacet
facet normal -0.19 0.43 0.88
outer loop
vertex -3.2 9.47 -39.99
vertex -4.79 8.78 -40
vertex -3.64 4.55 -37.66
endloop
endfacet
facet normal -0.28 0.43 0.86
outer loop
vertex -3.2 9.47 -39.99
vertex -3.64 4.55 -37.66
vertex -2.34 5.35 -37.64
endloop
endfacet
facet normal -0.11 0.48 0.87
outer loop
vertex -3.2 9.47 -39.99
vertex -2.34 5.35 -37.64
vertex -0.33 5.84 -37.66
endloop
endfacet
facet normal 0.06 0.48 0.87
outer loop
vertex -0.33 5.84 -37.66
vertex 1.97 9.8 -40
vertex 0.24 10 -40
endloop
endfacet
facet normal -0.03 0.49 0.87
outer loop
vertex -0.33 5.84 -37.66
vertex 0.24 10 -40
vertex -1.5 9.89 -40
endloop
endfacet
facet normal -0.11 0.47 0.87
outer loop
vertex -0.33 5.84 -37.66
vertex -1.5 9.89 -40
vertex -3.2 9.47 -39.99
endloop
endfacet
facet normal 0.15 0.46 0.87
outer loop
vertex 3.64 9.31 -39.99
vertex 1.15 5.71 -37.65
vertex 2.59 5.23 -37.64
endloop
endfacet
facet normal 0.13 0.45 0.88
outer loop
vertex 3.64 9.31 -39.99
vertex 1.97 9.8 -40
vertex -0.33 5.84 -37.66
endloop
endfacet
facet normal 0.04 0.52 0.85
outer loop
vertex 3.64 9.31 -39.99
vertex -0.33 5.84 -37.66
vertex 1.15 5.71 -37.65
endloop
endfacet
facet normal 0.34 0.32 0.88
outer loop
vertex 6.61 7.5 -39.99
vertex 5.34 2.39 -37.66
vertex 7.81 6.25 -40
endloop
endfacet
facet normal 0.43 0.28 0.86
outer loop
vertex 6.61 7.5 -39.99
vertex 4.24 4.04 -37.65
vertex 5.34 2.39 -37.66
endloop
endfacet
facet normal 0.29 0.39 0.87
outer loop
vertex 6.61 7.5 -39.99
vertex 2.59 5.23 -37.64
vertex 4.24 4.04 -37.65
endloop
endfacet
facet normal 0.26 0.43 0.86
outer loop
vertex 6.61 7.5 -39.99
vertex 3.64 9.31 -39.99
vertex 2.59 5.23 -37.64
endloop
endfacet
facet normal 0.03 0.06 1
outer loop
vertex 6.61 7.5 -39.99
vertex 5.2 8.54 -40
vertex 3.64 9.31 -39.99
endloop
endfacet
facet normal 0.83 0.55 0
outer loop
vertex 7.81 6.25 -40
vertex 8.78 4.79 -40
vertex 8.78 4.79 -47.5
endloop
endfacet
facet normal 0.83 0.55 0
outer loop
vertex 7.81 6.25 -40
vertex 8.78 4.79 -47.5
vertex 7.81 6.25 -47.5
endloop
endfacet
facet normal 0.72 0.69 0
outer loop
vertex 6.61 7.5 -39.99
vertex 7.81 6.25 -47.5
vertex 6.61 7.51 -47.5
endloop
endfacet
facet normal 0.72 0.69 0
outer loop
vertex 6.61 7.5 -39.99
vertex 7.81 6.25 -40
vertex 7.81 6.25 -47.5
endloop
endfacet
facet normal 0.59 0.81 0
outer loop
vertex 5.2 8.54 -40
vertex 6.61 7.51 -47.5
vertex 5.2 8.54 -47.5
endloop
endfacet
facet normal 0.44 0.9 0
outer loop
vertex 5.2 8.54 -40
vertex 5.2 8.54 -47.5
vertex 3.64 9.31 -47.5
endloop
endfacet
facet normal 0.59 0.8 0
outer loop
vertex 5.2 8.54 -40
vertex 6.61 7.5 -39.99
vertex 6.61 7.51 -47.5
endloop
endfacet
facet normal 0.28 0.96 0
outer loop
vertex 3.64 9.31 -39.99
vertex 3.64 9.31 -47.5
vertex 1.97 9.8 -47.5
endloop
endfacet
facet normal 0.44 0.9 0
outer loop
vertex 3.64 9.31 -39.99
vertex 5.2 8.54 -40
vertex 3.64 9.31 -47.5
endloop
endfacet
facet normal 0.28 0.96 0
outer loop
vertex 1.97 9.8 -40
vertex 3.64 9.31 -39.99
vertex 1.97 9.8 -47.5
endloop
endfacet
facet normal 0.11 0.99 0
outer loop
vertex 0.24 10 -40
vertex 1.97 9.8 -40
vertex 1.97 9.8 -47.5
endloop
endfacet
facet normal 0.11 0.99 0
outer loop
vertex 0.24 10 -40
vertex 1.97 9.8 -47.5
vertex 0.24 10 -47.5
endloop
endfacet
facet normal -0.06 1 0
outer loop
vertex 0.24 10 -40
vertex 0.24 10 -47.5
vertex -1.5 9.89 -47.5
endloop
endfacet
facet normal -0.23 0.97 0
outer loop
vertex -1.5 9.89 -40
vertex -1.5 9.89 -47.5
vertex -3.2 9.48 -47.5
endloop
endfacet
facet normal -0.06 1 0
outer loop
vertex -1.5 9.89 -40
vertex 0.24 10 -40
vertex -1.5 9.89 -47.5
endloop
endfacet
facet normal -0.24 0.97 0
outer loop
vertex -3.2 9.47 -39.99
vertex -1.5 9.89 -40
vertex -3.2 9.48 -47.5
endloop
endfacet
facet normal -0.4 0.92 0
outer loop
vertex -4.79 8.78 -40
vertex -3.2 9.48 -47.5
vertex -4.79 8.78 -47.5
endloop
endfacet
facet normal -0.55 0.83 0
outer loop
vertex -4.79 8.78 -40
vertex -4.79 8.78 -47.5
vertex -6.25 7.81 -47.5
endloop
endfacet
facet normal -0.4 0.92 0
outer loop
vertex -4.79 8.78 -40
vertex -3.2 9.47 -39.99
vertex -3.2 9.48 -47.5
endloop
endfacet
facet normal -0.55 0.83 0
outer loop
vertex -6.25 7.81 -40
vertex -4.79 8.78 -40
vertex -6.25 7.81 -47.5
endloop
endfacet
facet normal -0.69 0.72 0
outer loop
vertex -7.51 6.61 -40
vertex -6.25 7.81 -47.5
vertex -7.51 6.61 -47.5
endloop
endfacet
facet normal -0.69 0.72 0
outer loop
vertex -7.51 6.61 -40
vertex -6.25 7.81 -40
vertex -6.25 7.81 -47.5
endloop
endfacet
facet normal -0.81 0.59 0
outer loop
vertex -8.54 5.2 -39.99
vertex -7.51 6.61 -47.5
vertex -8.54 5.2 -47.5
endloop
endfacet
facet normal -0.9 0.44 0
outer loop
vertex -8.54 5.2 -39.99
vertex -8.54 5.2 -47.5
vertex -9.31 3.64 -47.5
endloop
endfacet
facet normal -0.81 0.59 0
outer loop
vertex -8.54 5.2 -39.99
vertex -7.51 6.61 -40
vertex -7.51 6.61 -47.5
endloop
endfacet
facet normal -0.9 0.44 0
outer loop
vertex -9.31 3.64 -40
vertex -8.54 5.2 -39.99
vertex -9.31 3.64 -47.5
endloop
endfacet
facet normal -0.96 0.28 0
outer loop
vertex -9.8 1.97 -39.99
vertex -9.31 3.64 -47.5
vertex -9.8 1.97 -47.5
endloop
endfacet
facet normal -0.99 0.11 0
outer loop
vertex -9.8 1.97 -39.99
vertex -9.8 1.97 -47.5
vertex -10 0.24 -47.5
endloop
endfacet
facet normal -0.96 0.28 0
outer loop
vertex -9.8 1.97 -39.99
vertex -9.31 3.64 -40
vertex -9.31 3.64 -47.5
endloop
endfacet
facet normal -0.99 0.11 0
outer loop
vertex -10 0.24 -40
vertex -9.8 1.97 -39.99
vertex -10 0.24 -47.5
endloop
endfacet
facet normal -1 -0.06 0
outer loop
vertex -9.89 -1.5 -40
vertex -10 0.24 -47.5
vertex -9.89 -1.5 -47.5
endloop
endfacet
facet normal -1 -0.06 0
outer loop
vertex -9.89 -1.5 -40
vertex -10 0.24 -40
vertex -10 0.24 -47.5
endloop
endfacet
facet normal -0.97 -0.23 0
outer loop
vertex -9.48 -3.2 -40
vertex -9.89 -1.5 -47.5
vertex -9.48 -3.2 -47.5
endloop
endfacet
facet normal -0.92 -0.4 0
outer loop
vertex -9.48 -3.2 -40
vertex -9.48 -3.2 -47.5
vertex -8.78 -4.79 -47.5
endloop
endfacet
facet normal -0.97 -0.23 0
outer loop
vertex -9.48 -3.2 -40
vertex -9.89 -1.5 -40
vertex -9.89 -1.5 -47.5
endloop
endfacet
facet normal -0.91 -0.41 0
outer loop
vertex -8.77 -4.79 -39.99
vertex -9.48 -3.2 -40
vertex -8.78 -4.79 -47.5
endloop
endfacet
facet normal -0.83 -0.55 0
outer loop
vertex -7.81 -6.25 -40
vertex -8.78 -4.79 -47.5
vertex -7.81 -6.25 -47.5
endloop
endfacet
facet normal -0.72 -0.69 0
outer loop
vertex -7.81 -6.25 -40
vertex -7.81 -6.25 -47.5
vertex -6.61 -7.51 -47.5
endloop
endfacet
facet normal -0.84 -0.55 0
outer loop
vertex -7.81 -6.25 -40
vertex -8.77 -4.79 -39.99
vertex -8.78 -4.79 -47.5
endloop
endfacet
facet normal -0.72 -0.69 0
outer loop
vertex -6.61 -7.51 -39.99
vertex -7.81 -6.25 -40
vertex -6.61 -7.51 -47.5
endloop
endfacet
facet normal -0.59 -0.81 0
outer loop
vertex -5.2 -8.54 -40
vertex -6.61 -7.51 -47.5
vertex -5.2 -8.54 -47.5
endloop
endfacet
facet normal -0.44 -0.9 0
outer loop
vertex -5.2 -8.54 -40
vertex -5.2 -8.54 -47.5
vertex -3.64 -9.31 -47.5
endloop
endfacet
facet normal -0.59 -0.81 0
outer loop
vertex -5.2 -8.54 -40
vertex -6.61 -7.51 -39.99
vertex -6.61 -7.51 -47.5
endloop
endfacet
facet normal -0.44 -0.9 0
outer loop
vertex -3.64 -9.31 -40
vertex -5.2 -8.54 -40
vertex -3.64 -9.31 -47.5
endloop
endfacet
facet normal -0.28 -0.96 0
outer loop
vertex -1.97 -9.8 -40
vertex -3.64 -9.31 -47.5
vertex -1.97 -9.8 -47.5
endloop
endfacet
facet normal -0.28 -0.96 0
outer loop
vertex -1.97 -9.8 -40
vertex -3.64 -9.31 -40
vertex -3.64 -9.31 -47.5
endloop
endfacet
facet normal -0.11 -0.99 0
outer loop
vertex -0.24 -10 -39.99
vertex -1.97 -9.8 -47.5
vertex -0.24 -10 -47.5
endloop
endfacet
facet normal -0.11 -0.99 0
outer loop
vertex -0.24 -10 -39.99
vertex -1.97 -9.8 -40
vertex -1.97 -9.8 -47.5
endloop
endfacet
facet normal 0.06 -1 0
outer loop
vertex 1.5 -9.89 -40
vertex -0.24 -10 -47.5
vertex 1.5 -9.89 -47.5
endloop
endfacet
facet normal 0.23 -0.97 0
outer loop
vertex 1.5 -9.89 -40
vertex 1.5 -9.89 -47.5
vertex 3.2 -9.48 -47.5
endloop
endfacet
facet normal 0.06 -1 0
outer loop
vertex 1.5 -9.89 -40
vertex -0.24 -10 -39.99
vertex -0.24 -10 -47.5
endloop
endfacet
facet normal 0.4 -0.92 0
outer loop
vertex 3.2 -9.48 -40
vertex 3.2 -9.48 -47.5
vertex 4.79 -8.78 -47.5
endloop
endfacet
facet normal 0.23 -0.97 0
outer loop
vertex 3.2 -9.48 -40
vertex 1.5 -9.89 -40
vertex 3.2 -9.48 -47.5
endloop
endfacet
facet normal 0.4 -0.92 0
outer loop
vertex 4.79 -8.78 -40
vertex 3.2 -9.48 -40
vertex 4.79 -8.78 -47.5
endloop
endfacet
facet normal 0.55 -0.83 0
outer loop
vertex 6.24 -7.81 -39.99
vertex 4.79 -8.78 -47.5
vertex 6.25 -7.81 -47.5
endloop
endfacet
facet normal 0.69 -0.72 0
outer loop
vertex 6.24 -7.81 -39.99
vertex 6.25 -7.81 -47.5
vertex 7.51 -6.61 -47.5
endloop
endfacet
facet normal 0.56 -0.83 0
outer loop
vertex 6.24 -7.81 -39.99
vertex 4.79 -8.78 -40
vertex 4.79 -8.78 -47.5
endloop
endfacet
facet normal 0.69 -0.73 0
outer loop
vertex 7.51 -6.61 -40
vertex 6.24 -7.81 -39.99
vertex 7.51 -6.61 -47.5
endloop
endfacet
facet normal 0.81 -0.59 0
outer loop
vertex 8.54 -5.2 -39.99
vertex 7.51 -6.61 -47.5
vertex 8.54 -5.2 -47.5
endloop
endfacet
facet normal 0.81 -0.59 0
outer loop
vertex 8.54 -5.2 -39.99
vertex 7.51 -6.61 -40
vertex 7.51 -6.61 -47.5
endloop
endfacet
facet normal 0.9 -0.44 0
outer loop
vertex 9.31 -3.64 -40
vertex 8.54 -5.2 -39.99
vertex 8.54 -5.2 -47.5
endloop
endfacet
facet normal 0.9 -0.44 0
outer loop
vertex 9.31 -3.64 -40
vertex 8.54 -5.2 -47.5
vertex 9.31 -3.64 -47.5
endloop
endfacet
facet normal 0.96 -0.28 0
outer loop
vertex 9.31 -3.64 -40
vertex 9.31 -3.64 -47.5
vertex 9.8 -1.97 -47.5
endloop
endfacet
facet normal 0.96 -0.28 0
outer loop
vertex 9.8 -1.97 -40
vertex 9.31 -3.64 -40
vertex 9.8 -1.97 -47.5
endloop
endfacet
facet normal 0.99 -0.11 0
outer loop
vertex 10 -0.24 -40
vertex 9.8 -1.97 -40
vertex 9.8 -1.97 -47.5
endloop
endfacet
facet normal 0.99 -0.11 0
outer loop
vertex 10 -0.24 -40
vertex 9.8 -1.97 -47.5
vertex 10 -0.24 -47.5
endloop
endfacet
facet normal 1 0.06 0
outer loop
vertex 9.89 1.5 -39.99
vertex 10 -0.24 -40
vertex 10 -0.24 -47.5
endloop
endfacet
facet normal 1 0.06 0
outer loop
vertex 9.89 1.5 -39.99
vertex 10 -0.24 -47.5
vertex 9.89 1.5 -47.5
endloop
endfacet
facet normal 0.97 0.23 0
outer loop
vertex 9.48 3.2 -40
vertex 9.89 1.5 -39.99
vertex 9.89 1.5 -47.5
endloop
endfacet
facet normal 0.97 0.23 0
outer loop
vertex 9.48 3.2 -40
vertex 9.89 1.5 -47.5
vertex 9.48 3.2 -47.5
endloop
endfacet
facet normal 0.92 0.4 0
outer loop
vertex 9.48 3.2 -40
vertex 9.48 3.2 -47.5
vertex 8.78 4.79 -47.5
endloop
endfacet
facet normal 0.92 0.4 0
outer loop
vertex 8.78 4.79 -40
vertex 9.48 3.2 -40
vertex 8.78 4.79 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.03 -0.48 -47.5
vertex 9.8 -1.97 -47.5
vertex 9.31 -3.64 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.03 -0.48 -47.5
vertex 10 -0.24 -47.5
vertex 9.8 -1.97 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.03 -0.48 -47.5
vertex 9.31 -3.64 -47.5
vertex 8.54 -5.2 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.03 -0.48 -47.5
vertex 9.89 1.5 -47.5
vertex 10 -0.24 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.03 -0.48 -47.5
vertex 9.48 3.2 -47.5
vertex 9.89 1.5 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.03 -0.48 -47.5
vertex 8.54 -5.2 -47.5
vertex 7.51 -6.61 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.14 1.84 -47.5
vertex 9.48 3.2 -47.5
vertex 2.03 -0.48 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.62 -1.98 -47.5
vertex 7.51 -6.61 -47.5
vertex 6.25 -7.81 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.62 -1.98 -47.5
vertex 2.03 -0.48 -47.5
vertex 7.51 -6.61 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.14 1.84 -47.5
vertex 8.78 4.79 -47.5
vertex 9.48 3.2 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.62 -1.98 -47.5
vertex 6.25 -7.81 -47.5
vertex 4.79 -8.78 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.14 1.84 -47.5
vertex 7.81 6.25 -47.5
vertex 8.78 4.79 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.62 -1.98 -47.5
vertex 4.79 -8.78 -47.5
vertex 3.2 -9.48 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.14 1.84 -47.5
vertex 6.61 7.51 -47.5
vertex 7.81 6.25 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.14 1.84 -47.5
vertex 5.2 8.54 -47.5
vertex 6.61 7.51 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.62 -1.98 -47.5
vertex 3.2 -9.48 -47.5
vertex 1.5 -9.89 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.62 -1.98 -47.5
vertex 1.5 -9.89 -47.5
vertex -0.24 -10 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.14 1.84 -47.5
vertex 3.64 9.31 -47.5
vertex 5.2 8.54 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.37 -1.58 -47.5
vertex -0.24 -10 -47.5
vertex -1.97 -9.8 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.37 -1.58 -47.5
vertex 0.62 -1.98 -47.5
vertex -0.24 -10 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.97 9.8 -47.5
vertex 3.64 9.31 -47.5
vertex 1.14 1.84 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.64 -9.31 -47.5
vertex -1.37 -1.58 -47.5
vertex -1.97 -9.8 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.24 10 -47.5
vertex 1.97 9.8 -47.5
vertex 1.14 1.84 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.2 -8.54 -47.5
vertex -1.37 -1.58 -47.5
vertex -3.64 -9.31 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.5 9.89 -47.5
vertex 1.14 1.84 -47.5
vertex -1.29 1.63 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.5 9.89 -47.5
vertex 0.24 10 -47.5
vertex 1.14 1.84 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.61 -7.51 -47.5
vertex -1.37 -1.58 -47.5
vertex -5.2 -8.54 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.2 9.48 -47.5
vertex -1.5 9.89 -47.5
vertex -1.29 1.63 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.81 -6.25 -47.5
vertex -1.37 -1.58 -47.5
vertex -6.61 -7.51 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.79 8.78 -47.5
vertex -3.2 9.48 -47.5
vertex -1.29 1.63 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.78 -4.79 -47.5
vertex -1.37 -1.58 -47.5
vertex -7.81 -6.25 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.25 7.81 -47.5
vertex -4.79 8.78 -47.5
vertex -1.29 1.63 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.48 -3.2 -47.5
vertex -1.37 -1.58 -47.5
vertex -8.78 -4.79 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.89 -1.5 -47.5
vertex -2.04 0.1 -47.5
vertex -1.37 -1.58 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.89 -1.5 -47.5
vertex -1.37 -1.58 -47.5
vertex -9.48 -3.2 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.51 6.61 -47.5
vertex -6.25 7.81 -47.5
vertex -1.29 1.63 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.54 5.2 -47.5
vertex -7.51 6.61 -47.5
vertex -1.29 1.63 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10 0.24 -47.5
vertex -2.04 0.1 -47.5
vertex -9.89 -1.5 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.31 3.64 -47.5
vertex -8.54 5.2 -47.5
vertex -1.29 1.63 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.31 3.64 -47.5
vertex -1.29 1.63 -47.5
vertex -2.04 0.1 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.8 1.97 -47.5
vertex -2.04 0.1 -47.5
vertex -10 0.24 -47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.8 1.97 -47.5
vertex -9.31 3.64 -47.5
vertex -2.04 0.1 -47.5
endloop
endfacet
facet normal -0.53 -0.2 -0.82
outer loop
vertex 2.03 -0.48 -47.5
vertex 0 0 -46.3
vertex 1.14 1.84 -47.5
endloop
endfacet
facet normal -0.4 0.38 -0.83
outer loop
vertex 0.62 -1.98 -47.5
vertex 0 0 -46.3
vertex 2.03 -0.48 -47.5
endloop
endfacet
facet normal 0.11 0.54 -0.83
outer loop
vertex -1.37 -1.58 -47.5
vertex 0 0 -46.3
vertex 0.62 -1.98 -47.5
endloop
endfacet
facet normal 0.5 0.2 -0.84
outer loop
vertex -1.37 -1.58 -47.5
vertex -2.04 0.1 -47.5
vertex 0 0 -46.3
endloop
endfacet
facet normal 0.48 -0.24 -0.84
outer loop
vertex -1.29 1.63 -47.5
vertex 0 0 -46.3
vertex -2.04 0.1 -47.5
endloop
endfacet
facet normal 0.05 -0.57 -0.82
outer loop
vertex 1.14 1.84 -47.5
vertex 0 0 -46.3
vertex -1.29 1.63 -47.5
endloop
endfacet
facet normal 0.31 -0.95 0.06
outer loop
vertex 26.14 -41.27 31.8
vertex 26.22 -42.9 6.78
vertex 27.48 -42.48 6.98
endloop
endfacet
facet normal 0.24 -0.97 0.06
outer loop
vertex 26.14 -41.27 31.8
vertex 25.19 -41.51 31.8
vertex 26.22 -42.9 6.78
endloop
endfacet
facet normal 0.55 -0.83 0.07
outer loop
vertex 27 -40.7 31.8
vertex 26.14 -41.27 31.8
vertex 27.48 -42.48 6.98
endloop
endfacet
facet normal 0.69 -0.72 0.06
outer loop
vertex 27 -40.7 31.8
vertex 27.48 -42.48 6.98
vertex 28.41 -41.58 6.97
endloop
endfacet
facet normal 0.8 -0.59 0.07
outer loop
vertex 27.61 -39.87 31.8
vertex 27 -40.7 31.8
vertex 28.41 -41.58 6.97
endloop
endfacet
facet normal 0.91 -0.41 0.06
outer loop
vertex 27.61 -39.87 31.8
vertex 28.41 -41.58 6.97
vertex 28.82 -40.65 7.13
endloop
endfacet
facet normal 0.95 -0.29 0.06
outer loop
vertex 27.92 -38.86 31.8
vertex 27.61 -39.87 31.8
vertex 28.82 -40.65 7.13
endloop
endfacet
facet normal 0.99 -0.1 0.04
outer loop
vertex 27.92 -38.86 31.8
vertex 28.82 -40.65 7.13
vertex 28.97 -39.72 5.83
endloop
endfacet
facet normal -0.23 -0.97 0.06
outer loop
vertex -25.16 -41.43 33.3
vertex -24.38 -40.43 51.32
vertex -25.32 -40.22 51.15
endloop
endfacet
facet normal -0.27 -0.96 0.06
outer loop
vertex -26.15 -41.15 33.3
vertex -25.16 -41.43 33.3
vertex -25.32 -40.22 51.15
endloop
endfacet
facet normal -0.54 -0.84 0.07
outer loop
vertex -26.15 -41.15 33.3
vertex -25.32 -40.22 51.15
vertex -25.94 -39.75 52.06
endloop
endfacet
facet normal -0.68 -0.73 0.07
outer loop
vertex -26.99 -40.56 33.3
vertex -25.94 -39.75 52.06
vertex -26.5 -39.32 51.15
endloop
endfacet
facet normal -0.57 -0.82 0.07
outer loop
vertex -26.99 -40.56 33.3
vertex -26.15 -41.15 33.3
vertex -25.94 -39.75 52.06
endloop
endfacet
facet normal -0.88 -0.47 0.06
outer loop
vertex -27.57 -39.74 33.3
vertex -26.5 -39.32 51.15
vertex -26.93 -38.39 52.09
endloop
endfacet
facet normal -0.81 -0.58 0.06
outer loop
vertex -27.57 -39.74 33.3
vertex -26.99 -40.56 33.3
vertex -26.5 -39.32 51.15
endloop
endfacet
facet normal -0.97 -0.22 0.05
outer loop
vertex -27.86 -38.76 33.3
vertex -26.93 -38.39 52.09
vertex -27.14 -37.64 51.36
endloop
endfacet
facet normal -0.96 -0.28 0.05
outer loop
vertex -27.86 -38.76 33.3
vertex -27.57 -39.74 33.3
vertex -26.93 -38.39 52.09
endloop
endfacet
facet normal 0 -1 0.06
outer loop
vertex 25.16 -41.43 33.3
vertex 24.32 -40.42 51.61
vertex -24.38 -40.43 51.32
endloop
endfacet
facet normal 0 -1 0.06
outer loop
vertex 25.16 -41.43 33.3
vertex -24.38 -40.43 51.32
vertex -25.16 -41.43 33.3
endloop
endfacet
facet normal 0 -1 0.06
outer loop
vertex 26.22 -42.9 6.78
vertex 25.19 -41.51 31.8
vertex -25.19 -41.51 31.8
endloop
endfacet
facet normal 0 -1 0.06
outer loop
vertex 26.22 -42.9 6.78
vertex -25.19 -41.51 31.8
vertex -26.22 -42.88 7.01
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.36 -22.73 21
vertex -29.03 -37.62 4.13
vertex -28.97 -39.71 5.69
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.44 -20.49 19
vertex -29.03 -37.62 4.13
vertex -28.36 -22.73 21
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.26 -24.6 23.35
vertex -28.36 -22.73 21
vertex -28.97 -39.71 5.69
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.5 -17.95 17.41
vertex -29.03 -37.62 4.13
vertex -28.44 -20.49 19
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.16 -26.03 25.99
vertex -28.97 -39.71 5.69
vertex -27.92 -38.86 31.8
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.16 -26.03 25.99
vertex -28.26 -24.6 23.35
vertex -28.97 -39.71 5.69
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.55 -15.16 16.28
vertex -29.03 -37.62 4.13
vertex -28.5 -17.95 17.41
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.04 -27 28.83
vertex -28.16 -26.03 25.99
vertex -27.92 -38.86 31.8
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.57 -12.23 15.64
vertex -29.03 -37.62 4.13
vertex -28.55 -15.16 16.28
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.92 -27.46 31.8
vertex -28.04 -27 28.83
vertex -27.92 -38.86 31.8
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.58 -9.23 15.52
vertex -29.03 -37.62 4.13
vertex -28.57 -12.23 15.64
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.8 -27.4 34.87
vertex -27.86 -27.5 33.3
vertex -27.86 -38.76 33.3
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.74 -27.16 36.42
vertex -27.8 -27.4 34.87
vertex -27.86 -38.76 33.3
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.62 -26.32 39.31
vertex -27.74 -27.16 36.42
vertex -27.86 -38.76 33.3
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.14 -37.64 51.36
vertex -27.62 -26.32 39.31
vertex -27.86 -38.76 33.3
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.51 -25.01 42
vertex -27.62 -26.32 39.31
vertex -27.14 -37.64 51.36
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.42 -23.25 44.44
vertex -27.51 -25.01 42
vertex -27.14 -37.64 51.36
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.33 -21.1 46.53
vertex -27.42 -23.25 44.44
vertex -27.14 -37.64 51.36
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.26 -18.62 48.23
vertex -27.33 -21.1 46.53
vertex -27.14 -37.64 51.36
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -29.03 26.18 4.2
vertex -28.58 -9.23 15.52
vertex -28.56 -6.25 15.91
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -29.03 26.18 4.2
vertex -28.56 -6.25 15.91
vertex -28.53 -3.38 16.8
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -29.03 26.18 4.2
vertex -28.53 -3.38 16.8
vertex -28.47 -0.71 18.17
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -29.03 26.18 4.2
vertex -28.47 -0.71 18.17
vertex -28.4 1.69 19.97
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -29.03 26.18 4.2
vertex -28.4 1.69 19.97
vertex -28.31 3.74 22.16
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -29.03 26.18 4.2
vertex -28.31 3.74 22.16
vertex -28.21 5.39 24.67
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -29.03 26.18 4.2
vertex -29.03 -37.62 4.13
vertex -28.58 -9.23 15.52
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.21 -15.89 49.48
vertex -27.26 -18.62 48.23
vertex -27.14 -37.64 51.36
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.18 -12.99 50.24
vertex -27.21 -15.89 49.48
vertex -27.14 -37.64 51.36
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.04 -0.75 54
vertex -27.18 -12.99 50.24
vertex -27.14 -37.64 51.36
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.04 -0.75 54
vertex -27.2 -5.32 49.86
vertex -27.18 -7.64 50.34
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.04 -0.75 54
vertex -27.18 -7.64 50.34
vertex -27.17 -10 50.5
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.04 -0.75 54
vertex -27.17 -10 50.5
vertex -27.18 -12.99 50.24
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.04 -0.75 54
vertex -27.24 -2.51 48.82
vertex -27.2 -5.32 49.86
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.01 24.31 29.56
vertex -28.21 5.39 24.67
vertex -28.1 6.59 27.43
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.01 24.31 29.56
vertex -28.1 6.59 27.43
vertex -27.98 7.3 30.35
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.01 24.31 29.56
vertex -27.98 7.3 30.35
vertex -27.86 7.5 33.34
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.01 24.31 29.56
vertex -27.86 7.5 33.34
vertex -27.74 7.18 36.33
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.01 24.31 29.56
vertex -27.74 7.18 36.33
vertex -27.62 6.36 39.22
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.01 24.31 29.56
vertex -27.62 6.36 39.22
vertex -27.54 5.46 41.21
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.01 24.31 29.56
vertex -27.54 5.46 41.21
vertex -27.47 4.31 43.07
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -28.01 24.31 29.56
vertex -29.03 26.18 4.2
vertex -28.21 5.39 24.67
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.04 -0.75 54
vertex -27.47 4.31 43.07
vertex -27.38 2.38 45.37
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.04 -0.75 54
vertex -27.38 2.38 45.37
vertex -27.3 0.08 47.3
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.04 -0.75 54
vertex -27.3 0.08 47.3
vertex -27.24 -2.51 48.82
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -27.04 -0.75 54
vertex -28.01 24.31 29.56
vertex -27.47 4.31 43.07
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.46 -24.05 43.43
vertex 27.37 -22.06 45.68
vertex 27.14 -37.64 51.36
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.29 -19.71 47.56
vertex 27.14 -37.64 51.36
vertex 27.37 -22.06 45.68
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.56 -25.63 40.88
vertex 27.46 -24.05 43.43
vertex 27.14 -37.64 51.36
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.23 -17.08 49
vertex 27.14 -37.64 51.36
vertex 27.29 -19.71 47.56
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.67 -26.74 38.09
vertex 27.14 -37.64 51.36
vertex 27.86 -38.76 33.3
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.67 -26.74 38.09
vertex 27.56 -25.63 40.88
vertex 27.14 -37.64 51.36
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.19 -14.24 49.98
vertex 27.14 -37.64 51.36
vertex 27.23 -17.08 49
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.77 -27.29 35.72
vertex 27.67 -26.74 38.09
vertex 27.86 -38.76 33.3
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.86 -27.5 33.3
vertex 27.77 -27.29 35.72
vertex 27.86 -38.76 33.3
endloop
endfacet
facet normal 1 0 0.05
outer loop
vertex 27.02 -2.49 54.26
vertex 27.17 -11.28 50.45
vertex 27.18 -8.27 50.41
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.02 -2.49 54.26
vertex 27.19 -14.24 49.98
vertex 27.17 -11.28 50.45
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.02 -2.49 54.26
vertex 27.14 -37.64 51.36
vertex 27.19 -14.24 49.98
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.04 -27 28.83
vertex 27.92 -27.46 31.8
vertex 27.92 -38.86 31.8
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.2 -5.32 49.86
vertex 27.02 -2.49 54.26
vertex 27.18 -8.27 50.41
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.16 -26.03 25.99
vertex 28.04 -27 28.83
vertex 27.92 -38.86 31.8
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.24 -2.51 48.82
vertex 27.02 -2.49 54.26
vertex 27.2 -5.32 49.86
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.24 -2.51 48.82
vertex 27.09 1.09 52.62
vertex 27.02 -2.49 54.26
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.3 0.08 47.3
vertex 27.09 1.09 52.62
vertex 27.24 -2.51 48.82
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.97 -39.72 5.83
vertex 28.16 -26.03 25.99
vertex 27.92 -38.86 31.8
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.97 -39.72 5.83
vertex 28.26 -24.6 23.35
vertex 28.16 -26.03 25.99
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.36 -22.73 21
vertex 28.26 -24.6 23.35
vertex 28.97 -39.72 5.83
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.38 2.38 45.37
vertex 27.09 1.09 52.62
vertex 27.3 0.08 47.3
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 29.04 -37.49 4.04
vertex 28.36 -22.73 21
vertex 28.97 -39.72 5.83
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.44 -20.49 19
vertex 28.36 -22.73 21
vertex 29.04 -37.49 4.04
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 27.47 4.31 43.07
vertex 27.09 1.09 52.62
vertex 27.38 2.38 45.37
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.5 -17.95 17.41
vertex 28.44 -20.49 19
vertex 29.04 -37.49 4.04
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.55 -15.16 16.28
vertex 28.5 -17.95 17.41
vertex 29.04 -37.49 4.04
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.57 -12.61 15.7
vertex 28.55 -15.16 16.28
vertex 29.04 -37.49 4.04
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.58 -10 15.5
vertex 28.57 -12.61 15.7
vertex 29.04 -37.49 4.04
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.01 24.31 29.56
vertex 27.09 1.09 52.62
vertex 27.47 4.31 43.07
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.01 24.31 29.56
vertex 28.13 6.32 26.69
vertex 28.24 5.01 24
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.01 24.31 29.56
vertex 28.01 7.16 29.58
vertex 28.13 6.32 26.69
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.01 24.31 29.56
vertex 27.89 7.49 32.56
vertex 28.01 7.16 29.58
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.01 24.31 29.56
vertex 27.77 7.31 35.56
vertex 27.89 7.49 32.56
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.01 24.31 29.56
vertex 27.65 6.62 38.48
vertex 27.77 7.31 35.56
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.01 24.31 29.56
vertex 27.56 5.64 40.86
vertex 27.65 6.62 38.48
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 28.01 24.31 29.56
vertex 27.47 4.31 43.07
vertex 27.56 5.64 40.86
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 29.03 26.13 4.19
vertex 28.57 -7.01 15.76
vertex 28.58 -10 15.5
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 29.03 26.13 4.19
vertex 28.54 -4.11 16.52
vertex 28.57 -7.01 15.76
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 29.03 26.13 4.19
vertex 28.49 -1.38 17.77
vertex 28.54 -4.11 16.52
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 29.03 26.13 4.19
vertex 28.42 1.1 19.47
vertex 28.49 -1.38 17.77
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 29.03 26.13 4.19
vertex 28.33 3.25 21.56
vertex 28.42 1.1 19.47
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 29.03 26.13 4.19
vertex 28.24 5.01 24
vertex 28.33 3.25 21.56
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 29.03 26.13 4.19
vertex 28.58 -10 15.5
vertex 29.04 -37.49 4.04
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 29.03 26.13 4.19
vertex 28.01 24.31 29.56
vertex 28.24 5.01 24
endloop
endfacet
facet normal 0 0.99 0.1
outer loop
vertex -4.23 -27.33 30.53
vertex -27.92 -27.46 31.8
vertex -4.36 -27.46 31.8
endloop
endfacet
facet normal 0 0.99 0.15
outer loop
vertex -4.23 -27.33 30.53
vertex -28.04 -27 28.83
vertex -27.92 -27.46 31.8
endloop
endfacet
facet normal 0 0.98 0.2
outer loop
vertex -3.65 -26.81 28.05
vertex -28.04 -27 28.83
vertex -4.23 -27.33 30.53
endloop
endfacet
facet normal 0 0.99 0.13
outer loop
vertex 27.92 -27.46 31.8
vertex 4.12 -27.22 29.9
vertex 4.45 -27.47 31.8
endloop
endfacet
facet normal 0 0.95 0.32
outer loop
vertex -3.65 -26.81 28.05
vertex -28.16 -26.03 25.99
vertex -28.04 -27 28.83
endloop
endfacet
facet normal 0 0.93 0.35
outer loop
vertex -2.09 -25.96 25.81
vertex -28.16 -26.03 25.99
vertex -3.65 -26.81 28.05
endloop
endfacet
facet normal 0 0.97 0.23
outer loop
vertex 28.04 -27 28.83
vertex 3.6 -26.78 28
vertex 4.12 -27.22 29.9
endloop
endfacet
facet normal 0 0.99 0.15
outer loop
vertex 28.04 -27 28.83
vertex 4.12 -27.22 29.9
vertex 27.92 -27.46 31.8
endloop
endfacet
facet normal 0 0.9 0.44
outer loop
vertex -0.24 -25.57 25.02
vertex -28.16 -26.03 25.99
vertex -2.09 -25.96 25.81
endloop
endfacet
facet normal 0 0.88 0.48
outer loop
vertex -0.24 -25.57 25.02
vertex -28.26 -24.6 23.35
vertex -28.16 -26.03 25.99
endloop
endfacet
facet normal 0 0.94 0.35
outer loop
vertex 28.16 -26.03 25.99
vertex 2.09 -25.93 25.73
vertex 3.6 -26.78 28
endloop
endfacet
facet normal 0 0.95 0.32
outer loop
vertex 28.16 -26.03 25.99
vertex 3.6 -26.78 28
vertex 28.04 -27 28.83
endloop
endfacet
facet normal 0 0.89 0.46
outer loop
vertex 28.16 -26.03 25.99
vertex -0.24 -25.57 25.02
vertex 2.09 -25.93 25.73
endloop
endfacet
facet normal 0 0.88 0.48
outer loop
vertex 28.26 -24.6 23.35
vertex -0.24 -25.57 25.02
vertex 28.16 -26.03 25.99
endloop
endfacet
facet normal 0 0.78 0.62
outer loop
vertex 28.26 -24.6 23.35
vertex -28.36 -22.73 21
vertex -28.26 -24.6 23.35
endloop
endfacet
facet normal 0 0.86 0.5
outer loop
vertex 28.26 -24.6 23.35
vertex -28.26 -24.6 23.35
vertex -0.24 -25.57 25.02
endloop
endfacet
facet normal 0 0.67 0.75
outer loop
vertex 28.36 -22.73 21
vertex -28.44 -20.49 19
vertex -28.36 -22.73 21
endloop
endfacet
facet normal 0 0.78 0.62
outer loop
vertex 28.36 -22.73 21
vertex -28.36 -22.73 21
vertex 28.26 -24.6 23.35
endloop
endfacet
facet normal 0 0.53 0.85
outer loop
vertex 28.44 -20.49 19
vertex -28.5 -17.95 17.41
vertex -28.44 -20.49 19
endloop
endfacet
facet normal 0 0.67 0.75
outer loop
vertex 28.44 -20.49 19
vertex -28.44 -20.49 19
vertex 28.36 -22.73 21
endloop
endfacet
facet normal 0 0.38 0.93
outer loop
vertex 28.5 -17.95 17.41
vertex -28.55 -15.16 16.28
vertex -28.5 -17.95 17.41
endloop
endfacet
facet normal 0 0.53 0.85
outer loop
vertex 28.5 -17.95 17.41
vertex -28.5 -17.95 17.41
vertex 28.44 -20.49 19
endloop
endfacet
facet normal 0 0.38 0.93
outer loop
vertex 28.55 -15.16 16.28
vertex -28.55 -15.16 16.28
vertex 28.5 -17.95 17.41
endloop
endfacet
facet normal 0 0.21 0.98
outer loop
vertex 28.57 -12.61 15.7
vertex -28.57 -12.23 15.64
vertex -28.55 -15.16 16.28
endloop
endfacet
facet normal 0 0.22 0.98
outer loop
vertex 28.57 -12.61 15.7
vertex -28.55 -15.16 16.28
vertex 28.55 -15.16 16.28
endloop
endfacet
facet normal 0 0.04 1
outer loop
vertex 28.58 -10 15.5
vertex -28.58 -9.23 15.52
vertex -28.57 -12.23 15.64
endloop
endfacet
facet normal 0 0.08 1
outer loop
vertex 28.58 -10 15.5
vertex -28.57 -12.23 15.64
vertex 28.57 -12.61 15.7
endloop
endfacet
facet normal 0 -0.13 0.99
outer loop
vertex 28.57 -7.01 15.76
vertex -28.56 -6.25 15.91
vertex -28.58 -9.23 15.52
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 28.57 -7.01 15.76
vertex -28.58 -9.23 15.52
vertex 28.58 -10 15.5
endloop
endfacet
facet normal 0 -0.3 0.96
outer loop
vertex 28.54 -4.11 16.52
vertex -28.53 -3.38 16.8
vertex -28.56 -6.25 15.91
endloop
endfacet
facet normal 0 -0.25 0.97
outer loop
vertex 28.54 -4.11 16.52
vertex -28.56 -6.25 15.91
vertex 28.57 -7.01 15.76
endloop
endfacet
facet normal 0 -0.46 0.89
outer loop
vertex 28.49 -1.38 17.77
vertex -28.47 -0.71 18.17
vertex -28.53 -3.38 16.8
endloop
endfacet
facet normal 0 -0.42 0.91
outer loop
vertex 28.49 -1.38 17.77
vertex -28.53 -3.38 16.8
vertex 28.54 -4.11 16.52
endloop
endfacet
facet normal 0 -0.6 0.8
outer loop
vertex 28.42 1.1 19.47
vertex -28.4 1.69 19.97
vertex -28.47 -0.71 18.17
endloop
endfacet
facet normal 0 -0.57 0.82
outer loop
vertex 28.42 1.1 19.47
vertex -28.47 -0.71 18.17
vertex 28.49 -1.38 17.77
endloop
endfacet
facet normal 0 -0.73 0.68
outer loop
vertex 28.33 3.25 21.56
vertex -28.31 3.74 22.16
vertex -28.4 1.69 19.97
endloop
endfacet
facet normal 0 -0.7 0.72
outer loop
vertex 28.33 3.25 21.56
vertex -28.4 1.69 19.97
vertex 28.42 1.1 19.47
endloop
endfacet
facet normal 0 -0.84 0.55
outer loop
vertex 28.24 5.01 24
vertex -28.21 5.39 24.67
vertex -28.31 3.74 22.16
endloop
endfacet
facet normal 0 -0.81 0.58
outer loop
vertex 28.24 5.01 24
vertex -28.31 3.74 22.16
vertex 28.33 3.25 21.56
endloop
endfacet
facet normal 0 -0.92 0.4
outer loop
vertex 28.13 6.32 26.69
vertex -28.1 6.59 27.43
vertex -28.21 5.39 24.67
endloop
endfacet
facet normal 0 -0.9 0.44
outer loop
vertex 28.13 6.32 26.69
vertex -28.21 5.39 24.67
vertex 28.24 5.01 24
endloop
endfacet
facet normal 0 -0.97 0.24
outer loop
vertex 28.01 7.16 29.58
vertex -27.98 7.3 30.35
vertex -28.1 6.59 27.43
endloop
endfacet
facet normal 0 -0.96 0.28
outer loop
vertex 28.01 7.16 29.58
vertex -28.1 6.59 27.43
vertex 28.13 6.32 26.69
endloop
endfacet
facet normal 0 -1 0.07
outer loop
vertex 27.89 7.49 32.56
vertex -27.86 7.5 33.34
vertex -27.98 7.3 30.35
endloop
endfacet
facet normal 0 -0.99 0.11
outer loop
vertex 27.89 7.49 32.56
vertex -27.98 7.3 30.35
vertex 28.01 7.16 29.58
endloop
endfacet
facet normal 0 -0.99 -0.11
outer loop
vertex 27.77 7.31 35.56
vertex -27.74 7.18 36.33
vertex -27.86 7.5 33.34
endloop
endfacet
facet normal 0 -1 -0.06
outer loop
vertex 27.77 7.31 35.56
vertex -27.86 7.5 33.34
vertex 27.89 7.49 32.56
endloop
endfacet
facet normal 0 -0.97 -0.23
outer loop
vertex 27.65 6.62 38.48
vertex -27.74 7.18 36.33
vertex 27.77 7.31 35.56
endloop
endfacet
facet normal 0 -0.96 -0.27
outer loop
vertex 27.65 6.62 38.48
vertex -27.62 6.36 39.22
vertex -27.74 7.18 36.33
endloop
endfacet
facet normal 0 -0.92 -0.38
outer loop
vertex 27.56 5.64 40.86
vertex -27.62 6.36 39.22
vertex 27.65 6.62 38.48
endloop
endfacet
facet normal 0 -0.91 -0.41
outer loop
vertex 27.56 5.64 40.86
vertex -27.54 5.46 41.21
vertex -27.62 6.36 39.22
endloop
endfacet
facet normal 0 -0.86 -0.52
outer loop
vertex 27.47 4.31 43.07
vertex -27.54 5.46 41.21
vertex 27.56 5.64 40.86
endloop
endfacet
facet normal 0 -0.85 -0.53
outer loop
vertex 27.47 4.31 43.07
vertex -27.47 4.31 43.07
vertex -27.54 5.46 41.21
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26.14 -41.27 31.8
vertex 27 -40.7 31.8
vertex 27.61 -39.87 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25.19 -41.51 31.8
vertex 26.14 -41.27 31.8
vertex 27.61 -39.87 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25.19 -41.51 31.8
vertex 27.61 -39.87 31.8
vertex 27.92 -38.86 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20.45 -33.71 31.8
vertex 25.19 -41.51 31.8
vertex 27.92 -38.86 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21.3 -32.71 31.8
vertex 20.45 -33.71 31.8
vertex 27.92 -38.86 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19.23 -34.17 31.8
vertex 25.19 -41.51 31.8
vertex 20.45 -33.71 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21.51 -31.42 31.8
vertex 27.92 -38.86 31.8
vertex 27.92 -27.46 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21.51 -31.42 31.8
vertex 21.3 -32.71 31.8
vertex 27.92 -38.86 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17.68 -33.83 31.8
vertex 25.19 -41.51 31.8
vertex 19.23 -34.17 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21.19 -30.42 31.8
vertex 21.51 -31.42 31.8
vertex 27.92 -27.46 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20.45 -29.57 31.8
vertex 21.19 -30.42 31.8
vertex 27.92 -27.46 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19.21 -29.14 31.8
vertex 20.45 -29.57 31.8
vertex 27.92 -27.46 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.74 -35.45 31.8
vertex 25.19 -41.51 31.8
vertex 17.68 -33.83 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.16 -36.83 31.8
vertex 25.19 -41.51 31.8
vertex 4.74 -35.45 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.75 -33.61 31.8
vertex 17.68 -33.83 31.8
vertex 16.81 -32.88 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.75 -33.61 31.8
vertex 4.74 -35.45 31.8
vertex 17.68 -33.83 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.2 -37.6 31.8
vertex 25.19 -41.51 31.8
vertex 3.16 -36.83 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.75 -33.61 31.8
vertex 16.81 -32.88 31.8
vertex 16.45 -31.59 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.07 -31.53 31.8
vertex 5.75 -33.61 31.8
vertex 16.45 -31.59 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.9 -37.65 31.8
vertex 25.19 -41.51 31.8
vertex 1.2 -37.6 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.66 -29.47 31.8
vertex 16.45 -31.59 31.8
vertex 16.93 -30.21 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.66 -29.47 31.8
vertex 6.07 -31.53 31.8
vertex 16.45 -31.59 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.45 -27.47 31.8
vertex 5.66 -29.47 31.8
vertex 16.93 -30.21 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.45 -27.47 31.8
vertex 16.93 -30.21 31.8
vertex 17.93 -29.36 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.45 -27.47 31.8
vertex 17.93 -29.36 31.8
vertex 19.21 -29.14 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -25.19 -41.51 31.8
vertex -2.89 -36.99 31.8
vertex -4.54 -35.68 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -25.19 -41.51 31.8
vertex -0.9 -37.65 31.8
vertex -2.89 -36.99 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -25.19 -41.51 31.8
vertex 25.19 -41.51 31.8
vertex -0.9 -37.65 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.55 -33.71 31.8
vertex -4.54 -35.68 31.8
vertex -5.64 -33.89 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -16.7 -32.71 31.8
vertex -17.55 -33.71 31.8
vertex -5.64 -33.89 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.55 -33.71 31.8
vertex -25.19 -41.51 31.8
vertex -4.54 -35.68 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.77 -34.17 31.8
vertex -25.19 -41.51 31.8
vertex -17.55 -33.71 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -16.7 -32.71 31.8
vertex -5.64 -33.89 31.8
vertex -6.07 -31.84 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -16.49 -31.42 31.8
vertex -16.7 -32.71 31.8
vertex -6.07 -31.84 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -20.32 -33.83 31.8
vertex -25.19 -41.51 31.8
vertex -18.77 -34.17 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -16.49 -31.42 31.8
vertex -6.07 -31.84 31.8
vertex -5.77 -29.76 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -16.81 -30.42 31.8
vertex -16.49 -31.42 31.8
vertex -5.77 -29.76 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.55 -29.57 31.8
vertex -5.77 -29.76 31.8
vertex -5.02 -28.28 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.55 -29.57 31.8
vertex -16.81 -30.42 31.8
vertex -5.77 -29.76 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27.61 -39.87 31.8
vertex -27 -40.7 31.8
vertex -26.14 -41.27 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27.61 -39.87 31.8
vertex -26.14 -41.27 31.8
vertex -25.19 -41.51 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.55 -29.57 31.8
vertex -5.02 -28.28 31.8
vertex -4.36 -27.46 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27.92 -38.86 31.8
vertex -27.61 -39.87 31.8
vertex -25.19 -41.51 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.79 -29.14 31.8
vertex -17.55 -29.57 31.8
vertex -4.36 -27.46 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27.92 -38.86 31.8
vertex -25.19 -41.51 31.8
vertex -20.32 -33.83 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27.92 -38.86 31.8
vertex -21.19 -32.88 31.8
vertex -21.55 -31.59 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27.92 -38.86 31.8
vertex -20.32 -33.83 31.8
vertex -21.19 -32.88 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27.92 -27.46 31.8
vertex -27.92 -38.86 31.8
vertex -21.55 -31.59 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27.92 -27.46 31.8
vertex -20.07 -29.36 31.8
vertex -18.79 -29.14 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27.92 -27.46 31.8
vertex -21.07 -30.21 31.8
vertex -20.07 -29.36 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27.92 -27.46 31.8
vertex -21.55 -31.59 31.8
vertex -21.07 -30.21 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.45 -27.47 31.8
vertex 19.21 -29.14 31.8
vertex 27.92 -27.46 31.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27.92 -27.46 31.8
vertex -18.79 -29.14 31.8
vertex -4.36 -27.46 31.8
endloop
endfacet
facet normal 0 -0.77 -0.64
outer loop
vertex 27.47 4.31 43.07
vertex -27.38 2.38 45.37
vertex -27.47 4.31 43.07
endloop
endfacet
facet normal 0 -0.77 -0.64
outer loop
vertex 27.38 2.38 45.37
vertex -27.38 2.38 45.37
vertex 27.47 4.31 43.07
endloop
endfacet
facet normal 0 -0.64 -0.77
outer loop
vertex 27.3 0.08 47.3
vertex -27.38 2.38 45.37
vertex 27.38 2.38 45.37
endloop
endfacet
facet normal 0 -0.64 -0.77
outer loop
vertex 27.3 0.08 47.3
vertex -27.3 0.08 47.3
vertex -27.38 2.38 45.37
endloop
endfacet
facet normal 0 -0.51 -0.86
outer loop
vertex 27.3 0.08 47.3
vertex -27.24 -2.51 48.82
vertex -27.3 0.08 47.3
endloop
endfacet
facet normal 0 -0.51 -0.86
outer loop
vertex 27.24 -2.51 48.82
vertex -27.24 -2.51 48.82
vertex 27.3 0.08 47.3
endloop
endfacet
facet normal 0 -0.2 -0.98
outer loop
vertex -0.52 -7.51 50.32
vertex -27.18 -7.64 50.34
vertex -27.2 -5.32 49.86
endloop
endfacet
facet normal 0 -0.12 -0.99
outer loop
vertex -1.99 -8.41 50.43
vertex -27.18 -7.64 50.34
vertex -0.52 -7.51 50.32
endloop
endfacet
facet normal 0 -0.35 -0.94
outer loop
vertex 27.2 -5.32 49.86
vertex -27.24 -2.51 48.82
vertex 27.24 -2.51 48.82
endloop
endfacet
facet normal 0 -0.21 -0.98
outer loop
vertex 27.2 -5.32 49.86
vertex -0.52 -7.51 50.32
vertex -27.2 -5.32 49.86
endloop
endfacet
facet normal 0 -0.35 -0.94
outer loop
vertex 27.2 -5.32 49.86
vertex -27.2 -5.32 49.86
vertex -27.24 -2.51 48.82
endloop
endfacet
facet normal 0 -0.19 -0.98
outer loop
vertex 27.2 -5.32 49.86
vertex 0.96 -7.67 50.35
vertex -0.52 -7.51 50.32
endloop
endfacet
facet normal 0 -0.07 -1
outer loop
vertex -1.99 -8.41 50.43
vertex -27.17 -10 50.5
vertex -27.18 -7.64 50.34
endloop
endfacet
facet normal 0 -0.04 -1
outer loop
vertex -2.56 -10.26 50.51
vertex -27.17 -10 50.5
vertex -1.99 -8.41 50.43
endloop
endfacet
facet normal 0 -0.18 -0.98
outer loop
vertex 27.18 -8.27 50.41
vertex 0.96 -7.67 50.35
vertex 27.2 -5.32 49.86
endloop
endfacet
facet normal 0 -0.04 -1
outer loop
vertex 27.18 -8.27 50.41
vertex 2.55 -10.02 50.5
vertex 2.04 -8.5 50.44
endloop
endfacet
facet normal 0 -0.11 -0.99
outer loop
vertex 27.18 -8.27 50.41
vertex 2.04 -8.5 50.44
vertex 0.96 -7.67 50.35
endloop
endfacet
facet normal 0 0.09 -1
outer loop
vertex -1.62 -11.97 50.39
vertex -27.18 -12.99 50.24
vertex -27.17 -10 50.5
endloop
endfacet
facet normal 0 0.07 -1
outer loop
vertex -1.62 -11.97 50.39
vertex -27.17 -10 50.5
vertex -2.56 -10.26 50.51
endloop
endfacet
facet normal 0 0.14 -0.99
outer loop
vertex 0.23 -12.56 50.31
vertex -27.18 -12.99 50.24
vertex -1.62 -11.97 50.39
endloop
endfacet
facet normal 0 0.25 -0.97
outer loop
vertex -27.21 -15.89 49.48
vertex -27.18 -12.99 50.24
vertex 0.23 -12.56 50.31
endloop
endfacet
facet normal 0 -0.01 -1
outer loop
vertex 27.17 -11.28 50.45
vertex 2.55 -10.02 50.5
vertex 27.18 -8.27 50.41
endloop
endfacet
facet normal 0 0.04 -1
outer loop
vertex 27.17 -11.28 50.45
vertex 1.95 -11.64 50.43
vertex 2.55 -10.02 50.5
endloop
endfacet
facet normal 0 0.13 -0.99
outer loop
vertex 27.17 -11.28 50.45
vertex 0.23 -12.56 50.31
vertex 1.95 -11.64 50.43
endloop
endfacet
facet normal 0 0.16 -0.99
outer loop
vertex 27.19 -14.24 49.98
vertex 0.23 -12.56 50.31
vertex 27.17 -11.28 50.45
endloop
endfacet
facet normal 0 0.23 -0.97
outer loop
vertex 27.19 -14.24 49.98
vertex -27.21 -15.89 49.48
vertex 0.23 -12.56 50.31
endloop
endfacet
facet normal 0 0.33 -0.95
outer loop
vertex 27.23 -17.08 49
vertex -27.21 -15.89 49.48
vertex 27.19 -14.24 49.98
endloop
endfacet
facet normal 0 0.42 -0.91
outer loop
vertex 27.23 -17.08 49
vertex -27.26 -18.62 48.23
vertex -27.21 -15.89 49.48
endloop
endfacet
facet normal 0 0.48 -0.88
outer loop
vertex 27.29 -19.71 47.56
vertex -27.26 -18.62 48.23
vertex 27.23 -17.08 49
endloop
endfacet
facet normal 0 0.57 -0.82
outer loop
vertex 27.29 -19.71 47.56
vertex -27.33 -21.1 46.53
vertex -27.26 -18.62 48.23
endloop
endfacet
facet normal 0 0.62 -0.78
outer loop
vertex 27.37 -22.06 45.68
vertex -27.33 -21.1 46.53
vertex 27.29 -19.71 47.56
endloop
endfacet
facet normal 0 0.7 -0.72
outer loop
vertex 27.37 -22.06 45.68
vertex -27.42 -23.25 44.44
vertex -27.33 -21.1 46.53
endloop
endfacet
facet normal -0.01 0.81 -0.58
outer loop
vertex -0.02 -25.58 40.95
vertex -27.51 -25.01 42
vertex -27.42 -23.25 44.44
endloop
endfacet
facet normal 0 0.75 -0.66
outer loop
vertex 27.46 -24.05 43.43
vertex -27.42 -23.25 44.44
vertex 27.37 -22.06 45.68
endloop
endfacet
facet normal 0 0.84 -0.54
outer loop
vertex 27.46 -24.05 43.43
vertex -0.02 -25.58 40.95
vertex -27.42 -23.25 44.44
endloop
endfacet
facet normal 0 0.89 -0.46
outer loop
vertex -1.63 -25.81 40.5
vertex -27.51 -25.01 42
vertex -0.02 -25.58 40.95
endloop
endfacet
facet normal 0 0.9 -0.44
outer loop
vertex -1.63 -25.81 40.5
vertex -27.62 -26.32 39.31
vertex -27.51 -25.01 42
endloop
endfacet
facet normal 0 0.92 -0.4
outer loop
vertex -3.17 -26.48 38.96
vertex -27.62 -26.32 39.31
vertex -1.63 -25.81 40.5
endloop
endfacet
facet normal 0 0.96 -0.28
outer loop
vertex -3.17 -26.48 38.96
vertex -27.74 -27.16 36.42
vertex -27.62 -26.32 39.31
endloop
endfacet
facet normal 0 0.93 -0.38
outer loop
vertex 27.56 -25.63 40.88
vertex 3.27 -26.56 38.71
vertex 1.82 -25.86 40.42
endloop
endfacet
facet normal 0 0.88 -0.47
outer loop
vertex 27.56 -25.63 40.88
vertex 1.82 -25.86 40.42
vertex -0.02 -25.58 40.95
endloop
endfacet
facet normal 0 0.85 -0.53
outer loop
vertex 27.56 -25.63 40.88
vertex -0.02 -25.58 40.95
vertex 27.46 -24.05 43.43
endloop
endfacet
facet normal 0 0.96 -0.26
outer loop
vertex -4.05 -27.16 36.48
vertex -27.74 -27.16 36.42
vertex -3.17 -26.48 38.96
endloop
endfacet
facet normal 0 0.99 -0.15
outer loop
vertex -4.05 -27.16 36.48
vertex -27.8 -27.4 34.87
vertex -27.74 -27.16 36.42
endloop
endfacet
facet normal 0 0.99 -0.12
outer loop
vertex -4.42 -27.54 33.3
vertex -27.8 -27.4 34.87
vertex -4.05 -27.16 36.48
endloop
endfacet
facet normal 0 0.96 -0.27
outer loop
vertex 27.67 -26.74 38.09
vertex 3.93 -27.05 36.94
vertex 3.27 -26.56 38.71
endloop
endfacet
facet normal 0 0.93 -0.37
outer loop
vertex 27.67 -26.74 38.09
vertex 3.27 -26.56 38.71
vertex 27.56 -25.63 40.88
endloop
endfacet
facet normal 0 1 -0.06
outer loop
vertex -4.42 -27.54 33.3
vertex -27.86 -27.5 33.3
vertex -27.8 -27.4 34.87
endloop
endfacet
facet normal 0 0.98 -0.18
outer loop
vertex 27.77 -27.29 35.72
vertex 4.26 -27.36 35.24
vertex 3.93 -27.05 36.94
endloop
endfacet
facet normal 0 0.97 -0.23
outer loop
vertex 27.77 -27.29 35.72
vertex 3.93 -27.05 36.94
vertex 27.67 -26.74 38.09
endloop
endfacet
facet normal 0 1 -0.08
outer loop
vertex 27.86 -27.5 33.3
vertex 4.51 -27.51 33.3
vertex 4.26 -27.36 35.24
endloop
endfacet
facet normal 0 1 -0.09
outer loop
vertex 27.86 -27.5 33.3
vertex 4.26 -27.36 35.24
vertex 27.77 -27.29 35.72
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.15 -41.15 33.3
vertex 27.57 -39.74 33.3
vertex 26.99 -40.56 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25.16 -41.43 33.3
vertex 27.57 -39.74 33.3
vertex 26.15 -41.15 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25.16 -41.43 33.3
vertex 27.86 -38.76 33.3
vertex 27.57 -39.74 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.66 -34.52 33.3
vertex 27.86 -38.76 33.3
vertex 25.16 -41.43 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.66 -34.52 33.3
vertex 21.77 -33.49 33.3
vertex 27.86 -38.76 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 19.58 -34.91 33.3
vertex 20.66 -34.52 33.3
vertex 25.16 -41.43 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22.27 -32.17 33.3
vertex 27.86 -38.76 33.3
vertex 21.77 -33.49 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22.27 -32.17 33.3
vertex 27.86 -27.5 33.3
vertex 27.86 -38.76 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.43 -34.92 33.3
vertex 19.58 -34.91 33.3
vertex 25.16 -41.43 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22.25 -31.02 33.3
vertex 27.86 -27.5 33.3
vertex 22.27 -32.17 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 17.35 -34.52 33.3
vertex 18.43 -34.92 33.3
vertex 25.16 -41.43 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21.72 -29.74 33.3
vertex 27.86 -27.5 33.3
vertex 22.25 -31.02 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.4 -28.62 33.3
vertex 27.86 -27.5 33.3
vertex 21.72 -29.74 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.63 -28.34 33.3
vertex 27.86 -27.5 33.3
vertex 20.4 -28.62 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.14 -36.85 33.3
vertex 17.35 -34.52 33.3
vertex 25.16 -41.43 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.14 -36.85 33.3
vertex 4.71 -35.48 33.3
vertex 17.35 -34.52 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.71 -35.48 33.3
vertex 16.5 -33.82 33.3
vertex 17.35 -34.52 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.72 -33.68 33.3
vertex 16.5 -33.82 33.3
vertex 4.71 -35.48 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.72 -33.68 33.3
vertex 15.78 -32.52 33.3
vertex 16.5 -33.82 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.64 -37.47 33.3
vertex 3.14 -36.85 33.3
vertex 25.16 -41.43 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.61 -37.67 33.3
vertex 1.64 -37.47 33.3
vertex 25.16 -41.43 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.07 -31.64 33.3
vertex 15.79 -30.8 33.3
vertex 15.78 -32.52 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.07 -31.64 33.3
vertex 15.78 -32.52 33.3
vertex 5.72 -33.68 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.71 -29.59 33.3
vertex 15.79 -30.8 33.3
vertex 6.07 -31.64 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.71 -29.59 33.3
vertex 16.43 -29.57 33.3
vertex 15.79 -30.8 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.51 -27.51 33.3
vertex 16.43 -29.57 33.3
vertex 5.71 -29.59 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.51 -27.51 33.3
vertex 17.29 -28.81 33.3
vertex 16.43 -29.57 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.51 -27.51 33.3
vertex 18.63 -28.34 33.3
vertex 17.29 -28.81 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.23 -33.49 33.3
vertex -5.66 -33.85 33.3
vertex -4.59 -35.63 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17.34 -34.52 33.3
vertex -16.23 -33.49 33.3
vertex -4.59 -35.63 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17.34 -34.52 33.3
vertex -4.59 -35.63 33.3
vertex -2.98 -36.94 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.73 -32.17 33.3
vertex -6.07 -31.82 33.3
vertex -5.66 -33.85 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.73 -32.17 33.3
vertex -5.66 -33.85 33.3
vertex -16.23 -33.49 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -25.16 -41.43 33.3
vertex -2.98 -36.94 33.3
vertex -1.02 -37.63 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -25.16 -41.43 33.3
vertex -18.42 -34.91 33.3
vertex -17.34 -34.52 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -25.16 -41.43 33.3
vertex -17.34 -34.52 33.3
vertex -2.98 -36.94 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -19.57 -34.92 33.3
vertex -18.42 -34.91 33.3
vertex -25.16 -41.43 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.8 -30.71 33.3
vertex -6.07 -31.82 33.3
vertex -15.73 -32.17 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.8 -30.71 33.3
vertex -5.77 -29.77 33.3
vertex -6.07 -31.82 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -20.65 -34.52 33.3
vertex -19.57 -34.92 33.3
vertex -25.16 -41.43 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.7 -29.24 33.3
vertex -5.05 -28.32 33.3
vertex -5.77 -29.77 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.7 -29.24 33.3
vertex -5.77 -29.77 33.3
vertex -15.8 -30.71 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -21.5 -33.82 33.3
vertex -20.65 -34.52 33.3
vertex -25.16 -41.43 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.7 -29.24 33.3
vertex -4.42 -27.54 33.3
vertex -5.05 -28.32 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -27.57 -39.74 33.3
vertex -25.16 -41.43 33.3
vertex -26.15 -41.15 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -27.57 -39.74 33.3
vertex -26.15 -41.15 33.3
vertex -26.99 -40.56 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -27.86 -38.76 33.3
vertex -25.16 -41.43 33.3
vertex -27.57 -39.74 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17.92 -28.52 33.3
vertex -4.42 -27.54 33.3
vertex -16.7 -29.24 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -27.86 -38.76 33.3
vertex -22.22 -32.52 33.3
vertex -21.5 -33.82 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -27.86 -38.76 33.3
vertex -21.5 -33.82 33.3
vertex -25.16 -41.43 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -19.37 -28.34 33.3
vertex -4.42 -27.54 33.3
vertex -17.92 -28.52 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -27.86 -27.5 33.3
vertex -22.22 -32.52 33.3
vertex -27.86 -38.76 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -27.86 -27.5 33.3
vertex -19.37 -28.34 33.3
vertex -20.71 -28.81 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -27.86 -27.5 33.3
vertex -20.71 -28.81 33.3
vertex -21.57 -29.57 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -27.86 -27.5 33.3
vertex -21.57 -29.57 33.3
vertex -22.21 -30.8 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -27.86 -27.5 33.3
vertex -22.21 -30.8 33.3
vertex -22.22 -32.52 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.42 -27.54 33.3
vertex -19.37 -28.34 33.3
vertex -27.86 -27.5 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -25.16 -41.43 33.3
vertex -1.02 -37.63 33.3
vertex 25.16 -41.43 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.02 -37.63 33.3
vertex 0.61 -37.67 33.3
vertex 25.16 -41.43 33.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 27.86 -27.5 33.3
vertex 18.63 -28.34 33.3
vertex 4.51 -27.51 33.3
endloop
endfacet
facet normal -0.59 -0.81 -0.01
outer loop
vertex 4.95 -28.17 54.87
vertex 4.26 -27.36 35.24
vertex 4.51 -27.51 33.3
endloop
endfacet
facet normal -0.75 -0.66 0
outer loop
vertex 3.97 -27.06 54.97
vertex 4.26 -27.36 35.24
vertex 4.95 -28.17 54.87
endloop
endfacet
facet normal -0.68 -0.73 0
outer loop
vertex 3.97 -27.06 54.97
vertex 3.93 -27.05 36.94
vertex 4.26 -27.36 35.24
endloop
endfacet
facet normal -0.59 -0.8 0
outer loop
vertex 3.97 -27.06 54.97
vertex 3.27 -26.56 38.71
vertex 3.93 -27.05 36.94
endloop
endfacet
facet normal -0.53 -0.85 0
outer loop
vertex 2.35 -26.06 55.07
vertex 3.27 -26.56 38.71
vertex 3.97 -27.06 54.97
endloop
endfacet
facet normal -0.43 -0.9 0
outer loop
vertex 2.35 -26.06 55.07
vertex 1.82 -25.86 40.42
vertex 3.27 -26.56 38.71
endloop
endfacet
facet normal -0.24 -0.97 0
outer loop
vertex 0.47 -25.6 55.11
vertex 1.82 -25.86 40.42
vertex 2.35 -26.06 55.07
endloop
endfacet
facet normal -0.15 -0.99 0
outer loop
vertex 0.47 -25.6 55.11
vertex -0.02 -25.58 40.95
vertex 1.82 -25.86 40.42
endloop
endfacet
facet normal 0.09 -1 0
outer loop
vertex -1.49 -25.77 55.09
vertex -0.02 -25.58 40.95
vertex 0.47 -25.6 55.11
endloop
endfacet
facet normal 0.14 -0.99 0
outer loop
vertex -1.49 -25.77 55.09
vertex -1.63 -25.81 40.5
vertex -0.02 -25.58 40.95
endloop
endfacet
facet normal 0.4 -0.92 0
outer loop
vertex -1.49 -25.77 55.09
vertex -3.17 -26.48 38.96
vertex -1.63 -25.81 40.5
endloop
endfacet
facet normal 0.4 -0.92 0
outer loop
vertex -3.27 -26.54 55.02
vertex -3.17 -26.48 38.96
vertex -1.49 -25.77 55.09
endloop
endfacet
facet normal 0.61 -0.79 0
outer loop
vertex -3.27 -26.54 55.02
vertex -4.05 -27.16 36.48
vertex -3.17 -26.48 38.96
endloop
endfacet
facet normal 0.67 -0.75 0
outer loop
vertex -4.69 -27.81 54.9
vertex -4.05 -27.16 36.48
vertex -3.27 -26.54 55.02
endloop
endfacet
facet normal 0.72 -0.7 0
outer loop
vertex -4.69 -27.81 54.9
vertex -4.42 -27.54 33.3
vertex -4.05 -27.16 36.48
endloop
endfacet
facet normal 0.78 -0.63 0
outer loop
vertex -4.69 -27.81 54.9
vertex -5.05 -28.32 33.3
vertex -4.42 -27.54 33.3
endloop
endfacet
facet normal 0.9 -0.44 0
outer loop
vertex -5.48 -29.09 54.79
vertex -5.77 -29.77 33.3
vertex -5.05 -28.32 33.3
endloop
endfacet
facet normal 0.85 -0.53 0
outer loop
vertex -5.48 -29.09 54.79
vertex -5.05 -28.32 33.3
vertex -4.69 -27.81 54.9
endloop
endfacet
facet normal 0.94 -0.33 0
outer loop
vertex -5.95 -30.42 54.66
vertex -5.77 -29.77 33.3
vertex -5.48 -29.09 54.79
endloop
endfacet
facet normal 0.99 -0.14 0
outer loop
vertex -5.95 -30.42 54.66
vertex -6.07 -31.82 33.3
vertex -5.77 -29.77 33.3
endloop
endfacet
facet normal 1 -0.03 0
outer loop
vertex -6.02 -32.41 54.48
vertex -6.07 -31.82 33.3
vertex -5.95 -30.42 54.66
endloop
endfacet
facet normal 0.98 0.2 0
outer loop
vertex -6.02 -32.41 54.48
vertex -5.66 -33.85 33.3
vertex -6.07 -31.82 33.3
endloop
endfacet
facet normal 0.96 0.29 0
outer loop
vertex -5.45 -34.32 54.31
vertex -5.66 -33.85 33.3
vertex -6.02 -32.41 54.48
endloop
endfacet
facet normal 0.86 0.52 0
outer loop
vertex -5.45 -34.32 54.31
vertex -4.59 -35.63 33.3
vertex -5.66 -33.85 33.3
endloop
endfacet
facet normal 0.82 0.58 0
outer loop
vertex -4.3 -35.94 54.16
vertex -4.59 -35.63 33.3
vertex -5.45 -34.32 54.31
endloop
endfacet
facet normal 0.63 0.78 0
outer loop
vertex -4.3 -35.94 54.16
vertex -2.98 -36.94 33.3
vertex -4.59 -35.63 33.3
endloop
endfacet
facet normal 0.58 0.82 0
outer loop
vertex -2.68 -37.09 54.05
vertex -2.98 -36.94 33.3
vertex -4.3 -35.94 54.16
endloop
endfacet
facet normal 0.33 0.94 0
outer loop
vertex -2.68 -37.09 54.05
vertex -1.02 -37.63 33.3
vertex -2.98 -36.94 33.3
endloop
endfacet
facet normal 0.29 0.96 0
outer loop
vertex -0.78 -37.67 54
vertex -1.02 -37.63 33.3
vertex -2.68 -37.09 54.05
endloop
endfacet
facet normal 0.02 1 0
outer loop
vertex -0.78 -37.67 54
vertex 0.61 -37.67 33.3
vertex -1.02 -37.63 33.3
endloop
endfacet
facet normal -0.03 1 0
outer loop
vertex 1.08 -37.62 54
vertex 0.61 -37.67 33.3
vertex -0.78 -37.67 54
endloop
endfacet
facet normal -0.19 0.98 0
outer loop
vertex 1.08 -37.62 54
vertex 1.64 -37.47 33.3
vertex 0.61 -37.67 33.3
endloop
endfacet
facet normal -0.38 0.92 0
outer loop
vertex 2.86 -37 54.06
vertex 3.14 -36.85 33.3
vertex 1.64 -37.47 33.3
endloop
endfacet
facet normal -0.33 0.94 0
outer loop
vertex 2.86 -37 54.06
vertex 1.64 -37.47 33.3
vertex 1.08 -37.62 54
endloop
endfacet
facet normal -0.66 0.75 0
outer loop
vertex 4.44 -35.79 54.17
vertex 4.71 -35.48 33.3
vertex 3.14 -36.85 33.3
endloop
endfacet
facet normal -0.61 0.79 0
outer loop
vertex 4.44 -35.79 54.17
vertex 3.14 -36.85 33.3
vertex 2.86 -37 54.06
endloop
endfacet
facet normal -0.87 0.49 0
outer loop
vertex 5.54 -34.13 54.32
vertex 5.72 -33.68 33.3
vertex 4.71 -35.48 33.3
endloop
endfacet
facet normal -0.83 0.55 0
outer loop
vertex 5.54 -34.13 54.32
vertex 4.71 -35.48 33.3
vertex 4.44 -35.79 54.17
endloop
endfacet
facet normal -0.99 0.17 0
outer loop
vertex 6.04 -32.21 54.5
vertex 6.07 -31.64 33.3
vertex 5.72 -33.68 33.3
endloop
endfacet
facet normal -0.97 0.25 0
outer loop
vertex 6.04 -32.21 54.5
vertex 5.72 -33.68 33.3
vertex 5.54 -34.13 54.32
endloop
endfacet
facet normal -0.98 -0.17 0
outer loop
vertex 5.98 -30.76 54.63
vertex 5.71 -29.59 33.3
vertex 6.07 -31.64 33.3
endloop
endfacet
facet normal -1 -0.04 0
outer loop
vertex 5.98 -30.76 54.63
vertex 6.07 -31.64 33.3
vertex 6.04 -32.21 54.5
endloop
endfacet
facet normal -0.97 -0.25 0
outer loop
vertex 5.6 -29.31 54.77
vertex 5.71 -29.59 33.3
vertex 5.98 -30.76 54.63
endloop
endfacet
facet normal -0.87 -0.5 0
outer loop
vertex 5.6 -29.31 54.77
vertex 4.51 -27.51 33.3
vertex 5.71 -29.59 33.3
endloop
endfacet
facet normal -0.87 -0.5 0
outer loop
vertex 4.95 -28.17 54.87
vertex 4.51 -27.51 33.3
vertex 5.6 -29.31 54.77
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.66 -34.43 16.8
vertex 2.97 -36.94 16.8
vertex 4.6 -35.61 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.66 -34.43 16.8
vertex 4.6 -35.61 16.8
vertex 2.51 -33.7 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.51 -33.7 16.8
vertex 4.6 -35.61 16.8
vertex 5.68 -33.8 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.04 -32.75 16.8
vertex 2.51 -33.7 16.8
vertex 5.68 -33.8 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.57 -34.84 16.8
vertex 2.97 -36.94 16.8
vertex 1.66 -34.43 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.57 -34.84 16.8
vertex 0.98 -37.64 16.8
vertex 2.97 -36.94 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.23 -31.68 16.8
vertex 5.68 -33.8 16.8
vertex 6.07 -31.73 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.23 -31.68 16.8
vertex 3.04 -32.75 16.8
vertex 5.68 -33.8 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.57 -34.84 16.8
vertex -1.12 -37.62 16.8
vertex 0.98 -37.64 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.06 -30.59 16.8
vertex 3.23 -31.68 16.8
vertex 6.07 -31.73 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.06 -30.59 16.8
vertex 6.07 -31.73 16.8
vertex 5.73 -29.65 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.6 -34.83 16.8
vertex -1.12 -37.62 16.8
vertex 0.57 -34.84 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.6 -34.83 16.8
vertex -3.1 -36.87 16.8
vertex -1.12 -37.62 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.51 -29.6 16.8
vertex 3.06 -30.59 16.8
vertex 5.73 -29.65 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.51 -29.6 16.8
vertex 5.73 -29.65 16.8
vertex 4.95 -28.17 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.64 -34.44 16.8
vertex -3.1 -36.87 16.8
vertex -0.6 -34.83 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.7 -35.5 16.8
vertex -3.1 -36.87 16.8
vertex -1.64 -34.44 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.87 -26.97 16.8
vertex 2.51 -29.6 16.8
vertex 4.95 -28.17 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.64 -28.87 16.8
vertex 2.51 -29.6 16.8
vertex 3.87 -26.97 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.5 -33.7 16.8
vertex -4.7 -35.5 16.8
vertex -1.64 -34.44 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.73 -33.66 16.8
vertex -2.5 -33.7 16.8
vertex -3.04 -32.76 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.73 -33.66 16.8
vertex -4.7 -35.5 16.8
vertex -2.5 -33.7 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.07 -25.95 16.8
vertex 0.56 -28.46 16.8
vertex 1.64 -28.87 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.07 -25.95 16.8
vertex 1.64 -28.87 16.8
vertex 3.87 -26.97 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.73 -33.66 16.8
vertex -3.04 -32.76 16.8
vertex -3.24 -31.69 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.07 -31.58 16.8
vertex -5.73 -33.66 16.8
vertex -3.24 -31.69 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.51 -25.62 16.8
vertex 0.56 -28.46 16.8
vertex 2.07 -25.95 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.07 -31.58 16.8
vertex -3.24 -31.69 16.8
vertex -3.05 -30.57 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.08 -25.68 16.8
vertex -0.61 -28.47 16.8
vertex 0.56 -28.46 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.08 -25.68 16.8
vertex 0.56 -28.46 16.8
vertex 0.51 -25.62 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.68 -29.51 16.8
vertex -6.07 -31.58 16.8
vertex -3.05 -30.57 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.68 -29.51 16.8
vertex -3.05 -30.57 16.8
vertex -2.51 -29.6 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.04 -26.39 16.8
vertex -1.64 -28.86 16.8
vertex -0.61 -28.47 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.04 -26.39 16.8
vertex -0.61 -28.47 16.8
vertex -1.08 -25.68 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.64 -27.74 16.8
vertex -5.68 -29.51 16.8
vertex -2.51 -29.6 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.64 -27.74 16.8
vertex -1.64 -28.86 16.8
vertex -3.04 -26.39 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.64 -27.74 16.8
vertex -2.51 -29.6 16.8
vertex -1.64 -28.86 16.8
endloop
endfacet
facet normal -0.65 -0.76 0.01
outer loop
vertex 4.12 -27.22 29.9
vertex 4.95 -28.17 16.8
vertex 4.45 -27.47 31.8
endloop
endfacet
facet normal -0.74 -0.67 0
outer loop
vertex 4.12 -27.22 29.9
vertex 3.87 -26.97 16.8
vertex 4.95 -28.17 16.8
endloop
endfacet
facet normal -0.64 -0.77 0
outer loop
vertex 3.6 -26.78 28
vertex 3.87 -26.97 16.8
vertex 4.12 -27.22 29.9
endloop
endfacet
facet normal -0.49 -0.87 0
outer loop
vertex 2.09 -25.93 25.73
vertex 3.87 -26.97 16.8
vertex 3.6 -26.78 28
endloop
endfacet
facet normal -0.49 -0.87 0
outer loop
vertex 2.09 -25.93 25.73
vertex 2.07 -25.95 16.8
vertex 3.87 -26.97 16.8
endloop
endfacet
facet normal -0.21 -0.98 0
outer loop
vertex 2.09 -25.93 25.73
vertex 0.51 -25.62 16.8
vertex 2.07 -25.95 16.8
endloop
endfacet
facet normal -0.15 -0.99 -0.01
outer loop
vertex -0.24 -25.57 25.02
vertex 0.51 -25.62 16.8
vertex 2.09 -25.93 25.73
endloop
endfacet
facet normal 0.04 -1 0.01
outer loop
vertex -0.24 -25.57 25.02
vertex -1.08 -25.68 16.8
vertex 0.51 -25.62 16.8
endloop
endfacet
facet normal 0.2 -0.98 -0.01
outer loop
vertex -2.09 -25.96 25.81
vertex -1.08 -25.68 16.8
vertex -0.24 -25.57 25.02
endloop
endfacet
facet normal 0.34 -0.94 0.01
outer loop
vertex -2.09 -25.96 25.81
vertex -3.04 -26.39 16.8
vertex -1.08 -25.68 16.8
endloop
endfacet
facet normal 0.47 -0.88 -0.01
outer loop
vertex -3.65 -26.81 28.05
vertex -3.04 -26.39 16.8
vertex -2.09 -25.96 25.81
endloop
endfacet
facet normal 0.64 -0.76 0.01
outer loop
vertex -3.65 -26.81 28.05
vertex -4.64 -27.74 16.8
vertex -3.04 -26.39 16.8
endloop
endfacet
facet normal 0.67 -0.74 0
outer loop
vertex -4.23 -27.33 30.53
vertex -4.64 -27.74 16.8
vertex -3.65 -26.81 28.05
endloop
endfacet
facet normal 0.78 -0.63 0.02
outer loop
vertex -5.02 -28.28 31.8
vertex -4.23 -27.33 30.53
vertex -4.36 -27.46 31.8
endloop
endfacet
facet normal 0.86 -0.51 0
outer loop
vertex -5.02 -28.28 31.8
vertex -5.68 -29.51 16.8
vertex -4.64 -27.74 16.8
endloop
endfacet
facet normal 0.77 -0.64 0
outer loop
vertex -5.02 -28.28 31.8
vertex -4.64 -27.74 16.8
vertex -4.23 -27.33 30.53
endloop
endfacet
facet normal 0.89 -0.45 0
outer loop
vertex -5.77 -29.76 31.8
vertex -5.68 -29.51 16.8
vertex -5.02 -28.28 31.8
endloop
endfacet
facet normal 0.98 -0.19 0
outer loop
vertex -5.77 -29.76 31.8
vertex -6.07 -31.58 16.8
vertex -5.68 -29.51 16.8
endloop
endfacet
facet normal 0.99 -0.14 0
outer loop
vertex -6.07 -31.84 31.8
vertex -6.07 -31.58 16.8
vertex -5.77 -29.76 31.8
endloop
endfacet
facet normal 0.99 0.16 0
outer loop
vertex -6.07 -31.84 31.8
vertex -5.73 -33.66 16.8
vertex -6.07 -31.58 16.8
endloop
endfacet
facet normal 0.98 0.21 0
outer loop
vertex -5.64 -33.89 31.8
vertex -5.73 -33.66 16.8
vertex -6.07 -31.84 31.8
endloop
endfacet
facet normal 0.87 0.49 0
outer loop
vertex -5.64 -33.89 31.8
vertex -4.7 -35.5 16.8
vertex -5.73 -33.66 16.8
endloop
endfacet
facet normal 0.85 0.52 0
outer loop
vertex -4.54 -35.68 31.8
vertex -4.7 -35.5 16.8
vertex -5.64 -33.89 31.8
endloop
endfacet
facet normal 0.65 0.76 0
outer loop
vertex -4.54 -35.68 31.8
vertex -3.1 -36.87 16.8
vertex -4.7 -35.5 16.8
endloop
endfacet
facet normal 0.62 0.78 0
outer loop
vertex -2.89 -36.99 31.8
vertex -3.1 -36.87 16.8
vertex -4.54 -35.68 31.8
endloop
endfacet
facet normal 0.35 0.94 0
outer loop
vertex -2.89 -36.99 31.8
vertex -1.12 -37.62 16.8
vertex -3.1 -36.87 16.8
endloop
endfacet
facet normal 0.31 0.95 0
outer loop
vertex -0.9 -37.65 31.8
vertex -1.12 -37.62 16.8
vertex -2.89 -36.99 31.8
endloop
endfacet
facet normal 0.01 1 0
outer loop
vertex -0.9 -37.65 31.8
vertex 0.98 -37.64 16.8
vertex -1.12 -37.62 16.8
endloop
endfacet
facet normal -0.02 1 0
outer loop
vertex 1.2 -37.6 31.8
vertex 0.98 -37.64 16.8
vertex -0.9 -37.65 31.8
endloop
endfacet
facet normal -0.33 0.94 0
outer loop
vertex 1.2 -37.6 31.8
vertex 2.97 -36.94 16.8
vertex 0.98 -37.64 16.8
endloop
endfacet
facet normal -0.37 0.93 0
outer loop
vertex 3.16 -36.83 31.8
vertex 2.97 -36.94 16.8
vertex 1.2 -37.6 31.8
endloop
endfacet
facet normal -0.63 0.77 0
outer loop
vertex 3.16 -36.83 31.8
vertex 4.6 -35.61 16.8
vertex 2.97 -36.94 16.8
endloop
endfacet
facet normal -0.66 0.75 0
outer loop
vertex 4.74 -35.45 31.8
vertex 4.6 -35.61 16.8
vertex 3.16 -36.83 31.8
endloop
endfacet
facet normal -0.86 0.51 0
outer loop
vertex 4.74 -35.45 31.8
vertex 5.68 -33.8 16.8
vertex 4.6 -35.61 16.8
endloop
endfacet
facet normal -0.88 0.48 0
outer loop
vertex 5.75 -33.61 31.8
vertex 5.68 -33.8 16.8
vertex 4.74 -35.45 31.8
endloop
endfacet
facet normal -0.98 0.19 0
outer loop
vertex 5.75 -33.61 31.8
vertex 6.07 -31.73 16.8
vertex 5.68 -33.8 16.8
endloop
endfacet
facet normal -0.99 0.15 0
outer loop
vertex 6.07 -31.53 31.8
vertex 6.07 -31.73 16.8
vertex 5.75 -33.61 31.8
endloop
endfacet
facet normal -0.99 -0.16 0
outer loop
vertex 6.07 -31.53 31.8
vertex 5.73 -29.65 16.8
vertex 6.07 -31.73 16.8
endloop
endfacet
facet normal -0.98 -0.2 0
outer loop
vertex 5.66 -29.47 31.8
vertex 5.73 -29.65 16.8
vertex 6.07 -31.53 31.8
endloop
endfacet
facet normal -0.88 -0.47 0
outer loop
vertex 5.66 -29.47 31.8
vertex 4.95 -28.17 16.8
vertex 5.73 -29.65 16.8
endloop
endfacet
facet normal -0.86 -0.52 0
outer loop
vertex 4.45 -27.47 31.8
vertex 4.95 -28.17 16.8
vertex 5.66 -29.47 31.8
endloop
endfacet
facet normal -0.98 0.17 -0.04
outer loop
vertex 3.71 -33 0
vertex 3.04 -32.75 16.8
vertex 3.23 -31.68 16.8
endloop
endfacet
facet normal -0.87 0.49 -0.04
outer loop
vertex 3.01 -34.18 0
vertex 2.51 -33.7 16.8
vertex 3.04 -32.75 16.8
endloop
endfacet
facet normal -0.86 0.51 -0.04
outer loop
vertex 3.01 -34.18 0
vertex 3.04 -32.75 16.8
vertex 3.71 -33 0
endloop
endfacet
facet normal -0.65 0.76 -0.04
outer loop
vertex 2 -35.04 0
vertex 1.66 -34.43 16.8
vertex 2.51 -33.7 16.8
endloop
endfacet
facet normal -0.65 0.76 -0.04
outer loop
vertex 2 -35.04 0
vertex 2.51 -33.7 16.8
vertex 3.01 -34.18 0
endloop
endfacet
facet normal -0.99 0.16 -0.04
outer loop
vertex 3.71 -33 0
vertex 3.23 -31.68 16.8
vertex 3.94 -31.6 0
endloop
endfacet
facet normal -0.35 0.94 -0.04
outer loop
vertex 0.72 -35.52 0
vertex 1.66 -34.43 16.8
vertex 2 -35.04 0
endloop
endfacet
facet normal -0.35 0.94 -0.04
outer loop
vertex 0.72 -35.52 0
vertex 0.57 -34.84 16.8
vertex 1.66 -34.43 16.8
endloop
endfacet
facet normal -0.01 1 -0.04
outer loop
vertex -0.65 -35.54 0
vertex 0.57 -34.84 16.8
vertex 0.72 -35.52 0
endloop
endfacet
facet normal 0.01 1 -0.04
outer loop
vertex -0.65 -35.54 0
vertex -0.6 -34.83 16.8
vertex 0.57 -34.84 16.8
endloop
endfacet
facet normal 0.35 0.94 -0.04
outer loop
vertex -1.64 -34.44 16.8
vertex -0.6 -34.83 16.8
vertex -0.65 -35.54 0
endloop
endfacet
facet normal 0.65 0.76 -0.04
outer loop
vertex -3.02 -34.18 0
vertex -2.5 -33.7 16.8
vertex -1.64 -34.44 16.8
endloop
endfacet
facet normal 0.87 0.5 -0.04
outer loop
vertex -3.71 -33 0
vertex -3.04 -32.76 16.8
vertex -2.5 -33.7 16.8
endloop
endfacet
facet normal 0.86 0.5 -0.04
outer loop
vertex -3.71 -33 0
vertex -2.5 -33.7 16.8
vertex -3.02 -34.18 0
endloop
endfacet
facet normal 0.33 0.94 -0.04
outer loop
vertex -1.98 -35.07 0
vertex -1.64 -34.44 16.8
vertex -0.65 -35.54 0
endloop
endfacet
facet normal 0.98 0.18 -0.04
outer loop
vertex -3.94 -31.61 0
vertex -3.24 -31.69 16.8
vertex -3.04 -32.76 16.8
endloop
endfacet
facet normal 0.99 0.16 -0.04
outer loop
vertex -3.94 -31.61 0
vertex -3.04 -32.76 16.8
vertex -3.71 -33 0
endloop
endfacet
facet normal 0.99 -0.17 -0.04
outer loop
vertex -3.94 -31.61 0
vertex -3.05 -30.57 16.8
vertex -3.24 -31.69 16.8
endloop
endfacet
facet normal 0.65 0.76 -0.04
outer loop
vertex -3.02 -34.18 0
vertex -1.64 -34.44 16.8
vertex -1.98 -35.07 0
endloop
endfacet
facet normal 0.65 -0.76 -0.04
outer loop
vertex -2.99 -29.09 0
vertex -1.64 -28.86 16.8
vertex -2.51 -29.6 16.8
endloop
endfacet
facet normal 0.87 -0.49 -0.04
outer loop
vertex -2.99 -29.09 0
vertex -2.51 -29.6 16.8
vertex -3.05 -30.57 16.8
endloop
endfacet
facet normal 0.98 -0.18 -0.04
outer loop
vertex -3.69 -30.26 0
vertex -3.05 -30.57 16.8
vertex -3.94 -31.61 0
endloop
endfacet
facet normal 0.86 -0.51 -0.04
outer loop
vertex -3.69 -30.26 0
vertex -2.99 -29.09 0
vertex -3.05 -30.57 16.8
endloop
endfacet
facet normal 0.35 -0.93 -0.04
outer loop
vertex -0.64 -27.76 0
vertex -0.61 -28.47 16.8
vertex -1.64 -28.86 16.8
endloop
endfacet
facet normal -0.01 -1 -0.04
outer loop
vertex 0.69 -27.77 0
vertex -0.61 -28.47 16.8
vertex -0.64 -27.76 0
endloop
endfacet
facet normal 0.01 -1 -0.04
outer loop
vertex 0.69 -27.77 0
vertex 0.56 -28.46 16.8
vertex -0.61 -28.47 16.8
endloop
endfacet
facet normal 0.64 -0.77 -0.04
outer loop
vertex -1.93 -28.21 0
vertex -1.64 -28.86 16.8
vertex -2.99 -29.09 0
endloop
endfacet
facet normal -0.35 -0.93 -0.04
outer loop
vertex 1.64 -28.87 16.8
vertex 0.56 -28.46 16.8
vertex 0.69 -27.77 0
endloop
endfacet
facet normal 0.33 -0.94 -0.04
outer loop
vertex -0.64 -27.76 0
vertex -1.64 -28.86 16.8
vertex -1.93 -28.21 0
endloop
endfacet
facet normal -0.64 -0.77 -0.04
outer loop
vertex 2.99 -29.09 0
vertex 2.51 -29.6 16.8
vertex 1.64 -28.87 16.8
endloop
endfacet
facet normal -0.87 -0.49 -0.04
outer loop
vertex 2.99 -29.09 0
vertex 3.06 -30.59 16.8
vertex 2.51 -29.6 16.8
endloop
endfacet
facet normal -0.86 -0.51 -0.04
outer loop
vertex 3.69 -30.26 0
vertex 3.06 -30.59 16.8
vertex 2.99 -29.09 0
endloop
endfacet
facet normal -0.99 -0.15 -0.04
outer loop
vertex 3.69 -30.26 0
vertex 3.23 -31.68 16.8
vertex 3.06 -30.59 16.8
endloop
endfacet
facet normal -0.63 -0.77 -0.04
outer loop
vertex 1.92 -28.21 0
vertex 2.99 -29.09 0
vertex 1.64 -28.87 16.8
endloop
endfacet
facet normal -0.34 -0.94 -0.04
outer loop
vertex 1.92 -28.21 0
vertex 1.64 -28.87 16.8
vertex 0.69 -27.77 0
endloop
endfacet
facet normal -0.98 -0.18 -0.04
outer loop
vertex 3.69 -30.26 0
vertex 3.94 -31.6 0
vertex 3.23 -31.68 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.34 -34.51 49.3
vertex -17.15 -36.59 49.3
vertex -15.58 -35.66 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.34 -34.51 49.3
vertex -15.58 -35.66 49.3
vertex -16.46 -33.78 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -16.46 -33.78 49.3
vertex -15.58 -35.66 49.3
vertex -14.41 -34.24 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -15.79 -32.5 49.3
vertex -16.46 -33.78 49.3
vertex -14.41 -34.24 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.42 -34.91 49.3
vertex -17.15 -36.59 49.3
vertex -17.34 -34.51 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.42 -34.91 49.3
vertex -18.95 -36.92 49.3
vertex -17.15 -36.59 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -15.79 -32.5 49.3
vertex -14.41 -34.24 49.3
vertex -13.8 -32.52 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -19.93 -34.85 49.3
vertex -18.95 -36.92 49.3
vertex -18.42 -34.91 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -19.93 -34.85 49.3
vertex -20.76 -36.62 49.3
vertex -18.95 -36.92 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -15.73 -31.12 49.3
vertex -15.79 -32.5 49.3
vertex -13.8 -32.52 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -15.73 -31.12 49.3
vertex -13.8 -32.52 49.3
vertex -13.89 -30.25 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -16.13 -29.99 49.3
vertex -15.73 -31.12 49.3
vertex -13.89 -30.25 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -22.35 -35.72 49.3
vertex -20.76 -36.62 49.3
vertex -19.93 -34.85 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -21.16 -34.16 49.3
vertex -22.35 -35.72 49.3
vertex -19.93 -34.85 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -16.13 -29.99 49.3
vertex -13.89 -30.25 49.3
vertex -15.27 -27.88 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.1 -28.92 49.3
vertex -16.13 -29.99 49.3
vertex -15.27 -27.88 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -23.54 -34.33 49.3
vertex -22.35 -35.72 49.3
vertex -21.16 -34.16 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -23.54 -34.33 49.3
vertex -21.16 -34.16 49.3
vertex -21.86 -33.31 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.23 -26.69 49.3
vertex -17.1 -28.92 49.3
vertex -15.27 -27.88 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -24.29 -32.11 49.3
vertex -23.54 -34.33 49.3
vertex -21.86 -33.31 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -24.29 -32.11 49.3
vertex -21.86 -33.31 49.3
vertex -22.25 -32.28 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.23 -26.69 49.3
vertex -18.38 -28.4 49.3
vertex -17.1 -28.92 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -19.01 -26.38 49.3
vertex -18.38 -28.4 49.3
vertex -17.23 -26.69 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -24.29 -32.11 49.3
vertex -22.25 -32.28 49.3
vertex -22.27 -31.08 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -19.01 -26.38 49.3
vertex -19.87 -28.43 49.3
vertex -18.38 -28.4 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -23.94 -29.81 49.3
vertex -22.27 -31.08 49.3
vertex -21.87 -30 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -23.94 -29.81 49.3
vertex -24.29 -32.11 49.3
vertex -22.27 -31.08 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -20.79 -26.7 49.3
vertex -19.87 -28.43 49.3
vertex -19.01 -26.38 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -22.71 -27.86 49.3
vertex -23.94 -29.81 49.3
vertex -21.87 -30 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -22.71 -27.86 49.3
vertex -21.87 -30 49.3
vertex -21.17 -29.15 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -22.71 -27.86 49.3
vertex -21.17 -29.15 49.3
vertex -19.87 -28.43 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -22.71 -27.86 49.3
vertex -19.87 -28.43 49.3
vertex -20.79 -26.7 49.3
endloop
endfacet
facet normal -0.77 -0.64 -0.01
outer loop
vertex -15.48 -27.73 54.91
vertex -15.27 -27.88 49.3
vertex -14.57 -28.81 54.81
endloop
endfacet
facet normal -0.52 -0.85 0.01
outer loop
vertex -16.91 -26.81 55
vertex -17.23 -26.69 49.3
vertex -15.27 -27.88 49.3
endloop
endfacet
facet normal -0.54 -0.84 0
outer loop
vertex -16.91 -26.81 55
vertex -15.27 -27.88 49.3
vertex -15.48 -27.73 54.91
endloop
endfacet
facet normal -0.17 -0.99 0.01
outer loop
vertex -18.58 -26.4 55.03
vertex -19.01 -26.38 49.3
vertex -17.23 -26.69 49.3
endloop
endfacet
facet normal -0.24 -0.97 -0.01
outer loop
vertex -18.58 -26.4 55.03
vertex -17.23 -26.69 49.3
vertex -16.91 -26.81 55
endloop
endfacet
facet normal 0.09 -1 -0.01
outer loop
vertex -20.3 -26.55 55.02
vertex -19.01 -26.38 49.3
vertex -18.58 -26.4 55.03
endloop
endfacet
facet normal 0.18 -0.98 0.01
outer loop
vertex -20.3 -26.55 55.02
vertex -20.79 -26.7 49.3
vertex -19.01 -26.38 49.3
endloop
endfacet
facet normal 0.52 -0.86 0.02
outer loop
vertex -21.9 -27.25 54.96
vertex -22.71 -27.86 49.3
vertex -20.79 -26.7 49.3
endloop
endfacet
facet normal 0.4 -0.92 -0.01
outer loop
vertex -21.9 -27.25 54.96
vertex -20.79 -26.7 49.3
vertex -20.3 -26.55 55.02
endloop
endfacet
facet normal 0.69 -0.72 -0.02
outer loop
vertex -23.32 -28.61 54.83
vertex -22.71 -27.86 49.3
vertex -21.9 -27.25 54.96
endloop
endfacet
facet normal 0.85 -0.53 0.02
outer loop
vertex -23.32 -28.61 54.83
vertex -23.94 -29.81 49.3
vertex -22.71 -27.86 49.3
endloop
endfacet
facet normal 0.93 -0.37 -0.02
outer loop
vertex -24.26 -30.95 54.61
vertex -23.94 -29.81 49.3
vertex -23.32 -28.61 54.83
endloop
endfacet
facet normal 0.99 -0.15 0.03
outer loop
vertex -24.26 -30.95 54.61
vertex -24.29 -32.11 49.3
vertex -23.94 -29.81 49.3
endloop
endfacet
facet normal 0.99 0.1 -0.03
outer loop
vertex -24.03 -33.2 54.41
vertex -24.29 -32.11 49.3
vertex -24.26 -30.95 54.61
endloop
endfacet
facet normal 0.95 0.32 0.02
outer loop
vertex -24.03 -33.2 54.41
vertex -23.54 -34.33 49.3
vertex -24.29 -32.11 49.3
endloop
endfacet
facet normal 0.89 0.45 -0.01
outer loop
vertex -23.22 -34.8 54.26
vertex -23.54 -34.33 49.3
vertex -24.03 -33.2 54.41
endloop
endfacet
facet normal 0.76 0.65 0.01
outer loop
vertex -23.22 -34.8 54.26
vertex -22.35 -35.72 49.3
vertex -23.54 -34.33 49.3
endloop
endfacet
facet normal 0.69 0.73 -0.01
outer loop
vertex -21.89 -36.06 54.15
vertex -22.35 -35.72 49.3
vertex -23.22 -34.8 54.26
endloop
endfacet
facet normal 0.49 0.87 0.01
outer loop
vertex -21.89 -36.06 54.15
vertex -20.76 -36.62 49.3
vertex -22.35 -35.72 49.3
endloop
endfacet
facet normal 0.39 0.92 -0.01
outer loop
vertex -20.21 -36.78 54.08
vertex -20.76 -36.62 49.3
vertex -21.89 -36.06 54.15
endloop
endfacet
facet normal 0.16 0.99 0.01
outer loop
vertex -20.21 -36.78 54.08
vertex -18.95 -36.92 49.3
vertex -20.76 -36.62 49.3
endloop
endfacet
facet normal 0.05 1 -0.01
outer loop
vertex -18.38 -36.88 54.07
vertex -18.95 -36.92 49.3
vertex -20.21 -36.78 54.08
endloop
endfacet
facet normal -0.18 0.98 0.01
outer loop
vertex -18.38 -36.88 54.07
vertex -17.15 -36.59 49.3
vertex -18.95 -36.92 49.3
endloop
endfacet
facet normal -0.28 0.96 -0.02
outer loop
vertex -16.63 -36.36 54.12
vertex -17.15 -36.59 49.3
vertex -18.38 -36.88 54.07
endloop
endfacet
facet normal -0.51 0.86 0.01
outer loop
vertex -16.63 -36.36 54.12
vertex -15.58 -35.66 49.3
vertex -17.15 -36.59 49.3
endloop
endfacet
facet normal -0.6 0.8 -0.01
outer loop
vertex -15.17 -35.27 54.22
vertex -15.58 -35.66 49.3
vertex -16.63 -36.36 54.12
endloop
endfacet
facet normal -0.77 0.64 0.01
outer loop
vertex -15.17 -35.27 54.22
vertex -14.41 -34.24 49.3
vertex -15.58 -35.66 49.3
endloop
endfacet
facet normal -0.83 0.55 -0.01
outer loop
vertex -14.16 -33.74 54.36
vertex -14.41 -34.24 49.3
vertex -15.17 -35.27 54.22
endloop
endfacet
facet normal -0.94 0.33 0.01
outer loop
vertex -14.16 -33.74 54.36
vertex -13.8 -32.52 49.3
vertex -14.41 -34.24 49.3
endloop
endfacet
facet normal -0.97 0.23 -0.01
outer loop
vertex -13.74 -31.96 54.52
vertex -13.8 -32.52 49.3
vertex -14.16 -33.74 54.36
endloop
endfacet
facet normal -1 -0.04 0.02
outer loop
vertex -13.74 -31.96 54.52
vertex -13.89 -30.25 49.3
vertex -13.8 -32.52 49.3
endloop
endfacet
facet normal -0.99 -0.11 -0.01
outer loop
vertex -13.93 -30.24 54.68
vertex -13.89 -30.25 49.3
vertex -13.74 -31.96 54.52
endloop
endfacet
facet normal -0.91 -0.41 -0.01
outer loop
vertex -14.57 -28.81 54.81
vertex -13.89 -30.25 49.3
vertex -13.93 -30.24 54.68
endloop
endfacet
facet normal -0.86 -0.5 0.02
outer loop
vertex -14.57 -28.81 54.81
vertex -15.27 -27.88 49.3
vertex -13.89 -30.25 49.3
endloop
endfacet
facet normal -0.74 -0.67 -0.01
outer loop
vertex -17.1 -28.92 49.3
vertex -16.7 -29.24 33.3
vertex -16.13 -29.99 49.3
endloop
endfacet
facet normal -0.51 -0.86 0
outer loop
vertex -17.1 -28.92 49.3
vertex -17.92 -28.52 33.3
vertex -16.7 -29.24 33.3
endloop
endfacet
facet normal -0.38 -0.93 0
outer loop
vertex -18.38 -28.4 49.3
vertex -17.92 -28.52 33.3
vertex -17.1 -28.92 49.3
endloop
endfacet
facet normal -0.12 -0.99 0
outer loop
vertex -18.38 -28.4 49.3
vertex -19.37 -28.34 33.3
vertex -17.92 -28.52 33.3
endloop
endfacet
facet normal 0.02 -1 0
outer loop
vertex -19.87 -28.43 49.3
vertex -19.37 -28.34 33.3
vertex -18.38 -28.4 49.3
endloop
endfacet
facet normal 0.33 -0.94 0.01
outer loop
vertex -19.87 -28.43 49.3
vertex -20.71 -28.81 33.3
vertex -19.37 -28.34 33.3
endloop
endfacet
facet normal 0.48 -0.87 0
outer loop
vertex -21.17 -29.15 49.3
vertex -20.71 -28.81 33.3
vertex -19.87 -28.43 49.3
endloop
endfacet
facet normal 0.66 -0.75 0
outer loop
vertex -21.17 -29.15 49.3
vertex -21.57 -29.57 33.3
vertex -20.71 -28.81 33.3
endloop
endfacet
facet normal 0.77 -0.64 0
outer loop
vertex -21.87 -30 49.3
vertex -21.57 -29.57 33.3
vertex -21.17 -29.15 49.3
endloop
endfacet
facet normal 0.89 -0.46 0
outer loop
vertex -21.87 -30 49.3
vertex -22.21 -30.8 33.3
vertex -21.57 -29.57 33.3
endloop
endfacet
facet normal 0.94 -0.35 0
outer loop
vertex -22.27 -31.08 49.3
vertex -22.21 -30.8 33.3
vertex -21.87 -30 49.3
endloop
endfacet
facet normal 1 -0.01 0
outer loop
vertex -22.27 -31.08 49.3
vertex -22.22 -32.52 33.3
vertex -22.21 -30.8 33.3
endloop
endfacet
facet normal 1 0.02 0
outer loop
vertex -22.25 -32.28 49.3
vertex -22.22 -32.52 33.3
vertex -22.27 -31.08 49.3
endloop
endfacet
facet normal 0.94 0.35 0
outer loop
vertex -21.86 -33.31 49.3
vertex -22.22 -32.52 33.3
vertex -22.25 -32.28 49.3
endloop
endfacet
facet normal 0.87 0.48 0
outer loop
vertex -21.86 -33.31 49.3
vertex -21.5 -33.82 33.3
vertex -22.22 -32.52 33.3
endloop
endfacet
facet normal 0.77 0.64 0
outer loop
vertex -21.16 -34.16 49.3
vertex -21.5 -33.82 33.3
vertex -21.86 -33.31 49.3
endloop
endfacet
facet normal 0.64 0.77 0
outer loop
vertex -21.16 -34.16 49.3
vertex -20.65 -34.52 33.3
vertex -21.5 -33.82 33.3
endloop
endfacet
facet normal 0.35 0.94 0
outer loop
vertex -19.93 -34.85 49.3
vertex -19.57 -34.92 33.3
vertex -20.65 -34.52 33.3
endloop
endfacet
facet normal 0.49 0.87 0
outer loop
vertex -19.93 -34.85 49.3
vertex -20.65 -34.52 33.3
vertex -21.16 -34.16 49.3
endloop
endfacet
facet normal -0.01 1 0
outer loop
vertex -18.42 -34.91 49.3
vertex -18.42 -34.91 33.3
vertex -19.57 -34.92 33.3
endloop
endfacet
facet normal 0.04 1 0
outer loop
vertex -18.42 -34.91 49.3
vertex -19.57 -34.92 33.3
vertex -19.93 -34.85 49.3
endloop
endfacet
facet normal -0.34 0.94 0
outer loop
vertex -18.42 -34.91 49.3
vertex -17.34 -34.52 33.3
vertex -18.42 -34.91 33.3
endloop
endfacet
facet normal -0.35 0.94 0
outer loop
vertex -17.34 -34.51 49.3
vertex -17.34 -34.52 33.3
vertex -18.42 -34.91 49.3
endloop
endfacet
facet normal -0.68 0.73 0
outer loop
vertex -16.46 -33.78 49.3
vertex -16.23 -33.49 33.3
vertex -17.34 -34.52 33.3
endloop
endfacet
facet normal -0.64 0.77 0
outer loop
vertex -16.46 -33.78 49.3
vertex -17.34 -34.52 33.3
vertex -17.34 -34.51 49.3
endloop
endfacet
facet normal -0.89 0.46 0
outer loop
vertex -15.79 -32.5 49.3
vertex -16.23 -33.49 33.3
vertex -16.46 -33.78 49.3
endloop
endfacet
facet normal -0.94 0.35 0
outer loop
vertex -15.79 -32.5 49.3
vertex -15.73 -32.17 33.3
vertex -16.23 -33.49 33.3
endloop
endfacet
facet normal -1 0.04 0
outer loop
vertex -15.73 -31.12 49.3
vertex -15.73 -32.17 33.3
vertex -15.79 -32.5 49.3
endloop
endfacet
facet normal -1 -0.05 0
outer loop
vertex -15.73 -31.12 49.3
vertex -15.8 -30.71 33.3
vertex -15.73 -32.17 33.3
endloop
endfacet
facet normal -0.94 -0.33 0
outer loop
vertex -16.13 -29.99 49.3
vertex -15.8 -30.71 33.3
vertex -15.73 -31.12 49.3
endloop
endfacet
facet normal -0.85 -0.52 0.01
outer loop
vertex -16.13 -29.99 49.3
vertex -16.7 -29.24 33.3
vertex -15.8 -30.71 33.3
endloop
endfacet
facet normal -0.75 -0.66 0
outer loop
vertex -17.55 -29.57 31.8
vertex -17.37 -29.7 19.5
vertex -16.81 -30.42 31.8
endloop
endfacet
facet normal -0.4 -0.92 0
outer loop
vertex -17.55 -29.57 31.8
vertex -18.57 -29.18 19.5
vertex -17.37 -29.7 19.5
endloop
endfacet
facet normal -0.33 -0.94 0
outer loop
vertex -18.79 -29.14 31.8
vertex -18.57 -29.18 19.5
vertex -17.55 -29.57 31.8
endloop
endfacet
facet normal 0.04 -1 0
outer loop
vertex -18.79 -29.14 31.8
vertex -19.71 -29.23 19.5
vertex -18.57 -29.18 19.5
endloop
endfacet
facet normal 0.17 -0.99 -0.01
outer loop
vertex -20.07 -29.36 31.8
vertex -19.71 -29.23 19.5
vertex -18.79 -29.14 31.8
endloop
endfacet
facet normal 0.55 -0.84 0.01
outer loop
vertex -20.07 -29.36 31.8
vertex -20.99 -30.07 19.5
vertex -19.71 -29.23 19.5
endloop
endfacet
facet normal 0.65 -0.76 0
outer loop
vertex -21.07 -30.21 31.8
vertex -20.99 -30.07 19.5
vertex -20.07 -29.36 31.8
endloop
endfacet
facet normal 0.94 -0.35 0
outer loop
vertex -21.55 -31.59 31.8
vertex -21.52 -31.49 19.5
vertex -20.99 -30.07 19.5
endloop
endfacet
facet normal 0.94 -0.33 0
outer loop
vertex -21.55 -31.59 31.8
vertex -20.99 -30.07 19.5
vertex -21.07 -30.21 31.8
endloop
endfacet
facet normal 0.97 0.23 0
outer loop
vertex -21.55 -31.59 31.8
vertex -21.17 -32.98 19.5
vertex -21.52 -31.49 19.5
endloop
endfacet
facet normal 0.96 0.27 0
outer loop
vertex -21.19 -32.88 31.8
vertex -21.17 -32.98 19.5
vertex -21.55 -31.59 31.8
endloop
endfacet
facet normal 0.74 0.68 0
outer loop
vertex -20.32 -33.83 31.8
vertex -21.17 -32.98 19.5
vertex -21.19 -32.88 31.8
endloop
endfacet
facet normal 0.65 0.76 0.01
outer loop
vertex -20.32 -33.83 31.8
vertex -20.01 -33.96 19.5
vertex -21.17 -32.98 19.5
endloop
endfacet
facet normal 0.16 0.99 0
outer loop
vertex -18.77 -34.17 31.8
vertex -18.77 -34.16 19.5
vertex -20.01 -33.96 19.5
endloop
endfacet
facet normal 0.21 0.98 0
outer loop
vertex -18.77 -34.17 31.8
vertex -20.01 -33.96 19.5
vertex -20.32 -33.83 31.8
endloop
endfacet
facet normal -0.31 0.95 0
outer loop
vertex -18.77 -34.17 31.8
vertex -17.74 -33.82 19.5
vertex -18.77 -34.16 19.5
endloop
endfacet
facet normal -0.35 0.94 0
outer loop
vertex -17.55 -33.71 31.8
vertex -17.74 -33.82 19.5
vertex -18.77 -34.17 31.8
endloop
endfacet
facet normal -0.68 0.74 0
outer loop
vertex -17.55 -33.71 31.8
vertex -16.9 -33.05 19.5
vertex -17.74 -33.82 19.5
endloop
endfacet
facet normal -0.76 0.65 -0.01
outer loop
vertex -16.7 -32.71 31.8
vertex -16.9 -33.05 19.5
vertex -17.55 -33.71 31.8
endloop
endfacet
facet normal -0.95 0.32 0.01
outer loop
vertex -16.7 -32.71 31.8
vertex -16.48 -31.81 19.5
vertex -16.9 -33.05 19.5
endloop
endfacet
facet normal -0.99 0.16 -0.01
outer loop
vertex -16.49 -31.42 31.8
vertex -16.48 -31.81 19.5
vertex -16.7 -32.71 31.8
endloop
endfacet
facet normal -0.99 -0.17 0
outer loop
vertex -16.49 -31.42 31.8
vertex -16.66 -30.75 19.5
vertex -16.48 -31.81 19.5
endloop
endfacet
facet normal -0.95 -0.3 0
outer loop
vertex -16.81 -30.42 31.8
vertex -16.66 -30.75 19.5
vertex -16.49 -31.42 31.8
endloop
endfacet
facet normal -0.83 -0.56 0
outer loop
vertex -16.81 -30.42 31.8
vertex -17.37 -29.7 19.5
vertex -16.66 -30.75 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.91 -36.6 1.2
vertex -17.27 -37.31 1.2
vertex -15.6 -36.49 1.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.91 -36.6 1.2
vertex -15.6 -36.49 1.2
vertex -14.08 -34.95 1.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.83 -37.6 1.2
vertex -17.27 -37.31 1.2
vertex -8.91 -36.6 1.2
endloop
endfacet
facet normal -0.3 -0.95 -0.07
outer loop
vertex -8.91 -36.6 1.2
vertex -14.08 -34.95 1.2
vertex -14.06 -34.87 0
endloop
endfacet
facet normal -0.3 -0.95 -0.08
outer loop
vertex -8.91 -36.6 1.2
vertex -14.06 -34.87 0
vertex -8.57 -36.61 0
endloop
endfacet
facet normal -0.15 -0.99 -0.04
outer loop
vertex -8.91 -36.6 1.2
vertex -8.57 -36.61 0
vertex -2.88 -37.49 0
endloop
endfacet
facet normal -0.14 -0.99 0.03
outer loop
vertex -1.83 -37.6 1.2
vertex -8.91 -36.6 1.2
vertex -2.88 -37.49 0
endloop
endfacet
facet normal 0 -1 -0.09
outer loop
vertex -1.83 -37.6 1.2
vertex -2.88 -37.49 0
vertex 2.88 -37.49 0
endloop
endfacet
facet normal 0.04 -1 0.05
outer loop
vertex 3.95 -37.39 1.2
vertex -1.83 -37.6 1.2
vertex 2.88 -37.49 0
endloop
endfacet
facet normal 0.15 -0.99 -0.04
outer loop
vertex 8.91 -36.6 1.2
vertex 2.88 -37.49 0
vertex 8.57 -36.61 0
endloop
endfacet
facet normal 0.16 -0.99 -0.06
outer loop
vertex 8.91 -36.6 1.2
vertex 3.95 -37.39 1.2
vertex 2.88 -37.49 0
endloop
endfacet
facet normal 0.3 -0.95 -0.08
outer loop
vertex 8.91 -36.6 1.2
vertex 8.57 -36.61 0
vertex 14.06 -34.87 0
endloop
endfacet
facet normal 0.3 -0.95 -0.07
outer loop
vertex 14.08 -34.95 1.2
vertex 8.91 -36.6 1.2
vertex 14.06 -34.87 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17.74 -33.82 19.5
vertex -14.48 -35.47 19.5
vertex -16.02 -36.77 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17.74 -33.82 19.5
vertex -16.9 -33.05 19.5
vertex -14.48 -35.47 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.9 -33.05 19.5
vertex -13.45 -33.72 19.5
vertex -14.48 -35.47 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.77 -34.16 19.5
vertex -17.74 -33.82 19.5
vertex -16.02 -36.77 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.77 -34.16 19.5
vertex -16.02 -36.77 19.5
vertex -17.91 -37.47 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.48 -31.81 19.5
vertex -13.45 -33.72 19.5
vertex -16.9 -33.05 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.48 -31.81 19.5
vertex -13.08 -31.71 19.5
vertex -13.45 -33.72 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.77 -34.16 19.5
vertex -17.91 -37.47 19.5
vertex -20 -37.49 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -20.01 -33.96 19.5
vertex -18.77 -34.16 19.5
vertex -20 -37.49 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.66 -30.75 19.5
vertex -13.08 -31.71 19.5
vertex -16.48 -31.81 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.66 -30.75 19.5
vertex -13.41 -29.69 19.5
vertex -13.08 -31.71 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -20.01 -33.96 19.5
vertex -20 -37.49 19.5
vertex -21.99 -36.76 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17.37 -29.7 19.5
vertex -14.17 -28.26 19.5
vertex -13.41 -29.69 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17.37 -29.7 19.5
vertex -13.41 -29.69 19.5
vertex -16.66 -30.75 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -21.17 -32.98 19.5
vertex -21.99 -36.76 19.5
vertex -23.55 -35.44 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -21.17 -32.98 19.5
vertex -20.01 -33.96 19.5
vertex -21.99 -36.76 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -14.84 -27.47 19.5
vertex -14.17 -28.26 19.5
vertex -17.37 -29.7 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.11 -26.48 19.5
vertex -14.84 -27.47 19.5
vertex -17.37 -29.7 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24.57 -33.67 19.5
vertex -21.17 -32.98 19.5
vertex -23.55 -35.44 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24.57 -33.67 19.5
vertex -21.52 -31.49 19.5
vertex -21.17 -32.98 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.05 -25.81 19.5
vertex -17.37 -29.7 19.5
vertex -18.57 -29.18 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.05 -25.81 19.5
vertex -16.11 -26.48 19.5
vertex -17.37 -29.7 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24.92 -31.66 19.5
vertex -21.52 -31.49 19.5
vertex -24.57 -33.67 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.05 -25.81 19.5
vertex -18.57 -29.18 19.5
vertex -19.71 -29.23 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -20.09 -25.83 19.5
vertex -18.05 -25.81 19.5
vertex -19.71 -29.23 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24.57 -29.65 19.5
vertex -21.52 -31.49 19.5
vertex -24.92 -31.66 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24.57 -29.65 19.5
vertex -20.99 -30.07 19.5
vertex -21.52 -31.49 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -22.01 -26.55 19.5
vertex -20.09 -25.83 19.5
vertex -19.71 -29.23 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -23.56 -27.87 19.5
vertex -20.99 -30.07 19.5
vertex -24.57 -29.65 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -22.01 -26.55 19.5
vertex -19.71 -29.23 19.5
vertex -20.99 -30.07 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -23.56 -27.87 19.5
vertex -22.01 -26.55 19.5
vertex -20.99 -30.07 19.5
endloop
endfacet
facet normal -0.68 -0.74 0
outer loop
vertex -14.84 -27.47 19.5
vertex -15.57 -26.85 0
vertex -14.47 -27.86 0
endloop
endfacet
facet normal -0.76 -0.65 0
outer loop
vertex -14.84 -27.47 19.5
vertex -14.47 -27.86 0
vertex -14.17 -28.26 19.5
endloop
endfacet
facet normal -0.49 -0.87 0
outer loop
vertex -16.11 -26.48 19.5
vertex -16.8 -26.15 0
vertex -15.57 -26.85 0
endloop
endfacet
facet normal -0.61 -0.79 0
outer loop
vertex -16.11 -26.48 19.5
vertex -15.57 -26.85 0
vertex -14.84 -27.47 19.5
endloop
endfacet
facet normal -0.21 -0.98 0
outer loop
vertex -18.05 -25.81 19.5
vertex -18.76 -25.73 0
vertex -16.8 -26.15 0
endloop
endfacet
facet normal -0.33 -0.95 0
outer loop
vertex -18.05 -25.81 19.5
vertex -16.8 -26.15 0
vertex -16.11 -26.48 19.5
endloop
endfacet
facet normal 0.01 -1 0
outer loop
vertex -20.09 -25.83 19.5
vertex -18.76 -25.73 0
vertex -18.05 -25.81 19.5
endloop
endfacet
facet normal 0.13 -0.99 0
outer loop
vertex -20.09 -25.83 19.5
vertex -20.74 -25.99 0
vertex -18.76 -25.73 0
endloop
endfacet
facet normal 0.35 -0.94 0
outer loop
vertex -22.01 -26.55 19.5
vertex -20.74 -25.99 0
vertex -20.09 -25.83 19.5
endloop
endfacet
facet normal 0.45 -0.89 0
outer loop
vertex -22.01 -26.55 19.5
vertex -22.53 -26.9 0
vertex -20.74 -25.99 0
endloop
endfacet
facet normal 0.65 -0.76 0
outer loop
vertex -23.56 -27.87 19.5
vertex -22.53 -26.9 0
vertex -22.01 -26.55 19.5
endloop
endfacet
facet normal 0.73 -0.68 0
outer loop
vertex -23.56 -27.87 19.5
vertex -24.09 -28.56 0
vertex -22.53 -26.9 0
endloop
endfacet
facet normal 0.93 -0.37 -0.01
outer loop
vertex -23.56 -27.87 19.5
vertex -24.17 -28.8 1.2
vertex -24.09 -28.56 0
endloop
endfacet
facet normal 0.87 -0.49 0
outer loop
vertex -24.57 -29.65 19.5
vertex -24.17 -28.8 1.2
vertex -23.56 -27.87 19.5
endloop
endfacet
facet normal 0.91 -0.41 0
outer loop
vertex -24.57 -29.65 19.5
vertex -24.57 -29.7 1.2
vertex -24.17 -28.8 1.2
endloop
endfacet
facet normal 0.98 -0.22 0
outer loop
vertex -24.57 -29.65 19.5
vertex -24.9 -31.15 1.2
vertex -24.57 -29.7 1.2
endloop
endfacet
facet normal 0.99 -0.17 0
outer loop
vertex -24.92 -31.66 19.5
vertex -24.9 -31.15 1.2
vertex -24.57 -29.65 19.5
endloop
endfacet
facet normal 1 0.09 0
outer loop
vertex -24.92 -31.66 19.5
vertex -24.73 -33.13 1.2
vertex -24.9 -31.15 1.2
endloop
endfacet
facet normal 0.99 0.17 0
outer loop
vertex -24.57 -33.67 19.5
vertex -24.73 -33.13 1.2
vertex -24.92 -31.66 19.5
endloop
endfacet
facet normal 0.91 0.41 0
outer loop
vertex -24.57 -33.67 19.5
vertex -23.92 -34.95 1.2
vertex -24.73 -33.13 1.2
endloop
endfacet
facet normal 0.87 0.5 0
outer loop
vertex -23.55 -35.44 19.5
vertex -23.92 -34.95 1.2
vertex -24.57 -33.67 19.5
endloop
endfacet
facet normal 0.72 0.69 0
outer loop
vertex -23.55 -35.44 19.5
vertex -22.55 -36.39 1.2
vertex -23.92 -34.95 1.2
endloop
endfacet
facet normal 0.65 0.76 0
outer loop
vertex -21.99 -36.76 19.5
vertex -22.55 -36.39 1.2
vertex -23.55 -35.44 19.5
endloop
endfacet
facet normal 0.46 0.89 0
outer loop
vertex -21.99 -36.76 19.5
vertex -20.79 -37.29 1.2
vertex -22.55 -36.39 1.2
endloop
endfacet
facet normal 0.34 0.94 0
outer loop
vertex -20 -37.49 19.5
vertex -20.79 -37.29 1.2
vertex -21.99 -36.76 19.5
endloop
endfacet
facet normal 0.15 0.99 0
outer loop
vertex -20 -37.49 19.5
vertex -19 -37.56 1.2
vertex -20.79 -37.29 1.2
endloop
endfacet
facet normal -0.14 0.99 0
outer loop
vertex -17.91 -37.47 19.5
vertex -17.27 -37.31 1.2
vertex -19 -37.56 1.2
endloop
endfacet
facet normal -0.01 1 0
outer loop
vertex -17.91 -37.47 19.5
vertex -19 -37.56 1.2
vertex -20 -37.49 19.5
endloop
endfacet
facet normal -0.44 0.9 0
outer loop
vertex -16.02 -36.77 19.5
vertex -15.6 -36.49 1.2
vertex -17.27 -37.31 1.2
endloop
endfacet
facet normal -0.35 0.94 0
outer loop
vertex -16.02 -36.77 19.5
vertex -17.27 -37.31 1.2
vertex -17.91 -37.47 19.5
endloop
endfacet
facet normal -0.71 0.7 0
outer loop
vertex -14.48 -35.47 19.5
vertex -14.08 -34.95 1.2
vertex -15.6 -36.49 1.2
endloop
endfacet
facet normal -0.65 0.76 0
outer loop
vertex -14.48 -35.47 19.5
vertex -15.6 -36.49 1.2
vertex -16.02 -36.77 19.5
endloop
endfacet
facet normal -0.89 0.45 0.01
outer loop
vertex -13.36 -33.47 0
vertex -14.06 -34.87 0
vertex -14.08 -34.95 1.2
endloop
endfacet
facet normal -0.9 0.44 0
outer loop
vertex -13.45 -33.72 19.5
vertex -13.36 -33.47 0
vertex -14.08 -34.95 1.2
endloop
endfacet
facet normal -0.86 0.51 0
outer loop
vertex -13.45 -33.72 19.5
vertex -14.08 -34.95 1.2
vertex -14.48 -35.47 19.5
endloop
endfacet
facet normal -0.99 0.14 0
outer loop
vertex -13.08 -31.71 19.5
vertex -13.08 -31.46 0
vertex -13.36 -33.47 0
endloop
endfacet
facet normal -0.98 0.18 0
outer loop
vertex -13.08 -31.71 19.5
vertex -13.36 -33.47 0
vertex -13.45 -33.72 19.5
endloop
endfacet
facet normal -0.98 -0.2 0
outer loop
vertex -13.41 -29.69 19.5
vertex -13.49 -29.49 0
vertex -13.08 -31.46 0
endloop
endfacet
facet normal -0.99 -0.16 0
outer loop
vertex -13.41 -29.69 19.5
vertex -13.08 -31.46 0
vertex -13.08 -31.71 19.5
endloop
endfacet
facet normal -0.86 -0.52 0
outer loop
vertex -14.17 -28.26 19.5
vertex -14.47 -27.86 0
vertex -13.49 -29.49 0
endloop
endfacet
facet normal -0.88 -0.47 0
outer loop
vertex -14.17 -28.26 19.5
vertex -13.49 -29.49 0
vertex -13.41 -29.69 19.5
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -21.9 -27.25 54.96
vertex -24.3 -4.07 57.09
vertex -23.32 -28.61 54.83
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -20.3 -26.55 55.02
vertex -24.3 -4.07 57.09
vertex -21.9 -27.25 54.96
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -24.26 -30.95 54.61
vertex -23.32 -28.61 54.83
vertex -24.3 -4.07 57.09
endloop
endfacet
facet normal 0 -0.1 1
outer loop
vertex -1.07 -7.73 56.75
vertex -24.3 -4.07 57.09
vertex -2.09 -8.55 56.67
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -2.54 -10.21 56.52
vertex -2.09 -8.55 56.67
vertex -24.3 -4.07 57.09
endloop
endfacet
facet normal 0 -0.08 1
outer loop
vertex 0.36 -7.46 56.77
vertex -24.3 -4.07 57.09
vertex -1.07 -7.73 56.75
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -18.58 -26.4 55.03
vertex -24.3 -4.07 57.09
vertex -20.3 -26.55 55.02
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -18.58 -26.4 55.03
vertex -2.54 -10.21 56.52
vertex -24.3 -4.07 57.09
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -16.91 -26.81 55
vertex -1.82 -11.78 56.38
vertex -2.54 -10.21 56.52
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -16.91 -26.81 55
vertex -2.54 -10.21 56.52
vertex -18.58 -26.4 55.03
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -15.48 -27.73 54.91
vertex -1.82 -11.78 56.38
vertex -16.91 -26.81 55
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -24.53 -38.07 53.95
vertex -23.22 -34.8 54.26
vertex -24.03 -33.2 54.41
endloop
endfacet
facet normal -0.01 -0.09 1
outer loop
vertex -24.53 -38.07 53.95
vertex -21.89 -36.06 54.15
vertex -23.22 -34.8 54.26
endloop
endfacet
facet normal 0 -0.1 1
outer loop
vertex -20.21 -36.78 54.08
vertex -21.89 -36.06 54.15
vertex -24.53 -38.07 53.95
endloop
endfacet
facet normal 0 -0.1 0.99
outer loop
vertex -18.38 -36.88 54.07
vertex -20.21 -36.78 54.08
vertex -24.53 -38.07 53.95
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -3.27 -26.54 55.02
vertex -15.48 -27.73 54.91
vertex -4.69 -27.81 54.9
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -3.27 -26.54 55.02
vertex -1.82 -11.78 56.38
vertex -15.48 -27.73 54.91
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -4.69 -27.81 54.9
vertex -15.48 -27.73 54.91
vertex -14.57 -28.81 54.81
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -5.48 -29.09 54.79
vertex -4.69 -27.81 54.9
vertex -14.57 -28.81 54.81
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -5.48 -29.09 54.79
vertex -14.57 -28.81 54.81
vertex -13.93 -30.24 54.68
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -1.49 -25.77 55.09
vertex -1.82 -11.78 56.38
vertex -3.27 -26.54 55.02
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -1.49 -25.77 55.09
vertex -0.26 -12.53 56.31
vertex -1.82 -11.78 56.38
endloop
endfacet
facet normal 0 -0.1 1
outer loop
vertex -5.95 -30.42 54.66
vertex -5.48 -29.09 54.79
vertex -13.93 -30.24 54.68
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -5.95 -30.42 54.66
vertex -13.93 -30.24 54.68
vertex -13.74 -31.96 54.52
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 0.47 -25.6 55.11
vertex -0.26 -12.53 56.31
vertex -1.49 -25.77 55.09
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -6.02 -32.41 54.48
vertex -5.95 -30.42 54.66
vertex -13.74 -31.96 54.52
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 0.47 -25.6 55.11
vertex 1.42 -12.12 56.35
vertex -0.26 -12.53 56.31
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -6.02 -32.41 54.48
vertex -13.74 -31.96 54.52
vertex -14.16 -33.74 54.36
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 2.35 -26.06 55.07
vertex 1.42 -12.12 56.35
vertex 0.47 -25.6 55.11
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 24.3 -4.07 57.09
vertex 0.36 -7.46 56.77
vertex 1.93 -8.36 56.69
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 24.3 -4.07 57.09
vertex 1.93 -8.36 56.69
vertex 2.54 -9.86 56.55
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -5.45 -34.32 54.31
vertex -6.02 -32.41 54.48
vertex -14.16 -33.74 54.36
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -5.45 -34.32 54.31
vertex -14.16 -33.74 54.36
vertex -15.17 -35.27 54.22
endloop
endfacet
facet normal 0.01 -0.09 1
outer loop
vertex 3.97 -27.06 54.97
vertex 1.42 -12.12 56.35
vertex 2.35 -26.06 55.07
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -4.3 -35.94 54.16
vertex -5.45 -34.32 54.31
vertex -15.17 -35.27 54.22
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -4.3 -35.94 54.16
vertex -15.17 -35.27 54.22
vertex -16.63 -36.36 54.12
endloop
endfacet
facet normal 0 -0.1 1
outer loop
vertex -2.68 -37.09 54.05
vertex -4.3 -35.94 54.16
vertex -16.63 -36.36 54.12
endloop
endfacet
facet normal 0 -0.1 1
outer loop
vertex -2.68 -37.09 54.05
vertex -16.63 -36.36 54.12
vertex -18.38 -36.88 54.07
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex -0.78 -37.67 54
vertex -2.68 -37.09 54.05
vertex -18.38 -36.88 54.07
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 14.69 -28.62 54.83
vertex 3.97 -27.06 54.97
vertex 4.95 -28.17 54.87
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 15.98 -27.33 54.95
vertex 3.97 -27.06 54.97
vertex 14.69 -28.62 54.83
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 14.69 -28.62 54.83
vertex 4.95 -28.17 54.87
vertex 5.6 -29.31 54.77
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 15.98 -27.33 54.95
vertex 1.42 -12.12 56.35
vertex 3.97 -27.06 54.97
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 15.98 -27.33 54.95
vertex 2.24 -11.13 56.44
vertex 1.42 -12.12 56.35
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 13.92 -30.27 54.68
vertex 14.69 -28.62 54.83
vertex 5.6 -29.31 54.77
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 18.06 -26.43 55.03
vertex 2.24 -11.13 56.44
vertex 15.98 -27.33 54.95
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 18.06 -26.43 55.03
vertex 2.54 -9.86 56.55
vertex 2.24 -11.13 56.44
endloop
endfacet
facet normal 0 -0.1 1
outer loop
vertex 13.92 -30.27 54.68
vertex 5.6 -29.31 54.77
vertex 5.98 -30.76 54.63
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 18.06 -26.43 55.03
vertex 24.3 -4.07 57.09
vertex 2.54 -9.86 56.55
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 13.75 -32.08 54.51
vertex 5.98 -30.76 54.63
vertex 6.04 -32.21 54.5
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 13.75 -32.08 54.51
vertex 13.92 -30.27 54.68
vertex 5.98 -30.76 54.63
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 20.27 -26.54 55.02
vertex 24.3 -4.07 57.09
vertex 18.06 -26.43 55.03
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 14.21 -33.85 54.35
vertex 6.04 -32.21 54.5
vertex 5.54 -34.13 54.32
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 14.21 -33.85 54.35
vertex 13.75 -32.08 54.51
vertex 6.04 -32.21 54.5
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 21.84 -27.22 54.96
vertex 24.3 -4.07 57.09
vertex 20.27 -26.54 55.02
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 15.25 -35.35 54.21
vertex 14.21 -33.85 54.35
vertex 5.54 -34.13 54.32
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 15.25 -35.35 54.21
vertex 5.54 -34.13 54.32
vertex 4.44 -35.79 54.17
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 23.5 -28.83 54.81
vertex 24.3 -4.07 57.09
vertex 21.84 -27.22 54.96
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 16.74 -36.41 54.11
vertex 4.44 -35.79 54.17
vertex 2.86 -37 54.06
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 16.74 -36.41 54.11
vertex 15.25 -35.35 54.21
vertex 4.44 -35.79 54.17
endloop
endfacet
facet normal 0 -0.1 1
outer loop
vertex 18.5 -36.9 54.07
vertex 2.86 -37 54.06
vertex 1.08 -37.62 54
endloop
endfacet
facet normal 0 -0.08 1
outer loop
vertex 18.5 -36.9 54.07
vertex 16.74 -36.41 54.11
vertex 2.86 -37 54.06
endloop
endfacet
facet normal 0 -0.1 1
outer loop
vertex 24.5 -37.93 53.97
vertex 18.5 -36.9 54.07
vertex 1.08 -37.62 54
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 24.5 -37.93 53.97
vertex 20.32 -36.75 54.08
vertex 18.5 -36.9 54.07
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 24.5 -37.93 53.97
vertex 21.98 -36 54.15
vertex 20.32 -36.75 54.08
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 24.5 -37.93 53.97
vertex 23.55 -34.37 54.3
vertex 21.98 -36 54.15
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 24.5 -37.93 53.97
vertex 24.22 -32.34 54.49
vertex 23.55 -34.37 54.3
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 24.21 -30.91 54.62
vertex 24.3 -4.07 57.09
vertex 23.5 -28.83 54.81
endloop
endfacet
facet normal 0 -0.09 1
outer loop
vertex 24.3 -4.07 57.09
vertex -24.3 -4.07 57.09
vertex 0.36 -7.46 56.77
endloop
endfacet
facet normal 0 -0.12 0.99
outer loop
vertex -24.53 -38.07 53.95
vertex 24.5 -37.93 53.97
vertex -0.78 -37.67 54
endloop
endfacet
facet normal 0 -0.03 1
outer loop
vertex -0.78 -37.67 54
vertex 24.5 -37.93 53.97
vertex 1.08 -37.62 54
endloop
endfacet
facet normal 0 -0.1 1
outer loop
vertex -24.53 -38.07 53.95
vertex -0.78 -37.67 54
vertex -18.38 -36.88 54.07
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20.66 -34.51 49.3
vertex 20.8 -36.6 49.3
vertex 22.38 -35.69 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20.66 -34.51 49.3
vertex 22.38 -35.69 49.3
vertex 21.54 -33.78 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21.54 -33.78 49.3
vertex 22.38 -35.69 49.3
vertex 23.56 -34.29 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22.21 -32.5 49.3
vertex 21.54 -33.78 49.3
vertex 23.56 -34.29 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19.58 -34.91 49.3
vertex 20.8 -36.6 49.3
vertex 20.66 -34.51 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19.58 -34.91 49.3
vertex 19 -36.92 49.3
vertex 20.8 -36.6 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22.21 -32.5 49.3
vertex 23.56 -34.29 49.3
vertex 24.18 -32.59 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.07 -34.85 49.3
vertex 17.2 -36.6 49.3
vertex 19 -36.92 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.07 -34.85 49.3
vertex 19 -36.92 49.3
vertex 19.58 -34.91 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22.27 -31.12 49.3
vertex 22.21 -32.5 49.3
vertex 24.18 -32.59 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22.27 -31.12 49.3
vertex 24.18 -32.59 49.3
vertex 24.14 -30.34 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21.87 -29.99 49.3
vertex 22.27 -31.12 49.3
vertex 24.14 -30.34 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15.61 -35.69 49.3
vertex 17.2 -36.6 49.3
vertex 18.07 -34.85 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.84 -34.16 49.3
vertex 15.61 -35.69 49.3
vertex 18.07 -34.85 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21.87 -29.99 49.3
vertex 24.14 -30.34 49.3
vertex 22.74 -27.89 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22.74 -27.89 49.3
vertex 20.9 -28.92 49.3
vertex 21.87 -29.99 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14.44 -34.28 49.3
vertex 15.61 -35.69 49.3
vertex 16.84 -34.16 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14.44 -34.28 49.3
vertex 16.84 -34.16 49.3
vertex 16.14 -33.31 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14.44 -34.28 49.3
vertex 16.14 -33.31 49.3
vertex 15.75 -32.28 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20.77 -26.69 49.3
vertex 20.9 -28.92 49.3
vertex 22.74 -27.89 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.81 -32.57 49.3
vertex 14.44 -34.28 49.3
vertex 15.75 -32.28 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20.77 -26.69 49.3
vertex 19.62 -28.4 49.3
vertex 20.9 -28.92 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.81 -32.57 49.3
vertex 15.75 -32.28 49.3
vertex 15.73 -31.08 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.99 -26.38 49.3
vertex 19.62 -28.4 49.3
vertex 20.77 -26.69 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.81 -30.74 49.3
vertex 13.81 -32.57 49.3
vertex 15.73 -31.08 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.99 -26.38 49.3
vertex 18.13 -28.43 49.3
vertex 19.62 -28.4 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.81 -30.74 49.3
vertex 15.73 -31.08 49.3
vertex 16.13 -30 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17.19 -26.7 49.3
vertex 18.13 -28.43 49.3
vertex 18.99 -26.38 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14.43 -29.02 49.3
vertex 13.81 -30.74 49.3
vertex 16.13 -30 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14.43 -29.02 49.3
vertex 16.13 -30 49.3
vertex 16.83 -29.15 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15.61 -27.62 49.3
vertex 16.83 -29.15 49.3
vertex 18.13 -28.43 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15.61 -27.62 49.3
vertex 18.13 -28.43 49.3
vertex 17.19 -26.7 49.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15.61 -27.62 49.3
vertex 14.43 -29.02 49.3
vertex 16.83 -29.15 49.3
endloop
endfacet
facet normal -0.7 -0.72 -0.03
outer loop
vertex 21.84 -27.22 54.96
vertex 22.74 -27.89 49.3
vertex 23.5 -28.83 54.81
endloop
endfacet
facet normal -0.52 -0.85 0.02
outer loop
vertex 21.84 -27.22 54.96
vertex 20.77 -26.69 49.3
vertex 22.74 -27.89 49.3
endloop
endfacet
facet normal -0.4 -0.92 -0.01
outer loop
vertex 20.27 -26.54 55.02
vertex 20.77 -26.69 49.3
vertex 21.84 -27.22 54.96
endloop
endfacet
facet normal -0.17 -0.99 0.01
outer loop
vertex 20.27 -26.54 55.02
vertex 18.99 -26.38 49.3
vertex 20.77 -26.69 49.3
endloop
endfacet
facet normal -0.05 -1 -0.02
outer loop
vertex 18.06 -26.43 55.03
vertex 18.99 -26.38 49.3
vertex 20.27 -26.54 55.02
endloop
endfacet
facet normal 0.17 -0.98 0.02
outer loop
vertex 18.06 -26.43 55.03
vertex 17.19 -26.7 49.3
vertex 18.99 -26.38 49.3
endloop
endfacet
facet normal 0.5 -0.86 0.01
outer loop
vertex 15.98 -27.33 54.95
vertex 15.61 -27.62 49.3
vertex 17.19 -26.7 49.3
endloop
endfacet
facet normal 0.4 -0.92 -0.02
outer loop
vertex 15.98 -27.33 54.95
vertex 17.19 -26.7 49.3
vertex 18.06 -26.43 55.03
endloop
endfacet
facet normal 0.76 -0.64 0.01
outer loop
vertex 14.69 -28.62 54.83
vertex 14.43 -29.02 49.3
vertex 15.61 -27.62 49.3
endloop
endfacet
facet normal 0.71 -0.71 -0.01
outer loop
vertex 14.69 -28.62 54.83
vertex 15.61 -27.62 49.3
vertex 15.98 -27.33 54.95
endloop
endfacet
facet normal 0.94 -0.34 0.01
outer loop
vertex 13.92 -30.27 54.68
vertex 13.81 -30.74 49.3
vertex 14.43 -29.02 49.3
endloop
endfacet
facet normal 0.91 -0.42 -0.01
outer loop
vertex 13.92 -30.27 54.68
vertex 14.43 -29.02 49.3
vertex 14.69 -28.62 54.83
endloop
endfacet
facet normal 1 0 0.01
outer loop
vertex 13.75 -32.08 54.51
vertex 13.81 -32.57 49.3
vertex 13.81 -30.74 49.3
endloop
endfacet
facet normal 1 -0.09 -0.01
outer loop
vertex 13.75 -32.08 54.51
vertex 13.81 -30.74 49.3
vertex 13.92 -30.27 54.68
endloop
endfacet
facet normal 0.94 0.35 0.01
outer loop
vertex 14.21 -33.85 54.35
vertex 14.44 -34.28 49.3
vertex 13.81 -32.57 49.3
endloop
endfacet
facet normal 0.97 0.25 -0.01
outer loop
vertex 14.21 -33.85 54.35
vertex 13.81 -32.57 49.3
vertex 13.75 -32.08 54.51
endloop
endfacet
facet normal 0.77 0.64 0.01
outer loop
vertex 15.25 -35.35 54.21
vertex 15.61 -35.69 49.3
vertex 14.44 -34.28 49.3
endloop
endfacet
facet normal 0.82 0.57 -0.01
outer loop
vertex 15.25 -35.35 54.21
vertex 14.44 -34.28 49.3
vertex 14.21 -33.85 54.35
endloop
endfacet
facet normal 0.5 0.87 0.01
outer loop
vertex 16.74 -36.41 54.11
vertex 17.2 -36.6 49.3
vertex 15.61 -35.69 49.3
endloop
endfacet
facet normal 0.58 0.82 -0.01
outer loop
vertex 16.74 -36.41 54.11
vertex 15.61 -35.69 49.3
vertex 15.25 -35.35 54.21
endloop
endfacet
facet normal 0.18 0.98 0.01
outer loop
vertex 18.5 -36.9 54.07
vertex 19 -36.92 49.3
vertex 17.2 -36.6 49.3
endloop
endfacet
facet normal 0.27 0.96 -0.01
outer loop
vertex 18.5 -36.9 54.07
vertex 17.2 -36.6 49.3
vertex 16.74 -36.41 54.11
endloop
endfacet
facet normal -0.18 0.98 0.01
outer loop
vertex 20.32 -36.75 54.08
vertex 20.8 -36.6 49.3
vertex 19 -36.92 49.3
endloop
endfacet
facet normal -0.08 1 -0.01
outer loop
vertex 20.32 -36.75 54.08
vertex 19 -36.92 49.3
vertex 18.5 -36.9 54.07
endloop
endfacet
facet normal -0.5 0.87 0.01
outer loop
vertex 21.98 -36 54.15
vertex 22.38 -35.69 49.3
vertex 20.8 -36.6 49.3
endloop
endfacet
facet normal -0.41 0.91 -0.01
outer loop
vertex 21.98 -36 54.15
vertex 20.8 -36.6 49.3
vertex 20.32 -36.75 54.08
endloop
endfacet
facet normal -0.76 0.64 0.01
outer loop
vertex 23.55 -34.37 54.3
vertex 23.56 -34.29 49.3
vertex 22.38 -35.69 49.3
endloop
endfacet
facet normal -0.72 0.69 -0.01
outer loop
vertex 23.55 -34.37 54.3
vertex 22.38 -35.69 49.3
vertex 21.98 -36 54.15
endloop
endfacet
facet normal -0.94 0.34 0
outer loop
vertex 23.55 -34.37 54.3
vertex 24.18 -32.59 49.3
vertex 23.56 -34.29 49.3
endloop
endfacet
facet normal -0.95 0.31 -0.01
outer loop
vertex 24.22 -32.34 54.49
vertex 24.18 -32.59 49.3
vertex 23.55 -34.37 54.3
endloop
endfacet
facet normal -1 -0.02 0.01
outer loop
vertex 24.22 -32.34 54.49
vertex 24.14 -30.34 49.3
vertex 24.18 -32.59 49.3
endloop
endfacet
facet normal -1 -0.01 0.01
outer loop
vertex 24.21 -30.91 54.62
vertex 24.14 -30.34 49.3
vertex 24.22 -32.34 54.49
endloop
endfacet
facet normal -0.95 -0.32 -0.02
outer loop
vertex 23.5 -28.83 54.81
vertex 24.14 -30.34 49.3
vertex 24.21 -30.91 54.62
endloop
endfacet
facet normal -0.87 -0.5 0.04
outer loop
vertex 23.5 -28.83 54.81
vertex 22.74 -27.89 49.3
vertex 24.14 -30.34 49.3
endloop
endfacet
facet normal -0.65 -0.76 0.01
outer loop
vertex 20.9 -28.92 49.3
vertex 20.4 -28.62 33.3
vertex 21.72 -29.74 33.3
endloop
endfacet
facet normal -0.74 -0.67 0
outer loop
vertex 20.9 -28.92 49.3
vertex 21.72 -29.74 33.3
vertex 21.87 -29.99 49.3
endloop
endfacet
facet normal -0.38 -0.93 -0.01
outer loop
vertex 19.62 -28.4 49.3
vertex 20.4 -28.62 33.3
vertex 20.9 -28.92 49.3
endloop
endfacet
facet normal -0.16 -0.99 0.01
outer loop
vertex 19.62 -28.4 49.3
vertex 18.63 -28.34 33.3
vertex 20.4 -28.62 33.3
endloop
endfacet
facet normal 0.02 -1 0
outer loop
vertex 18.13 -28.43 49.3
vertex 18.63 -28.34 33.3
vertex 19.62 -28.4 49.3
endloop
endfacet
facet normal 0.33 -0.94 0.01
outer loop
vertex 18.13 -28.43 49.3
vertex 17.29 -28.81 33.3
vertex 18.63 -28.34 33.3
endloop
endfacet
facet normal 0.48 -0.87 0
outer loop
vertex 16.83 -29.15 49.3
vertex 17.29 -28.81 33.3
vertex 18.13 -28.43 49.3
endloop
endfacet
facet normal 0.66 -0.75 0
outer loop
vertex 16.83 -29.15 49.3
vertex 16.43 -29.57 33.3
vertex 17.29 -28.81 33.3
endloop
endfacet
facet normal 0.77 -0.64 0
outer loop
vertex 16.13 -30 49.3
vertex 16.43 -29.57 33.3
vertex 16.83 -29.15 49.3
endloop
endfacet
facet normal 0.89 -0.46 0
outer loop
vertex 16.13 -30 49.3
vertex 15.79 -30.8 33.3
vertex 16.43 -29.57 33.3
endloop
endfacet
facet normal 0.94 -0.35 0
outer loop
vertex 15.73 -31.08 49.3
vertex 15.79 -30.8 33.3
vertex 16.13 -30 49.3
endloop
endfacet
facet normal 1 -0.01 0
outer loop
vertex 15.73 -31.08 49.3
vertex 15.78 -32.52 33.3
vertex 15.79 -30.8 33.3
endloop
endfacet
facet normal 1 0.02 0
outer loop
vertex 15.75 -32.28 49.3
vertex 15.78 -32.52 33.3
vertex 15.73 -31.08 49.3
endloop
endfacet
facet normal 0.94 0.35 0
outer loop
vertex 16.14 -33.31 49.3
vertex 15.78 -32.52 33.3
vertex 15.75 -32.28 49.3
endloop
endfacet
facet normal 0.87 0.48 0
outer loop
vertex 16.14 -33.31 49.3
vertex 16.5 -33.82 33.3
vertex 15.78 -32.52 33.3
endloop
endfacet
facet normal 0.77 0.64 0
outer loop
vertex 16.84 -34.16 49.3
vertex 16.5 -33.82 33.3
vertex 16.14 -33.31 49.3
endloop
endfacet
facet normal 0.64 0.77 0
outer loop
vertex 16.84 -34.16 49.3
vertex 17.35 -34.52 33.3
vertex 16.5 -33.82 33.3
endloop
endfacet
facet normal 0.35 0.94 0
outer loop
vertex 18.07 -34.85 49.3
vertex 18.43 -34.92 33.3
vertex 17.35 -34.52 33.3
endloop
endfacet
facet normal 0.49 0.87 0
outer loop
vertex 18.07 -34.85 49.3
vertex 17.35 -34.52 33.3
vertex 16.84 -34.16 49.3
endloop
endfacet
facet normal -0.01 1 0
outer loop
vertex 19.58 -34.91 49.3
vertex 19.58 -34.91 33.3
vertex 18.43 -34.92 33.3
endloop
endfacet
facet normal 0.04 1 0
outer loop
vertex 19.58 -34.91 49.3
vertex 18.43 -34.92 33.3
vertex 18.07 -34.85 49.3
endloop
endfacet
facet normal -0.34 0.94 0
outer loop
vertex 19.58 -34.91 49.3
vertex 20.66 -34.52 33.3
vertex 19.58 -34.91 33.3
endloop
endfacet
facet normal -0.35 0.94 0
outer loop
vertex 20.66 -34.51 49.3
vertex 20.66 -34.52 33.3
vertex 19.58 -34.91 49.3
endloop
endfacet
facet normal -0.68 0.73 0
outer loop
vertex 21.54 -33.78 49.3
vertex 21.77 -33.49 33.3
vertex 20.66 -34.52 33.3
endloop
endfacet
facet normal -0.64 0.77 0
outer loop
vertex 21.54 -33.78 49.3
vertex 20.66 -34.52 33.3
vertex 20.66 -34.51 49.3
endloop
endfacet
facet normal -0.89 0.46 0
outer loop
vertex 22.21 -32.5 49.3
vertex 21.77 -33.49 33.3
vertex 21.54 -33.78 49.3
endloop
endfacet
facet normal -0.94 0.35 0
outer loop
vertex 22.21 -32.5 49.3
vertex 22.27 -32.17 33.3
vertex 21.77 -33.49 33.3
endloop
endfacet
facet normal -1 0.04 0
outer loop
vertex 22.27 -31.12 49.3
vertex 22.27 -32.17 33.3
vertex 22.21 -32.5 49.3
endloop
endfacet
facet normal -1 -0.02 0
outer loop
vertex 22.27 -31.12 49.3
vertex 22.25 -31.02 33.3
vertex 22.27 -32.17 33.3
endloop
endfacet
facet normal -0.94 -0.33 0
outer loop
vertex 21.87 -29.99 49.3
vertex 22.25 -31.02 33.3
vertex 22.27 -31.12 49.3
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex 21.87 -29.99 49.3
vertex 21.72 -29.74 33.3
vertex 22.25 -31.02 33.3
endloop
endfacet
facet normal -0.75 -0.66 0
outer loop
vertex 20.45 -29.57 31.8
vertex 20.63 -29.7 19.5
vertex 21.19 -30.42 31.8
endloop
endfacet
facet normal -0.4 -0.92 0
outer loop
vertex 20.45 -29.57 31.8
vertex 19.43 -29.18 19.5
vertex 20.63 -29.7 19.5
endloop
endfacet
facet normal -0.33 -0.94 0
outer loop
vertex 19.21 -29.14 31.8
vertex 19.43 -29.18 19.5
vertex 20.45 -29.57 31.8
endloop
endfacet
facet normal 0.04 -1 0
outer loop
vertex 19.21 -29.14 31.8
vertex 18.29 -29.23 19.5
vertex 19.43 -29.18 19.5
endloop
endfacet
facet normal 0.17 -0.99 -0.01
outer loop
vertex 17.93 -29.36 31.8
vertex 18.29 -29.23 19.5
vertex 19.21 -29.14 31.8
endloop
endfacet
facet normal 0.55 -0.84 0.01
outer loop
vertex 17.93 -29.36 31.8
vertex 17.01 -30.07 19.5
vertex 18.29 -29.23 19.5
endloop
endfacet
facet normal 0.65 -0.76 0
outer loop
vertex 16.93 -30.21 31.8
vertex 17.01 -30.07 19.5
vertex 17.93 -29.36 31.8
endloop
endfacet
facet normal 0.94 -0.35 0
outer loop
vertex 16.45 -31.59 31.8
vertex 16.48 -31.49 19.5
vertex 17.01 -30.07 19.5
endloop
endfacet
facet normal 0.94 -0.33 0
outer loop
vertex 16.45 -31.59 31.8
vertex 17.01 -30.07 19.5
vertex 16.93 -30.21 31.8
endloop
endfacet
facet normal 0.97 0.23 0
outer loop
vertex 16.45 -31.59 31.8
vertex 16.83 -32.98 19.5
vertex 16.48 -31.49 19.5
endloop
endfacet
facet normal 0.96 0.27 0
outer loop
vertex 16.81 -32.88 31.8
vertex 16.83 -32.98 19.5
vertex 16.45 -31.59 31.8
endloop
endfacet
facet normal 0.74 0.68 0
outer loop
vertex 17.68 -33.83 31.8
vertex 16.83 -32.98 19.5
vertex 16.81 -32.88 31.8
endloop
endfacet
facet normal 0.65 0.76 0.01
outer loop
vertex 17.68 -33.83 31.8
vertex 17.99 -33.96 19.5
vertex 16.83 -32.98 19.5
endloop
endfacet
facet normal 0.16 0.99 0
outer loop
vertex 19.23 -34.17 31.8
vertex 19.23 -34.16 19.5
vertex 17.99 -33.96 19.5
endloop
endfacet
facet normal 0.21 0.98 0
outer loop
vertex 19.23 -34.17 31.8
vertex 17.99 -33.96 19.5
vertex 17.68 -33.83 31.8
endloop
endfacet
facet normal -0.31 0.95 0
outer loop
vertex 19.23 -34.17 31.8
vertex 20.26 -33.82 19.5
vertex 19.23 -34.16 19.5
endloop
endfacet
facet normal -0.35 0.94 0
outer loop
vertex 20.45 -33.71 31.8
vertex 20.26 -33.82 19.5
vertex 19.23 -34.17 31.8
endloop
endfacet
facet normal -0.68 0.74 0
outer loop
vertex 20.45 -33.71 31.8
vertex 21.1 -33.05 19.5
vertex 20.26 -33.82 19.5
endloop
endfacet
facet normal -0.76 0.65 -0.01
outer loop
vertex 21.3 -32.71 31.8
vertex 21.1 -33.05 19.5
vertex 20.45 -33.71 31.8
endloop
endfacet
facet normal -0.95 0.32 0.01
outer loop
vertex 21.3 -32.71 31.8
vertex 21.52 -31.81 19.5
vertex 21.1 -33.05 19.5
endloop
endfacet
facet normal -0.99 0.16 -0.01
outer loop
vertex 21.51 -31.42 31.8
vertex 21.52 -31.81 19.5
vertex 21.3 -32.71 31.8
endloop
endfacet
facet normal -0.99 -0.17 0
outer loop
vertex 21.51 -31.42 31.8
vertex 21.34 -30.75 19.5
vertex 21.52 -31.81 19.5
endloop
endfacet
facet normal -0.95 -0.3 0
outer loop
vertex 21.19 -30.42 31.8
vertex 21.34 -30.75 19.5
vertex 21.51 -31.42 31.8
endloop
endfacet
facet normal -0.83 -0.56 0
outer loop
vertex 21.19 -30.42 31.8
vertex 20.63 -29.7 19.5
vertex 21.34 -30.75 19.5
endloop
endfacet
facet normal 0 -0.01 -1
outer loop
vertex 26.46 -38.09 1.23
vertex 20.36 -37.39 1.2
vertex 21.7 -36.92 1.2
endloop
endfacet
facet normal 0 -0.01 -1
outer loop
vertex 26.46 -38.09 1.23
vertex 21.7 -36.92 1.2
vertex 23.3 -35.72 1.2
endloop
endfacet
facet normal 0.01 0 -1
outer loop
vertex 24.4 -34.07 1.2
vertex 26.46 -38.09 1.23
vertex 23.3 -35.72 1.2
endloop
endfacet
facet normal 0.01 0 -1
outer loop
vertex 24.9 -32.14 1.2
vertex 26.46 -38.09 1.23
vertex 24.4 -34.07 1.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26 -27.18 1.2
vertex 24.73 -30.16 1.2
vertex 24.17 -28.8 1.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26 -27.18 1.2
vertex 24.9 -32.14 1.2
vertex 24.73 -30.16 1.2
endloop
endfacet
facet normal 0.01 0 -1
outer loop
vertex 26 -27.18 1.2
vertex 26.46 -38.09 1.23
vertex 24.9 -32.14 1.2
endloop
endfacet
facet normal 0.05 0 -1
outer loop
vertex 26.01 12 1.18
vertex 26.46 -38.09 1.23
vertex 26 -27.18 1.2
endloop
endfacet
facet normal 0 -1 -0.03
outer loop
vertex 26.22 -42.9 6.78
vertex -26.22 -42.88 7.01
vertex -26.71 -42.85 6.1
endloop
endfacet
facet normal 0 -1 -0.09
outer loop
vertex 25.94 -42.79 5.61
vertex 26.22 -42.9 6.78
vertex -26.71 -42.85 6.1
endloop
endfacet
facet normal 0 -0.98 -0.19
outer loop
vertex 25.94 -42.79 5.61
vertex -26.71 -42.85 6.1
vertex -25.96 -42.68 5.2
endloop
endfacet
facet normal 0 -0.93 -0.37
outer loop
vertex 25.98 -42.35 4.29
vertex -25.96 -42.68 5.2
vertex -26.05 -42.23 4.06
endloop
endfacet
facet normal 0 -0.95 -0.32
outer loop
vertex 25.98 -42.35 4.29
vertex 25.94 -42.79 5.61
vertex -25.96 -42.68 5.2
endloop
endfacet
facet normal 0 -0.8 -0.6
outer loop
vertex 26 -41.48 3
vertex -26.05 -42.23 4.06
vertex -26 -41.31 2.82
endloop
endfacet
facet normal 0 -0.83 -0.56
outer loop
vertex 26 -41.48 3
vertex 25.98 -42.35 4.29
vertex -26.05 -42.23 4.06
endloop
endfacet
facet normal 0 -0.6 -0.8
outer loop
vertex 26.01 -40.29 2.01
vertex -26 -41.31 2.82
vertex -26.03 -40.07 1.88
endloop
endfacet
facet normal 0 -0.64 -0.77
outer loop
vertex 26.01 -40.29 2.01
vertex 26 -41.48 3
vertex -26 -41.31 2.82
endloop
endfacet
facet normal 0 -0.36 -0.93
outer loop
vertex 26.02 -39.18 1.5
vertex -26.03 -40.07 1.88
vertex -26.87 -38.62 1.33
endloop
endfacet
facet normal 0 -0.42 -0.91
outer loop
vertex 26.02 -39.18 1.5
vertex 26.01 -40.29 2.01
vertex -26.03 -40.07 1.88
endloop
endfacet
facet normal 0 -0.01 -1
outer loop
vertex -20.79 -37.29 1.2
vertex -19 -37.56 1.2
vertex -26.39 -37.99 1.22
endloop
endfacet
facet normal 0 -0.04 -1
outer loop
vertex -1.83 -37.6 1.2
vertex -26.39 -37.99 1.22
vertex -19 -37.56 1.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.83 -37.6 1.2
vertex -19 -37.56 1.2
vertex -17.27 -37.31 1.2
endloop
endfacet
facet normal 0 -0.17 -0.99
outer loop
vertex 26.46 -38.09 1.23
vertex -26.87 -38.62 1.33
vertex -26.39 -37.99 1.22
endloop
endfacet
facet normal 0 -0.24 -0.97
outer loop
vertex 26.46 -38.09 1.23
vertex 26.02 -39.18 1.5
vertex -26.87 -38.62 1.33
endloop
endfacet
facet normal 0 -0.06 -1
outer loop
vertex 26.46 -38.09 1.23
vertex -26.39 -37.99 1.22
vertex -1.83 -37.6 1.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 19 -37.56 1.2
vertex -1.83 -37.6 1.2
vertex 3.95 -37.39 1.2
endloop
endfacet
facet normal 0 -0.06 -1
outer loop
vertex 19 -37.56 1.2
vertex 26.46 -38.09 1.23
vertex -1.83 -37.6 1.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 17.27 -37.31 1.2
vertex 19 -37.56 1.2
vertex 3.95 -37.39 1.2
endloop
endfacet
facet normal 0 -0.02 -1
outer loop
vertex 26.46 -38.09 1.23
vertex 19 -37.56 1.2
vertex 20.36 -37.39 1.2
endloop
endfacet
facet normal 0.63 -0.77 -0.07
outer loop
vertex 24.17 -28.8 1.2
vertex 24.16 -28.7 0
vertex 26 -27.19 0
endloop
endfacet
facet normal 0.66 -0.75 0.01
outer loop
vertex 26 -27.18 1.2
vertex 24.17 -28.8 1.2
vertex 26 -27.19 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.26 -33.82 19.5
vertex 23.56 -35.42 19.5
vertex 22.01 -36.75 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.26 -33.82 19.5
vertex 21.1 -33.05 19.5
vertex 23.56 -35.42 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21.1 -33.05 19.5
vertex 24.57 -33.65 19.5
vertex 23.56 -35.42 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 19.23 -34.16 19.5
vertex 20.26 -33.82 19.5
vertex 22.01 -36.75 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 19.23 -34.16 19.5
vertex 22.01 -36.75 19.5
vertex 20.1 -37.47 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21.52 -31.81 19.5
vertex 24.57 -33.65 19.5
vertex 21.1 -33.05 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21.52 -31.81 19.5
vertex 24.92 -31.64 19.5
vertex 24.57 -33.65 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 19.23 -34.16 19.5
vertex 20.1 -37.47 19.5
vertex 18.5 -37.53 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 17.99 -33.96 19.5
vertex 18.5 -37.53 19.5
vertex 16.96 -37.21 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 17.99 -33.96 19.5
vertex 19.23 -34.16 19.5
vertex 18.5 -37.53 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21.34 -30.75 19.5
vertex 24.92 -31.64 19.5
vertex 21.52 -31.81 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21.34 -30.75 19.5
vertex 24.57 -29.63 19.5
vertex 24.92 -31.64 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 17.99 -33.96 19.5
vertex 16.96 -37.21 19.5
vertex 15.21 -36.2 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.63 -29.7 19.5
vertex 23.83 -28.26 19.5
vertex 24.57 -29.63 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.63 -29.7 19.5
vertex 24.57 -29.63 19.5
vertex 21.34 -30.75 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 16.83 -32.98 19.5
vertex 17.99 -33.96 19.5
vertex 15.21 -36.2 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22.73 -27.05 19.5
vertex 23.83 -28.26 19.5
vertex 20.63 -29.7 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.9 -34.65 19.5
vertex 16.83 -32.98 19.5
vertex 15.21 -36.2 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.93 -26.05 19.5
vertex 22.73 -27.05 19.5
vertex 20.63 -29.7 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.18 -32.75 19.5
vertex 16.83 -32.98 19.5
vertex 13.9 -34.65 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.93 -26.05 19.5
vertex 20.63 -29.7 19.5
vertex 19.43 -29.18 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.18 -32.75 19.5
vertex 16.48 -31.49 19.5
vertex 16.83 -32.98 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.91 -25.73 19.5
vertex 20.93 -26.05 19.5
vertex 19.43 -29.18 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.16 -30.7 19.5
vertex 16.48 -31.49 19.5
vertex 13.18 -32.75 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.91 -25.73 19.5
vertex 19.43 -29.18 19.5
vertex 18.29 -29.23 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 16.89 -26.12 19.5
vertex 18.91 -25.73 19.5
vertex 18.29 -29.23 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.83 -28.76 19.5
vertex 16.48 -31.49 19.5
vertex 13.16 -30.7 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.83 -28.76 19.5
vertex 17.01 -30.07 19.5
vertex 16.48 -31.49 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.13 -27.17 19.5
vertex 16.89 -26.12 19.5
vertex 18.29 -29.23 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.13 -27.17 19.5
vertex 18.29 -29.23 19.5
vertex 17.01 -30.07 19.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.13 -27.17 19.5
vertex 17.01 -30.07 19.5
vertex 13.83 -28.76 19.5
endloop
endfacet
facet normal -0.76 -0.64 0
outer loop
vertex 23.83 -28.26 19.5
vertex 22.88 -27.18 0
vertex 24.16 -28.7 0
endloop
endfacet
facet normal -0.74 -0.67 0
outer loop
vertex 22.73 -27.05 19.5
vertex 22.88 -27.18 0
vertex 23.83 -28.26 19.5
endloop
endfacet
facet normal -0.51 -0.86 0
outer loop
vertex 22.73 -27.05 19.5
vertex 21.13 -26.13 0
vertex 22.88 -27.18 0
endloop
endfacet
facet normal -0.49 -0.87 0
outer loop
vertex 20.93 -26.05 19.5
vertex 21.13 -26.13 0
vertex 22.73 -27.05 19.5
endloop
endfacet
facet normal -0.2 -0.98 0
outer loop
vertex 20.93 -26.05 19.5
vertex 19.14 -25.73 0
vertex 21.13 -26.13 0
endloop
endfacet
facet normal -0.16 -0.99 0
outer loop
vertex 18.91 -25.73 19.5
vertex 19.14 -25.73 0
vertex 20.93 -26.05 19.5
endloop
endfacet
facet normal 0.15 -0.99 0
outer loop
vertex 18.91 -25.73 19.5
vertex 17.12 -26.04 0
vertex 19.14 -25.73 0
endloop
endfacet
facet normal 0.19 -0.98 0
outer loop
vertex 16.89 -26.12 19.5
vertex 17.12 -26.04 0
vertex 18.91 -25.73 19.5
endloop
endfacet
facet normal 0.47 -0.88 0
outer loop
vertex 16.89 -26.12 19.5
vertex 15.33 -27 0
vertex 17.12 -26.04 0
endloop
endfacet
facet normal 0.51 -0.86 0
outer loop
vertex 15.13 -27.17 19.5
vertex 15.33 -27 0
vertex 16.89 -26.12 19.5
endloop
endfacet
facet normal 0.75 -0.67 0
outer loop
vertex 15.13 -27.17 19.5
vertex 13.97 -28.52 0
vertex 15.33 -27 0
endloop
endfacet
facet normal 0.77 -0.63 0
outer loop
vertex 13.83 -28.76 19.5
vertex 13.97 -28.52 0
vertex 15.13 -27.17 19.5
endloop
endfacet
facet normal 0.93 -0.37 0
outer loop
vertex 13.83 -28.76 19.5
vertex 13.21 -30.41 0
vertex 13.97 -28.52 0
endloop
endfacet
facet normal 0.95 -0.33 0
outer loop
vertex 13.16 -30.7 19.5
vertex 13.21 -30.41 0
vertex 13.83 -28.76 19.5
endloop
endfacet
facet normal 1 -0.04 0
outer loop
vertex 13.16 -30.7 19.5
vertex 13.13 -32.45 0
vertex 13.21 -30.41 0
endloop
endfacet
facet normal 1 0.01 0
outer loop
vertex 13.18 -32.75 19.5
vertex 13.13 -32.45 0
vertex 13.16 -30.7 19.5
endloop
endfacet
facet normal 0.88 0.47 0.02
outer loop
vertex 14.08 -34.95 1.2
vertex 14.06 -34.87 0
vertex 13.58 -33.98 0
endloop
endfacet
facet normal 0.96 0.28 0
outer loop
vertex 13.18 -32.75 19.5
vertex 13.58 -33.98 0
vertex 13.13 -32.45 0
endloop
endfacet
facet normal 0.94 0.35 0
outer loop
vertex 13.9 -34.65 19.5
vertex 13.58 -33.98 0
vertex 13.18 -32.75 19.5
endloop
endfacet
facet normal 0.89 0.46 0
outer loop
vertex 13.9 -34.65 19.5
vertex 14.08 -34.95 1.2
vertex 13.58 -33.98 0
endloop
endfacet
facet normal 0.71 0.7 0
outer loop
vertex 15.21 -36.2 19.5
vertex 15.6 -36.5 1.2
vertex 14.08 -34.95 1.2
endloop
endfacet
facet normal 0.76 0.65 0
outer loop
vertex 15.21 -36.2 19.5
vertex 14.08 -34.95 1.2
vertex 13.9 -34.65 19.5
endloop
endfacet
facet normal 0.44 0.9 0
outer loop
vertex 16.96 -37.21 19.5
vertex 17.27 -37.31 1.2
vertex 15.6 -36.5 1.2
endloop
endfacet
facet normal 0.5 0.87 0
outer loop
vertex 16.96 -37.21 19.5
vertex 15.6 -36.5 1.2
vertex 15.21 -36.2 19.5
endloop
endfacet
facet normal 0.14 0.99 0
outer loop
vertex 18.5 -37.53 19.5
vertex 19 -37.56 1.2
vertex 17.27 -37.31 1.2
endloop
endfacet
facet normal 0.2 0.98 0
outer loop
vertex 18.5 -37.53 19.5
vertex 17.27 -37.31 1.2
vertex 16.96 -37.21 19.5
endloop
endfacet
facet normal -0.12 0.99 0
outer loop
vertex 20.1 -37.47 19.5
vertex 20.36 -37.39 1.2
vertex 19 -37.56 1.2
endloop
endfacet
facet normal -0.04 1 0
outer loop
vertex 20.1 -37.47 19.5
vertex 19 -37.56 1.2
vertex 18.5 -37.53 19.5
endloop
endfacet
facet normal -0.33 0.94 0
outer loop
vertex 20.1 -37.47 19.5
vertex 21.7 -36.92 1.2
vertex 20.36 -37.39 1.2
endloop
endfacet
facet normal -0.35 0.94 0
outer loop
vertex 22.01 -36.75 19.5
vertex 21.7 -36.92 1.2
vertex 20.1 -37.47 19.5
endloop
endfacet
facet normal -0.6 0.8 0
outer loop
vertex 22.01 -36.75 19.5
vertex 23.3 -35.72 1.2
vertex 21.7 -36.92 1.2
endloop
endfacet
facet normal -0.65 0.76 0
outer loop
vertex 23.56 -35.42 19.5
vertex 23.3 -35.72 1.2
vertex 22.01 -36.75 19.5
endloop
endfacet
facet normal -0.83 0.55 0
outer loop
vertex 23.56 -35.42 19.5
vertex 24.4 -34.07 1.2
vertex 23.3 -35.72 1.2
endloop
endfacet
facet normal -0.87 0.5 0
outer loop
vertex 24.57 -33.65 19.5
vertex 24.4 -34.07 1.2
vertex 23.56 -35.42 19.5
endloop
endfacet
facet normal -0.97 0.25 0
outer loop
vertex 24.57 -33.65 19.5
vertex 24.9 -32.14 1.2
vertex 24.4 -34.07 1.2
endloop
endfacet
facet normal -0.99 0.17 0
outer loop
vertex 24.92 -31.64 19.5
vertex 24.9 -32.14 1.2
vertex 24.57 -33.65 19.5
endloop
endfacet
facet normal -1 -0.09 0
outer loop
vertex 24.92 -31.64 19.5
vertex 24.73 -30.16 1.2
vertex 24.9 -32.14 1.2
endloop
endfacet
facet normal -0.99 -0.17 0
outer loop
vertex 24.57 -29.63 19.5
vertex 24.73 -30.16 1.2
vertex 24.92 -31.64 19.5
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex 24.57 -29.63 19.5
vertex 24.17 -28.8 1.2
vertex 24.73 -30.16 1.2
endloop
endfacet
facet normal -0.97 -0.23 -0.01
outer loop
vertex 23.83 -28.26 19.5
vertex 24.16 -28.7 0
vertex 24.17 -28.8 1.2
endloop
endfacet
facet normal -0.88 -0.48 0
outer loop
vertex 23.83 -28.26 19.5
vertex 24.17 -28.8 1.2
vertex 24.57 -29.63 19.5
endloop
endfacet
facet normal -0.61 -0.79 0.01
outer loop
vertex 1.93 -8.36 56.69
vertex 0.96 -7.67 50.35
vertex 2.04 -8.5 50.44
endloop
endfacet
facet normal -0.5 -0.87 -0.02
outer loop
vertex 0.36 -7.46 56.77
vertex 0.96 -7.67 50.35
vertex 1.93 -8.36 56.69
endloop
endfacet
facet normal -0.11 -0.99 0.02
outer loop
vertex 0.36 -7.46 56.77
vertex -0.52 -7.51 50.32
vertex 0.96 -7.67 50.35
endloop
endfacet
facet normal 0.19 -0.98 -0.02
outer loop
vertex -1.07 -7.73 56.75
vertex -0.52 -7.51 50.32
vertex 0.36 -7.46 56.77
endloop
endfacet
facet normal 0.52 -0.85 0.02
outer loop
vertex -1.07 -7.73 56.75
vertex -1.99 -8.41 50.43
vertex -0.52 -7.51 50.32
endloop
endfacet
facet normal 0.63 -0.78 -0.01
outer loop
vertex -2.09 -8.55 56.67
vertex -1.99 -8.41 50.43
vertex -1.07 -7.73 56.75
endloop
endfacet
facet normal 0.96 -0.29 0.01
outer loop
vertex -2.09 -8.55 56.67
vertex -2.56 -10.26 50.51
vertex -1.99 -8.41 50.43
endloop
endfacet
facet normal 0.97 -0.26 0
outer loop
vertex -2.54 -10.21 56.52
vertex -2.56 -10.26 50.51
vertex -2.09 -8.55 56.67
endloop
endfacet
facet normal 0.88 0.48 0.01
outer loop
vertex -1.82 -11.78 56.38
vertex -1.62 -11.97 50.39
vertex -2.56 -10.26 50.51
endloop
endfacet
facet normal 0.91 0.42 -0.01
outer loop
vertex -1.82 -11.78 56.38
vertex -2.56 -10.26 50.51
vertex -2.54 -10.21 56.52
endloop
endfacet
facet normal 0.3 0.95 0.02
outer loop
vertex -0.26 -12.53 56.31
vertex 0.23 -12.56 50.31
vertex -1.62 -11.97 50.39
endloop
endfacet
facet normal 0.43 0.9 -0.01
outer loop
vertex -0.26 -12.53 56.31
vertex -1.62 -11.97 50.39
vertex -1.82 -11.78 56.38
endloop
endfacet
facet normal -0.24 0.97 -0.02
outer loop
vertex 1.42 -12.12 56.35
vertex 0.23 -12.56 50.31
vertex -0.26 -12.53 56.31
endloop
endfacet
facet normal -0.47 0.88 0.03
outer loop
vertex 1.42 -12.12 56.35
vertex 1.95 -11.64 50.43
vertex 0.23 -12.56 50.31
endloop
endfacet
facet normal -0.77 0.64 -0.02
outer loop
vertex 2.24 -11.13 56.44
vertex 1.95 -11.64 50.43
vertex 1.42 -12.12 56.35
endloop
endfacet
facet normal -0.94 0.35 0.02
outer loop
vertex 2.24 -11.13 56.44
vertex 2.55 -10.02 50.5
vertex 1.95 -11.64 50.43
endloop
endfacet
facet normal -0.97 0.23 -0.01
outer loop
vertex 2.54 -9.86 56.55
vertex 2.55 -10.02 50.5
vertex 2.24 -11.13 56.44
endloop
endfacet
facet normal -0.95 -0.32 0.01
outer loop
vertex 2.54 -9.86 56.55
vertex 2.04 -8.5 50.44
vertex 2.55 -10.02 50.5
endloop
endfacet
facet normal -0.93 -0.38 -0.01
outer loop
vertex 1.93 -8.36 56.69
vertex 2.04 -8.5 50.44
vertex 2.54 -9.86 56.55
endloop
endfacet
facet normal -0.73 -0.68 0.01
outer loop
vertex 1.14 36.2 8.19
vertex 0.97 36.29 0
vertex 1.81 35.39 0
endloop
endfacet
facet normal -0.15 -0.99 0
outer loop
vertex -0.3 36.51 8.16
vertex -0.41 36.5 0
vertex 0.97 36.29 0
endloop
endfacet
facet normal -0.21 -0.98 -0.01
outer loop
vertex -0.3 36.51 8.16
vertex 0.97 36.29 0
vertex 1.14 36.2 8.19
endloop
endfacet
facet normal 0.47 -0.88 -0.01
outer loop
vertex -1.53 35.85 8.23
vertex -0.41 36.5 0
vertex -0.3 36.51 8.16
endloop
endfacet
facet normal 0.53 -0.85 0
outer loop
vertex -1.53 35.85 8.23
vertex -1.59 35.77 0
vertex -0.41 36.5 0
endloop
endfacet
facet normal 0.95 -0.32 0
outer loop
vertex -2.04 34.55 8.34
vertex -2.04 34.45 0
vertex -1.59 35.77 0
endloop
endfacet
facet normal 0.93 -0.37 0
outer loop
vertex -2.04 34.55 8.34
vertex -1.59 35.77 0
vertex -1.53 35.85 8.23
endloop
endfacet
facet normal 0.95 0.31 0
outer loop
vertex -1.76 33.53 8.44
vertex -1.72 33.47 0
vertex -2.04 34.45 0
endloop
endfacet
facet normal 0.96 0.26 0
outer loop
vertex -1.76 33.53 8.44
vertex -2.04 34.45 0
vertex -2.04 34.55 8.34
endloop
endfacet
facet normal 0.72 0.7 0
outer loop
vertex -1.09 32.78 8.51
vertex -0.99 32.72 0
vertex -1.72 33.47 0
endloop
endfacet
facet normal 0.75 0.67 0
outer loop
vertex -1.09 32.78 8.51
vertex -1.72 33.47 0
vertex -1.76 33.53 8.44
endloop
endfacet
facet normal 0.16 0.99 0.01
outer loop
vertex 0.2 32.48 8.54
vertex 0.36 32.5 0
vertex -0.99 32.72 0
endloop
endfacet
facet normal 0.23 0.97 0
outer loop
vertex 0.2 32.48 8.54
vertex -0.99 32.72 0
vertex -1.09 32.78 8.51
endloop
endfacet
facet normal -0.49 0.87 0.01
outer loop
vertex 1.39 33.02 8.49
vertex 1.54 33.17 0
vertex 0.36 32.5 0
endloop
endfacet
facet normal -0.41 0.91 -0.01
outer loop
vertex 1.39 33.02 8.49
vertex 0.36 32.5 0
vertex 0.2 32.48 8.54
endloop
endfacet
facet normal -0.86 0.5 -0.01
outer loop
vertex 1.95 33.98 8.4
vertex 1.54 33.17 0
vertex 1.39 33.02 8.49
endloop
endfacet
facet normal -0.92 0.39 0.01
outer loop
vertex 1.95 33.98 8.4
vertex 2.02 34.32 0
vertex 1.54 33.17 0
endloop
endfacet
facet normal -1 0.01 -0.01
outer loop
vertex 1.96 35.04 8.3
vertex 2.02 34.32 0
vertex 1.95 33.98 8.4
endloop
endfacet
facet normal -0.98 -0.19 0.01
outer loop
vertex 1.96 35.04 8.3
vertex 1.81 35.39 0
vertex 2.02 34.32 0
endloop
endfacet
facet normal -0.82 -0.58 -0.01
outer loop
vertex 1.14 36.2 8.19
vertex 1.81 35.39 0
vertex 1.96 35.04 8.3
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex -24.34 3.09 54.51
vertex -20.6 25.46 32.14
vertex -25.31 26.47 31.12
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex -20.6 2.98 54.62
vertex -20.6 25.46 32.14
vertex -24.34 3.09 54.51
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex 24.28 2.5 55.09
vertex 20.6 25.46 32.14
vertex 20.6 2.98 54.62
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex 24.28 2.5 55.09
vertex 25.32 26.42 31.17
vertex 20.6 25.46 32.14
endloop
endfacet
facet normal 0 0.71 0.7
outer loop
vertex 25.32 26.42 31.17
vertex -25.31 26.47 31.12
vertex -20.6 25.46 32.14
endloop
endfacet
facet normal 0 0.71 0.7
outer loop
vertex 25.32 26.42 31.17
vertex -20.6 25.46 32.14
vertex 20.6 25.46 32.14
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.6 24.58 31.25
vertex -20.6 25.46 32.14
vertex -20.6 2.98 54.62
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.6 24.58 31.25
vertex -20.6 2.98 54.62
vertex -20.6 2.09 53.74
endloop
endfacet
facet normal 0 -0.71 0.7
outer loop
vertex 20.6 24.58 31.25
vertex 20.6 25.46 32.14
vertex -20.6 25.46 32.14
endloop
endfacet
facet normal 0 -0.71 0.7
outer loop
vertex 20.6 24.58 31.25
vertex -20.6 25.46 32.14
vertex -20.6 24.58 31.25
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 20.6 2.98 54.62
vertex 20.6 25.46 32.14
vertex 20.6 24.58 31.25
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 20.6 2.09 53.74
vertex 20.6 2.98 54.62
vertex 20.6 24.58 31.25
endloop
endfacet
facet normal 0 0.7 -0.71
outer loop
vertex -20.6 2.09 53.74
vertex -20.6 2.98 54.62
vertex 20.6 2.98 54.62
endloop
endfacet
facet normal 0 0.7 -0.71
outer loop
vertex -20.6 2.09 53.74
vertex 20.6 2.98 54.62
vertex 20.6 2.09 53.74
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex 17.88 13.91 41.92
vertex 18.66 13.71 42.12
vertex 20.6 24.58 31.25
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex 18.75 13.07 42.76
vertex 20.6 24.58 31.25
vertex 18.66 13.71 42.12
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex 17.25 13.6 42.23
vertex 17.88 13.91 41.92
vertex 20.6 24.58 31.25
endloop
endfacet
facet normal 0.01 0.71 0.71
outer loop
vertex 20.6 2.09 53.74
vertex 18.75 13.07 42.76
vertex 17.98 12.74 43.1
endloop
endfacet
facet normal -0.01 0.71 0.71
outer loop
vertex 20.6 2.09 53.74
vertex 17.98 12.74 43.1
vertex 17.28 13.06 42.77
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex 20.6 2.09 53.74
vertex 20.6 24.58 31.25
vertex 18.75 13.07 42.76
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex -20.6 24.58 31.25
vertex 17.25 13.6 42.23
vertex 20.6 24.58 31.25
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex -17.62 13.91 41.92
vertex 17.25 13.6 42.23
vertex -20.6 24.58 31.25
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex -17.21 13.11 42.72
vertex 17.25 13.6 42.23
vertex -17.62 13.91 41.92
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex -17.21 13.11 42.72
vertex 17.28 13.06 42.77
vertex 17.25 13.6 42.23
endloop
endfacet
facet normal 0.01 0.71 0.71
outer loop
vertex -18.82 13.55 42.29
vertex -17.62 13.91 41.92
vertex -20.6 24.58 31.25
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex -20.6 2.09 53.74
vertex -17.21 13.11 42.72
vertex -18.26 12.73 43.1
endloop
endfacet
facet normal 0.01 0.71 0.71
outer loop
vertex -20.6 2.09 53.74
vertex -18.26 12.73 43.1
vertex -18.82 13.55 42.29
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex -20.6 2.09 53.74
vertex 20.6 2.09 53.74
vertex 17.28 13.06 42.77
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex -20.6 2.09 53.74
vertex 17.28 13.06 42.77
vertex -17.21 13.11 42.72
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex -20.6 2.09 53.74
vertex -18.82 13.55 42.29
vertex -20.6 24.58 31.25
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex -18.72 10.05 39.84
vertex -17.81 10.94 38.95
vertex -18.66 10.74 39.15
endloop
endfacet
facet normal -0.01 0.71 0.7
outer loop
vertex -18.72 10.05 39.84
vertex -17.12 10.37 39.53
vertex -17.81 10.94 38.95
endloop
endfacet
facet normal 0 0.7 0.71
outer loop
vertex -18.72 10.05 39.84
vertex -17.85 9.78 40.11
vertex -17.12 10.37 39.53
endloop
endfacet
facet normal -0.75 0.49 -0.44
outer loop
vertex -17.85 9.78 40.11
vertex -17.21 13.11 42.72
vertex -17.12 10.37 39.53
endloop
endfacet
facet normal -0.46 0.6 -0.66
outer loop
vertex -17.85 9.78 40.11
vertex -18.26 12.73 43.1
vertex -17.21 13.11 42.72
endloop
endfacet
facet normal 0.4 0.68 -0.61
outer loop
vertex -18.72 10.05 39.84
vertex -18.26 12.73 43.1
vertex -17.85 9.78 40.11
endloop
endfacet
facet normal 0.9 0.27 -0.35
outer loop
vertex -18.72 10.05 39.84
vertex -18.82 13.55 42.29
vertex -18.26 12.73 43.1
endloop
endfacet
facet normal 1 -0.02 0.07
outer loop
vertex -18.66 10.74 39.15
vertex -18.82 13.55 42.29
vertex -18.72 10.05 39.84
endloop
endfacet
facet normal 0.39 -0.67 0.62
outer loop
vertex -18.66 10.74 39.15
vertex -17.62 13.91 41.92
vertex -18.82 13.55 42.29
endloop
endfacet
facet normal 0.32 -0.68 0.66
outer loop
vertex -17.81 10.94 38.95
vertex -17.62 13.91 41.92
vertex -18.66 10.74 39.15
endloop
endfacet
facet normal -0.76 -0.43 0.48
outer loop
vertex -17.12 10.37 39.53
vertex -17.62 13.91 41.92
vertex -17.81 10.94 38.95
endloop
endfacet
facet normal -0.94 -0.27 0.21
outer loop
vertex -17.12 10.37 39.53
vertex -17.21 13.11 42.72
vertex -17.62 13.91 41.92
endloop
endfacet
facet normal -0.01 0.71 0.7
outer loop
vertex 17.6 9.84 40.05
vertex 18.56 9.92 39.98
vertex 18.79 10.57 39.32
endloop
endfacet
facet normal 0.02 0.71 0.71
outer loop
vertex 17.6 9.84 40.05
vertex 17.46 10.82 39.07
vertex 17.19 10.32 39.58
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex 17.6 9.84 40.05
vertex 18.21 10.92 38.97
vertex 17.46 10.82 39.07
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex 17.6 9.84 40.05
vertex 18.79 10.57 39.32
vertex 18.21 10.92 38.97
endloop
endfacet
facet normal -0.97 0.19 -0.15
outer loop
vertex 18.56 9.92 39.98
vertex 18.75 13.07 42.76
vertex 18.79 10.57 39.32
endloop
endfacet
facet normal -0.52 0.58 -0.62
outer loop
vertex 18.56 9.92 39.98
vertex 17.98 12.74 43.1
vertex 18.75 13.07 42.76
endloop
endfacet
facet normal -0.11 0.73 -0.68
outer loop
vertex 17.6 9.84 40.05
vertex 17.98 12.74 43.1
vertex 18.56 9.92 39.98
endloop
endfacet
facet normal 0.55 0.57 -0.61
outer loop
vertex 17.6 9.84 40.05
vertex 17.28 13.06 42.77
vertex 17.98 12.74 43.1
endloop
endfacet
facet normal 0.85 0.38 -0.35
outer loop
vertex 17.19 10.32 39.58
vertex 17.28 13.06 42.77
vertex 17.6 9.84 40.05
endloop
endfacet
facet normal 1 0.01 -0.04
outer loop
vertex 17.19 10.32 39.58
vertex 17.25 13.6 42.23
vertex 17.28 13.06 42.77
endloop
endfacet
facet normal 0.94 -0.23 0.27
outer loop
vertex 17.46 10.82 39.07
vertex 17.25 13.6 42.23
vertex 17.19 10.32 39.58
endloop
endfacet
facet normal 0.57 -0.6 0.56
outer loop
vertex 17.46 10.82 39.07
vertex 17.88 13.91 41.92
vertex 17.25 13.6 42.23
endloop
endfacet
facet normal 0.19 -0.68 0.71
outer loop
vertex 18.21 10.92 38.97
vertex 17.88 13.91 41.92
vertex 17.46 10.82 39.07
endloop
endfacet
facet normal -0.34 -0.68 0.65
outer loop
vertex 18.21 10.92 38.97
vertex 18.66 13.71 42.12
vertex 17.88 13.91 41.92
endloop
endfacet
facet normal -0.65 -0.52 0.55
outer loop
vertex 18.79 10.57 39.32
vertex 18.66 13.71 42.12
vertex 18.21 10.92 38.97
endloop
endfacet
facet normal -0.99 -0.09 0.05
outer loop
vertex 18.79 10.57 39.32
vertex 18.75 13.07 42.76
vertex 18.66 13.71 42.12
endloop
endfacet
facet normal 0.55 0.83 -0.08
outer loop
vertex -0.48 39.41 5.87
vertex 0 38.6 1.04
vertex -1.1 39.38 1.49
endloop
endfacet
facet normal 0.55 0.83 -0.08
outer loop
vertex 0 39.1 5.97
vertex 0 38.6 1.04
vertex -0.48 39.41 5.87
endloop
endfacet
facet normal -0.55 0.83 -0.08
outer loop
vertex 0.53 39.43 5.78
vertex 1.1 39.38 1.49
vertex 0 38.6 1.04
endloop
endfacet
facet normal -0.55 0.83 -0.08
outer loop
vertex 0 39.1 5.97
vertex 0.53 39.43 5.78
vertex 0 38.6 1.04
endloop
endfacet
facet normal -0.07 -0.41 -0.91
outer loop
vertex -0.48 39.41 5.87
vertex 0.53 39.43 5.78
vertex 0 39.1 5.97
endloop
endfacet
endsolid headstock
```
