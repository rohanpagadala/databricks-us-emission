# Carbon Emissions Analytics Dashboard using Databricks SQL

![Databricks](https://img.shields.io/badge/Platform-Databricks-red?logo=databricks)
![SQL](https://img.shields.io/badge/Language-SQL-blue)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## Project Overview

This project is an interactive **Carbon Emissions Analytics Dashboard** built using **Databricks SQL**. The dashboard analyzes greenhouse gas (GHG) emissions across the United States using geographical and demographic data.

The objective is to transform raw emissions data into meaningful business insights through SQL queries and interactive visualizations.

---

## Live Dashboard

**Published Databricks Dashboard**

https://dbc-0881e05f-523c.cloud.databricks.com/dashboardsv3/01f173a17de2193e9fdf1516860aa5a7/published?o=7474649034605120

---

## Dashboard Features

The dashboard includes:

- Interactive Geographical Emissions Map
- Emissions Per Person Analysis
- Top 10 States by Carbon Emissions
- State Contribution (%) to National Emissions
- Top 10 Counties by Carbon Emissions

---

## Technologies Used

- Databricks SQL
- SQL
- Databricks Dashboards
- Data Visualization
- GitHub

---

## Dataset

The dataset contains the following important attributes:

| Column |
|---------|
| Latitude |
| Longitude |
| County |
| State |
| Population |
| Greenhouse Gas Emissions (Million Tons CO₂e) |

---

# SQL Queries

## 1. Geographical Emissions Map

This query is used for plotting greenhouse gas emissions geographically using latitude and longitude.

```sql
SELECT
    latitude,
    longitude,
    `GHG emissions mtons CO2e` AS Emissions
FROM emissiona.default.emissions_data;
```

### Purpose

- Creates a map visualization
- Displays emissions geographically
- Helps identify emission hotspots

---

## 2. Emissions Per Person

This query calculates greenhouse gas emissions per individual by dividing total emissions by the county population.

```sql
SELECT
    county_state_name,
    population,
    CAST(
        REPLACE(`GHG emissions mtons CO2e`, ',', '')
        AS DOUBLE
    )
    /
    NULLIF(
        CAST(
            REPLACE(population, ',', '')
            AS DOUBLE
        ),
        0
    ) AS Emissions_per_person
FROM emissions_data
ORDER BY Emissions_per_person DESC;
```

### Purpose

- Calculates per-capita emissions
- Identifies counties with the highest emissions relative to population
- Enables fair comparison across regions

---

## 3. Top 10 States by Total Carbon Emissions

This query calculates total greenhouse gas emissions for each state.

```sql
SELECT
    state_abbr,
    SUM(
        CAST(
            REPLACE(`GHG emissions mtons CO2e`, ',', '')
            AS DOUBLE
        )
    ) AS TOTAL_EMISSIONS
FROM emissions_data
GROUP BY state_abbr
ORDER BY TOTAL_EMISSIONS DESC
LIMIT 10;
```

### Purpose

- Aggregates emissions by state
- Ranks the highest emitting states
- Displays the Top 10 states

---

## 4. Percentage Contribution of Each State

This query computes the percentage contribution of each state's emissions relative to the national total.

```sql
WITH state_emissions AS (

    SELECT
        state_abbr,
        SUM(
            CAST(
                REPLACE(`GHG emissions mtons CO2e`, ',', '')
                AS DOUBLE
            )
        ) AS state_total

    FROM emissions_data

    GROUP BY state_abbr

),

country_total AS (

    SELECT
        SUM(state_total) AS country_total

    FROM state_emissions

)

SELECT

    state_abbr,

    state_total AS TOTAL_EMISSIONS,

    ROUND(
        (state_total / country_total) * 100,
        2
    ) AS PERCENTAGE_OF_TOTAL

FROM state_emissions

CROSS JOIN country_total

ORDER BY TOTAL_EMISSIONS DESC

LIMIT 10;
```

### Purpose

- Computes national emissions
- Calculates state contribution percentages
- Helps visualize emission distribution

---

## 5. Top 10 Counties by Carbon Emissions

This query identifies counties with the highest greenhouse gas emissions.

```sql
SELECT

    county_state_name,

    population,

    CAST(
        REPLACE(`GHG emissions mtons CO2e`, ',', '')
        AS DOUBLE
    ) AS TOTAL_EMISSIONS

FROM emissions_data

ORDER BY TOTAL_EMISSIONS DESC

LIMIT 10;
```

### Purpose

- Identifies the highest-emitting counties
- Useful for local-level environmental analysis

---

## Dashboard Insights

The dashboard provides insights into:

- States contributing the most greenhouse gas emissions
- Geographic distribution of emissions
- Per-capita emissions across counties
- Percentage contribution of each state
- Top carbon-emitting counties
- Regional emission hotspots

---

## Learning Outcomes

Through this project, I gained hands-on experience in:

- Writing analytical SQL queries
- Data aggregation and grouping
- Common Table Expressions (CTEs)
- Data cleaning using `REPLACE()`
- Type casting using `CAST()`
- Handling divide-by-zero using `NULLIF()`
- Building interactive dashboards in Databricks
- Visualizing geographic data
- Performing environmental data analysis

---

## Future Enhancements

Possible improvements include:

- Time-series analysis of emissions
- Industry-wise emission comparison
- Interactive filtering by state and county
- Predictive analytics using Machine Learning
- Integration with external environmental datasets
