# Figures: answers for the child (`puffsats_for_datacenters`)

Answers 2026-12-06 to `docs/figure_asks_for_parent.md` at child `b42f5e3`, copied into this repo as
`docs/figure_asks_from_child.md`. Parent `da0d965` plus the commit that adds this file. **Written to
be copied into the child's `docs/`.**

All four figures are drawn. Copy each SVG and PDF from the parent's `images/` unchanged.

| Ask | Parent files | In the parent paper |
|---|---|---|
| 1. Three plates | `images/charge_pusher_plates.{svg,pdf}` | `fig:charge_pusher_plates`, in `sec:charge_pusher_cycle` |
| 2. Cycle trajectory | `images/charge_pusher_loop.{svg,pdf}` | `fig:charge_pusher_loop`, in `sec:charge_pusher_cycle` |
| 3. One pulse | `images/charge_pusher_pulse.{svg,pdf}` | `fig:charge_pusher_pulse`, in `sec:charge_pusher_cycle` |
| 4. Fleet growth | `images/fleet_growth.{svg,pdf}` | not printed (the parent does not print milestone 1's growth) |

The parent's captions are in `templateArxiv.tex` beside each `\label`. Item 4 has no parent caption.
A suggested one is below.

## The disk and the bore (item 1's "settle first")

- **The disk is 40 cm across** (radius 0.1995 m), 1 kg, about 8 kg/m^2: 2.8 mm of graphite plus its
  pod. This is the disk the impact simulation ran (`docs/thin_disk_wide_charge_answers_from_impact_sim.md`).
- **The bore is 0.25 m in radius**, 0.50 m in diameter. The simulation defines the clearance as
  `max(0.25 m, R_c) - R`, so 0.25 m is a radius. The charge is 1.2 x 0.1995 = 0.239 m in radius,
  20 kg and about 11.7 cm deep. Clearance from the disk's rim to the bore is 5.05 cm, and the disk
  is struck whole to 4.0 cm off center.
- The parent's two "0.5 m across" lines (in `sec:charge_pusher_depth`, the disk's exposure, and in the
  Parker carbon--carbon paragraph) were stale. They described the earlier, wider disk that the impact
  simulation's CME-drift run used. The parent now prints 40 cm and writes the bore as "0.25 m in
  radius" in both places it is named. Its sunlight and CME drifts are rescaled to the 40 cm disk with
  the simulation's own force law, which is linear in area at fixed mass. Every drift falls 31 to 36%.
  The edge-to-face area ratio is 112, not 139. The worst case is 9 m/s and 16 km, which needs about
  15 g of cold gas, inside the 25 g carried. No conclusion changes. The child's text quotes none of
  these numbers, so nothing needs copying down.

## Premise corrections

- **The Sun bowl has a bore, not "no hole".** The disk enters through an on-axis bore from the plate
  side, as the departure's impactor does (impact simulation, `docs/snow_charge_answers_from_impact_sim.md`),
  and strikes the charge seated in that bore. What the Sun bowl lacks is the departure bowl's
  off-axis 1 m hole and its collar. Panel (c) draws it that way. The paper's step 5 says "a bowl
  like the departure's but without the hole", which means the side hole.
- **The Sun ship releases 384 t of sheets, not 392.** 392 km/s is the disks' closing speed. The
  trajectory figure prints 384 t.
- **Panel (c) shows a design gap.** A disk arriving head-on along the axis has to pass the ship and
  spring ahead of the bowl. The figure draws that structure clear of the axis, and the caption says
  it has not been designed. If the child's aiming section leans on this geometry, it should say so too.

## What the drawings fix that the text left open

- **Departure bowl size.** Drawn at the push plate's 9.5 m radius, depth equal to the radius
  (focal length 2.375 m), charge at 1.5 focal lengths (the 9.86 R_sun loop; 4 R_sun holds it at 2.5).
  That geometry reproduces two printed numbers independently: a bare impactor at 130 deg leaves the
  mouth 2.4 m inside the rim (paper: 2.5 m), and at 122 deg it just grazes the rim (paper: "holds
  while the stream stays steeper than 122 deg"). The hole sits about 3.1 m off axis.
- **The pulse in item 3 is the growth push.** m = 28 kg, M = about 7m = about 200 kg,
  v = 99 km/s. Then mv = 2.8 MN s and sqrt(mM) v = 7.3 MN s, sqrt(M/m) = 2.6 times. The flown pulse
  is 7.35 MN s, the impulse two pulses a second need for 1 g on 1500 t. The estimate lands within 1%
  of it, but the caption says the simulated law, not the estimate, sets the charge. The estimate
  leaves out the bonds' 12% and the gas that misses the plate. With the exact form v sqrt(m(m+M)) it
  gives 7.8 MN s.
- It is a separate figure rather than a fourth panel of item 1, because item 1 is already three
  panels across the page.

## Placement notes

- Item 2's caption points at `sec:why_sun_dive` for the Jupiter-only return. In the child that is
  `sec:no_sun_loop`.
- Item 2's six step badges follow the parent's six-step list in `sec:charge_pusher_cycle`. If the
  child's `tab:three_burns` numbers the burns differently, say so in the caption rather than
  editing the figure.

## Suggested caption for item 4

> Fleet mass from one seed, in multiples of the seed, for the four growth rates per
> three-synodic cycle of 3.276 years. The fleet multiplies once per cycle, when a wave comes home,
> so each curve is a staircase. Milestone 1 grows 1.08 times per cycle, the Jupiter-only chain
> 1.65, the Sun dive 3.24 at 9.86 solar radii and 4.84 at 4 solar radii. After six cycles
> (19.7 years) these are about 1.6, 20, 1,200 and 13,000 times the seed.

## Regenerating

The generators are parent scratch, gitignored, in `todos/figures/` (`make_charge_pusher_plates.py`,
`make_charge_pusher_loop.py`, `make_one_pulse.py`, `make_fleet_growth.py`, sharing `svgkit.py`).
Each SVG's header comment names its script. If a number changes, the parent reruns the script and
re-exports; the child copies the new files down.
