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
| **Spindle** | Sleeve, pulley, spindle nut, nose washer, bearing spacer, cup springs, return spring and its cup | Spindle: the hole at each end ([#1](https://github.com/tricid/unimat-sl1000-db200-cad/issues/1))<br>Bearings: ball size and count ([#5](https://github.com/tricid/unimat-sl1000-db200-cad/issues/5))<br>Center: overall length ([#5](https://github.com/tricid/unimat-sl1000-db200-cad/issues/5)) |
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

This is one of the three-jaw chuck's jaws. Drag it to turn it around.

```stl
solid chuck_jaw
facet normal 1 0 0
outer loop
vertex -20.4 -1.37 20.91
vertex -20.4 -3.98 21.59
vertex -20.4 -3.98 18.33
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 -1.32 18.79
vertex -20.4 -1.37 20.91
vertex -20.4 -3.98 18.33
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 1.32 20.8
vertex -20.4 -1.37 20.91
vertex -20.4 -1.32 18.79
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 1.37 18.68
vertex -20.4 1.32 20.8
vertex -20.4 -1.32 18.79
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 3.98 21.26
vertex -20.4 1.32 20.8
vertex -20.4 1.37 18.68
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -20.4 3.98 18
vertex -20.4 3.98 21.26
vertex -20.4 1.37 18.68
endloop
endfacet
facet normal -1 -0 0
outer loop
vertex -30.15 -1.33 25.88
vertex -30.15 -3.98 25.56
vertex -30.15 -3.98 33.33
endloop
endfacet
facet normal -1 -0 0
outer loop
vertex -30.15 -1.33 25.88
vertex -30.15 -3.98 33.33
vertex -30.15 -1.33 33.57
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -30.15 1.33 25.88
vertex -30.15 -1.33 33.57
vertex -30.15 1.33 33.57
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -30.15 1.33 25.88
vertex -30.15 1.33 33.57
vertex -30.15 3.98 33.33
endloop
endfacet
facet normal -1 -0 0
outer loop
vertex -30.15 1.33 25.88
vertex -30.15 -1.33 25.88
vertex -30.15 -1.33 33.57
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -30.15 3.98 25.56
vertex -30.15 1.33 25.88
vertex -30.15 3.98 33.33
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -38.05 -0.52 8.5
vertex -38.05 0.52 8.5
vertex -20.4 0.52 8.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -38.05 -0.52 8.5
vertex -20.4 0.52 8.5
vertex -20.4 -0.52 8.5
endloop
endfacet
facet normal 0 -0.12 0.99
outer loop
vertex -34.23 -3.98 25.56
vertex -30.15 -3.98 25.56
vertex -30.15 -1.33 25.88
endloop
endfacet
facet normal 0 -0 1
outer loop
vertex -34.23 -1.33 25.88
vertex -30.15 -1.33 25.88
vertex -30.15 1.33 25.88
endloop
endfacet
facet normal 0 -0.12 0.99
outer loop
vertex -34.23 -1.33 25.88
vertex -34.23 -3.98 25.56
vertex -30.15 -1.33 25.88
endloop
endfacet
facet normal -0 0.12 0.99
outer loop
vertex -34.23 1.33 25.88
vertex -30.15 1.33 25.88
vertex -30.15 3.98 25.56
endloop
endfacet
facet normal -0 0 1
outer loop
vertex -34.23 1.33 25.88
vertex -34.23 -1.33 25.88
vertex -30.15 1.33 25.88
endloop
endfacet
facet normal -0 0.12 0.99
outer loop
vertex -34.23 3.98 25.56
vertex -34.23 1.33 25.88
vertex -30.15 3.98 25.56
endloop
endfacet
facet normal -1 -0 0
outer loop
vertex -34.23 -1.35 17.15
vertex -34.23 -3.98 16.61
vertex -34.23 -3.98 25.56
endloop
endfacet
facet normal -1 -0 0
outer loop
vertex -34.23 -1.35 17.15
vertex -34.23 -3.98 25.56
vertex -34.23 -1.33 25.88
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -34.23 1.35 17.15
vertex -34.23 -1.33 25.88
vertex -34.23 1.33 25.88
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -34.23 1.35 17.15
vertex -34.23 1.33 25.88
vertex -34.23 3.98 25.56
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -34.23 1.35 17.15
vertex -34.23 -1.35 17.15
vertex -34.23 -1.33 25.88
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -34.23 3.98 16.61
vertex -34.23 1.35 17.15
vertex -34.23 3.98 25.56
endloop
endfacet
facet normal 0 -0.2 0.98
outer loop
vertex -38.05 -3.98 16.61
vertex -34.23 -3.98 16.61
vertex -34.23 -1.35 17.15
endloop
endfacet
facet normal 0 -0.2 0.98
outer loop
vertex -38.05 -1.35 17.15
vertex -38.05 -3.98 16.61
vertex -34.23 -1.35 17.15
endloop
endfacet
facet normal -0 0 1
outer loop
vertex -38.05 1.35 17.15
vertex -34.23 -1.35 17.15
vertex -34.23 1.35 17.15
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -38.05 1.35 17.15
vertex -38.05 -1.35 17.15
vertex -34.23 -1.35 17.15
endloop
endfacet
facet normal -0 0.2 0.98
outer loop
vertex -38.05 3.98 16.61
vertex -34.23 1.35 17.15
vertex -34.23 3.98 16.61
endloop
endfacet
facet normal -0 0.2 0.98
outer loop
vertex -38.05 3.98 16.61
vertex -38.05 1.35 17.15
vertex -34.23 1.35 17.15
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -38.05 -3.98 10.5
vertex -38.05 -3.98 16.61
vertex -38.05 -1.35 17.15
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -38.05 -0.52 8.5
vertex -38.05 -3.98 10.5
vertex -38.05 -1.35 17.15
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -38.05 0.52 8.5
vertex -38.05 -1.35 17.15
vertex -38.05 1.35 17.15
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -38.05 0.52 8.5
vertex -38.05 -0.52 8.5
vertex -38.05 -1.35 17.15
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -38.05 3.98 10.5
vertex -38.05 1.35 17.15
vertex -38.05 3.98 16.61
endloop
endfacet
facet normal -1 -0 0
outer loop
vertex -38.05 3.98 10.5
vertex -38.05 0.52 8.5
vertex -38.05 1.35 17.15
endloop
endfacet
facet normal -0 0.5 -0.87
outer loop
vertex -18.2 1 8.78
vertex -20.4 3.45 10.19
vertex -18.2 3.45 10.19
endloop
endfacet
facet normal -0 0.5 -0.87
outer loop
vertex -20.4 1 8.78
vertex -20.4 3.45 10.19
vertex -18.2 1 8.78
endloop
endfacet
facet normal 0 0.5 -0.87
outer loop
vertex -24.03 3.98 10.5
vertex -20.4 3.98 10.5
vertex -20.4 3.45 10.19
endloop
endfacet
facet normal 0 0.5 -0.87
outer loop
vertex -24.03 2 9.36
vertex -20.4 1 8.78
vertex -20.4 0.52 8.5
endloop
endfacet
facet normal 0 0.5 -0.87
outer loop
vertex -24.03 2 9.36
vertex -24.03 3.98 10.5
vertex -20.4 3.45 10.19
endloop
endfacet
facet normal 0 0.5 -0.87
outer loop
vertex -24.03 2 9.36
vertex -20.4 3.45 10.19
vertex -20.4 1 8.78
endloop
endfacet
facet normal -0 0.5 -0.87
outer loop
vertex -27 2 9.36
vertex -24.03 2 9.36
vertex -20.4 0.52 8.5
endloop
endfacet
facet normal 0 0.5 -0.87
outer loop
vertex -38.05 3.98 10.5
vertex -27 3.98 10.5
vertex -27 2 9.36
endloop
endfacet
facet normal 0 0.5 -0.87
outer loop
vertex -38.05 0.52 8.5
vertex -38.05 3.98 10.5
vertex -27 2 9.36
endloop
endfacet
facet normal 0 0.5 -0.87
outer loop
vertex -20.4 0.52 8.5
vertex -38.05 0.52 8.5
vertex -27 2 9.36
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -30.15 3.98 25.56
vertex -30.15 3.98 33.33
vertex -27 3.98 33.33
endloop
endfacet
facet normal 0 1 -0
outer loop
vertex -27 3.98 10.5
vertex -30.15 3.98 25.56
vertex -27 3.98 33.33
endloop
endfacet
facet normal -0 1 0
outer loop
vertex -34.23 3.98 16.61
vertex -34.23 3.98 25.56
vertex -30.15 3.98 25.56
endloop
endfacet
facet normal -0 1 0
outer loop
vertex -34.23 3.98 16.61
vertex -30.15 3.98 25.56
vertex -27 3.98 10.5
endloop
endfacet
facet normal -0 1 0
outer loop
vertex -38.05 3.98 10.5
vertex -38.05 3.98 16.61
vertex -34.23 3.98 16.61
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -38.05 3.98 10.5
vertex -34.23 3.98 16.61
vertex -27 3.98 10.5
endloop
endfacet
facet normal -0 1 0
outer loop
vertex -24.03 3.98 33.33
vertex -20.4 3.98 33.33
vertex -20.4 3.98 30
endloop
endfacet
facet normal 0 1 -0
outer loop
vertex -20.4 3.98 29.26
vertex -20.4 3.98 30
vertex -18.2 3.98 30
endloop
endfacet
facet normal -0 1 0
outer loop
vertex -20.4 3.98 29.26
vertex -18.2 3.98 30
vertex -18.2 3.98 29.26
endloop
endfacet
facet normal 0 1 -0
outer loop
vertex -20.4 3.98 29.26
vertex -24.03 3.98 33.33
vertex -20.4 3.98 30
endloop
endfacet
facet normal 0 1 -0
outer loop
vertex -20.4 3.98 26
vertex -24.03 3.98 33.33
vertex -20.4 3.98 29.26
endloop
endfacet
facet normal -0 1 0
outer loop
vertex -20.4 3.98 25.26
vertex -20.4 3.98 26
vertex -18.2 3.98 26
endloop
endfacet
facet normal -0 1 -0
outer loop
vertex -20.4 3.98 25.26
vertex -18.2 3.98 26
vertex -18.2 3.98 25.26
endloop
endfacet
facet normal 0 1 -0
outer loop
vertex -20.4 3.98 25.26
vertex -24.03 3.98 33.33
vertex -20.4 3.98 26
endloop
endfacet
facet normal -0 1 0
outer loop
vertex -20.4 3.98 21.26
vertex -20.4 3.98 22
vertex -18.2 3.98 22
endloop
endfacet
facet normal -0 1 -0
outer loop
vertex -20.4 3.98 21.26
vertex -18.2 3.98 22
vertex -18.2 3.98 21.26
endloop
endfacet
facet normal -0 1 0
outer loop
vertex -20.4 3.98 17.26
vertex -20.4 3.98 18
vertex -18.2 3.98 18
endloop
endfacet
facet normal -0 1 -0
outer loop
vertex -20.4 3.98 17.26
vertex -18.2 3.98 18
vertex -18.2 3.98 17.26
endloop
endfacet
facet normal -0 1 0
outer loop
vertex -20.4 3.98 14
vertex -18.2 3.98 14
vertex -18.2 3.98 13.26
endloop
endfacet
facet normal -0 1 0
outer loop
vertex -20.4 3.98 13.26
vertex -20.4 3.98 14
vertex -18.2 3.98 13.26
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -24.03 3.98 10.5
vertex -20.4 3.98 21.26
vertex -20.4 3.98 18
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -24.03 3.98 10.5
vertex -20.4 3.98 17.26
vertex -20.4 3.98 14
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -24.03 3.98 10.5
vertex -20.4 3.98 13.26
vertex -20.4 3.98 10.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -24.03 3.98 10.5
vertex -20.4 3.98 18
vertex -20.4 3.98 17.26
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -24.03 3.98 10.5
vertex -20.4 3.98 14
vertex -20.4 3.98 13.26
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -24.03 3.98 10.5
vertex -24.03 3.98 33.33
vertex -20.4 3.98 25.26
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -24.03 3.98 10.5
vertex -20.4 3.98 25.26
vertex -20.4 3.98 22
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -24.03 3.98 10.5
vertex -20.4 3.98 22
vertex -20.4 3.98 21.26
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -24.03 3.98 10.5
vertex -24.03 2 33.53
vertex -24.03 2.66 33.48
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -24.03 3.98 10.5
vertex -24.03 2.66 33.48
vertex -24.03 3.32 33.41
endloop
endfacet
facet normal -1 -0 0
outer loop
vertex -24.03 3.98 10.5
vertex -24.03 3.32 33.41
vertex -24.03 3.98 33.33
endloop
endfacet
facet normal -1 -0 0
outer loop
vertex -24.03 3.98 10.5
vertex -24.03 2 9.36
vertex -24.03 2 33.53
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -24.03 2 33.53
vertex -24.03 2 9.36
vertex -27 2 9.36
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -27 2 33.53
vertex -24.03 2 33.53
vertex -27 2 9.36
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -27 3.98 10.5
vertex -27 2 33.53
vertex -27 2 9.36
endloop
endfacet
facet normal 1 -0 -0
outer loop
vertex -27 3.98 10.5
vertex -27 2.66 33.48
vertex -27 2 33.53
endloop
endfacet
facet normal 1 -0 -0
outer loop
vertex -27 3.98 10.5
vertex -27 3.32 33.41
vertex -27 2.66 33.48
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -27 3.98 10.5
vertex -27 3.98 33.33
vertex -27 3.32 33.41
endloop
endfacet
facet normal -0 -0.5 -0.87
outer loop
vertex -20.4 -3.79 10.39
vertex -20.4 -1.18 8.88
vertex -18.2 -1.18 8.88
endloop
endfacet
facet normal -0 -0.5 -0.87
outer loop
vertex -20.4 -3.79 10.39
vertex -18.2 -1.18 8.88
vertex -18.2 -3.79 10.39
endloop
endfacet
facet normal -0 -0.5 -0.87
outer loop
vertex -24.03 -2 9.36
vertex -20.4 -0.52 8.5
vertex -20.4 -1.18 8.88
endloop
endfacet
facet normal -0 -0.5 -0.87
outer loop
vertex -24.03 -2 9.36
vertex -20.4 -1.18 8.88
vertex -20.4 -3.79 10.39
endloop
endfacet
facet normal 0 -0.5 -0.87
outer loop
vertex -24.03 -3.98 10.5
vertex -20.4 -3.79 10.39
vertex -20.4 -3.98 10.5
endloop
endfacet
facet normal -0 -0.5 -0.87
outer loop
vertex -24.03 -3.98 10.5
vertex -24.03 -2 9.36
vertex -20.4 -3.79 10.39
endloop
endfacet
facet normal -0 -0.5 -0.87
outer loop
vertex -27 -2 9.36
vertex -20.4 -0.52 8.5
vertex -24.03 -2 9.36
endloop
endfacet
facet normal 0 -0.5 -0.87
outer loop
vertex -38.05 -3.98 10.5
vertex -27 -2 9.36
vertex -27 -3.98 10.5
endloop
endfacet
facet normal 0 -0.5 -0.87
outer loop
vertex -38.05 -3.98 10.5
vertex -38.05 -0.52 8.5
vertex -27 -2 9.36
endloop
endfacet
facet normal 0 -0.5 -0.87
outer loop
vertex -38.05 -0.52 8.5
vertex -20.4 -0.52 8.5
vertex -27 -2 9.36
endloop
endfacet
facet normal 0 -1 -0
outer loop
vertex -34.23 -3.98 16.61
vertex -38.05 -3.98 10.5
vertex -27 -3.98 10.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -38.05 -3.98 16.61
vertex -38.05 -3.98 10.5
vertex -34.23 -3.98 16.61
endloop
endfacet
facet normal 0 -1 -0
outer loop
vertex -30.15 -3.98 25.56
vertex -34.23 -3.98 16.61
vertex -27 -3.98 10.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -34.23 -3.98 25.56
vertex -34.23 -3.98 16.61
vertex -30.15 -3.98 25.56
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -27 -3.98 33.33
vertex -30.15 -3.98 25.56
vertex -27 -3.98 10.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -30.15 -3.98 33.33
vertex -30.15 -3.98 25.56
vertex -27 -3.98 33.33
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -24.03 -3.98 10.5
vertex -20.4 -3.98 10.5
vertex -20.4 -3.98 13.59
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -20.4 -3.98 14.33
vertex -20.4 -3.98 13.59
vertex -18.2 -3.98 13.59
endloop
endfacet
facet normal -0 -1 -0
outer loop
vertex -20.4 -3.98 14.33
vertex -18.2 -3.98 13.59
vertex -18.2 -3.98 14.33
endloop
endfacet
facet normal 0 -1 -0
outer loop
vertex -20.4 -3.98 14.33
vertex -24.03 -3.98 10.5
vertex -20.4 -3.98 13.59
endloop
endfacet
facet normal 0 -1 -0
outer loop
vertex -20.4 -3.98 17.59
vertex -18.2 -3.98 17.59
vertex -18.2 -3.98 18.33
endloop
endfacet
facet normal 0 -1 -0
outer loop
vertex -20.4 -3.98 17.59
vertex -24.03 -3.98 10.5
vertex -20.4 -3.98 14.33
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -20.4 -3.98 18.33
vertex -20.4 -3.98 17.59
vertex -18.2 -3.98 18.33
endloop
endfacet
facet normal 0 -1 -0
outer loop
vertex -20.4 -3.98 18.33
vertex -24.03 -3.98 10.5
vertex -20.4 -3.98 17.59
endloop
endfacet
facet normal 0 -1 -0
outer loop
vertex -20.4 -3.98 21.59
vertex -18.2 -3.98 21.59
vertex -18.2 -3.98 22.33
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -20.4 -3.98 22.33
vertex -20.4 -3.98 21.59
vertex -18.2 -3.98 22.33
endloop
endfacet
facet normal -0 -1 -0
outer loop
vertex -20.4 -3.98 26.33
vertex -20.4 -3.98 25.59
vertex -18.2 -3.98 25.59
endloop
endfacet
facet normal -0 -1 0
outer loop
vertex -20.4 -3.98 26.33
vertex -18.2 -3.98 25.59
vertex -18.2 -3.98 26.33
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -20.4 -3.98 30.33
vertex -20.4 -3.98 29.59
vertex -18.2 -3.98 29.59
endloop
endfacet
facet normal 0 -1 -0
outer loop
vertex -20.4 -3.98 30.33
vertex -18.2 -3.98 29.59
vertex -18.2 -3.98 30.33
endloop
endfacet
facet normal -0 -1 0
outer loop
vertex -24.03 -3.98 33.33
vertex -20.4 -3.98 26.33
vertex -20.4 -3.98 29.59
endloop
endfacet
facet normal -0 -1 0
outer loop
vertex -24.03 -3.98 33.33
vertex -20.4 -3.98 30.33
vertex -20.4 -3.98 33.33
endloop
endfacet
facet normal -0 -1 0
outer loop
vertex -24.03 -3.98 33.33
vertex -20.4 -3.98 25.59
vertex -20.4 -3.98 26.33
endloop
endfacet
facet normal -0 -1 0
outer loop
vertex -24.03 -3.98 33.33
vertex -20.4 -3.98 29.59
vertex -20.4 -3.98 30.33
endloop
endfacet
facet normal -0 -1 0
outer loop
vertex -24.03 -3.98 33.33
vertex -24.03 -3.98 10.5
vertex -20.4 -3.98 18.33
endloop
endfacet
facet normal -0 -1 0
outer loop
vertex -24.03 -3.98 33.33
vertex -20.4 -3.98 18.33
vertex -20.4 -3.98 21.59
endloop
endfacet
facet normal -0 -1 0
outer loop
vertex -24.03 -3.98 33.33
vertex -20.4 -3.98 21.59
vertex -20.4 -3.98 22.33
endloop
endfacet
facet normal -0 -1 0
outer loop
vertex -24.03 -3.98 33.33
vertex -20.4 -3.98 22.33
vertex -20.4 -3.98 25.59
endloop
endfacet
facet normal -0 -0.12 0.99
outer loop
vertex -24.03 -3.32 33.41
vertex -24.03 -3.98 33.33
vertex -20.4 -3.98 33.33
endloop
endfacet
facet normal 0.01 -0.09 1
outer loop
vertex -24.03 -2.66 33.48
vertex -20.4 -3.98 33.33
vertex -20.4 -1.33 33.57
endloop
endfacet
facet normal 0 -0.1 0.99
outer loop
vertex -24.03 -2.66 33.48
vertex -24.03 -3.32 33.41
vertex -20.4 -3.98 33.33
endloop
endfacet
facet normal 0 -0.08 1
outer loop
vertex -24.03 -2 33.53
vertex -24.03 -2.66 33.48
vertex -20.4 -1.33 33.57
endloop
endfacet
facet normal 0 -0.12 0.99
outer loop
vertex -30.15 -3.98 33.33
vertex -27 -3.98 33.33
vertex -27 -3.32 33.41
endloop
endfacet
facet normal -0 -0.1 0.99
outer loop
vertex -30.15 -3.98 33.33
vertex -27 -3.32 33.41
vertex -27 -2.66 33.48
endloop
endfacet
facet normal -0.01 0 1
outer loop
vertex -24.03 2 33.53
vertex -20.4 -1.33 33.57
vertex -20.4 1.33 33.57
endloop
endfacet
facet normal -0.01 0 1
outer loop
vertex -24.03 2 33.53
vertex -24.03 -2 33.53
vertex -20.4 -1.33 33.57
endloop
endfacet
facet normal -0 -0.08 1
outer loop
vertex -30.15 -1.33 33.57
vertex -27 -2.66 33.48
vertex -27 -2 33.53
endloop
endfacet
facet normal -0.01 -0.09 1
outer loop
vertex -30.15 -1.33 33.57
vertex -30.15 -3.98 33.33
vertex -27 -2.66 33.48
endloop
endfacet
facet normal 0.01 0.09 1
outer loop
vertex -24.03 2.66 33.48
vertex -20.4 1.33 33.57
vertex -20.4 3.98 33.33
endloop
endfacet
facet normal 0 0.08 1
outer loop
vertex -24.03 2.66 33.48
vertex -24.03 2 33.53
vertex -20.4 1.33 33.57
endloop
endfacet
facet normal 0 0.1 0.99
outer loop
vertex -24.03 3.32 33.41
vertex -24.03 2.66 33.48
vertex -20.4 3.98 33.33
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27 2 33.53
vertex -27 -2 33.53
vertex -24.03 -2 33.53
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27 2 33.53
vertex -24.03 -2 33.53
vertex -24.03 2 33.53
endloop
endfacet
facet normal -0 0.12 0.99
outer loop
vertex -24.03 3.98 33.33
vertex -24.03 3.32 33.41
vertex -20.4 3.98 33.33
endloop
endfacet
facet normal -0 0.08 1
outer loop
vertex -30.15 1.33 33.57
vertex -27 2 33.53
vertex -27 2.66 33.48
endloop
endfacet
facet normal 0.01 0 1
outer loop
vertex -30.15 1.33 33.57
vertex -30.15 -1.33 33.57
vertex -27 -2 33.53
endloop
endfacet
facet normal 0.01 0 1
outer loop
vertex -30.15 1.33 33.57
vertex -27 -2 33.53
vertex -27 2 33.53
endloop
endfacet
facet normal -0 0.1 0.99
outer loop
vertex -30.15 3.98 33.33
vertex -27 2.66 33.48
vertex -27 3.32 33.41
endloop
endfacet
facet normal -0 0.12 0.99
outer loop
vertex -30.15 3.98 33.33
vertex -27 3.32 33.41
vertex -27 3.98 33.33
endloop
endfacet
facet normal -0.01 0.09 1
outer loop
vertex -30.15 3.98 33.33
vertex -30.15 1.33 33.57
vertex -27 2.66 33.48
endloop
endfacet
facet normal -1 0 -0
outer loop
vertex -24.03 -3.98 10.5
vertex -24.03 -3.98 33.33
vertex -24.03 -3.32 33.41
endloop
endfacet
facet normal -1 -0 0
outer loop
vertex -24.03 -3.98 10.5
vertex -24.03 -3.32 33.41
vertex -24.03 -2.66 33.48
endloop
endfacet
facet normal -1 -0 0
outer loop
vertex -24.03 -3.98 10.5
vertex -24.03 -2.66 33.48
vertex -24.03 -2 33.53
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -24.03 -2 9.36
vertex -24.03 -3.98 10.5
vertex -24.03 -2 33.53
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -27 -2 9.36
vertex -24.03 -2 33.53
vertex -27 -2 33.53
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -27 -2 9.36
vertex -24.03 -2 9.36
vertex -24.03 -2 33.53
endloop
endfacet
facet normal 1 -0 0
outer loop
vertex -27 -3.98 10.5
vertex -27 -3.32 33.41
vertex -27 -3.98 33.33
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -27 -3.98 10.5
vertex -27 -2.66 33.48
vertex -27 -3.32 33.41
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -27 -3.98 10.5
vertex -27 -2 33.53
vertex -27 -2.66 33.48
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -27 -2 9.36
vertex -27 -2 33.53
vertex -27 -3.98 10.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 -1.32 30.79
vertex -20.4 -1.33 33.57
vertex -20.4 -3.98 33.33
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -20.4 -1.32 30.79
vertex -20.4 1.33 33.57
vertex -20.4 -1.33 33.57
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 -1.32 30.79
vertex -20.4 -3.98 33.33
vertex -20.4 -3.98 30.33
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -20.4 1.37 30.68
vertex -20.4 3.98 33.33
vertex -20.4 1.33 33.57
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 1.37 30.68
vertex -20.4 1.33 33.57
vertex -20.4 -1.32 30.79
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -20.4 3.98 30
vertex -20.4 3.98 33.33
vertex -20.4 1.37 30.68
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 -1.37 28.91
vertex -20.4 -3.98 29.59
vertex -20.4 -3.98 26.33
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 -1.32 26.79
vertex -20.4 -1.37 28.91
vertex -20.4 -3.98 26.33
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 1.32 28.8
vertex -20.4 -1.37 28.91
vertex -20.4 -1.32 26.79
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 1.37 26.68
vertex -20.4 1.32 28.8
vertex -20.4 -1.32 26.79
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 3.98 29.26
vertex -20.4 1.32 28.8
vertex -20.4 1.37 26.68
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -20.4 3.98 26
vertex -20.4 3.98 29.26
vertex -20.4 1.37 26.68
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 -1.37 24.91
vertex -20.4 -3.98 25.59
vertex -20.4 -3.98 22.33
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 -1.32 22.79
vertex -20.4 -1.37 24.91
vertex -20.4 -3.98 22.33
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 1.32 24.8
vertex -20.4 -1.37 24.91
vertex -20.4 -1.32 22.79
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 1.37 22.68
vertex -20.4 1.32 24.8
vertex -20.4 -1.32 22.79
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 3.98 25.26
vertex -20.4 1.32 24.8
vertex -20.4 1.37 22.68
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -20.4 3.98 22
vertex -20.4 3.98 25.26
vertex -20.4 1.37 22.68
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -20.4 -0.52 8.5
vertex -20.4 -0.45 8.81
vertex -20.4 -1.18 8.88
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 0.27 8.77
vertex -20.4 -0.45 8.81
vertex -20.4 -0.52 8.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 0.52 8.5
vertex -20.4 0.27 8.77
vertex -20.4 -0.52 8.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 1 8.78
vertex -20.4 0.27 8.77
vertex -20.4 0.52 8.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 -1.37 16.91
vertex -20.4 -3.98 17.59
vertex -20.4 -3.98 14.33
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 -1.32 14.79
vertex -20.4 -1.37 16.91
vertex -20.4 -3.98 14.33
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 1.32 16.8
vertex -20.4 -1.37 16.91
vertex -20.4 -1.32 14.79
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 1.37 14.68
vertex -20.4 1.32 16.8
vertex -20.4 -1.32 14.79
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 3.98 17.26
vertex -20.4 1.32 16.8
vertex -20.4 1.37 14.68
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -20.4 3.98 14
vertex -20.4 3.98 17.26
vertex -20.4 1.37 14.68
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 -1.37 12.91
vertex -20.4 -3.98 13.59
vertex -20.4 -3.98 10.5
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -20.4 -3.79 10.39
vertex -20.4 -1.37 12.91
vertex -20.4 -3.98 10.5
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -20.4 -1.38 10.79
vertex -20.4 -1.37 12.91
vertex -20.4 -3.79 10.39
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -20.4 1.06 10.72
vertex -20.4 1.32 12.8
vertex -20.4 -1.37 12.91
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 1.06 10.72
vertex -20.4 -1.37 12.91
vertex -20.4 -1.38 10.79
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 3.45 10.19
vertex -20.4 1.32 12.8
vertex -20.4 1.06 10.72
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -20.4 3.98 10.5
vertex -20.4 3.98 13.26
vertex -20.4 1.32 12.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -20.4 3.98 10.5
vertex -20.4 1.32 12.8
vertex -20.4 3.45 10.19
endloop
endfacet
facet normal -0 0.17 -0.99
outer loop
vertex -20.4 3.98 29.26
vertex -18.2 3.98 29.26
vertex -18.2 1.32 28.8
endloop
endfacet
facet normal 0 -0.04 -1
outer loop
vertex -20.4 1.32 28.8
vertex -18.2 1.32 28.8
vertex -18.2 -1.37 28.91
endloop
endfacet
facet normal 0 0.17 -0.99
outer loop
vertex -20.4 1.32 28.8
vertex -20.4 3.98 29.26
vertex -18.2 1.32 28.8
endloop
endfacet
facet normal 0 -0.25 -0.97
outer loop
vertex -20.4 -1.37 28.91
vertex -18.2 -1.37 28.91
vertex -18.2 -3.98 29.59
endloop
endfacet
facet normal 0 -0.04 -1
outer loop
vertex -20.4 -1.37 28.91
vertex -20.4 1.32 28.8
vertex -18.2 -1.37 28.91
endloop
endfacet
facet normal -0 -0.25 -0.97
outer loop
vertex -20.4 -3.98 29.59
vertex -20.4 -1.37 28.91
vertex -18.2 -3.98 29.59
endloop
endfacet
facet normal -0 0.17 -0.99
outer loop
vertex -20.4 1.32 24.8
vertex -20.4 3.98 25.26
vertex -18.2 3.98 25.26
endloop
endfacet
facet normal 0 0.17 -0.99
outer loop
vertex -20.4 1.32 24.8
vertex -18.2 3.98 25.26
vertex -18.2 1.32 24.8
endloop
endfacet
facet normal -0 -0.04 -1
outer loop
vertex -20.4 -1.37 24.91
vertex -18.2 1.32 24.8
vertex -18.2 -1.37 24.91
endloop
endfacet
facet normal 0 -0.04 -1
outer loop
vertex -20.4 -1.37 24.91
vertex -20.4 1.32 24.8
vertex -18.2 1.32 24.8
endloop
endfacet
facet normal -0 -0.25 -0.97
outer loop
vertex -20.4 -3.98 25.59
vertex -18.2 -1.37 24.91
vertex -18.2 -3.98 25.59
endloop
endfacet
facet normal -0 -0.25 -0.97
outer loop
vertex -20.4 -3.98 25.59
vertex -20.4 -1.37 24.91
vertex -18.2 -1.37 24.91
endloop
endfacet
facet normal 0 0.17 -0.99
outer loop
vertex -20.4 3.98 21.26
vertex -18.2 3.98 21.26
vertex -18.2 1.32 20.8
endloop
endfacet
facet normal 0 -0.04 -1
outer loop
vertex -20.4 1.32 20.8
vertex -18.2 1.32 20.8
vertex -18.2 -1.37 20.91
endloop
endfacet
facet normal 0 0.17 -0.99
outer loop
vertex -20.4 1.32 20.8
vertex -20.4 3.98 21.26
vertex -18.2 1.32 20.8
endloop
endfacet
facet normal 0 -0.25 -0.97
outer loop
vertex -20.4 -1.37 20.91
vertex -18.2 -1.37 20.91
vertex -18.2 -3.98 21.59
endloop
endfacet
facet normal 0 -0.04 -1
outer loop
vertex -20.4 -1.37 20.91
vertex -20.4 1.32 20.8
vertex -18.2 -1.37 20.91
endloop
endfacet
facet normal -0 -0.25 -0.97
outer loop
vertex -20.4 -3.98 21.59
vertex -20.4 -1.37 20.91
vertex -18.2 -3.98 21.59
endloop
endfacet
facet normal -0 0.17 -0.99
outer loop
vertex -20.4 1.32 16.8
vertex -20.4 3.98 17.26
vertex -18.2 3.98 17.26
endloop
endfacet
facet normal -0 0.17 -0.99
outer loop
vertex -20.4 1.32 16.8
vertex -18.2 3.98 17.26
vertex -18.2 1.32 16.8
endloop
endfacet
facet normal 0 -0.04 -1
outer loop
vertex -20.4 1.32 16.8
vertex -18.2 1.32 16.8
vertex -18.2 -1.37 16.91
endloop
endfacet
facet normal -0 -0.25 -0.97
outer loop
vertex -20.4 -1.37 16.91
vertex -18.2 -1.37 16.91
vertex -18.2 -3.98 17.59
endloop
endfacet
facet normal -0 -0.04 -1
outer loop
vertex -20.4 -1.37 16.91
vertex -20.4 1.32 16.8
vertex -18.2 -1.37 16.91
endloop
endfacet
facet normal -0 -0.25 -0.97
outer loop
vertex -20.4 -3.98 17.59
vertex -20.4 -1.37 16.91
vertex -18.2 -3.98 17.59
endloop
endfacet
facet normal -0 0.17 -0.99
outer loop
vertex -20.4 3.98 13.26
vertex -18.2 3.98 13.26
vertex -18.2 1.32 12.8
endloop
endfacet
facet normal 0 -0.04 -1
outer loop
vertex -20.4 1.32 12.8
vertex -18.2 1.32 12.8
vertex -18.2 -1.37 12.91
endloop
endfacet
facet normal -0 0.17 -0.99
outer loop
vertex -20.4 1.32 12.8
vertex -20.4 3.98 13.26
vertex -18.2 1.32 12.8
endloop
endfacet
facet normal -0 -0.25 -0.97
outer loop
vertex -20.4 -1.37 12.91
vertex -18.2 -1.37 12.91
vertex -18.2 -3.98 13.59
endloop
endfacet
facet normal -0 -0.04 -1
outer loop
vertex -20.4 -1.37 12.91
vertex -20.4 1.32 12.8
vertex -18.2 -1.37 12.91
endloop
endfacet
facet normal -0 -0.25 -0.97
outer loop
vertex -20.4 -3.98 13.59
vertex -20.4 -1.37 12.91
vertex -18.2 -3.98 13.59
endloop
endfacet
facet normal 0 0.01 -1
outer loop
vertex -20.4 1 8.78
vertex -18.2 1 8.78
vertex -18.2 0.27 8.77
endloop
endfacet
facet normal 0 -0.05 -1
outer loop
vertex -20.4 0.27 8.77
vertex -18.2 0.27 8.77
vertex -18.2 -0.45 8.81
endloop
endfacet
facet normal -0 0.01 -1
outer loop
vertex -20.4 0.27 8.77
vertex -20.4 1 8.78
vertex -18.2 0.27 8.77
endloop
endfacet
facet normal 0 -0.05 -1
outer loop
vertex -20.4 -0.45 8.81
vertex -20.4 0.27 8.77
vertex -18.2 -0.45 8.81
endloop
endfacet
facet normal -0 -0.1 -0.99
outer loop
vertex -20.4 -1.18 8.88
vertex -18.2 -0.45 8.81
vertex -18.2 -1.18 8.88
endloop
endfacet
facet normal 0 -0.1 -0.99
outer loop
vertex -20.4 -1.18 8.88
vertex -20.4 -0.45 8.81
vertex -18.2 -0.45 8.81
endloop
endfacet
facet normal -0 -0.17 0.99
outer loop
vertex -20.4 -1.32 30.79
vertex -20.4 -3.98 30.33
vertex -18.2 -3.98 30.33
endloop
endfacet
facet normal 0 -0.17 0.99
outer loop
vertex -20.4 -1.32 30.79
vertex -18.2 -3.98 30.33
vertex -18.2 -1.32 30.79
endloop
endfacet
facet normal -0 0.04 1
outer loop
vertex -20.4 1.37 30.68
vertex -18.2 -1.32 30.79
vertex -18.2 1.37 30.68
endloop
endfacet
facet normal -0 0.25 0.97
outer loop
vertex -20.4 1.37 30.68
vertex -18.2 1.37 30.68
vertex -18.2 3.98 30
endloop
endfacet
facet normal -0 0.04 1
outer loop
vertex -20.4 1.37 30.68
vertex -20.4 -1.32 30.79
vertex -18.2 -1.32 30.79
endloop
endfacet
facet normal -0 0.25 0.97
outer loop
vertex -20.4 3.98 30
vertex -20.4 1.37 30.68
vertex -18.2 3.98 30
endloop
endfacet
facet normal 0 -0.17 0.99
outer loop
vertex -20.4 -3.98 26.33
vertex -18.2 -3.98 26.33
vertex -18.2 -1.32 26.79
endloop
endfacet
facet normal 0 -0.17 0.99
outer loop
vertex -20.4 -1.32 26.79
vertex -20.4 -3.98 26.33
vertex -18.2 -1.32 26.79
endloop
endfacet
facet normal -0 0.04 1
outer loop
vertex -20.4 1.37 26.68
vertex -18.2 -1.32 26.79
vertex -18.2 1.37 26.68
endloop
endfacet
facet normal -0 0.04 1
outer loop
vertex -20.4 1.37 26.68
vertex -20.4 -1.32 26.79
vertex -18.2 -1.32 26.79
endloop
endfacet
facet normal 0 0.25 0.97
outer loop
vertex -20.4 3.98 26
vertex -18.2 1.37 26.68
vertex -18.2 3.98 26
endloop
endfacet
facet normal -0 0.25 0.97
outer loop
vertex -20.4 3.98 26
vertex -20.4 1.37 26.68
vertex -18.2 1.37 26.68
endloop
endfacet
facet normal 0 -0.17 0.99
outer loop
vertex -20.4 -1.32 22.79
vertex -20.4 -3.98 22.33
vertex -18.2 -3.98 22.33
endloop
endfacet
facet normal -0 -0.17 0.99
outer loop
vertex -20.4 -1.32 22.79
vertex -18.2 -3.98 22.33
vertex -18.2 -1.32 22.79
endloop
endfacet
facet normal -0 0.04 1
outer loop
vertex -20.4 -1.32 22.79
vertex -18.2 -1.32 22.79
vertex -18.2 1.37 22.68
endloop
endfacet
facet normal -0 0.04 1
outer loop
vertex -20.4 1.37 22.68
vertex -20.4 -1.32 22.79
vertex -18.2 1.37 22.68
endloop
endfacet
facet normal -0 0.25 0.97
outer loop
vertex -20.4 3.98 22
vertex -18.2 1.37 22.68
vertex -18.2 3.98 22
endloop
endfacet
facet normal -0 0.25 0.97
outer loop
vertex -20.4 3.98 22
vertex -20.4 1.37 22.68
vertex -18.2 1.37 22.68
endloop
endfacet
facet normal 0 -0.17 0.99
outer loop
vertex -20.4 -1.32 18.79
vertex -20.4 -3.98 18.33
vertex -18.2 -3.98 18.33
endloop
endfacet
facet normal 0 -0.17 0.99
outer loop
vertex -20.4 -1.32 18.79
vertex -18.2 -3.98 18.33
vertex -18.2 -1.32 18.79
endloop
endfacet
facet normal -0 0.04 1
outer loop
vertex -20.4 -1.32 18.79
vertex -18.2 -1.32 18.79
vertex -18.2 1.37 18.68
endloop
endfacet
facet normal -0 0.04 1
outer loop
vertex -20.4 1.37 18.68
vertex -20.4 -1.32 18.79
vertex -18.2 1.37 18.68
endloop
endfacet
facet normal 0 0.25 0.97
outer loop
vertex -20.4 3.98 18
vertex -18.2 1.37 18.68
vertex -18.2 3.98 18
endloop
endfacet
facet normal -0 0.25 0.97
outer loop
vertex -20.4 3.98 18
vertex -20.4 1.37 18.68
vertex -18.2 1.37 18.68
endloop
endfacet
facet normal -0 -0.17 0.99
outer loop
vertex -20.4 -1.32 14.79
vertex -20.4 -3.98 14.33
vertex -18.2 -3.98 14.33
endloop
endfacet
facet normal 0 -0.17 0.99
outer loop
vertex -20.4 -1.32 14.79
vertex -18.2 -3.98 14.33
vertex -18.2 -1.32 14.79
endloop
endfacet
facet normal 0 0.04 1
outer loop
vertex -20.4 1.37 14.68
vertex -18.2 -1.32 14.79
vertex -18.2 1.37 14.68
endloop
endfacet
facet normal 0 0.25 0.97
outer loop
vertex -20.4 1.37 14.68
vertex -18.2 1.37 14.68
vertex -18.2 3.98 14
endloop
endfacet
facet normal -0 0.04 1
outer loop
vertex -20.4 1.37 14.68
vertex -20.4 -1.32 14.79
vertex -18.2 -1.32 14.79
endloop
endfacet
facet normal -0 0.25 0.97
outer loop
vertex -20.4 3.98 14
vertex -20.4 1.37 14.68
vertex -18.2 3.98 14
endloop
endfacet
facet normal 0 -0.16 0.99
outer loop
vertex -20.4 -3.79 10.39
vertex -18.2 -3.79 10.39
vertex -18.2 -1.38 10.79
endloop
endfacet
facet normal 0 0.03 1
outer loop
vertex -20.4 -1.38 10.79
vertex -18.2 -1.38 10.79
vertex -18.2 1.06 10.72
endloop
endfacet
facet normal 0 -0.16 0.99
outer loop
vertex -20.4 -1.38 10.79
vertex -20.4 -3.79 10.39
vertex -18.2 -1.38 10.79
endloop
endfacet
facet normal 0 0.22 0.98
outer loop
vertex -20.4 1.06 10.72
vertex -18.2 1.06 10.72
vertex -18.2 3.45 10.19
endloop
endfacet
facet normal 0 0.03 1
outer loop
vertex -20.4 1.06 10.72
vertex -20.4 -1.38 10.79
vertex -18.2 1.06 10.72
endloop
endfacet
facet normal 0 0.22 0.98
outer loop
vertex -20.4 3.45 10.19
vertex -20.4 1.06 10.72
vertex -18.2 3.45 10.19
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 -1.32 30.79
vertex -18.2 -3.98 30.33
vertex -18.2 -3.98 29.59
endloop
endfacet
facet normal 1 -0 0
outer loop
vertex -18.2 -1.37 28.91
vertex -18.2 -1.32 30.79
vertex -18.2 -3.98 29.59
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -18.2 1.37 30.68
vertex -18.2 -1.32 30.79
vertex -18.2 -1.37 28.91
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 1.32 28.8
vertex -18.2 1.37 30.68
vertex -18.2 -1.37 28.91
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -18.2 3.98 30
vertex -18.2 1.37 30.68
vertex -18.2 1.32 28.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -18.2 3.98 29.26
vertex -18.2 3.98 30
vertex -18.2 1.32 28.8
endloop
endfacet
facet normal 1 -0 0
outer loop
vertex -18.2 -1.32 26.79
vertex -18.2 -3.98 26.33
vertex -18.2 -3.98 25.59
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 -1.37 24.91
vertex -18.2 -1.32 26.79
vertex -18.2 -3.98 25.59
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -18.2 1.37 26.68
vertex -18.2 -1.32 26.79
vertex -18.2 -1.37 24.91
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 1.32 24.8
vertex -18.2 1.37 26.68
vertex -18.2 -1.37 24.91
endloop
endfacet
facet normal 1 -0 0
outer loop
vertex -18.2 3.98 26
vertex -18.2 1.37 26.68
vertex -18.2 1.32 24.8
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 3.98 25.26
vertex -18.2 3.98 26
vertex -18.2 1.32 24.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -18.2 -1.32 22.79
vertex -18.2 -3.98 22.33
vertex -18.2 -3.98 21.59
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 -1.37 20.91
vertex -18.2 -1.32 22.79
vertex -18.2 -3.98 21.59
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -18.2 1.37 22.68
vertex -18.2 -1.32 22.79
vertex -18.2 -1.37 20.91
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 1.32 20.8
vertex -18.2 1.37 22.68
vertex -18.2 -1.37 20.91
endloop
endfacet
facet normal 1 -0 0
outer loop
vertex -18.2 3.98 22
vertex -18.2 1.37 22.68
vertex -18.2 1.32 20.8
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 3.98 21.26
vertex -18.2 3.98 22
vertex -18.2 1.32 20.8
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 -1.32 18.79
vertex -18.2 -3.98 18.33
vertex -18.2 -3.98 17.59
endloop
endfacet
facet normal 1 -0 0
outer loop
vertex -18.2 -1.37 16.91
vertex -18.2 -1.32 18.79
vertex -18.2 -3.98 17.59
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -18.2 1.37 18.68
vertex -18.2 -1.32 18.79
vertex -18.2 -1.37 16.91
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 1.32 16.8
vertex -18.2 1.37 18.68
vertex -18.2 -1.37 16.91
endloop
endfacet
facet normal 1 -0 0
outer loop
vertex -18.2 3.98 18
vertex -18.2 1.37 18.68
vertex -18.2 1.32 16.8
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 3.98 17.26
vertex -18.2 3.98 18
vertex -18.2 1.32 16.8
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 -1.32 14.79
vertex -18.2 -3.98 14.33
vertex -18.2 -3.98 13.59
endloop
endfacet
facet normal 1 -0 0
outer loop
vertex -18.2 -1.37 12.91
vertex -18.2 -1.32 14.79
vertex -18.2 -3.98 13.59
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -18.2 1.37 14.68
vertex -18.2 -1.32 14.79
vertex -18.2 -1.37 12.91
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 1.32 12.8
vertex -18.2 1.37 14.68
vertex -18.2 -1.37 12.91
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -18.2 3.98 14
vertex -18.2 1.37 14.68
vertex -18.2 1.32 12.8
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 3.98 13.26
vertex -18.2 3.98 14
vertex -18.2 1.32 12.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -18.2 -1.18 8.88
vertex -18.2 -1.38 10.79
vertex -18.2 -3.79 10.39
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 -0.45 8.81
vertex -18.2 1.06 10.72
vertex -18.2 -1.38 10.79
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -18.2 -0.45 8.81
vertex -18.2 -1.38 10.79
vertex -18.2 -1.18 8.88
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 0.27 8.77
vertex -18.2 1.06 10.72
vertex -18.2 -0.45 8.81
endloop
endfacet
facet normal 1 0 -0
outer loop
vertex -18.2 1 8.78
vertex -18.2 1.06 10.72
vertex -18.2 0.27 8.77
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -18.2 3.45 10.19
vertex -18.2 1.06 10.72
vertex -18.2 1 8.78
endloop
endfacet
endsolid chuck_jaw
```
