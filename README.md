# Transport for London (TfL) Commuter Trends & Congestion Tracker

## Project Overview

This project analyses Transport for London (TfL) commuter journey data using Python, MySQL, SQL, and Power BI. It demonstrates an end-to-end data analytics pipeline, from data engineering and anomaly detection to business intelligence dashboards.

The project focuses on identifying commuter trends, detecting data anomalies, classifying congestion levels using a rule-based AI expert system, and presenting actionable insights through interactive dashboards.

---

## Tech Stack

- **Python**
  - pandas
  - SQLAlchemy
  - Custom Rule-Based AI (Forward-Chaining Expert System)

- **SQL**
  - MySQL

- **Power BI**
  - Power Query
  - DAX
  - Interactive Dashboards

---

# Phase 1 – Python Data Engineering & Rule-Based AI

### Data Ingestion
- Load TfL commuter journey dataset
- Convert dates and times into pandas datetime format
- Clean and standardise data

### Anomaly Detection
Detect impossible journeys including:
- Tap-out before tap-in
- Journey duration less than one minute
- Invalid or corrupted records

Corrupted records are stored separately in:

```
tfl_quarantined_data.csv
```

### Feature Engineering

Generate new features including:

- Total Journey Duration
- Cost Per Minute
- Time of Day
  - Peak AM
  - Off-Peak
  - Peak PM

### Rule-Based AI Expert System

A deterministic forward-chaining expert system classifies congestion levels using predefined business rules.

Example rule:

```
IF Time_of_Day = Peak AM
AND Delay_Minutes > 15
AND Total_Journey_Duration > 60

THEN Congestion_Tier = Severe Friction
```

Congestion categories:

- Smooth
- Minor Delays
- High Friction
- Severe Friction

### Database Loading

The cleaned and enriched dataset is automatically loaded into MySQL using SQLAlchemy.

Database Table:

```
tfl_commuter_trends
```

---

# Phase 2 – SQL Analysis

The project includes advanced SQL analysis using:

- HAVING clauses
- Correlated Subqueries
- Conditional Aggregation

SQL Tasks:

1. Chronic Bottleneck Detection
2. Overcharged Commuter Detection
3. Peak vs Off-Peak Journey Comparison
4. Ghost Tap Infrastructure Audit

---

# Phase 3 – Power BI Dashboard

The Power BI dashboard includes:

- Passenger volume trends
- Average delay analysis
- Transport mode slicers
- Congestion tier filtering
- Geographic congestion map
- Dynamic text narrative using DAX
- Conditional KPI formatting
- What-If parameter simulation
- Recovered Man-Hours calculation

---

## Project Workflow

```
CSV Dataset
      │
      ▼
Python Data Cleaning
      │
      ▼
Anomaly Detection
      │
      ▼
Feature Engineering
      │
      ▼
Rule-Based AI Classification
      │
      ▼
MySQL Database
      │
      ▼
SQL Analysis
      │
      ▼
Power BI Dashboard
```

---

## Learning Outcomes

This project demonstrates:

- Data Engineering
- Data Cleaning
- Feature Engineering
- Rule-Based Artificial Intelligence
- SQL Query Design
- Database Management
- Business Intelligence
- Dashboard Development
- Data Storytelling

---

## Author
**Sangeetha Rajesh**

GitHub: https://github.com/sangeetharajesh1917

**Your Name**

GitHub: https://github.com/yourusername
