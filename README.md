# Mining Equipment Reliability & Maintenance Analytics Dashboard

## Project Overview

This project demonstrates how Business Intelligence can be applied to maintenance and reliability management in a mining environment.

The solution was inspired by real-world SAP PM (Plant Maintenance) processes used in mining, metallurgy, and heavy industry.

The dashboard helps monitor:

- Equipment reliability
- Maintenance performance
- Downtime
- Work order execution
- Maintenance costs
- Root Cause Analysis (RCA)

The project was developed in Power BI using a combination of an open Predictive Maintenance dataset and additional business entities that simulate real CMMS/SAP PM processes.

---

## Business Problem

Mining operations depend heavily on equipment availability and reliability.

Unexpected failures can result in:

- Production losses
- Increased maintenance costs
- Safety risks
- Reduced operational efficiency

The objective of this project is to provide decision-makers with actionable insights into equipment performance and maintenance activities.

---

## Dataset

### Source Dataset

AI4I 2020 Predictive Maintenance Dataset

The original dataset contains:

- Air Temperature
- Process Temperature
- Rotational Speed
- Torque
- Tool Wear
- Machine Failure

### Additional Business Entities

To simulate a realistic maintenance environment, the following datasets were created:

- Equipment Master Data
- Failure Events
- Work Orders
- Maintenance Costs

These entities were designed to resemble SAP PM / CMMS structures commonly used in industrial environments.

---

## Data Model

![Data Model](screenshots/data_model.png)

The model follows a star-schema-inspired approach:

### Dimensions

- Equipment
- Calendar

### Fact Tables

- Sensor Readings
- Failure Events
- Work Orders
- Maintenance Costs

---

## Dashboard Pages

---

### 1. Executive Dashboard

![Executive Dashboard](screenshots/executive_dashboard.png)

Provides a high-level overview of:


- Availability
- PM Compliance
- Failure Count
- Open Work Orders
- Maintenance Cost
- Planned vs Unplanned Maintenance Ratio

Business Questions:

- Is equipment reliability improving?
- Are maintenance activities being executed effectively?
- Which areas generate the highest maintenance costs?

---

### 2. Reliability Analytics Dashboard

![Reliability Dashboard](screenshots/reliability_analytics.png)

Focuses on:

- Failure Analysis
- RCA Monitoring
- Critical Equipment Monitoring
- Downtime Analysis

Business Questions:

- What are the most common failure modes?
- Which assets generate the most failures?
- How effective is the RCA process?
- Which critical assets require attention?

---

### 3. Maintenance Performance Dashboard

![Maintenance Dashboard](screenshots/maintenance_performance.png)

Focuses on:

- PM Compliance
- Maintenance Workload
- Open Work Orders
- Planned vs Actual Hours
- Maintenance Cost by Work Type

Business Questions:

- Are preventive maintenance activities completed on time?
- How large is the maintenance backlog?
- Which maintenance types consume the largest share of resources?

---

## Key KPIs

### Reliability

- Failure Count
- MTBF
- Availability
- Total Downtime

### Maintenance

- PM Compliance
- Planned vs Unplanned Ratio
- Open Work Orders
- Schedule Adherence

### Financial

- Total Maintenance Cost
- Cost per Failure

---

## Key Insights

- Overheating is the dominant failure mode.
- SAG Mill equipment generates the highest number of failures.
- PM Compliance exceeds 90%.
- Planned maintenance represents approximately 64% of all maintenance activities.
- Critical equipment contributes significantly to downtime and maintenance costs.

---

## Tools & Technologies

- Power BI
- DAX
- Power Query
- Python
- Pandas
- Jupyter Notebook
- GitHub

---

## Future Improvements

Planned future developments include:

- Predictive Maintenance Models
- Failure Probability Prediction
- Remaining Useful Life (RUL) Estimation
- Anomaly Detection
- Maintenance Optimization

The same business domain will be extended into Machine Learning and Data Science projects.

---

## Author

Serik Karybayev

Background:
- 10+ years in SAP PM / Maintenance Management
- Product Analyst"# mining-equipment-reliability-dashboard" 
