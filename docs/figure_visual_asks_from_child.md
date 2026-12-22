# Figure visuals: asks for the parent (`Balloon-Pulse-Propulsion`)

Raised 2026-12-22 against parent `db7a2b6`, at child `9f9e1c4`. **Written to be copied into the
parent's `docs/`.**

The child is a 6-page paper that puts three questions to specialists: aim, energy coupling into a
heavy charge, and survival. Its four figures were reviewed against that job. `fleet_growth` needs no
change. The other three need the edits below, and the aim question has no figure at all.

The house style stays: flat labeled vector art in the existing colors. Shaded renders were
considered and dropped, because they make unbuilt hardware look like concept art. Pseudo-3D is asked
for once, in ask 3.

## Settle first: four facts the drawings depend on

1. **The departure impactor's mass.** `charge_pusher_plates` panel (b) says "about 1 kg".
   `docs/errant_departure_impactor_asks_for_impact_sim.md` says about 9 kg. The pulse favors the
   larger number. At one pulse a second and 0.25 g, a 566 t ship needs about 1.4 MN s per pulse, and
   a 900 t ship about 2.2 MN s. A 1 kg impactor at 84 km/s and a slug ratio of 12.4 gives at most
   `sqrt(mM) v`, about 0.30 MN s. At 9 kg it gives about 2.7 MN s before the bowl's losses. (Child's
   estimate.)
2. **The departure impactor's diameter against its hole.** The same ask gives the disk a footprint
   of about 0.89 m^2. A flat circular disk of that area is 1.06 m across, and the hole is "about
   1 m". Please give the flown diameter, the hole's diameter, and the clearance. If the disk does
   not fit, that is a correction to the text and not only to the figure.
3. **Where the departure charge sits.** The text says "at the bowl's focus". The plates caption says
   1.5 focal lengths from the floor. A paraboloid's focus is 1 focal length from its floor. Please
   pick wording that fits both, such as "on the bowl's axis, 1.5 focal lengths from its floor". The
   child will copy it.
4. **The headline departure's slug ratio.** `docs/snow_charge_answers_from_impact_sim.md` ran the
   departure bowl at 12.4. Please confirm the value the 9.86 R_sun headline flies, with its source.

## Asks, in priority order

1. **New figure: the aim at the Sun bore (essential).** Suggested name `charge_pusher_aim`. A flat,
   face-on target drawn to scale, looking down the bore:
   - the bore, 0.25 m in radius
   - the 40 cm disk, centered, with its 5 cm of clearance marked
   - the per-axis error allowance of 1.36 cm, drawn as a 1-sigma circle at the center and labeled
     as a requirement: one clip in a thousand
   - a second, faint disk outline offset by 5 cm, just touching the bore, labeled as the clip

   Beside it, a small bar can split the allowance. The network's own error at the train's ends
   takes 1.3 cm of the 1.36 cm (`sec:sun_wave_ranging`). Please say how the two combine, since a
   root-sum-square and a straight sum leave very different remainders. Draw the bar only if that is
   clear.

   Add the departure hole as a second target, at the same scale, only if fact 2 is settled and the
   parent prints a tolerance for it. Otherwise leave it out and say so in the answer. Do not
   estimate one for the figure.

2. **Redraw `charge_pusher_pulse` as two rows (essential).** The text uses this figure to argue that
   the departure bowl works because the merged gas drifts more slowly than it expands. The figure
   shows only the flat push plate, and shows no drift.
   - **Row 1, the push, three frames:** the sheet approaches, the merged gas expands, and the gas
     loads the plate while the spring takes the kick. Keep 28 kg, about 200 kg, 99 km/s, 137 GJ,
     7.3 against 2.8 MN s, 0.64 GPa, 7.35 MN s and the 2 m standoff.
   - **Row 2, the departure bowl, three frames:** the impactor comes through the hole at 130 deg, the
     fireball expands while its center drifts along the impactor's line, and the gas reaches the
     bowl and leaves along the axis.
   - In row 2's middle frame draw two arrows with lengths in the true ratio, drift against
     expansion. On the figure's own momentum estimate the ratio is about `sqrt(m/M)`: 0.38 at a slug
     ratio of 7, and 0.28 at 12.4. Drift is smaller but not negligible, so do not label it "small"
     or "negligible".
   - Drop the footer line. It repeats the frames.

3. **A 3D cutaway of the departure bowl (essential, the only 3D).** In section, the hole in panel (b)
   of `charge_pusher_plates` looks like a break in the bowl. A cutaway shows it as a round hole in a
   continuous surface. Show:
   - the bowl as a paraboloid with its near quarter cut away, and the cut edge in the plate's gray
   - the round hole with its collar, on the ship's side
   - the impactor's 130 deg line passing through the hole to the charge
   - the charge on the axis, and the thrust arrow

   Leave out the ship and spring, or draw them as a faint outline. Put no dimensions on it. The
   scaled section keeps those. It can sit inside panel (b), in the empty space between the drawing
   and the note, or be a separate `charge_pusher_bowl_cutaway` if that space is too small to read at
   the child's `\linewidth`.

4. **Thin out `charge_pusher_loop` (useful).** It fills most of a page and its text prints small.
   - Cut each of the six notes to one short line. The parent's list and the child's Section 2 carry
     the numbers. Suggested: (1) Push at 400 km, 99 km/s. (2) Methalox turn at apoapsis. (3) Bowl
     departure, 10 days later. (4) Jupiter flyby, ship and disks split. (5) Sun boost at 9.86 R_sun,
     disks head-on. (6) Sheets return to Earth, 3.276 yr.
   - Use the space to enlarge the type. Aim for at least 7 pt when printed 6.5 in wide.
   - In the inset, badge 1 sits on the departure track. Move it to the start of the push.
   - "Earth at return" runs into the ship's blue path. Move it clear.
   - In the key, "Jupiter-only return: no dive, the backup" becomes "Jupiter-only return: no dive".
     The child presents that arc as its first two milestones, not as a backup.
   - The map, inset, timeline, colors and badges stay. The orbits are coplanar in the model, so no
     3D here.

5. **Small fixes to `charge_pusher_plates` (essential, small).**
   - (b) The "hole ≈ 1 m, 1 t collar" label overlaps the dashed bowl, and "130°" sits on the
     fireball. Move both clear.
   - (b) Correct "about 1 kg" if fact 1 confirms it is wrong.
   - (c) The note says the disk "enters the bore from the plate side". The drawing brings it in from
     the ship's side. Make them agree.
   - (c) The arrowheads on the 5 cm dimension overlap. Put them outside the gap.

## Tool: still SVG

Keep the current pipeline: a Python generator in `todos/figures/` using `svgkit.py`, then Inkscape
to PDF. For the cutaway, compute the 3D points in the script, project them orthographically, and
write the result as ordinary 2D SVG paths:

- Sample the paraboloid `z = r^2 / 4f`, with the depth equal to half the diameter, on rings and
  meridians.
- Find the hole by intersecting the impactor's line with that surface, so the 130 deg geometry is
  computed and not drawn by eye.
- Fill the surface patches back to front, in two or three flat gray tones chosen by their facing.
  Draw the rim, the cut edge and the hole as strokes on top.

This stays vector, matches the other figures' fonts and colors, and regenerates when a number
changes. Blender would give a raster image in a different style and a second toolchain. TikZ or
Asymptote could do the job, but would add a second drawing system for one figure.

## Checks before sending back

- View each exported PDF at 6.5 in wide, not only the SVG. The child prints the PDF.
- No label touches a line, another label or a fill it does not belong to.
- The figures still read in grayscale.
- Every number on a figure is printed in the parent's text, or its source is given in the answer.

## What to send back

`docs/figure_visual_answers_for_child.md`, with the four facts and their sources, the final file
names, any caption changes, and any ask declined with the reason.

## What the child will do with the answers

Copy the SVG and PDF files into `images/` unchanged. Print the aim figure where the paper raises the
aim question, with one or two sentences giving the 1.36 cm requirement. Rewrite the pulse caption for
two rows. Correct the "focus" wording and, if needed, the departure impactor's description.
