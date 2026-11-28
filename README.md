<!-- ===================== HEADER ===================== -->
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1B5E6B,100:4F46E5&height=210&section=header&text=Salsabeel%20Qura%27an&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=Data%20Analyst%20%C2%B7%20BI%20Developer%20%C2%B7%20Full-Stack%20Web%20Developer&descSize=18&descAlignY=60" alt="Salsabeel Qura'an" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3200&pause=900&color=1B5E6B&center=true&vCenter=true&width=720&lines=Turning+raw+data+into+decisions;ETL+pipelines+%C2%B7+SQL+Server+%C2%B7+Power+BI+%2F+DAX;Full-stack+apps+with+Node.js%2C+Express+%26+PostgreSQL;Business+Information+Technology+graduate+%C2%B7+Amman%2C+Jordan" alt="Typing SVG" />
</a>

<br/>

<a href="https://www.linkedin.com/in/salsabeel-quraan"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://salsabeelquraan.github.io/SalsabeelQuraan/"><img src="https://img.shields.io/badge/Portfolio-1B5E6B?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="mailto:salsabeel.quraan123@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<img src="https://img.shields.io/badge/Based_in-Amman%2C_Jordan-4F46E5?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location" />

</div>

---

## 👩‍💻 About Me

Business Information Technology graduate from **Yarmouk University (2022–2026)** who sits where business meets technology. I design **ETL pipelines**, build **Power BI dashboards**, and ship **full-stack web apps** that replace manual processes with reliable, well-documented systems.

- 🏭 Delivered an end-to-end production analytics platform for **JOSWE Pharmaceutical** as my graduation project (SQL Server, ETL, Power BI, Node.js/Express), in collaboration with TechForward (Intaj Foundation).
- 📊 Strong in **data analysis, business intelligence, and KPI design** with **Power BI, DAX, SQL Server, and Excel**.
- 🌐 Build **REST APIs and web apps** with **Node.js, Express, and PostgreSQL**, with a focus on validation, security, and clean documentation.
- 📈 Independently built **ForecastIQ** (demand forecasting with Holt-Winters and WAPE/RMSE backtesting), **RetailPulse** (inventory & POS), **Smart QA** (academic governance), and a full-stack task manager.
- 🔐 Apply **ALCOA++ data-integrity** principles and secure-coding practices in everything I build.
- 🗣️ Languages: **Arabic** and **English**.

**Core competencies:** Data Analysis & Reporting · Business Intelligence · ETL Pipeline Design · Time-Series Forecasting · Full-Stack Web Development · REST API Design · Authentication & Role-Based Access Control · SQL Server & PostgreSQL · Data Integrity (ALCOA++) · Stakeholder Communication

---

## 🏆 Featured: Blistering Production Analytics Platform (BPAP)

> **JOSWE Pharmaceutical** · Data Analyst / IT Engineer (Trainee) · Feb – Jun 2026 · Amman, Jordan

A production analytics and quality-improvement system that replaced manual Excel tracking in the Blistering Department (rooms B1–B7).

| | |
|---|---|
| 🔄 **ETL pipeline** | Extraction from 6 source Excel workbooks → silent-error detection → cleaning & schema validation → SQL Server |
| 📈 **Power BI** | 4 interconnected dashboards: Executive Overview, Production & Yield, Delay Analysis, Time Analysis |
| 🧮 **DAX** | 10+ measures (Utilization Rate, Yield %, Delay Rate, Achieved Batch %) using SUMX, AVERAGEX, CALCULATE, FILTER |
| 🖥️ **Data-entry app** | 5-page full-stack UI (HTML/CSS/JS + Node.js/Express REST API) with Arabic RTL support and auto-calculated fields |
| ✅ **Data integrity** | ALCOA++ principles applied throughout; 20+ Excel formulas documented and converted to DAX |

📂 **[View the project on GitHub →](https://github.com/SalsabeelQuraan/Graduation-Project)**
🔗 **[View the project certificate on GitHub →](Intaj.jpg)**

---

## 🚀 Projects

<table>
<tr>
<td width="50%" valign="top">

### 🛒 RetailPulse
**Inventory & Point-of-Sale Management System**

Full-stack system for small retail stores: ring up sales, track stock, raise purchase orders, and review revenue and profit.

- 20-endpoint REST API (Node.js, Express 5, PostgreSQL)
- Transactional stock control with row-level locking (`SELECT … FOR UPDATE`)
- Server-side pricing, tax, and profit calculation
- Purchase-order workflow (Draft → Ordered → Received) with full stock-movement audit trail
- JWT + bcrypt, admin/cashier roles, rate limiting, CORS allow-list

<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
<img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" />

📂 **[Repository →](https://github.com/SalsabeelQuraan/RetailPulse)**

</td>
<td width="50%" valign="top">

### 📈 ForecastIQ
**Demand Forecasting & Inventory Planning Dashboard**

Turns uploaded Excel/CSV sales history into forecasts, stock-out alerts, and suggested reorders, entirely in the browser with no data leaving the device.

- Custom damped Holt-Winters engine with auto-tuning and seasonality detection
- Confidence intervals (80/95/99%), what-if scenarios, WAPE & RMSE backtesting
- Reorder points, days of cover, suggested order quantities, and critical/low/healthy classification
- Secure ingestion (.xlsx / .xls / .csv): Web Worker parsing, zip-bomb protection, column mapping, locale-aware dates/numbers
- 6-page dashboard with custom SVG charts

<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
<img src="https://img.shields.io/badge/Web_Workers-4F46E5?style=flat-square" />
<img src="https://img.shields.io/badge/IndexedDB-1B5E6B?style=flat-square" />
<img src="https://img.shields.io/badge/SheetJS-217346?style=flat-square" />

📂 **[Repository →](https://github.com/SalsabeelQuraan/ForecastIQ)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ✅ My Tasks
**Full-Stack To-Do Web App**

A fast, clean task manager with a vanilla JS front end and a Node.js + Express + PostgreSQL REST API.

- 5 endpoints with consistent JSON errors and correct HTTP status codes
- Server-side validation, whitelists, and a 10 KB body limit
- Parameterized SQL, XSS-safe rendering, dotenv configuration
- Drag-and-drop ordering persisted to the DB, undo, search/filters, light/dark theme

<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />

📂 **[Repository →](https://github.com/SalsabeelQuraan/todo-app)**

</td>
<td width="50%" valign="top">

### 🏭 BPAP: Blistering Production Analytics Platform
**Graduation project · JOSWE Pharmaceutical**

End-to-end analytics platform: ETL pipeline, SQL Server database, 4-dashboard Power BI solution, and an Arabic RTL data-entry app.

- 6 Excel workbooks unified through a validated ETL pipeline
- 10+ DAX production KPIs
- ALCOA++ data-integrity principles
- Documented state flows and API structure for handoff

<img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" />
<img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" />
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" />

📂 **[Repository →](https://github.com/SalsabeelQuraan/Graduation-Project)**

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🎓 Smart QA
**Academic Governance Platform · bilingual (English / Arabic, full RTL)**

*Course quality you can measure. Workload students can manage.* Professors audit course quality, and students manage their workload, deadlines, exams and grades.

- **For professors:** quality dashboard with a 16-week workload heatmap, CLO alignment audit, lecture analysis (topic coverage, readability, Bloom balance), exam analysis (difficulty, discrimination, Cronbach's alpha), student-risk early warnings, and exportable reports (PDF / XLSX / CSV)
- **For students:** workload heatmap, study planner with focus timer, exam readiness, GPA What-If calculator, `.ics` export, badges, XP levels and study streaks
- **Secure by default:** JWT in an `httpOnly` cookie with revocation, CSRF protection, rate limiting, strict Content-Security-Policy, file-signature checks on uploads
- **Quality engineering:** unit, frontend and API tests with `node:test`, plus a GitHub Actions CI pipeline running PostgreSQL 16
- **Optional AI helpers (Claude)** for document review and topic extraction, with a rule-based fallback so everything works without an API key

<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />

📂 **[Repository →](https://github.com/SalsabeelQuraan/smart-qa)**

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

<div align="center">

**Languages & Web**

<img src="https://skillicons.dev/icons?i=js,html,css,py,cs,tailwind&perline=6" alt="languages" />

**Backend & Databases**

<img src="https://skillicons.dev/icons?i=nodejs,express,postgres,mysql&perline=6" alt="backend" />

**Tools & Cloud**

<img src="https://skillicons.dev/icons?i=git,github,aws,linux,vscode&perline=6" alt="tools" />

<br/>

<img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
<img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" />
<img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
<img src="https://img.shields.io/badge/DAX-1B5E6B?style=for-the-badge" />

</div>

| Area | Skills |
|---|---|
| 📊 **Data & BI** | Data Analysis · Power BI · DAX · Data Modeling · KPI Development · ETL Pipeline Design · Data Cleaning & Validation · Excel · Time-Series Forecasting (Holt-Winters) · WAPE / RMSE |
| 🗄️ **Databases** | SQL Server · PostgreSQL · SQL Querying · Schema Design · Transactions & Row-Level Locking · Data Integrity (ALCOA++) · IndexedDB |
| 💻 **Development** | Python · C# · JavaScript (ES6) · Node.js · Express.js · HTML · CSS · Tailwind CSS · Web Workers · REST APIs · JWT · Role-Based Access Control · Secure Coding · Automated Testing & CI (GitHub Actions) · RTL Arabic UI |
| 🧰 **Tools** | Power BI · Microsoft Excel · Word · PowerPoint · Git & GitHub |
| 🤝 **Professional** | Analytical Thinking · Attention to Detail · Stakeholder Communication · Project Coordination · Self-Learning |
| 🗣️ **Languages** | Arabic · English |

---

## 🎓 Education & Certifications

- 🎓 **B.Sc. Business Information Technology**, Yarmouk University, Irbid, Jordan (2022–2026)
  - Studied ERP (Odoo), Business Intelligence with Power BI, Database Management (SQL Server), C#, Python, and Web Development
  - Graduation project with JOSWE Pharmaceutical and TechForward (Intaj Foundation), supervised by Dr. Alaadean Al-Hmoud
- 📜 Full Stack Web Development, **HTUx** (2025)
- ☁️ AWS Cloud Practitioner Essentials, **Amazon** (2025)
- 📊 Data Analysis Essentials, **Cisco** (2026)
- 🌐 English for IT 1, **Cisco** (2026)
- 🏅 Graduation Project Certificate, **Intaj Foundation (TechForward)** (2026)

🔗 **[View all certificates →](https://drive.google.com/drive/folders/14plUxNQjrfvZC4c4FgpmwSTUf17Ms_Sm?usp=sharing)**

---

## 📫 Let's Connect

<div align="center">

I'm open to **Data Analyst**, **BI Developer**, and **Full-Stack Developer** opportunities.

<a href="https://www.linkedin.com/in/salsabeel-quraan"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:salsabeel.quraan123@gmail.com"><img src="https://img.shields.io/badge/Email-Say_Hello-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://salsabeelquraan.github.io/SalsabeelQuraan/"><img src="https://img.shields.io/badge/Portfolio-Visit-1B5E6B?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:4F46E5,100:1B5E6B&height=110&section=footer" alt="footer" />

</div>
