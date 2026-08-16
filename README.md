# SQL Data Job Analysis

## Introduction

Which data analyst jobs actually pay well, and what skills do they ask for? This project digs into 2023 job posting data to answer that — finding the top-paying remote roles, the most in-demand skills, and the overlap between the two.

🔍 The SQL queries live in [`project_sql/`](project_sql/); the database setup lives in [`sql_load/`](sql_load/).

## Background

I wanted to know where to point my learning time. Job hunting in data means facing a wall of postings that all list slightly different tool stacks, and it's hard to tell which requirements are genuine signal and which are copy-pasted boilerplate. Rather than guess, I queried the postings directly.

The dataset covers 2023 job listings scraped from Google job search results, with titles, companies, locations, salaries, and the skills attached to each posting.

**The questions I set out to answer:**

1. What are the top-paying remote data analyst jobs?
2. What skills do those top-paying jobs require?
3. Which skills are most in demand for data analysts?
4. Which skills are associated with the highest salaries?
5. Which skills are the most optimal to learn — high demand *and* high pay?

## Tools I Used

- **PostgreSQL** — the database engine, chosen for its handling of a relational star schema and its `\copy` / `COPY` bulk loading.
- **SQL** — the whole analysis: joins, CTEs, aggregations, window-free ranking with `ORDER BY` and `LIMIT`.
- **pgAdmin** — managing the database and running queries interactively.
- **Visual Studio Code** — writing and organizing the `.sql` files.
- **Git & GitHub** — version control and sharing the project.

### The data model

Four tables in a star schema:

| Table | Description |
| --- | --- |
| `job_postings_fact` | Fact table — one row per posting (title, location, schedule, remote flag, posted date, salary) |
| `company_dim` | Companies, keyed by `company_id` |
| `skills_dim` | Skills and their type, keyed by `skill_id` |
| `skills_job_dim` | Bridge table linking postings to skills (composite key) |

### Setup

1. Run `sql_load/1_create_database.sql` to create the `sql_course` database.
2. Connect to it and run `sql_load/2_create_tables.sql` — creates the tables, keys, and indexes on the join columns.
3. Place the dataset CSVs in a gitignored `csv_files/` directory.
4. Point the file paths in `sql_load/3_modify_tables.sql` at your CSVs and run it.

> If `COPY` throws a permission error, use `\copy` from inside `psql` instead. `COPY` runs server-side and needs the Postgres user to be able to read the file; `\copy` reads it as you. The commented block at the top of `3_modify_tables.sql` walks through it.

## The Analysis

### 1. Top-paying remote data analyst jobs

Filtered to remote Data Analyst roles with a disclosed salary, joined to the company table, and took the top 10.

```sql
SELECT
    job_id,
    name AS company_name,
    job_title,
    job_location,
    job_schedule_type,
    salary_year_avg,
    job_posted_date
FROM job_postings_fact
LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id
WHERE
    (job_title_short = 'Data Analyst') AND
    (job_work_from_home IS TRUE) AND
    (salary_year_avg IS NOT NULL)
ORDER BY salary_year_avg DESC
LIMIT 10;
```

**What I found:** the top of the market clears \$180k, topping out around \$255k at AT&T. Employers are varied — a telecom, a social platform, a health system, a fintech, an autonomous-vehicle company — so high pay isn't confined to one industry. But the titles skew senior: Principal, Director, Associate Director. The ceiling reflects seniority at least as much as skill.

### 2. Skills required by those top-paying jobs

Wrapped query 1 in a CTE, then joined through the bridge table to pull each role's skills.

```sql
WITH top_paying_jobs AS (
    SELECT job_id, name AS company_name, job_title, salary_year_avg
    FROM job_postings_fact
    LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id
    WHERE
        (job_title_short = 'Data Analyst') AND
        (job_work_from_home IS TRUE) AND
        (salary_year_avg IS NOT NULL)
    ORDER BY salary_year_avg DESC
    LIMIT 10
)
SELECT top_paying_jobs.*, skills
FROM top_paying_jobs
INNER JOIN skills_job_dim ON top_paying_jobs.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id;
```

**What I found:** SQL appears in essentially every one of these roles, with Python close behind and Tableau not far off. Past that core three, the requirements fan out — cloud and warehouse tooling (Snowflake, Azure, AWS, Databricks) at some employers, collaboration stacks (Jira, Confluence, Bitbucket) at others. The base is consistent; the extras are employer-specific.

### 3. Most in-demand skills

Dropped the salary and remote filters to count raw frequency across all Data Analyst postings.

```sql
SELECT
    skills,
    COUNT(skills_job_dim.job_id) AS demand_count
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE job_title_short = 'Data Analyst'
GROUP BY skills
ORDER BY demand_count DESC
LIMIT 5;
```

**What I found:** the fundamentals dominate by volume — SQL and Excel are everywhere, with Python, Tableau, and Power BI behind them. These are the skills that get you *considered*, not the ones that make you expensive.

### 4. Skills associated with the highest salaries

Averaged salary per skill, rounded to the nearest thousand.

```sql
SELECT
    skills,
    COUNT(skills_job_dim.job_id) AS demand_count,
    ROUND(AVG(salary_year_avg), -3) AS average_salary
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    (job_title_short = 'Data Analyst') AND
    (salary_year_avg IS NOT NULL)
GROUP BY skills
ORDER BY average_salary DESC
LIMIT 20;
```

**What I found:** the top of this list is almost the inverse of query 3 — specialized, lower-frequency tools rather than the everyday stack. I kept `demand_count` in the output on purpose, because it exposes the catch: several of the highest averages rest on a small number of postings, where one outlier salary moves the whole number.

### 5. The optimal skills

Two CTEs — one for demand, one for average salary — joined on `skill_id` so both metrics sit side by side.

```sql
WITH skills_demand AS (
    SELECT skills_dim.skill_id, skills_dim.skills,
           COUNT(skills_job_dim.job_id) AS demand_count
    FROM job_postings_fact
    INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
    INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
    WHERE (job_title_short = 'Data Analyst') AND (salary_year_avg IS NOT NULL)
    GROUP BY skills_dim.skill_id
), average_salary AS (
    SELECT skills_job_dim.skill_id,
           ROUND(AVG(salary_year_avg), -3) AS avg_salary
    FROM job_postings_fact
    INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
    INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
    WHERE (job_title_short = 'Data Analyst') AND (salary_year_avg IS NOT NULL)
    GROUP BY skills_job_dim.skill_id
)
SELECT skills_demand.skill_id, skills_demand.skills, demand_count, avg_salary
FROM skills_demand
INNER JOIN average_salary ON skills_demand.skill_id = average_salary.skill_id
ORDER BY demand_count DESC, avg_salary DESC
LIMIT 25;
```

**What I found:** this is the query that actually answers my original question. Ranking by demand first and salary second surfaces skills that clear a real hiring-volume bar *and* pay above average — the cloud and warehouse tools sit in this band, well-compensated but requested often enough that learning one is a safe bet.

## What I Learned

- **CTEs make layered questions tractable.** Queries 2 and 5 would be unreadable as nested subqueries. Naming an intermediate result and building on it is the difference between SQL you can debug and SQL you can only rewrite.
- **Star schemas need bridge tables.** The many-to-many between postings and skills only works through `skills_job_dim`, and getting the two-hop join right — fact → bridge → dimension — was the core mechanic of most of these queries.
- **`INNER JOIN` vs `LEFT JOIN` is an analytical decision, not a syntax one.** Query 1 uses `LEFT JOIN` so a posting with no company record still appears; the skills queries use `INNER JOIN` because a posting with no skills has nothing to contribute. Each choice silently changes what the result means.
- **An average without a count is close to useless.** Query 4 taught me this the hard way — the highest average salaries came from skills with a handful of postings. Carrying `demand_count` alongside the average is what made the number interpretable.
- **The interesting question usually isn't the first one you ask.** "What pays most" and "what's most common" each gave a misleading picture alone. The answer I actually wanted only appeared when I put them in the same table.

## Conclusions

### Findings

1. **Remote data analyst work has a high ceiling.** Top roles clear \$180k and reach \$255k — though these are Principal and Director titles, so the number reflects seniority as much as the job function.
2. **SQL is non-negotiable.** It's the most-requested skill overall and appears in nearly every top-paying posting. Python and a BI tool (Tableau or Power BI) round out the base expectation.
3. **Demand and salary pull in opposite directions.** The most-requested skills are commodity skills; the highest-paying ones are specialized and rare. Neither ranking alone tells you what to learn.
4. **Cloud and warehouse tooling is the sweet spot.** Snowflake, Azure, AWS, and Databricks show up in the high-paying roles while still being requested often enough to be worth the investment.
5. **Excel hasn't gone anywhere.** It ranks near the top of demand despite being unglamorous — a reminder that job postings reflect what teams actually do, not what's fashionable.

### Caveats

- Only a minority of postings disclose a salary, so every salary-based ranking is drawn from that subset. Postings that disclose pay may differ systematically from those that don't.
- Query 4 applies no minimum posting count, so low-frequency skills can rank high on a single outlier. Query 5 partly corrects for this.
- The data is a 2023 snapshot. It describes a moment in the market, not a trend.
- Skills come from the bridge table, so a posting contributes once per listed skill — nothing weights a skill by how central it was to the role.

### Closing thought

The most useful thing here wasn't any single ranking. It was that comparing two reasonable metrics against each other exposed how misleading either one is on its own — which is a habit worth carrying into any analysis, not just this one.