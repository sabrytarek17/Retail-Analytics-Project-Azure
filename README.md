
---

# 🛍️ **Retail Analytics Project – Azure • Databricks • Power BI**

A complete end-to-end **Retail Data Engineering & Analytics** project built using **Azure Data Lake**, **Azure Databricks**, and **Power BI**.
The goal is to transform raw retail data into meaningful business insights following the **Medallion Architecture**.

---

## 📐 **Project Architecture**

This project follows the Medallion Architecture:

### **🏗 Bronze Layer (Raw Layer)**

* Raw CSV/Parquet files stored in **Azure Data Lake Gen2**
* No transformations applied

### **⚙ Silver Layer (Cleaned Layer)**

* Data cleaning
* Removing duplicates
* Standardizing schemas
* Joining all source tables (customers, products, stores, transactions)

### **✨ Gold Layer (Analytics Layer)**

* Aggregated KPIs
* Country-level sales
* Store and product performance
* Customer behavior metrics
* Data exported to Unity Catalog for BI tools

---

### **📸 Architecture Diagram**

<img width="2558" height="960" alt="pipeline" src="https://github.com/user-attachments/assets/cc140cea-ef28-4cb2-aa89-16d3d1f5516f" />




---

## 🔧 **Technologies Used**

| Component  | Technology                       |
| ---------- | -------------------------------- |
| Storage    | Azure Data Lake Gen2             |
| Compute    | Azure Databricks                 |
| Processing | PySpark (Medallion Architecture) |
| Analytics  | Power BI                         |
| Monitoring | Log Analytics Workspace          |
| Catalog    | Unity Catalog                    |
| Format     | Parquet                          |

---

## 🚀 **1️⃣ Azure Setup**

### ✔ Create the following Azure resources:

* Resource Group
* Storage Account
* Databricks Workspace
* Log Analytics Workspace


<img width="1767" height="768" alt="azura" src="https://github.com/user-attachments/assets/44cf5fa2-f312-43f2-b910-ae93c1d90ff9" />



---

## 🚀 **2️⃣ Databricks Workspace & Cluster**

* Create Databricks cluster
* Attach notebook
* Connect to ADLS using service principal or SAS
* Process data into Bronze → Silver → Gold
* Save final curated tables to Unity Catalog

<img width="1863" height="825" alt="databricks" src="https://github.com/user-attachments/assets/2baa42e4-a976-4494-ab92-712effa1120b" />





<img width="1695" height="469" alt="compute" src="https://github.com/user-attachments/assets/7f6669ad-0aa0-409c-bedd-0bb144ab90c1" />



<img width="1792" height="934" alt="Screenshot 2025-11-21 201421" src="https://github.com/user-attachments/assets/f002a402-dfe8-4f93-84d4-2a12a2fee5c3" />


<img width="1898" height="679" alt="catalong" src="https://github.com/user-attachments/assets/98033726-789f-4a17-bddb-ead6cb1afdb7" />


---


## 🚀 **3️⃣ Power BI Dashboard**

A multi-page interactive dashboard built using the **Gold Layer** data.

### 📊 Dashboard Insights

✔ **Sales by Country**
✔ **Customer Distribution**
✔ **Top Selling Products**
✔ **Store Performance**
✔ **Category Analysis**
✔ **Monthly / Daily Sales Trends**

![dashboard](https://github.com/user-attachments/assets/34803a43-2db9-401a-81d1-1e4addf441dc)


---

## 📁 **Files Included**

* `Retail-Analytics.pbix` → Power BI Dashboard
* `images/` → All project screenshots
* `README.md` → Documentation
* `Spark Commands.txt` → Spark transformations summary


---

# 🧑‍💻 **Authors**

### **Sabry Tarek** – Data Engineer 

🔧 Responsible for:

* Azure Data Engineering
* Databricks Notebooks
* Medallion Architecture (Bronze/Silver/Gold)
* Data Cleaning, Modeling & Transformations
* Preparing Gold Layer for BI

---

### **Abdelrahman Mohamed** – Power BI 

📊 Responsible for:

* Designing Power BI Dashboard
* Creating visuals & DAX measures
* Building final multi-page dashboard

---

.

🔗 LinkedIn: *(https://www.linkedin.com/in/sabry-tarek1/)*
📧 Email: *(sabtytarek331@gmail.com)*

---



