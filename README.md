# Airport Passenger Forecast Dashboard

A professional dashboard project demonstrating **SQL-based data aggregation** and **Svelte visualizations** for airport passenger predictions.

---

## Overview
This project shows how to transform raw flight and passenger prediction data into actionable insights. It combines **SQL** for data processing and **Svelte** for interactive frontend visualizations. The goal is to analyze and visualize predicted passenger traffic at airports for specific dates and terminals.

---

## Workflow

1. **Import Raw Data**  
   - `flights.csv` and `predicted_passengers.csv` are loaded into a MySQL database.

2. **Data Processing with SQL**  
   - Join flights with predicted passengers using `(flight_number, date)`.  
   - Aggregate data for different analyses: top continents, daily totals, hourly traffic per terminal.  
   - Example queries:
     - Top 5 continents on 14 June 2025  
     - Daily total passengers  
     - Hourly passenger traffic per terminal on 14 June 2025

3. **Export Query Results**  
   - Each query result exported as a small CSV for visualization.

4. **Visualization in Svelte**  
   - Load exported CSVs into Svelte.  
   - Render charts using **Chart.js** or **D3.js**.  
   - Provides interactive visualizations for easy insights.

---

## Reports

| Report | Description |
|--------|-------------|
| Top 5 Continents | Shows the continents with the highest predicted passengers on 14 Jun 2025 |
| Daily Totals | Displays total predicted passengers per day |
| Hourly Terminal Traffic | Hour-by-hour passenger count for each terminal on 14 Jun 2025 |

---

## Tools & Technologies
- **MySQL** – Data aggregation and SQL queries  
- **Svelte** – Frontend dashboard framework  
- **Chart.js / D3.js** – Interactive visualizations  
- **CSV** – Data import/export format

---

## Key Skills Demonstrated
- Data modeling and table joins in SQL  
- Aggregation and grouping for business insights  
- Data visualization in a modern frontend framework  
- Clear workflow from raw data → processed data → interactive dashboard

---

## Usage
1. Clone the repo.  
2. Place raw CSVs in the `/data` folder.  
3. Import CSVs into MySQL and run the SQL queries provided.  
4. Export query results into `/data/results`.  
5. Open `Svelte` project and load the CSVs into charts.  
6. Start the Svelte app to see interactive dashboards.

---

## Project Notes
- Designed as a demo for **interview purposes**, showing both **SQL proficiency** and **frontend visualization skills**.  
- Can be extended with live database connections or additional visualization types in a production environment.
