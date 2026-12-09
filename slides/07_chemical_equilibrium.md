---
marp: true
theme: upol-16x9
lang: en
paginate: true
math: katex
---

<!-- _class: lead -->

# Overview of Physical Chemistry KFC/FCHX 5. Chemical Equilibrium

Karel Berka

---

## Syllabus

- 1. States of matter Gaseous state – equation of state of an ideal gas, mixtures of ideal gases, real gases and their equation-of-state behavior, the critical state and liquefaction of gases. Solid state – crystal structure, X-ray structural analysis, crystal lattice defects, phase transitions. Liquid state – equation-of-state behavior of liquids, vapor pressure above a liquid, surface tension, viscosity. 2. Kinetic theory of the ideal gas Pressure of a gas. Equipartition principle. The Maxwell–Boltzmann distribution law. Intermolecular collisions. 3. Equilibrium thermodynamics – the first law The first law of thermodynamics. Volume (pV) work. Reversible and irreversible processes. Heat capacities. Enthalpy. Adiabatic processes. Thermochemistry. Calorimetry. 4. Equilibrium thermodynamics – the second and third laws The second law of thermodynamics. Heat engines. Entropy and its statistical interpretation. Thermodynamic equilibrium. The Helmholtz and Gibbs energies. Maxwell relations. Dependence of the Gibbs energy on pressure and temperature. Dependence of entropy on temperature. The third law of thermodynamics. Entropy values according to the third law of thermodynamics. 5. Phase equilibria Homogeneous and heterogeneous systems and their characterization. Chemical potential. The phase rule. Phase diagrams of one-component systems. Phase transitions. The Clapeyron and Clausius–Clapeyron equations. 6. Solutions and multicomponent systems Raoult's law and its consequences. Osmotic pressure. Solubility of solids. Phase diagrams of two-component systems. Three-component systems. Partition (distribution) equilibrium. Equilibria at phase interfaces – adsorption. 7. Chemical equilibrium The condition for chemical equilibrium. The equilibrium constant and its dependence on p and T. The reaction isotherm. Chemical equilibrium in non-ideal systems. Activity. 8. Equilibrium electrochemistry of the bulk phase Faraday's laws of electrolysis. Electrolytic dissociation. Conductivity of electrolyte solutions. Activity and the activity coefficient of electrolyte solutions. Ionic strength. Debye–Hückel theory. Weak electrolytes and their dissociation. Theories of acids and bases. Autoprotolysis. pH. Hydrolysis of salts. Buffers. Sparingly soluble electrolytes. 9. Electrochemistry of equilibrium heterogeneous systems Electrochemical potential. Galvanic cells. The Nernst equation. Standard electrode potentials. Classification and examples of the individual groups of reversible electrodes. Ion-selective electrodes. Electrode kinetics. 10. Chemical kinetics Basic concepts. Rate equations of first- and second-order reactions. Determining the order of a reaction. Simultaneous reactions. Chain reactions. The effect of temperature on reaction rate. Collision theory. Activated-complex (transition-state) theory. Molecular dynamics. Homogeneous, heterogeneous, and enzymatic catalysis. 11. Chemistry of colloidal systems Classification and description of colloidal systems. The most important properties of colloidal solutions. Phase and molecular colloids. Emulsions. Aerosols.

---


- LESSON MAP

- 90 min · flipped classroom

- 7. Chemical Equilibrium — Guldberg–Waage, van't Hoff, Activity


- 0–5

- Entry ticket

- ABCD 0 — Q vs K.


- 5–13

- Anchor

- Slides 5, 7, 11–13: the equilibrium condition, Guldberg–Waage, the three variants of ΔG. Let the anchor end at slide 13 — that's where it gets tricky.


- 13–20

- Where ΔG shows up in practice

- Slides 14–17 (moved here from lecture 4): the HF dimer, biological processes, the hydrophobic effect, protein folding. Enthalpy versus entropy across four examples.


- 20–33

- Peer instruction I

- ABCD 1 (ΔrG° > 0), then slides 19–21 with the van't Hoff isotherm and isobar, and ABCD 2 (an exothermic reaction and temperature).


- 33–40

- Effect of pressure

- Slide 22, straight into ABCD 3 (pressure changes the composition, not K).


- 40–58

- At the board

- Four groups: Haber–Bosch, a van't Hoff plot from data, ionic strength, diamond vs. graphite. 12 min work + 6 min presentations.


- 58–63

- Break



- 63–78

- Activity and non-ideal behavior

- Slides 29–35, 39: activity, fugacity, ionic strength, the salt effect. Debye–Hückel qualitatively — group S3 already did it quantitatively.


- 78–86

- Predict–verify

- NO₂/N₂O₄: color in hot and cold water.


- 86–90

- Exit ticket

- One question + the assignment on electrochemistry.

- 46 slides in the show (28 original + 18 interactive). 14 original slides are hidden — they remain in the file, but the presentation skips them.

<!--
Lesson map. Leave it projected during the warm-up — students then know when voting happens and when it's time for the board.

Slides 14–17 (the HF dimer, biological processes, the hydrophobic effect, protein folding) were moved here from lecture 4, where they had to make way for statistical thermodynamics. They're in this position in the original deck anyway. Non-equilibrium thermodynamics and the Onsager reciprocal relations (slides 24–28), on the other hand, are beyond the scope of the SZZ topics and stay hidden.

CUTS — what's hidden and why (numbers refer to slides in the ORIGINAL lecture)
  2 — Syllabus and organization — repeats across all eleven decks; covering it once (lecture 1) is enough
  9, 10 — Derivation — belongs in pre-class prep, only the result is needed in class — Leitner's derivation of the equilibrium condition for a single reaction and for several reactions; the write-up is on slide 8
  23 — Duplicate within the same deck — empty slide
  24, 25, 26, 27, 28 — Beyond the scope of the final oral exam (SZZ) — non-equilibrium thermodynamics and the Onsager reciprocal relations
  36, 37, 38 — Beyond the scope of the final oral exam (SZZ) — empirical extensions of the Debye–Hückel law and the mean activity coefficient; the limiting law (35) stays, for group S3
  40 — Duplicate within the same deck — empty 'Summary' slide
  42 — Duplicate within the same deck — “Next time”; the same is on the inserted exit-ticket slide

Slides 14–17 (the HF dimer, biological processes, the hydrophobic effect, protein folding) came back here from lecture 4 and are shown. I'm leaving Debye–Hückel theory (32–34) here and hiding it in lecture 8 — group S3 needs it at the board.

Hidden slides aren't deleted: during the live show you can jump to one with a right-click → Go to Slide, or make them visible again in Slide Sorter view (Hide Slide).

This slide and the other inserted interactive slides in this lecture were prepared with the assistance of artificial intelligence (Claude, Anthropic); the original lecture slides are unchanged.
-->

---


- ENTRY TICKET

- 4 min

- We mix reactants and products into a reactor so that the reaction quotient Q is smaller than K. What happens?



- A

- The reaction runs forward, forming products



- B

- The reaction runs in reverse, forming reactants



- C

- The system is at equilibrium, nothing happens



- D

- Can't be said without knowing ΔrH

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: A) The reaction runs forward, forming products

ANSWER DIAGNOSIS
A (correct) — Correct. ΔrG = RT ln(Q/K) < 0, so the direction is forward, until Q rises to K.
B — Wrong direction. Mnemonic: Q is “where I am”, K is “where I'm headed”; a small Q means a shortage of products.
C — Equilibrium is only Q = K. Otherwise the system is away from equilibrium and has a direction.
D — ΔrH determines how K changes with temperature, not the direction at a given temperature.

TAKEAWAY: The full relation is ΔrG = ΔrG° + RT ln Q = RT ln(Q/K). The direction is set by the ratio Q/K, not by the sign of ΔrG° alone.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- We mix reactants and products into a reactor so that the reaction quotient Q is smaller than K. What happens?



- A

- The reaction runs forward, forming products
- CORRECT. ΔrG = RT ln(Q/K) < 0, so the direction is forward, until Q rises to K.



- B

- The reaction runs in reverse, forming reactants
- WRONG. Wrong direction. Mnemonic: Q is “where I am”, K is “where I'm headed”; a small Q means a shortage of products.



- C

- The system is at equilibrium, nothing happens
- WRONG. Equilibrium is only Q = K. Otherwise the system is away from equilibrium and has a direction.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: A) The reaction runs forward, forming products
-->

---


- ANSWER EXPLANATIONS

- 2/2

- We mix reactants and products into a reactor so that the reaction quotient Q is smaller than K. What happens?



- D

- Can't be said without knowing ΔrH
- WRONG. ΔrH determines how K changes with temperature, not the direction at a given temperature.


- TAKEAWAY
- The full relation is ΔrG = ΔrG° + RT ln Q = RT ln(Q/K). The direction is set by the ratio Q/K, not by the sign of ΔrG° alone.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

## Review of solutions

- Raoult's law – $p_i = p_i^\star x_i$
  - Distillation curves
  - Deviations – azeotropes
- Osmosis – $\pi = RT \sum_i c_i$
- Solubility – like dissolves like
  - Polymorphs
- Partition equilibria – $K = [c_1]/[c_2]$
- Adsorption
  - Physisorption vs. chemisorption

- 3

![](img/07_chemical_equilibrium/s07_separatory_funnel.png)

---

## Dynamic equilibria

- Doesn't change the state of the system, yet internal changes to the system are still happening
    - a reversible chemical reaction
- Chemical equilibria
  - Reversible chemical reactions
- Physicochemical equilibria
  - Osmosis
  - Phase equilibria
  - Dissolution, etc.

- A

- B



---

## Equilibrium – behavior of the thermodynamic potentials

- Atkins 6.1.1

| Function | Extremum condition | Type of extremum |
| --- | --- | --- |
| Entropy | $dS = 0,\quad [U, V]$ | maximum |
| Entropy | $dS = 0,\quad [H, p]$ | maximum |
| Internal energy | $dU = 0,\quad [S, V]$ | minimum |
| Enthalpy | $dH = 0,\quad [S, p]$ | minimum |
| Helmholtz energy | $dF = 0,\quad [T, V]$ | minimum |
| Gibbs energy | $dG = 0,\quad [T, p]$ | minimum |

---

## Chemical equilibrium

- Dynamic equilibrium of reversible chemical reactions

---

## Chemical equilibrium

- A

- B

- Equilibrium:

- Reaction Gibbs energy:

- Atkins 6.1.2

- equilibrium

---

- Condition for chemical equilibrium – a single chemical reaction

- Formalized notation for a chemical reaction
- (Ai are symbols for the reacting substances and νi their stoichiometric coefficients,
- positive for products and negative for reactants)

- Mass-balance conditions in stoichiometric form
- (ξ is the extent of reaction)

- Gibbs energy of the reacting system

- J. Leitner VŠCHT

---

- Condition for chemical equilibrium

- J. Leitner VŠCHT

---

- Conditions for chemical equilibrium – multiple chemical reactions

- J. Leitner VŠCHT

---

## The Guldberg–Waage law

- A

- B


- Atkins 6.1.2

- Pavel Banáš

- For a dilute solution

- In terms of concentrations

---

## The Guldberg–Waage law (general form)


- aA + bB

- cC + dD

- Atkins 6.1.2

- H2 + I2

- 2HI

- Pavel Banáš

---

## dG vs dG° vs dG°′

- dG – the actual Gibbs energy
- dG° – standard Gibbs energy
  - aall=1, i.e. aH3O+ = 1 ◄► pH = 0
- dG°′ – biochemical standard (pH = 7)
    - dG°′ = dG° + 7νRT ln10, where ν is the number of H3O+ in the reactants

![](img/07_chemical_equilibrium/s17_gibbs_endergonic.png)

![](img/07_chemical_equilibrium/s17_gibbs_exergonic.png)

---

## HF + HF  (HF)2

- Energetically, the dimer (H⋯F) is more favorable
- Entropically, separate molecules are more favorable

|  | HF (Hartree) | 2x HF (Hartree) | (HF)2 (Hartree) | Δ (Hartree) | Δ (kcal/mol) |
| --- | --- | --- | --- | --- | --- |
| E | -98.5729 | -197.1457 | -197.1545 | -0.0088 | -5.5 |
| H(0 K) | -98.5627 | -197.1253 | -197.1295 | -0.0042 | -2.6 |
| H(298 K) | -98.5594 | -197.1187 | -197.1247 | -0.0060 | -3.7 |
| G(298 K) | -98.5791 | -197.1583 | -197.1532 | 0.0051 | 3.2 |

- 1 Hartree = 2625.5 kJ/mol = 627.5 kcal/mol

---

## Chemical and biological processes

- ΔG < 0 ΔG = ΔH - TΔS
- Most reactions occur with ΔH < 0 (heat released)
- BUT sometimes heat is absorbed, and then the entropic term becomes important

---

## The hydrophobic effect

- [1] Chandler, Nature, 2005, 437:640-647
- [2] Lum et al., J. Phys. Chem. B, 1999, 103 (22):4570–4577


![](img/07_chemical_equilibrium/s20_hydrophobic_crossover.png)

![](img/07_chemical_equilibrium/s20_hydrophobic_hydration.png)

- Difference in the hydration of a small hydrophobic body and a large hydrophobic body2

<!--
Hydrophobicity
The concept of the hydrophobicity for proteins was established by Kauzmann (48). He suggested that the central part of the protein can be modeled as the mixture of non-soluble hydrocarbons with water, whose possible interactions with water are accompanied with the favorable enthalpy, but with highly unfavorable entropy as water tries to remain in the hydrogen bonding net. He suggested that waters in the vicinity of the hydrophobic molecule forms structured “icebergs” around the solute which retains the interactions (enthalpy) on the cost of their freedom of motion (entropy). Those “iceberg” waters can be freed upon the hydrophobic assembly, which would lead to the increase of entropy during such process. 
It was shown later, that the hydrophobicity act differently upon solutes of different sizes (49-51). For the small solutes the hydrophobic effect is mainly of the entropic origin as described above, but for bigger solutes the hydrophobic effect is mainly enthalpic due to the smaller interactions between hydrophobic solute and water than the interactions between water molecules. As a result, water molecules are more mobile near bigger hydrophobic surfaces than in the bulk water (52). Therefore the water between two hydrophobic interfaces is becoming vapor-like and it is readily “dried” and the hydrophobic interfaces can collapse to each other. 
On the other side, hydrophilic (water-liking) surface slows waters in its vicinity, where interactions between solute and water are more attractive than between waters (52, 53). The protein surface is however much more diverse than idealized hydrophobic/hydrophilic surface (54, 55), but the hydrophilic surface seems to be prevailing. Upon the contact between two hydrophilic surfaces, the captured water is freed and thus the contact between two hydrophilic surfaces is primarily driven by the entropy like in the Kauzmann’s idea above. 
We should note that hydrophobicity (exclusion of the solute from solvent) act indirectly, as it does not exist without the solvent presence. Therefore we should not speak about hydrophobic interactions in protein, as the hydrophobicity is in fact caused by the interactions within the solvent and not within the solute. One of possible ways how to escape this uneasily definable hydrophobicity in a description of side-chain side-chain interactions is a use of cavitation energy instead.
-->

---

## Protein folding

- Proteins are only weakly stable
- For a 100-aa protein:
- ΔH ≈ 400 kJ mol-1
- TΔS ≈ 400 kJ mol-1
- ΔG ≈ -10 kJ mol-1
- therm. motion 2.5 kJ.mol-1/degree of freedom
- degrees of freedom 3·100
- All interactions must be counted, both between amino acids and with water

![](img/07_chemical_equilibrium/s21_protein_unfolding_thermo.png)

- [1] Cooper, A. in “Protein: A Comprehensive Treatise” edited by Allen, G. (1992) 2, pp. 217-270, JAI Press Inc.

---


- CLICKERS · PEER INSTRUCTION

- 6 min

- A reaction has ΔrG° = +15 kJ mol⁻¹ at 298 K. What follows from this?



- A

- The reaction can't occur, it's non-spontaneous



- B

- K < 1, but the reaction proceeds if Q < K



- C

- The reaction proceeds, just slowly



- D

- The reaction proceeds if it's exothermic

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) K < 1, but the reaction proceeds if Q < K

ANSWER DIAGNOSIS
A — The most widespread misconception in the whole course. ΔrG° applies to the standard state (all activities = 1), which is one specific point, not the general situation.
B (correct) — Correct. K = e^(−15000/2478) = 2.4·10⁻³. Starting from pure reactants, Q = 0 < K, so the reaction runs forward — it just stops early.
C — Confuses thermodynamics with kinetics. ΔrG° says nothing at all about the rate.
D — ΔrG° already contains both the enthalpy and entropy terms; the sign of ΔrH adds nothing.

TAKEAWAY: Countless reactions in living systems run with ΔrG° > 0 — they're kept away from equilibrium by continuously removing product. If option A were right, glycolysis couldn't exist.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- A reaction has ΔrG° = +15 kJ mol⁻¹ at 298 K. What follows from this?



- A

- The reaction can't occur, it's non-spontaneous
- WRONG. The most widespread misconception in the whole course. ΔrG° applies to the standard state (all activities = 1), which is one specific point, not the general situation.



- B

- K < 1, but the reaction proceeds if Q < K
- CORRECT. K = e^(−15000/2478) = 2.4·10⁻³. Starting from pure reactants, Q = 0 < K, so the reaction runs forward — it just stops early.



- C

- The reaction proceeds, just slowly
- WRONG. Confuses thermodynamics with kinetics. ΔrG° says nothing at all about the rate.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) K < 1, but the reaction proceeds if Q < K
-->

---


- ANSWER EXPLANATIONS

- 2/2

- A reaction has ΔrG° = +15 kJ mol⁻¹ at 298 K. What follows from this?



- D

- The reaction proceeds if it's exothermic
- WRONG. ΔrG° already contains both the enthalpy and entropy terms; the sign of ΔrH adds nothing.


- TAKEAWAY
- Countless reactions in living systems run with ΔrG° > 0 — they're kept away from equilibrium by continuously removing product. If option A were right, glycolysis couldn't exist.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

## Influences on the equilibrium


---

## The van't Hoff reaction isotherm

- aA + bB

- cC + dD

- Atkins 6.1.2

- ratio of activities at equilibrium

- equilibrium constant


- generally off equilibrium

- reaction quotient


- The van't Hoff reaction isotherm

- degree of conversion

- Amount reacted Initial amount

---

## Temperature dependence of chemical equilibrium


- Atkins 6.1.2

- effect of
- enthalpy
- (bond energy)

- effect of
- entropy



- Pavel Banáš

- Extreme cases:

---

## The van't Hoff reaction isobar

<!-- Source: Original UPOL plot (Pavel Banáš) -->
![](img/07_chemical_equilibrium/s28_img12.webp)

- Temperature dependence

- The van't Hoff equation (isobar)

<!-- Source: Original UPOL plot (Pavel Banáš) -->
![](img/07_chemical_equilibrium/s28_img13.webp)

- van't Hoff
- plots

- Pavel Banáš

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- We heat an exothermic reaction from 300 to 500 K. How do the equilibrium constant and the rate change?



- A

- K increases, rate increases



- B

- K decreases, rate increases



- C

- K decreases, rate decreases



- D

- K doesn't change, rate increases

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) K decreases, rate increases

ANSWER DIAGNOSIS
A — Confuses “faster” with “more”. Rate and yield are two different things.
B (correct) — Correct. van't Hoff: d ln K/dT = ΔrH°/RT² < 0 for an exothermic reaction. Arrhenius: k always increases with T.
C — The rate decreases with temperature only in exceptional cases (e.g., some enzymes above their denaturation temperature).
D — K is a function of temperature whenever ΔrH° ≠ 0.

TAKEAWAY: This is where industrial chemistry gets decided: Haber–Bosch would want a low temperature (large K), but needs a high one (a reasonable rate). The compromise then gets made up for with pressure and a catalyst.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- We heat an exothermic reaction from 300 to 500 K. How do the equilibrium constant and the rate change?



- A

- K increases, rate increases
- WRONG. Confuses “faster” with “more”. Rate and yield are two different things.



- B

- K decreases, rate increases
- CORRECT. van't Hoff: d ln K/dT = ΔrH°/RT² < 0 for an exothermic reaction. Arrhenius: k always increases with T.



- C

- K decreases, rate decreases
- WRONG. The rate decreases with temperature only in exceptional cases (e.g., some enzymes above their denaturation temperature).

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) K decreases, rate increases
-->

---


- ANSWER EXPLANATIONS

- 2/2

- We heat an exothermic reaction from 300 to 500 K. How do the equilibrium constant and the rate change?



- D

- K doesn't change, rate increases
- WRONG. K is a function of temperature whenever ΔrH° ≠ 0.


- TAKEAWAY
- This is where industrial chemistry gets decided: Haber–Bosch would want a low temperature (large K), but needs a high one (a reasonable rate). The compromise then gets made up for with pressure and a catalyst.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

## Chemical equilibrium in the gas phase

- Pressure effect – particle count

- Atkins 6.2.1

- aA + bB

- cC + dD



- H2(g) + I2(g)

- 2HI(g)

- Independent of pressure


- N2(g) + 3H2(g)

- 2NH3(g)


- effect of pressure

- Pavel Banáš

- Depends on how particle number changes
- ↘ particles by reaction => then ↗α with ↗p and ↘α with ↓p, α – degree of conversion

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- An equilibrium mixture N₂ + 3 H₂ ⇌ 2 NH₃ is compressed to double the pressure. What happens?



- A

- K increases and the equilibrium shifts toward NH₃



- B

- K doesn't change, but the equilibrium shifts toward NH₃



- C

- K doesn't change and neither does the composition — pressure has no effect on the equilibrium



- D

- K decreases and the equilibrium shifts toward the reactants

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) K doesn't change, but the equilibrium shifts toward NH₃

ANSWER DIAGNOSIS
A — Confuses a shift in equilibrium with a change in K. K is a function of temperature alone; pressure doesn't enter it, because it's defined from activities referred to the standard state.
B (correct) — Correct. K stays the same, but Kx = K·(p/p°)^(−Δν) changes, and since Δν(g) = 2 − 4 = −2, pressure pushes toward the side with fewer gas molecules — i.e., toward ammonia.
C — The first half is true, the second isn't. The composition must change whenever Δν(g) ≠ 0.
D — Wrong sign, and again confusing K with the composition.

TAKEAWAY: Distinguish K (from activities, a function of temperature only) from Kx (from mole fractions, pressure-dependent whenever the number of moles of gas changes). For H₂ + I₂ ⇌ 2 HI, Δν = 0 and pressure does nothing — that's why the Haber–Bosch process is pushed to 200 bar, whereas for HI synthesis that would be pointless.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- An equilibrium mixture N₂ + 3 H₂ ⇌ 2 NH₃ is compressed to double the pressure. What happens?



- A

- K increases and the equilibrium shifts toward NH₃
- WRONG. Confuses a shift in equilibrium with a change in K. K is a function of temperature alone; pressure doesn't enter it, because it's defined from activities referred to the standard state.



- B

- K doesn't change, but the equilibrium shifts toward NH₃
- CORRECT. K stays the same, but Kx = K·(p/p°)^(−Δν) changes, and since Δν(g) = 2 − 4 = −2, pressure pushes toward the side with fewer gas molecules — i.e., toward ammonia.



- C

- K doesn't change and neither does the composition — pressure has no effect on the equilibrium
- WRONG. The first half is true, the second isn't. The composition must change whenever Δν(g) ≠ 0.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) K doesn't change, but the equilibrium shifts toward NH₃
-->

---


- ANSWER EXPLANATIONS

- 2/2

- An equilibrium mixture N₂ + 3 H₂ ⇌ 2 NH₃ is compressed to double the pressure. What happens?



- D

- K decreases and the equilibrium shifts toward the reactants
- WRONG. Wrong sign, and again confusing K with the composition.


- TAKEAWAY
- Distinguish K (from activities, a function of temperature only) from Kx (from mole fractions, pressure-dependent whenever the number of moles of gas changes). For H₂ + I₂ ⇌ 2 HI, Δν = 0 and pressure does nothing — that's why the Haber–Bosch process is pushed to 200 bar, whereas for HI synthesis that would be pointless.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

---


- AT THE BOARD · GROUP WORK

- 13 min work + 7 min presentations

- Four groups. S1 and S4 are two ends of the same axis: thermodynamically favorable but kinetically dead, versus the reverse. Have them present back to back. (1/2)



- S1 — Haber–Bosch from scratch

- N₂ + 3 H₂ ⇌ 2 NH₃: ΔrH° = −92.2 kJ mol⁻¹, ΔrS° = −198.7 J K⁻¹ mol⁻¹. Calculate ΔrG°(298) and K(298), then K(700) via van't Hoff. Why is the process still run at 700 K and 200 bar?



- S2 — A van't Hoff plot from data

- For a reaction, the following was measured: T [K] / K = 400/0.0180; 450/0.0490; 500/0.113; 550/0.229. Construct a plot of ln K vs 1/T and determine ΔrH° and ΔrS°.

- Set up the groups beforehand. Each group writes its working on the board, not just the result — the final oral exam asks specifically about the working.

<!--
SOLUTIONS AND NOTES FOR THE INSTRUCTOR

S1 — Haber–Bosch from scratch
  ΔrG°(298) = −33.0 kJ/mol → K = 6·10⁵. K(700) ≈ 3·10⁻⁴. At room temperature the yield would be excellent, but the reaction doesn't run (the N₂ triple bond, 945 kJ/mol). At 700 K it does run, but K is small — hence the 200 bar: the reaction reduces 4 mol of gas to 2, so pressure shifts the equilibrium toward the product. The catalyst (Fe) solves the rate, pressure solves the equilibrium, temperature is the compromise.

S2 — A van't Hoff plot from data
  1/T = 2.50; 2.22; 2.00; 1.82 (·10⁻³); ln K = −4.017; −3.016; −2.180; −1.474. Slope ≈ −3.73·10³ K → ΔrH° = +31.0 kJ/mol. Intercept ≈ +5.31 → ΔrS° = +44.1 J K⁻¹ mol⁻¹. Endothermic and entropy-driven: K increases with temperature and crosses 1 above T* = 31000/44.1 = 703 K.

S3 — Ionic strength and the salt effect
  I = 0.150 mol/dm³ in all three cases (½Σci zi²) — remarkably, different salts give the same ionic strength. γ±: KCl 0.64; MgCl₂ 0.40; AlCl₃ 0.26. Increasing I lowers the activity coefficients, so to keep Ks = a₊a₋ constant the concentration must rise — AgCl is more soluble in 0.1 M KNO₃ than in pure water. This is the salt effect (opposed by the common-ion effect).

S4 — Diamonds
  K = e^(2900/2478) = 3.2 — graphite is favored. Rearranging the sp³ lattice into sp² requires breaking covalent bonds, EA ≈ 540 kJ/mol; at 298 K the rate is unimaginably small (over 10³⁰ years). Thermodynamics tells you what will happen if you wait long enough. Kinetics tells you how long is long enough.

Organization: 4 groups of 3–5 students, each gets a card with its own task. Circulate and ask “why”, don't correct right away. Presenting: 90–120 s per group, the person who didn't write speaks.
-->

---


- AT THE BOARD · GROUP WORK

- 13 min work + 7 min presentations

- Four groups. S1 and S4 are two ends of the same axis: thermodynamically favorable but kinetically dead, versus the reverse. Have them present back to back. (2/2)



- S3 — Ionic strength and the salt effect

- Calculate I for 150 mM KCl, 50 mM MgCl₂, and 25 mM AlCl₃. Then find γ± from the Debye–Hückel limiting law, log γ± = −0.509 |z₊z₋| √I. What does this imply for the solubility of AgCl in a KNO₃ solution?



- S4 — Diamonds

- C(diamond) → C(graphite) has ΔrG°(298) = −2.90 kJ mol⁻¹. Calculate K. So why do diamonds exist? And what does this mean for the claim that “thermodynamics tells you what will happen”?

- Set up the groups beforehand. Each group writes its working on the board, not just the result — the final oral exam asks specifically about the working.

<!--
Continuation of the group tasks — the full solutions and organizational notes are in the speaker notes on the first slide of this activity.
-->

---

## Non-equilibrium thermodynamics


- 24

---

## Non-equilibrium thermodynamics

- non-equilibrium systems, found mostly in locally equilibrated states
- the thermodynamic processes occurring within them are irreversible
- internal structure and regulation lead to settling into stationary or dynamically stationary states

- 11.01.2025

- 25

---

## Lars Onsager

- Nobel Prize in Chemistry 1968
- For a system away from equilibrium and the thermodynamics of irreversible processes
- => introduces a flux (heat, particle, …)

> **Linear Non-Equilibrium Thermodynamics:** Near equilibrium, thermodynamic fluxes $J_i$ (heat, mass, charge) respond linearly to thermodynamic forces $X_k$: $J_i = \sum_k L_{ik} X_k$, with symmetric coupling coefficients $L_{ik} = L_{ki}$.

- 11.01.2025

- 26

---

## Linear non-equilibrium thermodynamics

- 11.01.2025

- 27

---

## Onsager reciprocal relations

- Fluxes
  - Heat – from higher to lower temperature
  - Particle – from higher to lower pressure
- Observation
  - temperature difference@p=const =>convection (particle flux)
  - pressure difference@T=const => heat flux
  - When expressed in the same units, these differences are equal – reversibility

- 11.01.2025

- 28

---

## Chemical activity

- Describing non-ideal behavior

---

## Chemical activity – non-ideal behavior

- Effective concentration
  - substances in mixtures (solutions) interact with each other
  - in equilibrium and kinetics, what matters is not only the amount of substance but also its surroundings – the non-ideal behavior of solutions
- Activity coefficient
  - describes non-ideal behavior

- Atkins 5.4

- Mole fraction

- Molar concentration

- Molality

---

## Fugacity

- Replaces the partial pressure of a gas for a real gas
- Fugacity coefficient – ϕ (phi)
  - For an ideal gas = 1

$$\varphi = \frac{f}{p}$$

$$d\mu = RT\,d\ln f$$

---

## Debye–Hückel theory

- Non-ideal behavior of ionic (electrolyte) solutions
  - Interaction of anions and cations
  - Anions are more often found near cations, and vice versa
  - Ions shield one another
- Molar Gibbs energy
  - Chemical potential
  - Lowered by shielding

<!-- Source: Wikimedia Commons (CC/PD) -->
![](img/07_chemical_equilibrium/s47_img18.png)

---

## Debye–Hückel theory

- Lowering of the molar Gibbs energy (chemical potential)
  - Electrostatic stabilization
  - Shielding of charge by counterions
  - Ion field reaches the Debye length

<!-- Source: Wikimedia Commons (CC/PD) -->
![](img/07_chemical_equilibrium/s48_img19.png)


![](img/07_chemical_equilibrium/s48_debye_length_shielding.png)

- rD

- Activity coefficient for describing non-ideal behavior

---

## Ionic strength

<!-- Source: Wikimedia Commons (CC/PD) -->
![](img/07_chemical_equilibrium/s49_img21.webp)

![](img/07_chemical_equilibrium/s49_counterion_screening.png)

- dimensionless

- But more often expressed as

- E.g. 150 mM KCl Ic = 0.15 mol·dm-3
- 50 mM MgCl2 Ic = 0.15 mol·dm-3
- 25 mM AlCl3 Ic = 0.15 mol·dm-3

---

## The Debye–Hückel limiting law

---

## The Debye–Hückel limiting law – Empirical extensions

![](img/07_chemical_equilibrium/s51_debye_huckel_extended.png)

- a – effective ionic radius [Å]

- Experiment doesn't match – empirical correction

---

## The Debye–Hückel law for concentrated solutions


![](img/07_chemical_equilibrium/s52_activity_coeff_concentrated.png)

$$\log(\gamma_i) = -\frac{A z_i^2 \sqrt{I}}{1 + B a \sqrt{I}}$$

- Zdeněk Moravec

---

## The Debye–Hückel limiting law – mean activity coefficient

- Individual ion activity coefficients cannot be measured, only their product:

- mean activity coefficient

---

## Effect of ionic strength on equilibrium

<!-- Source: Wikimedia Commons / Open spectrum (CC/PD) -->
![](img/07_chemical_equilibrium/s54_img26.webp)

- Bromocresol green

---


- PREDICT → VERIFY

- vote BEFORE calculating

- A sealed tube holds the equilibrium 2 NO₂(brown) ⇌ N₂O₄(colorless). How does the color change in hot water and in ice water?



- A

- Hot darker (brown), ice water lighter



- B

- Hot lighter, ice water darker



- C

- The color doesn't change, it's a physical change



- D

- Both darken, only the pressure increases


- VERIFICATION
- The dimerization 2 NO₂ → N₂O₄ is exothermic, ΔrH° = −57.2 kJ mol⁻¹. van't Hoff: heating suppresses an exothermic reaction.

<!--
CORRECT: A) Hot darker (brown), ice water lighter

SOLUTION AND COMMENTARY
Hot water: the equilibrium shifts toward NO₂ → dark brown. Ice water: toward N₂O₄ → nearly colorless. It's also a test of the sign of ΔrH without a calorimeter — the color acts as a thermometer here. Careful with the interpretation: it isn't that the equilibrium shifts toward “lower pressure” — K itself changes.

Procedure: vote first, without calculating (30 s), write the vote tally on the board. Then work it out together and go back to the tally — the strongest moment of the class is when most students saw they were wrong, and know exactly why.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- A sealed tube holds the equilibrium 2 NO₂(brown) ⇌ N₂O₄(colorless). How does the color change in hot water and in ice water?



- A

- Hot darker (brown), ice water lighter
- CORRECT. Dimerization is exothermic, so heating shifts the equilibrium toward NO₂ (brown) and cooling toward N₂O₄ (colorless).



- B

- Hot lighter, ice water darker
- WRONG. Wrong direction of the shift. Ice water favors the exothermic dimerization, so the ampule gets lighter, not darker.



- C

- The color doesn't change, it's a physical change
- WRONG. The color change is exactly the evidence of a chemical change: the NO₂ : N₂O₄ ratio, i.e. the composition of the equilibrium, changes, not just the temperature.



- D

- Both darken, only the pressure increases
- WRONG. Pressure does rise on heating, but the change in composition is what matters: in ice water colorless N₂O₄ dominates, so the ampule lightens.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: A) Hot darker (brown), ice water lighter
-->

---

## Summary

---

## Summary

  - Chemical equilibrium
    - The Guldberg–Waage law
    - The van't Hoff reaction isotherm
    - The van't Hoff reaction isobar
    - Reaction coordinate and the potential-energy hypersurface
  - Physicochemical equilibria
    - colligative properties –
      - osmosis, vapor-pressure lowering, ebullioscopy, cryoscopy
  - Phase equilibria
    - Gibbs' phase rule - F = C – P + 2

- 41

![](img/07_chemical_equilibrium/s58_reaction_coordinate.png)

---

## Next time

- Equilibrium electrochemistry

---


- EXIT TICKET

- 10 min

- Write it on a card, hand it in on your way out. No name.



- 1

- In one sentence: why aren't ΔrG° = −RT ln K and ΔrG = ΔrG° + RT ln Q the same thing?



- 2

- Give one example where thermodynamics and kinetics pull in opposite directions.



- 3

- What snagged you most today?


- FOR NEXT TIME
- For next time: FCHX-08 slides 5–6 (Faraday's laws), 10–11 (conductivity), 19 and 24–25 (dissociation constant, pH). Bring an answer: what is the pH of 0.010 M acetic acid, given Ka = 1.8·10⁻⁵?

<!--
Go through the cards the same day — the third question is diagnostic, not a courtesy. Whatever comes up twice belongs at the start of next class as a two-minute fix.

ASSIGNMENT FOR NEXT TIME
For next time: FCHX-08 slides 5–6 (Faraday's laws), 10–11 (conductivity), 19 and 24–25 (dissociation constant, pH). Bring an answer: what is the pH of 0.010 M acetic acid, given Ka = 1.8·10⁻⁵?
-->
