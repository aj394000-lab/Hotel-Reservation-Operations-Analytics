# Stay Point Hospitality — Hotel Reservation Operations Analytics (Power BI)

An interactive 6-page Business Intelligence dashboard built in **Microsoft Power BI** to evaluate hotel reservation demand, guest booking behaviour, stay completion rates, staff and room utilization, and operational problem areas across multiple Stay Point Hospitality properties.

---

## Project Overview

Hospitality operations depend on balancing room availability, channel demand, staff allocation, and cancellation risks. This project transforms raw hotel reservation and stay records into actionable insights across six focused report pages:

1. **Booking Demand** — Tracks total bookings, revenue, average booking value, time-series trends (2024–2026), property-level demand, booking channels, and requested room categories.
2. **Guest Booking Behaviour** — Evaluates total unique guests, repeat booking frequency, Individual vs. Corporate booking split, and top revenue-generating guests.
3. **Stay Performance** — Monitors total stays, checked-out stays, completion rate percentage, and stay distribution across hotels.
4. **Staff & Room Performance** — Measures operational efficiency using stays per staff member, bookings per room, room-type utilization, and staff workload distribution.
5. **Booking & Stay Problems** — Highlights cancelled bookings, no-shows, property-wise problem rates, and service request tiers (`Normal (0–2)` vs. `High (3+)`).
6. **Executive Summary** — Consolidates headline metrics, stay status breakdowns by guest type, and strategic recommendations for leadership.

---

## Key Metrics & Findings

| Metric / KPI | Value |
| :--- | :--- |
| **Total Bookings** | ~2,800 (3K card display) |
| **Total Booking Revenue** | 45.82M (45,823,178.73) |
| **Average Booking Value** | 16.37K |
| **Total Guests** | 339 |
| **Bookings Per Guest** | 8.26 |
| **Corporate Booking Share** | 32% (897 Corporate vs. 1,903 Individual) |
| **Stay Completion Rate** | 66% (2K Checked-Out out of 3K Total Stays) |
| **Stays Per Staff** | 45.71 |
| **Bookings Per Room** | 4.70 |
| **Cancelled / No-Show Bookings** | 480 Cancelled \| 542 No-Show |
| **Overall Problem Rate** | 32% |

### Actionable Insights
* **Inventory & Pricing Alignment:** *StayPoint Mumbai Grand* and *StayPoint Mumbai Residency* lead reservation volume, while *Standard* rooms represent the highest demand tier across all booking channels (Mobile App, Phone, Travel Agent, Walk-in, Website).
* **Corporate Growth Opportunity:** Individual travelers drive ~68% of bookings; targeted corporate partnerships can diversify occupancy and stabilize weekday demand.
* **Staff Allocation:** Balancing front-desk and housekeeping rosters around peak booking windows and high-turnover *Standard* and *Deluxe* rooms can improve turnaround times.
* **Reducing Cancellations & No-Shows:** Properties such as *StayPoint Kochi Palace*, *StayPoint Indore Plaza*, and *StayPoint Ahmedabad Plaza* exhibit the highest problem rates, while 186 stays with `High (3+)` service requests require proactive guest support.

---

## Tools & Skills Used

* **Power BI Desktop** — Interactive multi-page dashboard design, slicers, KPI cards, and visual storytelling
* **Power Query** — Data cleaning, transformation, and schema preparation
* **DAX (Data Analysis Expressions)** — Custom KPI measures for revenue, completion rates, problem rates, per-guest averages, and staff/room ratios

---

## Repository Structure

```text
├── Power BI Project.pbix          # Main Power BI report file
├── Power_BI_Project_Final.pdf     # Exported 6-page dashboard report
├── screenshots/                   # Dashboard page previews for README
└── README.md                      # Project documentation
