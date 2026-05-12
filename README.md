# LOGISTICS-CAPSTONE-PROJECT
# Capstone Project: Safety, Route & Fuel Efficiency Analysis

## Project Overview
This capstone project analyzes fleet operations across safety incidents, route profitability, fuel efficiency, and system performance to uncover actionable insights for cost reduction and operational improvement.

## Tools Used
- **Power BI** – Interactive dashboards and visualizations
- **Power Query** – Data cleaning and transformation
- **DAX** – Calculated measures and KPIs
- **Excel** – Data preparation

---

## Dashboards & Key Findings

### 1. Safety and Incident Analysis
**Total Incidents:** 170  
**Incident Rate:** 0.20% of trips  
**Peak Incident Month:** July  
**Driver with most incidents:** DRV00003 (6 incidents)

**Incidents by Type:**
- DOT Violation: 39 incidents (22.94%) – Highest
- Equipment Damage: $740,870.73 – Highest claim amount

**DAX Measures Used:**
- Total Incidents = COUNT(incidents[incident_id])
- Incident Rate = DIVIDE([Total Incidents], [Total Trips]) * 100

**Recommendations:**
- Investigate DOT violations root causes
- Review driver DRV00003's performance
- Increase safety training before July

---

### 2. Route and Profit Analysis
**Total Profit:** $170.70M

**Most Profitable Route:**
- Philadelphia Seafood Route: $8,519,138.22

**Top Routes by Profit:**
| Route | Profit |
|-------|--------|
| Seattle Seafront/Chartwells | $6,514,000 |
| Seattle Seafront/Seapark | $5,519,138 |
| Portland/Centre | $5,314,000 |

**DAX Measures Used:**
- Total Profit = SUM(profits[profit_amount])
- Profit by Route = CALCULATE([Total Profit], routes[route_name])

**Power Query Transformations:**
- Cleaned route names
- Removed duplicate entries
- Standardized date formats

**Recommendations:**
1. Analyze why Charlotte Portland is more efficient and apply to Philadelphia
2. Compare truck types, distance, load weight, and driver experience
3. Implement fuel-efficient driving training
4. Conduct driver swap pilot program

---

### 3. Fuel Efficiency & Trip Analysis
**Total Trips:** 85K  
**Total Distance:** 122M miles  
**Fuel Efficiency:** 5.2 mpg  
**Total Fuel Cost:** $91.83M

**Peak Trip Month:** July (737 trips)  
**Lowest Trip Month:** February (6,636 trips)

**DAX Measures Used:**
- Fuel Efficiency = DIVIDE([Total Distance], [Total Fuel Gallons])
- Total Fuel Cost = SUM(fuel[cost])

**Fuel Cost Insight:** Based on industry averages, fuel represents 30-35% of operating expenses. Estimated operating expenses: $280-300M range.

---

### 4. CPU Usage and Load Analysis
System performance monitoring across 100 data points showing CPU usage patterns and load distribution for operational systems.

**Power Query Used For:**
- Loading and transforming system logs
- Aggregating CPU data by time intervals

---

## Overall Recommendations
1. Reduce DOT violations through driver training
2. Optimize Philadelphia Seafood route efficiency
3. Lower fuel costs by improving mpg from 5.2
4. Prepare fleet for July peak month
5. Investigate driver DRV00003's incident patterns

## Author
Daniel Ngwaba
