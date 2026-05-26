# 🏅 Olympics Analysis Dashboard — Power BI

An interactive **Power BI dashboard** analyzing historical Olympic Games data spanning **1896–2016** (120 years). The dashboard provides country-level insights into athlete participation, medal tallies, sport-wise performance, gender distribution, and age demographics — all dynamically filterable by **country** and **year range**.

---

## 🖥️ Dashboard Preview

> *Example shown: Argentina (all years, 1896–2016)*

![Olympics Analysis Dashboard](screenshots/dashboard.png)

---

## 🎯 Key Features

- **Country Selector** — Dropdown filter to analyze any participating nation individually
- **Year Range Slider** — Dynamic slider (1896–2016) to focus on specific Olympic eras
- **KPI Cards** — At-a-glance summary of Players, Sports, Medals, Average Age, and Olympics Played
- **Medal by Sport & Sex** — Horizontal bar chart showing medal distribution across sports, segmented by gender (Male / Female)
- **Medal by Sex** — Donut chart displaying overall male vs. female medal share
- **Medal by Age** — Stacked bar chart showing medal counts (Gold, Silver, Bronze) across athlete age groups with an interactive age slider
- **Top 15 Years by Medal Count** — Bar chart highlighting the most successful Olympic years for the selected country

---

## 📁 Repository Structure

```
Olympics-Analysis-Dashboard/
│
├── dataset/
│   └── athlete_events.csv         # Source dataset (Olympic athlete events)
├── screenshots/
│   └── dashboard.png              # Dashboard screenshot for README
├── olympics dashboard.pbix        # Power BI dashboard file
├── .gitignore                     # Git ignore rules
└── README.md                      # Project documentation
```

---

## 📊 Dataset

**Source:** [120 Years of Olympic History — Kaggle](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results)  
**Format:** CSV  
**Records:** ~271,000+ athlete-event entries

| Column | Description |
|--------|-------------|
| `Name` | Athlete's full name |
| `Sex` | Gender (M / F) |
| `Age` | Age of the athlete |
| `Height` | Height in centimeters |
| `Weight` | Weight in kilograms |
| `Team` | Team / Country name |
| `NOC` | National Olympic Committee (3-letter code) |
| `Games` | Year and season (e.g., "2016 Summer") |
| `Year` | Year of the Olympic Games |
| `Season` | Summer or Winter |
| `City` | Host city |
| `Sport` | Sport category |
| `Event` | Specific event within the sport |
| `Medal` | Medal won (Gold, Silver, Bronze, or NA) |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Power BI Desktop** | Dashboard design, data modeling & visualization |
| **DAX** | Calculated measures, KPIs & aggregations |
| **Power Query (M)** | Data cleaning, transformation & ETL |

---

## 🚀 Getting Started

### Prerequisites

- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free download from Microsoft)

### Steps to Open

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Yash-lab01/Olympics-Analysis-Dashboard.git
   ```
2. **Open the dashboard:**
   - Launch **Power BI Desktop**
   - Open `olympics dashboard.pbix`
3. **Refresh data (if needed):**
   - Go to **Home → Transform Data → Data Source Settings**
   - Update the file path to point to your local `dataset/athlete_events.csv`
   - Click **Refresh**

---

## 👤 Author

**Yash Bhawar**  
AI/ML Engineer & Data Analyst

[![GitHub](https://img.shields.io/badge/GitHub-Yash--lab01-181717?style=flat&logo=github)](https://github.com/Yash-lab01)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yash_Bhawar-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/yash-bhawar-77b5752b7/)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">
  <i>If you found this project useful, consider giving it a ⭐!</i>
</p>
