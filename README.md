<h1 align="center">🎵 Chinook Music Store Analysis | SQL + Data Analytics Project</h1>

<p align="center">
  <img src="https://img.shields.io/badge/AUTHOR-YASODHAR_GUBBA-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/INSTITUTE-NEWTON_SCHOOL-yellow?style=for-the-badge" />
  <img src="https://img.shields.io/badge/SQL-MYSQL-blue?style=for-the-badge&logo=mysql" />
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-brightgreen?style=for-the-badge" />
</p>

<p align="center">
  <a href="https://github.com/YasodharGubba05/Chinook_MusicStore">
    <img src="https://img.shields.io/badge/GITHUB-CHINOOK_MUSICSTORE-black?style=for-the-badge&logo=github" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TABLES-11-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/CUSTOMERS-59-green?style=flat-square" />
  <img src="https://img.shields.io/badge/TRACKS-3503-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/COUNTRIES-24-red?style=flat-square" />
</p>


<h1 align="center">🎵 Chinook Music Store Analysis | SQL + Data Analytics Project</h1>

<p align="center">
  <img src="https://img.shields.io/badge/AUTHOR-YASODHAR_GUBBA-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/INSTITUTE-NEWTON_SCHOOL-yellow?style=for-the-badge" />
  <img src="https://img.shields.io/badge/SQL-MYSQL-blue?style=for-the-badge&logo=mysql" />
  <img src="https://img.shields.io/badge/FOCUS-BUSINESS_INTELLIGENCE-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-brightgreen?style=for-the-badge" />
</p>

<p align="center">
  <a href="https://github.com/YasodharGubba05/Chinook_MusicStore">
    <img src="https://img.shields.io/badge/GITHUB-CHINOOK_MUSICSTORE-black?style=for-the-badge&logo=github" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TABLES-11-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/CUSTOMERS-59-green?style=flat-square" />
  <img src="https://img.shields.io/badge/TRACKS-3503-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/COUNTRIES-24-red?style=flat-square" />
</p>

---

# 🎯 Problem Statement

Chinook is a digital music store operating across 24 countries with thousands of tracks, artists, albums, and customer transactions.

As a Data Analyst, the objective was to analyze sales data, customer purchasing behavior, genre performance, and churn patterns to uncover actionable business insights and recommend strategies for revenue growth and customer retention.

---

# 📦 Dataset Overview

| Metric          | Value |
| --------------- | ----- |
| 📋 Total Tables | 11    |
| 👤 Customers    | 59    |
| 🎵 Tracks       | 3,503 |
| 💿 Albums       | 347   |
| 🧑‍🎤 Artists   | 275   |
| 🧾 Invoices     | 412   |
| 🌍 Countries    | 24    |

### Key Tables

customer, invoice, invoice_line, track, album, artist, genre, playlist, playlist_track, employee, media_type

---

# 🛠️ Tech Stack & Methodology

MySQL → Data Cleaning → SQL Analysis → Business Intelligence

### SQL Concepts Used

✅ JOINs

✅ CTEs

✅ Window Functions

✅ CASE WHEN

✅ Subqueries

✅ Aggregations

✅ ROW_NUMBER()

✅ RANK()

✅ DENSE_RANK()

### Custom KPIs Developed

📉 Customer Churn Rate

💰 Customer Lifetime Value (CLV)

🎸 Genre Revenue Contribution

🛒 Average Basket Size

👥 Customer Segmentation

---

# 📊 Key Insights & Findings

## 🎸 Genre Performance

### USA Market

| Genre              | Revenue Share |
| ------------------ | ------------- |
| Rock               | 53.38%        |
| Alternative & Punk | 12.37%        |
| Metal              | 11.80%        |

### Key Insight

Rock alone contributed over half of all music sales in the United States, establishing itself as the dominant genre.

---

## 🌎 Global Genre Trends

### Top Performing Genre

🎸 Rock — $21K+ Revenue

### Findings

→ Rock generated more than 4× the revenue of the next-best genre.

→ Metal and Alternative showed strong regional popularity in Germany and Brazil.

→ Jazz and Latin genres displayed localized demand patterns.

---

## 💿 Top Albums Recommended for Promotion

| Rank | Album                               | Artist       | Revenue |
| ---- | ----------------------------------- | ------------ | ------- |
| #1   | From The Muddy Banks Of The Wishkah | Nirvana      | $27.72  |
| #1   | Are You Experienced?                | Jimi Hendrix | $27.72  |
| #2   | The Doors                           | The Doors    | $26.73  |

### Interesting Finding

Nirvana and Jimi Hendrix generated identical revenue despite belonging to entirely different musical eras.

---

## 👥 Customer Demographics

| Country | Customers |
| ------- | --------- |
| USA     | 13        |
| Canada  | 8         |
| France  | 5         |
| Brazil  | 5         |

### Key Insight

North America represents the largest customer concentration within the Chinook customer base.

---

## 📉 Customer Churn Analysis

### Overall Churn Rate

# 27.12%

16 out of 59 customers became inactive within the churn window.

### Regional Findings

🔴 Belgium, Chile, Denmark, Netherlands, Norway, Spain → 100% churn

🟡 Germany, France, Brazil → 40–50% churn

🟢 USA → 15.38% churn

🟢 Canada → 12.50% churn

### Business Insight

High churn percentages in small markets can be misleading because a single inactive customer can create a 100% churn rate.

---

## 💎 Customer Loyalty Analysis

### Long-Term Customers (>1000 Days)

→ 10–18 purchases

→ 7–11 tracks per order

→ $90+ average spend

### New Customers (<1000 Days)

→ 4–9 purchases

→ 3–6 tracks per order

→ $50–80 average spend

### Key Finding

Long-term customers generated significantly higher spending and larger basket sizes, making them ideal candidates for retention campaigns.

---

# 📈 Strategic Recommendations

## 🎸 Double Down on Rock

Rock contributes:

→ 53% of US sales

→ $21K+ globally

Recommended artists:

• Nirvana

• Jimi Hendrix

• The Doors

---

## 💌 Customer Retention Campaigns

Launch personalized campaigns targeting inactive customers through:

• Genre-based recommendations

• Discount offers

• Loyalty incentives

---

## ⭐ VIP Loyalty Program

Reward high-value customers with:

• Early album access

• Exclusive playlists

• Reward points

• Premium memberships

---

## 🌎 Localized Marketing Strategy

Brazil → Latin music promotions

France & Japan → Jazz-focused campaigns

Germany → Rock + Metal bundles

---

## 💰 CLV-Based Targeting

Focus marketing spend on high-CLV customers to maximize ROI and reduce acquisition costs.

---

# 📁 Repository Structure

📦 Chinook_MusicStore

┣ 📜 Chinook_SQL_Analysis.sql

┣ 📄 Chinook_Report.docx

┣ 📊 Chinook_Presentation.pptx

┣ 📈 Visualizations

┗ 📖 README.md

---

# 🚀 How to Run

### Step 1: Import Chinook Database

Load the Chinook database into MySQL.

### Step 2: Select Database

```sql
USE Chinook;
```

### Step 3: Run Analysis Script

```sql
SOURCE Chinook_SQL_Analysis.sql;
```

### Requirements

MySQL 8.0+

---

# 🏆 Key Takeaways

🎸 Rock dominates both US and global markets.

💿 Nirvana and Jimi Hendrix tied as the highest-performing promotional albums.

📉 Overall churn reached 27.12%, concentrated in low-customer markets.

👥 Long-term customers spend significantly more than new customers.

💰 Customer Lifetime Value proved effective for identifying retention opportunities.

🚀 Data-driven marketing and loyalty initiatives can increase retention, engagement, and revenue growth.
