# 🏦 DADV MINI PROJECT  
### Banking Customer Transaction Dashboard (Web Version)

A fully responsive **frontend banking analytics dashboard** built using **HTML, CSS, JavaScript, and Plotly.js**.  
This project visualizes customer transaction data dynamically without any backend.

---

## 📊 Project Overview

This dashboard provides an interactive way to analyze banking transactions directly in the browser.

It includes:

- Real-time filtering  
- Dynamic graph rendering  
- KPI calculations  
- Theme switching (Light/Dark mode)  
- Fully responsive UI  

---

## 📁 Dataset

The dataset is embedded directly inside the HTML file:  
📄 :contentReference[oaicite:0]{index=0}

### 🔹 Features

- `Customer_ID` – Unique identifier  
- `Gender` – Male / Female  
- `Age` – Customer age  
- `Occupation` – Profession  
- `Transaction_Type` – Deposit / Withdrawal / Transfer  
- `Amount` – Transaction value  
- `Date` – Transaction timestamp  

---

## ⚙️ Tech Stack

- **HTML5**
- **CSS3 (Responsive + Themes)**
- **JavaScript (Vanilla JS)**
- **Plotly.js** – Interactive graphs  

---

## 🚀 Features

### 📌 KPI Metrics
- Total Transactions  
- Total Transaction Amount  
- Average Transaction Amount  

### 📈 Visualizations
- Bar Chart → Transaction count by type  
- Box Plot → Amount distribution  
- Line Chart → Monthly transaction sum  

### 🎛️ Controls
- Year filter  
- Visualization type selector  

### 🌙 Theme Toggle
- Light mode  
- Dark mode  
- Smooth UI transitions  

### 📱 Responsive Design
- Works on mobile, tablet, and desktop  
- Adaptive layout (cards + controls stack automatically)  

---

## 🧠 Data Processing (Frontend)

- CSV parsed using JavaScript  
- Converted date strings to `Date` objects  
- Extracted:
  - Year  
  - Month  
  - Month index  
- Filtered invalid / missing values  

---
