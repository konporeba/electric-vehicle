# ⚡ EV Charging Infrastructure & Sales Trends in the US

![Electric vehicle charging](ev_charging.png)

A data analysis of how the US electric vehicle market and its charging network grew together. It uses **Python, pandas and seaborn** on public data from the US Department of Energy's **Alternative Fuels Data Center (AFDC)**. The analysis is written from the point of view of a data analyst at an EV charging network operator who is supporting strategic infrastructure planning.

---

## 📌 Project Overview

As electric vehicles become mainstream, charging infrastructure has to keep up with demand. This project combines three datasets (public charging, private charging and EV sales by model) to answer one practical question:

> **Is charging infrastructure growing in step with EV adoption, and where are the opportunities?**

The workflow covers data profiling, distribution and outlier analysis, aggregating sales by year and by model, and combined trend analysis across all three sources. Each step comes with written interpretation that a business reader can follow.

## 🔍 Key Insights

**📈 EV sales grew about 20× in 7 years**
- US EV sales rose from **17,763 units (2011)** to a peak of **361,315 units (2018)**.
- In 2019 sales dipped to about **326,600**, which could reflect a market correction, subsidy phase-outs or buyers waiting for new models.

**🔌 Public charging is expanding much faster than private**
- Public charging ports grew **about 8×**, from 16,619 (2013) to **136,513 (2022)**. Growth accelerated sharply after 2018.
- Public station locations grew from 6,938 to **53,764** over the same period.
- Private ports grew more slowly (3,695 → 19,993, 2014–2022) and stayed mostly flat until 2019.

**🚗 Tesla dominates the model mix**
- The **Tesla Model 3** is the best-selling EV in the dataset at about 296,000 units, followed by the Tesla Model S, Chevy Volt and Nissan Leaf.
- Three Tesla models (3, S and X) are in the top 6, which shows brand strength across segments.

**⚖️ Infrastructure vs. adoption**
- Sales and charging ports trend upward together. However, annual vehicle sales are far larger than the number of new ports added each year, which points to a potential **charging bottleneck** and a clear growth opportunity for network operators.

## 🗂️ Datasets

**Source:** US Department of Energy, Alternative Fuels Data Center. Yearly snapshots are taken each December.

| File | Coverage | Columns | Description |
|------|----------|---------|-------------|
| `public_ev_charging.csv` | 2013–2022 | `year`, `public_ports`, `public_station_locations` | Publicly owned charging ports and stations |
| `private_ev_charging.csv` | 2014–2022 | `year`, `private_ports`, `private_station_locations` | Privately owned charging ports and stations |
| `ev_sales.csv` | 2011–2019 | `Vehicle`, `year`, `sales` | Annual US sales for 55 EV models (some model-years are missing) |

## 🛠️ Methodology

1. **Data profiling:** checked shape, data types, summary statistics and missing values for each dataset.
2. **Distribution and outlier analysis:** used histograms and box plots to find skewness, clusters and extreme values. For example, a capped-axis box plot shows the core sales distribution that a few very high-volume models otherwise hide.
3. **Aggregation:** summed EV sales by year and by vehicle model to find growth trends and top performers.
4. **Data integration:** reshaped the three sources into one long-format table (`year`, `value`, `type`) so they can be compared side by side.
5. **Trend visualization:** built a multi-series line chart comparing sales, public ports and private ports over time.
6. **Business interpretation:** each analysis step is followed by written findings and possible explanations.

## 🧰 Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## 📁 Repository Structure

```
electric-vehicle/
├── electric_vehicle.ipynb                          # Full analysis notebook
├── public_ev_charging.csv                          # Public charging ports & stations
├── private_ev_charging.csv                         # Private charging ports & stations
├── ev_sales.csv                                    # EV sales by model and year
├── Inspecting Electric Vehicle Charging Trends.pdf # Exported report of the analysis
├── ev_charging.png                                 # Project header image
└── README.md
```

## ▶️ How to Run

```bash
git clone https://github.com/konporeba/electric-vehicle.git
cd electric-vehicle
pip install pandas matplotlib seaborn jupyter
jupyter notebook electric_vehicle.ipynb
```

To view the results without running any code, open **`Inspecting Electric Vehicle Charging Trends.pdf`**.

## 💡 Skills Demonstrated

- Exploratory data analysis and statistical profiling
- Outlier detection and distribution analysis
- Combining and reshaping multiple data sources
- Time-series trend analysis and visualization
- Turning data findings into business recommendations

## 🚀 Possible Extensions

- Calculate the **EVs-per-public-port ratio** over time to measure charging pressure.
- Add state-level data to find regional infrastructure gaps.
- Extend sales data beyond 2019 and forecast port demand.

## 👤 Author

**Konrad Poręba**: Factory Digitalization & Automation Leader · BI & Data Analytics
🔗 [GitHub](https://github.com/konporeba)
