# What still needs measuring

These are the details I couldn't measure, or haven't yet. Each one lists the size in the model, what I know so far, and what to check. Most are small. If you have one of these parts apart, a reading helps a lot, along with which lathe it came from. Post it in the issue linked under that part, or in a new one if there isn't one yet.

- [Spindle: how wide is the hole at each end and in the middle?](#spindle-how-wide-is-the-hole-at-each-end-and-in-the-middle)
- [Base: leadscrew hole and the inside of the tailstock-end foot](#base-leadscrew-hole-and-the-inside-of-the-tailstock-end-foot)
- [Bed bars: confirm the overall length](#bed-bars-confirm-the-overall-length)
- [Leadscrew: plain end and two lengths](#leadscrew-plain-end-and-two-lengths)
- [Saddle: hidden parts of the underside](#saddle-hidden-parts-of-the-underside)
- [Cross slide table: feed screw thread and top height](#cross-slide-table-feed-screw-thread-and-top-height)
- [Toolpost and T-bolt: hidden details](#toolpost-and-t-bolt-hidden-details)
- [Headstock: alignment pin, feed lever ends and clamp screw seats](#headstock-alignment-pin-feed-lever-ends-and-clamp-screw-seats)
- [Spindle bearings: ball size and count](#spindle-bearings-ball-size-and-count)
- [Round motor and bracket: lower half and mounting holes](#round-motor-and-bracket-lower-half-and-mounting-holes)
- [Idler: bolt, washers, disc and bore](#idler-bolt-washers-disc-and-bore)
- [Tailstock ram: length and depth of the inside thread](#tailstock-ram-length-and-depth-of-the-inside-thread)
- [Handwheels: dial lines, knurling and hidden screw ends](#handwheels-dial-lines-knurling-and-hidden-screw-ends)
- [Three-jaw chuck: back of the body, scroll and tommy bar](#three-jaw-chuck-back-of-the-body-scroll-and-tommy-bar)
- [Drill chuck: everything inside the sleeve](#drill-chuck-everything-inside-the-sleeve)
- [Name plate: thickness, rivets and lettering](#name-plate-thickness-rivets-and-lettering)
- [Milling column adaptor: hidden chamber](#milling-column-adaptor-hidden-chamber)
- [Jointer: clamp screw, hole sizes and cutter thread](#jointer-clamp-screw-hole-sizes-and-cutter-thread)
- [Grinding wheel guard: the original clamp screw](#grinding-wheel-guard-the-original-clamp-screw)
- [Grinding wheel arbor: edge roundings and tommy bar hole](#grinding-wheel-arbor-edge-roundings-and-tommy-bar-hole)
- [Jigsaw: a few hidden details](#jigsaw-a-few-hidden-details)
- [Circular saw: hidden holes and threads](#circular-saw-hidden-holes-and-threads)
- [Slow speed bracket: idler bore and slit](#slow-speed-bracket-idler-bore-and-slit)
- [Power feed: measure a real one](#power-feed-measure-a-real-one)
- [Lathe dog and milling table clamp: a few small details](#lathe-dog-and-milling-table-clamp-a-few-small-details)

## Spindle: how wide is the hole at each end and in the middle?

**Issue:** [#1](https://github.com/tricid/unimat-sl1000-db200-cad/issues/1)

**Where:** `parts/spindle/spindle`

A real dead center goes fully into the spindle from both ends and is loose, so the model has a straight hole at each end, the same as the tailstock ram. How the hole is really shaped inside still isn't settled.

| Detail | Model now | What we know |
|---|---|---|
| Chuck end | Straight, 7.25 mm, 16.4 mm deep | A 7.17 mm shank fits loosely. The first few mm read 7.9 to 8 mm, wider than the model. Other lathes measured about 7.2 mm |
| Middle | 6.4 mm | Scaled from another owner's drawing. The 1971 manual says it takes 1/4 in (6.35 mm) stock. It may be wider, all the way through |
| Pulley end | Straight, 7.25 mm, 16.4 mm deep | A 7.17 mm shank fits loosely. Another lathe measured 6.5 mm |
| Center in the spindle | Sticks out 11.2 mm | Assumed to stop against the face, like in the tailstock |

**What to check:** Does a 7 mm drill shank slide right through? Measure the hole at both ends, how deep the wider mouth at the chuck end goes, and how far a center sticks out when it's pushed in hard.

## Base: leadscrew hole and the inside of the tailstock-end foot

**Issue:** [#2](https://github.com/tricid/unimat-sl1000-db200-cad/issues/2)

**Where:** `parts/bed/unimat_base`

| Detail | Model now | What we know |
|---|---|---|
| Leadscrew hole through the foot | 5.2 mm | The scan reads 4.6, but the leadscrew's M5 end has to pass through |
| How far up the hollow goes beside that hole | 1 mm above the leadscrew's axis | The scans can't see the top of it |
| Mounting hole spacing along the bed | 348 mm | Emco's published figure, not confirmed. The scan reads 349 |

**What to check:** If you have calipers long enough, measure between the centers of the mounting holes, along the bed. With the leadscrew out, measure the hole through the foot. Then look up into the foot from below and measure how deep the hollow is on each side of the hole.

## Bed bars: confirm the overall length

**Issue:** [#2](https://github.com/tricid/unimat-sl1000-db200-cad/issues/2)

**Where:** `parts/bed/unimat_bed_bar`

| Detail | Model now | What we know |
|---|---|---|
| Overall length | 325 mm | From an older model. It fits the scan of the assembled lathe, but no caliper reading yet |

**What to check:** Measure one bar end to end.

## Leadscrew: plain end and two lengths

**Issue:** [#2](https://github.com/tricid/unimat-sl1000-db200-cad/issues/2)

**Where:** `parts/bed/leadscrew`

| Detail | Model now | What we know |
|---|---|---|
| Plain part inside the foot | 5 mm | Hidden in every scan |
| Relief next to the thread | 4.7 mm | Only just visible in a photo |
| Shoulder to the plain end | 35.95 mm | From a scan, good to about 0.5 |
| Shoulder to the threaded end | 206.6 mm | From a scan, good to about 0.5 |

**What to check:** With the leadscrew out, measure both diameters and both lengths.

## Saddle: hidden parts of the underside

**Issue:** [#3](https://github.com/tricid/unimat-sl1000-db200-cad/issues/3)

**Where:** `parts/cross-slide/saddle`

| Detail | Model now | What we know |
|---|---|---|
| Inside face of the front wall | Same thickness as the rear lugs | Hidden behind the wall |
| Relief around the front bed bar | 6.45 mm radius | Only its edge shows in the scan |
| Floor of the two outer pockets behind the leadscrew | 3.5 mm below the bed bar centers | Read from a photo |

**What to check:** Take the saddle off, turn it over, and measure the front wall thickness and the depth of the two pockets.

## Cross slide table: feed screw thread and top height

**Issue:** [#3](https://github.com/tricid/unimat-sl1000-db200-cad/issues/3)

**Where:** `parts/cross-slide/cross_slide_table`

| Detail | Model now | What we know |
|---|---|---|
| Feed screw thread | About 16 mm long, then a plain bore | The scans can't see far enough in. It may be threaded the whole way |
| Top above the cross-slide bar centers | 13 mm | Two scans say 13, a drawing says 12 |

**What to check:** Look through the feed screw hole for where the thread stops. Then measure from the top of a cross-slide bar to the top of the table, and add 4 mm.

## Toolpost and T-bolt: hidden details

**Issue:** [#4](https://github.com/tricid/unimat-sl1000-db200-cad/issues/4)

**Where:** `parts/cross-slide/toolpost`, `toolpost_t_bolt`, `toolpost_washer`

| Detail | Model now | What we know |
|---|---|---|
| Hold-down hole from the back face | 9 mm | Scans read 8.8 and 9.4 |
| Thread length on the T-bolt | 25 mm | 15 mm is visible, the rest is inside the toolpost |
| Fourth edge of the T-bolt's plate | Square, 12 x 12 mm | Three edges measured |
| Hole in the washer | 6.4 mm | Hidden by the nut |
| Recess in the toolpost under the washer | 1.5 mm deep | Hidden by the washer |

**What to check:** Take the toolpost apart and measure all five.

## Headstock: alignment pin, feed lever ends and clamp screw seats

**Issue:** [#5](https://github.com/tricid/unimat-sl1000-db200-cad/issues/5)

**Where:** `parts/headstock`, `parts/bed/alignment_pin`

| Detail | Model now | What we know |
|---|---|---|
| Alignment pin | 4 mm, 23.7 mm long | Fits a 4 mm hole. The pin itself hasn't been measured |
| Feed lever | 97 mm to the end inside the ball | Both ends are hidden, in the ball and the pinion |
| Hole in the ball | 10 mm deep | Hidden |
| Seats under the two bore clamp screws | 6 mm below the top of the screw heads | The screws were in place in every scan |

**What to check:** Pull the pin and measure it. Unscrew the ball and the lever and measure both ends. Take out one bore clamp screw and measure how deep its seat is.

## Spindle bearings: ball size and count

**Issue:** [#5](https://github.com/tricid/unimat-sl1000-db200-cad/issues/5)

**Where:** `parts/spindle/bearing_e13`

| Detail | Model now | What we know |
|---|---|---|
| Balls in each bearing | 10 balls, 4.4 mm | Ball size is scaled from a drawing, the count is a guess |

**What to check:** Count the balls in an open E13 bearing and measure one.

## Round motor and bracket: lower half and mounting holes

**Issue:** [#6](https://github.com/tricid/unimat-sl1000-db200-cad/issues/6)

**Where:** `parts/motor-and-drive/round_motor_body`, `motor_bracket`

| Detail | Model now | What we know |
|---|---|---|
| Lower half of the motor | Same shape as the upper half | Not scanned |
| Mounting hole spacing | 42 mm | A bracket drawing says 42, another owner's note 42.5, and screw heads on another bracket scan at 41 |
| Bracket opening for the motor boss | 31 mm | The drawing says 32, but is drawn at 30.2 to 31.2 |
| Brush caps | 3 mm thick, slot 1.5 x 1.2 mm | Only the outside diameter is measured |
| Cable hole in the grommet | 6 mm | Not measured |

**What to check:** With the motor off its bracket, measure the hole spacing and the opening, then compare the underside of the motor with the model.

## Idler: bolt, washers, disc and bore

**Issue:** [#7](https://github.com/tricid/unimat-sl1000-db200-cad/issues/7)

**Where:** `parts/motor-and-drive/idler_bolt`, `idler_washer`, `idler_cover_disc`, `idler_pulley`, `idler_clamp_screw`

| Detail | Model now | What we know |
|---|---|---|
| Idler bolt | 38 mm under the head, slot 1.6 x 1.4 mm | Read from a scan of another idler |
| Washers | 6.2 mm hole | Not measured |
| Cover disc | 18.6 mm, 0.5 mm thick | Not measured |
| Idler pulley | 6 mm bore, 0.5 mm raised ring against the bearing | Not measured |
| Clamp screw | M6 x 20 | The bracket is 21.5 mm wide there |

**What to check:** Take the idler apart and measure each piece.

## Tailstock ram: length and depth of the inside thread

**Issue:** [#8](https://github.com/tricid/unimat-sl1000-db200-cad/issues/8)

**Where:** `parts/tailstock/tailstock_ram`, `tailstock_bushing`

| Detail | Model now | What we know |
|---|---|---|
| Overall length | 70.7 mm | Two scans read 70.6 and 70.85 |
| Thread inside the ram | 25 mm deep | Read from a sketch. The screw goes in 23.9 |
| Notch in the bushing | 8.3 mm from the handwheel end | Scaled from a hand sketch |

**What to check:** Measure the ram end to end, run a rod down the threaded hole, and measure the notch in the bushing.

## Handwheels: dial lines, knurling and hidden screw ends

**Issue:** [#9](https://github.com/tricid/unimat-sl1000-db200-cad/issues/9)

**Where:** `parts/handwheel`

| Detail | Model now | What we know |
|---|---|---|
| Dial lines | 5 and 3 mm long, 0.2 wide, 0.1 deep | Too fine for the scans |
| Knurling on the rim | 0.25 mm deep, 0.6 wide | The scans blur it |
| Crank handle, end inside the rim | 7.4 mm | Hidden |
| Thread inside the dome nut | 5.5 mm deep | The screw goes in 4.75 |

**What to check:** Measure the long and short dial lines, then unscrew a crank handle and a dome nut and measure the hidden ends.

## Three-jaw chuck: back of the body, scroll and tommy bar

**Issue:** [#10](https://github.com/tricid/unimat-sl1000-db200-cad/issues/10)

**Where:** `parts/three-jaw-chuck`

| Detail | Model now | What we know |
|---|---|---|
| Back of the body | Set by the scroll's position | Hidden behind the scroll. Read from a factory drawing |
| Outside of the raised spiral | 51.4 mm | Just visible in one scan |
| Tommy bar length | 63.5 mm | Another owner gives about 2-1/2 in |

**What to check:** With the scroll out, measure the body's back face and the spiral. Measure a tommy bar if you have an original.

## Drill chuck: everything inside the sleeve

**Issue:** [#10](https://github.com/tricid/unimat-sl1000-db200-cad/issues/10)

**Where:** `parts/drill-chuck`

| Detail | Model now | What we know |
|---|---|---|
| Jaws, split nut and the inside of the body | Modeled to work and fit together | Only the outside was scanned |

**What to check:** Take a chuck apart and measure or scan the jaws, the two nut halves and the body. The outside is good.

## Name plate: thickness, rivets and lettering

**Issue:** [#11](https://github.com/tricid/unimat-sl1000-db200-cad/issues/11)

**Where:** `parts/name-plate`, `parts/headstock/nameplate_rivet`

| Detail | Model now | What we know |
|---|---|---|
| Rivet holes | 1.6 mm | Hidden under the rivets |
| Rivet length | 4 mm | Hidden |
| Plate thickness | 0.6 mm | Read from a scan with the plate fitted |
| Lettering | Close matches to the typefaces | Traced from photos, not the original artwork |

**What to check:** If a plate is ever off, measure its thickness and the holes. A flat scan of a clean plate would help with the lettering.

## Milling column adaptor: hidden chamber

**Issue:** [#12](https://github.com/tricid/unimat-sl1000-db200-cad/issues/12)

**Where:** `parts/vertical-column/column_adaptor`, `vertical_column`

| Detail | Model now | What we know |
|---|---|---|
| Top of the chamber on the headstock side | Same 3.85 mm wall as the other side | Hidden |
| How far up the cross-shaped pad goes | To the top wall | Hidden |
| Center drill hole in the column | 2 mm pilot | Standard size, not measured |

**What to check:** Look up inside the adaptor with a light and measure how deep both chambers are.

## Jointer: clamp screw, hole sizes and cutter thread

**Issue:** [#13](https://github.com/tricid/unimat-sl1000-db200-cad/issues/13)

**Where:** `accessories/1060-jointer`

| Detail | Model now | What we know |
|---|---|---|
| Clamp screw | M6 x 20 | Only its head shows in the scans |
| Clearance hole in the clamp | A guess | Hidden by the screw |
| Holes in the washers | A guess | Hidden by the screws |
| Cutter: depth of the thread | Standard M12 x 1 | The scans show the pitch and direction, not the full depth |
| Cutter: broken edge at the cutting end of the bore | 0.3 mm | A guess |

**What to check:** Take the three screws out and measure them, their washers and the clearance hole.

## Grinding wheel guard: the original clamp screw

**Issue:** [#14](https://github.com/tricid/unimat-sl1000-db200-cad/issues/14)

**Where:** `accessories/1115-grinding-wheel-guard`

| Detail | Model now | What we know |
|---|---|---|
| Clamp screw | M6 x 8 set screw | The original was missing, so this is a stand-in |
| Thread in the guard | M6, drawn as a 5 mm hole | The scan reads 4.9 to 5.0 |

**What to check:** Check which screw fits the guard, and what the original looks like.

## Grinding wheel arbor: edge roundings and tommy bar hole

**Issue:** [#14](https://github.com/tricid/unimat-sl1000-db200-cad/issues/14)

**Where:** `accessories/grinding-wheel-arbor`

| Detail | Model now | What we know |
|---|---|---|
| Rounding at both ends of the cone | 1 mm | Scan shows 0.8 to 1.2 |
| Rounded edges on the washer | 0.4 and 0.8 mm | Read from the scan |
| Bottom of the tommy bar hole | Drill point | Not visible |
| Hex in the screw | 5 mm | Read from a scan |

**What to check:** Check the hex with a 5 mm key, and measure the depth of the tommy bar hole.

## Jigsaw: a few hidden details

**Issue:** [#15](https://github.com/tricid/unimat-sl1000-db200-cad/issues/15)

**Where:** `accessories/1080-jigsaw`

| Detail | Model now | What we know |
|---|---|---|
| Two blind holes in the eccentric | 14.5 and 8 mm deep | The scan sees 13.5 and 5.4 |
| Where the eccentric sits along the spindle | A guess | Not measured |
| Groove in the guide rod | 36 mm long | Hidden inside the sleeve |
| Front of the blade clamp block | Closed up, no blade | Hidden |
| Raised lettering | 0.2 mm high | Traced from a photo |

**What to check:** Take the saw off the lathe and measure the two holes, the groove and the clamp block.

## Circular saw: hidden holes and threads

**Issue:** [#16](https://github.com/tricid/unimat-sl1000-db200-cad/issues/16)

**Where:** `accessories/1240-circular-saw`

| Detail | Model now | What we know |
|---|---|---|
| Arbor thread | Runs right through the bore | The scans see 8 mm in from the blade end and 13 mm from the spindle end |
| Arbor screw, depth of the hex | 7.75 mm | Taken from the grinding wheel arbor's screw |
| Guard strip, end past the pivot | 8 mm | Hidden inside the guard |
| Guard strip, pivot hole | 5.5 mm | Hidden behind the nuts |
| Guard pin, threaded length | 10.5 mm | Hidden between the guard's sides |
| Guard, pin holes | 3.7 mm | The pin fills them |
| Fence thumbscrew, knurl depth | 0.35 mm | A guess. The 78 teeth are counted from the scan |
| T-nut, edge rounding | 0.3 mm | A guess from the scan |
| Screw holes in the table and fence | Standard M4 and M6 | The screws were in the way |

**What to check:** Take the guard apart and measure the strip, the pin and the pin holes. Measure the depth of the hex in the arbor screw, and look through the arbor's bore to see if the thread runs all the way.

## Slow speed bracket: idler bore and slit

**Issue:** [#6](https://github.com/tricid/unimat-sl1000-db200-cad/issues/6)

**Where:** `accessories/1280-slow-speed-bracket`

| Detail | Model now | What we know |
|---|---|---|
| Bore for the idler bearing | 19 mm | From a drawing, and it fits a 626 bearing |
| Slit in the idler clamp | 1.9 mm | Copied from the standard bracket |
| Recess for the clamp screw head | 10.6 mm | The scan shows only a notch |

**What to check:** Measure the idler bore, the slit and the recess.

## Power feed: measure a real one

**Issue:** [#17](https://github.com/tricid/unimat-sl1000-db200-cad/issues/17)

**Where:** `accessories/1290-power-feed`

| Detail | Model now | What we know |
|---|---|---|
| Shaft height above the plates | 33.25 mm | The drawing scales to 33.8. It's lower here so the shaft clears the saddle |
| Shaft | 413.3 mm long, 6 mm at the ends | Scaled from a drawing |
| Pulley | 44.4 mm | Scaled from a drawing |
| Worm and pinion | 13.6 and 20.4 mm outside | Worked out from the gears |
| Teeth | 13 on the pinion, 30 on the handwheel | 30 is counted in a photo, 13 is worked out |
| Base plates | 15 mm thick | Scaled from a drawing |
| Disc spring | Position is a guess | Hidden in the drawing |

**What to check:** I don't have one of these. It's drawn from Emco's assembly drawing, good to about 0.5 mm. If you own one, any measurement helps, and the tooth counts and shaft diameter help most.

## Lathe dog and milling table clamp: a few small details

**Where:** `accessories/lathe-dog`, `accessories/1210-milling-table/milling_clamp`

| Detail | Model now | What we know |
|---|---|---|
| Dog, screw hole | M5, threaded right through | The screw was in it |
| Dog screw, chamfer at the tip | 0.5 mm | A guess |
| Clamp, width | 20 mm | Only one side was scanned, 10.0 from the center of the screw |
| Clamp, screw hole | M6, threaded right through | The screw was in it |
| Clamp, edge rounding | 0.3 mm | A guess from the scan |
| Clamp's bolt, washer and nut | The toolpost's, as stand-ins | I haven't measured the originals |

**What to check:** Measure across the clamp. Take the screw out of the dog and the clamp and see if the threads run right through. If you have the clamp's own bolt, washer and nut, measure those too.
