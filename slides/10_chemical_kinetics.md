---
marp: true
theme: upol-16x9
lang: en
paginate: true
math: katex
---

<!-- _class: lead -->

# Overview of Physical Chemistry KFC/FCHX 10. Chemical Kinetics

Karel Berka

---

## Syllabus

- 1. States of matter Gaseous state – equation of state of an ideal gas, mixtures of ideal gases, real gases and their equation-of-state behavior, the critical state and liquefaction of gases. Solid state – crystal structure, X-ray structural analysis, crystal lattice defects, phase transitions. Liquid state – equation-of-state behavior of liquids, vapor pressure above a liquid, surface tension, viscosity. 2. Kinetic theory of the ideal gas Pressure of a gas. Equipartition principle. The Maxwell–Boltzmann distribution law. Intermolecular collisions. 3. Equilibrium thermodynamics – the first law The first law of thermodynamics. Volume (pV) work. Reversible and irreversible processes. Heat capacities. Enthalpy. Adiabatic processes. Thermochemistry. Calorimetry. 4. Equilibrium thermodynamics – the second and third laws The second law of thermodynamics. Heat engines. Entropy and its statistical interpretation. Thermodynamic equilibrium. The Helmholtz and Gibbs energies. Maxwell relations. Dependence of the Gibbs energy on pressure and temperature. Dependence of entropy on temperature. The third law of thermodynamics. Entropy values according to the third law of thermodynamics. 5. Phase equilibria Homogeneous and heterogeneous systems and their characterization. Chemical potential. The phase rule. Phase diagrams of one-component systems. Phase transitions. The Clapeyron and Clausius–Clapeyron equations. 6. Solutions and multicomponent systems Raoult's law and its consequences. Osmotic pressure. Solubility of solids. Phase diagrams of two-component systems. Three-component systems. Partition (distribution) equilibrium. Equilibria at phase interfaces – adsorption. 7. Chemical equilibrium The condition for chemical equilibrium. The equilibrium constant and its dependence on p and T. The reaction isotherm. Chemical equilibrium in non-ideal systems. Activity. 8. Equilibrium electrochemistry of the bulk phase Faraday's laws of electrolysis. Electrolytic dissociation. Conductivity of electrolyte solutions. Activity and the activity coefficient of electrolyte solutions. Ionic strength. Debye–Hückel theory. Weak electrolytes and their dissociation. Theories of acids and bases. Autoprotolysis. pH. Hydrolysis of salts. Buffers. Sparingly soluble electrolytes. 9. Electrochemistry of equilibrium heterogeneous systems Electrochemical potential. Galvanic cells. The Nernst equation. Standard electrode potentials. Classification and examples of the individual groups of reversible electrodes. Ion-selective electrodes. Electrode kinetics. 10. Chemical kinetics Basic concepts. Rate equations of first- and second-order reactions. Determining the order of a reaction. Simultaneous reactions. Chain reactions. The effect of temperature on reaction rate. Collision theory. Activated-complex (transition-state) theory. Molecular dynamics. Homogeneous, heterogeneous, and enzymatic catalysis. 11. Chemistry of colloidal systems Classification and description of colloidal systems. The most important properties of colloidal solutions. Phase and molecular colloids. Emulsions. Aerosols.

---


- LESSON MAP

- 90 min · flipped classroom

- 10. Chemical Kinetics, Catalysis, and Photochemistry


- 0–5

- Entry ticket

- ABCD 0 — the half-life of a first-order reaction.


- 5–16

- Anchor

- Slides 4, 6, 13–18: rate, molecularity vs. order, the three orders. Fast, by table.


- 16–31

- Peer instruction I

- ABCD 1 (Arrhenius, 25 → 35 °C) and ABCD 2 (what a catalyst changes).


- 31–51

- At the board

- Four groups: order from data, radiocarbon dating, Lineweaver–Burk, the Q10 rule for food.


- 51–56

- Break



- 56–70

- Mechanisms and catalysis

- Slides 20–26, 29–34: consecutive and parallel reactions, oscillating reactions, catalysis, enzymes.


- 70–80

- Peer instruction II

- ABCD 3 (kinetics vs. thermodynamics for a reaction with ΔrG° < 0 that doesn't run).


- 80–86

- Predict–verify

- H₂O₂ + KI: where's the catalyst and where's the thermodynamics.


- 86–90

- Exit ticket

- One question + the assignment on colloids.

- 45 slides in the show (27 original + 18 interactive). 12 original slides are hidden — they remain in the file, but the presentation skips them.

<!--
Lesson map. Leave it projected during the warm-up — students then know when voting happens and when it's time for the board.

CUTS — what's hidden and why (numbers refer to slides in the ORIGINAL lecture)
  2 — Syllabus and organization — repeats across all eleven decks; covering it once (lecture 1) is enough
  10, 11, 12 — Derivation — belongs in pre-class prep, only the result is needed in class — the forward and reverse reaction in transition-state theory; the principle plus the Arrhenius and Eyring equations are on 7 and 8
  22, 23 — Detail or specialized method — self-study, no time in class — parallel and reversible parallel reactions; consecutive reactions (21) stay in as the archetypal mechanism
  26 — Duplicate within the same deck — a second oscillating reaction; Briggs–Rauscher (25) is enough
  31 — Beyond the scope of the final oral exam (SZZ) — an IUPAC terminology note on activators
  34 — Duplicate within the same deck — a second slide on enzymatic catalysis; 32 and 33 (Michaelis–Menten) cover the topic
  36, 37 — Detail or specialized method — self-study, no time in class — quenched-flow and stopped-flow methods; the overview of kinetics measurement stays in at 35
  39 — Duplicate within the same deck — “Next time”; the same is on the inserted exit-ticket slide

I'm keeping kinetically vs. thermodynamically controlled reactions (24) in — it's one of the seven threads and ties to ABCD 3.

Hidden slides aren't deleted: during the live show you can jump to one with a right-click → Go to Slide, or make them visible again in Slide Sorter view (Hide Slide).

This slide and the other inserted interactive slides in this lecture were prepared with the assistance of artificial intelligence (Claude, Anthropic); the original lecture slides are unchanged.
-->

---


- ENTRY TICKET

- 4 min

- Does the half-life of a first-order reaction depend on the initial concentration?



- A

- Yes, it increases with [A]₀



- B

- No, it's constant for a given reaction and temperature



- C

- Yes, but only for pseudo-first order



- D

- Not for first order, but yes for zero order — both are the same

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) No, it's constant for a given reaction and temperature

ANSWER DIAGNOSIS
A — Carries over intuition from zero and second order, where t½ really does depend on [A]₀.
B (correct) — Correct. t½ = ln2/k. It's exactly this independence that makes radioactive decay a usable clock.
C — Pseudo-first order behaves like first order — that's the whole point of the excess approximation.
D — First and zero order differ fundamentally here: for zero order t½ = [A]₀/2k, i.e. directly proportional.

TAKEAWAY: The independence of the half-life is the defining signature of exponential decay. That's why ¹⁴C dating works, and why drugs are dosed by half-life, not by dose.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- Does the half-life of a first-order reaction depend on the initial concentration?



- A

- Yes, it increases with [A]₀
- WRONG. Carries over intuition from zero and second order, where t½ really does depend on [A]₀.



- B

- No, it's constant for a given reaction and temperature
- CORRECT. t½ = ln2/k. It's exactly this independence that makes radioactive decay a usable clock.



- C

- Yes, but only for pseudo-first order
- WRONG. Pseudo-first order behaves like first order — that's the whole point of the excess approximation.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) No, it's constant for a given reaction and temperature
-->

---


- ANSWER EXPLANATIONS

- 2/2

- Does the half-life of a first-order reaction depend on the initial concentration?



- D

- Not for first order, but yes for zero order — both are the same
- WRONG. First and zero order differ fundamentally here: for zero order t½ = [A]₀/2k, i.e. directly proportional.


- TAKEAWAY
- The independence of the half-life is the defining signature of exponential decay. That's why ¹⁴C dating works, and why drugs are dosed by half-life, not by dose.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

## Review Electrochemistry

- Galvanic cells
- Electrodes

---

## Chemical Kinetics

- rate of chemical reactions
- reaction mechanism
  - transition state
- reaction rate
  - decrease in reactant, or increase in product, over time
- equilibrium – kinetic definition
- catalysis
  - on a solid phase
  - enzymatic

- 4

- KFC/KFCH – kinetics

---

## Time scale of a chemical reaction

- Oxidation of iron: Fe + air → Fe2O3

- 26.11.2024

- KFC/KFCH – kinetics

- 5

<!-- Source: Wikimedia Commons (CC BY-SA) -->
![](img/10_chemical_kinetics/s09_img03.webp)

- Iron Pillar of Delhi
- 6 t, 400 CE

<!-- Source: UPOL / RCPTM (own institutional photo) -->
![](img/10_chemical_kinetics/s09_img04.webp)

- Iron nanoparticles
- RCPTM

---

## Rate of a chemical reaction

- Reactant <=> Product
- Randomness of the reaction
- ~ms to years
- Rare event formation/breaking of bonds ~1-10 fs

- 26.11.2024

- 6

<!-- Source: Own MD simulation plot -->
![](img/10_chemical_kinetics/s10_img05.webp)

- KFC/KFCH – kinetics

- R

- P

![](img/10_chemical_kinetics/reaction_energy_diagram.png)

---

## Transition-state theory

- Molecules standing on the dividing surface and heading toward P end up at P
- We do not consider recrossing or tunneling
- In time dt dn molecules react → probability of reaction
- 𝒅𝒏 = −𝒌 ∙ 𝒏 ∙ 𝒅𝒕

- 7

$$p_i = Q^{-1} e^{-\frac{\varepsilon_i}{k_B T}}$$

<!-- Source: Agarwal 2006, Microbial Cell Factories 5:2, DOI: 10.1186/1475-2859-5-2 (CC BY 2.0) -->
![](img/10_chemical_kinetics/s11_img08.webp)

- Pratul K Agarwa Microbial Cell Factories 2006 5:2 DOI: 10.1186/1475-2859-5-2

---

## Transition-state theory

- 𝒅𝒏 = −𝒌 ∙ 𝒏 ∙ 𝒅𝒕
- Arrhenius equation
- Eyring equation

- 26.11.2024

- KFC/KFCH – kinetics

- 8

$$k = A e^{-\frac{E_a}{RT}}$$

$$k = \left(\frac{k_B T}{h}\right) e^{-\frac{\Delta G^\ddagger}{RT}} = \left(\frac{k_B T}{h}\right) \underbrace{e^{-\frac{\Delta H^\ddagger}{RT}}}_{\text{enthalpic term}} \cdot \underbrace{e^{\frac{\Delta S^\ddagger}{R}}}_{\text{entropic term}}$$

$$\Delta G^\ddagger = \Delta H^\ddagger - T\Delta S^\ddagger$$

---

## Reaction rate vs temperature

- Empirical rule:
  - The reaction rate roughly doubles for every 10 °C increase

- 9

![](img/10_chemical_kinetics/arrhenius_temperature_plot.png)

$$k = \left(\frac{k_B T}{h}\right) e^{-\frac{\Delta H^\ddagger}{RT}} \cdot e^{\frac{\Delta S^\ddagger}{R}}$$

---

## Transition-state theory – forward reaction

- 26.11.2024

- KFC/KFCH – kinetics

- 10

![](img/10_chemical_kinetics/collision_concentration.png)

$$\mathrm{A} \xrightarrow{k} \mathrm{B}$$

$$\frac{dn_A}{dt} = -\frac{dn_B}{dt} = -k\,n_A \implies \int_{n_{A0}}^{n_A} \frac{dn_A}{n_A} = -k\int_0^t dt \implies \ln\frac{n_A}{n_{A0}} = -kt$$

$$n_A = n_{A0} e^{-kt}, \qquad c_A = c_{A0} e^{-kt}$$

---

## Transition-state theory – forward reaction

- 26.11.2024

- KFC/KFCH – kinetics

- 11

![](img/10_chemical_kinetics/collision_concentration.png)

$$\mathrm{A} \xrightarrow{k} \mathrm{B}$$

$$\frac{dn_A}{dt} = -\frac{dn_B}{dt} = -k\,n_A \implies \int_{n_{A0}}^{n_A} \frac{dn_A}{n_A} = -k\int_0^t dt \implies \ln\frac{n_A}{n_{A0}} = -kt$$

$$n_A = n_{A0} e^{-kt}, \qquad c_A = c_{A0} e^{-kt}$$

---

## Transition-state theory – reverse reaction


- 26.11.2024

- 12

$$\mathrm{A} \underset{k_{-1}}{\overset{k_1}{\rightleftharpoons}} \mathrm{B} \qquad \frac{dc_A}{dt} = -k_1 c_A + k_{-1} c_B, \qquad \frac{dc_B}{dt} = +k_1 c_A - k_{-1} c_B$$

![](img/10_chemical_kinetics/reversible_kinetics_plot.png)

![](img/10_chemical_kinetics/reversible_energy_diagram.png)

$$k_1 = \left(\frac{k_B T}{h}\right) e^{-\frac{\Delta G^\ddagger_{\rightarrow}}{RT}}, \qquad k_{-1} = \left(\frac{k_B T}{h}\right) e^{-\frac{\Delta G^\ddagger_{\leftarrow}}{RT}}, \qquad \lim_{t \to \infty} \frac{c_B(t)}{c_A(t)} = K = \frac{k_1}{k_{-1}} = e^{-\frac{\Delta_r G}{RT}}$$

---

## Reaction kinetics – concepts

- Molecularity of a reaction – the number of molecules involved in the reaction
  - Unimolecular – decompositions, rearrangements
  - Bimolecular – most reactions
  - Termolecular – rare, e.g. the reaction of NOx
- Order of reaction a´+b´
  - need not necessarily match the stoichiometric coef.
  - need not be whole numbers

- 13

$$\frac{dn_P}{dt} = k \cdot n_A^{a'} n_B^{b'}, \qquad a\,\mathrm{A} + b\,\mathrm{B} \rightleftharpoons \mathrm{P}$$

---

## First-order reactions

- Pseudo-first-order reactions
  - One component in excess – its concentration barely changes
  - A + B → P

- 26.11.2024

- KFC/KFCH – kinetics

- 14

$$\frac{dc_A}{dt} = -\frac{dc_B}{dt} = -k\,c_A, \qquad c_A = c_{A0} e^{-kt}$$

![](img/10_chemical_kinetics/rate_slopes_hi.png)

$$\frac{dc_P}{dt} = k\,c_A c_B; \qquad c_B \gg c_A \implies k' = k\,c_B, \quad \frac{dc_P}{dt} = k'\,c_A$$

$$\mathrm{A} \xrightarrow{k} \mathrm{B}: \quad \frac{dn_A}{dt} = -k\,n_A \implies \ln\frac{n_A}{n_{A0}} = -kt$$

---

## Half-life of a reaction

- 26.11.2024

- KFC/KFCH – kinetics

- 15

- The time in which half of the substance reacts
  - typically a radioactive reaction

---

## Second-order reactions

  - A + B → P

- 26.11.2024

- KFC/KFCH – kinetics

- 16

$$\frac{dc_P}{dt} = -\frac{dc_A}{dt} = -\frac{dc_B}{dt} = k\,c_A c_B, \qquad \frac{dx}{dt} = k\,(c_{A0} - x)(c_{B0} - x)$$

$$\int_0^x \frac{dx}{(c_{A0} - x)(c_{B0} - x)} = \int_0^t k\,dt \implies \frac{1}{c_{A0} - c_{B0}} \ln\frac{c_{B0}(c_{A0} - x)}{c_{A0}(c_{B0} - x)} = kt \qquad (c_{B0} \gg c_{A0}: \text{pseudo-first order})$$

---

## Zero-order reactions

- A* → P
- most often the so-called pseudo-zero order
  - e.g. the breakdown of alcohol

- 26.11.2024

- KFC/KFCH – kinetics

- 17

---

## Comparison of reaction orders

- 26.11.2024

- KFC/KFCH – kinetics

- 18

![](img/10_chemical_kinetics/order_0_half_life.png)

![](img/10_chemical_kinetics/order_1_half_life.png)

![](img/10_chemical_kinetics/order_2_half_life.png)

---

## Measuring the order of a reaction

- Overall order of reaction a´+b´
  - Need not necessarily match the stoichiometric coef.
  - Need not be whole numbers
- Ostwald's method for measuring the order of a reaction
  - Excess of all components except one

- 26.11.2024

- KFC/KFCH – kinetics

- 19

$$\frac{dc_P}{dt} = k\,c_A^{a'} c_B^{b'}, \qquad a\,\mathrm{A} + b\,\mathrm{B} \rightleftharpoons \mathrm{P}$$

$$\frac{dc_P}{dt} = k'\,c_A^{a'}$$

---


- CLICKERS · PEER INSTRUCTION

- 6 min

- A reaction has EA = 50 kJ mol⁻¹. By what factor does it speed up when the temperature is raised from 25 to 35 °C?



- A

- 1.03×



- B

- 1.9×



- C

- 10×



- D

- 50×

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) 1.9×

ANSWER DIAGNOSIS
A — Computes the ratio of absolute temperatures (308/298 = 1.03) instead of the exponential. The most common mistake.
B (correct) — Correct. ln(k₂/k₁) = (50000/8.314)(1/298.15 − 1/308.15) = 0.655 → 1.93. This is where the empirical “doubles every 10 degrees” rule comes from.
C — Confuses the rate factor with a decade. A tenfold increase would require EA ≈ 175 kJ/mol.
D — A blind guess — overestimates the effect of 10 K.

TAKEAWAY: The empirical “doubles every 10 °C” rule isn't a law, but a consequence of many reactions having EA around 50 kJ/mol. For EA = 20 kJ/mol the factor is 1.3; for 100 kJ/mol it's already 3.8.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- A reaction has EA = 50 kJ mol⁻¹. By what factor does it speed up when the temperature is raised from 25 to 35 °C?



- A

- 1.03×
- WRONG. Computes the ratio of absolute temperatures (308/298 = 1.03) instead of the exponential. The most common mistake.



- B

- 1.9×
- CORRECT. ln(k₂/k₁) = (50000/8.314)(1/298.15 − 1/308.15) = 0.655 → 1.93. This is where the empirical “doubles every 10 degrees” rule comes from.



- C

- 10×
- WRONG. Confuses the rate factor with a decade. A tenfold increase would require EA ≈ 175 kJ/mol.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) 1.9×
-->

---


- ANSWER EXPLANATIONS

- 2/2

- A reaction has EA = 50 kJ mol⁻¹. By what factor does it speed up when the temperature is raised from 25 to 35 °C?



- D

- 50×
- WRONG. A blind guess — overestimates the effect of 10 K.


- TAKEAWAY
- The empirical “doubles every 10 °C” rule isn't a law, but a consequence of many reactions having EA around 50 kJ/mol. For EA = 20 kJ/mol the factor is 1.3; for 100 kJ/mol it's already 3.8.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

## Reaction mechanism

- A sequence of elementary reaction steps

- 26.11.2024

- KFC/KFCH – kinetics

- 20

![](img/10_chemical_kinetics/mechanism_no_o2.png)

---

## Consecutive reactions


- 26.11.2024

- KFC/KFCH – kinetics

- 21

$$\mathrm{A} \xrightarrow{k_1} \mathrm{B} \xrightarrow{k_2} \mathrm{C} \qquad \frac{dc_A}{dt} = -k_1 c_A, \quad \frac{dc_B}{dt} = k_1 c_A - k_2 c_B, \quad \frac{dc_C}{dt} = k_2 c_B$$

![](img/10_chemical_kinetics/consecutive_reactions_plot.png)

- B

---

## Parallel reactions


- 26.11.2024

- KFC/KFCH – kinetics

- 22

$$\mathrm{A} \xrightarrow{k_1} \mathrm{B}, \quad \mathrm{A} \xrightarrow{k_2} \mathrm{C} \qquad \frac{dc_A}{dt} = -k_1 c_A - k_2 c_A, \quad \frac{dc_B}{dt} = k_1 c_A, \quad \frac{dc_C}{dt} = k_2 c_A$$

![](img/10_chemical_kinetics/parallel_reactions_plot.png)

---

## Reversible parallel reactions


- 26.11.2024

- KFC/KFCH – kinetics

- 23

$$\mathrm{B} \underset{k_1}{\overset{k_{-1}}{\rightleftharpoons}} \mathrm{A} \underset{k_{-2}}{\overset{k_2}{\rightleftharpoons}} \mathrm{C} \qquad \frac{dc_A}{dt} = -(k_1 + k_2)c_A + k_{-1}c_B + k_{-2}c_C, \quad \frac{dc_B}{dt} = k_1 c_A - k_{-1}c_B, \quad \frac{dc_C}{dt} = k_2 c_A - k_{-2}c_C$$

![](img/10_chemical_kinetics/reversible_parallel_plot.png)

---

## Kinetically vs. thermodynamically controlled reversible reactions


- 26.11.2024

- KFC/KFCH – kinetics

- 24

![](img/10_chemical_kinetics/naphthalene_sulfonation.png)

| Temperature [°C] | $\alpha$-naphthalenesulfonic acid (reaction) | $\alpha$-naphthalenesulfonic acid (equilibrium) | Reaction time [h] |
| --- | --- | --- | --- |
| 80 | 96% | 3% | >1000 |
| 120 | 95% | 5% | 500 |
| 160 | 15% | 15% | 4 |

![](img/10_chemical_kinetics/kinetic_thermodynamic_energy.png)

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- A catalyst added to an equilibrium reaction changes:



- A

- ΔrG°, and therefore the equilibrium composition



- B

- the equilibrium constant K



- C

- the activation energy, and therefore the rate of both directions equally



- D

- the reaction enthalpy ΔrH

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: C) the activation energy, and therefore the rate of both directions equally

ANSWER DIAGNOSIS
A — ΔrG° is the difference between the states of the reactants and products. A catalyst changes the path between them, not their energy.
B — If a catalyst changed K, you could build a perpetual-motion machine out of it: two catalysts with different K and a cycle between them.
C (correct) — Correct. It lowers EA by the same amount in both directions, so the ratio k(forward)/k(reverse) = K stays the same.
D — ΔrH is a state function. A catalyst can't change the enthalpy difference between the starting materials and the products either.

TAKEAWAY: Sketch the energy profile: a catalyst knocks down the peak, but not the valleys on either side. This is also where the IUPAC definition comes from — a catalyst doesn't change the overall standard Gibbs energy of the reaction.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- A catalyst added to an equilibrium reaction changes:



- A

- ΔrG°, and therefore the equilibrium composition
- WRONG. ΔrG° is the difference between the states of the reactants and products. A catalyst changes the path between them, not their energy.



- B

- the equilibrium constant K
- WRONG. If a catalyst changed K, you could build a perpetual-motion machine out of it: two catalysts with different K and a cycle between them.



- C

- the activation energy, and therefore the rate of both directions equally
- CORRECT. It lowers EA by the same amount in both directions, so the ratio k(forward)/k(reverse) = K stays the same.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: C) the activation energy, and therefore the rate of both directions equally
-->

---


- ANSWER EXPLANATIONS

- 2/2

- A catalyst added to an equilibrium reaction changes:



- D

- the reaction enthalpy ΔrH
- WRONG. ΔrH is a state function. A catalyst can't change the enthalpy difference between the starting materials and the products either.


- TAKEAWAY
- Sketch the energy profile: a catalyst knocks down the peak, but not the valleys on either side. This is also where the IUPAC definition comes from — a catalyst doesn't change the overall standard Gibbs energy of the reaction.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---


- AT THE BOARD · GROUP WORK

- 13 min work + 7 min presenting

- Four groups work with real kinetic data. Each group must explain how it checked that it used the right model. (1/2)



- S1 — Order of reaction from data

- Data: t [min] = 0, 5, 10, 20, 30; [A] [mol/dm³] = 1.00; 0.607; 0.368; 0.135; 0.050. Determine the order and k. Show how you ruled out the other orders.



- S2 — Radiocarbon dating

- A sample of organic material has 53% of its original ¹⁴C activity (t½ = 5730 years). How old is it? What's the upper limit of the method, and why?

- Set up the groups beforehand. Each group writes its working on the board, not just the result — the final oral exam asks specifically about the working.

<!--
SOLUTIONS AND NOTES FOR THE INSTRUCTOR

S1 — Order of reaction from data
  Try ln[A] vs. t: 0; −0.50; −1.00; −2.00; −3.00 → a perfect straight line, slope −0.100 → 1st order, k = 0.100 min⁻¹, t½ = 6.93 min. Check: 1/[A] vs. t gives a curved plot. Method: linearize all three models and pick the one that gives a straight line — not fit one and hope.

S2 — Radiocarbon dating
  k = ln2/5730 = 1.21·10⁻⁴ yr⁻¹; t = −ln(0.53)/k = 5250 years (roughly the age of Ötzi). The upper limit is ≈ 50,000 years ≈ 9 half-lives, where only 0.2% of the activity remains and the measurement is lost in the background. For older samples, other pairs (K–Ar, U–Pb) with longer half-lives are used.

S3 — Lineweaver–Burk
  1/[S] = 10; 4; 2; 1; 0.5; 0.2 and 1/v = 0.0599; 0.0300; 0.0200; 0.0150; 0.0125; 0.0110. Line: intercept 0.0100 → Vmax = 100 µmol/min; slope 0.0050 → Km = 0.50 mM. Km is the substrate concentration at which the rate is half-maximal — a measure of the enzyme's affinity (small Km = tight binding). Caution: Lineweaver–Burk overweights errors at small [S], which is why nonlinear fitting is used today.

S4 — Fridge and freezer
  20 → 4 °C: ln(ratio) = 6014·(1/277.15 − 1/293.15) = 1.185 → 3.3×. 4 → −18 °C: 6014·(1/255.15 − 1/277.15) = 1.871 → 6.5×. Overall, room to freezer is 21×. This matches practice (milk: 1 day vs. 1 week vs. months), with one caveat: in the freezer water also changes phase, and microbial growth stops by mechanisms other than just Arrhenius.

Organization: 4 groups of 3–5 students, each gets a card with its own task. Circulate and ask “why”, don't correct right away. Presenting: 90–120 s per group, the person who didn't write speaks.
-->

---


- AT THE BOARD · GROUP WORK

- 13 min work + 7 min presenting

- Four groups work with real kinetic data. Each group must explain how it checked that it used the right model. (2/2)



- S3 — Lineweaver–Burk

- Enzyme: [S] [mM] = 0.10; 0.25; 0.50; 1.00; 2.00; 5.00 and v [µmol/min] = 16.7; 33.3; 50.0; 66.7; 80.0; 90.9. Determine Vmax and Km. What does Km mean physically?



- S4 — Fridge and freezer

- With EA = 50 kJ/mol, calculate by what factor food spoilage slows down when going from 20 °C to 4 °C, and from 4 °C to −18 °C. How does this match the shelf lives printed on packaging?

- Set up the groups beforehand. Each group writes its working on the board, not just the result — the final oral exam asks specifically about the working.

<!--
Continuation of the group tasks — the full solutions and organizational notes are in the speaker notes on the first slide of this activity.
-->

---

## Briggs–Rauscher oscillating reaction

- https://en.wikipedia.org/wiki/Briggs%E2%80%93Rauscher_reaction



<!-- Source: Wikimedia Commons (Briggs-Rauscher reaction) -->
![](img/10_chemical_kinetics/s37_img46.png)

$$\mathrm{IO_3^- + 2\,H_2O_2 + CH_2(COOH)_2 + H^+ \longrightarrow ICH(COOH)_2 + 2\,O_2 + 3\,H_2O}$$

$$\begin{aligned}
\mathrm{IO_3^- + I^- + H^+} &\longrightarrow \mathrm{HIO_2 + HOI} &
\mathrm{HOO^\cdot + HOO^\cdot} &\longrightarrow \mathrm{H_2O_2 + O_2} \\
\mathrm{HIO_2 + I^- + H^+} &\longrightarrow \mathrm{2\,HOI} &
\mathrm{HIO_2 + I^- + H^+} &\longrightarrow \mathrm{I_2 + H_2O} \\
\mathrm{HOI + H_2O_2} &\longrightarrow \mathrm{I^- + O_2 + H^+ + H_2O} &
\mathrm{I_2 + CH_2(COOH)_2} &\longrightarrow \mathrm{ICH(COOH)_2 + H^+ + I^-}
\end{aligned}$$

![](img/10_chemical_kinetics/briggs_rauscher_oscillations.png)

- A ("non-radical process"): slow (high conc.) I2 + malonic acid => I- => IO3-
- B ("radical process"): fast auto-catalytic (low conc.)
- Mn2+ + H2O2 + IO3- (+ I-) => I2 + O2

---

## Belousov-Zhabotinsky

- 26.11.2024

- KFC/KFCH – kinetics

- 26

<!-- Source: Wikimedia Commons (CC BY 2.0, Rogers & Morris) -->
![](img/10_chemical_kinetics/s38_img49.png)

- process A: → Br2 (red)
- process B: Br2 → Br- (white)

---

## Photochemical reactions


- 26.11.2024

- KFC/KFCH – kinetics

- 27

![](img/10_chemical_kinetics/conical_intersection_3d.png)

![](img/10_chemical_kinetics/conical_intersection_2d.png)

![](img/10_chemical_kinetics/vitamin_d_photochem.png)

---

## Photochemical reactions – vision

- 26.11.2024

- KFC/KFCH – kinetics

- 28

---

## Catalysis

- 26.11.2024

- 29

- IUPAC: Catalyst is a substance that increases the rate of a reaction without modifying the overall standard Gibbs energy change in the reaction; the process is called catalysis. The catalyst is both a reactant and product of the reaction.

![](img/10_chemical_kinetics/catalysis_energy_profile.png)

---

## Types of catalysis

- Homogeneous
  - The reaction takes place in a single phase (e.g. one solution)
- Heterogeneous
  - The reaction takes place at/near a phase boundary (substances adsorbed on the solid phase)
  - Diffusion of the substance to the phase boundary also plays a role
  - Reactions on zeolites, metal oxides, nanoparticles

- 26.11.2024

- KFC/KFCH – kinetics

- 30

$$2\,\mathrm{H_2O_2 \rightleftharpoons O_2 + 2\,H_2O}$$

$$\begin{aligned}
\mathrm{H_3O^+ + H_2O_2} &\rightleftharpoons \mathrm{H_2O + H_3O_2^+} \\
\mathrm{H_3O_2^+ + I^-} &\longrightarrow \mathrm{HOI + H_2O} \\
\mathrm{HOI + H_2O_2} &\longrightarrow \mathrm{H_3O^+ + I^- + O_2}
\end{aligned}$$

---

## Activator of a catalytic reaction

- 26.11.2024

- KFC/KFCH – kinetics

- 31

- IUPAC The term catalysis is also often used when the substance is consumed in the reaction (for example: base-catalysed hydrolysis of esters). Strictly, such a substance should be called an activator.
- Example:
- acid-base catalysis

---

## Enzymatic catalysis

- Catalysis by proteins
  - Protein
  - Cofactor – a non-protein group in the active site e.g. heme or NADP/NADPH+

- 26.11.2024

- KFC/KFCH – kinetics

- 32

![](img/10_chemical_kinetics/enzyme_induced_fit.png)

---

## (Enzyme) Michaelis–Menten kinetics


- 26.11.2024

- KFC/KFCH – kinetics

- 33

$$\mathrm{E + S} \underset{k_{\text{out}}}{\overset{k_{\text{in}}}{\rightleftharpoons}} \mathrm{ES} \xrightarrow{k_{\text{cat}}} \mathrm{E + P}$$

$$\text{Rapid equilibrium: } [\mathrm{ES}] = \frac{c_E [\mathrm{S}]}{K_m + [\mathrm{S}]}, \quad K_m = \frac{k_{\text{out}}}{k_{\text{in}}}, \qquad v = \frac{d[\mathrm{P}]}{dt} = k_{\text{cat}}[\mathrm{ES}] = \frac{V_{\max}[\mathrm{S}]}{K_m + [\mathrm{S}]}$$

$$\text{Quasi-steady-state approximation: } k_{\text{in}}[\mathrm{E}][\mathrm{S}] = (k_{\text{out}} + k_{\text{cat}})[\mathrm{ES}] \implies K_m = \frac{k_{\text{out}} + k_{\text{cat}}}{k_{\text{in}}}$$

![](img/10_chemical_kinetics/mm_progress_curves.png)

![](img/10_chemical_kinetics/mm_hyperbola.png)

- Vmax

- ½ Vmax

- Km

- Concentration

- V

---

## Enzymatic catalysis

- 26.11.2024

- KFC/KFCH – kinetics

- 34

---


- CLICKERS · PEER INSTRUCTION

- 6 min

- The reaction A → B has ΔrG° = −50 kJ mol⁻¹, and yet it doesn't run at room temperature. What explains this?



- A

- The ΔrG° calculation must be wrong — a reaction that favorable has to run



- B

- The activation barrier is so high that the rate is unobservably slow



- C

- The reaction is non-spontaneous, because spontaneity is decided by ΔrH, not ΔrG°



- D

- There's no catalyst, and without one the reaction is thermodynamically unfavorable

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) The activation barrier is so high that the rate is unobservably slow

ANSWER DIAGNOSIS
A — Relies on thermodynamics also predicting the rate. It doesn't — it only says where the system ends up if you wait long enough.
B (correct) — Correct. ΔrG° is the difference between the starting and final states; the rate is set by the peak in between. A mixture of H₂ and O₂ in the room, diamond, nitrogen in the air — these are all the same situation.
C — ΔrG° already includes both the enthalpic and entropic terms. Spontaneity is a question of ΔrG, not ΔrH.
D — A catalyst doesn't change the thermodynamics (see the previous question). Without one, only the rate is missing, not the favorability.

TAKEAWAY: The whole subject in two numbers: ΔrG° = −50 kJ mol⁻¹ says the equilibrium lies all the way to the right. EA = 200 kJ mol⁻¹ says the system gets there in 10²⁰ years. Thermodynamics gives the destination, kinetics gives the timetable.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- The reaction A → B has ΔrG° = −50 kJ mol⁻¹, and yet it doesn't run at room temperature. What explains this?



- A

- The ΔrG° calculation must be wrong — a reaction that favorable has to run
- WRONG. Relies on thermodynamics also predicting the rate. It doesn't — it only says where the system ends up if you wait long enough.



- B

- The activation barrier is so high that the rate is unobservably slow
- CORRECT. ΔrG° is the difference between the starting and final states; the rate is set by the peak in between. A mixture of H₂ and O₂ in the room, diamond, nitrogen in the air — these are all the same situation.



- C

- The reaction is non-spontaneous, because spontaneity is decided by ΔrH, not ΔrG°
- WRONG. ΔrG° already includes both the enthalpic and entropic terms. Spontaneity is a question of ΔrG, not ΔrH.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) The activation barrier is so high that the rate is unobservably slow
-->

---


- ANSWER EXPLANATIONS

- 2/2

- The reaction A → B has ΔrG° = −50 kJ mol⁻¹, and yet it doesn't run at room temperature. What explains this?



- D

- There's no catalyst, and without one the reaction is thermodynamically unfavorable
- WRONG. A catalyst doesn't change the thermodynamics (see the previous question). Without one, only the rate is missing, not the favorability.


- TAKEAWAY
- The whole subject in two numbers: ΔrG° = −50 kJ mol⁻¹ says the equilibrium lies all the way to the right. EA = 200 kJ mol⁻¹ says the system gets there in 10²⁰ years. Thermodynamics gives the destination, kinetics gives the timetable.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

## Measuring reaction kinetics

- Monitoring the course of the reaction
  - Slow and very slow reactions
- Measuring a signal
  - Spectrophotometrically
    - absorption/emission
    - UV-Vis, IR, …
  - Electrochemically
    - pH
    - conductivity

- 26.11.2024

- KFC/KFCH – kinetics

- 35

![](img/10_chemical_kinetics/reaction_progress_beakers.png)

---

## Measuring reaction kinetics

- quenched reaction – a method of stopping the reaction – simpler measurement – suitable for very slow reactions
- Stopping the reaction – adding an inhibitor – freezing

- 26.11.2024

- KFC/KFCH – kinetics

- 36

![](img/10_chemical_kinetics/continuous_vs_quenched.png)

---

## Measuring reaction kinetics

- Fast and very fast reactions
  - Flow methods
  - Stopped-flow methods

- 26.11.2024

- KFC/KFCH – kinetics

- 37

![](img/10_chemical_kinetics/flow_vs_stopped_flow.png)

---


- PREDICT → VERIFY

- vote BEFORE calculating

- Hydrogen peroxide sits in the medicine cabinet for years. Add a drop of KI and in three seconds it's foam. What changed?



- A

- Adding KI made the reaction thermodynamically favorable



- B

- The activation barrier dropped; the thermodynamics was favorable the whole time



- C

- KI is a reactant and gets consumed



- D

- Iodide increased the concentration of the peroxide


- VERIFICATION
- 2 H₂O₂ → 2 H₂O + O₂ has ΔrG° = −206 kJ mol⁻¹ (very favorable). The uncatalyzed EA ≈ 75 kJ/mol, with I⁻ ≈ 57 kJ/mol; mechanism: H₂O₂ + I⁻ → H₂O + IO⁻, then IO⁻ + H₂O₂ → H₂O + O₂ + I⁻.

<!--
CORRECT: B) The activation barrier dropped; the thermodynamics was favorable the whole time

SOLUTION AND COMMENTARY
The decomposition was favorable the whole time — it just ran so slowly that it could be ignored in the brown bottle. Iodide opens a two-step path with a lower barrier and is regenerated at the end (which is why it's a catalyst, not a reactant). The connection to the whole subject: ΔrG° = −206 kJ/mol told us nothing about how long to wait. A catalyst doesn't change where a reaction ends up, only when it gets there.

Procedure: vote first, without calculating (30 s), write the vote tally on the board. Then work it out together and go back to the tally — the strongest moment of the class is when most students saw they were wrong, and know exactly why.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- Hydrogen peroxide sits in the medicine cabinet for years. Add a drop of KI and in three seconds it's foam. What changed?



- A

- Adding KI made the reaction thermodynamically favorable
- WRONG. Thermodynamics did not change: ΔrG° = −206 kJ mol⁻¹ was negative before the KI was added. A catalyst does not affect whether a reaction proceeds, only how fast.



- B

- The activation barrier dropped; the thermodynamics was favorable the whole time
- CORRECT. Iodide opened a path with a lower activation barrier (≈ 75 → 57 kJ mol⁻¹); the thermodynamics were favorable all along.



- C

- KI is a reactant and gets consumed
- WRONG. I⁻ is regenerated in the reaction (I⁻ → IO⁻ → I⁻), so it is a catalyst, not a reactant. Only H₂O₂ is consumed.



- D

- Iodide increased the concentration of the peroxide
- WRONG. Iodide adds no peroxide. The rate constant changed (a lower barrier), not the concentration.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) The activation barrier dropped; the thermodynamics was favorable the whole time
-->

---

## speeding up reactions

- 26.11.2024

- KFC/KFCH – kinetics

- 38

---

## Next time

- Chemistry of colloidal systems

---


- EXIT TICKET

- 10 min

- Write it on a card, hand it in on your way out. No name.



- 1

- Write down how molecularity and the order of a reaction differ, and give an example where they don't match.



- 2

- In one sentence: why can't a catalyst change the equilibrium constant?



- 3

- What dragged the most today?


- FOR NEXT TIME
- For next time: FCHX-11 slides 4–5 (classification of dispersions), 10 (Brownian motion and diffusion), 16–17 (optical properties), 21–22 (DLVO, micelles). Bring an answer: why is the sky blue and the sunset red?

<!--
Go through the cards the same day — the third question is diagnostic, not a courtesy. Whatever comes up twice belongs at the start of next class as a two-minute fix.

ASSIGNMENT FOR NEXT TIME
For next time: FCHX-11 slides 4–5 (classification of dispersions), 10 (Brownian motion and diffusion), 16–17 (optical properties), 21–22 (DLVO, micelles). Bring an answer: why is the sky blue and the sunset red?
-->
