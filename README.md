# Education-to-Industry Alignment Observatory

> A Hadoop-based data engineering project for SRH University Heidelberg.
> **Do the courses universities offer, and the students who enrol in them, match what industries demand and what the economy needs?**

---

## 1. Project Overview

Universities design programmes, students enrol in them, industries post jobs, and economies grow around certain sectors. These four things are rarely looked at together.

This project builds an end-to-end data pipeline that collects data from four connected domains, stores it on a self-built multi-node Hadoop cluster, loads it into a relational database, and answers business questions about how well education supply matches industry demand.

All four data sources are linked through one bridge: **field of study → industry**.

| Domain | Question it answers |
|---|---|
| University courses | What is being taught, where, in which language, at what cost? |
| Enrolment | How many students choose each field? |
| Industry demand | Which industries are hiring the most right now? |
| Economy | Which industries contribute most to GDP and employment? |

---

## 2. Course Requirements Covered

| # | Requirement | How we meet it |
|---|---|---|
| 1 | Hadoop cluster with at least 4 workers, one per student, on our own PCs | 4 DataNode/NodeManager workers, one on each team member's laptop |
| 2 | Crawl at least 1,000 records from at least 3 dynamic websites, including media (audio, images, video), stored automatically on HDFS | Playwright/Scrapy crawlers write to HDFS through an automated script; media saved under `/data/media/` |
| 3 | Redundancy test: turn off one worker while reading and saving data | Live test with `dfs.replication=3`, documented with `dfsadmin` and `fsck` evidence |
| 4 | Database with at least 5 tables, ingest from HDFS | PostgreSQL with 8 tables, loaded via PySpark |
| 5 | 7 queries answering different business questions | See [Business Questions](#6-business-questions) |

---

## 3. Architecture

```mermaid
flowchart LR
    A[Crawlers<br/>Playwright / Scrapy] --> B[(HDFS<br/>4-worker cluster)]
    M[Media: images,<br/>audio, video] --> B
    B --> C[PySpark<br/>clean and transform]
    C --> D[(PostgreSQL<br/>8 tables)]
    D --> E[7 SQL queries]
    E --> F[Power BI / Tableau<br/>dashboard]
```

### Cluster layout

| Node | Owner | Roles |
|---|---|---|
| Laptop A | Member 1 | NameNode, ResourceManager, DataNode, NodeManager |
| Laptop B | Member 2 | DataNode, NodeManager |
| Laptop C | Member 3 | DataNode, NodeManager |
| Laptop D | Member 4 | DataNode, NodeManager |

- Hadoop 3.x, deployed with Docker Compose so setup is identical on every laptop
- Replication factor 3, so the cluster survives the loss of one worker
- HDFS layout:

```
/data/raw/<source>/<date>/     raw crawled records (JSON/CSV/HTML)
/data/media/images/            images
/data/media/audio/             audio files
/data/media/video/             video files
/data/curated/                 cleaned Spark output
```

---

## 4. Data Sources

All sources are dynamic (JavaScript-rendered) and are crawled with Playwright or Selenium.

| # | Domain | Source (examples) | Records | Media |
|---|---|---|---|---|
| 1 | University courses | DAAD International Programmes / Hochschulkompass | 1,000+ | Logos, programme images |
| 2 | Enrolment (aggregated) | Wissenschaft weltoffen / Destatis GENESIS | 1,000+ | Chart screenshots |
| 3 | Industry demand | Bundesagentur für Arbeit Jobbörse / Adzuna API | 1,000+ | Company logos |
| 4 | Economy | World Bank / Eurostat | 1,000+ | Chart screenshots |
| Media | Audio and video | University YouTube channels, DAAD podcasts | Dozens of files | Video, audio |

### Ethics and compliance

- We check `robots.txt` and the terms of service of every site before crawling.
- **Enrolment data is aggregated counts only.** We do not collect personal student records (GDPR).
- We avoid sites that forbid scraping (for example LinkedIn and Indeed).
- Crawlers use polite request rates.

---

## 5. Database Design

PostgreSQL, 8 tables:

| Table | Purpose |
|---|---|
| `university` | University name, city, state, type, website |
| `program` | Programmes: degree, language, duration, tuition |
| `subject_field` | Subject areas, mapped to industries (the bridge table) |
| `enrollment` | Students per subject, university or state, and year |
| `industry` | Industry list with NACE codes |
| `job_posting` | Job title, company, city, date, skills, salary |
| `economic_indicator` | GDP share and employment share per industry, country, year |
| `media_asset` | HDFS path and metadata for every image, audio and video file |

---

## 6. Business Questions

| # | Question |
|---|---|
| Q1 | Which subject fields have the most programmes and the highest enrolment? |
| Q2 | Which industries have the most job postings, and how has this changed over time? |
| Q3 | **Gap analysis:** how many programmes exist per 100 job postings in each industry? (oversupply vs. shortage) |
| Q4 | Which industries contribute most to GDP, and does job demand match? |
| Q5 | Which cities and universities offer the most programmes in the top 5 in-demand industries? |
| Q6 | How does the international student share by field compare with industry demand? |
| Q7 | How does average tuition compare with average advertised salary per industry? |

---

## 7. Redundancy Test

1. Start the crawler writing to HDFS and a reader job reading from it at the same time.
2. Record the baseline: `hdfs dfsadmin -report` and `hdfs fsck / -files -blocks`.
3. Stop one worker's DataNode while both jobs are running.
4. Verify that reads and writes continue, the NameNode marks the node dead, and under-replicated blocks appear.
5. Restart the node and verify that blocks are re-replicated and no data is lost.

Screenshots and logs are stored in `/docs/redundancy-test/`.

---

## 8. Team and Responsibilities

| Member | Cluster | Crawler | Database / analysis |
|---|---|---|---|
| Member 1 | NameNode, redundancy test | University courses | `university`, `program` |
| Member 2 | DataNode, networking | Enrolment | `enrollment`, `subject_field` |
| Member 3 | DataNode, HDFS automation | Job postings | `job_posting`, `industry` |
| Member 4 | DataNode, monitoring | Economy and media | `economic_indicator`, `media_asset`, dashboard |

> Replace "Member 1-4" with team names.

---

## 9. Tech Stack

Hadoop 3.x (HDFS, YARN) · Docker Compose · Python · Playwright / Scrapy · PySpark · PostgreSQL · SQL · Power BI / Tableau

---

## 10. Timeline

| Days | Milestone |
|---|---|
| 1-2 | Finalise sources, check ToS, agree subject → industry mapping |
| 3-4 | Hadoop cluster running on all 4 laptops |
| 5-7 | Crawlers built and HDFS write automation |
| 8-9 | Full crawl and media download |
| 10 | Redundancy test |
| 11-12 | Schema creation and HDFS → PostgreSQL ingestion |
| 13 | 7 queries and dashboard |
| 14 | Report, presentation, demo |

---

## 11. Repository Structure

```
.
├── README.md
├── cluster/            # Docker Compose and Hadoop config files
├── crawlers/
│   ├── courses/
│   ├── enrollment/
│   ├── jobs/
│   ├── economy/
│   └── media/
├── ingestion/          # HDFS write scripts and PySpark jobs
├── database/           # schema.sql and mapping tables
├── queries/            # the 7 business queries
├── dashboard/
└── docs/               # report, screenshots, redundancy test evidence
```

---

## 12. Getting Started

```bash
# 1. Clone the repository
git clone <repo-url>
cd <repo-name>

# 2. Start the Hadoop cluster (on each laptop, see cluster/README)
docker compose up -d

# 3. Check that all workers are live
hdfs dfsadmin -report

# 4. Run a crawler
python crawlers/courses/run.py
```

> Detailed setup instructions will be added in `cluster/README.md`.

---

## 13. Contributing

- Work on a feature branch (`feature/<source-or-task>`), then open a pull request.
- Never commit credentials, API keys or large data files.
- Every crawler must write to HDFS through the shared ingestion script.

---

## 14. Academic Context

Group project for Data Engineering at **SRH University Heidelberg**.
