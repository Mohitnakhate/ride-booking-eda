# 📊 Power BI Dashboard Guide — Ride Booking Analysis

**Dataset:** `rideBookings.csv` (1,50,000 rows)  
**Author:** Mohit Pandurang Nakhate

---

## STEP 1 — Import Data

1. Power BI Desktop → **Get Data → Text/CSV**
2. Select `rideBookings.csv`
3. **Transform Data** → Power Query Editor:
   - `Date` → Date type
   - `Booking Value`, `Ride Distance`, `Avg VTAT`, `Avg CTAT` → Decimal Number
   - `Driver Ratings`, `Customer Rating` → Decimal Number
4. **Close & Apply**

---

## STEP 2 — DAX Measures

```dax
Total Revenue = SUM(rideBookings[Booking Value])

Total Rides = COUNTROWS(rideBookings)

Completed Rides = COUNTROWS(FILTER(rideBookings, rideBookings[Booking Status] = "Completed"))

Completion Rate % = DIVIDE([Completed Rides], [Total Rides]) * 100

Cancellation Rate % = 
DIVIDE(
    COUNTROWS(FILTER(rideBookings, rideBookings[Booking Status] IN {"Cancelled by Driver","Cancelled by Customer"})),
    [Total Rides]
) * 100

Avg Booking Value = AVERAGE(rideBookings[Booking Value])

Avg Ride Distance = AVERAGE(rideBookings[Ride Distance])

Avg Driver Rating = AVERAGE(rideBookings[Driver Ratings])

Avg Customer Rating = AVERAGE(rideBookings[Customer Rating])

Driver Cancellations = COUNTROWS(FILTER(rideBookings, rideBookings[Booking Status] = "Cancelled by Driver"))

Customer Cancellations = COUNTROWS(FILTER(rideBookings, rideBookings[Booking Status] = "Cancelled by Customer"))

No Driver Found = COUNTROWS(FILTER(rideBookings, rideBookings[Booking Status] = "No Driver Found"))

Revenue Lost = 
CALCULATE(
    AVERAGE(rideBookings[Booking Value]),
    rideBookings[Booking Status] <> "Completed"
) * [No Driver Found]
```

---

## STEP 3 — Dashboard Layout (3 Pages)

---

### PAGE 1: Operations Overview

**KPI Cards (top row — 5 cards):**
- Total Rides | Completed Rides | Completion Rate % | Total Revenue | Avg Booking Value

**Charts:**
| Visual | X-axis | Y-axis | Title |
|--------|--------|--------|-------|
| Donut Chart | Booking Status | Total Rides | Booking Status Breakdown |
| Line Chart | Date (Month) | Total Revenue | Monthly Revenue Trend |
| Bar Chart | Vehicle Type | Total Revenue | Revenue by Vehicle Type |
| Bar Chart | Vehicle Type | Total Rides | Rides by Vehicle Type |

**Slicers:** Vehicle Type | Quarter | Booking Status

---

### PAGE 2: Cancellation & Driver Analysis

**KPI Cards:**
- Driver Cancellations | Customer Cancellations | Cancellation Rate % | No Driver Found | Avg Driver Rating

**Charts:**
| Visual | X | Y | Title |
|--------|---|---|-------|
| Bar Chart | Driver Cancellation Reason | Count | Why Drivers Cancel |
| Bar Chart | Reason for cancelling by Customer | Count | Why Customers Cancel |
| Bar Chart | Vehicle Type | Cancellation Rate % | Cancellation Rate by Vehicle |
| Column Chart | Avg VTAT by Vehicle Type | — | Vehicle Arrival Time Comparison |

---

### PAGE 3: Customer & Demand Insights

**KPI Cards:**
- Avg Customer Rating | Avg Driver Rating | UPI % share | Peak Hour | Avg Distance

**Charts:**
| Visual | X | Y | Title |
|--------|---|---|-------|
| Bar Chart | Hour (from Time) | Total Rides | Hourly Demand Pattern |
| Bar Chart | Day of Week | Total Rides | Weekly Demand Pattern |
| Pie Chart | Payment Method | Total Rides | Payment Method Share |
| Scatter Chart | Ride Distance | Booking Value | Distance vs Fare |
| Heatmap (Matrix) | Quarter | Vehicle Type | Revenue by Quarter & Vehicle |

---

## STEP 4 — Design Tips

```
Colors:
  Completed / Positive : #06D6A0 (Green)
  Cancelled / Alert    : #EF233C (Red)
  Revenue / Primary    : #0077B6 (Blue)
  Secondary            : #FFB703 (Orange)
  Background           : #F0F4F8

Cards: Add colored top border per KPI type
Charts: Consistent vehicle color per chart
```

---

## STEP 5 — Resume Update

Add to Projects section:

> **Ride Booking Analysis | Python, Pandas, Seaborn, Power BI**  
> Performed EDA on 1,50,000 ride records identifying 38% ride loss rate due to driver cancellations and no-driver situations. Built interactive Power BI dashboard with 3 report pages and 14 DAX measures covering revenue trends, cancellation patterns, and peak demand analysis. Delivered 5 actionable recommendations to improve completion rate and revenue.
