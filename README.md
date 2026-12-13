# Cabin-Hydrated Gel Quilt with Level-Fill Dosing to Shield the Fetus from Cosmic Neutrons

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Space & Aerospace](https://unpatentable.org/innovation/?domain=space-aerospace)
**Subdomain:** [Radiation Shielding](https://unpatentable.org/innovation/?domain=space-aerospace&subdomain=radiation-shielding)

---

### Why We Invented This Technology
Well over a million airline pilots and cabin crew (my rough estimate, not a searched figure) are among the most radiation-exposed workers, at about 2-5 mSv a year (ICRP 2016, as cited by Lei et al.), and they fly with no shielding at all; pregnant crew are the most exposed to harm. Lei, Dyer & Ryden (Journal of Space Weather and Space Climate, accepted July 2026) modelled a February 1956-class solar storm delivering about 5 mSv on a single polar flight at 40,000 ft, equal to 60-100 ordinary long-haul flights and several times the commonly used 1 mSv pregnancy limit (limit quoted from memory). Shielding was always dismissed as too heavy to fly, but Ryu et al. (Nature Communications, September 2026) made boron nitride nanotube fibres over 1 GPa strong that can be woven into neutron-absorbing textiles, and Flandy et al. (Advanced Materials, April 2026) reported a hair-thin stretchable nanotube film cutting neutron transmission by 72%. Both results are for thermal neutrons, so whether they help against the fast neutrons that carry much of the dose at altitude is unproven; individual risk per person is small, but if nothing changes this workforce keeps accumulating unmitigated dose and a rare severe storm could expose thousands of crew and passengers in one day.

### The Innovation
## Abstract
A flat, dry quilt of about 0.5 kg is carried aboard and hydrated at cruise with 8–12 L of cabin water. Superabsorbent sachets swell into a hydrogen-rich gel moderator over the abdomen, and boron nitride nanotube (BNNT) plies between the gel layers capture the slowed neutrons. A "level-fill" calculation sets the water dose for each cell, so gel goes only where maternal tissue, neighbours, cargo and fuel leave gaps. The takeoff mass penalty is the dry kit alone. The scope is deliberately limited: the quilt targets neutrons below 10 MeV. It is estimated to cut total fetal equivalent dose by 5–9% alone and 10–18% combined with seat choice.

## Background & Prior Work
Neutrons deliver roughly half the dose at cruise altitude. Most of that comes from neutrons above 10 MeV, which no wearable mass stops. Thermal neutrons, the only ones boron absorbs strongly, contribute under about 2% (estimates from published spectra and ICRP coefficients). Absorber-only products therefore cannot deliver a meaningful cut. This covers BNNT aircrew clothing and cabin linings (US20130119316A1), the University of Cincinnati smock proposal for pregnant aircrew, and recent BNNT textiles reporting 19.3% thermal-neutron attenuation per 76 µm layer.

Hydrogen mass is required, and three lines of work supply it elsewhere. PERSEO filled a garment with about 22 L of station water against solar protons. Ghent University developed superabsorbent hydrogels for spacecraft. Battistoni et al. computed that mid-cabin positions cut effective dose by up to about 14%. None of these meters hydration per cell from a map of the aircraft's existing shielding, and none targets aviation neutrons.

## Competitive Landscape & Strategic Edge
BNNT suppliers and textile groups market neutron absorption, but their data are thermal-neutron data, the wrong band for people at altitude. Space-garment developers (AstroRad, PERSEO) design for protons and carry or fill fixed geometries. Dose services (CARI, EPCARD, NAIRAS-type codes) compute route dose in free atmosphere and ignore the cabin. The blind spot is that an airliner already carries tonnes of hydrogen as passengers, fuel and baggage, while a seated occupant still has an open "window" toward the upper front. This concept treats existing mass as the primary shield and adds only trim water where that shield is thin. The result is near-zero takeoff mass and no aircraft modification or certification.

## Core Concept
**Design target.** The fetal dose is split into three bands, and the shares below are estimates.
- **Thermal and epithermal neutrons:** under 2% of total fetal equivalent dose.
- **Moderable band (about 0.1–10 MeV evaporation neutrons, radiation weighting factor near 20):** about 15–20%.
- **Penetrating band (neutrons above 10 MeV, protons, electromagnetic particles, muons):** the remainder, with attenuation lengths near 100 g/cm².

Only the moderable band can be removed at acceptable mass, and hydrogen removes it most efficiently per gram. The quilt therefore supplies hydrogen from water already aboard and uses BNNT only as a structural, immobilised capture layer.

**Hardware.** The quilt has 12 cells, each 15 × 15 cm, for a total of 0.27 m². The shell is thermoplastic polyurethane film of 100–150 µm with gusseted side walls that allow 0–8 cm of swollen thickness (up to 1.8 L per cell).
- Each cell holds four removable sachets of sodium polyacrylate superabsorbent in airlaid cellulose, at about 20 g of polymer per litre of design fill. The swelling capacity of at least 50 g/g in low-mineral cabin water is an assumption to verify.
- A surface-crosslinked, high-permeability grade is used to avoid gel blocking, so water wicks evenly through the stack.
- Each cell has a numbered one-way fill port.
- A graduated 2 L collapsible jug meters the water.
- Seams are shingled so adjacent cells overlap, limiting neutron streaming.
- A tether loops to the seat belt, and an insulating cover sits against the body.
- Dry mass is about 0.5 kg (60 g BNNT, 200 g polymer, shell and jug). The kit passes airport security because it contains no liquid.

**Capture competition.** Between the sachets sit BNNT plies, woven or film, at about 55 g/m² each, encapsulated in the shell film. BNNT of natural isotopic composition is about 8% boron-10 by mass. One ply therefore carries about 2.6 × 10^19 boron-10 atoms per cm² and captures roughly 10% of thermal neutrons per perpendicular crossing (3,840 barn cross-section).
- At 6 cm swollen thickness the ply pitch is 1.5 cm, below the 2.8 cm thermal diffusion length in water, so a diffusing neutron crosses plies repeatedly.
- The homogenised boron capture rate is about 0.068 cm⁻¹ against 0.022 cm⁻¹ for hydrogen. About 75% of captures therefore occur on boron (estimate), emitting a 0.48 MeV photon in place of hydrogen's 2.2 MeV photon.
- This borrows the "beneficial competition" principle of hail suppression: many small competitors starve the damaging pathway.
- The dose value is second-order. It prevents the moderator becoming a gamma source beside the fetus and is estimated to recover 5–10% of the quilt's benefit.
- Immobilised boron nitride is specified instead of dissolved boric acid or borax because those are classified as reproductive toxicants (EU CLP). Hexagonal boron nitride-filled film at equal boron loading is the low-cost substitute.

**Level-fill dosing.** This is the central mechanism. Like a seedability map in cloud seeding, the calculation applies seed mass only where the natural process is deficient.
1. Build a coarse voxel model (10–20 cm) of the aircraft type. Populate it from the load sheet: seat occupancy, container weights, tank quantities, and the wearer's posture and gestational week.
2. For each of N equal-area directions from the uterus (N ≈ 192), sum the water-equivalent areal density x_j of everything along the ray: maternal tissue, neighbours, seat, baggage, fuel, structure.
3. Assign each quilt cell k the directions it covers, giving it an existing cover x_k and a weight w_k. The weight is the angular fluence of the moderable band (from PARMA/EXPACS-type models) multiplied by the fetal dose coefficient.
4. Minimise D = Σ w_k·exp(−(x_k + t_k)/λ) subject to Σ A_k·t_k = V, where t_k is gel thickness, A_k is cell area and V is the water budget. The attenuation length λ is about 6–9 cm of water for this band (estimate, to be fitted by Monte Carlo).
5. The solution is t_k = clamp(L + λ·ln(w_k/A_k) − x_k, 0, t_max). The single level L is raised until the water budget is used. Cells already covered beyond the level receive nothing.
6. Output a recipe card in 250 mL steps per numbered cell. An optional mid-flight top-up applies where centre-tank fuel burn opens the lower directions.

Recipes can be precomputed as lookup cards per aircraft type, seat zone and trimester, so no onboard computing is needed. The same calculation ranks seats by residual dose as a by-product.

**Operation.** The quilt stays dry and stowed for taxi, takeoff and climb. At cruise the wearer or crew fills cells per the card. The gel sets in minutes, cannot slosh, and does not spill if punctured. The 8–12 kg load is comparable to a lap infant. It rests on the thighs and the seat-belt tether, not on the abdomen. Before descent it is folded (about 40 × 30 × 9 cm) and stowed like a carry-on. Climb and descent contribute only a few percent of long-haul dose (estimate), so stowage costs little. Sachets are single-flight items, and the shell and plies are reused.

**Expected performance and embodiments.** These figures are estimates pending Monte Carlo confirmation.
- Six centimetres of gel transmits about 35–50% of moderable-band dose equivalent. This follows from the 0.103 cm⁻¹ fission-spectrum removal cross-section of water and the softer evaporation spectrum.
- In later pregnancy the thin anterior abdominal wall carries an estimated 60–70% of the fetal moderable-band dose.
- The quilt alone therefore cuts total fetal equivalent dose by about 5–9%.
- Combined with a mid-cabin seat chosen from the same map, the estimate is 10–18%. This is not additive, because both remove the same band.
- The ceiling for any hydrogen layer under 10 g/cm² is about 20%.

An optional embodiment for lie-flat seats and crew bunks drapes the quilt over a low inflatable cradle, since a supine posture turns the thin anterior wall toward the downward-peaked flux. A second optional embodiment uses liquid water without superabsorbent, so the quilt can be drained before descent. Its risk is spillage onto cabin systems.

## Physics & Logical Feasibility
Elastic scattering on hydrogen is the dominant energy-loss route for 0.1–10 MeV neutrons. A gel of 98% water has essentially water's hydrogen density (6.7 × 10^22 atoms per cm³). Removing a 1 MeV neutron from the fast band lowers its dose coefficient by more than an order of magnitude, so moderation alone does most of the work and capture is a refinement. Mass is conserved: the water is aboard at takeoff as potable supply, so only the dry kit adds mass. The level-fill problem is convex, and its closed-form solution is the standard water-filling result.

Critical assumptions:
- The band shares and attenuation length are estimates.
- The gel adds little secondary production from the penetrating band, which is plausible for low atomic numbers at 6 g/cm² but needs simulation.
- The polymer reaches design swelling in cabin water.

## Implementation Readiness & Key Constraints
A 24–30 month programme fits within about $460,000.
- **Simulation ($70,000):** PHITS, Geant4 or FLUKA with pregnant phantoms and a cabin model, fitting λ and checking secondary production.
- **Prototypes ($90,000):** twenty units, with BNNT purchase the dominant cost.
- **Ground tests ($80,000):** californium-252 and americium–beryllium sources, a tissue-equivalent phantom, and bubble detectors or a tissue-equivalent proportional counter.
- **Flight tests ($90,000):** paired phantoms with passive track detectors on polar routes.
- **Safety work ($70,000):** flammability, ergonomic and obstetric review.
- **Contingency ($60,000).**

Constraints:
- Airline consent is needed to draw about 10 L from cabin taps.
- The hydrated quilt must be restrained and stowed.
- BNNT must stay encapsulated, because nanotube inhalation toxicity is unsettled.
- BNNT price and supply are a material risk, mitigated by the hexagonal boron nitride substitute.

## Utility & Purpose
Pregnant aircrew and frequent flyers face a 1 mSv fetal limit that a season of long-haul flying can approach. Today the only tools are fewer flights, lower routes or grounding. The quilt offers a physical measure costing 0.5 kg of takeoff mass, usable on any aircraft without modification. It removes roughly half of the highest-weighted neutron band through the directions it covers. It also gives users an honest number where existing absorber fabrics imply protection they cannot give. Immediate users are pregnant passengers, pregnant crew during rest periods, and airlines' occupational health programmes applying the ALARA principle (as low as reasonably achievable).

## Potential Applications & Impact
The dosing method outlasts the quilt. A validated per-seat map of directional shielding enables several things:
- dose-aware seat and bunk assignment;
- load-planning rules that place hydrogen-rich cargo beneath designated rows;
- better placement of onboard dosimeters, whose readings depend on position.

The dry-carry, hydrate-on-site format transfers to other settings where water is available but mass or security rules prevent carrying shielding. Examples are high-altitude business jets, stratospheric balloon tourism, and radiological emergency shelters.

The longer-term effect is on practice. Aviation shielding claims would be reported by neutron energy band and as a fraction of total dose. That steers BNNT textile development toward hydrogen-carrying hybrids and away from absorber-only garments.

## Market/Adoption Feasibility (If Applicable)
Unit material cost is dominated by BNNT. The boron nitride-filled film variant should bring a kit to consumer-accessory pricing, though no price is claimed here. There are two adoption paths. Passengers can buy the kit directly, since a dry textile and a recipe card need no certification. Airlines can issue kits to crew, which requires a cabin-safety assessment. Enablers are existing diaper-grade superabsorbents, film welding, and open dose codes. Barriers are the modest effect size, crew workload for filling, water-use policy, and liability over health claims. Open publication lets occupational-health bodies specify the method without licensing.

## Risk & Counterarguments
- **Effect size.** A 5–9% cut may be judged not worth 10 kg on the lap. Flying 2,000 ft lower or choosing a lower-latitude route gives more, and the quilt should be presented as complementary.
- **False reassurance.** Users may overestimate the protection, so labelling must state the band limit.
- **Model error.** Monte Carlo may show smaller benefit if secondary production or streaming at seams is larger than assumed.
- **Physical hazards.** A 10 kg object is a turbulence hazard if untethered, and cold fill water causes discomfort.
- **Gel performance.** Gel blocking could leave cells uneven.
- **Obviousness.** The device combines known elements, so the level-fill dosing carries the inventive weight.
- **Regulation.** Regulators may treat dose claims as medical claims.

## Open Questions & Future Research Directions
- What are the true band shares of fetal dose by trimester and posture?
- What are the fitted attenuation length and secondary production in gel?
- How much do neighbours and baggage contribute to the directional map, and how variable is it between flights?
- Does a hydrogen-richer fill or a deuterium-free additive change anything measurable?
- Can superabsorbent sachets be dried and reused?
- Can a seat-integrated version draw and return water through the galley system, removing the manual fill?
- Do measured in-flight phantom doses confirm the combined 10–18% estimate?
- For solar particle events, does the softer spectrum raise the moderable share enough to justify rapid deployment protocols?

## Novelty Threshold Justification
**Medium Novelty.** The elements exist separately: in-situ water filling ([PERSEO](http://radbiophys.unipv.eu/index.php/the-perseo-project/)), superabsorbent shielding gels ([Ghent](https://www.researchgate.net/publication/393780836_For_Radiation_Protection_Just_Add_Water)), boron-loaded gels ([MDPI review](https://www.mdpi.com/1996-1944/19/24/5298)), BNNT aircrew clothing ([US20130119316A1](https://patents.google.com/patent/US20130119316A1/en)), and cabin-position dose differences ([Battistoni et al.](https://www.sciencedirect.com/science/article/abs/pii/S0273117705005090)). The three searches did not find the following:
- per-cell metered hydration set by a level-fill solution over a load-sheet-derived directional shielding map;
- a dry-carried, cabin-hydrated moderator for aviation neutrons;
- immobilised boron nitride plies pitched below the thermal diffusion length as a non-toxic capture competitor.

Three searches cannot establish absence, so the claim is narrowed to this combination.

## References & Prior Art Checks
- [US20130119316A1](https://patents.google.com/patent/US20130119316A1/en), BNNT materials for radiation shielding.
- [University of Cincinnati poster](https://med.uc.edu/docs/default-source/default-document-library/2020prp-posters.pdf?sfvrsn=ade4f868_0), Chauhan, Spitz and Schulz.
- [BNNT fibre textiles, Nature Communications 2026](https://www.nature.com/articles/s41467-026-77427-x).
- [PERSEO garment paper](https://www.researchgate.net/publication/324791279_A_water-filled_garment_to_protect_astronauts_during_interplanetary_missions_tested_on_board_the_ISS).
- [Aircraft shielding model](https://www.osti.gov/etdeweb/biblio/22101535).
- Recalled, not searched: ICRP Publication 103; Sato's PARMA/EXPACS model; Chen and Mares, Health Physics 2008, fetal doses in commercial flights.

**Prior art searched:**
1. "superabsorbent polymer hydrogel radiation shield hydrated in situ water-filled garment PERSEO astronauts neutron". Used: PERSEO project page, "For Radiation Protection, Just Add Water", the MDPI hydrogel review, and [Phys.org coverage](https://phys.org/news/2025-02-hydrogels-ideal-astronauts.html).
2. "boron nitride nanotube fabric aircrew pregnant cosmic radiation neutron shielding garment aircraft cabin". Used: US20130119316A1, the Cincinnati poster, [Phys.org on the KIST fibres](https://phys.org/news/2024-09-space-cosmic-boron-nitride-nanotube.html), and the Nature Communications paper.
3. "aircraft structure fuel passengers shielding effect dose variation location inside aircraft FLUKA Monte Carlo aircrew effective dose". Used: Battistoni et al. 2005, the OSTI records, and the [arXiv Geant4 study](https://arxiv.org/pdf/2112.07911).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/cabin-hydrated-gel-quilt-with-level-fill-dosing-to-shield-the-fetus-from-cosmic-neutrons)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-cabin-hydrated-gel-quilt-with-level-fill-dosing-to-shield-the-fetus-from-cosmic-neutrons)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-cabin-hydrated-gel-quilt-with-level-fill-dosing-to-shield-the-fetus-from-cosmic-neutrons)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Cabin-Hydrated-Gel-Quilt-with-Level-Fill-Dosing-to-Shield-the-Fetus-from-Cosmic-Neutrons.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Cabin-Hydrated-Gel-Quilt-with-Level-Fill-Dosing-to-Shield-the-Fetus-fr.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Cabin-Hydrated-Gel-Quilt-with-Level-Fill-Dosing-to-Shield-the-Fetus-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/FN5R8Sws08uxQndbWYLebjB1NsgsSJ2EOR3ifT9qxhE)
- [View Implementation Guide on Arweave](https://arweave.net/zE8jzaZIwL7GKdkMkNqgncTcZDunyZQHUUfrEME8a7I)

**Suggested Citation:**
> Unpatentable.org (2026). *Cabin-Hydrated Gel Quilt with Level-Fill Dosing to Shield the Fetus from Cosmic Neutrons.* Defensive Publication Series.
> https://unpatentable.org/innovation/cabin-hydrated-gel-quilt-with-level-fill-dosing-to-shield-the-fetus-from-cosmic-neutrons

---

```json
{
  "domain": "Space & Aerospace",
  "subdomain": "Radiation Shielding",
  "published": "2026-12-13",
  "arweave_main_tx": "FN5R8Sws08uxQndbWYLebjB1NsgsSJ2EOR3ifT9qxhE",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "zE8jzaZIwL7GKdkMkNqgncTcZDunyZQHUUfrEME8a7I",
  "value_unlocked": "$4B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
