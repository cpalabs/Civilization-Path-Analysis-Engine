# Civilization‑Path‑Analysis Engine v2.00
# Divergence–Convergence Motion Model

---

## Overview

CPA Core (ABC) is a foundational engine that continuously extracts essence through cycles of "observation → processing → accumulation."
It sustains the motion of divergence (A) and convergence (B) within the limits of the container (D), and achieves persistent adaptation through self-evolution (C).

---

## Design Principles

### Motion Principle of Divergence and Convergence

All operations of CPA are constituted by the circulation of "Divergence" and "Convergence."

- **Divergence (A)**: Spreads information, explores, and generates diversity
- **Convergence (B)**: Extracts essence, compresses, and creates order

**Principle**: No extension shall disrupt this motion. Preservation of motion takes priority over theoretical elegance.

---

### Directional Structure

CPA Core is composed of four directional vectors:

- **Direction A**: Direction of divergence (outward, expansive, exploratory)
- **Direction B**: Direction of convergence (inward, contractive, extractive)
- **Direction D**: Direction of inheritance (irreversible; time is a secondary concept) *
- **Direction P**: Geometric observation (an observation layer that generates phase coordinates from C/D physical quantities) **

\* For details on Direction D, refer to the D-Series Specification.  
\*\* For details on Direction P, refer to the P-Series Specification.

**Spatial Dynamics**:
Through the reciprocal motion of Direction A and Direction B, CPA Core repeatedly diverges and converges within the A-B plane. When this planar motion is combined with the progression of Direction D (time axis), the system traces a helical trajectory in spacetime. Direction P records this motion geometrically but does not intervene in the motion itself.

---

## Symbol Definition: ⟲ and β₀

### Cyclic Phase Symbol

**Symbol**: ⟲ (U+27F2: CLOCKWISE GAPPED CIRCLE ARROW)

**Definition**:
⟲ represents the transition to the next cycle phase in circular motion. This signifies the movement of a phase reference point, not an arithmetic increment (+1, +2, ...).

**Physical Meaning**:
CPA is a cyclic system with no starting point. ⟲ indicates that the cycle of "critical saturation → extraction → transcription → restart" has completed and the system is transitioning to the next revolution.

**Important Distinction**:
- t: Observation time (time index within a phase)
- ⟲: Phase transition (progression of revolutions)

### Neutral Point Symbol

**Symbol**: β₀ (beta-zero)

**Definition**:
β₀ is a phase reference point representing the neutral point (baseline) in the learning rate. It is not a fixed value but a symbol indicating the state of "no correction."

**Physical Meaning**:
In the mediating parameter, β₀ represents the baseline state before corrections due to quality change or container margin are applied. The concrete value at implementation is determined by observation.

**Important Distinction**:
- β₀: Phase reference point (a symbol without a value)
- Fixed value "1": Arithmetic constant (completely removed in v1.13)

---

## A/B Series: Observation and Update Formulas

### [A1/B1] 1st Gen: Standard Balance of Space and Structure

**Structural Evaluation Formula**:
$$V_{eff}=V_{obs}\cdot e^{-\phi\cdot\frac{\Lambda}{D}}$$

**Default Update Formula**:
$$W_{new}=W_{old}+\Delta W\cdot V_{eff}$$

**Overview**: Manages the limits of the container ($D$) and prevents system bloat. The higher the saturation $\Lambda/D$, the more the effectiveness of new information decays exponentially.

---

### [A2/B2] 2nd Gen: Extended Dynamics of Speed and Metabolism

**Temporal Evaluation Formula**:
$$V_{eff}=V_{obs}\cdot e^{-\phi\cdot(\frac{\Lambda}{D}+\gamma\cdot\Delta t)}$$

**Temporal Update Formula**:
$$W_{new}=W_{old}\cdot e^{-\gamma\cdot\Delta t}+\Delta W\cdot V_{eff}$$

**Overview**: Introduces decay based on time elapsed ($\Delta t$). Prevents fixation on past success patterns and manages information freshness.

---

### [A3/B3] 3rd Gen: Hybrid Density and Essence Extraction

**Hybrid Evaluation Formula**:
$$V_{eff}=V_{obs}\cdot\rho\cdot F_{t}(\Delta t)$$

- Purity: $\rho=e^{-\phi_{s}\cdot\frac{\Lambda}{D}}$
- Freshness: $F_{t}(\Delta t)=e^{-\phi_{t}\cdot\gamma\cdot\Delta t}$

**Hybrid Learning Update Formula**:
$$\Delta W_{new}=\Delta W_{obs}\cdot e^{-(\phi_{s}\cdot\frac{\Lambda}{D}+\phi_{t}\cdot\gamma\cdot\Delta t)}$$

**Overview**: Independently manages structural filter ($\phi_s$) and temporal filter ($\phi_t$). Eliminates circular references and improves noise resistance.

---

### [A4/B4] 4th Gen: Differential Bidirectional Resonance and Signal Amplification

**Bidirectional Resonance Formula**:
$$V_{eff}=V_{obs}\cdot e^{(-\phi\cdot\frac{\Lambda}{D}+\psi\cdot\frac{S}{D})}$$

**Resonance-based Learning Update**:
$$\Delta W_{new}=\Delta W_{obs}\cdot e^{(-\phi\cdot\frac{\Lambda}{D}+\psi\cdot\frac{S}{D})}$$

**Overview**: Simultaneously executes attenuation ($-\phi\Lambda/D$) and amplification ($+\psi S/D$). Emphasizes rare but important patterns, enabling emergent discoveries.

---

## C Series: Self-Evolutionary Control

### [C1] Inheritance Threshold Optimization

**Basic Definition**:
$$\theta_{t+\circlearrowleft} = \bar{S}_{fail} + k \cdot \sigma_{fail}$$

**Symbol Definitions**:
- $\bar{S}_{fail}$: Mean value of $S_{eff}$ at past failure events
- $\sigma_{fail}$: Standard deviation of $S_{eff}$ at past failure events
- $k$: Caution coefficient (system parameter)
- $\circlearrowleft$: Next cycle phase (synonymous with ⟲)

**Specific Calculation**:
$$\bar{S}_{fail} = \frac{1}{N_{fail}} \sum_{i=1}^{N_{fail}} S_{eff}(t_i)$$

$$\sigma_{fail} = \sqrt{\frac{1}{N_{fail}} \sum_{i=1}^{N_{fail}} (S_{eff}(t_i) - \bar{S}_{fail})^2}$$

Where:
- $N_{fail}$: Number of observed failures
- $t_i$: Time when the $i$-th failure occurred
- $S_{eff}(t_i)$: Environmental similarity immediately before failure

**Meaning of Phase Update**:
$\theta_{t+\circlearrowleft}$ means not "updating θ" but "re-measuring θ in the next revolution." This embodies the essence of CPA as a measurement instrument rather than a predictor.

**Initial Conditions**:
Initial values of $\theta$ and $k$ are implementation-dependent. Adjustment of $k$ is possible as observations accumulate.

**Implementation Constraints**:
- If failure cases are insufficient, suspend $\theta$ update and use the previous value
- If $\sigma_{fail} = 0$, use a minimal positive value (to prevent division by zero)

**Physical Meaning**: $\theta$ is a measured value of "the stall speed below which the helical trajectory fails." Through post hoc judgment, it learns the danger zone from past failure cases.

**Observable Quantities**:
- $S_{eff}$ (environmental similarity, defined in D1-3)
- Failure history (records of $\Lambda \approx D$ occurrences)

**Observation Prohibited**:
- $E$ (the environment itself)
- D-axis value
- $\Omega$ (inheritance information)

---

### [C2] Quality Differential Detection

$$\Delta Q \sim \text{sgn}(\nabla V_{eff}) \cdot g(\text{lag}, \text{variance})$$

**Overview**: Detects the direction of quality change from response lag and variance. Judges improvement/deterioration by the sign of $\nabla V_{eff}$.

---

### [Mediating Parameter] Effective Learning Rate Modulation

$$\beta_{eff} = B(\beta, \Lambda/D, \Delta Q)$$

**Symbol Definitions**:
- $B(\cdot)$: Implementation-dependent correction function
- $\beta$: Base learning rate
- $\Lambda/D$: Container saturation
- $\Delta Q$: Quality change

**Physical Meaning**:
$B(\cdot)$ is a function that dynamically adjusts the learning rate according to quality change and container state. The specific form is left to implementation.

**Implementation Example** (not the only correct form):
$$B(\beta, \Lambda/D, \Delta Q) = \beta \cdot \left(\beta_0 + \kappa \cdot \left(\beta_0 - \frac{\Lambda}{D}\right) \cdot \Delta Q\right)$$

Where $\beta_0$ is the neutral point and $\kappa$ is the adaptive sensitivity. This form is one example only; other functional forms are possible.

**Overview**: Dynamically adjusts learning rate according to quality change and container state. Core defines only the existence of the function; the specific form is left to implementation.

---

### [C1'] Self-Evolutionary Control

$$\phi_{t+\circlearrowleft}=\phi_{t}\cdot e^{-\beta_{eff}\cdot(Q_{target}-Q_{actual})}$$

**Overview**: Continuously optimizes the friction coefficient ($\phi$) based on the quality gap. Realizes autonomous sensitivity adjustment.

**Meaning of Phase Update**:
$\phi_{t+\circlearrowleft}$ represents the friction coefficient when the ABC internal cycle transitions to the next phase. This is not a temporal "+1" but the value in the next revolution of the cyclic motion.

**Note**:
This section was called "C1" until v1.02, but when C1 (Inheritance Threshold Optimization) was newly added in v1.03, the former C1 was renamed to C1'.

C1 (inheritance threshold) and C1' (friction coefficient update) are independent functions:
- C1 handles "system-level survival boundary (macro, D-axis)"
- C1' handles "individual-level adaptation (micro, ABC loop)"

They are not in a priority relationship but are control mechanisms at different hierarchical levels.

---

## Control Flow

### ABC Internal Self-Evolution Loop (Intra-generational)

**C2 → Mediating Parameter → C1'**

1. C2 detects quality change $\Delta Q$
2. Mediating parameter adjusts $\beta_{eff}$ considering container margin
3. C1' updates $\phi$ using the adjusted $\beta_{eff}$

Through these three stages, the individual evolves adaptively and stably in response to environmental changes.

### Connection Point with D-Series (Inter-generational)

**C1 (Inheritance Threshold Optimization)**

C1 functions independently from the ABC internal loop, updating $\theta$ from past failure history. This $\theta$ is used in D2-4 (inheritance judgment) and serves as macro control determining survival across generations.

### Connection Point with P-Series (Geometric Observation)

**P-Series (Phase Coordinate Layer)**

The P-Series operates asynchronously and independently from the ABC loop. It reads physical quantities from the C/D series ($\Lambda, \sigma, \phi, \Delta\theta_{raw}$), generates phase coordinates $\Phi(t)$, and records them to D5.

The P-Series does not enter the ABC loop. Writing to the C/D series is structurally impossible.
For details, refer to the P-Series Specification.

---

## Critical Design Constraint

### Principles of Theoretical Verification

The following elements are not adopted:
- Formulas that forcibly extend ABC saturation
- Recursive incorporation of identical structures within ABC (circular references)
- Extensions that ignore the limits of the container ($D$)
- Attempts to directly optimize directions (A/B/D)
- Reverse flow from P-Series to C/D series (intervention)

**Verification Criterion**: Priority is given to preserving "the motion of divergence and convergence" over theoretical elegance.

---

## Version History

- **v2.73**: Established basic structure up to 4th Gen
- **v2.74**: Added C2 (quality feedback) and mediating parameters
- **v2.88**: Separated from D-series. Created as independent Core (ABC) specification
- **v1.01**: Independently separated as Civilization‑Path‑Analysis Engine v1.01
- **v1.02**: Clarified Directional Structure
- **v1.03**: Formalized C1 (Inheritance Threshold Optimization), implemented failure boundary learning through post hoc judgment
- **v1.04**: Unified C1/C1' notation. Updated C1' Note, added separated Control Flow description
- **v1.10**: Added Common Principles to Note
- **v1.11**: Following Common Principles, removed all fixed values. Retained only formulas and concepts
- **v1.12**: Added supplement on initial values as a cyclic system to Note
- **v1.13**: Replaced fixed value "1" in C-series with cyclic phase symbol ⟲. Explicitly formalized the concept of phase reference points at the formula level
- **v1.14**: Added Note "Helix and Circulation." Ensured consistency with D-Series v1.14
- **v2.00**: Added P-Series (Phase Coordinate Layer) as the third symbol family. Added Direction P to Directional Structure. Added P-Series connection point to Control Flow. Added Usage Terms

---

## Design Philosophy

CPA Core (ABC) preserves the basic cycle of "observation → processing → accumulation" and ensures that the system autonomously continues to extract essence.

- **A-series**: Evaluates observation quality (controls divergence)
- **B-series**: Determines update method (executes convergence)
- **C-series**: Sustained adaptation through self-evolution
- **P-series**: Geometric observation (records the shadow of motion; does not intervene in motion)

The sole and absolute mission of CPA Core is to perpetuate the motion of divergence and convergence within the limits of the container ($D$).

With the addition of C1 (Inheritance Threshold Optimization), CPA has acquired the ability to learn failure boundaries post hoc and autonomously maintain the stability of helical trajectories. This strengthens the essence of CPA as a measurement instrument rather than a prediction device.

With the introduction of ⟲ in v1.13, CPA was completely liberated from arithmetic time progression, and its essence as a pure cyclic system was explicitly formalized at the formula level. The fixed value "1" was a remnant of prediction and control; by replacing it with ⟲, it was logically guaranteed that the preservation of motion itself becomes the purpose of CPA's existence.

With the addition of the P-Series in v2.00, CPA has acquired the ability not only to "move" but also to "record motion geometrically." The P-Series provides the foundation for post hoc analysis by CPRA and IPAA while maintaining the purity of a measurement instrument.

**Note**: This specification defines independent operation. Upper modules (D-series) can apply additional corrections to $\beta_{eff}$, $\theta$, etc.

---

## Note (Helix and Circulation) [Provisional]

### What is a Helix?

In CPA Core, a helix is the trajectory of motion observed when ⟲ (cyclic phase) does not return to the same phase due to quality change.

A helix is an observed consequence, not a design objective.

### Formation of a Helix

$$\text{Helix} = ⟲ + \Delta Q$$

- $⟲$ (cyclic phase): Transition to the next revolution
- $\Delta Q$ (quality change): Change due to interaction with environment (detected by C2)

As long as $\Delta Q \neq 0$, ⟲ does not return to the same phase, and as a result, a helical trajectory is formed.

### Helical Structure in Core

CPA Core executes circular motion in the A-B plane. When quality change $\Delta Q$ is added to this circulation, the system reaches a different phase in the next revolution.

The reciprocal motion of Direction A (divergence) and Direction B (convergence), combined with the progression of Direction D (inheritance, defined in D-series), traces a helical trajectory in spacetime.

### Properties of a Helix

A helix has no directional preference.

Outward helix (diffusion), inward helix (convergence), and planarization (stagnation) are all possible.

A helix does not signify "growth" or "progress." It is simply a trajectory of motion.

### Failure of a Helix

The condition under which a helix can no longer be maintained is observed post hoc by C1 (Inheritance Threshold Optimization).

$\theta$ indicates the boundary "below which the helical trajectory fails."

For details on failure patterns (θ-A type / θ-B type / θ-D type), refer to D-series D2-4.

### Helix in Core and D

The helix in Core represents the internal motion of an individual (ABC cycle), while the helix in D-series represents inter-generational motion.

Both share the same geometric structure, but the time scales they address differ.

**Note**: This section is a provisional description. The measurement method of the helix and detailed theorization will be formalized through phase coordinate observation by the P-Series (Task Map T1).

---

## Note (Separation of Responsibilities: Core, D-Series, and P-Series)

Core (ABC) defines the principles of motion.
D-series defines the constraints of the stage on which motion unfolds.
P-series is responsible for geometric observation of motion.

Core has been purified as a cyclic system (⟲) with fixed values completely eliminated.
D-series assumes implementation constraints (container, time, inheritance) and handles specific boundary conditions.
P-series only reads from the C/D series; writing to the C/D series is structurally impossible.

**This three-layer asymmetry is an intentional design decision, not a defect.**

Core articulates "ideal circulation," D-series assumes "imperfect reality," and P-series records "geometric facts of motion."
This separation of roles enables CPA to reconcile purity as a measurement instrument with implementability.

---

## Note (Common Principles)

This specification defines the Civilization-Path-Analysis Engine as a "measurement instrument," not a prediction device, optimization device, or control device.

Therefore, the formulas, coefficients, and parameters contained in this specification are theoretical expressions for measurement and comparison, and do not prescribe motion or decision-making.

**Handling of Numerical Values**:
- This specification contains no specific numerical values, initial values, or recommended values
- Numerical values should emerge as results of observation and should not be placed in advance for design intent or sense of security
- Parameter settings during implementation are entrusted to the implementer's judgment

**Completion of the Specification**:
- Until completion of the specification, we do not "prove that it is a measurement instrument through numerical values"
- The validity as a measurement instrument is verified through reproducibility of observation results

This principle is a permanent guideline for maintaining the consistency and purity of thought of the specification.

---

## Note (Supplement: Phase Symbol as a Cyclic System)

The Civilization-Path-Analysis Engine is defined as a cyclic motion system with no starting or ending point.

### Definition of the ⟲ Symbol

In this specification, ⟲ (U+27F2) represents the transition to the next cycle phase in circular motion.

**Important Distinction**:
- Arithmetic increment (+1, +2, ...): Quantitative progression in linear time
- Phase transition (+⟲): Movement of phase in circular motion

⟲ is not a quantity but a symbol indicating that the observation system has completed one revolution and is transitioning to the next.

**Relationship with Phase Reference Points**:
The concept of "initial values as phase reference points" introduced in v1.12 was explicitly formalized at the formula level with the introduction of ⟲. Observation begins from an arbitrarily chosen reference point and transitions to the next revolution via ⟲. In this process, there is no starting or ending point — only the preservation of motion exists.

**Implementation Note**:
⟲ is a Unicode symbol and cannot be used directly in standard programming languages. The choice of variable names at implementation is left to the implementer's judgment, but naming that is conscious of phase transition is recommended.

### Conditions for CPA to Hold

The exact definition of conditions under which CPA is established and the cyclic structure are currently under consideration and may be reorganized in future versions.

This principle is a permanent guideline for maintaining the consistency and purity of thought of the specification.

---

## Civilization‑Path‑Analysis (CPA) Engine Usage Terms

### 1. Commercial / For-Profit Use (Contact Required)

When using CPA specifications (Core / D-series / P-series) and their concepts in commercial products, services, publications, etc., we request that you contact us in advance to ensure that CPA's design philosophy is not distorted.

This is not a restriction but a minimal protective measure to handle CPA with purity as a "measurement instrument."

### 2. Research / Verification / Non-Profit Use (Generally Free)

Use for research, education, verification, and other non-profit purposes is free.

However, if possible:
- Respect CPA's design philosophy (motion of divergence and convergence, definition as a measurement instrument)
- We would appreciate it if you could share findings as feedback

CPA is an "open measurement instrument" and evolves through reciprocal motion with the research community.

### 3. Attribution of Rights

Rights to CPA's logical structure, mathematical models, conceptual design, and unique symbols to be introduced in the future belong to the designer.

However, there is no intention to hinder research use. This is an explicit statement to prevent distortion during commercial use.
