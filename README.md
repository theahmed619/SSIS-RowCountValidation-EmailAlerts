# SSIS Row Count Validation with Email Alerts

## 📌 Overview
This SSIS package validates row counts for **multiple SQL Server tables** in a single Script Task and sends email alerts if there are mismatches or duplicate records.  
The solution supports adding new tables easily by updating a list in the C# Script Task.

---

## 🚀 Features
- Validate multiple tables in one execution
- Compare source and target row counts
- Detect mismatches and duplicates
- Send email alerts on validation failure
- Simple configuration for adding more tables
- Single Script Task to handle all validations

---

## 🛠 Technology Stack
- **SQL Server Integration Services (SSIS)**
- **C# Script Task**
- **Gmail SMTP** (for email alerts)


