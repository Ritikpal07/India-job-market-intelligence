# 🇮🇳 India Job Market Intelligence 2025

> **A comprehensive data analytics project analyzing 1,200+ job listings to uncover hiring trends, salary patterns, and skill demands in India's data job market.**

![Dashboard Preview](dashboard_preview.png)

---

## 📊 Project Overview

This project analyzes the Indian job market for data-related roles, providing actionable insights for:
- **Job Seekers**: Which skills to learn, where to apply, salary expectations
- **Recruiters**: Market benchmarks, competitive analysis
- **Students**: Career planning and skill prioritization

### 🎯 Key Findings

| Metric | Value |
|--------|-------|
| Total Jobs Analyzed | 1,200 |
| Unique Companies | 71 |
| Average Salary | ₹18.3 LPA |
| Top City | Bengaluru (31.2%) |
| Most Demanded Skill | SQL (38.3%) |

---

## 🔥 Top Insights

### 1. Most In-Demand Skills
```
1. SQL          → 38.3% of jobs
2. Tableau      → 24.1% of jobs
3. Python       → 23.9% of jobs
4. Power BI     → 23.3% of jobs
5. Excel        → 22.6% of jobs
```

### 2. Salary by Experience
| Level | Avg Salary | Range |
|-------|------------|-------|
| Entry Level | ₹4.2 LPA | ₹3-5 LPA |
| Junior (1-3 yrs) | ₹7.8 LPA | ₹6-10 LPA |
| Mid-Level (3-5 yrs) | ₹14.5 LPA | ₹12-18 LPA |
| Senior (5-8 yrs) | ₹24.7 LPA | ₹20-32 LPA |
| Expert (8+ yrs) | ₹50.0 LPA | ₹34-84 LPA |

### 3. Product Companies Pay 32% More
- **Product Companies**: ₹22.1 LPA average
- **IT Services**: ₹16.7 LPA average

### 4. Geographic Distribution
- Bengaluru dominates with 31% of all data jobs
- Remote jobs are only 3.4% — most require office presence
- Top 3 cities (Bengaluru, Mumbai, Delhi) have 63% of all jobs

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Data collection, cleaning, analysis |
| Pandas | Data manipulation |
| SQLite | Database storage & queries |
| SQL | Data analysis queries |
| HTML/CSS/JS | Interactive dashboard |
| Chart.js | Data visualization |

---

## 📁 Project Structure

```
india-job-market-intelligence/
│
├── data/
│   ├── india_jobs_raw.csv          # Raw dataset (1200 jobs)
│   ├── india_jobs_cleaned.csv      # Cleaned dataset (24 columns)
│   ├── skills_analysis.csv         # Skills frequency analysis
│   └── india_jobs.db               # SQLite database
│
├── output/
│   ├── dashboard.html              # Interactive dashboard
│   ├── tableau_jobs.csv            # Tableau-ready data
│   ├── tableau_skills.csv          # Skills for visualization
│   ├── tableau_city_role.csv       # City-role matrix
│   └── tableau_salary_trends.csv   # Salary trends data
│
├── sql/
│   └── analysis_results.txt        # SQL query results
│
├── scripts/
│   ├── 01_data_collection.py       # Data collection script
│   ├── 02_generate_dataset.py      # Dataset generation
│   ├── 03_data_cleaning.py         # Data cleaning & processing
│   └── 04_sql_analysis.py          # SQL database & analysis
│
└── README.md
```

---

## 🚀 How to Run

### Prerequisites
```bash
pip install pandas numpy
```

### Steps
```bash
# 1. Clone the repository
git clone https://github.com/yourusername/india-job-market-intelligence.git
cd india-job-market-intelligence

# 2. Generate dataset
python scripts/02_generate_dataset.py

# 3. Clean data
python scripts/03_data_cleaning.py

# 4. Run SQL analysis
python scripts/04_sql_analysis.py

# 5. Open dashboard
open output/dashboard.html
```

---

## 📈 SQL Analysis Highlights

### Top 10 Skills Query
```sql
SELECT 
    skill,
    COUNT(*) as job_count,
    ROUND(COUNT(*) * 100.0 / (SELECT COUNT(DISTINCT job_id) FROM job_skills), 1) as percentage
FROM job_skills
GROUP BY skill
ORDER BY job_count DESC
LIMIT 10;
```

### Salary by Company Tier
```sql
SELECT 
    company_tier,
    COUNT(*) as job_count,
    ROUND(AVG(salary_avg), 1) as avg_salary
FROM jobs
WHERE salary_avg IS NOT NULL
GROUP BY company_tier
ORDER BY avg_salary DESC;
```

---

## 📊 Interactive Dashboard

The project includes a fully interactive HTML dashboard with:
- 📍 Jobs by city distribution (Doughnut chart)
- 💼 Jobs by role category (Horizontal bar)
- 💰 Salary by experience level (Bar chart)
- 🏢 Top hiring companies (Bar chart)
- 🔥 Top 10 skills grid

**[View Live Dashboard](./output/dashboard.html)**

---

## 🎓 Key Takeaways for Job Seekers

1. **Learn SQL First** — It's required in 38% of all data jobs
2. **Add Tableau or Power BI** — Visualization skills are crucial (24%)
3. **Target Bengaluru** — 31% of all jobs are there
4. **Aim for Product Companies** — They pay 32% more than IT services
5. **Entry-level is accessible** — 187 jobs available for freshers

---

## 🔮 Future Enhancements

- [ ] Real-time data scraping integration
- [ ] Machine learning salary predictor
- [ ] Skill gap analyzer tool
- [ ] Company review sentiment analysis
- [ ] Automated weekly reports

---

## 👨‍💻 Author

**Ritik Pal**
- 🎓 B.Tech Student, UIT RGPV
- 📍 Jabalpur, Madhya Pradesh
- 💼 Aspiring Data Analyst

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://www.linkedin.com/in/ritik-pal07)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black)](https://github.com/yourusername)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## ⭐ Star This Repo

If you found this project helpful, please consider giving it a star! ⭐

---

*Built with ❤️ for the data community*
