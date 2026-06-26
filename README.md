# 🚗 Ride Booking Analysis — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-4C72B0)
![Power BI](https://img.shields.io/badge/PowerBI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## 📌 Project Overview

Comprehensive Exploratory Data Analysis on a **1,50,000 ride booking dataset** covering January–December 2024. The analysis uncovers operational inefficiencies, demand patterns, revenue drivers, and customer behavior to provide actionable business recommendations for a ride-hailing platform.

---

## 📁 Project Structure

```
ride-booking-eda/
│
├── Riding_Analysis_EDA.ipynb        # Main EDA notebook (Python)
├── rideBookings.csv                 # Raw dataset (1,50,000 rows)
├── requirements.txt                 # Python dependencies
├── README.md                        # Project documentation
│
├── powerbi/
│   ├── Ride_Booking_Dashboard.pbix  # Interactive Power BI Dashboard
│   └── PowerBI_Guide_Riding.md      # DAX measures + dashboard guide
│
└── plots/                           # All visualizations (10 charts)
    ├── 01_booking_status.png
    ├── 02_monthly_revenue.png
    ├── 03_vehicle_type.png
    ├── 04_cancellation_reasons.png
    ├── 05_payment_method.png
    ├── 06_hourly_demand.png
    ├── 07_ratings.png
    ├── 08_distance_vs_value.png
    ├── 09_day_of_week.png
    └── 10_quarterly_heatmap.png
```

---

## 📊 Dataset

| Detail | Info |
|--------|------|
| Rows | 1,50,000 ride bookings |
| Period | January – December 2024 |
| Format | CSV |
| Columns | 21 |

---

## 📈 Key Metrics

| Metric | Value |
|--------|-------|
| Total Rides | 1,50,000 |
| Completed Rides | 93,000 (62%) |
| Total Revenue | ₹4.73 Crore |
| Avg Booking Value | ₹508 |
| Avg Ride Distance | 24.6 km |
| Driver Cancellation Rate | 18% |
| Avg Driver Rating | 4.23 / 5 |
| Avg Customer Rating | 4.40 / 5 |

---

## 🔍 Analysis Performed

1. **Booking Status Distribution** — Completion vs cancellation breakdown
2. **Monthly Revenue Trend** — 12-month revenue pattern
3. **Vehicle Type Analysis** — Revenue and volume by vehicle category
4. **Cancellation Analysis** — Customer vs driver cancellation reasons
5. **Payment Method Analysis** — Share and avg value by payment type
6. **Hourly Demand Pattern** — Peak hour identification
7. **Ratings Distribution** — Driver and customer rating analysis
8. **Distance vs Booking Value** — Correlation analysis
9. **Day of Week Demand** — Weekday vs weekend patterns
10. **Quarterly Revenue Heatmap** — Vehicle performance across Q1–Q4

---

## 💡 Key Insights

| # | Insight |
|---|---------|
| 1 | **38% rides lost** to cancellations and no-driver situations |
| 2 | **Driver cancellations (27K)** far exceed customer cancellations (10.5K) |
| 3 | **Auto & Go Mini** dominate volume — budget segment is the core market |
| 4 | **Peak hours: 8–10 AM & 5–8 PM** — clear office commute pattern |
| 5 | **Friday–Sunday** see highest demand — weekend surge opportunity |
| 6 | **UPI is #1 payment method** (45%) — digital-first customer base |
| 7 | Strong positive correlation between ride distance and booking value |
| 8 | **Q3 & Q4 revenue higher** — summer + festive season effect |

---

## ✅ Business Recommendations

- **Driver Retention Program:** Incentivize drivers to reduce 18% cancellation rate
- **Surge Pricing:** Dynamic pricing on weekends and peak hours (8–10 AM, 5–8 PM)
- **Supply Boost:** Increase driver availability to capture 10.5K lost "No Driver" rides
- **Premium Upsell:** Promote Premier Sedan & Uber XL on weekends for higher revenue
- **UPI Cashback:** Reward UPI payments to accelerate digital adoption

---

## 📊 Power BI Dashboard

Interactive Power BI dashboard included in the `powerbi/` folder.

| Feature | Details |
|---------|---------|
| File | `Ride_Booking_Dashboard.pbix` |
| Report Pages | 3 (Operations Overview, Cancellation Analysis, Customer Insights) |
| DAX Measures | 14 (Revenue, Completion Rate, Cancellation Rate, MoM Growth, etc.) |
| Visuals | 10+ charts with interactive slicers |
| Slicers | Vehicle Type, Quarter, Booking Status, Payment Method |

**To open:**
1. Download `powerbi/Ride_Booking_Dashboard.pbix`
2. Open with **Power BI Desktop** (free from Microsoft)
3. Load `rideBookings.csv` when prompted

**Dashboard Guide:** See `powerbi/PowerBI_Guide_Riding.md` for complete DAX measures and build instructions

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/Mohitnakhate/ride-booking-eda.git
cd ride-booking-eda

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook Riding_Analysis_EDA.ipynb
```

---

## 📦 Requirements

```
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.6.0
seaborn>=0.12.0
jupyter>=1.0.0
```

---

## 👤 Author

**Mohit Pandurang Nakhate**  
B.Tech Computer Science & Engineering — K.D.K. College of Engineering, Nagpur  
📧 mohitpandurangnakhate@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/mohitnakhate) | [GitHub](https://github.com/Mohitnakhate)
