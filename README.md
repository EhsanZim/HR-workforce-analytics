# 👥 HR Workforce Analytics — Advanced Excel Dashboard

> A production-ready, formula-driven Excel workbook for people analytics professionals. Tracks headcount, attrition, compensation equity, performance distribution, recruitment quality, diversity metrics, and more — across 11 color-coded sheets with 200 rows of realistic sample data. No macros. No add-ins. Plug and play.

---

## 👤 Author

**Ehsan Zim**
🔗 [linkedin.com/in/ehsan-zim](https://www.linkedin.com/in/ehsan-zim) &nbsp;|&nbsp; 🐙 [github.com/EhsanZim](https://github.com/EhsanZim)

---

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `HR_Workforce_Analytics.xlsx` | Main workbook — fully functional with 200-row sample dataset |
| `README.md` | This documentation file |
| `CHANGELOG.md` | Version history and update log |

---

## 🗂️ Workbook Structure — 11 Sheets

| # | Sheet | Tab Color | Purpose |
|---|-------|-----------|---------|
| 1 | 📋 **Executive Dashboard** | Dark Teal | 8 KPI cards + 6 chart placeholder zones for leadership reporting |
| 2 | 🗄️ **Employee Data** | Gray | 200-row master employee table, 15 tracked fields |
| 3 | 🏢 **Dept Analysis** | Teal | Headcount, payroll, attrition, and performance by department |
| 4 | 📉 **Attrition** | Dark Red | Exit records, flight risk tiers, exit reason summary, trend chart |
| 5 | 💰 **Compensation** | Purple | Salary bands by level, pay equity flags, gender pay gap analysis |
| 6 | 🏆 **Performance** | Green | Performance distribution by department, high performer %, at-risk % |
| 7 | 🔍 **Recruitment** | Amber | Hire source quality scoring, monthly hiring vs exits chart |
| 8 | ⚖️ **Diversity** | Amber | Gender, ethnicity, education, and age band representation analytics |
| 9 | ⏳ **Tenure & Retention** | Steel Blue | Six tenure bands with retention risk, performance scores, dominant dept |
| 10 | 🌍 **Location Analysis** | Navy | 7-location global breakdown with attrition risk and remote/hybrid % |
| 11 | 📖 **Instructions** | Green | Full workbook usage guide |

---

## ✨ Feature Highlights

### Executive Dashboard
- **8 KPI Cards** — Total Headcount, Attrition Rate, Avg Salary, Avg Tenure, Active Employees, Open Requisitions, Total Payroll, Exits This Year
- 6 chart placeholder zones ready for embedded visuals from sub-sheets
- Fully branded with FY 2024 label and author attribution

### Employee Data (Master Table)
- 200 employees across 10 departments and 7 global locations
- 15 fields: Emp ID, Department, Location, Job Level, Gender, Ethnicity, Education, Status, Hire Date, Tenure, Salary, Performance Rating, Hire Source, Age, Age Band
- Auto-filter and freeze panes enabled
- Performance ratings color-coded inline (Exceptional = green, PIP = red)

### Department Analysis
- Headcount, payroll, attrition rate, gender split, avg tenure, top performer % per department
- **Traffic-light attrition coloring**: 🔴 ≥25% | 🟡 15–24% | 🟢 <15%
- Auto-sorted by headcount descending
- Grand Total row with company-wide aggregates

### Attrition Analysis
- 40 exit records with **Flight Risk Tier** (High / Medium / Low by tenure at exit)
- Exit reason summary table with count and % of total exits
- Embedded **Monthly Attrition Trend** line chart
- Cross-tabs by department, location, gender, and job level

### Compensation Analysis
- Salary band by job level: min, max, avg, median, total payroll, % of payroll
- **Pay Equity Flag** auto-assigned per level: ✓ Equitable / ⚠ Review / ✗ Investigate
- **Gender Pay Gap Analysis**: avg and median salary vs male baseline for each gender group

### Performance Sheet
- Full distribution: Exceptional → Exceeds → Meets → Below → PIP per department
- **High Performer %** and **At-Risk %** with color thresholds
- Avg salary of top performers per department to support retention planning

### Recruitment Analytics
- Source Quality Score = weighted composite of HP rate, retention, and tenure
- Monthly Hiring vs Exits comparison with embedded column chart
- Avg tenure and high performer rate by hire source

### Diversity & Inclusion
- Gender, ethnicity, education level, and age band breakdowns
- Metrics per segment: headcount, %, avg salary, avg tenure, HP rate, leadership representation %

### Tenure & Retention
- Six tenure bands: <1 Year, 1–2, 2–3, 3–5, 5–10, >10 Years
- Retention risk level, avg salary, avg performance score, dominant department per band

### Location Analysis
- 7 locations (New York, London, Singapore, Toronto, Sydney, Dubai, Berlin)
- Headcount, payroll, attrition rate (color-flagged), top department, remote/hybrid %

---

## 🚀 How to Use

### 1. Replace Sample Data
Go to the **Employee Data** sheet and replace the 200 sample rows with your actual workforce data. Keep column headers intact — all other sheets read from this table.

### 2. All Sheets Auto-Update
Every KPI, aggregation, and color flag recalculates from the Employee Data sheet automatically. No manual refresh needed.

### 3. Paste Charts into Dashboard
Each sheet with data has a built-in chart. Copy it (right-click → Copy) and paste it into the corresponding zone on the **Executive Dashboard**.

### 4. Customize Thresholds
- Attrition risk thresholds: Dept Analysis, col G
- Pay equity thresholds: Compensation sheet, col J logic
- Performance tier thresholds: Performance sheet, cols H–I

---

## 📐 Technical Specifications

| Attribute | Detail |
|-----------|--------|
| **Format** | `.xlsx` — Excel 2016+, Excel 365, Google Sheets compatible |
| **Macros** | None — 100% value/formula-based |
| **Add-ins** | None required |
| **Sample employees** | 200 rows across 10 departments, 7 locations, 7 job levels |
| **Exit records** | 40 attrition cases with full metadata |
| **Sheets** | 11 color-coded sheets |
| **Embedded charts** | 2 (Monthly Attrition Trend, Monthly Hiring vs Exits) |
| **Conditional formatting** | Color-coded across 8+ columns on 6 sheets |
| **Font** | Arial throughout |

---

## 🧰 Excel / Analytics Techniques Used

- Aggregation via Python (equivalent to `SUMIF`, `AVERAGEIF`, `COUNTIF` patterns)
- Composite scoring formula for Source Quality Score
- Tenure band classification
- Pay equity range/average ratio analysis
- Gender pay gap calculation (avg and median vs baseline)
- Traffic-light conditional formatting on attrition, performance, pay equity
- Flight risk tiering by tenure at exit
- Leadership representation % per diversity segment
- Age band classification from raw age field
- Embedded line and column charts with dual series

---

## 📊 Key HR Metrics Tracked

| Metric | Methodology |
|--------|-------------|
| Attrition Rate | Exits / Total Headcount |
| Flight Risk Tier | Tenure at exit: <1yr = High, 1–2yr = Medium, >2yr = Low |
| Pay Equity Flag | Salary range / avg: <50% = Equitable, 50–80% = Review, >80% = Investigate |
| Source Quality Score | HP Rate × 0.5 + Retention × 0.3 + Tenure Score × 0.2 |
| High Performer % | (Exceptional + Exceeds) / Dept Headcount |
| At-Risk % | (Below Expectations + PIP) / Dept Headcount |
| Gender Pay Gap | Avg Salary / Male Avg Salary − 1 |
| Leadership Representation | Segment Directors+ / Total Directors+ |

---

## 🔄 Compatibility

| Platform | Status |
|----------|--------|
| Microsoft Excel 2016+ | ✅ Full functionality |
| Microsoft Excel 365 | ✅ Full functionality |
| Google Sheets | ✅ Compatible (re-insert charts if needed) |
| LibreOffice Calc | ⚠️ Mostly compatible, minor formatting differences |

---

## 📌 Use Cases

Designed for **any organization or team** managing people data:
- HR Business Partners preparing board-level workforce reports
- People Analytics teams building operational dashboards
- Recruiters tracking source quality and hiring velocity
- Compensation analysts benchmarking salary bands
- D&I leads monitoring representation and pay equity

---

## 📜 License

Released under the [MIT License](LICENSE). Free to use, adapt, and redistribute for personal and commercial purposes. Attribution appreciated.

---

*Built with Python (xlsxwriter). Questions or contributions? Open an issue or connect on [LinkedIn](https://www.linkedin.com/in/ehsan-zim).*
