# Uber Rides Analytics Dashboard

An end-to-end **Power BI** analytics project for Uber ride data, covering bookings, cancellations/incomplete rides, and customer/driver ratings. Built with **Power Query** for data cleaning, a proper **data model** (star schema), and **DAX** measures for KPIs and calculated metrics.

---

## 📌 Project Overview

This project analyzes ride-hailing operational data to answer three core business questions:
1. How are bookings performing over time, by payment method, vehicle type, and location?
2. Where and why are rides being cancelled or left incomplete?
3. How satisfied are customers and drivers, and how does that relate to ride distance and booking value?

The result is a 3-page interactive Power BI report with cross-filtering slicers (Month, Vehicle Type, Payment Method, Issue Type) driven by a clean relational data model.

---

## 🏗️ Data Model (Star Schema)

Built entirely in Power BI's data modeling view, centered on **Fact Booking**:

```
Dim Payment      Dim Customer
     │                │
     ▼                ▼
        Fact Booking ◄──── Dim Location
     ▲          ▲
     │          │
Dim Vehicle   Dim Cancellation ── Dim InCompleteRides
```

**Fact table:** `Fact Booking`
Columns: Booking ID, Booking Status, Booking Value, Customer ID, Customer Rating, Date, Driver Ratings, Location ID, Payment ID, Ride Distance, Time, Vehicle ID, and a calculated `% CancellationRides` measure.

**Dimensions:**
- `Dim Payment` — Payment ID, Payment Method
- `Dim Customer` — Customer ID
- `Dim Location` — Pickup Location, Drop Location
- `Dim Vehicle` — Vehicle ID, Vehicle Type
- `Dim Cancellation` — Booking ID, Cancellation ID, Cancelled By, Reason, `%CancellationRides2`
- `Dim InCompleteRides` — Booking ID, Incomplete Rides Reason, InCompleteRidesID

Relationships are mostly 1-to-many from dimensions into the fact table, with `Dim Cancellation` and `Dim InCompleteRides` linked directly on `Booking ID` to isolate cancelled/incomplete rides without duplicating rows in the main fact table.

---

## 🔧 Data Preparation (Power Query)

Power Query was used to:
- Clean and standardize raw booking records (dates, IDs, categorical fields like Vehicle Type and Payment Method).
- Split cancellation/incomplete-ride reasons into a dedicated fact/dimension structure so they don't inflate the main booking fact table.
- Shape the data into the star schema above (separating payment, customer, location, and vehicle attributes out of the flat source data).
- Handle nulls/blank reasons for completed rides that were never cancelled or left incomplete.

---

## 📐 DAX Measures

Key calculated metrics powering the KPI cards and visuals include:
- `Num of Booking`, `Sum Booking Value`, `Count of Customers`, `Num of Vehicle Types`
- `%CancellationRides`, `%IncompleteRides` — cancellation/incomplete rides as a % of total bookings
- `Avg VTAT` (Vehicle Turnaround/Arrival Time), `Avg CTAT` (Customer Turnaround/Arrival Time)
- `Ave Driver Ratings`, `Ave Customer Rating`, `Ave of Ride Distance`
- Distribution measures behind the donut/pie visuals (e.g. % Cancelled by Driver vs Customer, % of Payment Methods)

---

## 📊 Dashboard Pages

### 1️⃣ Bookings Overview
- **KPIs:** Num of Booking (148.77K), Sum Booking Value (51M), Count of Customers (148.77K), Num of Vehicle Types (7)
- Total Bookings Value Over Time (monthly trend)
- Distribution of Booking Status (Completed, Cancelled by Driver, Cancelled by Customer, No Driver Found, Incomplete)
- Distribution of vehicle types (Auto, Go Mini, Go Sedan, Bike, Premier Sedan, eBike, Uber XL)
- Most Pick Up Locations (world map)
- % of Payment Methods (UPI, Cash, Uber Wallet, Credit Card, Debit Card)
- Slicers: Month, Payment Methods, Vehicle Type

### 2️⃣ Cancellations & Incomplete Rides
- **KPIs:** Num Cancellation Rides (37.19K), %CancellationRides (25%), Num InComplete Rides (8927), %IncompleteRides (6%)
- Num of Cancellation / Incomplete Rides trend by month
- Reasons for incomplete rides (Customer Demand, Vehicle Breakdown, Other Issue)
- Top 5 reasons for cancellation (Customer related issue, customer coughing/sick, personal & car related issues, more than permitted people, wrong address)
- Distribution of Cancellation Rides by who cancelled (Driver 72.03%, Customer 27.97%)
- Slicers: Issue Type, Month, Vehicle Type

### 3️⃣ Ratings & Vehicle Performance
- **KPIs:** Avg VTAT (7.86), Avg CTAT (19.82), Ave Driver Ratings (4.23), Ave Customer Rating (4.40), Ave of Ride Distance (16.76)
- Vehicle Types by VTAT / CTAT / Ride Distance
- Booking values vs. Customer Rate (scatter plot)
- Customer & Driver Rate by Vehicle Type (comparison bars)
- Slicers: VTAT/CTAT/Ride Distance metric selector, Month, Vehicle Type

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Data Cleaning / Transformation | Power Query (M) |
| Data Modeling | Power BI (star schema, relationships) |
| Calculations / KPIs | DAX |
| Visualization | Power BI dashboards |

---

## 📂 Suggested Repo Structure

```
uber-rides-analytics/
├── data/
│   └── raw_bookings.csv          # Source dataset
├── powerquery/
│   └── transformations.md        # Documented Power Query steps
├── model/
│   └── star_schema.png           # Data model diagram
├── dashboards/
│   └── uber_rides_analysis.pbix
└── README.md
```

---

## 📈 Future Improvements
- Add a driver-level dimension (`Dim Driver`) to analyze performance per driver, not just per vehicle type.
- Break down cancellations by location to spot geographic hotspots.
- Add time-of-day analysis (peak cancellation/incomplete-ride hours).
- Build a DAX-driven cohort view of repeat vs. one-time customers.

---

## 👤 Author
Data Analytics Project — Power BI (Power Query, Data Modeling, DAX).
