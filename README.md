<h1 align="center">📊 PhonePe UPI Transaction Analysis Dashboard</h1>

<p align="center">
  An interactive Microsoft Excel dashboard that explores UPI transaction trends and key performance indicators.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white" />
  <img src="https://img.shields.io/badge/Domain-Digital%20Payments-5f259f?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Type-Data%20Visualization-orange?style=for-the-badge" />
</p>

---

## 🎯 Project Overview

This project analyzes PhonePe UPI transaction data in a single, filter-driven Excel dashboard. Users can slice the data by city, gender, merchant, and merchant category to explore transaction behavior.

---


## 📊 Dashboard Preview

![PhonePe UPI Transaction Dashboard](Dashboard.jpg)

---

## 📈 Dashboard Features

- 🎛️ **Interactive filter panel:** City, Gender, Merchant Name, Merchant Category
- 📅 **Daily trend:** Transaction amount over time
- 📱 **UPI app share:** Transactions by UPI app
- 🔄 **Status breakdown:** Success, Failed, Pending, Refunded
- 🗺️ **State-wise view:** Transaction amount by state
- 🏦 **Bank-wise view:** Transaction amount by bank name
- 💳 **Transaction types:** P2M, P2P, Bill Payment, Online Shopping, Recharge and more
- ⏰ **Hourly view:** Transaction amount by hour
- 🔥 **Heatmap:** Transaction amount by hour and day of the week

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning and dashboard building |
| Pivot Tables & Pivot Charts | Summarizing and visualizing data |
| Slicers | Interactive filtering |

---

## 🧹 Data Cleaning

- Removed **duplicate records** from the raw transaction data
- Handled **missing values** in transaction count and amount columns
- Standardized **State** names (fixed spacing and inconsistent capitalization using `TRIM` and `PROPER`)
- Standardized **Transaction Type** labels for consistency
- Verified data types for **year, quarter, count, and amount** columns
- Checked for **zero or unusual values** in transaction amount

 ---
 
 ## 📌 Key Performance Indicators

| KPI | Value |
|---|---|
| 🔢 Total Transactions | 502,887 |
| 💰 Total Amount (INR) | ₹44.25 Cr |
| 🎁 Total Cashback (INR) | ₹34.63 L |
| ✅ Success Rate | 91.00% |
| ⚠️ Suspected Fraud | 17,089 |

---

## 🔍 Key Insights

**Overall**
- The dashboard covers **502,887 transactions** worth **₹44.25 Cr**, an average of about **₹880 per transaction**.
- The overall **success rate is 91%**, so roughly 9% of transactions did not complete.
- **17,089 transactions (about 3.4%)** are flagged as suspected fraud.
- Total cashback is **₹34.63 L**, about **0.78%** of the total transaction amount.

**Transaction Type**
- **P2M (₹18.88 Cr) is the largest category at about 43%** of the total amount.
- P2M and P2P together make up about **62%** of the total value.
- Bill Payment (₹6.17 Cr) is third. Wallet Transfer (₹1.26 Cr) is the smallest.

**Banks**
- **HDFC Bank (₹5.89 Cr) and SBI (₹5.84 Cr)** lead the bank-wise amount.
- The gap between the top and bottom of the 8 banks is small (₹5.89 Cr vs ₹5.11 Cr), so volume is spread fairly evenly.

**Time Patterns**
- Transaction amount **peaks in the evening, around 7 PM** (~₹4.5 Cr).
- Activity is **near zero between 1 AM and 5 AM**, and rises steadily from 7 AM.
- The hour-by-day heatmap shows the evening hours (about 5 PM to 9 PM) are the busiest on every day of the week.
- Daily amount stays in a narrow band of **~₹1.32 Cr to ~₹1.52 Cr**, with a high on the 5th of the month.

---

## 📂 Dataset

[⬇️ View PhonePe Raw Data](https://drive.google.com/drive/folders/16yPgDPALiVz6S3OuPq4NXRkDRSJT3PPL?usp=sharing)
[⬇️ View PhonePe Dashboard](https://docs.google.com/spreadsheets/d/1l4b_xRm9wSnCHHjsYzSZVSgtFY59Np0I/edit?usp=sharing&ouid=110234731011492092452&rtpof=true&sd=true)

---

## 👩‍💻 Author

**Trupti Rani Mohapatro**

🔗 [LinkedIn](https://www.linkedin.com/in/trupti-rani-mohapatro-99545a36a/) | 💻 [GitHub](https://github.com/truptiranimohapatro)

⭐ If you found this project useful, consider giving it a star!
