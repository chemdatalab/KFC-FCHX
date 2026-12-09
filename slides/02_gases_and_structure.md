---
marp: true
theme: upol-16x9
lang: en
paginate: true
math: katex
---

<!-- _class: lead -->

# Overview of Physical Chemistry KFC/FCHX 1. Gases (and a bit of other states of matter)

Karel Berka

---

## Syllabus

- 1. States of matter Gaseous state – equation of state of an ideal gas, mixtures of ideal gases, real gases and their equation-of-state behavior, the critical state and liquefaction of gases. Solid state – crystal structure, X-ray structural analysis, crystal lattice defects, phase transitions. Liquid state – equation-of-state behavior of liquids, vapor pressure above a liquid, surface tension, viscosity. 2. Kinetic theory of the ideal gas Pressure of a gas. Equipartition principle. The Maxwell–Boltzmann distribution law. Intermolecular collisions. 3. Equilibrium thermodynamics – the first law The first law of thermodynamics. Volume (pV) work. Reversible and irreversible processes. Heat capacities. Enthalpy. Adiabatic processes. Thermochemistry. Calorimetry. 4. Equilibrium thermodynamics – the second and third laws The second law of thermodynamics. Heat engines. Entropy and its statistical interpretation. Thermodynamic equilibrium. The Helmholtz and Gibbs energies. Maxwell relations. Dependence of the Gibbs energy on pressure and temperature. Dependence of entropy on temperature. The third law of thermodynamics. Entropy values according to the third law of thermodynamics. 5. Phase equilibria Homogeneous and heterogeneous systems and their characterization. Chemical potential. The phase rule. Phase diagrams of one-component systems. Phase transitions. The Clapeyron and Clausius–Clapeyron equations. 6. Solutions and multicomponent systems Raoult's law and its consequences. Osmotic pressure. Solubility of solids. Phase diagrams of two-component systems. Three-component systems. Partition (distribution) equilibrium. Equilibria at phase interfaces – adsorption. 7. Chemical equilibrium The condition for chemical equilibrium. The equilibrium constant and its dependence on p and T. The reaction isotherm. Chemical equilibrium in non-ideal systems. Activity. 8. Equilibrium electrochemistry of the bulk phase Faraday's laws of electrolysis. Electrolytic dissociation. Conductivity of electrolyte solutions. Activity and the activity coefficient of electrolyte solutions. Ionic strength. Debye–Hückel theory. Weak electrolytes and their dissociation. Theories of acids and bases. Autoprotolysis. pH. Hydrolysis of salts. Buffers. Sparingly soluble electrolytes. 9. Electrochemistry of equilibrium heterogeneous systems Electrochemical potential. Galvanic cells. The Nernst equation. Standard electrode potentials. Classification and examples of the individual groups of reversible electrodes. Ion-selective electrodes. Electrode kinetics. 10. Chemical kinetics Basic concepts. Rate equations of first- and second-order reactions. Determining the order of a reaction. Simultaneous reactions. Chain reactions. The effect of temperature on reaction rate. Collision theory. Activated-complex (transition-state) theory. Molecular dynamics. Homogeneous, heterogeneous, and enzymatic catalysis. 11. Chemistry of colloidal systems Classification and description of colloidal systems. The most important properties of colloidal solutions. Phase and molecular colloids. Emulsions. Aerosols.

---


- LESSON MAP

- 90 min · flipped classroom

- 2. Gases, Kinetic Theory, and the Structure of Condensed Phases


- 0–5

- Entry ticket

- Clicker 0 — how c(rms) changes with temperature.


- 5–13

- Anchor

- Slides 5–9: pressure as a result of collisions, the Maxwell distribution. Just a top-up, not a lecture.


- 13–28

- Peer instruction I

- Clicker 1 (He vs N₂ in one vessel) and clicker 2 (compressibility factor).


- 28–48

- At the board

- Four groups: mean free path, critical parameters from vdW, airbag, diffusion vs. speed.


- 48–53

- Break



- 53–70

- Condensed phases

- Slides 24–32: liquid, RDF, solid. Quick pace, RDF as the connecting thread.


- 70–80

- Predict–verify

- Quantum dots: size vs. color. Vote, then Eg ~ 1/d².


- 80–90

- Exit ticket

- Two questions + the assignment for Thermodynamics I.

- 34 slides in the show (27 original + 7 interactive). 8 original slides are hidden — they remain in the file, but the presentation skips them.

<!--
Lesson map. Leave it projected during the warm-up — students then know when voting happens and when it's time for the board.

CUTS — what's hidden and why (numbers refer to slides in the ORIGINAL lecture)
  2 — Syllabus and organization — repeats across all eleven decks; covering it once (lecture 1) is enough
  10, 11 — Duplicate within the same deck — the ideal-gas assumptions are on slide 5, the equation of state on 12
  18 — Duplicate within the same deck — slide 17 is a section divider for the same topic
  23 — Duplicate within the same deck — Dalton's law is already covered on 15 and 16
  14 — Covered in another lecture, would just repeat here (the adiabatic process is covered in lecture 3, under volume work)
  22 — Detail or specialized method — self-study, no time in class — metastable states, superheated liquid
  27 — Derivation — belongs in pre-class prep, only the result is needed in class — phenomenological flow laws; Fick's law stays on 28 for group S4

Quantum dots (34) and band structure (33) stay — they are the targets of the predict–verify block.

Hidden slides aren't deleted: during the live show you can jump to one with a right-click → Go to Slide, or make them visible again in Slide Sorter view (Hide Slide).

This slide and the other inserted interactive slides in this lecture were prepared with the assistance of artificial intelligence (Claude, Anthropic); the original lecture slides are unchanged.
-->

---


- ENTRY TICKET

- 4 min

- We double the thermodynamic temperature of a gas. The root-mean-square speed of the molecules changes by a factor of:



- A

- 2



- B

- √2 ≈ 1.41



- C

- 4



- D

- it stays the same

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) √2 ≈ 1.41

ANSWER DIAGNOSIS
A — Reads linearity where there's a square root. Kinetic energy grows linearly, not speed.
B (correct) — Correct. c(rms) = √(3RT/M) — speed grows with the square root of temperature.
C — Confuses Ek ∝ T with c² ∝ T and applies the square root the wrong way round.
D — Sticks with the picture that “the speed distribution is a fixed property of the gas.” The distribution shifts and broadens with T.

TAKEAWAY: Ek = (3/2)kT is linear in T; speed is the square root of energy. Hence the factor √2.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.
-->

---

## Ideal gas

- Gas brand: Ideal

---

## Gases

- small particles, large separations, constant motion
- Easily compressible
- Atomic (He, Ne, …)
  - Only translational motion
- Molecular (H2, O2, CO2, …)
  - Besides translation, also vibration and rotation

---

## Kinetic theory of gases

- attempts to explain macroscopic gas behavior based on the behavior of individual molecules -> translational motion
- Ideal gas - assumptions:
- gas = particles in random motion
- particle size << distance between collisions (Vparticles<<Vcontainer)
- no interaction
- (except for elastic collisions) =>
- all energy is kinetic - Ek

<!-- Source: PD (Wikimedia Commons) -->
![](img/02_gases_and_structure/s07_img03.webp)

---

## Pressure of a gas

- molecular collisions with the container walls
- force of rebound from the container wall
- because the motions along x,y,z are independent and equivalent

<!-- Source: PD (Wikimedia Commons) -->
![](img/02_gases_and_structure/s08_img04.webp)

![](img/02_gases_and_structure/s08_img05.png)

---

## Root-mean-square speed

- From the relations for pressure and for the equation of state of the ideal gas =>
- Kinetic energy(Ek) and the root-mean-square speed (c)
- depends on temperature.

---

## Maxwell speed distribution

- the speed (both magnitude and direction) of individual molecules keeps changing,
- BUT the distribution of speeds does not depend on time,
- the velocity of motion in three-dimensional (3D) space can be resolved into 3 translational components along the x, y, z axes
- Maxwell (1860):

<!-- Source: PD (Wikimedia Commons) -->
![](img/02_gases_and_structure/s10_img06.webp)

![](img/02_gases_and_structure/s10_maxwell_characteristic_speeds.png)

---

## Maxwell speed distribution

- by T by Mr
- ↑ gas speed ~ ↑ T or ↓ Mr
- ~ overcoming the energy barrier for the reaction

![](img/02_gases_and_structure/s11_maxwell_temperature.png)

![](img/02_gases_and_structure/s11_maxwell_molar_mass.png)

- Hypothetical minimum energy for the reaction = Ea

$$f(v) = 4\pi \left(\frac{M}{2\pi R T}\right)^{3/2} v^2 \exp\left(-\frac{Mv^2}{2RT}\right)$$

$$f(E_k) = 2\sqrt{\frac{E_k}{\pi}} \left(\frac{1}{k_B T}\right)^{3/2} \exp\left(-\frac{E_k}{k_B T}\right)$$

![](img/02_gases_and_structure/s11_activation_energy.png)

- Reaction energy profile

---

## Ideal gas

- a hypothetical system, a simplified model
- a system of particles with negligible intrinsic volume (can be compressed to zero volume)
- No interactions between gas particles, only elastic collisions
- 1834 – Clapeyron, incorporates the results of the studies of Boyle, Gay-Lussac and Avogadro, and possibly Charles

<!-- Source: PD (Wikimedia Commons) -->
![](img/02_gases_and_structure/s12_img15.webp)

---

## Laws of the ideal gas

![](img/02_gases_and_structure/s13_boyle_isotherms.png)

![](img/02_gases_and_structure/s13_charles_isobars.png)

![](img/02_gases_and_structure/s13_gaylussac_isochores.png)

- isotherms

- isobars

- isochores

---

## Equation of state of the ideal gas

- p V= n R T
  - R - the universal gas constant
  - R = kB.NA = 8.314 J K-1 mol-1

---

![](img/02_gases_and_structure/s15_nitrogen_pvm_vs_p.png)

- Validity of the ideal gas equation

<!--
decreases at low temperatures, increases at higher ones
valid in the range 300-360K
the Boyle temperature for nitrogen is 326K
the ideal-gas equation of state has its widest range of validity around this temperature
-->

---

## Adiabatic behavior


- Without heat exchange (Q)
- pVγ = const γ = Cp/CV = (f + 2)/f
- γ – heat capacity ratio monatomic gases – 5/3 diatomic gases – 7/5
- f – number of degrees of freedom
- P1-γTγ = const
- TVγ-1 = const.

---

## Dalton's law of mixing non-reacting gases

- Vs… mixture volume; p… total system pressure

- Dividing the equation by Vs we get:

- Dalton's law – the total pressure of a gas mixture equals the sum of the partial pressures of all its components

---

![](img/02_gases_and_structure/s18_dalton_partial_pressures.png)

- Partial pressures

- The partial pressure of a mixture component is the pressure it would exert if it alone occupied the mixture's entire volume

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- A vessel holds 1 mol He and 1 mol N₂ at 300 K. Which statement is true?



- A

- The partial pressures are equal, and so are the mean speeds



- B

- The partial pressures are equal, but He is faster



- C

- He has the higher partial pressure because it's lighter



- D

- N₂ has the higher partial pressure because it has the larger molar mass

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) The partial pressures are equal, but He is faster

ANSWER DIAGNOSIS
A — Equates equal kinetic energy with equal speed. The energy is equal, the speed isn't — it's divided out by mass.
B (correct) — Correct. pi = xi·p, and both have x = 0.5. But c(rms) ∝ 1/√M, so He is √7 ≈ 2.6 times faster.
C — Mixes up mole fraction and mass fraction. Partial pressure depends on the number of particles, not their mass.
D — Same mistake, reversed. Molar mass doesn't enter Dalton's law.

TAKEAWAY: Pressure is about the number of collisions and the momentum they transfer; both equalize for equal n and T. Speed itself does not equalize.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.
-->

---

## Real gas

- When the ideal gas is not good enough

---

- Real gas

![](img/02_gases_and_structure/s21_intermolecular_potential.png)

---

## The van der Waals equation of state

---

## Condensation of gases

![](img/02_gases_and_structure/s23_isothermal_compression.png)

- start

---

- C – critical point (TC, pC, VmC)
- a gas can be liquefied by increasing the pressure only if, its temperature is at or below the critical value


- Condensation of gases II

---

![](img/02_gases_and_structure/s25_vdw_subcritical_isotherm.png)

- isotherms of RG (described by van der Waals eq.) – more complicated shape than for IG
- description of metastable states:
  - superheated liquid (at const. p, we reach a higher temperature than corresponds to the boiling point, delayed boiling
  - supersaturated vapor – vapor at a higher pressure than is the saturated vapor pressure


- Condensation of gases III

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- For a gas we measure a compressibility factor Z = pVm/RT = 0.85. What does this mean?



- A

- Repulsion dominates — the gas compresses worse than an ideal gas



- B

- Attraction dominates — the gas compresses more easily than an ideal gas



- C

- The gas is above its critical temperature



- D

- Measurement error — Z cannot be less than 1

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) Attraction dominates — the gas compresses more easily than an ideal gas

ANSWER DIAGNOSIS
A — Exactly the wrong sign. Repulsion (excluded volume, the b term) pushes Z above 1.
B (correct) — Correct. Attractive forces (the a term) lower the pressure relative to ideal — Vm is smaller, Z < 1.
C — Z alone says nothing about the critical temperature. Above TC, Z approaches 1 from below or above depending on the pressure.
D — Z < 1 is common at moderate pressures for almost every gas except He and H₂ at room temperature.

TAKEAWAY: Z is the ratio of reality to the ideal case. Below 1 = attraction holds the molecules closer together; above 1 = excluded volume keeps them apart.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.
-->

---

## Dalton's law and volume contraction

- Dalton's law
  - ideal gases!
  - the sum of the partial pressures of all components equals the total pressure of the gas mixture.
- Volume contraction - effect of interactions = potential energy
  - real gases
    - (interactions)
  - liquids
    - (different molecular volumes)

---


- AT THE BOARD · GROUP WORK

- 13 min work + 7 min presenting

- Four groups, four gas-law calculations. Each group writes its result on the board plus one sentence on what it implies for the validity of the ideal-gas model.



- S1 — When kinetic theory holds

- Calculate the mean free path of N₂ (d = 0.37 nm) at 101 kPa and at 10⁻³ Pa, 25 °C. Compare it with a 30 cm vessel.



- S2 — Critical parameters from vdW

- For CO₂, a = 3.640 dm⁶ bar mol⁻², b = 0.04267 dm³ mol⁻¹. Calculate TC and pC and compare with the tabulated values (304 K, 73.8 bar).

- Set up the groups beforehand. Each group writes its working on the board, not just the result — the final oral exam asks specifically about the working.



- S3 — Airbag

- How many grams of NaN₃ (M = 65.01) are needed to fill a 60 L airbag at 25 °C and 101 kPa? 2 NaN₃ → 2 Na + 3 N₂.



- S4 — Speed vs. diffusion

- The mean speed of an N₂ molecule is ≈ 470 m/s. Using Fick's first law and the mean free path, explain why a scent takes minutes to cross a room.

<!--
SOLUTIONS AND NOTES FOR THE INSTRUCTOR

S1 — When kinetic theory holds
  λ = kT/(√2·πd²·p). At 101 kPa: 67 nm (≪ the vessel, collisions dominate). At 10⁻³ Pa: 6.8 m (≫ the vessel, molecular-flow regime — molecules only hit the walls). Collisional kinetic theory no longer applies there.

S2 — Critical parameters from vdW
  TC = 8a/27Rb = 8·3.640/(27·0.08314·0.04267) = 304.1 K. pC = a/27b² = 3.640/(27·0.001821) = 74.0 bar. Agreement to within a percent or so — a surprisingly good showing for a two-parameter model.

S3 — Airbag
  n(N₂) = pV/RT = 101325·0.060/(8.314·298.15) = 2.45 mol. n(NaN₃) = (2/3)·2.45 = 1.64 mol → 106 g. Real airbags use ≈ 130 g, since they're filled with hot gas, and fast.

S4 — Speed vs. diffusion
  Between collisions a molecule travels 67 nm and changes direction. The path is a random walk: ⟨x²⟩ = 2Dt, D ≈ 2·10⁻⁵ m² s⁻¹. Over 3 m: t ≈ x²/2D = 9/(4·10⁻⁵) ≈ 2·10⁵ s without convection. In reality, air currents — not diffusion — are what actually carries the scent.

Organization: 4 groups of 3–5 students, each gets a card with its own task. Circulate and ask “why”, don't correct right away. Presenting: 90–120 s per group, the person who didn't write speaks.
-->

---

## Liquid

- When atoms attract more than they repel…

---

## Liquids

- Have no fixed shape
- Are almost incompressible
- We speak of the condensed phase
- Individual entities (e.g. molecules) move around – diffusion
- Have no regular internal structure ~1000 times greater density than gases

---

## Structure of liquids

- The internal structure is variable, but can be described using the radial distribution function – RDF
- Surface tension - σ

<!-- Source: M. Otyepka -->
![](img/02_gases_and_structure/s31_img26.webp)

![](img/02_gases_and_structure/s31_img27.webp)

- M. Otyepka

---

## Transport properties - Flux

- Flux
  - a quantity describing a property's flow divided by the cross-sectional area and time
- Examples of linear phenomenological laws:
  - Diffusion – mass flow, concentration gradient
  - Conduction – heat flow, temp. gradient
  - Viscosity – momentum flow, velocity gradient

- (gradient of thermodynamic quantities)

- M. Otyepka

---

## Diffusion

- Fick's first law
  - D – diffusion coefficient

$$J_m = -D \frac{\mathrm{d}c}{\mathrm{d}x}$$

![](img/02_gases_and_structure/s33_diffusion.png)

- M. Otyepka

---

## Viscosity

- η is the coefficient of viscosity

- Viscosity depends on T, EA – activation energy, R – gas constant

<!-- Source: Wikimedia Commons (CC0/PD) -->
![](img/02_gases_and_structure/s34_img32.webp)

$$J_x = -\eta \frac{\mathrm{d}u_x}{\mathrm{d}y}$$

$$\eta \propto e^{E_A / RT}$$

![](img/02_gases_and_structure/s34_water_viscosity.png)

![](img/02_gases_and_structure/s34_img36.webp)

![](img/02_gases_and_structure/s34_img37.webp)

- Ubbelohde viscometer

- rheometer

- M. Otyepka

<!--
A rheometer is a laboratory device used to measure the way in which a liquid, suspension or slurry flows in response to applied forces. It is used for those fluids which cannot be defined by a single value of viscosity and therefore require more parameters to be set and measured than is the case for a viscometer.
-->

---

## Solids

- When interactions dominate over motion

---

## Solids

<!-- Source: M. Otyepka -->
![](img/02_gases_and_structure/s36_img39.webp)

- Have a fixed shape – interactions hold the atoms in place (but do not prevent them from moving around their equilibrium positions)
- Amorphous
  - The boundary liquid/amorphous solid is not sharp
  - glass, asphalt
- Crystalline
  - Have a periodic internal structure
  - quasicrystals
    - Ordered structure but not periodic
    - Lacks translational symmetry

![](img/02_gases_and_structure/s36_space_lattice_unit_cell.png)

<!-- Source: Wikimedia Commons (PD/CC) -->
![](img/02_gases_and_structure/s36_img41.webp)

---

## Radial distribution function

- Shows the degree of structural order around individual particles
- Can be obtained from simulation, or from diffraction (X-ray - XRD, or neutron diffraction)

- crystal

<!-- Source: CC BY 3.0, Barandiarán et al., J. Phys.: Conf. Ser. 663 (2015) 012014 -->
![](img/02_gases_and_structure/s37_img42.webp)

- J M Barandiarán et al 2015 J. Phys.: Conf. Ser. 663 012014

---

## Electronic structure of solids – band structure

<!-- Source: Wikimedia Commons (CC/PD) -->
![](img/02_gases_and_structure/s38_img43.webp)

- 2-3 eV

---


- PREDICT → VERIFY

- vote BEFORE calculating

- Two suspensions of CdSe quantum dots: one 2 nm in diameter, the other 6 nm. Which one glows blue?



- A

- The smaller one (2 nm)



- B

- The larger one (6 nm)



- C

- Both the same — the color depends only on the material



- D

- Neither — CdSe always glows green


- VERIFICATION
- Quantum confinement: Eg(dot) ≈ Eg(bulk) + h²/(8·m*·d²). Smaller d → larger Eg → shorter wavelength.

<!--
CORRECT: A) The smaller one (2 nm)

SOLUTION AND COMMENTARY
The smaller dot glows blue, the larger one red (2 nm ≈ 480 nm, 6 nm ≈ 640 nm). The color is tuned by size, not composition — which is why quantum dots are used in displays. This connects to the band structure from slide 33.

Procedure: vote first, without calculating (30 s), write the vote tally on the board. Then work it out together and go back to the tally — the strongest moment of the class is when most students saw they were wrong, and know exactly why.
-->

---

## Quantum dots

![](img/02_gases_and_structure/s40_quantum_dots.png)

- M. Otyepka

---

## Summary

- Equation for the ideal gas
- pV = nRT
- Gas (ideal vs. real)
  - Kinetic energy of a gas – distribution of speeds
- Liquids
  - Potential energy
  - Radial distribution function
- Solids

---


- EXIT TICKET

- 10 min

- Write it on a card, hand it in on your way out. No name.



- 1

- In one sentence: how does the “ideal gas” model differ from a real gas at low pressure?



- 2

- Name one phenomenon where the ideal-gas model fails, and say which assumption broke down.



- 3

- What was the most confusing part of today's class?


- FOR NEXT TIME
- For next time: FCHX-03, slides 15–21 (the first law, internal energy, work, heat, enthalpy). Bring an answer: why does chemistry use enthalpy rather than internal energy?

<!--
Go through the cards the same day — the third question is diagnostic, not a courtesy. Whatever comes up twice belongs at the start of next class as a two-minute fix.

ASSIGNMENT FOR NEXT TIME
For next time: FCHX-03, slides 15–21 (the first law, internal energy, work, heat, enthalpy). Bring an answer: why does chemistry use enthalpy rather than internal energy?
-->
