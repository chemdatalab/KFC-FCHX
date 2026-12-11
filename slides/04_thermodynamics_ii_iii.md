---
marp: true
theme: upol-16x9
lang: en
paginate: true
math: katex
---

<!-- _class: lead -->

# Overview of Physical Chemistry KFC/FCHX 4. Thermodynamics II

Karel Berka

---

## Syllabus

- 1. States of matter Gaseous state – equation of state of an ideal gas, mixtures of ideal gases, real gases and their equation-of-state behavior, the critical state and liquefaction of gases. Solid state – crystal structure, X-ray structural analysis, crystal lattice defects, phase transitions. Liquid state – equation-of-state behavior of liquids, vapor pressure above a liquid, surface tension, viscosity. 2. Kinetic theory of the ideal gas Pressure of a gas. Equipartition principle. The Maxwell–Boltzmann distribution law. Intermolecular collisions. 3. Equilibrium thermodynamics – the first law The first law of thermodynamics. Volume (pV) work. Reversible and irreversible processes. Heat capacities. Enthalpy. Adiabatic processes. Thermochemistry. Calorimetry. 4. Equilibrium thermodynamics – the second and third laws The second law of thermodynamics. Heat engines. Entropy and its statistical interpretation. Thermodynamic equilibrium. The Helmholtz and Gibbs energies. Maxwell relations. Dependence of the Gibbs energy on pressure and temperature. Dependence of entropy on temperature. The third law of thermodynamics. Entropy values according to the third law of thermodynamics. 5. Phase equilibria Homogeneous and heterogeneous systems and their characterization. Chemical potential. The phase rule. Phase diagrams of one-component systems. Phase transitions. The Clapeyron and Clausius–Clapeyron equations. 6. Solutions and multicomponent systems Raoult's law and its consequences. Osmotic pressure. Solubility of solids. Phase diagrams of two-component systems. Three-component systems. Partition (distribution) equilibrium. Equilibria at phase interfaces – adsorption. 7. Chemical equilibrium The condition for chemical equilibrium. The equilibrium constant and its dependence on p and T. The reaction isotherm. Chemical equilibrium in non-ideal systems. Activity. 8. Equilibrium electrochemistry of the bulk phase Faraday's laws of electrolysis. Electrolytic dissociation. Conductivity of electrolyte solutions. Activity and the activity coefficient of electrolyte solutions. Ionic strength. Debye–Hückel theory. Weak electrolytes and their dissociation. Theories of acids and bases. Autoprotolysis. pH. Hydrolysis of salts. Buffers. Sparingly soluble electrolytes. 9. Electrochemistry of equilibrium heterogeneous systems Electrochemical potential. Galvanic cells. The Nernst equation. Standard electrode potentials. Classification and examples of the individual groups of reversible electrodes. Ion-selective electrodes. Electrode kinetics. 10. Chemical kinetics Basic concepts. Rate equations of first- and second-order reactions. Determining the order of a reaction. Simultaneous reactions. Chain reactions. The effect of temperature on reaction rate. Collision theory. Activated-complex (transition-state) theory. Molecular dynamics. Homogeneous, heterogeneous, and enzymatic catalysis. 11. Chemistry of colloidal systems Classification and description of colloidal systems. The most important properties of colloidal solutions. Phase and molecular colloids. Emulsions. Aerosols.

---


- ENTRY TICKET

- 4 min

- Which of these processes is spontaneous at 25 °C, yet has ΔS(system) < 0?


- A

- Ice melting at 25 °C


- B

- Water vapor condensing on a cold window


- C

- NaCl dissolving in water


- D

- A gas expanding into vacuum

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) Water vapor condensing on a cold window

ANSWER DIAGNOSIS
A — Melting increases the system's entropy (ice → water). Correctly spontaneous, but it doesn't meet the second condition.
B (correct) — Correct. Vapor → liquid, the system becomes more ordered (ΔS < 0), but the heat released raises the surroundings' ΔS by more. The total balance is positive.
C — Dissolving NaCl increases entropy (lattice → free ions), even though hydration partly pulls it back down.
D — The textbook example of increasing system entropy. The opposite pole of the question.

TAKEAWAY: The second law talks about the entropy of the universe, not the system. That's why we need G — it hides the surroundings' balance inside the ΔH/T term.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- Which of these processes is spontaneous at 25 °C, yet has ΔS(system) < 0?


- A

- Ice melting at 25 °C
- WRONG. Melting increases the system's entropy (ice → water). Correctly spontaneous, but it doesn't meet the second condition.


- B

- Water vapor condensing on a cold window
- CORRECT. Vapor → liquid, the system becomes more ordered (ΔS < 0), but the heat released raises the surroundings' ΔS by more. The total balance is positive.


- C

- NaCl dissolving in water
- WRONG. Dissolving NaCl increases entropy (lattice → free ions), even though hydration partly pulls it back down.


- D

- A gas expanding into vacuum
- WRONG. The textbook example of increasing system entropy. The opposite pole of the question.


- TAKEAWAY
- The second law talks about the entropy of the universe, not the system. That's why we need G — it hides the surroundings' balance inside the ΔH/T term.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) Water vapor condensing on a cold window
-->

---

## The Second Law of Thermodynamics

- Entropy

---

## Definition of the Second Law of Thermodynamics

- Thomson's formulation:
  - It is impossible to construct a periodically operating engine that does work while cooling a single body whose temperature is uniform throughout,
  - i.e., it is impossible to construct a perpetuum mobile of the second kind
  - (heat cannot be converted completely into work in a cyclic process).
- Clausius's formulation:
  - Heat cannot spontaneously pass from a colder body to a hotter one.
- Atkins:
  - Matter and energy tend to disperse

<!-- Source: original course schematic -->
![](img/04_thermodynamics_ii_iii/s06_img03.png)

- 6

- Atkins 3

---

## The degree of order decreases with time


---

## Entropy dictates spontaneous change

- total energy E of an isolated system is constant — no direction set
- the direction of change is tied to the distribution of energy
- spontaneous changes always bring energy dispersal (dissipation)

![](img/04_thermodynamics_ii_iii/energy_dispersal_bounce.png)

![](img/04_thermodynamics_ii_iii/energy_dispersal_molecular.png)

- a spontaneous process leads to a greater dispersal of the total energy of an isolated system
- the opposite process – non-spontaneous – it is highly improbable that chaotically dispersed energy would concentrate and lead to localized, organized, and uniform motion

---

## Entropy

- Thermodynamic definition:
- Spontaneous processes are associated with an increase in entropy (system + surroundings)
- This also introduces a direction of time
- Entropy is a measure of disorder or randomness
- Statistical definition of entropy
  - S = k ln W, k = Boltzmann's constant
  - W – the number of possible states with the same energy
- Ssystem can decrease, provided it is compensated
- Combined with the 1st law of thermodynamics:

$$\mathrm{d}S = \frac{\mathrm{d}Q_{\mathrm{rev}}}{T}$$

$$\Delta S_{\mathrm{irrev}} > 0, \qquad \Delta S_{\mathrm{rev}} = 0$$

$$\mathrm{d}U = T\,\mathrm{d}S - p\,\mathrm{d}V$$


---

## 3. Law of Thermodynamics

- Standard thermodynamic quantities + how to obtain pure substances and low temperatures

---

## Definition of the Third Law of Thermodynamics


---

## Standard S at 298 K in J K⁻¹ mol⁻¹

| Solids |  | Gases |  |
| --- | --- | --- | --- |
| Graphite | 6 | He | 126 |
| Diamond | 2 | H2 | 131 |
| CaCO3 | 93 | CH4 | 186 |
| Liquids |  | CO2 | 214 |
| Benzene | 173 |  |  |
| Water | 70 |  |  |


---

## Low temperatures – how to get there?

<div class="cols">
<div>

- 200 K – Evaporative cooling, salting-out…
- 4 K – The Joule–Thomson effect
  - expansion of gases into vacuum through a porous barrier
  - T(K) = 4 (He), 32 (H2), 126 (N2), 154 (O2)
- 1 K – Evaporation of liquid He
- 150 μK – Laser cooling – Using the Doppler effect
- 20 nK – adiabatic demagnetization of e⁻ and nuclei
  - paramag. materials – unpaired. e⁻ are, without a magnetic field (B), randomly oriented; in B they align ► repeated application of B ► ↓S
- 100 pK – Nuclear adiabatic demagnetization

<!-- Source: original course schematic -->

</div>
<div>

![](img/04_thermodynamics_ii_iii/s13_img11.png)

</div>
</div>


---

## The Joule–Thomson effect

- Adiabatic expansion through a porous membrane (dQ=0)
- Inversion temperature – below the inv. temperature the gas cools
- At room temperature all gases cool except H2, He, and Ne
- Total enthalpy is conserved

![](img/04_thermodynamics_ii_iii/joule_thomson_liquefaction.png)


- enthalpy

- Atkins 2.3.3

---

## (Nuclear) adiabatic demagnetization (magnetocaloric effect)

![](img/04_thermodynamics_ii_iii/adiabatic_demagnetization_magnet.png)

![](img/04_thermodynamics_ii_iii/adiabatic_demagnetization_cycle.png)

- Atkins I-15. 1

![](img/04_thermodynamics_ii_iii/adiabatic_demagnetization_ST.png)

---

## Zone refining

<div class="cols">
<div>

- Impurities concentrate in the liquid
- the material is purer after passing through the zone
- Purification of Si to 1 ppb purity, 10-9
  - Computers, photovoltaics

</div>
<div>

![](img/04_thermodynamics_ii_iii/zone_refining.png)

</div>
</div>


---

## Thermodynamic potentials

- Linking the laws of thermodynamics

---

## Combining the 1st and 2nd laws of thermodynamics

- The 1st law of thermodynamics – conservation of energy dU = Q + W
- The 2nd law of thermodynamics – entropy (spontaneity) dS = Q/T -> Q = TdS
- If we work with volume (pV) work:
  - W = - pdV
- Combining the 1st and 2nd laws of thermodynamics
- dU = TdS – pdV -> total differential
  - U = U(S,V) – internal energy is thus a function of entropy and volume


---

## The differential

$$\mathrm{d}y = \frac{\partial y}{\partial x_1}\mathrm{d}x_1 + \cdots + \frac{\partial y}{\partial x_n}\mathrm{d}x_n = \nabla f(\mathbf{x}) \cdot \mathrm{d}\mathbf{x}$$

- $\dfrac{\partial y}{\partial x_i}$ — partial derivative of the function $f(\mathbf{x})$ with respect to the variable $x_i$ at the point $\mathbf{x}$
- $\mathbf{x} = (x_1, \dots, x_n)$ — the point $\mathbf{x}$ defined by the variables $x_i$
- $\nabla f(\mathbf{x}) = \left(\dfrac{\partial y}{\partial x_1}, \dots, \dfrac{\partial y}{\partial x_n}\right)$ — gradient of the function $f(\mathbf{x})$ at the point $\mathbf{x}$
- $\mathrm{d}\mathbf{x} = (\mathrm{d}x_1, \dots, \mathrm{d}x_n)$ — vector of changes in the individual independent variables $x_i$

---

## Free energies

| Helmholtz energy (A, F) | Gibbs energy |
| --- | --- |
| A = U - TS | G = H - TS |
| dA = dU - (TdS + SdT) = = (dQ + dW) – TdS – SdT = = (TdS – pdV + dW*) – TdS – SdT = = -pdV + dW* – SdT | dG = dH - (TdS + SdT) = = (dU + pdV + dW) – TdS – SdT = = TdS – pdV + pdV + dW* – TdS – SdT = = dW* – SdT |
| At constant T: dA = -pdV + dW* = dW | At constant T: dG = dW* |
| A (Arbeit) → max. work | G → max. non-pV work |

- dW* – non-pV work


---

## Thermodynamic potentials

| Internal energy adiabatic-isochoric process | Enthalpy adiabatic-isobaric process | Helmholtz energy isothermal-isochoric process | Gibbs energy isothermal-isobaric process |
| --- | --- | --- | --- |


- non-pV work, e.g.


- Atkins 3.2.1

---

## Differentials of the thermodynamic potentials


- Atkins 3.2.1

---

## Maxwell relations


- Atkins 3.3.2.1


![](img/04_thermodynamics_ii_iii/thermodynamic_square.png)

- Born, 1929

- For an equation depending on two variables
- the mixed second derivatives are equal:

<!--
(a) The thermodynamic square presented by Max Born in 1929(b) The key to constructing Maxwell relations is to follow around the square’s sides through three corners, then follow around its sides again in a reverse direction ending on the same side of the square. In this example the “shared second side” is the S–V side. Arrows within the thermodynamic square aid in obtaining the correct signs in the differential relations and the Maxwell relation.
-->

---

## Maxwell relations

<div class="cols">
<div>

- Maxwell relations

- Cyclic relations


- coefficient of thermal expansion

- thermal compressibility

- Atkins 3.3.2.1

</div>
<div>

![](img/04_thermodynamics_ii_iii/maxwell_cyclic_relations_tree.png)

</div>
</div>

---

## Significance of the Gibbs energy

- Criteria for spontaneity and equilibrium

---

## Significance of the Gibbs energy

<div class="cols">
<div>

- G = H – TS
- (T,p = const) ΔG = ΔH - TΔS
- What's it for? A criterion for spontaneity that also accounts for the surroundings
- ΔStotal = ΔS + ΔSsurroundings
- (T,p = const) ΔStotal = ΔS - ΔH/T
- ΔG = - TΔStotal , i.e. the total entropy
- reaction: ΔrG = ΣΔrGsub-reactions
- ΔrG < 0 endoergic reaction
- ΔrG > 0 exergic reaction

</div>
<div>

![](img/04_thermodynamics_ii_iii/gibbs_extent_equilibrium.png)

</div>
</div>

<!--
OBRAZEK
-->

---

## Criteria for spontaneity and thermodynamic equilibrium

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- A reaction has ΔH > 0 and ΔS > 0 (both roughly temperature-independent). When is it spontaneous?


- A

- Never


- B

- Always


- C

- Above the temperature T = ΔH/ΔS


- D

- Below the temperature T = ΔH/ΔS

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: C) Above the temperature T = ΔH/ΔS

ANSWER DIAGNOSIS
A — Stays with 'endothermic = non-spontaneous'. That only holds at low temperatures.
B — Stays with 'ΔS > 0 = spontaneous'. The entropy term first has to outgrow the enthalpy term.
C (correct) — Correct. ΔG = ΔH − TΔS is a decreasing straight line in T; it crosses zero at T* = ΔH/ΔS.
D — The reverse direction. Increasing T increases the weight of entropy, not enthalpy.

TAKEAWAY: Draw ΔG as a function of T: the intercept is ΔH, the slope is −ΔS. The zero crossing is the turning point — and also the temperature where K = 1 (lecture 7) and where the phase transition lies (lecture 5).

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- A reaction has ΔH > 0 and ΔS > 0 (both roughly temperature-independent). When is it spontaneous?


- A

- Never
- WRONG. Stays with 'endothermic = non-spontaneous'. That only holds at low temperatures.


- B

- Always
- WRONG. Stays with 'ΔS > 0 = spontaneous'. The entropy term first has to outgrow the enthalpy term.


- C

- Above the temperature T = ΔH/ΔS
- CORRECT. ΔG = ΔH − TΔS is a decreasing straight line in T; it crosses zero at T* = ΔH/ΔS.


- D

- Below the temperature T = ΔH/ΔS
- WRONG. The reverse direction. Increasing T increases the weight of entropy, not enthalpy.


- TAKEAWAY
- Draw ΔG as a function of T: the intercept is ΔH, the slope is −ΔS. The zero crossing is the turning point — and also the temperature where K = 1 (lecture 7) and where the phase transition lies (lecture 5).

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: C) Above the temperature T = ΔH/ΔS
-->

---

## Applications of the Gibbs energy

- HF + HF → (HF)2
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

## The Gibbs energy and equilibrium

- A + B → C + D
- μA = μ°A + RT ln aA
- GA = G°A + RT ln [A]
- ΔrG = ΔrG° + RT ln K
- at equilibrium ΔrG = 0
- ΔrG° = - RT ln K

![](img/04_thermodynamics_ii_iii/gibbs_extent_equilibrium.png)

- G = nA μA + nB μB
- μA – chemical potential of A

---

## dG vs dG° vs dG°’

- dG – the actual Gibbs energy
- dG° – standard Gibbs energy
  - aall = 1, i.e. aH3O+ = 1 ◄►pH = 0

![](img/04_thermodynamics_ii_iii/gibbs_extent_endergonic.png)

![](img/04_thermodynamics_ii_iii/gibbs_extent_exergonic.png)

- dG°’ – biochem. standard (pH = 7)
  - dG°’ = dG° + 7νRT ln10, where ν is the number of H3O+ in the reactants

---

## Chemical and biological processes

- ΔG < 0 ΔG = ΔH - TΔS
- Most reactions occur with ΔH < 0 (heat released)
- BUT sometimes heat is absorbed, and then the entropic term becomes important

---

## The hydrophobic effect

- [1] Chandler, Nature, 2005, 437:640-647
- [2] Lum et al., J. Phys. Chem. B, 1999, 103 (22):4570–4577


![](img/04_thermodynamics_ii_iii/hydrophobic_length_scale.png)

![](img/04_thermodynamics_ii_iii/hydrophobic_hydration_mechanism.png)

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
- therm. motion 2.5 kJ·mol⁻¹/degree of freedom
- degrees of freedom 3·100
- ΔG ≈ -10 kJ mol-1
- Enthalpy–entropy compensation occurs (non-covalent complexes)

![](img/04_thermodynamics_ii_iii/protein_unfolding_compensation.png)

- [1] Cooper, A. in “Protein: A Comprehensive Treatise” edited by Allen, G. (1992) 2, pp. 217-270, JAI Press Inc.

---

## Summary of the Gibbs energy

- ΔG = ΔH – TΔS
- It is the energy responsible for non-pV work -> chemical processes
- Determines the composition of the equilibrium mixture

---


- PREDICT → VERIFY

- vote BEFORE calculating

- You stretch a rubber band and hold it to your lip. What do you feel, and what happens when you release it?


- A

- It warms on stretching, cools on release


- B

- It cools on stretching, warms on release


- C

- The temperature doesn't change, rubber is elastic


- D

- It warms in both cases (from friction)


- VERIFICATION
- Rubber's elasticity is entropic: stretching straightens out the tangled polymer chains, ΔS < 0. Under adiabatic conditions, ΔU shows up as warming.

<!--
CORRECT: A) It warms on stretching, cools on release

SOLUTION AND COMMENTARY
Stretching warms it, releasing cools it — the opposite of a metal spring, where the elasticity is energetic. Formally: (∂f/∂T)L > 0, rubber contracts on heating. Practical consequence: an engine's rubber belt tightens in the heat rather than slackening.

Procedure: vote first, without calculating (30 s), write the vote tally on the board. Then work it out together and go back to the tally — the strongest moment of the class is when most students saw they were wrong, and know exactly why.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- You stretch a rubber band and hold it to your lip. What do you feel, and what happens when you release it?


- A

- It warms on stretching, cools on release
- CORRECT. Stretching straightens the tangled polymer chains (ΔS < 0); under adiabatic conditions this shows up as heating, and on release the rubber cools.


- B

- It cools on stretching, warms on release
- WRONG. Wrong sign. That is how a metal spring would respond, since its elasticity is energetic. Rubber is entropically elastic and behaves the opposite way.


- C

- The temperature doesn't change, rubber is elastic
- WRONG. Elastic does not mean the temperature stays constant. On fast stretching the work changes the internal energy, hence the temperature — your lips can feel the difference.


- D

- It warms in both cases (from friction)
- WRONG. It is not friction: the effect is reversible, and on release the rubber cools. Friction would always warm it.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: A) It warms on stretching, cools on release
-->

---

## Statistical thermodynamics

- The link between microscopic composition and macroscopic state

---

## Statistical Thermodynamics

- the link between microscopic and macroscopic properties of matter

![](img/04_thermodynamics_ii_iii/macro_micro_perspective.png)

- T, P, V, U, n, …

- xi, vi, mi

- macrostate

- microstates

---

## Statistical thermodynamics

- 41

- molecular properties ► thermodynamic properties of the ensemble
- (ensemble properties = average behavior of a large ensemble of molecules)
- Energy is quantized ►restricted to certain discrete levels (energy levels – rotation, vibration, electronic transitions)

<!-- Source: original course schematic -->
![](img/04_thermodynamics_ii_iii/s41_img39.png)

- Atkins 15.1

---

## Thermodynamic systems


- energy

- matter

- isolated

- closed

- open

- microcanonical ensemble
- same N, V, E

- canonical ensemble same N, V, T

- grand canonical ensemble
- same μ, V, T


- Atkins 2.1

---

## Microstate

- Microstate of a molecule – a point in phase space (PES + momentum)

![](img/04_thermodynamics_ii_iii/molecular_pes_surface.png)

- Dimensionality of the molecular PES
- 3N, (3N-6 or 3N-5 vibrations)

- Configuration space:
- Microstates of the whole system – n·NA particles/molecules

- Dimensionality of the whole PES: 3N·n·NA

- Atkins 15.1


- Macrostate – a collection of microstates


---

## Distribution of molecular states

<div class="cols">
<div>

- How is energy distributed among the individual molecules?
  - an isolated system – N molecules, total energy (E) constant
  - we can track the population of states – the average number of molecules found in a given state – ni molecules in a state with discrete energies ei
  - at a given moment N0 molecules are in a state with energy e0, N1 molecules are in a state with energy e1, etc.
  - the set of populations {N0,N1,…} determines the instantaneous configuration of the system

</div>
<div>

![](img/04_thermodynamics_ii_iii/microstates_multiplicity.png)

</div>
</div>

---

- 5 particles, 5 quanta of energy

- Distribution of molecular states

---

- 10 particles, 5 quanta of energy

- the total number of microstates grows quickly with the number of particles in the system
- as the number of particles increases, one of the multistates becomes dominant

| $N$ | $W_{\mathrm{tot}}$ | $W_{\max}/W_{\mathrm{tot}}$ |
| --- | --- | --- |
| 5 | 126 | 0.24 (0.48) |
| 10 | 2002 | 0.42 |
| 50 | $3.16 \times 10^6$ | 0.67 |
| 1,000 | $8.42 \times 10^{12}$ | 0.98 |
| 1,000,000 | $8.33 \times 10^{27}$ | 0.99998 |

- for a large number of particles (a real system) and quanta of energy, one distribution (one multistate) will be dominant in such a way other distributions can be ignored

- Distribution of molecular states

---

## Boltzmann distribution

![](img/04_thermodynamics_ii_iii/boltzmann_population_levels.png)

- Atkins 15

<!-- Source: PD historical portrait of Ludwig Boltzmann -->
![](img/04_thermodynamics_ii_iii/s47_img44.webp)

---


- CLICKERS · PEER INSTRUCTION

- 6 min

- At 298 K, RT = 2.48 kJ mol⁻¹. Which of these levels is appreciably occupied at room temperature?


- A

- An electronically excited state, Δε = 300 kJ mol⁻¹


- B

- A vibrational level, Δε = 25 kJ mol⁻¹


- C

- A rotational level, Δε = 1 kJ mol⁻¹


- D

- All about equally — the Boltzmann factor is close to one for small diffs

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: C) A rotational level, Δε = 1 kJ mol⁻¹

ANSWER DIAGNOSIS
A — 300/RT ≈ 121, so exp(−121) ≈ 10⁻⁵³. Electronic states are completely frozen out at room temperature — that's why substances don't glow on their own and you have to irradiate them.
B — 25/RT ≈ 10, a ratio of 4·10⁻⁵. Vibrations are almost frozen out, and that's exactly why a diatomic gas has Cv,m ≈ 5/2 R and not 7/2 R, as equipartition would want.
C (correct) — Correct. 1/RT ≈ 0.40, a ratio of exp(−0.40) = 0.67 — both levels are occupied comparably. Rotations therefore contribute fully to the heat capacity.
D — The Boltzmann factor is exponential, so differences between levels don't add, they multiply by orders of magnitude. Between rotation and vibration there's a factor of 10⁴.

TAKEAWAY: kBT at 298 K is 2.5 kJ mol⁻¹, and this single number decides what's frozen out and what isn't. It's the very same Boltzmann factor that gives the Arrhenius equation in lecture 10, and the occupation of a semiconductor's conduction band in lecture 2.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- At 298 K, RT = 2.48 kJ mol⁻¹. Which of these levels is appreciably occupied at room temperature?


- A

- An electronically excited state, Δε = 300 kJ mol⁻¹
- WRONG. 300/RT ≈ 121, so exp(−121) ≈ 10⁻⁵³. Electronic states are completely frozen out at room temperature — that's why substances don't glow on their own and you have to irradiate them.


- B

- A vibrational level, Δε = 25 kJ mol⁻¹
- WRONG. 25/RT ≈ 10, a ratio of 4·10⁻⁵. Vibrations are almost frozen out, and that's exactly why a diatomic gas has Cv,m ≈ 5/2 R and not 7/2 R, as equipartition would want.


- C

- A rotational level, Δε = 1 kJ mol⁻¹
- CORRECT. 1/RT ≈ 0.40, a ratio of exp(−0.40) = 0.67 — both levels are occupied comparably. Rotations therefore contribute fully to the heat capacity.


- D

- All about equally — the Boltzmann factor is close to one for small differences
- WRONG. The Boltzmann factor is exponential, so differences between levels don't add, they multiply by orders of magnitude. Between rotation and vibration there's a factor of 10⁴.


- TAKEAWAY
- kBT at 298 K is 2.5 kJ mol⁻¹, and this single number decides what's frozen out and what isn't.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: C) A rotational level, Δε = 1 kJ mol⁻¹
-->

---

## Boltzmann distribution law

- 50

- Ratios for energy differences:

| process | ΔE | Ni/Nj |
| --- | --- | --- |
| Excitation | ~3eV (300 kJ/mol) | 298 K → e-120 (10-53) 10000 K → 1/100 |
| Vibration | ~10 kJ/mol | 298 K → 1/60 |
| Rotation | even smaller | 298 K → a great deal |

---

## NMR – making use of an energy difference

![](img/04_thermodynamics_ii_iii/nmr_spectrometer_schematic.png)

![](img/04_thermodynamics_ii_iii/nmr_ethylbenzene_spectrum.png)

- Atkins 14.2

<!-- Source: original course schematic -->
![](img/04_thermodynamics_ii_iii/s51_img47.png)


![](img/04_thermodynamics_ii_iii/s51_nmr_magnet_exterior.png)

![](img/04_thermodynamics_ii_iii/s51_nmr_magnet_cutaway.png)

---

## Partition function – Q, Z

- 52


- Atkins 15.3

---

## Molecular partition function

- Molecular states
  - Translational
  - Electronic
  - Vibrational
  - Rotational


- Energy

![](img/04_thermodynamics_ii_iii/molecular_energy_levels.png)


- Atkins 15.1


---

## Internal energy U

- Average energy of the system
  - excluding the kinetic energy of overall translation and rotation
  - kcal/mol, kJ/mol or eV/particle, hartree/particle


- Probability of microstates with energy εi


- Number of microstates with energy εi


- Atkins 15.2.1


---

## Entropy

- W – the number of microstates in a macrostate [1]
- S – entropy [kcal/mol·K]
- Microcanonical ensemble, an isolated system
  - The total energy is constant
  - The system tends toward maximum entropy, i.e. maximum microstates ⇔ the most probable state
- Generalization for a canonical ensemble
  - sum over the energy levels, pi – probability of occupation of the i-th level
  - Boltzmann constant,
  - kB = 1.38065 10-23 JK-1

$$S = k_{\mathrm{B}} \ln W \qquad (\text{Boltzmann's gravestone: } S = k \log W)$$


- Atkins 15.2.2

---

## Entropy


- Atkins 15.2.2

---

## Probability of micro/macrostates

$$\mathrm{H_2(g)} \longrightarrow 2\,\mathrm{H(g)} \qquad D = 435.9\text{ kJ mol}^{-1}$$

![](img/04_thermodynamics_ii_iii/reactive_pes_3d.png)


- probability of a microstate

- probability of a macrostate


- Helmholtz energy

- Atkins 15. 3.2

---

## Statistical thermodynamics - summary


- Partition function


- Probability of states


- Internal energy


- Entropy


- Helmholtz energy


---


- AT THE BOARD · GROUP WORK

- 7 min work + 4 min presentations


- S1 — Microstates by pencil and paper

- Four distinguishable particles, levels 0, ε, 2ε, … The total energy is 2ε. List all possible configurations, calculate the weight W = N!/(n₀! n₁! …) for each, and say which is most probable and why.


- S2 — What's frozen out and what isn't

- Calculate the occupation ratio n₁/n₀ = exp(−Δε/RT) at 298 K (RT = 2.48 kJ mol⁻¹) for Δε = 1 kJ/mol (rotation), 25 kJ/mol (vibration), and 300 kJ/mol (electronic excitation). What follows from this for the heat capacity of N₂?

- Set up the groups beforehand. Each group writes its working on the board, not just the result — the final oral exam asks specifically about the working.


- S3 — Why NMR is so insensitive

- A proton in an 11.7 T field has a transition frequency of 500 MHz, i.e. Δε = hν. Calculate n₁/n₀ at 298 K and determine how many nuclei out of a million make up the excess in the lower level. How would this change in a 23.5 T field?


- S4 — A two-level system from zero to infinity

- A system has two non-degenerate levels, 0 and ε. Write down the partition function q, the probabilities of both states, and calculate the entropy per particle in the limits T → 0 and T → ∞. Why does this particular result come out?

<!--
SOLUTIONS AND NOTES FOR THE INSTRUCTOR

S1 — Microstates by pencil and paper
  Two configurations: (a) one particle at 2ε and three at 0 → W = 4!/(3!·1!) = 4; (b) two particles at ε and two at 0 → W = 4!/(2!·2!) = 6. 10 microstates in total, the most probable is (b) at 60%. The point: the probability of a macrostate is just about the number of ways to assemble it. For 10²³ particles, one configuration is so overwhelmingly dominant that probability turns into law — and that's the entire second law.

S2 — What's frozen out and what isn't
  0.67 · 4·10⁻⁵ · 10⁻⁵³. Rotations are fully unfrozen, vibrations almost frozen out, electronic states completely so. That's why N₂ has Cv,m = 5/2 R at room temperature (translation 3/2 + rotation 2/2) and not 7/2 R, as equipartition from lecture 3 would want. Equipartition is really the high-temperature limit of statistical thermodynamics.

S3 — Why NMR is so insensitive
  Δε = 6.626·10⁻³⁴ · 5.00·10⁸ = 3.31·10⁻²⁵ J; kBT = 4.12·10⁻²¹ J → n₁/n₀ = exp(−8.05·10⁻⁵) = 0.999920. The excess (n₀−n₁)/(n₀+n₁) = 4.0·10⁻⁵, i.e. 40 nuclei out of a million. Only this tiny excess produces the signal — that's why NMR needs a mmol-scale sample, whereas fluorescence gets by with a single molecule. In double the field, the excess is doubled, which is why the chase for stronger magnets goes on.

S4 — A two-level system from zero to infinity
  q = 1 + exp(−ε/kBT); p₀ = 1/q, p₁ = exp(−ε/kBT)/q. At T → 0, q = 1, p₀ = 1, W = 1, so S = kB ln 1 = 0 — that's exactly the third law of thermodynamics, derived from statistics. At T → ∞, q = 2, p₀ = p₁ = ½, W = 2^N, and S = N kB ln 2. So entropy doesn't grow without bound: it's capped by the number of available states, not by temperature.

Organization: 4 groups of 3–5 students, each gets a card with its own task. Circulate and ask “why”, don't correct right away. Presenting: 90–120 s per group, the person who didn't write speaks.
-->

---

- S1 — Microstates by pencil and paper
- Two configurations: (a) one particle at 2ε and three at 0 → W = 4!/(3!·1!) = 4; (b) two particles at ε and two at 0 → W = 4!/(2!·2!) = 6. 10 microstates in total, the most probable is (b) at 60%. The point: the probability of a macrostate is just about the number of ways to assemble it. For 10²³ particles, one configuration is so overwhelmingly dominant that probability turns into law — and that's the entire second law.
- S2 — What's frozen out and what isn't
- 0.67 · 4·10⁻⁵ · 10⁻⁵³. Rotations are fully unfrozen, vibrations almost frozen out, electronic states completely so. That's why N₂ has Cv,m = 5/2 R at room temperature (translation 3/2 + rotation 2/2) and not 7/2 R, as equipartition from lecture 3 would want. Equipartition is really the high-temperature limit of statistical thermodynamics.
- S3 — Why NMR is so insensitive
- Δε = 6.626·10⁻³⁴ · 5.00·10⁸ = 3.31·10⁻²⁵ J; kBT = 4.12·10⁻²¹ J → n₁/n₀ = exp(−8.05·10⁻⁵) = 0.999920. The excess (n₀−n₁)/(n₀+n₁) = 4.0·10⁻⁵, i.e. 40 nuclei out of a million. Only this tiny excess produces the signal — that's why NMR needs a mmol-scale sample, whereas fluorescence gets by with a single molecule. In double the field, the excess is doubled, which is why the chase for stronger magnets goes on.
- S4 — A two-level system from zero to infinity
- q = 1 + exp(−ε/kBT); p₀ = 1/q, p₁ = exp(−ε/kBT)/q. At T → 0, q = 1, p₀ = 1, W = 1, so S = kB ln 1 = 0 — that's exactly the third law of thermodynamics, derived from statistics. At T → ∞, q = 2, p₀ = p₁ = ½, W = 2^N, and S = N kB ln 2. So entropy doesn't grow without bound: it's capped by the number of available states, not by temperature.

---

## Summary


---

## Summary

- 1st + 2nd law of thermodynamics dU = TdS – pdV
- Thermodynamic potentials – Maxwell relations
- Gibbs and Helmholtz energy – max. (non-pV) work
  - dG = dH – TdS
  - dF = dU – TdS
  - Relation to equilibrium and entropy


---

## Relations among the thermodynamic quantities


![](img/04_thermodynamics_ii_iii/thermodynamic_venn_differentials.png)

- W. C. Kerr, J. C. Macosko: Thermodynamic Venn diagrams: Sorting out forces, fluxes, and Legendre transforms. American Journal of Physics 79, 950 (2011); https://doi.org/10.1119/1.3599177

![](img/04_thermodynamics_ii_iii/thermodynamic_venn_potentials.png)

---

## Next time

- We'll take a close look at equilibria ΔrG° = - RT ln K

---


- EXIT TICKET

- 10 min

- Write it on a card, hand it in on your way out. No name.


- 1

- Write down what the inversion temperature ΔH/ΔS is, and give one example from today's lecture.


- 2

- In one sentence: why isn't the system's entropy enough as a criterion for spontaneity?


- 3

- What snagged you most today?


- FOR NEXT TIME
- For next time: FCHX-05 slides 15–24 (the condition for phase equilibrium, Gibbs's phase rule). Statistical thermodynamics (slides 33–50) is supplementary reading — you won't need it for the SZZ. Bring an answer: how many degrees of freedom does water have at its triple point, and why?

<!--
Go through the cards the same day — the third question is diagnostic, not a courtesy. Whatever comes up twice belongs at the start of next class as a two-minute fix.

ASSIGNMENT FOR NEXT TIME
For next time: FCHX-05 slides 15–24 (the condition for phase equilibrium, Gibbs's phase rule). Statistical thermodynamics (slides 33–50) is supplementary reading — you won't need it for the SZZ. Bring an answer: how many degrees of freedom does water have at its triple point, and why?
-->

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
  - in equilibrium and kinetics, what matters is not only the amount of substance but also its surroundings – the non-ideal behavior of solutions
- Activity coefficient
- Gases – fugacity (effective pressure)


- Atkins 5.4
