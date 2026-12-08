# Bedside Respiratory Physiology

[![Launch Live App](https://img.shields.io/badge/Launch_Live_App-Open_Simulator-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://adilk83.github.io/ICU_RESP_PHYS/)

> **[Click here to launch Bedside Respiratory Physiology directly in your browser](https://adilk83.github.io/ICU_RESP_PHYS/)** — *No installation required.*

An interactive, single-file bedside respiratory mechanics, gas exchange, and mechanical ventilation simulator designed for critical care clinicians, fellows, and educators.


Built as a zero-dependency standalone web application, it integrates real-time physiological modeling, ventilator waveform simulation, and lung-protective bedside decision support.

---

## Key Modules & Capabilities

### 1. Core Physiological Telemetry (Persistent Bedside Panel)
* **Anthropometrics & Predicted Body Weight (PBW):** Automatic Devine formula PBW calculation, tidal volume indexing ($\text{mL/kg PBW}$), predicted minute ventilation, and anatomical dead space estimation by airway type (`ETT` vs. `Tracheostomy`).
* **Apparatus Dead Space Calculator:** Quantifies circuit dead space contributions from HME filters vs. heated humidifiers, catheter mounts, and inline suction setups.
* **Arterial Blood Gas & Oxygenation:** Real-time calculation of alveolar oxygen tension ($P_AO_2$), alveolar-arterial gradient ($A\text{-}a$), $\text{PaO}_2/\text{FiO}_2$ ($P/F$), $\text{SpO}_2/\text{FiO}_2$ ($S/F$), oxygenation index ($OI$), and estimated venous admixture / shunt fraction ($Q_s/Q_t$).
* **Live Bedside Safety Indices:** Continuous calculation and threshold alerting for:
  * **Enghoff Dead Space Fraction ($V_D/V_T$)**
  * **Ventilatory Ratio ($VR$)**
  * **Driving Pressure ($\Delta P$)**
  * **Plateau Pressure ($P_{\text{plat}}$)**
  * **Mechanical Power ($\text{J/min}$)**
  * **4$\Delta P$ + RR Index**

### 2. Interactive Clinical Tabs
* **Dead Space & Gas Exchange:** Capnography modeling, Fowler vs. Enghoff dead space breakdown, and $\text{CO}_2$ clearance sensitivity analysis.
* **Mechanical Power & Energy:** Geometric decomposition of total mechanical power into PEEP, elastic, and resistive energy components across volume- and pressure-targeted modes.
* **Mechanics & Transpulmonary:** Respiratory system compliance ($C_{\text{rs}}$), airway resistance ($R_{\text{aw}}$), inspiratory/expiratory time constants ($\tau_I, \tau_E$), intrinsic PEEP ($\text{PEEP}_i$), and esophageal manometry / transpulmonary pressure ($P_L$) estimation.
* **What-If Strategy Sandbox:** Simulate changes in $V_T$, RR, PEEP, $\text{FiO}_2$, and $I:E$ ratio before applying them at the bedside.
* **PEEP Titration & EMR Note:** Decremental PEEP trial table, recruitment-to-inflation ($R/I$) ratio assessment, and one-click structured clinical documentation generator.
* **Mode Taxonomy (3-Step Mode Decoder):** Interactive classifier mapping ventilator modes (`VC-AC`, `PC-AC`, `PRVC`, `VC-SIMV`, `PSV`, `PAV`, `APRV`, etc.) by control variable, breath sequence, and targeting scheme, complete with clinical trap alerts.
* **Asynchrony Atlas & Live Waveform Lab:** Real-time scalar waveforms ($P_{\text{aw}}$, Flow, Volume) and $P\text{-}V$ / Flow-Volume loops with interactive patient-ventilator asynchrony simulations (double-triggering, flow starvation, ineffective triggering, premature/delayed cycling).

### 3. Clinical Phenotypes & Snapshots
* **Curated Clinical Scenarios:** Instant presets including *Severe ARDS*, *Massive Pulmonary Embolism*, *Status Asthmaticus / Severe COPD*, and additional ICU phenotypes.
* **Snapshots & Theme Support:** Save and compare bedside states across time, with full Dark and Light theme support for low-light ICU environments or daytime teaching.

---

## Quick Start

Because the entire application is self-contained in a single HTML file, no build tools, Node.js installation, or backend server is required:

1. **Clone or download** this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
