<h1 align="center">Hi, I'm DHRUV ATTREY 👋</h1>

<p align="center">
  <b>QA Engineer · Fintech & Logistics SaaS · Manual + Automation Testing</b><br/>
  <i>"I break things professionally so users don't have to."</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Role-QA%20Engineer-0052CC?style=for-the-badge&logo=jira&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-Selenium-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Zero-Defect%20Rejections-43B02A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Jira-Bug%20Tracking-FF0000?style=for-the-badge&logo=jira&logoColor=white" />
  <img src="https://img.shields.io/badge/Claude%20Code-Certified-CC785C?style=for-the-badge" />
</p>

---

## 🧪 About Me

- 🔍 QA Engineer with hands-on experience in **manual & automation testing** on real SaaS products
- 🏦 Currently testing **Xoobill** — a fintech billing platform by **Sparrowbyte Fintech Solutions**
- 🚚 Performed design-to-implementation QA on **Frugal Logistics** and **FleetSetu** SaaS platforms
- 🐛 Maintained **zero cannot-reproduce defect rejections** across all reported issues
- 🏥 Built a **multi-source pharma data pipeline** scraping 25,000+ medicines from Apollo Pharmacy & 1mg using Python, Selenium and Claude Code
- 🤖 Used **Claude AI & ChatGPT** to generate and refine Selenium automation scripts
- 🗄️ Validated backend data integrity using **SQL queries** against UI outputs
- 📍 Based in **Gurugram, Haryana, India**

---

## 💼 Professional Experience

### 🏢 QA Testing Engineer — Intern | Sparrowbyte Fintech Solutions
> *Feb 2026 – May 2026 · Manual + Automation · Jira · SQL · Selenium*

- Performed **UI validation and design quality checks** on the Xoobill billing platform — verified layout consistency, element alignment, typography, and colour rendering across browsers
- Executed **design-to-implementation QA** on Frugal Logistics and FleetSetu SaaS; documented visual discrepancies between design specs and live builds with annotated screenshots
- Designed **structured test case suites** covering user workflows, edge scenarios, and boundary inputs — reusable across release cycles, reducing planning overhead
- Logged every defect in **Jira** with severity classification, reproduction steps, and visual evidence — maintained **zero cannot-reproduce rejections** across all reported issues
- Partnered with developers and designers during **regression cycles** to verify fixes met original design intent without introducing new visual regressions
- Built a **living QA documentation library** — sole quality reference for the team, ensuring full traceability from execution through sign-off

---

## 🚀 Key Projects

### 🏥 Multi-Source Pharma Data Pipeline
> *Python · Selenium · SQLAlchemy · SQLite · Threading · Claude Code*

**Built with AI-assisted development using Claude Code (Anthropic)**

- Built an automated multithreaded pipeline extracting medicine **name, composition, price and image** from **Apollo Pharmacy** and **1mg** simultaneously
- Discovered and scraped **25,000+ medicine URLs** via sitemap parsing — no search-based scraping required
- Implemented **adapter pattern** — adding a new pharmacy source requires creating one file and one line in `main.py`
- **2 parallel Chrome workers** per source using `ThreadPoolExecutor` — ~2 medicines/second throughput
- **Auto-resume** — tracks progress in `scraped_urls.txt`, resumes from exact stopping point with zero re-scraping
- **Auto-restart** — detects Chrome crashes and relaunches browser automatically without manual intervention
- **6-layer composition extraction** — CSS class patterns, label+sibling XPath, JS nextSibling, table scanning, full body text scan, URL slug fallback
- **Image validation** — rejects placeholders and category-level images by content-type and file size checks
- Batch inserts every 30 records with conflict-safe upsert and `UniqueConstraint` duplicate prevention

🔗 [View Repository](https://github.com/dhruvattrey/Multi-source-pharma-data-pipeline)

---

### 🧪 Xoobill Web Application — QA Engineering (Manual + Automation)
> *Billing · Quotation · Authentication · Form Workflows · SQL Validation*

- Identified and reported **13+ functional defects** across billing, quotation, authentication, and form workflows using Jira backlog tracking
- Discovered critical issues including:
  - ❌ Invalid input acceptance in customer, vendor, and item forms
  - ❌ Incorrect GST and subtotal calculations impacting invoice accuracy
  - ❌ Broken redirects and session handling errors
  - ❌ Logical flaws — Paid status shown without a payment method
- Built **Selenium UI automation suite** covering **130+ element validations** across 10 modules — login, dashboard, navigation, all key forms
- Designed test cases for **boundary conditions and edge scenarios** improving defect detection coverage
- Used **SQL queries** to validate backend data integrity against UI outputs
- Maintained **zero defect rejection rate** through precise documentation and reproducibility

---

## 🛠️ Tech Stack & Tools

### Testing
![Manual Testing](https://img.shields.io/badge/Manual%20Testing-555?style=flat)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat&logo=selenium&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTest](https://img.shields.io/badge/PyTest-0A9EDC?style=flat&logo=pytest&logoColor=white)

### Data Engineering
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Threading](https://img.shields.io/badge/Multithreading-FF6C37?style=flat)
![Web Scraping](https://img.shields.io/badge/Web%20Scraping-4CAF50?style=flat)

### Tools & Tracking
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Chrome DevTools](https://img.shields.io/badge/Chrome%20DevTools-4285F4?style=flat&logo=googlechrome&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white)

### AI-Assisted Development
![Claude AI](https://img.shields.io/badge/Claude%20Code-CC785C?style=flat)
![ChatGPT](https://img.shields.io/badge/ChatGPT-412991?style=flat&logo=openai&logoColor=white)

### Design QA
![UI Validation](https://img.shields.io/badge/UI%20Validation-FF6C37?style=flat)
![Cross Browser](https://img.shields.io/badge/Cross--browser%20Testing-4285F4?style=flat&logo=googlechrome&logoColor=white)

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=dhruvattrey&show_icons=true&theme=tokyonight&hide_border=true" width="48%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=dhruvattrey&layout=compact&theme=tokyonight&hide_border=true" width="48%" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=dhruvattrey&theme=tokyonight&hide_border=true" width="60%" />
</p>

---

## 🎓 Education & Certifications

**B.Tech — Computer Science** | Parul University *(2022 – 2026)*

| Certification | Issuer |
|---|---|
| **Claude Code in Action** | Anthropic |
| Oracle Cloud Visual Builder Studio 2023 — Application Certified Associate | Oracle |
| SQL and Relational Databases 101 | IBM / Cognitive Class |
| Introduction to Generative AI | Google Cloud |

---

## 📁 Featured Repositories

| Project | Description | Tech |
|---|---|---|
| 🏥 [Multi-source-pharma-data-pipeline](https://github.com/dhruvattrey/Multi-source-pharma-data-pipeline) | Multithreaded pipeline scraping 25,000+ medicines from Apollo & 1mg | Python, Selenium, SQLite |
| 🧪 [xoobill-qa-suite](https://github.com/dhruvattrey/xoobill-qa-suite) | 13+ defect reports + 130+ element UI automation for Xoobill | Python, Selenium, Jira |
| 📋 [manual-testing-portfolio](https://github.com/dhruvattrey/manual-testing-portfolio) | Test cases, bug reports for Frugal Logistics & FleetSetu | Markdown |
| 🐛 [bug-report-templates](https://github.com/dhruvattrey/bug-report-templates) | Professional Jira-style bug report templates | Markdown |

---

## 📫 Connect With Me

<p align="left">
  <a href="https://linkedin.com/in/dhruv-attrey"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:dhruvattrey99999@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://github.com/dhruvattrey"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
</p>

---

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=dhruvattrey&color=blue&style=flat" alt="Profile views" />
</p>

<p align="center"><i>⭐ Star repos you find useful — it helps more than you know!</i></p>
