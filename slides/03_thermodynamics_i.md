---
marp: true
theme: upol-16x9
lang: en
paginate: true
math: katex
---

<!-- _class: lead -->

# Overview of Physical Chemistry KFC/FCHX 3. Thermodynamics

Karel Berka

---

## Syllabus

- 1. States of matter Gaseous state – equation of state of an ideal gas, mixtures of ideal gases, real gases and their equation-of-state behavior, the critical state and liquefaction of gases. Solid state – crystal structure, X-ray structural analysis, crystal lattice defects, phase transitions. Liquid state – equation-of-state behavior of liquids, vapor pressure above a liquid, surface tension, viscosity. 2. Kinetic theory of the ideal gas Pressure of a gas. Equipartition principle. The Maxwell–Boltzmann distribution law. Intermolecular collisions. 3. Equilibrium thermodynamics – the first law The first law of thermodynamics. Volume (pV) work. Reversible and irreversible processes. Heat capacities. Enthalpy. Adiabatic processes. Thermochemistry. Calorimetry. 4. Equilibrium thermodynamics – the second and third laws The second law of thermodynamics. Heat engines. Entropy and its statistical interpretation. Thermodynamic equilibrium. The Helmholtz and Gibbs energies. Maxwell relations. Dependence of the Gibbs energy on pressure and temperature. Dependence of entropy on temperature. The third law of thermodynamics. Entropy values according to the third law of thermodynamics. 5. Phase equilibria Homogeneous and heterogeneous systems and their characterization. Chemical potential. The phase rule. Phase diagrams of one-component systems. Phase transitions. The Clapeyron and Clausius–Clapeyron equations. 6. Solutions and multicomponent systems Raoult's law and its consequences. Osmotic pressure. Solubility of solids. Phase diagrams of two-component systems. Three-component systems. Partition (distribution) equilibrium. Equilibria at phase interfaces – adsorption. 7. Chemical equilibrium The condition for chemical equilibrium. The equilibrium constant and its dependence on p and T. The reaction isotherm. Chemical equilibrium in non-ideal systems. Activity. 8. Equilibrium electrochemistry of the bulk phase Faraday's laws of electrolysis. Electrolytic dissociation. Conductivity of electrolyte solutions. Activity and the activity coefficient of electrolyte solutions. Ionic strength. Debye–Hückel theory. Weak electrolytes and their dissociation. Theories of acids and bases. Autoprotolysis. pH. Hydrolysis of salts. Buffers. Sparingly soluble electrolytes. 9. Electrochemistry of equilibrium heterogeneous systems Electrochemical potential. Galvanic cells. The Nernst equation. Standard electrode potentials. Classification and examples of the individual groups of reversible electrodes. Ion-selective electrodes. Electrode kinetics. 10. Chemical kinetics Basic concepts. Rate equations of first- and second-order reactions. Determining the order of a reaction. Simultaneous reactions. Chain reactions. The effect of temperature on reaction rate. Collision theory. Activated-complex (transition-state) theory. Molecular dynamics. Homogeneous, heterogeneous, and enzymatic catalysis. 11. Chemistry of colloidal systems Classification and description of colloidal systems. The most important properties of colloidal solutions. Phase and molecular colloids. Emulsions. Aerosols.

---


- LESSON MAP

- 90 min · flipped classroom

- 3. Thermodynamics I — the Zeroth and First Laws, Thermochemistry


- 0–5

- Entry ticket

- ABCD 0 — what a bomb calorimeter measures.


- 5–16

- Anchor

- Slides 15–19, 21: U, Q, W, volume work, why H. Just sharpening things up after the ticket.


- 16–31

- Peer instruction I

- ABCD 1 (work during expansion into a vacuum) and ABCD 2 (combining Hess cycles).


- 31–51

- At the board

- Four groups: Hess cycle, Kirchhoff, calorimeter calibration, flame temperature.


- 51–56

- Break



- 56–72

- Heat capacities and calorimetry

- Slides 22, 24–25, 27–28, 31–34: thermochemistry, equipartition, Kirchhoff, DSC. Quick and applied.


- 72–82

- Predict–verify

- Cold pack and hot pack. Vote on the sign, then break it down into three steps.


- 82–90

- Exit ticket

- Two questions + the assignment on entropy and statistical thermodynamics.

- 34 slides in the show (27 original + 7 interactive). 11 original slides are hidden — they remain in the file, but the presentation skips them.

<!--
Lesson map. Leave it projected during the warm-up — students then know when voting happens and when it's time for the board.

CUTS — what's hidden and why (numbers refer to slides in the ORIGINAL lecture)
  2 — Syllabus and organization — repeats across all eleven decks; covering it once (lecture 1) is enough
  4 — Duplicate within the same deck — slide 6 (“what thermodynamics can and can't explain”) says the same thing, better
  7 — Duplicate within the same deck — the axioms are already covered in slide 8 with the laws
  11, 12 — Detail or specialized method — self-study, no time in class — the Celsius scale and its calibration points; thermodynamic temperature stays on 13
  26 — Derivation — belongs in pre-class prep, only the result is needed in class — standard states are in the pre-class reading among the key relations
  29, 30 — Beyond the scope of the final oral exam (SZZ) — the temperature dependence of Cp, Einstein's and Debye's theories
  35 — Detail or specialized method — self-study, no time in class — isothermal titration calorimetry; DSC stays on 34
  37 — Duplicate within the same deck — an empty “Summary” slide before the actual summary on 38
  20 — Duplicate within the same deck — heat as a path-dependent quantity; the same point is already on slide 17 next to work

Hidden slides aren't deleted: during the live show you can jump to one with a right-click → Go to Slide, or make them visible again in Slide Sorter view (Hide Slide).

This slide and the other inserted interactive slides in this lecture were prepared with the assistance of artificial intelligence (Claude, Anthropic); the original lecture slides are unchanged.
-->

---


- ENTRY TICKET

- 4 min

- A reaction in a bomb calorimeter (constant volume) releases 100 kJ. Which quantity did we just measure?



- A

- ΔH



- B

- ΔU



- C

- ΔG



- D

- ΔS

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) ΔU

ANSWER DIAGNOSIS
A — The most common mix-up. ΔH = Qp holds at constant pressure; the bomb holds volume constant.
B (correct) — Correct. At V = const, W(vol) = 0, so ΔU = QV. Getting ΔH needs a correction of Δn(g)RT.
C — A calorimeter doesn't measure ΔG. It contains an entropy term that heat alone can't give us.
D — ΔS can be obtained from calorimetry only by integrating Cp/T over temperature, not from a single heat measurement.

TAKEAWAY: First ask which quantity is held constant. That decides which heat equals a state-function change.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.
-->

---


- ANSWER EXPLANATIONS

- A reaction in a bomb calorimeter (constant volume) releases 100 kJ. Which quantity did we measure?



- A

- ΔH
- WRONG. The most common mix-up. ΔH = Qp holds at constant pressure; the bomb holds volume constant.



- B

- ΔU
- CORRECT. At V = const, W(vol) = 0, so ΔU = QV. Getting ΔH needs a correction of Δn(g)RT.



- C

- ΔG
- WRONG. A calorimeter doesn't measure ΔG. It contains an entropy term that heat alone can't give us.


- TAKEAWAY
- First ask which quantity is held constant. That decides which heat equals a state-function change.

- D

- ΔS
- WRONG. ΔS can be obtained from calorimetry only by integrating Cp/T over temperature, not from a single heat measurement.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) ΔU
-->

---

## Thermodynamics

- The heat signature of chemical processes

---

## Thermodynamics

- „therme“ – heat, and „dunamis“ – force
- describes how systems respond to changes in their surroundings
  - heat engines
  - phase transitions
  - chemical reactions

![](img/03_thermodynamics_i/s07_heat_engine_work.png)

- 7

![](img/03_thermodynamics_i/s07_exothermic_reaction.png)

![](img/03_thermodynamics_i/s07_boiling_heat_transfer.png)

---

## Arnold Sommerfeld's motto

- Thermodynamics is a funny subject.
- The first time you go through it, you don't understand it at all.
- The second time you go through it, you think you understand it, except for one or two small points.
- The third time you go through it, you know you don't understand it, but by that time you are so used to it, it doesn't bother you any more.

- 8

<!-- Source: PD -->
![](img/03_thermodynamics_i/s08_img06.webp)

---

## What thermodynamics can and can't explain

- What it explains
- the energetics of chemical reactions
- the direction of a reaction
- the composition of the reaction mixture at equilibrium
- What it doesn't explain
- why a reaction proceeds
- by what mechanism it proceeds
- the rate of a reaction

- 9

![](img/03_thermodynamics_i/s09_thermo_vs_kinetics.png)

---

## Axioms of thermodynamics

- Existence of thermodynamic equilibrium
  - Under unchanging external conditions, a system reaches equilibrium
- Additivity of internal energy
  - The internal energy of a system is the sum of the internal energies of its macroscopic parts — intensive and extensive quantities.
- The zeroth law of thermodynamics
  - The state of a system depends on a single internal parameter, its internal energy
  - Instead of internal energy (an extensive quantity), we can use temperature (an intensive quantity)
  - Associativity of temperature
  - i.e., if T1=T2 and T2=T3, then T1=T3

---

## Laws of thermodynamics

- 0th law of TD (temperature)
- Associativity of temperature – T1 = T2  T2 = T3 => T1 = T3
- 1st law of TD (conservation of energy)
- The decrease in the internal energy of a closed system equals the amount of energy released to the surroundings as heat and/or as work done by the system on its surroundings
- ΔU = q + w
- 2nd law of TD (entropy)
- the total entropy of an isolated system increases with time until it reaches its maximum value
- 3rd law of TD (absolute zero, 0 K)
- it is impossible to reach absolute zero by any finite number of processes

- 11

---

## The 0th law of thermodynamics

- Temperature

---

## Temperature – definition

- The 0th law of thermodynamics
- Associativity of temperature
- if T1 = T2  T2 = T3 => T1 = T3
- A statistical quantity depending on ensembles of particles
  - E.g., the Sun
    - interior — fusion ~ 15×106 K
    - surface (from its light) ~ 5 780 K
    - corona (spectroscopically) ~ 106 K
      - (thirteen-times ionized Fe)

---

## Celsius temperature

- unit [t] = 1°C
- 0 °C
  - is the temperature of the equilibrium state of chemically pure water and ice at standard pressure, 101325 Pa
- 100 °C
  - is the temperature of the equilibrium state of chemically pure water and its saturated vapor at standard pressure.

<!-- Source: PD -->
![](img/03_thermodynamics_i/s14_img09.webp)

- A. Celsius ( 1701 – 1744 )

---

## The Celsius scale

- Flame
- Heating mantle
- Ice
- Ice + NaCl
- Ice + CaCl2
- Dry ice (CO2)
- Dry ice + acetone
- Liquid nitrogen
- Liquid helium

![](img/03_thermodynamics_i/s15_freezing_mixture.png)

![](img/03_thermodynamics_i/s15_cryogenic_temperatures.png)

- ~1000 ˚C
- ~200 ˚C
- 0 ˚C
- -20 ˚C
- -55 ˚C
- -79 ˚C
- -86 ˚C
- -196 ˚C
- -269 ˚C

---

## Thermodynamic temperature

- unit [T] = 1 K (Kelvin)
- 273.16 K – the temperature of the equilibrium state of ice, water and saturated vapor – the triple point
- 1 K = 1°C
- a monotonic function of internal energy, an intensive quantity
- Only for systems in equilibrium
- Kinetic interpretation of temperature

![](img/03_thermodynamics_i/s16_celsius_kelvin_scale.png)

- Celsius Kelvin

<!-- Source: PD -->
![](img/03_thermodynamics_i/s16_img14.webp)

- William Thomson, lord Kelvin of Largs (1824-1907)

---

## The 1st law of thermodynamics

- Internal energy

---

## Definition of the first law of thermodynamics

- If any process occurs in an isolated system, the total energy of the system is constant.
- If a process in a closed system exchanges energy with its surroundings, then the change in the system's energy equals, up to sign, the change in the surroundings' energy.
- It is impossible to build a perpetuum mobile of the first kind — a machine that does work with no energy supplied from its surroundings.
- ΔU = Q + W
- work W and heat Q are not state functions
- Convention
- W, Q > 0 – the system received work or heat
- W, Q < 0 – the system did work, released heat

- 18

---

## Internal energy

- Internal energy of the system U (a state function)
- U = ΣEk + Ep
- for the particles contained in the system, not for the motion of the system as a whole

![](img/03_thermodynamics_i/s19_internal_energy_components.png)

- 19

---

  - heat (Q) – due to a temperature difference between the system and the surroundings
  - disordered motion
  - work (W) – due to a force acting between the system and the surroundings
  - ordered motion
- sign convention:
  - + energy supplied to the system (energy passes from the surroundings into the system)
  - energy removed (transfer of energy from the system into the surroundings)
- examples:
  - W > 0 work supplied to the system, Q > 0 endothermic process
  - W < 0 the system does work, Q < 0 exothermic process
  - Q = 0 adiabatic process (the system exchanges no heat with the surroundings)

- Exchange of energy

<!--
podle typu interakce mezi systemem a okolim = prace objemova, elektricka, povrchova ,,,
-->

---

## Work

- mechanical

- surface

![](img/03_thermodynamics_i/s21_surface_tension_work.png)

![](img/03_thermodynamics_i/s21_bubble_surface_work.png)

![](img/03_thermodynamics_i/s21_mechanical_flow_work.png)

- volume

- wetting
- capillarity
- delayed boiling

- Condensed → gas phase transition
- Volume change in the gas phase
- Reaction in the gas phase

- electrical

![](img/03_thermodynamics_i/s21_electrical_work.png)

- Atkins 2.1

- σ – surface tension dS – change in surface area

- F – force ds – change in distance

- p – pressure dV – change in volume

- U – voltage dQ – change in charge, I – current


- Electrochem.

---

## Calculating volume work

![](img/03_thermodynamics_i/s22_piston_volume_work.png)

- 22

![](img/03_thermodynamics_i/s22_volume_work_paths.png)

- the magnitude of work depends both on the initial and final state, and on the path connecting both states

![](img/03_thermodynamics_i/s22_reversible_vs_irreversible_work.png)

---

## Heat

- Transfer of energy that does NOT occur via
  - Work
  - Transfer of matter
- It occurs only when there is a temperature difference between the system and the surroundings
- just like W, it depends too on the path connecting the initial and final state

![](img/03_thermodynamics_i/s23_img27.png)

![](img/03_thermodynamics_i/s23_refrigerator_cycle.png)

<!-- Source: Wikimedia Commons (CC BY-SA) -->
![](img/03_thermodynamics_i/s23_img29.webp)

- Heat pump

- Heat engine

- 23

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- An ideal gas expands from 1 dm³ to 10 dm³ into a vacuum (pex = 0), thermally isolated. What holds?



- A

- W < 0, the system does work



- B

- W = 0, because pex = 0



- C

- W = −nRT ln(10/1)



- D

- Q = 0, and therefore W = 0 too, and ΔU = 0

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) W = 0, because pex = 0

ANSWER DIAGNOSIS
A — “It expands, so it does work.” But work is done against something. Against a vacuum, there's nothing to push against.
B (correct) — Correct. W = −∫pex dV = 0. At the same time Q = 0, so ΔU = 0, and for an ideal gas ΔT = 0 too.
C — Reached for the formula for a reversible isothermal expansion. That only holds for a path where pex = the system's own pressure.
D — The conclusion happens to be right, but the reasoning isn't: Q = 0 doesn't imply W = 0. That would mean an adiabatic process could never do work.

TAKEAWAY: Work depends on the external pressure, not on the system's own pressure. That's why W isn't a state function.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.
-->

---


- ANSWER EXPLANATIONS

- 1/2

- An ideal gas expands from 1 dm³ to 10 dm³ into a vacuum (pex = 0), thermally isolated. What holds?



- A

- W < 0, the system does work
- WRONG. “It expands, so it does work.” But work is done against something. Against a vacuum, there's nothing to push against.



- B

- W = 0, because pex = 0
- CORRECT. W = −∫pex dV = 0. At the same time Q = 0, so ΔU = 0, and for an ideal gas ΔT = 0 too.



- C

- W = −nRT ln(10)
- WRONG. Reached for the formula for a reversible isothermal expansion. That only holds for a path where pex = the system's own pressure.



- D

- Q = 0, and therefore W = 0 too, and ΔU = 0
- WRONG. The conclusion happens to be right, but the reasoning isn't: Q = 0 doesn't imply W = 0. That would mean an adiabatic process could never do work.


- TAKEAWAY
- Work depends on the external pressure, not on the system's pressure. That's why W isn't a state function.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) W = 0, because pex = 0
-->

---

## Enthalpy

- state function H = U + pV
- Why do we introduce it?
- At V = const , dWvol = – pex dV = 0 ⇒ dU = dQ
- At p = const , however dW ≠ 0, and U is not determined by heat alone => dQ is not a state function
- Differential of enthalpy
- At p = const , dH = dU + dpV + pdV
- = dQ + dW +dpV + pdV
- = dQ - pdV + Vdp + pdV
- dH = dQ
- Heat is, at constant pressure, introduced as a state function via enthalpy

- 26

---

## Standard reaction enthalpy ΔrHØm

  - the reaction heat of a chemical reaction, that takes place at a given constant. temperature and at standard pressure
  - ~ standard reaction heat ~ isobaric reaction heat ~ reaction heat ~ thermal signature of the reaction
  - Isobaric process DH=Q
  - reactants and products are in their standard states
  - for a given reaction it is a function of only temperature
  - DrHØm < 0: exothermic - heat is released
  - DrHØm > 0: endothermic - heat is consumed

- 27

$$2\,\mathrm{A} + 3\,\mathrm{B} \longrightarrow 4\,\mathrm{C} \qquad \left(\Delta_r H_m^\circ(1000\ \mathrm{K}) = -200\ \mathrm{kJ\,mol^{-1}}\right)$$

$$\mathrm{A} + 2\,\mathrm{B} \longrightarrow 4\,\mathrm{C} + \mathrm{D} \qquad \left(\Delta_r H_m^\circ(750\ \mathrm{K}) = 300\ \mathrm{kJ\,mol^{-1}}\right)$$

<!--
superscript °
standard states
10 mol of substance, remove 500 kJ – if the heat weren't removed, temperature would rise
-->

---

## Thermochemistry

- Heat effects in chemical reactions and processes

---

## Thermochemistry

- Heat effects in chemical reactions and processes
- Laplace
- ΔHr = - ΔHr
- Hess
- ΔrH = ΣΔrHsteps

- 29

---

## Heat of formation and combustion

- of formation
- ΔHsl (ΔHf)
- of combustion
- ΔHsp (ΔHc)
- ΔrH = ΔHsl,prod - ΔHsl,reac = - ΔHsp,prod - (- ΔHsp,reac)

![](img/03_thermodynamics_i/s30_hess_law_cycle.png)

- 30

---

## Standard states

- Standard pressure pө=105 Pa
- Standard temperature – not defined, but T = 298.15 K or T = 273.15 K is commonly used
- Standard state of a substance
  - The thermodynamically most stable form (allotrope) of an element (e.g., graphite for carbon)
    - gas – a gas at std. pressure and behaving ideally
    - liquid/solid – at std. pressure
    - solution – unit molality/molar concentration and behaving as at infinite dilution

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- You know the combustion enthalpies ΔcH(C, graphite) and ΔcH(CO). How do you get ΔrH for C + ½ O₂ → CO from them?



- A

- ΔcH(C) + ΔcH(CO)



- B

- ΔcH(C) − ΔcH(CO)



- C

- ΔcH(CO) − ΔcH(C)



- D

- −ΔcH(C) − ΔcH(CO)

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) ΔcH(C) − ΔcH(CO)

ANSWER DIAGNOSIS
A — Adds two paths that run in the same direction. One of them has to be reversed (Laplace).
B (correct) — Correct. C → CO₂ minus CO → CO₂ gives C → CO. The cycle closes through CO₂.
C — Sign flipped — you'd get ΔrH for CO → C + ½ O₂ instead.
D — Reverses both paths. Sign-consistent, but describes a different reaction.

TAKEAWAY: Draw the cycle with a shared end state (here, CO₂). The signs then follow from the direction of the arrows, not from memory.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.
-->

---


- ANSWER EXPLANATIONS

- 1/2

- You know the combustion enthalpies ΔcH(C, graphite) and ΔcH(CO). How do you get ΔrH for C + ½ O₂ → CO?



- A

- ΔcH(C) + ΔcH(CO)
- WRONG. Adds two paths that run in the same direction. One of them has to be reversed (Laplace).



- B

- ΔcH(C) − ΔcH(CO)
- CORRECT. C → CO₂ minus CO → CO₂ gives C → CO. The cycle closes through CO₂.



- C

- ΔcH(CO) − ΔcH(C)
- WRONG. Sign flipped — you'd get ΔrH for CO → C + ½ O₂ instead.



- D

- −ΔcH(C) − ΔcH(CO)
- WRONG. Reverses both paths. Sign-consistent, but describes a different reaction.


- TAKEAWAY
- Draw the cycle with a shared end state (here, CO₂). The signs then follow from the direction of the arrows, not from memory.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) ΔcH(C) − ΔcH(CO)
-->

---

---


- AT THE BOARD · GROUP WORK

- 13 min work + 7 min presentations

- Four groups, four thermochemistry problems — each draws its own cycle or graph, not just the result.



- S1 — Hess cycle

- Calculate ΔrH for the combustion of methane. ΔfH: CH₄ −74.6; CO₂ −393.5; H₂O(l) −285.8 kJ mol⁻¹. Draw the cycle.



- S2 — Kirchhoff's law

- N₂ + 3 H₂ → 2 NH₃: ΔrH°(298) = −92.2 kJ mol⁻¹, ΔCp ≈ −45 J K⁻¹ mol⁻¹. What is ΔrH at 700 K? What does that mean for the Haber–Bosch process?



- S3 — Calibrating a calorimeter

- 1.00 g of benzoic acid (ΔcH = −26.4 kJ g⁻¹) raised the bomb's temperature by 2.10 K. Then 0.50 g of an unknown sample gave ΔT = 1.20 K. What is the ΔcH of the sample?



- S4 — Adiabatic flame temperature

- Estimate methane's adiabatic flame temperature in air. ΔrH = −802 kJ mol⁻¹ (steam), Cp ≈ 40 J K⁻¹ mol⁻¹ per gas; 1 mol CH₄ gives 1 CO₂ + 2 H₂O plus 7.5 mol N₂. Where is the assumption weakest?

- Set up the groups beforehand. Each group writes its working on the board, not just the result — the final oral exam asks specifically about the working.

<!--
SOLUTIONS AND NOTES FOR THE INSTRUCTOR

S1 — Hess cycle
  ΔrH = [−393.5 + 2(−285.8)] − (−74.6) = −890.5 kJ mol⁻¹. If steam forms instead (−241.8), you only get −802.3 — the 88 kJ difference is the heat of condensation. That's the origin of the difference between the higher and lower heating value.

S2 — Kirchhoff's law
  ΔrH(700) ≈ −92.2 − 0.045·402 = −110 kJ mol⁻¹ — more exothermic. The reaction heats itself up, so the reactor has to be cooled. At the same time, though, the higher T pushes the equilibrium back (we'll return to this in lecture 7).

S3 — Calibrating a calorimeter
  C(calorimeter) = 26.4/2.10 = 12.57 kJ K⁻¹. Q = 12.57·1.20 = 15.09 kJ for 0.50 g → ΔcH = −30.2 kJ g⁻¹. Note: comparing this with tabulated values needs the molar mass.

S4 — Adiabatic flame temperature
  Σ Cp ≈ (1 + 2 + 7.5)·40 = 420 J K⁻¹ → ΔT ≈ 802000/420 ≈ 1900 K → T ≈ 2200 K. In reality ≈ 2220 K (without preheating). Weakest assumption: Cp increases with temperature, and above 2000 K the gases dissociate, which drags the temperature back down.

Organization: 4 groups of 3–5 students, each gets a card with its own task. Circulate and ask “why”, don't correct right away. Presenting: 90–120 s per group, the person who didn't write speaks.
-->

---

## Heat capacity

- c - an extensive quantity; intensive versions:
  - specific heat capacity csp [JK-1kg-1]
  - molar heat capacity cm [JK-1mol-1].
- Q a c depend on how the process is carried out:
- For an ideal gas:

$$C = \frac{\mathrm{d}Q}{\mathrm{d}T}\ [\mathrm{J\,K^{-1}}]$$

$$C_V = \left(\frac{\partial Q}{\partial T}\right)_V = \left(\frac{\partial U}{\partial T}\right)_V \qquad C_p = \left(\frac{\partial Q}{\partial T}\right)_p = \left(\frac{\partial H}{\partial T}\right)_p$$

$$R = c_{p,m} - c_{V,m}$$

- 36

- Mayer's equation

---

## Heat capacity – the equipartition theorem


- Molar internal energy

| Monatomic gas | Diatomic molecule | Polyatomic molecule |
| --- | --- | --- |
|  |  |  |


---

## Dependence of heat capacity on temperature

| Monatomic | Cv [J/mol·K] |
| --- | --- |
| He | 12.5 |
| Ne | 12.5 |
| Ar | 12.5 |
| Kr | 12.5 |
| Xe | 12.5 |

![](img/03_thermodynamics_i/s38_img37.png)

| Diatomic | Cv [J/mol·K] |
| --- | --- |
| H2 | 20.18 |
| CO | 20.2 |
| N2 | 20.8 |
| Cl2 | 24.1 |
| Br2(g) | 28.2 |

![](img/03_thermodynamics_i/s38_heat_capacity_diatomic.png)

|  | Cv [J/mol·K] |
| --- | --- |
| Air | 20.76 |
| Ar | 12.47 |
| Carbon dioxide | 28.46 |
| Steam (100 ˚C) | 28.03 |
| Water (25 ˚C) | 74.53 |
| Nitrogen | 20.8 |
| Neon | 12.47 |
| Oxygen | 21.0 |

- Except where noted, values are given at 298 K (25 ˚C)

- Theoretical curve according to the equipartition principle

---

## Heat capacity – solid phase

- High temperatures
  - equipartition theorem
  - CV --> 3R
- Low temperatures
  - Einstein's theory
  - Debye's theory

---

## Kirchhoff's law

- Dependence of the heat of reaction on a change in temperature ΔrH — up to now has been at T = const (298 K)

$$\Delta_r H^\circ(T_2) = \Delta_r H^\circ(T_1) + \int_{T_1}^{T_2} \Delta c_p\,\mathrm{d}T$$

- where $\Delta c_p$ is the difference in molar heat capacities of products and reactants:

$$\Delta c_p = \sum_{\text{prod}} (c_p)_{\text{prod}} - \sum_{\text{react}} (c_p)_{\text{react}}$$

- 40

---

## Adiabatic flame temperature

- Maximum temperature during combustion
  - Adiabatic = no heat losses
  - The reaction heats the products
  - X + O2  XOy
  - Cp = ΔrH / ΔT
  - ΔT = ΔrH / ΣCp, prod

![](img/03_thermodynamics_i/s41_bunsen_flames.png)

- 1 – 700 °C
- 2 – 1000 °C
- 3 – 1200 °C
- 4 – 1400 °C

| Fuel | O2 source | Tad [°C] |
| --- | --- | --- |
| C2H2 | O2 | 3480 |
| C2H2 | Air | 2500 |
| C2H6 | Air | 1955 |
| H2 | Air | 2210 |
| CH4 | Air | 1950 |
| C3H8 | Air | 1980 |
| C4H10 | Air | 1970 |
| wood | Air | 1980 |

- 41

---

## Calorimetry

![](img/03_thermodynamics_i/s42_calorimeter_schematic.png)

![](img/03_thermodynamics_i/s42_bomb_calorimeter.png)

![](img/03_thermodynamics_i/s42_adiabatic_calorimeter.png)

- 42

- the experimental branch of thermochemistry, concerned with determining reaction heats
- calorimeter: a vessel with the system under study, the measured heat shows up as a change in some measurable quantity accompanying the process (e.g. T, V)
- isothermal calorimeters – const. T (because reaction heats are dependent on T)
- isobaric calorimeters – we monitor temperature changes accompanying physical and chemical processes occurring at constant. pressure
- adiabatic calorimeter – minimal exchange of heat between the reaction vessel and its surroundings
- adiabatic combustion calorimeter – the change in T accompanying the combustion of a known amount of substance with a supply of oxygen
- differential scanning calorimeter

$$Q = m c_m (T_2 - T_1)$$

$$m_1 c_{m,1}(T - T_1) = m_2 c_{m,2}(T_2 - T)$$

$$m c_m (T_2 - T_1) = U I t$$

---

## Differential scanning calorimetry (DSC)

- constant rate of heating for two vessels
- one is a reference, the other contains the sample
- we measure the difference in heat flow to each vessel
- plotted against temperature

![](img/03_thermodynamics_i/s43_dsc_schematic.png)

![](img/03_thermodynamics_i/s43_img46.png)

![](img/03_thermodynamics_i/s43_dsc_excess_cp.png)

$$\Delta H = \int_{T_1}^{T_2} C_{p,\mathrm{ex}}\,\mathrm{d}T$$

- thermogram
- the recording from a DSC calorimeter

- 43

- glass transition

- melting

- crystallization

---

## Isothermal titration calorimetry (ITC)

- Titration of a given aliquot of ligand
- Measured against a reference cell to cancel ΔT
- Strength of the ligand–protein binding (K, ΔH, ΔS, ΔG)

- 44

![](img/03_thermodynamics_i/s44_itc_overview.png)

![](img/03_thermodynamics_i/s44_itc_instrument_schematic.png)

---

## Dissolution enthalpy ΔsolnH (ΔdilH)

  - The change in enthalpy associated with dissolving a solute in a solvent
- Step 1: Separate solut-solut [ENDOTHERMIC]
- Step 2: Separate solvent-solvent [ENDOTHERMIC]
- Step 3: Combine solvent-solut [EXOTHERMIC]

![](img/03_thermodynamics_i/s45_dissolution_enthalpy.png)

- Exothermic (releases heat)

| At 298 K, into water | ΔsolnH [kJ/mol] |
| --- | --- |
| Potassium hypochlorite | +41.38 |
| Ammonium nitrate | +25.69 |
| Sodium chloride | +3.87 |
| Acetic acid | -1.51 |
| Ammonia | -30.50 |
| Sodium hydroxide | -44.51 |
| Potassium hydroxide | -57.61 |
| Cesium hydroxide | -71.55 |
| Hydrochloric acid | -74.84 |

---


- PREDICT → VERIFY

- vote BEFORE calculating

- A cold pack contains NH₄NO₃, a hot pack CaCl₂. What are the signs of their dissolution enthalpies?



- A

- NH₄NO₃ ΔH > 0; CaCl₂ ΔH < 0



- B

- NH₄NO₃ ΔH < 0; CaCl₂ ΔH > 0



- C

- Both ΔH > 0, the difference is in entropy



- D

- Both ΔH < 0, the difference is in the rate of dissolving


- VERIFICATION
- Break it into three steps: (1) break up the lattice (endo), (2) break up water's hydrogen bonds (endo), (3) hydrate the ions (exo).

<!--
CORRECT: A) NH₄NO₃ ΔH > 0; CaCl₂ ΔH < 0

SOLUTION AND COMMENTARY
NH₄NO₃: +25.7 kJ mol⁻¹ — a large lattice energy, weak hydration of singly-charged ions. CaCl₂: −81.3 kJ mol⁻¹ — Ca²⁺ hydrates very strongly. The lesson: the sign of ΔH says nothing about spontaneity (both dissolve spontaneously); for that we need entropy — next time.

Procedure: vote first, without calculating (30 s), write the vote tally on the board. Then work it out together and go back to the tally — the strongest moment of the class is when most students saw they were wrong, and know exactly why.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- A cold pack contains NH₄NO₃, a hot pack CaCl₂. What are the signs of their dissolution enthalpies?



- A

- NH₄NO₃ ΔH > 0; CaCl₂ ΔH < 0
- CORRECT. For NH₄NO₃, breaking the lattice costs more energy than hydration returns (+25.7 kJ mol⁻¹); for CaCl₂ the hydration of Ca²⁺ wins (−81.3 kJ mol⁻¹).



- B

- NH₄NO₃ ΔH < 0; CaCl₂ ΔH > 0
- WRONG. Reversed. The cold pack cools precisely because dissolving draws heat from the surroundings, i.e. ΔH > 0 for NH₄NO₃.



- C

- Both ΔH > 0, the difference is in entropy
- WRONG. Entropy decides spontaneity, not the sign of the heat. The hot pack warms up when it dissolves, so ΔH(CaCl₂) must be negative.



- D

- Both ΔH < 0, the difference is in the rate of dissolving
- WRONG. Dissolution rate is kinetics and has nothing to do with the sign of ΔH. With ΔH < 0 the cold pack would warm up instead.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: A) NH₄NO₃ ΔH > 0; CaCl₂ ΔH < 0
-->

---

## Summary

---

## Summary

- 0th law of TD temperature
- 1st law of TD conservation of energy, internal energy, enthalpy, thermochemistry

- 49

---


- EXIT TICKET

- 10 min

- Write it on a card, hand it in on your way out. No name.



- 1

- In one sentence: why doesn't ΔrH depend on the path, while Q does?



- 2

- Write down one situation where ΔU is the right quantity to use, and one where it's ΔH.



- 3

- What snagged you most today?


- FOR NEXT TIME
- For next time: FCHX-04 slides 4–7 and 23–24 (the second law, entropy, the significance of the Gibbs energy) plus 33, 34 and 37–42 (statistical thermodynamics) — we'll cover that as new material, so go through it at least once. Bring an answer: how can a spontaneous process be accompanied by a decrease in the system's entropy?

<!--
Go through the cards the same day — the third question is diagnostic, not a courtesy. Whatever comes up twice belongs at the start of next class as a two-minute fix.

ASSIGNMENT FOR NEXT TIME
For next time: FCHX-04 slides 4–7 and 23–24 (the second law, entropy, the significance of the Gibbs energy) plus 33, 34 and 37–42 (statistical thermodynamics) — we'll cover that as new material, so go through it at least once. Bring an answer: how can a spontaneous process be accompanied by a decrease in the system's entropy?
-->
