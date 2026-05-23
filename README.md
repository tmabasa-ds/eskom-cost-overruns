# Medupi and Kusile: How South Africa Spent R331 Billion and Got Less Power

A data analysis of the cost overruns, missed deadlines, and operational failures at Eskom's Medupi and Kusile power stations, using publicly available parliamentary reports, Eskom annual reports, and SIU findings.

**Full analysis:** [Read the writeup](eskom_analysis_narrative.md)

---

## The short version

South Africa budgeted R150 billion to build two new power stations that would solve the country's electricity crisis. Fifteen years later, the bill is R331 billion, neither station is fully operational, and South Africa produces less electricity than it did when construction started.

This project documents what happened, what it cost, and what drove the difference.

---

## Key findings

- Combined cost overrun: **R181 billion** on a R150 billion project (129% for Medupi, 114% for Kusile)
- Medupi: promised completion 2012, delivered 2021, nine years late
- Kusile: promised completion 2014, current estimate 2026, still not fully operational
- The largest single cost driver was **design and engineering defects** at R53.5 billion combined
- During the period of peak capital expenditure (2013-2015, over R50bn/year), electricity generation was falling
- By 2022, South Africa was producing **185 TWh/year**, down from **238 TWh** when construction began

---

## Visualisations

| Output | Description |
|--------|-------------|
| `outputs/cost_escalation.png` | Cost-to-completion history for Medupi and Kusile from initial budget to 2022 |
| `outputs/cost_drivers.png` | Estimated attribution of the overrun by factor |
| `outputs/capex_vs_output.png` | Annual capital expenditure vs electricity generation 2007-2022 |
| `outputs/missed_deadlines.png` | Timeline of promised and actual completion dates |

---

## Project structure

```
eskom-cost-overruns/
├── data/                          # Source data (see below)
├── notebooks/
│   └── 01_eskom_cost_analysis.ipynb
├── outputs/
│   ├── cost_escalation.png
│   ├── cost_drivers.png
│   ├── capex_vs_output.png
│   └── missed_deadlines.png
└── eskom_analysis_narrative.md
```

---

## Data sources

All data is sourced from publicly available documents:

- **Eskom Annual Reports** (2007-2022): capital expenditure and generation figures
- **Parliamentary Monitoring Group** (pmg.org.za): SCOPA committee reports and cost-to-completion revisions
- **Special Investigating Unit reports**: contractor overpayments and corruption findings
- **Moneyweb / BusinessTech**: compiled cost revision histories
- **Daily Investor**: capex vs production analysis traced to Eskom annual reports

Because Eskom has never published a definitive cost attribution breakdown, the cost driver figures are estimates derived from multiple sources. They are documented as such throughout the analysis.

---

## How to run it

```bash
git clone https://github.com/tmabasa-ds/eskom-cost-overruns
cd eskom-cost-overruns
python -m venv venv
venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

Open `notebooks/01_eskom_cost_analysis.ipynb`. The dataset is built directly in the notebook from the documented public record, so no external data download is required.

---

## Stack

- **Python:** Pandas, Matplotlib, Seaborn, Plotly
- **Tools:** Jupyter Notebook, VSCode

---

## Author

**Tiyani Mabasa** | Data Scientist, Full-Stack Developer, Johannesburg  
[cosmocribs.co.za](https://cosmocribs.co.za) · [linkedin.com/in/tiyanimabasa](https://linkedin.com/in/tiyanimabasa) · [github.com/tmabasa-ds](https://github.com/tmabasa-ds)

---

*All data used is publicly available. Figures marked as estimates are derived from multiple sources and noted as approximations throughout.*
