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
| direct_belt | Belt straight from motor to spindle, 1100 rpm. Hidden in the lathe assembly | 1 |

The lathe assembly runs over the idler at the slowest standard speed, 365 rpm: motor small step to idler large step, then idler small step to spindle large step. For 1100 rpm, hide `motor_belt` and `spindle_belt` and show `direct_belt`.

| File | Part | Qty |
|---|---|---|
| motor_belt | Belt, motor to idler, 5 mm round | 1 |
| spindle_belt | Belt, idler to spindle, 5 mm round | 1 |
| idler_pulley | Three-step idler pulley | 1 |
| idler_bearing | Bearing, 6 x 19 x 6 | 2 |
| idler_bolt | Idler shaft bolt, M6 | 1 |
| idler_nut | Nut, M6 | 1 |
| idler_washer | Washer. The factory drawing shows two on the idler bolt, but my scanned idlers show none | 0 |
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
<td align="center" width="25%"><a href="accessories/1280-slow-speed-bracket/slow_speed_bracket_assembly.stl"><img src="accessories/1280-slow-speed-bracket/slow_speed_bracket_assembly.png" width="200" alt="Slow speed bracket"></a><br><sub>Slow speed bracket</sub></td>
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
| `1280-slow-speed-bracket` | Motor bracket with two idlers | Bracket, both idlers and screws, no belts |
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
| `1280-slow-speed-bracket` | slow_speed_bracket_assembly (open this to see it put together), motor_bracket_two_idler, slow_speed_idler_bolt (2), slow_speed_idler_nut (2), slow_speed_idler_disc (2). It also uses the lathe's idler_pulley (2), idler_bearing (4), idler_clamp_screw (2) and sleeve_clamp_screw |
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
| **Bed** | Bed bars and their screws, headstock clamp screw | Base: mounting hole spacing ([details](open_checks.md#base-mounting-hole-spacing))<br>Leadscrew: plain end, two lengths ([details](open_checks.md#leadscrew-plain-end-and-two-lengths))<br>Alignment pin and its nut: all of it ([#5](https://github.com/tricid/unimat-sl1000-db200-cad/issues/5)) |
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
| **Slow speed bracket** | Idler bolts and nuts | Bracket: idler bore, slit, screw recess. Cover discs: thickness and hole ([#6](https://github.com/tricid/unimat-sl1000-db200-cad/issues/6)) |
| **Power feed** | Nut | Everything else: drawn from Emco's drawing ([#17](https://github.com/tricid/unimat-sl1000-db200-cad/issues/17)) |
| **Lathe dog** | None | Dog and its screw: threaded hole, screw tip ([details](open_checks.md#lathe-dog-and-milling-table-clamp-a-few-small-details)) |

The numbers link to the [issue](https://github.com/tricid/unimat-sl1000-db200-cad/issues) for each check. The checks are all on the [open checks](open_checks.md) page too, with the size in the model, what I know so far, and what to measure. If you have one of these parts apart, a reading in its issue helps a lot. The notes on each size inside the `.sc` files say where it came from, and guesses are marked ESTIMATE or NOT MEASURED.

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
facet normal -0.78 -0.62 0.08
outer loop
vertex -42.31 -12.64 56.39
vertex -40.67 -11.95 77.1
vertex -41.28 -11.2 76.96
endloop
endfacet
facet normal -0.82 -0.57 0.08
outer loop
vertex -43.07 -11.64 55.77
vertex -42.31 -12.64 56.39
vertex -41.28 -11.2 76.96
endloop
endfacet
facet normal -0.94 -0.34 0.09
outer loop
vertex -43.07 -11.64 55.77
vertex -41.28 -11.2 76.96
vertex -41.55 -10.25 77.78
endloop
endfacet
facet normal -0.97 -0.23 0.08
outer loop
vertex -43.6 -10.89 51.54
vertex -43.07 -11.64 55.77
vertex -41.55 -10.25 77.78
endloop
endfacet
facet normal -0.93 -0.36 0.05
outer loop
vertex -43.6 -10.89 51.54
vertex -42.94 -12.58 51.65
vertex -43.07 -11.64 55.77
endloop
endfacet
facet normal -1 0.01 0.08
outer loop
vertex -43.6 -10.89 51.54
vertex -41.55 -10.25 77.78
vertex -41.57 -9.02 77.29
endloop
endfacet
facet normal -0.99 0.07 0.07
outer loop
vertex -43.52 -9.89 51.65
vertex -43.6 -10.89 51.54
vertex -41.57 -9.02 77.29
endloop
endfacet
facet normal -0.91 0.41 0.06
outer loop
vertex -43.08 -8.93 51.69
vertex -43.52 -9.89 51.65
vertex -41.57 -9.02 77.29
endloop
endfacet
facet normal -0.91 0.41 0.06
outer loop
vertex -43.08 -8.93 51.69
vertex -41.57 -9.02 77.29
vertex -41.17 -8.09 77.06
endloop
endfacet
facet normal 0.36 0.93 0.06
outer loop
vertex -0.19 41.82 98.65
vertex 0.67 42.7 80.8
vertex -0.29 43.07 80.8
endloop
endfacet
facet normal 0.4 0.91 0.06
outer loop
vertex -0.19 41.82 98.65
vertex 0.74 41.38 99.11
vertex 0.67 42.7 80.8
endloop
endfacet
facet normal 0.03 1 0.07
outer loop
vertex -0.96 41.83 99.56
vertex -0.29 43.07 80.8
vertex -1.31 43.1 80.8
endloop
endfacet
facet normal 0.09 0.99 0.07
outer loop
vertex -0.96 41.83 99.56
vertex -0.19 41.82 98.65
vertex -0.29 43.07 80.8
endloop
endfacet
facet normal -0.1 0.99 0.07
outer loop
vertex -1.67 41.82 98.65
vertex -0.96 41.83 99.56
vertex -1.31 43.1 80.8
endloop
endfacet
facet normal -0.3 0.95 0.06
outer loop
vertex -1.67 41.82 98.65
vertex -1.31 43.1 80.8
vertex -2.27 42.8 80.8
endloop
endfacet
facet normal -0.42 0.91 0.06
outer loop
vertex -2.57 41.34 99.59
vertex -1.67 41.82 98.65
vertex -2.27 42.8 80.8
endloop
endfacet
facet normal -0.6 0.8 0.05
outer loop
vertex -2.57 41.34 99.59
vertex -2.27 42.8 80.8
vertex -3.09 42.19 80.8
endloop
endfacet
facet normal -0.66 0.75 0.05
outer loop
vertex -3.18 40.86 98.86
vertex -2.57 41.34 99.59
vertex -3.09 42.19 80.8
endloop
endfacet
facet normal -0.16 0.12 -0.98
outer loop
vertex -2.37 40.81 48.73
vertex -32.16 0.53 48.68
vertex -33.1 1.24 48.92
endloop
endfacet
facet normal -0.19 0.14 -0.97
outer loop
vertex -3.26 40.6 48.87
vertex -2.37 40.81 48.73
vertex -33.1 1.24 48.92
endloop
endfacet
facet normal -0.43 0.32 -0.85
outer loop
vertex -3.79 41.02 49.21
vertex -33.1 1.24 48.92
vertex -33.76 1.74 49.44
endloop
endfacet
facet normal -0.36 0.27 -0.89
outer loop
vertex -3.79 41.02 49.21
vertex -3.26 40.6 48.87
vertex -33.1 1.24 48.92
endloop
endfacet
facet normal -0.6 0.45 -0.66
outer loop
vertex -4.34 41.39 49.83
vertex -33.76 1.74 49.44
vertex -34.17 2.05 50.03
endloop
endfacet
facet normal -0.55 0.41 -0.73
outer loop
vertex -4.34 41.39 49.83
vertex -3.79 41.02 49.21
vertex -33.76 1.74 49.44
endloop
endfacet
facet normal -0.71 0.54 -0.46
outer loop
vertex -4.08 42.53 50.68
vertex -34.17 2.05 50.03
vertex -34.45 2.26 50.71
endloop
endfacet
facet normal -0.7 0.52 -0.49
outer loop
vertex -4.08 42.53 50.68
vertex -4.34 41.39 49.83
vertex -34.17 2.05 50.03
endloop
endfacet
facet normal -0.78 0.59 -0.19
outer loop
vertex -4.8 41.88 51.54
vertex -34.45 2.26 50.71
vertex -34.56 2.34 51.4
endloop
endfacet
facet normal -0.78 0.59 -0.21
outer loop
vertex -4.8 41.88 51.54
vertex -4.08 42.53 50.68
vertex -34.45 2.26 50.71
endloop
endfacet
facet normal -0.8 0.6 -0.09
outer loop
vertex -4.8 41.88 51.54
vertex -34.56 2.34 51.4
vertex -43.08 -8.93 51.69
endloop
endfacet
facet normal -0.27 0.72 -0.63
outer loop
vertex -1.37 41.42 49
vertex -2.37 40.81 48.73
vertex -3.26 40.6 48.87
endloop
endfacet
facet normal 0.29 0.94 -0.17
outer loop
vertex -0.55 44.93 54.48
vertex 0.71 44.51 54.28
vertex 0.87 44.25 53.11
endloop
endfacet
facet normal -0.02 0.51 -0.86
outer loop
vertex -2.76 42.82 49.86
vertex -0.69 42.3 49.51
vertex -1.37 41.42 49
endloop
endfacet
facet normal -0.21 0.44 -0.87
outer loop
vertex -2.76 42.82 49.86
vertex -3.26 40.6 48.87
vertex -3.79 41.02 49.21
endloop
endfacet
facet normal -0.46 0.52 -0.72
outer loop
vertex -2.76 42.82 49.86
vertex -3.79 41.02 49.21
vertex -4.34 41.39 49.83
endloop
endfacet
facet normal -0.12 0.43 -0.9
outer loop
vertex -2.76 42.82 49.86
vertex -1.37 41.42 49
vertex -3.26 40.6 48.87
endloop
endfacet
facet normal 0.11 0.68 -0.73
outer loop
vertex -1.74 43.94 50.89
vertex 0.03 43.24 50.5
vertex -0.69 42.3 49.51
endloop
endfacet
facet normal 0.21 0.82 -0.53
outer loop
vertex -1.74 43.94 50.89
vertex 0.57 43.93 51.79
vertex 0.03 43.24 50.5
endloop
endfacet
facet normal 0.04 0.66 -0.75
outer loop
vertex -1.74 43.94 50.89
vertex -0.69 42.3 49.51
vertex -2.76 42.82 49.86
endloop
endfacet
facet normal 0.3 0.91 -0.29
outer loop
vertex -1.08 44.73 52.58
vertex 0.87 44.25 53.11
vertex 0.57 43.93 51.79
endloop
endfacet
facet normal 0.28 0.94 -0.18
outer loop
vertex -1.08 44.73 52.58
vertex -0.55 44.93 54.48
vertex 0.87 44.25 53.11
endloop
endfacet
facet normal -0.12 0.99 -0.07
outer loop
vertex -1.08 44.73 52.58
vertex -1.83 44.77 54.47
vertex -0.55 44.93 54.48
endloop
endfacet
facet normal 0.19 0.86 -0.48
outer loop
vertex -1.08 44.73 52.58
vertex 0.57 43.93 51.79
vertex -1.74 43.94 50.89
endloop
endfacet
facet normal -0.52 0.58 -0.63
outer loop
vertex -4.08 42.53 50.68
vertex -2.76 42.82 49.86
vertex -4.34 41.39 49.83
endloop
endfacet
facet normal -0.44 0.78 -0.44
outer loop
vertex -2.46 44.36 52.29
vertex -2.76 42.82 49.86
vertex -4.08 42.53 50.68
endloop
endfacet
facet normal -0.41 0.79 -0.45
outer loop
vertex -2.46 44.36 52.29
vertex -1.74 43.94 50.89
vertex -2.76 42.82 49.86
endloop
endfacet
facet normal -0.73 0.68 -0.09
outer loop
vertex -4.08 42.53 50.68
vertex -4.8 41.88 51.54
vertex -3.39 43.62 53.33
endloop
endfacet
facet normal -0.69 0.71 -0.11
outer loop
vertex -2.46 44.36 52.29
vertex -4.08 42.53 50.68
vertex -3.39 43.62 53.33
endloop
endfacet
facet normal -0.17 0.92 -0.36
outer loop
vertex -2.46 44.36 52.29
vertex -1.08 44.73 52.58
vertex -1.74 43.94 50.89
endloop
endfacet
facet normal -0.23 0.97 -0.11
outer loop
vertex -2.46 44.36 52.29
vertex -1.83 44.77 54.47
vertex -1.08 44.73 52.58
endloop
endfacet
facet normal -0.65 0.76 -0.05
outer loop
vertex -2.46 44.36 52.29
vertex -3.39 43.62 53.33
vertex -2.72 44.28 54.63
endloop
endfacet
facet normal -0.49 0.87 -0.02
outer loop
vertex -2.46 44.36 52.29
vertex -2.72 44.28 54.63
vertex -1.83 44.77 54.47
endloop
endfacet
facet normal -0.13 0.32 0.94
outer loop
vertex -0.65 40.18 101.27
vertex -1.8 39.86 101.22
vertex -0.9 39.5 101.47
endloop
endfacet
facet normal 0.28 0.91 0.3
outer loop
vertex 0.16 41.19 100.21
vertex 0.74 41.38 99.11
vertex -0.19 41.82 98.65
endloop
endfacet
facet normal 0.21 0.63 0.75
outer loop
vertex 0.16 41.19 100.21
vertex -0.65 40.18 101.27
vertex 0.25 40.39 100.85
endloop
endfacet
facet normal 0.35 0.89 0.28
outer loop
vertex 0.16 41.19 100.21
vertex -0.19 41.82 98.65
vertex -0.96 41.83 99.56
endloop
endfacet
facet normal -0.23 0.79 0.57
outer loop
vertex -2.57 41.34 99.59
vertex -2.2 40.74 100.58
vertex -0.96 41.83 99.56
endloop
endfacet
facet normal -0.28 0.94 0.21
outer loop
vertex -2.57 41.34 99.59
vertex -0.96 41.83 99.56
vertex -1.67 41.82 98.65
endloop
endfacet
facet normal 0.01 0.72 0.69
outer loop
vertex -0.65 40.18 101.27
vertex 0.16 41.19 100.21
vertex -0.96 41.83 99.56
endloop
endfacet
facet normal -0.18 0.52 0.83
outer loop
vertex -0.65 40.18 101.27
vertex -2.2 40.74 100.58
vertex -1.8 39.86 101.22
endloop
endfacet
facet normal -0.05 0.71 0.7
outer loop
vertex -0.65 40.18 101.27
vertex -0.96 41.83 99.56
vertex -2.2 40.74 100.58
endloop
endfacet
facet normal 0.01 0.1 0.99
outer loop
vertex -0.9 39.5 101.47
vertex -4.9 33.72 102.12
vertex -4.05 34.87 101.99
endloop
endfacet
facet normal 0.05 0.08 1
outer loop
vertex -21.12 12.34 104.59
vertex -4.9 33.72 102.12
vertex -0.9 39.5 101.47
endloop
endfacet
facet normal -0.17 0.24 0.96
outer loop
vertex -21.92 12.93 104.32
vertex -0.9 39.5 101.47
vertex -1.8 39.86 101.22
endloop
endfacet
facet normal -0.16 0.23 0.96
outer loop
vertex -21.92 12.93 104.32
vertex -21.12 12.34 104.59
vertex -0.9 39.5 101.47
endloop
endfacet
facet normal -0.41 0.4 0.82
outer loop
vertex -22.59 13.35 103.79
vertex -1.8 39.86 101.22
vertex -2.2 40.74 100.58
endloop
endfacet
facet normal -0.4 0.4 0.82
outer loop
vertex -22.59 13.35 103.79
vertex -21.92 12.93 104.32
vertex -1.8 39.86 101.22
endloop
endfacet
facet normal -0.63 0.54 0.56
outer loop
vertex -23.03 13.61 103.16
vertex -2.2 40.74 100.58
vertex -2.57 41.34 99.59
endloop
endfacet
facet normal -0.59 0.51 0.62
outer loop
vertex -23.03 13.61 103.16
vertex -22.59 13.35 103.79
vertex -2.2 40.74 100.58
endloop
endfacet
facet normal -0.7 0.57 0.42
outer loop
vertex -23.31 13.74 102.51
vertex -23.03 13.61 103.16
vertex -2.57 41.34 99.59
endloop
endfacet
facet normal -0.76 0.6 0.24
outer loop
vertex -23.31 13.74 102.51
vertex -2.57 41.34 99.59
vertex -3.18 40.86 98.86
endloop
endfacet
facet normal -0.78 0.6 0.16
outer loop
vertex -24.25 12.72 101.76
vertex -23.31 13.74 102.51
vertex -3.18 40.86 98.86
endloop
endfacet
facet normal -0.23 0.13 0.96
outer loop
vertex -21.92 12.93 104.32
vertex -21.69 11.13 104.61
vertex -21.12 12.34 104.59
endloop
endfacet
facet normal -0.34 0.11 0.93
outer loop
vertex -22.48 10.09 104.44
vertex -21.69 11.13 104.61
vertex -21.92 12.93 104.32
endloop
endfacet
facet normal -0.8 0.42 0.43
outer loop
vertex -24.25 12.72 101.76
vertex -23.03 13.61 103.16
vertex -23.31 13.74 102.51
endloop
endfacet
facet normal -0.59 -0.12 0.8
outer loop
vertex -26.15 7.38 101.83
vertex -25.06 7.08 102.59
vertex -23.98 8.14 103.55
endloop
endfacet
facet normal -0.39 -0.02 0.92
outer loop
vertex -24.52 10.31 103.57
vertex -23.25 9.09 104.09
vertex -22.48 10.09 104.44
endloop
endfacet
facet normal -0.48 -0.13 0.87
outer loop
vertex -24.52 10.31 103.57
vertex -23.98 8.14 103.55
vertex -23.25 9.09 104.09
endloop
endfacet
facet normal -0.38 0.11 0.92
outer loop
vertex -24.52 10.31 103.57
vertex -22.48 10.09 104.44
vertex -21.92 12.93 104.32
endloop
endfacet
facet normal -0.58 -0.15 0.8
outer loop
vertex -24.52 10.31 103.57
vertex -26.15 7.38 101.83
vertex -23.98 8.14 103.55
endloop
endfacet
facet normal -0.53 0.19 0.82
outer loop
vertex -24.97 11.09 102.79
vertex -21.92 12.93 104.32
vertex -22.59 13.35 103.79
endloop
endfacet
facet normal -0.66 0.41 0.63
outer loop
vertex -24.97 11.09 102.79
vertex -22.59 13.35 103.79
vertex -23.03 13.61 103.16
endloop
endfacet
facet normal -0.77 0.55 0.33
outer loop
vertex -24.97 11.09 102.79
vertex -23.03 13.61 103.16
vertex -24.25 12.72 101.76
endloop
endfacet
facet normal -0.59 0.38 0.72
outer loop
vertex -24.97 11.09 102.79
vertex -24.52 10.31 103.57
vertex -21.92 12.93 104.32
endloop
endfacet
facet normal -0.83 0.52 0.22
outer loop
vertex -26.47 9.42 101.19
vertex -24.25 12.72 101.76
vertex -26.46 9.89 100.12
endloop
endfacet
facet normal -0.32 0.24 0.92
outer loop
vertex -26.47 9.42 101.19
vertex -26.53 8.14 101.5
vertex -26.15 7.38 101.83
endloop
endfacet
facet normal -0.79 0.14 0.6
outer loop
vertex -26.47 9.42 101.19
vertex -24.52 10.31 103.57
vertex -24.97 11.09 102.79
endloop
endfacet
facet normal -0.82 0.51 0.24
outer loop
vertex -26.47 9.42 101.19
vertex -24.97 11.09 102.79
vertex -24.25 12.72 101.76
endloop
endfacet
facet normal -0.78 0.07 0.62
outer loop
vertex -26.47 9.42 101.19
vertex -26.15 7.38 101.83
vertex -24.52 10.31 103.57
endloop
endfacet
facet normal -0.6 -0.41 0.69
outer loop
vertex -40.28 -11.4 78.67
vertex -25.06 7.08 102.59
vertex -26.15 7.38 101.83
endloop
endfacet
facet normal -0.61 -0.39 0.69
outer loop
vertex -40.84 -10.5 78.68
vertex -40.28 -11.4 78.67
vertex -26.15 7.38 101.83
endloop
endfacet
facet normal -0.79 -0.13 0.6
outer loop
vertex -40.84 -10.5 78.68
vertex -26.15 7.38 101.83
vertex -26.53 8.14 101.5
endloop
endfacet
facet normal -0.8 -0.12 0.59
outer loop
vertex -41.55 -10.25 77.78
vertex -40.84 -10.5 78.68
vertex -26.53 8.14 101.5
endloop
endfacet
facet normal -0.88 0.15 0.45
outer loop
vertex -41.32 -9.19 78.05
vertex -26.53 8.14 101.5
vertex -26.47 9.42 101.19
endloop
endfacet
facet normal -0.86 0.06 0.5
outer loop
vertex -41.32 -9.19 78.05
vertex -41.55 -10.25 77.78
vertex -26.53 8.14 101.5
endloop
endfacet
facet normal -0.89 0.27 0.36
outer loop
vertex -41.57 -9.02 77.29
vertex -41.32 -9.19 78.05
vertex -26.47 9.42 101.19
endloop
endfacet
facet normal -0.87 0.46 0.19
outer loop
vertex -41.17 -8.09 77.06
vertex -26.47 9.42 101.19
vertex -26.46 9.89 100.12
endloop
endfacet
facet normal -0.88 0.43 0.22
outer loop
vertex -41.17 -8.09 77.06
vertex -41.57 -9.02 77.29
vertex -26.47 9.42 101.19
endloop
endfacet
facet normal -0.84 -0.42 0.35
outer loop
vertex -40.67 -11.95 77.1
vertex -40.33 -11.96 77.89
vertex -40.28 -11.4 78.67
endloop
endfacet
facet normal -0.78 -0.49 0.4
outer loop
vertex -41.28 -11.2 76.96
vertex -40.28 -11.4 78.67
vertex -40.84 -10.5 78.68
endloop
endfacet
facet normal -0.75 -0.54 0.38
outer loop
vertex -41.28 -11.2 76.96
vertex -40.67 -11.95 77.1
vertex -40.28 -11.4 78.67
endloop
endfacet
facet normal -0.94 0.12 0.33
outer loop
vertex -41.57 -9.02 77.29
vertex -41.55 -10.25 77.78
vertex -41.32 -9.19 78.05
endloop
endfacet
facet normal -0.72 -0.56 0.41
outer loop
vertex -41.55 -10.25 77.78
vertex -41.28 -11.2 76.96
vertex -40.84 -10.5 78.68
endloop
endfacet
facet normal -0.15 -0.54 0.83
outer loop
vertex 14.66 -22.69 102.35
vertex 14.44 -20.81 103.55
vertex 13.78 -21.71 102.84
endloop
endfacet
facet normal -0.23 -0.59 0.77
outer loop
vertex 14.66 -22.69 102.35
vertex 13.78 -21.71 102.84
vertex 13.41 -22.65 102.01
endloop
endfacet
facet normal 0.27 -0.73 0.63
outer loop
vertex 16.07 -21.19 103.48
vertex 14.66 -22.69 102.35
vertex 15.36 -23.25 101.41
endloop
endfacet
facet normal -0.09 -0.54 0.83
outer loop
vertex 16.07 -21.19 103.48
vertex 14.44 -20.81 103.55
vertex 14.66 -22.69 102.35
endloop
endfacet
facet normal -0.07 -0.45 0.89
outer loop
vertex 16.07 -21.19 103.48
vertex 15.15 -19.85 104.09
vertex 14.44 -20.81 103.55
endloop
endfacet
facet normal 0.05 -0.35 0.93
outer loop
vertex 17.22 -19.63 104.07
vertex 15.9 -18.83 104.44
vertex 15.15 -19.85 104.09
endloop
endfacet
facet normal 0.4 -0.57 0.72
outer loop
vertex 17.22 -19.63 104.07
vertex 16.07 -21.19 103.48
vertex 17.3 -20.93 103
endloop
endfacet
facet normal 0.05 -0.39 0.92
outer loop
vertex 17.22 -19.63 104.07
vertex 15.15 -19.85 104.09
vertex 16.07 -21.19 103.48
endloop
endfacet
facet normal 0.51 -0.44 0.74
outer loop
vertex 17.22 -19.63 104.07
vertex 19.33 -18.26 103.41
vertex 18.81 -17.71 104.1
endloop
endfacet
facet normal 0.39 -0.34 0.86
outer loop
vertex 17.31 -18.16 104.61
vertex 17.22 -19.63 104.07
vertex 18.81 -17.71 104.1
endloop
endfacet
facet normal 0.05 -0.35 0.94
outer loop
vertex 17.31 -18.16 104.61
vertex 15.9 -18.83 104.44
vertex 17.22 -19.63 104.07
endloop
endfacet
facet normal 0.38 -0.71 0.59
outer loop
vertex 16.55 -22.63 101.42
vertex 17.3 -20.93 103
vertex 16.07 -21.19 103.48
endloop
endfacet
facet normal 0.67 -0.64 0.37
outer loop
vertex 16.55 -22.63 101.42
vertex 17.88 -21.2 101.5
vertex 17.3 -20.93 103
endloop
endfacet
facet normal 0.37 -0.72 0.59
outer loop
vertex 16.55 -22.63 101.42
vertex 16.07 -21.19 103.48
vertex 15.36 -23.25 101.41
endloop
endfacet
facet normal 0.56 -0.51 0.66
outer loop
vertex 18.88 -19.58 102.7
vertex 17.22 -19.63 104.07
vertex 17.3 -20.93 103
endloop
endfacet
facet normal 0.55 -0.53 0.64
outer loop
vertex 18.88 -19.58 102.7
vertex 19.33 -18.26 103.41
vertex 17.22 -19.63 104.07
endloop
endfacet
facet normal 0.64 -0.67 0.37
outer loop
vertex 18.88 -19.58 102.7
vertex 17.3 -20.93 103
vertex 17.88 -21.2 101.5
endloop
endfacet
facet normal -0.11 -0.94 -0.33
outer loop
vertex 1.56 -44.92 51.54
vertex -0.25 -44.75 51.67
vertex 1.96 -44.53 50.31
endloop
endfacet
facet normal 0.37 -0.91 -0.17
outer loop
vertex 2.49 -44.56 51.65
vertex 1.56 -44.92 51.54
vertex 1.96 -44.53 50.31
endloop
endfacet
facet normal 0.63 -0.73 -0.27
outer loop
vertex 2.49 -44.56 51.65
vertex 1.96 -44.53 50.31
vertex 3.26 -43.91 51.7
endloop
endfacet
facet normal 0.08 0.06 1
outer loop
vertex 38.34 10.11 101.45
vertex 35.01 6.52 101.91
vertex 33.83 4.59 102.11
endloop
endfacet
facet normal 0.21 -0.05 0.98
outer loop
vertex 38.34 10.11 101.45
vertex 17.69 -16.91 104.59
vertex 17.31 -18.16 104.61
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 38.34 10.11 101.45
vertex 33.83 4.59 102.11
vertex 17.69 -16.91 104.59
endloop
endfacet
facet normal 0.36 -0.17 0.92
outer loop
vertex 38.82 9.26 101.22
vertex 17.31 -18.16 104.61
vertex 18.81 -17.71 104.1
endloop
endfacet
facet normal 0.28 -0.1 0.95
outer loop
vertex 38.82 9.26 101.22
vertex 38.34 10.11 101.45
vertex 17.31 -18.16 104.61
endloop
endfacet
facet normal 0.58 -0.36 0.73
outer loop
vertex 39.77 9.11 100.58
vertex 18.81 -17.71 104.1
vertex 19.33 -18.26 103.41
endloop
endfacet
facet normal 0.5 -0.29 0.81
outer loop
vertex 39.77 9.11 100.58
vertex 38.82 9.26 101.22
vertex 18.81 -17.71 104.1
endloop
endfacet
facet normal 0.73 -0.5 0.47
outer loop
vertex 40.45 8.92 99.59
vertex 19.33 -18.26 103.41
vertex 18.88 -19.58 102.7
endloop
endfacet
facet normal 0.69 -0.46 0.56
outer loop
vertex 40.45 8.92 99.59
vertex 39.77 9.11 100.58
vertex 19.33 -18.26 103.41
endloop
endfacet
facet normal 0.8 -0.59 0.13
outer loop
vertex 40.16 8.2 98.86
vertex 18.88 -19.58 102.7
vertex 17.88 -21.2 101.5
endloop
endfacet
facet normal 0.79 -0.57 0.25
outer loop
vertex 40.16 8.2 98.86
vertex 40.45 8.92 99.59
vertex 18.88 -19.58 102.7
endloop
endfacet
facet normal 0.4 -0.02 0.92
outer loop
vertex 38.85 10.48 101.24
vertex 38.34 10.11 101.45
vertex 38.82 9.26 101.22
endloop
endfacet
facet normal 0.98 -0.01 0.21
outer loop
vertex 40.45 8.92 99.59
vertex 40.66 9.92 98.65
vertex 40.47 10.6 99.56
endloop
endfacet
facet normal 0.82 0 0.57
outer loop
vertex 40.45 8.92 99.59
vertex 40.47 10.6 99.56
vertex 39.77 9.11 100.58
endloop
endfacet
facet normal 0.76 0.58 0.29
outer loop
vertex 39.54 11.47 100.27
vertex 40.47 10.6 99.56
vertex 40.26 11.34 98.65
endloop
endfacet
facet normal 0.76 0.57 0.29
outer loop
vertex 39.54 11.47 100.27
vertex 40.26 11.34 98.65
vertex 39.64 12.08 98.82
endloop
endfacet
facet normal 0.51 0.39 0.76
outer loop
vertex 39.54 11.47 100.27
vertex 38.72 11.31 100.9
vertex 38.85 10.48 101.24
endloop
endfacet
facet normal 0.74 0.6 0.3
outer loop
vertex 39.54 11.47 100.27
vertex 39.64 12.08 98.82
vertex 39.32 12.11 99.55
endloop
endfacet
facet normal 0.7 0.19 0.69
outer loop
vertex 38.85 10.48 101.24
vertex 40.47 10.6 99.56
vertex 39.54 11.47 100.27
endloop
endfacet
facet normal 0.56 -0.03 0.83
outer loop
vertex 38.85 10.48 101.24
vertex 38.82 9.26 101.22
vertex 39.77 9.11 100.58
endloop
endfacet
facet normal 0.71 0.14 0.69
outer loop
vertex 38.85 10.48 101.24
vertex 39.77 9.11 100.58
vertex 40.47 10.6 99.56
endloop
endfacet
facet normal 0.78 0.62 0.06
outer loop
vertex 42.58 12.93 54.51
vertex 40.93 12.46 79.3
vertex 41.54 11.7 79.3
endloop
endfacet
facet normal 0.72 0.69 0.06
outer loop
vertex 42.96 12.62 53.6
vertex 42.58 12.93 54.51
vertex 41.54 11.7 79.3
endloop
endfacet
facet normal 0.94 0.34 0.07
outer loop
vertex 43.41 11.61 54.61
vertex 41.54 11.7 79.3
vertex 41.89 10.72 79.3
endloop
endfacet
facet normal 0.89 0.46 0.07
outer loop
vertex 43.41 11.61 54.61
vertex 42.96 12.62 53.6
vertex 41.54 11.7 79.3
endloop
endfacet
facet normal 1 -0.01 0.07
outer loop
vertex 43.6 10.56 53.38
vertex 41.89 10.72 79.3
vertex 41.88 9.69 79.3
endloop
endfacet
facet normal 0.99 0.1 0.06
outer loop
vertex 43.6 10.56 53.38
vertex 43.41 11.61 54.61
vertex 41.89 10.72 79.3
endloop
endfacet
facet normal 0.94 -0.34 0.06
outer loop
vertex 43.32 9.59 54.6
vertex 41.88 9.69 79.3
vertex 41.52 8.7 79.3
endloop
endfacet
facet normal 0.98 -0.21 0.06
outer loop
vertex 43.32 9.59 54.6
vertex 43.6 10.56 53.38
vertex 41.88 9.69 79.3
endloop
endfacet
facet normal 0.85 -0.52 0.04
outer loop
vertex 42.87 8.74 53.19
vertex 43.32 9.59 54.6
vertex 41.52 8.7 79.3
endloop
endfacet
facet normal 0.93 -0.36 -0.08
outer loop
vertex 43.6 10.56 53.38
vertex 43.32 9.59 54.6
vertex 42.87 8.74 53.19
endloop
endfacet
facet normal 0.92 -0.35 -0.16
outer loop
vertex 43.6 10.56 53.38
vertex 42.87 8.74 53.19
vertex 42.93 9.75 51.31
endloop
endfacet
facet normal 0.71 0.62 -0.35
outer loop
vertex 42.96 12.62 53.6
vertex 42.05 12.52 51.56
vertex 42.25 12.93 52.7
endloop
endfacet
facet normal 0.95 0.31 -0.12
outer loop
vertex 42.96 12.62 53.6
vertex 43.41 11.61 54.61
vertex 43.6 10.56 53.38
endloop
endfacet
facet normal 0.93 0.31 -0.21
outer loop
vertex 42.88 11.46 51.55
vertex 42.96 12.62 53.6
vertex 43.6 10.56 53.38
endloop
endfacet
facet normal 0.73 0.58 -0.36
outer loop
vertex 42.88 11.46 51.55
vertex 42.05 12.52 51.56
vertex 42.96 12.62 53.6
endloop
endfacet
facet normal 0.94 0.07 -0.33
outer loop
vertex 42.88 11.46 51.55
vertex 43.6 10.56 53.38
vertex 42.93 9.75 51.31
endloop
endfacet
facet normal 0.85 0.1 -0.51
outer loop
vertex 42.05 10.34 49.96
vertex 42.88 11.46 51.55
vertex 42.93 9.75 51.31
endloop
endfacet
facet normal 0.63 0.5 -0.59
outer loop
vertex 42.88 11.46 51.55
vertex 41.46 11.81 50.32
vertex 42.05 12.52 51.56
endloop
endfacet
facet normal 0.86 -0.47 -0.2
outer loop
vertex 42.16 8.5 50.35
vertex 41.66 7.04 51.63
vertex 41.42 7.03 50.61
endloop
endfacet
facet normal 0.87 -0.46 -0.18
outer loop
vertex 42.16 8.5 50.35
vertex 42.87 8.74 53.19
vertex 41.66 7.04 51.63
endloop
endfacet
facet normal 0.89 -0.41 -0.19
outer loop
vertex 42.16 8.5 50.35
vertex 42.93 9.75 51.31
vertex 42.87 8.74 53.19
endloop
endfacet
facet normal 0.71 -0.45 -0.54
outer loop
vertex 42.16 8.5 50.35
vertex 41.42 7.03 50.61
vertex 40.91 7.36 49.66
endloop
endfacet
facet normal 0.65 0.42 -0.63
outer loop
vertex 42.05 10.34 49.96
vertex 41.46 11.81 50.32
vertex 42.88 11.46 51.55
endloop
endfacet
facet normal 0.82 -0.07 -0.57
outer loop
vertex 42.05 10.34 49.96
vertex 42.93 9.75 51.31
vertex 42.16 8.5 50.35
endloop
endfacet
facet normal 0.48 0.39 -0.79
outer loop
vertex 42.05 10.34 49.96
vertex 40.73 10.8 49.38
vertex 41.46 11.81 50.32
endloop
endfacet
facet normal 0.59 -0.24 -0.77
outer loop
vertex 40.53 9.14 48.83
vertex 40.91 7.36 49.66
vertex 40.35 7.77 49.11
endloop
endfacet
facet normal 0.62 -0.22 -0.76
outer loop
vertex 40.53 9.14 48.83
vertex 42.16 8.5 50.35
vertex 40.91 7.36 49.66
endloop
endfacet
facet normal 0.65 -0.12 -0.75
outer loop
vertex 40.53 9.14 48.83
vertex 42.05 10.34 49.96
vertex 42.16 8.5 50.35
endloop
endfacet
facet normal 0.46 0.23 -0.86
outer loop
vertex 40.53 9.14 48.83
vertex 40.73 10.8 49.38
vertex 42.05 10.34 49.96
endloop
endfacet
facet normal 0.37 -0.86 0.34
outer loop
vertex 2.53 -42.26 78.07
vertex 1.6 -42.77 77.79
vertex 2.8 -42.45 77.29
endloop
endfacet
facet normal -0.28 -0.88 0.38
outer loop
vertex 0.11 -41.9 78.62
vertex -0.29 -42.37 77.22
vertex 0.62 -42.77 76.96
endloop
endfacet
facet normal -0.23 -0.89 0.4
outer loop
vertex 0.11 -41.9 78.62
vertex 0.62 -42.77 76.96
vertex 1.16 -42.14 78.69
endloop
endfacet
facet normal -0.28 -0.88 0.38
outer loop
vertex -0.34 -42.04 77.96
vertex -0.29 -42.37 77.22
vertex 0.11 -41.9 78.62
endloop
endfacet
facet normal -0.35 -0.84 0.42
outer loop
vertex 1.6 -42.77 77.79
vertex 1.16 -42.14 78.69
vertex 0.62 -42.77 76.96
endloop
endfacet
facet normal -0.2 -0.7 0.69
outer loop
vertex 14.66 -22.69 102.35
vertex 0.11 -41.9 78.62
vertex 1.16 -42.14 78.69
endloop
endfacet
facet normal -0.21 -0.69 0.69
outer loop
vertex 14.66 -22.69 102.35
vertex 13.41 -22.65 102.01
vertex 0.11 -41.9 78.62
endloop
endfacet
facet normal 0.09 -0.79 0.6
outer loop
vertex 14.66 -22.69 102.35
vertex 1.16 -42.14 78.69
vertex 1.6 -42.77 77.79
endloop
endfacet
facet normal 0.3 -0.81 0.5
outer loop
vertex 15.36 -23.25 101.41
vertex 1.6 -42.77 77.79
vertex 2.53 -42.26 78.07
endloop
endfacet
facet normal 0.14 -0.8 0.58
outer loop
vertex 15.36 -23.25 101.41
vertex 14.66 -22.69 102.35
vertex 1.6 -42.77 77.79
endloop
endfacet
facet normal 0.42 -0.8 0.43
outer loop
vertex 16.55 -22.63 101.42
vertex 15.36 -23.25 101.41
vertex 2.53 -42.26 78.07
endloop
endfacet
facet normal 0.5 -0.79 0.36
outer loop
vertex 16.55 -22.63 101.42
vertex 2.53 -42.26 78.07
vertex 2.8 -42.45 77.29
endloop
endfacet
facet normal 0.66 -0.72 0.21
outer loop
vertex 16.55 -22.63 101.42
vertex 2.8 -42.45 77.29
vertex 3.57 -41.81 77.06
endloop
endfacet
facet normal 0.72 -0.68 0.15
outer loop
vertex 17.88 -21.2 101.5
vertex 16.55 -22.63 101.42
vertex 3.57 -41.81 77.06
endloop
endfacet
facet normal 0.2 0.26 0.94
outer loop
vertex -0.65 40.18 101.27
vertex 38.34 10.11 101.45
vertex 38.85 10.48 101.24
endloop
endfacet
facet normal 0.17 0.22 0.96
outer loop
vertex -0.65 40.18 101.27
vertex -0.9 39.5 101.47
vertex 38.34 10.11 101.45
endloop
endfacet
facet normal 0.3 0.4 0.86
outer loop
vertex -0.65 40.18 101.27
vertex 38.85 10.48 101.24
vertex 38.72 11.31 100.9
endloop
endfacet
facet normal 0.31 0.41 0.86
outer loop
vertex 0.25 40.39 100.85
vertex -0.65 40.18 101.27
vertex 38.72 11.31 100.9
endloop
endfacet
facet normal 0.43 0.57 0.7
outer loop
vertex 0.25 40.39 100.85
vertex 38.72 11.31 100.9
vertex 39.54 11.47 100.27
endloop
endfacet
facet normal 0.44 0.59 0.67
outer loop
vertex 0.16 41.19 100.21
vertex 0.25 40.39 100.85
vertex 39.54 11.47 100.27
endloop
endfacet
facet normal 0.53 0.71 0.47
outer loop
vertex 0.16 41.19 100.21
vertex 39.54 11.47 100.27
vertex 39.32 12.11 99.55
endloop
endfacet
facet normal 0.55 0.73 0.41
outer loop
vertex 0.74 41.38 99.11
vertex 0.16 41.19 100.21
vertex 39.32 12.11 99.55
endloop
endfacet
facet normal 0.59 0.78 0.23
outer loop
vertex 0.74 41.38 99.11
vertex 39.32 12.11 99.55
vertex 39.64 12.08 98.82
endloop
endfacet
facet normal -0.39 -0.52 0.76
outer loop
vertex 13.78 -21.71 102.84
vertex 10.49 -20.31 102.12
vertex 13.41 -22.65 102.01
endloop
endfacet
facet normal -0.39 -0.51 0.77
outer loop
vertex -22.41 4.49 102.12
vertex 10.49 -20.31 102.12
vertex 13.78 -21.71 102.84
endloop
endfacet
facet normal -0.32 -0.43 0.84
outer loop
vertex -25.06 7.08 102.59
vertex 13.78 -21.71 102.84
vertex 14.44 -20.81 103.55
endloop
endfacet
facet normal -0.42 -0.56 0.72
outer loop
vertex -25.06 7.08 102.59
vertex -22.41 4.49 102.12
vertex 13.78 -21.71 102.84
endloop
endfacet
facet normal -0.25 -0.33 0.91
outer loop
vertex -23.98 8.14 103.55
vertex 14.44 -20.81 103.55
vertex 15.15 -19.85 104.09
endloop
endfacet
facet normal -0.32 -0.43 0.84
outer loop
vertex -23.98 8.14 103.55
vertex -25.06 7.08 102.59
vertex 14.44 -20.81 103.55
endloop
endfacet
facet normal -0.16 -0.21 0.96
outer loop
vertex -23.25 9.09 104.09
vertex 15.15 -19.85 104.09
vertex 15.9 -18.83 104.44
endloop
endfacet
facet normal -0.25 -0.33 0.91
outer loop
vertex -23.25 9.09 104.09
vertex -23.98 8.14 103.55
vertex 15.15 -19.85 104.09
endloop
endfacet
facet normal -0.16 -0.21 0.96
outer loop
vertex -22.48 10.09 104.44
vertex -23.25 9.09 104.09
vertex 15.9 -18.83 104.44
endloop
endfacet
facet normal -0.07 -0.1 0.99
outer loop
vertex -21.69 11.13 104.61
vertex 15.9 -18.83 104.44
vertex 17.31 -18.16 104.61
endloop
endfacet
facet normal 0.01 0.01 1
outer loop
vertex -21.69 11.13 104.61
vertex 17.31 -18.16 104.61
vertex 17.69 -16.91 104.59
endloop
endfacet
facet normal -0.08 -0.1 0.99
outer loop
vertex -21.69 11.13 104.61
vertex -22.48 10.09 104.44
vertex 15.9 -18.83 104.44
endloop
endfacet
facet normal 0.01 0.01 1
outer loop
vertex -21.12 12.34 104.59
vertex -21.69 11.13 104.61
vertex 17.69 -16.91 104.59
endloop
endfacet
facet normal -0.57 -0.76 0.3
outer loop
vertex -40.33 -11.96 77.89
vertex -0.29 -42.37 77.22
vertex -0.34 -42.04 77.96
endloop
endfacet
facet normal -0.58 -0.77 0.24
outer loop
vertex -40.33 -11.96 77.89
vertex -40.67 -11.95 77.1
vertex -0.29 -42.37 77.22
endloop
endfacet
facet normal -0.52 -0.69 0.5
outer loop
vertex -40.33 -11.96 77.89
vertex -0.34 -42.04 77.96
vertex 0.11 -41.9 78.62
endloop
endfacet
facet normal -0.51 -0.68 0.52
outer loop
vertex -40.28 -11.4 78.67
vertex -40.33 -11.96 77.89
vertex 0.11 -41.9 78.62
endloop
endfacet
facet normal -0.89 -0.37 -0.28
outer loop
vertex -43.6 -10.89 51.54
vertex -43.3 -10.6 50.19
vertex -42.94 -12.58 51.65
endloop
endfacet
facet normal -0.98 0.1 -0.2
outer loop
vertex -43.52 -9.89 51.65
vertex -43.3 -10.6 50.19
vertex -43.6 -10.89 51.54
endloop
endfacet
facet normal -0.85 0.41 -0.33
outer loop
vertex -43.08 -8.93 51.69
vertex -43.3 -10.6 50.19
vertex -43.52 -9.89 51.65
endloop
endfacet
facet normal 0.18 -0.13 -0.97
outer loop
vertex 10.01 -31.24 48.79
vertex 39.77 8.93 48.72
vertex 40.53 9.14 48.83
endloop
endfacet
facet normal 0.09 -0.07 -0.99
outer loop
vertex 10.01 -31.24 48.79
vertex 9.38 -30.76 48.7
vertex 39.77 8.93 48.72
endloop
endfacet
facet normal 0.3 -0.23 -0.92
outer loop
vertex 10.01 -31.24 48.79
vertex 40.53 9.14 48.83
vertex 40.35 7.77 49.11
endloop
endfacet
facet normal 0.32 -0.24 -0.91
outer loop
vertex 10.71 -31.77 49.18
vertex 10.01 -31.24 48.79
vertex 40.35 7.77 49.11
endloop
endfacet
facet normal 0.5 -0.37 -0.78
outer loop
vertex 10.71 -31.77 49.18
vertex 40.35 7.77 49.11
vertex 40.91 7.36 49.66
endloop
endfacet
facet normal 0.54 -0.41 -0.74
outer loop
vertex 11.28 -32.2 49.83
vertex 10.71 -31.77 49.18
vertex 40.91 7.36 49.66
endloop
endfacet
facet normal 0.67 -0.51 -0.54
outer loop
vertex 11.28 -32.2 49.83
vertex 40.91 7.36 49.66
vertex 41.42 7.03 50.61
endloop
endfacet
facet normal 0.7 -0.52 -0.49
outer loop
vertex 11.66 -32.48 50.67
vertex 11.28 -32.2 49.83
vertex 41.42 7.03 50.61
endloop
endfacet
facet normal 0.79 -0.59 -0.18
outer loop
vertex 11.78 -32.58 51.4
vertex 41.42 7.03 50.61
vertex 41.66 7.04 51.63
endloop
endfacet
facet normal 0.78 -0.59 -0.21
outer loop
vertex 11.78 -32.58 51.4
vertex 11.66 -32.48 50.67
vertex 41.42 7.03 50.61
endloop
endfacet
facet normal 0.8 -0.6 -0.05
outer loop
vertex 3.26 -43.91 51.7
vertex 11.78 -32.58 51.4
vertex 41.66 7.04 51.63
endloop
endfacet
facet normal -0.38 -0.92 0.08
outer loop
vertex 0.62 -42.77 76.96
vertex -0.29 -42.37 77.22
vertex -0.34 -44.26 56.39
endloop
endfacet
facet normal -0.09 -0.99 0.06
outer loop
vertex 1.56 -44.92 51.54
vertex 0.81 -44.6 55.77
vertex -0.25 -44.75 51.67
endloop
endfacet
facet normal -0.24 -0.97 0.08
outer loop
vertex 0.62 -42.77 76.96
vertex -0.34 -44.26 56.39
vertex 0.81 -44.6 55.77
endloop
endfacet
facet normal -0.07 -0.99 0.09
outer loop
vertex 1.6 -42.77 77.79
vertex 0.62 -42.77 76.96
vertex 0.81 -44.6 55.77
endloop
endfacet
facet normal 0.03 -1 0.08
outer loop
vertex 1.6 -42.77 77.79
vertex 0.81 -44.6 55.77
vertex 1.56 -44.92 51.54
endloop
endfacet
facet normal 0.35 -0.93 0.07
outer loop
vertex 2.8 -42.45 77.29
vertex 1.56 -44.92 51.54
vertex 2.49 -44.56 51.65
endloop
endfacet
facet normal 0.29 -0.95 0.08
outer loop
vertex 2.8 -42.45 77.29
vertex 1.6 -42.77 77.79
vertex 1.56 -44.92 51.54
endloop
endfacet
facet normal 0.64 -0.76 0.06
outer loop
vertex 2.8 -42.45 77.29
vertex 2.49 -44.56 51.65
vertex 3.26 -43.91 51.7
endloop
endfacet
facet normal 0.65 -0.76 0.05
outer loop
vertex 3.57 -41.81 77.06
vertex 2.8 -42.45 77.29
vertex 3.26 -43.91 51.7
endloop
endfacet
facet normal 0.01 0 -1
outer loop
vertex 35.97 7.99 48.7
vertex 35.74 9.96 48.7
vertex 39.77 8.93 48.72
endloop
endfacet
facet normal 0.01 0 -1
outer loop
vertex 34.88 11.74 48.7
vertex 39.77 8.93 48.72
vertex 35.74 9.96 48.7
endloop
endfacet
facet normal 0.01 0 -1
outer loop
vertex 35.53 6.04 48.7
vertex 35.97 7.99 48.7
vertex 39.77 8.93 48.72
endloop
endfacet
facet normal 0.01 -0.01 -1
outer loop
vertex 34.46 4.36 48.7
vertex 35.53 6.04 48.7
vertex 39.77 8.93 48.72
endloop
endfacet
facet normal 0.01 0 -1
outer loop
vertex 32.96 0.53 48.7
vertex 34.46 4.36 48.7
vertex 39.77 8.93 48.72
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 32.96 0.53 48.7
vertex 33.33 3.4 48.7
vertex 34.46 4.36 48.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 32.47 2.93 48.7
vertex 33.33 3.4 48.7
vertex 32.96 0.53 48.7
endloop
endfacet
facet normal 0.04 -0.03 -1
outer loop
vertex 39.77 8.93 48.72
vertex 9.38 -30.76 48.7
vertex 32.96 0.53 48.7
endloop
endfacet
facet normal -0.6 -0.8 0.07
outer loop
vertex -42.31 -12.64 56.39
vertex -0.34 -44.26 56.39
vertex -0.29 -42.37 77.22
endloop
endfacet
facet normal -0.6 -0.8 0.07
outer loop
vertex -40.67 -11.95 77.1
vertex -42.31 -12.64 56.39
vertex -0.29 -42.37 77.22
endloop
endfacet
facet normal -0.98 -0.21 -0.04
outer loop
vertex -41.99 -16.58 48.99
vertex -42.94 -12.58 51.65
vertex -43.3 -10.6 50.19
endloop
endfacet
facet normal -0.98 -0.2 -0.05
outer loop
vertex -41.99 -16.58 48.99
vertex -43.3 -10.6 50.19
vertex -43.29 -10.36 49
endloop
endfacet
facet normal -0.97 -0.23 0.02
outer loop
vertex -41.65 -17.65 55.49
vertex -43.07 -11.64 55.77
vertex -42.94 -12.58 51.65
endloop
endfacet
facet normal -0.94 -0.35 -0.01
outer loop
vertex -41.65 -17.65 55.49
vertex -41.99 -16.58 48.99
vertex -39.86 -22.22 48.99
endloop
endfacet
facet normal -0.97 -0.24 0.01
outer loop
vertex -41.65 -17.65 55.49
vertex -42.94 -12.58 51.65
vertex -41.99 -16.58 48.99
endloop
endfacet
facet normal -0.92 -0.38 0.02
outer loop
vertex -39.2 -23.55 55.23
vertex -41.65 -17.65 55.49
vertex -39.86 -22.22 48.99
endloop
endfacet
facet normal -0.87 -0.49 -0.01
outer loop
vertex -39.2 -23.55 55.23
vertex -39.86 -22.22 48.99
vertex -36.89 -27.47 48.99
endloop
endfacet
facet normal -0.85 -0.53 0.02
outer loop
vertex -35.8 -29.01 54.95
vertex -39.2 -23.55 55.23
vertex -36.89 -27.47 48.99
endloop
endfacet
facet normal -0.79 -0.62 -0.02
outer loop
vertex -35.8 -29.01 54.95
vertex -36.89 -27.47 48.99
vertex -33.16 -32.21 48.99
endloop
endfacet
facet normal -0.68 -0.73 0.01
outer loop
vertex -28.32 -36.7 53.28
vertex -33.16 -32.21 48.99
vertex -28.75 -36.33 48.99
endloop
endfacet
facet normal -0.75 -0.66 0.02
outer loop
vertex -31.62 -33.79 54.88
vertex -35.8 -29.01 54.95
vertex -33.16 -32.21 48.99
endloop
endfacet
facet normal -0.67 -0.74 -0.02
outer loop
vertex -31.62 -33.79 54.88
vertex -33.16 -32.21 48.99
vertex -28.32 -36.7 53.28
endloop
endfacet
facet normal -0.52 -0.86 0.01
outer loop
vertex -21.82 -40.76 48.99
vertex -27.5 -37.3 53.37
vertex -26.99 -37.65 48.99
endloop
endfacet
facet normal -0.63 -0.77 0.1
outer loop
vertex -26.64 -37.87 54.86
vertex -31.62 -33.79 54.88
vertex -28.32 -36.7 53.28
endloop
endfacet
facet normal -0.59 -0.8 0.03
outer loop
vertex -26.64 -37.87 54.86
vertex -28.32 -36.7 53.28
vertex -27.5 -37.3 53.37
endloop
endfacet
facet normal -0.38 -0.93 0
outer loop
vertex -21.48 -40.92 54.91
vertex -21.82 -40.76 48.99
vertex -16.24 -43.04 48.99
endloop
endfacet
facet normal -0.52 -0.86 0.01
outer loop
vertex -21.48 -40.92 54.91
vertex -27.5 -37.3 53.37
vertex -21.82 -40.76 48.99
endloop
endfacet
facet normal -0.51 -0.86 -0.04
outer loop
vertex -21.48 -40.92 54.91
vertex -26.64 -37.87 54.86
vertex -27.5 -37.3 53.37
endloop
endfacet
facet normal -0.23 -0.97 -0.01
outer loop
vertex -15.5 -43.26 55.02
vertex -16.24 -43.04 48.99
vertex -10.37 -44.44 48.99
endloop
endfacet
facet normal -0.36 -0.93 0.01
outer loop
vertex -15.5 -43.26 55.02
vertex -21.48 -40.92 54.91
vertex -16.24 -43.04 48.99
endloop
endfacet
facet normal -0.08 -1 -0.01
outer loop
vertex -9.3 -44.59 55.3
vertex -10.37 -44.44 48.99
vertex -4.36 -44.93 48.99
endloop
endfacet
facet normal -0.21 -0.98 0.01
outer loop
vertex -9.3 -44.59 55.3
vertex -15.5 -43.26 55.02
vertex -10.37 -44.44 48.99
endloop
endfacet
facet normal 0.07 -1 -0.05
outer loop
vertex 1.96 -44.53 50.31
vertex -4.36 -44.93 48.99
vertex 2.07 -44.46 49
endloop
endfacet
facet normal 0.07 -1 -0.04
outer loop
vertex -0.25 -44.75 51.67
vertex -4.36 -44.93 48.99
vertex 1.96 -44.53 50.31
endloop
endfacet
facet normal -0.07 -1 0
outer loop
vertex -4.15 -44.93 55.53
vertex -9.3 -44.59 55.3
vertex -4.36 -44.93 48.99
endloop
endfacet
facet normal 0.04 -1 0
outer loop
vertex -4.15 -44.93 55.53
vertex -4.36 -44.93 48.99
vertex -0.25 -44.75 51.67
endloop
endfacet
facet normal 0.07 -1 0.02
outer loop
vertex 0.81 -44.6 55.77
vertex -4.15 -44.93 55.53
vertex -0.25 -44.75 51.67
endloop
endfacet
facet normal 0.51 -0.86 0
outer loop
vertex 3.64 -43.53 49.1
vertex 1.96 -44.53 50.31
vertex 2.07 -44.46 49
endloop
endfacet
facet normal 0.48 -0.88 -0.06
outer loop
vertex 3.64 -43.53 49.1
vertex 3.26 -43.91 51.7
vertex 1.96 -44.53 50.31
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.64 -43.53 49.1
vertex 11.86 -32.63 49.1
vertex 11.78 -32.58 51.4
endloop
endfacet
facet normal 0.8 -0.6 0.03
outer loop
vertex 3.26 -43.91 51.7
vertex 3.64 -43.53 49.1
vertex 11.78 -32.58 51.4
endloop
endfacet
facet normal -0.8 0.6 0.03
outer loop
vertex -42.9 -8.57 49.1
vertex -43.08 -8.93 51.69
vertex -34.56 2.34 51.4
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -42.9 -8.57 49.1
vertex -34.56 2.34 51.4
vertex -34.63 2.4 49.1
endloop
endfacet
facet normal -0.42 0.32 -0.85
outer loop
vertex -42.9 -8.57 49.1
vertex -34.63 2.4 49.1
vertex -32.56 0.84 47.5
endloop
endfacet
facet normal -0.42 0.31 -0.85
outer loop
vertex -40.66 -9.93 47.5
vertex -42.9 -8.57 49.1
vertex -32.56 0.84 47.5
endloop
endfacet
facet normal -0.51 0.16 -0.85
outer loop
vertex -43.29 -10.36 49
vertex -42.9 -8.57 49.1
vertex -40.66 -9.93 47.5
endloop
endfacet
facet normal 0.42 -0.32 -0.85
outer loop
vertex 9.78 -31.07 47.5
vertex 11.86 -32.63 49.1
vertex 3.64 -43.53 49.1
endloop
endfacet
facet normal 0.42 -0.31 -0.85
outer loop
vertex 9.78 -31.07 47.5
vertex 3.64 -43.53 49.1
vertex 1.63 -41.84 47.5
endloop
endfacet
facet normal 0.31 -0.43 -0.85
outer loop
vertex 3.64 -43.53 49.1
vertex 2.07 -44.46 49
vertex 1.63 -41.84 47.5
endloop
endfacet
facet normal -0.98 0.21 0.03
outer loop
vertex -43.3 -10.6 50.19
vertex -42.9 -8.57 49.1
vertex -43.29 -10.36 49
endloop
endfacet
facet normal -0.98 0.17 -0.04
outer loop
vertex -43.08 -8.93 51.69
vertex -42.9 -8.57 49.1
vertex -43.3 -10.6 50.19
endloop
endfacet
facet normal -0.43 -0.17 0.89
outer loop
vertex -42.12 -14.78 56.06
vertex -40.45 -19.1 56.01
vertex -42.31 -12.64 56.39
endloop
endfacet
facet normal -0.33 -0.21 0.92
outer loop
vertex -38.16 -25.03 55.47
vertex -37.62 -24.55 55.77
vertex -40.45 -19.1 56.01
endloop
endfacet
facet normal -0.8 -0.52 0.3
outer loop
vertex -38.16 -25.03 55.47
vertex -39.2 -23.55 55.23
vertex -35.8 -29.01 54.95
endloop
endfacet
facet normal -0.22 -0.19 0.96
outer loop
vertex -34.91 -29.58 55.4
vertex -32.69 -31.48 55.54
vertex -37.62 -24.55 55.77
endloop
endfacet
facet normal -0.18 -0.21 0.96
outer loop
vertex -30.47 -34.37 55.31
vertex -25.54 -37.92 55.44
vertex -32.69 -31.48 55.54
endloop
endfacet
facet normal -0.41 -0.54 0.73
outer loop
vertex -25.54 -37.92 55.44
vertex -30.47 -34.37 55.31
vertex -26.64 -37.87 54.86
endloop
endfacet
facet normal -0.17 -0.31 0.93
outer loop
vertex -19.28 -41.64 55.35
vertex -19.53 -40.82 55.58
vertex -25.54 -37.92 55.44
endloop
endfacet
facet normal -0.14 -0.31 0.94
outer loop
vertex -19.28 -41.64 55.35
vertex -13.56 -43.12 55.74
vertex -19.53 -40.82 55.58
endloop
endfacet
facet normal -0.09 -0.37 0.92
outer loop
vertex -7.91 -44.5 55.74
vertex -4.62 -44.28 56.15
vertex -13.56 -43.12 55.74
endloop
endfacet
facet normal -0.08 -0.9 0.43
outer loop
vertex -7.91 -44.5 55.74
vertex -9.3 -44.59 55.3
vertex -4.15 -44.93 55.53
endloop
endfacet
facet normal -0.51 0.09 -0.86
outer loop
vertex -42.12 -14.78 56.06
vertex -42.31 -12.64 56.39
vertex -41.65 -17.65 55.49
endloop
endfacet
facet normal -0.62 -0.25 0.74
outer loop
vertex -40.45 -19.1 56.01
vertex -42.12 -14.78 56.06
vertex -41.65 -17.65 55.49
endloop
endfacet
facet normal -0.6 -0.3 0.75
outer loop
vertex -40.45 -19.1 56.01
vertex -39.2 -23.55 55.23
vertex -38.16 -25.03 55.47
endloop
endfacet
facet normal -0.31 -0.23 0.92
outer loop
vertex -38.16 -25.03 55.47
vertex -34.91 -29.58 55.4
vertex -37.62 -24.55 55.77
endloop
endfacet
facet normal -0.62 -0.45 0.65
outer loop
vertex -35.8 -29.01 54.95
vertex -34.91 -29.58 55.4
vertex -38.16 -25.03 55.47
endloop
endfacet
facet normal -0.34 -0.33 0.88
outer loop
vertex -34.91 -29.58 55.4
vertex -30.47 -34.37 55.31
vertex -32.69 -31.48 55.54
endloop
endfacet
facet normal -0.51 -0.49 0.71
outer loop
vertex -34.91 -29.58 55.4
vertex -31.62 -33.79 54.88
vertex -30.47 -34.37 55.31
endloop
endfacet
facet normal -0.53 -0.65 0.54
outer loop
vertex -31.62 -33.79 54.88
vertex -26.64 -37.87 54.86
vertex -30.47 -34.37 55.31
endloop
endfacet
facet normal -0.34 -0.59 0.73
outer loop
vertex -25.54 -37.92 55.44
vertex -21.48 -40.92 54.91
vertex -19.28 -41.64 55.35
endloop
endfacet
facet normal -0.22 -0.66 0.72
outer loop
vertex -13.56 -43.12 55.74
vertex -19.28 -41.64 55.35
vertex -15.5 -43.26 55.02
endloop
endfacet
facet normal -0.17 -0.7 0.69
outer loop
vertex -13.56 -43.12 55.74
vertex -9.3 -44.59 55.3
vertex -7.91 -44.5 55.74
endloop
endfacet
facet normal -0.04 -0.7 0.71
outer loop
vertex -0.34 -44.26 56.39
vertex -4.62 -44.28 56.15
vertex -4.15 -44.93 55.53
endloop
endfacet
facet normal -0.77 -0.21 0.6
outer loop
vertex -43.07 -11.64 55.77
vertex -41.65 -17.65 55.49
vertex -42.31 -12.64 56.39
endloop
endfacet
facet normal -0.67 -0.31 0.68
outer loop
vertex -41.65 -17.65 55.49
vertex -39.2 -23.55 55.23
vertex -40.45 -19.1 56.01
endloop
endfacet
facet normal -0.63 -0.56 0.54
outer loop
vertex -35.8 -29.01 54.95
vertex -31.62 -33.79 54.88
vertex -34.91 -29.58 55.4
endloop
endfacet
facet normal -0.38 -0.64 0.67
outer loop
vertex -26.64 -37.87 54.86
vertex -21.48 -40.92 54.91
vertex -25.54 -37.92 55.44
endloop
endfacet
facet normal -0.35 -0.88 0.31
outer loop
vertex -21.48 -40.92 54.91
vertex -15.5 -43.26 55.02
vertex -19.28 -41.64 55.35
endloop
endfacet
facet normal -0.19 -0.74 0.65
outer loop
vertex -15.5 -43.26 55.02
vertex -9.3 -44.59 55.3
vertex -13.56 -43.12 55.74
endloop
endfacet
facet normal -0.04 -0.71 0.71
outer loop
vertex -4.15 -44.93 55.53
vertex -4.62 -44.28 56.15
vertex -7.91 -44.5 55.74
endloop
endfacet
facet normal 0.03 -0.85 0.52
outer loop
vertex 0.81 -44.6 55.77
vertex -0.34 -44.26 56.39
vertex -4.15 -44.93 55.53
endloop
endfacet
facet normal -0.06 -0.08 0.99
outer loop
vertex -25.9 -34.88 55.66
vertex -25.54 -37.92 55.44
vertex -24.52 -35.08 55.73
endloop
endfacet
facet normal -0.06 -0.07 1
outer loop
vertex -23.34 -34.35 55.84
vertex -25.54 -37.92 55.44
vertex -19.53 -40.82 55.58
endloop
endfacet
facet normal -0.04 -0.09 1
outer loop
vertex -23.34 -34.35 55.84
vertex -24.52 -35.08 55.73
vertex -25.54 -37.92 55.44
endloop
endfacet
facet normal -0.06 -0.08 1
outer loop
vertex -22.94 -33.37 55.94
vertex -23.34 -34.35 55.84
vertex -19.53 -40.82 55.58
endloop
endfacet
facet normal -0.05 -0.07 1
outer loop
vertex -32.69 -31.48 55.54
vertex -25.9 -34.88 55.66
vertex -26.86 -33.76 55.69
endloop
endfacet
facet normal -0.06 -0.08 1
outer loop
vertex -32.69 -31.48 55.54
vertex -25.54 -37.92 55.44
vertex -25.9 -34.88 55.66
endloop
endfacet
facet normal -0.05 -0.07 1
outer loop
vertex -22.94 -33.37 55.94
vertex -19.53 -40.82 55.58
vertex -13.56 -43.12 55.74
endloop
endfacet
facet normal -0.06 -0.07 1
outer loop
vertex -23.03 -32.37 56.01
vertex -22.94 -33.37 55.94
vertex -13.56 -43.12 55.74
endloop
endfacet
facet normal -0.06 -0.07 1
outer loop
vertex -23.03 -32.37 56.01
vertex -13.56 -43.12 55.74
vertex -4.62 -44.28 56.15
endloop
endfacet
facet normal -0.06 -0.08 1
outer loop
vertex -26.81 -32.34 55.8
vertex -32.69 -31.48 55.54
vertex -26.86 -33.76 55.69
endloop
endfacet
facet normal -0.06 -0.07 1
outer loop
vertex -23.03 -32.37 56.01
vertex -4.62 -44.28 56.15
vertex -0.34 -44.26 56.39
endloop
endfacet
facet normal -0.06 -0.08 1
outer loop
vertex -23.87 -31.35 56.04
vertex -23.03 -32.37 56.01
vertex -0.34 -44.26 56.39
endloop
endfacet
facet normal -0.06 -0.08 1
outer loop
vertex -32.69 -31.48 55.54
vertex -26.17 -31.5 55.9
vertex -25.15 -31.06 55.99
endloop
endfacet
facet normal -0.06 -0.08 1
outer loop
vertex -32.69 -31.48 55.54
vertex -26.81 -32.34 55.8
vertex -26.17 -31.5 55.9
endloop
endfacet
facet normal -0.06 -0.07 1
outer loop
vertex -37.62 -24.55 55.77
vertex -32.69 -31.48 55.54
vertex -25.15 -31.06 55.99
endloop
endfacet
facet normal -0.06 -0.07 1
outer loop
vertex -40.45 -19.1 56.01
vertex -37.62 -24.55 55.77
vertex -25.15 -31.06 55.99
endloop
endfacet
facet normal -0.06 -0.07 1
outer loop
vertex -42.31 -12.64 56.39
vertex -25.15 -31.06 55.99
vertex -23.87 -31.35 56.04
endloop
endfacet
facet normal -0.06 -0.08 1
outer loop
vertex -42.31 -12.64 56.39
vertex -40.45 -19.1 56.01
vertex -25.15 -31.06 55.99
endloop
endfacet
facet normal -0.05 -0.07 1
outer loop
vertex -0.34 -44.26 56.39
vertex -42.31 -12.64 56.39
vertex -23.87 -31.35 56.04
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.34 33 48.7
vertex 10.74 29.05 48.7
vertex 5.62 30.86 48.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.49 34.66 48.7
vertex 10.74 29.05 48.7
vertex 5.34 33 48.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.49 34.66 48.7
vertex 15.18 26.71 48.7
vertex 10.74 29.05 48.7
endloop
endfacet
facet normal 0.59 0.8 0
outer loop
vertex 11.86 -32.63 49.1
vertex 11.28 -32.2 49.83
vertex 11.66 -32.48 50.67
endloop
endfacet
facet normal 0.62 0.78 0
outer loop
vertex 11.86 -32.63 49.1
vertex 11.66 -32.48 50.67
vertex 11.78 -32.58 51.4
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex 10.71 -31.77 49.18
vertex 11.28 -32.2 49.83
vertex 11.86 -32.63 49.1
endloop
endfacet
facet normal 0.61 0.8 0
outer loop
vertex 9.78 -31.07 47.5
vertex 9.38 -30.76 48.7
vertex 10.01 -31.24 48.79
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex 9.78 -31.07 47.5
vertex 10.01 -31.24 48.79
vertex 10.71 -31.77 49.18
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex 9.78 -31.07 47.5
vertex 10.71 -31.77 49.18
vertex 11.86 -32.63 49.1
endloop
endfacet
facet normal 0.61 0.79 0
outer loop
vertex 9.38 -30.76 47.5
vertex 9.38 -30.76 48.7
vertex 9.78 -31.07 47.5
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex -32.56 0.84 47.5
vertex -33.1 1.24 48.92
vertex -32.16 0.53 48.68
endloop
endfacet
facet normal 0.6 0.8 0.01
outer loop
vertex -32.56 0.84 47.5
vertex -32.16 0.53 48.68
vertex -32.15 0.53 47.5
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex -34.63 2.4 49.1
vertex -33.76 1.74 49.44
vertex -33.1 1.24 48.92
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex -34.63 2.4 49.1
vertex -34.17 2.05 50.03
vertex -33.76 1.74 49.44
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex -34.63 2.4 49.1
vertex -34.45 2.26 50.71
vertex -34.17 2.05 50.03
endloop
endfacet
facet normal 0.6 0.8 0.01
outer loop
vertex -34.63 2.4 49.1
vertex -33.1 1.24 48.92
vertex -32.56 0.84 47.5
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex -34.63 2.4 49.1
vertex -34.56 2.34 51.4
vertex -34.45 2.26 50.71
endloop
endfacet
facet normal -0.94 0.34 -0.04
outer loop
vertex -41.28 -11.58 47.96
vertex -40.66 -9.93 47.5
vertex -41.26 -11.58 47.5
endloop
endfacet
facet normal -0.49 -0.06 -0.87
outer loop
vertex -43.29 -10.36 49
vertex -40.66 -9.93 47.5
vertex -41.28 -11.58 47.96
endloop
endfacet
facet normal -0.49 -0.11 -0.87
outer loop
vertex -41.99 -16.58 48.99
vertex -41.28 -11.58 47.96
vertex -40.28 -16 47.96
endloop
endfacet
facet normal -0.51 -0.1 -0.86
outer loop
vertex -41.99 -16.58 48.99
vertex -43.29 -10.36 49
vertex -41.28 -11.58 47.96
endloop
endfacet
facet normal -0.47 -0.17 -0.87
outer loop
vertex -38.76 -20.26 47.96
vertex -41.99 -16.58 48.99
vertex -40.28 -16 47.96
endloop
endfacet
facet normal -0.48 -0.18 -0.86
outer loop
vertex -39.86 -22.22 48.99
vertex -41.99 -16.58 48.99
vertex -38.76 -20.26 47.96
endloop
endfacet
facet normal -0.43 -0.22 -0.88
outer loop
vertex -35.96 -25.61 47.96
vertex -39.86 -22.22 48.99
vertex -38.76 -20.26 47.96
endloop
endfacet
facet normal -0.45 -0.25 -0.86
outer loop
vertex -36.89 -27.47 48.99
vertex -39.86 -22.22 48.99
vertex -35.96 -25.61 47.96
endloop
endfacet
facet normal -0.39 -0.29 -0.87
outer loop
vertex -32.33 -30.44 47.96
vertex -36.89 -27.47 48.99
vertex -35.96 -25.61 47.96
endloop
endfacet
facet normal -0.4 -0.31 -0.86
outer loop
vertex -33.16 -32.21 48.99
vertex -36.89 -27.47 48.99
vertex -32.33 -30.44 47.96
endloop
endfacet
facet normal -0.34 -0.35 -0.87
outer loop
vertex -27.98 -34.63 47.96
vertex -33.16 -32.21 48.99
vertex -32.33 -30.44 47.96
endloop
endfacet
facet normal -0.34 -0.37 -0.86
outer loop
vertex -28.75 -36.33 48.99
vertex -33.16 -32.21 48.99
vertex -27.98 -34.63 47.96
endloop
endfacet
facet normal -0.3 -0.39 -0.87
outer loop
vertex -27.4 -36.36 48.54
vertex -28.75 -36.33 48.99
vertex -27.98 -34.63 47.96
endloop
endfacet
facet normal -0.27 -0.39 -0.88
outer loop
vertex -23.02 -38.06 47.96
vertex -26.99 -37.65 48.99
vertex -27.4 -36.36 48.54
endloop
endfacet
facet normal -0.27 -0.39 -0.88
outer loop
vertex -23.02 -38.06 47.96
vertex -27.4 -36.36 48.54
vertex -27.98 -34.63 47.96
endloop
endfacet
facet normal -0.27 -0.44 -0.85
outer loop
vertex -21.82 -40.76 48.99
vertex -26.99 -37.65 48.99
vertex -23.02 -38.06 47.96
endloop
endfacet
facet normal -0.2 -0.43 -0.88
outer loop
vertex -17.57 -40.66 47.96
vertex -21.82 -40.76 48.99
vertex -23.02 -38.06 47.96
endloop
endfacet
facet normal -0.2 -0.48 -0.86
outer loop
vertex -16.24 -43.04 48.99
vertex -21.82 -40.76 48.99
vertex -17.57 -40.66 47.96
endloop
endfacet
facet normal -0.13 -0.46 -0.88
outer loop
vertex -11.77 -42.36 47.96
vertex -16.24 -43.04 48.99
vertex -17.57 -40.66 47.96
endloop
endfacet
facet normal -0.12 -0.5 -0.86
outer loop
vertex -10.37 -44.44 48.99
vertex -16.24 -43.04 48.99
vertex -11.77 -42.36 47.96
endloop
endfacet
facet normal -0.06 -0.47 -0.88
outer loop
vertex -5.78 -43.1 47.96
vertex -10.37 -44.44 48.99
vertex -11.77 -42.36 47.96
endloop
endfacet
facet normal -0.04 -0.51 -0.86
outer loop
vertex -4.36 -44.93 48.99
vertex -10.37 -44.44 48.99
vertex -5.78 -43.1 47.96
endloop
endfacet
facet normal 0.02 -0.48 -0.88
outer loop
vertex 0.25 -42.87 47.96
vertex -4.36 -44.93 48.99
vertex -5.78 -43.1 47.96
endloop
endfacet
facet normal 0.04 -0.52 -0.86
outer loop
vertex 2.07 -44.46 49
vertex -4.36 -44.93 48.99
vertex 0.25 -42.87 47.96
endloop
endfacet
facet normal 0.07 -0.49 -0.87
outer loop
vertex 2.07 -44.46 49
vertex 0.25 -42.87 47.96
vertex 1.63 -41.84 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.08 29.94 47.5
vertex -8.57 31.83 47.5
vertex -6.19 31.92 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.32 28.05 47.5
vertex -8.57 31.83 47.5
vertex -6.08 29.94 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11.02 28.86 47.5
vertex 4.87 28.29 47.5
vertex 5.44 29.77 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11.02 28.86 47.5
vertex 5.44 29.77 47.5
vertex 5.59 30.78 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 14 23.58 47.5
vertex 11.02 28.86 47.5
vertex 16.1 26.14 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.33 23.66 47.5
vertex 14 23.58 47.5
vertex 16.1 26.14 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12.74 23.05 47.5
vertex 11.02 28.86 47.5
vertex 14 23.58 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 16.64 23.27 47.5
vertex 15.33 23.66 47.5
vertex 16.1 26.14 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11.7 22.07 47.5
vertex 4.87 28.29 47.5
vertex 11.02 28.86 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11.7 22.07 47.5
vertex 3.59 26.71 47.5
vertex 4.87 28.29 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11.7 22.07 47.5
vertex 11.02 28.86 47.5
vertex 12.74 23.05 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 17.74 22.46 47.5
vertex 16.64 23.27 47.5
vertex 16.1 26.14 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.91 19.01 47.5
vertex -5.32 28.05 47.5
vertex -3.96 26.53 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.91 19.01 47.5
vertex -8.57 31.83 47.5
vertex -5.32 28.05 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.8 19.46 47.5
vertex -3.96 26.53 47.5
vertex -2.17 25.56 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.8 19.46 47.5
vertex -8.91 19.01 47.5
vertex -3.96 26.53 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.69 22.67 47.5
vertex 17.74 22.46 47.5
vertex 16.1 26.14 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.77 17.94 47.5
vertex -8.57 31.83 47.5
vertex -8.91 19.01 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11.1 20.86 47.5
vertex 3.59 26.71 47.5
vertex 11.7 22.07 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.52 21.28 47.5
vertex 17.74 22.46 47.5
vertex 20.69 22.67 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.57 19.21 47.5
vertex -2.17 25.56 47.5
vertex -0.16 25.26 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.57 19.21 47.5
vertex -0.16 25.26 47.5
vertex 1.84 25.66 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.57 19.21 47.5
vertex -4.8 19.46 47.5
vertex -2.17 25.56 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.55 18.25 47.5
vertex -0.57 19.21 47.5
vertex 1.84 25.66 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.55 18.25 47.5
vertex 1.84 25.66 47.5
vertex 3.59 26.71 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.55 18.25 47.5
vertex 3.59 26.71 47.5
vertex 11.1 20.86 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.81 19.95 47.5
vertex 18.52 21.28 47.5
vertex 20.69 22.67 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.4 16.63 47.5
vertex 11.1 20.86 47.5
vertex 10.95 19.5 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.4 16.63 47.5
vertex 10.95 19.5 47.5
vertex 11.27 18.15 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.4 16.63 47.5
vertex 3.55 18.25 47.5
vertex 11.1 20.86 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24.71 18.55 47.5
vertex 18.65 18.59 47.5
vertex 18.81 19.95 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24.71 18.55 47.5
vertex 18.81 19.95 47.5
vertex 20.69 22.67 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.01 17.34 47.5
vertex 18.65 18.59 47.5
vertex 24.71 18.55 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10.84 14.46 47.5
vertex 11.27 18.15 47.5
vertex 12 17.06 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10.84 14.46 47.5
vertex 12 17.06 47.5
vertex 13.06 16.25 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10.84 14.46 47.5
vertex 13.06 16.25 47.5
vertex 14.35 15.83 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10.84 14.46 47.5
vertex 7.4 16.63 47.5
vertex 11.27 18.15 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.88 11.77 47.5
vertex 10.84 14.46 47.5
vertex 14.35 15.83 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.88 11.77 47.5
vertex 14.35 15.83 47.5
vertex 15.73 15.9 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.88 11.77 47.5
vertex 15.73 15.9 47.5
vertex 16.99 16.41 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.65 13.15 47.5
vertex 24.71 18.55 47.5
vertex 28.05 13.86 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25.22 11.72 47.5
vertex 18.01 17.34 47.5
vertex 24.71 18.55 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25.22 11.72 47.5
vertex 24.71 18.55 47.5
vertex 26.65 13.15 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24.35 9.9 47.5
vertex 18.01 17.34 47.5
vertex 25.22 11.72 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24.35 9.9 47.5
vertex 16.99 16.41 47.5
vertex 18.01 17.34 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 16.51 8.52 47.5
vertex 16.99 16.41 47.5
vertex 24.35 9.9 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 16.51 8.52 47.5
vertex 13.88 11.77 47.5
vertex 16.99 16.41 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24.15 8.01 47.5
vertex 16.51 8.52 47.5
vertex 24.35 9.9 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.59 4.83 47.5
vertex 24.15 8.01 47.5
vertex 24.43 6.54 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.59 4.83 47.5
vertex 16.51 8.52 47.5
vertex 24.15 8.01 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24.99 5.24 47.5
vertex 18.59 4.83 47.5
vertex 24.43 6.54 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -29.1 -3.73 47.5
vertex -32.15 0.53 47.5
vertex -12.77 17.94 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.01 0.84 47.5
vertex 24.99 5.24 47.5
vertex 26.3 3.73 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.01 0.84 47.5
vertex 18.59 4.83 47.5
vertex 24.99 5.24 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 32.96 0.53 47.5
vertex 30.01 2.39 47.5
vertex 32.26 2.78 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -40.66 -9.93 47.5
vertex -32.15 0.53 47.5
vertex -29.1 -3.73 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -40.66 -9.93 47.5
vertex -32.56 0.84 47.5
vertex -32.15 0.53 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -40.66 -9.93 47.5
vertex -29.1 -3.73 47.5
vertex -29.06 -7.79 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 32.96 0.53 47.5
vertex 28.04 2.74 47.5
vertex 30.01 2.39 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.73 -3.28 47.5
vertex 26.3 3.73 47.5
vertex 28.04 2.74 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.73 -3.28 47.5
vertex 20.01 0.84 47.5
vertex 26.3 3.73 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.73 -3.28 47.5
vertex 28.04 2.74 47.5
vertex 32.96 0.53 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -28.34 -11.9 47.5
vertex -41.26 -11.58 47.5
vertex -40.66 -9.93 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -28.34 -11.9 47.5
vertex -40.66 -9.93 47.5
vertex -29.06 -7.79 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.77 -7.34 47.5
vertex 20.73 -3.28 47.5
vertex 32.96 0.53 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -39.72 -17.76 47.5
vertex -41.26 -11.58 47.5
vertex -28.34 -11.9 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -39.72 -17.76 47.5
vertex -28.34 -11.9 47.5
vertex -26.92 -15.89 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -37.15 -23.59 47.5
vertex -39.72 -17.76 47.5
vertex -26.92 -15.89 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -37.15 -23.59 47.5
vertex -26.92 -15.89 47.5
vertex -24.84 -19.59 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -33.63 -28.9 47.5
vertex -37.15 -23.59 47.5
vertex -24.84 -19.59 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -33.63 -28.9 47.5
vertex -24.84 -19.59 47.5
vertex -22.21 -22.83 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -25.36 -31.1 47.5
vertex -33.63 -28.9 47.5
vertex -22.21 -22.83 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24.01 -31.27 47.5
vertex -25.36 -31.1 47.5
vertex -22.21 -22.83 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24.01 -31.27 47.5
vertex -22.21 -22.83 47.5
vertex -19.18 -25.53 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -26.43 -31.73 47.5
vertex -33.63 -28.9 47.5
vertex -25.36 -31.1 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -23.07 -32.26 47.5
vertex -24.01 -31.27 47.5
vertex -19.18 -25.53 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -23.07 -32.26 47.5
vertex -19.18 -25.53 47.5
vertex -15.74 -27.69 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -29.26 -33.54 47.5
vertex -33.63 -28.9 47.5
vertex -26.43 -31.73 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -29.26 -33.54 47.5
vertex -26.43 -31.73 47.5
vertex -26.92 -32.71 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -26.78 -33.93 47.5
vertex -29.26 -33.54 47.5
vertex -26.92 -32.71 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -22.93 -33.3 47.5
vertex -23.07 -32.26 47.5
vertex -15.74 -27.69 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -25.81 -34.92 47.5
vertex -29.26 -33.54 47.5
vertex -26.78 -33.93 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.38 -30.76 47.5
vertex 4.44 -29 47.5
vertex 20.77 -7.34 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24.17 -37.37 47.5
vertex -25.81 -34.92 47.5
vertex -24.42 -35.06 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24.17 -37.37 47.5
vertex -29.26 -33.54 47.5
vertex -25.81 -34.92 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24.17 -37.37 47.5
vertex -24.42 -35.06 47.5
vertex -23.27 -34.27 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.51 -40.29 47.5
vertex -23.27 -34.27 47.5
vertex -22.93 -33.3 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.51 -40.29 47.5
vertex -22.93 -33.3 47.5
vertex -15.74 -27.69 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.51 -40.29 47.5
vertex -24.17 -37.37 47.5
vertex -23.27 -34.27 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.51 -40.29 47.5
vertex -15.74 -27.69 47.5
vertex -11.89 -29.31 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.43 -42.21 47.5
vertex -18.51 -40.29 47.5
vertex -11.89 -29.31 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.43 -42.21 47.5
vertex -11.89 -29.31 47.5
vertex -7.76 -30.27 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.63 -41.84 47.5
vertex 4.44 -29 47.5
vertex 9.38 -30.76 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.63 -41.84 47.5
vertex 9.38 -30.76 47.5
vertex 9.78 -31.07 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.63 -41.84 47.5
vertex -3.53 -30.53 47.5
vertex 0.57 -30.08 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.63 -41.84 47.5
vertex 0.57 -30.08 47.5
vertex 4.44 -29 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.12 -43.08 47.5
vertex -12.43 -42.21 47.5
vertex -7.76 -30.27 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.12 -43.08 47.5
vertex -3.53 -30.53 47.5
vertex 1.63 -41.84 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.12 -43.08 47.5
vertex -7.76 -30.27 47.5
vertex -3.53 -30.53 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.25 -42.87 47.5
vertex -6.12 -43.08 47.5
vertex 1.63 -41.84 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 32.96 0.53 47.5
vertex 9.38 -30.76 47.5
vertex 20.77 -7.34 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -32.15 0.53 47.5
vertex -8.57 31.83 47.5
vertex -12.77 17.94 47.5
endloop
endfacet
facet normal 0.8 -0.6 0
outer loop
vertex 32.96 0.53 48.7
vertex 9.38 -30.76 48.7
vertex 9.38 -30.76 47.5
endloop
endfacet
facet normal 0.8 -0.6 0
outer loop
vertex 32.96 0.53 48.7
vertex 9.38 -30.76 47.5
vertex 32.96 0.53 47.5
endloop
endfacet
facet normal 0.94 0.29 -0.2
outer loop
vertex 32.47 2.93 48.7
vertex 32.96 0.53 47.5
vertex 32.26 2.78 47.5
endloop
endfacet
facet normal 0.98 0.2 0
outer loop
vertex 32.47 2.93 48.7
vertex 32.96 0.53 48.7
vertex 32.96 0.53 47.5
endloop
endfacet
facet normal -0.8 0.6 0.01
outer loop
vertex -32.15 0.53 47.5
vertex -8.57 31.82 48.7
vertex -8.57 31.83 47.5
endloop
endfacet
facet normal -0.8 0.6 -0.01
outer loop
vertex -32.16 0.53 48.68
vertex -8.57 31.82 48.7
vertex -32.15 0.53 47.5
endloop
endfacet
facet normal -0.97 -0.22 -0.04
outer loop
vertex -40.28 -16 47.96
vertex -41.28 -11.58 47.96
vertex -41.26 -11.58 47.5
endloop
endfacet
facet normal -0.94 -0.23 -0.25
outer loop
vertex -40.28 -16 47.96
vertex -41.26 -11.58 47.5
vertex -39.72 -17.76 47.5
endloop
endfacet
facet normal -0.88 -0.39 -0.27
outer loop
vertex -38.76 -20.26 47.96
vertex -39.72 -17.76 47.5
vertex -37.15 -23.59 47.5
endloop
endfacet
facet normal -0.93 -0.33 0.14
outer loop
vertex -38.76 -20.26 47.96
vertex -40.28 -16 47.96
vertex -39.72 -17.76 47.5
endloop
endfacet
facet normal -0.8 -0.53 -0.26
outer loop
vertex -35.96 -25.61 47.96
vertex -37.15 -23.59 47.5
vertex -33.63 -28.9 47.5
endloop
endfacet
facet normal -0.86 -0.45 0.25
outer loop
vertex -35.96 -25.61 47.96
vertex -38.76 -20.26 47.96
vertex -37.15 -23.59 47.5
endloop
endfacet
facet normal -0.71 -0.67 -0.23
outer loop
vertex -32.33 -30.44 47.96
vertex -33.63 -28.9 47.5
vertex -29.26 -33.54 47.5
endloop
endfacet
facet normal -0.78 -0.58 0.24
outer loop
vertex -32.33 -30.44 47.96
vertex -35.96 -25.61 47.96
vertex -33.63 -28.9 47.5
endloop
endfacet
facet normal -0.59 -0.78 -0.22
outer loop
vertex -27.98 -34.63 47.96
vertex -29.26 -33.54 47.5
vertex -24.17 -37.37 47.5
endloop
endfacet
facet normal -0.68 -0.7 0.22
outer loop
vertex -27.98 -34.63 47.96
vertex -32.33 -30.44 47.96
vertex -29.26 -33.54 47.5
endloop
endfacet
facet normal -0.45 -0.87 -0.18
outer loop
vertex -23.02 -38.06 47.96
vertex -24.17 -37.37 47.5
vertex -18.51 -40.29 47.5
endloop
endfacet
facet normal -0.56 -0.81 0.18
outer loop
vertex -23.02 -38.06 47.96
vertex -27.98 -34.63 47.96
vertex -24.17 -37.37 47.5
endloop
endfacet
facet normal -0.3 -0.94 -0.15
outer loop
vertex -17.57 -40.66 47.96
vertex -18.51 -40.29 47.5
vertex -12.43 -42.21 47.5
endloop
endfacet
facet normal -0.43 -0.89 0.15
outer loop
vertex -17.57 -40.66 47.96
vertex -23.02 -38.06 47.96
vertex -18.51 -40.29 47.5
endloop
endfacet
facet normal -0.14 -0.98 -0.13
outer loop
vertex -11.77 -42.36 47.96
vertex -12.43 -42.21 47.5
vertex -6.12 -43.08 47.5
endloop
endfacet
facet normal -0.28 -0.96 0.09
outer loop
vertex -11.77 -42.36 47.96
vertex -17.57 -40.66 47.96
vertex -12.43 -42.21 47.5
endloop
endfacet
facet normal 0.03 -1 -0.07
outer loop
vertex -5.78 -43.1 47.96
vertex -6.12 -43.08 47.5
vertex 0.25 -42.87 47.5
endloop
endfacet
facet normal -0.12 -0.99 0.05
outer loop
vertex -5.78 -43.1 47.96
vertex -11.77 -42.36 47.96
vertex -6.12 -43.08 47.5
endloop
endfacet
facet normal 0.04 -1 0
outer loop
vertex 0.25 -42.87 47.96
vertex -5.78 -43.1 47.96
vertex 0.25 -42.87 47.5
endloop
endfacet
facet normal 0.6 -0.8 0
outer loop
vertex 1.63 -41.84 47.5
vertex 0.25 -42.87 47.96
vertex 0.25 -42.87 47.5
endloop
endfacet
facet normal 0.16 0.23 -0.96
outer loop
vertex 7.74 2.73 59.44
vertex 20.2 -2.53 60.3
vertex 20.4 -4.84 59.78
endloop
endfacet
facet normal 0.17 0.2 -0.97
outer loop
vertex 7.74 2.73 59.44
vertex 5.66 5.1 59.55
vertex 7.33 7.31 60.3
endloop
endfacet
facet normal 0.15 0.2 -0.97
outer loop
vertex 7.74 2.73 59.44
vertex 7.33 7.31 60.3
vertex 20.2 -2.53 60.3
endloop
endfacet
facet normal 0.12 0.16 -0.98
outer loop
vertex 9.16 0.09 59.25
vertex 20.4 -4.84 59.78
vertex 20.36 -7.19 59.38
endloop
endfacet
facet normal 0.1 0.13 -0.99
outer loop
vertex 9.16 0.09 59.25
vertex 7.74 2.73 59.44
vertex 20.4 -4.84 59.78
endloop
endfacet
facet normal 0.05 0.06 -1
outer loop
vertex 10.08 -2.9 59.1
vertex 20.36 -7.19 59.38
vertex 18.17 -10.12 59.1
endloop
endfacet
facet normal 0.06 0.07 -1
outer loop
vertex 10.08 -2.9 59.1
vertex 9.16 0.09 59.25
vertex 20.36 -7.19 59.38
endloop
endfacet
facet normal -0.02 -0.02 -1
outer loop
vertex 10.29 -5.92 59.16
vertex 10.08 -2.9 59.1
vertex 18.17 -10.12 59.1
endloop
endfacet
facet normal -0.05 -0.08 -1
outer loop
vertex 10.1 -7.95 59.36
vertex 18.17 -10.12 59.1
vertex 15.96 -13.03 59.45
endloop
endfacet
facet normal -0.06 -0.09 -0.99
outer loop
vertex 10.1 -7.95 59.36
vertex 10.29 -5.92 59.16
vertex 18.17 -10.12 59.1
endloop
endfacet
facet normal -0.14 -0.19 -0.97
outer loop
vertex 9.39 -10.76 59.94
vertex 15.96 -13.03 59.45
vertex 14.51 -14.92 60.03
endloop
endfacet
facet normal -0.13 -0.17 -0.98
outer loop
vertex 9.39 -10.76 59.94
vertex 10.1 -7.95 59.36
vertex 15.96 -13.03 59.45
endloop
endfacet
facet normal -0.21 -0.28 -0.94
outer loop
vertex 9.39 -10.76 59.94
vertex 14.51 -14.92 60.03
vertex 13.1 -16.73 60.88
endloop
endfacet
facet normal -0.21 -0.28 -0.94
outer loop
vertex 8.26 -13.08 60.88
vertex 9.39 -10.76 59.94
vertex 13.1 -16.73 60.88
endloop
endfacet
facet normal -0.09 0.99 0.11
outer loop
vertex -5.55 -29.53 75.71
vertex -3.14 -29.47 77.2
vertex -0.75 -29.25 77.2
endloop
endfacet
facet normal 0.6 0.8 -0.07
outer loop
vertex -19.18 -25.53 47.5
vertex -20.32 -24.56 48.85
vertex -18 -26.3 48.85
endloop
endfacet
facet normal 0.53 0.85 0.02
outer loop
vertex -19.18 -25.53 47.5
vertex -18 -26.3 48.85
vertex -15.74 -27.69 47.5
endloop
endfacet
facet normal 0.67 0.75 0.03
outer loop
vertex -22.21 -22.83 47.5
vertex -20.32 -24.56 48.85
vertex -19.18 -25.53 47.5
endloop
endfacet
facet normal -0.2 0.98 -0.03
outer loop
vertex -2.55 -29.79 67.3
vertex 3.8 -28.13 77.2
vertex 4.44 -29 47.5
endloop
endfacet
facet normal -0.19 0.98 -0.02
outer loop
vertex -2.55 -29.79 67.3
vertex -0.75 -29.25 77.2
vertex 1.58 -28.8 77.2
endloop
endfacet
facet normal -0.29 0.96 0.02
outer loop
vertex -2.55 -29.79 67.3
vertex 1.58 -28.8 77.2
vertex 3.8 -28.13 77.2
endloop
endfacet
facet normal -0.04 1 -0.05
outer loop
vertex -2.55 -29.79 67.3
vertex -5.55 -29.53 75.71
vertex -0.75 -29.25 77.2
endloop
endfacet
facet normal 0.47 0.87 0.16
outer loop
vertex -9.43 -29.26 67.3
vertex -17.52 -25.67 71.58
vertex -14.66 -27.3 71.99
endloop
endfacet
facet normal 0.34 0.94 -0.01
outer loop
vertex -9.43 -29.26 67.3
vertex -14.66 -27.3 71.99
vertex -10.44 -28.83 73.32
endloop
endfacet
facet normal 0.16 0.99 -0.04
outer loop
vertex -9.43 -29.26 67.3
vertex -10.44 -28.83 73.32
vertex -5.55 -29.53 75.71
endloop
endfacet
facet normal 0.08 1 0
outer loop
vertex -9.43 -29.26 67.3
vertex -5.55 -29.53 75.71
vertex -2.55 -29.79 67.3
endloop
endfacet
facet normal -0.21 0.98 -0.03
outer loop
vertex -2.53 -30.13 57.4
vertex -2.55 -29.79 67.3
vertex 4.44 -29 47.5
endloop
endfacet
facet normal 0.06 1 -0.05
outer loop
vertex -2.53 -30.13 57.4
vertex -3.53 -30.53 47.5
vertex -7.76 -30.27 47.5
endloop
endfacet
facet normal -0.11 0.99 -0.03
outer loop
vertex -2.53 -30.13 57.4
vertex 0.57 -30.08 47.5
vertex -3.53 -30.53 47.5
endloop
endfacet
facet normal -0.27 0.96 -0.08
outer loop
vertex -2.53 -30.13 57.4
vertex 4.44 -29 47.5
vertex 0.57 -30.08 47.5
endloop
endfacet
facet normal 0.39 0.92 -0.07
outer loop
vertex -9.51 -29.6 57.4
vertex -11.89 -29.31 47.5
vertex -15.74 -27.69 47.5
endloop
endfacet
facet normal 0.23 0.97 -0.03
outer loop
vertex -9.51 -29.6 57.4
vertex -7.76 -30.27 47.5
vertex -11.89 -29.31 47.5
endloop
endfacet
facet normal 0.39 0.92 -0.03
outer loop
vertex -9.51 -29.6 57.4
vertex -18 -26.3 48.85
vertex -17.52 -25.67 71.58
endloop
endfacet
facet normal 0.39 0.92 -0.03
outer loop
vertex -9.51 -29.6 57.4
vertex -17.52 -25.67 71.58
vertex -9.43 -29.26 67.3
endloop
endfacet
facet normal 0.08 1 -0.03
outer loop
vertex -9.51 -29.6 57.4
vertex -2.55 -29.79 67.3
vertex -2.53 -30.13 57.4
endloop
endfacet
facet normal 0.08 1 -0.05
outer loop
vertex -9.51 -29.6 57.4
vertex -2.53 -30.13 57.4
vertex -7.76 -30.27 47.5
endloop
endfacet
facet normal 0.47 0.88 -0.12
outer loop
vertex -9.51 -29.6 57.4
vertex -15.74 -27.69 47.5
vertex -18 -26.3 48.85
endloop
endfacet
facet normal 0.08 1 -0.03
outer loop
vertex -9.51 -29.6 57.4
vertex -9.43 -29.26 67.3
vertex -2.55 -29.79 67.3
endloop
endfacet
facet normal 0.77 0.63 -0.02
outer loop
vertex -21.4 -22.67 67.3
vertex -23.58 -19.85 72.58
vertex -21.83 -22 71.92
endloop
endfacet
facet normal 0.69 0.72 -0.04
outer loop
vertex -21.4 -22.67 67.3
vertex -21.83 -22 71.92
vertex -19.84 -23.92 71.58
endloop
endfacet
facet normal 0.9 0.44 -0.04
outer loop
vertex -25.53 -17.14 67.3
vertex -26.45 -14.54 75.1
vertex -25.11 -17.43 73.59
endloop
endfacet
facet normal 0.84 0.54 -0.03
outer loop
vertex -25.53 -17.14 67.3
vertex -25.11 -17.43 73.59
vertex -23.58 -19.85 72.58
endloop
endfacet
facet normal 0.8 0.6 0.01
outer loop
vertex -25.53 -17.14 67.3
vertex -23.58 -19.85 72.58
vertex -21.4 -22.67 67.3
endloop
endfacet
facet normal 0.68 0.73 -0.03
outer loop
vertex -21.65 -22.92 57.4
vertex -19.84 -23.92 71.58
vertex -20.32 -24.56 48.85
endloop
endfacet
facet normal 0.69 0.73 -0.03
outer loop
vertex -21.65 -22.92 57.4
vertex -20.32 -24.56 48.85
vertex -22.21 -22.83 47.5
endloop
endfacet
facet normal 0.78 0.63 -0.04
outer loop
vertex -21.65 -22.92 57.4
vertex -22.21 -22.83 47.5
vertex -24.84 -19.59 47.5
endloop
endfacet
facet normal 0.68 0.73 -0.04
outer loop
vertex -21.65 -22.92 57.4
vertex -21.4 -22.67 67.3
vertex -19.84 -23.92 71.58
endloop
endfacet
facet normal 0.8 0.6 -0.04
outer loop
vertex -21.65 -22.92 57.4
vertex -25.53 -17.14 67.3
vertex -21.4 -22.67 67.3
endloop
endfacet
facet normal 0.95 0.3 -0.03
outer loop
vertex -27.93 -10.66 67.3
vertex -27.46 -11.14 77.2
vertex -26.45 -14.54 75.1
endloop
endfacet
facet normal 1 -0.01 0.02
outer loop
vertex -27.93 -10.66 67.3
vertex -28.09 -4.11 77.2
vertex -28.11 -6.43 77.2
endloop
endfacet
facet normal 1 0.08 -0.02
outer loop
vertex -27.93 -10.66 67.3
vertex -28.11 -6.43 77.2
vertex -27.91 -8.78 77.2
endloop
endfacet
facet normal 0.98 0.19 -0.04
outer loop
vertex -27.93 -10.66 67.3
vertex -27.91 -8.78 77.2
vertex -27.46 -11.14 77.2
endloop
endfacet
facet normal 1 0.07 -0.03
outer loop
vertex -27.93 -10.66 67.3
vertex -29.1 -3.73 47.5
vertex -28.09 -4.11 77.2
endloop
endfacet
facet normal 0.94 0.35 -0.01
outer loop
vertex -27.93 -10.66 67.3
vertex -26.45 -14.54 75.1
vertex -25.53 -17.14 67.3
endloop
endfacet
facet normal 0.87 0.49 -0.03
outer loop
vertex -25.83 -17.3 57.4
vertex -24.84 -19.59 47.5
vertex -26.92 -15.89 47.5
endloop
endfacet
facet normal 0.8 0.6 -0.03
outer loop
vertex -25.83 -17.3 57.4
vertex -25.53 -17.14 67.3
vertex -21.65 -22.92 57.4
endloop
endfacet
facet normal 0.8 0.6 -0.06
outer loop
vertex -25.83 -17.3 57.4
vertex -21.65 -22.92 57.4
vertex -24.84 -19.59 47.5
endloop
endfacet
facet normal 0.94 0.35 -0.03
outer loop
vertex -28.27 -10.74 57.4
vertex -25.53 -17.14 67.3
vertex -25.83 -17.3 57.4
endloop
endfacet
facet normal 0.94 0.35 -0.05
outer loop
vertex -28.27 -10.74 57.4
vertex -25.83 -17.3 57.4
vertex -26.92 -15.89 47.5
endloop
endfacet
facet normal 1 0.01 -0.08
outer loop
vertex -28.27 -10.74 57.4
vertex -29.06 -7.79 47.5
vertex -29.1 -3.73 47.5
endloop
endfacet
facet normal 0.98 0.17 -0.03
outer loop
vertex -28.27 -10.74 57.4
vertex -28.34 -11.9 47.5
vertex -29.06 -7.79 47.5
endloop
endfacet
facet normal 0.94 0.33 -0.05
outer loop
vertex -28.27 -10.74 57.4
vertex -26.92 -15.89 47.5
vertex -28.34 -11.9 47.5
endloop
endfacet
facet normal 0.94 0.35 -0.03
outer loop
vertex -28.27 -10.74 57.4
vertex -27.93 -10.66 67.3
vertex -25.53 -17.14 67.3
endloop
endfacet
facet normal 1 0.07 -0.03
outer loop
vertex -28.27 -10.74 57.4
vertex -29.1 -3.73 47.5
vertex -27.93 -10.66 67.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.33 7.31 60.3
vertex 11.74 13.17 60.3
vertex 14.34 10.61 60.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 16.52 7.69 60.3
vertex 7.33 7.31 60.3
vertex 14.34 10.61 60.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.25 4.48 60.3
vertex 7.33 7.31 60.3
vertex 16.52 7.69 60.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 19.49 1.05 60.3
vertex 7.33 7.31 60.3
vertex 18.25 4.48 60.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.2 -2.53 60.3
vertex 7.33 7.31 60.3
vertex 19.49 1.05 60.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.03 9.08 60.3
vertex 6.25 16.7 60.3
vertex 9.43 14.91 60.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.03 9.08 60.3
vertex 2.84 18 60.3
vertex 6.25 16.7 60.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.03 9.08 60.3
vertex -0.72 18.78 60.3
vertex 2.84 18 60.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.03 9.08 60.3
vertex -4.36 19.02 60.3
vertex -0.72 18.78 60.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.03 9.08 60.3
vertex -7.99 18.72 60.3
vertex -4.36 19.02 60.3
endloop
endfacet
facet normal -0.6 -0.8 -0.06
outer loop
vertex 10.84 14.46 47.5
vertex 11.99 13.49 48.85
vertex 9.67 15.23 48.85
endloop
endfacet
facet normal -0.53 -0.85 0.02
outer loop
vertex 10.84 14.46 47.5
vertex 9.67 15.23 48.85
vertex 7.4 16.63 47.5
endloop
endfacet
facet normal -0.66 -0.75 0.03
outer loop
vertex 13.88 11.77 47.5
vertex 11.99 13.49 48.85
vertex 10.84 14.46 47.5
endloop
endfacet
facet normal -0.07 -1 -0.01
outer loop
vertex -5.81 19.19 53.9
vertex -0.72 18.78 60.3
vertex -4.36 19.02 60.3
endloop
endfacet
facet normal 0.08 -1 -0.05
outer loop
vertex -5.81 19.19 53.9
vertex -4.36 19.02 60.3
vertex -7.99 18.72 60.3
endloop
endfacet
facet normal -0.06 -1 -0.05
outer loop
vertex -5.81 19.19 53.9
vertex -4.8 19.46 47.5
vertex -0.57 19.21 47.5
endloop
endfacet
facet normal 0.11 -0.99 -0.02
outer loop
vertex -5.81 19.19 53.9
vertex -8.91 19.01 47.5
vertex -4.8 19.46 47.5
endloop
endfacet
facet normal 0.27 -0.96 -0.1
outer loop
vertex -5.81 19.19 53.9
vertex -12.77 17.94 47.5
vertex -8.91 19.01 47.5
endloop
endfacet
facet normal 0.21 -0.98 -0.03
outer loop
vertex -5.81 19.19 53.9
vertex -12.52 17.59 59.38
vertex -12.77 17.94 47.5
endloop
endfacet
facet normal 0.28 -0.96 0.06
outer loop
vertex -5.81 19.19 53.9
vertex -10.27 18.27 59.78
vertex -12.52 17.59 59.38
endloop
endfacet
facet normal 0.19 -0.98 -0.01
outer loop
vertex -5.81 19.19 53.9
vertex -7.99 18.72 60.3
vertex -10.27 18.27 59.78
endloop
endfacet
facet normal -0.21 -0.98 -0.04
outer loop
vertex 1.2 18.65 53.9
vertex 2.84 18 60.3
vertex -0.72 18.78 60.3
endloop
endfacet
facet normal -0.23 -0.97 -0.02
outer loop
vertex 1.2 18.65 53.9
vertex -0.57 19.21 47.5
vertex 3.55 18.25 47.5
endloop
endfacet
facet normal -0.08 -0.99 -0.07
outer loop
vertex 1.2 18.65 53.9
vertex -5.81 19.19 53.9
vertex -0.57 19.21 47.5
endloop
endfacet
facet normal -0.08 -1 0
outer loop
vertex 1.2 18.65 53.9
vertex -0.72 18.78 60.3
vertex -5.81 19.19 53.9
endloop
endfacet
facet normal -0.35 -0.94 0
outer loop
vertex 7.78 16.17 53.9
vertex 2.84 18 60.3
vertex 1.2 18.65 53.9
endloop
endfacet
facet normal -0.49 -0.87 -0.05
outer loop
vertex 7.78 16.17 53.9
vertex 9.43 14.91 60.3
vertex 6.25 16.7 60.3
endloop
endfacet
facet normal -0.36 -0.93 -0.01
outer loop
vertex 7.78 16.17 53.9
vertex 6.25 16.7 60.3
vertex 2.84 18 60.3
endloop
endfacet
facet normal -0.52 -0.85 -0.03
outer loop
vertex 7.78 16.17 53.9
vertex 9.67 15.23 48.85
vertex 9.43 14.91 60.3
endloop
endfacet
facet normal -0.39 -0.92 -0.04
outer loop
vertex 7.78 16.17 53.9
vertex 3.55 18.25 47.5
vertex 7.4 16.63 47.5
endloop
endfacet
facet normal -0.51 -0.86 -0.03
outer loop
vertex 7.78 16.17 53.9
vertex 7.4 16.63 47.5
vertex 9.67 15.23 48.85
endloop
endfacet
facet normal -0.35 -0.93 -0.07
outer loop
vertex 7.78 16.17 53.9
vertex 1.2 18.65 53.9
vertex 3.55 18.25 47.5
endloop
endfacet
facet normal -0.68 -0.73 -0.04
outer loop
vertex 13.4 11.94 53.9
vertex 11.74 13.17 60.3
vertex 11.99 13.49 48.85
endloop
endfacet
facet normal -0.8 -0.6 -0.01
outer loop
vertex 13.4 11.94 53.9
vertex 16.52 7.69 60.3
vertex 14.34 10.61 60.3
endloop
endfacet
facet normal -0.7 -0.71 -0.04
outer loop
vertex 13.4 11.94 53.9
vertex 14.34 10.61 60.3
vertex 11.74 13.17 60.3
endloop
endfacet
facet normal -0.78 -0.63 -0.04
outer loop
vertex 13.4 11.94 53.9
vertex 13.88 11.77 47.5
vertex 16.51 8.52 47.5
endloop
endfacet
facet normal -0.69 -0.73 -0.03
outer loop
vertex 13.4 11.94 53.9
vertex 11.99 13.49 48.85
vertex 13.88 11.77 47.5
endloop
endfacet
facet normal -0.88 -0.47 -0.05
outer loop
vertex 17.61 6.29 53.9
vertex 18.25 4.48 60.3
vertex 16.52 7.69 60.3
endloop
endfacet
facet normal -0.87 -0.49 -0.02
outer loop
vertex 17.61 6.29 53.9
vertex 16.51 8.52 47.5
vertex 18.59 4.83 47.5
endloop
endfacet
facet normal -0.8 -0.6 -0.01
outer loop
vertex 17.61 6.29 53.9
vertex 16.52 7.69 60.3
vertex 13.4 11.94 53.9
endloop
endfacet
facet normal -0.8 -0.6 -0.07
outer loop
vertex 17.61 6.29 53.9
vertex 13.4 11.94 53.9
vertex 16.51 8.52 47.5
endloop
endfacet
facet normal -0.98 -0.19 -0.04
outer loop
vertex 20.05 -0.3 53.9
vertex 20.2 -2.53 60.3
vertex 19.49 1.05 60.3
endloop
endfacet
facet normal -0.94 -0.34 -0.01
outer loop
vertex 20.05 -0.3 53.9
vertex 19.49 1.05 60.3
vertex 18.25 4.48 60.3
endloop
endfacet
facet normal -1 -0.08 -0.01
outer loop
vertex 20.05 -0.3 53.9
vertex 20.4 -4.84 59.78
vertex 20.2 -2.53 60.3
endloop
endfacet
facet normal -1 0.01 0.06
outer loop
vertex 20.05 -0.3 53.9
vertex 20.36 -7.19 59.38
vertex 20.4 -4.84 59.78
endloop
endfacet
facet normal -1 -0.07 -0.03
outer loop
vertex 20.05 -0.3 53.9
vertex 20.77 -7.34 47.5
vertex 20.36 -7.19 59.38
endloop
endfacet
facet normal -0.99 -0.01 -0.1
outer loop
vertex 20.05 -0.3 53.9
vertex 20.73 -3.28 47.5
vertex 20.77 -7.34 47.5
endloop
endfacet
facet normal -0.98 -0.17 -0.02
outer loop
vertex 20.05 -0.3 53.9
vertex 20.01 0.84 47.5
vertex 20.73 -3.28 47.5
endloop
endfacet
facet normal -0.94 -0.33 -0.05
outer loop
vertex 20.05 -0.3 53.9
vertex 18.59 4.83 47.5
vertex 20.01 0.84 47.5
endloop
endfacet
facet normal -0.94 -0.35 0
outer loop
vertex 20.05 -0.3 53.9
vertex 18.25 4.48 60.3
vertex 17.61 6.29 53.9
endloop
endfacet
facet normal -0.94 -0.35 -0.06
outer loop
vertex 20.05 -0.3 53.9
vertex 17.61 6.29 53.9
vertex 18.59 4.83 47.5
endloop
endfacet
facet normal 0.14 0.22 -0.97
outer loop
vertex 0.58 8.17 59.46
vertex 5.03 9.08 60.3
vertex 3.35 6.85 59.55
endloop
endfacet
facet normal 0.14 0.19 -0.97
outer loop
vertex -7.99 18.72 60.3
vertex 5.03 9.08 60.3
vertex 0.58 8.17 59.46
endloop
endfacet
facet normal 0.1 0.13 -0.99
outer loop
vertex -10.27 18.27 59.78
vertex 0.58 8.17 59.46
vertex -3.29 8.96 59.19
endloop
endfacet
facet normal 0.18 0.22 -0.96
outer loop
vertex -10.27 18.27 59.78
vertex -7.99 18.72 60.3
vertex 0.58 8.17 59.46
endloop
endfacet
facet normal 0.13 0.16 -0.98
outer loop
vertex -12.52 17.59 59.38
vertex -10.27 18.27 59.78
vertex -3.29 8.96 59.19
endloop
endfacet
facet normal 0.06 0.09 -0.99
outer loop
vertex -14.14 15.46 59.08
vertex -12.52 17.59 59.38
vertex -3.29 8.96 59.19
endloop
endfacet
facet normal 0.02 0.02 -1
outer loop
vertex -14.14 15.46 59.08
vertex -3.29 8.96 59.19
vertex -7.25 8.63 59.09
endloop
endfacet
facet normal -0.06 -0.09 -0.99
outer loop
vertex -16.35 12.51 59.3
vertex -7.25 8.63 59.09
vertex -10.99 7.28 59.44
endloop
endfacet
facet normal -0.04 -0.04 -1
outer loop
vertex -16.35 12.51 59.3
vertex -14.14 15.46 59.08
vertex -7.25 8.63 59.09
endloop
endfacet
facet normal -0.15 -0.21 -0.97
outer loop
vertex -18.06 10.21 59.9
vertex -10.99 7.28 59.44
vertex -13.46 5.61 60.18
endloop
endfacet
facet normal -0.13 -0.16 -0.98
outer loop
vertex -18.06 10.21 59.9
vertex -16.35 12.51 59.3
vertex -10.99 7.28 59.44
endloop
endfacet
facet normal -0.21 -0.28 -0.94
outer loop
vertex -19.69 7.98 60.88
vertex -13.46 5.61 60.18
vertex -14.85 4.33 60.88
endloop
endfacet
facet normal -0.21 -0.26 -0.94
outer loop
vertex -19.69 7.98 60.88
vertex -18.06 10.21 59.9
vertex -13.46 5.61 60.18
endloop
endfacet
facet normal -0.35 -0.47 -0.81
outer loop
vertex 4.94 -17.05 64.07
vertex 6.57 -15.44 62.42
vertex 11.32 -19.02 62.42
endloop
endfacet
facet normal -0.36 -0.49 -0.79
outer loop
vertex 4.94 -17.05 64.07
vertex 11.32 -19.02 62.42
vertex 9.49 -21.31 64.66
endloop
endfacet
facet normal -0.43 -0.59 -0.68
outer loop
vertex 3.26 -18.29 65.98
vertex 9.49 -21.31 64.66
vertex 7.9 -23.26 67.36
endloop
endfacet
facet normal -0.42 -0.55 -0.72
outer loop
vertex 3.26 -18.29 65.98
vertex 4.94 -17.05 64.07
vertex 9.49 -21.31 64.66
endloop
endfacet
facet normal -0.5 -0.68 -0.54
outer loop
vertex 1.63 -19.21 68.09
vertex 7.9 -23.26 67.36
vertex 6.61 -24.79 70.46
endloop
endfacet
facet normal -0.47 -0.62 -0.63
outer loop
vertex 1.63 -19.21 68.09
vertex 3.26 -18.29 65.98
vertex 7.9 -23.26 67.36
endloop
endfacet
facet normal -0.55 -0.73 -0.4
outer loop
vertex 0.12 -19.86 70.39
vertex 6.61 -24.79 70.46
vertex 5.67 -25.85 73.73
endloop
endfacet
facet normal -0.51 -0.68 -0.53
outer loop
vertex 0.12 -19.86 70.39
vertex 1.63 -19.21 68.09
vertex 6.61 -24.79 70.46
endloop
endfacet
facet normal -0.54 -0.73 -0.41
outer loop
vertex -1.18 -20.3 72.86
vertex 0.12 -19.86 70.39
vertex 5.67 -25.85 73.73
endloop
endfacet
facet normal -0.58 -0.78 -0.24
outer loop
vertex -2 -20.53 74.98
vertex 5.67 -25.85 73.73
vertex 5.07 -26.45 77.2
endloop
endfacet
facet normal -0.58 -0.76 -0.31
outer loop
vertex -2 -20.53 74.98
vertex -1.18 -20.3 72.86
vertex 5.67 -25.85 73.73
endloop
endfacet
facet normal -0.59 -0.78 -0.21
outer loop
vertex -2.56 -20.7 77.2
vertex -2 -20.53 74.98
vertex 5.07 -26.45 77.2
endloop
endfacet
facet normal -0.35 -0.47 -0.81
outer loop
vertex -21.39 5.63 62.42
vertex -16.65 2.06 62.42
vertex -17.74 0.04 64.07
endloop
endfacet
facet normal -0.41 -0.55 -0.72
outer loop
vertex -23.1 3.24 64.66
vertex -17.74 0.04 64.07
vertex -18.48 -1.91 65.98
endloop
endfacet
facet normal -0.37 -0.48 -0.8
outer loop
vertex -23.1 3.24 64.66
vertex -21.39 5.63 62.42
vertex -17.74 0.04 64.07
endloop
endfacet
facet normal -0.46 -0.62 -0.63
outer loop
vertex -24.53 1.18 67.36
vertex -18.48 -1.91 65.98
vertex -18.91 -3.73 68.09
endloop
endfacet
facet normal -0.45 -0.58 -0.68
outer loop
vertex -24.53 1.18 67.36
vertex -23.1 3.24 64.66
vertex -18.48 -1.91 65.98
endloop
endfacet
facet normal -0.51 -0.68 -0.53
outer loop
vertex -25.65 -0.48 70.46
vertex -18.91 -3.73 68.09
vertex -19.12 -5.36 70.39
endloop
endfacet
facet normal -0.51 -0.67 -0.54
outer loop
vertex -25.65 -0.48 70.46
vertex -24.53 1.18 67.36
vertex -18.91 -3.73 68.09
endloop
endfacet
facet normal -0.55 -0.72 -0.41
outer loop
vertex -26.41 -1.67 73.73
vertex -19.12 -5.36 70.39
vertex -19.18 -6.73 72.86
endloop
endfacet
facet normal -0.57 -0.76 -0.31
outer loop
vertex -26.41 -1.67 73.73
vertex -19.18 -6.73 72.86
vertex -19.18 -7.59 74.98
endloop
endfacet
facet normal -0.55 -0.73 -0.4
outer loop
vertex -26.41 -1.67 73.73
vertex -25.65 -0.48 70.46
vertex -19.12 -5.36 70.39
endloop
endfacet
facet normal -0.59 -0.78 -0.21
outer loop
vertex -26.82 -2.42 77.2
vertex -19.18 -7.59 74.98
vertex -19.19 -8.17 77.2
endloop
endfacet
facet normal -0.59 -0.77 -0.24
outer loop
vertex -26.82 -2.42 77.2
vertex -26.41 -1.67 73.73
vertex -19.18 -7.59 74.98
endloop
endfacet
facet normal 0.8 -0.6 -0.03
outer loop
vertex -14.14 15.46 59.08
vertex -12.77 17.94 47.5
vertex -12.52 17.59 59.38
endloop
endfacet
facet normal 0.8 -0.6 -0.03
outer loop
vertex -16.35 12.51 59.3
vertex -20.03 8.23 48.85
vertex -12.77 17.94 47.5
endloop
endfacet
facet normal 0.8 -0.6 -0.03
outer loop
vertex -16.35 12.51 59.3
vertex -12.77 17.94 47.5
vertex -14.14 15.46 59.08
endloop
endfacet
facet normal 0.8 -0.6 -0.03
outer loop
vertex -18.06 10.21 59.9
vertex -20.03 8.23 48.85
vertex -16.35 12.51 59.3
endloop
endfacet
facet normal 0.8 -0.6 -0.04
outer loop
vertex -19.69 7.98 60.88
vertex -20.03 8.23 48.85
vertex -18.06 10.21 59.9
endloop
endfacet
facet normal 0.8 -0.6 -0.04
outer loop
vertex -29.1 -3.73 47.5
vertex -20.03 8.23 48.85
vertex -21.77 5.92 48.85
endloop
endfacet
facet normal 0.8 -0.6 -0.03
outer loop
vertex -29.1 -3.73 47.5
vertex -12.77 17.94 47.5
vertex -20.03 8.23 48.85
endloop
endfacet
facet normal 0.8 -0.6 -0.04
outer loop
vertex -21.39 5.63 62.42
vertex -29.1 -3.73 47.5
vertex -21.77 5.92 48.85
endloop
endfacet
facet normal 0.8 -0.6 -0.03
outer loop
vertex -23.1 3.24 64.66
vertex -29.1 -3.73 47.5
vertex -21.39 5.63 62.42
endloop
endfacet
facet normal 0.8 -0.6 -0.04
outer loop
vertex -24.53 1.18 67.36
vertex -29.1 -3.73 47.5
vertex -23.1 3.24 64.66
endloop
endfacet
facet normal 0.8 -0.6 -0.03
outer loop
vertex -25.65 -0.48 70.46
vertex -29.1 -3.73 47.5
vertex -24.53 1.18 67.36
endloop
endfacet
facet normal 0.8 -0.6 -0.03
outer loop
vertex -28.09 -4.11 77.2
vertex -25.65 -0.48 70.46
vertex -26.41 -1.67 73.73
endloop
endfacet
facet normal 0.8 -0.6 -0.04
outer loop
vertex -28.09 -4.11 77.2
vertex -26.41 -1.67 73.73
vertex -26.82 -2.42 77.2
endloop
endfacet
facet normal 0.8 -0.6 -0.03
outer loop
vertex -28.09 -4.11 77.2
vertex -29.1 -3.73 47.5
vertex -25.65 -0.48 70.46
endloop
endfacet
facet normal -0.8 0.6 -0.04
outer loop
vertex 7.9 -23.26 67.36
vertex 9.49 -21.31 64.66
vertex 4.44 -29 47.5
endloop
endfacet
facet normal -0.8 0.6 -0.03
outer loop
vertex 11.32 -19.02 62.42
vertex 11.69 -19.3 48.85
vertex 4.44 -29 47.5
endloop
endfacet
facet normal -0.8 0.6 -0.04
outer loop
vertex 11.32 -19.02 62.42
vertex 4.44 -29 47.5
vertex 9.49 -21.31 64.66
endloop
endfacet
facet normal -0.8 0.6 -0.03
outer loop
vertex 20.77 -7.34 47.5
vertex 11.69 -19.3 48.85
vertex 13.44 -16.98 48.85
endloop
endfacet
facet normal -0.8 0.6 -0.04
outer loop
vertex 20.77 -7.34 47.5
vertex 4.44 -29 47.5
vertex 11.69 -19.3 48.85
endloop
endfacet
facet normal -0.8 0.6 -0.03
outer loop
vertex 6.61 -24.79 70.46
vertex 7.9 -23.26 67.36
vertex 4.44 -29 47.5
endloop
endfacet
facet normal -0.8 0.6 -0.04
outer loop
vertex 14.51 -14.92 60.03
vertex 13.44 -16.98 48.85
vertex 13.1 -16.73 60.88
endloop
endfacet
facet normal -0.8 0.6 -0.03
outer loop
vertex 3.8 -28.13 77.2
vertex 5.67 -25.85 73.73
vertex 6.61 -24.79 70.46
endloop
endfacet
facet normal -0.8 0.6 -0.03
outer loop
vertex 3.8 -28.13 77.2
vertex 6.61 -24.79 70.46
vertex 4.44 -29 47.5
endloop
endfacet
facet normal -0.8 0.6 -0.03
outer loop
vertex 15.96 -13.03 59.45
vertex 13.44 -16.98 48.85
vertex 14.51 -14.92 60.03
endloop
endfacet
facet normal -0.8 0.6 -0.03
outer loop
vertex 5.07 -26.45 77.2
vertex 5.67 -25.85 73.73
vertex 3.8 -28.13 77.2
endloop
endfacet
facet normal -0.8 0.6 -0.03
outer loop
vertex 18.17 -10.12 59.1
vertex 20.77 -7.34 47.5
vertex 13.44 -16.98 48.85
endloop
endfacet
facet normal -0.8 0.6 -0.03
outer loop
vertex 18.17 -10.12 59.1
vertex 13.44 -16.98 48.85
vertex 15.96 -13.03 59.45
endloop
endfacet
facet normal -0.8 0.6 -0.04
outer loop
vertex 20.36 -7.19 59.38
vertex 20.77 -7.34 47.5
vertex 18.17 -10.12 59.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -14.14 -21.18 77.2
vertex -12.15 -18.53 77.2
vertex -9.92 -19.66 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.53 -20.41 77.2
vertex -14.14 -21.18 77.2
vertex -9.92 -19.66 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.58 -28.8 77.2
vertex 5.07 -26.45 77.2
vertex 3.8 -28.13 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.58 -28.8 77.2
vertex -2.56 -20.7 77.2
vertex 5.07 -26.45 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.14 -29.47 77.2
vertex -7.53 -20.41 77.2
vertex -5.06 -20.76 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.14 -29.47 77.2
vertex -5.06 -20.76 77.2
vertex -2.56 -20.7 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.14 -29.47 77.2
vertex -14.14 -21.18 77.2
vertex -7.53 -20.41 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.75 -29.25 77.2
vertex -3.14 -29.47 77.2
vertex -2.56 -20.7 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.75 -29.25 77.2
vertex -2.56 -20.7 77.2
vertex 1.58 -28.8 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -28.11 -6.43 77.2
vertex -28.09 -4.11 77.2
vertex -26.82 -2.42 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -19.19 -8.17 77.2
vertex -27.91 -8.78 77.2
vertex -28.11 -6.43 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -19.19 -8.17 77.2
vertex -28.11 -6.43 77.2
vertex -26.82 -2.42 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -27.46 -11.14 77.2
vertex -27.91 -8.78 77.2
vertex -19.19 -8.17 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.56 -10.59 77.2
vertex -27.46 -11.14 77.2
vertex -19.19 -8.17 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17.54 -12.87 77.2
vertex -27.46 -11.14 77.2
vertex -18.56 -10.59 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.46 -19.44 77.2
vertex -17.54 -12.87 77.2
vertex -16.16 -14.95 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.46 -19.44 77.2
vertex -16.16 -14.95 77.2
vertex -14.46 -16.79 77.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.46 -19.44 77.2
vertex -27.46 -11.14 77.2
vertex -17.54 -12.87 77.2
endloop
endfacet
facet normal 0.43 0.56 -0.71
outer loop
vertex -14.14 -21.18 77.2
vertex -5.55 -29.53 75.71
vertex -10.44 -28.83 73.32
endloop
endfacet
facet normal 0.42 0.56 -0.71
outer loop
vertex -14.14 -21.18 77.2
vertex -3.14 -29.47 77.2
vertex -5.55 -29.53 75.71
endloop
endfacet
facet normal 0.43 0.56 -0.71
outer loop
vertex -14.66 -27.3 71.99
vertex -14.14 -21.18 77.2
vertex -10.44 -28.83 73.32
endloop
endfacet
facet normal 0.42 0.57 -0.71
outer loop
vertex -17.52 -25.67 71.58
vertex -14.14 -21.18 77.2
vertex -14.66 -27.3 71.99
endloop
endfacet
facet normal 0.43 0.57 -0.71
outer loop
vertex -21.83 -22 71.92
vertex -16.46 -19.44 77.2
vertex -19.84 -23.92 71.58
endloop
endfacet
facet normal 0.43 0.56 -0.71
outer loop
vertex -23.58 -19.85 72.58
vertex -16.46 -19.44 77.2
vertex -21.83 -22 71.92
endloop
endfacet
facet normal 0.43 0.56 -0.71
outer loop
vertex -25.11 -17.43 73.59
vertex -16.46 -19.44 77.2
vertex -23.58 -19.85 72.58
endloop
endfacet
facet normal 0.43 0.56 -0.71
outer loop
vertex -26.45 -14.54 75.1
vertex -27.46 -11.14 77.2
vertex -16.46 -19.44 77.2
endloop
endfacet
facet normal 0.43 0.57 -0.71
outer loop
vertex -26.45 -14.54 75.1
vertex -16.46 -19.44 77.2
vertex -25.11 -17.43 73.59
endloop
endfacet
facet normal 0.8 -0.6 0
outer loop
vertex 7.33 7.31 60.3
vertex 5.66 5.1 59.55
vertex 5.38 4.73 48.85
endloop
endfacet
facet normal 0.8 -0.6 0
outer loop
vertex 7.33 7.31 60.3
vertex 5.38 4.73 48.85
vertex 11.99 13.49 48.85
endloop
endfacet
facet normal 0.8 -0.6 0
outer loop
vertex 11.74 13.17 60.3
vertex 7.33 7.31 60.3
vertex 11.99 13.49 48.85
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.07 6.47 48.85
vertex 9.67 15.23 48.85
vertex 11.99 13.49 48.85
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.38 4.73 48.85
vertex 3.07 6.47 48.85
vertex 11.99 13.49 48.85
endloop
endfacet
facet normal -0.8 0.6 0
outer loop
vertex 5.03 9.08 60.3
vertex 9.43 14.91 60.3
vertex 9.67 15.23 48.85
endloop
endfacet
facet normal -0.8 0.6 0
outer loop
vertex 5.03 9.08 60.3
vertex 9.67 15.23 48.85
vertex 3.07 6.47 48.85
endloop
endfacet
facet normal -0.8 0.6 0
outer loop
vertex 3.35 6.85 59.55
vertex 5.03 9.08 60.3
vertex 3.07 6.47 48.85
endloop
endfacet
facet normal -0.73 0.55 0.4
outer loop
vertex -16.17 1.7 48.85
vertex -14.43 4.01 48.85
vertex -15.59 2.69 48.55
endloop
endfacet
facet normal -0.87 0.43 -0.25
outer loop
vertex -17.38 -0.91 48.55
vertex -16.17 1.7 48.85
vertex -15.59 2.69 48.55
endloop
endfacet
facet normal -0.7 -0.68 -0.22
outer loop
vertex -13.71 -15.79 48.85
vertex -15.14 -14.23 48.55
vertex -12.88 -16.54 48.55
endloop
endfacet
facet normal -0.57 -0.76 0.31
outer loop
vertex -11.4 -17.54 48.85
vertex -13.71 -15.79 48.85
vertex -12.88 -16.54 48.55
endloop
endfacet
facet normal -0.5 -0.82 -0.28
outer loop
vertex -10.16 -18.19 48.55
vertex -11.4 -17.54 48.85
vertex -12.88 -16.54 48.55
endloop
endfacet
facet normal -0.97 -0.25 -0.07
outer loop
vertex -18.56 -10.59 77.2
vertex -19.19 -8.17 77.2
vertex -19.18 -7.59 74.98
endloop
endfacet
facet normal 0.71 -0.65 -0.27
outer loop
vertex 7.26 -13.68 48.55
vertex 6.09 -15.08 48.85
vertex 5.11 -16.02 48.55
endloop
endfacet
facet normal 0.76 -0.58 0.29
outer loop
vertex 7.84 -12.76 48.85
vertex 6.09 -15.08 48.85
vertex 7.26 -13.68 48.55
endloop
endfacet
facet normal 0.85 -0.46 -0.25
outer loop
vertex 8.79 -10.83 48.55
vertex 7.84 -12.76 48.85
vertex 7.26 -13.68 48.55
endloop
endfacet
facet normal 0.02 -1 -0.07
outer loop
vertex -2.56 -20.7 77.2
vertex -5.06 -20.76 77.2
vertex -2 -20.53 74.98
endloop
endfacet
facet normal 0.74 0.66 -0.1
outer loop
vertex 5.38 4.73 48.85
vertex 7.24 2.59 48.55
vertex 5.04 5.07 48.55
endloop
endfacet
facet normal 0.59 0.78 0.22
outer loop
vertex 5.04 5.07 48.55
vertex 3.07 6.47 48.85
vertex 5.38 4.73 48.85
endloop
endfacet
facet normal 0.43 0.72 -0.55
outer loop
vertex 0.85 7.56 48.55
vertex 3.07 6.47 48.85
vertex 5.04 5.07 48.55
endloop
endfacet
facet normal -0.67 0.66 -0.34
outer loop
vertex -14.43 4.01 48.85
vertex -12.89 5.41 48.55
vertex -15.59 2.69 48.55
endloop
endfacet
facet normal -0.91 0.41 -0.04
outer loop
vertex -17.85 -1.35 55.71
vertex -16.65 2.06 62.42
vertex -16.17 1.7 48.85
endloop
endfacet
facet normal -0.97 0.25 -0.05
outer loop
vertex -17.85 -1.35 55.71
vertex -17.38 -0.91 48.55
vertex -17.96 -3.14 48.55
endloop
endfacet
facet normal -0.91 0.42 -0.03
outer loop
vertex -17.85 -1.35 55.71
vertex -16.17 1.7 48.85
vertex -17.38 -0.91 48.55
endloop
endfacet
facet normal -1 0.09 -0.03
outer loop
vertex -18.46 -6.28 55.71
vertex -17.96 -3.14 48.55
vertex -18.17 -5.5 48.55
endloop
endfacet
facet normal -1 -0.08 -0.05
outer loop
vertex -18.46 -6.28 55.71
vertex -18.17 -5.5 48.55
vertex -17.97 -7.88 48.55
endloop
endfacet
facet normal -0.99 0.12 -0.02
outer loop
vertex -18.46 -6.28 55.71
vertex -17.85 -1.35 55.71
vertex -17.96 -3.14 48.55
endloop
endfacet
facet normal -0.94 0.33 -0.03
outer loop
vertex -18.15 -1.26 62.88
vertex -18.48 -1.91 65.98
vertex -17.74 0.04 64.07
endloop
endfacet
facet normal -0.91 0.41 -0.04
outer loop
vertex -18.15 -1.26 62.88
vertex -16.65 2.06 62.42
vertex -17.85 -1.35 55.71
endloop
endfacet
facet normal -0.99 0.12 -0.04
outer loop
vertex -18.15 -1.26 62.88
vertex -17.85 -1.35 55.71
vertex -18.46 -6.28 55.71
endloop
endfacet
facet normal -0.91 0.4 -0.12
outer loop
vertex -18.15 -1.26 62.88
vertex -17.74 0.04 64.07
vertex -16.65 2.06 62.42
endloop
endfacet
facet normal -0.97 -0.25 -0.03
outer loop
vertex -17.34 -11.13 55.67
vertex -17.97 -7.88 48.55
vertex -17.37 -10.2 48.55
endloop
endfacet
facet normal -0.91 -0.41 -0.05
outer loop
vertex -17.34 -11.13 55.67
vertex -17.37 -10.2 48.55
vertex -16.4 -12.34 48.55
endloop
endfacet
facet normal -0.83 -0.55 -0.02
outer loop
vertex -17.34 -11.13 55.67
vertex -16.4 -12.34 48.55
vertex -15.14 -14.23 48.55
endloop
endfacet
facet normal -0.74 -0.67 0.06
outer loop
vertex -17.34 -11.13 55.67
vertex -15.14 -14.23 48.55
vertex -13.71 -15.79 48.85
endloop
endfacet
facet normal -0.97 -0.22 -0.02
outer loop
vertex -17.34 -11.13 55.67
vertex -18.46 -6.28 55.71
vertex -17.97 -7.88 48.55
endloop
endfacet
facet normal -0.99 0.13 -0.09
outer loop
vertex -18.77 -6.3 62.88
vertex -18.91 -3.73 68.09
vertex -18.48 -1.91 65.98
endloop
endfacet
facet normal -0.99 0.12 -0.08
outer loop
vertex -18.77 -6.3 62.88
vertex -18.48 -1.91 65.98
vertex -18.15 -1.26 62.88
endloop
endfacet
facet normal -0.99 0.12 -0.04
outer loop
vertex -18.77 -6.3 62.88
vertex -18.15 -1.26 62.88
vertex -18.46 -6.28 55.71
endloop
endfacet
facet normal -0.97 -0.22 -0.04
outer loop
vertex -17.34 -11.13 55.67
vertex -18.77 -6.3 62.88
vertex -18.46 -6.28 55.71
endloop
endfacet
facet normal -0.82 -0.58 -0.04
outer loop
vertex -17.34 -11.13 55.67
vertex -13.71 -15.79 48.85
vertex -14.46 -16.79 77.2
endloop
endfacet
facet normal -1 -0.01 -0.1
outer loop
vertex -19.08 -6.32 70.04
vertex -19.12 -5.36 70.39
vertex -18.91 -3.73 68.09
endloop
endfacet
facet normal -1 -0.03 -0.04
outer loop
vertex -19.08 -6.32 70.04
vertex -19.18 -6.73 72.86
vertex -19.12 -5.36 70.39
endloop
endfacet
facet normal -1 0.03 -0.04
outer loop
vertex -19.08 -6.32 70.04
vertex -18.91 -3.73 68.09
vertex -18.77 -6.3 62.88
endloop
endfacet
facet normal -0.97 -0.21 -0.09
outer loop
vertex -17.92 -11.37 70.04
vertex -19.18 -7.59 74.98
vertex -19.18 -6.73 72.86
endloop
endfacet
facet normal -0.82 -0.58 -0.04
outer loop
vertex -17.92 -11.37 70.04
vertex -17.34 -11.13 55.67
vertex -14.46 -16.79 77.2
endloop
endfacet
facet normal -0.97 -0.22 -0.07
outer loop
vertex -17.92 -11.37 70.04
vertex -19.18 -6.73 72.86
vertex -19.08 -6.32 70.04
endloop
endfacet
facet normal -0.97 -0.22 -0.04
outer loop
vertex -17.92 -11.37 70.04
vertex -19.08 -6.32 70.04
vertex -18.77 -6.3 62.88
endloop
endfacet
facet normal -0.97 -0.22 -0.04
outer loop
vertex -17.92 -11.37 70.04
vertex -18.77 -6.3 62.88
vertex -17.34 -11.13 55.67
endloop
endfacet
facet normal -0.97 -0.24 -0.06
outer loop
vertex -17.92 -11.37 70.04
vertex -18.56 -10.59 77.2
vertex -19.18 -7.59 74.98
endloop
endfacet
facet normal -0.91 -0.41 -0.04
outer loop
vertex -17.92 -11.37 70.04
vertex -17.54 -12.87 77.2
vertex -18.56 -10.59 77.2
endloop
endfacet
facet normal -0.83 -0.55 -0.07
outer loop
vertex -17.92 -11.37 70.04
vertex -16.16 -14.95 77.2
vertex -17.54 -12.87 77.2
endloop
endfacet
facet normal -0.73 -0.67 -0.16
outer loop
vertex -17.92 -11.37 70.04
vertex -14.46 -16.79 77.2
vertex -16.16 -14.95 77.2
endloop
endfacet
facet normal -0.35 -0.94 0
outer loop
vertex -5.92 -19.74 55.67
vertex -10.16 -18.19 48.55
vertex -8.05 -18.98 48.55
endloop
endfacet
facet normal -0.2 -0.98 -0.05
outer loop
vertex -5.92 -19.74 55.67
vertex -8.05 -18.98 48.55
vertex -5.77 -19.44 48.55
endloop
endfacet
facet normal -0.03 -1 -0.04
outer loop
vertex -5.92 -19.74 55.67
vertex -5.77 -19.44 48.55
vertex -3.39 -19.51 48.55
endloop
endfacet
facet normal -0.45 -0.89 0.07
outer loop
vertex -5.92 -19.74 55.67
vertex -11.4 -17.54 48.85
vertex -10.16 -18.19 48.55
endloop
endfacet
facet normal 0.05 -1 -0.01
outer loop
vertex -0.95 -19.48 55.71
vertex -5.92 -19.74 55.67
vertex -3.39 -19.51 48.55
endloop
endfacet
facet normal 0.14 -0.99 -0.04
outer loop
vertex -0.95 -19.48 55.71
vertex -3.39 -19.51 48.55
vertex -1.02 -19.17 48.55
endloop
endfacet
facet normal 0.31 -0.95 -0.04
outer loop
vertex -0.95 -19.48 55.71
vertex -1.02 -19.17 48.55
vertex 1.25 -18.44 48.55
endloop
endfacet
facet normal -0.33 -0.94 -0.04
outer loop
vertex -5.92 -19.74 55.67
vertex -12.15 -18.53 77.2
vertex -11.4 -17.54 48.85
endloop
endfacet
facet normal 0.46 -0.89 -0.04
outer loop
vertex 3.63 -17.54 55.71
vertex 1.25 -18.44 48.55
vertex 3.31 -17.37 48.55
endloop
endfacet
facet normal 0.6 -0.8 -0.05
outer loop
vertex 3.63 -17.54 55.71
vertex 3.31 -17.37 48.55
vertex 5.11 -16.02 48.55
endloop
endfacet
facet normal 0.39 -0.92 -0.01
outer loop
vertex 3.63 -17.54 55.71
vertex -0.95 -19.48 55.71
vertex 1.25 -18.44 48.55
endloop
endfacet
facet normal 0.64 -0.76 -0.04
outer loop
vertex 3.63 -17.54 55.71
vertex 6.09 -15.08 48.85
vertex 6.57 -15.44 62.42
endloop
endfacet
facet normal 0.69 -0.72 -0.01
outer loop
vertex 3.63 -17.54 55.71
vertex 5.11 -16.02 48.55
vertex 6.09 -15.08 48.85
endloop
endfacet
facet normal 0.05 -1 -0.04
outer loop
vertex -0.88 -19.78 62.88
vertex -5.92 -19.74 55.67
vertex -0.95 -19.48 55.71
endloop
endfacet
facet normal 0.39 -0.92 -0.04
outer loop
vertex -0.88 -19.78 62.88
vertex -0.95 -19.48 55.71
vertex 3.63 -17.54 55.71
endloop
endfacet
facet normal 0.4 -0.91 -0.09
outer loop
vertex -0.88 -19.78 62.88
vertex 3.26 -18.29 65.98
vertex 1.63 -19.21 68.09
endloop
endfacet
facet normal 0.03 -1 -0.06
outer loop
vertex -5.99 -20.36 70.04
vertex -2 -20.53 74.98
vertex -5.06 -20.76 77.2
endloop
endfacet
facet normal 0.05 -1 -0.04
outer loop
vertex -5.99 -20.36 70.04
vertex -5.92 -19.74 55.67
vertex -0.88 -19.78 62.88
endloop
endfacet
facet normal -0.33 -0.94 -0.04
outer loop
vertex -5.99 -20.36 70.04
vertex -12.15 -18.53 77.2
vertex -5.92 -19.74 55.67
endloop
endfacet
facet normal 0.06 -0.99 -0.08
outer loop
vertex -5.99 -20.36 70.04
vertex -1.18 -20.3 72.86
vertex -2 -20.53 74.98
endloop
endfacet
facet normal -0.45 -0.88 -0.16
outer loop
vertex -5.99 -20.36 70.04
vertex -9.92 -19.66 77.2
vertex -12.15 -18.53 77.2
endloop
endfacet
facet normal -0.3 -0.95 -0.07
outer loop
vertex -5.99 -20.36 70.04
vertex -7.53 -20.41 77.2
vertex -9.92 -19.66 77.2
endloop
endfacet
facet normal -0.14 -0.99 -0.04
outer loop
vertex -5.99 -20.36 70.04
vertex -5.06 -20.76 77.2
vertex -7.53 -20.41 77.2
endloop
endfacet
facet normal 0.39 -0.92 -0.08
outer loop
vertex 3.8 -17.8 62.88
vertex 3.26 -18.29 65.98
vertex -0.88 -19.78 62.88
endloop
endfacet
facet normal 0.64 -0.76 -0.04
outer loop
vertex 3.8 -17.8 62.88
vertex 3.63 -17.54 55.71
vertex 6.57 -15.44 62.42
endloop
endfacet
facet normal 0.39 -0.92 -0.04
outer loop
vertex 3.8 -17.8 62.88
vertex -0.88 -19.78 62.88
vertex 3.63 -17.54 55.71
endloop
endfacet
facet normal 0.63 -0.77 -0.12
outer loop
vertex 3.8 -17.8 62.88
vertex 6.57 -15.44 62.42
vertex 4.94 -17.05 64.07
endloop
endfacet
facet normal 0.57 -0.82 -0.03
outer loop
vertex 3.8 -17.8 62.88
vertex 4.94 -17.05 64.07
vertex 3.26 -18.29 65.98
endloop
endfacet
facet normal 0.05 -1 -0.04
outer loop
vertex -0.81 -20.09 70.04
vertex -5.99 -20.36 70.04
vertex -0.88 -19.78 62.88
endloop
endfacet
facet normal 0.31 -0.95 -0.04
outer loop
vertex -0.81 -20.09 70.04
vertex -0.88 -19.78 62.88
vertex 1.63 -19.21 68.09
endloop
endfacet
facet normal 0.05 -1 -0.07
outer loop
vertex -0.81 -20.09 70.04
vertex -1.18 -20.3 72.86
vertex -5.99 -20.36 70.04
endloop
endfacet
facet normal 0.27 -0.96 -0.09
outer loop
vertex -0.81 -20.09 70.04
vertex 1.63 -19.21 68.09
vertex 0.12 -19.86 70.39
endloop
endfacet
facet normal 0.25 -0.97 -0.04
outer loop
vertex -0.81 -20.09 70.04
vertex 0.12 -19.86 70.39
vertex -1.18 -20.3 72.86
endloop
endfacet
facet normal 0.9 -0.44 -0.02
outer loop
vertex 9.52 -9.72 55.71
vertex 7.84 -12.76 48.85
vertex 8.79 -10.83 48.55
endloop
endfacet
facet normal 0.95 -0.3 -0.05
outer loop
vertex 9.52 -9.72 55.71
vertex 8.79 -10.83 48.55
vertex 9.48 -8.66 48.55
endloop
endfacet
facet normal 0.99 -0.14 -0.03
outer loop
vertex 9.52 -9.72 55.71
vertex 9.48 -8.66 48.55
vertex 9.81 -6.34 48.55
endloop
endfacet
facet normal 0.97 -0.25 -0.03
outer loop
vertex 9.52 -9.72 55.71
vertex 10.1 -7.95 59.36
vertex 9.39 -10.76 59.94
endloop
endfacet
facet normal 0.88 -0.46 -0.09
outer loop
vertex 9.52 -9.72 55.71
vertex 9.39 -10.76 59.94
vertex 8.26 -13.08 60.88
endloop
endfacet
facet normal 0.91 -0.41 -0.04
outer loop
vertex 9.52 -9.72 55.71
vertex 8.26 -13.08 60.88
vertex 7.84 -12.76 48.85
endloop
endfacet
facet normal 1 0.03 -0.05
outer loop
vertex 10.13 -4.78 55.71
vertex 9.81 -6.34 48.55
vertex 9.74 -3.95 48.55
endloop
endfacet
facet normal 0.98 0.2 -0.03
outer loop
vertex 10.13 -4.78 55.71
vertex 9.74 -3.95 48.55
vertex 9.27 -1.6 48.55
endloop
endfacet
facet normal 0.99 -0.12 -0.02
outer loop
vertex 10.13 -4.78 55.71
vertex 9.52 -9.72 55.71
vertex 9.81 -6.34 48.55
endloop
endfacet
facet normal 0.99 -0.12 -0.1
outer loop
vertex 10.13 -4.78 55.71
vertex 10.1 -7.95 59.36
vertex 9.52 -9.72 55.71
endloop
endfacet
facet normal 1 0.07 -0.02
outer loop
vertex 10.13 -4.78 55.71
vertex 10.08 -2.9 59.1
vertex 10.29 -5.92 59.16
endloop
endfacet
facet normal 0.99 -0.1 -0.08
outer loop
vertex 10.13 -4.78 55.71
vertex 10.29 -5.92 59.16
vertex 10.1 -7.95 59.36
endloop
endfacet
facet normal 0.97 0.22 -0.11
outer loop
vertex 9.01 0.06 55.71
vertex 10.08 -2.9 59.1
vertex 10.13 -4.78 55.71
endloop
endfacet
facet normal 0.93 0.36 -0.05
outer loop
vertex 9.01 0.06 55.71
vertex 9.27 -1.6 48.55
vertex 8.42 0.61 48.55
endloop
endfacet
facet normal 0.86 0.51 -0.03
outer loop
vertex 9.01 0.06 55.71
vertex 8.42 0.61 48.55
vertex 7.24 2.59 48.55
endloop
endfacet
facet normal 0.88 0.48 -0.04
outer loop
vertex 9.01 0.06 55.71
vertex 7.74 2.73 59.44
vertex 9.16 0.09 59.25
endloop
endfacet
facet normal 0.95 0.3 -0.04
outer loop
vertex 9.01 0.06 55.71
vertex 9.16 0.09 59.25
vertex 10.08 -2.9 59.1
endloop
endfacet
facet normal 0.97 0.23 -0.02
outer loop
vertex 9.01 0.06 55.71
vertex 10.13 -4.78 55.71
vertex 9.27 -1.6 48.55
endloop
endfacet
facet normal 0.84 0.54 -0.01
outer loop
vertex 6.3 4.23 55.71
vertex 9.01 0.06 55.71
vertex 7.24 2.59 48.55
endloop
endfacet
facet normal 0.75 0.66 -0.05
outer loop
vertex 6.3 4.23 55.71
vertex 7.24 2.59 48.55
vertex 5.38 4.73 48.85
endloop
endfacet
facet normal 0.7 0.71 -0.04
outer loop
vertex 6.3 4.23 55.71
vertex 5.38 4.73 48.85
vertex 5.66 5.1 59.55
endloop
endfacet
facet normal 0.75 0.66 -0.02
outer loop
vertex 6.3 4.23 55.71
vertex 5.66 5.1 59.55
vertex 7.74 2.73 59.44
endloop
endfacet
facet normal 0.83 0.54 -0.1
outer loop
vertex 6.3 4.23 55.71
vertex 7.74 2.73 59.44
vertex 9.01 0.06 55.71
endloop
endfacet
facet normal 0.43 0.9 -0.03
outer loop
vertex 2.33 7.22 55.71
vertex 0.58 8.17 59.46
vertex 3.35 6.85 59.55
endloop
endfacet
facet normal 0.48 0.88 -0.04
outer loop
vertex 2.33 7.22 55.71
vertex 3.35 6.85 59.55
vertex 3.07 6.47 48.85
endloop
endfacet
facet normal 0.45 0.89 -0.05
outer loop
vertex 2.33 7.22 55.71
vertex 3.07 6.47 48.85
vertex 0.85 7.56 48.55
endloop
endfacet
facet normal 0.29 0.96 -0.01
outer loop
vertex -2.42 8.67 55.71
vertex 2.33 7.22 55.71
vertex 0.85 7.56 48.55
endloop
endfacet
facet normal 0.29 0.95 -0.11
outer loop
vertex -2.42 8.67 55.71
vertex 0.58 8.17 59.46
vertex 2.33 7.22 55.71
endloop
endfacet
facet normal 0.26 0.97 -0.03
outer loop
vertex -2.42 8.67 55.71
vertex 0.85 7.56 48.55
vertex -1.81 8.27 48.55
endloop
endfacet
facet normal 0.08 1 -0.05
outer loop
vertex -2.42 8.67 55.71
vertex -1.81 8.27 48.55
vertex -4.17 8.47 48.55
endloop
endfacet
facet normal 0.2 0.98 -0.03
outer loop
vertex -2.42 8.67 55.71
vertex -3.29 8.96 59.19
vertex 0.58 8.17 59.46
endloop
endfacet
facet normal -0.09 1 -0.03
outer loop
vertex -7.39 8.41 55.71
vertex -4.17 8.47 48.55
vertex -6.56 8.26 48.55
endloop
endfacet
facet normal -0.26 0.97 -0.05
outer loop
vertex -7.39 8.41 55.71
vertex -6.56 8.26 48.55
vertex -8.87 7.65 48.55
endloop
endfacet
facet normal -0.05 1 -0.02
outer loop
vertex -7.39 8.41 55.71
vertex -2.42 8.67 55.71
vertex -4.17 8.47 48.55
endloop
endfacet
facet normal -0.34 0.94 -0.05
outer loop
vertex -7.39 8.41 55.71
vertex -10.99 7.28 59.44
vertex -7.25 8.63 59.09
endloop
endfacet
facet normal -0.08 0.99 -0.06
outer loop
vertex -7.39 8.41 55.71
vertex -7.25 8.63 59.09
vertex -3.29 8.96 59.19
endloop
endfacet
facet normal -0.05 0.99 -0.1
outer loop
vertex -7.39 8.41 55.71
vertex -3.29 8.96 59.19
vertex -2.42 8.67 55.71
endloop
endfacet
facet normal -0.39 0.92 -0.1
outer loop
vertex -11.96 6.47 55.71
vertex -10.99 7.28 59.44
vertex -7.39 8.41 55.71
endloop
endfacet
facet normal -0.41 0.91 -0.03
outer loop
vertex -11.96 6.47 55.71
vertex -8.87 7.65 48.55
vertex -11.01 6.68 48.55
endloop
endfacet
facet normal -0.56 0.83 -0.05
outer loop
vertex -11.96 6.47 55.71
vertex -11.01 6.68 48.55
vertex -12.89 5.41 48.55
endloop
endfacet
facet normal -0.64 0.76 -0.04
outer loop
vertex -11.96 6.47 55.71
vertex -14.43 4.01 48.85
vertex -14.85 4.33 60.88
endloop
endfacet
facet normal -0.7 0.71 -0.1
outer loop
vertex -11.96 6.47 55.71
vertex -14.85 4.33 60.88
vertex -13.46 5.61 60.18
endloop
endfacet
facet normal -0.57 0.82 -0.03
outer loop
vertex -11.96 6.47 55.71
vertex -13.46 5.61 60.18
vertex -10.99 7.28 59.44
endloop
endfacet
facet normal -0.39 0.92 -0.02
outer loop
vertex -11.96 6.47 55.71
vertex -7.39 8.41 55.71
vertex -8.87 7.65 48.55
endloop
endfacet
facet normal -0.67 0.74 -0.02
outer loop
vertex -11.96 6.47 55.71
vertex -12.89 5.41 48.55
vertex -14.43 4.01 48.85
endloop
endfacet
facet normal -0.6 -0.8 0
outer loop
vertex 6.57 -15.44 62.42
vertex 6.09 -15.08 48.85
vertex 11.69 -19.3 48.85
endloop
endfacet
facet normal -0.6 -0.8 0
outer loop
vertex 11.32 -19.02 62.42
vertex 6.57 -15.44 62.42
vertex 11.69 -19.3 48.85
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11.69 -19.3 48.85
vertex 6.09 -15.08 48.85
vertex 7.84 -12.76 48.85
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11.69 -19.3 48.85
vertex 7.84 -12.76 48.85
vertex 13.44 -16.98 48.85
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex 8.26 -13.08 60.88
vertex 13.1 -16.73 60.88
vertex 13.44 -16.98 48.85
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex 8.26 -13.08 60.88
vertex 13.44 -16.98 48.85
vertex 7.84 -12.76 48.85
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex -14.85 4.33 60.88
vertex -14.43 4.01 48.85
vertex -20.03 8.23 48.85
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex -19.69 7.98 60.88
vertex -14.85 4.33 60.88
vertex -20.03 8.23 48.85
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.19 4.26 48.55
vertex -8.87 7.65 48.55
vertex -6.56 8.26 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.45 4.46 48.55
vertex -6.56 8.26 48.55
vertex -4.17 8.47 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.45 4.46 48.55
vertex -6.19 4.26 48.55
vertex -6.56 8.26 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.86 3.76 48.55
vertex -11.01 6.68 48.55
vertex -8.87 7.65 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.86 3.76 48.55
vertex -8.87 7.65 48.55
vertex -6.19 4.26 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.71 4.36 48.55
vertex -4.17 8.47 48.55
vertex -1.81 8.27 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.71 4.36 48.55
vertex -4.45 4.46 48.55
vertex -4.17 8.47 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.41 2.98 48.55
vertex -12.89 5.41 48.55
vertex -11.01 6.68 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.41 2.98 48.55
vertex -11.01 6.68 48.55
vertex -7.86 3.76 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.02 3.96 48.55
vertex -1.81 8.27 48.55
vertex 0.85 7.56 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.02 3.96 48.55
vertex -2.71 4.36 48.55
vertex -1.81 8.27 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.81 1.94 48.55
vertex -12.89 5.41 48.55
vertex -9.41 2.98 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.81 1.94 48.55
vertex -15.59 2.69 48.55
vertex -12.89 5.41 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.58 3.27 48.55
vertex -1.02 3.96 48.55
vertex 0.85 7.56 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.58 3.27 48.55
vertex 0.85 7.56 48.55
vertex 5.04 5.07 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.01 0.67 48.55
vertex -15.59 2.69 48.55
vertex -10.81 1.94 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.04 2.31 48.55
vertex 0.58 3.27 48.55
vertex 5.04 5.07 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.97 -0.78 48.55
vertex -17.38 -0.91 48.55
vertex -15.59 2.69 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.97 -0.78 48.55
vertex -15.59 2.69 48.55
vertex -12.01 0.67 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.31 1.11 48.55
vertex 2.04 2.31 48.55
vertex 5.04 5.07 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.31 1.11 48.55
vertex 5.04 5.07 48.55
vertex 7.24 2.59 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.66 -2.38 48.55
vertex -17.38 -0.91 48.55
vertex -12.97 -0.78 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17.96 -3.14 48.55
vertex -17.38 -0.91 48.55
vertex -13.66 -2.38 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.35 -0.29 48.55
vertex 7.24 2.59 48.55
vertex 8.42 0.61 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.35 -0.29 48.55
vertex 3.31 1.11 48.55
vertex 7.24 2.59 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -14.06 -4.08 48.55
vertex -17.96 -3.14 48.55
vertex -13.66 -2.38 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.13 -1.84 48.55
vertex 4.35 -0.29 48.55
vertex 8.42 0.61 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.27 -1.6 48.55
vertex 5.13 -1.84 48.55
vertex 8.42 0.61 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.17 -5.5 48.55
vertex -17.96 -3.14 48.55
vertex -14.06 -4.08 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -14.16 -5.82 48.55
vertex -18.17 -5.5 48.55
vertex -14.06 -4.08 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.63 -3.51 48.55
vertex 5.13 -1.84 48.55
vertex 9.27 -1.6 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.74 -3.95 48.55
vertex 5.63 -3.51 48.55
vertex 9.27 -1.6 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17.97 -7.88 48.55
vertex -18.17 -5.5 48.55
vertex -14.16 -5.82 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.96 -7.55 48.55
vertex -17.97 -7.88 48.55
vertex -14.16 -5.82 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.83 -5.25 48.55
vertex 5.63 -3.51 48.55
vertex 9.74 -3.95 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.81 -6.34 48.55
vertex 5.83 -5.25 48.55
vertex 9.74 -3.95 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17.37 -10.2 48.55
vertex -13.96 -7.55 48.55
vertex -13.46 -9.22 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17.37 -10.2 48.55
vertex -17.97 -7.88 48.55
vertex -13.96 -7.55 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.73 -6.99 48.55
vertex 5.83 -5.25 48.55
vertex 9.81 -6.34 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.48 -8.66 48.55
vertex 5.32 -8.68 48.55
vertex 5.73 -6.99 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.48 -8.66 48.55
vertex 5.73 -6.99 48.55
vertex 9.81 -6.34 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.4 -12.34 48.55
vertex -13.46 -9.22 48.55
vertex -12.68 -10.78 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.4 -12.34 48.55
vertex -17.37 -10.2 48.55
vertex -13.46 -9.22 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.79 -10.83 48.55
vertex 5.32 -8.68 48.55
vertex 9.48 -8.66 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.79 -10.83 48.55
vertex 4.63 -10.28 48.55
vertex 5.32 -8.68 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.14 -14.23 48.55
vertex -12.68 -10.78 48.55
vertex -11.64 -12.18 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -15.14 -14.23 48.55
vertex -16.4 -12.34 48.55
vertex -12.68 -10.78 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.26 -13.68 48.55
vertex 3.68 -11.74 48.55
vertex 4.63 -10.28 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.26 -13.68 48.55
vertex 4.63 -10.28 48.55
vertex 8.79 -10.83 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.88 -16.54 48.55
vertex -11.64 -12.18 48.55
vertex -10.37 -13.38 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.88 -16.54 48.55
vertex -15.14 -14.23 48.55
vertex -11.64 -12.18 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.26 -13.68 48.55
vertex 2.48 -13.01 48.55
vertex 3.68 -11.74 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.88 -16.54 48.55
vertex -10.37 -13.38 48.55
vertex -8.92 -14.33 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.11 -16.02 48.55
vertex 2.48 -13.01 48.55
vertex 7.26 -13.68 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.16 -18.19 48.55
vertex -12.88 -16.54 48.55
vertex -8.92 -14.33 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.16 -18.19 48.55
vertex -8.92 -14.33 48.55
vertex -7.32 -15.02 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.31 -17.37 48.55
vertex 2.48 -13.01 48.55
vertex 5.11 -16.02 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.31 -17.37 48.55
vertex 1.08 -14.05 48.55
vertex 2.48 -13.01 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.05 -18.98 48.55
vertex -7.32 -15.02 48.55
vertex -5.62 -15.43 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.05 -18.98 48.55
vertex -10.16 -18.19 48.55
vertex -7.32 -15.02 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.25 -18.44 48.55
vertex 1.08 -14.05 48.55
vertex 3.31 -17.37 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.25 -18.44 48.55
vertex -0.48 -14.83 48.55
vertex 1.08 -14.05 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.77 -19.44 48.55
vertex -8.05 -18.98 48.55
vertex -5.62 -15.43 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.77 -19.44 48.55
vertex -5.62 -15.43 48.55
vertex -3.88 -15.53 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.02 -19.17 48.55
vertex -0.48 -14.83 48.55
vertex 1.25 -18.44 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.02 -19.17 48.55
vertex -2.15 -15.33 48.55
vertex -0.48 -14.83 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.39 -19.51 48.55
vertex -5.77 -19.44 48.55
vertex -3.88 -15.53 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.39 -19.51 48.55
vertex -2.15 -15.33 48.55
vertex -1.02 -19.17 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.39 -19.51 48.55
vertex -3.88 -15.53 48.55
vertex -2.15 -15.33 48.55
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -14.43 4.01 48.85
vertex -21.77 5.92 48.85
vertex -20.03 8.23 48.85
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -16.17 1.7 48.85
vertex -21.77 5.92 48.85
vertex -14.43 4.01 48.85
endloop
endfacet
facet normal -0.6 -0.8 0
outer loop
vertex -16.65 2.06 62.42
vertex -21.39 5.63 62.42
vertex -21.77 5.92 48.85
endloop
endfacet
facet normal -0.6 -0.8 0
outer loop
vertex -16.65 2.06 62.42
vertex -21.77 5.92 48.85
vertex -16.17 1.7 48.85
endloop
endfacet
facet normal -0.8 0.6 0
outer loop
vertex -19.84 -23.92 71.58
vertex -16.46 -19.44 77.2
vertex -14.46 -16.79 77.2
endloop
endfacet
facet normal -0.8 0.6 0
outer loop
vertex -19.84 -23.92 71.58
vertex -14.46 -16.79 77.2
vertex -13.71 -15.79 48.85
endloop
endfacet
facet normal -0.8 0.6 0
outer loop
vertex -19.84 -23.92 71.58
vertex -13.71 -15.79 48.85
vertex -20.32 -24.56 48.85
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18 -26.3 48.85
vertex -13.71 -15.79 48.85
vertex -11.4 -17.54 48.85
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18 -26.3 48.85
vertex -20.32 -24.56 48.85
vertex -13.71 -15.79 48.85
endloop
endfacet
facet normal 0.8 -0.6 0
outer loop
vertex -17.52 -25.67 71.58
vertex -18 -26.3 48.85
vertex -11.4 -17.54 48.85
endloop
endfacet
facet normal 0.8 -0.6 0
outer loop
vertex -12.15 -18.53 77.2
vertex -14.14 -21.18 77.2
vertex -17.52 -25.67 71.58
endloop
endfacet
facet normal 0.8 -0.6 0
outer loop
vertex -12.15 -18.53 77.2
vertex -17.52 -25.67 71.58
vertex -11.4 -17.54 48.85
endloop
endfacet
facet normal -1 0.06 0
outer loop
vertex -14.16 -5.82 48.55
vertex -14.06 -4.08 48.55
vertex -14.06 -4.08 40.04
endloop
endfacet
facet normal -1 0.06 0
outer loop
vertex -14.16 -5.82 48.55
vertex -14.06 -4.08 40.04
vertex -14.16 -5.82 40.05
endloop
endfacet
facet normal -0.99 -0.11 0
outer loop
vertex -13.96 -7.55 48.55
vertex -14.16 -5.82 40.05
vertex -13.96 -7.55 40.04
endloop
endfacet
facet normal -0.96 -0.29 0
outer loop
vertex -13.96 -7.55 48.55
vertex -13.96 -7.55 40.04
vertex -13.46 -9.22 40.05
endloop
endfacet
facet normal -0.99 -0.11 0
outer loop
vertex -13.96 -7.55 48.55
vertex -14.16 -5.82 48.55
vertex -14.16 -5.82 40.05
endloop
endfacet
facet normal -0.96 -0.29 0
outer loop
vertex -13.46 -9.22 48.55
vertex -13.96 -7.55 48.55
vertex -13.46 -9.22 40.05
endloop
endfacet
facet normal -0.89 -0.45 0
outer loop
vertex -12.68 -10.78 48.55
vertex -13.46 -9.22 40.05
vertex -12.68 -10.78 40.04
endloop
endfacet
facet normal -0.89 -0.45 0
outer loop
vertex -12.68 -10.78 48.55
vertex -13.46 -9.22 48.55
vertex -13.46 -9.22 40.05
endloop
endfacet
facet normal -0.8 -0.6 0
outer loop
vertex -11.64 -12.18 48.55
vertex -12.68 -10.78 40.04
vertex -11.64 -12.18 40.05
endloop
endfacet
facet normal -0.8 -0.6 0
outer loop
vertex -11.64 -12.18 48.55
vertex -12.68 -10.78 48.55
vertex -12.68 -10.78 40.04
endloop
endfacet
facet normal -0.69 -0.73 0
outer loop
vertex -10.37 -13.38 48.55
vertex -11.64 -12.18 40.05
vertex -10.37 -13.38 40.05
endloop
endfacet
facet normal -0.69 -0.73 0
outer loop
vertex -10.37 -13.38 48.55
vertex -11.64 -12.18 48.55
vertex -11.64 -12.18 40.05
endloop
endfacet
facet normal -0.55 -0.84 0
outer loop
vertex -8.92 -14.33 48.55
vertex -10.37 -13.38 48.55
vertex -10.37 -13.38 40.05
endloop
endfacet
facet normal -0.55 -0.84 0
outer loop
vertex -8.92 -14.33 48.55
vertex -10.37 -13.38 40.05
vertex -8.92 -14.33 40.05
endloop
endfacet
facet normal -0.39 -0.92 0
outer loop
vertex -8.92 -14.33 48.55
vertex -8.92 -14.33 40.05
vertex -7.31 -15.02 40.04
endloop
endfacet
facet normal -0.4 -0.92 0
outer loop
vertex -7.32 -15.02 48.55
vertex -8.92 -14.33 48.55
vertex -7.31 -15.02 40.04
endloop
endfacet
facet normal -0.23 -0.97 0
outer loop
vertex -5.62 -15.43 48.55
vertex -7.32 -15.02 48.55
vertex -7.31 -15.02 40.04
endloop
endfacet
facet normal -0.24 -0.97 0
outer loop
vertex -5.62 -15.43 48.55
vertex -7.31 -15.02 40.04
vertex -5.62 -15.43 40.05
endloop
endfacet
facet normal -0.06 -1 0
outer loop
vertex -5.62 -15.43 48.55
vertex -5.62 -15.43 40.05
vertex -3.88 -15.53 40.05
endloop
endfacet
facet normal -0.06 -1 0
outer loop
vertex -3.88 -15.53 48.55
vertex -5.62 -15.43 48.55
vertex -3.88 -15.53 40.05
endloop
endfacet
facet normal 0.11 -0.99 0
outer loop
vertex -2.15 -15.33 48.55
vertex -3.88 -15.53 48.55
vertex -3.88 -15.53 40.05
endloop
endfacet
facet normal 0.11 -0.99 0
outer loop
vertex -2.15 -15.33 48.55
vertex -3.88 -15.53 40.05
vertex -2.15 -15.33 40.05
endloop
endfacet
facet normal 0.29 -0.96 0
outer loop
vertex -2.15 -15.33 48.55
vertex -2.15 -15.33 40.05
vertex -0.48 -14.83 40.04
endloop
endfacet
facet normal 0.29 -0.96 0
outer loop
vertex -0.48 -14.83 48.55
vertex -2.15 -15.33 48.55
vertex -0.48 -14.83 40.04
endloop
endfacet
facet normal 0.45 -0.89 0
outer loop
vertex 1.08 -14.05 48.55
vertex -0.48 -14.83 48.55
vertex -0.48 -14.83 40.04
endloop
endfacet
facet normal 0.45 -0.89 0
outer loop
vertex 1.08 -14.05 48.55
vertex -0.48 -14.83 40.04
vertex 1.08 -14.05 40.05
endloop
endfacet
facet normal 0.6 -0.8 0
outer loop
vertex 1.08 -14.05 48.55
vertex 1.08 -14.05 40.05
vertex 2.48 -13.01 40.05
endloop
endfacet
facet normal 0.6 -0.8 0
outer loop
vertex 2.48 -13.01 48.55
vertex 1.08 -14.05 48.55
vertex 2.48 -13.01 40.05
endloop
endfacet
facet normal 0.73 -0.69 0
outer loop
vertex 3.68 -11.74 48.55
vertex 2.48 -13.01 48.55
vertex 2.48 -13.01 40.05
endloop
endfacet
facet normal 0.73 -0.69 0
outer loop
vertex 3.68 -11.74 48.55
vertex 2.48 -13.01 40.05
vertex 3.68 -11.74 40.05
endloop
endfacet
facet normal 0.84 -0.55 0
outer loop
vertex 4.63 -10.28 48.55
vertex 3.68 -11.74 48.55
vertex 3.68 -11.74 40.05
endloop
endfacet
facet normal 0.84 -0.55 0
outer loop
vertex 4.63 -10.28 48.55
vertex 3.68 -11.74 40.05
vertex 4.63 -10.28 40.04
endloop
endfacet
facet normal 0.92 -0.4 0
outer loop
vertex 5.32 -8.68 48.55
vertex 4.63 -10.28 48.55
vertex 4.63 -10.28 40.04
endloop
endfacet
facet normal 0.92 -0.4 0
outer loop
vertex 5.32 -8.68 48.55
vertex 4.63 -10.28 40.04
vertex 5.32 -8.68 40.05
endloop
endfacet
facet normal 0.97 -0.24 0
outer loop
vertex 5.73 -6.99 48.55
vertex 5.32 -8.68 48.55
vertex 5.32 -8.68 40.05
endloop
endfacet
facet normal 0.97 -0.24 0
outer loop
vertex 5.73 -6.99 48.55
vertex 5.32 -8.68 40.05
vertex 5.73 -6.99 40.05
endloop
endfacet
facet normal 1 -0.06 0
outer loop
vertex 5.83 -5.25 48.55
vertex 5.73 -6.99 40.05
vertex 5.83 -5.25 40.05
endloop
endfacet
facet normal 1 -0.06 0
outer loop
vertex 5.83 -5.25 48.55
vertex 5.73 -6.99 48.55
vertex 5.73 -6.99 40.05
endloop
endfacet
facet normal 0.99 0.11 0
outer loop
vertex 5.63 -3.51 48.55
vertex 5.83 -5.25 40.05
vertex 5.63 -3.51 40.04
endloop
endfacet
facet normal 0.99 0.11 0
outer loop
vertex 5.63 -3.51 48.55
vertex 5.83 -5.25 48.55
vertex 5.83 -5.25 40.05
endloop
endfacet
facet normal 0.96 0.29 0
outer loop
vertex 5.13 -1.84 48.55
vertex 5.63 -3.51 40.04
vertex 5.13 -1.84 40.05
endloop
endfacet
facet normal 0.89 0.45 0
outer loop
vertex 5.13 -1.84 48.55
vertex 5.13 -1.84 40.05
vertex 4.35 -0.29 40.05
endloop
endfacet
facet normal 0.96 0.29 0
outer loop
vertex 5.13 -1.84 48.55
vertex 5.63 -3.51 48.55
vertex 5.63 -3.51 40.04
endloop
endfacet
facet normal 0.89 0.45 0
outer loop
vertex 4.35 -0.29 48.55
vertex 5.13 -1.84 48.55
vertex 4.35 -0.29 40.05
endloop
endfacet
facet normal 0.8 0.6 0
outer loop
vertex 3.31 1.11 48.55
vertex 4.35 -0.29 48.55
vertex 4.35 -0.29 40.05
endloop
endfacet
facet normal 0.8 0.6 0
outer loop
vertex 3.31 1.11 48.55
vertex 4.35 -0.29 40.05
vertex 3.31 1.11 40.05
endloop
endfacet
facet normal 0.69 0.73 0
outer loop
vertex 2.04 2.31 48.55
vertex 3.31 1.11 40.05
vertex 2.04 2.31 40.04
endloop
endfacet
facet normal 0.69 0.73 0
outer loop
vertex 2.04 2.31 48.55
vertex 3.31 1.11 48.55
vertex 3.31 1.11 40.05
endloop
endfacet
facet normal 0.55 0.84 0
outer loop
vertex 0.58 3.27 48.55
vertex 2.04 2.31 40.04
vertex 0.58 3.27 40.05
endloop
endfacet
facet normal 0.55 0.84 0
outer loop
vertex 0.58 3.27 48.55
vertex 2.04 2.31 48.55
vertex 2.04 2.31 40.04
endloop
endfacet
facet normal 0.4 0.92 0
outer loop
vertex -1.02 3.96 48.55
vertex 0.58 3.27 40.05
vertex -1.02 3.96 40.05
endloop
endfacet
facet normal 0.23 0.97 0
outer loop
vertex -1.02 3.96 48.55
vertex -1.02 3.96 40.05
vertex -2.71 4.36 40.05
endloop
endfacet
facet normal 0.4 0.92 0
outer loop
vertex -1.02 3.96 48.55
vertex 0.58 3.27 48.55
vertex 0.58 3.27 40.05
endloop
endfacet
facet normal 0.23 0.97 0
outer loop
vertex -2.71 4.36 48.55
vertex -1.02 3.96 48.55
vertex -2.71 4.36 40.05
endloop
endfacet
facet normal 0.06 1 0
outer loop
vertex -4.45 4.46 48.55
vertex -2.71 4.36 40.05
vertex -4.45 4.46 40.04
endloop
endfacet
facet normal -0.11 0.99 0
outer loop
vertex -4.45 4.46 48.55
vertex -4.45 4.46 40.04
vertex -6.19 4.26 40.05
endloop
endfacet
facet normal 0.06 1 0
outer loop
vertex -4.45 4.46 48.55
vertex -2.71 4.36 48.55
vertex -2.71 4.36 40.05
endloop
endfacet
facet normal -0.11 0.99 0
outer loop
vertex -6.19 4.26 48.55
vertex -4.45 4.46 48.55
vertex -6.19 4.26 40.05
endloop
endfacet
facet normal -0.29 0.96 0
outer loop
vertex -7.86 3.76 48.55
vertex -6.19 4.26 40.05
vertex -7.86 3.76 40.05
endloop
endfacet
facet normal -0.29 0.96 0
outer loop
vertex -7.86 3.76 48.55
vertex -6.19 4.26 48.55
vertex -6.19 4.26 40.05
endloop
endfacet
facet normal -0.45 0.89 0
outer loop
vertex -9.41 2.98 48.55
vertex -7.86 3.76 48.55
vertex -7.86 3.76 40.05
endloop
endfacet
facet normal -0.45 0.89 0
outer loop
vertex -9.41 2.98 48.55
vertex -7.86 3.76 40.05
vertex -9.41 2.98 40.05
endloop
endfacet
facet normal -0.6 0.8 0
outer loop
vertex -9.41 2.98 48.55
vertex -9.41 2.98 40.05
vertex -10.81 1.94 40.04
endloop
endfacet
facet normal -0.6 0.8 0
outer loop
vertex -10.81 1.94 48.55
vertex -9.41 2.98 48.55
vertex -10.81 1.94 40.04
endloop
endfacet
facet normal -0.73 0.69 0
outer loop
vertex -12.01 0.67 48.55
vertex -10.81 1.94 48.55
vertex -10.81 1.94 40.04
endloop
endfacet
facet normal -0.73 0.69 0
outer loop
vertex -12.01 0.67 48.55
vertex -10.81 1.94 40.04
vertex -12.01 0.67 40.05
endloop
endfacet
facet normal -0.83 0.55 0
outer loop
vertex -12.97 -0.78 48.55
vertex -12.01 0.67 48.55
vertex -12.01 0.67 40.05
endloop
endfacet
facet normal -0.83 0.55 0
outer loop
vertex -12.97 -0.78 48.55
vertex -12.01 0.67 40.05
vertex -12.97 -0.78 40.05
endloop
endfacet
facet normal -0.92 0.4 0
outer loop
vertex -12.97 -0.78 48.55
vertex -12.97 -0.78 40.05
vertex -13.66 -2.38 40.05
endloop
endfacet
facet normal -0.92 0.4 0
outer loop
vertex -13.66 -2.38 48.55
vertex -12.97 -0.78 48.55
vertex -13.66 -2.38 40.05
endloop
endfacet
facet normal -0.97 0.23 0
outer loop
vertex -14.06 -4.08 48.55
vertex -13.66 -2.38 48.55
vertex -13.66 -2.38 40.05
endloop
endfacet
facet normal -0.97 0.23 0
outer loop
vertex -14.06 -4.08 48.55
vertex -13.66 -2.38 40.05
vertex -14.06 -4.08 40.04
endloop
endfacet
facet normal -0.49 0.03 -0.87
outer loop
vertex -14.06 -4.08 40.04
vertex -9.87 -4.27 37.7
vertex -9.97 -6.21 37.69
endloop
endfacet
facet normal -0.47 -0.13 -0.87
outer loop
vertex -13.96 -7.55 40.04
vertex -9.97 -6.21 37.69
vertex -9.58 -7.68 37.7
endloop
endfacet
facet normal -0.5 -0.01 -0.86
outer loop
vertex -13.96 -7.55 40.04
vertex -14.06 -4.08 40.04
vertex -9.97 -6.21 37.69
endloop
endfacet
facet normal -0.07 0 -1
outer loop
vertex -13.96 -7.55 40.04
vertex -14.16 -5.82 40.05
vertex -14.06 -4.08 40.04
endloop
endfacet
facet normal -0.43 -0.23 -0.87
outer loop
vertex -12.68 -10.78 40.04
vertex -9.58 -7.68 37.7
vertex -8.91 -8.95 37.7
endloop
endfacet
facet normal -0.47 -0.19 -0.86
outer loop
vertex -12.68 -10.78 40.04
vertex -13.96 -7.55 40.04
vertex -9.58 -7.68 37.7
endloop
endfacet
facet normal -0.06 -0.02 -1
outer loop
vertex -12.68 -10.78 40.04
vertex -13.46 -9.22 40.05
vertex -13.96 -7.55 40.04
endloop
endfacet
facet normal -0.36 -0.36 -0.86
outer loop
vertex -7.78 -10.1 37.71
vertex -12.68 -10.78 40.04
vertex -8.91 -8.95 37.7
endloop
endfacet
facet normal -0.38 -0.29 -0.88
outer loop
vertex -7.78 -10.1 37.71
vertex -11.64 -12.18 40.05
vertex -12.68 -10.78 40.04
endloop
endfacet
facet normal -0.34 -0.36 -0.87
outer loop
vertex -7.78 -10.1 37.71
vertex -10.37 -13.38 40.05
vertex -11.64 -12.18 40.05
endloop
endfacet
facet normal -0.27 -0.41 -0.87
outer loop
vertex -7.78 -10.1 37.71
vertex -8.92 -14.33 40.05
vertex -10.37 -13.38 40.05
endloop
endfacet
facet normal -0.1 -0.48 -0.87
outer loop
vertex -7.31 -15.02 40.04
vertex -6.4 -10.93 37.7
vertex -4.34 -11.38 37.71
endloop
endfacet
facet normal -0.27 -0.43 -0.86
outer loop
vertex -7.31 -15.02 40.04
vertex -7.78 -10.1 37.71
vertex -6.4 -10.93 37.7
endloop
endfacet
facet normal -0.19 -0.43 -0.88
outer loop
vertex -7.31 -15.02 40.04
vertex -8.92 -14.33 40.05
vertex -7.78 -10.1 37.71
endloop
endfacet
facet normal -0.11 -0.47 -0.88
outer loop
vertex -4.34 -11.38 37.71
vertex -5.62 -15.43 40.05
vertex -7.31 -15.02 40.04
endloop
endfacet
facet normal -0.03 -0.49 -0.87
outer loop
vertex -4.34 -11.38 37.71
vertex -3.88 -15.53 40.05
vertex -5.62 -15.43 40.05
endloop
endfacet
facet normal 0.06 -0.49 -0.87
outer loop
vertex -4.34 -11.38 37.71
vertex -2.15 -15.33 40.05
vertex -3.88 -15.53 40.05
endloop
endfacet
facet normal 0.13 -0.45 -0.88
outer loop
vertex -0.48 -14.83 40.04
vertex -2.15 -15.33 40.05
vertex -4.34 -11.38 37.71
endloop
endfacet
facet normal 0.23 -0.43 -0.87
outer loop
vertex -0.48 -14.83 40.04
vertex -2.49 -11.13 37.69
vertex -0.6 -10.18 37.72
endloop
endfacet
facet normal 0.06 -0.51 -0.86
outer loop
vertex -0.48 -14.83 40.04
vertex -4.34 -11.38 37.71
vertex -2.49 -11.13 37.69
endloop
endfacet
facet normal 0.29 -0.4 -0.87
outer loop
vertex -0.6 -10.18 37.72
vertex 2.48 -13.01 40.05
vertex 1.08 -14.05 40.05
endloop
endfacet
facet normal 0.22 -0.43 -0.87
outer loop
vertex -0.6 -10.18 37.72
vertex 1.08 -14.05 40.05
vertex -0.48 -14.83 40.04
endloop
endfacet
facet normal 0.35 -0.33 -0.87
outer loop
vertex -0.6 -10.18 37.72
vertex 3.68 -11.74 40.05
vertex 2.48 -13.01 40.05
endloop
endfacet
facet normal 0.45 -0.19 -0.87
outer loop
vertex 4.63 -10.28 40.04
vertex 0.71 -8.74 37.69
vertex 1.54 -6.84 37.71
endloop
endfacet
facet normal 0.37 -0.36 -0.86
outer loop
vertex 4.63 -10.28 40.04
vertex -0.6 -10.18 37.72
vertex 0.71 -8.74 37.69
endloop
endfacet
facet normal 0.39 -0.26 -0.88
outer loop
vertex 4.63 -10.28 40.04
vertex 3.68 -11.74 40.05
vertex -0.6 -10.18 37.72
endloop
endfacet
facet normal 0.45 -0.19 -0.87
outer loop
vertex 1.54 -6.84 37.71
vertex 5.32 -8.68 40.05
vertex 4.63 -10.28 40.04
endloop
endfacet
facet normal 0.48 -0.12 -0.87
outer loop
vertex 1.54 -6.84 37.71
vertex 5.73 -6.99 40.05
vertex 5.32 -8.68 40.05
endloop
endfacet
facet normal 0.49 -0.03 -0.87
outer loop
vertex 1.54 -6.84 37.71
vertex 5.83 -5.25 40.05
vertex 5.73 -6.99 40.05
endloop
endfacet
facet normal 0.47 0.12 -0.87
outer loop
vertex 5.63 -3.51 40.04
vertex 1.65 -4.94 37.7
vertex 1.25 -3.38 37.7
endloop
endfacet
facet normal 0.52 -0.03 -0.86
outer loop
vertex 5.63 -3.51 40.04
vertex 1.54 -6.84 37.71
vertex 1.65 -4.94 37.7
endloop
endfacet
facet normal 0.46 0.05 -0.88
outer loop
vertex 5.63 -3.51 40.04
vertex 5.83 -5.25 40.05
vertex 1.54 -6.84 37.71
endloop
endfacet
facet normal 0.44 0.22 -0.87
outer loop
vertex 0.62 -2.18 37.71
vertex 4.35 -0.29 40.05
vertex 5.13 -1.84 40.05
endloop
endfacet
facet normal 0.4 0.29 -0.87
outer loop
vertex 0.62 -2.18 37.71
vertex 3.31 1.11 40.05
vertex 4.35 -0.29 40.05
endloop
endfacet
facet normal 0.45 0.14 -0.88
outer loop
vertex 0.62 -2.18 37.71
vertex 5.13 -1.84 40.05
vertex 5.63 -3.51 40.04
endloop
endfacet
facet normal 0.46 0.25 -0.85
outer loop
vertex 0.62 -2.18 37.71
vertex 5.63 -3.51 40.04
vertex 1.25 -3.38 37.7
endloop
endfacet
facet normal 0.34 0.35 -0.88
outer loop
vertex 2.04 2.31 40.04
vertex 3.31 1.11 40.05
vertex 0.62 -2.18 37.71
endloop
endfacet
facet normal 0.35 0.34 -0.87
outer loop
vertex 2.04 2.31 40.04
vertex 0.62 -2.18 37.71
vertex -0.88 -0.7 37.7
endloop
endfacet
facet normal 0.22 0.46 -0.86
outer loop
vertex -2.33 0 37.71
vertex 2.04 2.31 40.04
vertex -0.88 -0.7 37.7
endloop
endfacet
facet normal 0.19 0.45 -0.87
outer loop
vertex -2.33 0 37.71
vertex -1.02 3.96 40.05
vertex 0.58 3.27 40.05
endloop
endfacet
facet normal 0.11 0.48 -0.87
outer loop
vertex -2.33 0 37.71
vertex -2.71 4.36 40.05
vertex -1.02 3.96 40.05
endloop
endfacet
facet normal 0.26 0.4 -0.88
outer loop
vertex -2.33 0 37.71
vertex 0.58 3.27 40.05
vertex 2.04 2.31 40.04
endloop
endfacet
facet normal -0.07 0.48 -0.87
outer loop
vertex -4.45 4.46 40.04
vertex -3.91 0.31 37.7
vertex -6 0.02 37.71
endloop
endfacet
facet normal 0.1 0.5 -0.86
outer loop
vertex -4.45 4.46 40.04
vertex -2.33 0 37.71
vertex -3.91 0.31 37.7
endloop
endfacet
facet normal 0.03 0.47 -0.88
outer loop
vertex -4.45 4.46 40.04
vertex -2.71 4.36 40.05
vertex -2.33 0 37.71
endloop
endfacet
facet normal -0.14 0.47 -0.87
outer loop
vertex -6 0.02 37.71
vertex -7.86 3.76 40.05
vertex -6.19 4.26 40.05
endloop
endfacet
facet normal -0.22 0.44 -0.87
outer loop
vertex -6 0.02 37.71
vertex -9.41 2.98 40.05
vertex -7.86 3.76 40.05
endloop
endfacet
facet normal -0.06 0.48 -0.88
outer loop
vertex -6 0.02 37.71
vertex -6.19 4.26 40.05
vertex -4.45 4.46 40.04
endloop
endfacet
facet normal -0.36 0.32 -0.87
outer loop
vertex -10.81 1.94 40.04
vertex -7.65 -0.85 37.69
vertex -9.1 -2.39 37.72
endloop
endfacet
facet normal -0.23 0.46 -0.86
outer loop
vertex -10.81 1.94 40.04
vertex -6 0.02 37.71
vertex -7.65 -0.85 37.69
endloop
endfacet
facet normal -0.28 0.38 -0.88
outer loop
vertex -10.81 1.94 40.04
vertex -9.41 2.98 40.05
vertex -6 0.02 37.71
endloop
endfacet
facet normal -0.47 0.2 -0.86
outer loop
vertex -9.1 -2.39 37.72
vertex -9.87 -4.27 37.7
vertex -14.06 -4.08 40.04
endloop
endfacet
facet normal -0.45 0.11 -0.89
outer loop
vertex -9.1 -2.39 37.72
vertex -14.06 -4.08 40.04
vertex -13.66 -2.38 40.05
endloop
endfacet
facet normal -0.41 0.27 -0.87
outer loop
vertex -9.1 -2.39 37.72
vertex -12.97 -0.78 40.05
vertex -12.01 0.67 40.05
endloop
endfacet
facet normal -0.45 0.19 -0.87
outer loop
vertex -9.1 -2.39 37.72
vertex -13.66 -2.38 40.05
vertex -12.97 -0.78 40.05
endloop
endfacet
facet normal -0.36 0.33 -0.88
outer loop
vertex -9.1 -2.39 37.72
vertex -12.01 0.67 40.05
vertex -10.81 1.94 40.04
endloop
endfacet
facet normal -1 0.06 0
outer loop
vertex -9.87 -4.27 37.7
vertex -9.87 -4.23 29.84
vertex -9.98 -6.21 29.85
endloop
endfacet
facet normal -1 0.05 0
outer loop
vertex -9.97 -6.21 37.69
vertex -9.87 -4.27 37.7
vertex -9.98 -6.21 29.85
endloop
endfacet
facet normal -0.96 -0.3 -0.01
outer loop
vertex -9.58 -7.68 37.7
vertex -9.98 -6.21 29.85
vertex -9.38 -8.15 29.86
endloop
endfacet
facet normal -0.97 -0.26 0
outer loop
vertex -9.58 -7.68 37.7
vertex -9.97 -6.21 37.69
vertex -9.98 -6.21 29.85
endloop
endfacet
facet normal -0.82 -0.57 -0.01
outer loop
vertex -8.91 -8.95 37.7
vertex -9.38 -8.15 29.86
vertex -8.52 -9.4 29.85
endloop
endfacet
facet normal -0.88 -0.47 0.01
outer loop
vertex -8.91 -8.95 37.7
vertex -9.58 -7.68 37.7
vertex -9.38 -8.15 29.86
endloop
endfacet
facet normal -0.71 -0.7 0
outer loop
vertex -7.78 -10.1 37.71
vertex -8.91 -8.95 37.7
vertex -8.52 -9.4 29.85
endloop
endfacet
facet normal -0.67 -0.74 0
outer loop
vertex -7.78 -10.1 37.71
vertex -8.52 -9.4 29.85
vertex -7.42 -10.39 29.84
endloop
endfacet
facet normal -0.52 -0.86 0.01
outer loop
vertex -6.4 -10.93 37.7
vertex -7.78 -10.1 37.71
vertex -7.42 -10.39 29.84
endloop
endfacet
facet normal -0.39 -0.92 -0.01
outer loop
vertex -6.4 -10.93 37.7
vertex -7.42 -10.39 29.84
vertex -5.51 -11.21 29.86
endloop
endfacet
facet normal -0.1 -1 -0.01
outer loop
vertex -4.34 -11.38 37.71
vertex -5.51 -11.21 29.86
vertex -4 -11.36 29.84
endloop
endfacet
facet normal -0.21 -0.98 0.01
outer loop
vertex -4.34 -11.38 37.71
vertex -6.4 -10.93 37.7
vertex -5.51 -11.21 29.86
endloop
endfacet
facet normal 0.14 -0.99 0
outer loop
vertex -4.34 -11.38 37.71
vertex -4 -11.36 29.84
vertex -2.49 -11.14 29.85
endloop
endfacet
facet normal 0.13 -0.99 0
outer loop
vertex -2.49 -11.13 37.69
vertex -4.34 -11.38 37.71
vertex -2.49 -11.14 29.85
endloop
endfacet
facet normal 0.45 -0.89 0
outer loop
vertex -0.6 -10.18 37.72
vertex -2.49 -11.14 29.85
vertex -0.68 -10.22 29.86
endloop
endfacet
facet normal 0.45 -0.89 0
outer loop
vertex -0.6 -10.18 37.72
vertex -2.49 -11.13 37.69
vertex -2.49 -11.14 29.85
endloop
endfacet
facet normal 0.7 -0.71 0
outer loop
vertex -0.6 -10.18 37.72
vertex -0.68 -10.22 29.86
vertex 0.4 -9.15 29.85
endloop
endfacet
facet normal 0.74 -0.67 0.01
outer loop
vertex 0.71 -8.74 37.69
vertex -0.6 -10.18 37.72
vertex 0.4 -9.15 29.85
endloop
endfacet
facet normal 0.85 -0.53 -0.01
outer loop
vertex 0.71 -8.74 37.69
vertex 0.4 -9.15 29.85
vertex 1.19 -7.89 29.84
endloop
endfacet
facet normal 0.92 -0.4 0.01
outer loop
vertex 1.54 -6.84 37.71
vertex 0.71 -8.74 37.69
vertex 1.19 -7.89 29.84
endloop
endfacet
facet normal 0.97 -0.22 -0.01
outer loop
vertex 1.54 -6.84 37.71
vertex 1.19 -7.89 29.84
vertex 1.67 -5.79 29.85
endloop
endfacet
facet normal 1 -0.06 0.01
outer loop
vertex 1.65 -4.94 37.7
vertex 1.54 -6.84 37.71
vertex 1.67 -5.79 29.85
endloop
endfacet
facet normal 0.99 0.13 -0.01
outer loop
vertex 1.65 -4.94 37.7
vertex 1.67 -5.79 29.85
vertex 1.41 -3.78 29.85
endloop
endfacet
facet normal 0.97 0.25 0.01
outer loop
vertex 1.25 -3.38 37.7
vertex 1.65 -4.94 37.7
vertex 1.41 -3.78 29.85
endloop
endfacet
facet normal 0.91 0.42 0
outer loop
vertex 0.62 -2.18 37.71
vertex 1.41 -3.78 29.85
vertex 0.8 -2.48 29.84
endloop
endfacet
facet normal 0.89 0.46 -0.01
outer loop
vertex 0.62 -2.18 37.71
vertex 1.25 -3.38 37.7
vertex 1.41 -3.78 29.85
endloop
endfacet
facet normal 0.78 0.63 -0.01
outer loop
vertex 0.62 -2.18 37.71
vertex 0.8 -2.48 29.84
vertex -0.16 -1.29 29.86
endloop
endfacet
facet normal 0.55 0.83 -0.01
outer loop
vertex -0.88 -0.7 37.7
vertex -0.16 -1.29 29.86
vertex -1.89 -0.15 29.84
endloop
endfacet
facet normal 0.7 0.71 0.01
outer loop
vertex -0.88 -0.7 37.7
vertex 0.62 -2.18 37.71
vertex -0.16 -1.29 29.86
endloop
endfacet
facet normal 0.24 0.97 -0.01
outer loop
vertex -2.33 0 37.71
vertex -1.89 -0.15 29.84
vertex -3.74 0.3 29.85
endloop
endfacet
facet normal 0.43 0.9 0.01
outer loop
vertex -2.33 0 37.71
vertex -0.88 -0.7 37.7
vertex -1.89 -0.15 29.84
endloop
endfacet
facet normal 0.19 0.98 0
outer loop
vertex -3.91 0.31 37.7
vertex -2.33 0 37.71
vertex -3.74 0.3 29.85
endloop
endfacet
facet normal -0.08 1 0
outer loop
vertex -3.91 0.31 37.7
vertex -3.74 0.3 29.85
vertex -5.34 0.17 29.85
endloop
endfacet
facet normal -0.14 0.99 0.01
outer loop
vertex -6 0.02 37.71
vertex -3.91 0.31 37.7
vertex -5.34 0.17 29.85
endloop
endfacet
facet normal -0.32 0.95 -0.01
outer loop
vertex -6 0.02 37.71
vertex -5.34 0.17 29.85
vertex -6.78 -0.32 29.86
endloop
endfacet
facet normal -0.47 0.88 0.01
outer loop
vertex -7.65 -0.85 37.69
vertex -6 0.02 37.71
vertex -6.78 -0.32 29.86
endloop
endfacet
facet normal -0.56 0.83 -0.01
outer loop
vertex -7.65 -0.85 37.69
vertex -6.78 -0.32 29.86
vertex -8.04 -1.18 29.84
endloop
endfacet
facet normal -0.73 0.69 0.01
outer loop
vertex -9.1 -2.39 37.72
vertex -7.65 -0.85 37.69
vertex -8.04 -1.18 29.84
endloop
endfacet
facet normal -0.75 0.66 0
outer loop
vertex -9.1 -2.39 37.72
vertex -8.04 -1.18 29.84
vertex -9.04 -2.32 29.86
endloop
endfacet
facet normal -0.92 0.4 0
outer loop
vertex -9.1 -2.39 37.72
vertex -9.04 -2.32 29.86
vertex -9.87 -4.23 29.84
endloop
endfacet
facet normal -0.93 0.38 0
outer loop
vertex -9.87 -4.27 37.7
vertex -9.1 -2.39 37.72
vertex -9.87 -4.23 29.84
endloop
endfacet
facet normal -0.48 0.11 0.87
outer loop
vertex -13.66 -2.38 27.5
vertex -14.06 -4.08 27.5
vertex -9.87 -4.23 29.84
endloop
endfacet
facet normal -0.49 0.03 0.87
outer loop
vertex -14.06 -4.08 27.5
vertex -14.16 -5.82 27.5
vertex -9.87 -4.23 29.84
endloop
endfacet
facet normal -0.45 0.19 0.87
outer loop
vertex -12.96 -0.78 27.51
vertex -9.87 -4.23 29.84
vertex -9.04 -2.32 29.86
endloop
endfacet
facet normal -0.45 0.19 0.87
outer loop
vertex -12.96 -0.78 27.51
vertex -13.66 -2.38 27.5
vertex -9.87 -4.23 29.84
endloop
endfacet
facet normal -0.38 0.35 0.86
outer loop
vertex -8.04 -1.18 29.84
vertex -12.96 -0.78 27.51
vertex -9.04 -2.32 29.86
endloop
endfacet
facet normal -0.4 0.26 0.88
outer loop
vertex -8.04 -1.18 29.84
vertex -12.01 0.67 27.5
vertex -12.96 -0.78 27.51
endloop
endfacet
facet normal -0.29 0.39 0.87
outer loop
vertex -8.04 -1.18 29.84
vertex -9.41 2.98 27.5
vertex -10.81 1.94 27.5
endloop
endfacet
facet normal -0.36 0.34 0.87
outer loop
vertex -8.04 -1.18 29.84
vertex -10.81 1.94 27.5
vertex -12.01 0.67 27.5
endloop
endfacet
facet normal -0.15 0.46 0.87
outer loop
vertex -7.86 3.76 27.51
vertex -6.78 -0.32 29.86
vertex -5.34 0.17 29.85
endloop
endfacet
facet normal -0.3 0.42 0.86
outer loop
vertex -7.86 3.76 27.51
vertex -8.04 -1.18 29.84
vertex -6.78 -0.32 29.86
endloop
endfacet
facet normal -0.22 0.42 0.88
outer loop
vertex -7.86 3.76 27.51
vertex -9.41 2.98 27.5
vertex -8.04 -1.18 29.84
endloop
endfacet
facet normal -0.1 0.49 0.86
outer loop
vertex -4.45 4.46 27.51
vertex -7.86 3.76 27.51
vertex -5.34 0.17 29.85
endloop
endfacet
facet normal -0.01 0.06 1
outer loop
vertex -4.45 4.46 27.51
vertex -6.19 4.26 27.5
vertex -7.86 3.76 27.51
endloop
endfacet
facet normal -0.04 0.48 0.87
outer loop
vertex -4.45 4.46 27.51
vertex -5.34 0.17 29.85
vertex -3.74 0.3 29.85
endloop
endfacet
facet normal 0.03 0.46 0.88
outer loop
vertex -1.89 -0.15 29.84
vertex -2.71 4.36 27.5
vertex -4.45 4.46 27.51
endloop
endfacet
facet normal 0.2 0.45 0.87
outer loop
vertex -1.89 -0.15 29.84
vertex 0.58 3.27 27.5
vertex -1.02 3.96 27.5
endloop
endfacet
facet normal 0.11 0.47 0.87
outer loop
vertex -1.89 -0.15 29.84
vertex -1.02 3.96 27.5
vertex -2.71 4.36 27.5
endloop
endfacet
facet normal 0.13 0.5 0.86
outer loop
vertex -1.89 -0.15 29.84
vertex -4.45 4.46 27.51
vertex -3.74 0.3 29.85
endloop
endfacet
facet normal 0.26 0.41 0.87
outer loop
vertex 2.04 2.31 27.51
vertex 0.58 3.27 27.5
vertex -1.89 -0.15 29.84
endloop
endfacet
facet normal 0.26 0.41 0.87
outer loop
vertex 2.04 2.31 27.51
vertex -1.89 -0.15 29.84
vertex -0.16 -1.29 29.86
endloop
endfacet
facet normal 0.44 0.22 0.87
outer loop
vertex 0.8 -2.48 29.84
vertex 5.13 -1.84 27.5
vertex 4.35 -0.29 27.5
endloop
endfacet
facet normal 0.39 0.29 0.87
outer loop
vertex 0.8 -2.48 29.84
vertex 4.35 -0.29 27.5
vertex 3.31 1.11 27.5
endloop
endfacet
facet normal 0.41 0.31 0.86
outer loop
vertex 0.8 -2.48 29.84
vertex 2.04 2.31 27.51
vertex -0.16 -1.29 29.86
endloop
endfacet
facet normal 0.33 0.34 0.88
outer loop
vertex 0.8 -2.48 29.84
vertex 3.31 1.11 27.5
vertex 2.04 2.31 27.51
endloop
endfacet
facet normal 0.46 0.22 0.86
outer loop
vertex 5.63 -3.51 27.51
vertex 0.8 -2.48 29.84
vertex 1.41 -3.78 29.85
endloop
endfacet
facet normal 0.45 0.14 0.88
outer loop
vertex 5.63 -3.51 27.51
vertex 5.13 -1.84 27.5
vertex 0.8 -2.48 29.84
endloop
endfacet
facet normal 0.48 0.06 0.87
outer loop
vertex 5.63 -3.51 27.51
vertex 1.41 -3.78 29.85
vertex 1.67 -5.79 29.85
endloop
endfacet
facet normal 0.07 0 1
outer loop
vertex 5.73 -6.99 27.51
vertex 5.83 -5.25 27.5
vertex 5.63 -3.51 27.51
endloop
endfacet
facet normal 0.47 -0.11 0.87
outer loop
vertex 5.73 -6.99 27.51
vertex 1.67 -5.79 29.85
vertex 1.19 -7.89 29.84
endloop
endfacet
facet normal 0.5 0.01 0.86
outer loop
vertex 5.73 -6.99 27.51
vertex 5.63 -3.51 27.51
vertex 1.67 -5.79 29.85
endloop
endfacet
facet normal 0.41 -0.27 0.87
outer loop
vertex 1.19 -7.89 29.84
vertex 3.68 -11.74 27.5
vertex 4.63 -10.28 27.5
endloop
endfacet
facet normal 0.45 -0.2 0.87
outer loop
vertex 1.19 -7.89 29.84
vertex 4.63 -10.28 27.5
vertex 5.32 -8.68 27.5
endloop
endfacet
facet normal 0.47 -0.12 0.87
outer loop
vertex 1.19 -7.89 29.84
vertex 5.32 -8.68 27.5
vertex 5.73 -6.99 27.51
endloop
endfacet
facet normal 0.35 -0.34 0.87
outer loop
vertex 2.48 -13 27.51
vertex 0.4 -9.15 29.85
vertex -0.68 -10.22 29.86
endloop
endfacet
facet normal 0.34 -0.32 0.88
outer loop
vertex 2.48 -13 27.51
vertex 3.68 -11.74 27.5
vertex 1.19 -7.89 29.84
endloop
endfacet
facet normal 0.45 -0.27 0.85
outer loop
vertex 2.48 -13 27.51
vertex 1.19 -7.89 29.84
vertex 0.4 -9.15 29.85
endloop
endfacet
facet normal 0.22 -0.44 0.87
outer loop
vertex -0.48 -14.83 27.51
vertex -0.68 -10.22 29.86
vertex -2.49 -11.14 29.85
endloop
endfacet
facet normal 0.27 -0.43 0.86
outer loop
vertex -0.48 -14.83 27.51
vertex 2.48 -13 27.51
vertex -0.68 -10.22 29.86
endloop
endfacet
facet normal 0.03 -0.05 1
outer loop
vertex -0.48 -14.83 27.51
vertex 1.08 -14.05 27.5
vertex 2.48 -13 27.51
endloop
endfacet
facet normal -0.03 -0.49 0.87
outer loop
vertex -4 -11.36 29.84
vertex -5.62 -15.43 27.5
vertex -3.88 -15.53 27.5
endloop
endfacet
facet normal 0.06 -0.49 0.87
outer loop
vertex -4 -11.36 29.84
vertex -3.88 -15.53 27.5
vertex -2.15 -15.33 27.5
endloop
endfacet
facet normal 0.07 -0.51 0.86
outer loop
vertex -4 -11.36 29.84
vertex -0.48 -14.83 27.51
vertex -2.49 -11.14 29.85
endloop
endfacet
facet normal 0.13 -0.46 0.88
outer loop
vertex -4 -11.36 29.84
vertex -2.15 -15.33 27.5
vertex -0.48 -14.83 27.51
endloop
endfacet
facet normal -0.11 -0.46 0.88
outer loop
vertex -7.32 -15.02 27.51
vertex -5.62 -15.43 27.5
vertex -4 -11.36 29.84
endloop
endfacet
facet normal -0.04 -0.51 0.86
outer loop
vertex -7.32 -15.02 27.51
vertex -4 -11.36 29.84
vertex -5.51 -11.21 29.86
endloop
endfacet
facet normal -0.2 -0.44 0.87
outer loop
vertex -7.32 -15.02 27.51
vertex -5.51 -11.21 29.86
vertex -7.42 -10.39 29.84
endloop
endfacet
facet normal -0.33 -0.35 0.87
outer loop
vertex -7.42 -10.39 29.84
vertex -11.64 -12.18 27.5
vertex -10.37 -13.38 27.5
endloop
endfacet
facet normal -0.27 -0.41 0.87
outer loop
vertex -7.42 -10.39 29.84
vertex -10.37 -13.38 27.5
vertex -8.92 -14.33 27.5
endloop
endfacet
facet normal -0.2 -0.44 0.87
outer loop
vertex -7.42 -10.39 29.84
vertex -8.92 -14.33 27.5
vertex -7.32 -15.02 27.51
endloop
endfacet
facet normal -0.4 -0.28 0.87
outer loop
vertex -12.68 -10.78 27.51
vertex -8.52 -9.4 29.85
vertex -9.38 -8.15 29.86
endloop
endfacet
facet normal -0.37 -0.28 0.88
outer loop
vertex -12.68 -10.78 27.51
vertex -11.64 -12.18 27.5
vertex -7.42 -10.39 29.84
endloop
endfacet
facet normal -0.35 -0.39 0.85
outer loop
vertex -12.68 -10.78 27.51
vertex -7.42 -10.39 29.84
vertex -8.52 -9.4 29.85
endloop
endfacet
facet normal -0.46 -0.05 0.88
outer loop
vertex -13.96 -7.55 27.51
vertex -9.87 -4.23 29.84
vertex -14.16 -5.82 27.5
endloop
endfacet
facet normal -0.51 0.03 0.86
outer loop
vertex -13.96 -7.55 27.51
vertex -9.98 -6.21 29.85
vertex -9.87 -4.23 29.84
endloop
endfacet
facet normal -0.47 -0.14 0.87
outer loop
vertex -13.96 -7.55 27.51
vertex -9.38 -8.15 29.86
vertex -9.98 -6.21 29.85
endloop
endfacet
facet normal -0.47 -0.19 0.86
outer loop
vertex -13.96 -7.55 27.51
vertex -12.68 -10.78 27.51
vertex -9.38 -8.15 29.86
endloop
endfacet
facet normal -0.06 -0.02 1
outer loop
vertex -13.96 -7.55 27.51
vertex -13.46 -9.22 27.5
vertex -12.68 -10.78 27.51
endloop
endfacet
facet normal -1 0.06 0
outer loop
vertex -14.16 -5.82 27.5
vertex -14.06 -4.08 27.5
vertex -14.06 -4.08 20.04
endloop
endfacet
facet normal -1 0.06 0
outer loop
vertex -14.16 -5.82 27.5
vertex -14.06 -4.08 20.04
vertex -14.16 -5.82 20.05
endloop
endfacet
facet normal -0.99 -0.11 0
outer loop
vertex -13.96 -7.55 27.51
vertex -14.16 -5.82 20.05
vertex -13.96 -7.55 20.04
endloop
endfacet
facet normal -0.99 -0.11 0
outer loop
vertex -13.96 -7.55 27.51
vertex -14.16 -5.82 27.5
vertex -14.16 -5.82 20.05
endloop
endfacet
facet normal -0.96 -0.29 0
outer loop
vertex -13.46 -9.22 27.5
vertex -13.96 -7.55 20.04
vertex -13.46 -9.22 20.05
endloop
endfacet
facet normal -0.96 -0.29 0
outer loop
vertex -13.46 -9.22 27.5
vertex -13.96 -7.55 27.51
vertex -13.96 -7.55 20.04
endloop
endfacet
facet normal -0.89 -0.45 0
outer loop
vertex -12.68 -10.78 27.51
vertex -13.46 -9.22 20.05
vertex -12.68 -10.78 20.04
endloop
endfacet
facet normal -0.89 -0.45 0
outer loop
vertex -12.68 -10.78 27.51
vertex -13.46 -9.22 27.5
vertex -13.46 -9.22 20.05
endloop
endfacet
facet normal -0.8 -0.6 0
outer loop
vertex -11.64 -12.18 27.5
vertex -12.68 -10.78 20.04
vertex -11.64 -12.18 20.05
endloop
endfacet
facet normal -0.69 -0.73 0
outer loop
vertex -11.64 -12.18 27.5
vertex -11.64 -12.18 20.05
vertex -10.37 -13.38 20.05
endloop
endfacet
facet normal -0.8 -0.6 0
outer loop
vertex -11.64 -12.18 27.5
vertex -12.68 -10.78 27.51
vertex -12.68 -10.78 20.04
endloop
endfacet
facet normal -0.69 -0.73 0
outer loop
vertex -10.37 -13.38 27.5
vertex -11.64 -12.18 27.5
vertex -10.37 -13.38 20.05
endloop
endfacet
facet normal -0.55 -0.84 0
outer loop
vertex -8.92 -14.33 27.5
vertex -10.37 -13.38 27.5
vertex -10.37 -13.38 20.05
endloop
endfacet
facet normal -0.55 -0.84 0
outer loop
vertex -8.92 -14.33 27.5
vertex -10.37 -13.38 20.05
vertex -8.92 -14.33 20.05
endloop
endfacet
facet normal -0.39 -0.92 0
outer loop
vertex -7.32 -15.02 27.51
vertex -8.92 -14.33 20.05
vertex -7.31 -15.02 20.04
endloop
endfacet
facet normal -0.4 -0.92 0
outer loop
vertex -7.32 -15.02 27.51
vertex -8.92 -14.33 27.5
vertex -8.92 -14.33 20.05
endloop
endfacet
facet normal -0.23 -0.97 0
outer loop
vertex -5.62 -15.43 27.5
vertex -7.32 -15.02 27.51
vertex -7.31 -15.02 20.04
endloop
endfacet
facet normal -0.24 -0.97 0
outer loop
vertex -5.62 -15.43 27.5
vertex -7.31 -15.02 20.04
vertex -5.62 -15.43 20.05
endloop
endfacet
facet normal -0.06 -1 0
outer loop
vertex -3.88 -15.53 27.5
vertex -5.62 -15.43 20.05
vertex -3.88 -15.53 20.05
endloop
endfacet
facet normal -0.06 -1 0
outer loop
vertex -3.88 -15.53 27.5
vertex -5.62 -15.43 27.5
vertex -5.62 -15.43 20.05
endloop
endfacet
facet normal 0.11 -0.99 0
outer loop
vertex -2.15 -15.33 27.5
vertex -3.88 -15.53 20.05
vertex -2.15 -15.33 20.05
endloop
endfacet
facet normal 0.29 -0.96 0
outer loop
vertex -2.15 -15.33 27.5
vertex -2.15 -15.33 20.05
vertex -0.48 -14.83 20.04
endloop
endfacet
facet normal 0.11 -0.99 0
outer loop
vertex -2.15 -15.33 27.5
vertex -3.88 -15.53 27.5
vertex -3.88 -15.53 20.05
endloop
endfacet
facet normal 0.29 -0.96 0
outer loop
vertex -0.48 -14.83 27.51
vertex -2.15 -15.33 27.5
vertex -0.48 -14.83 20.04
endloop
endfacet
facet normal 0.45 -0.89 0
outer loop
vertex 1.08 -14.05 27.5
vertex -0.48 -14.83 20.04
vertex 1.08 -14.05 20.05
endloop
endfacet
facet normal 0.6 -0.8 0
outer loop
vertex 1.08 -14.05 27.5
vertex 1.08 -14.05 20.05
vertex 2.48 -13.01 20.05
endloop
endfacet
facet normal 0.45 -0.89 0
outer loop
vertex 1.08 -14.05 27.5
vertex -0.48 -14.83 27.51
vertex -0.48 -14.83 20.04
endloop
endfacet
facet normal 0.6 -0.8 0
outer loop
vertex 2.48 -13 27.51
vertex 1.08 -14.05 27.5
vertex 2.48 -13.01 20.05
endloop
endfacet
facet normal 0.73 -0.69 0
outer loop
vertex 3.68 -11.74 27.5
vertex 2.48 -13.01 20.05
vertex 3.68 -11.74 20.05
endloop
endfacet
facet normal 0.72 -0.69 0
outer loop
vertex 3.68 -11.74 27.5
vertex 2.48 -13 27.51
vertex 2.48 -13.01 20.05
endloop
endfacet
facet normal 0.84 -0.55 0
outer loop
vertex 4.63 -10.28 27.5
vertex 3.68 -11.74 20.05
vertex 4.63 -10.28 20.04
endloop
endfacet
facet normal 0.92 -0.4 0
outer loop
vertex 4.63 -10.28 27.5
vertex 4.63 -10.28 20.04
vertex 5.32 -8.68 20.05
endloop
endfacet
facet normal 0.84 -0.55 0
outer loop
vertex 4.63 -10.28 27.5
vertex 3.68 -11.74 27.5
vertex 3.68 -11.74 20.05
endloop
endfacet
facet normal 0.97 -0.24 0
outer loop
vertex 5.32 -8.68 27.5
vertex 5.32 -8.68 20.05
vertex 5.73 -6.99 20.05
endloop
endfacet
facet normal 0.92 -0.4 0
outer loop
vertex 5.32 -8.68 27.5
vertex 4.63 -10.28 27.5
vertex 5.32 -8.68 20.05
endloop
endfacet
facet normal 0.97 -0.24 0
outer loop
vertex 5.73 -6.99 27.51
vertex 5.32 -8.68 27.5
vertex 5.73 -6.99 20.05
endloop
endfacet
facet normal 1 -0.06 0
outer loop
vertex 5.83 -5.25 27.5
vertex 5.73 -6.99 20.05
vertex 5.83 -5.25 20.05
endloop
endfacet
facet normal 0.99 0.11 0
outer loop
vertex 5.83 -5.25 27.5
vertex 5.83 -5.25 20.05
vertex 5.63 -3.51 20.04
endloop
endfacet
facet normal 1 -0.06 0
outer loop
vertex 5.83 -5.25 27.5
vertex 5.73 -6.99 27.51
vertex 5.73 -6.99 20.05
endloop
endfacet
facet normal 0.99 0.11 0
outer loop
vertex 5.63 -3.51 27.51
vertex 5.83 -5.25 27.5
vertex 5.63 -3.51 20.04
endloop
endfacet
facet normal 0.96 0.29 0
outer loop
vertex 5.13 -1.84 27.5
vertex 5.63 -3.51 20.04
vertex 5.13 -1.84 20.05
endloop
endfacet
facet normal 0.96 0.29 0
outer loop
vertex 5.13 -1.84 27.5
vertex 5.63 -3.51 27.51
vertex 5.63 -3.51 20.04
endloop
endfacet
facet normal 0.89 0.45 0
outer loop
vertex 4.35 -0.29 27.5
vertex 5.13 -1.84 20.05
vertex 4.35 -0.29 20.05
endloop
endfacet
facet normal 0.8 0.6 0
outer loop
vertex 4.35 -0.29 27.5
vertex 4.35 -0.29 20.05
vertex 3.31 1.11 20.05
endloop
endfacet
facet normal 0.89 0.45 0
outer loop
vertex 4.35 -0.29 27.5
vertex 5.13 -1.84 27.5
vertex 5.13 -1.84 20.05
endloop
endfacet
facet normal 0.8 0.6 0
outer loop
vertex 3.31 1.11 27.5
vertex 4.35 -0.29 27.5
vertex 3.31 1.11 20.05
endloop
endfacet
facet normal 0.69 0.73 0
outer loop
vertex 2.04 2.31 27.51
vertex 3.31 1.11 20.05
vertex 2.04 2.31 20.04
endloop
endfacet
facet normal 0.69 0.73 0
outer loop
vertex 2.04 2.31 27.51
vertex 3.31 1.11 27.5
vertex 3.31 1.11 20.05
endloop
endfacet
facet normal 0.55 0.84 0
outer loop
vertex 0.58 3.27 27.5
vertex 2.04 2.31 20.04
vertex 0.58 3.27 20.05
endloop
endfacet
facet normal 0.55 0.84 0
outer loop
vertex 0.58 3.27 27.5
vertex 2.04 2.31 27.51
vertex 2.04 2.31 20.04
endloop
endfacet
facet normal 0.4 0.92 0
outer loop
vertex -1.02 3.96 27.5
vertex 0.58 3.27 20.05
vertex -1.02 3.96 20.05
endloop
endfacet
facet normal 0.4 0.92 0
outer loop
vertex -1.02 3.96 27.5
vertex 0.58 3.27 27.5
vertex 0.58 3.27 20.05
endloop
endfacet
facet normal 0.23 0.97 0
outer loop
vertex -2.71 4.36 27.5
vertex -1.02 3.96 20.05
vertex -2.71 4.36 20.05
endloop
endfacet
facet normal 0.23 0.97 0
outer loop
vertex -2.71 4.36 27.5
vertex -1.02 3.96 27.5
vertex -1.02 3.96 20.05
endloop
endfacet
facet normal 0.06 1 0
outer loop
vertex -4.45 4.46 27.51
vertex -2.71 4.36 20.05
vertex -4.46 4.46 20.04
endloop
endfacet
facet normal 0.06 1 0
outer loop
vertex -4.45 4.46 27.51
vertex -2.71 4.36 27.5
vertex -2.71 4.36 20.05
endloop
endfacet
facet normal -0.11 0.99 0
outer loop
vertex -6.19 4.26 27.5
vertex -4.46 4.46 20.04
vertex -6.19 4.26 20.05
endloop
endfacet
facet normal -0.11 0.99 0
outer loop
vertex -6.19 4.26 27.5
vertex -4.45 4.46 27.51
vertex -4.46 4.46 20.04
endloop
endfacet
facet normal -0.29 0.96 0
outer loop
vertex -7.86 3.76 27.51
vertex -6.19 4.26 20.05
vertex -7.86 3.76 20.05
endloop
endfacet
facet normal -0.45 0.89 0
outer loop
vertex -7.86 3.76 27.51
vertex -7.86 3.76 20.05
vertex -9.41 2.98 20.05
endloop
endfacet
facet normal -0.29 0.96 0
outer loop
vertex -7.86 3.76 27.51
vertex -6.19 4.26 27.5
vertex -6.19 4.26 20.05
endloop
endfacet
facet normal -0.45 0.89 0
outer loop
vertex -9.41 2.98 27.5
vertex -7.86 3.76 27.51
vertex -9.41 2.98 20.05
endloop
endfacet
facet normal -0.6 0.8 0
outer loop
vertex -9.41 2.98 27.5
vertex -9.41 2.98 20.05
vertex -10.81 1.94 20.04
endloop
endfacet
facet normal -0.6 0.8 0
outer loop
vertex -10.81 1.94 27.5
vertex -9.41 2.98 27.5
vertex -10.81 1.94 20.04
endloop
endfacet
facet normal -0.73 0.69 0
outer loop
vertex -12.01 0.67 27.5
vertex -10.81 1.94 27.5
vertex -10.81 1.94 20.04
endloop
endfacet
facet normal -0.73 0.69 0
outer loop
vertex -12.01 0.67 27.5
vertex -10.81 1.94 20.04
vertex -12.01 0.67 20.05
endloop
endfacet
facet normal -0.84 0.55 0
outer loop
vertex -12.96 -0.78 27.51
vertex -12.01 0.67 27.5
vertex -12.01 0.67 20.05
endloop
endfacet
facet normal -0.83 0.55 0
outer loop
vertex -12.96 -0.78 27.51
vertex -12.01 0.67 20.05
vertex -12.97 -0.78 20.05
endloop
endfacet
facet normal -0.92 0.4 0
outer loop
vertex -13.66 -2.38 27.5
vertex -12.96 -0.78 27.51
vertex -12.97 -0.78 20.05
endloop
endfacet
facet normal -0.92 0.4 0
outer loop
vertex -13.66 -2.38 27.5
vertex -12.97 -0.78 20.05
vertex -13.66 -2.38 20.05
endloop
endfacet
facet normal -0.97 0.23 0
outer loop
vertex -13.66 -2.38 27.5
vertex -13.66 -2.38 20.05
vertex -14.06 -4.08 20.04
endloop
endfacet
facet normal -0.97 0.23 0
outer loop
vertex -14.06 -4.08 27.5
vertex -13.66 -2.38 27.5
vertex -14.06 -4.08 20.04
endloop
endfacet
facet normal -0.49 0.03 -0.87
outer loop
vertex -14.06 -4.08 20.04
vertex -9.87 -4.27 17.7
vertex -9.97 -6.21 17.69
endloop
endfacet
facet normal -0.47 -0.13 -0.87
outer loop
vertex -13.96 -7.55 20.04
vertex -9.97 -6.21 17.69
vertex -9.58 -7.68 17.7
endloop
endfacet
facet normal -0.5 -0.01 -0.86
outer loop
vertex -13.96 -7.55 20.04
vertex -14.06 -4.08 20.04
vertex -9.97 -6.21 17.69
endloop
endfacet
facet normal -0.07 0 -1
outer loop
vertex -13.96 -7.55 20.04
vertex -14.16 -5.82 20.05
vertex -14.06 -4.08 20.04
endloop
endfacet
facet normal -0.43 -0.23 -0.87
outer loop
vertex -12.68 -10.78 20.04
vertex -9.58 -7.68 17.7
vertex -8.91 -8.95 17.7
endloop
endfacet
facet normal -0.47 -0.19 -0.86
outer loop
vertex -12.68 -10.78 20.04
vertex -13.96 -7.55 20.04
vertex -9.58 -7.68 17.7
endloop
endfacet
facet normal -0.06 -0.02 -1
outer loop
vertex -12.68 -10.78 20.04
vertex -13.46 -9.22 20.05
vertex -13.96 -7.55 20.04
endloop
endfacet
facet normal -0.36 -0.36 -0.86
outer loop
vertex -7.78 -10.1 17.71
vertex -12.68 -10.78 20.04
vertex -8.91 -8.95 17.7
endloop
endfacet
facet normal -0.38 -0.29 -0.88
outer loop
vertex -7.78 -10.1 17.71
vertex -11.64 -12.18 20.05
vertex -12.68 -10.78 20.04
endloop
endfacet
facet normal -0.34 -0.36 -0.87
outer loop
vertex -7.78 -10.1 17.71
vertex -10.37 -13.38 20.05
vertex -11.64 -12.18 20.05
endloop
endfacet
facet normal -0.27 -0.41 -0.87
outer loop
vertex -7.78 -10.1 17.71
vertex -8.92 -14.33 20.05
vertex -10.37 -13.38 20.05
endloop
endfacet
facet normal -0.1 -0.48 -0.87
outer loop
vertex -7.31 -15.02 20.04
vertex -6.4 -10.93 17.7
vertex -4.34 -11.38 17.71
endloop
endfacet
facet normal -0.27 -0.43 -0.86
outer loop
vertex -7.31 -15.02 20.04
vertex -7.78 -10.1 17.71
vertex -6.4 -10.93 17.7
endloop
endfacet
facet normal -0.19 -0.43 -0.88
outer loop
vertex -7.31 -15.02 20.04
vertex -8.92 -14.33 20.05
vertex -7.78 -10.1 17.71
endloop
endfacet
facet normal -0.11 -0.47 -0.88
outer loop
vertex -4.34 -11.38 17.71
vertex -5.62 -15.43 20.05
vertex -7.31 -15.02 20.04
endloop
endfacet
facet normal -0.03 -0.49 -0.87
outer loop
vertex -4.34 -11.38 17.71
vertex -3.88 -15.53 20.05
vertex -5.62 -15.43 20.05
endloop
endfacet
facet normal 0.06 -0.49 -0.87
outer loop
vertex -4.34 -11.38 17.71
vertex -2.15 -15.33 20.05
vertex -3.88 -15.53 20.05
endloop
endfacet
facet normal 0.13 -0.45 -0.88
outer loop
vertex -0.48 -14.83 20.04
vertex -2.15 -15.33 20.05
vertex -4.34 -11.38 17.71
endloop
endfacet
facet normal 0.23 -0.43 -0.87
outer loop
vertex -0.48 -14.83 20.04
vertex -2.49 -11.13 17.69
vertex -0.6 -10.18 17.72
endloop
endfacet
facet normal 0.06 -0.51 -0.86
outer loop
vertex -0.48 -14.83 20.04
vertex -4.34 -11.38 17.71
vertex -2.49 -11.13 17.69
endloop
endfacet
facet normal 0.29 -0.4 -0.87
outer loop
vertex -0.6 -10.18 17.72
vertex 2.48 -13.01 20.05
vertex 1.08 -14.05 20.05
endloop
endfacet
facet normal 0.35 -0.33 -0.87
outer loop
vertex -0.6 -10.18 17.72
vertex 3.68 -11.74 20.05
vertex 2.48 -13.01 20.05
endloop
endfacet
facet normal 0.22 -0.43 -0.87
outer loop
vertex -0.6 -10.18 17.72
vertex 1.08 -14.05 20.05
vertex -0.48 -14.83 20.04
endloop
endfacet
facet normal 0.45 -0.19 -0.87
outer loop
vertex 4.63 -10.28 20.04
vertex 0.71 -8.74 17.69
vertex 1.54 -6.84 17.71
endloop
endfacet
facet normal 0.37 -0.36 -0.86
outer loop
vertex 4.63 -10.28 20.04
vertex -0.6 -10.18 17.72
vertex 0.71 -8.74 17.69
endloop
endfacet
facet normal 0.39 -0.26 -0.88
outer loop
vertex 4.63 -10.28 20.04
vertex 3.68 -11.74 20.05
vertex -0.6 -10.18 17.72
endloop
endfacet
facet normal 0.45 -0.19 -0.87
outer loop
vertex 1.54 -6.84 17.71
vertex 5.32 -8.68 20.05
vertex 4.63 -10.28 20.04
endloop
endfacet
facet normal 0.48 -0.12 -0.87
outer loop
vertex 1.54 -6.84 17.71
vertex 5.73 -6.99 20.05
vertex 5.32 -8.68 20.05
endloop
endfacet
facet normal 0.49 -0.03 -0.87
outer loop
vertex 1.54 -6.84 17.71
vertex 5.83 -5.25 20.05
vertex 5.73 -6.99 20.05
endloop
endfacet
facet normal 0.47 0.12 -0.87
outer loop
vertex 5.63 -3.51 20.04
vertex 1.65 -4.94 17.7
vertex 1.25 -3.38 17.7
endloop
endfacet
facet normal 0.52 -0.03 -0.86
outer loop
vertex 5.63 -3.51 20.04
vertex 1.54 -6.84 17.71
vertex 1.65 -4.94 17.7
endloop
endfacet
facet normal 0.46 0.05 -0.88
outer loop
vertex 5.63 -3.51 20.04
vertex 5.83 -5.25 20.05
vertex 1.54 -6.84 17.71
endloop
endfacet
facet normal 0.44 0.22 -0.87
outer loop
vertex 0.62 -2.18 17.71
vertex 4.35 -0.29 20.05
vertex 5.13 -1.84 20.05
endloop
endfacet
facet normal 0.4 0.29 -0.87
outer loop
vertex 0.62 -2.18 17.71
vertex 3.31 1.11 20.05
vertex 4.35 -0.29 20.05
endloop
endfacet
facet normal 0.45 0.14 -0.88
outer loop
vertex 0.62 -2.18 17.71
vertex 5.13 -1.84 20.05
vertex 5.63 -3.51 20.04
endloop
endfacet
facet normal 0.46 0.25 -0.85
outer loop
vertex 0.62 -2.18 17.71
vertex 5.63 -3.51 20.04
vertex 1.25 -3.38 17.7
endloop
endfacet
facet normal 0.34 0.35 -0.88
outer loop
vertex 2.04 2.31 20.04
vertex 3.31 1.11 20.05
vertex 0.62 -2.18 17.71
endloop
endfacet
facet normal 0.35 0.34 -0.87
outer loop
vertex 2.04 2.31 20.04
vertex 0.62 -2.18 17.71
vertex -0.88 -0.7 17.7
endloop
endfacet
facet normal 0.22 0.46 -0.86
outer loop
vertex -2.33 0 17.71
vertex 2.04 2.31 20.04
vertex -0.88 -0.7 17.7
endloop
endfacet
facet normal 0.19 0.45 -0.87
outer loop
vertex -2.33 0 17.71
vertex -1.02 3.96 20.05
vertex 0.58 3.27 20.05
endloop
endfacet
facet normal 0.11 0.48 -0.87
outer loop
vertex -2.33 0 17.71
vertex -2.71 4.36 20.05
vertex -1.02 3.96 20.05
endloop
endfacet
facet normal 0.26 0.4 -0.88
outer loop
vertex -2.33 0 17.71
vertex 0.58 3.27 20.05
vertex 2.04 2.31 20.04
endloop
endfacet
facet normal -0.07 0.48 -0.87
outer loop
vertex -4.46 4.46 20.04
vertex -3.91 0.31 17.7
vertex -6 0.02 17.71
endloop
endfacet
facet normal 0.1 0.5 -0.86
outer loop
vertex -4.46 4.46 20.04
vertex -2.33 0 17.71
vertex -3.91 0.31 17.7
endloop
endfacet
facet normal 0.03 0.47 -0.88
outer loop
vertex -4.46 4.46 20.04
vertex -2.71 4.36 20.05
vertex -2.33 0 17.71
endloop
endfacet
facet normal -0.14 0.47 -0.87
outer loop
vertex -6 0.02 17.71
vertex -7.86 3.76 20.05
vertex -6.19 4.26 20.05
endloop
endfacet
facet normal -0.22 0.44 -0.87
outer loop
vertex -6 0.02 17.71
vertex -9.41 2.98 20.05
vertex -7.86 3.76 20.05
endloop
endfacet
facet normal -0.06 0.48 -0.88
outer loop
vertex -6 0.02 17.71
vertex -6.19 4.26 20.05
vertex -4.46 4.46 20.04
endloop
endfacet
facet normal -0.23 0.46 -0.86
outer loop
vertex -10.81 1.94 20.04
vertex -6 0.02 17.71
vertex -7.65 -0.85 17.69
endloop
endfacet
facet normal -0.36 0.32 -0.87
outer loop
vertex -10.81 1.94 20.04
vertex -7.65 -0.85 17.69
vertex -9.1 -2.39 17.72
endloop
endfacet
facet normal -0.28 0.38 -0.88
outer loop
vertex -10.81 1.94 20.04
vertex -9.41 2.98 20.05
vertex -6 0.02 17.71
endloop
endfacet
facet normal -0.47 0.2 -0.86
outer loop
vertex -9.1 -2.39 17.72
vertex -9.87 -4.27 17.7
vertex -14.06 -4.08 20.04
endloop
endfacet
facet normal -0.45 0.11 -0.89
outer loop
vertex -9.1 -2.39 17.72
vertex -14.06 -4.08 20.04
vertex -13.66 -2.38 20.05
endloop
endfacet
facet normal -0.41 0.27 -0.87
outer loop
vertex -9.1 -2.39 17.72
vertex -12.97 -0.78 20.05
vertex -12.01 0.67 20.05
endloop
endfacet
facet normal -0.45 0.19 -0.87
outer loop
vertex -9.1 -2.39 17.72
vertex -13.66 -2.38 20.05
vertex -12.97 -0.78 20.05
endloop
endfacet
facet normal -0.36 0.33 -0.88
outer loop
vertex -9.1 -2.39 17.72
vertex -12.01 0.67 20.05
vertex -10.81 1.94 20.04
endloop
endfacet
facet normal -1 0.06 0
outer loop
vertex -9.87 -4.27 17.7
vertex -9.87 -4.23 9.84
vertex -9.98 -6.21 9.85
endloop
endfacet
facet normal -1 0.05 0
outer loop
vertex -9.97 -6.21 17.69
vertex -9.87 -4.27 17.7
vertex -9.98 -6.21 9.85
endloop
endfacet
facet normal -0.96 -0.3 -0.01
outer loop
vertex -9.58 -7.68 17.7
vertex -9.98 -6.21 9.85
vertex -9.38 -8.15 9.86
endloop
endfacet
facet normal -0.97 -0.26 0
outer loop
vertex -9.58 -7.68 17.7
vertex -9.97 -6.21 17.69
vertex -9.98 -6.21 9.85
endloop
endfacet
facet normal -0.82 -0.57 -0.01
outer loop
vertex -8.91 -8.95 17.7
vertex -9.38 -8.15 9.86
vertex -8.52 -9.4 9.85
endloop
endfacet
facet normal -0.88 -0.47 0.01
outer loop
vertex -8.91 -8.95 17.7
vertex -9.58 -7.68 17.7
vertex -9.38 -8.15 9.86
endloop
endfacet
facet normal -0.71 -0.7 0
outer loop
vertex -7.78 -10.1 17.71
vertex -8.91 -8.95 17.7
vertex -8.52 -9.4 9.85
endloop
endfacet
facet normal -0.67 -0.74 0
outer loop
vertex -7.78 -10.1 17.71
vertex -8.52 -9.4 9.85
vertex -7.42 -10.39 9.84
endloop
endfacet
facet normal -0.52 -0.86 0.01
outer loop
vertex -6.4 -10.93 17.7
vertex -7.78 -10.1 17.71
vertex -7.42 -10.39 9.84
endloop
endfacet
facet normal -0.39 -0.92 -0.01
outer loop
vertex -6.4 -10.93 17.7
vertex -7.42 -10.39 9.84
vertex -5.51 -11.21 9.86
endloop
endfacet
facet normal -0.1 -1 -0.01
outer loop
vertex -4.34 -11.38 17.71
vertex -5.51 -11.21 9.86
vertex -4 -11.36 9.84
endloop
endfacet
facet normal -0.21 -0.98 0.01
outer loop
vertex -4.34 -11.38 17.71
vertex -6.4 -10.93 17.7
vertex -5.51 -11.21 9.86
endloop
endfacet
facet normal 0.14 -0.99 0
outer loop
vertex -4.34 -11.38 17.71
vertex -4 -11.36 9.84
vertex -2.49 -11.14 9.85
endloop
endfacet
facet normal 0.13 -0.99 0
outer loop
vertex -2.49 -11.13 17.69
vertex -4.34 -11.38 17.71
vertex -2.49 -11.14 9.85
endloop
endfacet
facet normal 0.45 -0.89 0
outer loop
vertex -0.6 -10.18 17.72
vertex -2.49 -11.14 9.85
vertex -0.68 -10.22 9.86
endloop
endfacet
facet normal 0.45 -0.89 0
outer loop
vertex -0.6 -10.18 17.72
vertex -2.49 -11.13 17.69
vertex -2.49 -11.14 9.85
endloop
endfacet
facet normal 0.7 -0.71 0
outer loop
vertex -0.6 -10.18 17.72
vertex -0.68 -10.22 9.86
vertex 0.4 -9.15 9.85
endloop
endfacet
facet normal 0.74 -0.67 0.01
outer loop
vertex 0.71 -8.74 17.69
vertex -0.6 -10.18 17.72
vertex 0.4 -9.15 9.85
endloop
endfacet
facet normal 0.85 -0.53 -0.01
outer loop
vertex 0.71 -8.74 17.69
vertex 0.4 -9.15 9.85
vertex 1.19 -7.89 9.84
endloop
endfacet
facet normal 0.92 -0.4 0.01
outer loop
vertex 1.54 -6.84 17.71
vertex 0.71 -8.74 17.69
vertex 1.19 -7.89 9.84
endloop
endfacet
facet normal 0.97 -0.22 -0.01
outer loop
vertex 1.54 -6.84 17.71
vertex 1.19 -7.89 9.84
vertex 1.67 -5.79 9.85
endloop
endfacet
facet normal 1 -0.06 0.01
outer loop
vertex 1.65 -4.94 17.7
vertex 1.54 -6.84 17.71
vertex 1.67 -5.79 9.85
endloop
endfacet
facet normal 0.99 0.13 -0.01
outer loop
vertex 1.65 -4.94 17.7
vertex 1.67 -5.79 9.85
vertex 1.41 -3.78 9.85
endloop
endfacet
facet normal 0.97 0.25 0.01
outer loop
vertex 1.25 -3.38 17.7
vertex 1.65 -4.94 17.7
vertex 1.41 -3.78 9.85
endloop
endfacet
facet normal 0.91 0.42 0
outer loop
vertex 0.62 -2.18 17.71
vertex 1.41 -3.78 9.85
vertex 0.8 -2.48 9.84
endloop
endfacet
facet normal 0.89 0.46 -0.01
outer loop
vertex 0.62 -2.18 17.71
vertex 1.25 -3.38 17.7
vertex 1.41 -3.78 9.85
endloop
endfacet
facet normal 0.78 0.63 -0.01
outer loop
vertex 0.62 -2.18 17.71
vertex 0.8 -2.48 9.84
vertex -0.16 -1.29 9.86
endloop
endfacet
facet normal 0.55 0.83 -0.01
outer loop
vertex -0.88 -0.7 17.7
vertex -0.16 -1.29 9.86
vertex -1.89 -0.15 9.84
endloop
endfacet
facet normal 0.7 0.71 0.01
outer loop
vertex -0.88 -0.7 17.7
vertex 0.62 -2.18 17.71
vertex -0.16 -1.29 9.86
endloop
endfacet
facet normal 0.24 0.97 -0.01
outer loop
vertex -2.33 0 17.71
vertex -1.89 -0.15 9.84
vertex -3.74 0.3 9.85
endloop
endfacet
facet normal 0.43 0.9 0.01
outer loop
vertex -2.33 0 17.71
vertex -0.88 -0.7 17.7
vertex -1.89 -0.15 9.84
endloop
endfacet
facet normal 0.19 0.98 0
outer loop
vertex -3.91 0.31 17.7
vertex -2.33 0 17.71
vertex -3.74 0.3 9.85
endloop
endfacet
facet normal -0.08 1 0
outer loop
vertex -3.91 0.31 17.7
vertex -3.74 0.3 9.85
vertex -5.34 0.17 9.85
endloop
endfacet
facet normal -0.14 0.99 0.01
outer loop
vertex -6 0.02 17.71
vertex -3.91 0.31 17.7
vertex -5.34 0.17 9.85
endloop
endfacet
facet normal -0.32 0.95 -0.01
outer loop
vertex -6 0.02 17.71
vertex -5.34 0.17 9.85
vertex -6.78 -0.32 9.86
endloop
endfacet
facet normal -0.47 0.88 0.01
outer loop
vertex -7.65 -0.85 17.69
vertex -6 0.02 17.71
vertex -6.78 -0.32 9.86
endloop
endfacet
facet normal -0.56 0.83 -0.01
outer loop
vertex -7.65 -0.85 17.69
vertex -6.78 -0.32 9.86
vertex -8.04 -1.18 9.84
endloop
endfacet
facet normal -0.73 0.69 0.01
outer loop
vertex -9.1 -2.39 17.72
vertex -7.65 -0.85 17.69
vertex -8.04 -1.18 9.84
endloop
endfacet
facet normal -0.75 0.66 0
outer loop
vertex -9.1 -2.39 17.72
vertex -8.04 -1.18 9.84
vertex -9.04 -2.32 9.86
endloop
endfacet
facet normal -0.92 0.4 0
outer loop
vertex -9.1 -2.39 17.72
vertex -9.04 -2.32 9.86
vertex -9.87 -4.23 9.84
endloop
endfacet
facet normal -0.93 0.38 0
outer loop
vertex -9.87 -4.27 17.7
vertex -9.1 -2.39 17.72
vertex -9.87 -4.23 9.84
endloop
endfacet
facet normal -0.48 0.11 0.87
outer loop
vertex -13.66 -2.38 7.5
vertex -14.06 -4.08 7.5
vertex -9.87 -4.23 9.84
endloop
endfacet
facet normal -0.49 0.03 0.87
outer loop
vertex -14.06 -4.08 7.5
vertex -14.16 -5.82 7.5
vertex -9.87 -4.23 9.84
endloop
endfacet
facet normal -0.45 0.19 0.87
outer loop
vertex -12.96 -0.78 7.51
vertex -9.87 -4.23 9.84
vertex -9.04 -2.32 9.86
endloop
endfacet
facet normal -0.45 0.19 0.87
outer loop
vertex -12.96 -0.78 7.51
vertex -13.66 -2.38 7.5
vertex -9.87 -4.23 9.84
endloop
endfacet
facet normal -0.38 0.35 0.86
outer loop
vertex -8.04 -1.18 9.84
vertex -12.96 -0.78 7.51
vertex -9.04 -2.32 9.86
endloop
endfacet
facet normal -0.4 0.26 0.88
outer loop
vertex -8.04 -1.18 9.84
vertex -12.01 0.67 7.5
vertex -12.96 -0.78 7.51
endloop
endfacet
facet normal -0.29 0.39 0.87
outer loop
vertex -8.04 -1.18 9.84
vertex -9.41 2.98 7.5
vertex -10.81 1.94 7.5
endloop
endfacet
facet normal -0.36 0.34 0.87
outer loop
vertex -8.04 -1.18 9.84
vertex -10.81 1.94 7.5
vertex -12.01 0.67 7.5
endloop
endfacet
facet normal -0.15 0.46 0.87
outer loop
vertex -7.85 3.76 7.51
vertex -6.78 -0.32 9.86
vertex -5.34 0.17 9.85
endloop
endfacet
facet normal -0.3 0.42 0.86
outer loop
vertex -7.85 3.76 7.51
vertex -8.04 -1.18 9.84
vertex -6.78 -0.32 9.86
endloop
endfacet
facet normal -0.22 0.42 0.88
outer loop
vertex -7.85 3.76 7.51
vertex -9.41 2.98 7.5
vertex -8.04 -1.18 9.84
endloop
endfacet
facet normal -0.1 0.49 0.86
outer loop
vertex -4.45 4.46 7.51
vertex -7.85 3.76 7.51
vertex -5.34 0.17 9.85
endloop
endfacet
facet normal -0.01 0.06 1
outer loop
vertex -4.45 4.46 7.51
vertex -6.19 4.26 7.5
vertex -7.85 3.76 7.51
endloop
endfacet
facet normal -0.04 0.48 0.87
outer loop
vertex -4.45 4.46 7.51
vertex -5.34 0.17 9.85
vertex -3.74 0.3 9.85
endloop
endfacet
facet normal 0.03 0.46 0.88
outer loop
vertex -1.89 -0.15 9.84
vertex -2.71 4.36 7.5
vertex -4.45 4.46 7.51
endloop
endfacet
facet normal 0.2 0.45 0.87
outer loop
vertex -1.89 -0.15 9.84
vertex 0.58 3.27 7.5
vertex -1.02 3.96 7.5
endloop
endfacet
facet normal 0.11 0.47 0.87
outer loop
vertex -1.89 -0.15 9.84
vertex -1.02 3.96 7.5
vertex -2.71 4.36 7.5
endloop
endfacet
facet normal 0.13 0.5 0.86
outer loop
vertex -1.89 -0.15 9.84
vertex -4.45 4.46 7.51
vertex -3.74 0.3 9.85
endloop
endfacet
facet normal 0.26 0.41 0.87
outer loop
vertex 2.04 2.31 7.51
vertex 0.58 3.27 7.5
vertex -1.89 -0.15 9.84
endloop
endfacet
facet normal 0.26 0.41 0.87
outer loop
vertex 2.04 2.31 7.51
vertex -1.89 -0.15 9.84
vertex -0.16 -1.29 9.86
endloop
endfacet
facet normal 0.44 0.22 0.87
outer loop
vertex 0.8 -2.48 9.84
vertex 5.13 -1.84 7.5
vertex 4.35 -0.29 7.5
endloop
endfacet
facet normal 0.39 0.29 0.87
outer loop
vertex 0.8 -2.48 9.84
vertex 4.35 -0.29 7.5
vertex 3.31 1.11 7.5
endloop
endfacet
facet normal 0.41 0.31 0.86
outer loop
vertex 0.8 -2.48 9.84
vertex 2.04 2.31 7.51
vertex -0.16 -1.29 9.86
endloop
endfacet
facet normal 0.33 0.34 0.88
outer loop
vertex 0.8 -2.48 9.84
vertex 3.31 1.11 7.5
vertex 2.04 2.31 7.51
endloop
endfacet
facet normal 0.46 0.22 0.86
outer loop
vertex 5.63 -3.51 7.51
vertex 0.8 -2.48 9.84
vertex 1.41 -3.78 9.85
endloop
endfacet
facet normal 0.45 0.14 0.88
outer loop
vertex 5.63 -3.51 7.51
vertex 5.13 -1.84 7.5
vertex 0.8 -2.48 9.84
endloop
endfacet
facet normal 0.48 0.06 0.87
outer loop
vertex 5.63 -3.51 7.51
vertex 1.41 -3.78 9.85
vertex 1.67 -5.79 9.85
endloop
endfacet
facet normal 0.07 0 1
outer loop
vertex 5.73 -6.99 7.51
vertex 5.83 -5.25 7.5
vertex 5.63 -3.51 7.51
endloop
endfacet
facet normal 0.47 -0.11 0.87
outer loop
vertex 5.73 -6.99 7.51
vertex 1.67 -5.79 9.85
vertex 1.19 -7.89 9.84
endloop
endfacet
facet normal 0.5 0.01 0.86
outer loop
vertex 5.73 -6.99 7.51
vertex 5.63 -3.51 7.51
vertex 1.67 -5.79 9.85
endloop
endfacet
facet normal 0.41 -0.27 0.87
outer loop
vertex 1.19 -7.89 9.84
vertex 3.68 -11.74 7.5
vertex 4.63 -10.28 7.5
endloop
endfacet
facet normal 0.45 -0.2 0.87
outer loop
vertex 1.19 -7.89 9.84
vertex 4.63 -10.28 7.5
vertex 5.32 -8.68 7.5
endloop
endfacet
facet normal 0.47 -0.12 0.87
outer loop
vertex 1.19 -7.89 9.84
vertex 5.32 -8.68 7.5
vertex 5.73 -6.99 7.51
endloop
endfacet
facet normal 0.35 -0.34 0.87
outer loop
vertex 2.48 -13.01 7.51
vertex 0.4 -9.15 9.85
vertex -0.68 -10.22 9.86
endloop
endfacet
facet normal 0.34 -0.32 0.88
outer loop
vertex 2.48 -13.01 7.51
vertex 3.68 -11.74 7.5
vertex 1.19 -7.89 9.84
endloop
endfacet
facet normal 0.45 -0.27 0.85
outer loop
vertex 2.48 -13.01 7.51
vertex 1.19 -7.89 9.84
vertex 0.4 -9.15 9.85
endloop
endfacet
facet normal 0.03 -0.06 1
outer loop
vertex -0.48 -14.83 7.51
vertex 1.08 -14.05 7.5
vertex 2.48 -13.01 7.51
endloop
endfacet
facet normal 0.22 -0.44 0.87
outer loop
vertex -0.48 -14.83 7.51
vertex -0.68 -10.22 9.86
vertex -2.49 -11.14 9.85
endloop
endfacet
facet normal 0.26 -0.43 0.86
outer loop
vertex -0.48 -14.83 7.51
vertex 2.48 -13.01 7.51
vertex -0.68 -10.22 9.86
endloop
endfacet
facet normal -0.03 -0.49 0.87
outer loop
vertex -4 -11.36 9.84
vertex -5.62 -15.43 7.5
vertex -3.88 -15.53 7.5
endloop
endfacet
facet normal 0.06 -0.49 0.87
outer loop
vertex -4 -11.36 9.84
vertex -3.88 -15.53 7.5
vertex -2.15 -15.33 7.5
endloop
endfacet
facet normal 0.13 -0.46 0.88
outer loop
vertex -4 -11.36 9.84
vertex -2.15 -15.33 7.5
vertex -0.48 -14.83 7.51
endloop
endfacet
facet normal 0.07 -0.51 0.86
outer loop
vertex -4 -11.36 9.84
vertex -0.48 -14.83 7.51
vertex -2.49 -11.14 9.85
endloop
endfacet
facet normal -0.11 -0.46 0.88
outer loop
vertex -7.31 -15.02 7.51
vertex -5.62 -15.43 7.5
vertex -4 -11.36 9.84
endloop
endfacet
facet normal -0.04 -0.51 0.86
outer loop
vertex -7.31 -15.02 7.51
vertex -4 -11.36 9.84
vertex -5.51 -11.21 9.86
endloop
endfacet
facet normal -0.2 -0.44 0.87
outer loop
vertex -7.31 -15.02 7.51
vertex -5.51 -11.21 9.86
vertex -7.42 -10.39 9.84
endloop
endfacet
facet normal -0.33 -0.35 0.87
outer loop
vertex -7.42 -10.39 9.84
vertex -11.64 -12.18 7.5
vertex -10.37 -13.38 7.5
endloop
endfacet
facet normal -0.27 -0.41 0.87
outer loop
vertex -7.42 -10.39 9.84
vertex -10.37 -13.38 7.5
vertex -8.92 -14.33 7.5
endloop
endfacet
facet normal -0.2 -0.44 0.87
outer loop
vertex -7.42 -10.39 9.84
vertex -8.92 -14.33 7.5
vertex -7.31 -15.02 7.51
endloop
endfacet
facet normal -0.4 -0.28 0.87
outer loop
vertex -12.68 -10.78 7.51
vertex -8.52 -9.4 9.85
vertex -9.38 -8.15 9.86
endloop
endfacet
facet normal -0.37 -0.28 0.88
outer loop
vertex -12.68 -10.78 7.51
vertex -11.64 -12.18 7.5
vertex -7.42 -10.39 9.84
endloop
endfacet
facet normal -0.35 -0.39 0.85
outer loop
vertex -12.68 -10.78 7.51
vertex -7.42 -10.39 9.84
vertex -8.52 -9.4 9.85
endloop
endfacet
facet normal -0.46 -0.05 0.88
outer loop
vertex -13.96 -7.55 7.51
vertex -9.87 -4.23 9.84
vertex -14.16 -5.82 7.5
endloop
endfacet
facet normal -0.51 0.03 0.86
outer loop
vertex -13.96 -7.55 7.51
vertex -9.98 -6.21 9.85
vertex -9.87 -4.23 9.84
endloop
endfacet
facet normal -0.47 -0.14 0.87
outer loop
vertex -13.96 -7.55 7.51
vertex -9.38 -8.15 9.86
vertex -9.98 -6.21 9.85
endloop
endfacet
facet normal -0.47 -0.19 0.86
outer loop
vertex -13.96 -7.55 7.51
vertex -12.68 -10.78 7.51
vertex -9.38 -8.15 9.86
endloop
endfacet
facet normal -0.06 -0.02 1
outer loop
vertex -13.96 -7.55 7.51
vertex -13.46 -9.22 7.5
vertex -12.68 -10.78 7.51
endloop
endfacet
facet normal -1 0.06 0
outer loop
vertex -14.16 -5.82 7.5
vertex -14.06 -4.08 7.5
vertex -14.06 -4.08 0
endloop
endfacet
facet normal -1 0.06 0
outer loop
vertex -14.16 -5.82 7.5
vertex -14.06 -4.08 0
vertex -14.16 -5.82 0
endloop
endfacet
facet normal -0.99 -0.11 0
outer loop
vertex -13.96 -7.55 7.51
vertex -14.16 -5.82 0
vertex -13.96 -7.55 0
endloop
endfacet
facet normal -0.99 -0.11 0
outer loop
vertex -13.96 -7.55 7.51
vertex -14.16 -5.82 7.5
vertex -14.16 -5.82 0
endloop
endfacet
facet normal -0.96 -0.29 0
outer loop
vertex -13.46 -9.22 7.5
vertex -13.96 -7.55 0
vertex -13.46 -9.22 0
endloop
endfacet
facet normal -0.89 -0.45 0
outer loop
vertex -13.46 -9.22 7.5
vertex -13.46 -9.22 0
vertex -12.68 -10.78 0
endloop
endfacet
facet normal -0.96 -0.29 0
outer loop
vertex -13.46 -9.22 7.5
vertex -13.96 -7.55 7.51
vertex -13.96 -7.55 0
endloop
endfacet
facet normal -0.8 -0.6 0
outer loop
vertex -12.68 -10.78 7.51
vertex -12.68 -10.78 0
vertex -11.64 -12.18 0
endloop
endfacet
facet normal -0.89 -0.45 0
outer loop
vertex -12.68 -10.78 7.51
vertex -13.46 -9.22 7.5
vertex -12.68 -10.78 0
endloop
endfacet
facet normal -0.8 -0.6 0
outer loop
vertex -11.64 -12.18 7.5
vertex -12.68 -10.78 7.51
vertex -11.64 -12.18 0
endloop
endfacet
facet normal -0.69 -0.73 0
outer loop
vertex -10.37 -13.38 7.5
vertex -11.64 -12.18 7.5
vertex -11.64 -12.18 0
endloop
endfacet
facet normal -0.69 -0.73 0
outer loop
vertex -10.37 -13.38 7.5
vertex -11.64 -12.18 0
vertex -10.37 -13.38 0
endloop
endfacet
facet normal -0.55 -0.84 0
outer loop
vertex -10.37 -13.38 7.5
vertex -10.37 -13.38 0
vertex -8.92 -14.33 0
endloop
endfacet
facet normal -0.4 -0.92 0
outer loop
vertex -8.92 -14.33 7.5
vertex -8.92 -14.33 0
vertex -7.32 -15.02 0
endloop
endfacet
facet normal -0.55 -0.84 0
outer loop
vertex -8.92 -14.33 7.5
vertex -10.37 -13.38 7.5
vertex -8.92 -14.33 0
endloop
endfacet
facet normal -0.39 -0.92 0
outer loop
vertex -7.31 -15.02 7.51
vertex -8.92 -14.33 7.5
vertex -7.32 -15.02 0
endloop
endfacet
facet normal -0.23 -0.97 0
outer loop
vertex -5.62 -15.43 7.5
vertex -7.32 -15.02 0
vertex -5.62 -15.43 0
endloop
endfacet
facet normal -0.06 -1 0
outer loop
vertex -5.62 -15.43 7.5
vertex -5.62 -15.43 0
vertex -3.88 -15.53 0
endloop
endfacet
facet normal -0.24 -0.97 0
outer loop
vertex -5.62 -15.43 7.5
vertex -7.31 -15.02 7.51
vertex -7.32 -15.02 0
endloop
endfacet
facet normal -0.06 -1 0
outer loop
vertex -3.88 -15.53 7.5
vertex -5.62 -15.43 7.5
vertex -3.88 -15.53 0
endloop
endfacet
facet normal 0.11 -0.99 0
outer loop
vertex -2.15 -15.33 7.5
vertex -3.88 -15.53 0
vertex -2.15 -15.33 0
endloop
endfacet
facet normal 0.11 -0.99 0
outer loop
vertex -2.15 -15.33 7.5
vertex -3.88 -15.53 7.5
vertex -3.88 -15.53 0
endloop
endfacet
facet normal 0.29 -0.96 0
outer loop
vertex -0.48 -14.83 7.51
vertex -2.15 -15.33 0
vertex -0.48 -14.83 0
endloop
endfacet
facet normal 0.45 -0.89 0
outer loop
vertex -0.48 -14.83 7.51
vertex -0.48 -14.83 0
vertex 1.08 -14.05 0
endloop
endfacet
facet normal 0.29 -0.96 0
outer loop
vertex -0.48 -14.83 7.51
vertex -2.15 -15.33 7.5
vertex -2.15 -15.33 0
endloop
endfacet
facet normal 0.45 -0.89 0
outer loop
vertex 1.08 -14.05 7.5
vertex -0.48 -14.83 7.51
vertex 1.08 -14.05 0
endloop
endfacet
facet normal 0.6 -0.8 0
outer loop
vertex 2.48 -13.01 7.51
vertex 1.08 -14.05 0
vertex 2.48 -13.01 0
endloop
endfacet
facet normal 0.73 -0.69 0
outer loop
vertex 2.48 -13.01 7.51
vertex 2.48 -13.01 0
vertex 3.68 -11.74 0
endloop
endfacet
facet normal 0.6 -0.8 0
outer loop
vertex 2.48 -13.01 7.51
vertex 1.08 -14.05 7.5
vertex 1.08 -14.05 0
endloop
endfacet
facet normal 0.73 -0.69 0
outer loop
vertex 3.68 -11.74 7.5
vertex 2.48 -13.01 7.51
vertex 3.68 -11.74 0
endloop
endfacet
facet normal 0.84 -0.55 0
outer loop
vertex 4.63 -10.28 7.5
vertex 3.68 -11.74 0
vertex 4.63 -10.28 0
endloop
endfacet
facet normal 0.84 -0.55 0
outer loop
vertex 4.63 -10.28 7.5
vertex 3.68 -11.74 7.5
vertex 3.68 -11.74 0
endloop
endfacet
facet normal 0.92 -0.4 0
outer loop
vertex 5.32 -8.68 7.5
vertex 4.63 -10.28 0
vertex 5.32 -8.68 0
endloop
endfacet
facet normal 0.97 -0.24 0
outer loop
vertex 5.32 -8.68 7.5
vertex 5.32 -8.68 0
vertex 5.73 -6.99 0
endloop
endfacet
facet normal 0.92 -0.4 0
outer loop
vertex 5.32 -8.68 7.5
vertex 4.63 -10.28 7.5
vertex 4.63 -10.28 0
endloop
endfacet
facet normal 0.97 -0.24 0
outer loop
vertex 5.73 -6.99 7.51
vertex 5.32 -8.68 7.5
vertex 5.73 -6.99 0
endloop
endfacet
facet normal 1 -0.06 0
outer loop
vertex 5.83 -5.25 7.5
vertex 5.73 -6.99 0
vertex 5.83 -5.25 0
endloop
endfacet
facet normal 0.99 0.11 0
outer loop
vertex 5.83 -5.25 7.5
vertex 5.83 -5.25 0
vertex 5.63 -3.51 0
endloop
endfacet
facet normal 1 -0.06 0
outer loop
vertex 5.83 -5.25 7.5
vertex 5.73 -6.99 7.51
vertex 5.73 -6.99 0
endloop
endfacet
facet normal 0.99 0.11 0
outer loop
vertex 5.63 -3.51 7.51
vertex 5.83 -5.25 7.5
vertex 5.63 -3.51 0
endloop
endfacet
facet normal 0.96 0.29 0
outer loop
vertex 5.13 -1.84 7.5
vertex 5.63 -3.51 0
vertex 5.13 -1.84 0
endloop
endfacet
facet normal 0.89 0.45 0
outer loop
vertex 5.13 -1.84 7.5
vertex 5.13 -1.84 0
vertex 4.35 -0.29 0
endloop
endfacet
facet normal 0.96 0.29 0
outer loop
vertex 5.13 -1.84 7.5
vertex 5.63 -3.51 7.51
vertex 5.63 -3.51 0
endloop
endfacet
facet normal 0.89 0.45 0
outer loop
vertex 4.35 -0.29 7.5
vertex 5.13 -1.84 7.5
vertex 4.35 -0.29 0
endloop
endfacet
facet normal 0.8 0.6 0
outer loop
vertex 3.31 1.11 7.5
vertex 4.35 -0.29 0
vertex 3.31 1.11 0
endloop
endfacet
facet normal 0.8 0.6 0
outer loop
vertex 3.31 1.11 7.5
vertex 4.35 -0.29 7.5
vertex 4.35 -0.29 0
endloop
endfacet
facet normal 0.69 0.73 0
outer loop
vertex 2.04 2.31 7.51
vertex 3.31 1.11 0
vertex 2.04 2.31 0
endloop
endfacet
facet normal 0.69 0.73 0
outer loop
vertex 2.04 2.31 7.51
vertex 3.31 1.11 7.5
vertex 3.31 1.11 0
endloop
endfacet
facet normal 0.55 0.84 0
outer loop
vertex 0.58 3.27 7.5
vertex 2.04 2.31 0
vertex 0.58 3.27 0
endloop
endfacet
facet normal 0.4 0.92 0
outer loop
vertex 0.58 3.27 7.5
vertex 0.58 3.27 0
vertex -1.02 3.96 0
endloop
endfacet
facet normal 0.55 0.84 0
outer loop
vertex 0.58 3.27 7.5
vertex 2.04 2.31 7.51
vertex 2.04 2.31 0
endloop
endfacet
facet normal 0.23 0.97 0
outer loop
vertex -1.02 3.96 7.5
vertex -1.02 3.96 0
vertex -2.71 4.36 0
endloop
endfacet
facet normal 0.4 0.92 0
outer loop
vertex -1.02 3.96 7.5
vertex 0.58 3.27 7.5
vertex -1.02 3.96 0
endloop
endfacet
facet normal 0.23 0.97 0
outer loop
vertex -2.71 4.36 7.5
vertex -1.02 3.96 7.5
vertex -2.71 4.36 0
endloop
endfacet
facet normal 0.06 1 0
outer loop
vertex -4.45 4.46 7.51
vertex -2.71 4.36 0
vertex -4.45 4.46 0
endloop
endfacet
facet normal -0.11 0.99 0
outer loop
vertex -4.45 4.46 7.51
vertex -4.45 4.46 0
vertex -6.19 4.26 0
endloop
endfacet
facet normal 0.06 1 0
outer loop
vertex -4.45 4.46 7.51
vertex -2.71 4.36 7.5
vertex -2.71 4.36 0
endloop
endfacet
facet normal -0.11 0.99 0
outer loop
vertex -6.19 4.26 7.5
vertex -4.45 4.46 7.51
vertex -6.19 4.26 0
endloop
endfacet
facet normal -0.29 0.96 0
outer loop
vertex -7.85 3.76 7.51
vertex -6.19 4.26 0
vertex -7.86 3.76 0
endloop
endfacet
facet normal -0.29 0.96 0
outer loop
vertex -7.85 3.76 7.51
vertex -6.19 4.26 7.5
vertex -6.19 4.26 0
endloop
endfacet
facet normal -0.45 0.89 0
outer loop
vertex -9.41 2.98 7.5
vertex -7.85 3.76 7.51
vertex -7.86 3.76 0
endloop
endfacet
facet normal -0.45 0.89 0
outer loop
vertex -9.41 2.98 7.5
vertex -7.86 3.76 0
vertex -9.41 2.98 0
endloop
endfacet
facet normal -0.6 0.8 0
outer loop
vertex -9.41 2.98 7.5
vertex -9.41 2.98 0
vertex -10.81 1.94 0
endloop
endfacet
facet normal -0.6 0.8 0
outer loop
vertex -10.81 1.94 7.5
vertex -9.41 2.98 7.5
vertex -10.81 1.94 0
endloop
endfacet
facet normal -0.73 0.69 0
outer loop
vertex -12.01 0.67 7.5
vertex -10.81 1.94 7.5
vertex -10.81 1.94 0
endloop
endfacet
facet normal -0.73 0.69 0
outer loop
vertex -12.01 0.67 7.5
vertex -10.81 1.94 0
vertex -12.01 0.67 0
endloop
endfacet
facet normal -0.84 0.55 0
outer loop
vertex -12.96 -0.78 7.51
vertex -12.01 0.67 7.5
vertex -12.01 0.67 0
endloop
endfacet
facet normal -0.83 0.55 0
outer loop
vertex -12.96 -0.78 7.51
vertex -12.01 0.67 0
vertex -12.97 -0.78 0
endloop
endfacet
facet normal -0.92 0.4 0
outer loop
vertex -13.66 -2.38 7.5
vertex -12.96 -0.78 7.51
vertex -12.97 -0.78 0
endloop
endfacet
facet normal -0.92 0.4 0
outer loop
vertex -13.66 -2.38 7.5
vertex -12.97 -0.78 0
vertex -13.66 -2.38 0
endloop
endfacet
facet normal -0.97 0.23 0
outer loop
vertex -13.66 -2.38 7.5
vertex -13.66 -2.38 0
vertex -14.06 -4.08 0
endloop
endfacet
facet normal -0.97 0.23 0
outer loop
vertex -14.06 -4.08 7.5
vertex -13.66 -2.38 7.5
vertex -14.06 -4.08 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.5 -3.93 0
vertex -10.81 1.94 0
vertex -9.41 2.98 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.5 -3.93 0
vertex -12.01 0.67 0
vertex -10.81 1.94 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.5 -3.93 0
vertex -9.41 2.98 0
vertex -7.86 3.76 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.5 -3.93 0
vertex -12.97 -0.78 0
vertex -12.01 0.67 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.5 -3.93 0
vertex -13.66 -2.38 0
vertex -12.97 -0.78 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.5 -3.93 0
vertex -7.86 3.76 0
vertex -6.19 4.26 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.18 -6.32 0
vertex -13.66 -2.38 0
vertex -5.5 -3.93 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.48 -3.58 0
vertex -6.19 4.26 0
vertex -4.45 4.46 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.48 -3.58 0
vertex -5.5 -3.93 0
vertex -6.19 4.26 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.18 -6.32 0
vertex -14.06 -4.08 0
vertex -13.66 -2.38 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.48 -3.58 0
vertex -4.45 4.46 0
vertex -2.71 4.36 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.18 -6.32 0
vertex -14.16 -5.82 0
vertex -14.06 -4.08 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.48 -3.58 0
vertex -2.71 4.36 0
vertex -1.02 3.96 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.18 -6.32 0
vertex -13.96 -7.55 0
vertex -14.16 -5.82 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.18 -6.32 0
vertex -13.46 -9.22 0
vertex -13.96 -7.55 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.48 -3.58 0
vertex -1.02 3.96 0
vertex 0.58 3.27 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.48 -3.58 0
vertex 0.58 3.27 0
vertex 2.04 2.31 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.18 -6.32 0
vertex -12.68 -10.78 0
vertex -13.46 -9.22 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.12 -5.1 0
vertex 2.04 2.31 0
vertex 3.31 1.11 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.12 -5.1 0
vertex -3.48 -3.58 0
vertex 2.04 2.31 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -11.64 -12.18 0
vertex -12.68 -10.78 0
vertex -6.18 -6.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.35 -0.29 0
vertex -2.12 -5.1 0
vertex 3.31 1.11 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.37 -13.38 0
vertex -11.64 -12.18 0
vertex -6.18 -6.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.13 -1.84 0
vertex -2.12 -5.1 0
vertex 4.35 -0.29 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.92 -14.33 0
vertex -6.18 -6.32 0
vertex -4.12 -7.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.92 -14.33 0
vertex -10.37 -13.38 0
vertex -6.18 -6.32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.63 -3.51 0
vertex -2.12 -5.1 0
vertex 5.13 -1.84 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.32 -15.02 0
vertex -8.92 -14.33 0
vertex -4.12 -7.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.83 -5.25 0
vertex -2.12 -5.1 0
vertex 5.63 -3.51 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.62 -15.43 0
vertex -7.32 -15.02 0
vertex -4.12 -7.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.73 -6.99 0
vertex -2.12 -5.1 0
vertex 5.83 -5.25 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.88 -15.53 0
vertex -5.62 -15.43 0
vertex -4.12 -7.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.32 -8.68 0
vertex -2.12 -5.1 0
vertex 5.73 -6.99 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.63 -10.28 0
vertex -2.6 -6.84 0
vertex -2.12 -5.1 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.63 -10.28 0
vertex -2.12 -5.1 0
vertex 5.32 -8.68 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.15 -15.33 0
vertex -3.88 -15.53 0
vertex -4.12 -7.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.48 -14.83 0
vertex -2.15 -15.33 0
vertex -4.12 -7.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.68 -11.74 0
vertex -2.6 -6.84 0
vertex 4.63 -10.28 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.08 -14.05 0
vertex -0.48 -14.83 0
vertex -4.12 -7.61 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.08 -14.05 0
vertex -4.12 -7.61 0
vertex -2.6 -6.84 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.48 -13.01 0
vertex -2.6 -6.84 0
vertex 3.68 -11.74 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.48 -13.01 0
vertex 1.08 -14.05 0
vertex -2.6 -6.84 0
endloop
endfacet
facet normal 0.55 -0.16 -0.82
outer loop
vertex -5.5 -3.93 0
vertex -4.17 -5.53 1.2
vertex -6.18 -6.32 0
endloop
endfacet
facet normal 0.09 -0.55 -0.83
outer loop
vertex -3.48 -3.58 0
vertex -4.17 -5.53 1.2
vertex -5.5 -3.93 0
endloop
endfacet
facet normal -0.41 -0.37 -0.83
outer loop
vertex -2.12 -5.1 0
vertex -4.17 -5.53 1.2
vertex -3.48 -3.58 0
endloop
endfacet
facet normal -0.52 0.14 -0.84
outer loop
vertex -2.12 -5.1 0
vertex -2.6 -6.84 0
vertex -4.17 -5.53 1.2
endloop
endfacet
facet normal -0.24 0.48 -0.84
outer loop
vertex -4.12 -7.61 0
vertex -4.17 -5.53 1.2
vertex -2.6 -6.84 0
endloop
endfacet
facet normal 0.3 0.48 -0.82
outer loop
vertex -6.18 -6.32 0
vertex -4.17 -5.53 1.2
vertex -4.12 -7.61 0
endloop
endfacet
facet normal 0.32 0.94 0.06
outer loop
vertex -0.2 43.16 79.3
vertex 0.71 44.51 54.28
vertex -0.55 44.93 54.48
endloop
endfacet
facet normal 0.39 0.92 0.06
outer loop
vertex -0.2 43.16 79.3
vertex 0.7 42.78 79.3
vertex 0.71 44.51 54.28
endloop
endfacet
facet normal 0.06 1 0.07
outer loop
vertex -1.23 43.22 79.3
vertex -0.2 43.16 79.3
vertex -0.55 44.93 54.48
endloop
endfacet
facet normal -0.12 0.99 0.06
outer loop
vertex -1.23 43.22 79.3
vertex -0.55 44.93 54.48
vertex -1.83 44.77 54.47
endloop
endfacet
facet normal -0.28 0.96 0.07
outer loop
vertex -2.22 42.93 79.3
vertex -1.23 43.22 79.3
vertex -1.83 44.77 54.47
endloop
endfacet
facet normal -0.47 0.88 0.06
outer loop
vertex -2.22 42.93 79.3
vertex -1.83 44.77 54.47
vertex -2.72 44.28 54.63
endloop
endfacet
facet normal -0.59 0.81 0.06
outer loop
vertex -3.08 42.3 79.3
vertex -2.22 42.93 79.3
vertex -2.72 44.28 54.63
endloop
endfacet
facet normal -0.74 0.67 0.04
outer loop
vertex -3.08 42.3 79.3
vertex -2.72 44.28 54.63
vertex -3.39 43.62 53.33
endloop
endfacet
facet normal 0.77 0.63 0.06
outer loop
vertex 40.86 12.41 80.8
vertex 39.64 12.08 98.82
vertex 40.26 11.34 98.65
endloop
endfacet
facet normal 0.79 0.61 0.06
outer loop
vertex 41.49 11.59 80.8
vertex 40.86 12.41 80.8
vertex 40.26 11.34 98.65
endloop
endfacet
facet normal 0.93 0.35 0.07
outer loop
vertex 41.49 11.59 80.8
vertex 40.26 11.34 98.65
vertex 40.47 10.6 99.56
endloop
endfacet
facet normal 0.98 0.18 0.07
outer loop
vertex 41.8 10.62 80.8
vertex 40.47 10.6 99.56
vertex 40.66 9.92 98.65
endloop
endfacet
facet normal 0.95 0.3 0.07
outer loop
vertex 41.8 10.62 80.8
vertex 41.49 11.59 80.8
vertex 40.47 10.6 99.56
endloop
endfacet
facet normal 0.99 -0.15 0.06
outer loop
vertex 41.77 9.61 80.8
vertex 40.66 9.92 98.65
vertex 40.45 8.92 99.59
endloop
endfacet
facet normal 1 -0.03 0.06
outer loop
vertex 41.77 9.61 80.8
vertex 41.8 10.62 80.8
vertex 40.66 9.92 98.65
endloop
endfacet
facet normal 0.91 -0.42 0.05
outer loop
vertex 41.41 8.65 80.8
vertex 40.45 8.92 99.59
vertex 40.16 8.2 98.86
endloop
endfacet
facet normal 0.94 -0.35 0.05
outer loop
vertex 41.41 8.65 80.8
vertex 41.77 9.61 80.8
vertex 40.45 8.92 99.59
endloop
endfacet
facet normal 0.6 0.8 0.06
outer loop
vertex 0.67 42.7 80.8
vertex 0.74 41.38 99.11
vertex 39.64 12.08 98.82
endloop
endfacet
facet normal 0.6 0.8 0.06
outer loop
vertex 0.67 42.7 80.8
vertex 39.64 12.08 98.82
vertex 40.86 12.41 80.8
endloop
endfacet
facet normal 0.6 0.8 0.06
outer loop
vertex 0.71 44.51 54.28
vertex 0.7 42.78 79.3
vertex 40.93 12.46 79.3
endloop
endfacet
facet normal 0.6 0.8 0.06
outer loop
vertex 0.71 44.51 54.28
vertex 40.93 12.46 79.3
vertex 42.58 12.93 54.51
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 32.16 -4.44 68.5
vertex 41.66 7.04 51.63
vertex 42.87 8.74 53.19
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 30.88 -6.28 66.5
vertex 41.66 7.04 51.63
vertex 32.16 -4.44 68.5
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 33.21 -2.9 70.85
vertex 32.16 -4.44 68.5
vertex 42.87 8.74 53.19
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 29.4 -8.35 64.91
vertex 41.66 7.04 51.63
vertex 30.88 -6.28 66.5
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 33.99 -1.69 73.49
vertex 42.87 8.74 53.19
vertex 41.52 8.7 79.3
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 33.99 -1.69 73.49
vertex 33.21 -2.9 70.85
vertex 42.87 8.74 53.19
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 27.76 -10.6 63.78
vertex 41.66 7.04 51.63
vertex 29.4 -8.35 64.91
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 34.48 -0.85 76.33
vertex 33.99 -1.69 73.49
vertex 41.52 8.7 79.3
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 26.01 -12.96 63.14
vertex 41.66 7.04 51.63
vertex 27.76 -10.6 63.78
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 34.66 -0.41 79.3
vertex 34.48 -0.85 76.33
vertex 41.52 8.7 79.3
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 24.21 -15.36 63.02
vertex 41.66 7.04 51.63
vertex 26.01 -12.96 63.14
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 34.52 -0.38 82.37
vertex 34.63 -0.34 80.8
vertex 41.41 8.65 80.8
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 34.33 -0.53 83.92
vertex 34.52 -0.38 82.37
vertex 41.41 8.65 80.8
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 33.74 -1.13 86.81
vertex 34.33 -0.53 83.92
vertex 41.41 8.65 80.8
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 40.16 8.2 98.86
vertex 33.74 -1.13 86.81
vertex 41.41 8.65 80.8
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 32.86 -2.12 89.5
vertex 33.74 -1.13 86.81
vertex 40.16 8.2 98.86
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 31.72 -3.47 91.94
vertex 32.86 -2.12 89.5
vertex 40.16 8.2 98.86
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 30.36 -5.13 94.03
vertex 31.72 -3.47 91.94
vertex 40.16 8.2 98.86
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 28.81 -7.07 95.73
vertex 30.36 -5.13 94.03
vertex 40.16 8.2 98.86
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.26 -43.91 51.7
vertex 24.21 -15.36 63.02
vertex 22.41 -17.73 63.41
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.26 -43.91 51.7
vertex 22.41 -17.73 63.41
vertex 20.65 -20 64.3
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.26 -43.91 51.7
vertex 20.65 -20 64.3
vertex 19 -22.1 65.67
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.26 -43.91 51.7
vertex 19 -22.1 65.67
vertex 17.5 -23.97 67.47
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.26 -43.91 51.7
vertex 17.5 -23.97 67.47
vertex 16.19 -25.56 69.66
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.26 -43.91 51.7
vertex 16.19 -25.56 69.66
vertex 15.12 -26.82 72.17
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.26 -43.91 51.7
vertex 41.66 7.04 51.63
vertex 24.21 -15.36 63.02
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 27.13 -9.22 96.98
vertex 28.81 -7.07 95.73
vertex 40.16 8.2 98.86
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 25.36 -11.52 97.74
vertex 27.13 -9.22 96.98
vertex 40.16 8.2 98.86
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 17.88 -21.2 101.5
vertex 25.36 -11.52 97.74
vertex 40.16 8.2 98.86
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 17.88 -21.2 101.5
vertex 20.76 -17.65 97.36
vertex 22.14 -15.79 97.84
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 17.88 -21.2 101.5
vertex 22.14 -15.79 97.84
vertex 23.55 -13.9 98
endloop
endfacet
facet normal 0.8 -0.6 0.03
outer loop
vertex 17.88 -21.2 101.5
vertex 23.55 -13.9 98
vertex 25.36 -11.52 97.74
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 17.88 -21.2 101.5
vertex 19.1 -19.92 96.32
vertex 20.76 -17.65 97.36
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.57 -41.81 77.06
vertex 15.12 -26.82 72.17
vertex 14.31 -27.71 74.93
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.57 -41.81 77.06
vertex 14.31 -27.71 74.93
vertex 13.79 -28.2 77.85
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.57 -41.81 77.06
vertex 13.79 -28.2 77.85
vertex 13.57 -28.29 80.84
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.57 -41.81 77.06
vertex 13.57 -28.29 80.84
vertex 13.67 -27.96 83.83
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.57 -41.81 77.06
vertex 13.67 -27.96 83.83
vertex 14.07 -27.24 86.72
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.57 -41.81 77.06
vertex 14.07 -27.24 86.72
vertex 14.55 -26.47 88.71
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.57 -41.81 77.06
vertex 14.55 -26.47 88.71
vertex 15.18 -25.51 90.57
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 3.57 -41.81 77.06
vertex 3.26 -43.91 51.7
vertex 15.12 -26.82 72.17
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 17.88 -21.2 101.5
vertex 15.18 -25.51 90.57
vertex 16.27 -23.91 92.87
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 17.88 -21.2 101.5
vertex 16.27 -23.91 92.87
vertex 17.59 -22.03 94.8
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 17.88 -21.2 101.5
vertex 17.59 -22.03 94.8
vertex 19.1 -19.92 96.32
endloop
endfacet
facet normal 0.8 -0.6 0.04
outer loop
vertex 17.88 -21.2 101.5
vertex 3.57 -41.81 77.06
vertex 15.18 -25.51 90.57
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -11.62 30.2 90.93
vertex -12.75 28.55 93.18
vertex -3.18 40.86 98.86
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -14.1 26.63 95.06
vertex -3.18 40.86 98.86
vertex -12.75 28.55 93.18
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -10.75 31.52 88.38
vertex -11.62 30.2 90.93
vertex -3.18 40.86 98.86
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -15.64 24.5 96.5
vertex -3.18 40.86 98.86
vertex -14.1 26.63 95.06
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -10.17 32.48 85.59
vertex -3.18 40.86 98.86
vertex -3.09 42.19 80.8
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -10.17 32.48 85.59
vertex -10.75 31.52 88.38
vertex -3.18 40.86 98.86
endloop
endfacet
facet normal -0.8 0.6 0.05
outer loop
vertex -17.31 22.21 97.48
vertex -3.18 40.86 98.86
vertex -15.64 24.5 96.5
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -9.92 32.97 83.22
vertex -10.17 32.48 85.59
vertex -3.09 42.19 80.8
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -9.87 33.2 80.8
vertex -9.92 32.97 83.22
vertex -3.09 42.19 80.8
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -24.25 12.72 101.76
vertex -19.08 19.83 97.95
vertex -20.89 17.43 97.91
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -24.25 12.72 101.76
vertex -17.31 22.21 97.48
vertex -19.08 19.83 97.95
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -24.25 12.72 101.76
vertex -3.18 40.86 98.86
vertex -17.31 22.21 97.48
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -10.31 32.9 76.33
vertex -9.94 33.2 79.3
vertex -3.08 42.3 79.3
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -22.68 15.09 97.36
vertex -24.25 12.72 101.76
vertex -20.89 17.43 97.91
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -10.99 32.2 73.49
vertex -10.31 32.9 76.33
vertex -3.08 42.3 79.3
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -24.41 12.86 96.32
vertex -24.25 12.72 101.76
vertex -22.68 15.09 97.36
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -24.41 12.86 96.32
vertex -26.46 9.89 100.12
vertex -24.25 12.72 101.76
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -26.02 10.83 94.8
vertex -26.46 9.89 100.12
vertex -24.41 12.86 96.32
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -3.39 43.62 53.33
vertex -10.99 32.2 73.49
vertex -3.08 42.3 79.3
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -3.39 43.62 53.33
vertex -11.93 31.12 70.85
vertex -10.99 32.2 73.49
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -13.13 29.69 68.5
vertex -11.93 31.12 70.85
vertex -3.39 43.62 53.33
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -27.46 9.04 92.87
vertex -26.46 9.89 100.12
vertex -26.02 10.83 94.8
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -4.8 41.88 51.54
vertex -13.13 29.69 68.5
vertex -3.39 43.62 53.33
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -14.54 27.95 66.5
vertex -13.13 29.69 68.5
vertex -4.8 41.88 51.54
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -28.7 7.55 90.57
vertex -26.46 9.89 100.12
vertex -27.46 9.04 92.87
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -16.13 25.95 64.91
vertex -14.54 27.95 66.5
vertex -4.8 41.88 51.54
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -17.84 23.76 63.78
vertex -16.13 25.95 64.91
vertex -4.8 41.88 51.54
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -19.39 21.73 63.2
vertex -17.84 23.76 63.78
vertex -4.8 41.88 51.54
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -20.97 19.65 63
vertex -19.39 21.73 63.2
vertex -4.8 41.88 51.54
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -41.17 -8.09 77.06
vertex -26.46 9.89 100.12
vertex -28.7 7.55 90.57
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -41.17 -8.09 77.06
vertex -30.44 6.34 74.19
vertex -29.73 7.46 71.5
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -41.17 -8.09 77.06
vertex -30.85 5.61 77.08
vertex -30.44 6.34 74.19
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -41.17 -8.09 77.06
vertex -30.95 5.27 80.06
vertex -30.85 5.61 77.08
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -41.17 -8.09 77.06
vertex -30.75 5.34 83.06
vertex -30.95 5.27 80.06
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -41.17 -8.09 77.06
vertex -30.24 5.82 85.98
vertex -30.75 5.34 83.06
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -41.17 -8.09 77.06
vertex -29.57 6.55 88.36
vertex -30.24 5.82 85.98
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -41.17 -8.09 77.06
vertex -28.7 7.55 90.57
vertex -29.57 6.55 88.36
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -43.08 -8.93 51.69
vertex -22.76 17.26 63.26
vertex -20.97 19.65 63
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -43.08 -8.93 51.69
vertex -24.49 14.92 64.02
vertex -22.76 17.26 63.26
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -43.08 -8.93 51.69
vertex -26.09 12.71 65.27
vertex -24.49 14.92 64.02
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -43.08 -8.93 51.69
vertex -27.52 10.69 66.97
vertex -26.09 12.71 65.27
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -43.08 -8.93 51.69
vertex -28.75 8.93 69.06
vertex -27.52 10.69 66.97
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -43.08 -8.93 51.69
vertex -29.73 7.46 71.5
vertex -28.75 8.93 69.06
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -43.08 -8.93 51.69
vertex -20.97 19.65 63
vertex -4.8 41.88 51.54
endloop
endfacet
facet normal -0.8 0.6 0.04
outer loop
vertex -43.08 -8.93 51.69
vertex -41.17 -8.09 77.06
vertex -29.73 7.46 71.5
endloop
endfacet
facet normal -0.6 -0.79 0.1
outer loop
vertex 15.66 13.74 78.03
vertex 34.66 -0.41 79.3
vertex 15.84 13.77 79.3
endloop
endfacet
facet normal -0.6 -0.79 0.15
outer loop
vertex 15.66 13.74 78.03
vertex 34.48 -0.85 76.33
vertex 34.66 -0.41 79.3
endloop
endfacet
facet normal -0.59 -0.78 0.2
outer loop
vertex 14.88 13.68 75.55
vertex 34.48 -0.85 76.33
vertex 15.66 13.74 78.03
endloop
endfacet
facet normal -0.6 -0.79 0.13
outer loop
vertex -9.94 33.2 79.3
vertex 8.92 18.69 77.4
vertex 8.81 19.08 79.3
endloop
endfacet
facet normal -0.57 -0.75 0.32
outer loop
vertex 14.88 13.68 75.55
vertex 33.99 -1.69 73.49
vertex 34.48 -0.85 76.33
endloop
endfacet
facet normal -0.56 -0.75 0.35
outer loop
vertex 13.13 13.94 73.31
vertex 33.99 -1.69 73.49
vertex 14.88 13.68 75.55
endloop
endfacet
facet normal -0.59 -0.78 0.23
outer loop
vertex -10.31 32.9 76.33
vertex 9.07 18.02 75.5
vertex 8.92 18.69 77.4
endloop
endfacet
facet normal -0.59 -0.79 0.15
outer loop
vertex -10.31 32.9 76.33
vertex 8.92 18.69 77.4
vertex -9.94 33.2 79.3
endloop
endfacet
facet normal -0.54 -0.72 0.44
outer loop
vertex 11.42 14.74 72.52
vertex 33.99 -1.69 73.49
vertex 13.13 13.94 73.31
endloop
endfacet
facet normal -0.53 -0.7 0.48
outer loop
vertex 11.42 14.74 72.52
vertex 33.21 -2.9 70.85
vertex 33.99 -1.69 73.49
endloop
endfacet
facet normal -0.56 -0.75 0.35
outer loop
vertex -10.99 32.2 73.49
vertex 9.77 16.43 73.23
vertex 9.07 18.02 75.5
endloop
endfacet
facet normal -0.57 -0.76 0.32
outer loop
vertex -10.99 32.2 73.49
vertex 9.07 18.02 75.5
vertex -10.31 32.9 76.33
endloop
endfacet
facet normal -0.54 -0.71 0.45
outer loop
vertex -10.99 32.2 73.49
vertex 11.42 14.74 72.52
vertex 9.77 16.43 73.23
endloop
endfacet
facet normal -0.53 -0.7 0.48
outer loop
vertex -11.93 31.12 70.85
vertex 11.42 14.74 72.52
vertex -10.99 32.2 73.49
endloop
endfacet
facet normal -0.47 -0.63 0.62
outer loop
vertex -11.93 31.12 70.85
vertex 32.16 -4.44 68.5
vertex 33.21 -2.9 70.85
endloop
endfacet
facet normal -0.52 -0.69 0.5
outer loop
vertex -11.93 31.12 70.85
vertex 33.21 -2.9 70.85
vertex 11.42 14.74 72.52
endloop
endfacet
facet normal -0.4 -0.53 0.75
outer loop
vertex -13.13 29.69 68.5
vertex 30.88 -6.28 66.5
vertex 32.16 -4.44 68.5
endloop
endfacet
facet normal -0.47 -0.63 0.62
outer loop
vertex -13.13 29.69 68.5
vertex 32.16 -4.44 68.5
vertex -11.93 31.12 70.85
endloop
endfacet
facet normal -0.32 -0.42 0.85
outer loop
vertex -14.54 27.95 66.5
vertex 29.4 -8.35 64.91
vertex 30.88 -6.28 66.5
endloop
endfacet
facet normal -0.4 -0.53 0.75
outer loop
vertex -14.54 27.95 66.5
vertex 30.88 -6.28 66.5
vertex -13.13 29.69 68.5
endloop
endfacet
facet normal -0.23 -0.3 0.93
outer loop
vertex -16.13 25.95 64.91
vertex 27.76 -10.6 63.78
vertex 29.4 -8.35 64.91
endloop
endfacet
facet normal -0.32 -0.42 0.85
outer loop
vertex -16.13 25.95 64.91
vertex 29.4 -8.35 64.91
vertex -14.54 27.95 66.5
endloop
endfacet
facet normal -0.23 -0.3 0.93
outer loop
vertex -17.84 23.76 63.78
vertex 27.76 -10.6 63.78
vertex -16.13 25.95 64.91
endloop
endfacet
facet normal -0.13 -0.17 0.98
outer loop
vertex -19.39 21.73 63.2
vertex 26.01 -12.96 63.14
vertex 27.76 -10.6 63.78
endloop
endfacet
facet normal -0.13 -0.18 0.98
outer loop
vertex -19.39 21.73 63.2
vertex 27.76 -10.6 63.78
vertex -17.84 23.76 63.78
endloop
endfacet
facet normal -0.02 -0.03 1
outer loop
vertex -20.97 19.65 63
vertex 24.21 -15.36 63.02
vertex 26.01 -12.96 63.14
endloop
endfacet
facet normal -0.05 -0.06 1
outer loop
vertex -20.97 19.65 63
vertex 26.01 -12.96 63.14
vertex -19.39 21.73 63.2
endloop
endfacet
facet normal 0.08 0.1 0.99
outer loop
vertex -22.76 17.26 63.26
vertex 22.41 -17.73 63.41
vertex 24.21 -15.36 63.02
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex -22.76 17.26 63.26
vertex 24.21 -15.36 63.02
vertex -20.97 19.65 63
endloop
endfacet
facet normal 0.18 0.24 0.96
outer loop
vertex -24.49 14.92 64.02
vertex 20.65 -20 64.3
vertex 22.41 -17.73 63.41
endloop
endfacet
facet normal 0.15 0.2 0.97
outer loop
vertex -24.49 14.92 64.02
vertex 22.41 -17.73 63.41
vertex -22.76 17.26 63.26
endloop
endfacet
facet normal 0.27 0.37 0.89
outer loop
vertex -26.09 12.71 65.27
vertex 19 -22.1 65.67
vertex 20.65 -20 64.3
endloop
endfacet
facet normal 0.25 0.33 0.91
outer loop
vertex -26.09 12.71 65.27
vertex 20.65 -20 64.3
vertex -24.49 14.92 64.02
endloop
endfacet
facet normal 0.36 0.48 0.8
outer loop
vertex -27.52 10.69 66.97
vertex 17.5 -23.97 67.47
vertex 19 -22.1 65.67
endloop
endfacet
facet normal 0.34 0.45 0.82
outer loop
vertex -27.52 10.69 66.97
vertex 19 -22.1 65.67
vertex -26.09 12.71 65.27
endloop
endfacet
facet normal 0.44 0.58 0.68
outer loop
vertex -28.75 8.93 69.06
vertex 16.19 -25.56 69.66
vertex 17.5 -23.97 67.47
endloop
endfacet
facet normal 0.42 0.56 0.72
outer loop
vertex -28.75 8.93 69.06
vertex 17.5 -23.97 67.47
vertex -27.52 10.69 66.97
endloop
endfacet
facet normal 0.5 0.67 0.55
outer loop
vertex -29.73 7.46 71.5
vertex 15.12 -26.82 72.17
vertex 16.19 -25.56 69.66
endloop
endfacet
facet normal 0.49 0.65 0.59
outer loop
vertex -29.73 7.46 71.5
vertex 16.19 -25.56 69.66
vertex -28.75 8.93 69.06
endloop
endfacet
facet normal 0.55 0.73 0.4
outer loop
vertex -30.44 6.34 74.19
vertex 14.31 -27.71 74.93
vertex 15.12 -26.82 72.17
endloop
endfacet
facet normal 0.54 0.72 0.44
outer loop
vertex -30.44 6.34 74.19
vertex 15.12 -26.82 72.17
vertex -29.73 7.46 71.5
endloop
endfacet
facet normal 0.58 0.78 0.23
outer loop
vertex -30.85 5.61 77.08
vertex 13.79 -28.2 77.85
vertex 14.31 -27.71 74.93
endloop
endfacet
facet normal 0.58 0.77 0.28
outer loop
vertex -30.85 5.61 77.08
vertex 14.31 -27.71 74.93
vertex -30.44 6.34 74.19
endloop
endfacet
facet normal 0.6 0.8 0.07
outer loop
vertex -30.95 5.27 80.06
vertex 13.57 -28.29 80.84
vertex 13.79 -28.2 77.85
endloop
endfacet
facet normal 0.6 0.79 0.11
outer loop
vertex -30.95 5.27 80.06
vertex 13.79 -28.2 77.85
vertex -30.85 5.61 77.08
endloop
endfacet
facet normal 0.6 0.79 -0.11
outer loop
vertex -30.75 5.34 83.06
vertex 13.67 -27.96 83.83
vertex 13.57 -28.29 80.84
endloop
endfacet
facet normal 0.6 0.8 -0.06
outer loop
vertex -30.75 5.34 83.06
vertex 13.57 -28.29 80.84
vertex -30.95 5.27 80.06
endloop
endfacet
facet normal 0.59 0.78 -0.23
outer loop
vertex -30.24 5.82 85.98
vertex 13.67 -27.96 83.83
vertex -30.75 5.34 83.06
endloop
endfacet
facet normal 0.58 0.77 -0.27
outer loop
vertex -30.24 5.82 85.98
vertex 14.07 -27.24 86.72
vertex 13.67 -27.96 83.83
endloop
endfacet
facet normal 0.56 0.74 -0.38
outer loop
vertex -29.57 6.55 88.36
vertex 14.07 -27.24 86.72
vertex -30.24 5.82 85.98
endloop
endfacet
facet normal 0.55 0.73 -0.41
outer loop
vertex -29.57 6.55 88.36
vertex 14.55 -26.47 88.71
vertex 14.07 -27.24 86.72
endloop
endfacet
facet normal 0.52 0.69 -0.51
outer loop
vertex -28.7 7.55 90.57
vertex 14.55 -26.47 88.71
vertex -29.57 6.55 88.36
endloop
endfacet
facet normal 0.51 0.68 -0.52
outer loop
vertex -28.7 7.55 90.57
vertex 15.18 -25.51 90.57
vertex 14.55 -26.47 88.71
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.2 43.16 79.3
vertex -1.23 43.22 79.3
vertex -2.22 42.93 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.7 42.78 79.3
vertex -0.2 43.16 79.3
vertex -2.22 42.93 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.7 42.78 79.3
vertex -2.22 42.93 79.3
vertex -3.08 42.3 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.21 33.7 79.3
vertex 0.7 42.78 79.3
vertex -3.08 42.3 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.49 33.41 79.3
vertex -0.21 33.7 79.3
vertex -3.08 42.3 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.04 33.33 79.3
vertex 0.7 42.78 79.3
vertex -0.21 33.7 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.43 32.51 79.3
vertex -3.08 42.3 79.3
vertex -9.94 33.2 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.43 32.51 79.3
vertex -1.49 33.41 79.3
vertex -3.08 42.3 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.07 32.12 79.3
vertex 0.7 42.78 79.3
vertex 1.04 33.33 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.78 31.52 79.3
vertex -2.43 32.51 79.3
vertex -9.94 33.2 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.7 30.39 79.3
vertex -2.78 31.52 79.3
vertex -9.94 33.2 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.97 29.3 79.3
vertex -2.7 30.39 79.3
vertex -9.94 33.2 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.38 25.63 79.3
vertex 0.7 42.78 79.3
vertex 2.07 32.12 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15.48 25.78 79.3
vertex 0.7 42.78 79.3
vertex 13.38 25.63 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11.47 24.76 79.3
vertex 2.07 32.12 79.3
vertex 2.19 30.84 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11.47 24.76 79.3
vertex 13.38 25.63 79.3
vertex 2.07 32.12 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17.5 25.22 79.3
vertex 0.7 42.78 79.3
vertex 15.48 25.78 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11.47 24.76 79.3
vertex 2.19 30.84 79.3
vertex 1.7 29.6 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9.96 23.3 79.3
vertex 11.47 24.76 79.3
vertex 1.7 29.6 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19.21 24 79.3
vertex 0.7 42.78 79.3
vertex 17.5 25.22 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9.04 21.41 79.3
vertex 1.7 29.6 79.3
vertex 0.49 28.78 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9.04 21.41 79.3
vertex 9.96 23.3 79.3
vertex 1.7 29.6 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8.81 19.08 79.3
vertex 9.04 21.41 79.3
vertex 0.49 28.78 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8.81 19.08 79.3
vertex 0.49 28.78 79.3
vertex -0.81 28.7 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8.81 19.08 79.3
vertex -0.81 28.7 79.3
vertex -1.97 29.3 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 40.93 12.46 79.3
vertex 20.4 22.27 79.3
vertex 20.93 20.23 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 40.93 12.46 79.3
vertex 19.21 24 79.3
vertex 20.4 22.27 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 40.93 12.46 79.3
vertex 0.7 42.78 79.3
vertex 19.21 24 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30.14 10.83 79.3
vertex 20.93 20.23 79.3
vertex 20.74 18.14 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 28.86 10.54 79.3
vertex 30.14 10.83 79.3
vertex 20.74 18.14 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30.14 10.83 79.3
vertex 40.93 12.46 79.3
vertex 20.93 20.23 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31.39 10.46 79.3
vertex 40.93 12.46 79.3
vertex 30.14 10.83 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 28.86 10.54 79.3
vertex 20.74 18.14 79.3
vertex 19.84 16.24 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27.92 9.64 79.3
vertex 28.86 10.54 79.3
vertex 19.84 16.24 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 32.42 9.25 79.3
vertex 40.93 12.46 79.3
vertex 31.39 10.46 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27.92 9.64 79.3
vertex 19.84 16.24 79.3
vertex 18.35 14.76 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27.57 8.65 79.3
vertex 27.92 9.64 79.3
vertex 18.35 14.76 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27.65 7.52 79.3
vertex 18.35 14.76 79.3
vertex 16.86 14.03 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27.65 7.52 79.3
vertex 27.57 8.65 79.3
vertex 18.35 14.76 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 41.88 9.69 79.3
vertex 41.89 10.72 79.3
vertex 41.54 11.7 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 41.88 9.69 79.3
vertex 41.54 11.7 79.3
vertex 40.93 12.46 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27.65 7.52 79.3
vertex 16.86 14.03 79.3
vertex 15.84 13.77 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 41.52 8.7 79.3
vertex 41.88 9.69 79.3
vertex 40.93 12.46 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 28.37 6.43 79.3
vertex 27.65 7.52 79.3
vertex 15.84 13.77 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 41.52 8.7 79.3
vertex 40.93 12.46 79.3
vertex 32.42 9.25 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 41.52 8.7 79.3
vertex 32.54 7.97 79.3
vertex 32.05 6.73 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 41.52 8.7 79.3
vertex 32.42 9.25 79.3
vertex 32.54 7.97 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 34.66 -0.41 79.3
vertex 41.52 8.7 79.3
vertex 32.05 6.73 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 34.66 -0.41 79.3
vertex 29.53 5.83 79.3
vertex 28.37 6.43 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 34.66 -0.41 79.3
vertex 30.84 5.92 79.3
vertex 29.53 5.83 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 34.66 -0.41 79.3
vertex 32.05 6.73 79.3
vertex 30.84 5.92 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8.81 19.08 79.3
vertex -1.97 29.3 79.3
vertex -9.94 33.2 79.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 34.66 -0.41 79.3
vertex 28.37 6.43 79.3
vertex 15.84 13.77 79.3
endloop
endfacet
facet normal 0.46 0.61 -0.64
outer loop
vertex -28.7 7.55 90.57
vertex 16.27 -23.91 92.87
vertex 15.18 -25.51 90.57
endloop
endfacet
facet normal 0.46 0.61 -0.64
outer loop
vertex -27.46 9.04 92.87
vertex 16.27 -23.91 92.87
vertex -28.7 7.55 90.57
endloop
endfacet
facet normal 0.39 0.51 -0.77
outer loop
vertex -26.02 10.83 94.8
vertex 16.27 -23.91 92.87
vertex -27.46 9.04 92.87
endloop
endfacet
facet normal 0.39 0.51 -0.77
outer loop
vertex -26.02 10.83 94.8
vertex 17.59 -22.03 94.8
vertex 16.27 -23.91 92.87
endloop
endfacet
facet normal 0.3 0.4 -0.86
outer loop
vertex -26.02 10.83 94.8
vertex 19.1 -19.92 96.32
vertex 17.59 -22.03 94.8
endloop
endfacet
facet normal 0.3 0.4 -0.86
outer loop
vertex -24.41 12.86 96.32
vertex 19.1 -19.92 96.32
vertex -26.02 10.83 94.8
endloop
endfacet
facet normal 0.12 0.16 -0.98
outer loop
vertex 0.77 0.15 97.82
vertex 22.14 -15.79 97.84
vertex 20.76 -17.65 97.36
endloop
endfacet
facet normal 0.07 0.1 -0.99
outer loop
vertex 2.48 -0.01 97.93
vertex 22.14 -15.79 97.84
vertex 0.77 0.15 97.82
endloop
endfacet
facet normal 0.21 0.28 -0.94
outer loop
vertex -22.68 15.09 97.36
vertex 19.1 -19.92 96.32
vertex -24.41 12.86 96.32
endloop
endfacet
facet normal 0.12 0.16 -0.98
outer loop
vertex -22.68 15.09 97.36
vertex 0.77 0.15 97.82
vertex 20.76 -17.65 97.36
endloop
endfacet
facet normal 0.21 0.28 -0.94
outer loop
vertex -22.68 15.09 97.36
vertex 20.76 -17.65 97.36
vertex 19.1 -19.92 96.32
endloop
endfacet
facet normal 0.12 0.15 -0.98
outer loop
vertex -22.68 15.09 97.36
vertex -0.32 1.17 97.85
vertex 0.77 0.15 97.82
endloop
endfacet
facet normal 0.04 0.05 -1
outer loop
vertex 2.48 -0.01 97.93
vertex 23.55 -13.9 98
vertex 22.14 -15.79 97.84
endloop
endfacet
facet normal 0.03 0.03 -1
outer loop
vertex 4.06 1.12 98.01
vertex 23.55 -13.9 98
vertex 2.48 -0.01 97.93
endloop
endfacet
facet normal 0.11 0.15 -0.98
outer loop
vertex -20.89 17.43 97.91
vertex -0.32 1.17 97.85
vertex -22.68 15.09 97.36
endloop
endfacet
facet normal 0.02 0.03 -1
outer loop
vertex -20.89 17.43 97.91
vertex -0.17 4 98
vertex -0.68 2.48 97.94
endloop
endfacet
facet normal 0.07 0.09 -0.99
outer loop
vertex -20.89 17.43 97.91
vertex -0.68 2.48 97.94
vertex -0.32 1.17 97.85
endloop
endfacet
facet normal -0.05 -0.07 -1
outer loop
vertex 4.33 3.05 97.89
vertex 25.36 -11.52 97.74
vertex 23.55 -13.9 98
endloop
endfacet
facet normal -0.04 -0.06 -1
outer loop
vertex 4.33 3.05 97.89
vertex 23.55 -13.9 98
vertex 4.06 1.12 98.01
endloop
endfacet
facet normal -0.08 -0.11 -0.99
outer loop
vertex 3.21 4.64 97.81
vertex 25.36 -11.52 97.74
vertex 4.33 3.05 97.89
endloop
endfacet
facet normal -0.15 -0.2 -0.97
outer loop
vertex 27.13 -9.22 96.98
vertex 25.36 -11.52 97.74
vertex 3.21 4.64 97.81
endloop
endfacet
facet normal 0.01 0.01 -1
outer loop
vertex -19.08 19.83 97.95
vertex -0.17 4 98
vertex -20.89 17.43 97.91
endloop
endfacet
facet normal -0.03 -0.03 -1
outer loop
vertex -19.08 19.83 97.95
vertex 1.28 4.93 97.93
vertex -0.17 4 98
endloop
endfacet
facet normal -0.08 -0.1 -0.99
outer loop
vertex -19.08 19.83 97.95
vertex 3.21 4.64 97.81
vertex 1.28 4.93 97.93
endloop
endfacet
facet normal -0.09 -0.13 -0.99
outer loop
vertex -17.31 22.21 97.48
vertex 3.21 4.64 97.81
vertex -19.08 19.83 97.95
endloop
endfacet
facet normal -0.14 -0.18 -0.97
outer loop
vertex -17.31 22.21 97.48
vertex 27.13 -9.22 96.98
vertex 3.21 4.64 97.81
endloop
endfacet
facet normal -0.2 -0.26 -0.95
outer loop
vertex -15.64 24.5 96.5
vertex 27.13 -9.22 96.98
vertex -17.31 22.21 97.48
endloop
endfacet
facet normal -0.25 -0.33 -0.91
outer loop
vertex -15.64 24.5 96.5
vertex 28.81 -7.07 95.73
vertex 27.13 -9.22 96.98
endloop
endfacet
facet normal -0.29 -0.38 -0.88
outer loop
vertex -14.1 26.63 95.06
vertex 28.81 -7.07 95.73
vertex -15.64 24.5 96.5
endloop
endfacet
facet normal -0.34 -0.45 -0.83
outer loop
vertex -14.1 26.63 95.06
vertex 30.36 -5.13 94.03
vertex 28.81 -7.07 95.73
endloop
endfacet
facet normal -0.38 -0.5 -0.78
outer loop
vertex -12.75 28.55 93.18
vertex 30.36 -5.13 94.03
vertex -14.1 26.63 95.06
endloop
endfacet
facet normal -0.42 -0.56 -0.72
outer loop
vertex -12.75 28.55 93.18
vertex 31.72 -3.47 91.94
vertex 30.36 -5.13 94.03
endloop
endfacet
facet normal -0.48 -0.65 -0.59
outer loop
vertex 11.25 14.88 88.45
vertex 32.86 -2.12 89.5
vertex 31.72 -3.47 91.94
endloop
endfacet
facet normal -0.45 -0.6 -0.66
outer loop
vertex -11.62 30.2 90.93
vertex 31.72 -3.47 91.94
vertex -12.75 28.55 93.18
endloop
endfacet
facet normal -0.51 -0.67 -0.54
outer loop
vertex -11.62 30.2 90.93
vertex 11.25 14.88 88.45
vertex 31.72 -3.47 91.94
endloop
endfacet
facet normal -0.54 -0.71 -0.45
outer loop
vertex 12.66 14.1 88
vertex 32.86 -2.12 89.5
vertex 11.25 14.88 88.45
endloop
endfacet
facet normal -0.54 -0.72 -0.44
outer loop
vertex 12.66 14.1 88
vertex 33.74 -1.13 86.81
vertex 32.86 -2.12 89.5
endloop
endfacet
facet normal -0.55 -0.73 -0.4
outer loop
vertex 14.3 13.7 86.46
vertex 33.74 -1.13 86.81
vertex 12.66 14.1 88
endloop
endfacet
facet normal -0.58 -0.77 -0.28
outer loop
vertex 14.3 13.7 86.46
vertex 34.33 -0.53 83.92
vertex 33.74 -1.13 86.81
endloop
endfacet
facet normal -0.56 -0.74 -0.38
outer loop
vertex -10.75 31.52 88.38
vertex 9.21 17.64 86.21
vertex 9.94 16.21 87.92
endloop
endfacet
facet normal -0.54 -0.71 -0.46
outer loop
vertex -10.75 31.52 88.38
vertex 9.94 16.21 87.92
vertex 11.25 14.88 88.45
endloop
endfacet
facet normal -0.51 -0.68 -0.53
outer loop
vertex -10.75 31.52 88.38
vertex 11.25 14.88 88.45
vertex -11.62 30.2 90.93
endloop
endfacet
facet normal -0.58 -0.77 -0.27
outer loop
vertex 15.42 13.72 83.98
vertex 34.33 -0.53 83.92
vertex 14.3 13.7 86.46
endloop
endfacet
facet normal -0.6 -0.79 -0.15
outer loop
vertex 15.42 13.72 83.98
vertex 34.52 -0.38 82.37
vertex 34.33 -0.53 83.92
endloop
endfacet
facet normal -0.6 -0.79 -0.12
outer loop
vertex 15.94 13.8 80.8
vertex 34.52 -0.38 82.37
vertex 15.42 13.72 83.98
endloop
endfacet
facet normal -0.58 -0.77 -0.27
outer loop
vertex -10.17 32.48 85.59
vertex 8.97 18.44 84.44
vertex 9.21 17.64 86.21
endloop
endfacet
facet normal -0.56 -0.74 -0.37
outer loop
vertex -10.17 32.48 85.59
vertex 9.21 17.64 86.21
vertex -10.75 31.52 88.38
endloop
endfacet
facet normal -0.6 -0.8 -0.06
outer loop
vertex 15.94 13.8 80.8
vertex 34.63 -0.34 80.8
vertex 34.52 -0.38 82.37
endloop
endfacet
facet normal -0.59 -0.79 -0.18
outer loop
vertex -9.92 32.97 83.22
vertex 8.89 18.88 82.74
vertex 8.97 18.44 84.44
endloop
endfacet
facet normal -0.59 -0.78 -0.22
outer loop
vertex -9.92 32.97 83.22
vertex 8.97 18.44 84.44
vertex -10.17 32.48 85.59
endloop
endfacet
facet normal -0.6 -0.8 -0.08
outer loop
vertex -9.87 33.2 80.8
vertex 8.79 19.15 80.8
vertex 8.89 18.88 82.74
endloop
endfacet
facet normal -0.6 -0.8 -0.09
outer loop
vertex -9.87 33.2 80.8
vertex 8.89 18.88 82.74
vertex -9.92 32.97 83.22
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.29 43.07 80.8
vertex -2.27 42.8 80.8
vertex -1.31 43.1 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.67 42.7 80.8
vertex -2.27 42.8 80.8
vertex -0.29 43.07 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.67 42.7 80.8
vertex -3.09 42.19 80.8
vertex -2.27 42.8 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.1 34.47 80.8
vertex -3.09 42.19 80.8
vertex 0.67 42.7 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.1 34.47 80.8
vertex -1.4 34.32 80.8
vertex -3.09 42.19 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.2 34.13 80.8
vertex 0.1 34.47 80.8
vertex 0.67 42.7 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.59 33.56 80.8
vertex -3.09 42.19 80.8
vertex -1.4 34.32 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.59 33.56 80.8
vertex -9.87 33.2 80.8
vertex -3.09 42.19 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.13 33.45 80.8
vertex 1.2 34.13 80.8
vertex 0.67 42.7 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.27 32.63 80.8
vertex -9.87 33.2 80.8
vertex -2.59 33.56 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.75 32.48 80.8
vertex 2.13 33.45 80.8
vertex 0.67 42.7 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.62 31.29 80.8
vertex -9.87 33.2 80.8
vertex -3.27 32.63 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.24 29.6 80.8
vertex -9.87 33.2 80.8
vertex -3.62 31.29 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.99 28.31 80.8
vertex -9.87 33.2 80.8
vertex -3.24 29.6 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.5 25.78 80.8
vertex 2.75 32.48 80.8
vertex 0.67 42.7 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.5 25.78 80.8
vertex 13.43 25.64 80.8
vertex 2.75 32.48 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.43 25.64 80.8
vertex 3.01 31.41 80.8
vertex 2.75 32.48 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11.53 24.81 80.8
vertex 3.01 31.41 80.8
vertex 13.43 25.64 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11.53 24.81 80.8
vertex 2.81 29.93 80.8
vertex 3.01 31.41 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 17.07 25.38 80.8
vertex 15.5 25.78 80.8
vertex 0.67 42.7 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.01 24.92 80.8
vertex 17.07 25.38 80.8
vertex 0.67 42.7 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10.02 23.39 80.8
vertex 1.76 28.56 80.8
vertex 2.81 29.93 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10.02 23.39 80.8
vertex 2.81 29.93 80.8
vertex 11.53 24.81 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.08 21.54 80.8
vertex 1.76 28.56 80.8
vertex 10.02 23.39 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.08 21.54 80.8
vertex 0.51 27.97 80.8
vertex 1.76 28.56 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.79 19.15 80.8
vertex 0.51 27.97 80.8
vertex 9.08 21.54 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.79 19.15 80.8
vertex -0.64 27.88 80.8
vertex 0.51 27.97 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8.79 19.15 80.8
vertex -1.99 28.31 80.8
vertex -0.64 27.88 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 28.95 11.45 80.8
vertex 20.73 18.1 80.8
vertex 20.94 20.16 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 30.45 11.6 80.8
vertex 28.95 11.45 80.8
vertex 20.94 20.16 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 30.45 11.6 80.8
vertex 20.94 20.16 80.8
vertex 20.44 22.17 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 27.75 10.69 80.8
vertex 19.83 16.23 80.8
vertex 20.73 18.1 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 27.75 10.69 80.8
vertex 20.73 18.1 80.8
vertex 28.95 11.45 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 40.86 12.41 80.8
vertex 20.44 22.17 80.8
vertex 19.3 23.91 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 40.86 12.41 80.8
vertex 31.55 11.26 80.8
vertex 30.45 11.6 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 40.86 12.41 80.8
vertex 30.45 11.6 80.8
vertex 20.44 22.17 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 32.48 10.58 80.8
vertex 31.55 11.26 80.8
vertex 40.86 12.41 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.94 9.48 80.8
vertex 19.83 16.23 80.8
vertex 27.75 10.69 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.94 9.48 80.8
vertex 18.36 14.77 80.8
vertex 19.83 16.23 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 33.1 9.61 80.8
vertex 32.48 10.58 80.8
vertex 40.86 12.41 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.77 7.77 80.8
vertex 16.91 14.04 80.8
vertex 18.36 14.77 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.77 7.77 80.8
vertex 18.36 14.77 80.8
vertex 26.94 9.48 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 33.36 8.54 80.8
vertex 33.1 9.61 80.8
vertex 40.86 12.41 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.77 7.77 80.8
vertex 15.94 13.8 80.8
vertex 16.91 14.04 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 41.77 9.61 80.8
vertex 40.86 12.41 80.8
vertex 41.49 11.59 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 41.77 9.61 80.8
vertex 41.49 11.59 80.8
vertex 41.8 10.62 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 41.41 8.65 80.8
vertex 40.86 12.41 80.8
vertex 41.77 9.61 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 27.31 6.46 80.8
vertex 15.94 13.8 80.8
vertex 26.77 7.77 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 41.41 8.65 80.8
vertex 33.15 7.06 80.8
vertex 33.36 8.54 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 41.41 8.65 80.8
vertex 33.36 8.54 80.8
vertex 40.86 12.41 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 28.36 5.44 80.8
vertex 15.94 13.8 80.8
vertex 27.31 6.46 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 34.63 -0.34 80.8
vertex 33.15 7.06 80.8
vertex 41.41 8.65 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 34.63 -0.34 80.8
vertex 28.36 5.44 80.8
vertex 29.71 5.02 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 34.63 -0.34 80.8
vertex 29.71 5.02 80.8
vertex 30.86 5.1 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 34.63 -0.34 80.8
vertex 30.86 5.1 80.8
vertex 32.11 5.69 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 34.63 -0.34 80.8
vertex 32.11 5.69 80.8
vertex 33.15 7.06 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15.94 13.8 80.8
vertex 28.36 5.44 80.8
vertex 34.63 -0.34 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 40.86 12.41 80.8
vertex 19.3 23.91 80.8
vertex 0.67 42.7 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 19.3 23.91 80.8
vertex 18.01 24.92 80.8
vertex 0.67 42.7 80.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.87 33.2 80.8
vertex -1.99 28.31 80.8
vertex 8.79 19.15 80.8
endloop
endfacet
facet normal 0.96 0.27 -0.01
outer loop
vertex 8.83 19.94 102.37
vertex 8.89 18.88 82.74
vertex 8.79 19.15 80.8
endloop
endfacet
facet normal 1 0.08 0
outer loop
vertex 8.95 18.46 102.47
vertex 8.89 18.88 82.74
vertex 8.83 19.94 102.37
endloop
endfacet
facet normal 0.98 0.18 0
outer loop
vertex 8.95 18.46 102.47
vertex 8.97 18.44 84.44
vertex 8.89 18.88 82.74
endloop
endfacet
facet normal 0.96 0.29 0
outer loop
vertex 8.95 18.46 102.47
vertex 9.21 17.64 86.21
vertex 8.97 18.44 84.44
endloop
endfacet
facet normal 0.93 0.36 0
outer loop
vertex 9.64 16.69 102.57
vertex 9.21 17.64 86.21
vertex 8.95 18.46 102.47
endloop
endfacet
facet normal 0.89 0.46 0
outer loop
vertex 9.64 16.69 102.57
vertex 9.94 16.21 87.92
vertex 9.21 17.64 86.21
endloop
endfacet
facet normal 0.77 0.63 0
outer loop
vertex 10.87 15.19 102.61
vertex 9.94 16.21 87.92
vertex 9.64 16.69 102.57
endloop
endfacet
facet normal 0.71 0.7 0
outer loop
vertex 10.87 15.19 102.61
vertex 11.25 14.88 88.45
vertex 9.94 16.21 87.92
endloop
endfacet
facet normal 0.53 0.85 0
outer loop
vertex 12.53 14.15 102.59
vertex 11.25 14.88 88.45
vertex 10.87 15.19 102.61
endloop
endfacet
facet normal 0.48 0.87 0
outer loop
vertex 12.53 14.15 102.59
vertex 12.66 14.1 88
vertex 11.25 14.88 88.45
endloop
endfacet
facet normal 0.24 0.97 0
outer loop
vertex 12.53 14.15 102.59
vertex 14.3 13.7 86.46
vertex 12.66 14.1 88
endloop
endfacet
facet normal 0.24 0.97 0
outer loop
vertex 14.41 13.69 102.52
vertex 14.3 13.7 86.46
vertex 12.53 14.15 102.59
endloop
endfacet
facet normal -0.02 1 0
outer loop
vertex 14.41 13.69 102.52
vertex 15.42 13.72 83.98
vertex 14.3 13.7 86.46
endloop
endfacet
facet normal -0.08 1 0
outer loop
vertex 16.31 13.85 102.4
vertex 15.42 13.72 83.98
vertex 14.41 13.69 102.52
endloop
endfacet
facet normal -0.15 0.99 0
outer loop
vertex 16.31 13.85 102.4
vertex 15.94 13.8 80.8
vertex 15.42 13.72 83.98
endloop
endfacet
facet normal -0.24 0.97 0
outer loop
vertex 16.31 13.85 102.4
vertex 16.91 14.04 80.8
vertex 15.94 13.8 80.8
endloop
endfacet
facet normal -0.45 0.89 0
outer loop
vertex 17.72 14.4 102.29
vertex 18.36 14.77 80.8
vertex 16.91 14.04 80.8
endloop
endfacet
facet normal -0.36 0.93 0
outer loop
vertex 17.72 14.4 102.29
vertex 16.91 14.04 80.8
vertex 16.31 13.85 102.4
endloop
endfacet
facet normal -0.56 0.83 0
outer loop
vertex 18.89 15.19 102.16
vertex 18.36 14.77 80.8
vertex 17.72 14.4 102.29
endloop
endfacet
facet normal -0.7 0.71 0
outer loop
vertex 18.89 15.19 102.16
vertex 19.83 16.23 80.8
vertex 18.36 14.77 80.8
endloop
endfacet
facet normal -0.77 0.63 0
outer loop
vertex 20.15 16.73 101.98
vertex 19.83 16.23 80.8
vertex 18.89 15.19 102.16
endloop
endfacet
facet normal -0.9 0.43 0
outer loop
vertex 20.15 16.73 101.98
vertex 20.73 18.1 80.8
vertex 19.83 16.23 80.8
endloop
endfacet
facet normal -0.94 0.35 0
outer loop
vertex 20.84 18.59 101.81
vertex 20.73 18.1 80.8
vertex 20.15 16.73 101.98
endloop
endfacet
facet normal -0.99 0.1 0
outer loop
vertex 20.84 18.59 101.81
vertex 20.94 20.16 80.8
vertex 20.73 18.1 80.8
endloop
endfacet
facet normal -1 0.02 0
outer loop
vertex 20.89 20.58 101.66
vertex 20.94 20.16 80.8
vertex 20.84 18.59 101.81
endloop
endfacet
facet normal -0.97 -0.24 0
outer loop
vertex 20.89 20.58 101.66
vertex 20.44 22.17 80.8
vertex 20.94 20.16 80.8
endloop
endfacet
facet normal -0.95 -0.3 0
outer loop
vertex 20.3 22.48 101.55
vertex 20.44 22.17 80.8
vertex 20.89 20.58 101.66
endloop
endfacet
facet normal -0.84 -0.55 0
outer loop
vertex 20.3 22.48 101.55
vertex 19.3 23.91 80.8
vertex 20.44 22.17 80.8
endloop
endfacet
facet normal -0.81 -0.59 0
outer loop
vertex 19.13 24.08 101.5
vertex 19.3 23.91 80.8
vertex 20.3 22.48 101.55
endloop
endfacet
facet normal -0.62 -0.79 0
outer loop
vertex 19.13 24.08 101.5
vertex 18.01 24.92 80.8
vertex 19.3 23.91 80.8
endloop
endfacet
facet normal -0.58 -0.82 0
outer loop
vertex 17.61 25.16 101.5
vertex 18.01 24.92 80.8
vertex 19.13 24.08 101.5
endloop
endfacet
facet normal -0.44 -0.9 0
outer loop
vertex 17.61 25.16 101.5
vertex 17.07 25.38 80.8
vertex 18.01 24.92 80.8
endloop
endfacet
facet normal -0.25 -0.97 0
outer loop
vertex 15.81 25.74 101.56
vertex 15.5 25.78 80.8
vertex 17.07 25.38 80.8
endloop
endfacet
facet normal -0.31 -0.95 0
outer loop
vertex 15.81 25.74 101.56
vertex 17.07 25.38 80.8
vertex 17.61 25.16 101.5
endloop
endfacet
facet normal 0.07 -1 0
outer loop
vertex 13.83 25.72 101.67
vertex 13.43 25.64 80.8
vertex 15.5 25.78 80.8
endloop
endfacet
facet normal 0.01 -1 0
outer loop
vertex 13.83 25.72 101.67
vertex 15.5 25.78 80.8
vertex 15.81 25.74 101.56
endloop
endfacet
facet normal 0.4 -0.92 0
outer loop
vertex 11.95 25.06 101.82
vertex 11.53 24.81 80.8
vertex 13.43 25.64 80.8
endloop
endfacet
facet normal 0.33 -0.94 0
outer loop
vertex 11.95 25.06 101.82
vertex 13.43 25.64 80.8
vertex 13.83 25.72 101.67
endloop
endfacet
facet normal 0.69 -0.73 0
outer loop
vertex 10.39 23.83 102
vertex 10.02 23.39 80.8
vertex 11.53 24.81 80.8
endloop
endfacet
facet normal 0.62 -0.79 0
outer loop
vertex 10.39 23.83 102
vertex 11.53 24.81 80.8
vertex 11.95 25.06 101.82
endloop
endfacet
facet normal 0.89 -0.45 0
outer loop
vertex 9.57 22.64 102.13
vertex 9.08 21.54 80.8
vertex 10.02 23.39 80.8
endloop
endfacet
facet normal 0.82 -0.57 0
outer loop
vertex 9.57 22.64 102.13
vertex 10.02 23.39 80.8
vertex 10.39 23.83 102
endloop
endfacet
facet normal 0.93 -0.38 0
outer loop
vertex 9 21.25 102.27
vertex 9.08 21.54 80.8
vertex 9.57 22.64 102.13
endloop
endfacet
facet normal 0.99 -0.12 0
outer loop
vertex 9 21.25 102.27
vertex 8.79 19.15 80.8
vertex 9.08 21.54 80.8
endloop
endfacet
facet normal 0.99 -0.13 0
outer loop
vertex 8.83 19.94 102.37
vertex 8.79 19.15 80.8
vertex 9 21.25 102.27
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15.23 22.96 64.3
vertex 15.69 25.76 64.3
vertex 13.59 25.68 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15.23 22.96 64.3
vertex 13.59 25.68 64.3
vertex 14.11 22.89 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14.11 22.89 64.3
vertex 13.59 25.68 64.3
vertex 11.64 24.88 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.12 22.45 64.3
vertex 14.11 22.89 64.3
vertex 11.64 24.88 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.35 22.64 64.3
vertex 15.69 25.76 64.3
vertex 15.23 22.96 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.35 22.64 64.3
vertex 17.7 25.12 64.3
vertex 15.69 25.76 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12.32 21.71 64.3
vertex 11.64 24.88 64.3
vertex 10.08 23.46 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12.32 21.71 64.3
vertex 13.12 22.45 64.3
vertex 11.64 24.88 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.35 22.64 64.3
vertex 19.37 23.83 64.3
vertex 17.7 25.12 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11.8 20.73 64.3
vertex 12.32 21.71 64.3
vertex 10.08 23.46 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11.8 20.73 64.3
vertex 10.08 23.46 64.3
vertex 9.1 21.59 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17.27 21.93 64.3
vertex 19.37 23.83 64.3
vertex 16.35 22.64 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17.27 21.93 64.3
vertex 20.5 22.05 64.3
vertex 19.37 23.83 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11.65 19.62 64.3
vertex 11.8 20.73 64.3
vertex 9.1 21.59 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11.65 19.62 64.3
vertex 9.1 21.59 64.3
vertex 8.83 19.94 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17.87 20.98 64.3
vertex 20.5 22.05 64.3
vertex 17.27 21.93 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20.95 19.99 64.3
vertex 20.5 22.05 64.3
vertex 17.87 20.98 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8.97 18.34 64.3
vertex 11.65 19.62 64.3
vertex 8.83 19.94 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11.89 18.51 64.3
vertex 11.65 19.62 64.3
vertex 8.97 18.34 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.11 19.88 64.3
vertex 20.95 19.99 64.3
vertex 17.87 20.98 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20.67 17.9 64.3
vertex 18.11 19.88 64.3
vertex 17.97 18.8 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20.67 17.9 64.3
vertex 20.95 19.99 64.3
vertex 18.11 19.88 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9.79 16.44 64.3
vertex 12.51 17.53 64.3
vertex 11.89 18.51 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9.79 16.44 64.3
vertex 11.89 18.51 64.3
vertex 8.97 18.34 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20.67 17.9 64.3
vertex 17.97 18.8 64.3
vertex 17.49 17.83 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19.69 16.04 64.3
vertex 20.67 17.9 64.3
vertex 17.49 17.83 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10.84 15.24 64.3
vertex 12.51 17.53 64.3
vertex 9.79 16.44 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19.69 16.04 64.3
vertex 17.49 17.83 64.3
vertex 16.67 17.05 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12.15 14.32 64.3
vertex 13.45 16.84 64.3
vertex 12.51 17.53 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12.15 14.32 64.3
vertex 12.51 17.53 64.3
vertex 10.84 15.24 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.13 14.62 64.3
vertex 19.69 16.04 64.3
vertex 16.67 17.05 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.13 14.62 64.3
vertex 16.67 17.05 64.3
vertex 15.65 16.6 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14.14 13.72 64.3
vertex 14.51 16.53 64.3
vertex 13.45 16.84 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14.14 13.72 64.3
vertex 13.45 16.84 64.3
vertex 12.15 14.32 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.23 13.83 64.3
vertex 18.13 14.62 64.3
vertex 15.65 16.6 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.23 13.83 64.3
vertex 14.51 16.53 64.3
vertex 14.14 13.72 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.23 13.83 64.3
vertex 15.65 16.6 64.3
vertex 14.51 16.53 64.3
endloop
endfacet
facet normal 0.98 0.21 0.01
outer loop
vertex 8.92 18.69 77.4
vertex 8.83 19.94 64.3
vertex 8.81 19.08 79.3
endloop
endfacet
facet normal 1 0.09 0
outer loop
vertex 8.92 18.69 77.4
vertex 8.97 18.34 64.3
vertex 8.83 19.94 64.3
endloop
endfacet
facet normal 0.97 0.22 0
outer loop
vertex 9.07 18.02 75.5
vertex 8.97 18.34 64.3
vertex 8.92 18.69 77.4
endloop
endfacet
facet normal 0.92 0.4 0
outer loop
vertex 9.77 16.43 73.23
vertex 8.97 18.34 64.3
vertex 9.07 18.02 75.5
endloop
endfacet
facet normal 0.92 0.4 0
outer loop
vertex 9.77 16.43 73.23
vertex 9.79 16.44 64.3
vertex 8.97 18.34 64.3
endloop
endfacet
facet normal 0.75 0.66 0
outer loop
vertex 9.77 16.43 73.23
vertex 10.84 15.24 64.3
vertex 9.79 16.44 64.3
endloop
endfacet
facet normal 0.71 0.7 -0.01
outer loop
vertex 11.42 14.74 72.52
vertex 10.84 15.24 64.3
vertex 9.77 16.43 73.23
endloop
endfacet
facet normal 0.57 0.82 0.01
outer loop
vertex 11.42 14.74 72.52
vertex 12.15 14.32 64.3
vertex 10.84 15.24 64.3
endloop
endfacet
facet normal 0.43 0.9 -0.01
outer loop
vertex 13.13 13.94 73.31
vertex 12.15 14.32 64.3
vertex 11.42 14.74 72.52
endloop
endfacet
facet normal 0.29 0.96 0.01
outer loop
vertex 13.13 13.94 73.31
vertex 14.14 13.72 64.3
vertex 12.15 14.32 64.3
endloop
endfacet
facet normal 0.16 0.99 -0.01
outer loop
vertex 14.88 13.68 75.55
vertex 14.14 13.72 64.3
vertex 13.13 13.94 73.31
endloop
endfacet
facet normal -0.05 1 0.01
outer loop
vertex 14.88 13.68 75.55
vertex 16.23 13.83 64.3
vertex 14.14 13.72 64.3
endloop
endfacet
facet normal -0.09 1 0
outer loop
vertex 15.66 13.74 78.03
vertex 16.23 13.83 64.3
vertex 14.88 13.68 75.55
endloop
endfacet
facet normal -0.25 0.97 0.01
outer loop
vertex 16.86 14.03 79.3
vertex 15.66 13.74 78.03
vertex 15.84 13.77 79.3
endloop
endfacet
facet normal -0.38 0.92 0
outer loop
vertex 16.86 14.03 79.3
vertex 18.13 14.62 64.3
vertex 16.23 13.83 64.3
endloop
endfacet
facet normal -0.23 0.97 0
outer loop
vertex 16.86 14.03 79.3
vertex 16.23 13.83 64.3
vertex 15.66 13.74 78.03
endloop
endfacet
facet normal -0.44 0.9 0
outer loop
vertex 18.35 14.76 79.3
vertex 18.13 14.62 64.3
vertex 16.86 14.03 79.3
endloop
endfacet
facet normal -0.67 0.74 0
outer loop
vertex 18.35 14.76 79.3
vertex 19.69 16.04 64.3
vertex 18.13 14.62 64.3
endloop
endfacet
facet normal -0.7 0.71 0
outer loop
vertex 19.84 16.24 79.3
vertex 19.69 16.04 64.3
vertex 18.35 14.76 79.3
endloop
endfacet
facet normal -0.88 0.47 0
outer loop
vertex 19.84 16.24 79.3
vertex 20.67 17.9 64.3
vertex 19.69 16.04 64.3
endloop
endfacet
facet normal -0.9 0.43 0
outer loop
vertex 20.74 18.14 79.3
vertex 20.67 17.9 64.3
vertex 19.84 16.24 79.3
endloop
endfacet
facet normal -0.99 0.13 0
outer loop
vertex 20.74 18.14 79.3
vertex 20.95 19.99 64.3
vertex 20.67 17.9 64.3
endloop
endfacet
facet normal -1 0.09 0
outer loop
vertex 20.93 20.23 79.3
vertex 20.95 19.99 64.3
vertex 20.74 18.14 79.3
endloop
endfacet
facet normal -0.98 -0.21 0
outer loop
vertex 20.93 20.23 79.3
vertex 20.5 22.05 64.3
vertex 20.95 19.99 64.3
endloop
endfacet
facet normal -0.97 -0.25 0
outer loop
vertex 20.4 22.27 79.3
vertex 20.5 22.05 64.3
vertex 20.93 20.23 79.3
endloop
endfacet
facet normal -0.84 -0.54 0
outer loop
vertex 20.4 22.27 79.3
vertex 19.37 23.83 64.3
vertex 20.5 22.05 64.3
endloop
endfacet
facet normal -0.82 -0.57 0
outer loop
vertex 19.21 24 79.3
vertex 19.37 23.83 64.3
vertex 20.4 22.27 79.3
endloop
endfacet
facet normal -0.61 -0.79 0
outer loop
vertex 19.21 24 79.3
vertex 17.7 25.12 64.3
vertex 19.37 23.83 64.3
endloop
endfacet
facet normal -0.58 -0.81 0
outer loop
vertex 17.5 25.22 79.3
vertex 17.7 25.12 64.3
vertex 19.21 24 79.3
endloop
endfacet
facet normal -0.3 -0.95 0
outer loop
vertex 17.5 25.22 79.3
vertex 15.69 25.76 64.3
vertex 17.7 25.12 64.3
endloop
endfacet
facet normal -0.27 -0.96 0
outer loop
vertex 15.48 25.78 79.3
vertex 15.69 25.76 64.3
vertex 17.5 25.22 79.3
endloop
endfacet
facet normal 0.04 -1 0
outer loop
vertex 15.48 25.78 79.3
vertex 13.59 25.68 64.3
vertex 15.69 25.76 64.3
endloop
endfacet
facet normal 0.07 -1 0
outer loop
vertex 13.38 25.63 79.3
vertex 13.59 25.68 64.3
vertex 15.48 25.78 79.3
endloop
endfacet
facet normal 0.38 -0.93 0
outer loop
vertex 13.38 25.63 79.3
vertex 11.64 24.88 64.3
vertex 13.59 25.68 64.3
endloop
endfacet
facet normal 0.41 -0.91 0
outer loop
vertex 11.47 24.76 79.3
vertex 11.64 24.88 64.3
vertex 13.38 25.63 79.3
endloop
endfacet
facet normal 0.67 -0.74 0
outer loop
vertex 11.47 24.76 79.3
vertex 10.08 23.46 64.3
vertex 11.64 24.88 64.3
endloop
endfacet
facet normal 0.7 -0.72 0
outer loop
vertex 9.96 23.3 79.3
vertex 10.08 23.46 64.3
vertex 11.47 24.76 79.3
endloop
endfacet
facet normal 0.89 -0.46 0
outer loop
vertex 9.96 23.3 79.3
vertex 9.1 21.59 64.3
vertex 10.08 23.46 64.3
endloop
endfacet
facet normal 0.9 -0.44 0
outer loop
vertex 9.04 21.41 79.3
vertex 9.1 21.59 64.3
vertex 9.96 23.3 79.3
endloop
endfacet
facet normal 0.99 -0.16 0
outer loop
vertex 9.04 21.41 79.3
vertex 8.83 19.94 64.3
vertex 9.1 21.59 64.3
endloop
endfacet
facet normal 1 -0.1 0
outer loop
vertex 8.81 19.08 79.3
vertex 8.83 19.94 64.3
vertex 9.04 21.41 79.3
endloop
endfacet
facet normal 0.68 -0.73 -0.04
outer loop
vertex 12.74 23.05 47.5
vertex 13.12 22.45 64.3
vertex 12.32 21.71 64.3
endloop
endfacet
facet normal 0.41 -0.91 -0.04
outer loop
vertex 14 23.58 47.5
vertex 14.11 22.89 64.3
vertex 13.12 22.45 64.3
endloop
endfacet
facet normal 0.39 -0.92 -0.04
outer loop
vertex 14 23.58 47.5
vertex 13.12 22.45 64.3
vertex 12.74 23.05 47.5
endloop
endfacet
facet normal 0.06 -1 -0.04
outer loop
vertex 15.33 23.66 47.5
vertex 15.23 22.96 64.3
vertex 14.11 22.89 64.3
endloop
endfacet
facet normal 0.06 -1 -0.04
outer loop
vertex 15.33 23.66 47.5
vertex 14.11 22.89 64.3
vertex 14 23.58 47.5
endloop
endfacet
facet normal 0.69 -0.73 -0.04
outer loop
vertex 12.74 23.05 47.5
vertex 12.32 21.71 64.3
vertex 11.7 22.07 47.5
endloop
endfacet
facet normal -0.29 -0.96 -0.04
outer loop
vertex 16.64 23.27 47.5
vertex 15.23 22.96 64.3
vertex 15.33 23.66 47.5
endloop
endfacet
facet normal -0.27 -0.96 -0.04
outer loop
vertex 16.64 23.27 47.5
vertex 16.35 22.64 64.3
vertex 15.23 22.96 64.3
endloop
endfacet
facet normal -0.59 -0.8 -0.04
outer loop
vertex 17.74 22.46 47.5
vertex 16.35 22.64 64.3
vertex 16.64 23.27 47.5
endloop
endfacet
facet normal -0.61 -0.79 -0.04
outer loop
vertex 17.74 22.46 47.5
vertex 17.27 21.93 64.3
vertex 16.35 22.64 64.3
endloop
endfacet
facet normal -0.84 -0.53 -0.04
outer loop
vertex 17.87 20.98 64.3
vertex 17.27 21.93 64.3
vertex 17.74 22.46 47.5
endloop
endfacet
facet normal -0.98 -0.21 -0.04
outer loop
vertex 18.81 19.95 47.5
vertex 18.11 19.88 64.3
vertex 17.87 20.98 64.3
endloop
endfacet
facet normal -0.99 0.13 -0.04
outer loop
vertex 18.65 18.59 47.5
vertex 17.97 18.8 64.3
vertex 18.11 19.88 64.3
endloop
endfacet
facet normal -0.99 0.12 -0.04
outer loop
vertex 18.65 18.59 47.5
vertex 18.11 19.88 64.3
vertex 18.81 19.95 47.5
endloop
endfacet
facet normal -0.83 -0.55 -0.04
outer loop
vertex 18.52 21.28 47.5
vertex 17.87 20.98 64.3
vertex 17.74 22.46 47.5
endloop
endfacet
facet normal -0.9 0.44 -0.04
outer loop
vertex 18.01 17.34 47.5
vertex 17.49 17.83 64.3
vertex 17.97 18.8 64.3
endloop
endfacet
facet normal -0.89 0.46 -0.04
outer loop
vertex 18.01 17.34 47.5
vertex 17.97 18.8 64.3
vertex 18.65 18.59 47.5
endloop
endfacet
facet normal -0.69 0.72 -0.04
outer loop
vertex 18.01 17.34 47.5
vertex 16.67 17.05 64.3
vertex 17.49 17.83 64.3
endloop
endfacet
facet normal -0.98 -0.21 -0.04
outer loop
vertex 18.81 19.95 47.5
vertex 17.87 20.98 64.3
vertex 18.52 21.28 47.5
endloop
endfacet
facet normal -0.06 1 -0.04
outer loop
vertex 15.73 15.9 47.5
vertex 14.51 16.53 64.3
vertex 15.65 16.6 64.3
endloop
endfacet
facet normal -0.4 0.91 -0.04
outer loop
vertex 15.73 15.9 47.5
vertex 15.65 16.6 64.3
vertex 16.67 17.05 64.3
endloop
endfacet
facet normal -0.67 0.74 -0.04
outer loop
vertex 16.99 16.41 47.5
vertex 16.67 17.05 64.3
vertex 18.01 17.34 47.5
endloop
endfacet
facet normal -0.37 0.93 -0.04
outer loop
vertex 16.99 16.41 47.5
vertex 15.73 15.9 47.5
vertex 16.67 17.05 64.3
endloop
endfacet
facet normal 0.28 0.96 -0.04
outer loop
vertex 13.06 16.25 47.5
vertex 13.45 16.84 64.3
vertex 14.51 16.53 64.3
endloop
endfacet
facet normal 0.61 0.79 -0.04
outer loop
vertex 12 17.06 47.5
vertex 13.45 16.84 64.3
vertex 13.06 16.25 47.5
endloop
endfacet
facet normal 0.59 0.81 -0.04
outer loop
vertex 12 17.06 47.5
vertex 12.51 17.53 64.3
vertex 13.45 16.84 64.3
endloop
endfacet
facet normal -0.05 1 -0.04
outer loop
vertex 14.35 15.83 47.5
vertex 14.51 16.53 64.3
vertex 15.73 15.9 47.5
endloop
endfacet
facet normal 0.84 0.53 -0.04
outer loop
vertex 11.89 18.51 64.3
vertex 12.51 17.53 64.3
vertex 12 17.06 47.5
endloop
endfacet
facet normal 0.31 0.95 -0.04
outer loop
vertex 13.06 16.25 47.5
vertex 14.51 16.53 64.3
vertex 14.35 15.83 47.5
endloop
endfacet
facet normal 0.98 0.21 -0.04
outer loop
vertex 10.95 19.5 47.5
vertex 11.65 19.62 64.3
vertex 11.89 18.51 64.3
endloop
endfacet
facet normal 0.99 -0.13 -0.04
outer loop
vertex 10.95 19.5 47.5
vertex 11.8 20.73 64.3
vertex 11.65 19.62 64.3
endloop
endfacet
facet normal 0.99 -0.11 -0.04
outer loop
vertex 11.1 20.86 47.5
vertex 11.8 20.73 64.3
vertex 10.95 19.5 47.5
endloop
endfacet
facet normal 0.88 -0.47 -0.04
outer loop
vertex 11.1 20.86 47.5
vertex 12.32 21.71 64.3
vertex 11.8 20.73 64.3
endloop
endfacet
facet normal 0.97 0.23 -0.04
outer loop
vertex 11.27 18.15 47.5
vertex 10.95 19.5 47.5
vertex 11.89 18.51 64.3
endloop
endfacet
facet normal 0.83 0.56 -0.04
outer loop
vertex 11.27 18.15 47.5
vertex 11.89 18.51 64.3
vertex 12 17.06 47.5
endloop
endfacet
facet normal 0.9 -0.44 -0.04
outer loop
vertex 11.1 20.86 47.5
vertex 11.7 22.07 47.5
vertex 12.32 21.71 64.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30.45 11.59 96.8
vertex 31.55 13.36 96.8
vertex 29.73 13.57 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30.45 11.59 96.8
vertex 29.73 13.57 96.8
vertex 29.3 11.54 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 29.3 11.54 96.8
vertex 29.73 13.57 96.8
vertex 27.95 13.14 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 28 10.92 96.8
vertex 29.3 11.54 96.8
vertex 27.95 13.14 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31.55 11.27 96.8
vertex 31.55 13.36 96.8
vertex 30.45 11.59 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31.55 11.27 96.8
vertex 33.19 12.55 96.8
vertex 31.55 13.36 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 28 10.92 96.8
vertex 27.95 13.14 96.8
vertex 26.43 12.13 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 32.72 10.31 96.8
vertex 33.19 12.55 96.8
vertex 31.55 11.27 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 32.72 10.31 96.8
vertex 34.45 11.22 96.8
vertex 33.19 12.55 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27.12 9.85 96.8
vertex 28 10.92 96.8
vertex 26.43 12.13 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27.12 9.85 96.8
vertex 26.43 12.13 96.8
vertex 25.13 10.27 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26.76 8.71 96.8
vertex 27.12 9.85 96.8
vertex 25.13 10.27 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 35.18 9.54 96.8
vertex 34.45 11.22 96.8
vertex 32.72 10.31 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 33.29 9.01 96.8
vertex 35.18 9.54 96.8
vertex 32.72 10.31 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26.76 8.71 96.8
vertex 25.13 10.27 96.8
vertex 24.81 7.54 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26.9 7.27 96.8
vertex 26.76 8.71 96.8
vertex 24.81 7.54 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 35.29 7.71 96.8
vertex 35.18 9.54 96.8
vertex 33.29 9.01 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 35.29 7.71 96.8
vertex 33.29 9.01 96.8
vertex 33.34 7.91 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25.66 5.41 96.8
vertex 26.9 7.27 96.8
vertex 24.81 7.54 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 34.55 5.49 96.8
vertex 35.29 7.71 96.8
vertex 33.34 7.91 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 34.55 5.49 96.8
vertex 33.34 7.91 96.8
vertex 33.03 6.86 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25.66 5.41 96.8
vertex 27.6 6.08 96.8
vertex 26.9 7.27 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26.89 4.09 96.8
vertex 27.6 6.08 96.8
vertex 25.66 5.41 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 34.55 5.49 96.8
vertex 33.03 6.86 96.8
vertex 32.32 5.89 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26.89 4.09 96.8
vertex 28.81 5.21 96.8
vertex 27.6 6.08 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 32.89 3.87 96.8
vertex 32.32 5.89 96.8
vertex 31.35 5.27 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 32.89 3.87 96.8
vertex 34.55 5.49 96.8
vertex 32.32 5.89 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 28.5 3.27 96.8
vertex 28.81 5.21 96.8
vertex 26.89 4.09 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30.74 3.05 96.8
vertex 32.89 3.87 96.8
vertex 31.35 5.27 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30.74 3.05 96.8
vertex 31.35 5.27 96.8
vertex 30.29 5.01 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30.74 3.05 96.8
vertex 30.29 5.01 96.8
vertex 28.81 5.21 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30.74 3.05 96.8
vertex 28.81 5.21 96.8
vertex 28.5 3.27 96.8
endloop
endfacet
facet normal 1 0.06 -0.01
outer loop
vertex 24.89 7.3 102.41
vertex 24.81 7.54 96.8
vertex 24.81 8.71 102.31
endloop
endfacet
facet normal 0.93 0.37 0.01
outer loop
vertex 25.48 5.7 102.5
vertex 25.66 5.41 96.8
vertex 24.81 7.54 96.8
endloop
endfacet
facet normal 0.94 0.35 0
outer loop
vertex 25.48 5.7 102.5
vertex 24.81 7.54 96.8
vertex 24.89 7.3 102.41
endloop
endfacet
facet normal 0.73 0.68 0.01
outer loop
vertex 26.56 4.37 102.53
vertex 26.89 4.09 96.8
vertex 25.66 5.41 96.8
endloop
endfacet
facet normal 0.78 0.63 -0.01
outer loop
vertex 26.56 4.37 102.53
vertex 25.66 5.41 96.8
vertex 25.48 5.7 102.5
endloop
endfacet
facet normal 0.53 0.85 -0.01
outer loop
vertex 28.02 3.45 102.52
vertex 26.89 4.09 96.8
vertex 26.56 4.37 102.53
endloop
endfacet
facet normal 0.45 0.89 0.01
outer loop
vertex 28.02 3.45 102.52
vertex 28.5 3.27 96.8
vertex 26.89 4.09 96.8
endloop
endfacet
facet normal 0.1 1 0.02
outer loop
vertex 29.72 3.05 102.46
vertex 30.74 3.05 96.8
vertex 28.5 3.27 96.8
endloop
endfacet
facet normal 0.23 0.97 -0.01
outer loop
vertex 29.72 3.05 102.46
vertex 28.5 3.27 96.8
vertex 28.02 3.45 102.52
endloop
endfacet
facet normal -0.12 0.99 -0.02
outer loop
vertex 31.68 3.28 102.33
vertex 30.74 3.05 96.8
vertex 29.72 3.05 102.46
endloop
endfacet
facet normal -0.36 0.93 0.02
outer loop
vertex 31.68 3.28 102.33
vertex 32.89 3.87 96.8
vertex 30.74 3.05 96.8
endloop
endfacet
facet normal -0.52 0.85 -0.02
outer loop
vertex 33.83 4.59 102.11
vertex 32.89 3.87 96.8
vertex 31.68 3.28 102.33
endloop
endfacet
facet normal -0.7 0.72 0.03
outer loop
vertex 33.83 4.59 102.11
vertex 34.55 5.49 96.8
vertex 32.89 3.87 96.8
endloop
endfacet
facet normal -0.85 0.52 -0.03
outer loop
vertex 35.01 6.52 101.91
vertex 34.55 5.49 96.8
vertex 33.83 4.59 102.11
endloop
endfacet
facet normal -0.95 0.32 0.02
outer loop
vertex 35.01 6.52 101.91
vertex 35.29 7.71 96.8
vertex 34.55 5.49 96.8
endloop
endfacet
facet normal -0.99 0.17 -0.01
outer loop
vertex 35.32 8.29 101.76
vertex 35.29 7.71 96.8
vertex 35.01 6.52 101.91
endloop
endfacet
facet normal -1 -0.06 0.01
outer loop
vertex 35.32 8.29 101.76
vertex 35.18 9.54 96.8
vertex 35.29 7.71 96.8
endloop
endfacet
facet normal -0.99 -0.17 -0.02
outer loop
vertex 35.01 10.09 101.65
vertex 35.18 9.54 96.8
vertex 35.32 8.29 101.76
endloop
endfacet
facet normal -0.92 -0.4 0.01
outer loop
vertex 35.01 10.09 101.65
vertex 34.45 11.22 96.8
vertex 35.18 9.54 96.8
endloop
endfacet
facet normal -0.87 -0.49 -0.01
outer loop
vertex 34.11 11.68 101.58
vertex 34.45 11.22 96.8
vertex 35.01 10.09 101.65
endloop
endfacet
facet normal -0.73 -0.69 0.01
outer loop
vertex 34.11 11.68 101.58
vertex 33.19 12.55 96.8
vertex 34.45 11.22 96.8
endloop
endfacet
facet normal -0.64 -0.76 -0.02
outer loop
vertex 32.71 12.86 101.57
vertex 33.19 12.55 96.8
vertex 34.11 11.68 101.58
endloop
endfacet
facet normal -0.44 -0.9 0.01
outer loop
vertex 32.71 12.86 101.57
vertex 31.55 13.36 96.8
vertex 33.19 12.55 96.8
endloop
endfacet
facet normal -0.35 -0.94 -0.01
outer loop
vertex 31 13.49 101.62
vertex 31.55 13.36 96.8
vertex 32.71 12.86 101.57
endloop
endfacet
facet normal -0.11 -0.99 0.01
outer loop
vertex 31 13.49 101.62
vertex 29.73 13.57 96.8
vertex 31.55 13.36 96.8
endloop
endfacet
facet normal -0.01 -1 -0.01
outer loop
vertex 29.17 13.5 101.72
vertex 29.73 13.57 96.8
vertex 31 13.49 101.62
endloop
endfacet
facet normal 0.23 -0.97 0.01
outer loop
vertex 29.17 13.5 101.72
vertex 27.95 13.14 96.8
vertex 29.73 13.57 96.8
endloop
endfacet
facet normal 0.33 -0.94 -0.01
outer loop
vertex 27.45 12.89 101.86
vertex 27.95 13.14 96.8
vertex 29.17 13.5 101.72
endloop
endfacet
facet normal 0.55 -0.83 0.01
outer loop
vertex 27.45 12.89 101.86
vertex 26.43 12.13 96.8
vertex 27.95 13.14 96.8
endloop
endfacet
facet normal 0.64 -0.77 -0.01
outer loop
vertex 26.04 11.72 102.02
vertex 26.43 12.13 96.8
vertex 27.45 12.89 101.86
endloop
endfacet
facet normal 0.82 -0.57 0.02
outer loop
vertex 26.04 11.72 102.02
vertex 25.13 10.27 96.8
vertex 26.43 12.13 96.8
endloop
endfacet
facet normal 0.86 -0.51 -0.01
outer loop
vertex 25.16 10.23 102.18
vertex 25.13 10.27 96.8
vertex 26.04 11.72 102.02
endloop
endfacet
facet normal 0.97 -0.22 -0.01
outer loop
vertex 24.81 8.71 102.31
vertex 25.13 10.27 96.8
vertex 25.16 10.23 102.18
endloop
endfacet
facet normal 0.99 -0.12 0.02
outer loop
vertex 24.81 8.71 102.31
vertex 24.81 7.54 96.8
vertex 25.13 10.27 96.8
endloop
endfacet
facet normal 1 0.1 -0.01
outer loop
vertex 26.9 7.27 96.8
vertex 26.77 7.77 80.8
vertex 26.76 8.71 96.8
endloop
endfacet
facet normal 0.92 0.38 0
outer loop
vertex 26.9 7.27 96.8
vertex 27.31 6.46 80.8
vertex 26.77 7.77 80.8
endloop
endfacet
facet normal 0.86 0.51 0
outer loop
vertex 27.6 6.08 96.8
vertex 27.31 6.46 80.8
vertex 26.9 7.27 96.8
endloop
endfacet
facet normal 0.7 0.72 0
outer loop
vertex 27.6 6.08 96.8
vertex 28.36 5.44 80.8
vertex 27.31 6.46 80.8
endloop
endfacet
facet normal 0.58 0.81 0
outer loop
vertex 28.81 5.21 96.8
vertex 28.36 5.44 80.8
vertex 27.6 6.08 96.8
endloop
endfacet
facet normal 0.3 0.95 0.01
outer loop
vertex 28.81 5.21 96.8
vertex 29.71 5.02 80.8
vertex 28.36 5.44 80.8
endloop
endfacet
facet normal 0.13 0.99 0
outer loop
vertex 30.29 5.01 96.8
vertex 29.71 5.02 80.8
vertex 28.81 5.21 96.8
endloop
endfacet
facet normal -0.07 1 0
outer loop
vertex 30.29 5.01 96.8
vertex 30.86 5.1 80.8
vertex 29.71 5.02 80.8
endloop
endfacet
facet normal -0.24 0.97 0
outer loop
vertex 31.35 5.27 96.8
vertex 30.86 5.1 80.8
vertex 30.29 5.01 96.8
endloop
endfacet
facet normal -0.43 0.9 0
outer loop
vertex 31.35 5.27 96.8
vertex 32.11 5.69 80.8
vertex 30.86 5.1 80.8
endloop
endfacet
facet normal -0.54 0.84 0
outer loop
vertex 32.32 5.89 96.8
vertex 32.11 5.69 80.8
vertex 31.35 5.27 96.8
endloop
endfacet
facet normal -0.8 0.6 0
outer loop
vertex 32.32 5.89 96.8
vertex 33.15 7.06 80.8
vertex 32.11 5.69 80.8
endloop
endfacet
facet normal -0.81 0.59 0
outer loop
vertex 33.03 6.86 96.8
vertex 33.15 7.06 80.8
vertex 32.32 5.89 96.8
endloop
endfacet
facet normal -0.96 0.28 0
outer loop
vertex 33.34 7.91 96.8
vertex 33.15 7.06 80.8
vertex 33.03 6.86 96.8
endloop
endfacet
facet normal -0.99 0.14 0
outer loop
vertex 33.34 7.91 96.8
vertex 33.36 8.54 80.8
vertex 33.15 7.06 80.8
endloop
endfacet
facet normal -1 -0.05 0
outer loop
vertex 33.29 9.01 96.8
vertex 33.36 8.54 80.8
vertex 33.34 7.91 96.8
endloop
endfacet
facet normal -0.97 -0.24 0
outer loop
vertex 33.29 9.01 96.8
vertex 33.1 9.61 80.8
vertex 33.36 8.54 80.8
endloop
endfacet
facet normal -0.84 -0.54 0
outer loop
vertex 32.72 10.31 96.8
vertex 32.48 10.58 80.8
vertex 33.1 9.61 80.8
endloop
endfacet
facet normal -0.92 -0.4 0
outer loop
vertex 32.72 10.31 96.8
vertex 33.1 9.61 80.8
vertex 33.29 9.01 96.8
endloop
endfacet
facet normal -0.59 -0.81 0
outer loop
vertex 31.55 11.27 96.8
vertex 31.55 11.26 80.8
vertex 32.48 10.58 80.8
endloop
endfacet
facet normal -0.63 -0.77 0
outer loop
vertex 31.55 11.27 96.8
vertex 32.48 10.58 80.8
vertex 32.72 10.31 96.8
endloop
endfacet
facet normal -0.3 -0.96 0
outer loop
vertex 31.55 11.27 96.8
vertex 30.45 11.6 80.8
vertex 31.55 11.26 80.8
endloop
endfacet
facet normal -0.28 -0.96 0
outer loop
vertex 30.45 11.59 96.8
vertex 30.45 11.6 80.8
vertex 31.55 11.27 96.8
endloop
endfacet
facet normal 0.1 -1 0
outer loop
vertex 29.3 11.54 96.8
vertex 28.95 11.45 80.8
vertex 30.45 11.6 80.8
endloop
endfacet
facet normal 0.04 -1 0
outer loop
vertex 29.3 11.54 96.8
vertex 30.45 11.6 80.8
vertex 30.45 11.59 96.8
endloop
endfacet
facet normal 0.43 -0.9 0
outer loop
vertex 28 10.92 96.8
vertex 28.95 11.45 80.8
vertex 29.3 11.54 96.8
endloop
endfacet
facet normal 0.54 -0.84 0
outer loop
vertex 28 10.92 96.8
vertex 27.75 10.69 80.8
vertex 28.95 11.45 80.8
endloop
endfacet
facet normal 0.77 -0.64 0
outer loop
vertex 27.12 9.85 96.8
vertex 27.75 10.69 80.8
vertex 28 10.92 96.8
endloop
endfacet
facet normal 0.83 -0.56 0
outer loop
vertex 27.12 9.85 96.8
vertex 26.94 9.48 80.8
vertex 27.75 10.69 80.8
endloop
endfacet
facet normal 0.95 -0.3 0
outer loop
vertex 26.76 8.71 96.8
vertex 26.94 9.48 80.8
vertex 27.12 9.85 96.8
endloop
endfacet
facet normal 1 -0.1 0.01
outer loop
vertex 26.76 8.71 96.8
vertex 26.77 7.77 80.8
vertex 26.94 9.48 80.8
endloop
endfacet
facet normal 1 0.07 0
outer loop
vertex 27.65 7.52 79.3
vertex 27.58 7.73 67
vertex 27.57 8.65 79.3
endloop
endfacet
facet normal 0.87 0.49 0
outer loop
vertex 27.65 7.52 79.3
vertex 28.22 6.59 67
vertex 27.58 7.73 67
endloop
endfacet
facet normal 0.83 0.55 0
outer loop
vertex 28.37 6.43 79.3
vertex 28.22 6.59 67
vertex 27.65 7.52 79.3
endloop
endfacet
facet normal 0.56 0.83 0
outer loop
vertex 28.37 6.43 79.3
vertex 29.17 5.95 67
vertex 28.22 6.59 67
endloop
endfacet
facet normal 0.46 0.89 0
outer loop
vertex 29.53 5.83 79.3
vertex 29.17 5.95 67
vertex 28.37 6.43 79.3
endloop
endfacet
facet normal 0.07 1 0.01
outer loop
vertex 29.53 5.83 79.3
vertex 30.7 5.84 67
vertex 29.17 5.95 67
endloop
endfacet
facet normal -0.07 1 -0.01
outer loop
vertex 30.84 5.92 79.3
vertex 30.7 5.84 67
vertex 29.53 5.83 79.3
endloop
endfacet
facet normal -0.55 0.84 0
outer loop
vertex 32.05 6.73 79.3
vertex 31.97 6.67 67
vertex 30.7 5.84 67
endloop
endfacet
facet normal -0.56 0.83 0
outer loop
vertex 32.05 6.73 79.3
vertex 30.7 5.84 67
vertex 30.84 5.92 79.3
endloop
endfacet
facet normal -0.91 0.4 0
outer loop
vertex 32.05 6.73 79.3
vertex 32.59 8.07 67
vertex 31.97 6.67 67
endloop
endfacet
facet normal -0.93 0.37 0
outer loop
vertex 32.54 7.97 79.3
vertex 32.59 8.07 67
vertex 32.05 6.73 79.3
endloop
endfacet
facet normal -1 -0.09 0
outer loop
vertex 32.42 9.25 79.3
vertex 32.59 8.07 67
vertex 32.54 7.97 79.3
endloop
endfacet
facet normal -0.97 -0.22 0.01
outer loop
vertex 32.42 9.25 79.3
vertex 32.25 9.55 67
vertex 32.59 8.07 67
endloop
endfacet
facet normal -0.72 -0.7 0
outer loop
vertex 31.39 10.46 79.3
vertex 31.38 10.45 67
vertex 32.25 9.55 67
endloop
endfacet
facet normal -0.76 -0.65 -0.01
outer loop
vertex 31.39 10.46 79.3
vertex 32.25 9.55 67
vertex 32.42 9.25 79.3
endloop
endfacet
facet normal -0.32 -0.95 0
outer loop
vertex 31.39 10.46 79.3
vertex 30.36 10.8 67
vertex 31.38 10.45 67
endloop
endfacet
facet normal -0.28 -0.96 0
outer loop
vertex 30.14 10.83 79.3
vertex 30.36 10.8 67
vertex 31.39 10.46 79.3
endloop
endfacet
facet normal 0.1 -1 0
outer loop
vertex 30.14 10.83 79.3
vertex 29.22 10.69 67
vertex 30.36 10.8 67
endloop
endfacet
facet normal 0.22 -0.98 -0.01
outer loop
vertex 28.86 10.54 79.3
vertex 29.22 10.69 67
vertex 30.14 10.83 79.3
endloop
endfacet
facet normal 0.57 -0.82 0.01
outer loop
vertex 28.86 10.54 79.3
vertex 28.14 9.95 67
vertex 29.22 10.69 67
endloop
endfacet
facet normal 0.69 -0.72 -0.01
outer loop
vertex 27.92 9.64 79.3
vertex 28.14 9.95 67
vertex 28.86 10.54 79.3
endloop
endfacet
facet normal 0.88 -0.47 0
outer loop
vertex 27.92 9.64 79.3
vertex 27.64 9 67
vertex 28.14 9.95 67
endloop
endfacet
facet normal 0.94 -0.33 0
outer loop
vertex 27.57 8.65 79.3
vertex 27.64 9 67
vertex 27.92 9.64 79.3
endloop
endfacet
facet normal 1 -0.05 0
outer loop
vertex 27.57 8.65 79.3
vertex 27.58 7.73 67
vertex 27.64 9 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24.97 18.33 48.7
vertex 32.08 13.87 48.7
vertex 30.25 14.22 48.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24.97 18.33 48.7
vertex 30.25 14.22 48.7
vertex 28.12 13.91 48.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 19.92 23.4 48.7
vertex 32.08 13.87 48.7
vertex 24.97 18.33 48.7
endloop
endfacet
facet normal 0.81 0.58 -0.07
outer loop
vertex 24.97 18.33 48.7
vertex 28.12 13.91 48.7
vertex 28.05 13.86 47.5
endloop
endfacet
facet normal 0.81 0.58 -0.07
outer loop
vertex 24.97 18.33 48.7
vertex 28.05 13.86 47.5
vertex 24.71 18.55 47.5
endloop
endfacet
facet normal 0.72 0.7 -0.03
outer loop
vertex 24.97 18.33 48.7
vertex 24.71 18.55 47.5
vertex 20.69 22.67 47.5
endloop
endfacet
facet normal 0.71 0.71 0.03
outer loop
vertex 19.92 23.4 48.7
vertex 24.97 18.33 48.7
vertex 20.69 22.67 47.5
endloop
endfacet
facet normal 0.6 0.79 -0.1
outer loop
vertex 19.92 23.4 48.7
vertex 20.69 22.67 47.5
vertex 16.1 26.14 47.5
endloop
endfacet
facet normal 0.57 0.82 0.05
outer loop
vertex 15.18 26.71 48.7
vertex 19.92 23.4 48.7
vertex 16.1 26.14 47.5
endloop
endfacet
facet normal 0.47 0.88 -0.03
outer loop
vertex 10.74 29.05 48.7
vertex 16.1 26.14 47.5
vertex 11.02 28.86 47.5
endloop
endfacet
facet normal 0.47 0.88 -0.06
outer loop
vertex 10.74 29.05 48.7
vertex 15.18 26.71 48.7
vertex 16.1 26.14 47.5
endloop
endfacet
facet normal 0.33 0.94 -0.07
outer loop
vertex 10.74 29.05 48.7
vertex 11.02 28.86 47.5
vertex 5.59 30.78 47.5
endloop
endfacet
facet normal 0.33 0.94 -0.07
outer loop
vertex 5.62 30.86 48.7
vertex 10.74 29.05 48.7
vertex 5.59 30.78 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 30.36 10.8 67
vertex 28.74 14.08 67
vertex 30.75 14.19 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 30.36 10.8 67
vertex 29.22 10.69 67
vertex 28.74 14.08 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 29.22 10.69 67
vertex 26.87 13.3 67
vertex 28.74 14.08 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 31.38 10.45 67
vertex 30.36 10.8 67
vertex 30.75 14.19 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 31.38 10.45 67
vertex 30.75 14.19 67
vertex 32.69 13.61 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 28.14 9.95 67
vertex 26.87 13.3 67
vertex 29.22 10.69 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 28.14 9.95 67
vertex 25.36 11.92 67
vertex 26.87 13.3 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 31.38 10.45 67
vertex 32.69 13.61 67
vertex 34.37 12.37 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 32.25 9.55 67
vertex 31.38 10.45 67
vertex 34.37 12.37 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 27.64 9 67
vertex 25.36 11.92 67
vertex 28.14 9.95 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 27.64 9 67
vertex 24.41 10.1 67
vertex 25.36 11.92 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 32.25 9.55 67
vertex 34.37 12.37 67
vertex 35.52 10.59 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 27.58 7.73 67
vertex 24.16 8.5 67
vertex 24.41 10.1 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 27.58 7.73 67
vertex 24.41 10.1 67
vertex 27.64 9 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 32.59 8.07 67
vertex 35.52 10.59 67
vertex 35.97 8.6 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 32.59 8.07 67
vertex 32.25 9.55 67
vertex 35.52 10.59 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24.21 7.47 67
vertex 24.16 8.5 67
vertex 27.58 7.73 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24.64 5.92 67
vertex 24.21 7.47 67
vertex 27.58 7.73 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 35.72 6.57 67
vertex 32.59 8.07 67
vertex 35.97 8.6 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 35.72 6.57 67
vertex 31.97 6.67 67
vertex 32.59 8.07 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25.78 4.22 67
vertex 27.58 7.73 67
vertex 28.22 6.59 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25.78 4.22 67
vertex 24.64 5.92 67
vertex 27.58 7.73 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 34.79 4.75 67
vertex 31.97 6.67 67
vertex 35.72 6.57 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25.78 4.22 67
vertex 28.22 6.59 67
vertex 29.17 5.95 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 27.42 3 67
vertex 25.78 4.22 67
vertex 29.17 5.95 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 33.3 3.36 67
vertex 31.97 6.67 67
vertex 34.79 4.75 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 33.3 3.36 67
vertex 30.7 5.84 67
vertex 31.97 6.67 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 29.38 2.43 67
vertex 27.42 3 67
vertex 29.17 5.95 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 31.42 2.55 67
vertex 30.7 5.84 67
vertex 33.3 3.36 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 29.38 2.43 67
vertex 29.17 5.95 67
vertex 30.7 5.84 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 31.42 2.55 67
vertex 29.38 2.43 67
vertex 30.7 5.84 67
endloop
endfacet
facet normal 0.98 0.19 0
outer loop
vertex 24.21 7.47 67
vertex 24.43 6.54 47.5
vertex 24.15 8.01 47.5
endloop
endfacet
facet normal 1 0.05 0
outer loop
vertex 24.21 7.47 67
vertex 24.15 8.01 47.5
vertex 24.16 8.5 67
endloop
endfacet
facet normal 0.92 0.4 0
outer loop
vertex 24.64 5.92 67
vertex 24.99 5.24 47.5
vertex 24.43 6.54 47.5
endloop
endfacet
facet normal 0.96 0.27 0
outer loop
vertex 24.64 5.92 67
vertex 24.43 6.54 47.5
vertex 24.21 7.47 67
endloop
endfacet
facet normal 0.76 0.66 0
outer loop
vertex 25.78 4.22 67
vertex 26.3 3.73 47.5
vertex 24.99 5.24 47.5
endloop
endfacet
facet normal 0.83 0.56 0
outer loop
vertex 25.78 4.22 67
vertex 24.99 5.24 47.5
vertex 24.64 5.92 67
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex 27.42 3 67
vertex 26.3 3.73 47.5
vertex 25.78 4.22 67
endloop
endfacet
facet normal 0.49 0.87 0
outer loop
vertex 27.42 3 67
vertex 28.04 2.74 47.5
vertex 26.3 3.73 47.5
endloop
endfacet
facet normal 0.28 0.96 0
outer loop
vertex 29.38 2.43 67
vertex 28.04 2.74 47.5
vertex 27.42 3 67
endloop
endfacet
facet normal 0.17 0.98 0
outer loop
vertex 29.38 2.43 67
vertex 30.01 2.39 47.5
vertex 28.04 2.74 47.5
endloop
endfacet
facet normal -0.06 1 0
outer loop
vertex 31.42 2.55 67
vertex 30.01 2.39 47.5
vertex 29.38 2.43 67
endloop
endfacet
facet normal -0.17 0.99 0
outer loop
vertex 31.42 2.55 67
vertex 32.26 2.78 47.5
vertex 30.01 2.39 47.5
endloop
endfacet
facet normal -0.53 0.85 -0.01
outer loop
vertex 31.42 2.55 67
vertex 32.47 2.93 48.7
vertex 32.26 2.78 47.5
endloop
endfacet
facet normal -0.4 0.92 0
outer loop
vertex 33.3 3.36 67
vertex 32.47 2.93 48.7
vertex 31.42 2.55 67
endloop
endfacet
facet normal -0.48 0.88 0
outer loop
vertex 33.3 3.36 67
vertex 33.33 3.4 48.7
vertex 32.47 2.93 48.7
endloop
endfacet
facet normal -0.65 0.76 0
outer loop
vertex 33.3 3.36 67
vertex 34.46 4.36 48.7
vertex 33.33 3.4 48.7
endloop
endfacet
facet normal -0.68 0.73 0
outer loop
vertex 34.79 4.75 67
vertex 34.46 4.36 48.7
vertex 33.3 3.36 67
endloop
endfacet
facet normal -0.84 0.54 0
outer loop
vertex 34.79 4.75 67
vertex 35.53 6.04 48.7
vertex 34.46 4.36 48.7
endloop
endfacet
facet normal -0.89 0.46 0
outer loop
vertex 35.72 6.57 67
vertex 35.53 6.04 48.7
vertex 34.79 4.75 67
endloop
endfacet
facet normal -0.98 0.22 0
outer loop
vertex 35.72 6.57 67
vertex 35.97 7.99 48.7
vertex 35.53 6.04 48.7
endloop
endfacet
facet normal -0.99 0.12 0
outer loop
vertex 35.97 8.6 67
vertex 35.97 7.99 48.7
vertex 35.72 6.57 67
endloop
endfacet
facet normal -0.99 -0.12 0
outer loop
vertex 35.97 8.6 67
vertex 35.74 9.96 48.7
vertex 35.97 7.99 48.7
endloop
endfacet
facet normal -0.98 -0.22 0
outer loop
vertex 35.52 10.59 67
vertex 35.74 9.96 48.7
vertex 35.97 8.6 67
endloop
endfacet
facet normal -0.9 -0.44 0
outer loop
vertex 35.52 10.59 67
vertex 34.88 11.74 48.7
vertex 35.74 9.96 48.7
endloop
endfacet
facet normal -0.84 -0.54 0
outer loop
vertex 34.37 12.37 67
vertex 34.88 11.74 48.7
vertex 35.52 10.59 67
endloop
endfacet
facet normal -0.71 -0.7 0
outer loop
vertex 34.37 12.37 67
vertex 33.61 13.03 48.7
vertex 34.88 11.74 48.7
endloop
endfacet
facet normal -0.48 -0.88 0
outer loop
vertex 32.69 13.61 67
vertex 32.08 13.87 48.7
vertex 33.61 13.03 48.7
endloop
endfacet
facet normal -0.59 -0.8 0
outer loop
vertex 32.69 13.61 67
vertex 33.61 13.03 48.7
vertex 34.37 12.37 67
endloop
endfacet
facet normal -0.19 -0.98 0
outer loop
vertex 30.75 14.19 67
vertex 30.25 14.22 48.7
vertex 32.08 13.87 48.7
endloop
endfacet
facet normal -0.29 -0.96 0
outer loop
vertex 30.75 14.19 67
vertex 32.08 13.87 48.7
vertex 32.69 13.61 67
endloop
endfacet
facet normal 0.14 -0.99 0
outer loop
vertex 28.74 14.08 67
vertex 28.12 13.91 48.7
vertex 30.25 14.22 48.7
endloop
endfacet
facet normal 0.05 -1 0
outer loop
vertex 28.74 14.08 67
vertex 30.25 14.22 48.7
vertex 30.75 14.19 67
endloop
endfacet
facet normal 0.45 -0.89 0.01
outer loop
vertex 26.65 13.15 47.5
vertex 28.05 13.86 47.5
vertex 28.12 13.91 48.7
endloop
endfacet
facet normal 0.46 -0.89 0
outer loop
vertex 26.87 13.3 67
vertex 26.65 13.15 47.5
vertex 28.12 13.91 48.7
endloop
endfacet
facet normal 0.38 -0.92 0
outer loop
vertex 26.87 13.3 67
vertex 28.12 13.91 48.7
vertex 28.74 14.08 67
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 25.36 11.92 67
vertex 25.22 11.72 47.5
vertex 26.65 13.15 47.5
endloop
endfacet
facet normal 0.67 -0.74 0
outer loop
vertex 25.36 11.92 67
vertex 26.65 13.15 47.5
vertex 26.87 13.3 67
endloop
endfacet
facet normal 0.9 -0.43 0
outer loop
vertex 24.41 10.1 67
vertex 24.35 9.9 47.5
vertex 25.22 11.72 47.5
endloop
endfacet
facet normal 0.89 -0.46 0
outer loop
vertex 24.41 10.1 67
vertex 25.22 11.72 47.5
vertex 25.36 11.92 67
endloop
endfacet
facet normal 0.99 -0.11 0
outer loop
vertex 24.16 8.5 67
vertex 24.15 8.01 47.5
vertex 24.35 9.9 47.5
endloop
endfacet
facet normal 0.99 -0.15 0
outer loop
vertex 24.16 8.5 67
vertex 24.35 9.9 47.5
vertex 24.41 10.1 67
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 29.72 3.05 102.46
vertex 17.69 -16.91 104.59
vertex 31.68 3.28 102.33
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 28.02 3.45 102.52
vertex 17.69 -16.91 104.59
vertex 29.72 3.05 102.46
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 33.83 4.59 102.11
vertex 31.68 3.28 102.33
vertex 17.69 -16.91 104.59
endloop
endfacet
facet normal 0.06 0.08 1
outer loop
vertex 1.34 0 104.25
vertex 17.69 -16.91 104.59
vertex 2.65 0.03 104.17
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 4.01 1.1 104.02
vertex 2.65 0.03 104.17
vertex 17.69 -16.91 104.59
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 0.03 0.64 104.27
vertex 17.69 -16.91 104.59
vertex 1.34 0 104.25
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 26.56 4.37 102.53
vertex 17.69 -16.91 104.59
vertex 28.02 3.45 102.52
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 26.56 4.37 102.53
vertex 4.01 1.1 104.02
vertex 17.69 -16.91 104.59
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 25.48 5.7 102.5
vertex 4.38 2.79 103.88
vertex 4.01 1.1 104.02
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 25.48 5.7 102.5
vertex 4.01 1.1 104.02
vertex 26.56 4.37 102.53
endloop
endfacet
facet normal 0.05 0.08 1
outer loop
vertex 24.89 7.3 102.41
vertex 4.38 2.79 103.88
vertex 25.48 5.7 102.5
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 38.34 10.11 101.45
vertex 35.32 8.29 101.76
vertex 35.01 6.52 101.91
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 38.34 10.11 101.45
vertex 35.01 10.09 101.65
vertex 35.32 8.29 101.76
endloop
endfacet
facet normal 0.06 0.08 1
outer loop
vertex 34.11 11.68 101.58
vertex 35.01 10.09 101.65
vertex 38.34 10.11 101.45
endloop
endfacet
facet normal 0.06 0.08 0.99
outer loop
vertex 32.71 12.86 101.57
vertex 34.11 11.68 101.58
vertex 38.34 10.11 101.45
endloop
endfacet
facet normal 0.06 0.08 1
outer loop
vertex 14.41 13.69 102.52
vertex 24.89 7.3 102.41
vertex 16.31 13.85 102.4
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 14.41 13.69 102.52
vertex 4.38 2.79 103.88
vertex 24.89 7.3 102.41
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 16.31 13.85 102.4
vertex 24.89 7.3 102.41
vertex 24.81 8.71 102.31
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 17.72 14.4 102.29
vertex 16.31 13.85 102.4
vertex 24.81 8.71 102.31
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 17.72 14.4 102.29
vertex 24.81 8.71 102.31
vertex 25.16 10.23 102.18
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 12.53 14.15 102.59
vertex 4.38 2.79 103.88
vertex 14.41 13.69 102.52
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 12.53 14.15 102.59
vertex 3.58 4.32 103.81
vertex 4.38 2.79 103.88
endloop
endfacet
facet normal 0.06 0.08 1
outer loop
vertex 18.89 15.19 102.16
vertex 17.72 14.4 102.29
vertex 25.16 10.23 102.18
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 18.89 15.19 102.16
vertex 25.16 10.23 102.18
vertex 26.04 11.72 102.02
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 10.87 15.19 102.61
vertex 3.58 4.32 103.81
vertex 12.53 14.15 102.59
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 20.15 16.73 101.98
vertex 18.89 15.19 102.16
vertex 26.04 11.72 102.02
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 10.87 15.19 102.61
vertex 2 4.99 103.85
vertex 3.58 4.32 103.81
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 20.15 16.73 101.98
vertex 26.04 11.72 102.02
vertex 27.45 12.89 101.86
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 9.64 16.69 102.57
vertex 2 4.99 103.85
vertex 10.87 15.19 102.61
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex -21.12 12.34 104.59
vertex 0.03 0.64 104.27
vertex -0.68 2.31 104.19
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex -21.12 12.34 104.59
vertex -0.68 2.31 104.19
vertex -0.26 3.87 104.05
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 20.84 18.59 101.81
vertex 20.15 16.73 101.98
vertex 27.45 12.89 101.86
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 20.84 18.59 101.81
vertex 27.45 12.89 101.86
vertex 29.17 13.5 101.72
endloop
endfacet
facet normal 0.05 0.08 1
outer loop
vertex 8.95 18.46 102.47
vertex 2 4.99 103.85
vertex 9.64 16.69 102.57
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 20.89 20.58 101.66
vertex 20.84 18.59 101.81
vertex 29.17 13.5 101.72
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 20.89 20.58 101.66
vertex 29.17 13.5 101.72
vertex 31 13.49 101.62
endloop
endfacet
facet normal 0.06 0.08 1
outer loop
vertex 20.3 22.48 101.55
vertex 20.89 20.58 101.66
vertex 31 13.49 101.62
endloop
endfacet
facet normal 0.06 0.08 1
outer loop
vertex 20.3 22.48 101.55
vertex 31 13.49 101.62
vertex 32.71 12.86 101.57
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 19.13 24.08 101.5
vertex 20.3 22.48 101.55
vertex 32.71 12.86 101.57
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 1.32 26.16 102.33
vertex 8.95 18.46 102.47
vertex 8.83 19.94 102.37
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex -0.49 25.91 102.45
vertex 8.95 18.46 102.47
vertex 1.32 26.16 102.33
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 1.32 26.16 102.33
vertex 8.83 19.94 102.37
vertex 9 21.25 102.27
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex -0.49 25.91 102.45
vertex 2 4.99 103.85
vertex 8.95 18.46 102.47
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex -0.49 25.91 102.45
vertex 0.74 4.7 103.94
vertex 2 4.99 103.85
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 2.94 27.01 102.18
vertex 1.32 26.16 102.33
vertex 9 21.25 102.27
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex -2.68 26.45 102.53
vertex 0.74 4.7 103.94
vertex -0.49 25.91 102.45
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex -2.68 26.45 102.53
vertex -0.26 3.87 104.05
vertex 0.74 4.7 103.94
endloop
endfacet
facet normal 0.06 0.08 1
outer loop
vertex 2.94 27.01 102.18
vertex 9 21.25 102.27
vertex 9.57 22.64 102.13
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex -2.68 26.45 102.53
vertex -21.12 12.34 104.59
vertex -0.26 3.87 104.05
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 4.16 28.36 102.01
vertex 9.57 22.64 102.13
vertex 10.39 23.83 102
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 4.16 28.36 102.01
vertex 2.94 27.01 102.18
vertex 9.57 22.64 102.13
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex -4.39 27.86 102.52
vertex -21.12 12.34 104.59
vertex -2.68 26.45 102.53
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 4.86 30.05 101.85
vertex 10.39 23.83 102
vertex 11.95 25.06 101.82
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 4.86 30.05 101.85
vertex 4.16 28.36 102.01
vertex 10.39 23.83 102
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex -5.23 29.35 102.46
vertex -21.12 12.34 104.59
vertex -4.39 27.86 102.52
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex 4.93 31.88 101.71
vertex 4.86 30.05 101.85
vertex 11.95 25.06 101.82
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 4.93 31.88 101.71
vertex 11.95 25.06 101.82
vertex 13.83 25.72 101.67
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex -5.58 31.63 102.31
vertex -21.12 12.34 104.59
vertex -5.23 29.35 102.46
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 4.38 33.62 101.61
vertex 13.83 25.72 101.67
vertex 15.81 25.74 101.56
endloop
endfacet
facet normal 0.06 0.08 1
outer loop
vertex 4.38 33.62 101.61
vertex 4.93 31.88 101.71
vertex 13.83 25.72 101.67
endloop
endfacet
facet normal 0.06 0.08 1
outer loop
vertex 3.27 35.06 101.57
vertex 15.81 25.74 101.56
vertex 17.61 25.16 101.5
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex 3.27 35.06 101.57
vertex 4.38 33.62 101.61
vertex 15.81 25.74 101.56
endloop
endfacet
facet normal 0.06 0.08 1
outer loop
vertex -0.9 39.5 101.47
vertex 3.27 35.06 101.57
vertex 17.61 25.16 101.5
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex -0.9 39.5 101.47
vertex 1.73 36.05 101.58
vertex 3.27 35.06 101.57
endloop
endfacet
facet normal 0.05 0.07 1
outer loop
vertex -0.9 39.5 101.47
vertex -0.06 36.44 101.65
vertex 1.73 36.05 101.58
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex -0.9 39.5 101.47
vertex -2.29 36.09 101.8
vertex -0.06 36.44 101.65
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex -0.9 39.5 101.47
vertex -4.05 34.87 101.99
vertex -2.29 36.09 101.8
endloop
endfacet
facet normal 0.06 0.07 1
outer loop
vertex -4.9 33.72 102.12
vertex -21.12 12.34 104.59
vertex -5.58 31.63 102.31
endloop
endfacet
facet normal 0.06 0.08 1
outer loop
vertex -21.12 12.34 104.59
vertex 17.69 -16.91 104.59
vertex 0.03 0.64 104.27
endloop
endfacet
facet normal 0.07 0.1 0.99
outer loop
vertex 38.34 10.11 101.45
vertex -0.9 39.5 101.47
vertex 19.13 24.08 101.5
endloop
endfacet
facet normal 0.02 0.03 1
outer loop
vertex 19.13 24.08 101.5
vertex -0.9 39.5 101.47
vertex 17.61 25.16 101.5
endloop
endfacet
facet normal 0.06 0.08 1
outer loop
vertex 38.34 10.11 101.45
vertex 19.13 24.08 101.5
vertex 32.71 12.86 101.57
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.1 34.46 96.8
vertex 1.25 36.22 96.8
vertex -0.57 36.44 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.1 34.46 96.8
vertex -0.57 36.44 96.8
vertex -1.05 34.41 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.05 34.41 96.8
vertex -0.57 36.44 96.8
vertex -2.35 36.03 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.35 33.79 96.8
vertex -1.05 34.41 96.8
vertex -2.35 36.03 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.21 34.14 96.8
vertex 1.25 36.22 96.8
vertex 0.1 34.46 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.21 34.14 96.8
vertex 2.88 35.39 96.8
vertex 1.25 36.22 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.35 33.79 96.8
vertex -2.35 36.03 96.8
vertex -3.87 35.05 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.37 33.18 96.8
vertex 4.13 34.05 96.8
vertex 2.88 35.39 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.37 33.18 96.8
vertex 2.88 35.39 96.8
vertex 1.21 34.14 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.22 32.72 96.8
vertex -2.35 33.79 96.8
vertex -3.87 35.05 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.22 32.72 96.8
vertex -3.87 35.05 96.8
vertex -5.19 33.22 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.59 31.57 96.8
vertex -3.22 32.72 96.8
vertex -5.19 33.22 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.84 32.36 96.8
vertex 4.13 34.05 96.8
vertex 2.37 33.18 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.94 31.88 96.8
vertex 4.84 32.36 96.8
vertex 2.37 33.18 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.59 31.57 96.8
vertex -5.19 33.22 96.8
vertex -5.55 30.42 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.55 30.42 96.8
vertex -3.45 30.14 96.8
vertex -3.59 31.57 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.94 30.53 96.8
vertex 4.84 32.36 96.8
vertex 2.94 31.88 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.94 30.53 96.8
vertex 2.94 31.88 96.8
vertex 2.99 30.78 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.94 30.53 96.8
vertex 2.99 30.78 96.8
vertex 2.68 29.73 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.69 28.28 96.8
vertex -3.45 30.14 96.8
vertex -5.55 30.42 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.4 28.79 96.8
vertex 4.94 30.53 96.8
vertex 2.68 29.73 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.69 28.28 96.8
vertex -2.74 28.95 96.8
vertex -3.45 30.14 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.4 28.79 96.8
vertex 2.68 29.73 96.8
vertex 1.97 28.76 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.45 26.96 96.8
vertex -2.74 28.95 96.8
vertex -4.69 28.28 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.3 27.33 96.8
vertex 4.4 28.79 96.8
vertex 1.97 28.76 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.45 26.96 96.8
vertex -1.54 28.08 96.8
vertex -2.74 28.95 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.3 27.33 96.8
vertex 1.97 28.76 96.8
vertex 1.01 28.14 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.83 26.14 96.8
vertex -1.54 28.08 96.8
vertex -3.45 26.96 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.77 26.33 96.8
vertex 3.3 27.33 96.8
vertex 1.01 28.14 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.77 26.33 96.8
vertex 1.01 28.14 96.8
vertex -0.06 27.87 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.01 25.92 96.8
vertex -0.06 27.87 96.8
vertex -1.54 28.08 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.01 25.92 96.8
vertex -1.54 28.08 96.8
vertex -1.83 26.14 96.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.01 25.92 96.8
vertex 1.77 26.33 96.8
vertex -0.06 27.87 96.8
endloop
endfacet
facet normal 0.99 0.15 -0.03
outer loop
vertex -5.23 29.35 102.46
vertex -5.55 30.42 96.8
vertex -5.58 31.63 102.31
endloop
endfacet
facet normal 0.93 0.37 0.02
outer loop
vertex -5.23 29.35 102.46
vertex -4.69 28.28 96.8
vertex -5.55 30.42 96.8
endloop
endfacet
facet normal 0.87 0.49 -0.01
outer loop
vertex -4.39 27.86 102.52
vertex -4.69 28.28 96.8
vertex -5.23 29.35 102.46
endloop
endfacet
facet normal 0.73 0.68 0.01
outer loop
vertex -4.39 27.86 102.52
vertex -3.45 26.96 96.8
vertex -4.69 28.28 96.8
endloop
endfacet
facet normal 0.64 0.77 -0.02
outer loop
vertex -2.68 26.45 102.53
vertex -3.45 26.96 96.8
vertex -4.39 27.86 102.52
endloop
endfacet
facet normal 0.45 0.89 0.02
outer loop
vertex -2.68 26.45 102.53
vertex -1.83 26.14 96.8
vertex -3.45 26.96 96.8
endloop
endfacet
facet normal 0.12 0.99 0.01
outer loop
vertex -0.49 25.91 102.45
vertex -0.01 25.92 96.8
vertex -1.83 26.14 96.8
endloop
endfacet
facet normal 0.24 0.97 -0.02
outer loop
vertex -0.49 25.91 102.45
vertex -1.83 26.14 96.8
vertex -2.68 26.45 102.53
endloop
endfacet
facet normal -0.22 0.97 0.01
outer loop
vertex 1.32 26.16 102.33
vertex 1.77 26.33 96.8
vertex -0.01 25.92 96.8
endloop
endfacet
facet normal -0.14 0.99 -0.01
outer loop
vertex 1.32 26.16 102.33
vertex -0.01 25.92 96.8
vertex -0.49 25.91 102.45
endloop
endfacet
facet normal -0.55 0.84 0.01
outer loop
vertex 2.94 27.01 102.18
vertex 3.3 27.33 96.8
vertex 1.77 26.33 96.8
endloop
endfacet
facet normal -0.47 0.89 -0.01
outer loop
vertex 2.94 27.01 102.18
vertex 1.77 26.33 96.8
vertex 1.32 26.16 102.33
endloop
endfacet
facet normal -0.8 0.6 0.01
outer loop
vertex 4.16 28.36 102.01
vertex 4.4 28.79 96.8
vertex 3.3 27.33 96.8
endloop
endfacet
facet normal -0.74 0.67 -0.01
outer loop
vertex 4.16 28.36 102.01
vertex 3.3 27.33 96.8
vertex 2.94 27.01 102.18
endloop
endfacet
facet normal -0.95 0.3 0.01
outer loop
vertex 4.86 30.05 101.85
vertex 4.94 30.53 96.8
vertex 4.4 28.79 96.8
endloop
endfacet
facet normal -0.92 0.38 -0.01
outer loop
vertex 4.86 30.05 101.85
vertex 4.4 28.79 96.8
vertex 4.16 28.36 102.01
endloop
endfacet
facet normal -1 -0.05 0.01
outer loop
vertex 4.93 31.88 101.71
vertex 4.84 32.36 96.8
vertex 4.94 30.53 96.8
endloop
endfacet
facet normal -1 0.04 -0.01
outer loop
vertex 4.93 31.88 101.71
vertex 4.94 30.53 96.8
vertex 4.86 30.05 101.85
endloop
endfacet
facet normal -0.92 -0.39 0.01
outer loop
vertex 4.38 33.62 101.61
vertex 4.13 34.05 96.8
vertex 4.84 32.36 96.8
endloop
endfacet
facet normal -0.95 -0.3 -0.01
outer loop
vertex 4.38 33.62 101.61
vertex 4.84 32.36 96.8
vertex 4.93 31.88 101.71
endloop
endfacet
facet normal -0.73 -0.68 0.01
outer loop
vertex 3.27 35.06 101.57
vertex 2.88 35.39 96.8
vertex 4.13 34.05 96.8
endloop
endfacet
facet normal -0.79 -0.61 -0.01
outer loop
vertex 3.27 35.06 101.57
vertex 4.13 34.05 96.8
vertex 4.38 33.62 101.61
endloop
endfacet
facet normal -0.45 -0.89 0.01
outer loop
vertex 1.73 36.05 101.58
vertex 1.25 36.22 96.8
vertex 2.88 35.39 96.8
endloop
endfacet
facet normal -0.54 -0.84 -0.01
outer loop
vertex 1.73 36.05 101.58
vertex 2.88 35.39 96.8
vertex 3.27 35.06 101.57
endloop
endfacet
facet normal -0.12 -0.99 0.01
outer loop
vertex -0.06 36.44 101.65
vertex -0.57 36.44 96.8
vertex 1.25 36.22 96.8
endloop
endfacet
facet normal -0.21 -0.98 -0.01
outer loop
vertex -0.06 36.44 101.65
vertex 1.25 36.22 96.8
vertex 1.73 36.05 101.58
endloop
endfacet
facet normal 0.22 -0.97 0.01
outer loop
vertex -2.29 36.09 101.8
vertex -2.35 36.03 96.8
vertex -0.57 36.44 96.8
endloop
endfacet
facet normal 0.15 -0.99 -0.02
outer loop
vertex -2.29 36.09 101.8
vertex -0.57 36.44 96.8
vertex -0.06 36.44 101.65
endloop
endfacet
facet normal 0.54 -0.84 0
outer loop
vertex -2.29 36.09 101.8
vertex -3.87 35.05 96.8
vertex -2.35 36.03 96.8
endloop
endfacet
facet normal 0.57 -0.82 -0.01
outer loop
vertex -4.05 34.87 101.99
vertex -3.87 35.05 96.8
vertex -2.29 36.09 101.8
endloop
endfacet
facet normal 0.81 -0.58 0.01
outer loop
vertex -4.05 34.87 101.99
vertex -5.19 33.22 96.8
vertex -3.87 35.05 96.8
endloop
endfacet
facet normal 0.8 -0.59 0.01
outer loop
vertex -4.9 33.72 102.12
vertex -5.19 33.22 96.8
vertex -4.05 34.87 101.99
endloop
endfacet
facet normal 0.95 -0.31 -0.02
outer loop
vertex -5.58 31.63 102.31
vertex -5.19 33.22 96.8
vertex -4.9 33.72 102.12
endloop
endfacet
facet normal 0.99 -0.13 0.03
outer loop
vertex -5.58 31.63 102.31
vertex -5.55 30.42 96.8
vertex -5.19 33.22 96.8
endloop
endfacet
facet normal 0.98 0.22 0.01
outer loop
vertex -3.45 30.14 96.8
vertex -3.24 29.6 80.8
vertex -3.62 31.29 80.8
endloop
endfacet
facet normal 1 0.1 0
outer loop
vertex -3.45 30.14 96.8
vertex -3.62 31.29 80.8
vertex -3.59 31.57 96.8
endloop
endfacet
facet normal 0.86 0.51 -0.01
outer loop
vertex -2.74 28.95 96.8
vertex -3.24 29.6 80.8
vertex -3.45 30.14 96.8
endloop
endfacet
facet normal 0.72 0.7 0.01
outer loop
vertex -2.74 28.95 96.8
vertex -1.99 28.31 80.8
vertex -3.24 29.6 80.8
endloop
endfacet
facet normal 0.59 0.81 0
outer loop
vertex -1.54 28.08 96.8
vertex -1.99 28.31 80.8
vertex -2.74 28.95 96.8
endloop
endfacet
facet normal 0.3 0.95 0.01
outer loop
vertex -1.54 28.08 96.8
vertex -0.64 27.88 80.8
vertex -1.99 28.31 80.8
endloop
endfacet
facet normal 0.14 0.99 0
outer loop
vertex -0.06 27.87 96.8
vertex -0.64 27.88 80.8
vertex -1.54 28.08 96.8
endloop
endfacet
facet normal -0.08 1 0
outer loop
vertex -0.06 27.87 96.8
vertex 0.51 27.97 80.8
vertex -0.64 27.88 80.8
endloop
endfacet
facet normal -0.24 0.97 0
outer loop
vertex 1.01 28.14 96.8
vertex 0.51 27.97 80.8
vertex -0.06 27.87 96.8
endloop
endfacet
facet normal -0.43 0.9 0
outer loop
vertex 1.01 28.14 96.8
vertex 1.76 28.56 80.8
vertex 0.51 27.97 80.8
endloop
endfacet
facet normal -0.54 0.84 0
outer loop
vertex 1.97 28.76 96.8
vertex 1.76 28.56 80.8
vertex 1.01 28.14 96.8
endloop
endfacet
facet normal -0.79 0.61 0
outer loop
vertex 1.97 28.76 96.8
vertex 2.81 29.93 80.8
vertex 1.76 28.56 80.8
endloop
endfacet
facet normal -0.81 0.59 0
outer loop
vertex 2.68 29.73 96.8
vertex 2.81 29.93 80.8
vertex 1.97 28.76 96.8
endloop
endfacet
facet normal -0.96 0.28 0
outer loop
vertex 2.99 30.78 96.8
vertex 2.81 29.93 80.8
vertex 2.68 29.73 96.8
endloop
endfacet
facet normal -0.99 0.13 0
outer loop
vertex 2.99 30.78 96.8
vertex 3.01 31.41 80.8
vertex 2.81 29.93 80.8
endloop
endfacet
facet normal -1 -0.05 0
outer loop
vertex 2.94 31.88 96.8
vertex 3.01 31.41 80.8
vertex 2.99 30.78 96.8
endloop
endfacet
facet normal -0.97 -0.24 0
outer loop
vertex 2.94 31.88 96.8
vertex 2.75 32.48 80.8
vertex 3.01 31.41 80.8
endloop
endfacet
facet normal -0.84 -0.54 0
outer loop
vertex 2.37 33.18 96.8
vertex 2.13 33.45 80.8
vertex 2.75 32.48 80.8
endloop
endfacet
facet normal -0.92 -0.4 0
outer loop
vertex 2.37 33.18 96.8
vertex 2.75 32.48 80.8
vertex 2.94 31.88 96.8
endloop
endfacet
facet normal -0.59 -0.81 0
outer loop
vertex 1.21 34.14 96.8
vertex 1.2 34.13 80.8
vertex 2.13 33.45 80.8
endloop
endfacet
facet normal -0.64 -0.77 0
outer loop
vertex 1.21 34.14 96.8
vertex 2.13 33.45 80.8
vertex 2.37 33.18 96.8
endloop
endfacet
facet normal -0.3 -0.96 0
outer loop
vertex 1.21 34.14 96.8
vertex 0.1 34.47 80.8
vertex 1.2 34.13 80.8
endloop
endfacet
facet normal -0.28 -0.96 0
outer loop
vertex 0.1 34.46 96.8
vertex 0.1 34.47 80.8
vertex 1.21 34.14 96.8
endloop
endfacet
facet normal 0.1 -1 0
outer loop
vertex -1.05 34.41 96.8
vertex -1.4 34.32 80.8
vertex 0.1 34.47 80.8
endloop
endfacet
facet normal 0.04 -1 0
outer loop
vertex -1.05 34.41 96.8
vertex 0.1 34.47 80.8
vertex 0.1 34.46 96.8
endloop
endfacet
facet normal 0.43 -0.9 0
outer loop
vertex -2.35 33.79 96.8
vertex -1.4 34.32 80.8
vertex -1.05 34.41 96.8
endloop
endfacet
facet normal 0.54 -0.84 0
outer loop
vertex -2.35 33.79 96.8
vertex -2.59 33.56 80.8
vertex -1.4 34.32 80.8
endloop
endfacet
facet normal 0.78 -0.63 0
outer loop
vertex -3.22 32.72 96.8
vertex -2.59 33.56 80.8
vertex -2.35 33.79 96.8
endloop
endfacet
facet normal 0.81 -0.59 0
outer loop
vertex -3.22 32.72 96.8
vertex -3.27 32.63 80.8
vertex -2.59 33.56 80.8
endloop
endfacet
facet normal 0.95 -0.31 0
outer loop
vertex -3.59 31.57 96.8
vertex -3.27 32.63 80.8
vertex -3.22 32.72 96.8
endloop
endfacet
facet normal 0.97 -0.25 0
outer loop
vertex -3.59 31.57 96.8
vertex -3.62 31.29 80.8
vertex -3.27 32.63 80.8
endloop
endfacet
facet normal 1 0.07 0
outer loop
vertex -2.7 30.39 79.3
vertex -2.77 30.6 67
vertex -2.78 31.52 79.3
endloop
endfacet
facet normal 0.87 0.49 0
outer loop
vertex -2.7 30.39 79.3
vertex -2.13 29.46 67
vertex -2.77 30.6 67
endloop
endfacet
facet normal 0.83 0.56 0
outer loop
vertex -1.97 29.3 79.3
vertex -2.13 29.46 67
vertex -2.7 30.39 79.3
endloop
endfacet
facet normal 0.56 0.83 0
outer loop
vertex -1.97 29.3 79.3
vertex -1.18 28.82 67
vertex -2.13 29.46 67
endloop
endfacet
facet normal 0.46 0.89 -0.01
outer loop
vertex -0.81 28.7 79.3
vertex -1.18 28.82 67
vertex -1.97 29.3 79.3
endloop
endfacet
facet normal 0.07 1 0.01
outer loop
vertex -0.81 28.7 79.3
vertex 0.35 28.71 67
vertex -1.18 28.82 67
endloop
endfacet
facet normal -0.06 1 0
outer loop
vertex 0.49 28.78 79.3
vertex 0.35 28.71 67
vertex -0.81 28.7 79.3
endloop
endfacet
facet normal -0.55 0.84 0
outer loop
vertex 1.7 29.6 79.3
vertex 1.62 29.54 67
vertex 0.35 28.71 67
endloop
endfacet
facet normal -0.56 0.83 0
outer loop
vertex 1.7 29.6 79.3
vertex 0.35 28.71 67
vertex 0.49 28.78 79.3
endloop
endfacet
facet normal -0.91 0.4 0
outer loop
vertex 1.7 29.6 79.3
vertex 2.24 30.94 67
vertex 1.62 29.54 67
endloop
endfacet
facet normal -0.93 0.37 0
outer loop
vertex 2.19 30.84 79.3
vertex 2.24 30.94 67
vertex 1.7 29.6 79.3
endloop
endfacet
facet normal -1 -0.09 0
outer loop
vertex 2.07 32.12 79.3
vertex 2.24 30.94 67
vertex 2.19 30.84 79.3
endloop
endfacet
facet normal -0.98 -0.22 0.01
outer loop
vertex 2.07 32.12 79.3
vertex 1.91 32.42 67
vertex 2.24 30.94 67
endloop
endfacet
facet normal -0.72 -0.7 0
outer loop
vertex 1.04 33.33 79.3
vertex 1.04 33.32 67
vertex 1.91 32.42 67
endloop
endfacet
facet normal -0.76 -0.65 -0.01
outer loop
vertex 1.04 33.33 79.3
vertex 1.91 32.42 67
vertex 2.07 32.12 79.3
endloop
endfacet
facet normal -0.32 -0.95 0
outer loop
vertex 1.04 33.33 79.3
vertex 0.01 33.67 67
vertex 1.04 33.32 67
endloop
endfacet
facet normal -0.28 -0.96 0
outer loop
vertex -0.21 33.7 79.3
vertex 0.01 33.67 67
vertex 1.04 33.33 79.3
endloop
endfacet
facet normal 0.1 -1 0
outer loop
vertex -0.21 33.7 79.3
vertex -1.13 33.56 67
vertex 0.01 33.67 67
endloop
endfacet
facet normal 0.22 -0.98 -0.01
outer loop
vertex -1.49 33.41 79.3
vertex -1.13 33.56 67
vertex -0.21 33.7 79.3
endloop
endfacet
facet normal 0.57 -0.82 0.01
outer loop
vertex -1.49 33.41 79.3
vertex -2.21 32.82 67
vertex -1.13 33.56 67
endloop
endfacet
facet normal 0.69 -0.72 -0.01
outer loop
vertex -2.43 32.51 79.3
vertex -2.21 32.82 67
vertex -1.49 33.41 79.3
endloop
endfacet
facet normal 0.89 -0.46 0
outer loop
vertex -2.43 32.51 79.3
vertex -2.7 31.87 67
vertex -2.21 32.82 67
endloop
endfacet
facet normal 0.94 -0.33 0
outer loop
vertex -2.78 31.52 79.3
vertex -2.7 31.87 67
vertex -2.43 32.51 79.3
endloop
endfacet
facet normal 1 -0.06 0
outer loop
vertex -2.78 31.52 79.3
vertex -2.77 30.6 67
vertex -2.7 31.87 67
endloop
endfacet
facet normal 0 0.01 -1
outer loop
vertex -2.37 40.81 48.73
vertex 2.08 36.58 48.7
vertex 0.72 37.01 48.7
endloop
endfacet
facet normal 0 0.01 -1
outer loop
vertex -2.37 40.81 48.73
vertex 0.72 37.01 48.7
vertex -1.27 37.02 48.7
endloop
endfacet
facet normal 0 0.01 -1
outer loop
vertex -3.15 36.36 48.7
vertex -2.37 40.81 48.73
vertex -1.27 37.02 48.7
endloop
endfacet
facet normal -0.01 0.01 -1
outer loop
vertex -4.71 35.12 48.7
vertex -2.37 40.81 48.73
vertex -3.15 36.36 48.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.57 31.82 48.7
vertex -5.77 33.43 48.7
vertex -6.13 32.02 48.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.57 31.82 48.7
vertex -4.71 35.12 48.7
vertex -5.77 33.43 48.7
endloop
endfacet
facet normal -0.01 0.01 -1
outer loop
vertex -8.57 31.82 48.7
vertex -2.37 40.81 48.73
vertex -4.71 35.12 48.7
endloop
endfacet
facet normal -0.04 0.03 -1
outer loop
vertex -32.16 0.53 48.68
vertex -2.37 40.81 48.73
vertex -8.57 31.82 48.7
endloop
endfacet
facet normal 0.6 0.8 -0.02
outer loop
vertex 0.71 44.51 54.28
vertex 42.58 12.93 54.51
vertex 42.96 12.62 53.6
endloop
endfacet
facet normal 0.6 0.8 -0.09
outer loop
vertex 0.87 44.25 53.11
vertex 0.71 44.51 54.28
vertex 42.96 12.62 53.6
endloop
endfacet
facet normal 0.59 0.78 -0.2
outer loop
vertex 0.87 44.25 53.11
vertex 42.96 12.62 53.6
vertex 42.25 12.93 52.7
endloop
endfacet
facet normal 0.56 0.74 -0.37
outer loop
vertex 0.57 43.93 51.79
vertex 42.25 12.93 52.7
vertex 42.05 12.52 51.56
endloop
endfacet
facet normal 0.57 0.76 -0.31
outer loop
vertex 0.57 43.93 51.79
vertex 0.87 44.25 53.11
vertex 42.25 12.93 52.7
endloop
endfacet
facet normal 0.48 0.64 -0.6
outer loop
vertex 0.03 43.24 50.5
vertex 42.05 12.52 51.56
vertex 41.46 11.81 50.32
endloop
endfacet
facet normal 0.5 0.66 -0.56
outer loop
vertex 0.03 43.24 50.5
vertex 0.57 43.93 51.79
vertex 42.05 12.52 51.56
endloop
endfacet
facet normal 0.36 0.48 -0.8
outer loop
vertex -0.69 42.3 49.51
vertex 41.46 11.81 50.32
vertex 40.73 10.8 49.38
endloop
endfacet
facet normal 0.39 0.51 -0.77
outer loop
vertex -0.69 42.3 49.51
vertex 0.03 43.24 50.5
vertex 41.46 11.81 50.32
endloop
endfacet
facet normal 0.21 0.28 -0.93
outer loop
vertex -1.37 41.42 49
vertex 40.73 10.8 49.38
vertex 40.53 9.14 48.83
endloop
endfacet
facet normal 0.25 0.33 -0.91
outer loop
vertex -1.37 41.42 49
vertex -0.69 42.3 49.51
vertex 40.73 10.8 49.38
endloop
endfacet
facet normal 0.01 0.01 -1
outer loop
vertex 34.88 11.74 48.7
vertex 33.61 13.03 48.7
vertex 39.77 8.93 48.72
endloop
endfacet
facet normal 0.03 0.04 -1
outer loop
vertex 19.92 23.4 48.7
vertex 39.77 8.93 48.72
vertex 33.61 13.03 48.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 19.92 23.4 48.7
vertex 33.61 13.03 48.7
vertex 32.08 13.87 48.7
endloop
endfacet
facet normal 0.1 0.14 -0.98
outer loop
vertex -2.37 40.81 48.73
vertex 40.53 9.14 48.83
vertex 39.77 8.93 48.72
endloop
endfacet
facet normal 0.14 0.19 -0.97
outer loop
vertex -2.37 40.81 48.73
vertex -1.37 41.42 49
vertex 40.53 9.14 48.83
endloop
endfacet
facet normal 0.03 0.05 -1
outer loop
vertex -2.37 40.81 48.73
vertex 39.77 8.93 48.72
vertex 19.92 23.4 48.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.26 35.9 48.7
vertex 19.92 23.4 48.7
vertex 15.18 26.71 48.7
endloop
endfacet
facet normal 0.03 0.04 -1
outer loop
vertex 3.26 35.9 48.7
vertex -2.37 40.81 48.73
vertex 19.92 23.4 48.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.49 34.66 48.7
vertex 3.26 35.9 48.7
vertex 15.18 26.71 48.7
endloop
endfacet
facet normal 0.01 0.02 -1
outer loop
vertex -2.37 40.81 48.73
vertex 3.26 35.9 48.7
vertex 2.08 36.58 48.7
endloop
endfacet
facet normal -0.04 1 -0.08
outer loop
vertex -6.13 32.02 48.7
vertex -6.19 31.92 47.5
vertex -8.57 31.83 47.5
endloop
endfacet
facet normal -0.08 1 0.01
outer loop
vertex -8.57 31.82 48.7
vertex -6.13 32.02 48.7
vertex -8.57 31.83 47.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.01 33.67 67
vertex -1.67 36.94 67
vertex 0.37 37.06 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.01 33.67 67
vertex -1.13 33.56 67
vertex -1.67 36.94 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.13 33.56 67
vertex -3.54 36.13 67
vertex -1.67 36.94 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.04 33.32 67
vertex 0.01 33.67 67
vertex 0.37 37.06 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.04 33.32 67
vertex 0.37 37.06 67
vertex 2.33 36.48 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.21 32.82 67
vertex -3.54 36.13 67
vertex -1.13 33.56 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.21 32.82 67
vertex -5.03 34.73 67
vertex -3.54 36.13 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.04 33.32 67
vertex 2.33 36.48 67
vertex 3.64 35.57 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.91 32.42 67
vertex 3.64 35.57 67
vertex 4.68 34.39 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.91 32.42 67
vertex 1.04 33.32 67
vertex 3.64 35.57 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.7 31.87 67
vertex -5.03 34.73 67
vertex -2.21 32.82 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.7 31.87 67
vertex -5.95 32.91 67
vertex -5.03 34.73 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.91 32.42 67
vertex 4.68 34.39 67
vertex 5.47 32.53 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.77 30.6 67
vertex -6.19 31.37 67
vertex -5.95 32.91 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.77 30.6 67
vertex -5.95 32.91 67
vertex -2.7 31.87 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.24 30.94 67
vertex 1.91 32.42 67
vertex 5.47 32.53 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.04 29.75 67
vertex -6.19 31.37 67
vertex -2.77 30.6 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.59 30.51 67
vertex 2.24 30.94 67
vertex 5.47 32.53 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.21 27.87 67
vertex -6.04 29.75 67
vertex -2.77 30.6 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.02 28.56 67
vertex 2.24 30.94 67
vertex 5.59 30.51 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.21 27.87 67
vertex -2.77 30.6 67
vertex -2.13 29.46 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5.02 28.56 67
vertex 1.62 29.54 67
vertex 2.24 30.94 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.78 26.39 67
vertex -5.21 27.87 67
vertex -2.13 29.46 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.8 26.9 67
vertex 1.62 29.54 67
vertex 5.02 28.56 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.78 26.39 67
vertex -2.13 29.46 67
vertex -1.18 28.82 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.94 25.49 67
vertex -3.78 26.39 67
vertex -1.18 28.82 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.1 25.76 67
vertex 1.62 29.54 67
vertex 3.8 26.9 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.1 25.76 67
vertex 0.35 28.71 67
vertex 1.62 29.54 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.1 25.27 67
vertex -1.94 25.49 67
vertex -1.18 28.82 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.1 25.27 67
vertex -1.18 28.82 67
vertex 0.35 28.71 67
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.1 25.27 67
vertex 0.35 28.71 67
vertex 2.1 25.76 67
endloop
endfacet
facet normal 1 0.06 0
outer loop
vertex -6.19 31.37 67
vertex -6.08 29.94 47.5
vertex -6.19 31.92 47.5
endloop
endfacet
facet normal 1 0.09 0
outer loop
vertex -6.04 29.75 67
vertex -6.08 29.94 47.5
vertex -6.19 31.37 67
endloop
endfacet
facet normal 0.93 0.37 0
outer loop
vertex -6.04 29.75 67
vertex -5.32 28.05 47.5
vertex -6.08 29.94 47.5
endloop
endfacet
facet normal 0.91 0.4 0
outer loop
vertex -5.21 27.87 67
vertex -5.32 28.05 47.5
vertex -6.04 29.75 67
endloop
endfacet
facet normal 0.75 0.67 0
outer loop
vertex -5.21 27.87 67
vertex -3.96 26.53 47.5
vertex -5.32 28.05 47.5
endloop
endfacet
facet normal 0.72 0.69 0
outer loop
vertex -3.78 26.39 67
vertex -3.96 26.53 47.5
vertex -5.21 27.87 67
endloop
endfacet
facet normal 0.48 0.88 0
outer loop
vertex -3.78 26.39 67
vertex -2.17 25.56 47.5
vertex -3.96 26.53 47.5
endloop
endfacet
facet normal 0.44 0.9 0
outer loop
vertex -1.94 25.49 67
vertex -2.17 25.56 47.5
vertex -3.78 26.39 67
endloop
endfacet
facet normal 0.15 0.99 0
outer loop
vertex -1.94 25.49 67
vertex -0.16 25.26 47.5
vertex -2.17 25.56 47.5
endloop
endfacet
facet normal 0.11 0.99 0
outer loop
vertex 0.1 25.27 67
vertex -0.16 25.26 47.5
vertex -1.94 25.49 67
endloop
endfacet
facet normal -0.2 0.98 0
outer loop
vertex 0.1 25.27 67
vertex 1.84 25.66 47.5
vertex -0.16 25.26 47.5
endloop
endfacet
facet normal -0.24 0.97 0
outer loop
vertex 2.1 25.76 67
vertex 1.84 25.66 47.5
vertex 0.1 25.27 67
endloop
endfacet
facet normal -0.51 0.86 0
outer loop
vertex 2.1 25.76 67
vertex 3.59 26.71 47.5
vertex 1.84 25.66 47.5
endloop
endfacet
facet normal -0.56 0.83 0
outer loop
vertex 3.8 26.9 67
vertex 3.59 26.71 47.5
vertex 2.1 25.76 67
endloop
endfacet
facet normal -0.78 0.63 0
outer loop
vertex 3.8 26.9 67
vertex 4.87 28.29 47.5
vertex 3.59 26.71 47.5
endloop
endfacet
facet normal -0.81 0.59 0
outer loop
vertex 5.02 28.56 67
vertex 4.87 28.29 47.5
vertex 3.8 26.9 67
endloop
endfacet
facet normal -0.99 0.15 0.01
outer loop
vertex 5.62 30.86 48.7
vertex 5.59 30.78 47.5
vertex 5.44 29.77 47.5
endloop
endfacet
facet normal -0.93 0.36 0
outer loop
vertex 5.02 28.56 67
vertex 5.44 29.77 47.5
vertex 4.87 28.29 47.5
endloop
endfacet
facet normal -0.96 0.28 0
outer loop
vertex 5.59 30.51 67
vertex 5.44 29.77 47.5
vertex 5.02 28.56 67
endloop
endfacet
facet normal -0.99 0.16 0
outer loop
vertex 5.59 30.51 67
vertex 5.62 30.86 48.7
vertex 5.44 29.77 47.5
endloop
endfacet
facet normal -0.99 -0.13 0
outer loop
vertex 5.47 32.53 67
vertex 5.34 33 48.7
vertex 5.62 30.86 48.7
endloop
endfacet
facet normal -1 -0.06 0
outer loop
vertex 5.47 32.53 67
vertex 5.62 30.86 48.7
vertex 5.59 30.51 67
endloop
endfacet
facet normal -0.89 -0.46 0
outer loop
vertex 4.68 34.39 67
vertex 4.49 34.66 48.7
vertex 5.34 33 48.7
endloop
endfacet
facet normal -0.92 -0.39 0
outer loop
vertex 4.68 34.39 67
vertex 5.34 33 48.7
vertex 5.47 32.53 67
endloop
endfacet
facet normal -0.71 -0.7 0
outer loop
vertex 3.64 35.57 67
vertex 3.26 35.9 48.7
vertex 4.49 34.66 48.7
endloop
endfacet
facet normal -0.75 -0.66 0
outer loop
vertex 3.64 35.57 67
vertex 4.49 34.66 48.7
vertex 4.68 34.39 67
endloop
endfacet
facet normal -0.5 -0.87 0
outer loop
vertex 2.33 36.48 67
vertex 2.08 36.58 48.7
vertex 3.26 35.9 48.7
endloop
endfacet
facet normal -0.57 -0.82 0
outer loop
vertex 2.33 36.48 67
vertex 3.26 35.9 48.7
vertex 3.64 35.57 67
endloop
endfacet
facet normal -0.3 -0.95 0
outer loop
vertex 2.33 36.48 67
vertex 0.72 37.01 48.7
vertex 2.08 36.58 48.7
endloop
endfacet
facet normal -0.28 -0.96 0
outer loop
vertex 0.37 37.06 67
vertex 0.72 37.01 48.7
vertex 2.33 36.48 67
endloop
endfacet
facet normal -0.01 -1 0
outer loop
vertex 0.37 37.06 67
vertex -1.27 37.02 48.7
vertex 0.72 37.01 48.7
endloop
endfacet
facet normal 0.06 -1 0
outer loop
vertex -1.67 36.94 67
vertex -1.27 37.02 48.7
vertex 0.37 37.06 67
endloop
endfacet
facet normal 0.33 -0.94 0
outer loop
vertex -1.67 36.94 67
vertex -3.15 36.36 48.7
vertex -1.27 37.02 48.7
endloop
endfacet
facet normal 0.4 -0.92 0
outer loop
vertex -3.54 36.13 67
vertex -3.15 36.36 48.7
vertex -1.67 36.94 67
endloop
endfacet
facet normal 0.62 -0.78 0
outer loop
vertex -3.54 36.13 67
vertex -4.71 35.12 48.7
vertex -3.15 36.36 48.7
endloop
endfacet
facet normal 0.68 -0.73 0
outer loop
vertex -5.03 34.73 67
vertex -4.71 35.12 48.7
vertex -3.54 36.13 67
endloop
endfacet
facet normal 0.85 -0.53 0
outer loop
vertex -5.03 34.73 67
vertex -5.77 33.43 48.7
vertex -4.71 35.12 48.7
endloop
endfacet
facet normal 0.89 -0.45 0
outer loop
vertex -5.95 32.91 67
vertex -5.77 33.43 48.7
vertex -5.03 34.73 67
endloop
endfacet
facet normal 0.97 -0.25 0
outer loop
vertex -5.95 32.91 67
vertex -6.13 32.02 48.7
vertex -5.77 33.43 48.7
endloop
endfacet
facet normal 0.91 -0.41 -0.01
outer loop
vertex -6.19 31.37 67
vertex -6.19 31.92 47.5
vertex -6.13 32.02 48.7
endloop
endfacet
facet normal 0.99 -0.15 0
outer loop
vertex -6.19 31.37 67
vertex -6.13 32.02 48.7
vertex -5.95 32.91 67
endloop
endfacet
facet normal 0.96 0.26 0.01
outer loop
vertex -0.68 2.31 104.19
vertex -0.32 1.17 97.85
vertex -0.68 2.48 97.94
endloop
endfacet
facet normal 0.92 0.39 -0.02
outer loop
vertex 0.03 0.64 104.27
vertex -0.32 1.17 97.85
vertex -0.68 2.31 104.19
endloop
endfacet
facet normal 0.68 0.73 0.02
outer loop
vertex 0.03 0.64 104.27
vertex 0.77 0.15 97.82
vertex -0.32 1.17 97.85
endloop
endfacet
facet normal 0.44 0.9 -0.02
outer loop
vertex 1.34 0 104.25
vertex 0.77 0.15 97.82
vertex 0.03 0.64 104.27
endloop
endfacet
facet normal 0.09 1 0.02
outer loop
vertex 1.34 0 104.25
vertex 2.48 -0.01 97.93
vertex 0.77 0.15 97.82
endloop
endfacet
facet normal -0.02 1 -0.01
outer loop
vertex 2.65 0.03 104.17
vertex 2.48 -0.01 97.93
vertex 1.34 0 104.25
endloop
endfacet
facet normal -0.58 0.81 0.01
outer loop
vertex 2.65 0.03 104.17
vertex 4.06 1.12 98.01
vertex 2.48 -0.01 97.93
endloop
endfacet
facet normal -0.62 0.79 0
outer loop
vertex 4.01 1.1 104.02
vertex 4.06 1.12 98.01
vertex 2.65 0.03 104.17
endloop
endfacet
facet normal -0.99 0.14 0.01
outer loop
vertex 4.38 2.79 103.88
vertex 4.33 3.05 97.89
vertex 4.06 1.12 98.01
endloop
endfacet
facet normal -0.98 0.21 -0.01
outer loop
vertex 4.38 2.79 103.88
vertex 4.06 1.12 98.01
vertex 4.01 1.1 104.02
endloop
endfacet
facet normal -0.82 -0.58 0.02
outer loop
vertex 3.58 4.32 103.81
vertex 3.21 4.64 97.81
vertex 4.33 3.05 97.89
endloop
endfacet
facet normal -0.89 -0.46 -0.01
outer loop
vertex 3.58 4.32 103.81
vertex 4.33 3.05 97.89
vertex 4.38 2.79 103.88
endloop
endfacet
facet normal -0.39 -0.92 -0.02
outer loop
vertex 2 4.99 103.85
vertex 3.21 4.64 97.81
vertex 3.58 4.32 103.81
endloop
endfacet
facet normal -0.15 -0.99 0.03
outer loop
vertex 2 4.99 103.85
vertex 1.28 4.93 97.93
vertex 3.21 4.64 97.81
endloop
endfacet
facet normal 0.22 -0.97 -0.02
outer loop
vertex 0.74 4.7 103.94
vertex 1.28 4.93 97.93
vertex 2 4.99 103.85
endloop
endfacet
facet normal 0.54 -0.84 0.02
outer loop
vertex 0.74 4.7 103.94
vertex -0.17 4 98
vertex 1.28 4.93 97.93
endloop
endfacet
facet normal 0.64 -0.77 -0.01
outer loop
vertex -0.26 3.87 104.05
vertex -0.17 4 98
vertex 0.74 4.7 103.94
endloop
endfacet
facet normal 0.95 -0.32 0.01
outer loop
vertex -0.26 3.87 104.05
vertex -0.68 2.48 97.94
vertex -0.17 4 98
endloop
endfacet
facet normal 0.97 -0.26 -0.01
outer loop
vertex -0.68 2.31 104.19
vertex -0.68 2.48 97.94
vertex -0.26 3.87 104.05
endloop
endfacet
facet normal 0.99 0.11 0.01
outer loop
vertex -26.86 -33.76 55.69
vertex -26.78 -33.93 47.5
vertex -26.92 -32.71 47.5
endloop
endfacet
facet normal 0.71 0.7 0
outer loop
vertex -25.9 -34.88 55.66
vertex -25.81 -34.92 47.5
vertex -26.78 -33.93 47.5
endloop
endfacet
facet normal 0.76 0.65 -0.01
outer loop
vertex -25.9 -34.88 55.66
vertex -26.78 -33.93 47.5
vertex -26.86 -33.76 55.69
endloop
endfacet
facet normal 0.14 0.99 0
outer loop
vertex -24.52 -35.08 55.73
vertex -25.81 -34.92 47.5
vertex -25.9 -34.88 55.66
endloop
endfacet
facet normal 0.1 0.99 0
outer loop
vertex -24.52 -35.08 55.73
vertex -24.42 -35.06 47.5
vertex -25.81 -34.92 47.5
endloop
endfacet
facet normal -0.57 0.82 0
outer loop
vertex -23.34 -34.35 55.84
vertex -23.27 -34.27 47.5
vertex -24.42 -35.06 47.5
endloop
endfacet
facet normal -0.53 0.85 0
outer loop
vertex -23.34 -34.35 55.84
vertex -24.42 -35.06 47.5
vertex -24.52 -35.08 55.73
endloop
endfacet
facet normal -0.94 0.33 0
outer loop
vertex -22.94 -33.37 55.94
vertex -22.93 -33.3 47.5
vertex -23.27 -34.27 47.5
endloop
endfacet
facet normal -0.93 0.38 0
outer loop
vertex -22.94 -33.37 55.94
vertex -23.27 -34.27 47.5
vertex -23.34 -34.35 55.84
endloop
endfacet
facet normal -0.99 -0.13 0
outer loop
vertex -23.03 -32.37 56.01
vertex -23.07 -32.26 47.5
vertex -22.93 -33.3 47.5
endloop
endfacet
facet normal -1 -0.09 0
outer loop
vertex -23.03 -32.37 56.01
vertex -22.93 -33.3 47.5
vertex -22.94 -33.37 55.94
endloop
endfacet
facet normal -0.73 -0.69 0.01
outer loop
vertex -23.87 -31.35 56.04
vertex -24.01 -31.27 47.5
vertex -23.07 -32.26 47.5
endloop
endfacet
facet normal -0.77 -0.64 0
outer loop
vertex -23.87 -31.35 56.04
vertex -23.07 -32.26 47.5
vertex -23.03 -32.37 56.01
endloop
endfacet
facet normal -0.12 -0.99 0.01
outer loop
vertex -25.15 -31.06 55.99
vertex -25.36 -31.1 47.5
vertex -24.01 -31.27 47.5
endloop
endfacet
facet normal -0.22 -0.98 -0.01
outer loop
vertex -25.15 -31.06 55.99
vertex -24.01 -31.27 47.5
vertex -23.87 -31.35 56.04
endloop
endfacet
facet normal 0.4 -0.92 -0.01
outer loop
vertex -26.17 -31.5 55.9
vertex -25.36 -31.1 47.5
vertex -25.15 -31.06 55.99
endloop
endfacet
facet normal 0.51 -0.86 0.01
outer loop
vertex -26.17 -31.5 55.9
vertex -26.43 -31.73 47.5
vertex -25.36 -31.1 47.5
endloop
endfacet
facet normal 0.8 -0.61 -0.01
outer loop
vertex -26.81 -32.34 55.8
vertex -26.43 -31.73 47.5
vertex -26.17 -31.5 55.9
endloop
endfacet
facet normal 0.89 -0.45 0.01
outer loop
vertex -26.81 -32.34 55.8
vertex -26.92 -32.71 47.5
vertex -26.43 -31.73 47.5
endloop
endfacet
facet normal 1 -0.03 -0.01
outer loop
vertex -26.86 -33.76 55.69
vertex -26.92 -32.71 47.5
vertex -26.81 -32.34 55.8
endloop
endfacet
facet normal -0.42 -0.57 0.71
outer loop
vertex 13.41 -22.65 102.01
vertex -3.04 -38.27 79.64
vertex 0.11 -41.9 78.62
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex 10.49 -20.31 102.12
vertex -3.04 -38.27 79.64
vertex 13.41 -22.65 102.01
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex -25.06 7.08 102.59
vertex -35.94 -13.47 79.64
vertex -22.41 4.49 102.12
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex -25.06 7.08 102.59
vertex -40.28 -11.4 78.67
vertex -35.94 -13.47 79.64
endloop
endfacet
facet normal -0.43 -0.57 0.7
outer loop
vertex -40.28 -11.4 78.67
vertex 0.11 -41.9 78.62
vertex -3.04 -38.27 79.64
endloop
endfacet
facet normal -0.43 -0.57 0.7
outer loop
vertex -40.28 -11.4 78.67
vertex -3.04 -38.27 79.64
vertex -35.94 -13.47 79.64
endloop
endfacet
facet normal -0.8 0.6 0
outer loop
vertex -2.51 -37.56 78.75
vertex -3.04 -38.27 79.64
vertex 10.49 -20.31 102.12
endloop
endfacet
facet normal -0.8 0.6 0
outer loop
vertex -2.51 -37.56 78.75
vertex 10.49 -20.31 102.12
vertex 11.03 -19.6 101.24
endloop
endfacet
facet normal 0.43 0.57 0.71
outer loop
vertex -35.41 -12.76 78.75
vertex -35.94 -13.47 79.64
vertex -3.04 -38.27 79.64
endloop
endfacet
facet normal 0.43 0.57 0.71
outer loop
vertex -35.41 -12.76 78.75
vertex -3.04 -38.27 79.64
vertex -2.51 -37.56 78.75
endloop
endfacet
facet normal 0.8 -0.6 0
outer loop
vertex -22.41 4.49 102.12
vertex -35.94 -13.47 79.64
vertex -35.41 -12.76 78.75
endloop
endfacet
facet normal 0.8 -0.6 0
outer loop
vertex -21.88 5.19 101.24
vertex -22.41 4.49 102.12
vertex -35.41 -12.76 78.75
endloop
endfacet
facet normal -0.42 -0.56 -0.71
outer loop
vertex 11.03 -19.6 101.24
vertex 10.49 -20.31 102.12
vertex -22.41 4.49 102.12
endloop
endfacet
facet normal -0.43 -0.57 -0.71
outer loop
vertex 11.03 -19.6 101.24
vertex -22.41 4.49 102.12
vertex -21.88 5.19 101.24
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex -26.82 -5.88 89.42
vertex -27.32 -5.25 89.62
vertex -35.41 -12.76 78.75
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex -27 -4.69 90.26
vertex -35.41 -12.76 78.75
vertex -27.32 -5.25 89.62
endloop
endfacet
facet normal -0.42 -0.57 0.71
outer loop
vertex -26.13 -6.01 89.73
vertex -26.82 -5.88 89.42
vertex -35.41 -12.76 78.75
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex -21.88 5.19 101.24
vertex -27 -4.69 90.26
vertex -26.19 -4.89 90.6
endloop
endfacet
facet normal -0.41 -0.57 0.71
outer loop
vertex -21.88 5.19 101.24
vertex -26.19 -4.89 90.6
vertex -25.82 -5.56 90.27
endloop
endfacet
facet normal -0.42 -0.57 0.71
outer loop
vertex -21.88 5.19 101.24
vertex -35.41 -12.76 78.75
vertex -27 -4.69 90.26
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex -2.51 -37.56 78.75
vertex -26.13 -6.01 89.73
vertex -35.41 -12.76 78.75
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex 1.53 -27.25 89.42
vertex -26.13 -6.01 89.73
vertex -2.51 -37.56 78.75
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex 1.69 -26.37 90.22
vertex -26.13 -6.01 89.73
vertex 1.53 -27.25 89.42
endloop
endfacet
facet normal -0.42 -0.56 0.71
outer loop
vertex 1.69 -26.37 90.22
vertex -25.82 -5.56 90.27
vertex -26.13 -6.01 89.73
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex 2.71 -27.68 89.79
vertex 1.53 -27.25 89.42
vertex -2.51 -37.56 78.75
endloop
endfacet
facet normal -0.42 -0.57 0.71
outer loop
vertex 11.03 -19.6 101.24
vertex 1.69 -26.37 90.22
vertex 2.75 -26.69 90.6
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex 11.03 -19.6 101.24
vertex 2.75 -26.69 90.6
vertex 2.71 -27.68 89.79
endloop
endfacet
facet normal -0.43 -0.57 0.71
outer loop
vertex 11.03 -19.6 101.24
vertex -21.88 5.19 101.24
vertex -25.82 -5.56 90.27
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex 11.03 -19.6 101.24
vertex -25.82 -5.56 90.27
vertex 1.69 -26.37 90.22
endloop
endfacet
facet normal -0.42 -0.57 0.71
outer loop
vertex 11.03 -19.6 101.24
vertex 2.71 -27.68 89.79
vertex -2.51 -37.56 78.75
endloop
endfacet
facet normal -0.42 -0.57 0.7
outer loop
vertex 4.74 -24.83 87.34
vertex 3.47 -24.99 86.45
vertex 4.28 -25.34 86.65
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex 4.74 -24.83 87.34
vertex 3.27 -24.11 87.03
vertex 3.47 -24.99 86.45
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex 4.74 -24.83 87.34
vertex 4.21 -24.09 87.61
vertex 3.27 -24.11 87.03
endloop
endfacet
facet normal 0.3 -0.84 -0.45
outer loop
vertex 4.21 -24.09 87.61
vertex 1.69 -26.37 90.22
vertex 3.27 -24.11 87.03
endloop
endfacet
facet normal 0.01 -0.76 -0.65
outer loop
vertex 4.21 -24.09 87.61
vertex 2.75 -26.69 90.6
vertex 1.69 -26.37 90.22
endloop
endfacet
facet normal -0.73 -0.3 -0.62
outer loop
vertex 4.74 -24.83 87.34
vertex 2.75 -26.69 90.6
vertex 4.21 -24.09 87.61
endloop
endfacet
facet normal -0.88 0.32 -0.35
outer loop
vertex 4.74 -24.83 87.34
vertex 2.71 -27.68 89.79
vertex 2.75 -26.69 90.6
endloop
endfacet
facet normal -0.78 0.62 0.07
outer loop
vertex 4.28 -25.34 86.65
vertex 2.71 -27.68 89.79
vertex 4.74 -24.83 87.34
endloop
endfacet
facet normal 0.09 0.78 0.62
outer loop
vertex 4.28 -25.34 86.65
vertex 1.53 -27.25 89.42
vertex 2.71 -27.68 89.79
endloop
endfacet
facet normal 0.15 0.73 0.66
outer loop
vertex 3.47 -24.99 86.45
vertex 1.53 -27.25 89.42
vertex 4.28 -25.34 86.65
endloop
endfacet
facet normal 0.87 -0.12 0.48
outer loop
vertex 3.27 -24.11 87.03
vertex 1.53 -27.25 89.42
vertex 3.47 -24.99 86.45
endloop
endfacet
facet normal 0.91 -0.35 0.2
outer loop
vertex 3.27 -24.11 87.03
vertex 1.69 -26.37 90.22
vertex 1.53 -27.25 89.42
endloop
endfacet
facet normal -0.42 -0.57 0.7
outer loop
vertex -24.14 -2.8 87.55
vertex -24.96 -2.28 87.48
vertex -25.54 -2.66 86.82
endloop
endfacet
facet normal -0.44 -0.56 0.71
outer loop
vertex -24.14 -2.8 87.55
vertex -24.62 -3.67 86.57
vertex -24.1 -3.43 87.08
endloop
endfacet
facet normal -0.42 -0.56 0.71
outer loop
vertex -24.14 -2.8 87.55
vertex -25.28 -3.3 86.47
vertex -24.62 -3.67 86.57
endloop
endfacet
facet normal -0.43 -0.56 0.71
outer loop
vertex -24.14 -2.8 87.55
vertex -25.54 -2.66 86.82
vertex -25.28 -3.3 86.47
endloop
endfacet
facet normal 0.66 -0.74 -0.15
outer loop
vertex -24.96 -2.28 87.48
vertex -27 -4.69 90.26
vertex -25.54 -2.66 86.82
endloop
endfacet
facet normal 0.07 -0.78 -0.62
outer loop
vertex -24.96 -2.28 87.48
vertex -26.19 -4.89 90.6
vertex -27 -4.69 90.26
endloop
endfacet
facet normal -0.35 -0.65 -0.68
outer loop
vertex -24.14 -2.8 87.55
vertex -26.19 -4.89 90.6
vertex -24.96 -2.28 87.48
endloop
endfacet
facet normal -0.78 -0.13 -0.61
outer loop
vertex -24.14 -2.8 87.55
vertex -25.82 -5.56 90.27
vertex -26.19 -4.89 90.6
endloop
endfacet
facet normal -0.91 0.21 -0.35
outer loop
vertex -24.1 -3.43 87.08
vertex -25.82 -5.56 90.27
vertex -24.14 -2.8 87.55
endloop
endfacet
facet normal -0.8 0.6 -0.04
outer loop
vertex -24.1 -3.43 87.08
vertex -26.13 -6.01 89.73
vertex -25.82 -5.56 90.27
endloop
endfacet
facet normal -0.61 0.75 0.27
outer loop
vertex -24.62 -3.67 86.57
vertex -26.13 -6.01 89.73
vertex -24.1 -3.43 87.08
endloop
endfacet
facet normal -0.1 0.82 0.56
outer loop
vertex -24.62 -3.67 86.57
vertex -26.82 -5.88 89.42
vertex -26.13 -6.01 89.73
endloop
endfacet
facet normal 0.26 0.66 0.71
outer loop
vertex -25.28 -3.3 86.47
vertex -26.82 -5.88 89.42
vertex -24.62 -3.67 86.57
endloop
endfacet
facet normal 0.68 0.34 0.65
outer loop
vertex -25.28 -3.3 86.47
vertex -27.32 -5.25 89.62
vertex -26.82 -5.88 89.42
endloop
endfacet
facet normal 0.83 0.03 0.56
outer loop
vertex -25.54 -2.66 86.82
vertex -27.32 -5.25 89.62
vertex -25.28 -3.3 86.47
endloop
endfacet
facet normal 0.84 -0.53 0.04
outer loop
vertex -25.54 -2.66 86.82
vertex -27 -4.69 90.26
vertex -27.32 -5.25 89.62
endloop
endfacet
facet normal -0.94 -0.33 -0.08
outer loop
vertex -27.5 -37.3 53.37
vertex -27.4 -36.36 48.54
vertex -26.99 -37.65 48.99
endloop
endfacet
facet normal -0.94 -0.33 -0.08
outer loop
vertex -27.7 -36.76 53.47
vertex -27.4 -36.36 48.54
vertex -27.5 -37.3 53.37
endloop
endfacet
facet normal -0.05 -1 -0.08
outer loop
vertex -28.32 -36.7 53.28
vertex -28.75 -36.33 48.99
vertex -27.4 -36.36 48.54
endloop
endfacet
facet normal -0.07 -0.99 -0.08
outer loop
vertex -27.7 -36.76 53.47
vertex -28.32 -36.7 53.28
vertex -27.4 -36.36 48.54
endloop
endfacet
facet normal 0.31 0.28 -0.91
outer loop
vertex -27.5 -37.3 53.37
vertex -28.32 -36.7 53.28
vertex -27.7 -36.76 53.47
endloop
endfacet
endsolid headstock
```
