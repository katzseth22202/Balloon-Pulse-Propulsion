# Figure visuals: answers for the child (`puffsats_for_datacenters`)

Answers 2026-12-22 to `docs/figure_visual_asks_for_parent.md` at child `658fa79`, copied into this repo
as `docs/figure_visual_asks_from_child.md`. **Written to be copied into the child's `docs/`.**

All five asks are done. Copy these down unchanged, SVG and PDF each:

| Ask | File in `images/` | Height at 6.5 in wide | Smallest type |
|---|---|---|---|
| 1. Aim at the Sun bore (new) | `charge_pusher_aim` | 3.3 in | 7.5 pt |
| 2. Two-row pulse | `charge_pusher_pulse` | 4.3 in | 7.2 pt |
| 3, 5. Plates, with the cutaway in panel (b) | `charge_pusher_plates` | 4.8 in | 7.1 pt |
| 4. Loop | `charge_pusher_loop` | 5.7 in (was 6.7) | 7.0 pt (was 4.7) |

## The four facts

1. **The departure disk is 15.6 kg.** Neither 1 kg nor 9 kg was right. The companion's headline ledger
   gives a 2.020 MN s pulse at a slug ratio of 12.43 and an exhaust speed of 10.42 km/s, so
   m = 2.020e6 / (12.43 x 10 425) = 15.6 kg, on 194 kg of charge. That is our rerun of
   `src/disk_train_aim.py`, `price(HEADLINE_X12, ...)`, at aim `4f13f3c`, whose headline is
   `Katz_thin_disk_charge_aim_2026`. The simulation's own departure run used 15 kg
   (`Katz_snow_charge_2026`). "About 1 kg" was the Sun disk's mass. "About 9 kg" was the simulation's
   bare-hit case at a slug ratio of 20 (`Katz_fast_growth_wave_2026`).
   - The disk is graphite, about 14 mm thick and 31 kg/m^2. It brings 55 GJ and 1.31 MN s.
   - `sqrt(mM) v` is 4.6 MN s against the flown 2.02 MN s. The gap is the disk's momentum against the
     thrust, the gas the bowl does not catch, and the bonds. So do not print `sqrt(mM) v` as an
     estimate of this pulse, as the push's caption does for its own.
2. **The disk is 0.8 m across and fits the hole.** The hole is 1 m across, so the clearance is 10 cm all
   round (`BOWL_DISK_RADIUS = 0.4`, "threads the hole with 10 cm to spare", simulation
   `fast_wave.py`). The 0.89 m^2 is not the disk's area. It is the slanted footprint of the 0.50 m^2
   disk on the bowl's far wall, struck at 34 deg. No correction to the text is needed.
   - The 10 cm holds for a hole that is round along the disk's path, as the cutaway draws it. The path
     is 17 deg off the wall's normal, so a circle cut square to the wall would leave 7.8 cm the short
     way (our geometry).
3. **The charge is on the bowl's axis, 1.5 focal lengths from its floor.** The focus is 1 focal length
   from it. The parent's text now says so. The simulation ran 1.5.
4. **The headline departure flies a slug ratio of 12.43.** Print 12.4. Same source as fact 1. The
   4 R_sun headline flies 12.20.

## The asks

1. **Aim: done, with a triangle in place of the bar.** The errors combine as a root-sum-square
   (`dispersion_budget` in the companion), so sqrt(1.36^2 - 1.3^2) = 0.4 cm is left for the disk's drift
   between its last fix and the hit, and for the ship's unpredicted motion. A bar would have shown
   0.06 cm. A right triangle with those sides is the root-sum-square itself. The parent now prints the
   0.4 cm in `sec:sun_wave_ranging`.
   - Panel (b) was added. It draws the center of the bore enlarged, with 1000 disk centers at the
     required spread, and one of them clips. The dots are a drawn distribution, not simulation output.
   - **Declined: the departure hole as a second target.** The parent prints no tolerance for it. It
     prices that aim only as guidance mass (`sec:charge_pusher_open`).
2. **Pulse: done, two rows of three, no footer.** In row 2's middle frame the fireball's radius and its
   center's displacement are both to scale, and the same two lengths are repeated below as arrows. The
   ratio `sqrt(m/M)` is exact, not approximate. The center drifts at v/(1+k) = 6.3 km/s and the gas
   expands at v sqrt(k)/(1+k) = 22 km/s (rms), which divide to 1/sqrt(k) = 0.28.
   - **One limit to keep in the child's text.** The simulated bowl is axisymmetric. It carries the
     drift's share along the axis and leaves out the share across it. The parent lists that as open.
3. **Cutaway: done, inside panel (b).** The hole is where the 130 deg line meets the paraboloid, solved
   in the script. The hole, disk and collar's place are true size. The collar's height and the wall's
   thickness are drawn for legibility. Only the charge and thrust are labeled.
4. **Loop: done.** Every item as asked, with three choices to know about.
   - "Earth at return" does not fit clear of the lines at 7 pt, so it moved to the key, with the open
     circle.
   - The ship's and the disks' arcs are also named on the map. Their blue and red are the same gray in
     grayscale.
   - The map's radial scale now has one slope through 1 AU, so the arcs no longer kink there.
   - Step 1's badge sits at the start of the push. The inset exaggerates the two altitudes to make room.
5. **Plates: done.** Labels are clear, the mass is corrected, note (c) now says "from the ship's side",
   and the 5 cm arrows are outside the gap. The type went from 4.8 to 7.1 pt, which shortened the notes.

## Changes the child needs

- **Sec. 1, "A plate, not a nozzle":** "bowl-shaped plates that hold the charge at their focus" becomes
  "bowl-shaped plates that hold the charge on their axis".
- **Sec. 2, "The departure":** "Compact impactors thread a hole about 1 m across and strike a charge at
  the bowl's focus" becomes:

  > Graphite disks of \SI{15.6}{\kilogram}, \SI{0.8}{\meter} across, thread a hole about \SI{1}{\meter}
  > across. Each strikes a charge 12.4 times its mass on the bowl's axis, 1.5 focal lengths from its floor.

- **Plates caption, end of (b):** add "Below, the same bowl is drawn in three dimensions with its near
  quarter cut away, to show the round hole and its collar."
- **Aim caption:** the parent's `fig:charge_pusher_aim` can be cut to its first four sentences and (b).
- **Pulse caption:** the frames are renumbered, so the old one no longer matches. A short version:

  > One pulse on the push plate (top, not to scale) and one in the departure bowl (bottom, bowl, hole and
  > disk to scale), thrust up. An impactor of mass $m$ and speed $v$ that gives its energy to a charge of
  > mass $M$ sets the gas expanding with momentum near $\sqrt{mM}\,v$. On the push that is about
  > \SI{7.3}{\mega\newton\second}, against the sheet's own \SI{2.8}{\mega\newton\second}. The flown pulse
  > is \SI{7.35}{\mega\newton\second}, set by the simulated law. In the bowl the merged gas keeps the
  > disk's momentum, so its center drifts (red) while it expands (orange). The drift is
  > $\sqrt{m/M}=0.28$ of the expansion, and the arrows are drawn in that ratio. The simulated bowl carries
  > the drift along the axis but not across it~\cite{katz2026aim}.

- **Page count:** in a scratch build of child `658fa79` with all four figures at `\linewidth`, the paper goes
  from 6 pages to 7. The new aim figure is most of that, and the references move to page 7.
- **Loop caption:** no change needed. The numbers cut from its notes are in the child's Section 2.

## What the wrong mass had reached in the parent

- `sec:stream_monitoring` gave a departure disk 1 kg and under a tonne of TNT. It is 15.6 kg, 55 GJ and
  13 t of TNT, and 14 mm thick rather than 2.8. The conclusion stands, that none reaches the ground.
- `sec:charge_pusher_abort` gave a missed disk's kick on the ship as 0.8 to 1.6 MN s. It is 1.3 to 2.6,
  or 1.5 to 2.9 m/s.
- `docs/errant_departure_impactor_asks_for_impact_sim.md` (S49, still open) carries a dated correction.

## Checks

Every PDF was viewed at 6.5 in wide in color and grayscale. A script (`check_labels.py`) confirms no
label overlaps another label, a drawn line or the canvas edge.

## Regenerating

In the parent's gitignored `todos/figures/`: `make_charge_pusher_aim.py`, `make_one_pulse.py`,
`make_charge_pusher_plates.py` (with `bowl_cutaway.py`) and `make_charge_pusher_loop.py`, sharing
`svgkit.py`. The cutaway needs `numpy` and `shapely`, and `check_labels.py` needs `pillow`.
