# AWS Cloud Cost & Infrastructure Monitoring Dashboard

**LearnAndBuildWithRutuja | By Rutuja Naik**

Interactive dashboard combining AWS cloud cost, infrastructure health, incidents and CI/CD deployments — built as a Power BI project with a live web version.

## What it shows
- KPI cards: total cost, potential saving, idle cost, uptime, incidents, SLA, deployments
- Monthly cost trend and cost by AWS service
- Infrastructure health: CPU, memory, uptime
- Incidents by priority (P1-P4), MTTR and SLA
- Deployment success, failures and rollbacks
- Top resources by cost and key insights
- Filters for service, environment and month

## Data model (Power BI)
Star schema: `fact_cloud_cost`, `fact_incidents`, `fact_deployments`, `dim_date`, `dim_service`, `dim_resource`. Sample data, Jan-Dec 2025: 11,680 cost rows, 240 incidents, 420 deployments, 32 resources, 8 AWS services. Total sample cost $90,146.94, potential saving $11,492.95.

## Skills
Power BI, DAX, Power Query, Data Modelling, AWS, Jenkins CI/CD, Monitoring, Cost Optimization, HTML, CSS, JavaScript

## Files
- `index.html` — dashboard page
- `style.css` — styling
- `script.js` — data and charts
