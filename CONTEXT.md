# PuffSat Pulsed Propulsion

Canonical language for the *Aim Is All You Need* white paper and its companion
control simulation. These are the project-specific terms that recur across the paper,
the edit backlog (`updates_back_to_paper.md`), and the design discussions. Definitions
are tight and opinionated: where several words exist for one idea, one is canonical and
the rest are listed as aliases to avoid.

## Language

### Core propulsion

**PuffSat**:
A small expendable projectile (gas-generating or solid) sent to collide with a moving
rocket and transfer momentum for pulsed propulsion.
_Avoid_: pellet, slug (those evoke the pellet-beam prior art the paper distinguishes
itself from).

**Pusher plate**:
The momentum-buffer surface on the main craft that the PuffSat gas or solids strike,
mounted on a shock absorber. About 5 m wide in the near-term design, where it doubles as
a debris shield.
_Avoid_: target plate, impact plate.

**Escape delivery**:
The recommended Earth-delivery route: a long staging ellipse followed by an inward
apogee injection onto a hyperbola whose periapsis is the payload encounter.
_Avoid_: treating a tangential escape burn at apogee as an inward return; calling
its injection part of the fine-control budget. Decision: [ADR-0018](docs/adr/0018-escape-delivery-with-periapsis-reserve.md).

**Disposal reserve**:
The prograde velocity increment reserved for each functioning dry-mass package
after detachment near periapsis, additional to its approach and attitude-control allowance.
_Avoid_: crediting the reserve to failed hardware or to the delivered payload.

**Downkick**:
The downward component of the impulse a descending PuffSat transfers to the target
rocket during interception.
_Avoid_: treating the PuffSat's downward velocity as the rocket's acquired downward
velocity; equating the incoming flow direction with the delivered impulse direction.

**Rocket-frame inflow angle**:
The angle of the arriving PuffSat's velocity relative to the target rocket, measured
below the rocket's local forward direction.
_Avoid_: conflating it with the PuffSat's Earth-frame flight-path angle or the plate's
required tilt.

**Passive missed-intercept disposal**:
A PuffSat's disposal outcome established by its trajectory before interception,
without requiring a successful interception or a later command, burn, or release.
_Avoid_: treating disposal of an intact failed PuffSat as proof that every fragment
from a breakup follows the same disposal trajectory.

**Water- or argon-injected pusher plate**:
The preferred candidate for the overtake leg, supplied with carried water or argon that
mixes with an overtaking PuffSat's flow near the plate and becomes pressure-driven exhaust.
The injected mass is bulk reaction mass, distinct from a thin protective coating.
`sec:growth_ledger` flies argon. Since 2026-10-06 the flown design is the **spray cup**
(`sec:spray_cup`); the ceiling and the early water results in `sec:water_injected_overtake`
are kept as background. Short form after first use: "the injected plate".
_Avoid_: treating it as an unaugmented plate; calling the injectant only a coolant;
calling k = 9–10 a computed optimum or the greater-than-fifteen delivery target a
simulated result; "water-injected pusher plate" as the device name (retired 2026-10-04,
since argon is the headline injectant). The cite key `Katz_water_injected_plate_2026` and the
label `sec:water_injected_overtake` keep "water": the cite names the companion document's
real title, and the label is internal.

**Spray cup**:
The injected plate as the impact simulation sized it (ADR-0055 there; paper ADR 0025): a
maraging bowl of depth over diameter 0.25-0.30, 20 m across, with a 2 m straight skirt, argon
sprayed into a diffuse cloud ~4 m deep standing ~1 m off the floor. Flies first, at
**η_jet = 0.60** (0.57 unmixed downside, 0.67-0.71 fully mixed). η_jet here is all-in: it
already charges the PuffSat's water bonds, so the ledger runs it with no separate toll and
takes energy efficiency η = η_jet².
Its pitch film is carried as launched mass (ADR 0026): 6 kg per 12 MN s pulse vapor-shielded,
the headline; 33 kg unshielded, the worst-case row. A push is ~1060 pulses.
_Avoid_: comparing it to "the paper's 0.775" (that is the magnetic nozzle's literature target);
the plate the ledger flew before was η = 0.7, i.e. **η_jet 0.84**, called "the earlier plate".

**Plug (overtake)**:
The later overtake design: each PuffSat sphere buries itself in a wire-held argon-ice plug
ahead of the bowl. η_jet ~0.70 (estimate carried from 2-D). Needs millimeter last-100-ms aim
and more enclosure; not yet run in the deep bowl.
_Avoid_: confusing it with the head-on chamber's plug, now 10 kg of frozen methane in a polyethylene can per 2.5 kg of rod (`sec:chamber_shape`; the foam plug of `sec:material_chamber_plug` is the hydrogen worked example).

**Skirt (spray cup)**:
The straight wall continuing the bowl's rim toward the gas. Fixed to the **vehicle** on its own
frame; the floor slides inside it like a piston, behind a sprung segmented seal. A thin
maraging liner in a **carbon** hoop wrap (16 t), sized to 0.7% hoop strain. Carbon, not aramid:
a strain-sized wrap's mass goes as density over modulus (aramid 43 t vs carbon 32 t on the same
skirt).
_Avoid_: drawing the skirt attached to the floor (a rigid joint takes a 1-3 GPa ρcΔv wave);
calling the wrap Kevlar.

**Alumina barrier (plate face, chamber shell)**:
A sub-micron dense alumina film between steel and pitch, sputtered or ALD-grown after the final
480 C age, to keep atomic hydrogen out. Required on the maraging 300 plate floor and skirt liner
(maraging is "extreme" in NASA/TM-2016-218602); defense in depth on the chamber's Cr-Mo shell;
required for the chamber's maraging-band fallback. Anchor: Levchuk 2004 (1 um alpha-alumina, up
to 1000x lower deuterium permeation). Untested under pulsed atomic hydrogen; that test is owed.
Fallback if unqualified: A-286 / NASA-HR1 / 718 (1038 C) face, which clears the 0.89 GPa merged
pulse but not a failed merge, so merge monitoring becomes a primary safety system.
_Avoid_: "maraging 300/350" (300 only, since 2026-10-06); calling the pitch film a hydrogen barrier.

**Merge (structural requirement)**:
The merged pulse (0.89 GPa, ~36 us rise) keeps the plate floor out of tension; an unmerged pulse
(2.5-4.1 GPa, 0.5 us rise) kills it in fatigue within 0-1053 pulses. So a failed merge must be
detected and the push stopped within a few pulses, and the face pressure must rise over at least
one stress-wave round trip of the floor (~10 us for 30 mm).

**Sprung mass (spray cup)**:
The floor plus the hoop wrap on its steep band, 134 t of the 150 t plate; the skirt (16 t) is
not sprung. Pulse size `J ≈ 8 m_s ν s` uses this mass: 12 MN·s at 4 Hz on 2.8 m.

**Medusa-style sail**:
A flexible pusher mounted *behind* the rocket on shock-absorbing struts. Because it sits
behind, its struts carry **compression** (and can buckle), unlike real Project Medusa's
front-mounted **tension** sail.
_Avoid_: calling ours simply "Medusa" without the behind/compression qualifier.

**Buffer invariant**:
The relation `m·s ≈ M a T²/4` tying buffer mass `m` and absorber stroke `s` for craft
mass `M`, acceleration `a`, and pulse period `T = 1/f`. The shared law behind both the
rigid plate (short stroke, heavy or high-frequency) and the Medusa sail (long stroke,
light).

**Fudge factor (`f`)**:
The energy-loss factor in the PuffSat-to-rocket mass-ratio law (`eq:PuffSat_ratio`): the
axial momentum a gas pulse delivers to the pusher plate as a fraction of the
full-capture, perfect-bounce ideal. Ranges `0.5` (perfectly inelastic, gas sticks) to `1`
(perfectly elastic, gas rebounds and pushes about twice as hard), and below `0.5` if some
gas misses the plate. The paper selects `f = 0.8`. A preliminary single-code hydrodynamic
simulation (companion repo `puffsat_impact_simulation`) finds `f ≈ 0.8` reasonable across
the 3.2–16 km/s gas-collision envelope; the same analysis finds **sideways spill** (gas escaping past the
plate edge, a.k.a. sideways escape; the geometric loss channel that pushes `f` toward and
below 0.5) subdominant in the LEO insertion band; the result is *not yet independently validated*, so
the paper cites it as plausible, not confirmed (see Flagged ambiguities).
_Avoid_: presenting `f = 0.8` as validated/confirmed; the symbol `f` also denotes pulse
frequency in the buffer invariant (`T = 1/f`), a distinct quantity; using `f` for the
prograde/retrograde collision-plus-nozzle case (that is **jet efficiency (`η_jet`)**, a
different quantity with a different failure mode); using `f` for the slug-augmented
head-on departure nozzle (that is **recovery (`e`)**, a collimation claim, not an elasticity one).

**Jet efficiency (`η_jet`)**:
The nozzle-side loss factor in the prograde/retrograde collision law (`eq:ve_general` in
`sec:jet_efficiency`): the mass-weighted mean *axial* exhaust velocity divided by the
loss-free gas speed `v_g`, both measured in the rocket frame over the whole expelled mass.
Cauchy-Schwarz and energy conservation bound it to `(0,1]`. It reaches 1 only if every gram
leaves at the loss-free speed in one direction. Its square is the fraction of available
collision energy represented by coherent axial momentum. This definition absorbs plume
divergence, exhaust-speed spread, radiation escaping before it can be turned, frozen-flow
(ionization/dissociation) losses, and mass the field fails to grip. Consequences: the optimal
mix is `m_rp = η_jet²/4`, i.e.
`(4/η_jet²) − 1` parts prograde to one retrograde, so **3:1 is the `η_jet → 1` endpoint of a
family, not a fixed number**; `v_e = η_jet² v_p / 2` at that optimum. Forward thrust vanishes
at the pass-through floor `η_jet = √m_rp` and reverses below it (0.5 at 3:1, 0.2 at 24:1).
Because a plate at any `f` still passes some momentum forward while a nozzle below its floor
produces net backward impulse, heavy dilution is the cheap insurance wherever the added
propellant is cheap. Values the paper pins implicitly: 0.77 (lunar cycle,
`sec:no_isru_rocket`), ~0.89 required (methalox rebuttal at its
$3200 pessimistic anchor), ~0.7 required (scale energy case). None is computed from a nozzle
model; all are requirements, in the same sense as the radiative-escape budget of
`sec:minimum_nozzle`. Published anchors (2026-09-03): Ahedo & Merino's plume efficiency
of 0.63-0.83 (power-like, so its square root bounds `η_jet`) gives a divergence-only ceiling
near **0.79-0.91**; their model is collisionless, electron-magnetized, current-free and
low-β, so it anchors rather than settles. Hyde's 2D MHD **solenoid returns 0.65**, the
geometry-matched **upper bound** -- Table 2.1's column is Nakashima's *plume efficiency*
(Eq 2.8, `sum m*v_z / sum m*|v0|`), a collimation ratio, **not** the `η_th` that equals our
`η_jet`. Only Schilling's **0.34** is `η_th` (Eq 2.10, `m*v_z/sqrt(2mE0)`, which *is*
`<v_x>/v_g`), and it sits below our 3:1 floor. But his plume is a drift-free exploding target,
so his **reflection baseline** is 0.50 and he reached 68% of it, against our 0.775 at 83% of
0.93. **No published solenoid result states `η_jet` itself for a pulse like ours.** One named
component of `η_geom` is now retired: see **detachment**.
_Avoid_: conflating with the **fudge factor (`f`)**; calling `η_jet` an efficiency in the power
sense; treating 3:1 as a validated optimum rather than the loss-free endpoint; conflating with
**recovery (`e`)**, which scales the impulse *after* the momentum debit and so has no floor.

**Recovery (`e`)**:
The third efficiency, and the steep axis of the Jupiter-only 30-year growth table
(`sec:jupiter_only_growth`, companion ADR `0013`). The fraction of the *ideal collimated
impulse* a real magnetic nozzle delivers on the slug-augmented head-on departure burn:
collimation, geometric capture and plasma coupling lumped into one number.
`v_e = e · w · (√(1+k) − 1) / k`, where `w` is closing speed and `k` the slug ratio.
Distinguished from the other two on purpose:
- vs **jet efficiency (`η_jet`)**: `η_jet` scales the jet *before* the incoming-momentum debit
  is subtracted (`v_e = η_jet v_g − 2 v_p m_rp`), which is why it has a pass-through floor at
  `√m_rp`. `e` scales the whole net impulse, debit already inside the bracket, so **`e` has no
  thrust-reversal floor**: any `e > 0` still pushes forward. The `e = 0.25` row of the growth
  table fails on *transport accounting* (the loop cannot pay its own costs), not on thrust
  reversal, and must not be described as a physics wall.
- vs **fudge factor (`f`)**: `f` is an elasticity claim about gas bouncing off a plate; `e` is a
  collimation claim about a plume. They coincide numerically only in the `k → 0` limit, which is
  why `astro_constants.STD_FUDGE_FACTOR = 0.8` is reused as the ideal-ceiling `e`. Different
  hardware claims. The `k -> 0` coincidence is arithmetic and does not select the
  overtake device; see **Water- or argon-injected pusher plate** and **Overtake leg vs head-on leg**.
ADR `0013` makes `e ≈ 0.3` the architecture's survival threshold and finds `f` worth about as
much as `e` (a 0.3 drop in `f` costs what a 0.2 swing in `e` does).
_Avoid_: quoting an `e` without the `f` it assumed, or vice versa; calling the `e = 0.25` row a
thrust floor; using `η_jet`'s 0.5 three-to-one floor as if it bounded `e`.

**Retrieval charge (`h`)** (named 2026-09-22, `sec:ntr_departure`):
The PuffSat mass spent bringing a spent departure chamber home, as a fraction of the departing
stack, paid every cycle. After the burn, PuffSats brake the chamber off its escape trajectory
and park it for the next wave (`sec:steel_chamber_service`). If the chamber is instead thrown
away each cycle, `h` is just the chamber's own mass fraction, so the same threshold answers both
cases. **Not yet priced.** It is one of the two numbers that decide the chamber-vs-reactor
departure; see **Nuclear thermal departure**.
_Avoid_: calling it "recovery". That word is taken by **recovery (`e`)**, and the chemistry
discussion also speaks of the dissociation store being "returned". The first draft of
`sec:ntr_departure` used "recovery charge" and Seth read it as chemical-energy recovery.

**Coupling factor (`φ`)** (named 2026-09-22, `sec:ntr_departure`, `eq:isp_coupling`):
The fraction of the *companion-modeled* exhaust speed a walled chamber actually delivers.
`Isp_eff(φ) = (1+k)/k · φ · Isp_true − w/(k g0)`. It sits on top of the companion's own
modeled losses (jet efficiency 0.64-0.73, 41-53% conversion at the 10,000 K cells), so `φ = 1`
means "the quasi-1D model is right", not "perfect coupling". Energy coupling is `φ²`.
Distinguished from the other efficiencies:
- vs **jet efficiency (`η_jet`)**: same position (before the debit, so it inherits the
  leverage), but relative to the companion model rather than to an ideal jet.
- vs **recovery (`e`)**: `e` scales net impulse *after* the debit and has no floor. `φ` scales
  before it, so a shortfall costs more effective Isp than its own size. A 10% `φ` shortfall
  costs hydrogen 19% of effective Isp (debit 985 s) and methane 15% (debit 391 s).
_Avoid_: quoting a `φ` threshold without the retrieval charge it assumed.

**Gas speed (`v_g`) vs effective exhaust velocity (`v_e`)**:
Two distinct quantities in `sec:dv_effective`. `v_g = 2 v_p √m_rp` is what the collision energy
alone allows, the speed the merged mass would carry if every gram left at one speed along one
axis. `v_e = η_jet · v_g − 2 v_p m_rp` is what the rocket actually gains per unit PuffSat mass
spent, after debiting the momentum the retrograde PuffSat brought in head-on. At the 3:1
optimum they differ by 2× (`v_g = v_p`, `v_e =
v_p/2`). Because `v_e` is a *difference* rather than a fraction, a fractional loss in `v_g`
appears roughly doubled in `v_e` at 3:1, and far more as `η_jet` nears the pass-through floor.
The retrograde share arrives externally, so total collision mass per final vehicle mass is
`[exp((1-m_rp) Δv/v_e) - 1]/(1-m_rp)`, not the conventional `exp(Δv/v_e) - 1`.
_Avoid_: calling `v_g` an "energy ceiling" on exhaust velocity; it ceilings `v_g`, not `v_e`.
That conflation produced a real error in `sec:methalox_rebuttal` (an assumed 25 km/s that
exceeded the 24 km/s ideal ceiling), corrected 2026-08-17.

**Impulse trim (mass-mismatch trim)**:
How a pre-placed transport formation absorbs the rocket plane's flight-day mass differing
from the mass the orbits were planned around (decided 2026-07-17 grill; lives at the end of
`sec:200_mile_high`). The formation is sized for the plane's **maximum takeoff mass**; every
lighter flight trims the delivered impulse *down*, since nothing already in orbit can add
impulse for a heavier plane. Three knobs in authority order: (1) **unit count** — withhold
surplus PuffSats (~1/N granularity; withheld units deorbit on their microthrusters or hold
for a later window); (2) **timing detune** — atomize early/late so the cloud arrives at the
plate off-shape, lowering the delivered momentum via the **fudge factor (`f`)**; fine vernier
only, because the impact sim's shape study (ADR-0028) finds `f` gently sloped and cliff-free
(max normalized sensitivity S ≈ 0.26 inside an *assumed* ±20% shape box) and the
timing-to-arriving-shape mapping (the deferred cloud-schedule study) is not yet simulated;
(3) **onboard ballast/fuel trim** — top off fuel or ballast toward the design mass and pump
fuel between tanks so the center of mass sits where the down-kick plate geometry
(`sec:pusher_plate_down_kick`) assumes it (Concorde trim-tank precedent, Rech & Leyman).
The retrograde deceleration formation inherits the same knobs with better information
(reentry mass is fixed at takeoff).
_Avoid_: presenting timing detune as a large-authority knob or quoting its S value without
the assumed-shape-box caveat; "axially symmetric mass distribution" (the requirement is the
center of mass on the impulse line through the impact point, not full symmetry).

**Magnetic nozzle**:
A magnetic field that redirects the conductive collision plasma with no material contact,
so there is no ablation and no thermal-fluence size floor. The plasma cooperates only when
it is hot enough to be a near-perfect conductor (high magnetic Reynolds number `Rm`), so a
magnetic nozzle is a *high-energy-regime* tool: favored near the Sun (fully ionized,
`Rm ~ 10⁷`), not at LEO insertion (weakly ionized gas, where a material plate wins). Used
two ways with opposite energy goals. In **propulsion** (near-Sun chamber,
`sec:periapsis_challenges`) it *reflects* the plasma near-elastically to redirect momentum
for thrust; the field is a conservative spring, and the momentum floor still reacts as J×B
on the coil. In the **Straw Way power plant** it *guides* the plasma (a ~90° turn from the
vertical tube into a horizontal, km-long MHD channel) so its kinetic energy can be
*extracted* as electricity; here braking the plasma is the point, not conserving its
momentum.
Coupling has **two** sides and the paper long argued only one. `Rm` measures **grip**;
**detachment** measures **release** (see its own entry). Pushing `Rm` up is what the design
does on purpose, and that is exactly the knob Hoyt says causes the dominant steady-state loss.
_Avoid_: implying it removes the momentum/mass floor (it removes ablation only); conflating
the propulsion "reflect for thrust" role with the power-plant "guide-then-extract" role;
arguing `Rm` upward without saying how the plume gets loose again.

**Wall-cap energy density (the argument that picks the working fluid)**:
How much energy a kilogram of slug can hold at the temperature a wall survives. A walled
nozzle's exhaust speed is `w/sqrt(1+k)`, and `k` is set by this number, so it decides
everything. At 10,000 K, solved by the companion: **hydrogen 320.8 MJ/kg**, methane 136.8,
ammonia 95.2, water 69.4. Helium is 31 and unsolved. The paper-side estimates were 338 /
143 / 98 / 72, high by 3 to 5%. Hydrogen holds five times water because it has 992 mol of particles per kilogram
after dissociation and parks 214 MJ/kg in H-H bonds, which is storage that costs no
temperature and comes back on expansion.
Corollary that explains why the magnet is not simply beaten: a magnetic nozzle has **no**
temperature cap, so it runs water at `k = 8.52` and 15,000 K holding 295 MJ/kg of mixture,
and wins even while freezing 19-47% of its chemistry. A walled *water* nozzle gives 872 s
effective against the magnet's 1,249 s and is strictly dominated. The wall's cap costs more
than the magnet's frozen chemistry unless the fluid is hydrogen.
_Avoid_: arguing fluid choice from temperature at fixed `k` (any gas reaches 10,000 K if you
carry enough of it); arguing it from launch cost (methane wins that, see below).

**Why methane, and the two objections against it that failed (2026-09-09)**:
Methane was rejected on 2026-09-08 and reinstated as the flown pick on 2026-09-09. Both
objections were mine and both were wrong.
**The soot-lag objection was calibrated on the wrong particle.** Solid rockets pay 5-8% because
alumina is ~5 um of dense liquid. Soot primaries are 30 nm. Velocity relaxation times against a
1 ms residence: 30 nm gives 1e-9 s (x1e6 margin), a 1 um agglomerate 1.1e-6 s (x900), 5 um
alumina 2.8e-5 s (x36). Even micron agglomerates follow the flow with three orders to spare.
**The Z>1 glow objection reverses in an optically thick chamber.** Carbon does give 1.84x the
free electrons and 3.4x the volumetric emission at 10,000 K. But escape is
`sigma T^4 (1-e^-tau)/(1+0.75 tau)` and the same electrons raise `tau`. At `tau >> 1` more
absorbers means **less** escapes. Rubbia's chamber is `tau ~ 0.003`; ours is 7 to 42. His
transparency argument is a low-density argument, exactly like his recombination finding, and
neither transfers. Same mistake as the recombination one, made twice.
**The endothermic cost is a tie.** What never returns is the formation enthalpy, not the
atomisation energy: NH3 -> 1/2 N2 + 3/2 H2 costs 2.70 MJ/kg, CH4 -> C(s) + 2 H2 costs 4.15
(the paper carried 4.66; the gap is a 298 K against a 0 K reference state, and ammonia's has not
been rechecked at 0 K). Both a few percent.
**The carbon-as-sacrificial-layer argument is WITHDRAWN (2026-09-10, W15).** It used to read
that the liner loses 1.26 to 13.9 kg per pulse against 376 kg of carbon in the exhaust, so
0.34% to 3.7% redeposition makes it self-healing. There is nothing to redeposit. The exhaust is
**undersaturated** in carbon at every wall temperature graphite survives, because the carbon is
parked in acetylene rather than travelling as free atoms. Saturation ratio at 623 bar is 1.00 at
1,912 K, 0.21 at 2,500 K and **0.032 at graphite's 3,900 K working ceiling**, so the gas has 32x
spare carbon capacity and takes graphite **off** the surface. The redeposition was never
rate-limited, it is thermodynamically absent. A self-healing carbon throat and a passively
cooled one are mutually exclusive. Methane's exhaust is **not** the spray, and the liner and
throat are both consumables.
_Avoid_: "the throat is the hottest station so it self-cleans"; the throat erodes **open**,
which is still a drifting throat area.
_Avoid_: the "75% condensed is unprecedented" framing; it compares soot to alumina droplets.

**The slug ladder (thermal nozzle, solved by the companion 2026-09-09)**:
Every `k` below is the companion's, solved on a nine-species equilibrium EOS with NIST-JANAF
thermochemistry (`puffsat_impact_simulation@4a448c0`, W1 and W8). They are **outputs**, and
where the paper had already stated one they come back inside 5%: hydrogen 7.77 against a
stated 7.99, water 39.55 against 37.70. Effective Isp and the ledger are the paper's own,
from `todos/ladder_companion_k.py`.
The section presents a family ordered by **Wall-cap energy density**, not a single fluid.
At 75 km/s head-on, 10,000 K chamber, 400 m^3, `eta_geom = 0.852`, 25 kg impactor,
7 m^2 throat:

| slug | k | slug/pulse | holds | conv | eta_jet | eff Isp | GN.s/load | vessel | storage |
|---|---|---|---|---|---|---|---|---|---|
| **methane (flown pick)** | 19.56 | **489 kg** | **136.8** | 0.406 | 0.621 | **709 s** | **0.696** | **8.7 t** | 422 kg/m^3 @ 111 K |
| ammonia* | 28.54 | 714 kg | 95.2 | *0.410* | *0.624* | *640 s* | *0.628* | 9.5 t | 682 kg/m^3 @ 240 K |
| liquid hydrogen | 7.77 | 194 kg | 320.8 | 0.532 | 0.711 | 1,087 s | 0.604 | 11.6 t | 71 kg/m^3 @ 20 K |
| water alone | 39.55 | 989 kg | 69.4 | 0.415 | 0.628 | 579 s | 0.568 | 9.2 t | ambient |
| (water on the magnetic nozzle) | 8.52 | 213 kg | -- | -- | *0.775* | 1,249 s | 1.225 | 30-87 t | ambient |

`eta_jet` is `sqrt(conversion)` from the companion times a walled `eta_geom` of 0.974
(divergence 0.98 x radiative escape 0.994; no field, so nothing fails to grip). **The magnetic
row's 0.775 is italicised because it is a target, not a solve.** See **The two nozzles were
never on the same convention**.

\* **Ammonia is assembled, not solved.** There is no `eos_ammonia`, so its `k` comes from the
paper's own 68.9 MJ/kg atomisation plus an exact translational term, and its conversion
fraction is borrowed from methane. It is the one row that could still move by more than a few
percent.
**Methane is the flown pick.** It leads on launch ledger (+11% over ammonia), vessel mass
(-8%), slug mass per pulse (-33%) and toxicity, and Starship already flies it so the tankage and
boil-off management are flown hardware. Hydrogen keeps the best Isp, by 53%, and loses the
ledger to volume by 15%. **Ammonia is second on Isp, not fourth.** The withdrawn dissociation
correction had it tied with water; with the store charged it is clear of water.
Recombination products: methane returns 52.6% as H2 and 43.3% as carbon, confirmed exactly by
the companion from heats of formation, with the remaining 4.2% the formation enthalpy that
never returns. **But most of that carbon comes back as gas-phase acetylene, not as soot** (see
**Acetylene is where the carbon store actually goes**). Ammonia returns 95.6% as gases
(3H->1.5H2 55.3%, 2N->N2 40.3%); hydrogen returns all of it as H2.
**The ladder charges every fluid the same conversion fraction and that is now known to be
wrong**, which is ask N12. See **Conversion is a chemistry result, not a nozzle constant**.
**Scoring convention, so the sets of numbers are not mixed.** The paper-side ladder was solved
**without** ionisation, which keeps it a pure fluid comparison independent of chamber volume and
costs 0.5% at 10,000 K. Its `k` values were methane 18.96 / 17.94, ammonia 27.53 / 25.93, water
37.70 / 35.57, hydrogen 7.99 / 7.43 at 10,000 / 12,000 K. **The companion's solve carries
ionisation and the C+..C6+ Saha ladder and lands within 5% of all four**, which is the check that
both sides use the same energy ledger. Since the chamber now flies at
10,000 K too, **the flown numbers are the ladder's own** and there is no second solve to
reconcile. Ionisation is 0.5% at this temperature (`k` 18.96 against 18.86), below every other
uncertainty.
**The number worth staring at is water.** `k = 39.55` solved, on a wall, against the `k = 8.52`
the magnetic nozzle flies. Same fluid, same collision, 4.6x the slug, and the entire factor is
the temperature cap. It is the clearest single demonstration of what a wall costs.
Assumptions behind every entry: `w = 75` km/s, a 25 kg polyethylene impactor at 83.7 MJ/kg
atomisation, a walled `eta_geom` of 0.974 built from its own parts, **conversion per fluid from the
companion's solve** (this used to say "full recombination" and that was the error), `k` from the
companion's equilibrium solve, and effective Isp `= [(1+k)*eta_jet*w/sqrt(1+k) - w]/(k*g0)`
charged against the ship's slug only. That is the paper's own `w(eta*sqrt(1+k) - 1)/(k*g0)` with
`eta = eta_jet` rather than `eta_geom` alone.
_Avoid_: presenting one fluid as the answer; the ordering by energy-at-the-wall-cap is the
result and the fluid falls out of it. Do not mix the ionised and un-ionised solves.

**UPDATE 2026-09-10 (companion second return, W17 to W24). The operating point moved and the
ladder above is now the *reference* rung, not the flown one.**
The flown point is **100 m^3 at 12,000 K through a 2 m^2 throat, plain methane**, returning
**976 s effective** (exit 4,892 K, 1.73 decades of freeze margin, 12.5 ms blowdown). Going to
1 m^2 buys 1,040 s and to 0.5 m^2 buys 1,093 s, the last still on the equilibrium branch and
still above the 4,000 K carbon floor at 4,061 K.
_Avoid_: attaching the 262-pulse and 87-pulse throat intervals to this chamber. **The throat
ladder was run at 200 m^3 and 10,000 K only.** At 100 m^3 the blowdown halves (less fluence) and
the pressure doubles (more Bartz flux), and which wins is unsolved. The **exchange rate**
(a factor of three in life per halving) is derived from exponents and does transfer; the
absolute pulse counts do not.
**The temperature dial reverses.** Cooler is not better. Across the companion's 128-cell grid,
6,000 K returns 497-743 s effective where 12,000 K returns 800-1,156 s, and hotter wins at
**every** throat by 56-59%. The paper's cooler-chamber case priced only what the exhaust hands
back and not what the chamber charged. **Store charged collapses 0.961 -> 0.336 from 12,000 K to
6,000 K**, because a cold chamber parks the store in C3 and acetylene, which is already the
recombined state. There is nothing left down there to give back.
_Avoid_: any argument on this rung that carries the return term without the charge term. That
single omission produced both of the two largest reversals.
**The temperature ceiling is a WALL argument, not a "the gain is too small" argument.** Liner
flux runs 93-174 MW/m^2 at 10 kK and 198-351 at 15 kK.
**Chamber volume is not free either.** Vessel mass genuinely is flat (`nRT rho/sigma`), and
performance is not. The optimum is interior and moves with temperature: 200 m^3 cold, 100 m^3
hot. A bigger chamber is thinner so it dissociates more (`k` falls); a thinner chamber freezes
sooner (three-body rate goes as density squared). Floor is **~150 m^3**, set by the
contraction's arrival load (see **The throat and the contraction are the consumables**).
**The debited ladder, at the ask's own 7 m^2 / 200 m^3 / 10,000 K reference point** (W8), with
the retired credit-only column beside it so the two conventions cannot be mixed again:

| fluid | k | conv | u_e | true Isp | **effective Isp** | *credit only* |
|---|---|---|---|---|---|---|
| hydrogen | 7.77 | 0.532 | 18,482 | 1,885 s | **1,143 s** | *2,127 s* |
| methane | 19.56 | 0.406 | 10,536 | 1,074 s | **738 s** | *1,129 s* |
| ammonia* | 28.54 | *0.41* | ~8,800 | *~901 s* | *~665 s* | *~933 s* |
| water | 39.55 | 0.415 | 7,588 | 774 s | **600 s** | *793 s* |

**Hydrogen's lead over methane is 1.55x, not 1.88x.** Both mass-ledger corrections scale as
`1/k` and the **debit is the larger**, by exactly `w/u_e`, so effective Isp sits **below** true
Isp everywhere and the light fluids give back the most. **The `1/sqrt(m_bar)` scaling law
belongs to the credit-only convention** and does not survive the correction: the corrected
column reads 1.55 / 1.00 / 0.81 for hydrogen / methane / water against the law's 1.78 / 1.00 /
0.73. **The ordering is untouched and only the margins shrink**, which is what the fluid verdict
rests on.
_Avoid_: quoting any Isp without saying which convention. A reader who applies the credit and
forgets the debit reads every number too high by `(w - u_e)/(k g0)`.

**The wall limits temperature, not energy (why the two nozzles want opposite fluids)**:
The cleanest statement of what `Wall-cap energy density` is really measuring. A chemical bond is
energy the propellant carries **without the wall ever seeing it as heat**. Methane hides
102.35 MJ/kg from the wall in bonds (the paper carried 103.7; the gap is a 0 K against a 298 K
reference state, not a disagreement); helium can hide nothing, so every joule it absorbs becomes
temperature, and temperature is the one thing the wall caps.
Held at 12,000 K: hydrogen 362.8 MJ/kg, methane 150.3, **helium 37.4**, argon 3.7. Methane holds
4.0x helium, and only 1.25x of that is particle count (5 atoms per 16 amu against 1 per 4). The
other 3.2x is the chemical store. **Helium has no loss mechanism at all and is still worse**: it
would need a **48,800 K** chamber to reach methane's slug ratio. Its Isp is 667 s against
methane's 1,154, and argon's is 232 s.
**The paper already chose the opposite fluid for the magnetic nozzle, and both choices are
right.** `sec:watering_it_down` picks argon because it is "25 mol against dissociated water's
166 mol, so the same energy has a sixth as many particles to share it among and the plume runs
hotter and further ionized." Running hotter buys conductivity and field grip when there is no
wall. It is fatal when there is one. **The wall is what flips the objective, so the thermal
nozzle cannot inherit the magnetic nozzle's slug.**
**Why adjusting `k` per fluid does not rescue helium.** `k` is already solved per fluid (helium
72.13, methane 17.94 at 12,000 K). The adjustment *is* the penalty. **The slug does two jobs at
once and they pull opposite ways**: it is the heat sink that holds the chamber under `T_max` and
it is the reaction mass. A fluid that absorbs more per kilogram lets you carry less, and
carrying less is what makes the exhaust fast, since `v ~ sqrt(E/m)` at fixed pulse energy.
Helium absorbs a quarter as much per kg, so it carries 4x the mass and the exhaust is 2x slower.
**Bonds hide energy from the pressure vessel too, and this is the sharpest form of the
argument.** Vessel mass is `1.5*nRT*rho/sigma`, and `nRT` is set by the **sensible** energy
alone; chemical storage contributes nothing to `pV`. Helium must contain all 70.3 GJ as
pressure, methane only the 21.5 GJ that is actually heat. Vessels: **9.9 t methane against
31.2 t helium**, with 2,274 bar against 724 and 2.5x the convective load.
**Corollary that kills the obvious workaround:** helium's chamber pressure is 2,274 bar at
*every* temperature, because all its energy is sensible so `nRT` is pinned by the pulse. Heating
it buys no pressure relief.
**Helium is nonetheless a real floor, and the section should say so.** Methane returns 1,154 s
with all chemistry and 452 s with nothing returning; the 880 s middle row is **withdrawn**,
because W9 shows only 5.2% of the budget is hostage to soot rather than 32%. Helium's guaranteed
667 s beats the bottom row. It is not reachable (H+H+M now carries a solved 2.16 decades of
Damkoehler margin, not the hand-estimated x3400), but it is the honest reason a monatomic option
cannot simply be dismissed.
**The transparency argument for helium gets a hearing and fails.** Monatomic, no bound-bound
below 20 eV, first ionisation 24.6 eV, so its *radiative* ceiling really is higher than
methane's. But it needs **48,800 K** to tie 1,154 s, and there its convective load is 10x worse
at the same pressure with four times the delta-T. Transparency buys some temperature, not a
factor of four.
_Avoid_: assuming a monatomic gas is safer because nothing can freeze. It is safer and much
worse, and the section should say both.

**The free-impactor benefit is `(1+k)/k`, it is already inside every Isp quoted, and the wall
dilutes it**:
Effective Isp divides the pulse impulse by the ship's own slug `k*m`, not by the ejected
`(1+k)*m`, so the impactor's mass is never charged to the vehicle. **Verified against the paper's
own form, which looks different and is not**: `eq:ve_general` divides by `(1+k)` and then
`eq:external_reaction_mass` applies `(1-m_rp)` inside the rocket equation, and
`(1-m_rp)/v_e_paper = 1/v_e_here` to six figures. These numbers therefore go into the
**standard** rocket equation, not the modified one, and drop into the paper's framework unchanged.
**The benefit is exactly `(1+k)/k` and shrinks as `k` grows**: hydrogen walled 12.9%, water on the
magnetic nozzle 11.7%, ammonia walled 3.5%, **methane walled 5.1%**, water walled 2.5%.
So **the wall charges twice**. It forces a higher `k`, which slows the exhaust, and the same high
`k` dilutes the free reaction mass that is this architecture's whole premise. At 20 kg of carried
slug per kilogram arriving, "the propellant comes from outside" is no longer most of the story.
Hydrogen is the only walled option that keeps it.
**It also rewards the light fluid twice**, which is why the ordering is not negotiable by nozzle
design. A fluid that soaks up the pulse in a small slug gets a proportionally larger free ride
from the impactor mass it never lifted, so low `k` is paid once in exhaust speed and again here.
_Avoid_: adding this as a bonus on top of the quoted Isp. It is a decomposition, not a charge;
the 709 s already contains the 5.1%.
**CORRECTION 2026-09-10 (W8): `k` enters a THIRD time and that one runs the other way.** The
head-on momentum **debit** `w/(k g0)` also scales as `1/k`, so it too falls hardest on the light
fluids, **and it is the larger term** by exactly `w/u_e` (four to nine times). Per kilogram of
slug: hydrogen collects +243 s of credit and pays **-985 s** of debit, methane +55 / -391,
water +20 / **-193**. Net effect on true Isp is -39% for hydrogen and -22% for water.
So "the light fluid is rewarded twice" is only true on the credit-only convention. On the real
head-on burn it is rewarded twice and charged once, harder. **Hydrogen still wins the ladder,
by 1.55x rather than 1.88x.** The ordering survives; the margins compress toward methane.

**Partial dissociation corrects the headline (2026-09-09) -- WITHDRAWN THE SAME DAY**:
**Do not use anything in this entry.** It is kept because the mistake is instructive and
because two other entries still cite it. The companion solved the same equilibrium properly
on a nine-species EOS with NIST-JANAF thermochemistry and found the chamber **93 to 98%
dissociated at 10,000 K**, with the chemical store **95 to 99% charged**, not the 49 to 76%
this entry booked. See **The store is charged, and here is why the paper-side fit missed it**.
Methane returns to 1,120-1,133 s and the ladder returns to something close to the
full-atomisation ordering.
The withdrawn reasoning follows. Everything scored before this entry assumed the slug's
hydrogen fully atomises. At several hundred bar it does not, and the chemical store therefore
**charges and discharges with both temperature and pressure** rather than being the fixed
constant `A` the exponent derivation used. Free-H fraction of hydrogen nuclei:

| T | 100 bar | 200 | 400 | 636 | 1000 |
|---|---|---|---|---|---|
| 8,000 K | 59% | 46% | 35% | 28% | 23% |
| 10,000 K | 82% | 71% | 58% | 49% | 41% |
| 12,000 K | 91% | 84% | 74% | 65% | 57% |

(`todos/dissociation_equilibrium_probe.py`; the two-parameter fit reproduces the known 50.7% at
1 bar and 4,500 K.) Re-solved with real H2 equilibrium, methane gives **1,059 s at 200 m^3,
1,080 s at 400, 1,095 s at 673**, against the 1,132 s the full-atomisation solve returned. The
launch ledger falls from 1.110 to **1.04-1.07 GN.s per load**, widening the gap to the magnetic
nozzle's 1.225 from 10% to 13-15%.
**The whole ladder re-scored at 400 m^3** (`todos/ladder_dissociation.py`), which is where
ADR-0016 now carries it:

| slug | k | slug/pulse | p | H free | eff Isp | GN.s/load | vessel |
|---|---|---|---|---|---|---|---|
| **methane** | 21.59 | 540 kg | 314 bar | 67% | **1,080 s** | **1.059** | 8.6 t |
| water | 42.51 | 1,063 kg | 336 bar | 69% | 831 s | 0.815 | 9.2 t |
| ammonia | 43.58 | 1,089 kg | 411 bar | 61% | 823 s | 0.807 | 11.2 t |
| hydrogen | 11.02 | 275 kg | 451 bar | 55% | 1,356 s | 0.753 | 12.4 t |

**Ammonia loses its edge over water entirely** (823 against 831, now within 1%), because its
nitrogen re-forms `N2` and discharges its store further than methane's carbon does. Methane's
lead over both widens from 15% to 31%, so the 2026-09-09 flip to methane is reinforced rather
than weakened. The solve omits OH, CH, `C2` and ionisation.
**Two consequences.** The temperature exponent of 0.136 was too flat because it held the store
fixed; with the store responding it is about **0.23**. Still far from 0.5, so the "temperature is
a weak lever" conclusion stands, but the number was wrong.
**And chamber volume became an Isp lever running opposite to the thermal one.** Bigger chamber ->
lower pressure -> more dissociation -> more store charged, worth +3.4% from 200 to 673 m^3, which
is comparable to what 2,000 K buys. That fights the thermal case for a small chamber, so **N9 and
N10 are now one joint question rather than two.**
_Avoid_: quoting **anything in this entry**. The 1,059 / 1,080 / 1,095 s row, the 21.59
slug ratio, the 43.58 for ammonia, the +3.4% volume lever and the 0.23 exponent are all
withdrawn.

**The store is charged, and here is why the paper-side fit missed it (2026-09-09, W1)**:
At the flown 10,000 K the chamber is 93 to 98% dissociated and the store is 95 to 99% charged.
Solved `k`: **19.56 at 200 m^3, 19.11 at 400, 18.92 at 673**, at 642 / 321 / 190 bar.
**Why the paper-side estimate came out low.** `H2 <-> 2H` at 10,000 K has `D0/kT = 5.2`, so the
Boltzmann factor barely suppresses it and the equilibrium constant `n_H^2/n_H2` is `1.22e28
m^-3`. Half dissociation needs the hydrogen nuclei density to equal that constant, which for
methane is **81.5 kg/m^3 and ~14,000 bar**, thirty times the densest chamber on the table. Le
Chatelier pushes the way the paper argued; at 600 bar it is nowhere near strong enough to do
what was booked.
**Chamber volume is worth 1.2%, not 3.4%.** 1,120 / 1,129 / 1,133 s at 200 / 400 / 673 m^3, so
the Isp argument no longer separates the geometries and N9's choice is thermal and structural.
**The Isp column is NOT proportional to `sqrt(1+k)/k`, and the companion's W1 assumed it was.**
The paper's form is `w(eta*sqrt(1+k) - 1)/k`, and the `-1` is the drift term of
`eq:reflection_baseline`, which subtracts a velocity rather than scaling one. That is why W1's
two anchors disagreed by 3% and it says so. Applying the paper's own formula to the solved `k`
gives the three numbers above, between W1's two rows. `todos/ladder_companion_k.py` reproduces
all three sets so they can be told apart.
**A charge is not a return.** 95 to 99% charged is a **ceiling** on what recombination could
hand back. What the flown 7 m^2 throat actually returns is **22.6 to 26.2%** of the store, and
the gap is unfinished gas-phase recombination rather than freezing (see **The throat is the
lever**).
_Avoid_: using the charge fraction where the return fraction belongs; they answer different
questions and differ by a factor of four.

**Hotter is worse, once the chemistry is charged (2026-09-09, and it reverses the reason)**:
The old reason to stay at 10,000 K was that going hotter bought only 2.5-4.9%, inside the noise.
Charged properly, going hotter is **negative**, and the mechanism is the wall's own problem
running backwards.
**The chamber half helps, exactly as the section said.** At 12,000 K a kilogram of methane holds
more, so the slug falls 489 -> 444 kg, energy per kilogram rises 136.8 -> 149.8 MJ/kg, and the
tear-apart bill falls from 74.2% of the budget to 67.6%. Held there it is worth **+11%**, three
times what the section booked.
**The exit half undoes it.** At fixed area ratio `T_exit/T_chamber` is fixed, so a 12,000 K
chamber leaves the same 7 m^2 throat at 6,701 K instead of 5,584. On the companion's own three
exit points (~5 points of store per 500 K) it leaves holding ~80.6% where the 10,000 K case
holds 69.8%, and it leaves hotter too. **Break-even is 78.4% held.** It lands the wrong side.

| throat | 10,000 K | 12,000 K | |
|---|---|---|---|
| 7 m^2 | 709 s | 614 s | -13% |
| 4 m^2 | 780 s | 715 s | -8% |
| 2 m^2 | 858 s | 806 s | -6% |

**The 12,000 K column is an extrapolation, not a solve** (the expansion has only been run from
10,000 K; that is ask N14, and it is one flag on `make walled-nozzle-freeze`).
**What binds is how cold the gas gets before it leaves, not how hot it started.** The throat
sets that and costs no wall temperature. Narrow the throat, do not raise the chamber.
_Avoid_: quoting the +2.5% or +3.5% temperature gain, or 15,000 K as upside. Both come from the
convention that did not charge the chemistry.

**Chamber temperature: 10,000 K is NOT an optimum once the chemistry is charged**:
**Both halves of the old argument are withdrawn.** It said going down costs 6-12% and going up
gains 3.5-4.9%, both from the full-recombination convention. Charged, **cooler is better and
hotter is worse**, because the exit temperature is a fixed FRACTION of the chamber temperature
and the exit is what decides how much of the bill comes back.

| chamber | k | slug | exit T | held | eff Isp | wall load |
|---|---|---|---|---|---|---|
| 8,000 K | 24.33 | 608 kg | 4,401 K | 58.4% | **817 s** | **0.41x** |
| 9,000 K | 21.65 | 541 kg | 4,951 K | 63.7% | 778 s | 0.66x |
| 10,000 K | 19.56 | 489 kg | 5,501 K | 69.0% | 722 s | 1.00x |
| 12,000 K | 17.77 | 444 kg | 6,601 K | 79.6% | 579 s | 2.07x |

**The tear-apart bill's share barely moves across this range**, 74.2% to 74.6%, because the
charged store and `u` fall together. The exit temperature does all the work.
**And a cooler chamber is the only lever that pays on the exhaust AND the wall.** Flux goes as
`T^4`, so 8,000 K hands the wall 41% of the load and the liner loses 1.3 um/pulse against 3.2.
Everything else in this section trades the two. **That is what makes N15's narrow throat
affordable.**
**The floor is unknown.** The companion's chamber solve stops at 8,000 K, and W1 calls that its
softest row (C3 exposure 3.4-9.9% against 0.1-1.2% at 10,000 K), erring toward understating the
charge. So 8,000 K is probably better than the table says. That is N14's first half, and it is
the interesting half.
_Avoid_: "10,000 K is a genuine optimum," "8,000 K costs 5.8%," "+2.5% per 2,000 K," and
"15,000 K is the prize." All four come from the convention that did not charge the chemistry.

**Chamber temperature: the superseded 10,000 K case (kept for its other arguments)**:
Going **down** is worse than going up, which is the non-obvious half, and it is the one claim
from the withdrawn dissociation entry that the companion's proper solve upholds. Solved: 8,000 K
costs **6-12%**, 12,000 K gains **3.5-4.9%**. At 10,000 K the chamber sits where cooling
discharges the chemical store faster than heating charges it, so 10,000 K is a genuine optimum
rather than merely a cheap choice. The paper-side estimate had 5.8% and 3.6%, right in shape.
_Caution_: the 8,000 K row is the softest number in the companion's solve. Its C3 partition
function is treated harmonically where the bend is quasilinear, which costs 0.1-1.2% of the
store at 10,000 K but **3.4-9.9% at 8,000 K**, and in the direction of understating the charge.

**Chamber temperature: stay at 10,000 K (decided 2026-09-09)**:
The chamber runs at Rubbia's own ceiling and does not chase higher. Reasons, in order of weight.
The gain is **+3.5 to 4.9%** for +20% of temperature (the paper-side estimate was 2.5%), which
is still **smaller than the uncertainty in every other term in the section**: `eta_geom` is
swept, the convective wall flux is a Bartz-like guess carrying 80-90% of the load, and the
recombination fraction is now solved but the wall's is not. Raising T spends
certainty to buy noise. **10,000 K also has a citation** (`augelli2013project242`) where 12,000 K
is our own extrapolation past the only anchor we have. The **heat balance closes with margin**,
91% of the wall load absorbed at a 400 K jacket against 71% at 12,000 K. The **liner runs cooler**
at 3.2 um per pulse against 3.7. And it keeps the ladder and the flown point at the **same
temperature**, so the ionised and un-ionised solves no longer have to be told apart (ionisation is
0.5% at 10,000 K).
**Flown numbers** at 200 m^3 through the 7 m^2 throat, matched convention: `k = 19.56`, 489 kg
of slug per pulse, `eta_jet` **0.621**, **709 s** effective, **0.696 GN.s per launch load**.
Through a 2 m^2 throat instead of 7 it would be 858 s and 0.841, which is the upside N9 has to
price (see **The throat is the lever**). On the withdrawn full-recombination convention these
read 1,129 s and 1.107; do not quote those.

**Why +20% of temperature buys only +2.7%, derived rather than asserted.** The ideal nozzle law
`v = sqrt(2*cp*Tc)` is not being departed from. Our capacity is `A + B*T` rather than `cp*T`,
where `A` is the atomisation store and only `B*T` moves:

| methane | A atomisation | B*T sensible | capacity |
|---|---|---|---|
| 10,000 K | 103.7 MJ/kg | 38.9 | **142.6** |
| 12,000 K | 103.7 | 46.7 | **150.4** |

Hand check: `sqrt(150.4/142.6) = 1.027`. Taking logs,
`d(ln v)/d(ln T) = (1/2) * BT/(A+BT) = (1/2) * (sensible fraction)`. **This is a lower bound and
the companion's solve puts the true exponent near 0.26**, because holding `A` fixed is what the
derivation assumes and the store does charge a little with temperature. The conclusion is the
same either way. The 103.7 MJ/kg row is a 298 K reference state; the 0 K value matching the
companion's partition functions is 102.35. A classic thermal rocket has
sensible fraction 1.000 and exponent **0.500**, giving `sqrt(1.2)` = +9.5%. Methane's is 0.273
and its exponent is **0.136**, giving +2.5%. The ratio 0.136/0.500 is exactly the sensible
fraction; nothing else is hiding in it.
**Recombination is a level, not a slope.** It is worth **+91%** at 10,000 K (899 s sensible-only
against 1,722 s with the chemistry back) and it flattens the temperature response by exactly the
same token. The store that makes methane good is the store `T` cannot reach.
Shape of the curve, which is the persuasive form: **+5% needs 13,760 K, +10% needs 17,700 K,
+20% needs 26,140 K.**
_Avoid_: reasoning about this engine with `v ~ sqrt(T)`. That law holds when the chamber
temperature is *set* and the mass flow is free. Here the energy is fixed at 70.3 GJ, temperature
is the constraint, and the mass adjusts.

**Rubbia's ceiling does not transfer, for the same reason his recombination finding does not.**
His limit is optical emission escaping a transparent gas. Ours gets *more* opaque as it heats,
because ionisation adds free-free absorbers faster than `T^-3.5` removes them: tau runs 45 at
10,000 K and 105 at 15,000. The radiated share of the pulse is 0.1% / 0.2% / 0.6% at
10,000 / 15,000 / 20,000 K and never binds. The liner recoats at 0.36% / 0.77% / 3.11%
redeposition across the same range.
**What binds instead is heat rejection, and it is convection.** F_conv runs 123 to 281 MW/m^2
against F_rad's 16 to 75, and the propellant mass falls as T rises, so there is less coolant for
more heat. Closure depends on how hard the jacket superheats the methane before it cokes
(~800 K classical limit): at a 400 K jacket the sink covers 91% / 71% / 49% at
10,000 / 12,000 / 15,000 K; at 800 K it covers 100% / 100% / 91%. **The flown 10,000 K point has
the most margin of the three**, which is part of why it was kept.
**15,000 K WAS called the prize here and it is not one.** That reading came from the withdrawn
full-recombination convention. Charged the chemistry, the 7 m^2 exit from a 15,000 K chamber
lands near 8,400 K, where essentially nothing has recombined: about 435 s against 709. See
**Hotter is worse, once the chemistry is charged**.
_Avoid_: trusting the ceiling too far. Convective flux is a Bartz-like scaling off one anchor
and is 80-90% of the load, so it is the crudest number carrying the most weight. N9 item.

**Where the pulse energy sits, and what that means for what to argue about**:
Per 70.3 GJ pulse, methane slug, at the flown 10,000 K: **atomisation 51.0 GJ (72%)**, sensible
19.0 GJ (27%), **ionisation 0.32 GJ (0.5%)**. At 12,000 K it is 47.7 / 21.5 / 1.13 GJ.
Three consequences worth carrying. **Temperature is a weak lever** because it reaches only the
sensible quarter; a C-H bond costs the same to break at 10,000 K as at 20,000 K, which is why
+2,000 K buys 3.5-4.9% (W1; the paper-side estimate was 2.5%) and not 20%, and why the chamber
stays at 10,000 K. **Ionisation is extra storage, not a loss.** It is recovered
fast (Rubbia; and `sec:jovian_dive_open` makes the same argument for argon at `n_e^2` with a
`T^-4.5` coefficient), and switching it off raises `k` from 17.60 to 17.94 and costs 0.7%.
Stranding it entirely would cost 0.8%. It is irrelevant in both directions. **Atomisation is
the only chemistry worth arguing about**, at 68% of the pulse and the only store at risk:
molecular recombination for the hydrogen, nucleation for the carbon. That is N10.
**Why the sensible share is only ~31%, and why no design moves it.** The ratio is fixed per
atom. Breaking CH4 costs 1663 kJ/mol to liberate 5 atoms, so 332.6 kJ/mol or **3.45 eV per
atom**, against `(3/2)kT` = 149.7 kJ/mol or **1.55 eV** at 12,000 K. Heat would become the
majority store only above **26,670 K**, which no wall sees. Every molecular propellant lands in
the same band (methane 31%, water 33%, ammonia 34%, hydrogen 41%), because bond energies per
atom cluster between 2.2 and 3.5 eV.
**Hydrogen wins a third argument here.** Its bond is the cheapest per atom at 2.24 eV, so 41% of
its energy sits in the safe store. It is the highest Isp, the fastest recombination *and* the
least exposed to freezing. Only tank volume argues the other way.
**The floor is not a collapse, and it is much higher than 880 s.** That figure stranded the
whole 43% carbon store and is **withdrawn**: W9 puts only 5.2% of the pulse genuinely hostage
to nucleation, since 84% of the carbon returns as gas-phase acetylene. What replaces 880 s has
not been computed. The shape of the argument survives: helium's chemically risk-free **667 s**
and methalox's 380 are the comparisons, the only fluids that cannot freeze are monatomic, and
they are far worse.
_Avoid_: spending a paragraph on ionisation; it is under a percent either way. Do not describe
it as consuming the budget, which inverts its sign.

**Density is what saves every fluid on the ladder (solved 2026-09-09, W5)**:
The single mechanism the section rests on. Three-body recombination goes as `n^2`, and a wall
holds density up where a field lets the plume thin. **This is now run station by station down
the expansion rather than hand-estimated, and the verdict is equilibrium everywhere in the
bore.** The Damkoehler number never enters the freezing band. Margin at the flown point
(200 m^3, 7 m^2 throat) is **2.16 decades** against a rate uncertainty of 0.5, so it survives
its own rate error four times over. `sec:watering_it_down`'s water plume freezes at
0.02 kg/m^3 only because a magnetic nozzle free-expands it.
**The paper's two hand estimates were both wrong and both erred safe.** x3400 for H+H+M is
3.5 decades, more generous than the best case anywhere; x403 for N+N+M is the wrong reaction
for a methane chamber. Two findings push the same way. Hurle et al. measured H+H+M directly
over 2,500-7,000 K and found it **temperature-independent**, ~3x faster than the cold
evaluations extrapolate, so every margin is a floor. And **atomic hydrogen is the third body
here** (the chamber is 93-98% dissociated), which three shock tubes agree is 7-67x better at
stabilising the collision than argon.
**One corner is genuinely thin**: 673 m^3 at a 2 m^2 throat has 0.41 decades, less than the
coefficient's own uncertainty. 200 m^3 at the same throat holds 1.33. Narrow the throat on the
small chamber, not the large one.
**Nitrogen's "~8x slower" is not robust and must carry its spread** (W7). Byron 1966 (shock
tube) makes nitrogen **faster** than hydrogen at 6,000 K, ratio 0.6; Notey, Jo & Panesi 2025
(ab initio master equation) makes it 12.7. **The two disagree by 1.3 decades.** The 8x sits
inside the band only near the ab initio end, and ammonia's whole rung depends on it.
**Carbon is still a different mechanism, but it is much smaller than booked.** See **Acetylene
is where the carbon store actually goes**.
_Avoid_: arguing this fluid-by-fluid; it is one mechanism with three instances plus carbon,
which is a different mechanism and must not be folded in with them. Do not quote the arcjet
8x without Byron.

**UPDATE 2026-09-10 (W19): the mechanism has a WALL, and it sits near `A/A*` ~ 140.**
W5 asked whether the flow freezes inside the bore at the flown 7 m^2 throat and the answer was
no. The grid asks the same question at 35-140x the area ratio and there the answer is yes.
Freeze margin in decades (negative = frozen), methane at 8,000 K:

| chamber \ throat | 7.00 | 2.00 | 1.00 | 0.50 | 0.20 | 0.10 |
|---|---|---|---|---|---|---|
| 50 m^3 | 3.48 | 2.10 | 1.37 | 0.64 | **-0.32** | -1.05 |
| 100 m^3 | 3.00 | 1.65 | 0.93 | 0.20 | **-0.74** | -1.46 |
| 200 m^3 | 2.48 | 1.16 | 0.45 | **-0.27** | -1.19 | -1.90 |
| 400 m^3 | 0.76 | 0.49 | **-0.05** | -0.77 | -1.68 | -2.37 |

**The store RETURNED peaks near `A/A*` = 56 and then falls.** Equilibrium conversion keeps
climbing to 0.748 while **freeze-capped conversion saturates at 0.633**, because past the freeze
station the equilibrium branch releases chemistry the real flow no longer has time to release.
The capped column is the honest one. **Useful range is `A/A*` = 30-140, a 0.2 to 1.0 m^2
throat, not 0.05.**
_Avoid_: quoting an equilibrium conversion past the freeze station. Read `freeze_area_ratio`; a
freeze at `A/A*` = 1.00 means the cap is biting at the throat and must not be quoted at all.

**The throat and the contraction are the consumables (2026-09-10, W15, W23, W24)**:
**The throat is eroded, not plated, at every wall temperature graphite survives** (see the
withdrawal under **Why methane**), so narrowing it is bought on a replacement interval.
**The cost of a narrow throat is DWELL, not flux.** Bartz gives throat flux as `D*^-0.2`, so
halving the area raises it ~7% (610 -> 932 MW/m^2 across a factor **70** in area). What doubles
is the blowdown, because the same chamber empties through a smaller hole: 8 ms -> 56 ms ->
560 ms across that same factor 70. Fluence is flux x time, so **a narrower throat does not heat
the throat harder, it heats it for twice as long.**
Recession is **radial**, so an eroding throat **opens**, drifting back up the trade curve it was
narrowed to climb. Methane, 200 m^3, 10,000 K:

| throat | effective Isp | vs 7 m^2 | pulses to +10% area |
|---|---|---|---|
| 7.00 m^2 | 738 s | -- | 1,947 |
| **2.00 m^2** | **902 s** | +22.1% | **262** |
| **1.00 m^2** | **965 s** | +30.7% | **87** |
| 0.50 m^2 | 1,008 s | +36.5% | 29 |
| 0.10 m^2 | 1,020 s | +38.1% | 2 |

**The exponent is derived, not fitted:** flux goes as `A*^-0.1` and blowdown as `A*^-1`, so
recession goes as `A*^-1.1`; a fixed fractional area growth needs recession proportional to
`r* ~ A*^0.5`; so **life ~ `A*^1.6`, a factor of 3.03 per halving**.
**The exchange rate: each halving of throat area buys 4-10% effective Isp and costs a factor of
three in throat life**, and the rate worsens as it goes.
**The paper's own stated cost of narrowing (8 -> 28 ms) corresponds to a 2 m^2 throat and no
deeper.** Take 2 m^2 where the throat is hard to service, 1 m^2 as a scheduled consumable.
**The contraction is the other consumable and it does not shrink with the chamber.** Below the
178 m^3 gate the front leaves the *column* but not the *hardware*: at a 0.05-1 m^2 throat the
convergent section is 96-99% of the bore area, so a short chamber trades a grazing side-wall
strike for a **normal-incidence** strike on the contraction. The bulk load is
volume-**independent** (2.53-25.3 MJ/m^2; the same 70.3 GJ turns the same corner however long
the column was) and the arrival load gets **worse** as the chamber shortens (6.7-66.7 MJ/m^2 at
50 m^3 against 0.41-4.14 at 150 m^3). **Floor ~150 m^3.**
_Avoid_: treating throat area as a free lever. State a replacement interval beside it, or say
there is none. If the throat cannot be serviced the calculus inverts, because total impulse per
throat (pulses x Isp) falls **50x** from 7 m^2 to 1 m^2.

**Water loses to methane everywhere, and the fluid choice is a LINER choice (2026-09-10, W21)**:
Paper-side work had water within 5-9% of methane at the cold end and **ahead** at 400 m^3. Both
were artefacts of the retired `rho^-0.21` `held` fit. On the solved grid **water returns 52-83%
of methane's effective impulse in all 128 cells and is never ahead.** Best case is 0.800, at
6,000 K and 400 m^3, which is also the worst corner in absolute terms.
A **ratio** is quoted deliberately: both fluids run identical machinery, so every normalisation
the paper applies cancels. The ratio survives the conventions; an absolute number would not.
**Why**: water's mean atomised particle mass is 6.0 amu against methane's 3.2, so it needs
`k` = 40-50 where methane needs 20-27, and both `w/sqrt(1+k)` and the credit `(1+k)/k` punish
that. The debit narrows the gap ~6 points and never closes it.
**Water's real argument stands and it is not impulse**: ambient storage, twice the chamber
density, **no condensed-carbon problem** (`eos_methane` goes blind below 4,000 K and that is
methane's limitation alone), and no throat carbon. **The price of choosing water is 26-30% of
the impulse, not 5-9%.**
_Avoid_: selling water as a near-tie on impulse. Argue it on the liner or not at all.

**A 2,000 K exit is the WRONG TARGET, not just an expensive one (2026-09-10, W20)**:
The equilibrium `T_e(A/A*)` curve **never steepens -- it keeps flattening**: local slope runs
-0.189 near the throat to -0.080 far downstream, so the paper's fitted -0.138 is a fair average
over `A/A*` = 4-140 and a bad local slope at either end. Extrapolating the far field puts a
2,000 K exit at `A/A*` ~ **1.4e5**. But the equilibrium branch is invalid out there anyway,
because the chemistry froze at ~140; a genuinely frozen gas **does** steepen toward the ideal
-0.364, which lands 2,000 K near `A/A*` ~ 700 (close to the paper's own optimistic guess of
600). **So the answer to "where does it steepen" is: at the freeze station, and the equilibrium
curve is structurally incapable of showing it.**
**And a 2,000 K exit reached that way is worthless.** Cold-because-frozen is not
cold-because-finished; the gas is cold precisely because it stopped handing energy back.
**Exit temperature was only ever a proxy for "the chemistry finished", and once the flow freezes
the proxy inverts.** Optimise **store returned** instead, which peaks at `A/A*` ~ 56 with the
exhaust still at 3,615 K.
_Avoid_: chasing exit temperature. It is a proxy, and past the freeze station it reads backwards.

**Acetylene is where the carbon store actually goes (2026-09-09, W9)**:
The 43.3% of methane's atomisation locked in carbon was booked as hostage to soot nucleation.
**Most of it comes back in the gas phase and needs no nucleation at all.** The stoichiometry
is exact and needs no rate constant: **`2 CH4 -> C2H2 + 3 H2` returns 89.0% of full
atomisation**, against 52.6% for the H2 channel alone and 95.9% for H2 plus fully condensed
carbon. Acetylene is nearly as strongly bound per atom as methane was.
So the carbon store splits: **36.3 points of atomisation (84%) return as gas-phase acetylene**
and **7.0 points (16%) need actual condensation**. That is **5.2% of the energy budget** truly
hostage to soot, not the 32.4% that treating the whole carbon store as condensation-limited
implies. The two-phase lag exposure shrinks with it, since acetylene is gas and stays
momentum-coupled.
**And the flown nozzle collects almost none of it.** At the exit plane the expansion parks
**66-82% of the carbon in C3**, which has banked ~62% per carbon of what condensation would
give and is a long way from done. From the exit state to acetylene equilibrium is **59 points
of atomisation**; from acetylene to condensed carbon is **7**. The missing energy is unfinished
gas-phase recombination, not failed nucleation, and it is unfinished because the nozzle stopped
1,000-1,500 K too hot. Same conclusion as **The throat is the lever**, reached from the carbon
side.
**What is still open is kinetics, not thermodynamics.** The Damkoehler work prices H+H+M only,
so nothing shows the `C -> C3 -> C2H2` path keeps up during the expansion. It is ordinary
combustion kinetics (`C2H + H2`, `C2H2 + H`), not nucleation theory, and it is worth 59 points
against soot's 7. Two hazards: C3 is the companion's least trustworthy species (harmonic
treatment of a quasilinear bend) and it is now carrying most of the carbon; and the evaluated
literature has **one** measurement of `C + C + M` and **nothing** for `C + H + M`, so the
remaining 7 points cannot be settled by a rate coefficient the way the H2 channel was.
_Avoid_: quoting the 880 s carbon-frozen floor, which assumed the whole 43% was hostage.

**The throat is the lever (2026-09-09, W6)**:
The paper posed throat area as a chemistry knob, holding density up so recombination keeps up.
**Right knob, wrong reason, and it points the other way.** Chemistry is in surplus by two
decades. What limits the return is that the nozzle does not expand far enough: at `A/A* = 4.04`
the gas leaves at 5,300-5,600 K still holding 70-76% of its store, because at 5,500 K
*equilibrium itself* holds the bonds broken. The bore is fixed at 28.3 m^2, so the throat is
the only expansion-ratio knob there is.

| throat | A/A* | conversion | eta_jet | eff Isp | GN.s/load | turnovers | sets k? | blowdown |
|---|---|---|---|---|---|---|---|---|
| 7 m^2 | 4.04 | 0.406 | 0.621 | 709 s | 0.696 | 6.8 | **no** | 8.0 ms |
| 4 m^2 | 7.07 | 0.460 | 0.661 | **780 s** | **0.765** | 11.9 | yes | 14.0 ms |
| 2 m^2 | 14.14 | 0.523 | 0.704 | **858 s** | **0.841** | 23.8 | yes | 28.0 ms |

**Narrowing to 2 m^2 is worth 21% and closes about a third of the gap**, 43% down to 31%. It
does not pass the magnet, which an earlier reading of this table on the full-recombination
ladder had it doing. What it does do is take `eta_jet` to 0.704, the top of the 0.6-0.7 band
Inatomi's solenoid scaling returns. **Three independent arguments still converge on narrowing it**: the Isp gain, the
sealed-vessel turnover count that fails at 7 m^2 and passes at 4, and the freeze margin that
stays comfortable at 4 everywhere.
**The cost is blowdown and it is unpriced.** Choked flow goes as throat area, so the pulse
stretches 8 -> 28 ms while the throat passes the same power through a third of the area. Both
are N9 items 1-7 and neither has been run, so every number above is an **upper bound**. The
2 m^2 row also exits at 4,349-4,561 K, into the range where the companion's EOS omits condensed
carbon and stops being physical.
_Avoid_: quoting the 2 m^2 row as a result. It is what the chemistry allows, not what the wall
permits, and N9 has not priced the 28 ms pulse it needs.

**The two nozzles were never on the same convention (2026-09-09, and it is the largest
correction in the batch)**:
`sec:jet_efficiency` factors the paper's jet efficiency as `eta_jet = eta_chem * eta_geom`, and
the magnetic nozzle's **1,249 s uses 0.775 = 0.910 x 0.852**, where 0.910 is `eq:eta_chem`
charging water its bond energy at 75 km/s. **The walled ladder was scored at 0.852 alone**, with
this file's own assumptions line saying "full recombination" out loud. That is `eta_chem = 1`.
So the paper charged the magnet for its chemistry, charged the wall for none, and printed the
two side by side.
**The companion has now measured what the wall returns.** Through the flown 7 m^2 throat the
methane nozzle converts 0.406 of the chamber's internal energy into directed KE, so the exhaust
runs at `sqrt(0.406) = 0.637` of the loss-free speed the ladder was quoting.
**Where the missing 59% goes, and it is two different things.** At the exit plane the gas still
holds 69.8% of its atomisation store and bonds are 74.2% of the budget, so unrecovered chemistry
alone costs 0.742 x 0.698 = 51.8 points of `u`. The other ~8 points leave as heat: the exhaust
is still at 5,584 K.
**Those two live in different factors, and this is the easy mistake.** `sec:jet_efficiency` puts
unrecovered chemistry in `eta_chem` and **exhaust-speed spread in `eta_geom`**, with divergence,
radiative escape and mass the field fails to grip. The companion's conversion covers **both**,
because its `u_e` is the bulk axial speed at a plane where the gas is still hot. Multiplying it
by the magnet's 0.852 charges the exhaust heat twice; a first pass at this correction did that
and reported 571 s.
**What is left for a walled `eta_geom`** is divergence (~0.98, bell) and radiative escape
(~0.994, on the section's own 1.2%). No field, so nothing fails to grip. That is **0.974**, and
`eta_jet = 0.637 x 0.974 = 0.621`, giving **709 s**.
**The wall recombines BETTER than the plume it is compared against and loses anyway.** It hands
back 30.2% of its store where `sec:watering_it_down`'s water plume freezes with 90-100% still
held. It loses because capping temperature forces `k` from 8.52 to 19.56, and a bigger slug
spreads the same collision thinner, 136.8 MJ/kg against 295. That turns bonds from 18.4% of the
budget into **74.2%**. The wall wins the argument it was adopted to win, and the slug it needs
to win it is what costs the burn.
**What it does to the headline.** The section claimed 1,129 s against 1,249 s, a 10% gap, "the
price of a device that exists." **Matched, it is 709 s against 1,249, a 43% gap**, ledger 0.696
against 1.225.
**One thing cuts the other way and it is not small.** The 0.775 is a **performance target**, not
a solve: `sec:jet_efficiency` calls it that, at 147% of the reflection baseline, and the one 3D
pulsed nozzle simulated under the same definition (Schilling) returns 0.34. The wall's 0.621 is
computed, sits inside Inatomi's measured 0.6-0.7 band, and delivers about four fifths of what
the magnet is *aiming at*.
_Avoid_: quoting any walled Isp without saying which `eta_chem` and which `eta_geom` it carries.
Never set a companion "total" or "effective" Isp beside a paper figure; neither carries
`eta_geom` or the drift term.

**Conversion is a chemistry result, not a nozzle constant (2026-09-09, W8; N12 answered)**:
The ladder used to charge every fluid the same conversion fraction. **The companion solved three
through identical geometry and they do not agree**: hydrogen 0.532, water 0.415, methane 0.406.
Hydrogen's store banks straight into H2; methane's parks in C3.
**N12 asked whether this overturns the fluid choice. It does not, it widens the margin.**
Hydrogen's Isp lead grows to 53%, but its launch ledger falls to 0.604 against methane's 0.696,
so methane wins by 15% where the full-recombination ladder had 32%.
The reason is the drift term: `w/k` is 9,653 m/s against hydrogen's small slug and 3,834 against
methane's large one, so lowering everyone's exhaust makes that fixed penalty bite hydrogen 2.5x
harder. **Hydrogen's advantage is real and its ledger is worse**, which is the same verdict the
section already reached on tank volume.
**The `1/sqrt(m_bar)` scaling cannot settle the ordering**, because that law assumes a common
conversion fraction and this is exactly where it fails.
_Avoid_: reading a fluid's Isp lead as a ledger lead on this architecture; the drift term
reverses them.

**Thermal nozzle citation ladder (and what each source does not do)**:
`\cite{bray1959recombination}` is the mechanism: a dissociated flow tracks equilibrium until
the expansion outruns the three-body rate, then freezes suddenly. That criterion **is** the
confinement argument. `\cite{gordon1994cea}` and `\cite{gorrell2024dissociated_h2}` give the
direction at flight scale only; flown H2/O2 chambers run near 3,500 K and Gorrell's KIWI-4BE
enters at 0.7% atomic hydrogen, so neither bounds a fully atomised 10,000 K chamber.
`\cite{augelli2013project242}` is the only anchor at our temperature and it **supports** the
claim once its arithmetic is read rather than its prose (see below).
_Avoid_: citing flown H2/O2 engines as evidence that recombination completes from full
atomisation; they are barely dissociated to begin with.

**Project 242 read in full (2026-09-08): its own number needs recombination**:
The PDF has been read. The prose is conservative and the arithmetic is not, and the arithmetic
is what the section should cite.
Their text says "plasma recombination is really fast, but **molecular recombination is not**"
and claims performance was computed without it at "of the order of a factor 1.2" against
equilibrium. Their carried baseline is 2700 s at 3200 N, and 0.5*F*ve = 42.4 MW against the
43 MW they state, so 2700 s is the number they flew the mission on.
**2700 s needs 351 MJ/kg of stagnation enthalpy.** Sensible-only hydrogen at 10,000 K supplies
206 (2071 s); with full dissociation returned it supplies 421 (2957 s). So their figure implies
**67% of the dissociation energy returns**, sits at 91% of equilibrium (a reduction of 1.10,
inside their own stated 1.2), and frozen-molecular would need a **17,000 K** chamber against
their own 9,500 K radiative ceiling. There is no reading in which 2700 s is a frozen number.
**SETTLED by the companion, 2026-09-09 (W2), and it is the strongest result in that return**,
because it is a published case reproduced and a stated contradiction resolved the way the design
needs. Equilibrium hydrogen at 10,000 K, both columns being ceilings on a perfect nozzle:

| p | Isp equilibrium | **Isp frozen** | store return 2700 s needs |
|---|---|---|---|
| 1 bar | 3,070 s | **2,229 s** | 0.52 |
| 10 bar | 2,992 s | **2,122 s** | 0.63 |
| 100 bar | 2,959 s | **2,085 s** | 0.67 |

**2,700 s is 24-29% above the frozen ceiling at every pressure in "a few bar."** No nozzle,
however good, reaches it without recombination, and it sits comfortably inside the ~3,000 s
equilibrium ceiling, so it is not absurd either. It needs 52-63% of the store back, bracketing
the paper's 67% estimate. The paper's supporting figures are right in shape and 5-10% low: 206
against a solved 217-239, 421 against 421-453. The 351 is exact.
**Why this matters more than a validation.** The section rests its case on running 139x Rubbia's
number density. That argument needs Rubbia's own case to *have* recombination in it, or the
density scaling starts from zero. It does.

**Why Rubbia cannot run dense, and we can**: fission fragments must stop in about
0.5 mg/cm^2 of gas. Range against density: 12.5 mm in his cold wall gas at 0.40 kg/m^3,
820 mm on his hot axis at 0.006, **4.7 mm in our 673 m^3 chamber and 1.4 mm in the 200 m^3
one**. At our density a fragment deposits inside the wall's own boundary layer, which is the
failure his geometry exists to avoid. **His density is set by his heat source, not by his
nozzle.** A 25 kg impactor at 75 km/s has no range to match and denser only helps it couple.
Ours runs 139x his number density, so about 19,000x on the three-body rate before the longer
residence is counted. That is the whole confinement argument, with his engine as the anchor
rather than as a counterexample.
Other numbers now pinned. 230 MW thermal of which **43 MW propulsive and 190 MW rejected
through a 3 t radiator, so 18.7%, not the 22% remembered**; fission-fragment extraction from
the foil 34% at 1 mg/cm^2 falling to 24% at 3. The **9,500 K radiative ceiling is Rubbia's
own** ("the required power to increase the temperature is diverging"), which is why 10,000 K
is the right operating point and now has a citation. He splits the radiation the way a single
optical depth cannot: **line radiation is absorbed in the gas and acts as added conductivity,
continuum radiation escapes to the walls**, so the wall load is the free-electron continuum
only. And **his wall protection is transpiration**, gas flowing radially inward through a
porous carbon--carbon wall with peak temperature on the tube axis, a far better precedent for
the film than the nuclear light bulb.
_Avoid_: repeating their prose about molecular recombination without their arithmetic; taken
alone it reads as a refutation of this section when it is the opposite.

**Pulsed NTR (Arias 2016, AIAA 2016-4685): read and declined 2026-09-10**:
A bimodal solid-core NTR run as a TRIGA-like pulsed reactor, with prompt neutrons carrying their
kinetic energy past the fuel into the hydrogen. Proposed as a second high-temperature anchor
beside Rubbia and **not taken**, on four counts.
**It states no temperature and no pressure**, and neither nozzle chemistry, TRISO nor shock
loading appears in it. The fuel is MOX/UO2 at a 1 cm cylinder radius, or thin plate quenched by
lithium, and there is no fuel-survival argument to borrow.
**Its implied temperature is the error this section exists to avoid.** From its own
`Isp = Isp_0 * sqrt(f_n*N + 1)` with `f_n = 1/20` and `N = 1e2` to `1e3`, on `Isp ~ sqrt(T)` at
fixed `c`, the chamber runs 6 to 51 times its 900 s baseline point: **16,000 K to 140,000 K**.
Fixing `c` fixes the composition, and hydrogen is dissociated and ionising across that whole band.
See **Why +20% of temperature buys only +2.7%**. Rubbia's 9,500 K stays the only anchor.
**Its pressure is a steady core's**, 38.6 bar on NERVA XE, so ~10x Rubbia's few bar and ~1/16 of
our 636 bar. Pulsing reshapes the temperature history and not the pressure, which is why no shock
appears in the concept at all.
**And its own heat balance does not close.** At 333.6 kN and 900 s the jet power is 1.47 GW, so
`N = 1e2` leaves ~140 GW of fission-fragment heat in the fuel (micron fragment range in oxide; a
1 cm rod keeps essentially all of them). That is **~2,200 t of radiator** at Rubbia's 190 MW per
3 t, or **33 t/s of lithium** dumped against 37.8 kg/s of hydrogen.
Two citing works on record, one the author's own follow-up on decay heat at shutdown. Full text
paywalled; the derived figures above are ours, not theirs.
_Avoid_: re-proposing it from the Wikipedia article, which rests on this one conference paper and
carries a standing `{{Why}}` flag on the `f_n*N` step (the fraction does not change when the core
is pulsed). No external pulsed-fission precedent has been found close enough to transfer either:
TRIGA was considered on 2026-09-10 and declined as well, being a fuel element under a power
transient rather than a liner under impact. The liner question stays where it was, with N9
items 1-3 and the arrival transient.

**Chamber geometry (short and dense, methane numbers)**:
Keep the paper's 3 m bore from `eq:bore_from_length` and shorten the column. Methane carries
489 kg per pulse at 200 m^3 and 478 at 400, against ammonia's 714, so 514 kg total and about
8.7 t of carbon overwrap. **And the length is no longer a lever** (W3): the equilibration count
is `A_bore/(f A*)` and the column length cancels exactly, so the short column is admissible on
the same terms as the long one and the choice is thermal and structural. The table's pressures
are confirmed by the companion, 642 bar at 200 m^3 against 636 and 190 at 673 against 189.

| V | L | p | tau | MJ/m^2/pulse | C um/pulse | front contact | swept then | heat sink |
|---|---|---|---|---|---|---|---|---|
| **200 m^3** | **7.1 m** | **636 bar** | **45.0** | **0.42** | **3.2 um** | 6.5 m | **151 kg** | **73%** |
| 400 m^3 | 14.0 m | 318 bar | 16.0 | 1.13 | 8.6 um | 6.5 m | 77 kg | 52% |
| 673 m^3 | 23.8 m | 189 bar | 7.3 | 2.29 | 17.5 um | 6.5 m | 45 kg | 28% |

Pre-charge at 200 m^3 is **1.4 bar** of methane vapour at 111 K, and the same mass sits at
**0.70 bar in 400 m^3 and 0.41 in 673**, so at all three there is no bag, no membrane and no
atomiser. Quote the pre-charge with its volume; ADR-0016 quoted 1.4 bar without one. Smaller is
better on every thermal axis and the ordering is the same as it was for ammonia.
**One thing got worse in the flip.** Methane's regenerative sink is tighter, because its latent
heat is 511 kJ/kg against ammonia's 1371 and it carries 31% less mass per pulse. Where ammonia
absorbed 100% of the wall load at 200 m^3, methane absorbs 73%, leaving about 38 GJ over a
100 s burn, or ~380 MW of radiator. Superheating the methane past ~400 K before injection
closes it, and the classic limit on that is **coking in the cooling channels** -- which in this
engine is wanted rather than feared, since the same carbon is the liner. Unresolved.
**The short column is admissible only if a sealed vessel escapes the `sec:needle_through_fog`
coupling problem** (N9 item 0). Until that returns, 400 m^3 over 14 m is the conservative
middle.

**Sprayed graphite film, and why methane may retire it**:
A few microns of carbon-loaded spray laid on the wall between pulses, the trick
`sec:lightweight_pusher_plates` uses on the plate and GA-5009 used on Orion (~150 um of
antiablation oil on a 0.8-1.5 s recycle, against 3.2 um on a 0.5 s recycle here). It does the
opacity job, so the wall can be a thin non-load-bearing steel or nickel skin behind the
composite overwrap rather than a thick refractory liner.
**With methane the spray may be unnecessary.** The exhaust carries 376 kg of carbon per pulse
against a liner loss of 1.26 to 13.9 kg, so 0.34% to 3.7% redeposition makes the liner
self-healing. A water or ammonia exhaust carries nothing that could rebuild it. **Open**:
whether it nets positive, and whether carbon deposits in the **throat**, where a drifting area
is the one dimension a nozzle cannot tolerate. The throat is the hottest and fastest station so
it should self-clean. Both are N9 items now.
**The film is a front shield and a convective coolant, not a radiation shield.** Equilibrium
radiation is handled by the chamber's own optical depth. A thin film adds an optical depth near
0.03; being optically thick would take the whole slug. Where it earns its keep is the shocked
front, which at the 6.5 m contact station has swept 151 kg at 200 m^3 against 45 kg at 673.
_Avoid_: claiming the film shields equilibrium radiation; a reviewer will check the optical
depth.

**Thermal nozzle section scope (decided)**:
Self-contained subsection under `sec:jupiter_only_growth`, carrying its own ladder table, plus
one sentence in `sec:minimum_nozzle` pointing at a non-magnetic option on the head-on leg.
**Nothing existing is re-scored.** Deliberately declined: re-scoring the minimum-rocket
conclusion (the 8.7 t methane vessel against the magnet's 30-87 t of structure plus
conductor, after fringe and D=1.7, would move the 13-87%-of-a-100-t-craft headline) and re-scoring the growth chain at
709 s. Both are companion-repo asks and both stay open, and the second is now the one that
matters: forward thrust needs only `eta_jet > 1/sqrt(1+k)` = 0.220, which the wall clears at
0.621, and `tab:mass_interest_growth` crosses from losing to growing near 0.55, which it also
clears. Turning "above the threshold" into a growth multiple needs the rerun at k = 19.56.

**Hydrogen thermal nozzle**:
A walled de Laval chamber that catches the head-on PuffSat, lets it merge with a charge of
cold hydrogen gas, and expands the ~10,000 K product through a physical throat. The
non-magnetic alternative for the Earth-to-Jupiter departure burn (`sec:split_push`, the
head-on leg), and the only leg it is proposed for. Precedent is Rubbia's fission-fragment
engine, Project 242, which heats hydrogen to the same temperature continuously.
Hydrogen is not a preference but the only admissible working fluid: at the chain's slug
ratio `k = 8.52` and 75 km/s closing, hydrogen sits at 8,360 K where helium sits at 93,400 K
and nitrogen at 238,000 K. Holding 10,000 K takes `k = 7.99` of hydrogen against 86.7 of
helium or 63.4 of nitrogen, so every other gas blows the launched-slug budget. Two reasons:
992 mol of particles per kilogram after dissociation (4x helium, 14x nitrogen), and
214 MJ/kg parked in broken H-H bonds, which is storage that costs no temperature.
_Avoid_: "thermal rocket" alone (it is not reactor-heated); calling it a fallback for the
overtake push, which is a different leg with a pusher-plate option already priced.

**Cool hydrogen fallback** (framed 2026-09-16 grill; criterion: effective Isp, for now):
If the wall cannot take 10,000 K, the hydrogen charge can run cooler by carrying more of it. The
paper's 10,000 K choice stays as Seth framed it: hydrogen is more efficient (companion 1143 s),
methane is cheaper, denser and easier on the vessel (738 s; pV share 18.9% against 25.7%).
A cooler, heavier hydrogen charge is the option held behind that choice, not a replacement.
_Paper framing_ (decided): one paragraph and a five-row table after the fluid comparison in
`sec:steel_chamber_service`, naming **7,000 K** as the illustrative fallback, giving the
crossover band, and flagging in one sentence that the chain's preferred `k` is not re-scored.
_Numbers_ (`todos/cool_hydrogen_slug.py`; H2 <-> 2H stat mech, full-blowdown equilibrium nozzle,
anchored to the companion's 1143 s at 10 kK; 80 m^3 per 10 kg rod; 75 km/s; hydrogen taken as
fully recombining, so an upper edge):

| chamber | k | peak p | effective Isp | impulse per impactor | H2 dissociated |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 10,000 K | 7.8 | 867 bar | 1144 s | 1.00x | 91% |
| 8,000 K | 9.8 | 779 bar | 1108 s | 1.22x | 74% |
| 7,000 K | 12.6 | 762 bar | 1080 s | 1.52x | 55% |
| 6,000 K | 18.8 | 804 bar | 1029 s | 2.17x | 31% |
| 5,000 K | 31.5 | 934 bar | 933 s | 3.30x | 12% |

Hydrogen falls to methane-at-10,000 K (738 s) near **3,600 K** on the companion pair, or near
**5,000 K** if both expand deeply (W17 1012-1045 s); to methane's flown 12,000 K deep cells near
5,300-5,600 K. Isp falls because `k` rises, not because chemistry is lost: at 5,000 K only 12% of
the hydrogen is dissociated. Peak pressure is least near 7,000 K (pV/U 0.217 against 0.246).
_Wall, rough scalings_: liner flux ~T^1.8 (W14), hydrogen ~2x methane at equal T (Bartz, M^-0.6).
Against 10,000 K hydrogen, 7,000 K gives ~0.5x peak flux, ~0.7x heat per pulse, ~0.46x per N.s;
5,000 K gives ~0.3x, ~0.54x, ~0.16x. Radiation ~T^4. Far less atomic hydrogen at the graphite.
_Fill_: at 77 K the charge sits at 5.0 bar (7,000 K) or 12.5 bar (5,000 K) against 3.1 bar, so the
throat film thickens from 250 um to ~400 um or ~1 mm (tear near 10 bar per 250 um).
_Open, stated plainly in the paper_ (no companion ask, decided): the growth chain prefers the
departure `k` near 7 (8.52 returns 92% of achievable growth, magnetic `e2`); a larger charge moves
away from it unless the efficiency's rise with `k` (0.53 -> 0.72 here) shifts the optimum. Not
re-scored.
_No water in the charge_ (decided): its oxygen attacks the graphite hot face
(`sec:material_chamber_plug`), and regenerative coolant carried into the 77 K fill warms it before
impact (28 kg boiled and frozen ~82 MJ, +33 K, +43% fill pressure at the 5,000 K charge).
Regenerative cooling stays with the hydrogen feed, as the paper already describes.
_Avoid_: "10% impactor at 5,000 K" (10% fixes k = 9, about 8,600 K); presenting the cool charge as
a pressure cushion (peak pressure is not lower at 5,000 K); a water additive in a graphite-faced
chamber.

**Confinement recovery (why a wall beats a field on chemistry)**:
The argument that earns the thermal nozzle its place rather than merely substituting for a
magnet. `sec:watering_it_down` finds the water plume freezes chemically because a magnetic
nozzle lets it free-expand: by the time it is cool enough to re-form it has thinned to
0.02 kg/m^3 and run out of time, stranding 19-47% of the dissipated budget. Three-body
recombination goes as `n^2`, and a physical throat does not let the gas thin. The walled
expansion crosses 3,500 K near 0.12 kg/m^3, six times denser and thirty-six times faster.
_Avoid_: presenting this as a TRL argument; the TRL point is secondary and weaker.

**Head-on effective Isp (hydrogen, the fork that decides the section)**:
Effective exhaust velocity charged against the ship's own hydrogen at `k = 7.99` and
75 km/s. **1,490-1,630 s if the exhaust recombines, 510-600 s if it freezes**, against
1,250 s for the water slug the paper already flies. 64% of the pulse energy sits in broken
H-H bonds, so the whole case rests on **Confinement recovery**. Owed to the companion impact
simulation: solve H+H+M along the de Laval expansion and report the frozen fraction.
_Avoid_: quoting 1,500-1,700 s without naming the recombination condition.

**Detachment (and magnetic drag)**:
The release half of plasma-field coupling, and the mirror image of `Rm`. **Magnetic drag** is
the failure mode: plume that does not let go of the diverging field lines follows them
outward, loses axial momentum and lands off-axis. Hoyt et al. (MACH2) find it is *the* primary
driver of steady-state nozzle efficiency; Cassibry & Wu give the release condition as the flow
crossing from **sub-Alfvenic to super-Alfvenic**, i.e. faster than `v_A = B/sqrt(mu0*rho)`.
Resolved 2026-09-03: **we clear it, and structurally rather than by luck.** Substituting the
standoff condition `B^2/2mu0 = p` gives `v_A = sqrt(2p/rho) = sqrt(2 R_g T / Mbar)` --
**density cancels exactly**, so the bag radius (tuned at length in `sec:watering_it_down`)
does not move this number at all. `M_A` = **1.63** at the coldest pulse, **2.06** at the
hottest, two independent routes agreeing to 3%. And since `c_s = sqrt(gamma R_g T/Mbar)`,
`v_A/c_s = sqrt(2/gamma) = 1.095` wherever the field stands off the pressure: **in a beta ~ 1
nozzle the Alfven surface sits ~10% past the sonic throat**, so a standoff-sized magnetic
nozzle releases its plume exactly where a de Laval nozzle wants release. Past the last coil
the margin only grows (`p ~ R^-5` against a vacuum field's `R^-6`). Probe:
`todos/alfven_detachment_probe.py`.
**Residence, not resistivity** (added 2026-09-03): the reason Schilling's plume dies is NOT
that his coupling is lossier. His hot metal plasma at 1e5 S/m runs `Rm` ~ 300 early to 3e4
late, against our 39-650 -- **his field grips more cleanly than ours, per interaction.** He
loses because his plasma cannot *leave*: (a) his field has **gaps** (Ampere on a loop inside a
32-strut cage encloses zero net current, so field lives at the struts) and he flew no liner or
plate behind them; (b) his **strongest field is at the closed apex**, a magnetic bottle, so
plasma driven up that gradient exits only back through the gaps. We share neither: a solenoid
winding is continuous (walled by field, not fenced), `sec:watering_it_down` puts a pyrolytic
graphite liner + aluminium shell behind it at a booked 4.9 kg/pulse, and the 20 T -> 5 T graded
profile has **no local minimum**, so every gram has a downhill path out and the plume is *born*
at the strong end rather than driven into it. A nearly lossless coupling still empties a plume
that never leaves.
_Avoid_: calling this a bound on `η_geom` (clearing a necessary condition is not computing a
value; three contributions remain, being divergence, speed spread and radiative escape);
treating the 2450 K `Rm = 1` cliff as "the field fails" (once super-Alfvenic, letting go is
the *intended* end state, and the floor that actually binds is the 3800 K leak limit); saying
our coupling is more conservative than his (it is not -- see residence above).

**Reflection baseline (`eq:reflection_baseline`)**:
What `η_jet` would be if the nozzle only *reflected*: reverses every particle whose LAB-frame
axial velocity points at the ship, loses every transverse component. The mirror acts on the
lab velocity, so **drift and thermal terms do not add** (getting this wrong was the
2026-09-03 error, corrected same day; the bad form gave 1.06 at `f_d = 0.5`). With
`f_d` the share of pulse energy in bulk drift,

    eta_refl = 1/(2*sqrt(1-f_d))   for f_d <= 1/2
             = sqrt(f_d)           for f_d >= 1/2

giving **0.500** drift-free (0.46 Maxwellian) and rising only slowly from there.

**The drift is small where we operate, and dilution spends it.** Only the projectile brings
kinetic energy, the slug brings mass, so `f_d = 1/(1+k)`:

| k | 1 | 3 | **8.5** | 24 | 30 |
|---|---|---|---|---|---|
| `f_d` | 0.500 | 0.250 | **0.105** | 0.040 | 0.032 |
| baseline | 0.707 | 0.577 | **0.529** | 0.510 | 0.508 |

So the collision geometry is worth **~3% at the k we fly**, not the factor of two first
claimed. Same magnitude for **overtake as for head-on** (`|−V+u*mu|` has the same
distribution), but the *burden* differs: head-on, a nozzle doing nothing still yields
`+sqrt(f_d)`; overtake, doing nothing yields `−sqrt(f_d)`, so the field must reverse the
drift too.

**NOT a ceiling, and this is what actually carries the argument.** A diverging field *turns*
flow as well as reflecting it, converting transverse momentum to axial. Every working nozzle
sits above its own baseline: published solenoids reach 0.65-0.85 collimation on drift-free
plumes, i.e. **130-170%** of their 0.50. Our 0.775 is **147%** of our 0.529 at k=8.5.
**We ask a solenoid for what solenoids deliver.** Schilling's strut cage returns 68% of his,
the only device in the comparison below a plain mirror, which indicts his topology rather
than pulsed nozzles. Probe: `todos/reflection_baseline.py`.
_Avoid_: calling it a ceiling or upper bound (a turning nozzle exceeds it, and ours must);
saying "the drift is the difference" (it is ~3% at flown k; the turning is the difference);
adding `sqrt(f_d) + (1/2)sqrt(1-f_d)` (wrong, exceeds 1); confusing it with **field's share**,
which is the mass-side argument and legitimately uses `f_d = 0.25` at the near-Sun 3:1 mix.

**`kappa` (rupture criterion)**:
`kappa = 12 pi E_p R0^3 / (mu0 |mu_d|^2) = E_p/E_M`, the cloud's **kinetic** energy over the
**dipole** field energy integrated **beyond** radius `R0` (the coil-to-target distance), with a
threshold separating *quasi-capture* (clean deflection) from *rupture* (plasma bursts the field
and leaks). From **Nikitin & Ponomarenko 1993**; the value **0.4**, for a cloud born **on the
field axis**, traces to **Vchivkov 2003**; Hyde's flown design at **0.2**; the one bench
measurement is **0.077** (Kawashima 2016, who call 0.4 an overestimate for their own one-sided
plume). **Our standoff sizing pins the bore-only ratio at `1/(gamma-1) = 1.5` identically**, a
tautology of the rule rather than a property of the magnet, since `E_field = pV` and
`U = 1.5 pV`. Counting bore-downstream plus exterior field brings it to **0.99-1.22**; counting
only field outside the plume's own volume gives **2.9-6.5**. Posture (ADR `0009`): **declined**,
because `kappa`'s denominator presumes a cloud small against the field structure, which our
bore-diameter plume is not, and because rupture is a bubble-bursting failure of an isotropic
ball born at a point. Exposure if wrong is quoted in the paper: hot-pulse structure 10-30 t
becomes **37-112 t**, which would undo `sec:mass_interest`'s single-Starship claim. Decided by
the `sec:solid_PuffSats` impact sim.
Probes: `todos/epsilon_b_probe.py`, `todos/field_energy_integral.py`.
_Avoid_: calling it `eps_b` (that is Zakharov's separate ion-Larmor-radius parameter, ~1e-4 for
us, and the mix-up was in the paper until 2026-09-03); crediting the criterion to Zakharov;
saying "inside a solenoid" for the 0.4 (it is a cloud on the field axis); quoting 0.99-1.22
without noting it is the flattering reading of an ambiguous denominator; calling the criterion
refuted (it is declined as non-transferring, conditionally).

**`E_B/E_p` (field-poor exposure)**:
The inverse of `kappa`, and the same argument arriving from performance rather than rupture.
Five sources put the nozzle optimum at field energy several times plasma energy: Nagamine 1999
and VISTA at **5**, Hyde's flown design at 5, Inatomi 2023 simulating at 5 to peak efficiency,
Saito 2018 **measuring** extraction saturation above **4.3**, Itadani 2018 **measuring**
`beta ~ 10`. **Our standoff sizing puts it near 1**, so the magnet is field-poor by ~4x, and
Inatomi's momentum efficiency at the optimum is **0.6-0.7** under our own `eq:eta_jet_def`
against the **0.775** `sec:methalox_rebuttal` requires. Posture (ADR `0010`): **conceded**, and
answered on **ionization**, not geometry. Every number was taken on a thin fully ionized plasma;
ours is 0.32 kg/m^3, 1.3 eV, **5% ionized**, and a neutral feels no field at any ratio.
_Avoid_: answering this the way `0009` answers `kappa` (Inatomi is a scaled solenoid, so the
geometry argument does not transfer); calling the ratio speculative because the field's impulse
magnitudes diverge 3-7x (a dimensionless optimum survives calibration error, and two of the four
sources are measurements); saying no published solenoid states `eta_jet` (Inatomi 2023 does).

**Driver power (what a pulsed nuclear engine pays and we do not)**:
Every pulsed nuclear concept must charge something to light the *next* pulse, at MJ scale on a
~1 s turnaround. Photovoltaics and heat cycles are too heavy at that duty, so VISTA, HOPE and
PuFF all take the energy back out of the exhaust with a **flux compression generator** (FCG):
the plasma shoves the field ahead of itself and the changing field drives current into
capacitors. That forces the magnet into two parts, superconducting **seed coils** holding the
field plus conducting **thrust coils** taking the induced current. Cost: Schilling's point
design is **35 t for 1.2 MJ**. **We build the identical two-part magnet
(`sec:watering_it_down`, citing Romanelli) for the opposite purpose**: the copper shell exists
to keep induced current *out* of the REBCO, and the 13.4 MW is dumped into argon, never
banked. Our pulse is not driven, since the energy arrives in the projectile paid for by the
orbit, so the only onboard power need is cryostats. That is **kW drawn steadily for years**,
exactly the shape solar plus a battery fits and an FCG does not. Stated in
`sec:epstein_drives` beside the neutron-shield argument, which has the same form.
_Avoid_: claiming the FCG harvest is what costs those designs their nozzle efficiency (VISTA
takes ~1% of available power, and Schilling's 0.34 is computed with no extraction at all);
proposing we harvest our own eddy current (13.4 MW is thousands of times the cryostat load).

**Field's share (of a pulse)**:
The fraction of each pulse's collision energy the magnetic nozzle's field must actually
catch and redirect, as opposed to energy that exits the open back unaided. Both the
virial floor and the standoff radius scale linearly with it. Working number **~1/2**
(band ~0.3–1), decided 2026-07-14: the 3:1 diluted fireball drifts at only Mach ~0.8
(155 km/s drift against ~200 km/s internal sound speed; ~75% of pulse energy
thermalizes), and the head-on stagnation region squirts radially into the field, so the
plasma is a slow explosion, not a collimated jet. Mini-Mag Orion's isotropic fission
burst has share ≈ 1. The only route below ~1/2 is the hybrid nozzle, where a sacrificial
low-Z absorber takes the bulk blast and the field stands the hot core off it. Posture
(revised 2026-07-14, same day): the paper's quoted numbers are the **pure magnetic case
at share ½**; the hybrid is mentioned as a conditional refinement (roughly 2× nozzle
mass saving at share ~0.15) whose viability hangs on an unverified wall-heating
fraction (f_wall ≲ 3e-4, an impact-sim deliverable), so it is not load-bearing for any
quoted mass.
_Avoid_: "the field only trims divergence" (pre-2026-07-14 wording; overstates
collimation); claiming a small share without invoking the absorber.

**Virial floor (magnet mass)**:
The minimum structural mass of any magnet holding field energy `E_B`:
`M ≳ (ρ/σ_eff)·E_B`, from reacting the Maxwell stress, independent of conductor
technology; chained through the standoff condition,
`M ≳ (ρ/σ_eff) × (field's share) × E_pulse`. `σ_eff` is **strain-throttled**, not the
material's tensile strength: structure at the winding radius stretches with the REBCO
tape (limit ~0.4% elongation), so it can only develop (modulus × 0.004). Adopted band
(2026-07-14) **0.4–1.2 MJ/kg**: standard carbon fiber plain build at 0.4; high-modulus
(M55J-class) fiber plus assembly pre-compression (~ −0.25% squash, widening the usable
window to ~0.65%) at 1.2. A Kevlar/aramid overwrap is an *implementation of
pre-compression* (its high elongation lets it be wound at high pre-tension), not an
escape from the strain limit; as plain stiffening its low modulus makes it worse than
carbon, and creep limits sustained pre-tension. Mini-Mag's 200 t at 340 GJ sits at or
below the strain-matched floor, so treat it as their claim, not a validated benchmark.
Verified against the sources 2026-07-14: AIAA 2003-4525 specifies the nozzle in one
sentence (5 coils over 11 m, 10 MA each, ~200 t total) with no conductor type, field
strength, structural material, or mass breakdown; Lenard & Andrews 2007 adds nothing on
the coil. The 200 t is an unengineered point-design allocation, and no shield fraction
can be extracted from it.
_Avoid_: sizing winding structure by tensile *strength* (strain compatibility throttles
it); framing the constraint as cryogenic material survival (cold mildly helps; the
stretch-together geometry is the constraint).

**REBCO tape term (conductor mass)**:
Second term of the two-term nozzle mass model. Ampere-turns ≈ `2RB/μ₀` regardless of
conductor quality, so tape mass ∝ `R²B/I_tape` ∝ `(share·E_pulse)^(2/3)·B^(−1/3)`.
It falls more slowly than structure as pulses shrink, so **tape dominates small
nozzles**. At the adopted 20 T / 20 K anchor (SPARC-class working point, 300–600 A per
4 mm tape) with the scenario's own pulse energy (477 GJ for 2.5 kg at 618 km/s closing,
share ½): 100 g pulse ≈ 18–36 t tape vs ≈ 8–24 t structure (total ~26–60 t, replacing
the paper's "single-digit tonnes"); 2.5 kg pulse ≈ 150–310 t tape vs ≈ 200–600 t
structure (total ~350–900 t). Those tape figures assume standard 3.5 g/m tape; the
adopted policy is thin-substrate/thin-copper tape (30 µm Hastelloy + 5 µm Cu/side,
~1.5 g/m, a commercial product) wherever tape is dominant or comparable, cutting totals
to ~16–40 t (100 g) and ~265–730 t (2.5 kg). The copper floor is quench protection, not
resistance. Full derivation in `todos/nozzle_rewrite_plan_2026-07-14.md`, destined for
a new paper appendix with the math inline (closed-form, hand-checkable; the main text
quotes only the thin-tape band totals and points there). A calc-repo module is optional
follow-up for a sweep figure, not a gate (revised 2026-07-14 from "repo first").
This term is the concrete identity of the former
"minimum-coil-size floors". Model lives in the calc repo with the `rebco_tapes`
(Senatore 2024) current-scaling relations.
_Avoid_: "conductor mass is negligible with REBCO"; the pre-2026-07-14 "single-digit
tonnes" claim.

**Minimum-rocket conclusion (two anchors + ship classes)**:
How sec:minimum_nozzle states its bottom line (decided 2026-07-14): quote both nozzle
totals at the adopted thin-tape architecture (2.5 kg pulse ~265–730 t; 100 g pulse
~16–40 t), quote bands rather than single best-case points, and translate each into its
ship class: a multi-thousand-tonne vehicle for the big pulse (the former "better still
more than a thousand" is now a requirement, not a preference), and roughly
Starship-class at the light end (~65–400 t, nozzle a tenth to a quarter of the ship)
for the small pulse. The main text carries only these headlines plus a pointer to a new
appendix holding the full model and worked arithmetic. Propagation (decided 2026-07-14): the only downstream edit is
the methalox section's "vehicle carrying hundreds of tonnes or more" (line ~647), which
becomes thousand-tonne-and-up; the cascade's cost arithmetic is ratios and is untouched.
The cooling-system floor stays named but qualitative (pulsed heat into a 20 K magnet,
each absorbed watt costing tens of watts of plant); no invented absorbed-fraction
number, since that input waits on the impact simulation. The fission-vs-plasma radiation
contrast stays qualitative too: neither Mini-Mag source publishes a shield mass to cite.
_Avoid_: "single-digit tonnes"; leaving the ship-class implication implicit; quoting a
cryoplant power number.

**Standoff radius**:
The radius where the expanding pulse plasma's pressure meets magnetic pressure,
`R ~ (2μ₀ · share · E_pulse / B²)^(1/3) ∝ B^(-2/3)`: a stronger field gives a physically
smaller nozzle at the same virial mass. The ceiling on `B` is itself mechanical (REBCO
windings are strain-limited near 0.4%), so material strength limits the field and field
pressure limits the radius.
_Avoid_: reading a smaller radius as a lighter nozzle (virial mass tracks contained
energy, not size).

### Heliocentric re-intercept (solar-dive return)

**Earth re-intercept**:
The requirement that a boosted solar-dive projectile arrive *where Earth actually is*,
not merely cross `1 AU` somewhere. The boosted orbit is hyperbolic and crosses 1 AU only
once, about 0.2 yr after launch, roughly 136° of heliocentric longitude from Earth. The
projectile whips ~295° around perihelion while Earth advances only ~70°, so the miss is
set by the whip-around, not by Earth's drift. Re-aiming at periapsis is prohibitive
(~5.4 km/s per degree at the 309 km/s, 4 R☉ periapsis speed).
_Avoid_: "interception" (reserved for the near-term LEO terminal-guidance sense below);
treating "crosses Earth's orbit" as if it meant "hits Earth."

**Phasing loop**:
A pre-dive maneuver that delays the deep dive until Earth reaches the fixed crossing point,
so the return re-intercepts Earth. Every boost is a PuffSat collision, not carried
propellant, so any of these can supply the impulse. Three realizations:
(1) *Two-impulse loop* (periapsis-lowering shallow dip, then deep dive): the two retrograde
boosts are colinear, so it is free in total impulse (~24 km/s, same as a direct dive) and
holds the doubling factor at two. It needs a second PuffSat boost node at 1 AU, off Earth,
where the loop returns; a mature network fields it, an early one may not. First resonance
~0.82 yr. Apoapsis-raising is the wasteful direction (opposing boosts, ~+7.6 km/s,
~1.82 yr).
(2) *Single-impulse resonant dive* (inject outbound to ~1.9 AU aphelion): needs only the
Earth boost node, but the boost grows ~24 → ~37 km/s (the direct dive's ~24 km/s retrograde
component plus a ~28 km/s outbound radial component), which spends more PuffSats and drops
the doubling factor below two. ~0.85 yr; the aphelion is the knob that closes the geometry.
(3) *Gravity-assist resonant return* (Venus/Earth flyby): impulse-free phasing, ~1--2 yr,
constrained by flyby timing.
(4) *Split dive* (fly (2)'s outbound ellipse, but pay only part of the boost at Earth and
the rest out at aphelion): cheaper on impulse and on launched slug than (2), at a longer
clock, and it needs a second node out at ~1.96 AU. See **Split dive** below.
_Avoid_: calling phasing impossible or requiring a "rocket burn" (PuffSat collisions
provide all impulses); presenting apoapsis-raising as the default; rotating the argument of
periapsis for a *fast* dive (no in-plane solution when launching from the aphelion of a
deep diver).

**Split dive** (`sec:split_dive`):
The **phasing loop**'s fourth realization. Fly the **single-impulse resonant dive**'s
outbound ellipse, but spend only part of the Earth boost there and take the rest out at
aphelion, where the vehicle is slow and reshaping the orbit is cheap. Parametrised by the
**outbound perihelion** `q`, the perihelion of the ellipse the Earth burn buys; at
`q` = 4 R☉ the far burn is zero and the family reduces exactly to the single-impulse dive.
Injecting 1 AU to 4 R☉ is a 54:1 radius ratio, far past the ~15.6:1 where bi-elliptic always
wins: 24.09 km/s direct, 16.94 through 3 AU, floor `(sqrt 2 - 1) v_earth` = 12.34.
_Avoid_: presenting the outbound leg as the novelty (the single-impulse dive is *already* a
raise-then-drop, aphelion 1.9259 AU, boost 28.80 radial + 24.07 retrograde; only the
*splitting* is new); confusing it with the **two-wave departure**, which splits an
Earth-orbit burn across days for an arrival-angle reason, not a heliocentric one across
months for an Oberth reason.

**Partial split** (`q` ~ 0.4918 AU):
The interior optimum on the Earth re-intercept closure curve: doubling 0.2969 yr against the
paper's 0.3048, and 1.536 kg of launched slug per delivered kg against 2.365, at `k` = 30,
`eta_jet^2` = 0.60 and node survival 0.60. It is the family's **rate optimum before delivery
is charged**, and that is the only way to describe it. **The dominance claim is retired, not
lifted** (companion ADR 0025 second addendum, worklist S1; `docs/adr/0008`). The ledger
charged the impactors *consumed* at both nodes and nothing for **delivering them to
1.96 AU**, which the returning beam misses by ~110 deg on this member of the family. Charged
at the **far-node delivery price**, 1.536 kg/kg becomes **3.552** against the paper's own
dive at 2.365, so it no longer beats what it was said to dominate. The pure bi-elliptic end
of the same family (`q` = 0.99 AU) is 6% *worse* on doubling than the paper's dive, so the
family punishes the intuition that a cheaper injection must be a better one twice over.
_Avoid_: "dominates", "free" or "costs nothing" at all; quoting 1.536 kg/kg without its
missing delivery; reading S1 as a cost that merely trims the margin (it reverses the
verdict); scoring the partial split as though it were phased — the *phased* closures of
`sec:far_node_colocation` are beam-fed and do not carry this cost.

**Far-node delivery price**:
What it costs to feed the **partial split**'s outer node, which cannot eat the returning
beam's leftovers. **The far node does not need mass at 1.9649 AU, it needs mass moving at
153.35 km/s there**, against a vehicle doing 13.45 — a Hohmann delivery arrives nearly
co-moving and is worth nothing as an impactor. Buying that speed from 1 AU costs **113.20
km/s of Earth departure excess** (co-linear, the cheapest arrival the geometry allows and
therefore a bound; 125.80 for the perpendicular arrival the beam actually makes), against
the payload's own 19.12, and delivers **1.0%** of what is launched (0.6% perpendicular).
The structural point: the returning beam carries 153.0 km/s past the far node for nothing,
being a climb-out from the dive, and **the cheap way to make fast mass is to drop it down
the Sun's well first**. So the phased closures' leftovers are not a convenience but the only
affordable source.
_Avoid_: pricing a delivery on *arrival* rather than on *arrival speed*; quoting the
co-linear number as the answer rather than as a bound.

**Split pad crossing**:
The depth at which the **split dive** stops earning its own launch on the committed
`0.25 * chain * survival` floor of 1/15: **5.58 R☉**, bisected, with node survival derived
rather than held. So "the cheaper injection buys the pad" is **true at 4 R☉ and false by 6**
— margin 1.179 against the direct route's 0.657 there, but 0.306 against 0.237 at 22.93 R☉.
Its edge shrinks 1.80x → 1.29x → 1.09x from 4 to 22.93 to 32 R☉, so the architecture that
buys the pad buys it only where the thermal case is worst. **At the recommended shallow end
neither architecture earns its launch**; the choice is between two failures, one 29% less bad.
_Avoid_: quoting the pad claim without its depth; confusing this with slug per delivered
kilogram (0.875 vs 2.365), a different currency and the one ADR 0023's claim was made in.

**Stated versus derived node survival**:
The paper's depth-dial ledger holds node survival at **0.60 at every depth**; derived from
the boost it is `exp(-boost/exhaust)`. At 4 R☉ the two agree (0.5895 vs 0.60), which is why
it went unnoticed, but the node's exhaust speed collapses with the arrival speed (68.09 km/s
at 4 R☉ to 22.38 at 32), so derived survival falls to **0.2589 at 22.93 R☉ and 0.1629 at 32**
and doubling rises 0.3075 → 0.6570 → 0.9484 yr. Held at 0.60 the same three depths give
0.3048 / 0.3431 / 0.3091, **non-monotone and inside 13%** — that spurious flatness is what
made backing the dive out look nearly free. In the paper as `tab:derived_node_survival`.
_Avoid_: reusing the stated 0.60 at any depth but 4 R☉, which a shallow-dive comparison
invites; reading this as a correction to the published 4 R☉ headline (there the gap is 1.009x).

**Node-depth admissibility** (`sec:node_depth_admissibility`):
The rule that **every trajectory in the architecture -- payload, opposing stream, and any
projectile stream feeding a node -- must have a perihelion no lower than the dive node's
depth**. Nothing in the system may pass inside the node. Adopted 2026-09-02; see
`docs/adr/0008`. It disqualifies the **plunger node** outright: a zero-angular-momentum drop
has perihelion `r = 0`, so it does not skim the Sun but enters it, and the share the node
fails to consume is on a Sun-impacting trajectory. An architecture that backs the payload out
to 23 R☉ for thermal reasons while aiming its ammunition at the Sun's centre has moved the
exposure, not escaped it. **The tell** is that the radial placement is priced *flat at
Earth's own 29.78 km/s at every depth* -- a depth-independent cost means the trajectory is
not aiming at a depth; contrast the payload column, 24.09 falling to 14.62 km/s, which is.
**The trap that closes it**: forcing the plunger to bottom out at the node means carrying the
tangential speed a perihelion there requires (15.16 km/s at 32 R☉), which *is* the payload's
own prograde injection, so it would arrive alongside rather than across and there would be no
collision. "Plunger" and "bottoms out at the target depth" are mutually exclusive. So
**retrograde placement is the only admissible head-on arrival**, which makes the bi-elliptic
route load-bearing rather than convenient: injected at one far node, payload and opposing
stream fly the *same ellipse* in opposite senses, arrive together at 180 deg with no tuning
knob, and neither leg ever goes closer to the Sun than the node.
_Avoid_: rejecting the plunger on its 135 deg geometry alone (true at `k` = 30, but it is
inadmissible before it is inefficient); "fixing" the plunger by giving it a perihelion at the
node; treating the rule as a caveat rather than a constraint -- the companion repository now
*enforces* it, because the plunge is the cheapest-looking of the three placements and a rule
left to judgement is a rule left to lose.

**Plunger node**:
The dive node with the opposing stream arriving on a zero-angular-momentum drop instead of
head-on. It arrives at **135 deg, not 90** -- both bodies reach perihelion within a percent of
the same speed, so their relative velocity bisects the axes -- and the closing speed falls by
exactly 1/root 2 at every depth (612.0 to 432.7 km/s at 4 R☉). But `beta` *rises*, because the
`cos psi` debit is the impactor's own momentum arriving backwards and a 135 deg arrival pays
only 0.707 of it. **Plunger Isp toll**: the debit is `k`-independent while the useful term
grows as `sqrt(k)`, so the plunge keeps 0.960 of head-on exhaust speed at `k` = 1, 0.864 at 3,
0.802 at 8.5 and **0.757 at 30**. Both readings in circulation are wrong -- it costs neither
the full root two nor nothing. What it would have bought is a clean **halving of collision
heat at every `k`**, worth about a factor of two read as depth (a plunger at 4 R☉ collides as
gently as a head-on node at 7.86 R☉). Collision term only; the node's solar flux still goes as
`1/r^2`. In the paper as `sec:arrival_angle`.
_Avoid_: treating it as a live option -- **node-depth admissibility** rules it out before any
of this trade applies, and what survives is only the record of why it would have lost anyway;
quoting the toll without its `k`; comparing its heat relief against the *solar* flux.

**Off-head-on arrivals under admissibility** (open):
A consequence the companion does not draw and the paper now states. Any trajectory bottoming
out at the node carries the local near-parabolic speed there, tangentially, so **a coplanar
admissible arrival is co-moving or head-on with nothing between**. An intermediate angle has
to be bought with an **inclined placement**, an out-of-plane orbit rather than one with its
angular momentum removed, giving closing speed `2 v_p sin(theta/2)`. `eq:ve_angle` still
prices any angle. **What a plane change costs on a placement leg appears nowhere in this
paper**, and it is now the only surviving route to an off-head-on arrival.
_Avoid_: quoting the appendix's old "a flown fleet would arrive across a spread of angles" as
though the spread were free.

**Opposing-stream placement routes**:
The two ways to put the dive node's *second* arrival where it has to be. They differ by 3-4x,
so **always name which architecture is meant**. *Earth-direct*: reverse Earth's own 29.78 km/s
from 1 AU, **35.48 km/s at 4 R☉ rising to 44.94 at 32** -- the only route open to the
**single-impulse resonant dive** and to the **split dive**, neither of which visits Jupiter.
*Via Jupiter*: a one-way tangential launch at **11.06-11.83 km/s** of Earth excess, bent
retrograde by an unpowered flyby -- open only to the **Jovian dive cycle**, and 0.95-1.09x
that cycle's own departure rather than three times it. Co-locating the arrival with the
payload in longitude *and* time costs a further 13-38 m/s; excess above the **dive-placement
floor** sweeps the perihelion-longitude gap through a full 360 deg over ~50 m/s, so a root
always exists and the solutions are **discrete**, like the **synodic closure**. The stream
leaves Earth 6.7 d before the payload at 4 R☉ and 40.5 d after it at 32. The **Jupiter-only
chain** owes nothing at all: its retrograde return is flown only from the Jovian bend to the
1 AU crossing, its perihelion is never reached, so it has no dive node and no second arrival.
_Avoid_: quoting 35.48-44.94 as "the" placement cost; assuming the Jovian route transfers to
the split dive (that architecture is Earth-only).

**Opposing-stream charge**:
What placing the second arrival costs once it is actually billed, and the answer to deferred
item S3. **No ledger in the paper charges it**, which is a real omission. Charged: growth
ledger **1.0014x doubling at 4 R☉ to 1.0075x at 32** for the Jovian cycle, 1.0063x to 1.0112x
for the paper's dive; pad ledger 0.45-2.00% of returned mass, **flipping no verdict**. It is
small because of *mass*, not impulse: at `k` = 30 the node wants only 0.17-0.49 kg of opposing
stream per impactor kilogram of payload, so even a 44.94 km/s placement through a nozzle
delivering a fifth still lands near 1%.
_Avoid_: promoting the two-leg asymmetry to `sec:split_dive`'s spine on the strength of it --
it is a result about impulse and node geometry, and the growth effect is a rounding error
(this is why `docs/adr/0007`'s planned restructure was retired); quoting the bound for the
**split dive**, whose far node has to be *fed* as well as reached (**far-node delivery price**).

**Re-intercept cycle floor (~0.82 yr)**:
The shortest Earth-to-Earth solar-dive cycle that actually re-intercepts Earth, set by the
first phasing resonance. Supersedes the paper's earlier implied ~0.5 yr ("6 month") cycle.
At one payload doubling per cycle, a millionfold scaling takes ~16 yr, not under a decade.

### Jovian dive cycle (`sec:jovian_dive_cycle`)

**Jovian dive cycle**:
The growth cycle in which Jupiter places the solar dive *every* cycle, not just the first
one (`sec:jupiter_gravity_initial` places only the first). Depart Earth for Jupiter, let an
unpowered flyby drop perihelion to the chosen depth, take the Oberth boost there, cross 1 AU
where Earth is waiting. Because the Earth-side collision only has to buy a Jupiter transfer,
its push target falls from the **single-impulse resonant dive**'s 39.11 km/s at 200 km to
15.24 km/s (4 R☉) or 16.66 (32 R☉). That substitution is the whole prize.
_Avoid_: "Jupiter-only cycle" (that is `sec:jupiter_only_growth`, which has no solar node at
all); calling it a variant of the **phasing loop** (it replaces the phasing, it does not
phase).

**Three-synodic closure (3S)**:
The clock the Jovian dive cycle runs on. The loop must take a whole number of Earth--Jupiter
synodic periods so the next cycle sees the same geometry, and **three is the only multiple
that closes**, bracketed on both sides: 1S is short 101.38° of Jovian bend, 2S short 6.84°,
and 4S needs 4.368 yr against a 3.661 yr ceiling on any zero-revolution direct transfer.
3S is 3.2761 yr, with +58.80° of bend margin at 4 R☉ and +54.48° at 32.
_Avoid_: treating 2S as merely worse (no perijove burn closes it at any magnitude or sign;
only a maneuver off the flyby does, at ~2 km/s wherever it is placed). Also avoid reading
this **2S** as the Jupiter-only chain's: see **synodic lock** below, where 2S is routine and
a 2.00 S total is a phase fixed point. Three senses of "2S" live in this document and only
this one is a bend-feasibility claim.

**Depth dial**:
Perihelion read as a continuous knob rather than a choice between two designs. Every
node quantity moves monotonically along it, and the **cycle time does not move at all**
(3.2761 yr at every depth), so depth trades collision violence against growth and nothing
else. 4 R☉ against 32 R☉: solar flux 64x, equilibrium temperature 2.83x, node closing speed
2.87x, energy thermalised per kilogram 8.2x, rendezvous timing tolerance 2.87x.
_Avoid_: presenting the shallow node as the safe default; it is the marginal one, and depth
wins on three independent axes (Oberth leverage, node exhaust speed, and departure cant).

**Two-wave departure** (**split push**):
The Earth-side departure charged from the pad and flown as two pulses about **5 days**
apart, because its halves want opposite geometries. An **overtaking push** from the
3.60 km/s ballistic lob to a 5-day parking orbit at 10.861 km/s runs at `theta` = 0 where
the impactor's momentum *adds* (`beta` = 3.39 at `k` = 8.5); the **canted departure leg**
must leave along the aim the three-synodic closure demands (`beta` = 1.67 at 124.8°). The
**apoapsis re-aim** between them costs `2 v_apo sin(cant/2)`, flown on methalox because no
stream is present at apoapsis. 5 days is a saturation point, not a tuned one: it captures
95% of what 40 days offers while Earth advances 4.93° instead of 39.43°, and below half a
day the re-aim eats the whole advantage.
_Avoid_: quoting the free-parking-orbit figures (0.513 / 1.094 yr doubling), which start the
burn at Earth escape and charge nothing for reaching it; assuming one canted push is
equivalent (it costs 1.4x the growth at 32 R☉); using "split push" in prose now that the **split dive** and the Jupiter-side
**growth wave / departure wave** split exist, since
the two split different burns for different reasons (days in Earth orbit for an arrival
angle, against months in heliocentric space for an Oberth saving). The section label
`sec:split_push` stays, so cross-references do not move.

**Dive-placement floor**:
The minimum Jupiter-arrival excess speed that can place an opposing stream at a given
perihelion, since an unpowered flyby rotates the arrival vector but never rescales it.
Prograde / radial / retrograde: 11.96 / 13.06 / 14.16 km/s at 4 R☉, spreading to
9.98 / 13.06 / 16.14 at 32. **Neither cycle's own arrival reaches its retrograde floor**
(12.17 and 10.95 km/s), so the opposing stream cannot ride the payload's cycle at either
depth. It needs its own departure energy (11.83 km/s of Earth excess, tangential) and its
own schedule.
_Avoid_: the retired claim that one departure energy serves both streams; that was a
statement about the floors, not about a closed cycle.

**Depth conduction crossing**:
The depth at which the **single-impulse resonant dive**'s Earth departure stops conducting,
because that burn aims ~31 deg off the arriving stream and so runs *away* from what feeds it,
cooling itself through the burn. **Quote it with two conditions or not at all.** Expansion
margin: 19.80 R☉ at 1.5, 27.40 at 1.25, 40.72 at 1.0. Perihelion burn, which matters more:
5.58 R☉ at 20 km/s, 19.80 at the paper's 35.98 tuning, 26.04 at 40, ~1.9 R☉ per km/s. The
**split dive**'s Earth node has no crossing in 4--48 R☉ at any of these settings, because its
burn is 3.93 km/s rather than 21.6, and its far node cannot cool itself at all (it thrusts
within a few degrees of perpendicular to a radial beam, so closing speed moves 153.50 to
153.17 across a 10.26 km/s burn).
_Avoid_: reading the crossing as "the split is required to fly shallow" -- that reading is
retired, see **conducting burn**; pairing it with the Jovian pad ledger's 22.93 R☉ to make a
window, since those two edges come from different architectures and the window is empty anyway.

**Conducting burn**:
The cheapest perihelion burn that keeps the **self-cooling departure** above the conduction
floor at a given depth. **38.10 km/s (1.059x the paper's 35.98 tuning) holds the direct
departure conducting out to the 22.93 R☉ pad floor**, and the cycle still grows there: 2.505
per pass, doubling 0.657 yr. So **the direct route can fly shallow**, and the **depth
conduction crossing** is a statement about the tuning rather than about the architecture.
The extra 6% of burn costs 7.4% of node survival and ~1% of clock, and the clock moves the
*helpful* way, since a hotter perihelion burn climbs out faster. Depth itself is the
expensive part: at 19.80 R☉ with no extra burn at all, doubling is already 1.93x the 4 R☉
value (**stated versus derived node survival**). Answers deferred item S2; lifts
`sec:self_cooling_departure`'s held paragraph, and lifts it *against* the split.
_Avoid_: the stronger reading ADR 0023 gave the crossing; claiming a depth window for the
split -- at 38.10 km/s the crossing (23.01 R☉) rises *above* the pad floor (22.93), so the
band the split was said to open is empty at that tuning.

**Expansion floor** (**conduction reserve**):
The requirement that the plume still *conduct* when the expansion is finished, not merely
ignite when the blob merges. A magnetic nozzle works by letting the plume expand, which
cools it, so a blob sitting on the ignition window's upper root lights and then falls out of
conduction the moment the field takes work out of it. Written as a ceiling,
`eta_jet^2 <= (k/(1+k))(1 - reserve/eps_th)`. The **reserve is a bracket, and the companion
repo's 15,000 K default is not this paper's requirement**: `sec:watering_it_down` puts the
`Rm = 1` cliff at 2450 K and the binding leak limit at 3800 K, and the 15,000 K figure is the
plume's *state* at the coldest Jupiter pulse rather than a floor. Water reserve runs 84.41
MJ/kg at 15,000 K, 61.31 at 3800.
_Avoid_: reading 15,000 K as a nozzle requirement; charging argon's ionisation as a frozen
toll (three-body electron-ion recombination goes as `n_e^2` with `alpha ~ T_e^-4.5`, giving
nanoseconds at 0.32 kg/m³ against a ~100 µs expansion, so it *accelerates* as the plume
cools and the energy returns inside the nozzle).

### Interception navigation (near-term LEO)

**Common-mode error**:
An error shared by every PuffSat in the train, which slides the whole block together and
is cancelled by re-aiming.
_Avoid_: bias (overloaded with the optical calibration bias below).
_Aliases (informal, OK in prose)_: block-miss, block-slide.

**Per-unit scatter**:
How individual PuffSats differ from *each other*. Cannot be re-aimed away; must fit
inside the catch radius.
_Aliases (informal)_: spread.

**Centroid retarget**:
Shifting the swarm's collective aim point (up to about ±2 km) to absorb common-mode
error.

**Catch radius**:
The largest miss the projectile can still correct in the final seconds (about 475 m).
Set by engine thrust (a control/authority limit), *not* by sensing.

**Funnel floor** (named 2026-09-16 grill):
The smallest terminal miss a steered body can reach, where its remaining divert reach
`a t^2/2` falls below the tracker's cross-track knowledge. For a target-side tracker
(knowledge `sigma_theta v t`) it is `2 (sigma_theta v)^2 / a`; for a co-flyer at fixed
standoff `D` it is `sigma_theta D`, reachable only with `sqrt(2 sigma_theta D / a)` of divert
time left (radial knowledge is `2 h sigma_theta` for an along-track offset `x ~ h`, per the
2026-08-12 co-flyer resolution below). Check case: 400 mN on 25 kg at 11 km/s gives 3.9-12.7 cm
(1.6-2.9 urad), matching the ~10 cm Tier 2 claim. The departure rod (7.5 mN across-line on
10.25 kg, 0.73 mm/s^2, 67.7 km/s) gives **32-105 m** target-side at 330-600 mas (2.9 m even at
100 mas). With a co-flyer at h = 100 km the radial floor is **32 cm** at 330 mas, **9.7 cm** at
100 mas (ASTRO XP class), **2.9 cm** at the 30 mas co-flyer sizing, needing 30 / 16 / 9 s of
divert, i.e. 2000 / 1100 / 600 km before the rod reaches the ship.
**Corrected 2026-09-16** (same session): an earlier figure of "16 cm, set 21 s out" applied the
target-side 1.6 urad to the co-flyer and used the cross-track `h sigma_theta`.
Reproduce with `todos/data_center_interception_altitude.py` (`funnel`, `tracker_grades`).
_Avoid_: confusing it with **Catch radius** (the largest correctable miss, an authority limit;
the floor is the smallest achievable one, set by knowledge and authority together); assuming
steering later lowers it (the rod's last second of divert is 0.37 mm).

**PuffSat GNSS cross-check** (accepted 2026-08-20 grill, supersedes the 2026-08-12
blanket rejection):
A GNSS receiver on each PuffSat, differenced against a base receiver on the target, used
as an **independent cross-check** on the optical terminal chain. The optical chain stays
load-bearing; GNSS never becomes primary. Scope is the near-Earth LEO cycle only, and
within it the last ~13 minutes of the descent. (The Jupiter departure wave's rod is the
exception, decided 2026-09-16: there GNSS is load-bearing; see **Port capture**.)
_Window_: the descent crosses the ~20,200 km GNSS shell 73 min before interception and
reaches near-terrestrial geometry (~3,000 km) 13 min out. The full-authority divert
horizon is ~487 s (½at² for 475 m at 4 mm/s²), so **GNSS arrives about 5 minutes before
the correction horizon closes**. That margin is the feasibility argument.
_Topology_: the target is the base and broadcasts; PuffSats receive and solve. This keeps
the no-transmitter-on-the-PuffSat commitment intact.
_Achievable grade_: **~18 mm**, the RSS of the GNSS terms alone (no troposphere at
altitude, and ephemeris/clock/most ionosphere cancel over a 5 km baseline).
_Spin phase is self-solving, not an input_ (resolved 2026-08-20). A tip-mounted antenna
rides a 12.5 m circle at 9.25 m/s, which writes a clean 0.118 Hz tone into the carrier
phase of every satellite. Measuring a 12.5 m amplitude at 1--2 mm carrier-phase precision
gives spin phase to ~0.005°, against the 0.09° that 2 cm needs. Ninety-two revolutions fit
inside the 780 s window, orbital motion has no content at 0.118 Hz, and a constant integer
ambiguity cannot affect a sinusoid, so this works on time-differenced phase without fixing
integers. Same principle as multi-antenna GNSS attitude determination, with the baseline
swept in time by one antenna instead of realized in space by two.
_Inertial package supplies the model, GNSS supplies the anchor_ (2026-08-20). The two are
complementary and **neither closes 2 cm alone**.
- The ADR-0002 accelerometer triad delivers the *geometry*. It reads `ω²r` directly, so
  with `r` known it gives ω to δa/2a = 7e-4 at a 1 mg floor, calibrating a 1--3% gyro
  scale factor down by 20--40x. It also resolves tether-pull direction to ~0.16 mrad with
  1 s of averaging against the 6.8 m/s² tip field, a factor of 10 inside the 1.6 mrad that
  2 cm needs. ADR-0002 already sized this leg at 8 mrad; 1.6 mrad is a 5x tightening, not
  a redesign.
- What the inertial package **cannot** supply is absolute azimuth about the spin axis. A
  gyro reads rate, an accelerometer reads specific force, and neither has an inertial
  azimuth reference on a spinning body. Dead-reckoning 780 s (33,072° of rotation) to 0.09°
  needs ω to **2.7 ppm**; the best accelerometer-calibrated figure is 7e-5, giving 2.3°.
  No MEMS part is within 25x. The shortfall is inherent to integrating a rate, not a
  matter of part selection.
- The split also runs in time. **Between burns** the arm is a clean circle and GNSS anchors
  phase. **During burns** the geometry is ADR-0002's 2.9 m kink and the triad carries it.
  The transverse tether mode at ~11.8 Hz (~100x spin) sits far above the estimation band.
_Paper scope_ (decided 2026-08-20): **one sentence**, in the redundancy-layer paragraph of
`sec:sensor_architecture` (near line 460), covered by that paragraph's existing "none of
this layer is simulated" closer. Everything below stays here, not in the paper, because
GNSS clears Tier 1 by orders of magnitude and a cross-check that is not load-bearing does
not earn a paragraph.
_Why the constellation cannot serve interception_: not link budget, geometry. A focused
beam closes the power side easily (a 3,300 km stream at 150,000 km needs 22 mrad = 1.26°,
worth ~44 dBi, from a 0.52 m Ka dish or 0.28 m at 60 GHz). But perigee and apogee sit at
opposite ends of the major axis with Earth between them. At the 200 km interception
altitude the true anomaly is 17.6°, putting the apogee direction **16.9° from nadir against
Earth's 75.8° angular radius**. The constellation is behind the planet, and no antenna gain
beams through a planet.
_The handover is forced, and it is clean_: occultation begins at ν ≈ 76° (r = 10,089 km),
**15 min before interception**. GNSS is available from the shell crossing at 73 min and
reaches good geometry at 13 min. So there is a **58-minute overlap and no gap**, and
neither number was designed.
_Downlink_ (decided 2026-08-20): **modulate the existing beacon**, 0 g. The blink pattern
is already read in every gated exposure by the target-side array, so no RF hardware, no
antenna, and line 446's no-transmitter commitment survives. Bandwidth is a few bits/s, set
by the tracker frame rate, which carries a disagreement flag and a coarse residual but not
raw observables.
_Mass and cost_: ~20 g for a purpose-built receiver (patch antenna dominates; DLR's Phoenix
flew PRISMA's cm-class relative nav at ~20 g, 0.85 W), i.e. **8% of the 250 g dry budget**.
Power is a non-issue (1.03 Wh over the full 73 min against ~3 Wh in a 5 g primary cell).
Cost is NRE, not per-unit: **do not buy space-qualified** ($10--50k each × 900 is
prohibitive). A 1.35-day, two-belt-crossing life is ~50x milder than the five-month park
CONTEXT already calls "deliberately cheap electronics", so commercial automotive silicon
serves. Budget ~$1--5M one-time for firmware (COCOM removal, ±60 kHz Doppler) and $50--500
per unit at volume.
_What the cross-check buys_: 2 cm at the co-flyer's 150 km standoff bounds the optical
angular error at **0.13 µrad**, 12x below the assumed 1.6 µrad fusion floor, from a single
unit with no averaging. This settles the flagged-open "is the 1.6 µrad floor noise or
bias?" question with flight data rather than a bench test.
_Antenna_: boresight **along the spin axis**, tip-mounted. The sky view is then fixed and
the antenna merely translates on a known circle at 9.25 m/s. Carrier phase wind-up (one
cycle, 19.03 cm on L1, per 8.5 s revolution) is deterministic and largely common across
satellites, so the receiver clock absorbs most of it.
_Avoid_: fusing the ~1 m GNSS vector into the ~1.6 cm optical estimate (it moves the answer
by nothing); assuming it helps anywhere off Earth (the Jupiter, solar-dive, lunar and
Parker cycles have no GNSS at their far encounters; **scope note 2026-09-16**: their
Earth-side pushes at 300-600 km are inside the constellation, and the departure wave's rod
is a candidate for load-bearing GNSS, see **Port capture**); assuming it reaches the gas-momentum centroid (it measures the
dry package, same as the beacon); a commodity receiver (COCOM cuts out above 515 m/s and
18 km, and L1 Doppler here runs to ±60 kHz).

**Cross-track knowledge** (`σ_θ · R`):
The projectile's lateral position error relative to the target, equal to angular
precision `σ_θ` times range `R`. The binding constraint on success, limited by a fixed
optical *calibration bias*, not by random noise.

**Plate capture**:
The mission-success criterion: a PuffSat landing anywhere within the ~5 m plate
(≥99 % probability), not hitting a precise point.
_Avoid_: "centimetre centring" as the *committed* requirement (see Flagged ambiguities).

**Port capture** (named 2026-09-16 grill):
The head-on success criterion: the departure rod (11.0 cm) passes the 15.0 cm entrance
(2 cm radial), within the 1.5-3 cm the movable insert can follow, and strikes the methane
plug (twice the rod's width, +/-5.5 cm). About 100x tighter than **Plate capture**'s +/-2 m,
and tighter than the Tier 2 plate (~5.8 cm at 11 km/s). Neither simulated nor sized. With
the rod steering of `sec:tethered_rod_packages` its radial **Funnel floor** is 2.9 cm with the
30 mas co-flyer sizing (9.7 cm at 100 mas), against 2 cm at the port, so the leg is not yet
closed; the paper names this gap (decided 2026-09-16). A moving catcher sized to 3 sigma of that
floor needs an 8.7 cm stroke (2.0 kN, 32 cm backing hole, 7.4 MN at 900 bar) at 30 mas, or 29 cm
(6.5 kN, 73 cm, 38 MN) at 100 mas.
**GNSS carries the rod** (decided 2026-09-16, option A): each of the three packages carries a
dual-frequency GNSS receiver, differenced against a base receiver on the ship, and that is the
rod's load-bearing position source from constellation entry (~7-8 min out at 57 km/s) until the
ship's own trackers beat it (`sigma_G / 1.6 urad`: 12.5 km, ~0.19 s, at 2 cm; 31 km, ~0.46 s, at
5 cm). A co-flyer becomes an optional cross-check, which retires the co-flyer layout problem below.
Why: its error does not grow with the rod's distance from the ship, while angle-times-range does,
and the rod must know its position 600-1100 km out. With constant knowledge `sigma_G` the funnel
floor is `sigma_G`, reached with `sqrt(2 sigma_G / a)` of divert (7.4 s at 2 cm, 11.7 s at 5 cm).
Unsized: the grade over a 600-1100 km baseline (broadcast orbits leave ~5 cm differential, real-time
precise orbits a few mm; dual frequency removes most ionosphere); receiver firmware for about
+/-320 kHz of L1 Doppler (the LEO receiver already needs +/-60 kHz); acquisition and a fix within
the 7-8 min; ~20 g per receiver inside an 83 g package; rod-to-package-circle registration (the
carrier-phase circle fit of **PuffSat GNSS cross-check**); ship antenna to port registration.
**The movable door is a requirement** (decided 2026-09-16): GNSS steering delivers the rod to its
floor, and the door (the movable aperture insert, with the plug on its line) closes the rest. It
pre-positions between pulses from the GNSS prediction, trims from the ship's own trackers once they
beat GNSS, and locks 20 ms out. Its stroke is 3 sigma of the GNSS floor: 6-15 cm for 2-5 cm, a
27-45 cm backing hole carrying 5.2-14 MN at 900 bar. (The co-flyer figures that follow were the
basis before GNSS was chosen.) **Cadence does not bind it**: using
the whole inter-pulse window (period less ~13 ms blowdown and 20 ms lock), a 127 kg door needs
232-673 N for 10-29 cm at 2 Hz, 54-157 N at 1 Hz, 1.1-3.1 kN at 4 Hz, all under the 6.7-13.3 kN
the paper sizes for its 30 ms insert. The stroke, and so the backing-hole load, does not change
with cadence.
_Why not slow the departure to 1 Hz_: the head-on nozzle points along the fixed stream, so the
thrust cannot follow the ship's turning velocity. A planar integration from the 600 km periapsis
(v_inf 12.13 km/s, v_e 9.57 km/s, `finite_departure`) against a 5539 m/s instant burn gives
+7 / +16 / +27 / +59 / +101 m/s for 160 / 240 / 320 / 480 / 640 s. The paper's 640-pulse bound
for a 100 t craft is 320 s at 2 Hz and 640 s at 1 Hz, so 1 Hz adds ~74 m/s, about the whole
300 -> 600 km Oberth premium, or ~1.8% more departure PuffSats. The loss grows with pulse count,
i.e. with ship mass.
**Departure cadence stays 2 Hz** (decided 2026-09-16). Reasons, in order: (1) ride. The kick
per pulse is the same at any cadence (~8.6 m/s for 640 pulses on 100 t), but a given two-stage
isolator (`sec:pusher_plate_damping`) passes about a quarter of the ripple at 2 Hz that it passes
at 1 Hz, since transmissibility goes as the square of the frequency ratio; holding the ripple
fixed at 1 Hz instead needs about twice the isolator stroke. (2) Finite-burn loss, above. (3) The
door's late trim window is set by when the ship's trackers beat the co-flyer (~250 ms usable at
30 mas), not by the period, so 1 Hz lengthens only the early unseat, settle and coarse-move phase
(~200 ms at 2 Hz, ~700 ms at 1 Hz). 1 Hz remains the fallback if that early phase proves too short.
_The door is the least mature element, and only its drive force is sized._ It carries the pulse
through its backing: 7.4 MN on a 32 cm hole at 900 bar (30 mas co-flyer), 38 MN on 73 cm
(100 mas). A 155 mm howitzer breech sees about 350-400 MPa on 0.0189 m^2, 6.6-7.5 MN (ARL
closed-bomb report, via search; source the primary before citing), so the 30 mas door is
breech-class and the 100 mas door five times that. Unlike a breech it seats at a different place
every shot, in hot sooty gas, ~640 times per departure. Its late trim overlaps the refill, so it
slides under ~3.1 bar fill pressure (~25 kN seating force on a 32 cm door) unless it is kept
unseated until the lock. Unsized: seat/unseat under soot and heat, joint leakage, shock settling,
wear per departure.
**Closed 2026-09-30** by the **Jupiter co-flyers** (ADR-0024), which serve both waves; the entry below is kept for history.
_Open (historical)_: co-flyer geometry for this leg. The knowledge must exist 600-1100 km before each rod
reaches the ship, and a co-flyer riding the stream holds a ~100 km standoff only for rods near it
along the stream; a co-flyer beside the ship is ~1100 km from the rod at that moment.
_Avoid_: "plate capture" or "the 2 m tolerance" for the nozzle leg; "a centimeter or two of
error left after release" (unsupported by the paper's tracking grades: knowledge at the old
75 km cut was 12 cm).
**Amended 2026-09-29**: the movable door no longer carries the plug. The plug stands off on
wires (**Plug stand-off**, **Plug wires**), so the insert moves only itself: 0.18-0.53 kN at
2 Hz for a 100 kg insert (was 0.23-0.67 kN with the 27 kg plug), 0.75-2.2 kN at 4 Hz, and
44-129 kN in a 30 ms move. The 10 g limit now applies to the insert and the wire-held plug.

**Port gate** (`sec:port_gate`, adopted 2026-09-29): two leaves that slide across the port in a
slot through the insert (knife-gate style, pressure-balanced while moving), each driven by a
piston fed from a tap to the chamber, so the pulse itself shuts the gate. No timing signal; the
rod has cleared the port (9 us) before the pulse exists. 20 cm^2 piston at 500 bar = 100 kN on a
1-2 kg leaf over ~7 cm: ~2 ms, budget **2-3 ms**, arrival 70-85 m/s into a cushion. Covers, does
not seal: <= 1 mm gap costs 0.42%, whole leak ~1% of thrust vs 9.4-12.5% open (open port loses
71-85 kg/s at peak, 0.19-0.25% of thrust per ms). Closed load p x port area: 460 kN (CH4, 496
bar), 760 kN (H2, 818 bar). A ~5 kN spring preload (above the 9.5 bar H2 fill's 1.9 kN, a
twentieth of the pulse's push) reopens it below ~25 bar, ~2.5 e-folds = 115-150 ms after impact,
before the 230 ms insert lock. With the gate, the `sec:leak_radiation_trade` reason to grow the
chamber is gone (open-port methane optimum 45-70 m^3 / 140-220 bar); keep 20 m^3, since
pressure also helps recombination (H2 eta at A/A* 14: 0.64 at 20 m^3 vs 0.44 at 1000 m^3 / 10 bar).
Unmodeled: leak past moving leaves, cushion, detailed cycle timing.
_Avoid_: calling the gate "the door" (the door is the movable insert, **The movable door is a
requirement**); "rotating disk" for the adopted closure (the disk of `sec:vacuum_airlock` stays
as the magnetic-bag option); "seal" (it covers).

**Plug stand-off** (decided 2026-09-29): the plug's front face sits at the chamber's center, one
radius (1.68 m for the 20 m^3 chamber, 2.67 m for 80 m^3) inside the port. Why: after the rod
sticks to the plug, v_cm / v_fireball = sqrt(m_rod / m_plug), so the fireball's rear runs back
toward the port whenever the plug outweighs the rod (4.4 kg vs 2.5 kg: 9 km/s back; 13.1 vs
10 kg: 5 km/s back). Pressure near E/(4/3 pi d^3) with E = 4.5 GJ (64% of the rod's 7.03 GJ):
tens of GPa at 0.3 m, ~1 GPa at 1 m, ~0.2 GPa at 1.68 m; each halving of d is 8x. The 0.2 GPa
microsecond wall transient is 4x the 50 MPa static design and unchecked. The charge fills the
whole chamber, so the rod crosses 1.68 m of 3.4 kg/m^3 gas: 5.8 kg/m^2 vs the rod's 670 kg/m^2,
~15% of the rod eroded by the penetration law (depth 11.5 m), <1 mm of deflection. Plug still
sized for the whole rod. Open: 2-D axisymmetric Euler run of port load vs stand-off.
_Avoid_: "a plug at the entrance" / "just inside the port" for the walled chamber; "the insert
carries the plug".

**Plug wires**: UHMWPE wires through the plug's axis, tied at each end. Port side: through small
holes in the insert to poles on its outer face (move with the insert, outside the chamber). Throat
side: through small fixed holes in the shell to winches outside, which pay wire in and out (a
fixed hole pins the wire's entry, so moving an outside anchor would not move the plug). Tension
T resists offset delta with T delta (1/l1 + 1/l2), l1 = 1.68 m, l2 ~ 0.75 m: 13 kN at 3 g for
5 mm, 45 kN at 10 g. SK99 ~4 GPa (430 km breaking length), worked at 1/4: ~30 g of wire at 3 g,
~0.1 kg at 10 g, burned each pulse. Hung at both ends the plug's bending moment is 1/4 of the
cantilever, so the 15 mm / 5 mm skins are an upper bound (~4 mm / 1.3 mm suffice). Unsized:
reloading plug and wires every 250 ms.

**Bulged chamber** (`sec:chamber_shape`, ADR 0027, 2026-10-08):
The departure chamber that survives its own blast. Domed head r 1.4 m, bulge to r 3.0 m beside
the plug (z 1.4-2.8 m, opened over 0.5 m, closed by a 3 m taper), 12 deg cone; 106 m^3 per 2.5 kg
of rod, ~94 bar. The flown one is the **5 kg chamber**: the same shape x 2^(1/3), 212 m^3, 7.6 m
across, 2 Hz, 48.2 t wall, one per stack (`tab:one_chamber`). The bulge works because the stopped
rod is a **line blast**, `p ~ (E/L)/R^2` (Lin 1954), independent of gas density, so only stand-off
acts. The **taper** is the hottest zone (thickest wrap, worst fling).
_Avoid_: "the 20 m^3 chamber" as the proposal (it is the record of the sphere solve); "2.5 kg rod
at 4 Hz" as the flown cadence; cushions, mist or dense layers as blast relief.

**Dry wrap** (`sec:dry_wrap_wall`):
Kevlar 49 wound without resin over a 10 mm Cr-Mo shell. The thin shell cancels the spike (round
trip 3.4 us vs a 2-4 us spike, <=0.03x spall); the wrap takes it as **fling**, outer layers thrown
off as free rings, worst 1.68% (2.5 kg) / 1.91% (5 kg) against Kevlar's 2.4% break.
_Avoid_: "overwrap" for the flown wall (the bonded overwrap of `sec:carbon_overwrap` peels at a
0.12-0.22 GPa spike); sizing the hoop with one D = 1.7 (solved D is 1.7-5.7 by zone).

**Near-term chamber verdict** (`sec:methane_7000_near_term`, 2026-09-29, from the companion's
solved runs, `puffsat_impact_simulation` near-term geometry, ADR-0052 there): eta is measured over
the real blowdown (peak-state expansion runs 16-20% high). At A/A* = 300 (design point, 7.5-8.7 m
exit, cf. RL10B-2 285:1 C-C): H2 5500 K eta 0.858, CH4 7000 K 0.485 (frozen C) to 0.538. With the
gate: **H2 1112 s, 1.66 yr; CH4 762-777 s, 1.89-1.90 yr** (1.99-2.00 frozen C); reactor 2.18 yr.
Open port: CH4 2.07-2.18 yr (ties the reactor), H2 1.83-1.89. Harness: `todos/methane_7000K_scripts/
door_rescore.py` on `aim_is_all_you_need@e384232` (reproduces the old table's 53% rows).
**Hydrogen wins on Isp; methane is proposed on practice** (steel shell + sprayed coat, no
embrittlement in methane, tanks, radiative zero boil-off), which the paper says it cannot price.
Walls: H2 on bare GRCop-84 (surface 370-1110 K; LH2 spray 21-350 MJ/pulse vs ~230 MJ to room T;
pitch only on a hot band ~3x throat area, <0.4 kg/pulse, <1% of charge, on a paper-side B' estimate pending N18; 5500 K kept, whole-wall coat to run hotter priced at >=4 kg/pulse and declined 2026-10-04. NERVA argument replaced: hours of exposure vs one 30-40 ms blowdown on a renewed coat). CH4 on Cr-Mo steel with 0.2 mm pitch (steel
395-441 K, 1.4-5.6 kg/pulse, keeps 28-50 MJ), optional 1-2 mm porous graphite base. Graphite alone
rejected on heat: carbon melts (~4800 K) before subliming above its 107 atm triple point (Haaland
1976), so it keeps 110-243 MJ vs ~100 MJ the charge absorbs to 500 K. No coolant passages: the
next charge is sprayed over the wall and boils to gas (whole CH4 charge boils at ~35 MJ; up to
~4 bar CH4, 9.5 bar H2), held by entrance/throat films (60-140 g aramid + Kapton). The rod/plug
carbon in the H2 chamber: 5.9 kg, 9% of mass, <1% of atoms, <0.5% of eta; the plug's mass costs
H2 ~30 s (1142 s at P = 0). Methane at 10,000 K dropped as a pairing (eta unsolved, 2x lining).
_Avoid_: the borrowed 41/53/69% efficiencies for these chambers; "methane beats hydrogen at equal
efficiency" (retired); "coolant channels are the backup" (dropped).

**Feasibility tiers**:
The three confidence levels the interception claim is carried at, kept deliberately
separate. Tier 1: a 5 m plate capture, closed-loop simulated (companion repo
`puffsat_control_simulation`). Tier 2: a ~10 cm plate, *sized* (**surveyor-anchored
centring**, ADR 0022: nominal ~5.8 cm, 10 cm robust), not simulated; its binders are
bench characterizations a Monte Carlo cannot produce. Tier 3: a near-Sun/Parker
extension, an architectural sketch with open numbers. Only Tier 1 is a simulation
result. The tiers answer *different questions*, not one question at different
confidence: Tier 1 proves the closed-loop dynamics and nav grade (the committed
requirement); Tier 2 shows the metrology can center inside the funnel Tier 1 already
proved (capability). Neither demotes the other (2026-07-02 grill, provisional:
recommended framing adopted while Seth was away).

**Off-board nav assets (LEO)**:
The interception's support hardware, redistributed from the paper's original single
**coordinator node** into the three roles below. No dedicated per-mission co-flying
coordinator satellite is needed for LEO; the tracking-and-relay role is carried by
permanent infrastructure plus assets already in the architecture (the target, the reused
launch rocket).

**Apogee nav constellation**:
A permanent ~150,000 km Ka-band, authenticated *one-way broadcast* network that pins the
PuffSat's coast/apogee position; the PuffSat is a passive receiver. Sized to *match* (not
beat) the coast accuracy the corrector needs; ~3 members suffice. Clock/transponder
placement (ADR 0020, reconfirmed 2026-07-02 grill): precise clocks live on the
*constellation members*; the PuffSat carries a sub-gram verify-only receive ASIC, no
transmitter, and solves its clock bias from ≥4 members like a GNSS receiver; the target
and co-flyer rockets carry the full two-way crypto-nanosecond echo transponders.
_Avoid_: "GNSS at apogee" as the baseline (GPS side-lobe fixes have reached ~150,000+ km
on NASA's MMS, but they are weak, unauthenticated, and geometrically poor there; the paper
acknowledges MMS and explains why the dedicated constellation wins — resolved 2026-07-02
grill); "coordinator node" (this is permanent infra, not a co-flyer); putting an echo
transponder or precise clock on the PuffSat; treating a PuffSat **GNSS receiver** as a
*replacement* for the apogee constellation or for the optical terminal chain (it exists
only below the ~20,200 km GNSS shell, and only near Earth; see **PuffSat GNSS
cross-check**).
_Superseded_: the flat 2026-08-12 rejection of a PuffSat GNSS receiver. Two of its three
reasons do not survive the 2026-08-20 reframing. Range collapse does not apply to a
differential baseline, and phase-centre variation binds only at Tier 2. The lock-loss
reason assumed a radially-pointing antenna. See **PuffSat GNSS cross-check**.

**Target-side tracker array**:
The load-bearing terminal sensor: several (~5) independent, separately bench-calibrated
detectors on the target that image each PuffSat's optical beacon against a reference-star
field. Fusing them beats one detector by √N down to a common-mode floor (~1.6 µrad),
against a ~3.2 µrad requirement. Fallback (ADR 0019, paper alignment resolved 2026-07-02
grill): if bench calibration proves optimistic on the vibrating vehicle, about a dozen
cruder 10 µrad detectors average back to the required grade; the paper states both, in
these roles.
_Avoid_: calling it a coordinator node; expecting *ranging* to sharpen the lateral (angle
does the cross-track work); presenting the dozen-crude-detector fallback as the committed
configuration.

**Co-flying tracker**:
The *role* of a quiet off-board vantage holding the measurement from PuffSat deployment down
to the 2--3 s handover of ADR-0003, where it fuses with and yields to the **target-side
tracker array**. It is a role, not a vehicle: which vehicle fills it depends on the cycle.
- LEO cycle (`sec:starship_safelaunch`): the reused launch rocket.
  _Avoid_ treating it as a dedicated new satellite *there*; it is the launch rocket, reused.
- Staged crewed launch (`sec:periapsis_challenges`): the **tracker platform**, decided
  2026-08-12. The staged path has no launch rocket to reuse, because the PuffSats come from a
  **staging carrier** already in the ellipse and the crew vehicle's reusable ground launcher
  (line 752) never reaches the 10.9 km/s needed to fly alongside.
Sub-decisions: **plate-beacon differencing**, and a star channel decoupled from the 1 ms
beacon gate.
_Note_: this entry previously read "UNRESOLVED" and described the co-flyer as a redundant
hedge not required for the 5 m verdict. Both were stale as of ADR-0003; corrected 2026-08-12.

**Tracker platform**:
The permanent, refuelable sensor vehicle that fills the **co-flying tracker** role on staged
crewed launches. Parked in the **staging ellipse** at the same 2.7 d period as the carriers, so
phasing holds once set. Distinct from a **staging carrier**, which is a cheap tank that empties;
carriers proliferate as waves double each cycle, and the platform is the one asset worth
amortizing across many of them.
_Avoid_: coordinator node (legacy term for the rejected per-mission co-flying brain; the
platform is shared infrastructure, like the **apogee nav constellation**, which is the side of
the 2026-06-30 decision that was *accepted*), co-flyer satellite, tug.
_Budget_: parks at ~1000 km perigee to clear drag across the **storage interval**, drops to a
~200 km operating perigee for the push and returns, about 26 m/s each way, call it 50--100 m/s
per flight all in. Under 3% of vehicle mass per flight at methalox exhaust velocity, so roughly
30 flights per propellant load equal to dry mass. It never leaves the ellipse.
_Vantage in the bound reference calculation_: the 200 km operating perigee against the PuffSats' 50 km disposal perigee is a
150 km **radial** offset bought for ~5 m/s at apogee, which must be paired with a comparable
along-track offset to satisfy the **miss plane** geometry. A purely radial offset is blind in
the radial miss axis.
_Refuelling_: the propellant rides up as a *dedicated consignment* in the **staging carrier**'s
payload, not scavenged from the PuffSat fill. Decided 2026-08-12. What matters is that it
arrives free with every wave, so there is no Earth tanker chain and no depot, which is the last
thing the Lagrange proposal was reaching for. Scavenging the carrier's water and running
**on-demand electrolysis propellant** was considered and set aside: it works, but it buys a
water plant and a several-kW array to avoid carrying a tank that costs a rounding error.
Every chemistry is affordable, because the platform's whole per-flight budget is 50--150 m/s
against the ~850 t a single crewed launch consumes (line 198):
- cold-gas propane (`sec:cold_gas_fluid_choice`), Isp ~70 s: ~2.4 t/flight for a 10 t platform,
  0.3% of a wave. Stores indefinitely, self-pressurising, no catalyst.
- peroxide/propane bipropellant (`sec:peroxide_propane_biprop`), Isp ~250--300 s: ~0.6 t/flight.
  Note the **storable PuffSat** exclusion of peroxide does *not* transfer here: that ruling was
  about 60% H₂O₂ inside a 250 g thin-skinned balloon, and bulk tankage with a real vent path and
  thermal control is a different problem.
_Preferred mechanism_: swap the tank rather than transfer fluid. The carrier brings a full one
and takes the empty. It needs no fluid interface, and it caps peroxide age at one wave interval
rather than at platform lifetime.
_Open_: which chemistry. Both close on mass; the decision is shelf life against dry mass.

**Plate-beacon differencing** (provisional, 2026-08-12 grill):
If the terminal measurement moves off the target, it must be a *differential angle*:
a strobed beacon on the plate rim is centroided in the same frame as the PuffSat
beacon, and only their angular separation is reported. This makes the co-flyer's
absolute position cancel to first order, leaving `miss ≈ θ_sep · D` with `D` the
scalar co-flyer-to-target range. Without it, an absolute line-of-sight measurement
must be registered to the plate through a separately-known co-flyer-to-target vector,
which the paper prices at ~2 m (GNSS, `sec:sensor_architecture`) and which alone
consumes the whole Tier 1 tolerance.
_Avoid_: assuming a co-flyer measurement is automatically referred to the plate. The
**target-side tracker array** gets that registration free by being bolted to the plate;
a co-flyer must buy it.

**Miss plane**:
The plane perpendicular to the PuffSat-target relative velocity, containing the two
error components that actually cause a miss: **radial** (altitude) and **cross-track**.
The third component, along the relative velocity, is *timing*, not miss. A tracker's
blind axis is its own line of sight, so vantage choice decides which miss component is
unobservable: a co-flyer directly overhead is blind in radial (bad), one offset purely
cross-track is blind in cross-track (bad), one offset **along-track** is blind only in
timing (good). For an offset with altitude `h` and along-track distance `x`, the radial
error is `(h²+x²)/x · σ_θ`, minimised at `x = h` (45° elevation) to give `2·h·σ_θ`.
_Avoid_: reading "closer is better" off `σ_θ · R` alone. Closest approach is exactly
when an overhead co-flyer is blind in radial. Range and observability fight.

**Differential astrometry** (star-differencing, the "Gaia trick"):
Measuring a beacon's bearing relative to reference stars in the *same* exposure, so the
focal-plane distortion common to beacon and nearby stars cancels. This is what "star maps"
buy: they attack the binding **cross-track knowledge** error, which is a fixed optical
*calibration bias*, not random noise.

**PuffSat self-homing** (redundancy layer, not yet simulated):
An optional autonomy layer: each PuffSat also carries a few-gram camera to image a bright
target beacon against stars and run its own terminal guidance, fused with the target-side
measurement. Strengthens the no-co-flyer story; costs a little non-volatile dry mass to
dispose of before impact. The sim modeled only the target-side path, so this is a
speculative addition, not a simulation result. Extended (2026-07-02 grill) to cover
inter-PuffSat bearing as part of the same optional layer: a camera pointed *backward*
images the follower's strobed beacon (pulsed LED or Q-switched laser plus narrowband
filter) against dark sky, exploiting the short inter-unit range; forward staring into the
impact flash is avoided per the sim's anchor-as-surveyor rule.
Cameras may be carried in threes for two-of-three majority voting: fault containment
(a systematic defect in one camera is rejected as an outlier), *not* a √3 precision
gain, which shared-batch distortion forbids (ADR 0019 independence rule).
_Avoid_: presenting it as the load-bearing baseline (the **target-side tracker array**
is); promoting inter-PuffSat bearing into Tier 1; claiming √N bias averaging across
same-batch cameras.

**Coordinator node** (fallback option, superseded as baseline for LEO):
The paper's original picture: a co-flying satellite that tracks each PuffSat and uplinks
commands. Superseded for LEO by the **off-board nav assets** above. The rewrite landed
2026-07-02: `sec:sensor_architecture` now holds the consolidated sensor/nav architecture,
with the coordinator node as its closing held-in-reserve paragraph, and
`sec:coordinator_node_dry_mass_disposal` retains only dry-mass disposal (label kept so
existing cross-references resolve).
_Avoid_: using it for the new architecture (name the specific asset instead).

**Surveyor-anchored centring**:
An optional metrology upgrade (a sacrificial "surveyor" projectile measured by an
independent instrumented gate, plus strobed beacons on each unit) that shrinks the
plate from 5 m toward ~10 cm without changing the baseline architecture. Now *sized*,
not just argued (sim repo `centering_budget.py`, ADR 0022, folded into the paper
2026-07-02 grill): the plate is the RSS of two legs, the hoop precision σ_hoop and the
camera scatter σ_θ·v/f. Nominal point ~5.8 cm (1 cm hoop ⊕ 3 µrad camera at the 2 Hz
link); 10 cm tolerates σ_hoop ≤ 2.9 cm; 5 cm needs *both* legs tightened. A Q-switched,
coarse-pointed beacon (~100 kW peak, few-hundred-mW average) plus narrowband filter and
matched gate keeps the intra-train link distortion-limited, not photon-limited.
Thermal-distortion hierarchy (ADR 0022 §5, reconfirmed 2026-07-02 grill): differential
astrometry is the *primary* lever (thermal figure error is smooth, so star-differencing
cancels it); thermal modelling with software correction (Gaia precedent) and a
reflective narrowband front element with edge-cooled diamond conduction (gyrotron
practice) are *backup/margin*, load-bearing only near the Sun.
_Avoid_: "achieved" (binders are unmeasured bench characterizations; right next rigor
is a bench test, not a sim); putting the diamond filter in the load-bearing LEO role.

**Beacon lever arm** (spinning tethered pair only, resolved 2026-08-11 grill):
The vector from a strobed beacon to the point guidance actually cares about, the center
body, which the tip packages of `sec:spinning_tension_detail` straddle at roughly ±12.5 m
on the 25 m bundle. Its length follows from the tether design; only its *direction* is
open. Scoped as a **refinement-only** error: 2 m of tolerance across a 12.5 m arm is
160 mrad (9.2°), which a taut tether never reaches, so the 5 m capture verdict does not
depend on it; the ~10 cm centring refinement needs 8 mrad and does.
_Avoid_: "the beacon is on the dry mass" as the statement of the problem. A beacon is
always dry mass (LED, battery, driver). The live choice is *which* dry mass carries it,
a tip package or the center body.

**Tip-beacon pair** (resolved 2026-08-11 grill):
Both end packages strobe, and the target-side array averages the two bearings. At near-equal
range the mean bearing *is* the bearing to the chord midpoint, with no range knowledge, no
package attitude, and no tether model, at σ_θ/√2 (~1.1 µrad). The 25 m separation subtends
417 µrad at 60 km, hundreds of times the precision, so the pair always resolves; blink-pattern
IDs already distinguish them. Chosen over inferring the lever arm from tip accelerometry,
which stacks gyro drift, a tip-tangent-vs-chord mode assumption, and a 12.5 m extrapolation.
Costs a few grams on the counterweight and doubles the beacons the tracker must associate.
_Avoid_: treating it as a complete solution. It cancels **antisymmetric bend** (S-curve, tips
swing oppositely) and is *blind to* **symmetric bow** (C-curve, tips stay put and the center
displaces), which is exactly what a transverse force on the center body produces. Detecting
that bow is the residual job left to accelerometry.

**Center-body kink** (the dominant deflection; ADR 0002, sized 2026-08-11 grill, not yet in the
companion repo):
Under thrust the 25 m bundle is not a bow but a shallow V, with the kink at the center body,
which the two half-tethers have to drag along. Force balance at the center gives
`sin θ = F / 2T`, half-angle θ, total thrust F, tether tension T. At F = 400 mN and
T = 0.85 N: **θ = 13.6°, putting the center body 2.9 m off the tip-to-tip chord.** Modulates
over the spin period, full amplitude when the tether axis is perpendicular to thrust and
zero when parallel (there the load is a tension differential, not a kink), so it is a
spin-synchronous signal with known phase. Proportional to thrust, so 3% thrust knowledge
buys 10 cm; the triad measures θ directly at ~0.15 mrad. Assembly integrity needs `2T > F`,
about 4x margin here. Disposal geometry survives: tips stay 12.15 m off the impact axis
against a 5 m plate.
_Avoid_: locating the deflection at the *thrusting tip* (a tip thruster firing in a fixed
body direction is a torque, not a bend; coordinated thrust from both tips cancels the torque
and translates cleanly, leaving the tethers radial at the tips); treating it as a **bow**,
which the **tip-beacon pair** would partly see, when a symmetric kink is exactly its blind spot.

**Tip-pull bend** (the small, benign companion term):
Each tip must be accelerated at the assembly's rate by its own half-tether, giving
`a_assembly / (ω²r)` = 2.4 mrad at 400 mN, 0.1 mrad at 17 mN drag cancellation.
Baseline: ω ≈ 0.74 rad/s (isobaric ceiling at a ~0.18 m charge radius), r = 12.5 m, tip
centrifugal 6.8 m/s², spin period 8.5 s. The tip sits ~70x further from the axis than the
charge, so the layout buys tension without touching the isobaric ceiling. Bare 100 µm bundle
drag at 200 km adds 0.09 mrad; the bundle weighs 0.27 g over 25 m and breaks at ~45 N against
0.85 N working load, so it is sized by handling and redundancy, not by load.
_Avoid_: comparing raw thrust to tether tension (off by the 200:1 assembly/tip mass ratio);
using the 400 mN figure as a drag number (tex:376 says it is actuator authority; the
simulation's drag is 17 mN).

**Quasi-static tether response** (resolved 2026-08-11 grill):
The fundamental transverse mode of each 12.5 m half-tether is `c/2L` with `c = √(T/μ)`,
about **11 Hz** for a 100 µm bundle (3.5 Hz for ten redundant strands), far above any
throttled-thrust bandwidth. So the tether tracks commanded thrust quasi-statically with no
ring to outlast, and **throttled thrust can run continuously to impact with no quiet period**.
Deflection is then a commanded quantity to subtract, not a transient to wait out. Solid-charge
impulses are the exception (step response overshoots ~2x and rings at 11 Hz), so they stay
early in flight.
_Avoid_: the "pendulum after thrust cutoff" model, which assumes a mode near the spin rate;
the real mode is ~100x the spin frequency.

**Accelerometer triad** (role settled 2026-08-11 grill):
Three co-located 3-axis MEMS parts (~1 g) on the **sensing** package, not the thruster package
(a 400 mN thruster on a 125 g tip is 3.2 m/s² of self-induced specific force against a
0.016 m/s² signal, a 200:1 swamp; the paper's existing thruster/sensor split gives this free).
Load-bearing, not a bound check: the **center-body kink** is the **tip-beacon pair**'s blind
spot and at 2.9 m overruns even the 2 m tolerance, so nothing else measures it. Three units
vote 2-of-3 against a silent bias, reusing the camera-triad logic of tex:443.
_Avoid_: justifying the count by signal strength (averaging buys only √N, 1.7x for three, which
one better part buys outright) or by the centrifugal gradient (`a₂−a₁ = α×r + ω×(ω×r)`, which
needs *spread* units and is already covered better by the gram-class MEMS gyro over the
few-second window, at ~0.17 mrad of drift); spreading them into an actual triangle, since a
vote wants identical inputs, not a baseline.

**Kink downlink** (resolved 2026-08-11 grill):
θ goes to the target-side estimator over the **low-bandwidth radio** already in the 250 g
budget, not encoded in the beacon blink pattern. 11 bits at the ~2 Hz link cadence is 22 bps,
so bandwidth is never the issue. Chosen because the optical channel goes dark whenever an
impact saturates the tracker's rearward view (tex:439), and a separate radio keeps the kink
data flowing through those gaps rather than losing it with the beacon; it also leaves the
beacon pulses purely metrological, undisturbed by data modulation that would have to share
the matched gate and the centroid.
_Avoid_: assuming the radio's current sizing covers this. It is budgeted for housekeeping
across a multi-day coast; this is a hard-real-time terminal duty cycle, live and pointed
through the last seconds.
Open: whether a command uplink already exists that would let the PuffSat do the arithmetic
onboard instead, making any downlink unnecessary. Not confirmed.

**Isobaric ceiling ⇒ kink is unavoidable** (ADR 0002; resolved 2026-08-11 grill; universal
across variants):
Holding θ ≤ 8 mrad at 400 mN without measuring needs T ≥ 25 N, so ω = 4 rad/s, which puts
0.29 g on the charge, 7x past the 0.04 g mark where the isobaric gradient is already 10%.
The sensitization chemistry caps ω, ω caps T, T sets the kink, so **measurement is mandatory,
not a convenience**. This is the number CONTEXT's "a fast-spinning variant needs rechecking"
was waiting for. Decided to hold ω = 0.74 rad/s and fly the triad on *all* variants rather
than let non-explosive units spin faster: a variant-dependent spin rate means two tether
designs, 20 g tips, a fatter bundle (25 N against a 45 N break is only 1.8x), and it opens
cavitation-sphere stratification on liquid payloads.
_Avoid_: reusing CONTEXT's buoyancy dismissal for a *liquid* payload. That is computed for
the 50 Pa·s emulsion; in bulk water at 10⁻³ Pa·s the same Stokes creaming runs ~50,000x
faster, so a 100 µm cavitation sphere migrates tens of metres over a multi-day coast even at
0.01 g and fully stratifies to the spin axis. A frozen payload is immune.

**Sheath stripping** (resolved 2026-08-11 grill):
The inflatable bumper / nitrogen tube of `sec:spinning_tension_detail` deflates or is jettisoned
before the drag phase, having served as Whipple protection through the coast. A 3 cm sheath over
the 25 m bundle is 0.75 m² broadside and, being light with its own area, is not divided down by
assembly mass: ~24 mN of drag against 0.85 N of tension, a **28 mrad quasi-static bow** (0.35 m
of center displacement), 300x the bare bundle and the largest single bow term if retained.
Stripping it also changes what accelerometry has to do, from tracking a slow DC drift against
MEMS bias instability to band-passing a clean ~0.7 Hz post-burn transient.
_Avoid_: keeping the sheath through descent on the grounds that its drag is "a modest price";
that holds for the coast, not for the drag phase. Open: the PETN variant loses its grain-strike
bumper exactly when the tether is most loaded.

### Near-Sun navigation

**Transverse-node differential ranging**:
Lateral knowledge obtained from a coordinator node placed off to the side of the line of
flight, measuring distances only to the controlled projectile and a reference, and using
the difference.

**GDOP** (geometric dilution of precision):
How anchor geometry converts range precision into lateral precision,
`σ_lateral ≈ σ_range / sin θ`. A transverse node gives good GDOP (`sin θ ≈ 1`); an
in-line anchor gives terrible GDOP (`sin θ → 0`).

**Deterministic-coast correction**:
Two-tier control (a gross early correction of ~tens of m/s plus a fine, late ~mm/s nudge
about 1 s before impact) that defeats the `v²` homing-miss floor by nulling a known,
pre-measured offset rather than chasing fresh navigation noise.

### Economics (`sec:heat_shield_bill`, "The Heat Shield Is The Bill")

**One-way data-center delivery cost**:
Transport cost per kilogram of useful data-center cargo delivered to its operating orbit,
with no required return cargo and no early credit for recovery or reuse of PuffSat transport hardware.
Printed as a single derived **$500/kg**: $250M per delivery over 500 t of cargo (decided
2026-09-21 grill, replacing the asserted $150/kg LEO and $200/kg L1 scenarios, which had no
derivation). It is nearly flat with destination, because the booster lob and growth push are
the same and only the arrival burn differs (140 m/s LEO, 30 m/s Sun-Earth L1). We therefore do
not compete in LEO and do compete beyond it, where Starship's cost multiplies with tanker flights.
_Avoid_: round-trip cost; including data-center purchase or operating costs in the transport figure;
separate LEO and L1 figures for the Jupiter-return service.

**Heat-shield-limited Starship** (decided 2026-09-21 grill):
The Starship the data-center delivery comparison is made against: fully reusable booster, upper
stage whose reuse is capped by its heat shield, so launch cost to LEO stays near the
$100-250/kg that Miller, Rasky and Camarda argue current tiles cannot get below. The mature
case (a rapidly reusable heat shield) is neither conceded nor analyzed. Both sides would
optimize, and how close either gets to its optimistic case is too uncertain to price.
_Avoid_: "even the most aggressive estimates" (Suncatcher's undated $15-60/kg component model
is already cited in the paper); conceding that mature Starship wins; comparing our cost with
a Starship customer price without naming the basis.

**Heat-shield dispute** (decided 2026-09-21 grill):
How the section handles Musk's Aug 4, 2026 earnings-call claim that he would "consider the
heat shield problem solved", made a week after Miller, Rasky and Camarda called current tiles
"a dead-end" from the same Flight 13 ship. The claim is noted and judged not credible. Against
it: three credentialed TPS experts (Rasky co-invented PICA and consulted on Dragon's shield;
Camarda headed Langley's Thermal Structures Branch and flew the post-Columbia Return to
Flight); SpaceX's own S-1 risk factor two months earlier; the underwriters' 2030 costs,
which sit at or above the experts' $100-250/kg and are 9-25x Musk's 2019 $20/kg ($2 million
per flight over 100 t); and Musk's Starship-specific record. As of September 2026 no ship has flown twice, so reuse is unmeasured.
The argument must still survive if Musk is right: the underwriter figures already assume rapid
reuse of both stages and still put Starship at L1 above our ledger through 2030.
_Avoid_: saying the bankers doubt the heat shield (their numbers assume it works; what agrees
with the experts is their cost level); track-record examples outside Starship (Tesla,
self-driving); the 2022 Mars cargo date (primary text of Musk's 2018 New Space paper not
verified); ad hominem wording rather than dated claim against dated outcome.

**Parity threshold band** (decided 2026-09-21 grill):
The launch price at which orbital computing is said to rival terrestrial data centers, printed
as a band with each end attributed to whoever computed it. **$500/kg**: break-even by Philip
Johnston, Starcloud's CEO, in an interview on McKinsey's site (May 2026). **$200/kg**: Google
Suncatcher's energy-only parity, launch cost amortized per kW-year against a terrestrial
data center's power bill, excluding buildings and chips. The paper cites these; it does not
compute terrestrial parity itself (scope from the 2026-09-13 grill stands).
One paragraph converts the band to price per kilowatt-hour over a 5-year life (decided
2026-09-21, explaining the band rather than endorsing either end). Johnston's interview text
(todos/mckinsey.txt, May 8, 2026) gives no kg/kW directly; his Starcloud 3 is "approximately
200-kW ... about three tons", so **15 kg/kW**, and $500/kg is 17.1 cents/kWh. Suncatcher's
$200/kg at 20.5 kg/kW (575 kg, 28 kW) is 9.4 cents/kWh. The gap is scope as well as mass:
Johnston also credits the infrastructure a space facility skips (under $5M/MW against $12-15M/MW
terrestrial, his figures), and at 15 kg/kW launch costs that $7,000-10,000/kW saving at
$467-667/kg, which is consistent with his threshold (our reconstruction, not his stated
derivation). Suncatcher compares launch with the power bill alone. Cooling is paid on both
sides, as radiator mass inside kg/kW in orbit and as PUE inside Suncatcher's terrestrial range.
_Avoid_: "McKinsey's $500/kg" (it is an interviewee's figure, and an interested party's);
"matches terrestrial data centers" (the $200 bar is energy-only, and BCG finds a 1.5-1.8x
premium even at $100/kg); citing the $500 end without the $200 end.

**Delivery ledger** (decided 2026-09-21 grill; **superseded 2026-10-03**: `tab:delivery_ledger` is now the all-in steady-state cost per kg at L1 from the growth model, $100 solved chambers / $169 methalox estimate, $410-506 pessimistic. Seth chose the all-in figure as the more honest one. The per-lob history below is kept for the record):
Per-lob cost of Jupiter-return delivery. **500 t of cargo** is the printed baseline and
**1,000 t** the upside (the lob carries 1,070-1,430 t with the braking burn, the plate about a
tenth of the craft). Lines: booster lob at $25/kg of lofted mass ($27-36M, at or above the
$18-27M Goldman's 2030 figure implies for a whole Starship flight, although we fly only the booster); PuffSats consumed,
one eighth of lofted mass on an unaugmented plate, at $20/kg to make plus $25/kg for their own
lob; pusher plate expended at L1; departure-nozzle share as cycle overhead, since the nozzle
never flies with the cargo. Plate and nozzle are priced two ways: pessimistic ($50M, $25M)
and the paper's own anchors ($5M at 10x steel; $0.4M from `sec:steel_chamber_service`).
Before R&D: $216-238/kg (500 t, pessimistic), $76-98 (500 t, paper), $110-119 (1,000 t,
pessimistic), $41-49 (1,000 t, paper). Every row beats $500/kg; $200/kg needs 1,000 t or the
paper's own hardware prices. Starship at L1 reaches $500/kg only if LEO <= $118-198/kg and
$200/kg only if LEO <= $47-79/kg (both cargo cases of the **Starship L1 floor**).
_Avoid_: leaving the booster lob off the ledger; charging the nozzle as delivery hardware;
calling 1,000 t conservative.

**Starship L1 floor** (decided 2026-09-21 grill; multiplier revised 2026-10-04):
Starship's cost per kilogram at Sun-Earth L1, extrapolated as its heat-shield-limited LEO cost
times the LEO mass launched per kilogram delivered, for 3.2-4.0 km/s at 380 s. Two cargo
cases are shown. Full tanks (1200 t, less 7-17 t kept for the dry ship's return and landing)
carry 510-790 t, a multiplier of 2.5-3.3. A bay capped at the 150 t LEO payload burns
350-490 t, a multiplier of 3.3-4.3. The rocket-equation ratio 2.36-2.93 is the limit for a
weightless ship. At Goldman's $183 the full-tank case reaches $460-610/kg and can just clear
$500; no case clears $200. It is a floor. Boil-off, settling and depot operations are named
but not priced. The cargo ship is treated as reused; its ship-time and its return at 11.1 km/s,
2.67 times the peak heating of an 8.0 km/s LEO return, are named but not priced.
The heat shield enters twice: it sets the LEO cost the multiplier scales, and it adds the
ship's harder return. Tanker tile refurbishment is already inside the multiplier.
_Avoid_: charging tanker heat-shield wear on top of the multiplier (double count); printing a
Starship upper-stage hull cost (no sourced figure); calling the extrapolation an estimate
rather than a floor; pricing only a 100 t cargo (it overstates the dry-mass tax for a
data-center-sized load); claiming Starship misses $500 at every underwriter figure.

**Tanker upper-stage reuse** (retired from the paper 2026-09-21):
The number of flights over which one Starship tanker upper stage's manufacturing cost is spread.
The $nS/R$ charge that used it was removed when `sec:heat_shield_bill` replaced the old cost
paragraphs; tanker costs now sit inside the **Starship L1 floor** multiplier.
_Avoid_: assigning one reuse count to every vehicle in a refueling campaign; reintroducing a
separate tanker-hardware charge on top of the multiplier (double count).

**Earth-customer latency**:
The end-to-end delay between a customer on Earth and an orbital computing cluster.
For the space-data-center application, training and asynchronous inference can tolerate
this delay while the cluster retains fast local communication.
_Avoid_: using unqualified "latency" to imply that communication between accelerators
inside the cluster can also be slow.

**Intra-cluster latency**:
The communication delay between computing devices within one orbital data center.
It is distinct from Earth-customer latency and need not grow with the cluster's distance
from Earth when its devices remain close together.
_Avoid_: treating Earth-to-site light time as a lower bound on local training-network delay.

### Data-center site selection (`sec:space_data_centers`)

Named in the 2026-09-20 grill, when "why not just use MEO?" was priced rather than dismissed.

**Child repo**:
The repository `katzseth22202/puffsats_for_datacenters`
(https://github.com/katzseth22202/puffsats_for_datacenters), *PuffSat Pulsed Propulsion: A
Condensed Summary With Near-Term Applications*, built around the data-center case of
`sec:space_data_centers`. This paper is its **parent**, and cites it as
`katz2026_puffsat_condensed`. The child adds no facts the parent lacks: its `references.bib`
entries are copied down unchanged from the parent's, so a new source is added here first. The
child marks claims still awaiting that with `\citepending{...}`.
_Avoid_: **companion repo**, which means the public calculation and simulation repos
(`aim_is_all_you_need`, `puffsat_impact_simulation`, `puffsat_control_simulation`).

**Arrival burn**:
The delta-V a payload supplies itself at its destination, beyond the perigee push PuffSats
deliver at the 200 km interception altitude.
Anchors: 30 m/s for Sun-Earth L1 halo insertion (SOHO/ACE/DSCOVR class), 140 m/s for the LEO
perigee raise after aerobraking, 180 m/s for Earth-Moon L4/L5 (the paper's own figure at
line 693), 1449 m/s to circularise at 22,000 km, 1340 m/s at 80,000 km. At Isp 320 s those
are 1.0%, 4.4%, 5.6%, 37.0% and 34.8% of arriving mass as propellant. Sun-Earth L1 is
therefore cheaper to arrive at than low orbit, by 4.7x.
_Avoid_: folding it into **One-way data-center delivery cost**, which is dollars per kilogram
of cargo delivered and excludes what the cargo burns on arrival. The arrival burn changes the
delivered-mass denominator instead, so it is a third category.
_Avoid_: quoting total delta-V from the ground, which is always higher for L1 than for LEO.
The claim is about the payload's own share, which is the share PuffSats cannot supply.

**MEO verdict** (decided 2026-09-20 grill):
Medium Earth orbit is priced and declined, and the **arrival burn** leads the argument, not
radiation. 1,449 m/s to circularise at 22,000 km, 37.0% of arriving mass at Isp 320 s,
against Sun-Earth L1's 30 m/s and 1.0%. Every input is already in the paper, so a reader can
check it with a calculator.
_Avoid_: leading on radiation. 22,000 km sits at 4.45 Earth radii, inside the outer electron
belt that peaks at L = 4-5, and `li2019vanallen` (already cited at line 707) will carry that
much. It will not carry a dose figure, and no MEO dose source is in `references.bib`. State
the belt qualitatively; do not print rad/year at MEO without a source that clears the bar.
_Avoid_: declining MEO on battery mass. 31,000 t at 5 GW is only 2.8x what the dawn-dusk LEO
baseline already needs, and in a paper arguing delivered mass gets cheap it reads as a price,
not a refusal.
_Avoid_: conceding the latency point. MEO does win it (147 ms against 2.56 s at Earth-Moon
L4/L5 and 10 s at Sun-Earth L1/L2), and the section's own line 183 is that the target
customers tolerate Earth-customer latency, so winning it buys little.

**Arrival-cost trough**:
Arrival is cheap only where the air stops you (low orbit) or where gravity has already
stopped you (a libration point), so the arrival burn peaks between them.
Anchor: circularisation from a 200 km-perigee ellipse peaks at 32,300 km altitude, where
apogee is 5.88 times perigee, at 1.479 km/s, and stays above 1.2 km/s from 8,000 km to
120,000 km.
Decided 2026-09-20: the section shows the trough (the principle plus the 32,300 km peak),
not just the single number at 22,000 km, so the claim is that MEO is near the worst altitude
available rather than merely worse than the endpoints.
_Avoid_: treating orbit altitude as a two-point choice between LEO and a libration point.
It is a curve, and it is not monotonic: the arrival burn peaks near 32,300 km, the outer
electron belt peaks at 19,000-25,500 km, and eclipse duration keeps growing as roughly the
square root of semi-major axis until a = L/3 = 461,333 km, past the Moon.

**Eclipse frequency versus duration**:
Which of a battery or a scheduled outage an orbit forces, set by how often eclipses come
rather than how long they last.
Anchors at 5 GW: 22,000 km gives 56-minute eclipses 114 times a year (68 h/yr dark, a
31,000 t battery at 200 Wh/kg pack, 80% depth of discharge); 80,000 km gives longer
93-minute eclipses but only 6.7 times a year (6.7 h/yr, 99.92% availability, so no battery).
Dawn-dusk LEO is the paper's 96% sunlit, about 351 h/yr.
_Avoid_: assuming a higher orbit shortens the eclipse. It lengthens it. What collapses is the
count.
_Avoid_: citing eclipse cycle life as an MEO problem. 111 cycles a year against dawn-dusk
LEO's ~4,600 makes MEO the gentler duty on the cells.

**No sun-synchronous orbit above 5,974 km**:
The J2 nodal drift that keeps a dawn-dusk plane on the terminator falls off as roughly
a^(-7/2), so above about 5,974 km altitude no inclination can supply the 0.9856 deg/day the
Sun demands.
Anchor: at 22,000 km the best available (polar retrograde) is 0.054 deg/day, a factor of 18
short. This is why any MEO or higher site carries an eclipse at all.
_Avoid_: proposing a dawn-dusk MEO. It does not exist.

**Eclipse avoidance at a libration point** (2026-09-20 grill):
All three candidate sites are eclipse-free, at increasing design cost. Sun-Earth L1 is
eclipse-free *structurally*: Earth's shadow points anti-sunward and L1 sits 1.5e6 km sunward,
so the shadow never points at it, and the Moon's 374,376 km umbra falls short by a factor of
four. Sun-Earth L2 cannot be *totally* eclipsed: Earth's angular radius there is 0.2436 deg
against the Sun's 0.2639 deg, so Earth is the smaller disc and the worst case is 85.2%
obscuration; Earth's umbra ends 116,388 km short of L2 and a halo removes the partial, which
is what JWST does. Earth-Moon L4/L5 needs a tadpole orbit. Line 185's "not *automatically*
eclipse-free" says this correctly; it means avoidance takes design, not that it is impossible.
Anchors: the Moon's umbra is 374,376 km long against the 384,400 km triangle side, so it
falls 10,024 km short and can never totally eclipse L4/L5 (the same shortfall that makes some
solar eclipses annular). Earth's penumbra at lunar distance is 8,150 km in radius, so a
tadpole orbit needs only that much out-of-ecliptic clearance, against the 34,472 km the
Moon's own 5.145 deg inclination already supplies. Parked exactly at the point, the eclipse
would be about 2.5 h, roughly twice a year. JWST (`gardner2023jwst_mission`, already cited at
line 189) is the flown precedent at Sun-Earth L2.
_Avoid_: reading line 185 as a contradiction of the no-eclipse advantage. It is a statement
that the orbit has to be chosen, and the section resolves it.
_Avoid_: stating the L4/L5 case as a static geometric clearance. At Sun-Earth L1 and L2 the
shadow is fixed in the rotating frame, since the point lies on the Sun-Earth line. At
Earth-Moon L4/L5 the Sun direction sweeps the rotating frame once a synodic month, so
avoidance is a phasing constraint holding at a sequence of times. Concede this.

**Sun-Earth L2 as a third site** (2026-09-20 grill):
Same 1.5e6 km distance, 10 s round trip and particle regime as L1, with JWST
(`gardner2023jwst_mission`) as the flown precedent. Its advantage over L1 is communications:
from Earth, L1 lies toward the Sun, so a ground antenna tracking it takes solar radio noise
and SOHO/ACE/DSCOVR fly halos sized partly to stay 4-15 deg off the Sun-Earth line. L2 lies
anti-sunward, so the antenna always points away from the Sun. This lands on line 183's
"sustained data-transfer throughput still matters."
_Avoid_: claiming a thermal advantage for L2. That is JWST's reason and it does not transfer.
Earth's IR and albedo at 1.5e6 km are 0.0043 and 0.0074 W/m^2 against the 413 W/m^2 a 300 K,
eps=0.9 radiator already emits, one part in 1e5. JWST cares because it runs at 40 K.

**Entry-speed class** (2026-09-20 grill, after a correction):
Speed at the 100 km entry interface for a vehicle returning to Earth, which sorts into low
orbit versus everything else rather than into Lagrange versus everything else.
Anchors: 8.00 km/s returning from a 650 km deorbit burn, 10.01 km/s dropping periapsis from
22,000 km, 10.70 km/s from 80,000 km, 11.00 km/s from Earth-Moon L4/L5, 11.09 km/s from
Sun-Earth L1. Peak stagnation flux goes as roughly v^3, so L1 costs 2.66x a LEO return but
only 1.36x a MEO return.
_Avoid_: comparing a Lagrange return against circular orbital speed at the destination
altitude (7.53 km/s at 650 km). The vehicle returns from apoapsis on an ellipse and arrives
at the interface, and a MEO return does not circularise either; it drops periapsis into the
air and arrives fast too.
_Avoid_: presenting the return-leg delta-V saving (30 m/s off L1 against 140 m/s to deorbit
from 650 km) without the entry alongside it. Pair it with the aerobraking paragraph, which
holds flux to 0.6 W/cm^2 over repeated shallow 170 km passes.

**Defense ring versus point**:
An Earth orbit must be guarded along its whole circumference while a libration point is a
single location, which is what lets one interceptor stockpile cover many operators.
Anchors at a 1 km/s interceptor coast: 12 stockpiles at 22,000 km (2.2 h of lob warning,
178,000 km ring), 7 at 80,000 km (12.3 h, 543,000 km ring), 1 at each libration point.
_Avoid_: claiming one stockpile guards every libration point. L4 and L5 are 666,000 km
apart and need one each, as line 181 already says.

### Orbital data-center threat model (`sec:space_data_centers`)

Framing decision: [ADR-0022](docs/adr/0022-low-orbit-threat-argued-as-asymmetric-deterrence.md)
(the threat is argued as an exchange, not a capability, and concentration is conceded).

**Direct-ascent intercept**:
A satellite kill in which the interceptor flies a suborbital ballistic arc and meets the
target once near its own apex, never entering orbit.
_Avoid_: **co-orbital** (an interceptor that does enter orbit and closes over one or more
revolutions, e.g. the Soviet IS system); calling a direct-ascent shot "orbital" because its
target is. The 2007 FY-1C kill was direct-ascent: a two-stage solid-fuel MRBM off a TEL near
Xichang, target at 845-865 km sun-synchronous, ~8 km/s head-on closing speed.

**Pellet** (hostile-weapon sense only):
A gram-class unguided projectile lofted into a satellite's track so the target's own orbital
speed supplies the closing energy.
_Avoid_: ever using this word for a **PuffSat** (see Core propulsion, where it is on the
Avoid list). The two senses stay separate; do not "fix" one into the other.

**Compact-satellite kill model**:
The `pi R^2 / sigma` pellet count at `sec:space_data_centers`, valid only where one hit
disables one satellite.
_Avoid_: applying it to large-area architectures. Starcloud's 4 km x 4 km unit gives
sigma = 1.6e7 m^2 and the formula returns ~1.6 pellets, which counts hits, not kills.
_Avoid_: reading it as the whole requirement. It is the **coverage** half only (see
**Coverage versus aiming**).

**Coverage versus aiming** (named 2026-09-19 grill):
The pellet attack has two separate requirements and they favour opposite target sizes.
*Coverage* asks whether a cloud that lands on the cluster is dense enough to hit everything
inside it; that is `pi R^2 / sigma`, and it favours a **compact** target (1 km, 300 kg).
*Aiming* asks whether the cloud lands on the cluster at all; a few m/s of burnout-speed error
on a vertical lob to 650 km is ~350 m of apex error per m/s, so the cloud arrives one to a few
km off, and that favours a **large** target. Suncatcher's 1 km cluster is smaller than the
error; Starcloud's 4 km unit is larger. Compact targets are easy to kill and easy to miss;
large targets are easy to hit and hard to kill outright.
_Avoid_: re-deriving the 300 kg from the aiming error. The 300 kg is the coverage figure and
answers a different question; that was decided rather than overlooked.
_Avoid_: citing `wright2005_physics_space_security` only where it agrees. Its headline verdict
is that a simple pellet ASAT "may have limited effectiveness," and the paper answers that
verdict directly rather than skipping it.

**Irreducible signature** (named 2026-09-19 grill):
The thermal emission an orbital data center cannot reduce without ceasing to compute, since
computing does no mechanical work and stores no energy. Anchors: `eq:orbital_radiator_area`
puts 5 GW at ~12 km^2 of emitting area at 300 K, the scale of Starcloud's filed 4 km panels;
a collector that size intercepts ~16 GW of sunlight against the ISS's 3.4 MW over 2500 m^2
(84-120 kW electrical), so ~5000x, and ~70x in seeker acquisition range by the inverse-square
law. It is a **permissive** condition, not a motivating one.
_Avoid_: arguing that the bright signature explains why data centers are attacked and other
satellites are not. Motive is carried by concentration plus the demonstrated March 2026
outage; a science platform is brighter than most and removing it buys an attacker nothing.
_Avoid_: printing an absolute seeker acquisition range. That needs an aperture and noise floor
nobody has published. The ratio and the square-root scaling are what the paper claims.
_Avoid_: the phrase **terminal guidance** for the hostile-seeker sense. That phrase is reserved
for the PuffSat rendezvous sense (see Heliocentric re-intercept). Say *homing*, *seeker*, or
*homing interceptor* instead.

**Exposure asymmetry**:
What each side stands to lose in the orbit band an attack would contaminate, which is what
decides whether debris blowback deters the attacker. Quantify the defender's side, which is
sourceable (Suncatcher 81 satellites; Starcloud filed for up to 88,000). State the attacker's
side qualitatively, as having little in the band it would miss.
_Avoid_: counting the attacker's satellites. A count invites a quibble over the number when
the claim is about what the attacker values, and the tracking-site sources are thin.
_Avoid_: reading the 19-year gap since FY-1C as evidence the attack will not happen. Every
intercept since was flown low on purpose (USA-193 ~250 km, Microsat-R ~283 km,
Cosmos-1408 ~480 km); the gap reflects restraint by states that own assets in the band.
_Avoid_: imputing strategy to a named state. Assert what an actor demonstrably did and the
general principle; let the reader close the step.

**One-missile threshold**:
This attack needs one successful lob, so counterforce that cuts an arsenal by an order of
magnitude leaves the threat intact.
_Avoid_: arguing from total arsenal size or from percentage degradation of production.

**Momentum-amplification cascade** (in the paper as `sec:methalox_rebuttal`, "Moneyball Meets Methalox"):
The chain that answers the obvious skeptic ("how can heat-tolerant, formation-flying
projectiles beat a tank of methalox?"). Fast, expensive reaction mass transfers momentum
to progressively larger amounts of slow, cheap mass at each collision, so cost per kg falls
by roughly the mass-amplification factor at every stage. For the 4 R☉ transport case:
a retrograde projectile (worst-case ~\$3200/kg, projectile-cost-dominated, early generation,
aviation-scale manufacturing but pre-breeding) is mixed 3:1 with cheap prograde mass
(÷4 → ~\$800/kg reaction mass at effective exhaust u_eff ≈ 155 km/s), boosted ~34.5 km/s at
periapsis to a 150 km/s Earth crossing (propellant fraction e^(34.5/155)−1 ≈ 25%, ÷~4 →
~\$200/kg at 150 km/s), then at Earth its kinetic energy is spread over ~24× cheap onboard
water/plastic (u_eff ≈ 25 km/s exhaust, ÷25 → ~\$8/kg of exhaust) which lifts ~2.6 kg to LEO
per kg exhausted (e^(8/25)−1 ≈ 0.38) → **~\$3/kg to LEO**, competitive with methalox even at
the worst-case anchor. Doubling for return-trajectory launches keeps it well under methalox;
the costly fast-cycling ship amortizes because PuffSats decelerate and recover it in Earth
orbit. The terminal number is only as firm as the mixing-chamber efficiency (the **fudge
factor** `f` / f-sim frontier); the magnetic nozzle is legitimate here despite being an
Earth-arrival stage because a 150 km/s collision is fully ionized (near-Sun-class energy),
unlike the weakly-ionized 8 km/s LEO PuffSats.
_Avoid_: quoting the ~\$3/kg output without the mixing-efficiency caveat; presenting it as a
cost model rather than an order-of-magnitude rebuttal; conflating the worst-case ~\$3200/kg
projectile anchor with the optimistic ~\$80/kg materials build-up (the latter, blended with
~90% cheap bulk to ~\$8/kg fleet cost, feeds the Straw Way power economics of
`sec:strawway_economics`, not the transport rebuttal: the \$8/kg retrograde fleet dilutes
~16× en route to Earth (÷4 from 3:1 prograde mixing, ÷4 from spreading over 4× its mass of
thrown payload, the same 25% propellant fraction as the transport chain) to ~\$0.50/kg,
i.e. ~\$0.16/MWh raw at 150 km/s (3.1 MWh/kg), quoted in the paper as "comfortably under
\$1/MWh" after conversion losses, against a 1¢/kWh ($10/MWh) price.

**Mass interest** (`sec:jupiter_only_growth`, a `\subsubsection` placed after the growth
paragraph and before "Inner Planet Assist Alternatives"; title "Mass Interest Is Paid In
Kilograms, And The Early Buyer Wins". Renamed from "space mortgage" 2026-09-02):
A **mass-denominated equity stake** in the Jupiter-only growth fleet, not a launch slot and
not a loan. The customer buys kilograms of PuffSat fleet mass; the holding compounds at the
chain's annual growth rate (companion ADR `0013`) for as long as it stays in the loop; the
customer redeems it as delivered payload whenever they choose to stop compounding. The name
is load-bearing in both of its ordinary senses. An *interest* is a fractional ownership claim
(a majority interest, a working interest in a well), and *interest* is what a holding earns
by compounding. Seed launches toward Jupiter are financed against those subscriptions on the
operator side, with the in-transit fleet as the appreciating collateral. Early buyers win
because their kilograms compound through more cycles, and because the data their cycles
return raises **recovery** (`e`) for everyone after them. At the reference point
(`e = 0.6`, `f = 0.8`) a kilogram bought into cycle 1 is a x83,070 claim by 2055 against
~x20 for one bought into cycle 8, at the same price.
_Avoid_: calling it a forward contract or a prepaid launch slot (those are the rejected
alternatives, and they make the exponential decorative rather than load-bearing); any debt
instrument name (**mortgage**, **bond**, **coupon**), all rejected 2026-09-02 because debt
caps the upside, cannot return zero without meaning default, pays the same rate to cycle 1
and cycle 8, and puts the *operator* in the borrower seat where "early buyer wins" loses its
referent; **security** as part of the name (a regulatory category, not a name, and it
collides with the aerospace sense of the word); quoting a compounding multiple without naming
both `e` and `f`. First use in the paper takes the appositive "an ownership stake denominated
in kilograms rather than dollars", which is what answers "is this a financial instrument?".

**Redemption is withdrawal** (the conservation caveat the multiples rest on):
In the two-wave ledger the parked payload splits into **craft** and **slug** and *both* go back
to Jupiter. That is where the growth comes from. So a kilogram taken as delivered product is a
kilogram not reinvested: the fleet grows at `r − d` for redemption rate `d`, and **x83,070 is
the no-redemption number**. The section states this in two sentences and names a compounding
phase followed by a harvest phase. Far from weakening the pitch, it is what makes "first-time
buyers win" literally true rather than a slogan: the valuable claim is the one with the most
cycles left ahead of it.
_Avoid_: presenting the multiples without the reinvestment assumption; promising delivery on
demand during the compounding phase; adding an optimal-harvest crossover number (not computed
in the companion repo, and quoting one would need new code in `two_wave_growth.py` first).

**Register (Mass Interest only)**: deliberately plainer than the surrounding paper. Target is
an AP-Physics student for the propulsion parts and an interested layperson for the investment
parts. Short sentences, everyday words, the arithmetic shown rather than asserted. This is a
local exception, not a change to the paper's voice elsewhere; the stylebook in `CLAUDE.md` still
applies in full (no em-dashes, no colon-welded sentences, no rule-of-three, quantify don't hedge).

**Numbers printed**: the multiple compounded over the **11 flown cycles / 28.3930 yr**
(2026-11-09 to 2055-04-02), *not* ADR 0013's 30-year projection. The thirty-year framing is
gone with the mortgage name (it was a caption clause justifying the round number); every
printed figure is ephemeris-verified. At the reference point
(`e = 0.6`, `f = 0.8`) that is **x83,070**, against x157,700 if the rate is extrapolated the last
1.6 yr. _Avoid_: printing the projection; deriving the table from ADR 0013's rounded e-folding
column (regenerate from `two_wave_growth.py` / `ChainGrowth.mass_after(28.3930)` instead, worth
~1.4% at the top corner: my derived reference cell reads x83,184 against the ADR's x83,070).

**Citation**: `\cite{Katz_aim_is_all_you_need_2025}` only, as everywhere else in the paper. The
ADR number is deliberately *not* named in prose and gets no deep-link bib entry, for consistency
with the paper's other twelve companion-repo cites. Decided 2026-08-20 against the alternative.

**The table, as it goes in the paper** (regenerated 2026-08-20 from `python -m src.two_wave_growth`
in the companion clone, `total_growth` column; reproduces ADR 0013's reference cell exactly).
Multiple of launched mass compounded over the 11 flown cycles, 28.3930 yr, 2026-11-09 to
2055-04-02:

| `e` | f = 0.5 | f = 0.6 | f = 0.7 | f = 0.8 |
| ---: | ---: | ---: | ---: | ---: |
| 0.25 | x0.0953 | x0.311 | x0.816 | x1.83 |
| 0.30 | x1.28 | x4.54 | x12.8 | x30.5 |
| 0.40 | x40.2 | x161 | x506 | x1,328 |
| 0.50 | x363 | x1,587 | x5,371 | x15,100 |
| 0.60 | x1,676 | x7,827 | x28,060 | x83,070 |
| 0.70 | x5,182 | x25,460 | x95,480 | x2.94e5 |
| 0.80 | x12,350 | x63,180 | x2.46e5 | x7.83e5 |
| 0.90 | x24,590 | x1.30e5 | x5.21e5 | x1.71e6 |

Two cells carry the argument. **`e = 0.25, f = 0.5` returns x0.0953**, nine and a half cents on
the dollar, the underwater case. **At `f = 0.8`, `e = 0.4` grows 28.83%/yr to x1,328 and
`e = 0.9` grows 65.76%/yr to x1.71e6** — roughly twice the annual rate for **1,284x** the mass.
That ratio is the compound-interest intuition the **mass interest** name exists to carry.
The chain-optimal slug ratio `k` runs 4.53 to 9.52 across the table and is interior to the
search box everywhere.

**Supersedes**: the existing growth paragraph's ADR 0009 claims are rewritten in the same edit.
The perijove burn no longer buys the two-wave split (real orbits give the Lambert pair a free
encounter time; 8 of 11 cycles pay under 1 m/s, chain mean 0.179 km/s), and "the chamber recovers
80\% of the ideal thrust" was attached to a 1.7-1.8 yr doubling that is really the `e = 0.6` row
(`e = 0.8` doubles in 1.45 yr).

**Jupiter-cycle nozzle scaling** (new paragraph in `sec:minimum_nozzle`, pointed to from Mass
Interest):
`sec:minimum_nozzle`'s "hundreds of tonnes of payload, better still more than a thousand"
amortization floor was drawn for the **near-Sun** pulse and does not bind the Jupiter-only
outbound leg. At `k = 8.53` the arriving kilogram vaporises 8.53 kg of slug, so the reduced
mass is 0.895 kg and a 75 km/s closure carries **2.52 GJ**, against **477 GJ** for 2.5 kg at
618 km/s. A factor of **189**. On the section's own rule that coil mass scales with contained
energy, and the Mini-Mag anchor of ~200 t for 340 GJ, that is **~1.5 t of coils** against
~281 t. The nozzle is then 14.8% of a 10 t craft, **4.9% of a 30 t craft**, 1.5% of a 100 t
one, so the seed vehicle is Starship-class rather than thousand-tonne-class. This is what makes
the **mass interest** fund something buildable.
Ionization check, at AP-Physics register and verifiable in one line: specific kinetic energy
`½v²` spread over carbon atoms gives ~**4 eV/atom at 8 km/s** (below carbon's 11.26 eV first
ionization, matching the paper's "weakly ionized" low-orbit gas) and ~**350 eV/atom at
75 km/s**, about 31x over it. The outbound leg is therefore firmly on the ionized side of the
paper's own dividing line, so a magnetic nozzle is legitimate there.
_Provenance_: derived in the 2026-08-20 grill session, not in the companion repo. It is one
division against a cited anchor (`ewig2003minimag`, `lenard2007minimag`), so it needs no new
code, but it is a **linear extrapolation** and the paragraph must say so.
_Avoid_: quoting the 1.5 t without the linear-scaling caveat; letting `sec:minimum_nozzle`'s
thousand-tonne sentence stand unqualified once this paragraph exists; reusing the *lighter
impactor* radiative caveat here (this pulse is lighter by **speed**, not by impactor mass, so
its plasma is cooler and less radiative, not more).

**Overtake leg vs head-on leg** (`sec:jupiter_only_growth`; first decided 2026-08-20 grill,
**verdict reversed later the same day** after the companion two-leg sweep was regenerated):
The current preferred overtake candidate is the **water- or argon-injected pusher plate**.
The historical comparisons below use unaugmented plates and magnetic nozzles.
Superseded content: the earlier version of this entry
argued the plate wins on *payload delivered per kilogram launched off Earth* (plate 1.000 vs
nozzle 0.700) and turned on the claim that a plate simply *is* a no-slug nozzle. Both are
retired. The launched-mass metric charges the nozzle for its slug and never charges the plate
architecture for its own ground launch, and it omits the per-PuffSat side where the nozzle wins.
The `k = 0` identity is arithmetic only (see below).

**The geometry still stands, and is why leg 2 has no choice.** The two legs face opposite ways.
- **Earth boost (leg 1)**: an **overtake**. The returning PuffSat catches the craft from behind
  and pushes it from rest into the parking orbit. The arrival's momentum already points where the
  craft is going, so a plate only has to reverse it. Ideal impulse `1 + sqrt(1+k)` times the
  arriving momentum.
- **Jupiter departure (leg 2)**: **head-on**. The arrival's momentum points backward, so a plate
  would *brake* the craft. Ideal impulse `sqrt(1+k) - 1`, which is zero at `k = 0`. Vaporizing a
  slug is the only mechanism there, not an optimization of one.

**The `k = 0` identity is formal, not physical.** As `k -> 0` the nozzle's parked-mass term goes
to the plate's with `e1` in the role of `f`. But a magnetic nozzle steers a **conductor**, and a
vanishing slug dissipates nothing in the merge, so there is no plasma to grip. `k = 0` sits
*below* the plume ignition window. The two are genuinely different devices. Do not write "a
pusher plate is what a magnetic nozzle becomes when it carries no slug" as a physical claim.

**Magnetic-nozzle constraints on `k`, in the order they bind:**
1. **Plume ignition window** (two-sided). Only the dissipated share `k/(1+k)` of the arrival's
   kinetic energy heats the blob, spread over `1+k` kg, so `eps_th = w^2 k / (2(1+k)^2)`. That
   peaks at `k = 1` and falls on **both** sides, giving a closed interval, not a ceiling. Too
   little slug dissipates nothing; too much spreads a fixed energy too thin.
2. **Evaluated at the coldest instant of the burn.** The push runs the craft 0 -> 10.95 km/s, so
   `w` *falls* through the burn as the craft catches up. The last pulse is the coldest and sets
   the ceiling.
3. **Fleet-wide intersection.** One nozzle loading flies all eleven cycles, so the admissible set
   is the intersection over cycles, and the slowest cycle wins.

**2S vs 3S cadence** (regenerated 2026-08-20, 10-day split; the ADR 0013 default is 20 days and
gives ~1.7 km/s higher, so always pass `split_days=10`):

| cadence | cycles | growth-wave `v_b` | departure burn | cold end | `k1` ceiling | plate ratio at `f=0.8` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 2 synodic | 7 | 61.83-65.13 (mean 63.02) | 6.84-7.17 | 50.88-54.18 | 13.26-15.32 | 8.21-8.69 |
| 3 synodic | 4 | 56.53-57.43 (mean 57.17) | 5.32-5.54 | 45.58-46.48 | **10.21**-10.70 | 7.43-7.56 |

Both follow from one cause: squeezing Earth -> Jupiter -> Earth into two synodic periods forces a
more energetic transfer, which costs more to depart on *and* comes home faster. The 3S cycles are
the cheap-to-leave, slow-to-return ones, and they cap the fleet at `k1 = 10.21` where the best 2S
cycle alone would allow 15.32.

**Growth wave vs departure wave** (`sec:jupiter_only_growth`, `sec:split_tail`; named in the
2026-09-02 grill):
The Jupiter-only chain's departing batch splits **at Jupiter** into two waves that reach Earth one
parking-orbit period apart. The **growth wave** arrives first and pushes the newly lofted payload
from rest into the parking orbit (leg 1, the overtake, recovery `e1`). The **departure wave**
arrives one parking orbit later and is fed to the magnetic nozzle to throw that payload back to
Jupiter (leg 2, head-on, recovery `e2`). The gap between them **is** the parking-orbit period.
Pulling the growth wave that far ahead of the departure wave costs the **separation burn**.
_Avoid_: calling this a "two-wave split" or "split push" in prose. **Two-wave departure**
(`sec:split_push`) is a different maneuver in a different cycle, the Jovian dive's *Earth*
departure flown as two pulses ~5 days apart. Also avoid the companion's name **nozzle wave** for
the second one: the wave names identify their mission roles independently of the
chosen propulsion hardware. `tab:two_leg_growth` is the two-magnetic-nozzle reference
calculation and sweeps `e1` and `e2` separately.

**Interception altitude (by stream)** (decided 2026-09-16 grill):
The altitude floor of an Earth-side push, set per arriving stream rather than per customer.
Every Jupiter-return Earth encounter flies above the 200 km of the 11 km/s streams: the
**growth wave** (inbound, overtake, plate) at **400 km** every time, and the **departure wave**
(outbound, head-on, nozzle) at **600 km** every time, reached by a periapsis raise at apoapsis.
The LEO and 200 Mile High Club streams (both modeled at 11 km/s) stay at 200 km. Data-center
deliveries inherit the chain's altitudes because their cargo rides the same growth push. The
lifting stage reaches the growth push by a **Vertical lob**.

**Solar-dive charge pusher (the lead growth cycle)** (decided 2026-10-16 grill; companion ADR 0072,
impact sim ADRs 0060-0063):
The paper's headline growth cycle. It runs on the three-synodic Earth -> Jupiter -> Sun -> Earth
closure (`sec:three_synodic`). Returning Kapton sheets strike polyethylene charges held off a flat
push plate at Earth, and the departure's graphite disks thread a hole in a bowl (ADR 0073, below). At the solar periapsis, graphite disks strike charges in a δ/D 0.5 paraboloid.
**No chamber and no nozzle (thermal or magnetic) flies anywhere in the loop.** The chamber and
magnetic-nozzle sections stay in the paper as the **backup departure**, not the headline.
_Avoid_: calling it "the Jovian dive cycle" without qualification. That name belongs to the
magnetic-nozzle version (5-day two-wave departure, methalox re-aim, impactors flying their own
Earth departure), which is now history.

**Two Earth plates, one spring** (decided 2026-10-19; aim ADR 0073 and 0076, sim ADR-0064
amendment, ADR-0065 and ADR-0068): both fly up in each launch unit and ride **one nitrogen gas
spring as one ~63 t assembly** (Seth). The push sets the mass; the departure uses 4.2-4.9 m of the
8 m stroke. Nothing is left in the parking orbit; the assembly is steered into Jupiter.
- **Push plate**: flat, **9.5 m radius (19 m across)**, sandwich floor ~0.3 m, 2 m skirt hung on
  the craft's frame (not the plate's rim). Two springs (push plate left in orbit) are a priced
  sensitivity, within $1; its Moon-flown disposal nudge is 0-15 m/s (aim ADR 0076).
- **Bowl**: a δ/D 0.5 paraboloid with a ~1 m hole and a 1 t collar. Its charge sits on the axis at
  **1.5 F** at 9.86 R_sun, not at the focus. The **departure disk** that threads the hole is graphite,
  **15.6 kg, 0.8 m across, ~14 mm thick**, k 12.43, 2.02 MN s a pulse (aim c559cc7's headline).
  _Avoid_: "about 1 kg" (that is the Sun disk) and "9 kg" (the sim's old k = 20 case).
  The bowl's 12-19 t point-blast floor never binds against the shared 63 t. Its law is x1.6-1.9 the flat plate's Isp. At 4 R_sun
  (117 deg) the charge sits at **2.5 F**, costing 8-10% of `hole_ve` (sim Result 16).
_Avoid_: "9.5 m across" for the plate (9.5 m is its radius).
_Avoid_: "canted plate" for anything flown; it is retired. "The flat plate" alone is ambiguous;
say push plate.

**What each returning wave carries** (settled 2026-12-22): ships are dedicated by role (`balance()` in
the companion's `solar_dive_growth.py`). At 9.86 R_sun ~74% are **push-wave ships**, each returning
268 t of **Kapton sheets** ten days early at 87 km/s. The rest are **departure-wave ships**, each
returning 387 t at 60 km/s: all **graphite disks** while the fleet grows, ~30% disks and the rest
Kapton sheets for L1 deliveries once it runs level. One departure spends ~30 t, ~1900 disks.
**Departure disks cost $20/kg** (Seth, 2026-12-22; bulk molded graphite, a hypothesis), which makes
the headline **$96, $130 / $157** at 9.86 R_sun and $74, $86 / $89 at 4 R_sun. The companion still
prices them as $3/kg sheet ($156.1 dear), so its printout is $0.5 under the paper's.
(Masses are the adopted headline's, x1.2 charge; the older 267 / 384 t and 7.1 t of Sun-wave disks,
now 6.7 t, are the matched-charge design's.)
_Avoid_: "384 t of Kapton sheets", "the departure wave's sheets". "Graphite disks" alone is
ambiguous in a cost line; say Sun-wave disks or departure disks.

**Visible sign** (decided 2026-10-19; S38): the departure hyperbola's mirror orientation whose
stream arrives outside Earth's 66.1 deg occultation cone at the 600 km periapsis. It meets the
stream at 129.9 deg / 84.0 km/s at 9.86 R_sun (117.0 / 107.9 at 4 R_sun). The ~89 deg sign first
flown put periapsis behind Earth. The angle costs x0.73-1.07 on the bowl; the plate change gains
x1.6-1.9.

**One cadence** (decided 2026-10-19, Seth: "consistent numbers"): the growth push (inbound) and
the L1 delivery both fly **2 Hz at 1 g** (7.35 MN s) from the **2.43 km/s lob**, whose booster
brakes on the way down (entry burn) and lofts 1/1.48 as much ($39.4/kg lofted). The departure
(outbound) flies **1 Hz at 0.25 g** (~32 min, 0.46 km/s finite-burn loss), slow so that each
impactor can be aimed through the hole. 0.5 g is a one-line lever (-$3 dear), not the design.
_Avoid_: any 4 Hz or 1 Hz / 14.7 MN s push figure as the flown design; they survive only as the
history rows of `tab:charge_pusher_plume`.

**Return (return excess)** (2026-10-19): the climb-out speed the Sun boost leaves the ship with,
`X^2 ≈ 2 v_p Δv`. Paper prose says "a 60 km/s return", never "X 60". The headline is the cheapest
return at each depth: **60 km/s at 9.86 R_sun** (3.80x, 1.70 yr, $118 dear) and **90 km/s at
4 R_sun** (5.71x, 1.30 yr, $88 on carbon fabric sheets). Both from aim `db158ed` (ADR 0074) with
the 25 g delivery plate. **Superseded 2026-10-19** by the consolidated ledger: **3.36x, 1.87 yr,
$94 steady, $124 / $146 at 9.86 R_sun, 60 km/s** and **4.99x, 1.41 yr, $74, $84 / $87 at
4 R_sun, 90 km/s, on Kapton** (Seth). These are the paper's rerun of aim `efe6121` (ADR 0076)
with sim Results 16-18 applied (Kapton to 140 km/s, nitrogen bags with bladder, 2.5 F bowl below
122 deg); the override script is in `docs/consolidation_asks_for_aim_repo.md` (S47). At 9.86 R_sun the 75 km/s return
is $1 cheaper ($145), a tie; the headline keeps 60. At 4 R_sun the 110 km/s return grows more
(5.35x) but needs carbon (159 km/s stream), $90. X is the return's **hyperbolic excess speed
relative to the Sun**, not the stream's speed at Earth (75.5 km/s for a 60 km/s return); the paper
defines it in `sec:charge_pusher_cycle`. Faster returns lose because the boost grows as `X^2` and is paid
in disks and Sun charge that would otherwise come home as sheets. The aim repo's 90 / 150 km/s
closures are the comparison rows of `tab:charge_pusher_fast`.
**Growth stream vs departure stream**: the growth wave crosses 400 km faster than the departure
wave crosses 600 km, because its ships come home ten days early: 99 vs 76 km/s at 9.86 R_sun,
60; 137 vs 103 at 4 R_sun, 90. Sheet survival depends on the growth stream. **Kapton holds through 137 km/s** on a sheet as wide
as the plate (sim Result 18: computed plume, effective u 8.0 at 99 km/s and 9.2-11.2 at
115-137), on a maraging-300 face. Result 15's "no window at 137" assumed u = 8 on the narrow
8 m sheet and is retired. At 208 km/s Kapton holds on maraging only, thinly; the ledger flies
**carbon fabric** above **140 km/s**. The both-policies columns of `tab:charge_pusher_depth` are
gone (Seth, 2026-10-19: "Kapton is fine").

**Floor-wide sheet** (decided 2026-10-19; sim ADR-0068/0069): the Kapton sheet is as wide as the
push plate (9.5 m radius), ~70 um at 9.86 R_sun (28 kg a pulse), held to a few percent, erring
wide. A narrower sheet focuses its own rebound onto the axis (u 5.4, Kapton fails) and leaves
~38% of each kick ringing in the plate's bending. _Avoid_: the ~100 um / 142 g/m^2 / 8 m sheet as
the flown design.

**Carbon veil** (2026-10-19; sim Result 18): the light fallback if the plume runs hotter. A
2-12 g/m^2 carbon veil held off the Kapton by a scrim (MLI-style); the gap makes it work. Not
priced. Bonded coats and foams do not help.

**Half-fill web** (decided 2026-11-18; sim Result 25, ADR-0076; S64): a Kapton growth sheet
laser-perforated to fill f = 0.5 (fill = share of area left) at the film's mean areal density, so
strands are 2x thick and the face's rise is 0.54-0.61x the film's. Pushes 0.994x the film.
Priced as plain film (Seth). Flies above 140 km/s only where the push's k is held to ~8.2 (the
4 R_sun X110 row); the first guard on the unconverged 1 deg axis, ahead of carbon fabric and the
veil. _Avoid_: "grid" or "net" (a knotted crossing doubles the thickness); fills of 0.3 and below
(strands under-stopped at k f, 6-16% of the push lost in the inviscid gas).

**Carbon fabric sheet** (decided 2026-10-19; sim Result 15, ADR-0066 proposed): the growth
impactor above 140 km/s where the push's k is too high for the half-fill web (k 17, 26), and the heavy fallback wherever Kapton flies ($164 / $98 dear). A dry (resin-free) woven carbon fabric, 0.06-0.23
kg/m^2, flown flat like the Kapton sheet, triaxial or stitched so it does not trellis. Priced at
**$100/kg of body** (Seth's choice; our hypothesis between bulk tow ~$34/kg and retail spread-tow
fabric ~$165/kg; no citable bulk-fabric price). _Avoid_: "graphite sheet" or "graphite film" for
it (a film is brittle; the sim's runs use graphite properties, but the flown form is fabric); a
compact carbon impactor (point blast, 35-49 t plate, ~1/5 of the impulse lost).

**Delivery plate** (decided 2026-10-19; aim ADR 0074): the L1 delivery's plate and absorber,
sized by `I^2/(2 s M a)` to hold the cargo to **25 g** at the push's end: 51 t at 9.86 R_sun,
46 t at 4 R_sun (not the child's 156 t). Pulses are flat-topped, 24-28 ms, ~7 m/s, against the
server rating's 10 ms half-sine. Headline 25 g, with 10 g ($130 dear) and 50 g ($115) printed
(Seth, 2026-10-19). Superseded the same day by the lossless spring, on which the cap is moot:
the delivery plate is 63.4 t on the spring and the cargo sees 1.21 -> 1.52-1.66 g.

**Lossless spring** (2026-10-19, Seth: 8 m stroke; priced in aim ADR 0076, solved nonlinearly in
sim Result 17): every Earth plate rides a nearly lossless **nitrogen** gas spring
(`sec:pusher_plate_damping`), which fixes plate mass x stroke (507 t m at 2 Hz / 1 g): 63.4 t on
8 m. It loses 0.14-0.37% of the swing a cycle; bags warm 65-74 K; ~5.5 t of fibre, gas and
bladder per plate. Helium is rejected (warms 140-152 K). The **gas column is 18.6 m** at
theta = 2 pi/3: the paper keeps that design and names **theta = pi** (8.3 m column, 1.61x peak,
~2.2 g at push end, +$4 / +$1 dear) as the priced fix (Seth, 2026-10-19: anything under 10 g is
fine for ruggedized cargo). _Avoid_: the absorber-set plate `I^2/(2 s M a)` as a design (4.4 TJ a
push in the 12.2 t plate); **burst and coast for the plate** (its damper would take 0.85 TJ a push
on 63 t, about twice what vaporizes the plate; it stays a chamber-only idea).

**Departure debris rule** (Seth, 2026-10-20; S49): a missed aim on the departure aborts it, and
survival is not the goal. Not leaving **solid debris in Earth orbit** is. Main defense: the
**charge shield**, the ~370 t departure charge stacked outboard between the approach cone and
the bags/frame, drawn from the inside out, so a stray disk craters it and ejecta leave back along
the approach. Backup: a 200-300 m/s **methalox pre-burn** before the first pulse (ship starts
96 m/s short of escape; unpriced in the ledger). The bowl's back face should be thin enough that
a disk punches through and its cloud exits the mouth.
**Snow charge** (candidate, 2026-10-20): the departure charge as water, launched liquid and
frozen to snow in orbit inside thin sealed polyethylene balloons. The balloons hold its shape
and vapor. It is **darkened** (albedo ~0.1), because clean snow lasts ~2 years as debris and dark
snow ~1 day. An emptied balloon (~120 g over 2-3 m^2) is minor: a satellite bumper is ~100x its areal density (Seth). The Sun-wave and push charges stay polyethylene (three-year loop, no cryostat).
_Avoid_: calling the charge shield a Whipple shield. It is a thick block that craters, not a thin
bumper.

**Growth-to-departure gap** (decided 2026-10-19; aim ADR 0074): 10 days. 5 days is ~$2-3 cheaper
dear for 2-3% less growth and is printed as one sentence, not the design (Seth).

**Jupiter-only loop on plates** (2026-10-19; aim ADR 0075): flown, it grows 2.01x per 3.276 yr
and breaks even at $573 dear at 0.25 g (2.59x, $238 at 1 g), against the dive's 3.80x / $118.
The paper-side ballpark (2.49x, $292) was too kind. The 2S windows do grow on plates (1.2-1.8x
each) and the mixed chain beats 3S-only. _Avoid_: "the two-synodic lock does not grow on plates"
(retired). Its bowl at 160-180 deg and push at 54-65 km/s still rest on S42.
_Avoid_: calling ~100 km/s "the Earth wave" without saying which stream.

**Superseded 2026-10-19 — The Earth plate is flat on purpose** (2026-10-16 grill):
One flat plate takes both the push and the canted departure. A paraboloid would grow faster.
On the overtake push at k = 10, the sim's paraboloid keeps 74% of the ideal momentum against the
flat skirted plate's 61% (mass ratio 1.42 against 1.48 for 11 km/s; `overtake_pusher_handoff.md`).
A paraboloid with a hole that the impactors pass through, opened for the departure wave, could
fly both legs. That version has not been simulated. The paper says the flat plate does well
enough that this optimization is not needed at first. Quote the push-leg number, and say the
departure-leg gain is unsimulated rather than estimating it.

**"No new kind of nozzle"** (decided 2026-10-16 grill): the wording for what the lead cycle spares
the program. No pulsed chamber and no magnetic nozzle fly in it. It does keep one ordinary engine:
a flown methalox stage that turns the 10-day orbit at apoapsis, from the push axis to the
departure's thrust axis. That burn is 0.33 km/s at 9.86 R_sun (0.31 at 4), about 9% of the
stack, on the visible sign (ADR 0073; 0.237 / 0.211 and 6% on the retired occulted sign). Its engine and tanks are uncharged in ADR 0072 (asked as S27).
_Avoid_: "no nozzles", "no engines". Both are false, and a reader can check them against the ledger.
_Why the growth wave flies high_: drag heating goes as `v^3`. At 57 km/s an inbound half-pass to a
200 km periapsis deposits 290 kJ/m^2 on the bumper (peak 26 kW/m^2), equal to the 4 Hz plume dose
of `tab:jovian_plume_cadence` (302); 30 kJ/m^2 at 300 km; **4.9 kJ/m^2 at 400 km**. The ring's
bare 0.2 mm Kevlar spokes, broadside to the flow, settle within seconds at
`(q/(pi eps sigma))^(1/4)`: 644-651 K at 200 km, past aramid's ~523 K strength limit and near its
698 K decomposition (`sec:fiber_selection`); 349-388 K at 300 km; at 400 km 316-328 K, 348-372 K
under 3x density and **419-464 K under 10x** (57-68 km/s), so 400 km needs no storm-day raise.
Aim is not the reason: air-drag lag (445 mm at 200 km, 53 mm at 300, 9.3 mm at 400, crossing the
plume's 7.8 mm near 400 km) lies along the approach line like the plume's, and the part accrued in
the last second is 0.036 mm at 400 km. An 11 km/s stream peaks under 200 W/m^2 at 200 km.
_Why the departure wave flies high_: drag on a tethered rod-guidance package acts as an axial push,
which `sec:tethered_rod_packages` caps at tension/15 = 7.3 mN. At 200 km and 57 km/s a package of
0.01-0.04 m^2 frontal area takes 9-36 mN, so a line slackens and the rod tips. The same air heats
the rod's Kevlar lines as it heats the spokes.
_Why 600 km and not lower_ (Seth, 2026-09-16: minimize drift on the precision leg). Priced with
`low_departure` (air-relative 57.4 / 65.1 / 68.0 km/s, density x1 / x3 / x10, package
0.02-0.04 m^2, 5% cross-line drag share):
- 300 km: lines 521-537 K and slack exceeded at x3; fails at x10.
- 350 km: holds through x3; fails at x10 (lines 554-571 K, packages to 17.6 mN).
- 400 km: holds at x10 (lines <= 464 K, packages <= 6.9 mN, 6% under the limit at 0.04 m^2) and
  saves **51-52 m/s** against 600 km in a finite-burn integration with ship drag
  (`save_400_vs_600`: 5502-5515 against 5554-5566 m/s at 380 s or 976 s alike; instant-burn
  53 m/s), about 1.2% of departure PuffSats. Declined.
- 450 km: saves ~0.9% of departure PuffSats; caps package area at 0.14 m^2 in a storm.
- 600 km: uncorrected cross-line drift over the last 9 s is <= 0.2 mm even at x10 (4.7 mm at
  400 km, 12 mm at 350 km); package area may reach 1.5 m^2; storm drag takes ~4% of the
  assembly's steering. No storm-day retarget of the precision leg.
- 68 km/s is the closing speed on the ship; the air sees the rod's Earth-frame speed, 57 km/s on
  the 3S returns and up to 65 km/s in the 2S family.
_Costs_: the growth push at 400 km needs 10.785 km/s for the same 20-day orbit (10.950 at 200,
10.867 at 300), **165 m/s less** than at 200 km. Raising periapsis 400 -> 600 km at the 613,000 km
apoapsis (118 m/s there) takes **1.73 m/s**, carried. The departure burn at 600 km needs
107-110 m/s more than at 200 km (instant-burn), about 2.5% more departure-wave PuffSats at
~1000 s, plus the finite-burn loss of **Port capture** (+27 m/s at 320 s, 2 Hz). The companion owes
the compounded net as **S9** (`docs/deferred_to_companion_repos.md`). The lifting stage pays for
the extra height; the chain calculation excludes it.
_Superseded the same day_: growth wave at 300 km, raised toward 350 km on forecast storms (a late
retarget of 19-58 cm/s per 50 km, 14.5 N.s for a 50 kg ring two days out); departure briefly set
at 400 km.
Density multiples (3x active Sun, up to ~10x storm) are sensitivity cases, as in
`tab:remnant_drag`, not a forecast. Reproduce with `todos/data_center_interception_altitude.py`.
_Avoid_: calling plume or air-drag lag a "deflection" (it is a delay along the approach line);
quoting "the 200 km interception altitude" for a Jupiter-return encounter; justifying the higher
growth-wave altitude by aim; "inbound leg" / "outbound leg" without the wave name, since both waves
arrive inbound from Jupiter (Seth's usage: inbound = growth wave, outbound = departure wave).
_Open_: how the companion's 200 km chain numbers are carried until S9 lands; tethered-package
frontal area.

**Vertical lob** (named 2026-09-16 grill):
The lifting stage's straight-up flight that leaves the growth-push craft at its push altitude with
~0.75 km/s of upward speed and no horizontal speed beyond Earth's rotation, so the 240 s push sags
through a ~30 km band and the apex is the push altitude plus ~30 km. Flown **booster-only**: a
Starship upper stage carrying a heavy craft has thrust-to-weight near 1 and cannot climb vertically.
_Sized_ (`todos/vertical_lob_lift.py`; booster 3300 t propellant from the paper's 4500 t stack less
the ship's 1200 t, 33 Raptors at 2.26 MN = 74.4 MN from `sec:200_mile_high`, dry mass 200-300 t
unsourced, 4 g cap): for a **400 km push** (430 km apex) the booster lofts **1250-1430 t** braking
and **1440-1550 t** without braking at 380 s, **1070-1250 / 1270-1380 t** at 350 s, liftoff
4670-5050 t, payload 23-31% of liftoff. Burnout near 124-134 km at 2.3 km/s after 145-165 s.
Gravity loss is **1.4-1.6 km/s**, the dominant loss; air drag ~10 m/s. A 300 km push lofts
1400-1810 t.
_No boostback_: the lob keeps no downrange speed, so the booster falls back near the pad. Earth's
rotation drifts it ~23 km west from a 430 km apex (~75 m/s of trim), ~3 km from 120 km.
_Entry is not small in speed, only in mass_: falling from 430 km the stage reaches 60 km at
2.6 km/s, and a vertical entry peaks near **21 g whatever its ballistic coefficient** (Allen-Eggers;
16 g from 330 km; 6 g from 120 km). Braking right after separation so it re-enters at 1.5 km/s
takes 1.33-1.38 km/s (apex ~179 km, peak ~9 g, ~6 km westward drift); with the 0.3 km/s landing
burn that is 1.63-1.68 km/s, but on an empty
200-300 t booster it is only 114-185 t of propellant, 3-6% of the load, and costs 8-16% of
payload (without it the booster lofts 9-19% more). Landing burn alone: 17-27 t.
_Avoid_: "boostback" for this flight; assuming the Starship upper stage helps a vertical lob;
quoting the 150 t LEO payload for it.

**Release** (growth wave on the three-synodic return; named in the 2026-09-13 grill):
The moment a growth-wave PuffSat leaves the craft that carried it in from Jupiter, spin-up and
spacing burn included. The carrying craft heats the fill until then, so every unit leaves liquid.
Release is at 1.3 AU, which the four flown 3S returns cross 15.6-16.5 d before Earth. Those
returns fall in nearly radially (36 km/s sunward, 12.6 km/s against Earth's motion, perihelion
0.07-0.10 AU), so a Hohmann picture is wrong twice: it would coast 61 d from 1.3 AU and arrive
square to the Sun-line. Spreading a 240 s push (0 -> 10.95 km/s) needs +/-108.5 s of stream time,
not +/-120 s, because the craft runs 1,314 km downstream during the push. That is a 4.3-4.4 m/s
release burn for the outermost units aimed for zero added miss (4.8-5.0 m/s straight along the
velocity leaves a 3,200 km miss). **The carrying craft pays it** (decided 2026-09-13), by ejecting
units in matched forward/back pairs or by burning between releases. Carrier delta-v under ~20 m/s
counts as free, so the PuffSat guidance tank (123-211 N.s, which a 100 kg ring would overrun)
never sees it. **With the burn free, the temperature floor sets 1.3 AU.** The fill is plain water
under a bumper pattern centered on 302 K at 1 AU (see **Glycol fill**). Released at 295 K, a 9 kg
bag bottoms out at 278 K near 1.18 AU, inside the charge's 273-300 K band, and arrives at 292 K,
where water's 2.2 kPa (NIST WebBook, 2.18 kPa at 292 K) loads a 12 um film to 12 MPa (9 kg bag),
14 MPa (25 kg, arriving 290 K at 1.9 kPa) and 26 MPa (100 kg), 9-19x under its strength. Relaxation time constants are 4.4 d (9 kg) and 6.2 d (25 kg). Patterns from 294 to
310 K at 1 AU keep a 9 kg bag released at 295 K inside the band, so the bumper's alpha/eps may
drift -10%/+11% about the 302 K center (a 25 kg body, about +/-14%). **Bumpers ride stowed inside
the carrying craft and deploy at release** (decided 2026-09-13), so the Jupiter-belt dose never
reaches the thermostat and each pattern starts the 16-day coast fresh. Releasing farther out
runs the coast colder: on the glycol 280 K pattern, 1.5 AU (2.5 m/s) bottomed at 245 K and 1.7 AU
(1.7 m/s) at 231 K. The burn scales roughly as 1/coast (6.6 m/s from 1.2 AU).
After the last release the carrying craft diverts off the stream's Earth course. From 1.3 AU, 7.1 m/s
moves its arrival 10,000 km sideways, against a 6,600 km atmosphere-grazing impact parameter at
56 km/s; 50,000 km costs 35 m/s. Carrier delta-v under ~20 m/s is treated as negligible, so the
craft's fate is a minor detail (decided 2026-09-13). The craft keeps the stream's heliocentric orbit,
since a 10,000 km pass bends it only 1.4 deg (perihelion 0.06-0.11 AU, aphelion 4.2-7.6 AU), which
takes it far from Earth.
The stream arrives 40-42 deg off the plane perpendicular to the Sun-line, so the worst thermal-to-
impact re-point is ~40 deg, and only the hub bag needs the thermal attitude at all (see
**Centrifugal stirring geometry**). **The growth-wave ring flies without a hub bag** (decided
2026-09-13), so the carrying craft spins it up in the impact attitude and nothing re-points. With
the Sun 44-50 deg off the spin axis, each ring bag's sunward cap takes a steady 0.71 of normal-
incidence flux, its antisunward cap none, and its inner, outer, leading and trailing faces 0.225
each. The gradient lies along the spin axis, across the outward field, so the bag stays a
side-heated cavity. **The ring arrives as a donut, and the gasification cloud is shaped to fill
the center as well as it can** (decided 2026-09-13). No particular shaping is claimed. An
inward-biased charge was discussed and set aside for the concept paper: the cloud also mixes with
the water or argon the plate injects (**Water- or argon-injected pusher plate**), so modeling the fill is a coupled
problem that waits on expert input rather than an impact-simulation ask. This replaces the
hub-bag argument of `sec:tethered_ring` for this ring; f and capture fraction remain single-cloud. Reproduce with `todos/jupiter_3s_release_geometry.py`.
_Avoid_: "deploy"/"deployment" for this event, which already names the carrier perigee drop of
**Perigee arming**; quoting a 90 deg turn at Earth for the Jupiter stream.

**Jupiter co-flyer** (decided 2026-09-30 grill; ADR-0024; paper `sec:jupiter_coflyers`):
One of four ~50 kg coasting craft released with **each** Jupiter-return wave (growth and departure)
that fly with it from release to Earth. Three sit on a 500 km ring around the track, one outward
from Earth and two out of the orbit plane, never Earth-ward (a symmetric triangle puts a vertex
250 km Earth-ward, ~150 km altitude on the growth wave's 400 km pass; focusing at 56 km/s is under
2%, so offset maps ~1:1 to altitude). The fourth flies outward at the trailing quarter point as the
spare and adds the along-track axis. ~0.7 m/s each to reach station. They never divert, carry
GNSS below twice-MEO as differential reference stations, and end as heliocentric debris. Tracked by
delta-DOR (1.9 nrad per fix, `dsn810005_210c_ddor`: 151 m at release, 37 m at 4 d, 9 m at 1 d) plus
two-way Doppler and range (0.1 mm/s, 3 m, `leonard2024orex_od`). They plan and broadcast (GNSS
ground-segment model): orbit, slots, satellite gaps, predicted Doppler, wake schedule.
The departure wave's release point is assumed to match the growth wave's (~1.3 AU, ~16 d).
_Avoid_: calling them "the co-flyer" unqualified (the LEO co-flyer is the launch rocket); an
Earth-ward vertex; atomic clocks on co-flyers or PuffSats.

**Co-flyer ranging broadcast** (decided 2026-09-30 grill):
The co-flyers' synchronized one-way radio signal, from which each PuffSat's receive-only GNSS-class
receiver fixes its own cross-track position by arrival-time differences (its clock cancels, so a
crystal suffices). Co-flyers hold quartz USOs in step by dual one-way ranging among themselves
(`kim2009grace_kbr`, `enzer2013grail_uso`). With the chosen layout the fix at the stream's end
(L = 6,750 km, R = 500 km) is **16.6 sigma_range radial, 9.6 out of plane** (not the symmetric
`L/(R sqrt 1.5)` = 11.1), so 20 m radial needs ~1.2 m ranging, a requirement; carrier phase reaches
cm. Along-track ~290 sigma_range, ~350 m = 6 ms of arrival time. Reproduce with
`todos/coflyer_geometry.py`.
_Avoid_: optical for this link (the PuffSats span nearly half the sky from mid-stream).

**Beacon PuffSat** (decided 2026-09-30 grill):
One of 1-3 small rigid units at the head of each wave carrying GNSS and a transmitter. From
~40,000 km in it broadcasts its position so the target sees the formation's true place, then passes
the target unused. The signal version of the sacrificial lead PuffSat.
_Avoid_: treating the beacon share of each wave as free; the growth budget must carry it.

**Cancelling burn** (decided 2026-09-30 grill; paper `sec:tethered_rod_packages`):
A package-thruster pulse timed to null the rod's swing: the second half of a split steering pulse
fired **half** a swing period after the first (posicast, `smith1957posicast`), or a balanced burst
against the packages' swing velocity at equilibrium. The rod needs its swing predicted, not zero;
the filter dead-reckons it from the three packages' carrier phase on a line model whose accuracy is
a requirement. Passive backup: viscoelastic links in series with the lines at the rod ends (not
polymer on the rod or boxes, which damps only their own ringing). Safe because the assembly is a
major-axis spinner (16.0 vs 9.0 kg m^2; `bracewell1958rotation`).
_Avoid_: unbalanced bursts that also move the centre of mass; "a full swing period later" (that
reinforces the swing).

**Ring centre-of-mass aiming** (decided 2026-09-30 grill):
The growth-wave ring's swing is internal motion and cannot move its centre of mass, which is the
gas cloud's centroid and the plate's aim point. Swing is a footprint-shape requirement against the
plate's ~2 m tolerance. The spheres' water damps it (a ring is a major-axis spinner, 2:1), provided
each sphere has ullage or baffles (`alfriend1974ring_damper`).
_Avoid_: treating ring swing as a navigation error; a brim-full sphere as a damper.

**Glycol fill** (priced and set aside, 2026-09-13 grill):
Not flown while the charge keeps the **Sensitizer-set thermal band**. A ~302 K pattern holds the whole
coast from 1.3 AU at 278-292 K, so water never freezes, and glycol would add only carbon (~19% of
fill mass), a fuel beside an oxidizer-rich charge, and 5-33x water's viscosity. It returns if the
charge proves cold-tolerant. As priced:
50 wt% ethylene glycol in water surrounding the gasifying charge, in place of plain water. Freezes
near 238 K (MEGlobal guide Fig. 2, after Cordray et al. 1996), against 245.6 K equilibrium at
1.3 AU for a pattern tuned to 280 K at 1 AU. Vapor pressure 0.76 kPa at 280 K, 40% of the paper's
1.9 kPa water anchor, so a 12 um film carries it at 4-9 MPa. Viscosity is 5x water's at 280 K and
33x at 246 K, but a bag spinning at 1 rad/s stays rotation-dominated (Ekman 4e-5 to 2e-4): the
columnar onset margin rises 5-7x and the thermal-wind speed, which carries no viscosity, runs
1.8-2.5x water's on glycol's larger expansion. Scaling estimates, not a solved flow. Frozen fill
cannot thaw by 1.3 AU on the 280 K pattern (fully liquid only at 1.04-1.10 AU), which is why the
carrying craft heats it until **Release**. Reproduce with `todos/glycol_fill_thermal.py`.
Open: the charge's own temperature band, and the carbon glycol adds to the plume (~19% of fill mass).
_Avoid_: "50/50" without "by weight" (50 vol% is about 53 wt% and freezes several kelvin lower);
"antifreeze" in paper prose.

**The split gap is 10 days in this chain, 20 in the wider architecture** (settled 2026-09-02 after
the paper was migrated to 20 days and reverted):
`two_wave_growth.DEFAULT_SPLIT_DAYS` is **10** per companion ADR 0013, and the paper carries 10.
`astro_constants.PUFFSAT_CYCLE_ORBIT_PERIOD` is **20 days**, and `sep_split_correction` defaults
to 20. Both are real; they belong to different cycles. 10 and 20 days are within 0.7% on doubling
(1.737 vs 1.749 yr), because a longer parking orbit buys a cheaper apoapsis re-aim and pays for it
with a larger separation burn.
_Avoid_: moving the paper to 20 days. It looks like a three-number edit and is not. The split gap
only reshapes the **growth wave**, so at 20 days its collision speeds rise (2S 61.83-65.13 ->
63.56-66.77; 3S 56.53-57.43 -> 58.44-59.29), the coldest growth push goes 45.58 -> 47.49 km/s, and
that cold end is the design point for the **entire plume and bag thermal chapter** in 11 places
(liner load, radiative share, `tab:axial_bag`, ionization history, field leak, `eta_chem`, the
shocked-layer 1040 MJ/kg, and two appendix tables). A hotter pulse ignites more easily but
radiates as `T^4`, so the thermal margins move the *wrong* way. Departure-wave figures do not move
at all (`v_b` 54.49-63.31, departure burns 5.32-7.17).

**The split tail, and why low thrust cannot buy it** (`sec:split_tail`; landed 2026-09-02 from
companion ADR 0026, re-run at the paper's 10-day gap because the ADR published only 20-day figures):
The separation burn's cost is **bimodal**. Eight cycles buy the head start for under 0.3 m/s; three
pay 398.5, 556.0 and 1011.3 m/s, all three with the growth wave pinned at the 1.056 `R_J` perijove
floor. The residue is an **angle**, not a speed mismatch, so on two of the three no flyby change
helps at all. Worst total correction 1029.8 m/s (2036-09-07), 26% of the wave as methalox.
**Pay the tail, do not dodge it.** A stricter cadence that also refuses 2S when the growth wave
would pay holds every correction under 1.51 m/s and doubles in 1.863 yr against 1.737, so dodging
costs **7.3% of the clock**: it fits 10 cycles into the same 28.39 yr where the flown rule fits 11,
and a cycle is worth ~2.9x.
**The propellant flips which cadence wins**, which is the finding. Never-fall-back is worst on
methalox (2.270 yr, corrections to 5.04 km/s leaving a fifth of the wave) and best on argon
(1.501); charged for its 7.7 MW array it loses the lead again by 20 kg/kW.
**Low thrust cannot buy the tail.** `a = 2 eta P / (m v_e)`, so at eta = 0.5 acceleration is
specific power over exhaust speed: 1 W/kg buys 5.1e-5 m/s^2 at 1 AU. The worst cycle needs
8.02e-5, i.e. **1.57 kW per tonne of wave**, 0.79 MW at the 500 t reference, ~60 flight-class
12.5 kW Hall thrusters. The array fraction is scale-invariant, 2.4% at 15 kg/kW. Net of its own
array argon is worth **1.1%** in doubling, and the departure wave's array is still uncharged.
_Avoid_: saying the split spacing "pushes us to the 3S cycle" -- that is the policy the work
**rejected**, not the finding. Benchmarking the array against small deep-space probes (Psyche,
Dawn): the blocker is **absolute** power, ~0.8 MW built and expended every 2.18 yr, not W/kg.
Quoting ADR 0026's 8.2x shortfall, 1.61 MW, 2089 m/s worst cycle or 3.7% argon gain: those are its
**20-day** run and do not describe the chain the paper flies.

**Fly-and-park** (`sec:jupiter_only_growth`; companion `src/fly_and_park.py`, its
`docs/paper_corrections_fly_and_park_2026-09-07.md`, named in the 2026-09-08 grill):
Flying the Jupiter-only chain's loop **shorter and hotter than its synodic window** and parking
the payload in its bound near-escape cycle orbit for the remainder, so flight plus park is an
exact integer of synodic periods. At the best 3S phase: flight 2.735 S against an exact-3S
cycle's 2.99, park 0.265 S (~104 days), departure burn 6.74 km/s against 5.56, arrival `v_b`
**68.7 km/s against 61.3**. The park is nearly free: stretching the cycle orbit from 20 days to
~100 moves the push target `v_rf` 10.9503 -> ~10.99 km/s, 0.2% on the mass ratio.
**What parks is the payload, not the impactor.** The arriving mass is consumed in the collision
on arrival, so **the mass cannot wait** (companion ADR 0010) still holds unchanged. Fly-and-park
lengthens a coast the architecture already flies; it stores nothing.
_Avoid_: reading it as warehousing returned mass, or as lifting ground mass early into LEO (the
model represents **no ground resupply whatsoever**); saying it shortens the cycle (the padding
exists precisely to hold the clock at an exact integer, and the companion retires that claim by
name); expecting a `(68/61)^2` energy gain (the impulse law is **linear** in closing speed).

**Synodic lock (2S lock, 3S lock)** (named in the 2026-09-08 grill, to keep three senses of
"2S" apart):
The property **fly-and-park** buys: because flight plus park sums to an exact integer of
Earth--Jupiter synodic periods, the cycle **returns to its own departure phase** and repeats with
no steering. A cycle that lands at 2.09 S does not, which is why the chain search could reach one
and never hold it: each drifting cycle hands its successor a worse phase.
This is the **third** distinct sense of "2S/3S" in this document and they do not interchange:
* **Three-synodic closure (3S)**, above, is the *Jovian solar dive*'s bend feasibility. 2S there
  is short 6.84 deg and **does not close** unpowered at any perijove burn.
* **2S vs 3S cadence**, above, is the *Jupiter-only chain*'s return policy. Both are routine;
  the flown 11-cycle chain takes seven 2S returns and four 3S.
* **Synodic lock** is a *padded total*, and the thing being claimed is phase repeatability.
_Avoid_: writing bare "the 2S cycle" anywhere near `sec:jovian_dive_cycle` (a reader taught the
closure sense first will read it as the 6.84 deg bend deficit being solved, which nothing here
does); calling the 2S lock a new trajectory, which it is not (see below).

**2S lock: pinned, and it is the resonance we already had** (2026-09-08 grill, pinned same day
by companion ADR 0031 and asks S5-S8; **in the paper at `sec:synodic_lock`**):
The 2.00 S lock exists, and padding is not what builds it. It sits at departure phase **0.8082**,
flight 1.9497 S, park **0.0503 S (20.06 days)**, `dv` **8.613 km/s**, `v_b` **63.35 km/s**, and
that is `fixed_points()`' own two-synodic resonance to every digit. Its park is the mandatory
coast plus about ninety minutes, so there is no remainder for fly-and-park to pad.
**The park cannot go below the coast.** The push lands at one periapsis and the departure burn
lights at the next, so the park is the 20-day cycle orbit *lengthened*. The first construction
here wanted a 9-day park and that is not a trajectory; asking the question found the companion's
`MINIMUM_PARK` at 0.02 S, 2.5x under the coast it stood for. Charging it cost +3.5% of clock.
**The trade, and it is the reason 2S does not simply win.** Doubling **0.873 yr** against 3S's
**1.189** at Isp 2214 (**1.082** against **1.377** at Isp 1200), bought by giving back launch
window: **26 of 73 phases against 73 of 73**. 2S at the top exhaust speed is still narrower than
3S at Isp 1200's 44 of 73. Present them as **two operating points with the trade stated**, never
as 2S superseding 3S. On methalox nothing pads to 2.00 S; 3S is reachable from 12 of 73 at
3.641 yr.
**The flown chain needs none of this.** All eleven cycles are already exact locks, drift under
1e-4 S. What forces its four 3S fallbacks is ADR 0011's perijove floor (45 of 91 windows over
200 years clear 4,000 km), not phase drift, so the lock retires a problem the architecture did
not have.
_Avoid_: quoting the 0.84 yr / phase-0.781 / 9-day-park construction, which is superseded;
counting "phases offering a lock" off the **usable-phase** fraction, which is a looser test and
is what made an earlier cut of ADR 0015 read 28 of 73 against a 73 of 73 from a different test;
presenting the 2S lock as a new trajectory or as fly-and-park's product.

**Departure phase, sweet phase, usable phase** (companion `src/fly_and_park.py`; the paper must
define all three before using any fly-and-park result):
**Departure phase** is where Earth and Jupiter stand relative to each other when the payload
leaves, as a fraction of the 1.0923 yr synodic period, so phase 0 and 1 are the same geometry.
**Sweet phase** is where reaching Jupiter is cheapest, located at **0.726** rather than assumed;
the cheapest available departure burn runs **4.41 km/s there to 38.49 at the worst phase**, an
8.7x swing. That swing is the *mechanism* behind the integer-synodic clock the paper already
reports but never explains: a stage that cannot afford the dear phases is pinned to the cheap one.
**Usable phase** is one from which some closing cycle actually grows the payload. Reachability
never changes with exhaust speed; usability does.
_Avoid_: treating phase as a calendar date (circular, coplanar, relative epoch); conflating
reachable with usable.

**Departure-burn accounting seam** (companion ADR 0030 and its CONTEXT.md; **unresolved**):
Two models charge the *same* Earth departure burn differently. `jovian_cycle_phasing.py` charges
**methalox** (Isp 380 s, `v_e` = 3.727 km/s); ADR 0009/0012 and `circular_resonance_impulse.py`
drive it with the returning stream through the **head-on nozzle** at `v_e` = 19-22 km/s at
`k` = 3, which is Isp ~1940-2240. The paper already carries both ends at line ~857 as the 4.0 yr
chemical doubling against 3.0 yr for the head-on catch.
**The seam need not be resolved to publish fly-and-park**, because the result is a *sweep across*
it, reported as a continuum in departure Isp. What the exhaust speed moves is growth per cycle
and the launch window, **not the clock**: the 30-yr chain picks ~3.00 S and holds phase under
either accounting, because a 2.09 S cycle has the better instantaneous rate and a worse successor.
**Two thresholds, and they are not the same number.** Fly-and-park clears its own exchange rate
at **Isp 1200 s** (3.13 km/s budget against a +1.04 km/s cost, ~3x headroom, winning at 17 of 30
phases). Continuous departures need **Isp 1900 s**. Both sit under the departure-nozzle ledger's
own 2214 s.
**Methalox is where fly-and-park fails, by about 5%**: 0.99 km/s of budget against the same
+1.04 cost, winning at 1 phase of 11 for a best gain of 1.002. It is not an idea chemistry nearly
supports.
_Avoid_: quoting either model's clock or `v_b` preference as settled; quoting the 1200 s gate for
the launch-window claim or the 1900 s gate for the exchange rate.

**Usable launch window is one contiguous arc** (computed 2026-09-08 in the grill; **owed back to
the companion repo, which publishes the fractions but not the layout**):
The usable phases do not scatter around the circle, they form a **single window** widening about
the sweet phase at every exhaust speed tested: **71 days of 399 at methalox, 241 days at Isp
1200, the whole 399 at 1900**. So the launch-cadence claim is "one window, 3.4x wider" rather
than "a set of windows", which is both simpler and the stronger operational statement.
_Avoid_: calling the Isp 1200 case continuous (it is 60% of phases, and only 1900 s reaches
100%); inferring **pad** throughput from it. This says when the vehicle may leave Earth orbit.
Whether it eases ground-launch congestion depends on fleet resupply, which **nothing in either
repository models**, and it must be labelled as inference wherever the paper says it.

**Ignition bill**: 84.41 MJ/kg for water with a 1% potassium seed at 15,000 K. Atomisation
(H2O -> 2H + O) is **59.7%**, translational 36.7%, vaporisation 3.5%, seed ionisation **0.13%**.
The intuition that ionisation dominates is wrong once you seed. Hand check for the AP-Physics
register: atomisation costs 9.50 eV per molecule, heating the 3 atoms to 15,000 K costs
`4.5kT` = 5.82 eV, so chemical beats thermal by 1.63x; **the two cross at 24,500 K**. _Avoid_:
quoting 68% or any figure above 63.2% (that is chemical *including* vaporisation); forgetting the
model charges **no** water ionisation, only the seed, which is what pushes the bill down (5% of
hydrogen ionised takes it to 94 MJ/kg and drops `k1` to 8.94).

**Ground-launch ledger**: 2/3 of liftoff is launcher propellant, 1/4 of the remainder is launcher
dry mass, so **1/4 of liftoff reaches intercept**, and the loop must return **1/15 of liftoff**.
Applied per flown cycle. **This is what actually binds**: across the 8x8 grid it is active in
**56 of 64 cells** while the plume window is active in **one**. 15,000 K is a low bar for a
46 km/s impact; what stops `k` is that the water has to be launched.

**The verdict (reversed 2026-08-20): lead with the nozzle winning, at matched recovery.**
Comparing a nozzle at `e1` against a plate at `f = e1`, both over the flown chain:

| matched `e = f` | nozzle | plate | ratio |
| ---: | ---: | ---: | ---: |
| 0.25 | 0.000133 | 0.000309 | **x0.4 (nozzle loses)** |
| 0.30 | 0.0295 | 0.0291 | x1.0 (tie) |
| 0.40 | 13.2 | 6.96 | x1.9 |
| 0.60 | 6.63e4 | 7,827 | **x8.5** |
| 0.80 | 2.83e7 | 7.83e5 | x36.2 |
| 0.90 | 3.35e8 | 4.79e6 | x70.0 |

The advantage **switches on near `e = 0.3`** and only then compounds; below it the launch floor
crushes `k1` onto the window's lower root (~0.1) and the nozzle degenerates toward a plate while
still paying to launch slug. What breaks the tie in the nozzle's favour is that **`f = 0.8` is
the least defensible number in either architecture**: it was swept at 3.2-16 km/s
(`sec:mass_fraction`) and this leg runs 45-65 km/s. Nothing rebounds elastically at 46 km/s.
Against that `f = 0.8` specifically the crossover is `e1 ~ 0.6` at a good departure leg, rising
to ~0.7 at a mediocre one, and the paper states that number so a skeptic has it.

_Note the currency_: the companion writeup's "~25%" is a **growth-rate** advantage
(e-foldings/yr). In delivered mass over the 28.3930 yr chain the same cells are x4 to x70.
Always say which.

**Assumptions the verdict rests on, both directions:**
- Wrong-way bulk drift the overtaking nozzle must reverse is only `1/(1+k1)` of the blob energy,
  **8.9%** at the fleet ceiling. Argues `e1 ~ e2`. **In the nozzle's favour.**
- The overtake puts impactor entry and exhaust exit at the **same end** of the vehicle, so each
  arriving PuffSat flies up the previous shot's plume. Argues `e1 < e2`, possibly strongly, and is
  **unmodelled**. ADR 0014 calls it probably the largest missing effect. The head-on leg has no
  such problem (in the front, out the back). **The one thing that could reverse the verdict, and
  the paper must name it.**
- Impactor and slug both given water's caloric properties. Fine for `k >= 3` (blob is >75% slug);
  the window's lower root is indicative only.
- Water fixed **by choice, not by optimisation**: the impulse law has no molar-mass dependence, so
  the model would always pick whatever is cheapest to ionise per kg (Xe) and reject what a real
  nozzle wants (Li).

_Provenance_: regenerated 2026-08-20 from the companion clone at `23ceb9b` via
`python -m src.two_leg_nozzle_sweep` (reproduces ADR 0014 exactly) plus per-cell
`price_chain_two_leg(...).total_growth`. **ADR 0014 concludes the opposite** ("the plate stays"),
because it compares against `f = 0.8` rather than at matched recovery; a draft **ADR 0015**
reversing the verdict on the same arithmetic is to be written locally and pushed by Seth.
_Avoid_: quoting the ~25% rate figure as if it were mass; claiming the nozzle wins below
`e ~ 0.3`; claiming one nozzle could serve both legs as-is (leg 1 must exhaust back out the
aperture the arrival entered, leg 2 passes front to back, so same coils, different topology).

**Watering It Down, Literally** (new `\subsubsection`, decided 2026-08-20 grill; sits *before*
the plate-vs-nozzle subsection because it establishes why the slug is water and seeded):
Why the growth cycle's slug is seeded water rather than a cheaper-to-ionise species. Four
arguments in this order, and the ordering matters because each one answers the objection the
previous raises.

**Bag material: high-strength polyethylene fiber** (decided 2026-08-21 grill). The film-mass
coefficient is `(3/2) x rho_f Rg T / (M sigma)`, so what matters is **specific strength**
`sigma/rho`, not strength. Handy identity: **tenacity in cN/dtex x 0.1 = specific strength in
MJ/kg, exactly**, so the Toyobo table reads off directly.

| fiber | GPa | g/cm^3 | MJ/kg | melts |
| --- | ---: | ---: | ---: | ---: |
| PBO (Zylon AS) | 5.8 | 1.54 | 3.77 | 650 C |
| **HS polyethylene** | **3.5** | **0.97** | **3.61** | **150 C** |
| p-aramid (HM) | 2.8 | 1.45 | 1.93 | 550 C |
| polyester (HT) | 1.1 | 1.38 | 0.80 | 260 C |

All four verified from `toyobo_zylon` (datasheet fetched and text-extracted, not recalled).
Coefficient at half the quoted strength for weave and seams: **`4e-4 x T`**, giving 1.3% of slug at
Jupiter and 4.2% at Earth.
- _Why PE and not the cheaper fibers_: HT polyester and HT polypropylene both sit at 0.7-0.8 MJ/kg,
  so the bag is 12.5 kg instead of 2.8. **Delivering the extra 10 kg costs ~$50k at the near-term
  fare; the feedstock gap between commodity fibers is ~$100.** Two to three orders of magnitude, so
  the paper argues the *gap*, not the prices (UHMWPE $20-60/kg, aramid ~$15/kg, polyester a few
  dollars -- volatile, and deliberately **not** cited in the paper).
- _Why the 150 C melting point is not the usual disqualifier_: the mist runs 306 K (Jupiter) and
  **328 K (Earth boost, the binding case), leaving 95 K of margin**. The cold-mist decision is what
  legalises PE here; a 1000 K bag would have melted it. Creep, its other standard objection, needs
  sustained load and this bag is loaded for seconds. `sanborn2014dyneema` measured SK76 from 1e-3 to
  1e3 /s with failure strength *rising* to a plateau near 1/s, so fast loading is favourable.
- _Why it also wins on chemistry_: pure C and H, so no halogen, sulfur or metal in the plume.
  Consistent with the existing chlorine, lead and halogenated-plastic refusals, and it is the **same
  polyethylene** already chosen for the airlock pipe and the pusher-plate slab. **Avoid a metallized
  barrier film** (aluminium in the plume, and the upper-atmosphere metals-loading objection); the bag
  holds only 4.9 kPa for seconds, so a plain PE liner suffices and weave and barrier weld as one
  polymer.

**Conductivity and the droplet-bag question go to `puffsat_impact_simulation`** (routed 2026-08-21;
spec in `todos/impact_sim_conductivity_and_bag.md`).

_Study 1, `sigma(T, rho, x_K)`._ Routed there because `sigma` is a **transport coefficient**, shares its
Saha solve with **opacity** (which that repo needs for the eight deferred radiation-transport items),
and consumes `T(t)`/`rho(t)` which that repo owns.
- **My "factor of 28" was mostly my own error.** The 569 S/m figure counted only the potassium seed and
  omitted **water's own ionisation, 5.9% at 15 000 K by Saha, which is 38x more electrons than the
  seed**. The seed is *not* the dominant electron source above ~5000 K. Corrected blend gives ~6 950
  S/m at 15 000 K against the ~15 900 that `Rm` = 361 implies, so 2.3x not 28x.
- **The residual gap is worst exactly at the cliff**: 68 S/m modelled against ~405 implied at 3000 K, a
  factor of 6, running in the direction that makes the cliff worse.
- **Both sides are weakly sourced.** The paper's `Rm` column has no published `sigma`, no stated `v` or
  `L`. My model is a two-limit series blend with `Q_en` = 1e-19 m^2 hand-picked and `ln(Lambda)` coming
  out **2.5**, marginal for Spitzer.
- **The validation data is already in `references.bib` and has never been used.** Open-cycle MHD power
  generation measured potassium-seeded conductivity at **2000-3000 K, which is the cliff regime**:
  `kerrebrock1964nonequilibrium`, `rosa1968mhd`, `messerle1995mhd`. Likely the best-measured physics in
  the paper. Kerrebrock also raises an unasked question: **if electron temperature decouples from gas
  temperature, the cliff may not exist.**
- _Paper corrected_: "four hundred times more conductive" conflated the **electron-density** ratio with
  the **conductivity** ratio. Conductivity saturates once Coulomb collisions dominate; the real factor
  is ~100x against the cool end.

_Study 2, the droplet bag._ **"Is the bag needed at all" is the wrong question.** The bag does two jobs
and only one depends on the leak:
- absorbing waste heat -- evaporates if the plume stays above 4000 K;
- **spreading 213 kg over 660 m^3 so the field can hold it -- survives regardless.** Without it the
  field goes 4.1 T at 5.4 m to 21 T at 1.8 m.
So the bag **survives as a different object**: a droplet cloud at 0.32 kg/m^3 in a container under **no
pressure**, where `eq:bag_film_mass` stops applying and the film is set by deployment and tear
resistance. `tab:bag_state` already has it two thirds to nine tenths liquid, so this is a smaller change
than it sounds. The hydro question that repo owns: **does a projectile couple to a droplet cloud the way
it couples to a vapour**, i.e. does `k = 8.5` still describe it, given droplet breakup time against the
~2.3 ms snowplow transit.
_Avoid_: saying the bag becomes unnecessary; quoting the electron-count ratio as a conductivity ratio.

**The field leak IS `1/Rm`, and it sets the seed window's floor** (found 2026-08-21 grill; the
sharpest result of the session). `tau_d / t_exp = mu0 sigma L^2 / (L/v) = mu0 sigma v L = Rm`, so the
share of stored field energy that soaks into the plume per expansion is **`1/Rm`**. `tab:seed_window`
has been carrying the leak schedule in its third column all along, and `tab:bag_state`'s 4.4% was being
quoted as if unrelated. **They are the same quantity.**

| plume T | `Rm` | leak `1/Rm` | vapour `x` at `E_B` = 12.2 GJ | |
| ---: | ---: | ---: | ---: | --- |
| 15 000 K | 361 | 0.28% | -0.21 | slug never finishes melting |
| 6 000 K | 400 | 0.25% | -0.22 | slug never finishes melting |
| 5 000 K | 238 | 0.42% | -0.17 | slug never finishes melting |
| 4 000 K | 76.5 | 1.31% | 0.05 | bag nearly unnecessary |
| 3 000 K | 9.2 | 10.9% | **2.48** | **exceeds the whole slug** |
| 2 000 K | 0.1 | 1000% | -- | field is gone |

**Amended 2026-09-05** (`aim_is_all_you_need` ADR 0027): the `x` column above is charged the whole
122 K-to-room-temperature ladder, 0.653 MJ/kg. Only warming the ice and fusing it **gate** melting,
0.570 MJ/kg; the liquid warming that follows competes with boiling for the same surplus. No verdict
in this table flips, but the onset threshold it is read against is the 0.570 gate, not the ladder.

- **There is a cliff between 4000 K and 3000 K and the design sat on it.** Above ~5% leak, `x` passes 1
  and what fails is not the bag but the **confinement**. My earlier "3.7 kg vs 31 kg" framing was too
  gentle; 31 kg is the 4.4% case, and 4.4% implies `Rm ~ 23`, between those two rows.
- **The window floor is ~3300 K, not 2500 K.** The paper said potassium condensation closes it; the
  leak binds ~800 K earlier. Recombination is unaffected (`tab:seed_window` has water recombined by
  4000 K). Paper corrected 2026-08-21; `tab:seed_window`'s caption now states the `Rm > ~25` bound too.
- **Seed fraction is not a lever.** For a trace alkali, Saha gives `n_e ∝ sqrt(n_K)`, so
  `Rm ∝ sqrt(seed)`. Lifting `Rm` at 3000 K to its 4000 K value needs **69x the potassium**, i.e. most
  of the slug.
- **This kills the need for an MHD code.** The `1/Rm` identity means the open question is a *residence
  time*, "how long does the plume linger below 4000 K while the field works", not a field solve. So:
  **`puffsat_impact_simulation` owes `T(t)`; `aim_is_all_you_need` does the quadrature.**
- _Unreconciled_: my electron-neutral estimate gives `sigma` = 569 S/m at 15 000 K against the ~15 900
  S/m that `Rm` = 361 implies. Factor of 28. Does not change the shape of the calculation.

**Repo routing for the whole backlog** (added 2026-08-21 to
`todos/companion_repo_calculations_2026-08-21.md`). Three destinations: `aim_is_all_you_need` for
closed-form solves and sweeps, `puffsat_impact_simulation` for anything needing the collision or
expansion actually simulated (densities, cooling histories, opacities, LTE checks), and a third bucket
for what neither has. Of the 13 items, 10 are `aim`, 3 are split, and **only ideal-MHD stability (RT /
minimum-B) has no home** and is the least load-bearing. The doc also disaggregates the paper's eight
deferrals to "the radiation-hydrodynamic calculation", which are really six different calculations
needing four different capabilities.

**Jupiter nozzle mass was wrong by 3-20x and is now a band** (found and fixed 2026-08-21 grill).
`sec:minimum_nozzle` computed the pulse for **one arriving kilogram** (reduced mass 0.9 kg -> 2.5 GJ)
and scaled Mini-Mag's 200 t by `2.5/340` to get **1.5 t**. The adopted anchor is a **25 kg impactor on
a 213 kg slug**, so `mu = 25*213/238` = 22.4 kg and the pulse is `(1/2) mu w^2` = **62.9 GJ**. The
paragraph predated the anchor and never followed it. The stated "factor of 189" against the near-Sun
477 GJ was also comparing a per-kilogram figure against a whole-pulse one; the real factor is **7.6**.
- Corrected linear Mini-Mag rule: **37 t**. Virial floor on `E_B`: **3.7-11 t** cold pulse,
  **10-30 t** hot. **We take the virial figures**, because the linear rule charges the magnet for
  energy that never pushes on it: the field stands off *pressure*, pressure is translation only, and
  dissociation plus ionisation carry none. Paper now says **tens of tonnes** and quotes the band.
- Downstream repaired: "5% of a 30 t craft and 1.5% of a 100 t one" -> **a tenth to a third of a 100 t
  craft**; `sec:mass_interest`'s "on the order of a tonne" -> "tens of tonnes". The Starship-class
  conclusion survives; the nozzle is a serious fraction of the ship rather than a rounding error.
_Avoid_: quoting 1.5 t; quoting the 189x factor; applying the linear Mini-Mag rule to `E_B`.

**Companion-repo calculation backlog** (`todos/companion_repo_calculations_2026-08-21.md`, written
2026-08-21). Inventories all ~43 new numbers from 2026-08-19..21, filters to **13 that belong in
`aim_is_all_you_need`**, gives the method for each, and lists the modules, `make` targets, regression
tests and ADRs owed. Three rules were decided in that grill:
1. **Filter: solves and sweeps only.** Code it if it is an iteration/sweep/root-find, or if a whole
   table's cells move when one upstream constant changes. Printed algebra and datasheet lookups stay
   in the paper with their existing cites.
2. **Code the chain in the paper's order with its hand-cuts intact**, so every digit reproduces and the
   cite is honest; add a *separate* fixed-point check that reports the convergence gap as a number.
   The three cuts are named in the doc.
3. **Citation mechanism: a reproduction line in each computed table's caption** naming a `make` target,
   extending ADR 0015's own "Reproducing:" convention. The 26 existing bare cites stay untouched.

**WRITTEN INTO THE PAPER 2026-08-21.** Everything in the three blocks below is now in
`templateArxiv.tex` and builds clean. Do not re-derive it; edit it.
- New `\subsubsection{A Needle Through Fog}` (`sec:needle_through_fog`), between `sec:watering_it_down`
  and `sec:two_leg_nozzle`: aperture argument, `eq:bore_from_length`, `tab:axial_bag`, plug sizing via
  `birkhoff1948lined`, ice vs PE on CO scavenging, corrected sublimation via `marti1993ice`, graded
  20 T -> 5 T field via `creely2020sparc`.
- `eq:bag_film_mass` now carries shape factor `F`; `eq:bag_shape_factor` added; coefficient restated as
  `2.6e-4 F x T` (was `4e-4 x T`, which had `F = 3/2` baked in).
- Line ~874's sweep claim replaced with the areal-density arithmetic (27 g of 213 kg).
- Field-energy invariance restated from `PV = n Rg T` rather than hand-waved; ionisation-thermostat
  paragraph added; `tab:bag_sizing` gained a **Field, ionized** column (M = 3.3 g/mol) beside the
  neutral one, and the caption now says it is a *volume* sweep, shape-independent.
- End of `sec:two_leg_nozzle`: the two topologies, the loss-cone-does-not-apply argument
  (`chen2016plasma`), `eq:rt_efolds` for Rayleigh-Taylor (`chandrasekhar1961hydrodynamic`), plug
  position per leg (56 T vs 7.6 T), one-geometry-two-current-sets, and the pre-compression argument
  against a reshapable magnet.
- `sec:two_leg_nozzle` line ~977 rewritten: closing speed vs impact speed, the slugged plate.
- New bib entries: `birkhoff1948lined`, `chen2016plasma`, `creely2020sparc`, `marti1993ice`.
**Historical revisions. Item 2 is corrected by the water-injected plate study.**

1. **The plume state is set by energy AND Saha together, and the paper's 15000 K is the COLD-END
   answer.** An earlier note here said "four fifths ionised at 15000 K"; that was wrong, because Saha
   at 0.32 kg/m^3 allows only **5.9%** at 15000 K. The gas cannot dump 180 MJ/kg into a channel that
   narrow, so `T` climbs until it opens. Solving both together (two-line root find, energy
   `1.5 N(1+f) k T + f N chi` against dissipated minus ~54 MJ/kg vaporise+dissociate):

   | closing speed | dissipated | T | f | P/P0 | B/B0 | E_B |
   | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
   | 75 km/s | 265 MJ/kg | 26 200 K | 0.573 | 2.75 | 1.66 | 12.2 GJ |
   | 65 | 199 | 22 400 K | 0.371 | 2.05 | 1.43 | 9.1 GJ |
   | 56.53 | 150 | 19 400 K | 0.217 | 1.58 | 1.26 | 7.0 GJ |
   | 45.58 | 98 | 14 700 K | 0.053 | 1.03 | 1.02 | 4.6 GJ |

   **The last row validates the paper's original assumption**: at the coldest pulse the fleet flies,
   15000 K with negligible ionisation is the answer, not a guess. `tab:bag_sizing`'s two columns are now
   labelled coldest/hottest pulse, at 1.02x and 1.66x. Ignores O's second ionisation (35.1 eV).

2. **Added reaction water** is carried mass that collision heat accelerates into
   exhaust. The earlier claim that it adds no plate impulse confused unchanged
   incoming bulk momentum with the full pressure-driven impulse; see
   **Water- or argon-injected pusher plate**.

- **`tab:bag_state`'s leak line is bracketed, not rescaled.** Stored energy is now pinned and rises to
  12.2 GJ, but the leak *fraction* is an integral over two regimes: while the fireball is at 26 000 K and
  57% ionised, water supplies ~1.7 e-/molecule against the seed's 0.005, so it is ~400x more conductive
  than the seeded estimate and barely leaks; the seed only governs later, in the 3000-6000 K window where
  `Rm` approaches 1. Which regime dominates is unresolved. **The upper bound matters**: hold the fraction
  at 4.4% and scale only `E_B` and waste heat hits 2.62 MJ/kg, 5/6 of the slug flashes, the mist runs
  352 K, and the bag is **31 kg instead of 3.7 kg** (PE survives with 71 K margin). The paper states that
  bound explicitly as a gate on the radiation-hydro calculation.

**The slug bag is axial with an ice plug, not a sphere** (decided 2026-08-21 grill). The bag is a
capsule ~23 m long with a ~3.0 m bore, not a 5.4 m sphere, and its front carries a solid ice plug that
the compact impactor hits first.
- _Why the bore matters_: standoff volume is invariant (`E_B = P V`, and the field stands off
  `(gamma-1)E/V`), so `r_bore = sqrt(V/pi l)` falls as `l^(-1/2)` while REBCO tape goes as `B r l`,
  i.e. as `l^(1/2)`. **Bore and conductor trade inversely, one for one: halve the bore, double the
  tape.** Virial structure mass does not move at all, because contained energy does not move.
- _Where we stop_: **`l` = 23.7789 m, V = 660 m^3, bag radius 2.97236 m, aspect 4**
  (P20 accepted 2026-09-05, ADR-0014). Cross-section 27.7557 m^2, density 0.322727 kg/m^3.
  Costs +21% tape relative to the equal-volume sphere in the cylindrical sizing model.
  **The winding is not the bag.** It flares 3.50 m -> 5.17 m to follow the plume's bounding flux
  tube (ADR-0011 as amended by ADR-0012's cap), so `sec:mass_interest`'s "coils ~7 m across clear
  a Starship fairing assembled" holds at the chamber and **fails at the 10.3 m flare exit**. The
  paper now concedes this: the magnet ships in sections and is joined once.
- _Film cost_: pressure-vessel film mass is `F rho_f P V / sigma` with `F` a pure shape number,
  **1.5 for a sphere (hoop stress `PR/2t`) and 2.0 for a cylinder (`PR/t`)**. Capsule
  `F = (2L+2r)/(L+4r/3)`. At aspect 4, `F` = 1.9091 in the existing cylinder-bore/capsule-film approximation.
  **Earth pressure film 4.85 kg -> 6.17 kg, +1.32 kg on a 213 kg slug.**
  The design membrane is 444.09 m^2; 12.7 um polyethylene weighs 5.19 kg.
  The whole penalty is bounded at 4/3 and most of it is paid by aspect 2.
  **The `P V` form is a trap, and it caught R14** (2026-09-05, `aim_is_all_you_need` ADR 0029).
  `P` and `V` are not independent factors here. The film sizes a vessel holding `P V = n R_g T`, so
  a bigger bag drops `P` by exactly what it adds to `V` and the product does not move. R14 adopted
  the sim's 672.9 m^3 over 659.6 and scaled `tab:axial_bag`'s film column by the 1.0202 volume
  ratio; multiplying the model by that ratio reproduces every cell R14 printed, to the digit, which
  is what identifies it as a double charge rather than a disagreement. The V-free form is
  `eq:bag_film_mass` itself, `F x rho_f R_g T / (M sigma)`, and the paper's own derivation says
  every factor of `R` cancels.
  _Avoid_: scaling any film mass by a volume ratio. Volume reaches the film only through `T`, since
  the same vapour spread 2% thinner saturates 0.4 K colder and the film is linear in `T`. That is a
  tenth the size and runs the other way, taking the sphere row from 4.850 to 4.844 kg.
- _Water cost: zero_. `k = 8.5` comes from the ignition window and the launch budget, not bag shape.
- _Why a compact impactor cannot hit a mist_: the column's axial areal density is only
  `0.322727 x 23.7789` = **7.7 kg/m^2**. A 5 cm ice rod is 3183 kg/m^2. Newtonian drag over the full traverse
  is `rho v A l` = 3300 kg m/s against its 1.4e6, so it loses 0.24% of its momentum and exits, having
  swept **58 g of the 213 kg**. A rod is a needle through fog.
- _So the plug is load-bearing, not a convenience_. The alternative is a footprint-matched puff, which
  needs an aperture as wide as the bore, so the front is a hole the size of the chamber and there is no
  forward mirror at all. **Compact impactor: 0.15 m aperture into a 3.0 m bore, 0.25% open.** Given
  `tab:two_leg_growth` makes `e2` 0.6 -> 0.8 a factor of 14, this dominates every other consideration here.
- _Plug sizing_: **~1.5x the impactor mass, ~37.5 kg**, not half. Hydrodynamic penetration is
  `P = L sqrt(rho_p/rho_t)`, which for ice on ice is just `L`, so the plug must be at least as thick as
  the impactor is long; at matched footprint that means at least as massive. A 25 kg ice rod at 0.1 m
  radius is 0.87 m long.
- _The plug is thermally free_: it may melt, just not vaporize, so it absorbs 0.653 MJ/kg on the way to
  liquid. 37.5 kg soaks 24.5 MJ of the 138 MJ waste-heat bill, a sixth of it. From Earth storage vapor
  ends at 28.9 kg against a 39.3 kg baseline and the mist falls from 316 K to 310 K; PE keeps 113 K of
  melt margin. From cold storage the plug is what keeps the bag dry at all.
- _Not a foam column_: the mist runs 0.322727 kg/m^3 and the closed-cell PE foam of `sec:icy_puffsat` is
  30 kg/m^3. Two orders of magnitude, so it is mist or nothing.
- _Impactor material_: mostly ice, PE structure; it is a hybrid and the question is the ratio. PE-only
  costs ~9% of the ignition budget, because 25 kg of PE is 1.78 kmol of carbon that scavenges an equal
  1.78 kmol of oxygen into **CO, whose 11.1 eV bond is the strongest in diatomic chemistry** and will
  not release it on a 100 us expansion, so 15% of the slug's oxygen never re-forms water and that much
  of the 50.4 MJ/kg recombination loan is never repaid. Ice's only problem is cruise, and the corrected numbers are
  (an earlier note here understated the shaded loss by many orders of magnitude): a bare ice body at
  1 AU cools until `sigma T^4 + L * sublimation` balances 340 W/m^2 averaged, which lands at **194 K**,
  where ice's vapour pressure is 0.064 Pa (`marti1993ice`, log10(P/Pa) = -2663.5/T + 12.537) and free
  evaporation runs **7.4 kg/m^2/day**. A 25 kg rod is ~55 kg/m^2, so bare it is gone in a week. Behind
  the detachable sunshade of `sec:lox_puffsat` at 150 K it loses **0.58 kg/m^2 over a two-year cruise,
  ~1.4% of the rod**. Affordable, not free.
- _You cannot funnel a wide puff into a narrow bore_. The arriving cloud is cold neutral droplets at
  122-200 K with `Rm` far below 1. The field has nothing to grip until after the collision.
- **Graded field, adopted 11 T peak and retained 5 T exit** (P18/P19 accepted;
  ADR-0013 amends ADR-0012). The protected surface is the graphite liner, not the
  bag. The companion model uses a constant 3.50 m wall, giving contact at 3.83 m
  and demand 10.95 T at the binding 1.9x spreading bracket. Since the liner flares
  outward from that radius, this is conservative for contact within the prescribed
  front/profile model. The sound-speed-only result is 7.29 m / 8.25 T and is not
  the adopted cap. These are not the old paper-side full-flare 4.14 m / 10.59 T
  and 8.50 m / 7.71 T estimates.
  Swept area is capped at the bag boundary by construction; changing the reporting
  wall radius does not alter the front integration. Lateral feedback remains unresolved.
  **Retain 12 T reference calculations and mass budgets.** The 3.50--5.17 m
  envelope, conductor prices, expansion efficiencies, and coil-count sweep have not
  been rerun at 11 T or ADR-0014's corrected bag dimensions. P13 corrects the old
  claim that the 12 T cap leaves efficiency unchanged: eta_exp improves by
  0.045--0.155 over the 20 T reference cases. Original 0.88x energy and 0.96x tape
  figures remain first-order estimates for 12 T, not new 11 T savings.
  P19 confirms that 5 T was also bag-referenced standoff. Whole-profile regrading
  is deferred; the unrun 8.44 T peak / 2.87 T exit option and its `B ~ 1/r`
  conductor savings are not adopted. Source: impact sim `6fe8cf3`, P18/P19,
  `front.py`, ADR-0042.
  _The old entry, for reference_ (decided 2026-08-21 grill):
  Front-loading the collision means the fireball sweeps the mist as a snowplow, and the pressure it
  needs stood off falls down the bore: ~20 T at 1 m, 12 T at 3 m, 9 T at 6 m, 5 T at exit. That is a
  genuine converging-diverging magnetic nozzle profile, which the spherical bag never gave. Stored
  energy is dominated by the long low-field section, so a 20 T nose costs far less than 20 T everywhere,
  and 20 T is the SPARC-class anchor already adopted above.
**The winding flares to follow the plume; `eq:bore_from_length` sizes the bag, not the magnet**
(decided 2026-09-04 grill on the impact sim's nozzle answers; ADR-0011). `A/A*` is one ratio read
two ways: `alpha_exit = 1 - (1-alpha_0) B_exit/B_start` converts the pancake, and
`r_exit/r_start = sqrt(B_start/B_exit)` is the radial spread that buys it. **They are the same
number, so conversion cannot be bought without spread.**
- _The flare_: `r(z) = 3.02 sqrt(B_chamber/B(z))` + clearance. At ADR-0012's 12 T cap that is
  **3.50 m at the chamber to 5.17 m at the throat**, costing **1.18x conductor** against the
  original straight 3.5 m winding at the flown field (5.2/8.5 t at 500 A; the "under about 8 t"
  floor becomes ~9.4 t; flare exit 10.3 m across). At the uncapped 20 T profile it was 6.50 m and
  1.50x. **The cap and the flare pull against each other and the cap wins**, because a lower
  chamber field expands the flux tubes less. The bag stays a 3.02 m x 23 m cylinder **inside** it.
- _Why not a cylinder_: 12.9% of the plume, ~27 kg/pulse, misses a straight 3.5 m winding against
  the **4.9 kg/pulse (2.3%) the ablation budget books**. A 6x rebooking.
- _Why not regrade the column field_: self-defeating. Flat 20 T buys `eta_geom` 0.67-0.83 but
  throws **58.2%** of the plume at the coils and costs 4.92x field energy (49-148 t structure,
  past the 37-112 t ADR-0009 refused).
- _`eta_geom` with both terms_: **0.48-0.64**, across P3's 1.44-2.00 exit-radii detachment
  window (it peaks at 0.53-0.66 at 0.95 radii, but detachment is not ours to choose). Clears
  `sec:mass_interest`'s floor `1/sqrt(1+k)` = 0.324; **does not reach the swept 0.775**. The
  impact sim's P2 quotes 0.70-0.88 because `jet.py` models conversion without the spread, and
  lumps one `A/A*` over mass that is really spread along the column. Probes:
  `todos/fluxtube.py`, `todos/station_weighted_alpha.py`, `todos/regrade_full.py`. First order
  (paraxial field, uniform mass, one detachment surface) and owed back to the companion repo.

**A diverging section still pushes on the vehicle at high supersonic Mach** (checked 2026-09-04,
user's question; settled, no companion ask needed). The worry is that flow at Mach 5-7 is "moving
too fast to push". It confuses two things: **supersonic means information cannot travel upstream,
which says nothing about local normal stress.** A wall feels static pressure wherever gas touches
it. The axial force has a closed form with no angle in it: `dF_z = p sin(th) 2 pi r ds` with
`ds = dz/cos(th)` collapses to **`p 2 pi r dr`, pressure over the projected annulus**, which is
why vacuum bells are large.
- _Numbers_, from the magnet-exit state (0.7 MPa, 0.0251 kg/m^3, Mach 2.35, `mdot` 27 800 kg/s so
  238 kg takes 8.6 ms): at the binding 7.45x expansion the wall collects **45.8 MN**, the exhaust
  leaves **19% faster**, and the section delivers **16% of the total impulse** at an exit Mach of
  5.79. Confirmed two ways, pressure integral and momentum balance, agreeing to the digit.
- _Vacuum helps rather than hurts_: separation needs wall pressure to fall below ambient and there
  is no ambient, so a longer bell always adds, with diminishing returns and no cliff.
  Over-expansion is a sea-level problem. `Kn` ~ 1e-6 at the 12.8 m exit, so continuum throughout.
- _Do not add this to `eta_geom`'s gain_. Wall pressure is **how** a diverging section converts
  thermal motion to directed motion, so the 16% and the rise in `alpha` are one effect counted
  twice. The same holds for R11's magnetic extension, where the force lands on the coils as
  `j x B` instead of on a bell as `p`.
Probe: `todos/bell_thrust2.py`.

**`mu` conservation is the wrong framework for this plume; it is a collisional fluid**
(2026-09-04). `jet.py`'s docstring lists its own assumption, "the expansion is collisionless
enough for `mu` to mean anything", and the paper's own Knudsen number violates it: **`Kn` = 5e-8
in the bag, 4e-7 at the magnet exit, 1e-6 at an extension exit**, and this `CONTEXT.md` already
says "mean free path ~1 um against a 3 m bore ... **this is a continuum fluid**". `mu` is a
single-particle invariant; a parcel here collides millions of times crossing the bore.
- _The right model_ is an ordinary de Laval nozzle with **magnetic walls** (the paper's own
  "walled by field rather than fenced by it"). At `beta` = 0.013-0.073 the field exceeds plasma
  pressure 15-75x, so it *is* the wall. **This changes no hardware.** The flare stays magnetic and
  nothing physical is needed at the throat.
- _Gas-dynamically_, `eta_geom = cos(theta)/sqrt(1 + 3/(gamma M^2))`:

| station | Mach | thermal left | spread term | `cos th` | `eta_geom` |
| --- | ---: | ---: | ---: | ---: | ---: |
| magnet exit, no extension | 2.35 | 24.6% | 0.868 | 0.883 | 0.767 |
| extension 2.63x | 3.83 | 10.9% | 0.944 | 0.983 | **0.928** |
| extension 7.45x | 5.79 | 5.1% | 0.974 | 0.983 | **0.958** |

- **The binding term is divergence, not speed spread.** At the magnet exit the spread term is
  already 0.868 and `cos th` = 0.883 from free fanning is what costs.
- _Supersedes_ the 0.48-0.64 above, which was built on `mu`. Sent back as a correction to R1.
Probe: `todos/framework.py`.

**Everything computed so far is a WATER slug; argon pays neither toll** (2026-09-04, user's
catch; ask is R13). `sec:watering_it_down` line 1074: "A bare atom has no bonds to break, so the
50.9 MJ/kg goes away and so does the toll `eq:eta_chem` charges for it." Ionisation is not a
frozen toll either (three-body recombination in nanoseconds against a ~100 us expansion), so
**`eta_chem` -> ~1 and `eta_jet` = `eta_geom`**.
- **Water's cold leg is capped at `eta_jet` <= 0.731, below the paper's own 0.775 target, before
  any nozzle exists.** The cold-leg shortfall is a chemistry problem, not a nozzle problem.
- With argon the binding cold leg clears at **0.928 on the short 10.9 m extension**; R11's 30.3 m
  case is not needed.
- _The risk that could take it back_: argon is 25 mol/kg against dissociated water's 166, so the
  plume "runs hotter and further ionized". Radiated power goes as `T^4`, and that share multiplies
  every liner-load and gate figure (R12's shield count, the ablation booking, P5's margin).
  **Argon may swap a chemical constraint for a thermal one.** Unquantified.
_Avoid_: quoting `eta_chem` = 0.731/0.910 or `tab:mass_interest_growth`'s "0.78 to 0.91" without
saying they are water figures.

**The throat field can be reduced by moving the throat downstream** (raised 2026-09-04 by the
user; ask is `docs/nozzle_replies_to_impact_sim.md` R11, and **it may retire R8**). P9 forbids
flaring the same 23 m harder, because that weakens the field where the snowplow is still at the
wall. **It does not forbid extending the magnet past the bag**, where the front has stopped
sweeping mass and its pressure is falling. The 5 T exit field is a *collision* requirement;
nothing downstream of z = 23 m inherits it, and the field is already 15-75x over-strength for the
expansion there.
- _What it takes_: `M_A = M sqrt(gamma/2) sqrt(beta)` climbs on both factors as the flare opens,
  so `M_A` = 1 needs only **2.63x more area on the hot leg (10.9 m extension, 34 m total, 1.32x
  conductor)** and **7.45x on the binding cold leg (30.3 m, 53 m total, 1.61x)**. Peak field
  stays 12 T; the extension runs under 2 T so it is cheap per metre. The 3x spread between legs
  is entirely P3's `beta` range.
- _What it buys_: not conversion (`alpha` 0.86 vs 0.91) but **where detachment happens**. Free
  fanning releases the plume along field lines spreading at 40-50 deg (`<cos th>` = 0.665); a
  controlled 15 deg flare releases it pointed the right way (`<cos th>` = 0.983).
  **`eta_geom` 0.72-0.91, `eta_jet` hot 0.66-0.83, which clears the swept 0.775 for the first
  time.**
- _Why it may retire the staged bell_: it is the bell's benefit obtained magnetically, with no
  wall for plasma to push against. It also **restores `sec:jet_efficiency`'s original claim that
  detachment happens inside the nozzle** (the claim was right, the number was wrong).
- _The gate_: our figures are 1-D isentropic area-Mach with a cone-average divergence, cruder
  than the flux-tube model behind the 0.48-0.64. **Nothing enters the paper until R11 lands**
  (user's call). Probes: `todos/extension.py`, `todos/extension2.py`.

**The staged nozzle is parked, gated on the sub-Alfvenic wall question** (raised 2026-09-04 by
the user; ask is `docs/nozzle_replies_to_impact_sim.md` R8). Magnet to `A/A*` = 4 where the
collision needs it, then a **physical bell** outside the winding for the rest of the expansion,
with no field to weaken and no coil to protect.
- _Why it is worth asking about_: it targets the **divergence** term, which is the largest single
  loss in the chain. `<cos theta>` = 0.63-0.70 across the detachment window is what holds `eta_geom` to
  0.48-0.64 against a directed bound near 0.88. A bell sets exhaust direction mechanically and does not care what the
  field lines do. Chemical bells run ~0.98 divergence efficiency at 15 deg half-angle.
- _Thermally it is nearly free, and this is the non-obvious part_. Pulses are ~1 ms at 2 Hz, so
  **duty cycle 0.2%** and the time-averaged flux is 500x below peak. Pyrolytic graphite conducts
  1700 W/m/K along its sheets, so a 1 ms pulse penetrates 1 mm and the surface spike from
  44.6 MW/m^2 is **31 K**. **Steady-state radiative balance is the wrong model for a pulsed wall
  and overstates the load by ~1000x.**
- _Where the bell can start_: **7 m radius**, one metre outside the magnet exit, survives both the
  frozen and equilibrium branches. Only the exit plane itself (6.03 m) is too hot, and only on the
  equilibrium branch. A bell **holds** the plume rather than chasing it; left alone the plume
  follows flux tubes to 26 m radius by detachment.
- _The gate_: at the magnet exit the plume is **sub-Alfvenic** (`M_A` 0.35-0.58) and low-beta
  (0.013-0.073), so a wall there pushes against the field, not against free plasma. Favourable
  argument, uncalculated: a wall keeps `rho` up, which lowers `v_A` and raises `M_A`, so it may
  detach the flow sooner. **Nothing enters the paper until R8 lands** (user's call, 2026-09-04).
Probe: `todos/staged2.py`.

**A magnetic trap is judged by depth, not existence, and P1 sets the threshold** (2026-09-04).
`sec:jet_efficiency` claims the graded profile "has no local minimum anywhere along it, so nothing
can sit in it". The impact sim's P8 tests that off-axis and answers ">= 36 coils". **Both ask the
wrong question.** A mirror holds a particle when `sin^2(theta) > 1/R`, so the threshold is
`R > 1/(1 - alpha)`:
- isotropic (`alpha` = 1/3): traps once `R` > **1.50**
- **the measured column (`alpha` = 0.088): traps once `R` > 1.096**

**The pancake is trapped by a mirror five times weaker than an isotropic plume would need**, so
P1 makes P8 harder and neither item notices. Against it, shallow ripple minima are harmless: on
our own crude re-run over the flared, capped winding, 18 coils leaves one minimum at `R` = 1.023
(below threshold, traps nothing) and 24 coils is clean. **Take the criterion, not our count** (our
per-coil currents are a rough local-field match, not a winding solve). Asked back as R10.
_Carry a caveat_: the 12 T flat shelf has **no background gradient to swamp ripple**, so minima
will appear there that the old steep chamber profile suppressed. Believed ~1e-4 deep, but that is
exactly where depth has to be checked rather than assumed.
_Avoid_: stating the residence claim as "no local minimum" (it will be literally false on a flat
shelf, and harmlessly so); quoting P8's ">= 36 coils" as current (it predates the flare and cap).
Probe: `todos/winding.py`.

**The same coils must present opposite mirror topologies on the two legs** (2026-09-04, from
P10 and R10 together). `sec:two_leg_nozzle` already says the legs "ask for opposite shapes", and
the mirror-ratio threshold makes that quantitative. The threshold is `R > 1/sin^2(theta)` and the
plume's pancake sets `sin^2(theta)`:
- **leg 2, departure** (a tube open at both ends): ripple minima **trap** the plume once
  `R` > 1/(1 - alpha) = **1.096**. Unwanted. This is R10's criterion.
- **leg 1, overtake** (a cup closed at the ship end): the mirror **reflects** the plume once
  `R` > **1.449** with the drift included. Wanted, and P10 confirms it is not binding, since the
  graded column approaches nothing like that.

Same hardware, re-energised per leg, so a mirror ratio is a defect on one leg and the mechanism
on the other. P10's arithmetic checks: `f_d` = 0.10526, `sqrt(f_d)` = 0.3244 against a 0.529
baseline, so the nozzle supplies 0.205 head-on and 0.853 on the overtake, **4.17x the work**
(the impact sim says 4.18).

**Historical R14 adoption, superseded by ADR-0014/P20 on 2026-09-05.**
The current geometry is 660 m^3 / 23.7789 m / 2.97236 m radius. The impact simulation
keeps its original 3.0 m radius and 23.8 m length until rerun.

**Column length resolved in the companion repo's favour** (2026-09-04, the answer document's
"unreconciled; pick one"). The paper *states* 23 m and 660 m^3, which give a 3.022 m bore and a
28.7 m^2 cross-section. But the paper *quotes* a **3.0 m bore and 28 m^2**, and those match the
sim's **23.8 m / 672.9 m^3 exactly** (r = 3.000 m, 28.3 m^2). So the paper is internally
inconsistent by ~2% and its quoted bore is already the sim's. **Adopted 2026-09-04 and applied
to the paper**: 23.8 m, 672.9 m^3, 3.00 m bore. Aspect also favours it (3.97 against 3.81 for
the stated pair, against a quoted "4"), so **three round figures the paper prints match the sim's
pair and none match its own stated pair**. Also `k` = **8.52**, not 8.5 (213/25).
_Owed back_: `tab:axial_bag` was recomputed **by hand** from the model its caption states, after
reproducing all five printed rows at 660 m^3 as a check (`todos/bag_geometry_converge.py`).
`make bag-state` in the companion repo has not been rerun, so table and generator now disagree.
Pair it with the `tab:bag_state` recompute already owed. Sent as R14.

**P3's `M_A` correction is confirmed, and its consequence is blocked on R8** (2026-09-04).
The paper's `M_A` = 1.63 / 2.06 divides the **exit speed** (10.8 km/s) by an Alfven speed built
from the **bag** density (0.323 kg/m^3) and field (4.1 T). The plume thins 13x between those
states and `v_A ~ rho^-1/2`, so the figure is inflated by `sqrt(0.323/0.0251)` = 3.59; the sim's
0.58 x 3.59 = 2.08 reproduces the printed 2.06. The paper's "two routes agree to 3%" is not
corroboration either: working standoff for rho = 0.323 at 15165 K and `Mbar` = 5.7 g/mol gives
4.24 T, so `tab:bag_sizing`'s 4.1 T **is** the standoff field and both routes evaluate `beta` = 1.
**`M_A` never crosses 1 inside the column; the crossing is 1.44-2.00 exit radii downstream.**
_The consequence, deferred_: the paper retires **magnetic drag** from `eta_geom` on that number
(line 2291, citing Hoyt). Magnetic drag and R1's divergence term are the same physics, so if the
plume stays field-guided the retirement is void and the term costs `<cos theta>` = 0.63-0.70. A
physical bell would make the retirement genuine. **Nothing changes in the paper until R8 lands**
(user's call). _Avoid_: listing "magnetic drag" and "divergence" as separate contributions to
`eta_geom`; they are one term.

**Paper edits applied 2026-09-04** (the unblocked half of the impact sim's P1--P10). Six landed
in `templateArxiv.tex`, and the paper builds:
1. **Line 773 and `sec:minimum_nozzle`**: the `1e-4` gate is attached to the **near-Sun** burn,
   the Jupiter chain is given its own (79x less power, about **5%** of pulse energy allowed), and
   the sky fraction is corrected from the bag's tenth to the bore's **88%**, with the ceiling set
   by **graphite at 3900 K (13.1 MW/m^2)** rather than structure at 1500 K. The passage now warns
   that mixing the two pairings is wrong by 8x either way.
2. **`sec:watering_it_down`, the liner**: a vacuum gap is not insulation. Bare surfaces put the
   shell at liner temperature (~2600 K against aluminium's 933 K), so the gap wants **low
   emissivity**, with refractory foil shields if `phi` turns out high.
3. **`eq:reflection_baseline`**: a new paragraph states `alpha` = **0.088** for the flown column
   against 0.360 for the sphere, names shape as the whole cause, and says a launch-fairing choice
   retired the isotropy the baseline rests on. Drift-free baseline 0.46 -> **0.237**.
4. **`sec:two_leg_nozzle`**: the drift enters with opposite signs, so the overtake nozzle does
   **four times** the work; plus the mirror-ratio reading (1.45 wanted on leg 1, `R` = 1.10 a trap
   on leg 2).
5. **The liner-ablation appendix**: the 42.6 MW intercepted flash is corrected to about
   **380 MW**, the conduction figures move to 878 kW/m^2 and a 1254 K gradient, and the shell
   comparison from 3x to **28x**. Flagged as an upper bound pending `phi` (R12).
6. **`k` = 8.52** noted once where the slug ratio is defined, with 8.5 kept as the round figure.

**A second pass landed later the same day**, clearing the decided-but-unapplied backlog:
7. **Historical bag adoption, superseded by ADR-0014/P20:** 23.8 m / 672.9 m^3 / 3.00 m bore. `tab:axial_bag`'s sweep
   volume and all five rows move; the design row becomes 23.8 m / 3.00 m / 449 m^2 against the
   old 23 m / 3.02 m / 437 m^2. The last stray "23 m" and its 7.4 -> 7.5 kg/m^2 areal density go
   with it.
8. **ADR-0012's 12 T cap** is now in `sec:needle_through_fog`. The graded profile is derived as
   before, then flattened upstream of wall contact into a 12 T shelf meeting it at 3.12 m, with
   the front-geometry reason stated and the 1.6--1.9x bracket answered. The SPARC 20 T citation
   is demoted in place to a comfort rather than a requirement.
9. **ADR-0011's flare** is now in `sec:minimum_nozzle`. `eq:bore_from_length` is said outright to
   size the bag and not the magnet; the winding runs 3.50 m -> 5.17 m; conductor moves 4.4/7.2 t
   -> **5.2/8.5 t**, the 300--1000 A band 7.3/2.2 t -> **8.6/2.6 t**, and the floor "under about
   8 t" -> **about 9.4 t**.
10. **The fairing claim** is conceded where the row is chosen: 7 m across at the chamber fits an
   8 m fairing, the 10.3 m throat does not, so the magnet ships in sections.

_Not applied, deliberately_: everything gated on R8, R11 or R13.

**P5's passive-structure gate is right at the bottom line and wrong twice on the way there**
(2026-09-04). The gate at line 1584 sizes what the structure can shed as "a few thousand square
meters at **1500 K**, about a gigawatt". Two inputs are not the flown hardware:
- **1500 K** is an alloy temperature, but the surface taking the flash is **pyrolytic graphite,
  good to 3900 K**, which sheds 13.12 MW/m^2 against 1500 K's 0.29. **45x looser.**
- **"a tenth of the sky"** is the bag's solid angle, but the liner wraps the plume at **82%**
  (ADR-0011's flared bore). **8.2x tighter.**

Over the real 631 m^2 wall the ceiling is **8.28 GW**, the Jupiter gate product is **6.6e-2**, and
the allowed radiated share is **8.0%**. The impact sim's P5 gets 7.95% by scaling the near-Sun
1500 K ceiling with burn power at a tenth of the sky. **The two errors cancel to within 1%**, so
its number is usable and its reasoning is not. _Avoid_: fixing one of the two and not the other,
which lands you off by 8x in either direction. Probe: `todos/gate.py`.

**The liner and the shell are radiatively coupled across their gap; not touching is not enough.**
`sec:watering_it_down` stands the pyrolytic graphite liner off the aluminium shell "on pads of
insulating carbon foam with a vacuum gap over the rest". A bare vacuum gap between two blackbodies
is not insulation, it is a clear radiative path, and the shell equilibrates at **liner
temperature**: 1033 K at the coldest case and 2607 K at the hot pulse, against aluminium's 933 K
melting point. **The shell melts in every case, including the coldest.** The fix is emissivity,
not separation. Blocking the backside makes the liner run hotter (3101 K rather than 2607 K at
the hot pulse, still inside graphite's 3900 K), which tightens the requirement to
**`eps_eff` <= 0.0082**. Conventional MLI is useless here: **aluminised mylar dies at ~400 K and
the shields themselves run 2206-2888 K**, so they must be **polished refractory foil** (tantalum
3290 K, tungsten 3695 K, or graphite). How many depends on `phi`:

| branch | `phi` = 0.1 | 0.2 | 0.5 | 1.0 |
| --- | ---: | ---: | ---: | ---: |
| cold, 1.2% | none | none | none | none |
| hot, 3.6% solved | none | none | 1 | 3 |
| hot, 13.25% equilibrium | 1 | 2 | 5 | liner itself ablates at 4300 K |

The alternative is a refractory **shell**: tungsten survives a bare gap at 3101 K but is 7.1x
aluminium's density, and molybdenum (2896 K) is marginal. The foil stack is far lighter.
_Avoid_: reading "the liner does not touch the shell" as thermal isolation; calling the gap
filler MLI (it is refractory foil). Probes: `todos/liner.py`, `todos/shield.py`.

**`tab:bag_state`'s flash row is a bag number and lines 2740/2743 reuse it for the liner**
(the answer document's P4, resolved 2026-09-04). The row books "1.2% radiated, a tenth of the sky"
and is **correct for the bag**, a film balloon in free space with structure over a tenth of its
sky. The **liner wraps the plume**: an optically thick plume filling the bore can only radiate out
through the wall (436 m^2) or the two open ends (57 m^2), so the wall covers **88% of the sky**,
82% once ADR-0011's flare widens the exit. So the booked **42.6 MW is low by ~8.8x on solid angle
alone**, and P4's second route (~453 MW) is the right order. Every corrected figure carries `phi`,
the share of total radiated energy emitted **before the plume clears the exit plane**, which is
computable from `data/results/cooling_history.csv` and is not yet asked for.
_Still open_: how the paper states this. Probe: `todos/p4_ledger.py`.

**Current nozzle terminology (P22 accepted).** `chamber` is the strong-field end;
`exit` is the downstream weak-field opening. `throat` is reserved for the sonic
station, where flow reaches sound speed, at the chamber in the expansion model.
This supersedes R7's proposed `throat = exit` convention. The companion renamed
`expansion.THROAT_RADIUS` to `CHAMBER_RADIUS`; historical entries above may retain
the earlier vocabulary. The paper now uses `exit` for the downstream hardware and
`chamber` for the ship-facing pressure-support region. Chemical-thruster sonic
throats retain their standard name.

_Avoid_: quoting `tab:bag_sizing`'s single 4.1 T as if the field were uniform; calling the impactor a
compact rod that "sweeps the column" (it does not, the plug is what couples it); reading a smaller bore
as a lighter nozzle (it is bought with conductor, at one-for-one); **reading `eq:bore_from_length`'s
`r` as the magnet's radius (it is the bag's); quoting `eta_geom` = 0.70-0.88 from the impact sim's
P2 (it omits the divergence term and the station weighting); calling the graded field's `A/A*`
a free lever (every factor of conversion is a factor of sqrt in radius)**.

**The nozzle field is static within a pulse** (decided 2026-08-21 grill, user-asserted and
self-consistent with the paper). No travelling, switched or otherwise time-varying coil topology is
admissible. Two independent reasons:
- _The paper already forbids it_. `sec:watering_it_down` (line ~828) builds the whole quench
  architecture on keeping induced current **out** of the superconductor: a copper shell between plume
  and coil takes the transient, the coil supplies a persistent seed field, per
  `romanelli2017pulsed_fusion_nozzle`. A deliberately time-varying coil field breaks that design.
- _Energy_. At 4.4 GJ stored, changing even a tenth of the topology per pulse at 90% switching recovery
  dumps 44 MJ, and at 20 K each absorbed joule costs tens of joules of plant, so ~1 GJ of plant energy
  per pulse against a 39 GJ pulse. Persistent-mode fields cost nothing to hold.

**Leg 1 (overtake) is a reflector, not a nozzle** (decided 2026-08-21 grill). Follows from the static
constraint. The blob's net momentum is prograde and the exhaust must leave retrograde, so the device
reverses momentum rather than expanding it; `sec:two_leg_nozzle` already half-says this (`k -> 0` in the
overtake gives exactly 2, a perfect bounce).
- _Only one static topology works_: a **single-ended mirror at the ship end**. A two-ended static mirror
  leaks preferentially through its weaker end, and on leg 1 that has to be the ship end once enough
  field sits at the far end to contain the birth fireball, so the plume would vent onto the bus. This is
  a loss-cone geometry argument, not a mass argument, so it survives better numbers.
- _Field needed_: the blob reaches the mirror having swept the column, 238 kg at 5.88 km/s through
  660 m^3. Static 10.6 MPa, ram-to-static `M v^2 / ((gamma-1) E)` = 1.17, total ~23 MPa, **~7.6 T**.
  Compare **~55 T** if the plug sits at the mirror end instead (62.5 kg at 22.4 km/s, ratio 6.7), which
  is why the plug must NOT be at the mirror end on this leg.
- _A free term_: the fireball born at the far end expands at 27 km/s against a 22 km/s drift, so ~9% of
  it leaves retrograde immediately in the correct direction with no field involved.
- **Leg 1 keeps the axial bag** (revised later the same day, superseding an earlier note here that it
  did not). The compact rod enters through the open throat at R, hits a plug **at R**, and the fireball
  snowplows the full 23 m prograde before meeting the mirror. That run is exactly what makes 7.6 T
  sufficient rather than 55 T. The blob then travels back out and exits at R. Round trip ~4 ms, which
  caps pulse rate near **250 Hz** and gives `sec:two_leg_nozzle`'s "flies up the previous shot's plume"
  worry its first concrete number.
- _The loss cone does not apply_. At 0.32 kg/m^3 the number density is 1.07e25 /m^3, ~40% of sea-level
  air, mean free path ~1 um against a 3 m bore, **Kn ~ 3e-7**. This is a continuum fluid, so
  `1 - sqrt(1-1/R)` is the wrong formula and mirror ratio buys nothing. For a fluid the field is a
  pressure wall and the condition is just `B^2/2mu_0 > P_static + rho v^2`.
- _What does leak_: resistive diffusion (already priced at 4.4%) and **Rayleigh-Taylor flute modes**,
  the classic axisymmetric-mirror failure. Speed cancels out of the growth arithmetic:
  **e-foldings = sqrt(4 pi d / lambda)** for stopping distance `d` and mode wavelength `lambda`. A 30 cm
  mode grows 11 e-folds over a 3 m stop and 4.6 over a 0.5 m stop, so **gentler is worse**. Minimum-B
  (Ioffe / baseball) geometry is the proven fix and costs axisymmetry.
_Avoid_: proposing any switched, travelling or pulsed coil field **within a pulse**; invoking loss-cone
or mirror-ratio confinement for this plume.

**One geometry, two current configurations** (decided 2026-08-21 grill). The ship carries a single
23 m graded bore with independently-fed coils. For leg 2 the currents make the monotonic 20 T -> 5 T
profile; for leg 1 the current is concentrated at the P end and the rest left near zero, making a
single-ended mirror in the same hardware with no moving parts.
- _Why this is allowed_: the static-field rule above is **static within a pulse**, not static forever.
  The legs are one to three years apart, so recharging a persistent magnet over a day of cruise costs
  nothing against a pulse. Do not over-read the constraint.
- _Why not physically reshape the magnet_ (the option to rule out with a number): `CONTEXT.md`'s own
  virial band already says the 1.2 MJ/kg end is **bought with assembly pre-compression** (~ -0.25%
  squash, widening the strain window from 0.4% to ~0.65%), not with a material property. Pre-stress is
  created at assembly and destroyed by disassembly, so a re-formable coil comes back at the plain-build
  **0.4 MJ/kg**, a factor of 3 on the dominant mass term. Two fixed magnets cost ~1.6 `M_2` (leg 1 is
  the smaller job); one reshapable magnet at 0.4 costs ~3 `M_2`. **Two fixed win by ~1.9x**, before
  mechanisms and joints. So the ordering is one-geometry-two-currents, then two fixed magnets, then
  reshapable last.
- _On REBCO deformability_: it is a **winding-time** property. The tape bends about its thin axis and
  cannot stretch past ~0.4% strain, the same limit that throttles `sigma_eff`. Demountable REBCO joints
  belong to the **ARC** power-plant concept (sector maintenance), not SPARC, and are a maintenance-shift
  operation rather than a flight reconfiguration. Verify before citing.

**Unaugmented plate comparison**:
A comparison using a plate with no added reaction water, as in `tab:equivalent_plate`.
Its elastic-bounce ceiling does not bound a plate that accelerates added water into
exhaust.
_Avoid_: extending an unaugmented plate's restitution factor to injected-plate
performance without accounting for the heated reaction mass.

**RESOLVED 2026-08-21 (was flagged OPEN the same day; the flag was my arithmetic error, not the
paper's).** `tab:bag_sizing` is not `(gamma-1)E`. It is the **ideal-gas pressure of the slug at an
assumed temperature**:

  `B = sqrt(2 mu_0 rho Rg T / M)`, with `T` = 15000 K and `M` = 6 g/mol

`M` = 6 g/mol is fully dissociated water, three particles per 18 g. Every published row reproduces to
three figures: 21.34/7.87/4.11/2.01/0.70/0.35 T against the table's 21.3/7.9/4.1/2.0/0.70/0.35, and the
densities match too. And **`E_B = P V = n Rg T` = 4.43 GJ**, which is why line 876's invariance claim is
true: field energy is the plume's `PV`, and `PV` is fixed by mass and temperature alone, with no volume
in it. That is a cleaner statement than the `(gamma-1)E` framing and should be how the paper says it.

**What is genuinely open is the assumed 15000 K, and the answer is an ionisation buffer.** The collision
delivers `(1/2) k w^2/(1+k)^2` = **265 MJ/kg** at 75 km/s (150 at 56.53, 97.8 at 45.58), while the
85.1 MJ/kg ignition budget only buys vaporisation + dissociation (50.4) + thermal to 15000 K
(`(3/2)(Rg/M)T` = 31.2). The excess at 75 km/s is 180 MJ/kg. It does **not** mostly raise `T`, because
singly ionising water's three atoms costs `(2 x 13.598 + 13.618)` eV per molecule = **219 MJ/kg**, and
180/219 = **0.82**. Ionisation is a thermostat, the way boiling is for a pot of water.
- _But it doubles the particle count_. At ~80% single ionisation, `M_eff` falls from 6 g/mol to ~3.3, so
  `P` and `E_B` rise ~1.8x and **`B` rises ~1.34x**: 4.11 T -> ~5.5 T at 5.4 m, `E_B` 4.43 -> ~8 GJ.
- _So `tab:bag_sizing`'s fields are low by roughly a third_ and should be restated with the ionisation
  term, or the 15000 K row relabelled as the fully-dissociated-but-neutral case.
- Saha closure for the ionisation fraction: `hansen_kawaler_trimble_stellar_interiors` is already in the
  bib. High-temperature EOS: `zeldovich_raizer`, also already cited.

**Solar power at Jupiter, and why the cold end is an asset** (added 2026-08-21 grill). The ship
must hold **two temperatures at once**: electronics fail well below 122 K, coils want colder than
that. MLI zones a warm bus against a cold magnet; the warm side needs power.
- _Flux_: inverse square puts 5.2 AU at 1/27 of 1361 W/m^2, **~50 W/m^2**.
- _Flight proof, no RTG_: **Juno** is the one that has actually operated on solar at Jupiter. Three
  9 m arrays, 18,698 cells, **~14 kW at Earth, ~500 W at Jupiter** (`bolton2017juno` for the
  mission, `jpl_juno_solar_record` for the numbers; JPL release verified by direct fetch). Galileo
  used RTGs. **JUICE and Europa Clipper are still in cruise as of 2026-08** -- do not write them up
  as having operated there.
- _Concentrators_: **SCARLET** on Deep Space 1, line-focus silicone Fresnel lenses at ~8x, ran the
  bus and the ion engine for the mission's 38 months (`stella2000scarlet`, NTRS 20000057570,
  verified). Prefer **non-imaging** mirrors where pointing is disturbed by pulses: forming no image
  buys a wider acceptance angle, hence looser Sun-pointing.
- _The payoff that makes this more than housekeeping_: Carnot work to lift a joule from 77 K is
  `(T_h - T_c)/T_c`, so **2.9 J against a 300 K radiator but 0.95 J against Jupiter's ~150 K one**.
  Cryogenics is **3x cheaper at Jupiter** than at Earth. The distance that endangers the electronics
  is what makes the magnet affordable to keep cold.
_Avoid_: quoting SCARLET's W/m^2 or W/kg figures (seen only in secondary summaries, not verified
against the primary); giving Galileo's RTG wattage (same reason).

**Copper takes the eddy currents, not the superconductor** (added 2026-08-21 grill). Two layers,
in this order.
- _Outside the coil_: a **normal-conducting copper shell** between the plume and the coil is the
  lower-impedance path for a rapidly changing field, so the induced current flows there and warms
  copper at mount temperature instead of the cold mass. **Precedent is in this exact application**:
  Romanelli, Mignone & Cervone's multi-coil parabolic pulsed-fusion chamber gives each ring a
  superconducting **seed** coil plus a separate conducting **thrust coil** that carries the current
  the expanding plasma induces (`romanelli2017pulsed_fusion_nozzle`, Acta Astronautica 139:528-544,
  2017, verified via Crossref).
- _Inside the conductor_: **copper stabilizer** on the REBCO tape. Marchevsky: normal zones spread
  slowly in REBCO so voltage-based quench detection is hard, and raising stabilizer cross-section
  **0.16 -> 0.40 mm^2 halved hot-spot temperature** in current-dump tests on insert coils
  (`marchevsky2021quench`, Instruments 5(3):27, 2021, verified via OSTI).
- _Why the shell comes first_: stabilizer copper carries no supercurrent, so more of it costs
  engineering current density. The shell costs none.
- _The number that motivates both_: removing a joule at 77 K against a 300 K sink costs 2.9 J at
  Carnot and **~20 J with a real cryocooler**. Keeping the loss out of the cold mass is worth ~20x.

1. **The nozzle must be cooled, and radiators are heavy.** Two heat sources. (a) **Edge currents**:
   the plume is diamagnetic and excludes the field with a surface current layer, which dissipates
   resistively because the plasma's conductivity is finite. Magnetic diffusion time
   `mu0 sigma L^2` is ~1.6 ms at `sigma = 574 S/m`, `L = 1.5 m`, against a ~200 us expansion, so
   the field holds but leaks at the percent level per pulse. A pulsed field also drives AC losses
   in the coils, which for a superconductor must be removed at cryogenic temperature. (b) **An
   opaque plume radiates as a blackbody**: 15,000 K gives **2.87 GW/m^2**.
2. **Water is the heat sink that replaces the radiator.** 300 K liquid to 1000 K steam absorbs
   **3.88 MJ/kg**, against 1.16 for LN2 and 1.38 for dry ice. Latent heat is **2.26 of that 3.88
   (58%)**, so the comparison already counts the phase change; water wins because its `h_fg` is 11x
   nitrogen's, not because the others were denied theirs.
   **And the heat is not spent, it is recycled**: energy put in as waste heat is energy the
   collision no longer supplies, taking the ignition bill 85.1 -> **81.3 MJ/kg** and the `k1`
   ceiling 10.10 -> 10.69.
   Water also **stores passively** across the whole trajectory (278 K at 1 AU, 122 K at Jupiter).
   LN2 boils at 77 K and needs active cryo at both ends of a 2.18-3.28 yr cycle; CO2 has a ~40 bar
   vapour pressure at 278 K and needs a pressure vessel.
   **BUT 3.88 MJ/kg is a ceiling the bag cannot buy** (resolved 2026-08-21 grill, see *Bag film
   mass* and *The bag runs as a cold mist* below). Everything above the latent heat is sensible heat
   of hot steam, and sensible heat is exactly what pressurises the bag. The matched operating point
   is **0.31 MJ/kg**, not 3.88, and it **exceeds the demand by construction rather than by 15x**.
   _Avoid_: quoting "1.49% of the pulse energy at `k = 4`" as the delivered figure (that is the
   1000 K ceiling at an illustrative `k`; the flown chain runs `k ~ 8.5` and 0.31 MJ/kg); framing
   the competitor as LN2 or dry ice at all. **The competitor is a radiator**, and the figure of
   merit is not MJ per kg of coolant but **MJ per kg of hardware carried**, where the slug's
   hardware is its bag film: `h_fg / (9.7e-4 T)` ~= **7,700 MJ per kg of film** at 311 K,
   independent of slug mass, bag radius and vapour fraction. No radiator is within three orders of
   magnitude. That is the buried advantage the original wording missed.
3. **Potassium carbonate, 1.77% by mass, gives 1% potassium.** The nozzle steers a *conductor* and
   water at 3000-6000 K is not one. Why the carbonate: it dissolves, and the slug *is* water, so the
   seed distributes itself with no feed system and no settling over a multi-year cruise. **KCl is
   rejected for chlorine** (ozone-catalytic), consistent with the paper already rejecting lead
   primaries at line 243 for atmospheric reasons. K metal is pyrophoric in water, KOH caustic,
   KNO3 an oxidiser. Cost: the extra carbonate adds **0.36 MJ/kg, 0.42% of the bill**.
   **Solubility is not the binding constraint** (corrected 2026-08-21 grill). 1.77% K2CO3 by slug
   mass is **1.80 g per 100 mL**, against ~110 available: a **61x margin**. _Avoid_: rejecting
   **K2SO4 as "barely soluble"** -- sulfate needs 2.27 g/100 mL against ~12 at 25 C, a 5.3x margin,
   so it dissolves fine. Reject sulfate for **putting sulfur in the plume**, the same stratospheric
   logic that already retires chlorine. Carbonate stays the delivery form regardless: cheaper and
   easier to handle than metallic K.
   **The carbonate does not evaporate, and the vent is a separation step** (resolved 2026-08-21
   grill). K2CO3 has no meaningful vapour pressure below its ~1170 K decomposition, so **dry steam
   would arrive carrying no seed at all** and the "distributes itself, no feed system" claim above
   would be defeated by the very venting step that follows it. The mist is what rescues it: at
   `x = 0.13` **87% of the slug never leaves the liquid phase**, so the droplets carry the seed,
   enriched only by `1/0.87 = 1.15x`. **Decision: droplets only, no separate seed feed.** Rejected
   alternatives -- a two-stream clean-steam-plus-brine-spray (redundant once the mist exists; the
   skin-only-seeding saving it would buy is ~0.2% of the bill); dry powder entrained into the vapour
   as open-cycle MHD does (K2CO3 is hygroscopic, cakes over a 2-3 yr uninspectable cruise, and a
   caked seed is a dead pulse); a small metered trim feed for in-flight re-seeding (attractive
   because `tab:seed_window`'s 2500 K cold edge is exactly what a flight measures, but it is a
   second fluid system on a ship that otherwise has none).
   **Why potassium and not cesium**: at *equal mass* K beats Cs above ~3,800 K, because Cs ionises
   more easily but weighs 3.4x as much, so once ionisation saturates you carry fewer atoms per kg.
   `Rm` at 5,000 K is 238 (K) against 138 (Cs). Cs wins only below ~3,500 K, and by 87 K.
   Same trade that standardised open-cycle MHD on K2CO3.
4. **The payoff: the seed lets the plume recombine while staying steerable.** Recombination
   window and `Rm` at 1% seed by mass, `rho = 1 kg/m^3`, `L = 10 m`, `v = 50 km/s`:

| T | K ionised | `Rm` | water chemistry |
| ---: | ---: | ---: | --- |
| 2,000 K | 0.01% | **0.1, field lets go** | recombined |
| 3,000 K | 1.14% | 9.2 | recombined |
| 4,000 K | 10.95% | 76.5 | recombined |
| 5,000 K | 38.03% | 237.8 | mostly recombined |
| 6,000 K | 70.12% | 400.2 | dissociating |
| 15,000 K | 99.90% | 360.7 | fully dissociated |

**Coldest grip at `Rm = 10`, 1% by mass**: Cs 2,942 K, **K 3,029 K**, Rb 3,061 K, Li 3,396 K,
Na 3,461 K. Sodium works but needs **2.5% at 5,000 K, 5.4% at 4,000 K, 12.7% at 3,000 K** to match
1% potassium.

**The bag runs as a cold mist, and its state is derived rather than chosen** (resolved 2026-08-21
grill). Three results, in dependency order.

_Bag film mass._ A spherical film at working stress `sigma` holding an ideal gas obeys
`m_bag/m_slug = (3/2) rho_f Rg T / (M sigma) ~= 9.7e-4 * x * T` at `rho_f = 1400 kg/m^3`,
`sigma = 1 GPa`, where `x` is the vapour fraction. **The radius cancels.** This is a *second*
invariant sitting beside the stored-field-energy one already recorded below: a bigger bag changes
neither the coil mass nor the film mass. What it changes is peak field and radiative loss.
Consequence: **1000 K steam costs ~1 kg of film per kg of slug**, destroyed every pulse. That is
what kills the 3.88 MJ/kg operating point.

_In vacuum the steam runs cold, and the floor is its own saturation curve._ 373 K is where water's
saturation pressure hits 1 atm, and there is no atm. The floor is set by the **bag's own density**:
dew point is 395 K at 1.0 m, 355 K at 1.55 m, 321 K at 2.5 m for a 5 kg slug. **A bigger bag is a
colder bag.** _Avoid_: saying vacuum makes the steam *easier to contain* -- containment is strictly
harder, because the film carries the full differential with nothing outside to balance it. On Earth
a bag of saturated steam at ambient carries **zero** differential.

_The heat balance derives `x` and `T`; nothing is chosen._ The ship has no radiator, so **all** waste
heat must boil water, and `x = Q / (m_slug h_fg)` with `T` following off the saturation curve.
Using line 972's own recipe (radiated share x sky fraction x pulse energy, coils filling ~a tenth of
the sky) at the **213 kg** anchor:

| term | per kg of slug |
| --- | ---: |
| radiated (1.2% at 5.3 m, scales as `M^-1/3`) | 1.02 MJ |
| intercepted at a tenth of the sky | 0.102 MJ |
| field and coil dissipation (~1% of 20.8 MJ/kg stored) | 0.21 MJ |
| **demand Q** | **0.31 MJ** |
| **-> x = Q/h_fg** | **0.13** |
| **-> T (dew at `rho_vap` = 0.13 x 0.32)** | **311 K** |
| **-> P** | **~4 kPa** |
| **-> film** | **3.9% of slug (8.3 kg)** |

**The mist is a thermostat**, and this is the sentence the section was missing. Two-phase water is
pinned to its saturation curve, so a thermal overrun converts into **vapour fraction, not
temperature**: the bag boils a little more and holds 311 K. A single-phase coolant would run hotter
and raise bag pressure with it. The mist also **keeps the seed in suspension** (see point 3 above),
so two independent arguments land on the same design.

_Avoid_: presenting `x` or `T` as design choices; quoting a bag temperature without saying which
slug mass it came from.

**Bag sizing, bounded on both sides** (5 kg slug at 15,000 K -- **illustrative only; the flown chain
carries ~213 kg, see the anchor-mass entry below**). Venting the slug as steam into a bag
lowers density, hence pressure, hence the field needed to stand it off (`B ~ R^-3/2`). But
blackbody loss grows as `R^2`, and the plume must stay optically thick (`tau = kappa rho 2R >= 1`)
or it radiates volumetrically instead of from its surface:

| radius | density | `B` at `beta = 1` | radiated in 200 us | share of `E_th` |
| ---: | ---: | ---: | ---: | ---: |
| 0.5 m | 9.55 | 22.3 T | 2 MJ | 0% |
| 1.0 m | 1.19 | 7.9 T | 7 MJ | 2% |
| 1.55 m | 0.32 | 4.1 T | 17 MJ | 4% |
| 2.5 m | 0.076 | 2.0 T | 45 MJ | 11% |
| 5.0 m | 0.010 | 0.71 T | 180 MJ | 43% |
| 8.0 m | 0.002 | 0.35 T | 462 MJ | 109%, cannot sustain |

**Sweet spot ~1 to 2.5 m radius at 2-4 T.** Optical depth agrees: max radius 1.09 m at
`kappa = 0.5 m^2/kg`, 3.45 m at `kappa = 5`. A third bound is a **matching condition, not a cap**
(resolved 2026-08-21 grill): the bag and the arriving cloud want the *same frontal area*. A bag
wider than the cloud leaves slug unswept; a cloud wider than the bag spills impactor mass past it.
Both mismatches cost, so the correct statement is match, not "keep the bag small". **On the nozzle
legs the footprint is a free knob**, unlike everywhere else in the paper: line 511 pins the *plate*
footprint at about half the plate radius, squeezed between a facesheet cliff (342 MPa against a
400 MPa limit; 0.3 R takes it to 1470 MPa and destroys the plate) and the `eta_capture` rim spill,
but a magnetic nozzle has no facesheet to over-pressure and no rim to spill past, and its own scale
length (`L = 10 m`) sits well above the 1-2.5 m bag. The cloud is therefore sized *for the bag*,
using the atomization-timing knob the fleet already flies (CONTEXT **impulse trim**, knob 2). The
impactor is already a gas cloud before arrival (line 86), so this is a sizing choice, not a new
capability.
_Avoid_: saying a bigger bag makes the plume **hotter** (temperature is `eps_th = w^2 k/2(1+k)^2`,
which has no volume term; a bigger bag is the *same* temperature at lower pressure); claiming the
bag makes the nozzle **lighter** (stored field energy is invariant at 103.8 MJ by the virial
theorem, so `sec:minimum_nozzle`'s energy-scaling rule gives the same coil mass -- the win is peak
field and hoop stress, which goes as `B^2`); worrying about particle magnetisation (`r_L/L` stays
under 3.5e-5 across the whole range).

**Anchor mass for the growth leg: 25 kg impactor, 213 kg slug** (decided 2026-08-21 grill). This
exposes a units mismatch in `sec:minimum_nozzle`. **Line 968 quotes the growth-leg pulse *per
arriving kilogram* (2.5 GJ) and then sizes the nozzle from it as though that were the whole pulse**,
while the near-Sun figure it is compared against (477 GJ) is the whole 2.5 kg projectile. At a 25 kg
impactor the pulse is **63 GJ** and the Mini-Mag rule returns **~37 t**, not 1.5 t. An independent
check agrees: the virial bound for a self-supported magnet, `M >= rho_struct E_field / sigma`, with
the paper's own invariant field energy (20.8 MJ per kg of slug -> **4.4 GJ** at 213 kg) and REBCO
structure at 1 GPa / 8000 kg/m^3, gives **35 t**. Two routes, same answer, so the number is not an
artifact of the Mini-Mag ratio.
_What breaks_: line 790's "masses on the order of a tonne rather than hundreds of tonnes" and line
968's "about 5% of a 30 tonne craft and 1.5% of a 100 tonne one". Both become **tens of tonnes and a
few Starship loads**.
_Why 25 kg anyway_: **bigger pulses radiate less.** Radiated share goes as `M^-1/3`, so the 25 kg
pulse loses ~1.2% where a 1 kg pulse loses ~4%. By line 972's own square-root rule that is worth
roughly 3 points of `e2`, and `tab:mass_interest_growth` pays orders of magnitude for points of
`e2`. A 37 t nozzle that recovers better beats a 1.5 t one that does not. It is also the same
argument line 819 already makes in reverse ("a smaller fireball cools and radiates faster, so a
scaled-down shot returns a recovery that does not carry over to flight").
_The one lever not yet priced_: `beta = 1` is required **at the throat**, not through the whole
plume volume, and the stored-field invariant assumes the field fills the sphere. A throat-only field
would contain less. Unquantified; belongs with the radiation-hydrodynamic calculation already owed.

**Dry-mass plug ring** (decided 2026-08-21 grill):
A dense ice or plastic annulus at the *front face* of the vented slug bag, held **off the ship's
axis**, that catches a **softened** dry-mass discard so the PuffSat's <=250 g of non-volatile
solids couple into the pulse instead of leaving as a **Heliocentric package**.
*Why it needs its own part*: the package arrives with roughly 25 kg/m^2 of areal density against
the bag's ~1 kg/m^2 through the centre at the sweet spot, so the steam alone couples only a few
percent of it. *Sizing*: ~0.1 m of ice, ~3 kg, about 1.5% of the ~200 kg slug a 25 kg PuffSat
carries at `k ~ 8.5`. *Payoff*: under 1% of the pulse recovered (dry mass is <1% of PuffSat mass
at the same arrival speed), but the larger win is retiring the **upper-atmosphere metals loading**
objection the 2026-08-11 grill left open as "the objection a reviewer is most likely to raise",
by consuming the solids rather than shedding them. Metals help rather than contaminate here:
Al ionises at 5.99 eV and Si at 8.15 against ~12.6 for water, the opposite of the LOX-plate case
at line 279 where the same metallisation was landing on a physical surface.
*Why a ring, and why softened rather than replaced*: **discard stays fail-safe**. The shaped
charge's kick is tuned down from "clear the target radius" to "clear the ship's silhouette", so a
plug that misses or under-performs sends debris *past* the hull rather than through it. Both legs
otherwise point the dry mass down the ship's axis (head-on it enters the front, on the overtake it
enters the back), and an on-axis plug replacing the discard would be fail-dangerous: ~700 MJ at
75 km/s relying on 10 cm of ice.
_Avoid_: presenting the plug as a **mixing aid for the gas plume** (the volatilised plumes mix on
their own; the plug exists only for the non-volatile remnant); calling it **ship protection** (the
discard is what protects the ship and is retained); sizing it against the **5 kg bag-table slug**
(wrong scale -- that table is a small-unit illustration, and dry mass belongs to a 25 kg unit).
_Open_: the aim spec on the softened kick. The **departure leg** (head-on, ~75 km/s) now has a
dry-mass resolution for the hydrogen material chamber only: tethered packages cut away before entry
(see **Rod guidance by tethered resistojet packages** below). The magnetic head-on leg still has
none, and the **Heliocentric package** covers only the Earth encounter on the growth push.

**Rod guidance by tethered resistojet packages, and a methane plug in the hydrogen chamber**
(decided 2026-09-15; paper `sec:material_chamber_plug`, `sec:tethered_rod_packages`).
- _Rod_: 10 kg solid polyethylene, L/D 10, 1.10 m x 11.0 cm, no electronics. Entrance 15.0 cm at
  2 cm clearance (0.0177 m^2). The 0.375-0.5 m^2 throat guess was kept, so throat/entrance is now
  21-28 rather than the 30-40 printed for the old 2000 kg/m^3 body.
- _Needle in the gas fill_: 77.7 kg of hydrogen in 80 m^3 is a 5.2 kg/m^2 column against the rod's
  1050, 200x. Ram pressure 5.5 GPa flattens it, but a pancake estimate (radius grows at
  `v sqrt(rho_g/rho_p)`, face ablates with heat fraction Ch) leaves 8.8 kg solid at 72 km/s at the
  far wall for Ch = 0.1 and consumes it only near Ch = 1. Energy is never short: 2.8 GJ/kg against
  ~84 MJ/kg to atomize PE (one C-C and two C-H bonds per CH2, ~12 eV).
- _Plug_: depth `L sqrt(rho_p/rho_t)`, mass `(pi/4) w^2 L sqrt(rho_p rho_t)`. Liquid H2 4.04 m,
  2.7-10.9 kg, boils in 1.0 s at a 2000 K wall; liquid CH4 1.66 m, 6.7-26.6 kg, 6.5 s, +4.8% mean
  particle mass; ice 1.12 m, 9.8-39.3 kg, 79 s, +8.9%, 8.7 kg of oxygen per pulse. **Methane
  chosen**: short, no oxygen (ice would oxidize the graphite hot face), freezes beside LH2 so plugs
  are made ahead, and doubles as the heavy entrance layer. The penetration law is calibrated near
  equal densities, so the H2 row is an extrapolation.
- _Packages_: three x 83 g, each on two Kevlar lines (rod nose and tail) at R = 8 m; spin supplies
  tension `m w^2 R`. Two packages leave a free axis with 5% of the restoring torque needed.
  Assembly inertia 16.0 kg m^2 about the spin axis against 9.0 across, so the spin is stable.
- _Along-line limit_: lines meet the rod at 3.9 deg, so axial push per package must stay under
  ~tension/15 or the nose line slackens and the rod tips. Flown at 5 mN per package with 50% margin:
  109 mN tension, 23 deg/s spin, 11 min, 11.5 g of water and ~6.6 Wh per m/s. A 5% thrust mismatch
  precesses ~1 deg/min; full differential throttling corrects at 0.35 deg/s.
- _Across-line_: forward/backward tangential thrust throttled as the sine of spin phase; three
  packages sum to 1.5x one peak as a steady inertial force with zero spin torque, at pi/4 propellant
  efficiency; 23 min and 15 g per m/s at a 5 mN peak. Only with the packages level with the rod's
  middle, and never during an axial push.
- _Resistojets_: AQUARIUS on EQUULEUS, ~6 mN, 91 s, under 14 W (`sekine2024aquarius`).
- **Amended 2026-09-30 (ADR-0024): propane cold gas is primary, the water resistojet the fallback.**
  Paper section retitled "Tethered Cold-Gas Packages". Propane at ~45 s (43 s flown on butane,
  `tummala2017cubesat`), 1% of the assembly (~100 g) in three ~6 g tanks: 23 g per m/s along the
  line, 30 g per m/s across it, ~3.4 m/s across in all against <1 m/s needed. Tank and thrusters at
  each package's tip, plumes canted outward (`dettleff_plume`); electronics a few metres inboard.
  5 W for electronics and a 5 W propane heater, time-shared, on ~0.04 m^2 / ~40 g of spin-averaged
  array (1361 W/m^2 x 30% / pi, 1 kg/m^2 assembled, a requirement) plus a 10 g battery; ~170 g
  outside the 250 g electronics budget. Resistojets would draw ~35 W (AQUARIUS scaling), ~270 g
  of array; propane saves ~170 g net. Thrust (5 mN), tension and the 0.73 mm/s^2 are unchanged.
  The 11.5 g / 15 g of water and 6.6 Wh per m/s above are the fallback's figures.
- _Thermal_: spinning broadside, black side 299 K; 230 K with the Sun 20 deg off axis; white nose
  under 305 K. Bend while spinning 0.03 mm (thermal skin ~0.8 mm), so no carbon-fiber spine is needed.
- _Cut_: at the rod end, ~1 s (75 km) out. Timing mismatch gives impulse `T dt`: 1 ms -> 11 um,
  a 1 s hot wire -> 11 mm. Packages leave at 3.2 m/s; the ship keeps its face clear beyond 8 m.
- _No cut_ (**Amended 2026-09-16**, supersedes the cut): the lines ride to impact, so steering
  runs to the end. That buys only 0.37 mm (the funnel floor is set 9-16 s out with a 30-100 mas
  co-flyer) but removes the cutters. The lines lie almost flat (3.9 deg) and land on three radial
  strips at a
  known spin phase: 0.54-2.17 g and 1.2-5.0 MJ per pulse (0.1-0.2 mm line), 0.005-0.02% of the
  rod's 22.9 GJ, 26-104 kJ per metre of line. A contact oil film cannot stop them: the strand
  carries 144-288 g/m^2 across its width against 5-10 g/m^2 of oil, the bumper-scrap argument of
  `sec:leo_plume_encounter`. A thin **standoff** foil can, in the class of the 20 g/m^2 Echo-style
  bumper of `sec:spherical_water_thermal`, spreading each line into vapor before the wall. Stepping
  the spin phase ~25 urad per pulse lands each line on fresh bumper. The strips converge at the
  axis, so the innermost decimeters fall to the replaceable insert. Packages still pass outside
  8 m, which the face keeps clear.
_Avoid_: treating the slow thermal roll (a few rev/hour, ~70 uN of tension) as able to hold the
lines; combining axial and across-line burns; cutters of any kind (retired 2026-09-16); an oil
film in contact as line protection.
_Open_: a dynamics simulation of the bridled spin under thrust, especially the packages'
out-of-plane swing near the spin frequency that a precession trim drives; how a frozen methane plug
is placed on the intercept line in time.

**The PuffSat/slug asymmetry, worth one sentence in the paper**: line 250 atomises the PuffSat's
water into droplets *because* that "requires much less energy than vaporization", while the slug is
deliberately boiled. Not a contradiction. The PuffSat has no waste heat to spend; the ship has a
nozzle it must cool anyway.

**Recombination is assumed recovered** (decided 2026-08-20 grill, on the physics above):
The ~50 MJ/kg locked in `H2O -> 2H + O` is **a loan, not a cost**. Three-body recombination time
scales as `1/n^2`: 0.01 us at 1 kg/m^3 and 1 us at 0.1, against a ~200 us expansion, so it
completes with orders of magnitude to spare. It freezes only **below ~0.01 kg/m^3**, which is the
one condition the paper must name. Two supporting facts: dissociation energy carries **no
pressure**, so a dissociated plume holds 84 MJ/kg while pressing with only its 31 MJ/kg of
translation and returns the rest during expansion where the field is weaker; and the frozen-flow
bound `e1 <= sqrt(1 - phi)` (0.675 at `k = 10.21`, 0.870 at `k = 4.02`) is therefore the
**pessimistic** limit, not the expected one.
_Provenance_: derived in the 2026-08-20 grill, not in either repo. Saha + electron-neutral
conductivity at a fixed 1e-19 m^2 cross-section, so the >=6,000 K rows overstate `sigma` (Coulomb
collisions take over above ~30% ionisation); the 3,000-5,000 K rows carry the argument and are
electron-neutral limited. **The fireball density is uncomputed in both repos and decides this**,
the same gap `sec:minimum_nozzle` already defers to a radiation-hydrodynamic calculation.
_Avoid_: extending `e`'s definition to cover frozen chemistry without saying recombination is
assumed (`eta_jet` at line 1521 already lists "frozen ionization or dissociation energy", `e` at
line 793 does not, and that asymmetry is now deliberate).

**Carry-over to the near-Sun case, prograde only** (raised 2026-08-20 grill; belongs in this
subsection with an `\autoref` to `sec:solid_PuffSats` and `sec:jupiter_gravity_initial`):
The same "slug doubles as coolant" argument plausibly applies to the **prograde** three quarters of
the near-Sun split (`sec:dv_effective`, prose at line 734), where the reaction mass rides aboard a
shielded rocket and never sees the Sun directly. The prograde vehicle can carry a heat shield over
its payload, so water is admissible there and brings the same radiator-replacing heat sink to a
chamber running far hotter than the Jupiter cycle's.
**It does not carry over to the retrograde quarter.** Those projectiles are released and fly their
own Sun-grazing retrograde orbit unshielded, so they must survive close solar approach on their
own. That is exactly why `sec:solid_PuffSats` specifies low-Z carbon and ceramic solids from the
Parker Solar Probe's thermal protection lineage, with a little iron for X-ray opacity. Water would
be lost long before periapsis.
_Avoid_: presenting this as a priced result (it is an observation, and no near-Sun slug/coolant
budget has been computed); implying the prograde and retrograde legs differ in **periapsis** (they
share it) rather than in **whether the mass rides behind a shield**.

**References, verified and added 2026-08-20** (all four checked against primary sources, not
memory; `crc_handbook` already existed and is reused for K2CO3 solubility):
- `kerrebrock1964nonequilibrium` -- alkali seeding / two-temperature conduction. **My recalled
  citation was wrong**: it is *AIAA Journal* **Vol 2, No 6, 1072-1080, 1964**, not Vol 3 (1965).
  Confirmed off the scanned page header. Its worked example is argon plus potassium at 2000 K.
- `rosa1968mhd` -- Rosa, *Magnetohydrodynamic Energy Conversion*, McGraw-Hill 1968.
- `messerle1995mhd` -- Messerle, Wiley 1995, UNESCO Energy Engineering Series.
- `molina1974ozone` -- Molina & Rowland, *Nature* **249**(5460), 810-812, 1974. Cited for why the
  seed is a carbonate and not a chloride.
_Avoid_: citing Kerrebrock as 1965 or Vol 3 (a real error I made from memory and corrected).

**Applied to `templateArxiv.tex` 2026-08-20** (builds clean, 104 pp, 0 errors):
- `tab:mass_scenarios` row for `sec:jupiter_only_growth` now reads **56.5--65.1 km/s** and
  **7.4--8.7**, with a note that 69.270 is the *unphased* retrograde Hohmann arrival the phased
  chain never reaches.
- The **three** (not four, as first miscounted) 9x prose claims are now "about 8 times": lines
  785, 790, 1616. There was no such claim at line 157.
- Line 1616's "about 69 km/s" -> **61** (chain mean), and line 828's "69 km/s return velocity"
  -> the 56.5--65.1 range.
- `tab:mass_interest_growth` top two rows refloored to **0.011/0.022/0.039/0.059** and
  **1.0/3.2/7.7/15**; caption now states the 1/15 ground-launch floor and that it binds only in
  those two rows. Prose at line 817 updated from `x0.095` "under ten cents" to **`x0.011`, about a
  cent on the dollar**. Everything at `e >= 0.40` is unchanged, so the **1,284x** headline stands.

**Both subsections are now in the paper** (2026-08-20, builds clean at **107 pp**, 0 errors, all
five cites resolving):
- `sec:watering_it_down` ("Watering It Down, Literally") and `sec:two_leg_nozzle` ("Two Nozzles
  Beat a Nozzle and a Plate") sit between Mass Interest and Inner Planet Assist Alternatives,
  as `\subsubsection`s. New tables: `tab:seed_window`, `tab:bag_sizing`, `tab:two_leg_growth`,
  `tab:equivalent_plate`.
- The old line-794 paragraph is replaced by a two-sentence pointer to both.
- **`e -> e_2` relabel done**, 10 occurrences across `sec:mass_interest` including the
  `tab:mass_interest_growth` header; the caption now says why. No bare `$e$` remains in that
  subsection, and there were no `e^` exponentials in range to catch by accident.
- Citations wired: `kerrebrock1964nonequilibrium` + `rosa1968mhd` + `messerle1995mhd` on the
  alkali-seed sentence, `crc_handbook` on the K2CO3 solubility, `molina1974ozone` on chlorine.

**Outbound-leg ground-test gap** (`sec:jupiter_only_growth`, the Mass Interest argument):
Why **recovery** (`e`) on the Jupiter-only outbound leg can only be measured by flying, which
is what makes early cycles an asset rather than a cost. Four commitments, in this order:
1. *Energy is explicitly conceded not to be the wall.* 70 kg at 70 km/s is 171.5 GJ, about
   41 t TNT equivalent; 1 kg at 75 km/s is 2.81 GJ, about 0.67 t. Both are conventional-test
   scale. **Do not claim the pulse is nuclear-scale** — a reader with a calculator catches it.
   (A defensible nuclear sentence exists but is about *power density*, not yield: only a
   nuclear device can dump 2.81 GJ into a kilogram fast enough, the Casaba-Howitzer wall
   Orion hit. Optional, currently not used.)
2. *Acceleration is the wall.* `a = v²/2L` to 70 km/s: 2.5e6 g over 100 m, 2.5e5 g over 1 km,
   **2.5e4 g even over 10 km**, 2.5e3 g over 100 km. No guided projectile carrying a slug
   survives that, and no evacuated 10 km launcher exists.
3. *Delivering the energy is a second wall.* 171.5 GJ against Sandia Z's ~20 MJ stored is
   ~8,600x, before launcher efficiency (the 1 kg case is still 141x).
4. *The path must be evacuated.* ~6 GPa stagnation pressure at 70 km/s in sea-level air. The
   range is therefore a km-scale vacuum tube, i.e. the **Straw Way** — downstream
   infrastructure the working cycle has to pay for first. Worth one sentence of circularity.
Backstop that closes the sub-scale loophole: `e` is **not scale-invariant**, by
`sec:minimum_nozzle`'s own radiative-escape argument (a 100 g pulse cools and radiates faster,
so it returns an `e` that cannot be extrapolated to flight).
Ground anchor already in the bibliography: First Light Fusion's two-stage gas gun at
\SI{6.5}{\kilo\meter\per\second} (`firstlight2022fusion`, cited in `sec:epstein_drives`);
its shaped target drives *target material* past 70 km/s, but only as a mm-scale converging
implosion, never a free-flying kilogram.
_Needs citation before use_: the kilogram-class launcher record near 11 km/s, and Sandia Z's
milligram flyer plates near 45 km/s. Both currently unsourced.
_Avoid_: leading with energy or treaty language; asserting untestability without conceding
what *is* groundable (the nozzle magnet itself scales to ~1.6 t of coils at this pulse energy,
against Mini-Mag's 200 t for 340 GJ, so the driver is the unbuildable half, not the magnet).

**Launch-cadence asymmetry (E2E critique)**:
The 2026-07-17 grill's framing for the launch-cadence disadvantage of Starship
Earth-to-Earth in `sec:200_mile_high`. Four commitments. (1) *Mechanism is closure, not
blast*: helicopters are excluded from the shore-to-platform corridor because every launch
and reentry closes the surrounding airspace and sea lanes against a possible vehicle
failure (range safety), and at SpaceX's own projected cadence the closure windows tile the
operating day; "rocket blast makes helicopters unsafe" is the rejected wording. (2) *Cadence
anchor is SpaceX's own number* (Shotwell's dozens of E2E flights per day), matching the fare
section's use-their-optimism discipline; the hub-traffic derivation is the fallback only.
(3) *Pad spacing is grounded on the LC-39 precedent* (LC-39A/B sited ~2.7 km apart for
Saturn V, a smaller propellant load than Starship's), not a bare "1 km" figure.
(4) *Boomerang guard*: the paper concedes 2.5x launch capacity in `sec:fare_comparison`, so
the critique is stated as a **city-end** asymmetry: PuffSat cadence lands at a few remote
dedicated spaceports on infrastructure schedules (formations pre-placed), while E2E runs its
full cadence, exclusion zones, and multi-pad sprawl at every served city. Placement: the
closure argument extends the existing Logistical Inefficiency bullet; pad sprawl is one new
bullet; the asymmetry sentence lives in the rocket-plane paragraph, not in a bullet.
_Avoid_: blast-hazard wording for the helicopter point; quoting a cadence band SpaceX never
claimed; adding the disadvantage without the city-end guard sentence.

### Intercity rocket plane (`sec:200_mile_high`)

**Takeoff**:
The rocket plane's departure: an ordinary runway takeoff from an existing urban airport on
air-breathing engines. There is no launch anywhere in this architecture.
_Avoid_: "launch" for anything the rocket plane does. That word belongs to Starship, and the
whole community-noise argument rests on the two being different events.

**Transit leg**:
The subsonic cruise from the departure airport out to the **ignition point**. Flown on
turbofans, carries no orbital-mechanical meaning, and is therefore free to dogleg away from
the great circle. About ten minutes at the 150 km baseline.

**Ignition point**:
Where the rocket engines first fire: roughly \SI{12}{\kilo\meter} altitude, one **ignition
standoff** from the nearest populated area. The only loud event in the architecture, and the
only one whose position is a free variable.
_Avoid_: conflating it with the airport. The formation's orbital plane must contain the
ignition point and the destination, *not* the departure airport. That decoupling is the
argument.

**Ignition standoff**:
Horizontal distance from the **ignition point** to the nearest populated area. Baseline
\SI{150}{\kilo\meter}, chosen because two Raptors there read as about one wide-body departure
in A-weighted sound exposure, which is the claim Table 1 already makes. Continuously
adjustable, so a single town under the track is cleared by lengthening it rather than
doglegging.

**Community-noise asymmetry (E2E critique)**:
The 2026-08-13 grill's framing for the noise disadvantage of Starship Earth-to-Earth,
sibling to the **Launch-cadence asymmetry** entry above and carrying the same boomerang
guard. Five commitments. (1) *The distance anchor is Musk's own*: ~20 miles / 30 km offshore,
which he named and tied explicitly to "frequent daily flights." Do not assert a distance he
never claimed; the 2026-08-13 session opened with "20 km," which is wrong. (2) *Levels are
measured, not modelled*: Gee's BYU group, 1.0--35.5 km, Flights 5/6/9. 145.7 dB at 1 km,
125.2 dB at 10 km, 115 dBA sound exposure at 10 km (= 1000 wide-body departures), flyback
boom 9 psf at 10 km and 1.5x Concorde loudness at 20 km. (3) *Cadence is argued from
institutional precedent, never from DNL* -- see the Flagged ambiguity below. (4) *The
rocket-plane counter-case is the movable standoff, not a quieter source*: an offshore
platform must be passenger terminal and ignition point at once, and those want opposite
distances from shore, which is what pins Musk at 30 km. Splitting the roles costs ten
minutes of cruise. The corollary is reach: offshore platforms can only ever serve coastal
cities, while rural overland ignition opens Phoenix and Chicago. (5) *Boomerang guard*: the
architecture burns ~2.5x the launch capacity (`sec:fare_comparison`) and is therefore louder
in total. The claim that survives is that the noise is relocated off the passenger schedule
and away from cities, not that there is less of it. Concede this inside the bullet.
_Avoid_: claiming the rocket plane is quieter per passenger; claiming its ascent boom
vanishes (it is Falcon-9-class, ~1.90 psf max and mostly under 0.5 psf, and it still travels
150 km); presenting the Starbase suit as findings rather than allegations.

### Cryogenics, thermal, and ISRU propellant

**Passive standoff sunshade**:
A JWST-style detachable multilayer (aluminized Kapton) shade carried in front of a
cryogenic PuffSat to block sunlight, distinct from the conformal solar-white coating on
the skin. Tune the layer count to the target temperature (more layers, colder). Jettisoned
a short time before impact so it does not foul the gas plume or have to survive the
collision. Not retained as reaction mass: the benefit is sub-kg, and its metallization
(Al, doped Si) would contaminate the non-combustible LOX pusher plate.
_Avoid_: calling it a "heat shield" (that evokes the near-Sun ablative chamber and the
Parker-class sunshade, which are different hardware).

**Passive-shielding temperature law**:
A shaded radiator equilibrates with the attenuated sunlight, so its temperature scales as
`T ∝ r^(−1/2)` with heliocentric distance `r`. Anchored at JWST's ~40 K at ~1 AU, this
gives ~24 K at Ceres (2.77 AU) and ~13 K at Saturn/Phoebe (9.6 AU). The 40 K reach is
colder than LOX wants (oxygen freezes at 54.4 K), so for LOX use a lighter shade (~60–80 K);
the full reach is the lever for storing LH₂ farther out.

**Passive-LH₂ threshold**:
The heliocentric distance (~1.5 AU) beyond which passive shielding can hold hydrogen below
its 33 K critical temperature, so liquid hydrogen becomes storable. Inside it (Moon,
Mercury) no shield keeps H₂ liquid at any pressure; outside it (Ceres and beyond) LH₂ is
storable at modest pressure (a few bar at Ceres' ~24 K). This is why LOX/methalox serve the
inner system and LH₂/LOX is a Ceres-and-out option.

**On-demand electrolysis propellant**:
Store water (not a pressurized cryogen) and electrolyse it with onboard solar power into
hydrogen and oxygen at the moment of use, feeding either a chemical thruster (Imperial
ICE-Cube) or a Hall-effect thruster (Imperial WET-HET). The closer-in alternative to stored
LH₂/LOX, sharing the "make propellant on demand, no pressurized tank" principle with the
PuffSat fine-control thrusters.

**Effervescent (carbonation) atomization**:
Dissolving CO₂ into the icy PuffSat's meltwater so exsolving gas helps shatter it into
droplets on release, supercharged by the vacuum pressure ratio. A speculative assist that
trims the micro-explosive load, viable only where carbon is abundant (icy moons such as
Ceres and Phoebe), not on the carbon-poor Moon. Clathrate storage is rejected: its
endothermic, self-preserving dissociation releases gas too slowly for millisecond
atomization and over-pressurizes the liner if it dissociates while confined.

**Centrifugal stirring geometry** (`sec:spherical_water_thermal`, `sec:tethered_ring`):
Which convection architecture a spinning water body needs depends on whether it is
centered on the spin axis. A **centered** body (the baseline 100 kg sphere, and the hub
bag of the tethered ring) sees `omega^2 s` pointing cylindrically outward, which vanishes
along the whole spin axis. Its coldest surfaces, the spin poles, sit exactly on that null,
so they cannot be stirred and are instead prevented from getting cold with aluminum-out
low-emittance caps. An **off-axis** body (the ten ring bags at R = 2 m) sees a nearly
uniform `omega^2 R` outward, varying only ~6.5% across a 0.129 m bag and vanishing nowhere.
Its permanently dark caps (facing along the spin axis) then sit broadside to the field,
which is a side-heated cavity with no critical Rayleigh number, so it convects at any dT
and needs no polar caps. Off-axis bags are also stirred ~12x harder at the same spin rate (`omega^2 R` at 2 m against
the volume-mean `omega^2 <s>` = 3*pi*a/16 = 0.17 m inside a 0.29 m sphere).
Rests on the bags co-rotating rigidly with the ring. **Co-rotating means one turn per lap, same
face to the hub: tidally locked in geometry, like the Moon to Earth, though by hardware rather
than by tidal friction.** Circling the axis and spinning about one's own center are separate
motions; the spoke compels only the first. Locked to the HUB is fine (the Sun still sweeps past
once per rotation, and the flux-average argument shows the inward and outward faces collect
identical mean flux anyway). Locked to the STARS is the failure, since that bakes one hemisphere.
A spoke ending at a single point pulls
through the bag's center and exerts zero torque, so a bag is torque-free and simply keeps the
spin it was deployed with. The failure is spin-up after the spokes are taut: the bags never
start turning, stay fixed in inertial space while orbiting the axis, and park one bumper
hemisphere in permanent sun (~150 C) with the other permanently dark, which kills the
light-and-shade cycling the thermal balance needs. Fix is a 3-line bridle per spoke, which
only ever carries spin-up and disturbances, never a steady load.
_Note_: centrifugal gravity is always perpendicular to the spin axis, so the
Chandrasekhar `g || Omega` rotational suppression of onset never applies to either case.
But that only frees the *threshold*, not the *speed*. At omega = 1 rad/s the Ekman number is
~7e-6 and the Rossby number ~0.02, so Coriolis dominates: convection organizes into columns
aligned with the spin axis, columnar onset sits orders of magnitude above the plane-layer
1708 (margin of tens, not tens of thousands), and overturn is minutes to tens of minutes, not
the tens of seconds a non-rotating free-fall estimate gives. Still fast against a 15 d coast.
Bonus: axis-aligned columns carry little flow *along* the axis, a second reason the spin
poles of a centered body are the worst-mixed points.
_Sun-angle independence (off-axis only)_: an off-axis bag stays side-heated at **every**
Sun angle, not just at the baseline perpendicular attitude. Decompose the Sun direction in
the bag's co-rotating frame: the component along the spin axis is constant, and the
in-plane component turns once per rotation. Averaging the Sun *vector* is not the argument,
since a facet of normal n absorbs as `max(0, n.s)`, which is nonlinear in s. Average that
instead: over one rotation s sweeps a cone about the spin axis, so the mean depends on n only
through its angle to that axis. The bag's outward and inward faces share that angle, so they
collect identical mean flux and no mean gradient forms along the field. Verified numerically
to 1e-11 across Sun angles 0, 0.6, pi/2 rad.
The stagnant case, a hot cap parked on the "ceiling" with warm fluid buoyantly stuck, would
need the Sun over the bag's inward-facing cap, and that direction sweeps a full circle in
inertial space once per rotation, so no fixed source can sit there. Only the **centered**
hub bag can get a permanently stagnant hot cap, and only when the axis points at the Sun.
_Sun at the hub's equator is the good case_: the hub bag straddles the axis, so it has its
own field, zero on the axis but rising to omega^2 a = 0.13 m/s2 at its equator (about 0.45x
the 100 kg body, 26x weaker than a ring bag). In the thermal attitude the Sun sits in that
equatorial plane, heating lands where the field is strongest and sweeps once per rotation,
warm water at the rim is hot-at-the-bottom and overturns, and the cold poles are handled by
the aluminum-out caps. Only the axis-at-Sun attitude is bad. Do NOT say the hub bag has no
centrifugal drive; the drive vanishes only ON the axis, not throughout the bag.
_How bad is that cap_: bounded by transient conduction, not steady state. The cap is stuck
because warm water floats toward the axis and the sunlit pole already sits on the axis.
Steady conduction would give ~33 K, but that is never reached: crossing the bag takes
a^2/kappa = 32 h against a 3 h hold, so heat stays in a sqrt(kappa t) = 4 cm skin and the
surface rise is 2q sqrt(kappa t/pi)/k. That is 6 K on the lit-hemisphere mean
(76 W/m^2) and 11 K at the sub-solar point for a cos-theta distribution. Both ignore the
vapor-space heat pipe and the ~0.5 W/K by which net intake falls as the cap warms, and the
cos-theta case is pessimistic since the water sees the bumper's inner face, not the Sun.

**Thermal attitude vs impact attitude** (`sec:tethered_ring`, `sec:spin_reorientation`):
The two directions the ring's spin axis is asked to hold. The **thermal attitude** is
perpendicular to the Sun-line, wanted by centrifugal stirring. The **impact attitude** is
along the closing velocity, wanted so the ring plane arrives square to the pusher plate.
Mission geometry decides whether they agree; worst case is 90 deg apart. Resolution: hold
the thermal attitude through the coast, re-point in the last hours. Cost of the worst case
is ~63 N.s, an equivalent 0.63 m/s on the 100 kg assembly. Firing time depends on how the
400 mN of `sec:fine_control_thrusters` is read: it is a whole-vehicle drag figure, so the
conservative split is 200 mN per end, a 5 N.m couple, 150 rotations, 942 s. Sizing each
package for the full 400 mN halves that to 471 s. Impulse and propellant unchanged either way.
Against the propellant: the drag leg of `sec:estimate_cold_gas` is only 18 N.s before margins
(20 mN x 300 s + 400 mN x 30 s), so the re-point is ~3.5x that leg; the 500 g tank holds
123 N.s at the pessimistic Isp = 25 s and 211 N.s at the flown 43 s, so the re-point is about
half the tank on the first figure and under a third on the second.
_Key scaling_: `dv = 2 sin(theta/2) * omega * k^2 / r`, where `k` is the radius of gyration
and `r` the thruster moment arm. Cheap only because the water stays compact at R = 2 m
while the thrusters ride at the 25 m tether bundle's ends (r = 12.5 m). Putting the same
100 kg out at 25 m radius instead costs ~41 m/s on the arc formula the appendix actually uses
(an earlier note said 37 m/s, which was the chord lower bound), which is why that variant is
not the architecture.

### Energetics and sensitization

**Chemical gassing (nitrite gassing)**:
Sensitizing an emulsion explosive by injecting sodium nitrite (NaNO₂), which decomposes in
the acidified aqueous phase and nucleates nitrogen bubbles in situ. Those bubbles are the
**hot spots**. The canonical sensitizer for the PuffSat emulsion of `sec:explosive_puffsat`,
because it is added late in flight, which is the safety property line 230 already claims.
_Avoid_: "sodium nitride" (Na₃N, a different and essentially non-existent compound, and not
what any energetic formulation uses); confusing it with sodium azide (NaN₃), which
`sec:cold_gas_generators` explicitly rejects for its silicate slag.

**Hot spot**:
A small gas-filled void that heats by adiabatic compression when a shock passes, initiating
the surrounding matrix. Must contain a **non-condensable** gas. A void filled with water
vapor condenses under compression instead of heating, so it is a poor hot spot even at the
correct void fraction. This is the constraint that sets the charge fill pressure.

**Charge fill pressure (~5 kPa)**:
The explosive PuffSat's emulsion is held a few kPa above vacuum, not at one atmosphere and
not vacuum-referenced. Chosen as the lowest pressure keeping bubble contents nitrogen- rather
than steam-dominated: the supersaturated AN phase sits near 1 kPa of water vapor at 290 K, so
5 kPa is ~80% nitrogen, and ~94% if the charge runs at 273 K. Stays inside line 232's "very
thin layers" (membrane stress `Pr/t`), where a full atmosphere would demand a real pressure
vessel. Nitrite dose scales down with pressure, which is the same dose-against-head
calculation mining already does down a borehole, extrapolated the other direction.
_Avoid_: "low vapor pressure environment" for the flight condition. Vapor pressure is a
property of a liquid at a temperature. The environment is low **ambient** pressure, and the
mechanism runs the opposite way from what that phrase suggests.

**Sensitizer-set thermal band (273--300 K)**:
The explosive PuffSat's thermal-trim target, squeezed from both sides by the gassing
chemistry. Below 273 K the nitrite reaction is too slow to finish inside the pre-intercept
window and the supersaturated ammonium nitrate phase risks crystallizing out. Above 300 K
aqueous vapor pressure crowds the nitrogen fill and the matrix coarsens. Held passively by
the louver of `sec:louver_thermal_trim`, which currently lists a target for every variant
*except* the explosive one. Means colder is **not** strictly better for a gassed charge,
qualifying line 232's reflective-liner argument.
_Citation status (checked 2026-09-13)_: Kramarczyk et al. 2022 (`emulsion_tutorial`, mirrored at
PMC9318116 because mdpi.com refuses automated clients) supports only the direction. Nitrite gassing
"is strictly dependent on the temperature of the components", and matrix aging is ammonium nitrate
crystallisation, which elevated temperature promotes. It states neither 273 K nor 300 K, so the
band's numbers stay uncited, and `sec:growth_wave_release` frames its 273-300 K coast band from
water's freezing point and NIST vapor pressure instead. Maranda 2025 (`maranda2025comprehensive`,
read in full from a user-supplied PDF, 2026-09-13) gives no band either. Its only temperature data
for gassing are Mishra et al. 2018 (Geotech. Geol. Eng. 36:89-94, doi 10.1007/s10706-017-0308-7):
sodium nitrite gassing at 31, 47 and 70 C, slower and less complete at 31 C (density still falling
at 25 min and settling 25 min later, minimum 1.14 g/cm3) than at 47 or 70 C (settled by 20 min,
0.92 and 0.94 g/cm3). Nothing is measured at or below 300 K, so the literature supports "gassing
slows as it cools" but neither the 273 K floor nor the 300 K ceiling. Its crystallisation passages
concern shock desensitisation, not storage temperature. The PDF prints "31 C" as "3 C 1" once.

**Isobaric charge (low-gravity advantage)**:
In free fall the charge has no hydrostatic head, so bubble size, density, and sensitivity are
uniform throughout. A 10 m borehole carries ~137 kPa of head and must be dosed against depth.
Holds to within a few percent for any acceleration below ~0.01 g; near 0.04 g the gradient is
back to 10%, so a fast-spinning variant needs rechecking. The paired cost is **mixing**: an
emulsion matrix is a yield-stress paste (~100 Pa) that neither convects nor settles, so
gassing must happen during a chamber-to-chamber transfer where shear distributes the reagent.
Buoyancy itself is a non-issue at this timescale. Stokes creaming of a 100 µm bubble in
50 Pa·s matrix is 0.6 µm/s at *full Earth gravity*, or 2 mm over the whole gassed window.

**Bubble populations (four, do not conflate)**:
The paper uses "bubble" for four distinct things doing different jobs.
(1) **Gassing bubbles**, nitrite-generated N₂ in the emulsion, are hot spots that initiate the
explosive (`sec:explosive_puffsat`).
(2) **Cavitation bubbles**, pre-formed gas-filled plastic spheres in the bulk water, shape what
the shock does to the water and cap droplet size (`sec:icy_puffsat`, line 239).
(3) **Effervescent bubbles**, exsolving dissolved CO₂, stretch ligaments during late breakup
(see **Effervescent (carbonation) atomization**).
(4) **Crevice nuclei**, gas trapped on unwetted foam-strand surfaces, seed cavitation in the
water (line 245).
(1) initiates the charge; (2), (3), and (4) act on the water after it fires.

### Materials

**Halogen-free vaporizables rule**:
Any material expected to vaporize, decompose, or ablate in flight, ice-wire coatings, the
airlock's sacrificial plastic, and (see **Second-surface radiator skin** below) balloon
PuffSat outer skins, must be halogen-free, no fluoropolymers (PTFE/FEP/Teflon) or other
halogenated plastics. Rationale, stated twice already in the paper for other components:
halogenated combustion/decomposition products are toxic in the near term (HF,
perfluoroisobutylene-family compounds) and persistent in the long term (PFAS chemistry),
and the paper's own fleet-scale argument for aluminum reentry debris (small per-event,
real in aggregate at billions-of-disposals cadence) applies at least as strongly here.
Prefer polyethylene (airlock plastic) or polyimide/Kapton (thermal-control skins) even
where a fluoropolymer would otherwise be the obvious choice for UV durability.
_Avoid_: FEP Teflon or any PTFE-family polymer anywhere in flight hardware that vaporizes
on orbit or on impact.

**Second-surface radiator skin** (superseded by **passive louver thermal trim**, `sec:louver_thermal_trim`):
The formerly-resolved thermal-control construction for balloon/water-bag PuffSat outer skins: a
clear, halogen-free, UV-tolerant polymer (Kapton, matching the paper's existing JWST
sunshade citation) faces the sun, with aluminum vapor-deposited on its *inner* face rather
than the outer one. Sunlight still reflects off the aluminum (low solar absorptivity
preserved), but the surface radiating to space is the polymer's own, with IR emissivity
around 0.6–0.8 versus bare (first-surface) aluminum's 0.02–0.05. This fixes an
unfavorable α/ε ratio: an isothermal sphere with bare first-surface aluminum (α≈0.1–0.2,
ε≈0.03–0.05) equilibrates near 330–450 K at 1 AU, at or above water's boiling point,
independent of any internal conduction scheme. The second-surface construction drops that
estimate to roughly 186 K, trading an overheating problem for a large cooling margin that
can be dialed back down (partial coverage, material choice) rather than fought from a
deficit. Kapton's UV durability is worse than FEP's over a multi-year mission, but a
PuffSat's exposure is a multi-day coast, not years, so the margin FEP would buy is likely
unnecessary. Not yet backed by a citation for Kapton's or aluminum's exact α/ε values;
flagged for verification before this goes in the paper.
_Avoid_: "metallized skin" without specifying which face carries the aluminum,
first-surface (outward-facing metal) and second-surface (metal on the inner face of a
transparent polymer) give very different emissivity and are not interchangeable.

**Passive louver thermal trim** (in paper, `sec:louver_thermal_trim`, replaces **second-surface
radiator skin** above):
The resolved thermal-control mechanism for all PuffSat variants (icy/water, LOX, balloon), each
at a different target temperature. A movable louver flap adds fine control on top of a body's
baseline reflective coating, driven by one of two passive, self-triggering (no electronics)
actuator technologies: a bimetallic strip, with real flight heritage from Pioneer 10/11's
louvers and Goddard's Dellingr CubeSat, or a nitinol shape-memory wire drawable to single-digit
micron diameters. The actuator senses the PuffSat's own body temperature rather than the flap's
sun-facing side, so a short pull cable separates actuator from flap instead of integrating them.
Both actuator and flap stay light enough, the wire especially so, that neither is a major
shrapnel risk against the pusher plate on its own; a spin-stabilized PuffSat can additionally
reel the whole assembly clear on its tension tether before impact (see **spinning tethered
pair**, `sec:spinning_tension_detail`). Thermal trim also simply stops in the last ~10 minutes
before impact: extended flaps add drag that perturbs the terminal trajectory at low altitude,
and unshaded absorption over that interval only raises a water body's temperature by a few
tenths of a kelvin, negligible against the margin already banked.

### Straw Way vacuum pumping (`sec:vacuum_tube_details`)

**Straw Way wall stack**:
Metallized plastic carrying a roughly 100 nm aluminum inner layer, sized for mass rather than for
vacuum performance (settled 2026-08-19 grill).
_Avoid_: heavy-metal liner, tantalum liner (see Flagged ambiguities; tantalum is not merely
unnecessary here, it breaks the pumping mechanism).

**Reflector skin**:
A few nanometers of iron over the projectile nose, present so that argon has something heavier
than itself to bounce off. Argon is 40 amu, so it cannot backscatter from carbon (17.5 deg maximum
single-collision deflection), oxygen (23.6), aluminum (42.5) or silicon (44.7). Iron, titanium,
calcium, tantalum and tungsten all permit backscatter.
_Avoid_: conflating with the **high-Z cap** of `sec:solid_PuffSats`, which exists for opacity;
defaulting to tungsten (iron is cheaper, and its lower `E_d` costs only window ceiling).

**Displacement threshold (`E_d`)**:
The minimum energy an incoming atom must hand a lattice atom to knock it permanently out of its
site. Below `E_d` the incoming atom bounces off the lattice acting collectively; above it, the
atom displaces its way in. Orientation-averaged values: Al 25 eV, C 30, Fe 40, Ta and W 90.
Directional minima run roughly 40% lower (Fe near 17-20 eV, Al near 16 eV), so every window edge
below carries that spread.
_Avoid_: treating `E_d` as a sharp cliff; it is a threshold with real orientation spread.

**Reflector window**:
The projectile-speed band in which argon reflects off the **reflector skin** and then implants in
the **Straw Way wall stack**. Its floor is set by the wall (the rebounding argon must clear
aluminum's `E_d`) and its ceiling by the skin (the incoming argon must *not* clear iron's `E_d`).
Argon transfers 96-97% of its energy head-on to either Al or Fe, so both edges are sharp in speed:
**6.2 km/s to 14.1 km/s** for an iron skin, rising to 27.2 km/s for tantalum or tungsten. Earth
escape speed at the 200 km interception altitude is **11.01 km/s**, so every bound-orbit arrival
sits inside the iron window automatically, with 28% of margin, and needs no per-source analysis.
Direct interplanetary arrivals do not: Ceres Hohmann lands at 12.70 km/s (inside), Jupiter prograde
Hohmann at 14.09 (at the edge), Saturn at 15.08 (outside iron, inside W).
_Avoid_: quoting the ceiling as a hard number without the `E_d` spread; taking iron's directional
minimum drops it to about 10 km/s, which would put the 11 km/s case just outside.

**Captured-either-way (the claim the paper makes)**:
The robust form of the pumping argument, chosen over the window itself because it survives the
`E_d` spread. Argon is removed from the tube on both sides of the reflector ceiling, only by
different pumps. Below it, argon reflects and implants about 1.5 nm into the aluminum wall. Above
it, argon displaces skin atoms and buries itself in the projectile, which carries it out of the
tube. **Both outcomes occur at every speed** (settled 2026-08-19): backscatter off a heavy cap is
kinematically allowed at any energy, and sub-threshold trapping in the skin happens at low speed
too. Closing velocity shifts the odds between the two, it does not switch between them. The single
genuine failure mode is falling below the **floor**, where the rebound is too soft to enter either
material and the argon rattles around indefinitely. That floor corresponds to a drop from about
3250 km apogee, which nothing in the architecture approaches.
_Avoid_: presenting the two regimes as success and failure, or as mutually exclusive. Reflection
coefficients are probabilities, not switches.

**Noble-gas ladder**:
Which NEG-immune gases the projectile mechanism can bury. Two criteria, and they split the gases
differently. By **displacement** (clearing aluminum's `E_d` on rebound) the minimum projectile
speeds are Xe 4.0 km/s, Kr 4.4, Ar 5.6, Ne 7.8, He 25.9, so only helium fails below Earth escape
speed (11.01 km/s at the 200 km interception altitude). But displacement is the wrong criterion
for a small atom, which can enter **interstitially** without moving anything. Against aluminum's
59 pm octahedral site, He (31 pm) and Ne (38 pm) fit; Ar (71 pm), Kr (88) and Xe (108) do not.
So Ar/Kr/Xe must displace and the `E_d` criterion governs them, while helium has a second door.
_Avoid_: calling helium capture impossible below 25.9 km/s (see Flagged ambiguities; corrected
2026-08-19). The `E_d` criterion bounds displacement, not entry.

**Rebound ceiling (`2V`)**:
Reflection off a body moving at `V` bounds the rebound at `|v_out| <= 2V + |v_in|`, and that bound
does not compound. After one hit an atom moves down-tube faster than the projectiles, so it cannot
be overtaken and struck on the nose again; the next encounter is with a receding tail, which slows
it. Reversing axially needs wall bounces, and those outnumber projectile hits about 66 to 1 even at
1 ktonne/s, so accommodation drains energy faster than projectiles add it. A 4000-atom Monte Carlo
over 10 s peaked at 12.2 eV against helium's 55.6 eV requirement.
_Avoid_: appealing to the tail of the velocity distribution to rescue helium. Thermal spread needs
a 38-sigma tailwind; there is no Fermi-style ratchet to supply the rest.

**Blunt-nose condition**:
Argon reflects specularly, so a local surface normal at angle `theta` to the flight axis returns it
at `2 v cos(theta)` and `cos^2(theta)` of the energy. Wall implantation therefore needs the normal
within about **59 deg** of the axis, i.e. a cone **half-angle above about 31 deg**. A hemispherical
nose delivers about 74% of its swept argon above threshold; a slender needle delivers none. Costs
nothing, since these projectiles transit in hard vacuum.

**Sweep-limited pumping speed**:
`(mdot / projectile areal density) x tube length x capture probability`. Independent of projectile
size, since halving the projectile doubles the count. At 1 kg/s of traffic and 1% capture it is
10^3 L/s, a large turbomolecular pump; at the 1 ktonne/s of `sec:death_star` it is 10^9 to 10^11
L/s. Argon crosses a 3 m bore thermally in 7.5 ms, so successive projectiles sample a fresh draw
rather than re-sweeping a cleared channel. Rate is not what limits this mechanism.

### Lunar disposal (`sec:handling_space_debris`)

**Disposal package**:
The dry-mass remnant of a spent PuffSat, routed to Earth escape in the recommended
Earth-delivery architecture or to a disposal site in the later lunar option.
_Avoid_: waste, garbage, trash, debris (reserve **debris** for the ejecta it throws).

**Disposal site**:
One of a handful of fixed lunar impact points, spread in longitude so one always sits near the
low-$\Delta v$ approach geometry as the Moon rotates.

**Ejecta trap**:
A roofed disposal site (sintered enclosure or lava tube) whose small aperture subtends a narrow
cone from the impact point.
_Avoid_: baffle, shield. Contrast with **open pit**.

**Open pit**:
An unroofed disposal site, natural crater or excavation, whose rim blocks ejecta launched below
$\arctan(H/R)$ and whose slope relaxes to the 35° angle of repose if unbonded.
_Avoid_: open crater, baffled crater.

**Latitude separation**:
Siting disposal at the lunar equator while settlement stays polar, so 2729 km of arc separates
them.
_Avoid_: geographic separation, polar standoff, antipodal siting (the separation is 90°, not 180°).

**Pole-reach threshold**:
1.53 km/s, 64% of lunar escape speed, the slowest ejecta that can fly equator-to-pole; raised to
1.57 km/s by a 35° rim, and to escape (route closed) by a 67° one.

**Azimuth window**:
The ±5° of launch azimuth about the meridian that reaches latitude 85°+ from an equatorial site,
5.6% of all azimuths; the actual protection **latitude separation** provides.

**Fast tail**:
The ejecta mass fraction launched above the **pole-reach threshold**, the only material that can
reach a polar settlement at all.

### Heliocentric disposal, Jupiter cycle (`sec:jupiter_only_growth`)

**Heliocentric package**:
The dry-mass remnant shed by a Jupiter-cycle PuffSat at the Earth encounter. It keeps the
PuffSat's incoming orbit almost unchanged, because at 60--69 km/s Earth's gravity barely bends it
and the discard kick is metres per second: retrograde, Jupiter-crossing, perihelion *inside* 1 AU,
aphelion at or beyond Jupiter, period 5--9 yr. The Earth encounter is a crossing, not a tangency;
the package arrives with a large inward radial component and continues to a perihelion well below
1 AU. Exact $q$, $Q$, $P$ not yet pinned from the companion repo.
_Avoid_: **disposal package** (the Earth-delivery remnant; the
heliocentric one is never disposed of), **debris** (reserved for lunar ejecta), "widely dispersed
debris".

**Dispersal ratio**:
The volume argument that excuses the Jupiter cycle from the disposal machinery the LEO cycle needs.
LEO packages stay gravitationally bound inside a shell of order $10^{21}$ m³, the same volume
satellites occupy. Heliocentric packages are unbound and spread through a torus of order
$10^{35}$ m³, about $3 \times 10^{14}$ times larger. That ratio, not the word "dispersed", is the
argument.

**Satellite-collision metric**:
The hazard the heliocentric package population is judged against, chosen 2026-08-11 over two
rejected alternatives (Earth-impact hazard, which is a harmless 70 km/s meteor, and upper-
atmosphere metals loading). At $10^8$ t/yr of PuffSats and a 1% dry-mass fraction, so $10^6$ t/yr
and ~4 billion packages a year, a century of accumulation gives ~$7 \times 10^{-24}$ packages per
m³ near 1 AU: one hit per $10^9$ years on a 100 m² spacecraft, ~0.04 hits/yr across the whole
in-transit fleet. Ignoring the population is the baseline.

**Jupiter phasing**:
The optional route that clears the population instead of ignoring it. The orbit already crosses
5.2 AU twice a revolution, so this is a *timing* problem, not a shape problem, and timing is set by
orbital energy. The burn therefore belongs at **perihelion**, not apoapsis: $\Delta E = v \cdot
\Delta v$, and the package moves 9--18x faster at perihelion than at aphelion. Target is Jupiter's
gravitationally focused capture disk, ~205,000 km radius at a ~22 km/s $v_\infty$, so arrival must
land inside a ~6 hour window.
_Avoid_: "phasing burns at apoapsis" (imports the wrong folklore; apoapsis is cheap for changing
perihelion and plane, not period).

**Sunlight trim**:
The propellantless actuator for **Jupiter phasing**. Sunlight only pushes outward, so a fixed area
cancels itself over a symmetric pass; asymmetric deployment between the inbound and outbound legs
does not. A single flap, of the kind `sec:louver_thermal_trim` already flies, gives a 250 g package
at 0.08 m²/kg about 7 m/s of radial impulse per deep perihelion pass, worth ~3--4 m/s of tangential
perihelion burn and ~5 days of Jupiter-arrival shift. Two orders of magnitude more authority than
needed, so the design problem is throttling it down. Must be **commanded**, not passively
hysteretic: a one-way drift only reshuffles a phase sampling that is already near-random at ~80°
per revolution, so it concentrates no probability on Jupiter and collapses back into ignoring the
population.

### Staged crewed launch (`sec:periapsis_challenges`, closing paragraph)

**Staging carrier**:
The unmanned vehicle that holds *undeployed* PuffSat mass between a Parker-return delivery and the
crewed launch it will feed. It is the "unmanned payload" of the closing paragraph of
`sec:periapsis_challenges`, named. Being uncrewed, it absorbs the full 3.7 g of an 11 km/s solar-dive
push, which is the whole point of staging.
_Avoid_: depot (implies a fixed station), tanker, tug.

**Staging ellipse**:
The bound Earth orbit on which a carrier holds PuffSat mass before delivery.
In **escape delivery**, its distant apogee is the injection point; the delivery
hyperbola is a separate trajectory.
_Avoid_: assuming that staging and encounter share one unmodified ellipse. The
50 km by 150,000 km orbit remains a reference in the existing carrier and tracker
calculations, not the recommended escape-delivery trajectory.

**Arrival-declination floor**:
The lowest inclination a **staging ellipse** can be given for free, equal to the declination of
the solar-dive carrier's incoming hyperbolic asymptote. Choosing where perigee falls around that
asymptote selects the inclination at zero cost, and the same PuffSat collisions that deliver the
boost do the aiming, so upstream aiming beats a plane change. Decided 2026-08-12. Solar-dive
returns run near the ecliptic, so the floor sits near the 23.4° obliquity: every inclination from
there up is free (Cape Canaveral 28.5°, Baikonur 51.6°), and near-equatorial ones are not
(Kourou 5.2°). The paper should state the constraint rather than leave a reader to find it.
_Fallback, priced_: turning the plane at apogee costs `2 v sin(Δi/2)` at v = 0.45 km/s, so 218 m/s
for 28°. Negligible on the 10 t **tracker platform** (~0.6 t) and expensive on a loaded carrier
(~6% of an 850 t wave, ~52 t, every delivery). The asymmetry is the point: let the platform turn,
never the carrier.

**Perigee arming**:
Dropping the parked carrier's perigee from its drag-free parking value back to the 50 km deployment
perigee when a crewed launch is scheduled, and raising it again after. About 31 m/s each way at
apogee, because the carrier is crawling at 0.45 km/s there. This is the "very small rocket" the
Lagrange proposal wanted, and it is small only because the carrier never left the ellipse.

**Storage interval**:
Months, worst case ~0.8 yr, set by the **re-intercept cycle floor**: solar-dive mass arrives in waves
about 0.82 yr apart while crewed launches draw it down continuously. Decided 2026-08-12. It is the
number that binds lunisolar perigee drift, propellant shelf life, and cryogenic boiloff.

**Storable PuffSat**:
The variant qualified to sit in a **staging carrier** across the **storage interval**: water-ice or
ANFO fill, cool gas generator thrusters (`sec:cold_gas_fluid_choice`, line 419), no 60% peroxide
bipropellant and no LOX fill. Decided 2026-08-12. It retracts, for staged flights only, the line 424
premise that "PuffSats are single-use and operate for only half of a single orbit", which is what
licensed the paper to ignore shelf life everywhere.
_Rationale_: ice and ANFO keep indefinitely; airbag generants (guanidine nitrate with basic copper
nitrate) are qualified for ~15 yr of thermal cycling and sit *unpressurized* until fired, so the
storage phase carries no pressurized tank at all. Peroxide is excluded because the paper itself names
"catalytic decomposition and oxygen buildup in a closed volume" as the governing in-flight hazard,
which over months is a slow loss of oxidizer. LOX is excluded because holding 60--80 K through ~50
perigee passes of Earth albedo and IR is a different problem from holding it at 1 AU.
_Sustained-flow debt, discharged_: line 395 makes sustained flow, not total impulse, the binding
cold-gas requirement across the 300 s drag pass, and a gas generator is a one-shot device. The
T³µPS architecture already cited resolves this: generators charge a **plenum** and the plenum meters
sustained flow, firing more generators as pressure falls. The pressurized volume then exists only
during the half-orbit of use, never during storage, which preserves the exact property the storage
case wanted.
_Open_: belt dose. The **staging ellipse** crosses the Van Allen belts twice per 2.7 d period, so a
five-month park is ~100 crossings against deliberately cheap electronics. The mitigation is that
stowed PuffSats are shielded by the carrier hull and by each other, so only the outer layer of the
rack takes full dose. Unsized.

### Nuclear thermal departure (`sec:ntr_departure`)

**Nuclear thermal departure** (priced 2026-09-22): replacing the walled departure chamber with a
nuclear thermal rocket (NTR). Reference engine is Borowski's DRA 5.0 Pewee-derived 25 klbf:
906 s, 12.5 kg/s, engine T/W 3.5, 93% HEU, ~560 MWt; tank 0.205 kg per kg LH2 (DRA drop tank).
Pessimistic HALEU row: T/W 1.5 (GA reactor-only cap 3500 kg at 57 kN). All priced on the
companion's synodic-lock model (`fly_and_park`), which charges no projectile stream. That omission
is correct for the reactor and is added by hand for the chambers. Probes: `todos/ntr_ledger.py`,
`todos/methane_vs_ntr.py`, `todos/walled_10kK_vs_ntr.py`, `todos/breakeven_h.py`,
`todos/coupling_breakeven.py`, `todos/h2_decompose.py`.

**The reactor cannot burn in minutes.** Matching the chamber's 320 s burn needs engines weighing
37% of the stack. Best burn is 42-53 min, costing ~600 m/s (3S) to ~900 m/s (2S) of finite-burn
loss. The engine is expended: the cycle orbit is built to return to Earth, so a retrieved
reactor would bring an irradiated core back to a 600 km periapsis every cycle.

**Headline (10,000 K walled chambers at 200 m^3, retrieval free):** reference NTR 2.176 yr (3S, with the kick);
hydrogen 2 m^2 1.646 yr (2S), methane 2 m^2 1.763 yr (2S); at the 7 m^2 reference throat
hydrogen 2.027, methane 2.084, water 2.243 (loses). Ties with the reference reactor: retrieval
4.0% / 2.0% at 7 m^2 and 13.9% / 10.1% at 2 m^2 (H2 / CH4); coupling `φ` 0.957 / 0.969 at
7 m^2 and 0.843 / 0.846 at 2 m^2. Water 2 m^2 ties at 5.3% retrieval, `φ` 0.901.

**Hydrogen's edge is the clock, not the mass.** Per cycle the reactor grows more (2.84x on 3S
against hydrogen's 2.51x on 2S). Hydrogen wins because its Isp affords the 2.18 yr 2S cycle.
Its ledger from true Isp down: 0.880 yr, +985 s debit 0.999, +projectiles (33% of batch, k = 7.77)
1.362, +tanks 1.646. Tank mass mostly cancels against the reactor because both carry LH2
(at tank 0.10: H2 1.481 vs NTR 1.933).

**Pre-ignition chemical kick** (Seth, 2026-09-22): the stack reaches periapsis at 10.63 km/s,
60 m/s under the 10.69 km/s escape speed at 600 km. A methalox kick (380 s, 1.6% of stack) adds
that 60 m/s first, so the reactor goes critical only on an unbound orbit. Meets the UN
"not critical before interplanetary trajectory" rule exactly. Costs the reference 0.2% in
doubling (2.171 -> 2.176). Kick failure leaves a cold fresh core, no worse than the pad.

**Nominal disposal: Jupiter impact** (Seth, 2026-09-28; supersedes the far-side flyby).
Separate after the burn; a storable thruster (not a reactor restart, the LH2 won't keep a year)
aims the stage into Jupiter. Checked against the companion's `fly_and_park` phase grid at
`e384232` (probe `todos/ntr_jupiter_impact.py`, run with PYTHONPATH at a companion clone): 3S cycles with a ~5.39 km/s burn
arrive at v_inf 16.0-16.7 km/s after 415-434 d; capture radius
`R_J sqrt(1 + v_esc^2/v_inf^2)` = 3.7-3.8 R_J (v_esc 59.5 km/s at cloud tops). Two trajectory
families share that burn: perijove 1.6 R_J (aim point 4.8 R_J) and 4.3-4.5 R_J (aim 8.6-8.9 R_J).
Aim shift 81,000-367,000 km -> 2.3-10 m/s by linear drift over the cruise. The 2S lock skims
1.07 R_J and would need 0.3 m/s. Impact at ~62 km/s. Precedent: Galileo, 21 Sep 2003, with its
two Pu-238 RTGs (`nasa_galileo`). The old far-side / raised-perihelion sketch was never verified
and is dropped.

**Accident mode** (framing agreed 2026-09-22): failure mid-burn or before retargeting leaves an
Earth-crossing solar orbit. Earliest return is about one solar orbit (>1 yr), more likely years
to decades; per-pass hit probability not computed. Inventory is FULL, not "briefly irradiated":
16-21 MWd per engine. A year removes I-131 (8.02 d); Cs-137 (30.17 yr) and Sr-90 (29 yr) remain,
only ~a fifth gone after a decade. Entry at >= 11 km/s: mostly burn-up and high-altitude
dispersal, some fragments may reach ground (Cosmos 954 precedent).
_Avoid_: "we don't fire until past escape velocity" without the kick; "briefly irradiated";
"the decade makes it safe" (it clears iodine, not caesium/strontium).

**HALEU is the paper's position** (Seth, 2026-09-22). The UN 1992 HEU-only clause is read as a
radiological limit on actinides (plutonium breeding) from the Cosmos 954 era. Current policy
(SPD-6) runs on proliferation, where HEU is the problem. Bound on bred plutonium: at most ~22 g
per engine per burn (17-22 g U-235 fissioned), against the IAEA's 8 kg significant quantity.
Cosmos 954's ~90% enrichment is **not** cited: only Wikipedia/Grokipedia/enthusiast sources found.

**Scale, not category** (Seth, 2026-09-28): the reactor is no longer rejected on waste. The
million-year repository argument (commit `4901b45`) compared categories, not activity. Per engine
(16-21 MWd, 4.3-5.7e22 fissions, IAEA yields Cs-137 6.22%, Sr-90 5.73%): ~2-2.6e12 Bq of each,
100-140 Ci together. Chernobyl Cs-137 85 PBq (`unscear2000annexj`) = 30,000-40,000x; SNAP-9A
17 kCi Pu-238 (`hardy1972snap9a`) = >100x; one burn ~1/50,000 of a 3 GWt reactor-year. What
remains: per-cycle failed-burn risk (not computed) and licensing/public trust.
**HALEU is required** (Seth, 2026-09-28: "not highly enriched fuel"): the T/W 1.5 rows
(2.150 / 2.526 yr) are the reactor we would fly; the 93% rows are the published reference only.
**Reactor status:** live alternative departure device, not rejected. Walled chamber stays the
baseline. Open: failure-and-return probability, alongside chamber retrieval pricing.
_Avoid_: "the reactor fails on waste"; "million-year standard" as a disqualifier.

**Framing, 2026-09-22:** the reactor was first written as a "floor" under the pulsed nozzle,
against the two-wave chain's idealized water magnetic nozzle (tie at chain recovery ~0.48). Seth
redirected the comparison to the physical 10,000 K walled chambers, which flipped it to "close
competitor". Retrieval pricing is the next departure calculation.

### Pass-through X-ray pusher (`sec:pass_through_pusher`)

**Radiation case**:
The expendable heavy-metal shell around the pulse unit's lattice target. It re-emits the
collision's X-rays into the channel filler until they are absorbed. It is charged as spent
mass on every pulse, and its mass is the largest single lever on the pusher's specific
impulse (`tab:pass_through_isp`: 5040 s at 0 kg, 2930 s at 5 kg per kg of projectile).

**Hold time**:
How long the radiation case must keep the X-rays inside, together with the size of the
volume it has to enclose. In the baseline this is ~5 us around a 1.6 m x 0.4 m tube, set by
the disk's sweep through the lattice. ICF cavities hold radiation for ns to tens of ns.
_Avoid_: "confinement time" (that term belongs to fusion plasma).

**Flash compression (goal of the magnetic variant)** (Seth, 2026-10-14):
The two-stage magnetic variant (an impactor in two pieces whose second piece crushes a
trapped field: flux compression or a z-pinch) is judged on whether it **shortens and shrinks
the X-ray flash so the case gets lighter**, not on brightness. The efficiency ceiling is low:
merged debris carries 1/(1+k) of the energy astern whatever mechanism runs inside, and the
baseline fireball already radiates 71% of the heat, so a perfect converter would add at most
~19% to the impulse. Price the variant assuming it radiates *less* than 71% and ask whether
the case savings pay for that.
_Avoid_: pitching the variant as "more efficient X-ray generation".

**Lead piece / trailing piece** (Seth, 2026-10-14):
The two halves of the two-stage impactor. The **lead piece** is small and only sets up the
crush (turns seed material into conducting plasma and traps flux). The **trailing piece**
carries most of the mass and does the crushing, so the main energy release, and the flash, is
the crush. The split is an **optimization variable**, not fixed. A full-energy first hit
would recreate the baseline's 5 us glow and leave the case as large as today's.
The field must lean on something, so the mass anchoring it takes the target's role and the
1/(1+k) astern share still applies.
_Avoid_: "first mass hits a similar mass" (that is the baseline collision, not the setup hit).

**Coaxial compressor** (Seth, 2026-10-14):
The generator stage of the magnetic variant. The rod joining lead and trailing pieces is the
inner conductor, a stationary sleeve on the pulse unit the outer. Seed current makes an
azimuthal field across the trailing piece's path; the trailing piece shorts rod to sleeve and
herds the flux into the far end, so current rises as the gap shrinks. 1 m stroke at 618 km/s
= 1.6 us, last 10 cm ~160 ns. Scale: 2500-5000 T at 5-20 cm radius needs 1-5 GA in the rod
(Z machine ~26 MA; 127 GJ vs Z's ~20 MJ stored).
_Avoid_: a solenoid wrapped around the flight path (axial field lines run along the piston's
motion and are not compressed by it).

**Generator and load**:
The flux compressor is the **generator** (projectile motion into current); a z-pinch is the
**load** (current into a short, small X-ray flash). They are series stages, not rival
designs. The lead piece's backward plasma is a **conductor** in the circuit, not the energy
source; it carries only the small lead piece's share.

**Pinch load and switch** (Seth, 2026-10-14):
The load is a dedicated **wire array** at the coax's far end, part of the expendable pulse
unit; its mass is tuned so it implodes as current peaks in the last ~160 ns. The **lead
piece** reaches the far end first and **closes the circuit** (rod tip to array and end wall).
(It also drives the first cascade stage; see **Seed cascade**.)
_Avoid_: using the lead piece's impact plasma as the load (uncontrolled mass and timing).

**Seed cascade** (Seth, 2026-10-14):
A flux compressor multiplies a seed; it does not create one. Single-stage coax gain is
~30-600 (600 nH at start, 1 m x 0.2 m sleeve x 1 cm rod; 1-10 nH load floor), so 127 GJ needs
a ~1 GJ seed per pulse. At ~54 pulses/s (illustrative: ~290 t arriving, 1 kg projectiles,
~1000 s periapsis burn) that is ~54 GW, so the ship cannot seed it; 1 MW aboard gives ~18 kJ
per pulse and needs total gain ~7e6. **Baseline: a projectile-driven cascade.** A small
ship-charged capacitor (~10 kJ) seeds a first stage driven by the **lead piece**, whose output
seeds the trailing-piece stage(s); ~3 stages at ~200x. The lead piece is therefore a working
first-stage driver as well as the circuit-closing switch, and its mass is set by that stage.
**Self-generated (Biermann) seed** fields from the lead piece's impact plasma are a possible
bonus, not the design. Gain per stage is the variant's make-or-break number.
_Avoid_: seeding from ship power; calling the lead piece "only a switch"

**Crowbar hand-off**:
How a cascade stage passes flux on. Stage *n*'s rising current fills stage *n+1*; at peak,
stage *n+1*'s piston shorts its own input ("crowbars"), trapping the flux, after which stage
*n* may vaporize harmlessly. Conditions: crowbar within a few tens of ns of stage *n*'s peak,
and a few cm (or an insulating barrier) between stages so dying-stage plasma (~100-200 km/s)
cannot short the next gap first. The **rigid core is the clock**: the lead-to-trailing
spacing on one projectile sets stage timing, and at 618 km/s 1 cm = 16 ns, so timing is a
machining tolerance, not an aim requirement.
_Avoid_: "rigid" in the structural sense; nothing carries load across the impact in a us.

**Inner conductor tube** (Seth, 2026-10-14):
The coax's inner conductor is a **hollow, thin-walled aluminum tube a few cm in radius**
carried by the projectile (lead piece on its tip, trailing disk at its back). Current rides a
thin surface layer over ~1 us, so a solid core adds nothing. A 4 cm, ~0.5 mm wall tube is
~0.35 kg and sees ~5,000 T at 1 GA, against 20,000 T (~1,600 Mbar, crushed in the last
~100 ns) for a 1 cm solid rod that alone weighs ~0.85 kg. Its mass is working projectile
mass. It may collapse into the pinch at the end; flux lost to it is counted in stage gain.
Rejected: a stationary post on the pulse unit with a ring-shaped trailing piece (needs mm
aim; the tube needs cm).
_Avoid_: "thin rod" (a thin rod is neither light nor survivable at these currents).

**Annular propellant plate** (Seth, 2026-10-14):
The trailing piece pushes flux astern, so the pinch flashes at the coax's far (astern) end,
with the 0.4 m x 1 m sleeve between it and the ship. The small case wraps the pinch and an
annulus of filler; a **ring-shaped propellant plate** around the sleeve's far end faces
forward. The jet arrives as a ring, which suits the ring ship's clear bore; its uneven feed
of the pusher plate is priced as a loss factor, not a rejection. Rejected: routing current
through a radial line to a load ahead of the coax (added inductance cuts gain).

**Anchor mass**:
What the compressed field rests against: the coax's astern end wall, doubling as the case's
astern wall. The field pushes the trailing piece forward and the anchor astern equally, so
the anchor plays the baseline lattice target's role in the k/(1+k) rule (k = 2: 67% of the
energy available to the field, 33% leaving astern at 206 km/s). It **replaces** the 2 kg
lattice; it does not remove it. Case savings must come from the rest of the case.
_Avoid_: "free" anchor; the mass moves, it does not disappear.

**Chain efficiency and the break-even** (scratch calc, 2026-10-14, `todos/pinch_breakeven.md`):
Chain efficiency = field-available energy reaching filler+propellant motion (baseline
0.71 x 0.80 = 0.568). The variant clears the 2650 s bar easily (eta ~0.15-0.27), but to match
the baseline's **projectile bill** it needs eta 0.44-0.58 across a 0.25-2 kg case and
0-3.4 kg sleeve, about 86% per hand-off. **Case mass is a weak lever on the bill**: even a
free case cuts the baseline's bill only 24% (0.133 to 0.101 kg/kg at the bar), because
impulse per projectile goes as sqrt(E x mass). Flash compression buys specific impulse;
projectiles are bought with chain efficiency.
_Avoid_: claiming the magnetic variant saves projectiles because its case is lighter.

**The pinch at sub-blackbody closing speeds** (Seth's framing, 2026-10-14; `todos/pinch_150.py`):
In the head-on pass-through the merged fireball recedes astern at v/(1+k), so gas cannot
carry its heat upstream to a plate on the ship side (the ray-count ceiling is 31.2% even at
k = 7.06, less at k = 2); **light is the only upstream carrier**. Below ~600 km/s the
fireball is too cool to radiate (at 150 km/s ~470 eV per C atom, kT ~40-50 eV, T^4 output
~5e4x weaker), so the pinch is the *only* X-ray source there, and its fields fall to
600-1,200 T (demonstrated flux-compressor range). But at most k/(1+k) of the energy ever
reaches the field (30% of the impactor's energy at eta 0.45), and Isp falls with closing
speed whatever the converter: 530-1,120 s at eta 0.1-0.45 (0.25 kg case, no sleeve),
400-840 s with a 1.7 kg sleeve. That is the band of the walled methane chamber
(762-777 s), hydrogen-on-copper (1112 s), and the companion's tamper bowl (984 s at 75 km/s).
_Avoid_: "a direct gas push" as the pass-through's low-speed baseline (the fireball recedes);
"most of the impactor's energy" reaching the plate.

**X-ray-driven spray plate** (Seth, 2026-10-14; `todos/departure_xray_spray.py`; **rejected
for the departure wave**, ADR 0030):
The departure-wave form of the pinch idea. A pass-through pinch (impactor:anchor 1:3, so 25%
of the energy leaves astern) shines through a **window** in its case across the standoff onto
**argon gas sprayed against the pusher plate**. The argon pushes off the plate, so there is no
pulse split (a free-floating slab would throw half its mass astern). A bowl centered on the
source evens the illumination. At 75 km/s with 2.11 GJ field-available per kg impactor,
eta_x (window escape) 0.3-0.5, bowl share 0.5-0.8, eta_jet 0.60: 10 kg argon per kg impactor
gives 48-78 kN s and 367-600 s; 20 kg gives 68-110 kN s and 296-483 s. Against the walled
methane chamber (~770 s, ~53-64 kN s per kg rod, inferred) it **ties or wins on projectiles
and loses on Isp**. Isp is tunable only through the anchor: best when argon mass = anchor
mass, and beating 770 s needs anchor <= ~1 kg per kg impactor at ~20 kN s (~3x the departure
PuffSats). Rejected on that trade. Unpriced: plate against the 48.2 t chamber on hardware mass.
_Avoid_: calling it a high-Isp device (energy per kg and the carried anchor cap Isp, not
temperature); "spray cup" alone (that is the overtake leg's gas-driven plate).

**Vacuum generator, absorber outside, small case** (Seth, 2026-10-14):
The coax gap and wire array stay near vacuum: gas in the gap breaks down and shunts flux
around the piston, and dense gas around the wires slows the implosion and softens the flash.
(A thin gas-puff argon *load* is a separate, legitimate pinch type.) The channel filler sits
outside the return-current cage, and a **small radiation case** still encloses the
few-cm source. The case collects *and* aims the light, and it evens out the drive across the
propellant plate. A caseless source loses both: an all-directions blanket caps the plate at
the ~31% ray-count share (`5e7edbf`), and a bare point source lights a 0.4 m plate's edge at
9% of its center from 10 cm, needing ~a plate-width of standoff to reach ~70%.
_Avoid_: immersing the wires or coax in the filler or in spray-cup argon.

**Pressure coupling vs standoff** (Seth, 2026-10-14):
Gas pushes only on the surface it expands *from*. Inside the pulse unit everything is
pressure-coupled: the filler blows off astern by pushing the propellant plate forward. Only
the propellant jet crosses the gap ballistically. The **standoff stays** (near today's
5-10 m), set by matching the jet's spread to the pusher plate, as Orion did. A contact-range
plate would gain coupling but take ~90 GJ of ~300 eV X-rays at its face every pulse. The
merged projectile debris leaving astern brings its momentum in with the projectile and
pushes nothing aboard.
_Avoid_: "gas moving away from the plate still pushes it" without naming the surface it
pushed off.

## Relationships

- A **PuffSat** strikes the **pusher plate** (or the **Medusa-style sail**); plate and
  absorber obey the **buffer invariant**.
- **Common-mode error** is cancelled by a **centroid retarget**; only **per-unit
  scatter** must fit inside the **catch radius**.
- **Plate capture** is the success criterion. The claim runs in **feasibility tiers**:
  Tier 1 (5 m) is simulated; **surveyor-anchored centring** is the Tier 2 (~10 cm) path,
  argued not simulated.
- For LEO, the **apogee nav constellation** pins the coast; the **target-side tracker
  array** (plus the **co-flying tracker**, and optionally **PuffSat self-homing**) does
  terminal homing via **differential astrometry**. Together these are the **off-board nav
  assets** that replace the dedicated **coordinator node** of the original paper.
- Near the Sun, lateral knowledge comes from **transverse-node differential ranging**
  with good **GDOP**; control is **deterministic-coast correction**. The **apogee nav
  constellation** does double duty here, since an Earth-to-Sun transfer departs from Earth.
- Straw Way argon pumping runs skin-then-wall: the **reflector skin** bounces argon, the
  **Straw Way wall stack** absorbs it, and **displacement threshold (`E_d`)** sets both edges of
  the **reflector window**. Earth escape speed sits inside that window, so **capture into a bound
  ellipse first, then drop through the straw** turns any interplanetary source (lunar, Ceres,
  Jupiter-cycle secondary payloads) into a guaranteed in-window arrival. The returning Jupiter
  PuffSats themselves arrive retrograde near 69 km/s and are six times outside it.
- Heliocentric distance sets the cryogen via the **passive-shielding temperature law**:
  LOX/methalox inside the **passive-LH₂ threshold** (~1.5 AU), LH₂/LOX beyond it; where a
  stored cryogen is unwanted, **on-demand electrolysis propellant** carries water instead.

## Example dialogue

> **Author:** "If a stochastic atmosphere scatters the whole salvo by a kilometre, doesn't
> that blow the **plate capture** budget?"
> **GNC expert:** "Only if it's **per-unit scatter**. A shared atmosphere is mostly
> **common-mode** — it slides the block as one, and a **centroid retarget** cancels it for
> free. What has to fit the **catch radius** is how the units differ from each other."
> **Author:** "And the catch radius is a sensing limit?"
> **GNC expert:** "No — it's the engine. The sensing limit lives in the **cross-track
> knowledge**, `σ_θ · R`, and that's a calibration bias, not noise."

## Flagged ambiguities

- **"Recovery" of what? - RESOLVED 2026-09-22.** Three senses were colliding: nozzle impulse
  **recovery (`e`)**; the dissociation store "returned" in the expansion; and bringing the spent
  chamber home. The third is now **retrieval (`h`)**. Seth asked whether "recovery costs 5%" meant
  chemical-energy recovery from dissociation. It did not.
- **Does argon implantation in the tube wall work at the low arrival speeds of lunar, Ceres and
  Jupiter-cycle payloads? - RESOLVED 2026-08-19 (grill): yes, and the mechanism in the paper is
  currently attached to the wrong case.** `sec:vacuum_tube_details` claims argon rebounds off the
  150 km/s projectiles and implants in the wall, citing the sputter-ion pump. Two errors:
  - At 150 km/s argon meets the projectile at 4.66 keV, far above every `E_d`, so it does not
    rebound at all. It buries 5.9 nm into the skin and rides out of the tube. The projectile is
    the pump; the wall gets nothing. A "few nanometers" of iron is a window at this energy, not a
    mirror.
  - At 11 km/s argon meets the skin at 25 eV, below iron's `E_d`, so it does reflect, and reaches
    the wall at up to 100 eV, above aluminum's `E_d`, so it does implant. The paper's stated
    mechanism happens **only** in the low-speed case.
  Depth also needs restating. "A few nanometers" is about right at 100 eV (1.5 nm in Al) but
  understates the fast case by an order of magnitude (34 nm in Al at 18.6 keV). Decision: state
  **captured-either-way** as the claim and use the **reflector window** as supporting detail.
- **Does helium break the pumping story? - RESOLVED 2026-08-19 (grill): no, but not by
  implantation.** Helium needs a 25.9 km/s projectile to clear aluminum's `E_d`, and the
  **rebound ceiling (`2V`)** makes that unreachable below escape speed by any route, including the
  velocity tail. **Corrected later the same session:** that does not make helium capture
  impossible, only uncertain. `E_d` bounds whether an atom can *make* a hole, not whether it can
  *fit through* one, and helium's 31 pm radius clears aluminum's 59 pm octahedral interstitial
  site. Tungsten fuzz forms under 20-60 eV helium plasma, where helium can deliver at most ~5 eV
  against tungsten's ~90 eV threshold, so sub-displacement helium retention is experimentally
  established. Tunneling is not the route (4.5 pm de Broglie wavelength against 286 pm spacing).
  The retained *fraction* stays unknown, since helium is also highly mobile in metals. What saves
  the argument is influx, not pumping. Leak-driven helium sits 5e6 inside a budget
  of 1e-7 mbar per monthly refurbishment cycle. Permeation would dominate through bare polymer
  (bare 50 um PET needs a barrier improvement factor of 123x, Kapton 368x), but a single metallized
  layer buys 100-1000x. Cited in the paper via `baldwin2008helium` (60 eV He loads into W below
  the physical sputtering threshold) and `kajita2009tungsten` (fuzz threshold above 20 eV). Decision: **no dedicated helium pump**; the refurbishment cycle absorbs it,
  and the 100 nm aluminum layer is the helium barrier. Consequence: that layer now carries four
  jobs (atomic-oxygen/UV barrier, magnetic-steering conductor, argon absorber, helium barrier), and
  three of the four require it to stay *continuous*. The refurbishment driver is therefore pinhole
  growth from micrometeorites and sputtering, not bulk erosion, which is not close to binding
  (2.4e21 Ar impacts/m2 to sputter 100 nm away, against 1.8e14 per tube-fill).
- **Should the tube carry a tantalum liner to suppress argon instability? - RESOLVED 2026-08-19
  (grill): no, and the existing sentence must be cut.** `sec:vacuum_tube_details` recommends a
  heavy-metal liner such as tantalum on the sputter-ion-pump analogy (cathode-to-ion mass ratio,
  `vaumoron1970argon`). It fails twice here. It contradicts the mass budget, which wants
  metallized plastic over roughly 100 nm of aluminum. And tantalum's `E_d` of 90 eV exceeds the
  59 eV a 100 eV argon atom can transfer to it, so a tantalum wall would **reflect** the argon
  instead of trapping it, breaking the pumping mechanism outright. Aluminum is both the lighter
  and the better absorber, for the same reason: it is lighter than argon. The `vaumoron1970argon`
  cite was kept, reframed: the cathode-to-ion mass ratio runs the *unfavorable* way for an aluminum
  wall, and what offsets it is the low rebound energy at slow speeds plus the fact that fast
  projectiles carry their argon out rather than leaving it in the wall. The instability worry
  that motivated tantalum also mostly evaporates at low speed, since the Ar-on-Al sputter yield at
  100 eV is 0.05 against a 32 eV threshold, versus 2.5 at 18.6 keV.
- **Does the 3:1 prograde/retrograde optimum survive a real magnetic nozzle? — RESOLVED
  2026-08-17 (grill): no, it is the loss-free endpoint; the paper keeps it and names the
  parameter.** `sec:dv_effective` derived 3:1 assuming the merged fireball leaves as a single
  collimated jet, which is the momentum-maximizing bound for a given mass and energy, not an
  approximation. Reframed via **jet efficiency (`η_jet`)** the optimum is `(4/η_jet²) − 1`,
  moving to ~5:1 at `η_jet = 0.8` and ~7:1 at 0.7. Decision: **keep 3:1 as the stated result**,
  because it answers the idealized question, because the peak is flat (holding 3:1 costs ~1% of
  achievable thrust at `η_jet = 0.9`, ~6% at 0.8, ~18% at 0.7), and because the downstream
  mission numbers already assume a lossy nozzle at that mix. A ~5:1 minimax split would stay
  within 4% across `η_jet ∈ [0.7, 1.0]`, so the *design* bias runs prograde even though the
  *derivation* stays at 3:1. Two corrections fell out and were applied:
  - The center-of-mass motion of the merged fireball does **not** need re-thermalizing. It
    carries a fraction `m_rp` of the energy (25% at 3:1), already points retrograde, and its
    momentum exactly equals the incoming projectile's, so alone it yields **zero** net thrust.
    All thrust comes from collimating the thermal `1 − m_rp` share. That is the nozzle's job,
    and roughly half of that heat starts out moving *toward* the ship and must be mirrored.
  - `sec:methalox_rebuttal` conflated `v_g` with `v_e` at the Earth step, assuming 25 km/s
    where the head-on ideal ceiling is 24. Corrected; the headline ~$3/kg survives at
    `η_jet = 1`, but break-even against methalox now sits at `η_jet ≈ 0.89`.
  - A later review found that the cost cascade had inserted `v_e`, defined per total collision
    mass, into a conventional rocket equation even though the retrograde share arrives
    externally. The corrected mass ratio is `eq:external_reaction_mass`. It is strictly below
    `exp(Δv/v_e) − 1` at any `m_rp` in `(0,1)`, so the correction **lowers** the collision mass
    a burn needs and makes every cascade step cheaper. At full precision the ideal one-way cost
    falls from $3.32/kg to $3.20/kg, and break-even falls from 0.9007 to 0.8906. Any restatement
    of this correction that shows the cost *rising* is comparing a rounded old number against a
    full-precision new one.
  _Still open_: (1) no nozzle model supplies `η_jet`; the required 0.89 at the pessimistic
  anchor is asserted as a requirement, not estimated. (2) The magnetic pressure needed at the
  throat to mirror the ship-facing half of the fireball is uncomputed, and belongs with the
  deferred radiation-hydrodynamic calculation of `sec:solid_PuffSats`. (3) What published
  magnetic-nozzle results say about 0.89 was checked 2026-08-17: Ahedo & Merino
  (`ahedo2010magnetic`, already cited) report plume efficiency 0.63-0.83. Its square root gives
  a divergence-only ceiling near **0.79-0.91**. The 0.89 the pessimistic anchor needs sits near
  the top of that band. This reopened the 5:1 option (its six-fold rather than four-fold dilution
  of the expensive retrograde mass moves methalox break-even to `η_jet ≈ 0.80`) and the
  decision was **reaffirmed at 3:1**, because 0.89 is a rhetorical break-even at a $3200/kg
  early-generation projectile price, not a physics or architecture requirement. Recorded as
  `docs/adr/0006-three-to-one-split-stays-at-the-loss-free-optimum.md`.

- **Where does staged PuffSat mass park between delivery and use? — RESOLVED 2026-08-12
  (grill): the staging ellipse, not a Lagrange point.** The proposal was to park incoming
  PuffSat mass (and the reusable co-flyer carrying it) at Sun-Earth or Earth-Moon Lagrange
  points, with small rockets pushing it into the deployment orbit when needed. Rejected on
  angular momentum. The **staging ellipse** and the Earth-Moon Lagrange points sit at nearly
  the same *energy*, so the entire cost of moving between them is angular momentum: the
  ellipse crawls through apogee at 0.45 km/s while the Lagrange points sweep around Earth at
  0.87 (EML1) to 1.02 km/s (EML4/5). Round-trip costs, two-body coplanar, from the ellipse:
  - EML1/EML2 halo: ~0.88 km/s in, ~0.65 km/s out, ~1.5 km/s round trip, roughly 35% of the
    loaded carrier as methalox. Buys lunar-ISRU propellant access and a quiet thermal
    environment.
  - EML4/EML5 (the stable pair of `sec:handling_space_debris`): ~0.83 km/s each way plus a
    phasing wait, since departure is locked to 60° from the Moon.
  - Sun-Earth L1/L2: ~90 day transits, so ~2 flights/yr per carrier. Cadence is the killer.
  - Staging ellipse: 0 m/s to insert (it is already there), ~31 m/s of **perigee arming**
    each way, and it returns to apogee every 2.7 days for free.
  The reusability the proposal wanted therefore comes free from the ellipse's own period.
  Note the paper's Lagrange numbers in `sec:handling_space_debris` (0.5 km/s to EML1, 0.18 km/s
  to EML4/5) are computed for a package *falling from the 900,000 km turnaround* and do not
  transfer to a departure from the staging ellipse.
  _Shell crossings, answered 2026-08-12_: the ellipse's one real defect is that it sweeps the
  LEO and GEO belts every 2.7 days with a loaded carrier, and `sec:handling_space_debris`
  line 543 sells the lunar disposal route on precisely the opposite property ("never descends
  through the low Earth orbit and geostationary belts"). The reconciling distinction, which the
  paper does not yet draw and should: **line 543 is an argument about *uncontrolled* objects.**
  Disposal packages are inert, uninstrumented, and arrive billions per year, so they can never
  participate in conjunction avoidance. Carriers and the **tracker platform** are few, tracked,
  and maneuverable. Precedent for long-duration eccentric orbits crossing both belts is Molniya
  (perigee ~500 km, apogee ~40,000 km, twice daily, decades, dozens of spacecraft) and every
  GTO ever flown. Priced and held in reserve if the population number comes out badly: raising
  the parking perigee above the LEO debris shell to ~2500 km costs ~75 m/s each way (per-flight
  budget 50 -> 150 m/s, still ~20 flights per load); parking clear of LEO at ~10,000 km costs
  ~247 m/s each way (~5--6 flights per load, and it still crosses GEO).
  _Still open_: (1) the steady-state carrier population, which is the number the controlled-vs-
  uncontrolled argument owes. (2) Lunisolar perigee drift across the **storage interval**,
  unsized: at 150,000 km apogee the carrier sits at 39% of lunar distance, and months of
  third-body tugging moves perigee by an amount nobody has computed. It sets the parking
  perigee margin, so it also sets the per-flight budget above.

- **Should the load-bearing terminal sensor move from the target to the co-flyer? —
  RESOLVED 2026-08-12 (grill): split by phase, fused, handover at 2--3 s to impact.**
  The co-flyer is load-bearing from deployment down to roughly 2--3 s before impact; the
  **target-side tracker array** takes over inside that, and the two are *fused* rather than
  switched. Motivation for reopening: the target is disturbed by propellant slosh, repeated
  PuffSat impacts, and its own RCS/gimbal corrections between pulses, while the co-flyer is a
  quiet platform. What decided it:
  - The target-side array looks straight down the approach corridor, so its blind axis is the
    **miss plane**'s *timing* component. Both real miss axes are observable at every instant,
    with no singular geometry, by construction. A co-flyer never has this.
  - `σ_θ·R` collapses for the target because `R → 0` at impact, and does not for the co-flyer
    whose standoff `D` is roughly fixed. The target-side array at its nominal 1.6 µrad beats a
    50 mas co-flyer inside 45 km. The terminal phase *is* those last seconds.
  - The target's degraded conditions and its relaxed requirement coincide. Impact gating only
    exists once impacts are happening, which is when `R` is already small enough that the
    existing grade delivers centimetres. A **10× platform degradation still delivers 10 cm with
    0.57 s to spare.** This is a far stronger defence of the current architecture than the
    shock-isolator-and-Copperhead argument the paper actually makes, and it should replace it.
  - 2--3 s is simultaneously the metrology crossover and roughly the *control* horizon (a 10 cm
    divert takes 0.3--0.6 s to execute), so nothing is lost by handing over there.
  Sizing that falls out: the handover time pins the co-flyer at **~25--35 mas**. Below ~30 mas
  the co-flyer is **registration-limited** by the cm-class body-beacon-to-plate chain, not
  optics-limited, so Gaia-class metrology buys nothing. Build the 30 mas scope and spend the
  rest on absorber metrology.
  _Avoid_: the paper's current claim that the co-flyer "shortens `R`" for *terminal* homing.
  True in mid-course, false in the terminal phase where the target is nearer by construction.
  Also settled along the way:
  - The measurement must be **plate-beacon differencing**, not absolute line-of-sight
    (registration to the plate is otherwise ~2 m and eats all of Tier 1).
  - The **star channel decouples from the 1 ms beacon gate** (10–100 ms free-running star
    exposure on its own detector, gyro bridging to each beacon epoch). This is the actual
    reason a quiet platform wins: star *photons*, not vibration immunity. It is impossible
    on the impact-hammered target and easy on the co-flyer.
  - Vantage must satisfy the **miss plane** geometry: primarily along-track offset, with
    `x ≈ h`. A purely radial offset (the "350 km vs 200 km periapsis" idea) is blind in the
    radial miss axis unless paired with a comparable along-track offset.
  - Sizing: `σ(radial) = 2·h·σ_θ`. At `h` = 150 km, Tier 1 (~2 m) passes at any grade
    considered; Tier 2 (~10 cm) needs `σ_θ ≤ ~69 mas`, so the paper's current 330 mas fails
    and the premise 100 mas also fails. ~50 mas closes it. A half-metre-aperture, ~2–5 m
    focal-length scope reaches ~5–8 mas on rough photon-budget grounds, i.e. Tier 2 is not
    metrology-limited once the co-flyer exists.
  - The co-flyer's overflight singularity is real geometry but operationally harmless. Riding
    the PuffSat orbit at 10.8 km/s past a target accelerating 0→8 km/s, it sweeps ~2040 km of
    along-track offset per 300 s push and must transit `x = 0`, where the radial axis goes
    singular for ~50 s (~150 of ~900 units). It does not matter, because the mid-course only
    has to deliver into the **catch radius** (475 m against a 224 m entry spread), and even the
    worst overflight moment gives ~1 m.
  - Which disturbances actually threaten a 1 ms exposure, by frequency: **slosh (~0.9 Hz) does
    not** (0.33° of phase across the exposure, so constant rate, which centroids at mid-exposure
    and differences away like a rigid shift). RCS ringing (5--100 Hz) and impact ringing
    (hundreds of Hz) do. Slosh instead lands on the body-beacon-to-plate registration leg, which
    matters more now that the beacon has moved onto the body.
  - **Hardware anchor for the 100 mas premise** (added 2026-09-16): Jena-Optronik ASTRO XP
    datasheet (03/2025) gives attitude random error <= 0.1 arcsec cross-boresight and 3.5 arcsec
    about boresight (1 sigma, five stars, no filtering, total including low- and high-spatial-
    frequency error), bias <= +/-0.5 arcsec, thermoelastic <= 0.005 arcsec/K; 175 mm f/2.0
    low-CTE catoptric optics, 3.3 deg FOV, 1024 px, 2/4/8 Hz, magnitude 10.2 at 100 ms,
    slew <= 0.5 deg/s; 2.5 kg head + 1.3 kg electronics + 1.5 kg baffle, 1.5 + 5 W. Its
    conditions match the co-flyer's quiet, free-running star channel, not the 1 ms gated
    target-side exposure (1/100 of the light, a few deg/s). The absolute bias is common to stars
    and beacon in one frame and cancels in star-differencing. The 0.1 arcsec is the frame's
    attitude; a beacon adds its own centroid error, which a bright beacon keeps small. The 30 mas
    sizing sits 3x past it with ~3x the aperture. Flight heritage not confirmed.
  Still open: the co-flyer's station-keeping and phasing against an accelerating target, and
  the migrated error terms below.
- **Terms that bind once `σ_θ·D` drops under ~1 cm — NONE ARE SIZED ANYWHERE
  (raised 2026-08-12 grill).** Listed in rough order of how badly they are neglected:
  *PuffSat beacon to gas-momentum centroid.* Tier 2 assumes "the PuffSat's position" is
  meaningful at 10 cm. The PuffSat is a balloon that atomises, the plate receives a gas
  cloud's momentum centroid, and the beacon rides on the dry-mass package that detaches or
  passes through the plate aperture before impact. `sec:spinning_tension_detail` already
  concedes the beacon sits off the aim line and fixes it with an accelerometer reading
  tether-pull direction, but that fix is sized for metres.
  *Loop latency.* At 11 km/s, 1 µs = 1.1 cm and light-time alone from a 1000 km standoff is
  3.3 ms = 37 m. Tolerable only because the measured state is ballistic and predictable, but
  that shifts the requirement from position knowledge to *velocity* knowledge.
  *Light-time lead.* The beacon appears displaced by `v_rel/c` ≈ 7.57 arcsec, independent of
  range. Deterministic, but needs `v_rel` to 0.027% to leave 1 cm.
  *Differential stellar aberration.* ~130 mas per degree of field angle at 10.8 km/s, i.e.
  larger than the whole 100 mas premise. Deterministic given co-flyer velocity to ~1%.
  *Differential distortion across the dichroic.* The paper's star-differencing argument says
  "the same front optics" cancel distortion, but beacon and stars land on **different
  detectors through different back-end paths** behind the splitter. Only the front element is
  common. Plausibly the true floor; unsized.
  *Plate-beacon to plate-centre structural/thermal flex.* mm–cm class, unmeasured.
- **Is the 1.6 µrad floor noise or bias? — OPEN (raised 2026-08-12 grill).** The paper
  insists it is a fixed calibration bias ("a bent ruler", averaging cannot help), while this
  glossary describes it as a "common-mode floor" reached by "√N" fusion, which is noise-like
  language. A rough photon budget (10 cm aperture, 1 ms exposure, ~20 stars) lands near the
  same few-hundred-mas value, which suggests the paper's own floor may be star-photon shot
  noise mislabelled as bias. If so the paper is *understating* its margin, since noise
  averages and bias does not. Needs decomposing in the companion sim.
- **Jupiter-cycle dry mass: which hazard? — resolved 2026-08-11 (grill).** The metric is
  **satellite collision**, and by that metric the population is ignorable by many orders of
  magnitude (see **satellite-collision metric**). Two alternative framings were raised and set
  aside. Earth impact is a harmless 70 km/s meteor. Upper-atmosphere metals loading is *not*
  obviously ignorable: if $10^{-4}$ to $10^{-3}$ of the population eventually reenters, that is
  100--1000 t/yr of mostly-aluminium ablation against a natural aluminium influx near 600 t/yr, on
  top of the burden `murphy2023metals` already measures. Deliberately out of scope for this
  paragraph; it is the objection a reviewer is most likely to raise, and the reentry fraction is
  the single number that would decide it. Salvage (a cislunar depot) is closed: the packages arrive
  at 40--70 km/s relative to everything near Earth, so the Moon and the Lagrange points are
  unreachable for them, unlike for the Earth-orbit **disposal package**.
- **"centimetre centring" vs "plate capture"** — resolved: **plate capture** (about 2 m
  on the 5 m plate) is the *committed* requirement; centimetre precision is achievable
  *capability* and an optional later tightening (surveyor-anchored centring), not the bar
  the baseline must clear.
- **"coordinator node" — resolved 2026-06-30 (grill).** No dedicated per-mission co-flying
  coordinator satellite is needed for LEO. The role is redistributed into the **off-board
  nav assets**: a permanent **apogee nav constellation** (one-way broadcast) for the coast,
  and a **target-side tracker array** + reused-rocket **co-flying tracker** for terminal
  homing, optionally backed by **PuffSat self-homing**. The companion control sim closed
  this at the 5 m (Tier 1) level. "Coordinator node" is now a *legacy* term for the original
  co-flying-brain framing; name the specific asset instead. The rewrite landed 2026-07-02
  as `sec:sensor_architecture` (grill session; see the **Apogee nav constellation**,
  **Target-side tracker array**, and **PuffSat self-homing** entries for the decisions).
- **Medusa "behind" = tension** was a slip; the behind-mounted sail is in
  **compression**. Real Medusa (front-mounted) is tension.
- **"hydrolyze" → "photodissociate"** (resolved 2026-06-30, §8 ozone subsection
  `sec:ozone_policy`). Water released by PuffSats at ~200 km is destroyed by
  **photodissociation / photolysis** (solar UV splits H2O into H + OH, the H escapes to
  space), *not* hydrolysis. Use "photodissociate" for any upper-atmosphere water-breakup
  claim. The ozone it could threaten sits in the stratosphere at 15--35 km, far below the
  200 km release.
- **"launch" applied to the rocket plane — RESOLVED 2026-08-13 (grill): it never launches, it
  takes off.** Every rocket-plane departure is an ordinary runway takeoff from an existing
  urban airport; the rockets first fire at ~12 km, one **ignition standoff** downrange. The
  distinction is load-bearing, not cosmetic: the liftoff roar (full thrust at zero altitude
  over a hard reflecting pad, radiating for tens of seconds at close range) is what dominates
  the complaint record at Starbase and Vandenberg, and this architecture has no such event at
  all. Reserve "launch" for Starship. Use **takeoff**, **transit leg**, **ignition point**.
- **Can the E2E noise critique be made on cumulative exposure (DNL)? — CLOSED NO, 2026-08-13
  (grill).** Tempting, because Musk tied his own 30 km figure to "frequent daily flights," and
  the FAA regulates residential compatibility at DNL 65 dB. The blocker is propagation
  uncertainty past 10 km. Gee's group describes the decay beyond 10 km as "sporadic" and
  meteorology-driven, and reports A-weighted sound exposure at 35 km coming in **18 dB below**
  the FAA Environmental Assessment model. Carrying that spread through the DNL arithmetic at
  30 km gives **7.8 events/day** to reach DNL 65 under naive spherical extrapolation and
  **491 events/day** under the full 18 dB haircut. A 63x swing settles nothing, and any
  referee who knows these papers will say so. The paper therefore argues cadence from
  institutional precedent instead: the California Coastal Commission rejected **50 Falcon 9
  launches per year** at a site with a 15 km buffer (overridden federally), against Shotwell's
  projected dozens per day. No estimate required. Reopen only if measured SEL-vs-distance
  data past 20 km is published; the figure exists in the Flights 5/6 comparison paper but the
  numbers were not extractable from the open-access text.


- **"pellet" is on the Core-propulsion Avoid list but is used freely in
  `sec:space_data_centers` - RESOLVED 2026-09-19 (grill): both are correct, and they are
  different words.** The glossary bans "pellet" for a **PuffSat** because it evokes the
  pellet-beam prior art the paper distinguishes itself from. The data-center section uses
  "pellet" for a hostile gram-class projectile, where the pellet-beam association is harmless
  and the word is the plain one. Decision: keep the ban in Core propulsion, keep the usage in
  the threat model, and never let an edit merge the two senses. See **Pellet (hostile-weapon
  sense only)**.
- **"terminal guidance" now has a hostile-seeker sense pulling at the PuffSat sense -
  RESOLVED 2026-09-19 (grill): the phrase stays reserved, and the threat model uses other
  words.** `sec:space_data_centers` now argues that an orbital data center's thermal signature
  makes a homing antisatellite shot easier. The natural phrase for that is "terminal guidance,"
  which the glossary reserves for the PuffSat rendezvous sense. Decision: in the threat model
  say *homing*, *seeker*, or *homing interceptor*, and never "terminal guidance." See
  **Irreducible signature**.
- **Does citing `wright2005_physics_space_security` undercut the pellet attack, since it calls
  a simple pellet ASAT marginal? - RESOLVED 2026-09-19 (grill): no, because both of its stated
  limits scale with the target.** The manual's two limits are orbit-determination accuracy and
  missile CEP, and it doubts a low-capability state can even obtain a ranging radar. All three
  were priced for satellites a few metres wide. A 4 km structure is larger than a several-km
  error, and a ~5000x infrared signature is not the tracking problem the manual assumed.
  Decision: state the verdict in the paper and answer it, rather than citing the manual only
  where it agrees. Its 500 kg / Nodong benchmark and its 1 g, 1 cm shielding floor also
  validate the 300 kg and 1 g figures, which were previously uncited. See **Coverage versus
  aiming**.
- **Does naming the 2007 FY-1C test invite the objection that nobody has repeated it? -
  RESOLVED 2026-09-19 (grill): yes, and the answer is the exposure asymmetry.** FY-1C remains
  the only destructive intercept above 500 km in 19 years, and every later test was flown low
  on purpose to make the debris fall. That restraint is priced in assets held in the band, so
  it does not bind an attacker with little in the band it would miss, against a defender whose
  constellation is filed at up to 88,000 satellites. Russia shot at 480 km anyway. Decision: state the
  asymmetry rather than the gap, and treat debris denial of the band as part of the attacker's
  payload rather than its cost.

## P21 radiation accounting accepted after the nozzle handback review

The current paper uses the companion's in-nozzle energy integral directly.
`radiance.py` at impact-simulation revision `6fe8cf3` integrates each parcel's
emission over its transit. It retains `AREA_RATIO_EXIT = 4.0`, chamber radius
3.0 m, field length 23.8 m, and the original water histories. These are not the
12 T capped expansion calculations, the adopted 11 T nozzle, or an argon solve.
Radiative cooling is not fed back into the flow.

| Closing speed | Frozen emission, MJ/kg | Equilibrium emission, MJ/kg |
| --- | ---: | ---: |
| 45.58 km/s | 0.99 | 3.55 |
| 56.53 km/s | 1.77 | 12.03 |
| 65 km/s | 2.19 | 6.10 |
| 75 km/s | 2.65 | 4.35 |

For 238 kg per pulse at 2 Hz, multiply by 0.476 to get GW emitted inside the
nozzle. Frozen power is 0.47--1.26 GW; equilibrium power is 1.69--5.73 GW.
The largest case emits 2.863 GJ per pulse at 56.53 km/s, against 35.750 GJ of
dissipated collision energy (reduced mass 25*213/238 kg). Its share is 8.009%,
not P21's 4.55% from using a common 62.9 GJ denominator. That denominator belongs
to the 75 km/s case. Do not multiply already-in-nozzle energy by `phi` again.

Emission is not absorbed liner power. The 585 MW booked ablation capacity covers
all intercepted radiation in the maximum case only below about 10.2% absorption.
This does not preclude radiative heat rejection, but neither the integral nor a
wall-area ratio establishes a liner temperature or a shield count. Supersedes
historical claims in this file that the corrected 380 MW is an upper bound or
that all radiation leaves with the booked carbon. The appendix retains 380 MW as
an assumed conduction load and 1150 K as a separate assumed gap-radiation example;
neither is a computed water/argon state. The 449 m^2 reference area gives about
4.4 MW gap exchange at graphite/aluminium emissivities 0.85/0.1, or about 13 MW
if aluminium emissivity is 0.3, neglecting its temperature as in that example.


## P23 mission objective and loading policy clarified

Accepted in the paper review, from `aim_is_all_you_need` at `b4ddcf0`.
`two_wave_growth.price_chain` maximizes compounded growth across the flown chain
with a common departure ratio. `two_leg_nozzle_sweep.price_chain_two_leg` permits
separate ratios for the two legs, holds each fixed across cycles, and maximizes
sum(log(cycle growth)) subject to ignition and launch-return constraints. Neither
optimizes a pulse-by-pulse loading schedule. This answers P23's objective question;
it does not adopt a new slug ratio or schedule.

At fixed other loss factors, the chemistry-only gross-momentum factor is
`sqrt((1+k) - 2 E_a (1+k)^2/w^2)`. With E_a=50.9 MJ/kg and w=45.58 km/s,
its optimum is k=9.20401; k=8.52 is 0.224927% below the maximum. Moving to k=5.2
reduces that gross momentum by 7.812997%, even while eta_chem rises. These figures
are not mission growth optima. Pulse-speed fractions and the expansion/ship-frame
efficiency mapping remain separate open questions.


## Growth charge, expected-value valuation and the seed route (2026-10-03)

From `aim_is_all_you_need` at `22853ce` (ADRs 0037-0040), re-run in the sandbox before
editing `sec:mass_interest`. Supersedes the IRR framing of `tab:seed_return` and every
growth figure computed before ADR 0038.

**Growth charge**: every launch unit the returning waves push is charged: lob, expended
plate + absorber + spray, departure chamber or Raptors, tanks, propellant, cryostats, argon,
and fleet manufacture. Prices are in `tab:growth_prices`; all but the $25/kg lob are
hypotheses. Leaving the charge out (the old `tab:seed_return`) cut the solved chambers'
cheap-seed break-even to a third.

**Steady-state cost**: dollars per kilogram delivered to L1 once the fleet runs level, seed
excluded, including the 1/G of each return sent back. Overhead goes as `C_g/(G-1)`.
Solved chambers $100/kg, methalox $169/kg (Estimate). It replaced the delivery-only
`tab:delivery_ledger` on 2026-10-03 and is the figure set against the data-center bars in
`tab:l1_comparison`.

**First growth return**: the first time a launch unit pushed by returning PuffSats comes
home, 5.46 yr (chambers) or 6.55 yr (methalox). It settles whether the cycle works.

**Valuation (ADR 0040)** (SUPERSEDED 2026-10-16 by the **Gated rNPV** below): time at 10%/yr, a 50% chance the cycle works settled once at the
first growth return; flows before it are certain, flows after it are weighted; no risk after
it (optimistic). 25% and 100% are printed beside it. _Avoid_: compounding a venture rate per
year of waiting (it charges failure risk again for every year and decided the seed-route
question by assumption).

**Seed route (ADR 0039)**: one Earth loop (EEJ) on methalox, 1.33x / 1.16x direct seed per
dollar (dear / cheap ship) after the 2.18 yr delay at 10%. Dear-seed break-evens fall to $179
(solved H2) and $201 (solved CH4). SEP is out of scope; do not offer it as a seed option.

**No-Starship hedge** (Seth, 2026-10-03): without a refuelled Starship the seed flies assisted
routes on conventional launchers. The point is enough mass to start, even dear, because the
seed is paid once and growth divides it. Directional, not priced.

**Argon supply** (Seth, 2026-10-03): not a concern and not mentioned in the paper. Argon is
about 1% of the atmosphere and easy to get; the fleet's ~30,000 t per cycle is not worth a caveat.

## Gated rNPV valuation (decided 2026-10-16 grill; companion ADR 0072)

**Gated rNPV**: the valuation every finance table in the paper uses, chamber and methalox rows
included. rNPV is risk-adjusted net present value, the drug-development convention. Money is
discounted at **10% a year**. Each cash flow is weighted by the odds of every milestone (gate)
before it:
- 95%: the seed departs, and the carrier splits the disks off at Jupiter
- 75%: the first Sun boost works
- 85%: the sheets arrive
- 90%: the first push and the bowl departure work
Together that is about 55%. A chamber row's first departure is its 75% gate.
_Avoid_: ADR 0040's single 50% odds; any flat venture rate. **30% is not the right rate** (Seth,
2026-10-16), so the paper prints no flat-30% row, even as a sensitivity.

**Growth phase**: **15 synodic periods** (about 16.4 yr) of reinvesting every return before any
mass is sold, then held level. This is a drug programme's ~15 years, counted in the cycle's own
unit. The headline uses it (Seth, 2026-10-16: "comparable to drug timelines, so I think its fine"). 10 and 21 synodic periods are the quoted sensitivities ($249 and $118
dear-seed break-even at 9.86 R_sun on the 2026-10-19 one-cadence rerun; were $224 and $85).

**Development cost is deliberately left out** (Seth, 2026-10-16): R&D, test flights, factories
and tracking are carried by neither architecture. The paper says so in **one sentence**, to
answer the obvious question before a reader asks it. The comparison stands, and every absolute
figure is flattered.

**Break-even (levelized)**: the L1 price at which the gated rNPV is zero, i.e. PV of every dollar
spent (seed included) over PV of every kilogram delivered. After the harvest the fleet is held level
and the surplus is sold every 3.28-yr return, to 300 years (numerically a perpetuity). In effect
that is a level perpetual dividend, but the paper does not frame it as one, prints no per-cycle
dividend, and adds no demand caveat (Seth, 2026-10-16: "probably OK as is").

**Seed (solar dive)** (decided 2026-10-16 grill): one launch unit's worth of departing **ships**,
push and departure roles in the steady mix, built new and sent direct by stripped, refuelled
Starships to the closure's departure excess. It is not a batch of PuffSats, unlike the old chain's
seed, because nothing comes home until a loaded ship has flown the whole loop. Recomputed
2026-10-16 from aim `127162f` (`seed_size.py` scratch, break-evens reproduce exactly):

| | 9.86 R_sun | 4 R_sun |
|---|---|---|
| seed mass | 676 t | 798 t |
| Starships, cheap / dear | 4.4 / 5.0 | 5.7 / 6.6 |
| launch bill, cheap / dear | $0.88B / $3.37B | $1.14B / $4.44B |
| seed $/kg sent, cheap / dear | $1297 / $4993 | $1423 / $5559 |
| fleet multiple at 15 synodic | x110 | x401 |
| seed $ per fleet kg, cheap / dear | $21 / $80 | $7 / $25 |

**Say plainly that this seed is bigger and dearer up front** than the old chain's (102-130 t,
$34M-$1.21B) (Seth, 2026-10-16: "we should be honest"). Then make the amortization argument.
Print both ends per fleet kg; ADR 0072 gives only the cheap end. The smaller seed is answered
(S29/S63, aim ADR 0088): one smaller unit, only the Sun plate indivisible, 2 ships +$3 / +$11 at
Parker's depth. The headline seed is 568 t / 675 t (3.7 / 4.2 and 4.8 / 5.6 ships); the figures in
the table above predate the disk floor.

**Depth: 9.86 R_sun headlines, 4 R_sun is the upgrade** (decided 2026-10-16 grill): 9.86 R_sun is
Parker's flown perihelion (3.60x per 3S, 1.77 yr doubling, $104 dear). 4 R_sun (4.92x, 1.43 yr,
$67 dear) is the upgrade the same hardware grows into, with its shade labelled unsolved and pointed
at the E-items. The clock is fixed at 3.276 yr, so all of the gain is growth per cycle, from two
mechanisms. At the Sun, Oberth (`X^2 ~ 2 v_p dv`, v_p 308 against 196 km/s) lets the optimizer buy
a faster return (90 against 60 km/s). At Earth, the faster push wave (128 against 87 km/s) spends
25% less polyethylene reaching the parking orbit, and 14% more sheet comes home. The cycle ends at
~12-15 R_sun on geometry: the disks cannot turn onto the mirror dive.
**Retire in so many words** `tab:jovian_dive_cycles`'s 23x / 0.724 yr at 4 R_sun (uncharged
magnetic-nozzle figure) and the "150 km/s at 4 R_sun" return as the growth optimum (it is 90-110).

**Charge material: polyethylene** (decided 2026-10-16 grill, G9): it stays polyethylene for now.
At the flown k ~ 6, the bonds take ~12% of the sheet's energy, and the "bonds returned" bound moves
break-even under $6. Argon gets one sentence as a priced option; no cryostat is flown.
**A lost charge is not long-lived debris.** One sentence: a charge lost to an anomaly in low orbit
is a thin polyethylene sheet (~0.5-0.75 kg/m^2), which drag brings down within weeks. Atomic oxygen
also erodes polyethylene faster than almost any polymer flown: more than 3.74e-24 cm^3/atom on MISSE 2,
eroded through, so at least ~80 um/yr facing ram (NASA/TM-2008-215490).
_Avoid_: citing UV as the mechanism. In vacuum UV embrittles polyethylene but removes little mass.
Seth's water-charge idea for debris is an open question, not in the paper.

**Earth-side abort (solar dive)** (decided 2026-10-16 grill): what happens when a charge fails to
deploy in front of a sheet.
- **Sheets make no debris.** A 35-62 um Kapton sheet vaporises on any hard contact, and a missed or
  diverted sheet leaves on a hyperbolic path at ~100 km/s, about 9x escape. The Sun dive has nothing
  in orbit to hit.
- **The stream is steered, not the ship.** At ~2 Hz the next sheet is 0.5 s behind, and dodging a
  1500 t unit by ~10 m needs 0.5-8 g. On a fault the ship stops the train. Sheets more than a few
  seconds out divert by tens of metres on their cold gas (<0.5 m/s^2) and leave on hyperbolic paths.
- **Buffer spray for the sheets that cannot divert.** About 1 s of bare hits is likely more than the
  flat plate can take (Seth). After the first detected failure, the ship sprays methane onto the
  plate face, timed per pulse, spray-cup style, at k ~ 1-2. The methane comes from the fuel side of
  the correction (deep-space maneuver) reserve. No LOX is sprayed. Roughly 0.6-1.2 t covers 5 s at
  departure, against a ~5-8.5 t reserve at 30-50 m/s (scratch estimate; the reserve is uncharged,
  see S27).
- **Sheets aim off the plate until their unfurl is confirmed**, so a failed unfurl (a compact,
  penetrating roll) is a miss by construction.
- **A part-burned ship is the largest debris object** in the failure tree. It goes to the existing
  Venus-atmosphere disposal from an above-GEO park.
_Avoid_: "the ship dodges"; calling a failed unfurl an attrition miss without the aim-off rule.

**Wave names in the solar dive** (2026-10-16 grill; follows the **Growth wave vs departure wave**
rule that names follow mission roles):
- **Earth wave**: the whole returning stream of Kapton sheets (the Sun ships' released remainder).
  It splits by role into the **growth wave** (overtake push at 400 km into the 10-day orbit; the
  companion's "push wave") and the **departure wave** (the bowl departure on the visible sign ten days later).
- **Sun wave**: the graphite disks that boost the **Sun ship** head-on at perihelion. They ride out
  with the ship and are split onto the mirror dive by a carrier burn at Jupiter.
_Avoid_: "push wave" in paper prose (companion name); "impactors" for the sheets alone.

## Near-Sun environment (answered 2026-10-16, `docs/solar_environment_answers_for_impact_sim.md`)

**Steady sunlight is the design heat load** at 9.86 and 4 R_sun. CME heat, flare heat and CME push
on the ship are all negligible beside it. Two non-heat items drive design:
- **SEP dose.** Dose follows fluence, which falls as r^-0.7 to r^-1.5 (Lario), not the peak flux's
  r^-1.3 to r^-3. So 4 R_sun is ~2-4x the 9.86 R_sun dose. Carry >= 100 krad rad-hard guidance
  behind ~1 g/cm^2, and ~1% of passes lost at solar maximum (est.).
- **CME push on the Sun-wave disks, answered by attitude.** A 1 kg, 0.5 m disk (2.8 mm thick) has
  ~2000x the ship's area per kg face-on, and 139x less edge-on. **The disks fly edge-on**, with the
  face normal out of the orbital plane, and **flip 90 degrees to face the ship in the last minute**
  (Seth, 2026-10-16). Even an extreme CME then costs <= 0.6 m/s and ~1 km of drift, which a few m/s
  of cold gas covers. Sensing the drift, not paying for it, is the requirement. Edge-on at 4 R_sun
  the disk runs at ~700 K instead of 2430-2890 K. **Depth barely matters**: the push is 6-15x
  weaker at 9.86 R_sun, but a CME takes ~2.5x longer to pass, and drift goes as time squared.
  **CME tilt and density answered (2026-10-16, sim `ec90d3f`, `docs/cme_drift_answers_from_impact_sim.md`).**
  Ejecta flow is ~1 deg from radial (1 au); Parker's flank sheath was 23 deg out of plane. Densities
  at 4 R_sun are ~1e5-6e5 cm^-3 typical (coronagraph scaled, and in situ), peak/mean ~2. A typical
  CME costs <= 0.3 m/s, <= 0.55 km at any tilt; extreme ejecta 0.8 m/s, 1.4 km. The stacked worst
  case (densest of 29 x 2, 2500 km/s, 23 deg for 1 h) is 14 m/s, 25 km, 23 g. **Each disk carries
  ~25 g of cold gas (2.5%).** Face-on extreme: ~34 m/s, ~61 km. Still open: out-of-plane flow inside
  near-Sun ejecta and sheath thickness at 4 R_sun (needs an MHD CME run). Edge-on sunlight is ~11%
  of face-on at 4 R_sun (sim: 0.108 limb-darkened), not 1/139, because the Sun is 14.5 deg in radius.
  **Sun-wave co-flyers (Seth, 2026-10-16):** four, at the corners, ~500,000 km off the disk train
  (radially and out of plane), plus the ship. Ranging fixes the network's **shape** to centimetres.
  Shape is all a hit needs; the network's orientation enters only at millimetres through the Sun's
  differential gravity. Each disk carries a pointed laser transponder; each co-flyer a wide-range
  electrostatic accelerometer to bridge range fixes (loose spec, possibly optional). The first one
  or two disks are **calibration disks**: they aim to miss the ship by tens of metres, and the
  measured pass gives the disks' shared error. Repeat after a long pause in pulses or a CME.
  Answers doc, item 6.
  **Printed 2026-10-24 as `sec:sun_wave_ranging`** (parent scratch, est.), with these changes:
  the train is 6.8e6 km of disk orbit at the start (disks 196 km apart); 3.4e6 km is the ship's
  path. **The disk is a one-way beacon, not a transponder**: one laser, five steered outputs
  (four co-flyers plus ship), no laser receiver; its emission time is solved as a fourth unknown
  like a GNSS clock offset, which costs only along-track (lateral DOP 2.5 mid-train, 5.4 at the
  ends, 500,000 km offsets). 3 mrad beams, 1 W per beam in a 1 s burst every 50 s, into 10 cm
  staring cameras (the train spans >150 deg of a co-flyer's sky). Fix every 50 s in a worst
  CME holds consecutive disks within 5 m; last disk correction 1-2 min out (thrust-limited),
  later push = deliberate miss. **No co-flyers at the ship** (a coaster is left ~86,000 km
  behind; lag costs <1 m). Ship's centroid tracker measures calibration passes and residuals,
  not steering. Hardware 85-130 g on the 1 kg disk plus 25 g gas; edge-on disk ~730 K at
  9.86 R_sun, so a brow-shaded pod (20-40 g, unsized). Disk mass stays 1 kg (Seth, 2026-10-24).
  **Disk floor 1 kg; pod is impactor mass (Seth, 2026-10-24).** Pod + brow sit at the disk's
  centre, split across both faces, and strike the charge (stops in ~4 cm of the ~11 cm charge,
  Birkhoff law); a central pod moves coupling by <= 2.2% (sim Result 26, S65). The disk stays
  flat: a spear disk (rod + rings, 5.1 cm, 4.5 cm pitch) ties it at 0.999x (Seth asked; 2026-11-18). The earlier "~700 K edge-on at 4 R_sun" is retired
  for ~1400 K (5% per face, as `sec:pass_through_pusher`). The ledger flies ~0.20 kg of disk per
  pulse per launch unit (7.2 t, 2 Hz, 4.97 h); raising it to 1 kg: k_sun 10 (Seth: k stays ~10-20)
  gives 0.35 kg, BE -$3 (extrapolated below the k >= 20 table); a 1 h arc (0.28 g mean, not 3 g)
  gives 0.98 kg, Sun bowl 5.3 -> 15.6 t/unit, growth 3.23, BE +$12; stacking ~5 units into one
  Sun ship is ledger-neutral to first order (docking uncharged). **Seth chose the harder boost**
  (2026-10-24): re-optimized with a 1 kg/pulse floor, 9.86 R_sun flies a 0.98 h arc (0.28 g), 3.23x,
  1.94 y, $131/$158; 4 R_sun 1.13 h, 4.88x, 1.43 y, $86/$89. **S59 answered** by aim `7ce7628`
  (ADR 0085): floor is `Design.disk_floor`, binds on the departure-wave ship (push ship then 1.70
  kg); 9.86 R_sun 0.99 h, 3.23x, 1.94 y, $96.5, $131/$158; 4 R_sun 1.17 h, 4.88x, 1.43 y, $74.1,
  $85/$89; 25 g gas charged ($0.1-0.3). 1 kg at 9.86 R_sun is the Sun plate's own rating (0.96);
  4 R_sun is 2.4x rated (scaling). Stacking 5 units is NOT ledger-neutral: shared bowl (survival
  floor ~ E^(2/3)) and split collar give $143 / $85 dear; not adopted. Now the paper's headline
  everywhere; Ceres loop $1.49 / $1.74. Not restated by aim: S53 best case ($2.81 / $3.79, flagged
  in the paper as pre-floor) and the Straw Way $5.03/MWh_e. Open: bowl-law interpolation seam
  (product of interpolated factors humps between k nodes; a k_E ~7.4 basin is $7 cheaper dear at
  9.86 R_sun; wants sim k = 7.5 and 15 nodes). Train
  shrinks to 1.4e6 km (lateral DOP 0.9-1.3); ship kick 1.4 m/s per pulse, 1 mrad tilt = 5 m/min.
  Scratch: `scripts/ksun_sweep.py`, `scripts/arc_sweep.py` against aim edc9d3e.
  **Superseded 2026-10-28 (S62):** the headline is the 1 kg disk on a charge 1.2x its radius,
  flown at the centimetre aim (1.36 cm an axis) with the ship holding its track: 9.86 R_sun
  0.93 h, 3.24x, 1.93 y, $96, $130/$156; 4 R_sun 1.10 h, 4.84x, 1.44 y, $74, $86/$89
  (aim `c559cc7`, ADR 0087; sim `1eb4115`, Result 24). Train 1.3e6 km, ship kick ~1.5 m/s.
  Stacking re-priced at $141 / $85. The ADR 0085 figures above are the centred, matched-charge
  footing that the depth and fast-return tables' non-headline rows still use.
  **Wide charge**: the polyethylene charge in the Sun bowl, cut wider than the disk (1.2x its
  radius) so an off-centre disk is still struck whole, to 4 cm. _Avoid_: "matched charge" for it;
  that is the charge as wide as the disk.
_Avoid_: "coordinators" for these; they are co-flyers, as for the Earth streams.
**Charging:** Parker flew positive inside ~25 R_sun, against pre-launch predictions. Not a driver.
**Dust:** 4 R_sun is at or inside the depletion zone (Howard 2019). Retrograde disks meet prograde
dust at 400-600 km/s, which matters for forward-facing optics only.


## Earth bag plate and the shaped plug (S50 answered 2026-10-21; S52 open)

The nuclear Iapetus cycle (water NTR at Saturn) is a **new scenario beside** the paper's
PuffSat-propelled Iapetus scenario, not a replacement; it is pursued for NASA's renewed nuclear
interest. **All its plates are at Earth.** Sim Result 20 (`1d7cedf`,
`docs/iapetus_bag_plate_answers_from_impact_sim.md`): 25 kg water bags at 51.1 km/s push ~8x per
kg of bag, not the 10.3x placeholder. Compact ice plug on a delta/D 0.5 paraboloid at 2 F: 8.12x at
k = 4, 7.20x at k = 8.5 (`eta_jet` falls with k for a column); point-fireball ceiling 8.42x / 8.83x.
Frozen-rebound edge ~1x lower. **Decided (Seth, 2026-10-21):** the plug is shaped (a squat lens
about the bag's depth) to spread the bag; the gun's 100 g ice bullet fires **only on a predicted
miss** (a bag that reaches the plate unspread peaks at 29-40 GPa and holes it; bullet-spread,
1.03 GPa); residual gun failure is a labelled ledger loss rate, not a third layer; the bags get
their own **Earth bag plate** (25-32 t graded 0.5 paraboloid, graphite liner over the inner ~6 m),
not the Kapton push's 0.30 bowl. k is chosen on the whole ledger's $/kg (aim S51), not leverage.
**Ship-carried plug mass**: the ice the ship lofts from Earth for the bags to strike, k kg per kg
of incoming bag, at the lob price plus the ice. Cost per kg pushed is (C_bag + k c_plug) / L(k);
C_bag (reactor, skins and electronics, tankage, mining kit, outbound share) is not free even
though the water is. Parent scratch: low k wins below about $740/kg of bag (plug at the $26.6/kg lob price), but catch radius
shrinks with k and pushes it back up.
**Catch radius**: the largest lateral miss of the bag's centre that still lands the whole bag on
the plug (plug radius minus 0.18 m bag radius; ~0.12 m at k = 4, ~0.26 m at k = 8.5 for a 0.38 m
deep lens, parent sizing). Open in S52: lens sweep, punch-through, safe overlap (sets the trigger),
backup pulse, k = 1-4. S51 is answered and printed as `sec:saturn_cycle_priced` on the compact plug (k = 4);
the shaped-plug ceiling (S52) stays unrun and moves the Saturn break-even little ($309 -> $278).
_Avoid_: "Earth charge" (reads as the incoming mass); "Iapetus plate" for the Earth bag plate (nothing at Iapetus catches PuffSats in this
scenario); "the bullet spreads the bag" as the primary mechanism.
