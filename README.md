# Hospital-Data-Analytics-Portfolio
An analysis of hospital patient data, including an end-to-end ETL process, data modeling, and a Prophet-based forecasting model.

### Project Background
This project addresses a common challenge in hospital management: optimizing patient flow and resource allocation. By transforming raw patient data into actionable insights, this dashboard is designed to provide hospital management with the tools to make data-driven decisions, anticipate future demands, and improve operational efficiency.

---

### Methodology
This project follows an end-to-end data analytics workflow.
1.  **Data Collection & ETL:** A clean, structured dataset was created from raw patient records using **Python (Pandas)**.
2.  **Data Modeling:** The data was organized into an efficient **star schema** model and uploaded to **PostgreSQL**.
3.  **Predictive Analytics:** A **Prophet** forecasting model was used to predict monthly patient visits.
4.  **Business Intelligence:** An interactive dashboard was built in **Power BI** to visualize key findings.

---

### Key Findings & Business Recommendations

#### Exploratory Data Analysis
Analysis of patient visit trends revealed a clear seasonal pattern. This information is crucial for proactive resource planning.
![Grafik Tren Kunjungan Pasien Bulanan](https://raw.githubusercontent.com/AzzahraDzaki/Hospital-Data-Analytics-Portfolio/main/visualizations/monthly-trend.png)

#### Predictive Analysis
An optimized Prophet model predicts the number of monthly patient visits for the next 6 months. This prediction is a valuable tool for strategic planning.
![Grafik Peramalan Kunjungan Pasien](https://raw.githubusercontent.com/AzzahraDzaki/Hospital-Data-Analytics-Portfolio/main/visualizations/patient-forecast.png)

#### Service Optimization
Insights from the Average Length of Stay (LOS) analysis suggest opportunities to streamline patient care.
![Grafik Rata-Rata Lama Rawat](https://raw.githubusercontent.com/AzzahraDzaki/Hospital-Data-Analytics-Portfolio/main/visualizations/los-by-age.png)
The analysis of average length of stay (LOS) by age group and payment method can be used to refine hospital procedures.


---

### Tools & Technologies
* **Language:** Python (Pandas)
* **Database:** PostgreSQL, SQL
* **Modeling & BI:** Power BI, DAX
* **Machine Learning:** Prophet

---

### Interactive Dashboard
[**View Interactive Dashboard Here**](https://app.powerbi.com/view?r=eyJrIjoiNDhhZDBmYWEtNmE5YS00ZTYzLTlkMDItNTFhYzliY2E5NmEwIiwidCI6IjM0NjI3ODc0LWVkM2EtNDk3Yy04ZmI5LTE2Y2U3ZTk3NjRmMSIsImMiOjEwfQ%3D%3D)

---



