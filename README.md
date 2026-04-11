# AtliQ-Hotels-Hospitality-Data-Analysis


## 📌 Project Overview
A Python-based analysis of AtliQ Hotels' booking and revenue data 
to understand how occupancy rates, room categories, booking platforms, 
and seasonal trends influence overall hospitality revenue performance.

---

## 🏢 About AtliQ Hotels
AtliQ Hotels is a premium hospitality brand operating across 
multiple cities in India. The management needed data-driven insights 
to improve occupancy rates, optimize pricing strategies, and 
maximize revenue across properties and booking channels.

---

## 🎯 Objective
To analyze raw booking and revenue data using Python and transform 
it into structured insights across cities, room types, and booking 
channels — enabling smarter decisions on pricing, capacity, and 
platform strategy.

---

## 🛠️ Tools & Technologies
| Tool | Purpose |
|---|---|
| Python | Core Analysis |
| Pandas | Data Manipulation & Transformation |
| Matplotlib | Data Visualization |
| Jupyter Notebook | Development Environment |

---

## 📂 Dataset
| File | Description |
|---|---|
| dim_date.csv | Date dimension table |
| dim_hotels.csv | Hotel property details |
| dim_rooms.csv | Room category details |
| fact_bookings.csv | Individual booking records |
| fact_aggregated_bookings.csv | Aggregated booking data |

---

## 🔄 Project Workflow

### 1️⃣ Data Import & Exploration
- Loaded 5 datasets using Pandas
- Explored shape, columns, data types
- Identified null values and anomalies

### 2️⃣ Data Cleaning
- Removed invalid guest records (negative values)
- Handled outliers in revenue_generated column
- Treated null ratings appropriately
- Filled missing values in aggregated bookings

### 3️⃣ Data Transformation
- Created occupancy percentage column
- Merged dimension and fact tables
- Aggregated data by city, room type & platform
- Appended new August data to existing dataset

### 4️⃣ Insights Generation
- Average occupancy by room category
- Occupancy rate per city
- Weekday vs Weekend occupancy comparison
- June month city-wise occupancy analysis
- Revenue realized per city
- Month-by-month revenue trends
- Revenue by hotel type
- Revenue by booking platform

---

## 💡 Key Business Insights
- 🏨 **Presidential Suite (RT4)** drives highest revenue — 
  premium segment is the top revenue contributor
- 📅 **Weekends** show consistently higher occupancy than 
  weekdays — strong leisure demand pattern
- 🌏 **City-wise revenue** varies significantly — 
  select markets outperform others substantially
- 📊 **June occupancy** differs across cities — 
  location-based pricing can optimize revenue
- 💻 **Booking platform mix** impacts margins — 
  direct online vs third-party contribution needs strategic review

---

## 📸 Project Screenshots
> *(Add your screenshots here after uploading)*

---

## 📁 Files in This Repository
| File | Description |
|---|---|
| `hotels_analysis.ipynb` | Complete analysis notebook |
| `README.md` | Project documentation |

---

## 🔗 Links
- 🌐 [Portfolio](https://codebasics.io/portfolio/Mrunal-Deshpande)
- 💼 [LinkedIn](https://www.linkedin.com/in/deshpandemrunal/)
  

---

## 👩‍💻 Author
**Mrunal Deshpande**
[LinkedIn](https://www.linkedin.com/in/deshpandemrunal/) | [Portfolio](https://codebasics.io/portfolio/Mrunal-Deshpande) 
