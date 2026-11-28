<img width="1873" height="795" alt="image" src="https://github.com/user-attachments/assets/99b32209-9c27-45fd-bfc0-13b37ccdb6dc" />

# Healthcare Analytics Portfolio
**Cardiovascular risk and heart failure readmission analytics, end to end**

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.25.0-red.svg)](https://streamlit.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Problem
Healthcare teams sit on a lot of clinical and operational data, but turning it into something that actually guides a decision at the bedside or in the finance office is hard. Cardiovascular events and heart failure readmissions are costly and often preventable, yet the warning signs are scattered across labs, vitals, history, and billing records.

## Goal
I wanted to show end-to-end healthcare analytics work: take a health dataset, clean and explore it, build and compare predictive models, and surface the results through dashboards a clinical or executive audience could actually read.

## Approach
The two main projects run on synthetic, privacy-safe patient datasets that I generate in code, so anyone can reproduce them without touching real records. I build risk models (logistic regression, random forest, XGBoost, and a neural network) in Python with scikit-learn and XGBoost, then wrap them in Streamlit dashboards. Two supplemental projects use real public hospital financial and staffing datasets with linear regression and random forest regression to look at revenue trends and cost drivers.

## Impact
Anyone can clone this repo and reproduce the full workflow, from generating the synthetic data to training the models and launching the dashboards. The ROI and savings figures shown in the dashboards are illustrative scenarios built on synthetic data, not measured clinical outcomes. What is real and reusable is the pattern itself: a clean, documented path from a healthcare dataset to comparable models and a decision-facing dashboard.

## About
**Joseph Bidias**, Healthcare Data Scientist
josephbidias@yahoo.com | (214) 886-3785 | [github.com/eaglepython](https://github.com/eaglepython)

## Projects

### Cardiovascular Risk Prediction and Clinical Decision Support
Builds and compares risk models (logistic regression, random forest, XGBoost, and a neural network) on a synthetic cardiovascular dataset generated in code, then surfaces them in a Streamlit dashboard with an individual risk calculator and population views. Every number shown in the dashboard is an illustrative scenario computed on synthetic data, not a measured clinical result.

### Heart Failure Readmission Prevention
Predicts 30-day readmission risk on a synthetic heart failure cohort using random forest, XGBoost, logistic regression, and an ensemble, with an intervention cost-effectiveness view and an executive dashboard. Any cost or savings figures are illustrative scenarios on synthetic data, included to show how such a view would be built, not to report real savings.

### Supplemental Projects (real public data)
- [Healthcare Financial Performance Dashboard](https://github.com/eaglepython/Healthcare-Analytics-Portfolio/tree/main/Project-1-Financial-Performance): analyzes hospital financial performance by visualizing revenue trends and building a linear regression forecast on public data.
- [Patient Outcomes and Cost Optimization](https://github.com/eaglepython/Healthcare-Analytics-Portfolio/tree/main/Project-2-Patient-Outcomes): examines how hospital staffing levels relate to patient outcomes and cost, using random forest regression on public data.

## Quick Start

```bash
# Clone the repository
git clone https://github.com/eaglepython/Healthcare-Analytics-Portfolio.git
cd Healthcare-Analytics-Portfolio

# Install dependencies
pip install -r requirements.txt

# Launch the cardiovascular risk dashboard
streamlit run cardiovascular-risk-prediction/dashboard.py

# Launch the heart failure readmission dashboard
streamlit run heart-failure-readmission-prevention/hf_analytics_platform.py
```

Docker is also supported:

```bash
docker-compose up -d
# Cardiovascular dashboard: http://localhost:8501
# Heart failure dashboard:  http://localhost:8502
```

## Repository Structure

```
Suplemental Projects/
├── Project-1-Financial-Performance
│   ├── data
│   ├── visualizations
│   ├── README.md
│   └── financial_dashboard.py
└── Project-2-Patients-Outcomes
    ├── data
    ├── visualizations
    ├── README.md
    └── patient_outcomes.py

Healthcare-Analytics-Portfolio/
├── cardiovascular-risk-prediction/
│   ├── data_generation.py          # synthetic data creation
│   ├── analysis_pipeline.py        # model training and analysis
│   ├── dashboard.py                # Streamlit app
│   ├── models/                     # trained models
│   └── README.md
├── heart-failure-readmission-prevention/
│   ├── hf_analytics_platform.py    # analytics platform
│   ├── intervention_analysis.py    # cost-effectiveness analysis
│   ├── executive_dashboard.py      # leadership dashboard
│   ├── models/                     # trained models
│   └── README.md
├── demo.py                         # quick start
├── requirements.txt
├── docker-compose.yml
├── Dockerfile
└── README.md                       # this file
```

## Models and Approach

- Risk models compared: logistic regression (interpretable baseline), random forest, XGBoost, and a neural network, built with scikit-learn, XGBoost, and Keras.
- Feature work: clinical and demographic variables, with standard risk scores (for example Framingham and ASCVD) used as reference features in the cardiovascular project.
- Dashboards: Streamlit, with an individual risk calculator, population views, and an executive summary view.
- Honesty note: any performance, ROI, or savings numbers shown in the dashboards are illustrative, computed on synthetic data for demonstration. They are not measured clinical or financial outcomes, and the EMR and alerting integrations are described as design targets, not shipped connections.

## Data and Privacy

- The two main projects use synthetic, privacy-safe data generated in code. No real patient information is used.
- The supplemental projects use public hospital datasets.

## Contact

**Joseph Bidias**, Healthcare Data Scientist
josephbidias@yahoo.com | (214) 886-3785

Open to healthcare analytics and data science work.
