# Real-Time Healthcare Patient Monitoring Pipeline (Delta Live Tables)

A complete end-to-end **Real-time Healthcare Patient Monitoring Pipeline** built using  
**Azure Data Lake Gen2 + Databricks Auto Loader + Delta Live Tables (DLT)**.

This project processes patient records, device metadata, vital stream events, and alert configurations in real-time to create actionable insights such as **Patient 360** and **Hospital 360** analytics.

---

## Datasets Used
| Dataset | Format | Description |
|--------|---------|-------------|
| `patients.csv` | CSV | Patient demographics & admission details |
| `devices.json` | JSON | Device metadata linked to patients |
| `vital_streams.json` | JSON | Real-time vital readings (HR, BP, SpO₂, temperature) |
| `alert_config.csv` | CSV | Threshold-based alert rules |

All datasets reside in:  
`/data/landing/` (Azure Data Lake Gen2)

---

## Project Architecture (5 DLT Notebooks)

### patients notebook  
- Auto Loader ingestion  
- Validations  
  - `patient_id`, `name`, `age`, `gender` must not be NULL  
  - Age must be between 0–120  
- Derived columns  
  - `age_group`  
  - `record_validated_time = current_timestamp()`  
- Silver table creation  
- **SCD Type 2** applied → `patient_master_table`

---

###  devices notebook  
- Auto Loader ingestion  
- Validations  
  - Device type must be one of: HeartRateMonitor, BloodPressureSensor, Oximeter, TemperatureSensor  
  - Device status must be Active/Inactive  
- Added `load_time` from `_metadata.file_modification_time`  
- Silver table creation  
- **SCD Type 2** applied → `device_master_table`  
- Identified patients missing devices  
- Joined device & patient master tables

---

###  vital_stream notebook  
- Auto Loader ingestion (JSON streaming)  
- Applied medical range validations:  
  - heart_rate: 40–180  
  - bp_systolic: 80–200  
  - bp_diastolic: 50–120  
  - spo2: 80–100  
  - temperature: 30–45  
- Added `event_time` + `load_time`  
- Silver-level vital streams table created

---

###  alert_config notebook  
- Cleaned alert threshold ranges  
- Standardized metric names  
- Converted numeric fields  
- Added `effective_date = current_date()`  
- Removed duplicates  
- **SCD Type 2** applied to maintain alert rules history

---

### transformation_gold_layer notebook

#### Patient 360 (Materialized View)
Daily patient-level summary combining patients + devices + vitals:
- total_readings  
- avg heart rate  
- avg BP systolic, avg BP diastolic  
- avg SpO₂  
- avg temperature  
- min/max vitals  
- record_generated_time  

---

####  Hospital 360 (Materialized View)
Daily hospital-level analytics:
- total_patients  
- total_active_patients  
- total_discharged_patients  
- total_readings  
- avg vitals (HR, SpO₂, temperature)  
- total active devices  
- data_generated_time  

---

## 📌 Technologies Used
- Azure Data Lake Gen2  
- Databricks Delta Live Tables  
- PySpark  
- Auto Loader  
- Delta Lake  
- Structured Streaming  



