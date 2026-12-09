---
marp: true
theme: upol-16x9
lang: en
paginate: true
math: katex
---

<!-- _class: lead -->

# Overview of Physical Chemistry KFC/FCHX 11. Colloidal Systems

Karel Berka

---

## Syllabus

- 1. States of matter Gaseous state – equation of state of an ideal gas, mixtures of ideal gases, real gases and their equation-of-state behavior, the critical state and liquefaction of gases. Solid state – crystal structure, X-ray structural analysis, crystal lattice defects, phase transitions. Liquid state – equation-of-state behavior of liquids, vapor pressure above a liquid, surface tension, viscosity. 2. Kinetic theory of the ideal gas Pressure of a gas. Equipartition principle. The Maxwell–Boltzmann distribution law. Intermolecular collisions. 3. Equilibrium thermodynamics – the first law The first law of thermodynamics. Volume (pV) work. Reversible and irreversible processes. Heat capacities. Enthalpy. Adiabatic processes. Thermochemistry. Calorimetry. 4. Equilibrium thermodynamics – the second and third laws The second law of thermodynamics. Heat engines. Entropy and its statistical interpretation. Thermodynamic equilibrium. The Helmholtz and Gibbs energies. Maxwell relations. Dependence of the Gibbs energy on pressure and temperature. Dependence of entropy on temperature. The third law of thermodynamics. Entropy values according to the third law of thermodynamics. 5. Phase equilibria Homogeneous and heterogeneous systems and their characterization. Chemical potential. The phase rule. Phase diagrams of one-component systems. Phase transitions. The Clapeyron and Clausius–Clapeyron equations. 6. Solutions and multicomponent systems Raoult's law and its consequences. Osmotic pressure. Solubility of solids. Phase diagrams of two-component systems. Three-component systems. Partition (distribution) equilibrium. Equilibria at phase interfaces – adsorption. 7. Chemical equilibrium The condition for chemical equilibrium. The equilibrium constant and its dependence on p and T. The reaction isotherm. Chemical equilibrium in non-ideal systems. Activity. 8. Equilibrium electrochemistry of the bulk phase Faraday's laws of electrolysis. Electrolytic dissociation. Conductivity of electrolyte solutions. Activity and the activity coefficient of electrolyte solutions. Ionic strength. Debye–Hückel theory. Weak electrolytes and their dissociation. Theories of acids and bases. Autoprotolysis. pH. Hydrolysis of salts. Buffers. Sparingly soluble electrolytes. 9. Electrochemistry of equilibrium heterogeneous systems Electrochemical potential. Galvanic cells. The Nernst equation. Standard electrode potentials. Classification and examples of the individual groups of reversible electrodes. Ion-selective electrodes. Electrode kinetics. 10. Chemical kinetics Basic concepts. Rate equations of first- and second-order reactions. Determining the order of a reaction. Simultaneous reactions. Chain reactions. The effect of temperature on reaction rate. Collision theory. Activated-complex (transition-state) theory. Molecular dynamics. Homogeneous, heterogeneous, and enzymatic catalysis. 11. Chemistry of colloidal systems Classification and description of colloidal systems. The most important properties of colloidal solutions. Phase and molecular colloids. Emulsions. Aerosols.

---


- LESSON MAP

- 90 min · flipped classroom

- 11. Colloidal Systems — and a Final Map of the Course


- 0–5

- Entry ticket

- ABCD 0 — why the sky is blue.


- 5–15

- Anchor

- Slides 4–5, 10: the range of dispersions, surface-to-volume ratio, Brownian motion. Key idea of the lecture: at the colloidal scale, what matters most changes.


- 15–27

- Peer instruction I

- ABCD 1 (DLVO and coagulation).


- 27–47

- At the board

- Four groups: Stokes sedimentation, DLS, mayonnaise, capillarity in a sequoia.


- 47–52

- Break



- 52–64

- Dispersion systems in practice

- Slides 22–25: micelles, emulsions, foams, aerosols. Fast pace, application-focused.


- 64–70

- Peer instruction II

- ABCD 2 (CMC).


- 70–76

- Predict–verify

- Milk, dye, and dish soap — the Marangoni flow.


- 76–88

- Closing map of the course

- New slide: seven threads that ran through the course. Let students fill in where they saw each one.


- 88–90

- Exit ticket

- Three relations that kept recurring in the course.

- 35 slides in the show (19 original + 16 interactive). 7 original slides are hidden — they remain in the file, but the presentation skips them.

<!--
Lesson map. Leave it projected during the warm-up — students then know when voting happens and when it's time for the board.

CUTS — what's hidden and why (numbers refer to slides in the ORIGINAL lecture)
  2 — Syllabus and organization — repeats across all eleven decks; covering it once (lecture 1) is enough
  6, 8 — Duplicate within the same deck — three different classifications of dispersions back to back; by state of matter (7) and by structure (9) are enough
  14 — Derivation — belongs in pre-class prep, only the result is needed in class — elastic and viscous behavior in general; viscosity of liquids (15) stays
  20 — Detail or specialized method — self-study, no time in class — methods for measuring surface tension; capillary rise (19) stays for group S4
  12 — Detail or specialized method — self-study, no time in class — dialysis and electrodialysis as separation methods; osmotic pressure (11) stays
  18 — Duplicate within the same deck — introduction to surface tension; both the definition and the units are on 19

The final lecture ends with a course-wide closing map (an inserted slide). Leave those twelve minutes for it — it's the only place where the whole course comes together.

Hidden slides aren't deleted: during the live show you can jump to one with a right-click → Go to Slide, or make them visible again in Slide Sorter view (Hide Slide).

This slide and the other inserted interactive slides in this lecture were prepared with the assistance of artificial intelligence (Claude, Anthropic); the original lecture slides are unchanged.
-->

---


- ENTRY TICKET

- 4 min

- Why is the sky blue and the sunset red?



- A

- Air molecules absorb red light



- B

- Scattering grows as 1/λ⁴, blue scatters the most; at sunset the longer path removes the blue



- C

- Water vapor refracts light like a prism



- D

- Ozone is blue

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) Scattering grows as 1/λ⁴, blue scatters the most; at sunset the longer path removes the blue

ANSWER DIAGNOSIS
A — Absorption would color the sky a fixed hue regardless of viewing direction. Scattering, on the other hand, also explains why the sun itself looks yellow.
B (correct) — Correct. Rayleigh: I ∝ 1/λ⁴, so (650/450)⁴ = 4.4 times more for blue. At sunset the optical path is 10–40 times longer, and the blue is scattered out of the line of sight.
C — Refraction (dispersion) makes a rainbow, not the color of the whole sky. A rainbow also has a sharp spectrum; the sky doesn't.
D — Ozone really does absorb a little, which contributes to the color of twilight, but the main effect is Rayleigh scattering.

TAKEAWAY: The same law is behind the Tyndall effect, why fog is white (large droplets, Mie scattering, λ⁰), and how DLS measures particle size. Scattering is to colloids what spectroscopy is to molecules.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- Why is the sky blue and the sunset red?



- A

- Air molecules absorb red light
- WRONG. Absorption would color the sky a fixed hue regardless of viewing direction. Scattering, on the other hand, also explains why the sun itself looks yellow.



- B

- Scattering grows as 1/λ⁴, blue scatters the most; at sunset the longer path removes the blue
- CORRECT. Rayleigh: I ∝ 1/λ⁴, so (650/450)⁴ = 4.4 times more for blue. At sunset the optical path is 10–40 times longer, and the blue is scattered out of the line of sight.



- C

- Water vapor refracts light like a prism
- WRONG. Refraction (dispersion) makes a rainbow, not the color of the whole sky. A rainbow also has a sharp spectrum; the sky doesn't.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) Scattering grows as 1/λ⁴, blue scatters the most; at sunset the longer path removes the blue
-->

---


- ANSWER EXPLANATIONS

- 2/2

- Why is the sky blue and the sunset red?



- D

- Ozone is blue
- WRONG. Ozone really does absorb a little, which contributes to the color of twilight, but the main effect is Rayleigh scattering.


- TAKEAWAY
- The same law is behind the Tyndall effect, why fog is white (large droplets, Mie scattering, λ⁰), and how DLS measures particle size. Scattering is to colloids what spectroscopy is to molecules.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

## Review Chemical Kinetics

- rate of chemical reactions 𝒅𝒏 = −𝒌 ∙ 𝒏 ∙ 𝒅𝒕
  - decrease in reactant, or increase in product, over time
- reaction mechanism
  - transition state
    - Arrhenius equation
    - Eyring equation
- reaction rate
- equilibrium – kinetic definition
- Order of reaction – 0th, 1st, 2nd
- catalysis
  - on a solid phase
  - enzymatic

<!-- Source: Agarwal 2006, Microbial Cell Factories 5:2, DOI: 10.1186/1475-2859-5-2 (CC BY 2.0) -->
![](img/11_colloidal_systems/s07_img02.webp)

$$k = A e^{-\frac{E_a}{RT}}, \qquad k = \left(\frac{k_B T}{h}\right) e^{-\frac{\Delta G^\ddagger}{RT}}$$

---

## Classification of dispersions by the size of the dispersed particles

- Symbol d represents the size of particles in meters

- Degree of dispersity – 1/d – fine -> higher degree of dispersity
- Monodisperse – particles have the same size
- Paucidisperse – with several discrete sizes
- Polydisperse – particles have varying sizes (more common)

---

## Colloidal dispersions

- For a particle around 1 nm, approximately 30% of the molecules are on the surface
- – distinctive behavior of surface phenomena (adsorption, kinetics).
- Discrete arrangement of electronic levels (absorption, scattering, luminescence)

| $r$ (m) | $N$ | $V_1$ ($\text{m}^3$) | $V_{\text{total}} = \sum V_1$ ($\text{m}^3$) | $S_1$ ($\text{m}^2$) | $S_{\text{total}} = \sum S_1$ ($\text{m}^2$) |
| --- | --- | --- | --- | --- | --- |
| $10^{-2}$ | $1$ | $4.2\times 10^{-6}$ | $4.2\times 10^{-6}$ | $12.6\times 10^{-4}$ | $12.6\times 10^{-4}$ |
| $10^{-6}$ | $10^{12}$ | $4.2\times 10^{-18}$ | $4.2\times 10^{-6}$ | $12.6\times 10^{-10}$ | $12.6$ |
| $10^{-9}$ | $10^{21}$ | $4.2\times 10^{-27}$ | $4.2\times 10^{-6}$ | $12.6\times 10^{-16}$ | $12.6\times 10^{3}$ |

![](img/11_colloidal_systems/particle_size_distribution.png)

$$f_i(\ln d_i) = \frac{1}{\ln\sigma_g\sqrt{2\pi}} \exp\left[-\frac{1}{2}\left(\frac{\ln d - \ln\overline{d_g}}{\ln\sigma_g}\right)^2\right]$$

- Polydisperse colloidal systems:
- asymmetric log-normal distribution function fi:

---

## Classification of dispersion systems

- By number of molecules

- Molecular
  - analytical dispersions,
  - solutions of macromolecules
- Polymolecular
  - associative colloids,
  - lyophobic sols,
  - micelles

- By shape of particles

- globularly dispersed
  - with isometric particles
- laminarly dispersed
  - with anisometric particles, one dimension of which is an order of magnitude smaller than the others
- fibrillarly dispersed
  - with anisometric particles, one dimension of which is an order of magnitude larger than the others

---

## Classification and description of colloidal systems by state of matter

- the dispersion medium (dispersum) – continuous phase
- the disperse phase (dispergens) – the dispersed phase

| Dispersion medium | Disperse phase | Colloidal dispersion |
| --- | --- | --- |
| Gas | Gas | (no colloid formed) |
| Gas | Liquid | Aerosols |
| Gas | Solid | Aerosols |
| Liquid | Gas | Foams |
| Liquid | Liquid | Emulsions |
| Liquid | Solid | Lyosols |
| Solid | Gas | Solid foams |
| Solid | Liquid | Solid emulsions |
| Solid | Solid | Solid sols |

- Kvítek, Panáček – Základy koloidní chemie 2007 Labík, VŠCHT

![](img/11_colloidal_systems/foam_and_emulsion.png)

---

## Classification of dispersion systems

- Lyosols (solid in liquid)
  - Lyophobic systems
    - sharply defined phase boundary
    - Inorganic, thermodynamically unstable
    - With water => hydrophobes
    - With organics => organosol
  - Lyophilic systems
    - Diffuse boundary
    - Macromolecules – spontaneous, thermodynamically stable
    - With water => hydrophiles
  - Associative colloidal systems
    - By joining into structures => gels

---

## Classification of dispersion systems by the structure of the disperse phase

- Sols
  - systems with the disperse phase in the form of particles
- Gels
  - systems with a continuous spatial network

![](img/11_colloidal_systems/gel_structures.png)

![](img/11_colloidal_systems/agi_double_layer.png)

---

## Kinetic properties of colloidal systems – Brownian motion and diffusion

- Brownian motion
  - Motion resulting from collisions of moving particles
- Diffusion
  - Fick's first law
  - The Einstein equation
  - Einstein–Smoluchowski

<!-- Source: Own schematic (molecular collisions) -->
![](img/11_colloidal_systems/s14_img12.png)

$$\frac{dn}{dt} = -S\,D\,\frac{dc}{dx}$$

<!-- Source: Own schematic (Brownian random walk) -->
![](img/11_colloidal_systems/s14_img14.png)

$$D = \frac{kT}{B}, \qquad \bar{\Delta} = \sqrt{\frac{kT\,\Delta t}{3\pi\eta r}}, \qquad B = 6\pi\eta r$$

---

## Osmosis – osmotic pressure

- Across a semipermeable membrane
- The van't Hoff equation ( true solutions)
- For colloids
  - number of particles per volume
  - Mass per volume
- Depends on particle size
  - Very sensitive

$$\pi = cRT, \qquad \pi = \nu\frac{RT}{N_A}, \qquad \pi = \frac{w}{M}RT$$

$$\frac{\pi_1}{\pi_2} = \frac{\nu_1}{\nu_2} = \frac{c / \left(\frac{4}{3}\pi r_1^3 \rho\right)}{c / \left(\frac{4}{3}\pi r_2^3 \rho\right)} = \frac{r_2^3}{r_1^3}$$

---

## Applications of osmosis

- Determination of particle size
- Separation methods
  - Dialysis
    - separation across a semipermeable membrane – dialyzer
  - Electrodialysis
    - Accelerating separation of ions using an electric field
  - Ultrafiltration, microfiltration
- electrofiltration.

---


- CLICKERS · PEER INSTRUCTION

- 6 min

- We add 1 M NaCl dropwise to a stable gold sol (ruby red). What happens, and why?



- A

- Nothing, NaCl doesn't react with colloidal gold



- B

- The sol coagulates, because the electrolyte compresses the electric double layer



- C

- The sol stabilizes, ions coat the particles



- D

- The gold dissolves, forming chloro complexes

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) The sol coagulates, because the electrolyte compresses the electric double layer

ANSWER DIAGNOSIS
A — It really doesn't react chemically — and yet it destroys the sol. That's the point: stability here is physical, not chemical.
B (correct) — Correct. The Debye length falls as 1/√I; the DLVO repulsive barrier drops and the van der Waals attraction wins. The color shifts to blue (aggregates) or gray.
C — The opposite effect. Stabilization needs a steric layer (a polymer, citrate), not an indifferent electrolyte.
D — Dissolution would need an oxidizing agent (aqua regia). NaCl alone isn't enough.

TAKEAWAY: This directly continues Debye–Hückel from lecture 7 and the electric double layer from lecture 9. Ionic strength changed activity coefficients there; here it changes the stability of the dispersion — the same physics, a different consequence.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- We add 1 M NaCl dropwise to a stable gold sol (ruby red). What happens, and why?



- A

- Nothing, NaCl doesn't react with colloidal gold
- WRONG. It really doesn't react chemically — and yet it destroys the sol. That's the point: stability here is physical, not chemical.



- B

- The sol coagulates, because the electrolyte compresses the electric double layer
- CORRECT. The Debye length falls as 1/√I; the DLVO repulsive barrier drops and the van der Waals attraction wins. The color shifts to blue (aggregates) or gray.



- C

- The sol stabilizes, ions coat the particles
- WRONG. The opposite effect. Stabilization needs a steric layer (a polymer, citrate), not an indifferent electrolyte.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) The sol coagulates, because the electrolyte compresses the electric double layer
-->

---


- ANSWER EXPLANATIONS

- 2/2

- We add 1 M NaCl dropwise to a stable gold sol (ruby red). What happens, and why?



- D

- The gold dissolves, forming chloro complexes
- WRONG. Dissolution would need an oxidizing agent (aqua regia). NaCl alone isn't enough.


- TAKEAWAY
- This directly continues Debye–Hückel from lecture 7 and the electric double layer from lecture 9. Ionic strength changed activity coefficients there; here it changes the stability of the dispersion — the same physics, a different consequence.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

## Sedimentation

- Balance of gravity, buoyancy, and drag
- Sedimentation
- Centrifugation (adds centrifugal force)

$$F_g = F_{\text{buoy}} + F_{\text{vis}}, \qquad \frac{4}{3}\pi r^3(\rho - \rho_0)g = 6\pi\eta r v \implies v = \frac{2r^2(\rho - \rho_0)g}{9\eta}$$

$$v_{\text{dif}} = -\frac{D}{c}\frac{dc}{dx}, \qquad \ln\frac{c_2}{c_1} = \frac{v_i g}{kT}(\rho - \rho_0)(h_1 - h_2)$$

---

## Rheological properties of colloidal systems

- Rheology – the flow and deformation of matter under external mechanical forces
- Elastic behavior
  - F=0 => return to the original state
- Viscous behavior
  - Matter flows, F=0 => flow stops
- Viscoelastic behavior
  - The material's response depends on the duration of the applied force


---

## Viscosity of liquids

- Newton's law of viscous flow
- Large particles change this:
  - Relative viscosity
  - Intrinsic viscosity
    - η – dynamic viscosity,
    - η0 – viscosity of the pure dispersion medium
    - w2 – mass concentration of the disperse phase
  - Used e.g. to find polymer M


<!-- Source: Own schematic (laminar flow cylinders) -->
![](img/11_colloidal_systems/s22_img26.png)

<!-- Source: Own schematic (laminar velocity profile) -->
![](img/11_colloidal_systems/s22_img27.png)

$$F = -\eta \cdot S \cdot \frac{dv}{dx}, \qquad \eta_{\text{rel}} = \frac{\eta}{\eta_0}, \qquad [\eta] = \lim_{w_2 \to 0}\eta_{\text{red}} = \lim_{w_2 \to 0}\eta_{\text{inh}} = K\,(M_{\text{rel}})^a$$

---

## Optical properties

![](img/11_colloidal_systems/turbidity_vs_radius.png)

- Absorption
  - The Lambert–Beer law
  - Optical activity
- Scattering of radiation
  - The Tyndall effect
  - Induction of an electric dipole in the particle
  - Turbidity (τ)

$$A = -\log\frac{I}{I_0} = \varepsilon c d, \qquad -\log\frac{I}{I_0} = \tau d$$

![](img/11_colloidal_systems/tyndall_effect.png)

---

## Static vs. dynamic light scattering

- Static light scattering increases with
  - decreasing wavelength ($\sim 1/\lambda^4$)
  - increasing colloidal particle size ($\sim R^6$)
- Diffusive motion of the particle = fluctuation in scattering = size of the particle
- => Dynamic light scattering
- Characterization of the polydispersity of colloids

---

## Thermodynamics of colloidal systems – surface tension

- Units: J m-2 = N m-1
- Surface tension
  - work needed to transport molecules to the surface of a liquid.

Extended combined formulation of the 1st and 2nd laws of thermodynamics:

$$dU = T\,dS - p\,dV + \gamma\,dA, \qquad \gamma = \left(\frac{\partial U}{\partial A}\right)_{V,T}$$

where $\gamma$ is surface tension.

<!-- Source: Own schematic (surface vs. bulk intermolecular forces) -->
![](img/11_colloidal_systems/s25_img40.png)

---

## Surface tension

- Capillary rise
- non-wetting

- Formation of drops and bubbles
- The Laplace–Young equation
- The Kelvin equation

![](img/11_colloidal_systems/capillary_rise.png)

$$h = \frac{2\gamma\cos\theta}{\rho g r}$$

![](img/11_colloidal_systems/laplace_young_bubbles.png)

$$\Delta p = \frac{2\gamma}{r}, \qquad \ln\frac{p_r}{p_\infty} = \frac{2\,V_m(\ell)\,\gamma}{R T r}$$

---

## Surface tension – measurement

- capillary rise
- analysis of the profile of drops and bubbles
- detachment methods
- the oscillating-drop method

---

## Stability of colloidal particles

- Coagulation
  - DLVO theory
    - Neutralization coagulation
      - Adsorption phenomena of counterions
    - Concentration coagulation
      - Compression of the electric double layer after adding electrolyte
      - Decrease in $\zeta$-potential (interaction of particles with the electric field)

- flocculation

- coagulation

---


- AT THE BOARD · GROUP WORK

- 13 min work + 7 min presenting

- Four groups, each with a number to calculate and a question about why it matters.



- S1 — Why colloids don't sediment

- Calculate the Stokes sedimentation velocity and the time to fall 10 cm for a particle 1 µm and 1 mm in diameter (Δρ = 1000 kg m⁻³, η = 10⁻³ Pa s). Compare with Brownian motion.



- S2 — DLS: size from diffusion

- DLS measures D = 4.4·10⁻¹¹ m² s⁻¹ in water at 25 °C. Determine the hydrodynamic radius from the Einstein–Stokes equation. What all does “hydrodynamic” mean here?



- S3 — Mayonnaise

- Mayonnaise is an oil-in-water emulsion, ≈ 75% oil. Propose what stabilizes it and why it breaks if you pour in the oil too fast. How does HLB relate to the type of emulsion?



- S4 — How a sequoia pulls water up 100 m

- Calculate the capillary rise in xylem 100 µm in diameter (σ = 0.0728 N/m, θ ≈ 0). Is that enough for 100 m? If not, what mechanism does it, and what pressure does it need?

- Set up the groups beforehand. Each group writes its working on the board, not just the result — the final oral exam asks specifically about the working.

<!--
SOLUTIONS AND NOTES FOR THE INSTRUCTOR

S1 — Why colloids don't sediment
  v = 2r²Δρg/(9η). r = 0.5 µm: v = 5.5·10⁻⁷ m/s → 51 hours. r = 0.5 mm: v = 0.55 m/s → 0.18 s. Six orders of magnitude. What's more, for the 1 µm particle the mean Brownian displacement over 51 h is comparable to 10 cm, so sedimentation drowns in diffusion. Hence the need for centrifugation (adds 10⁴–10⁵ g).

S2 — DLS: size from diffusion
  r = kBT/(6πηD) = (1.381·10⁻²³·298)/(6π·10⁻³·4.4·10⁻¹¹) = 5.0 nm. “Hydrodynamic” means including the solvation shell and without assuming a spherical shape — for an elongated particle you get the equivalent sphere that diffuses at the same rate. That's why DLS systematically overestimates the size of fibrous particles.

S3 — Mayonnaise
  Lecithin from egg yolk stabilizes it — an amphiphile that sits at the interface and lowers the interfacial tension, plus steric and electrostatic repulsion between droplets. When oil is poured too fast, there isn't enough emulsifier for the newly created surface (surface grows as 1/r), the droplets merge, and the phases invert. HLB > 10 gives oil-in-water, HLB < 6 gives water-in-oil — which is why mayonnaise uses lecithin and margarine uses monoglycerides.

S4 — How a sequoia pulls water up 100 m
  h = 2σ/(ρgr) = 2·0.0728/(1000·9.81·5·10⁻⁵) = 0.30 m. Not even close to half a meter. The real mechanism is cohesion-tension: evaporation from the leaves creates a negative pressure (tension) in the xylem down to about −2 MPa, which pulls the water up like a rope. So the water in the xylem isn't pushed, it's pulled, and cohesive forces hold it together. Capillarity's job is only to keep the column from detaching from the walls.

Organization: 4 groups of 3–5 students, each gets a card with its own task. Circulate and ask “why”, don't correct right away. Presenting: 90–120 s per group, the person who didn't write speaks.
-->

---

## Micelle formation

- CMC – critical micelle concentration
  - Minimum concentration of a surface-active substance (e.g. lipids)

![](img/11_colloidal_systems/cmc_properties.png)

![](img/11_colloidal_systems/detergency_mechanism.png)

---


- CLICKERS · PEER INSTRUCTION

- 5 min

- We add a surfactant to water. Above the critical micelle concentration (CMC), adding more:



- A

- keeps lowering the surface tension, linearly



- B

- forms micelles; the surface tension barely changes anymore



- C

- raises the surface tension back up



- D

- changes nothing, the solution is saturated

- First on your own (1 min) → vote with your card → convince your neighbor in a pair discussion → vote again.

<!--
CORRECT: B) forms micelles; the surface tension barely changes anymore

ANSWER DIAGNOSIS
A — True below the CMC, not above it. The surface is already occupied, and new molecules have nowhere left to go on it.
B (correct) — Correct. Above the CMC the monomer concentration stays almost constant, and the excess goes into micelles. Hence the characteristic kink in the σ vs log c plot — and that's how the CMC is measured.
C — The surface tension doesn't rise; that would require removing surfactant.
D — The solution isn't saturated — micelles are thermodynamically stable, this is self-assembly, not a phase separating out.

TAKEAWAY: That kink is also why detergent doesn't wash any better past a certain dose. And why micelles are used as nanoreactors: they form a hydrophobic pocket whose internal concentration doesn't depend on the overall dilution.

Procedure: if 30–70% answer correctly, move into pair discussion. Below 30%, go back to the anchor; above 70%, just briefly justify the answer and move on.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- 1/2

- We add a surfactant to water. Above the critical micelle concentration (CMC), adding more:



- A

- keeps lowering the surface tension, linearly
- WRONG. True below the CMC, not above it. The surface is already occupied, and new molecules have nowhere left to go on it.



- B

- forms micelles; the surface tension barely changes anymore
- CORRECT. Above the CMC the monomer concentration stays almost constant, and the excess goes into micelles. Hence the characteristic kink in the σ vs log c plot — and that's how the CMC is measured.



- C

- raises the surface tension back up
- WRONG. The surface tension doesn't rise; that would require removing surfactant.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) forms micelles; the surface tension barely changes anymore
-->

---


- ANSWER EXPLANATIONS

- 2/2

- We add a surfactant to water. Above the critical micelle concentration (CMC), adding more:



- D

- changes nothing, the solution is saturated
- WRONG. The solution isn't saturated — micelles are thermodynamically stable, this is self-assembly, not a phase separating out.


- TAKEAWAY
- That kink is also why detergent doesn't wash any better past a certain dose. And why micelles are used as nanoreactors: they form a hydrophobic pocket whose internal concentration doesn't depend on the overall dilution.

<!--
Continuation of the answer explanations — see the speaker notes on the previous slide.
-->

---

## Emulsions

- Colloidal systems with a liquid dispersion medium and a liquid disperse phase
- Immiscible liquids
  - Direct emulsions (oil in water) (the more polar phase is the dispersion medium)
  - Inverse emulsions (water in oil)
- Stabilization with an emulsifier


---

## Foams

- Colloidal systems with a liquid dispersion medium and a gaseous disperse phase
- highly concentrated dispersions of gases (most often air) in a liquid
- stable foam, it is necessary to use so-called foaming agents (foam-forming agents)
- The collapse of foams is the result of several processes:
- 1) decrease in thickness and the subsequent rupture of the liquid film,
- 2) transfer of gas from small bubbles into larger ones,
- 3) drainage of the dispersion medium due to gravity,
- 4) destruction of the upper layers of the foam, which are in contact with the external environment, due to evaporation of the dispersion medium.


---

## Aerosols

- Colloidal systems with a gaseous dispersion medium
- thermophoresis – movement of aerosol particles in the direction of decreasing temperature
- photophoresis – Movement of particles under illumination from one side – Photophoretic phenomena are significant for the movement of atmospheric aerosols (clouds)
- Thermal precipitation = deposition of aerosol particles on cold surfaces
- The stability of aerosols can be reduced by so-called humidification of the aerosols


---


- PREDICT → VERIFY

- vote BEFORE calculating

- We add a drop of dye to milk, then a drop of dish soap. What happens to the dye?



- A

- Nothing, dish soap is just soap



- B

- The dye shoots away from the point of contact



- C

- The dye is pulled toward the soap



- D

- The milk curdles


- VERIFICATION
- Marangoni flow: a gradient in surface tension sets the liquid moving from low-σ regions toward high-σ regions. The soap locally drops σ from 0.05 to 0.03 N/m.

<!--
CORRECT: B) The dye shoots away from the point of contact

SOLUTION AND COMMENTARY
The dye flies outward because the surface itself pulls it away: the liquid flows from the low-tension region (at the soap) toward the high-tension region. The same effect produces the “tears of wine” in a glass and drives foam collapse. At the same time, the soap breaks up the fat droplets in the milk (which is why it keeps moving longer on whole milk than on skim) — emulsion, double layer, surface tension, everything from today's lecture at once.

Procedure: vote first, without calculating (30 s), write the vote tally on the board. Then work it out together and go back to the tally — the strongest moment of the class is when most students saw they were wrong, and know exactly why.

The next slide explains every option (colors match the voting cards).
-->

---


- ANSWER EXPLANATIONS

- We add a drop of dye to milk, then a drop of dish soap. What happens to the dye?



- A

- Nothing, dish soap is just soap
- WRONG. Detergent is not “just soap” but a surfactant: it locally lowers the surface tension from ≈ 0.05 to 0.03 N/m, and that sets the liquid in motion.



- B

- The dye shoots away from the point of contact
- CORRECT. Marangoni flow drives liquid from low σ (at the detergent) toward high σ and carries the dye along.



- C

- The dye is pulled toward the soap
- WRONG. Reversed. The flow runs from the region of low σ, i.e. away from the detergent, not toward it.



- D

- The milk curdles
- WRONG. Detergent does not curdle milk. It changes the surface tension and disrupts fat droplets, but it does not cause coagulation.

<!--
EXPLANATION FOR THE PREVIOUS SLIDE — show it after the second vote and go through each option: why it is right or wrong. Start with the most popular wrong answer; that's where students learn the most.

CORRECT: B) The dye shoots away from the point of contact
-->

---


- INTEGRATION BRIDGE

- Closing Map: Seven Threads Across the Course (1/2)

- Physical chemistry isn't eleven topics, but a handful of relations wearing eleven costumes. Let students fill in where they saw each one.


- ΔG = ΔH − TΔS → ΔrG° = −RT ln K → ΔrG° = −zFE°
- one quantity, three instruments
- → lectures 4, 7, 9


- μi(α) = μi(β) and Σνiμi = 0
- the same equilibrium condition, just phase vs. chemical
- → lectures 5 and 7


- The inverse temperature ΔH/ΔS
- the phase-transition point = the temperature where K = 1
- → lectures 4, 5, 7


- Boltzmann → Arrhenius → occupation of the conduction band
- one exponential, three phenomena
- → lectures 2, 4, 10

- Last question on the cards: which of these threads would you use for the question “why does the Haber–Bosch process run at 200 bar”? (more than one answer is right)

<!--
COMMENTARY
For the final oral exam you don't need eleven unrelated chapters, just the ability to say which of these seven threads a given question sits in — and where in it to derive the rest from.

QUESTION FOR THE CLASS
Last question on the cards: which of these threads would you use for the question “why does the Haber–Bosch process run at 200 bar”? (more than one answer is right)

Leave this slide projected longer and ask students where they've seen each relation before. The goal isn't to lecture, but to let them piece it together.
-->

---


- INTEGRATION BRIDGE

- Closing Map: Seven Threads Across the Course (2/2)

- Physical chemistry isn't eleven topics, but a handful of relations wearing eleven costumes. Let students fill in where they saw each one.


- Thermodynamics versus kinetics
- diamond, Haber–Bosch, overpotential, catalysis
- → lectures 7, 9, 10


- Photon energy → Lambert–Beer → semiconductor Eg → Rayleigh
- radiation as both probe and reagent
- → lectures 2, 10, 11


- Partition equilibrium
- extraction, chromatography, zone refining, adsorption
- → lectures 4, 6, 11

- Last question on the cards: which of these threads would you use for the question “why does the Haber–Bosch process run at 200 bar”? (more than one answer is right)

<!--
Continuation of the bridge — the commentary and the question for the class are in the speaker notes on the first slide of this activity.
-->

---

## Conclusion

- Colloidal substances have interesting properties
  - Kinetic
  - Optical
  - Electrical
  - Separation

---


- EXIT TICKET

- 10 min

- Write it on a card, hand it in on your way out. No name.



- 1

- Write down three relations that kept recurring for you in this course.



- 2

- Pick one question from the SZZ syllabus and write which relation you'd start deriving it from.



- 3

- What would you change about the course?


- FOR NEXT TIME
- For the colloquium: go back through the summary slides of all eleven lectures and the self-tests from the pre-class packets. The oral exam follows the placement test — prepare one worked example for each of the seven threads.

<!--
Go through the cards the same day — the third question is diagnostic, not a courtesy. Whatever comes up twice belongs at the start of next class as a two-minute fix.

ASSIGNMENT FOR NEXT TIME
For the colloquium: go back through the summary slides of all eleven lectures and the self-tests from the pre-class packets. The oral exam follows the placement test — prepare one worked example for each of the seven threads.
-->
