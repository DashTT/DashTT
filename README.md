# Hi, I’m David Escobar

I’m a **full-stack developer** from Quito, Ecuador. I work full time as an **AI Automation Engineer at Kruger** while studying **Data Science Engineering** at Pontificia Universidad Católica del Ecuador. I expect to graduate in 2027.

I’m a mathlete, too. I placed **third in the Ecuadorian Mathematical Olympiad** in 2023 and again in 2024, the year I started working as a backend engineer at Relatividad IA.

## What I’ve been building

In 2022, I wrote software to detect when a local FM station’s audio feed dropped. A few years later, I found myself working with audio again. At Kruger, I built a platform where each company can configure its own AI voice agents and set limits on simultaneous calls.

For our messaging platform, I designed the data model and built the WhatsApp, Instagram and Facebook integrations. I also built CI/CD pipelines to deploy services with Docker and Kubernetes.

On the data side, I maintain a pipeline that uses Python, PostgreSQL and dbt. For the accounting team, I replaced manual downloads of **250 to 500 tax documents a month** with a single overnight run.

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
| [Chagas and housing in Loja](https://github.com/DashTT/chagas-housing-analysis) | I asked how well housing data could help prioritize visits if a team could reach 40% of homes. All three models met that limit on the validation set and exceeded it on the test set. |

## Tools I use

| Area | Tools |
| --- | --- |
| Data pipelines and storage | Python, SQL, PostgreSQL, dbt, DuckDB, Amazon RDS |
| Analysis and reporting | R, pandas, scikit-learn, Power BI |
| Backend development | TypeScript, FastAPI, NestJS, Node.js |
| Delivery | Git, CI/CD, Docker, Kubernetes |

## Games, on and off the clock

At Infinia IA, I built a quiz game in Phaser.js and integrated OpenAI to generate questions during play. The game ran on an educational platform with about 2,000 users.

Off the clock, I read, play League of Legends and keep going back to Enter the Gungeon for one more run.

[LinkedIn](https://www.linkedin.com/in/david-escobar-3297a1307/) · [AWS certification](https://www.credly.com/users/david-escobar.29174b87)
