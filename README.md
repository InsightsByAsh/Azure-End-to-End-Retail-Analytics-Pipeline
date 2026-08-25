[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=00B4D8&center=true&vCenter=true&width=700&lines=End-to-End+Azure+Data+Pipeline%3A+Retail+Analytics;ADLS+Gen2+%2B+Data+Factory+%2B+Databricks+%2B+Power+BI;Bronze+%E2%86%92+Silver+%E2%86%92+Gold%2C+the+proper+way)](https://git.io/typing-svg)

[![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/) [![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)](https://databricks.com/) [![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/) [![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)](https://www.microsoft.com/sql-server) [![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat)]()

---

## 🎯 Why this exists

[#-why-this-exists](#-why-this-exists)

Half the Data Analyst job descriptions I've been reading want "cloud pipeline experience" like it's a checkbox you tick on a form. So instead of writing "familiar with Azure" on my resume and praying nobody asks a follow-up question, I built an actual pipeline. Real messy retail data, real Azure services, real errors that Azure's UI throws at you when you least expect it. 🧱

No toy CSV, no "click Next five times and you're done" tutorial energy. This one fought back.

---

## 🏗️ Architecture

[#️-architecture](#️-architecture)

```
ADLS Gen2 (raw-data container)
        │
        │  Data Factory — Copy activity
        ▼
ADLS Gen2 (bronze container)
        │
        │  Databricks notebook — spark.read + SQL
        ▼
Bronze table  →  Silver table (cleaned)  →  Gold tables (aggregated)
        │
        │  Databricks SQL Warehouse — Personal Access Token
        ▼
Power BI Desktop — 2-page dashboard
```

Fun fact: the original plan had Synapse Serverless SQL sitting between Databricks and Power BI. Turned out Power BI can connect straight to a Databricks SQL Warehouse using a Personal Access Token, so Synapse got quietly dropped from the architecture. One less hop, one less thing to debug. Not every planned component survives contact with the actual build. 🤷

---

## 📦 Dataset

[#-dataset](#-dataset)

**Online Retail II** — UK-based online retailer, December 2009 to December 2011. Real transactional data with everything that makes a Data Analyst's life interesting: negative quantities, cancelled orders, missing Customer IDs, duplicate rows, and inconsistent formatting. Exactly the kind of mess that makes a Bronze → Silver → Gold pipeline actually mean something instead of being three tables with the same data copy-pasted three times.

**1,067,371 rows** in, **1,007,914 rows** out after cleaning. About 59K rows of cancelled orders, invalid quantities, and duplicates got filtered on the way through.

---

## 🛠️ The plan vs. what actually happened

[#️-the-plan-vs-what-actually-happened](#️-the-plan-vs-what-actually-happened)

**The plan:** ADLS → Data Factory → Databricks → Synapse → Power BI, click through it in an afternoon. ✨

**What actually happened:** 👇

| # | What I tried | What happened |
|---|---|---|
| 1️⃣ | Create ADLS Gen2 storage account, enable hierarchical namespace | Azure quietly serves a "simplified create experience" on free-tier subscriptions. The Advanced tab, where hierarchical namespace lives, just wasn't there. Had to find the "switch to standard create experience" link buried in a banner. |
| 2️⃣ | Hit Review + Create | `Validation failed. Required information is missing.` Turned out the Primary Service field was sitting empty the whole time, had to explicitly set it to ADLS Gen2. |
| 3️⃣ | Data Factory Copy pipeline, sink container named `Bronze` | `AdlsGen2InvalidResourceName`. Azure containers only accept lowercase letters, numbers, and hyphens. Capital B was the entire crime. |
| 4️⃣ | Connect Databricks to storage with `spark.conf.set()` and an account key | `Configuration ... is not available. SQLSTATE: 42K0I`. Serverless compute (the default on Databricks trial) blocks the old account-key method entirely for security reasons. |
| 5️⃣ | Fix #4 properly | Had to spin up an **Access Connector for Azure Databricks**, grant it Storage Blob Data Contributor via IAM, then wire together a Unity Catalog **storage credential** and **external location**. More steps, but it's the same pattern real companies actually use, so no complaints. |
| 6️⃣ | Closed the browser mid-project, came back later, opened Databricks by typing `databricks.com` and logging in | Landed in Databricks Free Edition, a completely different workspace with none of my tables. The actual workspace only opens through the Azure Portal, not a direct login. Spent a good few minutes convinced my notebook had vanished into the void. |
| 7️⃣ | Connect Power BI Desktop to the SQL Warehouse | Power BI's sign-in screen rejected both my personal Outlook and Gmail. Wasn't actually required, Power BI Desktop doesn't need a Power BI Service sign-in at all. Closed the popup, used a Personal Access Token instead, moved on. |
| 8️⃣ | Sort the Revenue by Month chart | X-axis was plotting months in whatever order Power BI felt like that day. `yyyy-MM` text format sorts correctly alphabetically, "Sort ascending" on the axis fixed it in one click. |

> None of this was a single clean run. It was a debugging session with a dataset attached. That's the actual job.

---

## 🐛 The Serverless Plot Twist

[#-the-serverless-plot-twist](#-the-serverless-plot-twist)

*This is the part of the README where things stopped being routine.*

**Act 1 — Simple connection, simple code**

Connecting Databricks to ADLS Gen2 looked like a five-minute job. Grab the storage account key, drop it into `spark.conf.set()`, done. Spent a solid few rounds fixing a Python f-string mistake (typed the account name's *value* inside the curly braces instead of the variable name, twice), and even managed to paste a real storage access key straight into the chat by accident. Rotated the key immediately after, lesson learned about pasting secrets anywhere.

**Act 2 — The wall**

Fixed the code, ran the cell, got a brand new error: `Configuration fs.azure.account.key... is not available.` Not a typo this time. Databricks Serverless compute flat-out blocks account-key authentication. No courses had mentioned this, no tutorial flagged it, it was just Databricks quietly enforcing a security boundary I didn't know existed.

**Act 3 — The actual fix, and a break**

The real fix meant learning Unity Catalog properly: an Access Connector with a Managed Identity, an IAM role assignment on the storage account, a storage credential, and finally an external location tying it all together. Four new Azure concepts, back to back, mid-project.

Somewhere in the middle of untangling Managed Identities and IAM role assignments, my brain hit its limit for the day. It was raining heavily in Gurgaon that evening, so I stepped out to the balcony and just watched it for a while. No laptop, no error messages, just rain. Came back with a clear head and finished the setup in one go.

Also, full transparency: getting through this part needed Claude's help. Not because the concepts are exotic, but because none of the courses I'd done actually walk through what happens when Serverless compute blocks your storage connection and how to route around it with Unity Catalog. That's the kind of thing you only learn by hitting the wall first.

**The rule that got added to my personal Book of Errors:**
> *If a "simple five-minute connection" throws a config error you've never seen before, it's not a typo. It's the platform telling you the easy way doesn't exist anymore. Go find the real way.*

---

## 🤖 Bonus: I asked Databricks Genie to build me a dashboard with one sentence

[#-bonus-i-asked-databricks-genie-to-build-me-a-dashboard-with-one-sentence](#-bonus-i-asked-databricks-genie-to-build-me-a-dashboard-with-one-sentence)

Once the Gold tables existed, I pointed Databricks Genie at them and typed exactly this:

```
I've connected the gold layer tables. Generate a retail performance dashboard 
showing our main business KPIs along with monthly trends, product performance, 
and country-level revenue breakdowns.
```

One prompt. It came back with 4 KPI cards, a country revenue bar chart, a top products chart, a monthly revenue trend, and a monthly orders chart, laid out and styled on its own. No drag-and-drop, no chart-type picking, no fighting with axis sorting this time.

![Genie-generated dashboard](images/8-genie-dashboard.png)

Worth noting: the Genie dashboard reports 5.89K customers while the Power BI dashboard reports 26K. Built independently, aggregating slightly differently under the hood. Didn't dig into reconciling the two since that wasn't the point of the exercise, but it's a good reminder to always check what an AI tool is actually counting before quoting its number in a meeting.

---

## 🖼️ Screenshots

[#️-screenshots](#️-screenshots)

**1️⃣ ADLS Gen2 — raw-data and bronze containers**
![ADLS Storage](images/1-adls-storage.png)

**2️⃣ Data Factory pipeline canvas**
![Data Factory Pipeline](images/2-data-factory-pipeline.png)

**3️⃣ Pipeline run — Succeeded**
![Pipeline Success](images/3-pipeline-success.png)

**4️⃣ Databricks notebook — Gold layer query output**
![Databricks Notebook](images/4-databricks-notebook-queries.png)

**5️⃣ Unity Catalog external location**
![External Location](images/5-external-location.png)

**6️⃣ Power BI Dashboard — Page 1**
![Dashboard Page 1](images/6-dashboard-page1.png)

**7️⃣ Power BI Dashboard — Page 2**
![Dashboard Page 2](images/7-dashboard-page2.png)

---

## 📊 By the numbers

[#-by-the-numbers](#-by-the-numbers)

| Metric | Value |
|---|---|
| 💰 Total Revenue | £20.97M |
| 🛒 Total Orders | 40K |
| 👥 Total Customers | 26K |
| 📦 Raw rows ingested | 1,067,371 |
| ✅ Clean rows in Silver | 1,007,914 |
| 🥇 Top country by revenue | United Kingdom (by a huge margin) |
| 🗓️ Data range | Dec 2009 – Dec 2011 |

---

## 🧠 What I learned

[#-what-i-learned](#-what-i-learned)

- Azure's free-tier "simplified create experience" hides settings you'll actually need. Always check for the "standard create experience" link before assuming a feature doesn't exist.
- ADLS Gen2 container names: lowercase only, no exceptions. Capital letters will fail the copy activity, not the container creation.
- Databricks Serverless compute blocks account-key auth. Unity Catalog with an Access Connector and Managed Identity is the actual modern path, and it's genuinely the pattern used in production, not just extra steps for no reason.
- Azure Databricks only opens through the Azure Portal. Logging in directly at databricks.com lands you in an unrelated Free Edition workspace.
- Power BI Desktop doesn't need a Power BI Service sign-in to function locally. A Personal Access Token is enough to connect to a Databricks SQL Warehouse.
- `yyyy-MM` formatted text sorts correctly on a chart axis without needing a separate sort column, "Sort ascending" is all it takes.
- Sometimes the fix for a debugging wall isn't more debugging. It's stepping away, watching the rain for a bit, and coming back with a working brain.

---

## 📁 Files in this repo

[#-files-in-this-repo](#-files-in-this-repo)

| File | What it is |
|---|---|
| 📊 `Online_Retail_Sales_Dashboard.pbix` | Power BI dashboard, 2 pages |
| 🖼️ `images/` | All screenshots from the build (Genie dashboard included as a screenshot) |
| 📋 `README.md` | This file |

---

## 🔗 Connect

[#-connect](#-connect)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ashutosh_Saini-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ashutosh-flow/) [![GitHub](https://img.shields.io/badge/GitHub-InsightsByAsh-181717?style=flat&logo=github&logoColor=white)](https://github.com/InsightsByAsh)

---

*Started this to stop writing "cloud pipeline experience" on a resume without having actually done one. Ended up learning Unity Catalog the hard way, at 8 PM, in the middle of a Gurgaon monsoon. Worth it.* 🌧️
