# David Escobar

I’m a full-stack developer and Data Science Engineering student in Quito, Ecuador. I expect to graduate in 2027.

I build backend services and work on the pipelines behind business dashboards. On one dashboard, I found that a metric labeled *hours worked* was reporting theoretical capacity. I used Python and PostgreSQL to compare it with four months of validated project hours.

What I enjoy most about data engineering is tracing a number on a screen back to the records and decisions behind it.

## Selected work

### [NYC Yellow Taxi data quality pipeline](https://github.com/DashTT/nyc-taxi-quality)

I built a Python and DuckDB pipeline that accounted for all **3,066,766 records** in the January 2023 trip file. Running it twice added zero duplicates.

While auditing the load, I found that some trips failed multiple checks. Counting each failure as a separate trip would have overstated rejections by **11.34%**.

[Run the pipeline](https://github.com/DashTT/nyc-taxi-quality#reproduce-january-2023) · [SQL audit](https://github.com/DashTT/nyc-taxi-quality/blob/main/sql/analysis.sql) · [Database schema](https://github.com/DashTT/nyc-taxi-quality/blob/main/sql/schema.sql)

*This grew out of a team study. Nathaly Villenas wrote the [original notebooks](https://github.com/NathalyVillenasC/nyc-yellow-taxi-crisp-dm). The monthly loader and SQL audit are my work.*

### [Land cover in Carchi, Ecuador](https://github.com/DashTT/carchi-land-cover)

I used Python and SQLite to compare satellite maps of 39 watersheds. Between 2017 and 2025, the share of classified pixels labeled as trees rose from **54.86% to 56.21%**. In four of the 33 watersheds that met the coverage threshold, including clouds and missing data reversed the local trend.

[![Changes in tree cover and built area in Carchi from 2017 to 2025](https://raw.githubusercontent.com/DashTT/carchi-land-cover/main/dashboard.png)](https://github.com/DashTT/carchi-land-cover)

## More research

| Project | What I found |
| --- | --- |
| [Employment and poverty in Ecuador](https://github.com/DashTT/ecuador-poverty-profiles) | Two groups had median household incomes per person just 21 cents apart. In one, 1.69% reported multiple jobs. In the other, everyone did. |
| [Chagas and housing in Loja](https://github.com/DashTT/chagas-housing-analysis) | I tested whether housing survey answers could help prioritize visits. All three models exceeded the visit limit on new data after meeting it in validation. |
| [Economic violence in relationships](https://github.com/DashTT/economic-violence-study) | How much can family circumstances tell us about a woman’s control over money? I audited two models in R. Even with family history and marital status, the second model missed 366 of 439 positive survey responses. |

## Tools I use

| Area | Tools |
| --- | --- |
| Data pipelines and storage | Python, SQL, PostgreSQL, dbt, DuckDB, Amazon RDS |
| Analysis and reporting | R, pandas, scikit-learn, Power BI |
| Backend development | TypeScript, FastAPI, NestJS, Node.js |
| Delivery | Git, CI/CD, Docker, Kubernetes |

## Outside work

I placed third in Ecuador’s Mathematical Olympiad in 2023 and 2024. In my free time, I read, play League of Legends and try to make it a little further in Enter the Gungeon.

[LinkedIn](https://www.linkedin.com/in/david-escobar-3297a1307/) · [AWS certification](https://www.credly.com/users/david-escobar.29174b87)
