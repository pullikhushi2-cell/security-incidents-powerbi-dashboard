# Security Incidents & Response Performance Dashboard

A 3-page Power BI dashboard that analyses 1,500 security incidents from 2025: how many happened, how serious they were, and how quickly the team fixed them. The dashboard is written so that people outside cybersecurity can understand it at a glance.

> The dataset is fictional. I created it in Excel for practice.

## Dashboard pages

### 1. Overview
KPI cards, severity split, incident status, monthly incident trend and the share of incidents fixed on time.

![Overview](page1-overview.png)

### 2. Threat Analysis
Incidents by type, by department and by how they were detected.

![Threat Analysis](page2-threat-analysis.png)

### 3. Response & Team
Incidents and average fix time by month, plus a team scorecard.

![Response and Team](page3-response-team.png)

## Key findings

- 1,500 incidents in 2025; 170 are still open (102 in progress, 68 not started).
- Phishing emails are the biggest problem: 511 incidents, 34% of the total.
- Most incidents are Low (38%) or Medium (34%) severity; only 6% are Critical.
- Average fix time fell from 36.7 hours (Jan to Jun) to 30.7 hours (Jul to Dec), about 16% faster.
- 90% of fixed incidents met their target time, but only 65% of Critical incidents did.

## Data model

| Table | Rows | Purpose |
| --- | --- | --- |
| Incidents | 1,500 | One row per security incident |
| Team | 6 | Security team members and shifts |
| Calendar | 365 | Date table for 2025 (marked as date table) |

Relationships: `Calendar[Date]` to `Incidents[DateReported]` and `Team[TeamMemberID]` to `Incidents[TeamMemberID]`.

## DAX measures

```
Total Incidents = COUNTROWS(Incidents)
Still Open = CALCULATE([Total Incidents], Incidents[Status] <> "Fixed")
Critical Incidents = CALCULATE([Total Incidents], Incidents[Severity] = "Critical")
Avg Hours to Fix = AVERAGE(Incidents[HoursToFix])
Fixed On Time % = DIVIDE(CALCULATE([Total Incidents], Incidents[MetTarget] = "Yes"), CALCULATE([Total Incidents], Incidents[Status] = "Fixed"))
```

## Tools

Power BI Desktop, Power Query, DAX, Excel.

## Files

- `Security_Incident_Dashboard_Khushi_Pulli_v2.pbix`: the Power BI report (open with Power BI Desktop)
- `Security_Incidents_PowerBI.xlsx`: the source data
- `page1-overview.png`, `page2-threat-analysis.png`, `page3-response-team.png`: dashboard screenshots

## Author

Khushi Pulli
