---
marp: true
theme: upol-16x9
lang: en
paginate: true
math: katex
---

<!-- _class: lead -->

# Overview of Physical Chemistry KFC/FCHX 6. Solutions and Multicomponent Systems

Karel Berka

---

## Syllabus

- 1. States of matter Gaseous state – equation of state of an ideal gas, mixtures of ideal gases, real gases and their equation-of-state behavior, the critical state and liquefaction of gases. Solid state – crystal structure, X-ray structural analysis, crystal lattice defects, phase transitions. Liquid state – equation-of-state behavior of liquids, vapor pressure above a liquid, surface tension, viscosity. 2. Kinetic theory of the ideal gas Pressure of a gas. Equipartition principle. The Maxwell–Boltzmann distribution law. Intermolecular collisions. 3. Equilibrium thermodynamics – the first law The first law of thermodynamics. Volume (pV) work. Reversible and irreversible processes. Heat capacities. Enthalpy. Adiabatic processes. Thermochemistry. Calorimetry. 4. Equilibrium thermodynamics – the second and third laws The second law of thermodynamics. Heat engines. Entropy and its statistical interpretation. Thermodynamic equilibrium. The Helmholtz and Gibbs energies. Maxwell relations. Dependence of the Gibbs energy on pressure and temperature. Dependence of entropy on temperature. The third law of thermodynamics. Entropy values according to the third law of thermodynamics. 5. Phase equilibria Homogeneous and heterogeneous systems and their characterization. Chemical potential. The phase rule. Phase diagrams of one-component systems. Phase transitions. The Clapeyron and Clausius–Clapeyron equations. 6. Solutions and multicomponent systems Raoult's law and its consequences. Osmotic pressure. Solubility of solids. Phase diagrams of two-component systems. Three-component systems. Partition (distribution) equilibrium. Equilibria at phase interfaces – adsorption. 7. Chemical equilibrium The condition for chemical equilibrium. The equilibrium constant and its dependence on p and T. The reaction isotherm. Chemical equilibrium in non-ideal systems. Activity. 8. Equilibrium electrochemistry of the bulk phase Faraday's laws of electrolysis. Electrolytic dissociation. Conductivity of electrolyte solutions. Activity and the activity coefficient of electrolyte solutions. Ionic strength. Debye–Hückel theory. Weak electrolytes and their dissociation. Theories of acids and bases. Autoprotolysis. pH. Hydrolysis of salts. Buffers. Sparingly soluble electrolytes. 9. Electrochemistry of equilibrium heterogeneous systems Electrochemical potential. Galvanic cells. The Nernst equation. Standard electrode potentials. Classification and examples of the individual groups of reversible electrodes. Ion-selective electrodes. Electrode kinetics. 10. Chemical kinetics Basic concepts. Rate equations of first- and second-order reactions. Determining the order of a reaction. Simultaneous reactions. Chain reactions. The effect of temperature on reaction rate. Collision theory. Activated-complex (transition-state) theory. Molecular dynamics. Homogeneous, heterogeneous, and enzymatic catalysis. 11. Chemistry of colloidal systems Classification and description of colloidal systems. The most important properties of colloidal solutions. Phase and molecular colloids. Emulsions. Aerosols.

---


- LESSON MAP

- 90 min · flipped classroom

- 6. Solutions and Multicomponent Systems — Raoult, Osmosis, Partition Equilibrium, Adsorption


- 0–5

- Entry ticket

- ABCD 0 — sugar and vapor pressure.


- 5–15

- Anchor

- Slides 5–7: Raoult, deviations, azeotropes. Follows on from the T–x–y diagrams from last lecture.


- 15–30

- Peer instruction I

- ABCD 1 (red blood cell and osmosis) and ABCD 2 (split extraction).


- 30–35

- Break



- 35–52

- Solubility and interfaces

- Slides 16–19, 21–22: solubility, polymorphism, partition equilibrium, adsorption.


- 52–72

- At the board

- Four groups: cryoscopy, osmotic pressure, extraction, Langmuir from data.


- 72–82

- Predict–verify

- Road salt: how many degrees, and why it has a ceiling.


- 82–90

- Exit ticket

- Two questions + the assignment on chemical equilibrium.

- 30 slides in the show (16 original + 14 interactive). 6 original slides are hidden — they remain in the file, but the presentation skips them.

<!--
Lesson map. Leave it projected during the warm-up — students then know when voting happens and when it's time for the board.

CUTS — what's hidden and why (numbers refer to slides in the ORIGINAL lecture)
  2 — Syllabus and organization — repeats across all eleven decks; covering it once (lecture 1) is enough
  6 — Covered in another lecture, would just repeat here (fully miscible substances are covered in lecture 5, slide 27)
  9, 10 — Duplicate within the same deck — identical to slides 6 and 8
  12 — Beyond the scope of the final oral exam (SZZ) — copolymers
  20 — Duplicate within the same deck — empty slide

Lecture 6 is the lightest after cutting (16 slides). It's a buffer: if you don't get through the two-component diagrams in lecture 5, catch up on them here at the start instead of reviewing.

Hidden slides aren't deleted: during the live show you can jump to one with a right-click → Go to Slide, or make them visible again in Slide Sorter view (Hide Slide).

This slide and the other inserted interactive slides in this lecture were prepared with the assistance of artificial intelligence (Claude, Anthropic); the original lecture slides are unchanged.
-->

---


- ENTRY TICKET

- 4 min

- We dissolve sugar in water. What happens to the vapor pressure above the solution and to the boiling point?



- A

- Vapor pressure rises, boiling point falls



- B

- Vapor pressure falls, boiling point rises



- C

- Vapor pressure doesn't change, boiling point rises



- D

- It depends on whether the sugar is volatile

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) Vapor pressure falls, boiling point rises

ANSWER DIAGNOSIS
A — Both signs reversed. Confuses “we added something” with “we added vapor”.
B (correct) — Correct. p = x(H₂O)·p*(H₂O) < p*, so a higher temperature is needed to reach atmospheric pressure.
C — Gets the consequence right but doesn't derive it from Raoult. The vapor pressure has to change — otherwise the boiling point wouldn't change either.
D — Sugar being non-volatile is a given. The question is aimed at a colligative phenomenon, which doesn't depend on the kind of substance.

TAKEAWAY: Colligative properties depend only on the mole fraction (the number of particles). That's also why salt works twice as well as sugar at the same molality.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- We dissolve sugar in water. What happens to the vapor pressure above the solution and to the boiling point?



- A

- Vapor pressure rises, boiling point falls
- WRONG. Both signs reversed. Confuses “we added something” with “we added vapor”.



- B

- Vapor pressure falls, boiling point rises
- CORRECT. p = x(H₂O)·p*(H₂O) < p*, so a higher temperature is needed to reach atmospheric pressure.



- C

- Vapor pressure doesn't change, boiling point rises
- WRONG. Gets the consequence right but doesn't derive it from Raoult. The vapor pressure has to change — otherwise the boiling point wouldn't change either.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) Vapor pressure falls, boiling point rises
-->

---


- ANSWER EXPLANATIONS

- 2/2

- We dissolve sugar in water. What happens to the vapor pressure above the solution and to the boiling point?



- D

- It depends on whether the sugar is volatile
- WRONG. Sugar being non-volatile is a given. The question is aimed at a colligative phenomenon, which doesn't depend on the kind of substance.


- TAKEAWAY
- Colligative properties depend only on the mole fraction (the number of particles). That's also why salt works twice as well as sugar at the same molality.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

## Review of phase equilibria

- 7

$$\mu_i = \mu_i^\ominus + RT \ln a_i$$

- The chemical potentials must be equal: μl(T, p) = μg(T, p)
- F = C – P + 2
  - F – the number of degrees of freedom
  - C – the number of components
  - P – the number of phases

---

## Raoult's law

- Vapor pressure above a solution

---

## Raoult's law

![](img/06_solutions_systems/raoult_vapor_pressure.png)

- Partial pressure of a gas equals the vapor pressure multiplied by the mole fraction of that component
- This lowers the pressure above the solution for every non-volatile component => steam distillation

$$p_i = p_i^\star x_i$$

---

## Fully miscible substances

- E.g., hexane and heptane
- y – gas
- x – liquid

- 10

![](img/06_solutions_systems/ideal_binary_pxy.png)

![](img/06_solutions_systems/ideal_binary_txy.png)

  - Raoult's law p = (y1 + y2) p0 Dalton's law p = x1p1* + x2p2*

![](img/06_solutions_systems/fractional_distillation_stages.png)

- Fractional distillation

![](img/06_solutions_systems/raoult_vapor_pressure.png)

- https://chem.libretexts.org/Bookshelves/Physical_and_Theoretical_Chemistry_Textbook_Maps/Supplemental_Modules_(Physical_and_Theoretical_Chemistry)/Equilibria/Physical_Equilibria/Raoults_Law_and_Ideal_Mixtures_of_Liquids

- Raoult's law

<!--
Graphs for both p and T — not by hand!
-->

---

## Deviations from Raoult's law

- Adhesive vs cohesive forces (between different) vs (between same mol.)
- Azeotropes "no change on boiling"
- Positive
  - Adhesion<cohesion
  - EtOH + water
  - Endothermic
- Negative
  - Adhesion>cohesion
  - Chloroform+Acetone
  - Exothermic

![](img/06_solutions_systems/raoult_deviations_azeotropes.png)

![](img/06_solutions_systems/positive_azeotrope_txy_pxy.png)

![](img/06_solutions_systems/negative_azeotrope_txy_pxy.png)

---

## Partially miscible substances

![](img/06_solutions_systems/ethanol_water_azeotrope.png)

- Alcohol – distillation
- Azeotrope – cannot be separated – both components have the same composition in the gas phase as in the liquid

---

## Partially miscible


- 27.10.2026

- KFC/KFCH - VII - spectroscopy

- 13

![](img/06_solutions_systems/binary_solid_liquid_diagrams.png)

---

## Three-component system


![](img/06_solutions_systems/ternary_diagram_axes.png)

![](img/06_solutions_systems/ternary_camphor_alcohol_water.png)

---

## Osmosis


---

## Osmotic pressure

- pressure caused by the flow of solvent through a semipermeable membrane into the space where the solution contains a higher concentration of dissolved molecules or ions.
- van't Hoff's equation:
- Isotonic solution
  - 0.9% NaCl solution (c = 0.155 mol.dm-3)

![](img/06_solutions_systems/osmotic_pressure_membrane.png)

$$\Pi = RT \sum_i c_i$$

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- We put a red blood cell into distilled water. What happens, and why?



- A

- It shrinks, water flows out of it into the surroundings



- B

- It bursts, water flows into it across the membrane



- C

- Nothing, the membrane is impermeable to water



- D

- It bursts, because salts flow into it from the surroundings

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) It bursts, water flows into it across the membrane

ANSWER DIAGNOSIS
A — Wrong direction of flow. Water goes where there are more dissolved particles — that is, into the cell.
B (correct) — Correct (hemolysis). Inside is ≈ 290 mOsm, outside 0 → Π ≈ 7.5 bar pushes water in.
C — The membrane is quite permeable to water (aquaporins). It's impermeable to ions and large molecules.
D — Direction right, mechanism backwards: it's water that flows, not salts. Semipermeability is the whole point of osmosis.

TAKEAWAY: Osmosis is diffusion of the solvent, not the solute. That's why infusions are given isotonic — 0.9% NaCl, ≈ 7.5 bar.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- We put a red blood cell into distilled water. What happens, and why?



- A

- It shrinks, water flows out of it into the surroundings
- WRONG. Wrong direction of flow. Water goes where there are more dissolved particles — that is, into the cell.



- B

- It bursts, water flows into it across the membrane
- CORRECT. Correct (hemolysis). Inside is ≈ 290 mOsm, outside 0 → Π ≈ 7.5 bar pushes water in.



- C

- Nothing, the membrane is impermeable to water
- WRONG. The membrane is quite permeable to water (aquaporins). It's impermeable to ions and large molecules.



- D

- It bursts, because salts flow into it from the surroundings
- WRONG. Direction right, mechanism backwards: it's water that flows, not salts. Semipermeability is the whole point of osmosis.


- TAKEAWAY
- Osmosis is diffusion of the solvent, not the solute. That's why infusions are isotonic — 0.9% NaCl, ≈ 7.5 bar.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) It bursts, water flows into it across the membrane
-->

---

## Solubility


---

## Solubility

- the ability of solid, liquid and gaseous substances to form a homogeneous mixture (solution) with a solvent
- Solvent
  - a substance with the ability to dissolve other substances, forming a homogeneous mixture – a solution
- Solubility product
- Can be influenced by
  - Temperature
  - Pressure -

![](img/06_solutions_systems/solution_suspension_precipitate.png)

![](img/06_solutions_systems/salt_solubility_curves.png)


$$\left(\frac{\partial \ln N_i}{\partial p}\right)_T = -\frac{V_{i,\mathrm{aq}} - V_{i,\mathrm{cr}}}{RT}$$

$$K_s = a_A^r \cdot a_B^s$$

---

## Henry's law

- Dilute solution (xi → 0): pi = kH · xi – the partial pressure of the solute is proportional to its mole fraction
- kH is not the vapor pressure of the pure substance: it depends on the solute–solvent pair and on temperature
- Gases in water: solubility rises with pressure and usually falls with temperature


- Carbonated drink: p(CO2) ≈ 3 atm → c ≈ 0.10 mol/L (≈ 4.5 g/L). Once opened, air holds only ≈ 4·10-4 atm CO2 → the drink is supersaturated ≈ 7000×.

<!-- Source: original course figure -->
![](img/06_solutions_systems/s21_img24.png)

- c = K · p (25 °C), K: mol L-1 atm-1
- CO2: 3.4·10-2
- O2: 1.3·10-3
- N2: 6.5·10-4

- Slide added with the assistance of AI (Claude, Anthropic).

- Schematic diagram. Data: henrys-law.org (R. Sander).

<!--
HENRY'S LAW — notes for the instructor

Raoult and Henry are two limiting forms of the same behavior: for a component in a very dilute solution (x→0) p_i = k_H·x_i, for a component in an almost pure state (x→1) p_i = x_i·p_i*. The real curve (black) leaves the origin along the Henry line and joins the Raoult line at x = 1; in between it deviates from both. In a dilute solution the solvent follows Raoult and the solute follows Henry (a consequence of the Gibbs–Duhem equation). The diagram shows a positive deviation from ideality, so the Henry line is steeper than the Raoult line: k_H = γ_i^∞ · p_i* > p_i*.

Forms of the law: p_i = k_H·x_i (k_H in Pa or atm; THE LARGER k_H, THE LESS SOLUBLE THE GAS), or c_i = K·p_i (K = solubility, mol L⁻¹ atm⁻¹). Beware of the different definitions of the constant — always check the units.

Temperature: d ln K / d(1/T) = −ΔsolH/R. For CO₂ in water d ln K/d(1/T) ≈ 2300 K → ΔsolH ≈ −19 kJ/mol (dissolving the gas is exothermic), so solubility falls with temperature. This is why warm water holds less oxygen (summer fish kills) and why a warm soda goes flat faster.

Numbers on the slide: K(25 °C, water) CO₂ ≈ 0.034, O₂ ≈ 1.3·10⁻³, N₂ ≈ 6.5·10⁻⁴ mol L⁻¹ atm⁻¹ (compilation of Henry's law constants, henrys-law.org, R. Sander). Carbonated drink: 3 atm × 0.034 = 0.10 mol/L × 44 g/mol ≈ 4.5 g/L; in air p(CO₂) ≈ 4·10⁻⁴ atm → equilibrium concentration ≈ 1.4·10⁻⁵ mol/L, a ratio of ≈ 7000. More examples: decompression sickness — N₂ dissolved in the blood under pressure while diving; breathing O₂ at elevated pressure.

Link to the lesson: exit ticket question 1 asks for the difference between Raoult's and Henry's law — this slide is the reference for it.

This slide was added with the assistance of artificial intelligence (Claude, Anthropic).
-->

---

## Further descriptions of solubility

- $\delta_D$ — energy from **dispersion forces** between molecules
- $\delta_P$ — energy from **dipolar intermolecular forces** between molecules
- $\delta_H$ — energy from **hydrogen bonds** between molecules

- Hansen – quantifying the saying “like dissolves like”

---

## Hansen solubility parameters

- “Like dissolves like” – cohesive energy = dispersion (δD) + polar (δP) + hydrogen bonding (δH), in MPa1/2
- Every substance is a point (δD, δP, δH); the distance between two substances:

$$R_a^2 = 4(\delta_{D1} - \delta_{D2})^2 + (\delta_{P1} - \delta_{P2})^2 + (\delta_{H1} - \delta_{H2})^2$$

- Ra < R0 (RED = Ra/R0 < 1) → the substance dissolves: the Hansen sphere
- hexane–toluene: Ra ≈ 7 (miscible), hexane–water: Ra ≈ 45 (immiscible)

<!-- Source: original course figure -->
![](img/06_solutions_systems/s23_img27.png)

- Illustrative “model solute” (δD = 17, δP = 7, δH = 7, R0 = 9 MPa1/2); circle = projection of the sphere onto the δP–δH plane. Solvents: stenutz.eu/chem/hansen.php

- Slide added with the assistance of AI (Claude, Anthropic).

<!--
HANSEN SOLUBILITY PARAMETERS — notes for the instructor

Hansen split the cohesive energy into three contributions: δD (dispersion forces), δP (dipole–dipole), δH (hydrogen bonding), δ_total² = δD² + δP² + δH². Each substance is a point in three-dimensional space; nearby points mean mutual solubility. Distance: Ra² = 4(δD1−δD2)² + (δP1−δP2)² + (δH1−δH2)². The factor of 4 on the dispersion term is empirical — it is what makes the solubility region a sphere.

The solubility of a solute (e.g. a polymer) is given by the sphere center (δD, δP, δH) and radius R0, obtained from tests in a series of solvents (good ones inside, bad ones outside). RED = Ra/R0 < 1 → dissolves; RED > 1 → does not dissolve.

Worked examples (values in MPa^½ from stenutz.eu/chem/hansen.php): hexane (14.9; 0; 0) and toluene (18.0; 1.4; 2.0): Ra = √(4·3.1² + 1.4² + 2.0²) ≈ 6.7. Hexane and water (15.6; 16.0; 42.4): Ra ≈ 45 — δH decides. Ethanol and water: Ra ≈ 24, yet they are miscible (water has a very large sphere, and the parameters are only empirical — stress that HSP is a screening tool, not a law).

The plot: the circle is the PROJECTION of the sphere onto the δP–δH plane; the model solute (δD 17, δP 7, δH 7, R0 9) is made up for illustration and is NOT a specific polymer. Filled points = solvents inside the sphere (Ra < R0, computed in 3D), open points = outside. Water is off the plot because δH = 42.

Uses: choosing solvents (paints, adhesives, extraction), polymer compatibility, drug solubility, dispersing nanoparticles and carbon materials, cleaning. Relation to the Flory–Huggins theory on the previous slide: HSP is an empirical way to estimate the χ parameter.

This slide was added with the assistance of artificial intelligence (Claude, Anthropic).
-->

---

## Crystal polymorphism

- Different arrangements of a substance mean that different crystalline (or disordered) forms dissolve differently
- Useful in pharmacy

![](img/06_solutions_systems/crystal_polymorphism_forms.png)

- https://link.springer.com/chapter/10.1007/978-3-642-01367-6_7

- Example: $\mathrm{CaCO_3}$ crystallizes as **calcite** or **aragonite** (different crystal structures and solubilities)

---

## Partition equilibrium.


$$K_{12} = \frac{c_1}{c_2}$$

- $c_1$ and $c_2$ are the equilibrium concentrations in phases 1 and 2

![](img/06_solutions_systems/separatory_funnel_extraction.png)

---

- Partition coefficients



![](img/06_solutions_systems/partition_coefficients_cycle.png)

- Coefficient, constant, factor…
- There is a large number of partition coefficients
- The notation is not unified
- octanol–water, Kow
- air–water, Kaw
- atmospheric particles–air, Kp
- air–vegetation, Kav
- soil–water, Ksw
- octanol–organic carbon, Koc
- sediment–water, Ksew
- biota–water, Kbw
- Bioconcentration and bioaccumulation factor, BCF, BAF
- Units!
- Most partition coefficients are dimensionless
- Some have both a dimensional and a dimensionless form (Ksw)

- Translated with AI assistance (Claude, Anthropic); reviewed by the author.

<!--
Translation of the Czech slide "Rozdelovaci koeficienty"; the phase diagram is the original figure (labels were already in English).
K(oc) is listed here literally as "octanol-organic carbon" following the Czech original. The usual definition is the organic carbon-water partition coefficient, i.e. K(d) normalised to the organic carbon content - change the wording if that is what is meant.
Units: most partition coefficients are dimensionless ratios of concentrations in the same units; K(sw), K(oc) and similar sorption coefficients are often quoted in L/kg, which is why both a dimensional and a dimensionless form exist.
-->

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- You extract a substance from 100 mL of water into ether, KD = 5. Which pulls out more?



- A

- 100 mL of ether once



- B

- 50 mL of ether, twice



- C

- Both the same, the total volume is the same



- D

- 100 mL once, but only if KD > 10

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) 50 mL of ether, twice

ANSWER DIAGNOSIS
A — The intuition that “more solvent at once is better”. But what decides it is the number of times equilibrium is established, not the one-off volume.
B (correct) — Correct. Once: 1/(1+5) = 16.7% remains. Twice with half: (1/(1+2.5))² = 8.2%. You pull out 91.8% instead of 83.3%.
C — The volume is the same, but equilibrium is established twice. Each time takes the same fraction of what's left.
D — Splitting helps for every KD > 0, more markedly the smaller KD is.

TAKEAWAY: The remaining fraction after n extractions is [1/(1 + KD·V/n·1/Vwater)]ⁿ — a geometric sequence. The same math underlies both countercurrent extraction and chromatography.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- You extract a substance from 100 mL of water into ether, KD = 5. Which pulls out more?



- A

- 100 mL of ether once
- WRONG. The intuition that “more solvent at once is better”. But what decides it is the number of times equilibrium is established, not the one-off volume.



- B

- 50 mL of ether, twice
- CORRECT. Once: 1/(1+5) = 16.7% remains. Twice with half: (1/(1+2.5))² = 8.2%. You pull out 91.8% instead of 83.3%.



- C

- Both the same, the total volume is the same
- WRONG. The volume is the same, but equilibrium is established twice. Each time takes the same fraction of what's left.



- D

- 100 mL once, but only if KD > 10
- WRONG. Splitting helps for every KD > 0, more markedly the smaller KD is.


- TAKEAWAY
- The remaining fraction after n extractions is [1/(1 + KD·V/n·1/Vwater)]ⁿ — a geometric sequence. The same math underlies both countercurrent extraction and chromatography.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) 50 mL of ether, twice
-->

---

## Equilibria at a phase interface - adsorption.

- Langmuir adsorption isotherm
  - 1 layer
- BET (Brunauer, Emmett and Teller's model)
  - Random multiple layers
- Freundlich adsorption isotherm

$$a = \frac{a_{\max} k_L p}{1 + k_L p}$$

![](img/06_solutions_systems/adsorption_monolayer_multilayer.png)

$$a = K p^{1/n}$$

---

## Adsorption

- physical adsorption – arises from van der Waals attractive forces,
- chemisorption – is stronger than physical adsorption, is formed by chemical bonds.

| adsorption | physical | chemical |
| --- | --- | --- |
| specific | no | yes |
| adsorption enthalpy | ~20 kJ mol⁻¹ | ~200 kJ mol⁻¹ |
| molecules lose their identity | no | yes |
| desorption is | feasible | difficult / not feasible |
| adsorption occurs | even in multiple layers | in a single layer only |

---


- AT THE BOARD · GROUP WORK

- 13 min work + 7 min presentations

- Four groups work with solutions. Each writes the result on the board plus one practical application.



- S1 — Cryoscopy and molar mass

- 1.00 g of an unknown substance in 50.0 g of benzene lowered the freezing point by 0.80 K (Kk = 5.12 K kg mol⁻¹). Determine M. What if the substance dimerizes in benzene?



- S2 — Osmotic pressure and infusions

- Calculate Π for 0.15 M NaCl and for 0.30 M glucose at 37 °C. Why is 0.9% NaCl specifically used for infusions?



- S3 — Split extraction

- Derive the general relation for the fraction of a substance remaining in water after n extractions with volume V/n at a given KD. Calculate it for KD = 5, Vorg = Vwater, n = 1, 2, 4.



- S4 — The Langmuir isotherm from data

- Adsorption of N₂ on a catalyst: p [kPa] = 5, 10, 20, 40, 80; V(ads) [cm³ g⁻¹] = 12, 20, 30, 40, 48. Linearize p/V vs p and determine the monolayer capacity and K.

- Set up the groups beforehand. Each group writes its working on the board, not just the result — the final oral exam asks specifically about the working.

<!--
SOLUTIONS AND NOTES FOR THE INSTRUCTOR

S1 — Cryoscopy and molar mass
  b = 0.156 mol/kg → n = 7.81·10⁻³ mol → M = 128 g/mol (naphthalene). Under dimerization there are half as many particles, so the measured ‘M’ is double the true value — this is historically how the dimerization of carboxylic acids was discovered.

S2 — Osmotic pressure and infusions
  Both: Π = 0.300·1000·8.314·310.15 ≈ 7.7·10⁵ Pa = 7.7 bar. Because i(NaCl) = 2 and i(glucose) = 1, they give the same pressure. 0.9% NaCl = 0.154 M is isotonic with plasma (≈ 290 mOsm); otherwise red blood cells would burst or shrink.

S3 — Split extraction
  fn = [1/(1 + KD·(V/n)/Vwater)]ⁿ = [1/(1 + 5/n)]ⁿ. n = 1: 0.167; n = 2: 0.082; n = 4: 0.039. The limit n → ∞ gives e⁻ᵏᵈ = 0.0067. This is where continuous countercurrent extraction comes from.

S4 — The Langmuir isotherm from data
  p/V = 0.417; 0.500; 0.667; 1.000; 1.667. Slope ≈ 0.0167 → Vmono = 60 cm³ g⁻¹; intercept ≈ 0.333 → K = 1/(0.333·60) = 0.050 kPa⁻¹. The specific surface area is calculated from Vmono and the cross-sectional area of an N₂ molecule (0.162 nm²) — the principle behind BET analysis.

Organization: 4 groups of 3–5 students, each gets a card with its own task. Circulate and ask “why”, don't correct right away. Presenting: 90–120 s per group, the person who didn't write speaks.
-->

---


- EXIT TICKET

- 10 min

- Write it on a card, hand it in on your way out. No name.



- 1

- In one sentence: what's the difference between Raoult's law and Henry's law, and where does each apply?



- 2

- Name one colligative property and say what it depends on, and what it doesn't.



- 3

- What snagged you most today?


- FOR NEXT TIME
- For next time: FCHX-07 slides 7, 11–13, 19–21 (chemical equilibrium, Guldberg–Waage, ΔrG° vs ΔrG, van't Hoff). Bring an answer: does ΔrG° > 0 mean the reaction doesn't happen at all?

<!--
Go through the cards the same day — the third question is diagnostic, not a courtesy. Whatever comes up twice belongs at the start of next class as a two-minute fix.

ASSIGNMENT FOR NEXT TIME
For next time: FCHX-07 slides 7, 11–13, 19–21 (chemical equilibrium, Guldberg–Waage, ΔrG° vs ΔrG, van't Hoff). Bring an answer: does ΔrG° > 0 mean the reaction doesn't happen at all?
-->
