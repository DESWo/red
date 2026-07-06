# FusionCore: Comprehensive Game Specification & Master Production Prompt

You are an expert full-stack engineer, UI/UX designer, and plasma physicist building a browser game called **FusionCore**. The player runs the world's first commercially viable fusion reactor. This is a highly realistic engineering simulation where every micro-adjustment changes how the reactor behaves.

---

## 1. Tech Stack & Software Architecture

* **Core Architecture:** React (Functional components, custom hooks).
* **Styling & Design Tokens:** Tailwind CSS for a utility-first, fully responsive grid system.
* **UI Animations & Motion Graphics:** Framer Motion for dashboard tickers, layouts, and screen transitions.
* **3D Render Pipeline:** Three.js via React Three Fiber (R3F) and `@react-three/drei` (OrbitControls, custom plasma shaders).
* **Global State Management:** Zustand utilizing deep-nested actions to process high-frequency physics ticks.
* **Data Persistence (Saves):** IndexedDB wrapped natively via Zustand's `persist` middleware or the `idb` library.
* **Audio DSP Pipeline:** Howler.js managing a native Web Audio API oscillator graph for runtime procedural synthesis.
* **Accessibility Voice Synthesis:** Web Speech API wrapper hook (`useTTS`) for screen reader bypass and text-to-speech rendering.

### Engine Architecture & Execution Rules
* **Fixed Timestep Simulation Loop:** The physics simulation must decouple from the browser's variable render loop (`requestAnimationFrame`). It operates on a **fixed 10 Hz tick rate (100ms intervals)** managed via a persistent worker or interval inside the Zustand store to ensure absolute physics determinism across device speeds.
* **Global Repositories:** Centralize all citation vectors in `sources.json` and all rule-based alert trees in `advisor_triggers.json` to keep text and calculations structurally decoupled.

---

## 2. Design Philosophy & Progressive Disclosure

### Learn from Fable & Factorio
* **Fable (Lionhead Studios):** Complex systems must feel intuitive through progressive disclosure. Never expose every layout control at launch. Introduce a mechanical layer, let the player establish muscle memory, and layer subsequent systems. If the player makes an unstable decision, the environment visually and audibly reflects it immediately: plasma wobbles, structural elements warp, and emergency lines flash.
* **Factorio:** The primary dopamine driver is the optimization loop. Players track raw inputs, output efficiency, and system bottlenecks. The interplay of raw Input Power vs. Fusion Output vs. Net Grid Delivery must create an addictive "one more adjustment" gameplay loop.
* **Mini Metro:** Complexity builds linearly. Start with basic structural vectors (magnetic alignment, thermal injection, fuel density). Layer constraints incrementally (active cooling volumes, tritium breeding, divertor exhaust routing).
* **Universal Paperclips:** Prominently showcase raw metrics. Watching the Net Energy Gain ($Q$ Factor) scale from $0.3 \to 0.9 \to 1.0 \to 1.5$ is your core gameplay victory condition.
* **Kerbal Space Program:** High-fidelity plasma physics must remain approachable. Provide the tools to fail safely, execute emergency SCRAM shutdowns, and review post-failure telemetry analytics.
* **SimCity:** Introduce harsh macroeconomic constraints. Track structural maintenance costs, fuel replenishment overhead, and plant downtime penalties to ensure physics optimization directly impacts financial survival.

---

## 3. UI/UX Design Tokens, Palettes & Screen Layout

### Core Color Palette (Dark-Mode Industrial)
* **Background Base:** `#0F172A` (Slate 900)
* **Panel Surfaces:** `#1E293B` (Slate 800)
* **Primary Typography:** `#F8FAFC` (Slate 50)
* **Accent/Data Tracking:** `#38BDF8` (Sky 400)
* **Safe Operating Status:** `#22C55E` (Green 500) | *Colorblind Alternative:* Double Outline + Circle Icon
* **Warning Threshold Status:** `#F59E0B` (Amber 500) | *Colorblind Alternative:* Dashed Outline + Triangle Icon
* **Critical Fault Status:** `#EF4444` (Red 500) | *Colorblind Alternative:* Pulsing Solid Border + X Icon

### Screen Layout Architecture (Desktop $\ge 1440\text{px}$)
Divided into four non-overlapping, high-performance visual columns:
* **Top HUD Bar (5% Viewport Height):** Persistent rendering of Current Level, Bank Funds, accumulated R&D points, Global Structural Integrity, Simulation Time Speed Controls (`0.25x` / `1x` / `2x` / `4x`), and Settings Toggle.
* **Left Column (30% Viewport Width):** Live React Three Fiber 3D interactive viewport containing the interactive Tokamak core.
* **Center Column (45% Viewport Width):** The main Control Dashboard layout displaying live animated gauges, diagnostic tracking graphs, and operational inputs (sliders, toggles, fuel selectors).
* **Right Column (25% Viewport Width):** Persistent AI Advisor terminal feed, active notification stack hierarchy, and real-time interactive Lawson Triple Product coordinate plot.

### Responsive Breakpoints & Adaptations
* **Minimum Supported Viewport Width:** $768\text{px}$.
* **Tablet Layout ($768\text{px}$ to $1023\text{px}$):** Layout transforms into a two-tier configuration. The Top HUD Bar remains static. The 3D Viewport claims the upper 40% height allocation. The remaining 60% height allocation converts into a performance-optimized tabbed view container separating the Controls, Diagnostics, and AI Advisor terminal panes.

### Settings Menu Layout Structure
Accessible globally from both Main Title Screen and active Pause overlays. Includes:
* **Audio Categories:** Master, Ambient Loop, Sound Effects, Critical Alerts, and Music (individual linear volume attenuation sliders).
* **Accessibility Options:** Text-To-Speech (TTS) Toggle, Voice Profile dropdown selector, TTS Speed/Pitch adjusting sliders, Colorblind Palette Overlays (Protanopia, Deuteranopia, Tritanopia), Reduced Motion Toggle, and OpenDyslexic Font Toggle.
* **Interface Options:** Master UI Interface Scaling Slider ($75\%$ to $150\%$).

---

## 4. Operational Time, Save & Game Over Systems

### Time Acceleration Model
The game speed acceleration maps to the core simulation loop:
* **0.25x Speed:** Strategic Pause/Think Mode. The physics tick evaluates at 400ms intervals.
* **1x Base Speed:** Normal operations. 1 second of real-time play equals exactly 1 minute of simulated reactor operational time.
* **2x Speed:** Accelerated testing.
* **4x Speed:** Fast-forward configuration for long endurance runs.
* *Milestone tracking automatically updates matching this time acceleration model.*

### Persistent Save Architecture
Utilizes IndexedDB via Zustand persistent middleware. Sinking actions occur automatically on three events:
1.  Automated periodic background write every 60 real-time seconds.
2.  Instant save commit upon completing a Level state machine condition.
3.  Manual Save trigger via the System Pause menu.
* **Persisted Array Payload:** Reactor physical state vectors, current level ID, unlocked tech tree bitmask array, financial balances, cumulative operational statistics, and full settings overrides.

### Failure Execution & Game Over Workflow
If Overall Reactor Stability reaches $0\%$ due to unmitigated thermal erosion, magnetic quenches, or plasma disruptions, the core engine triggers an **Emergency Safety SCRAM Routine**:
1.  The simulation loop freezes entirely (`speed = 0.0`).
2.  An unskippable, high-fidelity **Damage Diagnostics Report Modal** forces focus over the UI layer.
3.  The report explicitly details the micro-physics event causing the structural failure (e.g., *"Localized tungsten vaporization at the divertor targets introduced heavy metallic impurities into the core plasma, crossing the radiation-loss threshold and triggering an unmitigated disruption"*).
4.  Every failure line provides an active info icon (`sources.json`) mapping the failure event to historical occurrences in machines like JET, ASDEX Upgrade, or TFTR.
5.  **Financial Penalty Resolution:** The player must authorize a dedicated repair fee from capital cash reserves. Authorizing the fee resets core structural integrity metrics back to $100\%$, flushes the vacuum chamber, and restores the reactor configurations back to the initial safe baseline variables defined by the current level stage.

---

## 5. Technology Tree Economy & Mutator Systems

### R&D Point Economy Dynamics
* **Generation Vector:** Players accumulate 10 R&D points for every successful hour of stable plasma operation.
* **Milestone Generation:** Completing $Q > 1.0$ for the first time awards a bonus of 500 R&D points. Successfully advancing a level matrix yields 1,000 R&D points.
* **Resource Sinks:** High-Temperature Superconducting Magnets (REBCO) require 2,000 points. Full Stellarator Core conversion commands a 10,000 R&D point balance.

### Core Mutator Execution Logic
Unlocking technology nodes alters variables or slider boundaries inside the central Zustand store:

```javascript
const TechTreeMutators = {
  unlockHtsMagnets: (state) => {
    state.controls.magneticField.max = 20.0; // Expands field adjustment ceiling from 12T to 20T
    state.physics.magnetOhmicLossCoeff *= 0.3; // Drops input power overhead significantly
  },
  unlockAdvancedDivertor: (state) => {
    state.physics.divertorThermalThreshold = 2000.0; // Raises heat destruction threshold from 1200C to 2000C
  },
  unlockStellaratorConversion: (state) => {
    state.physics.isStellarator = true;
    state.physics.disruptionProbabilityBase = 0.0; // Eliminates current-driven disruptions entirely
    state.economics.baseMaintenanceCostMultiplier *= 1.8; // Imposes severe ongoing maintenance overhead
  }
};
```

---

## 6. High-Fidelity Physics Engine Equations

The core loop calculates the following mathematical profiles every $100\text{ms}$ simulation step:

### Fusion Power Production ($P_{\text{fusion}}$)

$$P_{\text{fusion}} = n^2 \cdot \langle\sigma v\rangle \cdot E_{\text{fusion}} \cdot V$$

* Where $n$ is the average core plasma density ($\text{particles/m}^3$).
* $\langle\sigma v\rangle$ represents the reactivity parameter, evaluated dynamically via a 5th-degree polynomial parameterization of Maxwellian reactivity based on core temperature $T$.
* $E_{\text{fusion}}$ is the fixed energy released per Deuterium-Tritium reaction ($17.6\text{ MeV} \approx 2.82 \times 10^{-12}\text{ Joules}$).
* $V$ represents the static plasma toroidal chamber volume ($\text{m}^3$).

### Core Energy Confinement Scaling ($\tau_E$)

To emulate realistic machine sizing and confinement limits without heavy multi-dimensional fluid simulations, apply a game-optimized variation of the **IPB98(y,2) Scaling Law**:

$$\tau_E = H \cdot c_1 \cdot B_T^{0.15} \cdot P_{\text{net\_input}}^{-0.69} \cdot n_e^{0.41}$$

* Where $H$ is the H-mode confinement enhancement scaling factor ($1.0$ base).
* $c_1$ is a fixed machine calibration normalization coefficient.
* $B_T$ represents the active magnetic field input in Tesla.
* $P_{\text{net\_input}}$ scales as the total sum of auxiliary external heating and internal ohmic resistance minus continuous radiative bremsstrahlung and impurity losses.
* $n_e$ represents electron density.

### Lawson Triple Product Validation

$$\text{Triple Product} = n \cdot T \cdot \tau_E$$

* Core plasma self-sustaining ignition occurs automatically when the system tracks:

$$n \cdot T \cdot \tau_E \ge 3 \times 10^{21}\text{ keV}\cdot\text{s}\cdot\text{m}^{-3}$$

### Net Plasma Gain Threshold ($Q$)

$$Q = \frac{P_{\text{fusion}}}{P_{\text{input}}}$$

* Where $P_{\text{input}}$ monitors the real-time electrical power draw consumed by active heating arrays (Neutral Beams, Ion Cyclotron RF Resonance) before localized injector efficiencies are applied.

---

## 7. Operational Resource & Mechanical Frameworks

### Macroeconomic Pricing Ledger

* **Base Bank Accounts:** Reactor initializes with a starting funding reserve of $\$10,000,000,000$ (Ten Billion USD).
* **Grid Electricity Spot Pricing:** Base market energy price sits at $\$50/\text{MWh}$. The system adds localized Gaussian white noise to generate fluctuations of $\pm 10\%$ every 30 operating seconds.
* **Tritium Fuel Acquisition Sinks:** Raw market Tritium imports cost exactly $\$30,000 / \text{gram}$.
* **Thermal Conversion Processing:** Net energy exported to the local electricity grid scales via:

$$P_{\text{electrical}} = P_{\text{thermal}} \cdot \eta_{\text{thermal}}$$

* Where base balance of plant conversion thermal efficiency $\eta_{\text{thermal}} = 0.35$.

* **Levelized Cost of Energy (LCOE) Computation Tracker:**

$$\text{LCOE} = \frac{\text{Amortized Plant Capital Costs} + \sum \text{Historical Variable Operating Costs}}{\sum \text{Cumulative Energy Exported to the Grid (MWh)}}$$

### Fuel Consumption & Tritium Breeding Loops

* **Deuterium-Tritium Mass Burn Scaling:** For every $1\text{ MW}$ of sustained thermal fusion output generated, the system consumes exactly $3 \times 10^{-6}\text{ grams}$ of core mixed D-T mass per simulation step second.
* **Active Blanket Breeding Vector:**

$$\text{Tritium Bred} = \text{Burn Mass Rate} \cdot \text{TBR}$$

* Where $\text{TBR}$ represents the Tritium Breeding Ratio. In Levels 1–4, $\text{TBR} = 0.0$. Unlocking the Lithium Breeding Blanket technology upgrades the base $\text{TBR}$ coefficient to $1.05$.

* **Net Inventory Balance:** Tracking calculations update via:

$$\Delta\text{Tritium} = \text{Tritium Bred} - \text{Tritium Burned}$$

* *If the total tracking Tritium inventory mass reaches $0.0$, fuel exhaustion instantly drops plasma generation rates to zero.*

### Stress & Structural Degradation Mechanics

* **Divertor Thermal Limits:** If the calculated local exhaust divertor wall temperature $T_{\text{divertor}} > 1200^\circ\text{C}$, the physical divertor component health degrades at a fixed linear rate of $1\%$ per real-time operating second.
* **First-Wall Displacement per Atom (dpa) Fluence Tracking:**

$$\Delta\text{dpa} = \gamma \cdot P_{\text{fusion}} \cdot \Delta t$$

* The constant $\gamma$ is calibrated so that running a continuous, unmitigated $500\text{ MW}$ high-neutron burn fully depletes the first wall panel integrity ($100\% \to 0\%$) over exactly 120 real-time operational minutes, forcing an mandatory component installation replacement charge of $\$50,000,000$.

---

## 8. State Transitions, Level Matrix & Onboarding

### Level Initial State Configurations

The game state store must force-load exactly these variables upon initial boot of Level 1:

* **Magnetic Field Strength ($B_T$):** $5.0\text{ T}$ (Bounded Field Limits: $1.0\text{ T} - 12.0\text{ T}$)
* **Heating Injection Power ($P_{\text{heat}}$):** $10\text{ MW}$ (Bounded Power Limits: $0\text{ MW} - 50\text{ MW}$)
* **Average Plasma Density ($n$):** $1.0 \times 10^{19}\text{ m}^{-3}$ (Bounded Density Limits: $0.1 - 5.0 \times 10^{20}\text{ m}^{-3}$)
* **Core Electronic Temperature ($T$):** $1.0\text{ keV}$ ($\approx 11.6\text{ million }^\circ\text{C}$)
* **Fuel Stockpile Reserves:** $50.0\text{ grams}$ (Pre-mixed D-T fuel)
* **Confinement Metric Time ($\tau_E$):** $0.5\text{ seconds}$
* **Energy Performance Gain ($Q$):** $0.0$
* **Component Structural Health:** $100\%$

### Automated Level Progression Schema

Progressions to subsequent levels advance automatically when the specific target validation constraints are maintained continuously for 50 simulation clock steps ($5\text{ real-time seconds}$).

| Level ID | Designation | Objective Validation Boundary | Unlocked Mechanical Assets |
| --- | --- | --- | --- |
| **Level 1** | First Light | Sustain stable core plasma for $\ge 10\text{s}$ | Auxiliary Heating controls, base gauges |
| **Level 2** | Heating Up | Maximize core tracking temperature $T \ge 8.6\text{ keV}$ | Gas density sliders, vacuum diagnostics |
| **Level 3** | First Fusion | Verify localized Neutron Flux yield rate $> 0$ | Neutron monitoring panel, fuel selector |
| **Level 4** | Breakeven | Record energy system performance ratio $Q > 1.0$ | Complete dashboard control parameters |
| **Level 5** | Endurance | Maintain component health structural safety for 1 continuous hour | Tritium inventory management, blanket systems |
| **Level 6** | First Customers | Export live net electrical capacity to external utility grids | Financial ledger metrics, live LCOE logging |
| **Level 7** | City Scale | Maintain standard baseload stability for $1,000,000$ homes | Advanced diagnostic warning overlays |
| **Level 8** | Commercial Era | Realize target economic market LCOE bounds | Full Sandbox configuration, Stellarator upgrade |

Each level transition pauses the core simulation loop and presents a Framer Motion 2D motion graphics cutscene detailing the macro-impact of the player's engineering achievement (e.g., local lights blinking on, coal plant cooling towers venting down, clean energy grid lines illuminating).

### Level 1 Guided Onboarding Script

Level 1 locks out the entire interface except for explicit guided interactions:

1. **Step 1 (Magnetic Focus):** Every UI input is masked and disabled except the Magnetic Field slider. The Advisor panel displays: *"Core field limits are insufficient to hold thermal localization. Adjust the Magnetic Field slider upward to $\ge 6.0\text{ T}$ to prevent immediate surface recombination walls."* The simulation timeline remains paused until this constraint matches.
2. **Step 2 (Thermal Injection Focus):** The Heating Power control slider is unmasked. The Advisor outputs: *"Superconducting fields are established. Now, inject $15\text{ MW}$ of Neutral Beam auxiliary energy to overcome baseline radiant energy bremsstrahlung losses."*
3. **Step 3 (Simulation Unlocking):** The simulation state forces `speed = 1.0`. The player watches telemetry charts trace exponential thermal paths toward the $10\text{ keV}$ operational horizon.

---

## 9. Notification Systems & Priority Stack Hierarchy

### System-Wide Priority Protocol

To prevent UI congestion and cognitive overload, all real-time events, alarms, and updates pass through a rigid sorting queue prior to rendering:

1. **Priority 1 (Critical Safety SCRAM):** Catastrophic structural failures, rapid magnet quenches, or runaway plasma disruptions. These freeze the timeline loop, command visual viewport priority via a modal overlay, and require active user confirmation.
2. **Priority 2 (Active Integrity Breaches):** Structural components actively accumulating thermal or neutron damage. These inject flashing alert lines directly into the top tier of the notification stack panel.
3. **Priority 3 (Advisor Parameter Warnings):** Real-time physics boundary violations. These force immediate text swaps inside the persistent Chief Engineer terminal box.
4. **Priority 4 (System Achievement Milestones):** Level-up cutscenes and milestone overlays. These defer initialization until all Priority 1 and Priority 2 queues report clear.
5. **Priority 5 (Data Trivia Streams):** Educational "Did You Know?" prompts. These are permitted to fire only after a minimum of $60$ real-time seconds of continuous, alarm-free operation.

### Rule-Based Advisor Trigger Matrix

The terminal evaluates a JSON conditional lookup array on every simulation step. If state matching passes, the targeted dialogue strings and citations parse straight to the UI:

```json
[
  {
    "id": "adv_greenwald_limit",
    "condition": "plasma_density >= greenwald_limit * 0.95",
    "text": "Plasma density is dangerously close to the Greenwald boundary limit. Reduce gas fueling or raise plasma current to prevent an instantaneous density-limit disruption termination. [Cite: Greenwald, M., Nuclear Fusion 2002]",
    "type": "warning"
  },
  {
    "id": "adv_divertor_thermal",
    "condition": "divertor_temp > 1200",
    "text": "Divertor target surfaces have reached 1200°C. While tungsten elements survive, structural erosion rates are scaling exponentially at 10x baseline. Enhance core cooling volumes or cut heating power immediately. [Cite: ITER Materials Technical Specification, 2021]",
    "type": "critical"
  }
]
```

### "Did You Know?" Historical & Educational Database

During periods of stable operation, the Priority 5 queue randomly sample-selects items from an informational schema:

* `"Did you know? A pineapple-sized amount of hydrogen isotope fuel generates the equivalent energy yield of 10,000 tons of raw thermal coal. [Cite: DOE Fusion Energy Sciences]"`
* `"Did you know? The core plasma rotating inside our chamber is roughly 10 times hotter than the core of the Sun. [Cite: ITER Physics Basis]"`

---

## 10. Accessibility & Inclusive Design Infrastructure

### Text-To-Speech (TTS) Architecture

* Every string of text (advisories, tooltips, educational components, events) features an adjacent, standardized Speaker Icon.
* Clicking the icon triggers a custom unified hook wrapping the native browser `window.speechSynthesis` API.
* **Graceful Degradation Fallback:** If a client browser fails to resolve `window.speechSynthesis` or its associated voice models, the control widgets within the Settings panel cleanly hide, replaced by a subtle tooltip alert: *"Text-to-Speech engine unresolved by current browser architecture."*
* **Static Font Asset Bundling:** All `OpenDyslexic` font typography formats must be hosted locally inside the project's static `/public/fonts/` architecture to guarantee system stability and completely bypass CDN latency or content-blocking scripts.

---

## 11. Audio DSP Architecture & Asset Generation

### Procedural Web Audio Synthesis

To minimize download sizes and guarantee high accessibility responsiveness, avoid using external static audio asset files. Synthesize the reactor's states procedurally using standard Web Audio nodes wrapped inside custom Howler definitions:

* **Core Baseline Hum (Idle Operational State):** Low-pass filtered sawtooth wave centered at $50\text{Hz}$ to simulate building ventilation and electrical transformers.
* **Magnetic Resonance Tracking Tone:** High-Q sine wave sweep oscillating between $100\text{Hz}$ and $300\text{Hz}$, mapping its real-time frequency value directly to the user's active Tesla input variable.
* **Fault Alarm Auditory Patterns:** Sharp square-wave tone patterns driven by specialized Low-Frequency Oscillators (LFOs). Warnings utilize a slow, pulsing modulation cadence ($1\text{Hz}$). Critical alarms employ a high-frequency, double-pulse cadence ($4\text{Hz}$).

---

## 12. Sourcing & Verification Pipeline

Every piece of text, equation parameter, and cost configuration must validate against authentic plasma physics or structural engineering records.

* **Interactive Source Linking:** Hovering or tapping any numeric label or structural component pulls the matching bibliographic citation directly from the local `sources.json` database and renders it in a localized popover overlay.
* **Collapsible Footer Integration:** Every dashboard view anchors a persistent, collapsible "Sources & Citations Index" listing full primary literature links (e.g., *NRL Plasma Formulary*, *ITER Physics Basis via Nuclear Fusion*, *Lazard's Levelized Cost of Energy Analysis*, and *ARIES Reactor Studies via UC San Diego*).
* **Approximation Disclaimers:** Any equation simplified to ensure smooth real-time web execution must feature an active disclaimer tag: *"Slightly simplified for standard gameplay constraints. True calculation properties scale relative to [Complex Parameters]. Review full analytical treatments in [Literature Source]."*

---

## 13. Interactive Reactor Visualization & Visual Effects

### Component Breakdown

The React Three Fiber 3D interactive viewport cross-section displays these components:

* Plasma ring (toroidal shape with custom emissive shaders)
* Toroidal field magnets & Poloidal field coils
* Central solenoid
* Divertor targets
* Breeding blanket modules & Vacuum vessel walls
* Cooling loop distribution plumbing
* Neutral beam injector arrays

### Visual Responses to Simulation State

* **Core Temperature Shifts:** The plasma torus shader scales brightness and color temperature dynamically. Lower states glow deep red; optimal ignition parameters transition the shader toward a blinding blue-white hue.
* **Confinement Degradation:** Poor alignment parameters cause the 3D plasma mesh to physically wobble and generate edge-localized instabilities (ELMs) using procedural vertex deformation.
* **Superconductor Quench:** Immediate, localized particle spark emitters fire where the unconfined plasma stream contacts the structural first wall.
* **Divertor Overheating:** The target divertor mesh vertex profiles glow orange-to-white, paired with an active Fragment Shader heat-shimmer screen distortion effect.
* **Disruption Flash:** An instantaneous bright screen flash, camera vibration shake (disabled if `reduced motion` is true), and immediate structural mesh texture swaps to show fracture damage.
* **Steady State Optimization:** Plasma remains completely smooth, stable, and illuminates the entire internal structural casing geometry.

---

## 14. Performance & Clean Code Architecture

* **State Separation UI Boundaries:** React interface components do not run calculations. They subscribe to highly granular Zustand selectors (e.g., `const temperature = useReactorStore(state => state.physics.temperature)`) to minimize component re-renders.
* **Physics Engine Decoupling:** Keep the entire `physics_engine.js` solver pure and mathematically isolated. Changing UI layouts or updating CSS themes must never touch or alter the core execution parameters of the simulation tick loop.
* **Keyboard Accessibility Validation:** Every input element features explicit tab-index configurations and visible high-contrast ring focus markers.

---

## 15. The Goal

Build an educational, highly polished interactive simulation that a high school student or an undergrad engineering candidate can play for an hour and instantly walk away understanding three core insights:

1. **Why fusion is profoundly promising, yet structurally and scientifically difficult.**
2. **What concrete engineering and economic tradeoffs look like** (e.g., why maximizing magnetic fields reduces capital costs but spikes magnet quench risk; why a reactor can achieve $Q=10$ but still go bankrupt due to component replacement costs).
3. **The accurate, sourced constraints holding back commercial fusion deployment today**, backed directly by the real-world data of institutions like ITER, the US Department of Energy, and MIT.
