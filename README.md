<div align="center">
  <a href="https://portfolio-omega-lilac-49.vercel.app">
    <img src="./assets/hero-banner.svg" width="100%" alt="Jeevanantham R — Data Analyst"/>
  </a>
</div>

<div align="center">
  <a href="https://portfolio-omega-lilac-49.vercel.app">
    <img src="https://readme-typing-svg.demolab.com?font=Jost&weight=500&size=17&duration=3200&pause=900&color=D4AF37&center=true&vCenter=true&width=700&lines=Data+Analyst+%7C+Python+%26+SQL+ETL+Pipelines;50%2C000%2B+Daily+Transactions+into+NetSuite+ERP;30%2B+Target+Plus+Client+Monitors+%26+Power+BI;Open+to+Data+Analyst+and+ETL+Roles" alt="Dynamic Role Summary"/>
  </a>
</div>

<div align="center">
  <a href="https://portfolio-omega-lilac-49.vercel.app">
    <img src="https://img.shields.io/badge/Interactive%20Portfolio-060d18?style=for-the-badge&logo=vercel&logoColor=d4af37" alt="Interactive Portfolio"/>
  </a>
  <a href="https://portfolio-omega-lilac-49.vercel.app/resume.pdf">
    <img src="https://img.shields.io/badge/Resume%20PDF-d4af37?style=for-the-badge&logo=readthedocs&logoColor=04070c" alt="Resume PDF"/>
  </a>
  <a href="https://www.linkedin.com/in/jeevanantham-r-915514283">
    <img src="https://img.shields.io/badge/LinkedIn-060d18?style=for-the-badge&logo=linkedin&logoColor=f3efe6" alt="LinkedIn"/>
  </a>
  <a href="mailto:Jeevanantham902529@gmail.com">
    <img src="https://img.shields.io/badge/Email-04070c?style=for-the-badge&logo=gmail&logoColor=d4af37" alt="Email"/>
  </a>
</div>

<p align="center">
  <a href="#-live-etl--reconciliation-architecture">Architecture</a> •
  <a href="#-selected-projects">Projects</a> •
  <a href="#-experience--credentials">Experience</a> •
  <a href="#-technical-stack">Skills</a> •
  <a href="https://portfolio-omega-lilac-49.vercel.app/#demo">Try Live Reconciliation Demo</a>
</p>

---

## ⚡ Live ETL & Reconciliation Architecture

*Automated end-to-end data flow turning raw marketplace settlements into audit-ready NetSuite ERP entries and Power BI reporting:*

<div align="center">
  <img src="./assets/reconciliation-flow.svg" width="100%" alt="Animated ETL & Reconciliation Flow"/>
</div>

<details>
<summary><b>Interactive Sample: How My 3-Way Reconciliation Check Works (Click to Expand)</b></summary>
<br/>

| Order ID | Channel | Amazon / Market | NetSuite ERP | Diff | Status |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `AMZ-10421` | Amazon UK | `$184.50` | `$184.50` | `$0.00` | 🟢 **Matched** |
| `AMZ-10422` | Amazon UK | `$92.00` | `$92.00` | `$0.00` | 🟢 **Matched** |
| `AMZ-10423` | Amazon UK | `$245.75` | `$231.25` | `+$14.50` | 🟡 **Mismatch (> $0.01)** |
| `AMZ-10424` | Amazon UK | `$64.99` | `$64.99` | `$0.00` | 🟢 **Matched** |
| `AMZ-10425` | Amazon UK | `$129.40` | `—` | `+$129.40` | 🔴 **Missing in NetSuite** |
| `AMZ-10426` | Amazon UK | `$310.00` | `$310.00` | `$0.00` | 🟢 **Matched** |

👉 **[Run the Interactive Reconciliation Demo Live on My Portfolio](https://portfolio-omega-lilac-49.vercel.app/#demo)**

</details>

---

## 📊 Selected Projects

<div align="center">
  <a href="https://portfolio-omega-lilac-49.vercel.app/#projects">
    <img src="./assets/projects-showcase.svg" width="100%" alt="Animated Selected Projects Showcase"/>
  </a>
</div>

<br/>

### 1. [Walmart vs. NetSuite Reconciliation Suite](https://github.com/Jeeva902529/walmart-netsuite-reconciliation) *(Flagship · PHP 8 & MySQL)*
> `28 Tables · 9 Stored Procs` · `3-Way Variance (> $0.01)` · `WFS & Seller CSV Export`

Automated marketplace-to-ERP reconciliation with transactional PDO batch inserts, dynamic Excel ingestion (`PhpSpreadsheet`), and NetSuite-ready CSV exports.

<details open>
<summary><b>Preview 1: Reconciliation Variance Dashboard (<code>difference.php</code>)</b></summary>
<br/>
<div align="center">
  <a href="https://github.com/Jeeva902529/walmart-netsuite-reconciliation">
    <img src="https://raw.githubusercontent.com/Jeeva902529/walmart-netsuite-reconciliation/main/docs/screenshots/reconciliation-dashboard.png" width="90%" alt="Reconciliation Variance Dashboard"/>
  </a>
</div>
</details>

<details>
<summary><b>Preview 2: Mapped Category Financial Summary &amp; CSV Export Runner</b></summary>
<br/>
<div align="center">
  <a href="https://github.com/Jeeva902529/walmart-netsuite-reconciliation">
    <img src="https://raw.githubusercontent.com/Jeeva902529/walmart-netsuite-reconciliation/main/docs/screenshots/category-summary-report.png" width="80%" alt="Category Mapping Summary Report"/>
  </a>
  <br/><br/>
  <a href="https://github.com/Jeeva902529/walmart-netsuite-reconciliation">
    <img src="https://raw.githubusercontent.com/Jeeva902529/walmart-netsuite-reconciliation/main/docs/screenshots/settlement-export-runner.png" width="85%" alt="Settlement Export Runner"/>
  </a>
</div>
</details>

---

### 2. [LIVE Target Plus Order Sync Monitor](https://github.com/Jeeva902529/target-order-sync-reconciliation) *(Real-Time · Python & REST API)*
> `30+ Client Accounts` · `DB vs. API Status Mapping` · `Auto-Refreshing UI`

Multi-tenant monitor executing dynamic `UNION ALL` queries across storefront MySQL schemas and polling the **Target Plus Seller Orders REST API** to catch sync mismatches in real time.

<details open>
<summary><b>Preview: LIVE Target Order Sync Dashboard</b></summary>
<br/>
<div align="center">
  <a href="https://github.com/Jeeva902529/target-order-sync-reconciliation">
    <img src="https://raw.githubusercontent.com/Jeeva902529/target-order-sync-reconciliation/main/docs/screenshots/target-sync-dashboard.png" width="90%" alt="LIVE Target Order Sync Reconciliation Dashboard"/>
  </a>
</div>
</details>

---

### 3. [Amazon Data Analytics & BI Pipeline](https://github.com/Jeeva902529/amazon-data-analytics) *(Synthetic Data · Power BI & Python)*
> `Synthetic UK Data (~6,118 rows)` · `48K Net · 4,280 Orders` · `86.64% FBA · 4-Page DAX`

End-to-end ETL (`Python` + `LOAD DATA LOCAL INFILE`) and 6-procedure MariaDB pipeline transforming synthetic Amazon UK settlement rows into a 4-page Power BI executive report.

<details open>
<summary><b>Preview: Executive Overview &amp; Financial Analysis (Power BI)</b></summary>
<br/>
<div align="center">
  <a href="https://github.com/Jeeva902529/amazon-data-analytics">
    <img src="https://raw.githubusercontent.com/Jeeva902529/amazon-data-analytics/main/docs/screenshots/executive-overview.png" width="90%" alt="Amazon Analytics Executive Overview"/>
  </a>
</div>
</details>

<details>
<summary><b>Preview: Financial Reconciliation Page</b></summary>
<br/>
<div align="center">
  <a href="https://github.com/Jeeva902529/amazon-data-analytics">
    <img src="https://raw.githubusercontent.com/Jeeva902529/amazon-data-analytics/main/docs/screenshots/financial-analysis.png" width="90%" alt="Amazon Analytics Financial Analysis"/>
  </a>
</div>
</details>

---

### 4. [Crave Corner — Restaurant Platform](https://github.com/Jeeva902529/Online-restaurant-management-system) *(MERN Stack)*
> `24 Menu Categories` · `Table Session Orders` · [Live Customer App](https://user-host-pb74.vercel.app) · [Live Admin App](https://admin-host.vercel.app)

---

## 💼 Experience & Credentials

- **Data & ERP Analyst | ETL & Automation** — *Purplepatch Technology* (`Aug 2025 – Present`)
  - Built & maintained Python, MySQL, and PHP ETL pipelines syncing **50,000+ daily transactions** across Amazon, Walmart, Target Plus, Shopee, Shopify, eBay, DSCO, TikTok, and NetSuite.
  - Automated Target Plus monitoring for **30+ clients** (`5,000–20,000` records/day) and normalized multilingual Shopee feeds (`SG`, `MY`, `TH`, `PH`) with Selenium FBA lookups.
- **UI/UX Design Intern** — *Phoenix Softech, Madurai* (`Jul 2024`)
- **React JS Intern** — *Vinsup InfoTech, Madurai* (`Jul 2023`)
- **Education:** B.E. Computer Science & Engineering, *Theni Kammavar Sangam College of Technology* (`2021–2025`, **CGPA: 8.01**)
- **Certificates:** Salesforce Administrator (**Certified**) · Salesforce Platform Developer (**Certified**)

---

## 🛠 Technical Stack

| Sheet | Domain | Technologies |
| :---: | :--- | :--- |
| **A** | **Databases & SQL** | `SQL` · `MySQL` · `MariaDB` · `Stored Procedures` · `MongoDB` |
| **B** | **Python & Automation** | `Python` · `Pandas` · `Selenium` · `ETL Pipelines` · `CSV / Excel Parsing` |
| **C** | **BI & Financial Analytics** | `Power BI` · `DAX` · `KPI Reporting` · `Reconciliation` · `Anomaly Detection` |
| **D** | **ERP, Platforms & Web** | `NetSuite ERP` · `Amazon / Walmart / Target+` · `PHP 8` · `React` · `Node.js` |

<br/>

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,php,mysql,js,react,nodejs,express,mongodb,git,github,postman,vscode" alt="Tech Stack Icons"/>
</div>

---

## 🤝 Connect With Me

<div align="center">
  <a href="https://portfolio-omega-lilac-49.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-d4af37?style=for-the-badge&logo=vercel&logoColor=04070c" alt="Portfolio"/>
  </a>
  <a href="https://portfolio-omega-lilac-49.vercel.app/resume.pdf">
    <img src="https://img.shields.io/badge/Resume%20PDF-060d18?style=for-the-badge&logo=readthedocs&logoColor=d4af37" alt="Resume PDF"/>
  </a>
  <a href="https://www.linkedin.com/in/jeevanantham-r-915514283">
    <img src="https://img.shields.io/badge/LinkedIn-060d18?style=for-the-badge&logo=linkedin&logoColor=f3efe6" alt="LinkedIn"/>
  </a>
  <a href="mailto:Jeevanantham902529@gmail.com">
    <img src="https://img.shields.io/badge/Email-04070c?style=for-the-badge&logo=gmail&logoColor=d4af37" alt="Email"/>
  </a>
</div>

<br/>

<div align="center">
  <sub>© 2026 Jeevanantham R · Open to Data Analyst and ETL roles</sub>
  <br/><br/>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:04070c,55:060d18,100:d4af37&height=95&section=footer" width="100%" alt="Footer Wave"/>
</div>
