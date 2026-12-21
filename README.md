# David Escobar

I’m a Data Science Engineering student and software developer in Quito, Ecuador. I build backend services, design relational databases and automate the work of moving data between systems.

At work, I’ve designed data models for messaging integrations, automated the retrieval of tax documents and deployed services with Docker and Kubernetes. In my university projects, I’m particularly interested in how a choice about missing values, time windows or validation can change a result.

## Selected work

### [NYC taxi data quality pipeline](https://github.com/DashTT/nyc-taxi-quality)

Where do the missing trips go? A DuckDB transaction reconciles **3,066,766** January 2023 records with a trip fact table and a quarantine table. Each of the 68,145 excluded rows retains a reason and a reference to the source. A seven-trip demo makes the SQL rules easy to inspect offline.

[Quality rules](https://github.com/DashTT/nyc-taxi-quality/blob/main/sql/quality.sql) · [Relational model](https://github.com/DashTT/nyc-taxi-quality/blob/main/sql/schema.sql) · [Automated checks](https://github.com/DashTT/nyc-taxi-quality/actions)

### [Land cover in Carchi, Ecuador](https://github.com/DashTT/carchi-land-cover)

Six QGIS layers tell two overlapping stories about the same province. Python and SQLite compare protected and unprotected land, then track changes across 39 watersheds. The dashboard shows where shifts in tree cover and built area were largest.

[![Carchi land cover in 2017 and 2025](https://raw.githubusercontent.com/DashTT/carchi-land-cover/main/dashboard.png)](https://github.com/DashTT/carchi-land-cover)

### [Appliance energy forecasting](https://github.com/DashTT/energy-forecasting)

Which model would you choose if missing an energy spike costs more than an ordinary error? In a test of 2,920 forecasts, the training median had the lowest overall mean absolute error. The GRU performed best on the 235 peak readings.

## More research

| Project | Question |
| --- | --- |
| [Poverty profiles in Ecuador](https://github.com/DashTT/ecuador-poverty-profiles) | How do survey codes and missing income values affect PCA and clustering? |
| [Chagas housing analysis](https://github.com/DashTT/chagas-housing-analysis) | How does a fixed review budget affect the share of positive survey records a model finds? |
| [Economic violence study](https://github.com/DashTT/economic-violence-study) | How can a classifier achieve 81% accuracy while missing every positive case? |

## Tools I use

| Area | Tools |
| --- | --- |
| Data and analysis | Python, SQL, R, pandas, scikit-learn, Amazon RDS |
| Backend services | TypeScript, FastAPI, NestJS, Node.js |
| Delivery | Git, CI/CD, Docker, Kubernetes |

## Outside work

I placed third in Ecuador’s Mathematical Olympiad in 2023 and 2024. When I’m away from the keyboard, I like to read. When I’m back, you might find me playing League of Legends or trying another run in Enter the Gungeon.

[LinkedIn](https://www.linkedin.com/in/david-escobar-3297a1307/) · [AWS certification](https://www.credly.com/users/david-escobar.29174b87)
