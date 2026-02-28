# 🏢 Energy Anomaly Detection in Buildings

This project explores how buildings consume energy and where unusual patterns appear.  
Using the Building Data Genome Project 2, I applied machine learning to detect anomalies in energy usage and created clear visualizations to tell the story behind the data.

---

## 📑 Project Context
Energy efficiency is a growing priority for facilities and organizations.  
The key questions I set out to answer were:
- Which buildings consume the most energy?
- When do anomalies occur, and what do they reveal about operations?

The goal was not just technical — it was about turning raw meter readings into actionable insights for facility managers, engineers, and analysts.

---

## 🛠️ Methodology
I followed a structured workflow:
1. **Data Loading & Cleaning**
   - Merged multiple CSV files into one dataset.
   - Converted timestamps and extracted Hour & Day of Week.
   - Selected numeric energy columns and filled missing values.

2. **Feature Engineering**
   - Added time-based features for hourly and daily analysis.

3. **Anomaly Detection**
   - Applied Isolation Forest (contamination = 1%).
   - Flagged unusual spikes and drops in usage.

4. **Visualization**
   - Top 10 energy consuming buildings.
   - Time series with anomalies highlighted.
   - Hourly anomaly distribution (bar chart + heatmap).
   - Average energy usage by hour.

---

## 📊 Key Visuals
- Top 10 Energy Consuming Buildings
- Energy Usage with Detected Anomalies
- Hourly Anomaly Distribution
- Anomaly Heatmap (Day vs Hour)
- Average Energy Usage by Hour

---

## 🎯 Insights
- Educational buildings are the largest consumers.
- Midday anomalies suggest stress during peak operations.
- Energy usage follows a predictable daily cycle.
- Anomaly detection can serve as an early warning system for maintenance.

---

## 💡 Business Impact
- Efficiency Focus: Audit top consuming buildings.
- Operational Insights: Investigate anomaly-heavy hours/days.
- Predictive Maintenance: Use anomalies to flag equipment issues.
- Scalability: Workflow can be applied across hundreds of meters.

---

## 🚀 Next Steps
- Automate anomaly dashboards.
- Integrate with building management systems.
- Extend analysis to seasonal and weekly trends.
- Share recruiter-friendly LinkedIn posts with visuals.

---

## ⚙️ Tech Stack
- Languages: Python
- Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn
- Model: Isolation Forest

---

## ▶️ How to Run

### 1. Clone the repository