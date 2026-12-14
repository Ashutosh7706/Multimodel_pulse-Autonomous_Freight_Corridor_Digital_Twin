# MultiModal-Pulse 🚄
### 4D Freight Corridor Digital Twin

**MultiModal-Pulse** is an interactive 3D digital twin dashboard designed to visualize, monitor, and simulate multimodal freight logistics operations across India's Western Dedicated Freight Corridor (WDFC), connecting Jawaharlal Nehru Port (JNPT) with Dadri Inland Container Depot (ICD).

The project demonstrates how AI-driven predictive analytics, multimodal transportation optimization, and digital twin technology can improve freight movement, reduce logistics costs, minimize container dwell time, and optimize operational efficiency.

## 🚀 Key Features

### 1. Interactive 3D Digital Twin
- Real-time-style 3D visualization powered by Three.js.
- Dedicated visualization environments for Dadri ICD and JNPT Berth.
- Interactive freight corridor visualization.
- 360-degree camera rotation and zoom controls.
- First-person locomotive cabin perspective (Cab POV).

### 2. Multiple Visualization Modes
- **Dadri ICD:** Inland container depot operations.
- **JNPT Berth:** Port and container handling operations.
- **Corridor Map:** Freight transportation corridor visualization.
- **Cab POV:** Locomotive driver's perspective with operational telemetry.

### 3. AI-Based Scenario Simulation

The dashboard includes three major disruption and infrastructure scenarios:

| Scenario | Description |
|---|---|
| Phulera Track Block | Simulates a 6-hour railway track disruption. |
| JNPT Vessel Surge | Simulates a 25% increase in vessel arrivals. |
| Rewari MMLP | Simulates an additional multimodal logistics hub. |

The project demonstrates an ST-GNN forecasting and Bilevel MILP optimization workflow through scenario-specific simulation outputs.

### 4. KPI & Performance Analytics

The dashboard displays important logistics performance indicators:

- Average Container Dwell Time.
- Daily Corridor Cost Savings.
- Cost per TEU.
- CO₂ Emission Abatement.
- WDFC Rail Freight Share.
- Demurrage Risk Assessment.

Supports INR and USD reporting currencies.

### 5. A/B Comparison Mode
Compare conventional siloed dispatch operations against the proposed MultiModal-Pulse AI digital twin.

### 6. Interactive Asset Inspection
- Select 3D assets to inspect their telemetry.
- View asset identification information.
- Inspect FOIS and FASTag status indicators.
- Monitor dwell time and corridor information.
- Follow selected assets through the 3D environment.

### 7. Automated Corridor Tour
An interactive 45-second guided visualization covering different operational environments.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Responsive interface and styling |
| JavaScript | Application logic and interactions |
| Three.js (r128) | 3D rendering and digital twin visualization |
| WebGL | Hardware-accelerated 3D graphics |
| SVG | Corridor labels and visual annotations |

## 📊 Illustrative Performance Metrics

The nominal scenario presents the following modeled benchmark values:

| Metric | Baseline | AI Twin |
|---|---:|---:|
| Average Dwell Time | 44.2 hours | 18.6 hours |
| Gate Turnaround Time | 94 minutes | 14 minutes |
| WDFC Rail Share | 31% | 64% |
| Daily Corridor Savings | — | ₹18.4 lakh |
| CO₂ Abatement | — | 412 tCO₂e |

**Note:** These are modeled demonstration values embedded in the application, not independently verified real-world operational measurements.

## ⚙️ Installation & Execution

This is a standalone HTML application. No package installation or build process is required.

**Step 1:** Clone the repository.

```bash
git clone https://github.com/USERNAME/MultiModal-Pulse.git
```

**Step 2:** Navigate into the project directory.

```bash
cd MultiModal-Pulse
```

**Step 3:** Open the HTML file.

Open `index.html` directly in your browser.

Alternatively, use the VS Code Live Server extension.

## 🎮 Controls

| Interaction | Action |
|---|---|
| Mouse drag | Rotate 3D camera |
| Mouse wheel | Zoom in/out |
| Double click | Reset camera view |
| Touch drag | Rotate camera on mobile |
| Pinch gesture | Zoom on mobile |
| Click 3D assets | Inspect asset telemetry |
| A/B Split | Compare operational modes |
| 45s Tour | Start guided corridor tour |
| Scenarios | Explore disruption simulations |
| KPIs | View performance analytics |

## 🌐 External Dependency

The application loads Three.js through the Cloudflare CDN:

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
```

An internet connection is required to load this external library.

## 🔮 Future Scope

- Integration with actual ULIP logistics data.
- Real-time FOIS railway freight tracking.
- FASTag-based road transportation telemetry.
- ICEGATE port and customs data integration.
- Deployment of trained ST-GNN forecasting models.
- Integration of production-grade MILP optimization solvers.
- Predictive congestion detection and automated freight rerouting.
- Historical logistics data analytics and reporting.

## 📌 Project Objective

To demonstrate how an integrated multimodal freight digital twin can support intelligent logistics planning, infrastructure optimization, operational visibility, and sustainable freight transportation in India.

---

**Project:** MultiModal-Pulse  
**Domain:** Digital Twin | Smart Logistics | AI-Driven Transportation | Supply Chain Optimization  
**Primary Corridor:** JNPT – Dadri (Western Dedicated Freight Corridor)
