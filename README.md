# Hammer-Driven Torsional-Wave Flushing Line for Mud-Roofed Hillside Trench Reservoirs

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Agriculture & Food Systems](https://unpatentable.org/innovation/?domain=agriculture-food-systems)
**Subdomain:** [Drought-Resilient Systems](https://unpatentable.org/innovation/?domain=agriculture-food-systems&subdomain=drought-resilient-systems)

---

### Why We Invented This Technology
Docket: open problem #12424 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
Village ponds stay open partly because closed ones cannot easily be cleaned of silt. This design removes that obstacle. Water is stored in narrow, below-grade trenches under a traditional pole-mat-mud roof, which cuts estimated evaporation by about 94%. A disc-finned steel pipe lies along each V-shaped floor and exits through the downhill wall. Hammer blows send torsional pulses up the pipe. Water carries no static shear, so it barely loads the pipe, while silt grips it and is remoulded into slurry. Freed silt becomes nearly transparent in turn, so a liquefaction front advances uphill from an open outlet. Two people can flush a bay from outside, without pumps, electricity or entry.

## Background & Prior Work
Farmers mostly use open micro-dams. Roofed runoff tanks (berkads) exist, but silt must be trapped at the inlet or dug out. [US2442358A](https://patents.google.com/patent/US2442358A/en) drains silt through slots beneath the deposit. [CN225113919U](https://eureka.patsnap.com/patent/CN225113919U) lowers a motor-shaken rod and jetting pipe into silt at a flood gate. Neither search excerpt describes torsional pulses guided along a fixed floor line, or a front that starts at the outlet.

**Margin over the incumbent:** each filled cubic metre should deliver about 2.8 times more dry-season water than an open micro-dam.
**Basis (estimates):** an open pond 1.5 m in mean depth losing 7 mm/day for 150 days loses 1.05 m, leaving 30%. This design loses 4% to evaporation and about 11% to flushing, leaving 85%. 85 ÷ 30 ≈ 2.8. Seepage is excluded from both.

## Competitive Landscape & Strategic Edge
Shade cloth, floating covers and modular floats reduce evaporation but are imported, exposed to wind, and get in the way of desilting. Sand dams protect water well, but need coarse sediment, and silty catchments clog them. Rigid closed tanks work but cost too much at irrigation volumes. Dredgers and vibrating rods need open access and motors. The blind spot is treating evaporation and sedimentation as separate problems: every good roof makes desilting harder, so villages leave ponds open. This design reverses the assumption that a reservoir must be opened to be cleaned. Its edge is a cleaning tool built into the floor, made from common pipe and driven by a sledgehammer.

## Core Concept
**What the torsional wave does.** Torsional waves do not themselves stop evaporation; the roof does. The waves solve the problem that makes a cheap roof impractical, which is silt removal from a closed trench. Three assumptions are inverted: the reservoir is a slot rather than a pool, it is cleaned while closed, and cleaning starts at the outlet rather than at the silt surface.

**Reservoir.** One bay is 24 m long and holds about 98 m³; a village builds four or more in parallel.
- *Section:* a V-floor 1.0 m high with 50° sides, then battered walls rising 2.0 m to a 2.4 m top width. The floor falls 3% towards the downhill end, where water is 3.0 m deep. Headspace is 0.3 m.
- *Lining:* 0.3–0.5 mm polyethylene film against smoothed soil, protected by stone pitching and a smooth lime-soil or lime-cement render.
- *Roof:* 120 mm poplar poles at 0.4 m centres, woven mats, film and 0.12 m of mud plaster. Estimated bending stress is about 7 MPa under 2.0 kPa dead load plus 1.5 kPa snow or maintenance load. Animals and vehicles are fenced out. Air leakage should stay below one headspace change per hour.
- *Inlet:* the bays sit beside the gully, never across it. A side intake with a stone rack feeds a 200 × 200 mm orifice, passing about 75 L/s at 0.5 m head. Four bays fill in roughly 1.5 hours. The full-water level equals the armoured return-sill level, so excess flow goes back to the gully. Storage is below grade, so there is no raised embankment for a flood to breach.

**Flushing line.** A welded 48.3 × 3.2 mm steel pipe runs the full floor length, its axis 0.16 m above the invert, on greased hardwood saddles every 2.4 m. Steel discs of 80 mm outer radius and 2 mm thickness are welded square to the axis every 0.20 m. They move edge-on, so they displace almost no water, but they lock the silt between them into a rotating cylinder. The uphill end is free. The downhill end passes through a greased-rope packing gland into a dry, drained outlet pit. It carries a hub with six striking lugs at 0.12 m radius. A 150 mm slurry gate sits beside the gland at invert level.

**Pulse design.** The disc-loaded pipe has torsional stiffness GJ ≈ 18,300 N·m² and rotary inertia I ≈ 0.0069 kg·m²/m. This gives:
- Wave speed c = √(GJ/I) ≈ 1,630 m/s
- Torsional impedance Z = √(GJ·I) ≈ 11 N·m·s/rad

A hammer of mass m and speed v striking at radius a produces peak torque T₀ ≈ Zv/a, reduced by hub inertia, and a decay time of about ma²/Z. A 5 kg hammer at 5 m/s, with hub inertia held to 0.02 kg·m² or less, gives about 365 N·m for 8 ms. Each blow puts about 49 J into the wave and moves the disc rims about 20 mm. A *short* striking arm works better than a long lever because it matches the hammer to the pipe. This is the impedance-matching logic of satellite radio feeds, and the discs act like a slow-wave structure.

**Self-advancing front.** Silt of shear strength τ resists the line with torque per metre q = 2πR²τ, where R is disc radius. The forward wave loses q/2 per metre, because the resisting torque radiates equally in both directions. First-pulse reach is therefore 2T₀/q:

| Material around line | q (N·m/m) | Effect on a 365 N·m pulse |
|---|---|---|
| Water | under 1 | passes almost unchanged |
| Silt at 1 kPa | 40 | reaches about 18 m |
| Silt at 3 kPa | 121 | reaches about 6 m |
| Remoulded silt at 50 Pa | 2 | loses about 24 N·m over 24 m |

Each blow passes through silt already freed and spends itself on silt that is still firm. Liquefaction begins at the gate, so slurry always has an exit. The wave travels uphill while mud travels downhill.

**Drainage conditions.** The remoulded core moves under full pond head if its yield stress is below ρgHR/(2L) ≈ 49 Pa, for head H = 3 m and length L = 24 m. In a nearly empty bay, the floor slope alone moves a full 0.66 m silt layer below about 80 Pa. As the core leaves, side silt weaker than about 1 kPa slides down the 50° walls into the line. If mud is too stiff, the optional embodiment feeds clean water through the hollow pipe and 3 mm holes beside the discs.

**Operating procedure.**
1. Fill the bay and let it settle for 24–72 hours.
2. Flush within about 10 days, before silt exceeds 1 kPa. The roof keeps it wet, so it never bakes hard.
3. Crack the slurry gate open and strike lugs at about 20 blows per minute. Budget 200–500 blows (estimate).
4. Weigh a one-litre bottle of outflow. Continue while it exceeds 1.15 kg; throttle or close the gate when it runs thinner.
5. Perform the *ring test*: strike once with the gate shut. A clean line rings near c/2L ≈ 33 Hz, felt by hand or logged by a phone accelerometer. A silted line gives a dead thud. If dead, repeat step 3.
6. Spread the slurry on terraces as soil.

At a severe 50 g/L inflow, each filling leaves about 4.9 t, or 8.7 m³, of wet silt per bay. Flushing it at 450 g/L uses about 9 m³ of water, normally replaced by the next storm.

## Physics & Logical Feasibility
Remoulding the 0.02 m³/m core at 500 Pa mean strength and a strain of 10 takes about 100 J/m, or 2.4 kJ per bay. At 25% coupling this is roughly 200 blows. Peak pipe shear stress is about 38 MPa, modest for steel. Gravity, not the hammer, supplies the energy that moves the mud.

The evaporation estimate assumes one headspace change per hour across a 12 g/m³ humidity difference, giving about 0.4 mm/day against 7 mm/day in the open. Imperial College work on [pipe buried in sand](https://spiral.imperial.ac.uk/entities/publication/b19db603-3ffe-4751-8d06-b636c19776fd) confirms strong torsional loss into surrounding ground, but at small amplitude and kilohertz frequency. The critical untested assumption is that local silt remoulds below about 50–80 Pa. Vane tests must confirm this before construction.

## Implementation Readiness & Key Constraints
Every component exists; the combined behaviour is unproven. Suggested roadmap, with estimated costs:
- **Months 0–6:** a 6 m transparent-sided trough with three local silts, measuring torque decay, front speed and slurry yield stress (about $150,000).
- **Months 6–15:** one full 24 m bay, tested at 10, 50 and 100 g/L.
- **Months 15–36:** ten village sites through two wet seasons, with open-pond controls.

The total should stay near $1.5 million, far below the ceiling. Stop or redesign if, after flushing, more than 15% of each deposit remains.

Key dependencies are a welder, sound poplar, liner film and a site with natural fall for the outlet. Slope stability needs checking because leakage could trigger movement. Flat land requires a pumped outlet pit and is outside the primary embodiment.

## Utility & Purpose
The design serves hillside smallholders who capture storm runoff but lose it before crops need it. Four bays store about 390 m³ and should deliver roughly 330 m³ per filling, enough for supplemental irrigation of about 0.3 ha at 1,000 m³/ha. It addresses all three stated failures: heat and wind loss, sediment filling, and first-storm breach. Desilting labour also falls sharply. Digging 8.7 m³ after each of three fillings takes about 26 person-days per bay annually, at 1 m³ per person-day. Three one-hour flushes by two people take six person-hours. Workers avoid entering a wet, confined trench, and the roof reduces drowning and mosquito hazards.

## Potential Applications & Impact
The flushing line could be retrofitted to berkads, covered cisterns and irrigation settling basins with a sloped floor and an accessible low wall. Larger versions could use a tripod-dropped weight. Related uses include sludge removal from village wastewater tanks, silt traps on spate-irrigation canals and fish-pond sumps.

For researchers, the self-advancing front offers a way to deliver mechanical energy selectively to solids at a distance through water. It could also make torque decay a low-cost measure of sediment strength. The wider effect would be to reopen small closed reservoirs as a practical category in silty catchments, where sand dams perform poorly. Recovered silt returns to terraces instead of being lost, linking water storage with soil rebuilding.

## Market/Adoption Feasibility (If Applicable)
Estimated cost per bay is $1,700: about $225 for pipe and discs, $80 for hub, gland, gate and saddles, $350 for roofing, $320 for lining, and $700 for 140 person-days at $5. That is about $17/m³ of capacity. An open pond is cheaper to dig, so the case rests on delivered water, lasting capacity and reliability, not lowest first cost. Households can contribute labour and poles, leaving steel and film as the main cash purchases. One welding workshop could serve many villages. Barriers are initial cash, shared maintenance rules and the need for one successful local demonstration. Bays can be added one at a time.

## Risk & Counterarguments
Clay-rich mud may stay too stiff, bridge over the line or adhere to the walls; early flushing, smooth render and the optional water feed reduce this. Neglected silt could exceed 3 kPa, shortening pulse reach and requiring many more blows. Steel will corrode, so coating and inspection are needed. Poplar may rot in humid headspace and need replacing after perhaps 5–8 years. Roof collapse is the main safety risk: load limits, fencing and seismic pole anchorage are essential. Operators need eye and hearing protection and must stand clear of the slurry gate. Slurry must go to terraces, not streams. Diversion also needs agreement with downstream users. Stored water is for irrigation; drinking requires treatment.

## Open Questions & Future Research Directions
Priority questions are how quickly different loess and clay deposits gain strength under still water, and how far their yield stress falls after repeated torsional pulses. Tests should map front speed against disc radius, spacing and blow energy, including reflections from the free uphill end. Researchers should check whether the ring test separates a clean line from one with patchy silt or tight saddles. Further work could compare steel with bamboo or recycled-plastic discs, optimise a pendulum hammer for less physical effort, and measure roof leakage in windy conditions. Longer bays may need tapered disc loading so that impedance changes gradually and pulses retain torque.

## Novelty Threshold Justification
**Medium Novelty:** roofed tanks, bottom flushing and vibration-assisted silt loosening are known separately. The closest found art is [CN225113919U](https://eureka.patsnap.com/patent/CN225113919U), a lowered, motor-shaken rod with jetting, and [US2442358A](https://patents.google.com/patent/US2442358A/en), under-deposit drainage. From recall, sonic drilling and torsional impact tools also send energy along pipes. New here is the combination of a permanent edge-on disc line in a closed trench, hammer-matched torsional pulses entering at the outlet, and a front that advances because remoulded silt stops absorbing the wave. The same line reports completion by ringing. The searches found no disclosure of this mechanism, but reviewed excerpts only and cannot prove absence.

## References & Prior Art Checks
- [US2442358A, desilting basin](https://patents.google.com/patent/US2442358A/en)
- [CN225113919U, flood-gate silt flushing](https://eureka.patsnap.com/patent/CN225113919U)
- [CN105839586B, reservoir silt reduction](https://patents.google.com/patent/CN105839586B/en)
- [Guided waves in pipe buried in sand](https://www.sciencedirect.com/science/article/pii/S0022460X1500190X)
- [Berkad](https://en.wikipedia.org/wiki/Berkad)
- [Water from Roads](https://www.ircwash.org/sites/default/files/213.1-06WA-18984.pdf)
- Afghanistan BAEF, Section 2.3.2 (as quoted in the problem statement)

**Prior art searched:**
1. "patent torsional vibration rod or pipe with discs liquefy settled silt sediment reservoir desilting flushing bottom outlet": used US2442358A, CN225113919U, CN105839586B.
2. "torsional stress wave pulse along buried pipe string impact fluidize loosen sediment sludge tank removal torsional guided wave attenuation water vs sediment": used the Imperial College buried-pipe study.
3. "roofed trench runoff tank berkad birka evaporation siltation desilting sediment flushing low-cost underground rainwater reservoir smallholder": used Berkad, Water from Roads.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/hammer-driven-torsional-wave-flushing-line-for-mud-roofed-hillside-trench-reservoirs)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-hammer-driven-torsional-wave-flushing-line-for-mud-roofed-hillside-trench-reservoirs)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-hammer-driven-torsional-wave-flushing-line-for-mud-roofed-hillside-trench-reservoirs)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Hammer-Driven-Torsional-Wave-Flushing-Line-for-Mud-Roofed-Hillside-Trench-Reservoirs.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Hammer-Driven-Torsional-Wave-Flushing-Line-for-Mud-Roofed-Hillside-Tre.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Hammer-Driven-Torsional-Wave-Flushing-Line-for-Mud-Roofed-Hillside-T.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/TOgJ2pAWgxWNVe6PZ0Aq5zb1W0JMCERne9YLIsHBXUE)
- [View Implementation Guide on Arweave](https://arweave.net/evjljk1HyrwVVBGMSIQVTnEqj9vEiFg7EScD83dOHP0)

**Suggested Citation:**
> Unpatentable.org (2026). *Hammer-Driven Torsional-Wave Flushing Line for Mud-Roofed Hillside Trench Reservoirs.* Defensive Publication Series.
> https://unpatentable.org/innovation/hammer-driven-torsional-wave-flushing-line-for-mud-roofed-hillside-trench-reservoirs

---

```json
{
  "domain": "Agriculture & Food Systems",
  "subdomain": "Drought-Resilient Systems",
  "published": "2026-12-29",
  "arweave_main_tx": "TOgJ2pAWgxWNVe6PZ0Aq5zb1W0JMCERne9YLIsHBXUE",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "evjljk1HyrwVVBGMSIQVTnEqj9vEiFg7EScD83dOHP0",
  "value_unlocked": "$0.3B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
