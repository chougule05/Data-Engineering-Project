# Education-to-Industry Alignment Observatory

> A Hadoop-based data engineering project for SRH University Heidelberg.
> **Does what German universities teach, and what students choose to study, match what industries demand and what the German economy needs?**

---

## 1. Project Overview

Universities design programmes, students enrol in them, industries post jobs, and economies grow around certain sectors. These four things are rarely looked at together.

This project builds an end-to-end data pipeline that collects data from four connected domains, stores it on a self-built multi-node Hadoop cluster, loads it into a relational database, and answers business questions about how well education supply matches industry demand.

**Scope: Germany.** All four sources are restricted to Germany so that the data can be joined consistently.

All four data sources are linked through one bridge: **field of study → industry**.

| Domain | Question it answers |
|---|---|
| University courses | What is being taught, where, in which language, at what cost? |
| Enrolment (aggregated) | How many students choose each field, per year? |
| Industry demand | Which industries are hiring the most right now? |
| Economy | Which industries contribute most to GDP and employment? |

---

## 2. Course Requirements Covered

| # | Requirement | How we meet it |
|---|---|---|
| 1 | Hadoop cluster with at least 4 workers, one per student, on our own PCs | 4 DataNode/NodeManager workers, one on each team member's laptop |
| 2 | Crawl at least 1,000 records from at least 3 dynamic websites, including media (audio, images, video), stored automatically on HDFS | 3 core dynamic crawlers (courses, jobs, enrolment) plus a supplementary economy source; every source writes to HDFS through one automated script; media saved under `/data/media/` |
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

### Core sources (dynamic, JavaScript-rendered websites)

These three sources are the dynamic-website crawls required by the course.

| # | Domain | Source (examples) | Records | Media |
|---|---|---|---|---|
| 1 | University courses | DAAD International Programmes / Hochschulkompass | 1,000+ | Logos, programme images |
| 2 | Enrolment (aggregated) | Wissenschaft weltoffen / Destatis GENESIS tables | 1,000+ | Chart screenshots |
| 3 | Industry demand | Bundesagentur für Arbeit Jobbörse (Adzuna API as fallback) | 1,000+ | Company logos |

### Supplementary source

| # | Domain | Source (examples) | Records | Media |
|---|---|---|---|---|
| 4 | Economy | Destatis / Eurostat / World Bank (API or dynamic chart pages) | 1,000+ rows in long format (sector × year × indicator) | Chart screenshots |

Economic data is naturally small per country, so it is stored in long format. Sector, year and indicator (GDP share, employment share, gross value added) are separate rows, which brings it above 1,000 records.

### Audio and video media

| Source | Content | Volume |
|---|---|---|
| University YouTube channels (via yt-dlp) | Short promo videos | Dozens of files |
| University and DAAD podcasts (RSS) | Podcast episodes | Dozens of files |

Every media file is linked to a university or programme in `media_asset`, and is used in the analysis (see Q5).

### Time handling

| Source | Time granularity | How we align it |
|---|---|---|
| Courses | Snapshot | `snapshot_date` column |
| Enrolment | Yearly | `year` column |
| Jobs | Snapshot, crawled on several dates | `snapshot_date` column |
| Economy | Yearly | `year` column |

For cross-source comparisons we use the **latest common year**. Time-trend queries use the job snapshots and the yearly series separately.

### Ethics and compliance

- We check `robots.txt` and the terms of service of every site before crawling.
- **Enrolment data is aggregated counts only** (per subject, university or state, and year). We do not collect personal student records (GDPR).
- We avoid sites that forbid scraping (for example LinkedIn and Indeed).
- Crawlers use polite request rates.

---

## 5. Database Design

PostgreSQL, 8 tables:

| Table | Purpose |
|---|---|
| `university` | University name, city, state, type, website |
| `program` | Programmes: degree, language, duration, tuition, `snapshot_date` |
| `subject_field` | Subject areas, mapped to industries (the bridge table) |
| `enrollment` | Aggregated students per subject, university or state, and `year` |
| `industry` | Industry list with NACE codes |
| `job_posting` | Job title, company, city, posted date, skills, salary, `snapshot_date` |
| `economic_indicator` | GDP share and employment share per industry and `year` |
| `media_asset` | HDFS path and metadata for every image, audio and video file, linked to a university or programme |

---

## 6. Business Questions

| # | Question |
|---|---|
| Q1 | Which subject fields have the most programmes and the highest enrolment? |
| Q2 | Which industries have the most job postings, and how has this changed across snapshots? |
| Q3 | **Gap analysis:** how many enrolled students are there per job posting in each industry? (oversupply vs. shortage). Programme count is shown as a secondary measure. |
| Q4 | Which industries contribute most to GDP, and does job demand match? |
| Q5 | Which universities offer the most programmes in the top 5 in-demand industries, and how much media (promo videos, podcasts) does each have? |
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

## 8. Tech Stack

Hadoop 3.x (HDFS, YARN) · Docker Compose · Python · Playwright / Scrapy · PySpark · PostgreSQL · SQL · Power BI / Tableau

---

## 9. Repository Structure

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

## 10. Getting Started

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

## 11. Contributing

- Work on a feature branch (`feature/<source-or-task>`), then open a pull request.
- Never commit credentials, API keys or large data files.
- Every crawler must write to HDFS through the shared ingestion script.

---

## 12. Academic Context

Group project for Data Engineering at **SRH University Heidelberg**.
