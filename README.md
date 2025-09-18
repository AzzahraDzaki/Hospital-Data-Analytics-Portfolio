# Hospital-Data-Analytics-Portfolio
An analysis of hospital inpatient data, including an end-to-end ETL process, data modeling, and a Prophet-based forecasting model.
# **Inpatient Visit Forecasting & Operations Dashboard**

### **Project Background**

This project addresses a common challenge in hospital management: optimizing patient flow and resource allocation. By transforming raw patient data into actionable insights, this dashboard is designed to provide hospital management with the tools to make data-driven decisions, anticipate future demands, and improve operational efficiency.

### **Methodology**

1.  **Data Collection & ETL:** The project began with the creation of a clean, structured dataset from raw patient records. The data was processed and transformed using **Python (Pandas)** to ensure data integrity.

2.  **Data Modeling:** The cleaned data was organized into an efficient **star schema** model with a central `fact_kunjungan` table and multiple dimension tables (`dim_pasien`, `dim_waktu`, etc.), then uploaded to **PostgreSQL**.

3.  **Predictive Analytics:** A **Prophet** forecasting model was used to predict monthly patient visits. The model was fine-tuned using **hyperparameter optimization** to achieve the best performance metrics (e.g., MAE, RMSE), ensuring a highly accurate forecast.

4.  **Business Intelligence:** An interactive dashboard was built in **Power BI** to visualize key findings and present the analysis in an accessible format.

### **Key Findings & Business Recommendations**

* **Proactive Resource Planning:** Analysis of patient visit trends revealed a clear seasonal pattern, which can be used to schedule more staff and manage medical supplies more effectively during peak months.
* **Service Optimization:** Insights from the `Average Length of Stay` (LOS) analysis suggest opportunities to streamline patient care and discharge processes.
* **Data-Driven Clinical Strategy:** A matrix of doctor performance and top diagnoses provides valuable data for resource allocation and strategic planning within medical teams.

### **Interactive Dashboard**

[**View Interactive Dashboard Here**]
([link-power-bi-kam](https://app.powerbi.com/view?r=eyJrIjoiNDhhZDBmYWEtNmE5YS00ZTYzLTlkMDItNTFhYzliY2E5NmEwIiwidCI6IjM0NjI3ODc0LWVkM2EtNDk3Yy04ZmI5LTE2Y2U3ZTk3NjRmMSIsImMiOjEwfQ%3D%3D)u)

---

### **Tools & Technologies**

* **Language:** Python (Pandas)
* **Database:** PostgreSQL, SQL
* **Modeling & BI:** Power BI, DAX
* **Machine Learning:** Prophet

---
