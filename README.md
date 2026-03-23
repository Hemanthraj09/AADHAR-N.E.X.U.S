# Aadhaar N.E.X.U.S

**National Equity eXecution & Utilization System**

> A data-driven planning and early-warning system that measures digital equity, anticipates Aadhaar demand, and simulates where UIDAI should act first.

## 🌟 Overview

Aadhaar N.E.X.U.S is an interactive Streamlit dashboard that provides **nationwide visibility** into the Digital Equity Index (DEI) across **36 states/UTs** and **645+ districts**. It acts as a comprehensive planning and analysis tool to pinpoint areas with enrollment infrastructure strain, heavy update blockages, and service delivery inconsistencies.

🌐 **Live Dashboard:** 👉 [https://aadhaar-nexus.streamlit.app/](https://aadhaar-nexus.streamlit.app/)

## ✨ Key Features

- **National Heatmap & Drill-downs:** Interactive map view of the entire nation with the ability to select any state/UT to drill down into district-level performance.
- **Real-time KPIs & Risk Classification:** View critical indicators like DEI, Access Health, Update Load, and Stability scores. Districts are automatically classified into categories like Healthy, Access Stress, Update Burden, and Stability Risk.
- **Smart Remediation:** AI-generated suggestions targeted at specific districts needing intervention.
- **Downloadable Reporting:** Export detailed reports and visualizations for actionable on-ground responses.
- **Dark Mode Support:** Full compatibility with Streamlit's dark theme for an optimized visual experience.

## 📊 Metrics Explained

| Metric | Short | Description | Ideal Direction |
|--------|-------|-------------|-----------------|
| **DEI** (Digital Equity Index) | DEI | Overall score measuring digital service equity (access, responsiveness, inclusion, stability). | Higher is better (🟢) |
| **Access Health Score** | AHS | Measures how easily citizens can access Aadhaar services (enrollment infrastructure). | Higher is better (🟢) |
| **Update Load Score** | UBS | Measures the burden of biometric/demographic update requests on the system. | Lower is better (🟢) |
| **Stability Score** | SRS | Measures consistency of service delivery. High scores mean unpredictable activity/downtime. | Lower is better (🟢) |

## 🗺️ Coverage

| Zone | States/UTs | Districts |
|------|------------|-----------|
| **South** | 7 | 148 |
| **West** | 5 | 115 |
| **East** | 10 | 188 |
| **North** | 9 | 188 |
| **Total** | **36** | **645** |

## 🚀 Quick Start

### Prerequisites
Make sure you have Python 3.8+ installed on your system.

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/kvkushal/UIDAI-Hackathon.git
   cd UIDAI-Hackathon
   ```
2. Install dependencies:
   ```bash
   pip install -r uidai_dashboard/requirements.txt
   ```
3. Run the application locally:
   ```bash
   cd uidai_dashboard
   streamlit run app.py
   ```

## 📁 Repository Structure

```
.
├── Aadhaar_NEXUS_Equity_Management.pdf    # Comprehensive equity management presentation
├── README.md                              # Project documentation
├── East/                                  # Eastern region zonal data/reports
├── North/                                 # Northern region zonal data/reports
├── South/                                 # Southern region zonal data/reports
├── West/                                  # Western region zonal data/reports
├── all_states/                            # Consolidated state resources
└── uidai_dashboard/                       # Main Application Directory
    ├── app.py                             # Core Streamlit application
    ├── requirements.txt                   # Python dependencies
    ├── data/
    │   └── district_equity_all_india.csv  # Consolidated DEI data for the backend
    ├── plots/                             # Generated visualization outputs
    ├── generate_ap_analysis.py            # Region-specific analytical scripts
    ├── generate_india_heatmap.py          # Script for nationwide heatmaps
    ├── generate_national_plots.py         # Advanced analytical plots generation
    └── ...
```

## 🛠️ Technology Stack

- **Frontend & App Framework:** [Streamlit](https://streamlit.io/)
- **Visualizations:** [Plotly](https://plotly.com/), Matplotlib, Seaborn
- **Data Engineering:** [Pandas](https://pandas.pydata.org/), NumPy
- **Reporting Output:** FPDF, JSON integration

## 🌍 Roadmap & Deployment

The application is inherently cloud-ready. It can be instantly connected to **Streamlit Community Cloud**, deployed to **Vercel**, or launched on **Heroku** by connecting this GitHub repository to the respective platform.

## 📝 License & Credits

Developed explicitly for the **UIDAI Hackathon 2026**. All analytics formulas, visualizations, and datasets are scoped for demonstration and conceptual simulation.
