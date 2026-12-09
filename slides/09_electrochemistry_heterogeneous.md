---
marp: true
theme: upol-16x9
lang: en
paginate: true
math: katex
---

<!-- _class: lead -->

# Overview of Physical Chemistry KFC/FCHX 9. Heterogeneous Electrochemistry

Karel Berka

---

## Syllabus

- 1. States of matter Gaseous state – equation of state of an ideal gas, mixtures of ideal gases, real gases and their equation-of-state behavior, the critical state and liquefaction of gases. Solid state – crystal structure, X-ray structural analysis, crystal lattice defects, phase transitions. Liquid state – equation-of-state behavior of liquids, vapor pressure above a liquid, surface tension, viscosity. 2. Kinetic theory of the ideal gas Pressure of a gas. Equipartition principle. The Maxwell–Boltzmann distribution law. Intermolecular collisions. 3. Equilibrium thermodynamics – the first law The first law of thermodynamics. Volume (pV) work. Reversible and irreversible processes. Heat capacities. Enthalpy. Adiabatic processes. Thermochemistry. Calorimetry. 4. Equilibrium thermodynamics – the second and third laws The second law of thermodynamics. Heat engines. Entropy and its statistical interpretation. Thermodynamic equilibrium. The Helmholtz and Gibbs energies. Maxwell relations. Dependence of the Gibbs energy on pressure and temperature. Dependence of entropy on temperature. The third law of thermodynamics. Entropy values according to the third law of thermodynamics. 5. Phase equilibria Homogeneous and heterogeneous systems and their characterization. Chemical potential. The phase rule. Phase diagrams of one-component systems. Phase transitions. The Clapeyron and Clausius–Clapeyron equations. 6. Solutions and multicomponent systems Raoult's law and its consequences. Osmotic pressure. Solubility of solids. Phase diagrams of two-component systems. Three-component systems. Partition (distribution) equilibrium. Equilibria at phase interfaces – adsorption. 7. Chemical equilibrium The condition for chemical equilibrium. The equilibrium constant and its dependence on p and T. The reaction isotherm. Chemical equilibrium in non-ideal systems. Activity. 8. Equilibrium electrochemistry of the bulk phase Faraday's laws of electrolysis. Electrolytic dissociation. Conductivity of electrolyte solutions. Activity and the activity coefficient of electrolyte solutions. Ionic strength. Debye–Hückel theory. Weak electrolytes and their dissociation. Theories of acids and bases. Autoprotolysis. pH. Hydrolysis of salts. Buffers. Sparingly soluble electrolytes. 9. Electrochemistry of equilibrium heterogeneous systems Electrochemical potential. Galvanic cells. The Nernst equation. Standard electrode potentials. Classification and examples of the individual groups of reversible electrodes. Ion-selective electrodes. Electrode kinetics. 10. Chemical kinetics Basic concepts. Rate equations of first- and second-order reactions. Determining the order of a reaction. Simultaneous reactions. Chain reactions. The effect of temperature on reaction rate. Collision theory. Activated-complex (transition-state) theory. Molecular dynamics. Homogeneous, heterogeneous, and enzymatic catalysis. 11. Chemistry of colloidal systems Classification and description of colloidal systems. The most important properties of colloidal solutions. Phase and molecular colloids. Emulsions. Aerosols.

---


- LESSON MAP

- 90 min · flipped classroom

- 9. Heterogeneous Electrochemistry — Galvanic Cells, the Nernst Equation, Electrodes, Electrokinetics


- 0–5

- Entry ticket

- ABCD 0 — the Nernst equation under a tenfold dilution.


- 5–14

- Anchor

- Slides 6–7: the cell, half-cells, the sign convention. The most common snag is writing the cell diagram, not the equation.


- 14–22

- Integration bridge

- New slide: ΔrG = −RT ln K = −zFE. One quantity, three instruments. Cross-references to lectures 4 and 7.


- 22–34

- Peer instruction I

- ABCD 1 (the Daniell cell, anode and E°) and ABCD 2 (the pH electrode, mV per pH unit).


- 34–39

- Break



- 39–59

- At the board

- Four groups: the Nernst equation for a cell, the neuron's membrane potential, cathodic protection, isoelectric focusing.


- 59–72

- Electrokinetics

- Slides 14–17: the double layer, the zeta potential, electrophoresis, IEF. Connects to S4.


- 72–82

- Peer instruction II + predict–verify

- ABCD 3 (SDS-PAGE) and the lemon battery.


- 82–90

- Exit ticket

- Two questions + the assignment on kinetics.

- 33 slides in the show (15 original + 18 interactive). 4 original slides are hidden — they remain in the file, but the presentation skips them.

<!--
Lesson map. Leave it projected during the warm-up — students then know when voting happens and when it's time for the board.

This deck has only 19 slides, so it has the most room for activities of any lecture in the course. Use it — this is also the lecture where you can best show that the whole subject collapses into one equation.

CUTS — what's hidden and why (numbers refer to slides in the ORIGINAL lecture)
  2 — Syllabus and organization — repeats across all eleven decks; covering it once (lecture 1) is enough
  4 — Covered in another lecture, would just repeat here (Faraday's laws are covered in lecture 8, slides 5-6)
  9 — Duplicate within the same deck within the same deck — identical to 8 (the Nernst equation)
  19 — Duplicate within the same deck within the same deck — “Next time”; the same is on the inserted exit-ticket slide

After cuts, lecture 9 has only 15 original slides, so it's the most spacious lecture in the course — nine interactive slides fit in on top. That's why it carries the integration bridge (ΔrG = −RT ln K = −zFE) and the longest board-group activity. If material overruns elsewhere, this is the lecture with room to absorb it.

Hidden slides aren't deleted: during the live show you can jump to one with a right-click → Go to Slide, or make them visible again in Slide Sorter view (Hide Slide).

This slide and the other inserted interactive slides in this lecture were prepared with the assistance of artificial intelligence (Claude, Anthropic); the original lecture slides are unchanged.
-->

---


- ENTRY TICKET

- 4 min

- We dilute a Cu²⁺ solution from 1.0 M to 0.010 M. By how much does the potential of the copper electrode change (25 °C)?



- A

- −59 mV



- B

- −30 mV



- C

- −118 mV



- D

- +59 mV

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: A) −59 mV

ANSWER DIAGNOSIS
A (correct) — Correct. ΔE = (0.0592/2)·log(0.010) = 0.0296·(−2) = −0.0592 V.
B — Forgot that log(0.010) = −2. Got 0.0296·(−1) instead.
C — Forgot to divide by z = 2. This would hold for a one-electron transfer, e.g. Ag⁺/Ag.
D — Correct magnitude, wrong sign. Diluting reduces the oxidized form, so the potential drops.

TAKEAWAY: 59.2 mV per decade is for z = 1, so 29.6 mV for z = 2. This number turns up everywhere in electrochemistry — the pH electrode, ISEs, the Nernst slope.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- We dilute a Cu²⁺ solution from 1.0 M to 0.010 M. By how much does the potential of the copper electrode change (25 °C)?



- A

- −59 mV
- CORRECT. ΔE = (0.0592/2)·log(0.010) = 0.0296·(−2) = −0.0592 V.



- B

- −30 mV
- WRONG. Forgot that log(0.010) = −2. Got 0.0296·(−1) instead.



- C

- −118 mV
- WRONG. Forgot to divide by z = 2. This would hold for a one-electron transfer, e.g. Ag⁺/Ag.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: A) −59 mV
-->

---


- ANSWER EXPLANATIONS

- 2/2

- We dilute a Cu²⁺ solution from 1.0 M to 0.010 M. By how much does the potential of the copper electrode change (25 °C)?



- D

- +59 mV
- WRONG. Correct magnitude, wrong sign. Diluting reduces the oxidized form, so the potential drops.


- TAKEAWAY
- 59.2 mV per decade is for z = 1, so 29.6 mV for z = 2. This number turns up everywhere in electrochemistry — the pH electrode, ISEs, the Nernst slope.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

## Review Electrochemistry

- examines the behavior of electrically charged ions
- Charge transferred – Faraday's laws
- Conductivity
- Ionic behavior -> activity
- pH – acids and bases
  - Hydrolysis of salts
  - Buffers
  - Sparingly soluble salts

- U = R I

---

![](img/09_electrochemistry_heterogeneous/s08_galvanic_cell.png)

- It = Q charge passed
- zF - charge to convert 1 mol of ions
- z – number of electrons to convert 1 ion
- F - Faraday's constant (charge of 1 mol of electrons)
- F = 96484.56 C/mol


- Faraday's laws

- Galvanic cell

![](img/09_electrochemistry_heterogeneous/s08_electrolytic_cell.png)

- cathode x anode cations x anions

- Faraday and electrochemistry nomenclature

- Electrolyzer

---

## Electrochemistry of heterogeneous systems

---

- Electrochemical potential  =  + zF

- ~

- Galvanic cell

- Daniell cell

<!-- Source: Wikimedia Commons (CC/PD) -->
![](img/09_electrochemistry_heterogeneous/s10_img05.webp)

- half-cell reactions
- $\mathrm{Zn^0} \rightleftharpoons \mathrm{Zn^{2+}} + 2e^-$
- $\mathrm{Cu^{2+}} + 2e^- \rightleftharpoons \mathrm{Cu^0}$
- cell reaction
- $\mathrm{Zn^0} + \mathrm{Cu^{2+}} \rightleftharpoons \mathrm{Zn^{2+}} + \mathrm{Cu^0}$
- The cell reaction is written so that
- positive charge flows in the cell diagram from left to right
- or e- in the external circuit from left to right
- So: left electrode = oxidation
- right electrode = reduction

- Cell diagram
- ZnZnSO4CuSO4Cu

---

![](img/09_electrochemistry_heterogeneous/s11_cell_potential_profile.png)

- Equilibrium cell voltage E

- Equilibrium cell voltage ΔE  E = Eright – Eleft at equilibrium, which is the condition I = 0 A
- the cell performs electrical work in the external circuit Wel = UIt = zFE
- thanks to the chemical work corresponding to the progress of the cell reaction Wchem = - ΔG
- thus - ΔG = zFE
- - ΔG > 0 the cell performs work = galvanic cell and E > 0
- - ΔG < 0 the cell consumes work = electrolyzer and E < 0
- because ΔG = ΔH –TΔS
- Entropy ΔS = -( ΔG/ T)p = zF (E/T)p
- Enthalpy ΔH = ΔG + TΔS = -zFE + zFT (E/T)p


---


- INTEGRATION BRIDGE

- Integration Bridge: One Quantity, Three Instruments

- All three equations describe the same thing — how willing a reaction is to run. They only differ in what they use to measure it.


- ΔrG = ΔrH − TΔS
- calorimeter + heat capacities
- → hours 3 and 4


- ΔrG° = −RT ln K
- analytical determination of the equilibrium composition
- → hour 7


- ΔrG° = −zFE°
- voltmeter, voltage measurement at I = 0
- → today

- Question for the class: what voltage would a cell need for K to be exactly 1?

<!--
COMMENTARY
It follows that you can calculate the equilibrium constant from a cell's voltage, and the voltage from K. For the Daniell cell: E° = 1.10 V, z = 2 → ln K = zFE°/RT = 2·96485·1.10/2478 = 85.6 → K = 10³⁷. So zinc in a solution of copper salts displaces essentially all of the copper — and you found that out with a voltmeter, not an analysis.

QUESTION FOR THE CLASS
Question for the class: what voltage would a cell need for K to be exactly 1?

Leave this slide projected longer and ask students where they've seen each relation before. The goal isn't to lecture, but to let them piece it together.
-->

---

- The Nernst equation

- E(Mez+/Me) = Eo(Mez+/Me) + (RT/zF).ln aMez+

- Generalized by Peters(on)  the Nernst–Peters equation

- E(ox/red) = Eo(ox/red) + (RT/zF).ln aox/ared


- The equation can be derived from the reaction isotherm for the reaction $a\mathrm{A} + b\mathrm{B} \rightleftharpoons c\mathrm{C} + d\mathrm{D}$
- ΔG = ΔGo + RTln(aCcaDd)/(aAaaBb)] and at the same time ΔG = - zFE
- E = Eo – RT/(zF)ln(aCcaDd)/(aAaaBb)]
- IUPAC  electrode reaction written in the direction of reduction
- $\mathrm{Cu^{2+}} + 2e^- \rightleftharpoons \mathrm{Cu}$ E = Eo - RT/(2F)ln(aCu/aCu2+)

---

- The Nernst equation

- E(Mez+/Me) = Eo(Mez+/Me) + (RT/zF).ln aMez+

- Generalized by Peters(on)  the Nernst–Peters equation

- E(ox/red) = Eo(ox/red) + (RT/zF).ln aox/ared


- The equation can be derived from the reaction isotherm for the reaction $a\mathrm{A} + b\mathrm{B} \rightleftharpoons c\mathrm{C} + d\mathrm{D}$
- ΔG = ΔGo + RTln(aCcaDd)/(aAaaBb)] and at the same time ΔG = - zFE
- E = Eo – RT/(zF)ln(aCcaDd)/(aAaaBb)]
- IUPAC  electrode reaction written in the direction of reduction
- $\mathrm{Cu^{2+}} + 2e^- \rightleftharpoons \mathrm{Cu}$ E = Eo - RT/(2F)ln(aCu/aCu2+)

- Reversible electrodes

- First kind (metal) E=Eo+(RT/zF).ln(aMe )

- Second kind E=Eo-(RT/zF).ln(aA )

- z+

- z-

- Redox E=Eo+(RT/zF).ln(aox/ared)

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- The Daniell cell Zn|Zn²⁺||Cu²⁺|Cu. E°(Cu²⁺/Cu) = +0.34 V, E°(Zn²⁺/Zn) = −0.76 V. Which electrode is the anode, and what is E°(cell)?



- A

- Zn is the anode, E° = 1.10 V



- B

- Cu is the anode, E° = 1.10 V



- C

- Zn is the anode, E° = −0.42 V



- D

- Zn is the anode, E° = 0.42 V

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: A) Zn is the anode, E° = 1.10 V

ANSWER DIAGNOSIS
A (correct) — Correct. Anode = oxidation = the more negative standard potential. E° = E(cathode) − E(anode) = 0.34 − (−0.76) = 1.10 V.
B — Swaps the anode and the cathode. Memory aid: in a galvanic cell the anode is the negative terminal (electrons leave it into the circuit).
C — Adds the potentials with the wrong sign — gets a difference instead of a sum of absolute values.
D — Added 0.34 and −0.76 instead of subtracting. The single most common arithmetic mistake in all of electrochemistry.

TAKEAWAY: Always write both half-reactions as reductions first, then subtract the left-hand potential from the right-hand one. The sign of the result then tells you whether the cell runs the way it's written.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- The Daniell cell Zn|Zn²⁺||Cu²⁺|Cu. E°(Cu²⁺/Cu) = +0.34 V, E°(Zn²⁺/Zn) = −0.76 V. Which electrode is the anode, and what is E°(cell)?



- A

- Zn is the anode, E° = 1.10 V
- CORRECT. Anode = oxidation = the more negative standard potential. E° = E(cathode) − E(anode) = 0.34 − (−0.76) = 1.10 V.



- B

- Cu is the anode, E° = 1.10 V
- WRONG. Swaps the anode and the cathode. Memory aid: in a galvanic cell the anode is the negative terminal (electrons leave it into the circuit).



- C

- Zn is the anode, E° = −0.42 V
- WRONG. Adds the potentials with the wrong sign — gets a difference instead of a sum of absolute values.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: A) Zn is the anode, E° = 1.10 V
-->

---


- ANSWER EXPLANATIONS

- 2/2

- The Daniell cell Zn|Zn²⁺||Cu²⁺|Cu. E°(Cu²⁺/Cu) = +0.34 V, E°(Zn²⁺/Zn) = −0.76 V. Which electrode is the anode, and what is E°(cell)?



- D

- Zn is the anode, E° = 0.42 V
- WRONG. Added 0.34 and −0.76 instead of subtracting. The single most common arithmetic mistake in all of electrochemistry.


- TAKEAWAY
- Always write both half-reactions as reductions first, then subtract the left-hand potential from the right-hand one. The sign of the result then tells you whether the cell runs the way it's written.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

- Reversible electrodes – electrodes of the first kind

- Definition: An element in the zero oxidation state, with its ions present in solution.
- Metal cation electrodes:
- e.g. the silver electrode $\mathrm{Ag}|\mathrm{Ag^+(aq)}$ $\quad \mathrm{Ag^+} + e^- \rightleftharpoons \mathrm{Ag^0}$

- E(Ag+/Ag) = Eo(Ag+/Ag) + (RT/F).ln aAg+

- Gas cation electrode – the hydrogen electrode
- $\mathrm{Pt}|\mathrm{H_2(p)}|\mathrm{H_3O^+(aq)}$ $\quad 2\mathrm{H_3O^+} + 2e^- \rightleftharpoons \mathrm{H_2} + 2\mathrm{H_2O}$

- E(H3O+/H2) = Eo(H3O+/H2) + (RT/2F).ln (a2H3O+/aH2)
- Eo(H3O+/H2) = 0 (by convention – the primary reference and indicator
- electrode for pH)
- aH2 = pH2


![](img/09_electrochemistry_heterogeneous/s18_hydrogen_electrode.png)

---

- Reversible electrodes – electrodes of the second kind

- Definition: An electrode of the second kind consists of a metal Me coated with a thin layer of a sparingly soluble compound of that metal MeX with the whole assembly immersed in a solution containing the anion of that sparingly soluble compound X-.
- Me | MeX | X-(ax-) E(MeX/Me) = Eo(MeX/Me) – (RT/zF).ln ax-

- The silver chloride electrode (the most common reference electrode):

- Ag | AgCl | KCl(aCl-)

- AgCl + e- → Ag + Cl-

- E(AgCl/Ag) = Eo(Ag+/Ag) + (RT/F).ln aAg+

- KS,AgCl = aAg+.aCl- => aAg+ = KS,AgCl/aCl-

- E(AgCl/Ag) = Eo(Ag+/Ag) + (RT/F).ln KS,AgCl - (RT/F).ln aCl-

- Eo(AgCl/Ag) = Eo(Ag+/Ag) + (RT/F).ln KS,AgCl

- where

- E(AgCl/Ag) = Eo(AgCl/Ag) - (RT/F).ln aCl-


![](img/09_electrochemistry_heterogeneous/s19_agcl_electrode.png)

---

- Reversible electrodes – redox electrodes

- The Nernst–Peters equation

- E(ox/red) = Eo(ox/red) + (RT/zF).ln aox/ared

- Definition: A redox electrode consists of an inert metal (e.g. Pt) immersed in a solution containing both the oxidized and reduced forms of an electroactive ion MeOx and MeRed.

- Pt | MeOx, MeRed

- MeOx + ze- → MeRed

- redox pair Fe3+/Fe2+:

- E(Fe3+/Fe2+) = Eo(Fe3+/Fe2+) + (RT/F).ln (aFe3+/aFe2+)

- Redox titration

- nIRedII + nIIOxI ↔ nIOxII + nIIRedI

- E = Eo(MeOxI/MeRedI) – (RT/nIF).ln (aOxI/aRedI) = Eo(MeOxII/MeRedII) – (RT/nIIF).ln (aOxII/aRedII)

- Eekv = (nI EoI + nII EoII)/( nI + nII)

- the system p-benzoquinone - p-dihydroxybenzene (quinone - hydroquinone)

- Ech = Eoch + (RT/2F)ln(a2H3O+ + K1 aH3O+ + K1K2)

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- A glass pH electrode at 25 °C. What voltage signal corresponds to a change of one pH unit?



- A

- 25.7 mV



- B

- 59.2 mV



- C

- 96.5 mV



- D

- 1000 mV

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) 59.2 mV

ANSWER DIAGNOSIS
A — That's RT/F, the slope with a natural logarithm. For the decadic one you need to multiply by 2.303.
B (correct) — Correct. 2.303·RT/F = 59.2 mV at 25 °C (and 61.5 mV at 37 °C). That's why pH meters are calibrated at the measurement temperature.
C — The Faraday constant in unrelated units — the classic move of reaching for the biggest known number.
D — A blind guess. A pH meter operates in the tens of mV, not volts.

TAKEAWAY: The same slope holds for any ISE with a singly charged ion. For a doubly charged one (Ca²⁺) it's half that, 29.6 mV — which is also why calcium electrodes are less precise.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- A glass pH electrode at 25 °C. What voltage signal corresponds to a change of one pH unit?



- A

- 25.7 mV
- WRONG. That's RT/F, the slope with a natural logarithm. For the decadic one you need to multiply by 2.303.



- B

- 59.2 mV
- CORRECT. 2.303·RT/F = 59.2 mV at 25 °C (and 61.5 mV at 37 °C). That's why pH meters are calibrated at the measurement temperature.



- C

- 96.5 mV
- WRONG. The Faraday constant in unrelated units — the classic move of reaching for the biggest known number.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) 59.2 mV
-->

---


- ANSWER EXPLANATIONS

- 2/2

- A glass pH electrode at 25 °C. What voltage signal corresponds to a change of one pH unit?



- D

- 1000 mV
- WRONG. A blind guess. A pH meter operates in the tens of mV, not volts.


- TAKEAWAY
- The same slope holds for any ISE with a singly charged ion. For a doubly charged one (Ca²⁺) it's half that, 29.6 mV — which is also why calcium electrodes are less precise.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

![](img/09_electrochemistry_heterogeneous/s24_glass_ph_electrode.png)

- Liquid-junction potentials – ISE electrodes

- Diffusion potential

- Because ions have different mobilities, an excess builds up on one side of the phase boundary, adding a potential difference – the diffusion potential – that affects measurement accuracy. This is easily removed with a so-called salt bridge – a U-tube of concentrated electrolyte solution whose cation and anion have similar mobilities.

- The Donnan (membrane) potential

- This potential arises at a phase boundary that is permeable only
- to certain ions in the solutions in contact.

- ΔφD = (φ2 – φ1) = (RT/zF)ln(ai,1/ai,2)

- Eskl = const. + (RT/F).ln aH3O+

- ISE electrodes – the glass electrode

![](img/09_electrochemistry_heterogeneous/s24_salt_bridge_cell.png)

---


- AT THE BOARD · GROUP WORK

- 14 min work + 6 min presenting

- Four groups. S1 and S2 apply the Nernst equation in two different worlds (lab and neuron), S3 and S4 apply it further. Each group leaves an equation, a number, and one sentence of interpretation on the board.



- S1 — A cell under non-standard conditions

- Calculate E and ΔrG for Zn|Zn²⁺(0.10 M)||Cu²⁺(0.0010 M)|Cu at 25 °C. Will the cell run as written?



- S2 — A neuron's membrane potential

- [K⁺]inside = 140 mM, [K⁺]outside = 5 mM, T = 37 °C. Calculate the equilibrium potential for K⁺. The neuron's resting potential is −70 mV. Explain the difference.



- S3 — Cathodic protection

- A steel pipeline (Fe²⁺/Fe: −0.44 V) needs protection from corrosion. Choose a sacrificial anode from Zn (−0.76), Cu (+0.34), Mg (−2.37) and Sn (−0.14). Justify it, and explain why magnesium isn't always used.



- S4 — Isoelectric focusing

- In a gel with a pH gradient of 3–10, we focus three proteins: pepsin (pI 1.0), albumin (pI 4.7), lysozyme (pI 11.0). Where do they end up, and how do they behave? Sketch the gel.

- Set up the groups beforehand. Each group writes its working on the board, not just the result — the final oral exam asks specifically about the working.

<!--
SOLUTIONS AND NOTES FOR THE INSTRUCTOR

S1 — A cell under non-standard conditions
  E = E° + (0.0592/2)·log([Cu²⁺]/[Zn²⁺]) = 1.10 + 0.0296·log(0.010) = 1.10 − 0.059 = 1.041 V. ΔrG = −zFE = −2·96485·1.041 = −201 kJ/mol. Yes, it will run — and notice how little the voltage changed across a hundredfold concentration difference. That's the logarithm.

S2 — A neuron's membrane potential
  E(K) = (RT/F)·ln([K]out/[K]in) = 0.0267·ln(5/140) = −89 mV. The resting potential is only −70 mV because the membrane is also permeable to Na⁺ (E(Na) ≈ +60 mV), so the result is a weighted average over the permeabilities (the Goldman equation). Opening the Na⁺ channels shifts the potential toward +60 mV — that's the action potential.

S3 — Cathodic protection
  Zn or Mg — it must have a more negative E° than Fe so that it oxidizes instead of the iron. Cu and Sn would actually speed up the corrosion of the iron (a galvanic cell with Fe as the anode). Mg has the largest driving force, but is consumed fastest and, in a well-conducting electrolyte, wastes itself needlessly; Zn is the compromise. That's why galvanized sheet stays protected even when scratched.

S4 — Isoelectric focusing
  Albumin focuses at pH 4.7 (the point where it has zero net charge and stops moving). Pepsin (pI 1.0) is negatively charged across the whole gradient → migrates all the way to the anode and never stops in the gel. Lysozyme (pI 11.0) is positively charged across the whole gradient → reaches the cathode. Lesson: the gradient must contain the pI, or focusing doesn't work — which is why different ampholyte ranges are used.

Organization: 4 groups of 3–5 students, each gets a card with its own task. Circulate and ask “why”, don't correct right away. Presenting: 90–120 s per group, the person who didn't write speaks.
-->

---

- Electrochemistry of heterogeneous systems

- The electric double layer

<!-- Source: Wikimedia Commons (PD) -->
![](img/09_electrochemistry_heterogeneous/s26_img20.webp)

<!-- Source: Wikimedia Commons (PD) -->
![](img/09_electrochemistry_heterogeneous/s26_img21.webp)

-  = the zeta (electrokinetic) potential – responsible for electrokinetic phenomena (electrophoresis)

---

## Electrokinetic phenomena

- Electrophoresis – linear motion through a viscous medium
- Isoelectric focusing

---

## Electrophoresis

- Linear motion in a viscous medium
  - Acceleration in the electric field = drag of the medium
  - Gel (SDS-PAGE, native),
  - capillary (CE)
  - υ = C.E.ζ.εr.ε0/η
    - υ is the linear velocity of the particle,
    - C is a parameter depending on particle shape and the thickness of the electric double layer
    - E is the electric field strength
    - ζ is the electrokinetic potential
    - εr is the relative permittivity of the liquid
    - ε0 is the permittivity of vacuum
    - η is the viscosity of the medium

<!-- Source: Wikimedia Commons (CC/PD) -->
![](img/09_electrochemistry_heterogeneous/s28_img22.webp)

<!-- Source: Wikimedia Commons (CC/PD) -->
![](img/09_electrochemistry_heterogeneous/s28_img23.png)

---

## Isoelectric focusing

- Variable pH
  - substances focus to the point where they are electrically neutral
  - isoelectric point
- Isoelectric point

$$\mathrm{p}I = \frac{\mathrm{p}K_1 + \mathrm{p}K_2}{2}$$

![](img/09_electrochemistry_heterogeneous/s29_isoelectric_focusing.png)

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- SDS-PAGE separates proteins by molecular weight. Why, when electrophoresis is driven by charge?



- A

- SDS neutralizes the protein's charge, so charge plays no role



- B

- SDS binds to the protein in proportion to its mass, so the charge-to-mass ratio is the same for every protein



- C

- The gel separates proteins mechanically; the electric field just supplies the energy



- D

- Proteins all have a similar pI, so the charge is the same

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) SDS binds to the protein in proportion to its mass, so the charge-to-mass ratio is the same for every protein

ANSWER DIAGNOSIS
A — SDS doesn't neutralize the charge — quite the opposite, it adds a strongly negative one. If it neutralized it, the protein wouldn't move at all.
B (correct) — Correct. SDS binds at roughly 1.4 g per 1 g of protein, so the driving force per unit mass is constant. The remaining difference in speed then comes only from the gel's sieving effect.
C — The gel's sieving effect is necessary but not sufficient. Without equalizing the charge, separation by mass wouldn't work — see native electrophoresis.
D — Proteins' pI values range from about 4 to 11. That's exactly why IEF, not PAGE, is used to separate by charge.

TAKEAWAY: The method works because two variables (charge and size) are artificially tied together into one. Native PAGE doesn't use this trick and separates by both at once — which is why mass can't be read off from it.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- SDS-PAGE separates proteins by molecular weight. Why, when electrophoresis is driven by charge?



- A

- SDS neutralizes the protein's charge, so charge plays no role
- WRONG. SDS doesn't neutralize the charge — quite the opposite, it adds a strongly negative one. If it neutralized it, the protein wouldn't move at all.



- B

- SDS binds to the protein in proportion to its mass, so the charge-to-mass ratio is the same for every protein
- CORRECT. SDS binds at roughly 1.4 g per 1 g of protein, so the driving force per unit mass is constant. The remaining difference in speed then comes only from the gel's sieving effect.



- C

- The gel separates proteins mechanically; the electric field just supplies the energy
- WRONG. The gel's sieving effect is necessary but not sufficient. Without equalizing the charge, separation by mass wouldn't work — see native electrophoresis.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) SDS binds to the protein in proportion to its mass, so the charge-to-mass ratio is the same for every protein
-->

---


- ANSWER EXPLANATIONS

- 2/2

- SDS-PAGE separates proteins by molecular weight. Why, when electrophoresis is driven by charge?



- D

- Proteins all have a similar pI, so the charge is the same
- WRONG. Proteins' pI values range from about 4 to 11. That's exactly why IEF, not PAGE, is used to separate by charge.


- TAKEAWAY
- The method works because two variables (charge and size) are artificially tied together into one. Native PAGE doesn't use this trick and separates by both at once — which is why mass can't be read off from it.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

## Electrostatic precipitator

- 1907 Frederick Gardner Cottrell
  - patent on a device for charging particles and then collecting them through electrostatic attraction - electrostatic precipitator.
- E.g. capturing fly ash in an electric field

<!-- Source: Wikimedia Commons (CC/PD) -->
![](img/09_electrochemistry_heterogeneous/s33_img26.webp)

<!-- Source: Wikimedia Commons (CC/PD) -->
![](img/09_electrochemistry_heterogeneous/s33_img27.png)


---


- PREDICT → VERIFY

- vote BEFORE calculating

- A zinc and a copper strip in a lemon. Thermodynamics promises 1.10 V. What do you read on a voltmeter, and what under a load (an LED)?



- A

- 1.10 V both open-circuit and under load



- B

- ≈ 0.9 V open-circuit, but it drops to tenths of a volt under load



- C

- 1.10 V open-circuit, 1.10 V under load, just a small current



- D

- Nothing — lemon juice doesn't conduct


- VERIFICATION
- Open-circuit is governed by the Nernst equation plus overpotential and mixed potentials (the acid also reacts with the Zn on its own). Under load, an ohmic drop across the electrolyte's internal resistance and activation overpotential at the electrodes are added on top.

<!--
CORRECT: B) ≈ 0.9 V open-circuit, but it drops to tenths of a volt under load

SOLUTION AND COMMENTARY
Open-circuit is usually 0.85–0.95 V (the ion activities aren't 1, and hydrogen evolution also runs on the Zn). Under load it falls to 0.3–0.5 V: the lemon's internal resistance is hundreds of ohms and the current is a few mA. The gap between the equilibrium voltage and the voltage under load is exactly what's called overpotential in applied electrochemistry — and it's why a phone battery has so many cells and such low internal resistance. Thermodynamics sets the ceiling, kinetics decides how much of it you actually get.

Procedure: vote first, without calculating (30 s), write the vote tally on the board. Then work it out together and go back to the tally — the strongest moment of the class is when most students saw they were wrong, and know exactly why.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- A zinc and a copper strip in a lemon. Thermodynamics promises 1.10 V. What do you read on a voltmeter, and what under a load (an LED)?



- A

- 1.10 V both open-circuit and under load
- WRONG. Thermodynamics gives only a ceiling (1.10 V in the standard state). A real cell does not reach it even at open circuit, and under load it falls further.



- B

- ≈ 0.9 V open-circuit, but it drops to tenths of a volt under load
- CORRECT. Open circuit ≈ 0.85–0.95 V (activities ≠ 1, hydrogen evolution also runs on Zn); under load only a few tenths of a volt (ohmic drop and overpotential).



- C

- 1.10 V open-circuit, 1.10 V under load, just a small current
- WRONG. The voltage under load never equals the open-circuit voltage: current flows through the lemon's internal resistance (hundreds of Ω) and voltage is lost across it.



- D

- Nothing — lemon juice doesn't conduct
- WRONG. Lemon juice is an electrolyte; citric acid and its ions conduct current. You measure a voltage right away; it is only the current under load that is weak.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) ≈ 0.9 V open-circuit, but it drops to tenths of a volt under load
-->

---

## Next time

- Chemical kinetics

---


- EXIT TICKET

- 10 min

- Write it on a card, hand it in on your way out. No name.



- 1

- Write, in one equation, how ΔrG, K and E are related.



- 2

- How many mV correspond to a tenfold change in activity for z = 1 and for z = 3?



- 3

- What dragged the most today?


- FOR NEXT TIME
- For next time: FCHX-10 slides 4, 13–18 (reaction rate, reaction orders) and 7–9 (transition-state theory, Arrhenius). Bring an answer: by what factor does a reaction with EA = 50 kJ/mol speed up when heated from 25 to 35 °C?

<!--
Go through the cards the same day — the third question is diagnostic, not a courtesy. Whatever comes up twice belongs at the start of next class as a two-minute fix.

ASSIGNMENT FOR NEXT TIME
For next time: FCHX-10 slides 4, 13–18 (reaction rate, reaction orders) and 7–9 (transition-state theory, Arrhenius). Bring an answer: by what factor does a reaction with EA = 50 kJ/mol speed up when heated from 25 to 35 °C?
-->
