# ✈️ Airline Flight Delay Analysis Dashboard (Power BI)

An interactive **Power BI dashboard** analyzing airline on-time performance, delay causes, cancellations, and diversions across airports and carriers.

This project transforms raw aviation delay data into meaningful insights using **data modeling, DAX measures, and visual storytelling**.

---

## 📊 Dashboard Preview

<p align="center">
  <img src="images/airline_delay_dashboard.png" width="600">
</p>

---

## 🎯 Project Objective

The goal of this project is to analyze **flight delays and their root causes** to identify:

- Which airlines experience the most delays
- Which airports are most affected
- What are the main causes of delays
- How delay minutes are distributed across categories
- The overall operational performance of the aviation network

---

## 📁 Dataset Description

Each row in the dataset represents performance for a:

**Airline (Carrier) + Airport + Month + Year**

### Key Columns

| Column | Description |
|--------|-------------|
| `year` | Year of flight data |
| `month` | Month of flight data |
| `carrier` | Airline code |
| `carrier_name` | Airline full name |
| `airport` | Airport code |
| `airport_name` | Airport name & location |
| `arr_flights` | Total arriving flights |
| `arr_del15` | Flights delayed by 15+ minutes |
| `arr_cancelled` | Cancelled flights |
| `arr_diverted` | Diverted flights |
| `carrier_ct` | Delays caused by airline operations |
| `weather_ct` | Delays caused by weather |
| `nas_ct` | Delays caused by National Airspace System |
| `security_ct` | Delays caused by security issues |
| `late_aircraft_ct` | Delays due to late incoming aircraft |
| `arr_delay` | Total delay minutes |
| `carrier_delay` | Delay minutes due to carrier |
| `weather_delay` | Delay minutes due to weather |
| `nas_delay` | Delay minutes due to NAS |
| `security_delay` | Delay minutes due to security |
| `late_aircraft_delay` | Delay minutes due to late aircraft |

---

## 🛠 Data Preparation (Power Query)

The following transformations were performed:

- Converted columns to correct data types  
- Created a **Date column** using Year + Month  
- Replaced null delay values with 0  
- Cleaned airline and airport name fields  
- Ensured delay counts and minutes are numeric  

---

## 📐 Data Modeling

The model is built around a central **flight performance table**, enabling dynamic filtering by:

- Year / Month  
- Airline  
- Airport  

---

## 🧮 DAX Measures Used

### Flight Volume KPIs
```DAX
Total Flights = SUM(Flights[arr_flights])
Total Delayed Flights = SUM(Flights[arr_del15])
Total Cancelled Flights = SUM(Flights[arr_cancelled])
Total Diverted Flights = SUM(Flights[arr_diverted])
```
### Performance rates
```DAX
% Delayed = DIVIDE([Total Delayed Flights], [Total Flights], 0)
% Cancelled = DIVIDE([Total Cancelled Flights], [Total Flights], 0)
% Diverted = DIVIDE([Total Diverted Flights], [Total Flights], 0)
```
### Delay Minutes
``` DAX
Total Delay Minutes = SUM(Flights[arr_delay])
Carrier Delay Minutes = SUM(Flights[carrier_delay])
Weather Delay Minutes = SUM(Flights[weather_delay])
NAS Delay Minutes = SUM(Flights[nas_delay])
Security Delay Minutes = SUM(Flights[security_delay])
Late Aircraft Delay Minutes = SUM(Flights[late_aircraft_delay])
```
### Average Delay
```DAX
Avg Delay Minutes per Delayed Flight =
DIVIDE([Total Delay Minutes], [Total Delayed Flights], 0)
```

---

## 📊 Dashboard Features
🔹 KPI Cards (Top Section)
- Total Flights
- % Delayed Flights
- Average Delay Minutes
- Cancelled Flights
- Diverted Flights

🔹 Delay Analysis
- Bar Chart: Number of delayed flights by cause
- Donut Chart: Delay minutes share by cause

🔹 Airport Insights
- Top 5 Airports by Delays
- Interactive Map showing delay intensity by location

🔹 Airline Insights
- Comparison of top carriers across delay categories

🔹 Filters / Slicers
- Month-Year
- Carrier Code
- Airport Code

---

## 📌 Key Insights Enabled by the Dashboard

✔ Identify operational vs weather-related delay patterns  
✔ Detect high-risk airports for delays  
✔ Compare airline performance  
✔ Understand delay propagation from late aircraft  
✔ Track cancellation and diversion impact  

---

## 🚀 Tools & Technologies

- Power BI – Data visualization
- Power Query – Data transformation
- DAX (Data Analysis Expressions) – KPI calculations

---

## 📷 How to Use

- Open the .pbix file in Power BI Desktop
- Use the slicers to filter by month, airline, or airport
- Hover over visuals for detailed tooltips
- Explore patterns in delay causes and airline performance

---

## 👤 Author
**Sitaram Dalvi**  
AI / ML Enthusiast | Project Management Professional  