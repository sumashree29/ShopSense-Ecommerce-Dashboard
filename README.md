
# 🛒 ShopSense – E-commerce Dashboard

An interactive **Tableau-based Business Intelligence dashboard** for analyzing **consumer behavior and sales performance** using real-world e-commerce data.

## 🚀 Project Overview

ShopSense is a data visualization project built using **Tableau Public** to transform raw e-commerce data into **meaningful, interactive insights**.  
It helps understand:

- Customer behavior (View → Cart → Purchase)
- Sales trends over time
- Top-performing products & brands
- User engagement patterns

Dataset Source: **Kaggle – Multi-Category E-commerce Behavior Data**

---

## ✨ Key Features

- 📊 KPI Cards for Revenue, Users, Orders & Conversion Rate  
- 📈 Time-Series Sales Trend Analysis  
- 🏷️ Top Performing Products & Brands  
- 🔄 Conversion Funnel (View → Cart → Purchase)  
- 🔥 Engagement Heatmap (Day vs Hour)  
- 👥 Customer Segmentation using Scatter Plot  
- 🎛️ Fully Interactive Filters (Category, Brand, Time)

---
## 🧰 Tech Stack

| Layer         | Technology                |
| ------------- | ------------------------- |
| Visualization | Tableau Public            |
| Data Cleaning | Excel, Tableau Prep       |
| Dataset       | Kaggle E-commerce Dataset |
| OS            | Windows 10 / 11           |
| Documentation | MS Word / PowerPoint      |

---

## ⚙️ Installation Guide

### ✅ Prerequisites

* Tableau Desktop or Tableau Public
* Microsoft Excel
* Kaggle Account

### ✅ Steps

1. Download dataset from Kaggle
2. Clean data using Excel or Tableau Prep
3. Save the cleaned dataset as `.csv`
4. Load into Tableau
5. Build dashboards and publish to Tableau Public

---

## ▶️ How to Run the Project

### 🪟 Windows

```bash
Open Tableau → Load CSV → Build Views → Publish
```

### 🍎 Mac

```bash
Install Tableau → Load Dataset → Create Dashboards
```

### 🐧 Linux

```bash
Use Windows Virtual Machine (Tableau not natively supported)
```

---

## 💻 Usage Examples

### KPI Revenue Calculation (Tableau Calculated Field)

```text
SUM([price]) WHERE [event_type] = "purchase"
```

### Conversion Rate

```text
COUNT(Purchase) / COUNT(Views) * 100
```

---

## 🗂️ Project Structure

```text
ShopSense-Ecommerce-Dashboard/
│
├── data/
│   └── cleaned_ecommerce_dataset.csv
│
├── tableau/
│   └── ShopSense_Dashboard.twb
│
├── screenshots/
│   ├── kpi.png
│   ├── sales_trend.png
│   ├── funnel.png
│
├── results/
│   └── final_report.pdf
│
└── README.md
```

---

## 📂 Dataset Description

* 📌 Source: Kaggle – Multi-Category E-commerce Behavior Data
* 🔢 Records: User views, cart additions & purchases
* 🏷️ Attributes:

  * event_time
  * event_type
  * user_id
  * product_id
  * category
  * brand
  * price

---



## 🖼️ Screenshots

* KPI Dashboard:

  <img width="1274" height="879" alt="Screenshot 2025-11-05 215040" src="https://github.com/user-attachments/assets/a8c89955-6662-45e6-9845-d7b2df468556" />

* Sales Trend:

  <img width="1277" height="886" alt="Screenshot 2025-11-05 215116" src="https://github.com/user-attachments/assets/d234cb89-5098-46dc-be9b-3a063c8eabe8" />

* Top Products:

  <img width="1589" height="945" alt="Screenshot 2025-11-05 215359" src="https://github.com/user-attachments/assets/5d7ef2f0-ca9b-401d-8f8f-b01f6056b0d2" />

* Conversion Funnel:

  <img width="1593" height="920" alt="Screenshot 2025-11-05 215430" src="https://github.com/user-attachments/assets/a2c71174-005a-43eb-bb7e-f3f9dfb090ab" />

* Engagement Heatmap:

   <img width="1598" height="917" alt="Screenshot 2025-11-05 215501" src="https://github.com/user-attachments/assets/6a2b92c5-e01c-4835-bfd0-e60c84bb07a9" />



---

## 📊 Results & Output

| Metric          | Value          |
| --------------- | -------------- |
| Total Revenue   | ₹17,097        |
| Unique Users    | 2,628          |
| Total Orders    | 102            |
| Conversion Rate | ~1.6%          |
| Most Active Day | Friday         |
| Top Brands      | Apple, Samsung |


## 🔮 Future Enhancements

* ✅ Real-time data integration via APIs
* ✅ Predictive analytics using Machine Learning
* ✅ Automated data refresh
* ✅ Web & mobile dashboard embedding
* ✅ Product recommendation system



## 📬 Contact

**Developer:** Sumashree Dornala

🎓 B.Tech – Data Science

🏫 Gokaraju Rangaraju Institute of Engineering and Technology

📧 Email: [sumashree2349@gmail.com](mailto:your-email@example.com)

🔗 GitHub: [https://github.com/sumashree29](https://github.com/your-username)

---

```


```

