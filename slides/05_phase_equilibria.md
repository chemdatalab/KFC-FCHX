---
marp: true
theme: upol-16x9
lang: en
paginate: true
math: katex
---

<!-- _class: lead -->

# Overview of Physical Chemistry KFC/FCHX 5. Phase Equilibria

Karel Berka

---

## Syllabus

- 1. States of matter Gaseous state – equation of state of an ideal gas, mixtures of ideal gases, real gases and their equation-of-state behavior, the critical state and liquefaction of gases. Solid state – crystal structure, X-ray structural analysis, crystal lattice defects, phase transitions. Liquid state – equation-of-state behavior of liquids, vapor pressure above a liquid, surface tension, viscosity. 2. Kinetic theory of the ideal gas Pressure of a gas. Equipartition principle. The Maxwell–Boltzmann distribution law. Intermolecular collisions. 3. Equilibrium thermodynamics – the first law The first law of thermodynamics. Volume (pV) work. Reversible and irreversible processes. Heat capacities. Enthalpy. Adiabatic processes. Thermochemistry. Calorimetry. 4. Equilibrium thermodynamics – the second and third laws The second law of thermodynamics. Heat engines. Entropy and its statistical interpretation. Thermodynamic equilibrium. The Helmholtz and Gibbs energies. Maxwell relations. Dependence of the Gibbs energy on pressure and temperature. Dependence of entropy on temperature. The third law of thermodynamics. Entropy values according to the third law of thermodynamics. 5. Phase equilibria Homogeneous and heterogeneous systems and their characterization. Chemical potential. The phase rule. Phase diagrams of one-component systems. Phase transitions. The Clapeyron and Clausius–Clapeyron equations. 6. Solutions and multicomponent systems Raoult's law and its consequences. Osmotic pressure. Solubility of solids. Phase diagrams of two-component systems. Three-component systems. Partition (distribution) equilibrium. Equilibria at phase interfaces – adsorption. 7. Chemical equilibrium The condition for chemical equilibrium. The equilibrium constant and its dependence on p and T. The reaction isotherm. Chemical equilibrium in non-ideal systems. Activity. 8. Equilibrium electrochemistry of the bulk phase Faraday's laws of electrolysis. Electrolytic dissociation. Conductivity of electrolyte solutions. Activity and the activity coefficient of electrolyte solutions. Ionic strength. Debye–Hückel theory. Weak electrolytes and their dissociation. Theories of acids and bases. Autoprotolysis. pH. Hydrolysis of salts. Buffers. Sparingly soluble electrolytes. 9. Electrochemistry of equilibrium heterogeneous systems Electrochemical potential. Galvanic cells. The Nernst equation. Standard electrode potentials. Classification and examples of the individual groups of reversible electrodes. Ion-selective electrodes. Electrode kinetics. 10. Chemical kinetics Basic concepts. Rate equations of first- and second-order reactions. Determining the order of a reaction. Simultaneous reactions. Chain reactions. The effect of temperature on reaction rate. Collision theory. Activated-complex (transition-state) theory. Molecular dynamics. Homogeneous, heterogeneous, and enzymatic catalysis. 11. Chemistry of colloidal systems Classification and description of colloidal systems. The most important properties of colloidal solutions. Phase and molecular colloids. Emulsions. Aerosols.

---


- LESSON MAP

- 90 min · flipped classroom

- 5. Phase Equilibria — Chemical Potential, the Phase Rule, Clapeyron


- 0–5

- Entry ticket

- ABCD 0 — what's the same in coexisting phases.


- 5–15

- Anchor

- Slides 5–8, 15, 17, 22: chemical potential (moved from the end of lecture 4), the equilibrium condition, the phase rule.


- 15–22

- Peer instruction I

- ABCD 1 (degrees of freedom at the triple point).


- 22–27

- Toward the Clapeyron equation

- Slides 23–25: phase transitions, the phase rule for one component, the Clapeyron equation.


- 27–33

- Peer instruction II

- ABCD 2 ((∂G/∂p) = V, a question moved from lecture 4). This is where the shape of the Clapeyron equation comes from.


- 33–39

- Clausius–Clapeyron

- Slide 26, immediately followed by ABCD 3 (which graph is a straight line).


- 39–47

- Predict–verify

- Pressure cooker: vote on the pressure, then calculate it from CC.


- 47–52

- Break



- 52–66

- Two-component systems

- Slides 27, 28: T–x–y, fractional distillation, azeotrope, limited miscibility.


- 66–86

- At the board

- Four groups: ΔHvap from data, the lever rule, an azeotrope, the phase rule applied to five systems.


- 86–90

- Exit ticket

- Two questions + the assignment on solutions.

- 38 slides in the show (20 original + 18 interactive). 11 original slides are hidden — they remain in the file, but the presentation skips them.

<!--
Lesson map. Leave it projected during the warm-up — students then know when voting happens and when it's time for the board.

CUTS — what's hidden and why (numbers refer to slides in the ORIGINAL lecture)
  2 — Syllabus and organization — repeats across all eleven decks; covering it once (lecture 1) is enough
  9 — Covered in another lecture, would just repeat here (the thermodynamic-quantities Venn diagram is in lecture 4, slide 53)
  12 — Detail or specialized method — self-study, no time in class — examples of static equilibria; the typology stays on slide 11
  16 — Derivation — belongs in pre-class prep, only the result is needed in class — the Gibbs energy of a multicomponent system; the equilibrium condition is on slides 15 and 17
  18 — Duplicate within the same deck — the phase rule is given as a formula on slide 22
  19, 20, 21 — Covered in another lecture, would just repeat here (the condition for chemical equilibrium and the stoichiometric rule belong in lecture 7, slides 8–10)
  29, 30 — Duplicate within the same deck — identical to slides 27 and 28 (fully and partially miscible liquids)
  31 — Beyond the scope of the final oral exam (SZZ) — copolymers and their morphology

Two things were moved here from lecture 4: chemical potential (which is why slides 5–8 stay) and the conceptual question about (∂G/∂p) = V, from which the form of the Clapeyron equation falls out. The lecture therefore has three clicker votes instead of two, and still fits the time budget.

Hidden slides aren't deleted: during the live show you can jump to one with a right-click → Go to Slide, or make them visible again in Slide Sorter view (Hide Slide).

This slide and the other inserted interactive slides in this lecture were prepared with the assistance of artificial intelligence (Claude, Anthropic); the original lecture slides are unchanged.
-->

---


- ENTRY TICKET

- 4 min

- In a closed vessel at 25 °C, liquid water is in equilibrium with water vapor. What has the same value in both phases?



- A

- The concentration of water



- B

- The chemical potential of water



- C

- The molar entropy of water



- D

- Density

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) The chemical potential of water

ANSWER DIAGNOSIS
A — The concentrations differ by three orders of magnitude (55 mol/dm³ vs ≈ 10⁻³). Equilibrium isn't about equal amounts.
B (correct) — Correct. μ(l) = μ(g) is the entire condition for phase equilibrium. Everything else differs.
C — The molar entropy of the vapor is higher by ΔSvap ≈ 119 J K⁻¹ mol⁻¹. That's exactly why ΔG = 0 and not ΔS = 0.
D — The densities differ by a factor of a thousand — the most conspicuous difference between the phases.

TAKEAWAY: Equilibrium means equality of the intensive quantity that drives the transfer of matter. That quantity is the chemical potential — just as temperature drives heat, and pressure drives volume.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- In a closed vessel at 25 °C, liquid water is in equilibrium with water vapor. What has the same value in both phases?



- A

- The concentration of water
- WRONG. The concentrations differ by three orders of magnitude (55 mol/dm³ vs ≈ 10⁻³). Equilibrium isn't about equal amounts.



- B

- The chemical potential of water
- CORRECT. μ(l) = μ(g) is the entire condition for phase equilibrium. Everything else differs.



- C

- The molar entropy of water
- WRONG. The molar entropy of the vapor is higher by ΔSvap ≈ 119 J K⁻¹ mol⁻¹. That's exactly why ΔG = 0 and not ΔS = 0.



- D

- Density
- WRONG. The densities differ by a factor of a thousand — the most conspicuous difference between the phases.


- TAKEAWAY
- Equilibrium means equality of the intensive quantity that drives the transfer of matter. That quantity is the chemical potential — just as temperature drives heat, and pressure drives volume.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) The chemical potential of water
-->

---

## Review of thermodynamics

- Thermodynamic potentials – U, H, F, G
- Gibbs and Helmholtz energies – max. (non-volume) work
  - Relation to entropy:
    - dG = dH – TdS
    - dF = dU – TdS
  - Relation to equilibrium
    - ΔrG° = - RT ln K

- 6

---

## Thermodynamic systems

- Types by continuity
  - homogeneous – the same throughout, or varies continuously
  - heterogeneous – 2+ homogeneous regions => phase boundaries
- Component – the material content of the system. It takes part in reactions within the system, but is not itself changed by them (elements)
- Phase – a homogeneous part of a heterogeneous system
  - defined by chemical composition and atomic arrangement
  - as temperature, pressure and composition change, phases can form and disappear, and transform into one another

- 7

---

## Chemical potential

- The effect of composition on chemical work

---

## Chemical potential – the effect of composition







- Chemical work

- Atkins 5.1.1

- Chemical potential
- = the potential for chemical work

---



- Dependence on pressure

- Dependence on activity

- Raoult's law


- Atkins 5.1.1


---

- Effective concentration
  - substances in mixtures (solutions) interact with each other
  - in equilibrium and kinetics, what matters is not just the amount of substance, but also its surroundings – non-ideal behavior of solutions
- Activity coefficient
- Gases – fugacity (effective pressure)




- Atkins 5.4

---

## Relationships among thermodynamic quantities


![](img/05_phase_equilibria/thermodynamic_venn_differentials.png)

- W. C. Kerr, J. C. Macosko: Thermodynamic Venn diagrams: Sorting out forces, fluxes, and Legendre transforms. American Journal of Physics 79, 950 (2011); https://doi.org/10.1119/1.3599177

![](img/05_phase_equilibria/thermodynamic_venn_potentials.png)

---

## Equilibria


---

## Types of equilibria

- Static equilibrium
  - The system's state does not change, and no internal changes occur in it either
    - Pulley
- Dynamic equilibrium
  - The system's state does not change, but internal changes within this system do occur
    - reversible chemical reaction

---

## Static equilibria

- The system's state does not change, and no internal changes occur in it either.
- Equilibrium of forces on a pulley
- Equilibrium of pressure between connected vessels
- Equilibrium of temperature




![](img/05_phase_equilibria/maxwell_demon_static_equilibrium.png)



- total

- Atkins 6.

- Pavel Banáš


---

## Dynamic equilibria

- Chemical equilibria
  - Reversible chemical reactions
- Physicochemical equilibria
  - Osmosis
  - Phase equilibria
  - Dissolution, etc.

- A

- B

![](img/05_phase_equilibria/dynamic_equilibrium_precipitation.png)



---

## Phase equilibria


---

- Conditions for thermodynamic equilibrium

- Closed system [ni], which can do only volume (pV) work (δw = pdV)

- J. Leitner VŠCHT

---

- Gibbs energy of a heterogeneous multicomponent system

- Consider N-component solution: n = n1 + n2 + ... + nN, xi = ni /n

- If we neglect the effect of the phase boundary, then for a two-phase system (α)-(β) we have

- For a closed system without a chemical reaction we have dniβ = -dniα

- J. Leitner VŠCHT

---

- The condition for phase equilibrium

- If a closed system consisting of F phases at constant T and p is in equilibrium,
- the values of the chemical potentials of the individual components are the same in all
- coexisting phases

- J. Leitner VŠCHT

---

- Gibbs' phase rule

- (J.W. Gibbs, 1874)

- The number of degrees of freedom (Number of independent variations)
- = the number of intensive variables (v) that can be changed independently
- without changing the phase composition of the system

- v =
- the number of all intensive variables –
- – the number of mathematical relations they must satisfy

- Consider a system consisting of F phases, each of which contains N components
- The number of variables (T, p, xiφ) = 2 + F  (N – 1)
- The number of equations (equilibrium conditions — equality of the chemical potentials) = N  (F – 1)
- v = 2 + F  (N – 1) – N  (F – 1) = N – F + 2

- J. Leitner VŠCHT

---

- The condition for chemical equilibrium — a single chemical reaction

- Formalized notation for a chemical reaction
- (Ai are the symbols for the reacting substances and νi their stoichiometric coefficients,
- positive for products and negative for reactants)

- Mass-balance conditions in stoichiometric form
- (ξ is the extent of reaction)

- The Gibbs energy of the reacting system

- J. Leitner VŠCHT

---

- The condition for chemical equilibrium

- J. Leitner VŠCHT

---

- Gibbs' stoichiometric rule

- How many independent reactions take place in a given system??

- R ... the number of independent chemical reactions
- N ... the number of all components considered (a component = a substance in a given phase)
- H ... the rank of the matrix of constitutional coefficients
- (the constitutional coefficient aij gives how many atoms of the j-th element
- one molecule, or formula unit, of the i-th substance contains)

- Consider the reaction SiCl4(g) + H2(g) forming solid Si(s)
- and several gaseous substances: {HCl, SiHCl3, SiH2Cl2, SiH3Cl, SiH4, SiCl3, SiCl2 and SiCl}(g)

- J. Leitner VŠCHT

---

## Gibbs' phase rule

- Equilibrium places a constraint on the intensive variables (x,p,T) , i.e.
- The chemical potentials must be equal: μl(T, p) = μg(T, p)
- F = C – P + 2
  - F – the number of degrees of freedom
  - C – the number of components
  - P – the number of phases

- 25

<!--
The basis for the rule (Atkins and de Paula,[2] justification 6.1) is that equilibrium between phases places a constraint on the intensive variables. More rigorously, since the phases are in thermodynamic equilibrium with each other, the chemical potentials of the phases must be equal. The number of equality relationships determines the number of degrees of freedom. For example, if the chemical potentials of a liquid and of its vapour depend on temperature (T) and pressure (p), the equality of chemical potentials will mean that each of those variables will be dependent on the other. Mathematically, the equation μliq(T, p) = μvap(T, p), where μ = chemical potential, defines temperature as a function of pressure or vice versa. (Caution: do not confuse p = pressure with P = number of phases.)
To be more specific, the composition of each phase is determined by C − 1 intensive variables (such as mole fractions) in each phase. The total number of variables is (C − 1)P + 2, where the extra two are temperature T and pressure p. The number of constraints is C(P − 1), since the chemical potential of each component must be equal in all phases. Subtract the number of constraints from the number of variables to obtain the number of degrees of freedom as F = (C − 1)P + 2 − C(P − 1) = C − P + 2.
The rule is valid provided the equilibrium between phases is not influenced by gravitational, electrical or magnetic forces, or by surface area, and only by temperature, pressure, and concentration.
-->

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- How many degrees of freedom does the system ice + liquid water + water vapor have?



- A

- 0



- B

- 1



- C

- 2



- D

- 3

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: A) 0

ANSWER DIAGNOSIS
A (correct) — Correct. F = C − P + 2 = 1 − 3 + 2 = 0. The triple point is a single pair (T, p) — nothing can be changed.
B — Forgets one phase, or counts only one interface. F = 1 corresponds to two phases (a curve).
C — F = 2 is a single-phase region of the diagram, where both T and p can be chosen independently.
D — Counts three phases as three degrees of freedom. Phases actually take degrees of freedom away.

TAKEAWAY: Phases add conditions of equal μ, and thereby take away degrees of freedom. A phase diagram is a map of how much freedom is left where: an area has 2, a curve has 1, a point has 0.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- How many degrees of freedom does the system ice + liquid water + water vapor have?



- A

- 0
- CORRECT. F = C − P + 2 = 1 − 3 + 2 = 0. The triple point is a single pair (T, p) — nothing can be changed.



- B

- 1
- WRONG. Forgets one phase, or counts only one interface. F = 1 corresponds to two phases (a curve).



- C

- 2
- WRONG. F = 2 is a single-phase region of the diagram, where both T and p can be chosen independently.



- D

- 3
- WRONG. Counts three phases as three degrees of freedom. Phases actually take degrees of freedom away.


- TAKEAWAY
- Phases add conditions of equal μ, and thereby take away degrees of freedom. A phase diagram is a map of how much freedom is left where: an area has 2, a curve has 1, a point has 0.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: A) 0
-->

---

## PHASE TRANSITIONS

- gas

- liquid

- solid





- sublimation

- condensation

- melting

- solidification

- evaporation

- condensation







- ±DHV

- ±DHT

- ±DHS

- DH [kJ.mol-1] – the heat needed for the phase change – the latent heat (melting, evaporation, sublimation)



- is always equal to the heat released in the reverse phase change — they differ only in sign

- M. Zgarbová

---

## Gibbs' phase rule for one-component systems

- F = C – P + 2
  - F – the number of degrees of freedom
  - C – the number of components (1)
  - P – the number of phases
  - 2 = p, T
- P = 1 -> F = 2 (g, l, s)
  - p and T can be chosen independently
- P = 2 -> F = 1
  - choosing p determines T and vice versa
- 3) P = 3 -> F = 0
  - Triple point

![](img/05_phase_equilibria/phase_diagrams_h2o_co2.png)

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- How does the Gibbs energy of pure liquid water change when, at 25 °C, we raise the pressure from 1 to 100 bar?



- A

- It increases, because (∂G/∂p)T = V > 0



- B

- It decreases, because compression stabilizes the system



- C

- It doesn't change, a liquid is incompressible



- D

- It depends on whether we're above or below the boiling point

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: A) It increases, because (∂G/∂p)T = V > 0

ANSWER DIAGNOSIS
A (correct) — Correct. ΔG ≈ Vm Δp = 18·10⁻⁶ · 99·10⁵ ≈ +178 J mol⁻¹. Small, but positive.
B — Swaps in mechanical intuition instead: the volume is always positive, so G always increases with pressure.
C — Incompressibility means constant V, not zero V. That's exactly why the relationship is linear.
D — The boiling point determines which phase has the lower G, but it doesn't change the sign of the derivative.

TAKEAWAY: This is where the Clapeyron equation is born: G increases with pressure faster the larger the phase's molar volume. Fast for a gas (Vm large), barely at all for a condensed phase — and that's why the phase with the smaller Vm wins out under pressure. From this comes dp/dT = ΔHm/(T ΔVm), and also why water's melting curve has a negative slope.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- How does the Gibbs energy of pure liquid water change when, at 25 °C, we raise the pressure from 1 to 100 bar?



- A

- It increases, because (∂G/∂p)T = V > 0
- CORRECT. ΔG ≈ Vm Δp = 18·10⁻⁶ · 99·10⁵ ≈ +178 J mol⁻¹. Small, but positive.



- B

- It decreases, because compression stabilizes the system
- WRONG. Swaps in mechanical intuition instead: the volume is always positive, so G always increases with pressure.



- C

- It doesn't change, a liquid is incompressible
- WRONG. Incompressibility means constant V, not zero V. That's exactly why the relationship is linear.



- D

- It depends on whether we're above or below the boiling point
- WRONG. The boiling point determines which phase has the lower G, but it doesn't change the sign of the derivative.


- TAKEAWAY
- This is where the Clapeyron equation is born: G increases with pressure faster the larger the phase's molar volume. Fast for a gas (Vm large), barely at all for a condensed phase — and that's why the phase with the smaller Vm wins out under pressure. From this comes dp/dT = ΔHm/(T ΔVm), and also why water's melting curve has a negative slope.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: A) It increases, because (∂G/∂p)T = V > 0
-->

---

## Phase equilibria of pure substances

- The Clapeyron equation
- S(j), H(j), V(j) are the entropy, enthalpy and volume of phase j and ΔHm, ΔVm are the molar changes in enthalpy and volume for the phase transition
- For systems containing only condensed phases (solid and liquid), i.e., for solidification and melting or modification transitions of solid phases, the Clausius equation can be integrated:

$$\frac{\mathrm{d}p}{\mathrm{d}T} = \frac{S^{(2)} - S^{(1)}}{V^{(2)} - V^{(1)}} = \frac{H^{(2)} - H^{(1)}}{T\left(V^{(2)} - V^{(1)}\right)} = \frac{\Delta H}{T\,\Delta V} = \frac{\Delta H_{\mathrm{m}}}{T\,\Delta V_{\mathrm{m}}}$$

$$p_2 - p_1 = \frac{\Delta H}{\Delta V} \ln \frac{T_2}{T_1}$$

---

## The Clausius–Clapeyron equation

- systems with one gaseous phase (evaporation or sublimation)
- Assuming a constant enthalpy of the phase transition:
- In the higher-pressure region, the volume of the liquid cannot be neglected, nor can the ideal-gas equation of state be used to calculate the volume of the vapor:
- where Δz is the difference between the compressibility factors of the vapor and the liquid.

$$\frac{\mathrm{d}\ln p^\circ}{\mathrm{d}T} = \frac{\Delta H_{\mathrm{m}}}{R T^2}$$

$$\ln \frac{p^\circ(T_2)}{p^\circ(T_1)} = \frac{(T_2 - T_1)\,\Delta H_{\mathrm{m}}}{R T_1 T_2}$$

$$\frac{\mathrm{d}\ln p^\circ}{\mathrm{d}T} = \frac{\Delta H_{\mathrm{m}}}{\Delta z\, R T^2}$$

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- You want to determine the enthalpy of vaporization from vapor-pressure data by a graphical method. Which graph is a straight line?



- A

- p vs T



- B

- ln p vs T



- C

- ln p vs 1/T



- D

- 1/p vs ln T

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: C) ln p vs 1/T

ANSWER DIAGNOSIS
A — Vapor pressure increases with temperature exponentially, not linearly. That's also why the evaporation curve ends so steeply.
B — A semi-log graph still doesn't give a straight line; the exponent contains 1/T, not T.
C (correct) — Correct. The integrated Clausius–Clapeyron equation: ln p = −ΔHvap/(RT) + const. Slope = −ΔHvap/R.
D — A combination with no physical basis. A typical blind guess.

TAKEAWAY: The same trick as van't Hoff (ln K vs 1/T) and Arrhenius (ln k vs 1/T). Three different phenomena, the same exponential, and the same graph.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- You want to determine the enthalpy of vaporization from vapor-pressure data by a graphical method. Which graph is a straight line?



- A

- p vs T
- WRONG. Vapor pressure increases with temperature exponentially, not linearly. That's also why the evaporation curve ends so steeply.



- B

- ln p vs T
- WRONG. A semi-log graph still doesn't give a straight line; the exponent contains 1/T, not T.



- C

- ln p vs 1/T
- CORRECT. The integrated Clausius–Clapeyron equation: ln p = −ΔHvap/(RT) + const. Slope = −ΔHvap/R.



- D

- 1/p vs ln T
- WRONG. A combination with no physical basis. A typical blind guess.


- TAKEAWAY
- The same trick as van't Hoff (ln K vs 1/T) and Arrhenius (ln k vs 1/T). Three different phenomena, the same exponential, and the same graph.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: C) ln p vs 1/T
-->

---


- PREDICT → VERIFY

- vote BEFORE calculating

- In a pressure cooker, water boils at 120 °C. What is the absolute pressure inside it?



- A

- 120 kPa



- B

- 150 kPa



- C

- 200 kPa



- D

- 350 kPa


- VERIFICATION
- ln(p/101.3) = −(ΔHvap/R)(1/393.15 − 1/373.15), ΔHvap = 40.7 kJ mol⁻¹.

<!--
CORRECT: C) 200 kPa

SOLUTION AND COMMENTARY
ln(p/101.3) = −4895·(−1.363·10⁻⁴) = 0.667 → p = 101.3·1.949 = 197 kPa ≈ 2 bar absolute (i.e., about 1 bar gauge, matching the manufacturers' figures). The faster cooking isn't thanks to the pressure, but to those extra 20 K — by Arrhenius, roughly a fourfold increase in rate.

Procedure: vote first, without calculating (30 s), write the vote tally on the board. Then work it out together and go back to the tally — the strongest moment of the class is when most students saw they were wrong, and know exactly why.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- In a pressure cooker, water boils at 120 °C. What is the absolute pressure inside it?



- A

- 120 kPa
- WRONG. Too low. 120 kPa corresponds to a boiling point of only ≈ 105 °C. For 120 °C you need roughly twice atmospheric pressure.



- B

- 150 kPa
- WRONG. Closer, but still too low: at 150 kPa water boils at ≈ 111 °C.



- C

- 200 kPa
- CORRECT. Clausius–Clapeyron gives p ≈ 197 kPa, i.e. about 2 bar absolute (roughly 1 bar gauge).



- D

- 350 kPa
- WRONG. Too high. At 350 kPa water would not boil until ≈ 139 °C; an ordinary pressure cooker holds about 1 bar gauge.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: C) 200 kPa
-->

---

## Fully miscible substances

- E.g., hexane and heptane
- y – gas
- x – liquid

- 38

![](img/05_phase_equilibria/ideal_binary_pxy.png)

![](img/05_phase_equilibria/ideal_binary_txy.png)

  - Raoult's law p = (y1 + y2) p0 Dalton's law p = x1p1* + x2p2*

![](img/05_phase_equilibria/fractional_distillation_stages.png)

- Fractional distillation

![](img/05_phase_equilibria/raoult_vapor_pressure.png)

- https://chem.libretexts.org/Bookshelves/Physical_and_Theoretical_Chemistry_Textbook_Maps/Supplemental_Modules_(Physical_and_Theoretical_Chemistry)/Equilibria/Physical_Equilibria/Raoults_Law_and_Ideal_Mixtures_of_Liquids

- Raoult's law

<!--
Graphs for both p and T — not by hand!
-->

---

## Partially miscible substances

![](img/05_phase_equilibria/ethanol_water_azeotrope.png)

- Alcohol – distillation
- Azeotrope – cannot be separated – both components have the same composition in the gas phase as in the liquid

---

## 2 Fully miscible liquids

- Gas – Dalton's law p = x1p1o + x2p2o
- y – gas
- x – liquid

- 20.10.2026

- KFC/KFCH - X - phase

- 40

<!-- Source: UPOL Physical Chemistry lecture notes (own diagram) -->
![](img/05_phase_equilibria/s40_img18.webp)

---

## Partially miscible


- 20.10.2026

- KFC/KFCH - VII - spectroscopy

- 41

![](img/05_phase_equilibria/binary_solid_liquid_diagrams.png)

---


- AT THE BOARD · GROUP WORK

- 13 min work + 7 min presentations

- Four groups, four tasks working with phase diagrams and data. The diagrams stay on the board — when presenting, point things out on them rather than just reading off the result.



- S1 — ΔHvap from vapor pressure

- Vapor pressure of water: 2.34 kPa at 20 °C, 19.93 kPa at 60 °C. Calculate ΔHvap and compare it with the tabulated value of 40.7 kJ/mol. Explain the difference.



- S2 — The lever rule

- A benzene/toluene mixture with an overall x(benzene) = 0.40. At a given temperature, liquid x = 0.30 and vapor y = 0.60 coexist. What is the ratio n(l)/n(g)? How many theoretical distillation stages do you need to reach 99% benzene?



- S3 — Azeotrope

- Ethanol/water forms an azeotrope at 95.6 wt% ethanol at 78.2 °C. Draw the T–x–y diagram, mark the azeotrope, and explain why distillation won't give you absolute ethanol. Propose two solutions.



- S4 — The phase rule in practice

- For five systems, determine C, P, F: (a) pure water, liquid; (b) ice + water; (c) ice + water + vapor; (d) saturated NaCl solution + NaCl crystals + vapor; (e) air (N₂ + O₂ + Ar), gas.

<!--
SOLUTIONS AND NOTES FOR THE INSTRUCTOR

S1 — ΔHvap from vapor pressure
  ΔH = R ln(p₂/p₁)/(1/T₁ − 1/T₂) = 8.314·2.142/4.095·10⁻⁴ = 43.5 kJ/mol. The tabulated value holds at 100 °C; ΔHvap decreases with temperature and is zero at the critical point. So what you found is an average over the 20–60 °C interval.

S2 — The lever rule
  n(l)/n(g) = (0.60 − 0.40)/(0.40 − 0.30) = 2. Distillation stages: each step increases the enrichment according to the relative volatility α ≈ 2.4; going from 0.4 to 0.99 needs ≈ 5–6 stages (the Fenske equation). That's why columns are used, not simple distillation.

S3 — Azeotrope
  At the azeotrope, y = x, so distillation doesn't change the composition — the curves touch. Solutions: (a) azeotropic distillation with a third component (benzene, cyclohexane), (b) 3 Å molecular sieves, (c) distillation at a different pressure (the azeotrope's position shifts with p), (d) membrane pervaporation.

S4 — The phase rule in practice
  (a) 1, 1, 2. (b) 1, 2, 1. (c) 1, 3, 0. (d) 2, 3, 1 — that's why for a saturated solution you can choose only the temperature; the pressure is then fixed. (e) 3, 1, 4. Careful with (d): NaCl and H₂O are two components; the ions aren't counted separately, since they're tied together by electroneutrality.

Organization: 4 groups of 3–5 students, each gets a card with its own task. Circulate and ask “why”, don't correct right away. Presenting: 90–120 s per group, the person who didn't write speaks.
-->

---


- AT THE BOARD · GROUP WORK - Solutions

- 13 min work + 7 min presentations

- Four groups, four tasks working with phase diagrams and data. The diagrams stay on the board — when presenting, point things out on them rather than just reading off the result. (2/2)



- S1 — ΔHvap from vapor pressure

- ΔH = R ln(p₂/p₁)/(1/T₁ − 1/T₂) = 8.314·2.142/4.095·10⁻⁴ = 43.5 kJ/mol. The tabulated value holds at 100 °C; ΔHvap decreases with temperature and is zero at the critical point. So what you found is an average over the 20–60 °C interval.



- S2 — The lever rule

- n(l)/n(g) = (0.60 − 0.40)/(0.40 − 0.30) = 2. Distillation stages: each step increases the enrichment according to the relative volatility α ≈ 2.4; going from 0.4 to 0.99 needs ≈ 5–6 stages (the Fenske equation). That's why columns are used, not simple distillation.



- S3 — Azeotrope

- At the azeotrope, y = x, so distillation doesn't change the composition — the curves touch. Solutions: (a) azeotropic distillation with a third component (benzene, cyclohexane), (b) 3 Å molecular sieves, (c) distillation at a different pressure (the azeotrope's position shifts with p), (d) membrane pervaporation.

<!--
Continuation of the group tasks — the full solutions and organizational notes are in the speaker notes on the first slide of this activity.
-->

---



- S4 — The phase rule in practice

- pure water, liquid – C 1, P 1, F 2
- ice + water – C 1, P 2, F 1
- ice + water + vapor – C 1 , P 3, F 0
- saturated NaCl solution + NaCl crystals + vapor – C 2, P 3, F 1 — that's why for a saturated solution you can choose only the temperature; the pressure is then fixed
- NaCl and H₂O are two components; the ions aren't counted separately, since they're tied together by electroneutrality.
- air (N₂ + O₂ + Ar), gas – C 3, P 1, F 4

---


- EXIT TICKET

- 10 min

- Write it on a card, hand it in on your way out. No name.



- 1

- Write down the condition for phase equilibrium as a symbol, and in one sentence in words.



- 2

- How many degrees of freedom does a saturated sugar solution with crystals and vapor have? Show the calculation.



- 3

- What snagged you most today?

<!--
Go through the cards the same day — the third question is diagnostic, not a courtesy. Whatever comes up twice belongs at the start of next class as a two-minute fix.

ASSIGNMENT FOR NEXT TIME
For next time: FCHX-06 slides 5–7 (Raoult's law and deviations) and 14 (osmotic pressure). Bring an answer: why is salt added to the water for cooking pasta, and what does it do to the boiling point?
-->
