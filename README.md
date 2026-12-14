# Opportunity Rewards & Microscholarship Distribution Analysis (Excelerate Internship)
> **Internship Portfolio Authorization & Data Governance Note:**  
> This analysis was completed using the official program dataset provided during the **Excelerate Data Visualization Trainee Early Remote Internship**, which explicitly encourages interns to *"analyze real opportunity data, build interactive dashboards, and build a portfolio that demonstrates your ability to transform data into actionable business decisions."* All internal QA/test rows (`644` records) and malformed entries (`3` rows) were audited and removed prior to analysis, leaving **5,086 verified, non-PII production opportunity records** approved for portfolio showcase.


## Project Overview
Completed as part of the **Data Visualization Trainee Early Remote Internship**, this end-to-end project audits, cleans, and analyzes **5,733 real-world opportunity records** using **Python**, **SQL**, and **Tableau Public** to evaluate **rewards awarded**, **microscholarship distribution**, **category performance**, and **multi-year platform trends (2022-2026)**.

## Data Cleaning & Validation Pipeline
* **Schema Integrity Filtering:** Removed 3 malformed JSON-spill rows (`pk != 'Opportunity#'`) and isolated 644 internal QA/test records (`Test`, `Demo`, placeholder outliers > 10,000) to isolate **5,086 verified production opportunities**.
* **Nested JSON Extraction & Standardization:** Extracted item counts from nested JSON arrays (`Reward`, `Badge`, `Cohort`, `Eligibility`, `Testimonial`), converted millisecond Unix timestamps into calendar dates, standardized currency codes (`EURO` -> `EUR`), and normalized remote-work location variants (`Virtual`, `vitrual`, `WFM`, `Work From Home`).

## Exploratory Data Analysis & SQL Insights
![Opportunity Rewards & Microscholarship EDA](excelerate_opportunity_eda.png)

| Category | Production Listings | Share (%) | Total Rewards | Avg Rewards / Opp | % With Reward | Total Cohorts | % With Microscholarship | % Free Entry |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Internship** | 1,357 | 26.68% | 2,549 | 1.88 | 99.0% | 1,779 | 82.4% | 75.2% |
| **Career** | 795 | 15.63% | 1,528 | 1.92 | 95.2% | 938 | 93.2% | 91.2% |
| **Competition** | 699 | 13.74% | 1,329 | 1.90 | 97.6% | 776 | 92.0% | 78.8% |
| **Course** | 609 | 11.97% | 1,074 | 1.76 | 92.1% | 692 | 88.3% | 82.4% |
| **Event** | 586 | 11.52% | 1,066 | 1.82 | 92.7% | 719 | 88.6% | 61.6% |
| **Engagement** | 448 | 8.81% | 823 | 1.84 | 95.1% | 522 | 89.7% | 78.3% |
| **Masterclass** | 392 | 7.71% | 718 | 1.83 | 96.7% | 444 | 94.6% | 84.4% |
| **JobSimulation** | 194 | 3.81% | 354 | 1.82 | 95.4% | 231 | 84.5% | 69.1% |

* **96.0% Reward & Badge Attachment:** 4,881 of 5,086 production opportunities award formal rewards and badges, generating **9,459 total reward assignments** across **6,108 cohort runs** (mean: **1.86 rewards per opportunity**).
* **Internship Dominance:** **Internships** drive **26.68%** of all opportunities (**1,357**) and **2,549 reward assignments** with a **99.0%** reward attachment rate.
* **Microscholarship Benchmarks:** **88.3%** of opportunities include microscholarships, anchored at a **$120 USD** median award (85.4% of listings are USD-denominated), alongside **100 INR** and **60 EUR** regional medians.
* **Accessibility:** **74.5%** of production listings are **Remote / Virtual** and **78.4%** are **free to enter (`fee = 0`)**.
* **Interactive Dashboard:** [Explore the Live Excelerate Opportunity Dashboard on Tableau Public]https://public.tableau.com/views/ExcelerateOpportunityRewardsMicroscholarshipAnalysis/ExcelerateOpportunityRewardsMicroscholarshipAnalysis?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

## Actionable Recommendations
1. **Production Data Governance:** Enforce backend input validation caps on numeric fields (`microscholarship`, `fee`) and isolate staging/QA test entries from production analytics tables.
2. **Structured Location Taxonomy:** Replace free-text location inputs with standardized dropdown options (`Remote / Virtual`, `On-Site`, `Hybrid`) to eliminate 25.5% unspecified location entries and spelling variants.
3. **Streamlined Onboarding:** Expand auto-approval workflows (currently 28.2% in Competitions vs. 13.6% in Internships) to accelerate learner activation in high-volume tracks.

## Tools Used
* **Python:** `pandas`, `NumPy`, `regex`, `sqlite3`, `Matplotlib`, `Seaborn`
* **SQL:** Aggregations, `CASE WHEN` conditional metrics, Window Functions (`OVER ()`)
* **Visualization:** Tableau Public
