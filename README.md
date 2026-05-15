# Centrifugal Compressor Preliminary Design Tool

A browser-based interactive tool for the **preliminary aerodynamic design of centrifugal compressors**. No installation required — runs entirely in the browser.

🔗 **Live App:** [https://tourlidakis-uowm.github.io/cf-compressor-tool](https://tourlidakis-uowm.github.io/cf-compressor-tool)

---

## Features

- **Thermodynamic calculations** — Total conditions, polytropic efficiency, pressure ratio, Euler work, isentropic enthalpy rise
- **Velocity triangle solver** — Inlet and outlet velocity triangles with Mach number breakdown
- **Slip factor models** — Stanitz (1952), Wiesner (1967), Stodola, and Busemann correlations
- **Geometry output** — Outlet diameter D₂, inlet tip diameter D₁t, impeller width b₂
- **Mach number analysis** — Inducer relative Mach, diffuser inlet Mach, tip-speed Mach (M_U2)
- **De Haller criterion** — W₂/W₁ diffusion check with guidance
- **Design warnings** — Severity-coded alerts with specific remediation advice for each parameter
- **2D schematics** — Meridional view (r-z), front view (r-θ), velocity triangles — all hi-DPI aware
- **3D impeller viewer** — Interactive Three.js model (orbit, zoom, pause/resume rotation)
- **Parametric studies** — Efficiency vs backsweep, efficiency vs blade count, Cordier diagram
- **Excel export** — Full design sheet export via SheetJS

---

## Usage

### Online (GitHub Pages)
Just open the live link above — no installation, no server, no dependencies to install.

### Offline
Download `index.html` and open it directly in any modern browser (Chrome, Firefox, Edge, Safari). An internet connection is only needed on first load to fetch Three.js and SheetJS from CDN.

---

## Input Parameters

| Parameter | Symbol | Typical Range |
|---|---|---|
| Pressure Ratio | PR | 1.5 – 10 |
| Mass Flow Rate | ṁ | 0.1 – 100 kg/s |
| Shaft Speed | N | 1 000 – 100 000 rpm |
| Inlet Total Temperature | T₀₁ | 200 – 600 K |
| Inlet Total Pressure | P₀₁ | 0.5 – 10 bar |
| Polytropic Efficiency | η_p | 60 – 92 % |
| Backsweep Angle | β₂ | 0 – 70 ° |
| Flow Coefficient | φ₂ | 0.05 – 0.60 |
| Number of Blades | Z | 5 – 35 |
| Hub-to-tip Ratio | ν | 0.2 – 0.7 |
| Inlet Pre-whirl | α₁ | -45 – +70 ° |

---

## Theory

The design methodology follows standard 1D mean-line analysis:

1. **Euler turbomachinery equation** for specific work: `Δh₀ = σ·U₂² (1 − φ₂·tan β₂)`
2. **Polytropic process relations** for total temperature and pressure rise
3. **Continuity equation** for impeller diameters
4. **Velocity triangles** using the flow and blade angles at inlet and outlet
5. **Slip factor** via selected correlation (Stanitz, Wiesner, Stodola, or Busemann)
6. **Mach numbers** from isentropic relations at each station

---

## Supported Gases / Working Fluids

The tool supports selection of the working fluid with appropriate γ (ratio of specific heats) and R (specific gas constant), covering air, CO₂, natural gas, refrigerants, and custom inputs.

---

## Technology Stack

| Library | Version | Purpose |
|---|---|---|
| [Three.js](https://threejs.org/) | r128 | 3D impeller visualization |
| [SheetJS (xlsx)](https://sheetjs.com/) | 0.18.5 | Excel export |
| Vanilla HTML/CSS/JS | — | Everything else |

No build step. No framework. No server.

----
## License



📄 License & Disclaimer This tool is provided for educational and research purposes. The calculations are based on standard ideal/real gas models utilizing average specific heat assumptions for cold and hot sections.

Developed to simplify the thermodynamic analysis of complex gas turbine cycles.

Prof A.Tourlidakis Department of Mechanical Engineering University of Western Macedonia Kozani 50100, Greece atourlidakis@uowm.gr
