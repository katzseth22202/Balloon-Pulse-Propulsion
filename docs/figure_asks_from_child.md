# Figures: asks for the parent (`Balloon-Pulse-Propulsion`)

Raised 2026-12-06 against child `afbba74`. The child has no figures. The parent clone the child can
read is GitHub `main` at `da0d965` (2026-11-17), so if anything below is already drawn or changed in a
later parent commit, say so. **Written to be copied into the parent's `docs/`**, so it repeats
context the parent already has.

Ground rules are the usual ones. If a premise here is wrong, say so rather than working around it.
Under the parent-first rule the child draws nothing itself. Each figure is drawn in the parent, and
the child copies the SVG and PDF down unchanged.

## Why the child needs new figures

The child is now a short paper on the charge-pusher Jovian dive (`sec:charge_pusher_cycle`) at
9.86 R_sun, written for two audiences: aiming/GNC specialists and people who can judge whether the
pulses are survivable. None of the 21 SVGs in the child's `images/` show that design. They show the
argon skirt, the pulsed nozzle, the rod-and-port plug and the old Jupiter loop. The parent's
`jovian_dive_loop.svg` (last changed `88fb3c5`, 2026-10-03) is the magnetic-nozzle version at
4 R_sun, closing at 617 km/s with a 35.04 km/s gain, so it is stale too.

## Asks, in priority order

1. **The three plates, side by side (essential).** One figure, three panels, each a side section.
   - (a) The flat push plate on its gas spring. A Kapton sheet overtakes along the thrust axis and
     strikes a polyethylene charge held a few meters off the plate. Show the steering packages on
     their Kevlar strands passing outside the plate's 9.5 m rim.
   - (b) The departure bowl (depth half its diameter), the second face of the same sprung assembly.
     A compact impactor arrives at 130 deg from the ship's side, threads the ~1 m hole and strikes the
     charge at the focus. Mark the tilt the ship uses to turn the bowl's line onto each impactor.
   - (c) The Sun bowl, with no hole. A graphite disk arrives head-on along the axis and strikes the
     charge in the bore, with its central pod and sunward brow.

   Each panel shows the thrust direction and the expanding fireball. Mark only the dimensions the
   text cites. This replaces `puffsat_collision.svg`, whose panels show the argon skirt and a nozzle.

   *Settle first:* panel (c) needs the disk's diameter and the bore's size. Line ~3031 says the disk
   is 40 cm and sits in a "0.25 m bore", which only gives the 5 cm clearance if 0.25 m is the radius.
   Line ~3043 says the disk "is 0.5 m across". Please say which is current and label the bore as a
   radius or diameter.

   *Child placement:* top of `sec:three_burns`, referenced from the introduction's "A plate, not a
   nozzle" paragraph and from `tab:three_burns`.

2. **The cycle trajectory (essential).** A top-down view of Earth -> Jupiter -> Sun -> Earth at
   9.86 R_sun with a 60 km/s return, redrawn from `jovian_dive_loop.svg`. Mark where each burn
   happens: the push at 400 km, the methalox turn at apoapsis, the departure at periapsis ten days
   later, the carrier burn at Jupiter that puts the disks on the retrograde dive, the head-on Sun
   boost at perihelion, and the release of the 392 t of sheets. Show the two Earth streams coming home
   ten days apart (87 and 60 km/s). If it reads clearly, add the Jupiter-only return as a dashed path.
   Keep the parent's honest caption convention (schematic conics, compressed radial scale).

   *Child placement:* end of the introduction's first paragraph, which walks the loop in prose.
   `sec:no_sun_loop` would reference the dashed path.

3. **One pulse, step by step (useful).** A short strip in four or five frames: impactor approaching,
   impact on the charge, the merged fireball expanding, the fireball against the plate, the spring
   compressed. Label the momentum argument: an impactor of mass m giving its energy to a charge of
   mass M sets it expanding with momentum near sqrt(mM) v, which is sqrt(M/m) times its own. Use one
   real pulse's m, M and v (the parent's choice of which burn). If the parent prefers, this can be a
   fourth panel of figure 1 instead of its own figure.

   *Child placement:* the introduction's "A plate, not a nozzle" paragraph, where sqrt(mM) is
   introduced, and later the coupling question's section.

4. **Fleet growth over time (optional, low priority).** Fleet mass against years for the four
   growth rates the child prints: milestone 1 at 1.08, the Jupiter-only loop at 1.65, the dive at
   3.24 (9.86 R_sun) and 4.84 (4 R_sun), each per 3.28 yr, on a log axis from the same seed. The
   tables already carry these numbers, so skip this if the parent has no use for it.

   *Child placement:* `sec:no_sun_loop`, beside `tab:no_sun_loop`, or the introduction's "Why dive at
   the Sun" paragraph.

## Not asked for

- A drawing of the sheet's electronics on their strands. The child cut that paragraph to two
  sentences instead. Panel 1(a) shows the strands, and that is enough.
- `plate_aiming.svg` may still fit the child's aiming section if its plate is updated to the bowl.
  The child will ask separately once that section is written.

## What the child will do with the answers

Copy each SVG and PDF into `images/` unchanged, add the figure at the placement above, and use the
parent's caption, trimmed only where it points at parent sections. The answer to the disk-size
question in item 1 also goes into the child's aiming section, which is on hold until it lands.
