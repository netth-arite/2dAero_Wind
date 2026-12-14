# Airfoil Notebook — 2D Wind Tunnel & Drafting Lab

**Airfoil Notebook** is an interactive, browser-based 2D computational aerodynamics laboratory and live wind-tunnel simulator. Built as a single self-contained web application with a hand-crafted drafting sketchbook aesthetic, it lets anyone design NACA 4-digit airfoils, inspect real aircraft wing profiles, and watch airflow, surface pressures, and aerodynamic polars respond in real time—with zero backend servers and 100% free static hosting.

---

## Why It Is Helpful

- **Visualizes Invisible Physics:** Instead of memorizing lift and drag formulas, students and aviation enthusiasts can drag sliders for camber, thickness, flap deflection, Angle of Attack ($\alpha$), and Reynolds number ($Re$) to immediately see how streamlines, suction peaks, and stall behavior change.
- **Real Numerical Aerodynamics (Not Textbook Shortcuts):** Rather than relying on Thin Airfoil Theory (which ignores thickness and predicts zero drag), Airfoil Notebook runs a real **2D Hess–Smith panel solver** coupled with an **integral viscous boundary-layer model** directly in the browser.
- **Bridge Between Classroom & Real Aircraft:** Compares custom NACA 4-digit wings directly against verified profiles from iconic aircraft (from the Cessna 172 to the F-16 and a NASA supercritical airliner proxy) and overlays real wind-tunnel / XFOIL benchmark data with live error metrics.
- **Ready for CAD & Engineering Workflows:** Export any tested airfoil directly to Selig `.dat` coordinates (compatible with SolidWorks, Fusion, XFOIL, and `flow5`) or `.csv` polar tables.

---

## Key Features & Capabilities

### 1. Active 60 FPS Wind-Tunnel Canvas
- **Live Airflow Simulation:** Velocity-colored smoke ribbons and continuous streamlines advected through the computed 2D velocity field using 2nd-order Runge–Kutta (RK2) integration.
- **Aerodynamic Overlays:** Toggleable surface pressure ($C_p$) normal arrows, chord and mean camber lines, stagnation point (`STAG`), laminar-to-turbulent transition (`TR`), and flow separation (`SEP`) markers.
- **Stall Visualization:** Flags turbulent separation ($H > 2.4$) with animated wake eddies and a visual stall indicator.
- **Sketchbook & Night Ink Themes:** Warm beige graph-paper drafting theme with a one-click **Night Ink** dark mode.

### 2. Full Client-Side Physics Engine
- **Geometry Generator:** Parametric **NACA 4-digit** generator with cosine point clustering toward the leading and trailing edges, closed trailing-edge thickness (`-0.1036x⁴`), and a live **trailing-edge flap** hinged at `0.75c`.
- **Inviscid Solver:** 2D Hess–Smith constant-source + uniform-vortex panel method solved via Gaussian elimination with partial pivoting, enforcing flow tangency and the Kutta condition.
- **Viscous Drag & Stall Model:** Marches along both surfaces from the stagnation point using **Thwaites' laminar method**, **Michel's transition criterion**, **Head's turbulent entrainment + Ludwieg–Tillmann skin friction**, and the **Squire–Young** wake drag formula.

### 3. Real Aircraft Presets
Includes 7 built-in aircraft profiles with mission field notes and typical cruise Reynolds numbers:
- **Cessna 172 Skyhawk** (`NACA 2412`)
- **A-10 Thunderbolt II** (`NACA 6716` root)
- **Douglas DC-3** (`NACA 2215` root)
- **B-17 Flying Fortress** (`NACA 0018` root)
- **NASA CFD Benchmark** (`NACA 0012`)
- **F-16 Fighting Falcon** (`NACA 64A204` via `.dat` coordinates)
- **Airbus A340 Supercritical Proxy** (`NASA SC(2)-0714` via `.dat` coordinates)

### 4. Engineering Analysis & Validation Tools
- **Interactive Polar Charts:** Synchronized plots for Surface Pressure ($-C_p$ vs. $x/c$), Lift Curve ($C_L$ vs. $\alpha$), Drag Polar ($C_L$ vs. $C_D$), and Efficiency ($L/D$ vs. $\alpha$) with hover readouts.
- **Wind-Tunnel / XFOIL Benchmark Overlay:** Overlay reference polars directly onto live solver curves with an automatic **Mean Absolute Error (MAE %)** badge.
- **Ghost Comparison Mode:** Pin any aircraft or custom airfoil as a dashed reference outline and compare live $\Delta C_L$, $\Delta C_D$, and $\Delta(L/D)$ readouts side by side.
- **Mesh Convergence Study:** Run a live panel-resolution sweep ($N = 20$ to $120$) to inspect numerical discretization stability.
- **Design Challenges:** Built-in engineering goals (e.g., beating Cessna 172 cruise efficiency or designing a high-lift STOL flap configuration) with instant pass/fail evaluation.
- **Exports & Shareable Links:** One-click downloads for Selig `.dat` files and `.csv` polars, plus URL hash sharing to bookmark exact test setups.

---

## How to Run Locally

No build tools, package managers, or servers are required:

1. Download or clone the repository.
2. Open `airfoil_lab.html` in any modern web browser (Chrome, Firefox, Edge, or Safari).
3. Start adjusting the NACA sliders, aircraft presets, or Angle of Attack.

---

## Model Scope & Limitations

- **2D Infinite Wing:** Models 2D airfoil sections only; does not include 3D finite-span wingtip vortices or induced drag.
- **Incompressible Regime:** Assumes constant air density ($M < 0.30$); transonic shock waves and compressibility effects are not modeled.
- **Post-Stall Behavior:** Attached-flow panel methods lose exactness past separation; post-stall lift roll-off and wake eddies are represented semi-empirically.