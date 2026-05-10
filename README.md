# 📊 Indian Sales Performance Analysis: Revenue Decline Investigation

![Project Banner](images/banner.png)

## 📋 Table of Contents
- [Executive Summary](#executive-summary)
- [Business Problem](#business-problem)
- [Data Overview](#data-overview)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Tools & Technologies](#tools--technologies)
- [Project Structure](#project-structure)
- [How to Use](#how-to-use)
- [Contact](#contact)

---

## 🎯 Executive Summary

This project analyzes 100,000 sales transactions to identify and explain revenue decline patterns. Through exploratory data analysis and root cause investigation, I discovered **consistent revenue drops in 5 out of 12 months**, averaging -X% month-over-month decline.

**Key Achievement:** Identified actionable insights that could potentially recover **$YK in lost revenue** through counter-cyclical marketing strategies.

---

## 💼 Business Problem

### Context
While analyzing sales performance data, I noticed an unusual pattern: revenue consistently declined in **February, April, June, September, and November**.

### Key Questions
1. What's driving these monthly revenue declines?
2. Is this a seasonal pattern or operational issue?
3. Which channels/categories are most affected?
4. How can we prevent future declines?

---

## 📊 Data Overview

**Source:** [Kaggle/Internal Dataset Name]  
**Period:** January - December 2024  
**Records:** 100,000 transactions  

**Features:**
- Transaction details (ID, Date, Amount)
- Product information (Category, Price)
- Sales channels (Online, Retail, Wholesale)
- Customer data (limited due to 40% missing values)

**Data Quality Issues:**
- 40% missing values in Customer_Age → Excluded from analysis
- Duplicate transactions → Removed (X records)
- Date format inconsistencies → Standardized

---

## 🔬 Methodology

### 1. Data Cleaning (Python/SQL)
```python
# Key cleaning steps:
- Removed duplicates
- Handled missing values (40% in Customer_Age)
- Standardized date formats
- Created calculated fields (Month, Quarter, YoY comparison)
```

### 2. Exploratory Data Analysis
- Revenue trend analysis (overall)
- Channel performance breakdown
- Category contribution analysis
- Price vs volume decomposition

### 3. Root Cause Analysis
- Month-over-month comparison
- Seasonal pattern identification
- Statistical significance testing
- Multi-dimensional drill-down

---

## 🔍 Key Findings

### Finding 1: Consistent Seasonal Pattern

![Revenue Trend](visualizations/screenshots/overview_dashboard.png)

**Insight:** Revenue drops average **-X%** in February, April, June, September, and November.

**Evidence:**
- February: -8.2% MoM
- April: -6.5% MoM
- June: -7.1% MoM
- September: -5.8% MoM
- November: -9.3% MoM

---

### Finding 2: Channel-Specific Impact

![Channel Analysis](visualizations/screenshots/channel_analysis.png)

**Insight:** [Channel X] experiences the steepest decline (-Y%) during affected months, while [Channel Y] remains stable.

**Breakdown:**
- Online: -X% average decline
- Retail: -Y% average decline
- Wholesale: -Z% average decline

---

### Finding 3: Root Cause Drivers

![Root Cause](visualizations/screenshots/root_cause_analysis.png)

**Primary Driver:** [Units decline / Price reduction / Category mix shift]

**Analysis:**
- Units sold decreased by X% in declining months
- Average selling price [increased/decreased] by Y%
- High-margin categories contributed Z% less revenue

---

### Finding 4: Category Performance

![Category Breakdown](visualizations/screenshots/category_breakdown.png)

**Top Contributors to Decline:**
1. [Category A]: -$XK impact
2. [Category B]: -$YK impact
3. [Category C]: -$ZK impact

---

## 💡 Recommendations

### Short-term Actions (0-3 months)

#### 1. Launch Counter-Cyclical Promotions
**What:** Targeted marketing campaigns in historically weak months  
**Expected Impact:** +X% revenue lift  
**Implementation:**
- Email campaigns 2 weeks before expected decline
- Flash sales on high-margin products
- Bundle deals to increase basket size

#### 2. Optimize Inventory Management
**What:** Adjust stock levels based on predicted demand  
**Expected Impact:** Reduce overstock by Y%  
**Implementation:**
- Lower inventory orders for declining months
- Focus on fast-moving SKUs
- Prevent end-of-month markdowns

---

### Long-term Strategy (3-12 months)

#### 3. Diversify Revenue Streams
**What:** Introduce subscription/recurring revenue model  
**Expected Impact:** Stabilize monthly cash flow  
**Implementation:**
- Launch subscription boxes for top categories
- Offer loyalty program with monthly benefits
- B2B monthly retainer contracts

#### 4. Customer Retention Programs
**What:** Proactive engagement before declining months  
**Expected Impact:** Improve customer lifetime value  
**Implementation:**
- VIP early access to new products
- Loyalty points bonus in weak months
- Personalized recommendations

---

## 🛠️ Tools & Technologies

**Data Processing:**
- Python (Pandas, NumPy)
- SQL (BigQuery)
- Google Colab

**Visualization:**
- Tableau Public
- Recharts (for interactive dashboard)

**Version Control:**
- Git & GitHub

**Analysis Techniques:**
- Time series analysis
- Cohort analysis
- Statistical testing

---

## 📁 Project Structure