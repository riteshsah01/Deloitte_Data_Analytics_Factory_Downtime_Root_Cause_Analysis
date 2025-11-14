# 🏭 Deloitte Virtual Internship – Factory Downtime Root Cause Analysis

## 📑 Table of Contents
- [Brief Summary](#brief-summary)
- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Dataset Description](#dataset-description)
- [Tools & Technologies](#tools--technologies)
- [Methodology](#methodology)
- [Key Insights](#key-insights)
- [Model Output](#model-output)
- [Results & Conclusion](#results--conclusion)
- [Author & Contact](#author--contact)

---

## 📌 Brief Summary
This project was completed as part of the Deloitte Virtual Internship. The objective was to analyze machine-level telemetry data across multiple factories to identify the root causes of downtime and recommend predictive maintenance strategies. The analysis focused on failure frequency, downtime duration, and operational patterns.

---

## 📊 Project Overview
Deloitte’s client was experiencing frequent machine breakdowns and production delays. Using failure logs and operational metadata, I built an analytics pipeline to:
- Identify the factory with the highest cumulative downtime
- Pinpoint failure-prone machines and recurring error codes
- Diagnose root causes and recommend maintenance actions

---

## ❗ Problem Statement
The client needed a data-driven solution to:
- Quantify downtime across factories and machines
- Understand which machines and failure types were most disruptive
- Enable predictive maintenance to reduce downtime by 15–20%

---

## 📂 Dataset Description
- **Source**: Provided by Deloitte (simulated real-world data)
- **Files Used**:
  - `downtime_logs.csv`: machine-level failure events and durations
  - `factory_metadata.csv`: factory IDs, machine types, shift schedules
  - `error_codes.csv`: failure codes and descriptions
- **Size**: ~10,000 failure records across 5 factories
- **Key Fields**: `Factory_ID`, `Machine_ID`, `Failure_Code`, `Downtime_Minutes`, `Shift`, `Timestamp`

---

## 🛠️ Tools & Technologies
- **Languages**: Python
- **Libraries**: pandas, numpy, matplotlib, seaborn, plotly
- **Techniques**:
  - Grouping and aggregation
  - Time-series analysis
  - Root cause mapping
  - Visual storytelling
- **Environment**: Jupyter Notebook, GitHub

---

## 🔍 Methodology
1. **Data Cleaning**
   - Removed duplicates and nulls
   - Standardized timestamps and failure codes

2. **Factory-Level Aggregation**
   - Summed downtime by factory
   - Identified top 1 factory for root cause analysis

3. **Machine-Level Analysis**
   - Ranked machines by failure frequency and total downtime
   - Merged with error code descriptions

4. **Root Cause Mapping**
   - Analyzed recurring failure codes
   - Visualized downtime by shift and machine type

5. **Recommendations**
   - Suggested predictive maintenance for top 3 machines
   - Flagged failure codes for engineering review

---

## 📈 Key Insights
- Factory 3 had the highest cumulative downtime (>2,000 minutes)
- Machine M-204 failed 37 times, accounting for 18% of total downtime
- Failure Code FC-17 was the most frequent root cause
- Night shift showed 30% more failures than day shift

---

## 📊 Model Output
- Aggregated downtime tables by factory and machine
- Failure frequency charts and heatmaps
- Root cause breakdown by error code
- Shift-wise downtime distribution

---


---

## 🧾 Results & Conclusion
- Identified Factory 3 and Machine M-204 as top downtime contributors
- Diagnosed FC-17 as the most frequent failure code
- Delivered actionable recommendations for predictive maintenance
- Project demonstrates root cause analysis and operational storytelling

---

## 👤 Author & Contact
**Name**: Ritesh Gupta  
📧 **Email**: riteshshahofficial1@gmail.com  
📞 **Phone**: 8010211665