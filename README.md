<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:11110f,55:31572c,100:c6ff26&height=185&section=header&text=Jeevanantham%20R&fontSize=46&fontColor=f3f0e8&fontAlignY=38&desc=Data%20Analytics%20%7C%20Python%20and%20SQL%20ETL%20%7C%20NetSuite%20ERP&descAlignY=62&descSize=15" width="100%" alt="Jeevanantham R"/>
</div>

<div align="center">
  <a href="https://github.com/Jeeva902529">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=3200&pause=900&color=2EA043&center=true&vCenter=true&width=640&lines=Data+%26+ERP+Analyst+%7C+Python+%26+SQL+ETL;Walmart+%26+Amazon+Marketplace+Reconciliation;NetSuite+ERP+Automation+%26+Power+BI;Full-Stack+Web+(PHP+%C2%B7+MySQL+%C2%B7+MERN)" alt="Dynamic Role Summary"/>
  </a>
</div>

<div align="center">
  <a href="https://www.linkedin.com/in/jeevanantham-r-915514283">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://portfolio-omega-lilac-49.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-c6ff26?style=for-the-badge&logo=vercel&logoColor=11110f" alt="Portfolio"/>
  </a>
  <a href="https://github.com/Jeeva902529/Resume-/blob/main/resume.pdf">
    <img src="https://img.shields.io/badge/Resume-31572c?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Resume"/>
  </a>
  <a href="mailto:jeevanantham902529@gmail.com">
    <img src="https://img.shields.io/badge/Email-11110f?style=for-the-badge&logo=gmail&logoColor=c6ff26" alt="Email"/>
  </a>
</div>

<p align="center">
  <a href="#about-me">About</a> •
  <a href="#interactive-architecture">Architecture</a> •
  <a href="#core-capabilities">Capabilities</a> •
  <a href="#featured-projects">Projects</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#connect-with-me">Connect</a>
</p>

---

## About Me

I'm a **Data & ERP Analyst** with a **B.E. in Computer Science & Engineering** and full-stack software development experience. I build automated **ETL pipelines**, **financial reconciliation systems**, and **BI dashboards** across **Amazon, Walmart, Shopee, and Target Plus**—turning raw marketplace settlement feeds into verified **NetSuite ERP** entries and actionable business insights.

---

## Interactive Architecture

*Click and drag or zoom the diagram below to explore how raw marketplace feeds flow into NetSuite ERP and BI reporting:*

```mermaid
flowchart LR
    A["Marketplace Feeds<br/>(Amazon · Walmart · Shopee · Target+)"] --> B["ETL & Ingestion<br/>(Python · Pandas · PhpSpreadsheet)"]
    B --> C["SQL Staging & Validation<br/>(MySQL · Stored Procedures)"]
    C --> D["Variance & Audit Layer<br/>(Missing Orders · Fee Mapping)"]
    D --> E["NetSuite ERP Exports<br/>(Invoices · Credit Memos · Fees)"]
    D --> F["BI & Monitoring<br/>(Power BI · DAX · PHP Dashboards)"]
```

---

## Core Capabilities

<table>
<tr>
<td width="50%" valign="top">

### Data Analytics, ETL & BI
- **Marketplace Analytics:** Sales, fee, refund, and profitability analysis across Amazon, Walmart, Shopee & Target Plus
- **ETL Pipelines:** Python (`Pandas`), SQL, and PHP (`PhpSpreadsheet`) workflows for automated Excel/CSV parsing
- **Business Intelligence:** Interactive Power BI dashboards, DAX modeling, and KPI/reconciliation reporting

</td>
<td width="50%" valign="top">

### ERP Integration & Full-Stack
- **NetSuite Reconciliation:** Order-level variance detection, fee mapping, and stored-procedure CSV batch generation
- **Operations Monitoring:** Order acknowledgement tracking, missing/duplicate order alerts, and automated reports
- **Web Engineering:** React, Vite, Node.js, Express, MongoDB, PHP, and MySQL application development

</td>
</tr>
</table>

---

## Featured Projects

### 1. [Walmart vs. NetSuite Reconciliation Suite](https://github.com/Jeeva902529/walmart-netsuite-reconciliation) *(Flagship)*
*Automated settlement reconciliation & ERP CSV import pipeline built with **PHP 8, MySQL Stored Procedures, and PhpSpreadsheet**.*

> **Explore Code:** [Repository](https://github.com/Jeeva902529/walmart-netsuite-reconciliation) · [DB Schema (28 Tables / 9 Stored Procs)](https://github.com/Jeeva902529/walmart-netsuite-reconciliation/blob/main/database/schema.sql) · [Variance Dashboard](https://github.com/Jeeva902529/walmart-netsuite-reconciliation/blob/main/difference.php) · [Export Runner](https://github.com/Jeeva902529/walmart-netsuite-reconciliation/blob/main/Sett.php)

<details open>
<summary><b>Interactive UI Preview 1: Reconciliation Variance Dashboard (<code>difference.php</code>)</b></summary>
<br/>
<p>Cross-checks <b>Sales</b>, <b>Refunds</b>, and <b>Other</b> adjustments between Walmart and NetSuite, surfacing missing ERP/marketplace orders and order-level discrepancies (&gt; $0.01).</p>
<div align="center">
  <a href="https://github.com/Jeeva902529/walmart-netsuite-reconciliation">
    <img src="https://raw.githubusercontent.com/Jeeva902529/walmart-netsuite-reconciliation/main/docs/screenshots/reconciliation-dashboard.png" width="90%" alt="Reconciliation Variance Dashboard"/>
  </a>
</div>
</details>

<details>
<summary><b>Interactive UI Preview 2: Mapped Category Financial Summary (<code>report.php</code>)</b></summary>
<br/>
<p>Aggregates Walmart <code>Amount_Type</code> totals against mapped NetSuite Invoice and Credit Memo categories to verify zero net variance.</p>
<div align="center">
  <a href="https://github.com/Jeeva902529/walmart-netsuite-reconciliation">
    <img src="https://raw.githubusercontent.com/Jeeva902529/walmart-netsuite-reconciliation/main/docs/screenshots/category-summary-report.png" width="75%" alt="Category Mapping Summary Report"/>
  </a>
</div>
</details>

<details>
<summary><b>Interactive UI Preview 3: Dynamic Excel Ingestion (<code>upload_walmart_report.php</code>)</b></summary>
<br/>
<p>Parses <code>.xls</code>/<code>.xlsx</code> workbooks via <code>PhpSpreadsheet</code>, normalizes dynamic column headers, and batch-loads staging tables inside PDO transactions.</p>
<div align="center">
  <a href="https://github.com/Jeeva902529/walmart-netsuite-reconciliation">
    <img src="https://raw.githubusercontent.com/Jeeva902529/walmart-netsuite-reconciliation/main/docs/screenshots/excel-upload-ui.png" width="60%" alt="Excel Report Upload UI"/>
  </a>
</div>
</details>

<details>
<summary><b>Interactive UI Preview 4: Stored-Procedure CSV Export Runner (<code>Sett.php</code>)</b></summary>
<br/>
<p>Runs MySQL stored procedures (<code>idcheck</code>, <code>invoice</code>, <code>Invoice_fee</code>, <code>other</code>, <code>Refund</code>) and exports NetSuite-ready CSV batches for WFS and Seller-Fulfilled channels.</p>
<div align="center">
  <a href="https://github.com/Jeeva902529/walmart-netsuite-reconciliation">
    <img src="https://raw.githubusercontent.com/Jeeva902529/walmart-netsuite-reconciliation/main/docs/screenshots/settlement-export-runner.png" width="85%" alt="Settlement Export Runner"/>
  </a>
</div>
</details>

---

### 2. [LIVE Target Plus Order Sync Reconciliation Monitor](https://github.com/Jeeva902529/target-order-sync-reconciliation)
*Multi-tenant Python & MySQL real-time order status reconciliation monitor against the **Target Plus Seller Orders REST API**.*

> **Explore Code:** [Repository](https://github.com/Jeeva902529/target-order-sync-reconciliation) · [Monitor Script (`target_sync_monitor.py`)](https://github.com/Jeeva902529/target-order-sync-reconciliation/blob/main/target_sync_monitor.py) · [Storefront Schema (`schema.sql`)](https://github.com/Jeeva902529/target-order-sync-reconciliation/blob/main/database/schema.sql)

<details open>
<summary><b>Interactive UI Preview: LIVE Target Order Sync Dashboard</b></summary>
<br/>
<p>Executes a single multi-tenant MySQL <code>UNION ALL</code> query across configured storefront databases and compares <code>Acked</code> vs. Target <code>UNSHIPPED</code> and <code>ReadyToShip</code> vs. Target <code>RELEASED_FOR_SHIPMENT</code> on an auto-refreshing dashboard. <i>(Store names anonymized for portfolio demo.)</i></p>
<div align="center">
  <a href="https://github.com/Jeeva902529/target-order-sync-reconciliation">
    <img src="https://raw.githubusercontent.com/Jeeva902529/target-order-sync-reconciliation/main/docs/screenshots/target-sync-dashboard.png" width="90%" alt="LIVE Target Order Sync Reconciliation Dashboard"/>
  </a>
</div>
</details>

---

### 3. [Amazon E-Commerce Data Analytics & BI Pipeline](https://github.com/Jeeva902529/amazon-data-analytics)
*End-to-end **Python, MariaDB/MySQL Stored Procedures, and Power BI** analytics pipeline on synthetic Amazon UK settlement data (`~6,118` rows).*

> **Explore Code:** [Repository](https://github.com/Jeeva902529/amazon-data-analytics) · [Python Loader (`Data_Staging.py`)](https://github.com/Jeeva902529/amazon-data-analytics/blob/main/python/Data_Staging.py) · [SQL ETL (`schema_and_etl.sql`)](https://github.com/Jeeva902529/amazon-data-analytics/blob/main/sql/schema_and_etl.sql) · [4-Page PDF Report](https://github.com/Jeeva902529/amazon-data-analytics/blob/main/reports/data_quality_report.pdf)

<details open>
<summary><b>Interactive BI Preview 1: Executive Overview (`48K` Net Total · `4,280` Orders)</b></summary>
<br/>
<p>5 KPI cards, a Date-Wise Products Sold Matrix (<code>Order</code> transactions), and a Transaction Overview bar chart comparing settled vs. deferred activity.</p>
<div align="center">
  <a href="https://github.com/Jeeva902529/amazon-data-analytics">
    <img src="https://raw.githubusercontent.com/Jeeva902529/amazon-data-analytics/main/docs/screenshots/executive-overview.png" width="90%" alt="Amazon Analytics Executive Overview"/>
  </a>
</div>
</details>

<details>
<summary><b>Interactive BI Preview 2: Product, Fulfilment &amp; Financial Analysis Pages</b></summary>
<br/>
<p>Includes Top 10 Products by Sales &amp; Quantity, FBA vs. FBM breakdown (<code>86.64%</code> FBA), Postal Code analysis, and full Financial Reconciliation (<code>127,198.76</code> Principal + <code>-79,253.59</code> Fees/Adjustments = <code>47,945.17</code> Net).</p>
<div align="center">
  <a href="https://github.com/Jeeva902529/amazon-data-analytics">
    <img src="https://raw.githubusercontent.com/Jeeva902529/amazon-data-analytics/main/docs/screenshots/financial-analysis.png" width="90%" alt="Amazon Analytics Financial Analysis"/>
  </a>
</div>
</details>

---

### 4. [Online Restaurant Management System](https://github.com/Jeeva902529/Online-restaurant-management-system) *(MERN Stack)*
*Full-stack restaurant ordering & operations platform with live customer and admin deployments on Vercel.*

- **Live Demos:** [Open Customer App (`User-Host`)](https://user-host-pb74.vercel.app) · [Open Admin Dashboard (`Admin-Host`)](https://admin-host.vercel.app)
- **Source Code:** [Full-Stack Monorepo](https://github.com/Jeeva902529/Online-restaurant-management-system) · [User Repo](https://github.com/Jeeva902529/User-Host) · [Admin Repo](https://github.com/Jeeva902529/Admin-Host) · [Backend API](https://github.com/Jeeva902529/Back-end-res)

<details>
<summary><b>Click to expand Architecture & Stack Breakdown</b></summary>
<br/>

- **Frontend (`React` + `Vite`):** Separate customer-facing ordering interface (`User-Host`) and management dashboard (`Admin-Host`).
- **Backend (`Node.js` + `Express`):** Modular REST API structure with controllers, routes, auth/request middleware, and database config (`Back-end-res`).
- **Database (`MongoDB`):** Schema models for menu items, orders, and user/admin workflows.

</details>

---

### 5. Marketplace Operations & BI Workflows *(Industry Experience)*

<details>
<summary><b>Multi-Channel Marketplace & NetSuite Automation (PHP · Python · SQL)</b></summary>
<br/>

- Automated daily settlement processing and reconciliation across **Amazon, Walmart, Shopee, and Target Plus**.
- Built **PHP** and **Python** scripts to prepare structured CSV import templates and verify financial consistency inside **NetSuite ERP**.

</details>

---

### More Public Repositories

| Project | Stack | Links |
| :--- | :--- | :--- |
| **Developer Portfolio** | HTML, CSS, JavaScript | [Live Site](https://portfolio-omega-lilac-49.vercel.app) · [Repository](https://github.com/Jeeva902529/portfolio) |
| **Online Course Platform** | HTML, CSS, JavaScript | [Repository](https://github.com/Jeeva902529/Course-selling-website) |
| **Voting Web Application** | Python, Django, HTML | [Repository](https://github.com/Jeeva902529/NM_JEEVANANTHAM.R_VOTING-WEB-APPLICATION-USING-DJANGO-FRAMEWORK) |
| **Resume PDF** | Technical CV | [View Resume](https://github.com/Jeeva902529/Resume-/blob/main/resume.pdf) |

---

## Tech Stack

<div align="left">
  <img src="https://skillicons.dev/icons?i=python,php,mysql,postgres,js,react,nodejs,express,mongodb,git,github,postman,vscode,selenium" alt="Tech Stack Icons"/>
</div>

<br/>

<div align="left">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/DAX%20%26%20Power%20Query-217346?style=for-the-badge" alt="DAX & Power Query"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/Excel%20%2F%20PhpSpreadsheet-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Excel"/>
  <img src="https://img.shields.io/badge/NetSuite%20ERP-31572c?style=for-the-badge" alt="NetSuite ERP"/>
</div>

---

## Connect With Me

<div align="center">
  <a href="https://www.linkedin.com/in/jeevanantham-r-915514283">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://portfolio-omega-lilac-49.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-c6ff26?style=for-the-badge&logo=vercel&logoColor=11110f" alt="Portfolio"/>
  </a>
  <a href="mailto:jeevanantham902529@gmail.com">
    <img src="https://img.shields.io/badge/Email-11110f?style=for-the-badge&logo=gmail&logoColor=c6ff26" alt="Email"/>
  </a>
  <a href="https://github.com/Jeeva902529">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</div>

<br/>

<div align="center">
  <b>Turning Operational Data into Clean Systems, Automation, and Decisions.</b>
  <br/><br/>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:11110f,55:31572c,100:c6ff26&height=100&section=footer" width="100%" alt="Footer Wave"/>
</div>
