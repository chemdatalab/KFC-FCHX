---
marp: true
theme: upol-16x9
lang: en
paginate: true
math: katex
---

<!-- _class: lead -->

# Overview of Physical Chemistry KFC/FCHX 8. Equilibrium Electrochemistry

Karel Berka

---

## Syllabus

- 1. States of matter Gaseous state – equation of state of an ideal gas, mixtures of ideal gases, real gases and their equation-of-state behavior, the critical state and liquefaction of gases. Solid state – crystal structure, X-ray structural analysis, crystal lattice defects, phase transitions. Liquid state – equation-of-state behavior of liquids, vapor pressure above a liquid, surface tension, viscosity. 2. Kinetic theory of the ideal gas Pressure of a gas. Equipartition principle. The Maxwell–Boltzmann distribution law. Intermolecular collisions. 3. Equilibrium thermodynamics – the first law The first law of thermodynamics. Volume (pV) work. Reversible and irreversible processes. Heat capacities. Enthalpy. Adiabatic processes. Thermochemistry. Calorimetry. 4. Equilibrium thermodynamics – the second and third laws The second law of thermodynamics. Heat engines. Entropy and its statistical interpretation. Thermodynamic equilibrium. The Helmholtz and Gibbs energies. Maxwell relations. Dependence of the Gibbs energy on pressure and temperature. Dependence of entropy on temperature. The third law of thermodynamics. Entropy values according to the third law of thermodynamics. 5. Phase equilibria Homogeneous and heterogeneous systems and their characterization. Chemical potential. The phase rule. Phase diagrams of one-component systems. Phase transitions. The Clapeyron and Clausius–Clapeyron equations. 6. Solutions and multicomponent systems Raoult's law and its consequences. Osmotic pressure. Solubility of solids. Phase diagrams of two-component systems. Three-component systems. Partition (distribution) equilibrium. Equilibria at phase interfaces – adsorption. 7. Chemical equilibrium The condition for chemical equilibrium. The equilibrium constant and its dependence on p and T. The reaction isotherm. Chemical equilibrium in non-ideal systems. Activity. 8. Equilibrium electrochemistry of the bulk phase Faraday's laws of electrolysis. Electrolytic dissociation. Conductivity of electrolyte solutions. Activity and the activity coefficient of electrolyte solutions. Ionic strength. Debye–Hückel theory. Weak electrolytes and their dissociation. Theories of acids and bases. Autoprotolysis. pH. Hydrolysis of salts. Buffers. Sparingly soluble electrolytes. 9. Electrochemistry of equilibrium heterogeneous systems Electrochemical potential. Galvanic cells. The Nernst equation. Standard electrode potentials. Classification and examples of the individual groups of reversible electrodes. Ion-selective electrodes. Electrode kinetics. 10. Chemical kinetics Basic concepts. Rate equations of first- and second-order reactions. Determining the order of a reaction. Simultaneous reactions. Chain reactions. The effect of temperature on reaction rate. Collision theory. Activated-complex (transition-state) theory. Molecular dynamics. Homogeneous, heterogeneous, and enzymatic catalysis. 11. Chemistry of colloidal systems Classification and description of colloidal systems. The most important properties of colloidal solutions. Phase and molecular colloids. Emulsions. Aerosols.

---


- LESSON MAP

- 90 min · flipped classroom

- 8. Equilibrium Electrochemistry — Conductivity, Dissociation, pH, Buffers, Solubility


- 0–5

- Entry ticket

- ABCD 0 — Faraday's laws, charge for 1 mol of Cu.


- 5–14

- Anchor

- Slides 5–8: Faraday, dissociation. Keep it brief, it's in the pre-class.


- 14–24

- Peer instruction I

- ABCD 1 (κ vs Λ on dilution). This is where it shows who understands normalizing to concentration.


- 24–36

- Conductivity and activity

- Slides 10–11, 13, 17: Kohlrausch, transport numbers, ionic strength. Debye–Hückel only qualitatively.


- 36–41

- Break



- 41–56

- Acids, bases, hydrolysis

- Slides 22, 24–29: protolytic processes, pH, hydrolysis of salts. Watch out: slides 30–31 duplicate 28–29, skip them.


- 56–66

- Peer instruction II

- ABCD 2 (pH of a weak acid) and ABCD 3 (buffer vs. water).


- 66–82

- At the board

- Four groups: designing a buffer, hydrolysis of four salts, the solubility product, Ostwald from data.


- 82–90

- Predict–verify + exit ticket

- A conductivity ranking, then two questions on the card.

- 46 slides in the show (30 original + 16 interactive). 9 original slides are hidden — they remain in the file, but the presentation skips them.

<!--
Lesson map. Leave it projected during the warm-up — students then know when voting happens and when it's time for the board.

Slides 30–31 are duplicates of slides 28–29 (Hydrolysis of salts + summary). Skip them in class; I'm leaving them in the file so the numbering matches the original.

CUTS — what's hidden and why (numbers refer to slides in the ORIGINAL lecture)
  2 — Syllabus and organization — repeats across all eleven decks; covering it once (lecture 1) is enough
  14, 15, 16, 17 — Covered in another lecture, would just repeat here (Debye–Hückel theory and ionic strength are covered in lecture 7, slides 32–34)
  30, 31 — Duplicate within the same deck — identical to 28 and 29 (hydrolysis of salts and its summary)
  37 — Derivation — belongs in pre-class prep, only the result is needed in class — the general expression for solubility from the solubility product; the principle is on slide 36
  39 — Duplicate within the same deck — “Next time”; the same is on the inserted exit-ticket slide

30 slides remain, but ten of them are section dividers (5 s each). That's really 20 content slides, right on budget.

Hidden slides aren't deleted: during the live show you can jump to one with a right-click → Go to Slide, or make them visible again in Slide Sorter view (Hide Slide).

This slide and the other inserted interactive slides in this lecture were prepared with the assistance of artificial intelligence (Claude, Anthropic); the original lecture slides are unchanged.
-->

---


- ENTRY TICKET

- 4 min

- How much electric charge is needed to deposit 1 mole of metallic copper from a Cu²⁺ solution?



- A

- 96,485 C



- B

- 193,000 C



- C

- 48,240 C



- D

- It depends on the concentration of the solution

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) 193,000 C

ANSWER DIAGNOSIS
A — Forgets z = 2. This is the charge for 1 mol of electrons, not for 1 mol of Cu²⁺.
B (correct) — Correct. Q = zF = 2·96,485 = 1.93·10⁵ C. For 1 mol of Ag⁺ it would be half that.
C — Divides instead of multiplying — F/z instead of zF.
D — Faraday's law is independent of concentration. Concentration affects the voltage and rate, not the charge per mole.

TAKEAWAY: Faraday's laws are electron bookkeeping. Always write the half-reaction first and work out z.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- How much electric charge is needed to deposit 1 mole of metallic copper from a Cu²⁺ solution?



- A

- 96,485 C
- WRONG. Forgets z = 2. This is the charge for 1 mol of electrons, not for 1 mol of Cu²⁺.



- B

- 193,000 C
- CORRECT. Q = zF = 2·96,485 = 1.93·10⁵ C. For 1 mol of Ag⁺ it would be half that.



- C

- 48,240 C
- WRONG. Divides instead of multiplying — F/z instead of zF.



- D

- It depends on the concentration of the solution
- WRONG. Faraday's law is independent of concentration. Concentration affects the voltage and rate, not the charge per mole.


- TAKEAWAY
- Faraday's laws are electron bookkeeping. Always write the half-reaction first and work out z.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) 193,000 C
-->

---

## Review of equilibria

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

- 6

<!-- Source: Wikimedia Commons (CC BY-SA) -->
![](img/08_electrochemistry_bulk/s06_img02.webp)

---

## Electrochemistry of homogeneous systems

- Origins of electrochemistry: 1800 Alessandro Volta – the first source of electric current
- 1800 Nicholson, Carlisle – electrolysis of water
- conductors of the first and second kind
- First kind – e- conductor (metal), resistance increases with temperature
- passage of current doesn't change the chemistry → physics
- Second kind – charge carrier heavier than e- (ions)
- resistance decreases with temperature
- passage of current causes chemical changes

<!-- Source: Public Domain (historical engraving, Voltaic pile) -->
![](img/08_electrochemistry_bulk/s07_img03.webp)

- Ohm's law I = U/R
- Resistance of a wire
- resistivity [ρ]=Ω·m (specific resistance)
- conductivity κ=1/ρ [Ω-1·m-1 ≡ S·m-1]
- S = Siemens

---

## Faraday's laws of electrolysis

---

![](img/08_electrochemistry_bulk/s09_galvanic_cell.png)

- It = Q charge passed
- zF - charge to convert 1 mol of ions
- z – number of electrons to convert 1 ion
- F - Faraday's constant (charge of 1 mol of electrons)
- F = 96484.56 C/mol


- Faraday's laws

- Galvanic cell

![](img/08_electrochemistry_bulk/s09_electrolytic_cell.png)

- cathode x anode cations x anions

- Faraday and electrochemistry nomenclature

- Electrolyzer

---

## Electrolytic dissociation


---

## Electrolytic dissociation

- strong electrolytes – dissociate completely
- weak electrolytes – dissociate partially (to equilibrium) – dissociation constant
- Causes of dissociation:
- weakening of electrostatic interaction (Coulomb)
- solvation

<!-- Source: Original lecture schematic -->
![](img/08_electrochemistry_bulk/s11_img07.webp)

| Solvent | Dielectric Constant (20 °C) | Dipole Moment (25 °C) (Debye) |
| --- | --- | --- |
| Hexane | 1.89 | <0.1 |
| Toluene | 2.4 | 0.36 |
| Dichloromethane | 8.9 | 1.14 |
| Acetone | 20.7 | 2.69 |
| Ethanol | 24.3 | 1.69 |
| Methanol | 32.6 | 2.87 |
| Water | 78.5 | 1.87 |

---

## Conductivity of electrolyte solutions


---

## Conductivity of electrolyte solutions

<!-- Source: Original lecture schematic -->
![](img/08_electrochemistry_bulk/s13_img11.webp)

![](img/08_electrochemistry_bulk/s13_conductivity_concentration.png)

- conductivity κ = f (T, c, ion type)
- dependence on T – measured at a defined temperature
- dependence on c – referencing to unit concentration:
- molar conductivity Λ = κ/cM [S.m2.mol-1]
- ion type – limiting molar conductivity Λo ≡ Λ∞ = lim Λ
- c→0

- conductivity κ = 1/ ρ [Ω-1.m-1, S.m-1]
- conductometry – conductivity cell (calibration – cell constant C)
- κxRx = κSRS = C

- Molar conductivity

---

## Ionic molar conductivities

- Kohlrausch's law of independent ionic conduction Λo = ν+λo+ + ν-λo-
- measuring λi :
- ionic mobilities Ui : λi = |zi|.F.Ui
- transport numbers ti : ti = qi/q = νiλi/Λ
- t+=Δna/(Δna+ Δnk) t-=Δnk/(Δna+ Δnk)
- applications of conductivity measurement – titration, water purity,
- dissociation constants, kinetics


![](img/08_electrochemistry_bulk/s14_conductometric_titration.png)

![](img/08_electrochemistry_bulk/s14_moving_boundary_utube.png)

| water | conductivity |
| --- | --- |
| Olomouc tap water | 0.5 mScm-1 |
| Demineralized (KFC) | <1 μScm-1 |
| Deionized KACh | 0.05 μScm-1 |

---


- CLICKERS · PEER INSTRUCTION

- 6 min

- We dilute an NaCl solution to half its concentration. What happens to the conductivity κ and to the molar conductivity Λ?



- A

- Both drop to half



- B

- κ drops to roughly half, Λ increases slightly



- C

- Both increase



- D

- κ stays the same, Λ decreases

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) κ drops to roughly half, Λ increases slightly

ANSWER DIAGNOSIS
A — Forgets that Λ = κ/c is already divided by concentration. If this were true, Λ would be independent of concentration.
B (correct) — Correct. κ is per unit volume (fewer carriers → conducts less), Λ is per mole (ions shield each other less → each conducts better). Kohlrausch: Λ = Λ° − K√c.
C — Conductivity certainly doesn't increase on dilution — otherwise distilled water would conduct best.
D — The roles of the two quantities are swapped.

TAKEAWAY: The difference between “per volume” and “per mole” is the same as between κ and Λ, between density and molar volume, between Q and Cm. Always ask: referenced to what?

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- We dilute NaCl solution to half. What happens to the conductivity κ and to the molar conductivity Λ?



- A

- Both drop to half
- WRONG. Forgets that Λ = κ/c is already divided by concentration. If this were true, Λ would be independent of concentration.



- B

- κ drops to roughly half, Λ increases slightly
- CORRECT. κ is per unit volume (fewer carriers → conducts less), Λ is per mole (ions shield each other less → each conducts better). Kohlrausch: Λ = Λ° − K√c.



- C

- Both increase
- WRONG. Conductivity certainly doesn't increase on dilution — otherwise distilled water would conduct best.



- D

- κ stays the same, Λ decreases
- WRONG. The roles of the two quantities are swapped.


- TAKEAWAY
- The difference between “per volume” and “per mole” is the same as between κ and Λ, between density and molar volume, between Q and Cm. Always ask: referenced to what?

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) κ drops to roughly half, Λ increases slightly
-->

---

## Activity and Activity coefficient of electrolyte solutions


---

## Activity in electrolyte solutions

- non-ideal behavior of electrolyte solutions – electrostatic interactions between ions
- correction for non-ideality: activity = corrected concentration
- ai = γi·ci a± = γ±·c± mean activity
- mean activity coefficient


- 1. Debye, Hűckel (1923)
- 2. McInnes
- 4. two-parameter equation


- ionic strength

<!-- Source: Original lecture plot -->
![](img/08_electrochemistry_bulk/s18_img15.webp)

---

## Debye–Hückel theory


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
![](img/08_electrochemistry_bulk/s20_img16.png)

---

## Debye–Hückel theory

- Lowering of the molar Gibbs energy (chemical potential)
  - Electrostatic stabilization
  - Shielding of charge by counterions
  - Ion field reaches the Debye length

<!-- Source: Wikimedia Commons (CC/PD) -->
![](img/08_electrochemistry_bulk/s21_img17.png)


![](img/08_electrochemistry_bulk/s21_debye_length_shielding.png)

- rD

- Activity coefficient for describing non-ideal behavior

---

## Ionic strength

<!-- Source: Wikimedia Commons (CC/PD) -->
![](img/08_electrochemistry_bulk/s22_img19.webp)

<!-- Source: Wikimedia Commons (CC/PD) -->
![](img/08_electrochemistry_bulk/s22_img20.webp)

- dimensionless

- But more often expressed as

- E.g. 150 mM KCl Ic = 0.15 mol·dm-3
- 50 mM MgCl2 Ic = 0.15 mol·dm-3
- 25 mM AlCl3 Ic = 0.15 mol·dm-3

---

## Weak electrolytes and their dissociation


---

## Weak electrolytes – dissociation constant

- dissociation constant $\mathrm{BA} \rightleftharpoons \mathrm{B}^+ + \mathrm{A}^-$
- “true” dissociation constant
- “apparent” dissociation constant


- [B+] = [A-] = α .c [BA] = (1 - α ).c

- where v = 1/c dilution


- degree of dissociation 


---

## Determining the dissociation constant from conductivity

- Ostwald α = Λ /Λo →

- polyprotic electrolytes

- $\mathrm{B}_{\nu_+}\mathrm{A}_{\nu_-} \rightleftharpoons \nu_+ \mathrm{B}^{x+} + \nu_- \mathrm{A}^{y-}$

- degrees of dissociation: $\mathrm{H_2A} + \mathrm{H_2O} \rightleftharpoons \mathrm{HA}^- + \mathrm{H_3O}^+$
- $\mathrm{HA}^- + \mathrm{H_2O} \rightleftharpoons \mathrm{A}^{2-} + \mathrm{H_3O}^+$
- overall diss. constant:


- polyprotic acids

---

## Autoprotolysis and theories of acids and bases


---

## Protolytic processes

- $\mathrm{HA} + \mathrm{S} \rightleftharpoons \mathrm{A}^- + \mathrm{SH}^+$ = lyonium ion
- $\mathrm{B} + \mathrm{S} \rightleftharpoons \mathrm{BH}^+ + \mathrm{S}^-$ = lyate ion

- Arrhenius – an acid releases H+, a base releases OH-
- Brőnsted - an acid releases H+, a base accepts it => conjugate pairs
- $\mathrm{A}_\mathrm{I} + \mathrm{B}_\mathrm{II} \rightleftharpoons \mathrm{B}_\mathrm{I} + \mathrm{A}_\mathrm{II}$
- Lewis – an acid accepts an e- pair (acceptor); a base donates an e- pair (donor)
- problem comparing acid strength – O, Ag+, AlCl3
- not suited to electrochemistry; used in inorganic chemistry (complexes) and
- organic chemistry (reaction mechanisms)

- Theories of acids and bases

---

## pH


---

## Acidity and the pH scale

- Autoprotolysis
- $2\mathrm{S} \rightleftharpoons \mathrm{SH}^+ + \mathrm{S}^-$
- constant of autoprotolysis (ion product)
- water, 25ºC
- Kw = aH3O+aOH- = 1.008·10-14 or pKw = 14 (depends on T!)


- The pH acidity scale

- acidity of solutions = excess of SH+ over S-
- in water H3O+ (oxonium) over OH- (hydroxide)
- acidity scale of aqueous solutions
- cannot be determined exactly practical pH scale
- defined using standards



---

## Acidity of strong-electrolyte solutions

- strong acid
- strong base
- where and so pH = pKw - pOH

- Acidity of weak-electrolyte solutions

- weak acid
- weak base

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- What is the pH of 0.010 M acetic acid? (Ka = 1.8·10⁻⁵)



- A

- 2.00



- B

- 3.38



- C

- 4.74



- D

- 1.70

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) 3.38

ANSWER DIAGNOSIS
A — Treats it like a strong acid (pH = −log c). That would mean α = 1, but α is only 0.042.
B (correct) — Correct. [H₃O⁺] ≈ √(Ka·c) = 4.2·10⁻⁴ → pH = 3.38 (still 3.38 even solving the quadratic exactly).
C — That's pKa. The solution would reach that pH if it were half-neutralized — i.e. as a buffer, not as the pure acid.
D — Doubles the concentration, or takes the square root of c instead of Ka·c.

TAKEAWAY: Three different numbers, three different meanings: −log c is a strong acid, ½(pKa − log c) is a weak acid, pKa is a half-neutralized buffer. Always check where you stand on the titration curve.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- What is the pH of 0.010 M acetic acid? (Ka = 1.8·10⁻⁵)



- A

- 2.00
- WRONG. Treats it like a strong acid (pH = −log c). That would mean α = 1, but α is only 0.042.



- B

- 3.38
- CORRECT. [H₃O⁺] ≈ √(Ka·c) = 4.2·10⁻⁴ → pH = 3.38 (still 3.38 even solving the quadratic exactly).



- C

- 4.74
- WRONG. That's pKa. The solution would reach that pH if it were half-neutralized — i.e. as a buffer, not as the pure acid.



- D

- 1.70
- WRONG. Doubles the concentration, or takes the square root of c instead of Ka·c.


- TAKEAWAY
- Three different numbers, three different meanings: −log c is a strong acid, ½(pKa − log c) is a weak acid, pKa is a half-neutralized buffer. Always check where you stand on the titration curve.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) 3.38
-->

---

## Hydrolysis of salts


---

## Hydrolysis of salts

- salts hydrolyze when they contain an ion derived from a weak electrolyte
- salt dissociation: BA + H2O → B+ + A- + H2O
- hydrolysis: $\mathrm{A}^- + \mathrm{H_2O} \rightleftharpoons \mathrm{HA} + \mathrm{OH}^-$
- hydrolysis constant:

- a) salt of a weak acid and a strong base – e.g. CH3COONa (NaAc)
- salt dissociation: $\mathrm{NaAc} + \mathrm{H_2O} \rightleftharpoons \mathrm{Na}^+ + \mathrm{Ac}^- + \mathrm{H_2O}$
- hydrolysis: $\mathrm{Ac}^- + \mathrm{H_2O} \rightleftharpoons \mathrm{HAc} + \mathrm{OH}^-$
- hydrolysis constant:
- solution pH: pOH ≈ ½(pK’w - log csalt - pK’A)

---

## Hydrolysis of salts

- b) salt of a strong acid and a weak base – e.g. NH4Cl
- salt dissociation: NH4Cl + H2O → NH4+ + Cl- + H2O
- hydrolysis: $\mathrm{NH_4}^+ + \mathrm{H_2O} \rightleftharpoons \mathrm{NH_3} + \mathrm{H_3O}^+$
- hydrolysis constant:
- solution pH: pH ≈ ½(pK’w - log csalt - pK’B)

- c) salt of a weak acid and a weak base – e.g. NH4CN
- salt dissociation: $\mathrm{NH_4CN} + \mathrm{H_2O} \rightleftharpoons \mathrm{NH_4}^+ + \mathrm{CN}^- + \mathrm{H_2O}$
- hydrolysis: $\mathrm{NH_4}^+ + \mathrm{H_2O} \rightleftharpoons \mathrm{NH_3} + \mathrm{H_3O}^+$
- $\mathrm{CN}^- + \mathrm{H_2O} \rightleftharpoons \mathrm{HCN} + \mathrm{OH}^-$
- hydrolysis constant:
- solution pH: pH ≈ ½(pK’w + pK’A - pK’B)

---

## Hydrolysis of salts – summary

- Hydrolysis occurs only for salts derived from a weak electrolyte
- (at least one of the pair).
- pH of a hydrolyzing salt's solution is determined by whichever is the stronger electrolyte
- of the two partners forming the salt.
- A real-life example:
- Sodium bicarbonate (baking soda) NaHCO3

- salt dissociation: NaHCO3 + H2O → Na+ + HCO3- + H2O
- hydrolysis: $\mathrm{HCO_3}^- + \mathrm{H_2O} \rightleftharpoons \mathrm{H_2CO_3} + \mathrm{OH}^-$
- pOH ≈ ½(14 - log 0.1 – 6.37)  4.3 pH  9.7

---

## Hydrolysis of salts

- b) salt of a strong acid and a weak base – e.g. NH4Cl
- salt dissociation: NH4Cl + H2O → NH4+ + Cl- + H2O
- hydrolysis: $\mathrm{NH_4}^+ + \mathrm{H_2O} \rightleftharpoons \mathrm{NH_3} + \mathrm{H_3O}^+$
- hydrolysis constant:
- solution pH: pH ≈ ½(pK’w - log csalt - pK’B)

- c) salt of a weak acid and a weak base – e.g. NH4CN
- salt dissociation: $\mathrm{NH_4CN} + \mathrm{H_2O} \to \mathrm{NH_4}^+ + \mathrm{CN}^- + \mathrm{H_2O}$
- hydrolysis: $\mathrm{NH_4}^+ + \mathrm{H_2O} \rightleftharpoons \mathrm{NH_3} + \mathrm{H_3O}^+$
- $\mathrm{CN}^- + \mathrm{H_2O} \rightleftharpoons \mathrm{HCN} + \mathrm{OH}^-$
- hydrolysis constant:
- solution pH: pH ≈ ½(pK’w + pK’A - pK’B)

---

## Hydrolysis of salts – summary

- Hydrolysis occurs only for salts derived from a weak electrolyte
- (at least one of the pair).
- pH of a hydrolyzing salt's solution is determined by whichever is the stronger electrolyte
- of the two partners forming the salt.
- A real-life example:
- Sodium bicarbonate (baking soda) NaHCO3

- salt dissociation: NaHCO3 + H2O → Na+ + HCO3- + H2O
- hydrolysis: HCO3- + H2O H2CO3 + OH-
- pOH ≈ ½(14 - log 0.1 – 6.37)  4.3 pH  9.7


---

## Buffers


---

## Buffers

- a buffer – a solution of a weak acid (base) and its salt with a strong base (acid),
- maintaining a constant pH even when a strong acid or base is added
- they work on the basis of maintaining the dissociation equilibrium of a weak electrolyte
- for a weak acid:
- Henderson–Hasselbalch
- equation


- the titration curve is a graphical representation of
- the Henderson–Hasselbalch equation
- allows easy determination of pK’ of a weak
- electrolyte – potentiometric
- determination of pK’

<!-- Source: Original lecture schematic -->
![](img/08_electrochemistry_bulk/s40_img40.webp)

---

## Buffer capacity

![](img/08_electrochemistry_bulk/s41_britton_robinson_titration.png)

- weak acid
- weak base
- maximum at bmax=1/2s or pH=pK’
- where b is the concentration of the added base
- s is the initial concentration of the acid

<!-- Source: Original lecture schematic -->
![](img/08_electrochemistry_bulk/s41_img42.webp)

<!-- Source: Original lecture schematic -->
![](img/08_electrochemistry_bulk/s41_img43.webp)

- Universal buffers

- conditions for proper buffer function:
- concentrated
- composition not too far from ½ equiv.
- universal buffers
- contain several weak electrolytes
- – buffer Britton–Robinson
- phosphoric, acetic, and boric acid neutralized with NaOH

- H2PO4-

- HPO42-

- CH3COO-

- H2BO3-

- 3 5 7 9 pH

- β

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- We add 1.0 ml of 1.0 M HCl to 100 ml of acetate buffer (0.10 M CH₃COOH + 0.10 M CH₃COONa) and to 100 ml of pure water. By how much does the pH change?



- A

- In the buffer by ≈ 0.09; in water from 7.0 to ≈ 2.0



- B

- By about the same amount in the buffer and in water



- C

- Not at all in the buffer; in water from 7.0 to ≈ 2.0



- D

- In the buffer by ≈ 1.0; in water by ≈ 0.1

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: A) In the buffer by ≈ 0.09; in water from 7.0 to ≈ 2.0

ANSWER DIAGNOSIS
A (correct) — Correct. Buffer: the ratio changes from 1.00 to 0.090/0.110 = 0.818 → pH = 4.74 − 0.087 = 4.65. Water: [H⁺] = 0.0099 M → pH 2.00.
B — The difference is almost a 50-fold change in pH. That's exactly what a buffer is for.
C — A buffer isn't absolute — it has a finite capacity. The claim of “not at all” is a common textbook shortcut.
D — Numerically reversed: the buffer dampens the change, water doesn't.

TAKEAWAY: Capacity is maximal at pH = pKa, because that's where the derivative d(pH)/d(base) is smallest. So choose a buffer whose pKa lies within one unit of the target pH.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- We add 1.0 ml of 1.0 M HCl to 100 ml of acetate buffer (0.10 M CH₃COOH + 0.10 M CH₃COONa) and to 100 ml of pure water. By how much does the pH change?



- A

- In the buffer by ≈ 0.09; in water from 7.0 to ≈ 2.0
- CORRECT. Buffer: the ratio changes from 1.00 to 0.090/0.110 = 0.818 → pH = 4.74 − 0.087 = 4.65. Water: [H⁺] = 0.0099 M → pH 2.00.



- B

- By about the same amount in the buffer and in water
- WRONG. The difference is almost a 50-fold change in pH. That's exactly what a buffer is for.



- C

- Not at all in the buffer; in water from 7.0 to ≈ 2.0
- WRONG. A buffer isn't absolute — it has a finite capacity. The claim of “not at all” is a common textbook shortcut.



- D

- In the buffer by ≈ 1.0; in water by ≈ 0.1
- WRONG. Numerically reversed: the buffer dampens the change, water doesn't.


- TAKEAWAY
- Capacity is maximal at pH = pKa, because that's where the derivative d(pH)/d(base) is smallest. So choose a buffer whose pKa lies within one unit of the target pH.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: A) In the buffer by ≈ 0.09; in water from 7.0 to ≈ 2.0
-->

---

## Sparingly soluble electrolytes


---

- Solubility product

- For sparingly soluble compounds, an equilibrium is established between the solution and the undissolved residue:
- e.g. for AgCl: $\mathrm{AgCl(s)} \rightleftharpoons \mathrm{Ag^+(aq)} + \mathrm{Cl^-(aq)}$
- because at equilibrium the chemical potential of AgCl must be the same in solution and in the undissolved residue:
- μAgCl(s) = μAg+ + μCl-
- μ0AgCl(s) = μ0Ag+ + μ0Cl- + RTln(aAg+aCl-)
- solubility product KS(AgCl) = aAg+aCl-
- general definition of the solubility product KS = a++a--
- where + and - are the stoichiometric coefficients from the dissociation of the sparingly soluble compound
- e.g. for Ca3(PO4)2 is KS = a a



- Ca2 +

- 3

- PO4

- 2

- 3-

---

- Solubility product

- Expressing the solubility cs of a sparingly soluble compound

- KS = a++ a-- = c++ c--  = (+cs)+  (-cs)-   = ++  --  cs  
- where  = + + -
- solubility


- Decrease in solubility – addition of an electrolyte
- with a common ion

- Increase in solubility – addition of an indifferent
- electrolyte

- K´S(AgCl) = cAg+cCl-= 10-10 (mol/dm3)2
- Cs =  10-10 = 10-5 mol/dm3
- Addition of 10-2 mol/dm3 solution of KCl
- K´S(AgCl) = cAg+cCl-= cAg+ 10-2 = 10-10
- cAg+= cs = 10-8 mol/dm3

---


- AT THE BOARD · GROUP WORK

- 14 min of work + 7 min of presentations

- Four groups, four standard problems in equilibrium electrochemistry. Each writes its working on the board, not just the number — the final oral exam asks specifically about the working.



- S1 — Designing a buffer

- Design a phosphate buffer at pH 7.40 from KH₂PO₄ and K₂HPO₄ (pKa₂ = 7.20), total concentration 0.10 M. What are the concentrations of the two components? Where would this buffer have its maximum capacity?



- S2 — Hydrolysis of four salts

- Determine whether a 0.10 M solution of each of the following salts is acidic, basic, or neutral, and calculate the pH for the first two: NH₄Cl (Kb(NH₃) = 1.8·10⁻⁵), CH₃COONa (Ka = 1.8·10⁻⁵), NaCl, CH₃COONH₄.

- Set up the groups beforehand. Each group writes its working on the board, not just the result — the final oral exam asks specifically about the working.



- S3 — The solubility product

- Ks(AgCl) = 1.8·10⁻¹⁰. Calculate the solubility in pure water and in 0.10 M NaCl. Then, qualitatively: what will 0.10 M KNO₃ do, and why?



- S4 — Ka from conductivity (Ostwald)

- For 0.010 M CH₃COOH, Λ = 16.2 S cm² mol⁻¹, Λ° = 390.7. Calculate α and Ka. Compare with the tabulated value 1.8·10⁻⁵ and comment on the assumptions of the method.

<!--
SOLUTIONS AND NOTES FOR THE INSTRUCTOR

S1 — Designing a buffer
  log([HPO₄²⁻]/[H₂PO₄⁻]) = 7.40 − 7.20 = 0.20 → ratio 1.58. Total 0.10 M → 0.061 M HPO₄²⁻ and 0.039 M H₂PO₄⁻. Maximum capacity at pH 7.20, i.e. close to the target — which is why phosphate is a good choice for physiological pH (and blood really does use it alongside bicarbonate).

S2 — Hydrolysis of four salts
  NH₄Cl: acidic, Ka(NH₄⁺) = 10⁻¹⁴/1.8·10⁻⁵ = 5.6·10⁻¹⁰ → [H⁺] = √(5.6·10⁻¹⁰·0.1) = 7.5·10⁻⁶ → pH 5.13. CH₃COONa: basic, Kb = 5.6·10⁻¹⁰ → pOH 5.13 → pH 8.87. NaCl: neutral (both ions come from strong electrolytes). CH₃COONH₄: both constants equal, pH ≈ 7 — both ions hydrolyze and cancel out.

S3 — The solubility product
  Pure water: s = √Ks = 1.34·10⁻⁵ M (1.9 mg/l). In 0.10 M NaCl: s = Ks/0.10 = 1.8·10⁻⁹ M — four orders of magnitude less (the common-ion effect, the basis of gravimetric analysis). In 0.10 M KNO₃, the solubility instead increases (by about 1.4×): ionic strength lowers γ±, and for the activity product to stay equal to Ks, the concentration must rise. The salt effect.

S4 — Ka from conductivity (Ostwald)
  α = 16.2/390.7 = 0.0415. Ka = α²c/(1 − α) = (1.72·10⁻³·0.010)/0.9585 = 1.79·10⁻⁵. Excellent agreement. Assumptions: Λ° from Kohlrausch's law for infinite dilution, and neglecting the change in ionic mobility with concentration — for a weak acid the dissociation is so small that the ionic strength is low and the assumption holds.

Organization: 4 groups of 3–5 students, each gets a card with its own task. Circulate and ask “why”, don't correct right away. Presenting: 90–120 s per group, the person who didn't write speaks.
-->

---


- PREDICT → VERIFY

- vote BEFORE calculating

- Rank by conductivity (lowest first): distilled water, tap water, 0.1 M CH₃COOH, 0.1 M NaCl.



- A

- distilled water < tap water < CH₃COOH < NaCl



- B

- distilled water < CH₃COOH < tap water < NaCl



- C

- CH₃COOH < distilled water < tap water < NaCl



- D

- distilled water < tap water < NaCl < CH₃COOH


- VERIFICATION
- Typical κ: distilled water 5.5·10⁻⁶ S/cm (autoprotolysis alone), tap water 5·10⁻⁴, 0.1 M CH₃COOH 5.2·10⁻⁴, 0.1 M NaCl 1.07·10⁻² S/cm.

<!--
CORRECT: A) distilled water < tap water < CH₃COOH < NaCl

SOLUTION AND COMMENTARY
Correct, A — but the punch line: tap water and 0.1 M acetic acid are almost indistinguishable, even though there's a thousand times more acid present. The weak electrolyte dissociates only 1.3% — which is exactly why conductivity can be used as a measure of dissociation (Ostwald). NaCl conducts twenty times better than acetic acid at the same concentration.

Procedure: vote first, without calculating (30 s), write the vote tally on the board. Then work it out together and go back to the tally — the strongest moment of the class is when most students saw they were wrong, and know exactly why.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- Rank by conductivity (lowest first): distilled water, tap water, 0.1 M CH₃COOH, 0.1 M NaCl.



- A

- distilled water < tap water < CH₃COOH < NaCl
- CORRECT. κ rises in the order 5.5·10⁻⁶ (distilled water) < 5·10⁻⁴ (tap) < 5.2·10⁻⁴ (CH₃COOH) < 1.07·10⁻² S/cm (NaCl).



- B

- distilled water < CH₃COOH < tap water < NaCl
- WRONG. Almost, but it swaps two nearly identical values: tap ≈ 5·10⁻⁴, CH₃COOH ≈ 5.2·10⁻⁴ S/cm. The point is that they are practically indistinguishable.



- C

- CH₃COOH < distilled water < tap water < NaCl
- WRONG. A weak electrolyte conducts far better than distilled water. Even at 1.3 % dissociation, the κ of acetic acid is about a hundred times that of water autoprotolysis.



- D

- distilled water < tap water < NaCl < CH₃COOH
- WRONG. A weak electrolyte cannot conduct better than a strong one of the same concentration. NaCl is fully dissociated, CH₃COOH only 1.3 %, so NaCl conducts ≈ twenty times better.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: A) distilled water < tap water < CH₃COOH < NaCl
-->

---

## Summary — Electrochemistry

- examines the behavior of electrically charged ions
- Charge transferred – Faraday's laws
- Conductivity
- Ionic behavior -> activity
- pH – acids and bases
  - Hydrolysis of salts
  - Buffers
  - Sparingly soluble salts

---

## Next time

- Electrochemistry of heterogeneous systems

---


- EXIT TICKET

- 10 min

- Write it on a card, hand it in on your way out. No name.



- 1

- In one sentence: how do the “true” and “apparent” dissociation constants differ?



- 2

- Write down what buffer you'd choose for pH 9.0 and why (just the pKa is enough, you don't need to know the substance).



- 3

- What was the biggest sticking point today?


- FOR NEXT TIME
- For next time: FCHX-09 slides 6–9 (galvanic cell, the Nernst equation) and 10–12 (electrode types). Bring an answer: by how much does the potential of a copper electrode change when you dilute Cu²⁺ a hundredfold?

<!--
Go through the cards the same day — the third question is diagnostic, not a courtesy. Whatever comes up twice belongs at the start of next class as a two-minute fix.

ASSIGNMENT FOR NEXT TIME
For next time: FCHX-09 slides 6–9 (galvanic cell, the Nernst equation) and 10–12 (electrode types). Bring an answer: by how much does the potential of a copper electrode change when you dilute Cu²⁺ a hundredfold?
-->
