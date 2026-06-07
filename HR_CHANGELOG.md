# Changelog

All notable changes to HR Workforce Analytics will be documented here.

## [1.0.0] — 2024-06-07

### Added
- **Executive Dashboard** — 8 KPI cards (Headcount, Attrition Rate, Avg Salary, Avg Tenure, Active Employees, Open Reqs, Total Payroll, Exits) + 6 chart placeholder zones
- **Employee Data** — 200-row master table, 15 fields including hire date, tenure, performance, hire source, ethnicity, education, age band
- **Dept Analysis** — Headcount, payroll, attrition, gender split, tenure, top performer % per department with traffic-light attrition coloring
- **Attrition** — 40 exit records, flight risk tier, exit reason summary, embedded monthly attrition trend line chart
- **Compensation** — Salary bands by job level, pay equity flags (Equitable/Review/Investigate), gender pay gap analysis (avg + median)
- **Performance** — Full distribution (Exceptional → PIP) by department, High Performer % and At-Risk % with color thresholds
- **Recruitment** — Source quality scoring, avg HP rate and tenure by source, monthly hiring vs exits table and embedded column chart
- **Diversity** — Gender, ethnicity, education, age band breakdowns with leadership representation %
- **Tenure & Retention** — Six tenure bands, retention risk, avg performance score, dominant department per band
- **Location Analysis** — 7 global locations, headcount, payroll, attrition risk flags, remote/hybrid %
- **Instructions** — Full 10-sheet guide with purpose and notes per sheet
- Color-coded tab system across all 11 sheets
- Auto-filter and freeze panes on Employee Data
- Built with xlsxwriter for guaranteed Excel color rendering

### Technical
- 200 synthetic employees with realistic salary, tenure, and performance distributions
- 40 synthetic exit records with full metadata
- MIT License

---

## Planned for Future Versions

- [ ] v1.1.0 — Headcount forecast model (next 12 months)
- [ ] v1.1.0 — Engagement score tracking tab
- [ ] v1.2.0 — Training & development hours by department
- [ ] v1.2.0 — Internal mobility / promotion rate tracker
- [ ] v1.3.0 — Time-to-fill metric for recruitment
- [ ] v1.3.0 — Succession planning readiness matrix
- [ ] v2.0.0 — Power Query version with HRIS data refresh automation
