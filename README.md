# 📊 AI Agency Profitability & Financial Intelligence Dashboard

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange?logo=n8n)
![Gemini](https://img.shields.io/badge/Google-Gemini%20AI-blue?logo=google)
![Analytics](https://img.shields.io/badge/AI-Financial%20Analysis-green)
![Slack](https://img.shields.io/badge/Slack-Notifications-purple?logo=slack)
![License](https://img.shields.io/badge/License-MIT-yellow)

An **AI-powered financial analytics workflow** designed for digital marketing agencies to track **real-time profitability, marketing performance, and operational efficiency**.

The system aggregates financial and operational data from multiple platforms, calculates key profitability metrics, and uses **Google Gemini AI** to generate an executive financial summary delivered directly to **Slack**.

This project is developed and maintained by **Arcthane AI**.

---

# 🚀 Overview

The **AI Agency Profitability & Financial Intelligence Dashboard** acts as a **centralized financial brain for digital marketing agencies**.

Instead of manually combining data from multiple platforms, this workflow automatically gathers data from advertising platforms, payment processors, and time-tracking tools to calculate **accurate financial metrics**.

It then uses **AI-powered analysis** to provide actionable insights into the agency’s performance.

The workflow calculates and tracks metrics such as:

* Gross Profit
* Net Profit Margin
* Return on Ad Spend (ROAS)
* Operational Efficiency

An **AI-generated executive summary** is sent to **Slack**, while detailed financial data is logged in **Google Sheets** for historical analysis.

---

# ⚙️ Key Features

### 📡 Multi-Source Data Aggregation

The workflow automatically collects data from multiple business tools including:

* Facebook Ads
* Google Ads
* Shopify
* Stripe
* Clockify

---

### 💰 Smart Cost Allocation

Automatically calculates operational costs including:

* Platform fees
* Advertising spend
* Employee time cost
* Monthly software expenses
* Agency overhead

---

### 🧠 AI Financial Analysis

Uses **Google Gemini AI** to analyze calculated metrics and generate a **human-readable financial summary**.

The AI acts as a **virtual CFO**, providing insights into:

* Profitability trends
* Marketing efficiency
* Cost performance
* Business health

---

### 📢 Automated Executive Reports

Sends financial summaries and alerts directly to **Slack**, allowing agency owners to monitor business performance in real time.

---

### 📊 Historical Data Tracking

All calculated financial metrics are automatically stored in **Google Sheets** for:

* Trend analysis
* Financial reporting
* Long-term performance monitoring

---

# 🧠 Tech Stack

**Automation Platform**

* n8n Workflow Automation

**AI Analysis**

* Google Gemini AI

**Marketing Platforms**

* Facebook Marketing API
* Google Ads

**Financial Platforms**

* Stripe
* Shopify

**Time Tracking**

* Clockify

**Data Storage**

* Google Sheets

**Notifications**

* Slack

---

# 📂 Workflow Structure

```
ai-agency-financial-dashboard/
│
├── workflow/
│   └── agency-financial-analytics.json
│
├── nodes/
│   ├── DataAggregation
│   ├── RevenueCalculation
│   ├── CostAllocation
│   ├── ProfitMetricsCalculator
│   ├── GeminiAIAnalyzer
│   ├── SlackNotifier
│   └── GoogleSheetsLogger
│
└── README.md
```

---

# ⚙️ Setup

### 1️⃣ Configure Credentials

Authenticate the following services in **n8n**:

* Clockify
* Stripe
* Shopify
* Facebook Marketing API
* Google Ads
* Google Sheets
* Google Gemini API
* Slack

---

### 2️⃣ Prepare Google Sheets

Create a new **Google Sheet** with the following headers in **Row 1**:

```
timestamp, date, totalRevenue, totalAdSpend, facebookAdSpend, googleAdSpend, totalTimeCost, grossProfit, profitMargin, roas
```

This sheet will store historical financial metrics.

---

### 3️⃣ Adjust Logic Configuration

Open the **Code (JavaScript) node** and configure your agency’s financial model:

```javascript
const CONFIG = {
  platformFeeRate: 0.029,      // Stripe / Shopify fees
  monthlySoftwareCosts: 500,   // Monthly SaaS tools
  overheadRate: 0.30,          // Operational overhead
  minProfitMargin: 20          // Target profit margin
};
```

You can modify these values to match your agency’s cost structure.

---

### 4️⃣ Remove Mock Data

The template includes **Set nodes with mock data** for testing.

When ready for production:

1. Bypass the mock nodes
2. Connect the API nodes directly to the **Merge node**

This will enable **live data processing**.

---

# 📊 Example Output

The workflow calculates key metrics such as:

| Metric        | Description                                   |
| ------------- | --------------------------------------------- |
| Total Revenue | Combined revenue from Stripe & Shopify        |
| Ad Spend      | Total spend from Google Ads and Facebook Ads  |
| Gross Profit  | Revenue minus marketing and operational costs |
| Profit Margin | Net profitability percentage                  |
| ROAS          | Return on ad spend                            |

---

# 🎯 Future Improvements

* Agency dashboard visualization
* Multi-client profitability tracking
* AI financial forecasting
* Budget optimization recommendations
* Automated monthly financial reports

---

# 🏢 About Arcthane AI

**Arcthane AI** develops intelligent automation systems, AI platforms, SaaS tools, and scalable software solutions for modern businesses.

The company focuses on building **AI-powered automation workflows that help organizations optimize operations, analyze data, and make smarter decisions**.

This project is part of the **Arcthane AI AI automation and business intelligence portfolio**.

---

If you want, I can also show you **a trick used by top GitHub repos** to make READMEs look **10× more professional (with architecture diagrams, animated workflow previews, and badges)**.
