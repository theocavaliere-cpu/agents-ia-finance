# AI agents for corporate finance

[Français](README.md) · **English**

All the text in this repository is also available in English: this page in full, and an English summary at the bottom of each agent page. The financial modeling workbooks are also available in English, in [`modelisation-financiere/exemples/EN/`](<modelisation-financiere/exemples/EN>), and so are 45 of the 55 screenshots, in [`captures/EN/`](<captures/EN>). The other agents' workbooks can be produced in English on request.

This repository shows what my agents produce. I built them with Claude Code for financial modeling, analysis, FP&A and Salesforce administration. They automate the repetitive parts of the work, which leaves more time for analysis. A human reviews and approves every output.

See also [saas-fpa-models](https://github.com/theocavaliere-cpu/saas-fpa-models): four FP&A models in Excel for a fictitious B2B SaaS company in cybersecurity (3-year ARR, Sales and Customer Success capacity, headcount and opex, KPI pack).

27-page PDF overview: [portfolio showcase](<vitrine/EN/Portfolio showcase - Théo Cavalière.pdf>) · [Français](<vitrine/Vitrine portfolio - Théo Cavalière.pdf>).

## About me

Théo Cavalière: 5 years as an M&A analyst at Oaklins, Certified Salesforce Administrator.

- 5 years as an M&A analyst at Oaklins (Toulouse): 25+ deals for SMEs and mid-caps, sell-side and buy-side. I built 50+ business plans, as well as LBO and valuation models.
- Certified Salesforce Administrator.
- I build specialized agents that automate tasks and make processes much more efficient.

## The agents

| Agent | Input | Output | Folder |
|---|---|---|---|
| **Financial modeling** | Assumptions, or the company's historical accounts | Excel workbooks driven by formulas: business plan (three linked statements), LBO, valuation, monthly budget and reporting, RevOps dashboard, retail buying and inventory | [`modelisation-financiere/`](modelisation-financiere) |
| **FEC diagnostic** | FEC (the French export of all accounting entries) | Financial diagnostic: rebuilt accounts, working capital and payment terms, monthly cash, aged receivables, anomalies to explain, adjusted EBITDA. A summary note comes with it | [`diagnostic-fec/`](diagnostic-fec) |
| **Pipeline review** | Two Salesforce opportunity exports taken one week apart, plus targets | Weekly review: forecast per sales rep, data-entry alerts, pipeline bridge. A meeting note comes with it | [`revue-pipeline/`](revue-pipeline) |
| **Budget vs actual** | Year-to-date FEC and monthly budget by line item | Month and year-to-date variances, split into volume, price and new-cost effects. A management commentary comes with it | [`budget-reel/`](budget-reel) |
| **Landing forecast** | Year-to-date FEC and budget (or business plan) | Year-end forecast rebased on actuals, with low, mid and high scenarios and an export to the business plan | [`atterrissage/`](atterrissage) |
| **13-week cash forecast** | FEC (open invoices, observed payment terms), budget and payment schedule | Rolling weekly forecast, alerts below the threshold, late and doubtful receivables, levers | [`tresorerie-13-semaines/`](tresorerie-13-semaines) |
| **Monthly reporting** | Year-to-date FEC and budget | Management pack: KPIs, P&L, cash and commentary, in Excel and PowerPoint | [`reporting-mensuel/`](reporting-mensuel) |
| **PowerPoint presentation** | Excel workbook of a business plan or an LBO | Slide plan to approve, then a 16:9 deck where every figure is read from the workbook and traced in a source table, with a scenario comparison | [`restitution-powerpoint/`](restitution-powerpoint) |
| **Finance process audit** | FEC (document, entry and validation dates, lettering) | Monthly close speed, booking and validation delays, manual and recurring entries, lettering of customer and supplier accounts, FEC diagnostic anomalies, automation plan ranked by priority. A summary note comes with it | [`audit-processus/`](audit-processus) |
| **CRM data quality** | Salesforce opportunity exports from several subsidiaries and a validated mapping table | Data quality score out of 100 per subsidiary and for the group (completeness, freshness, consistency, accuracy, dynamics), pipeline bridge, action plan and an extract per subsidiary. Tested on a fictitious group: 134/134 points | [`qualite-crm/`](qualite-crm) |
| **Salesforce admin** | Written request and specification | Salesforce configuration built and tested in a sandbox, then released to a test org (each batch approved by a human on the second bench). Tested on fictitious orgs: 16/16 requirements, then 65/66 points | [`administration-salesforce/`](administration-salesforce) |

Every output checks itself: each workbook has a controls tab, and its figures are reconciled with reference models. More agents will be added.

![Business plan: income statement](<captures/EN/03 - Business Plan - Income Statement.png>)

![FEC diagnostic: summary](<captures/EN/22 - Agent FEC Diagnostic - Summary.png>)

![13-week cash forecast: summary](<captures/EN/30 - Agent 13-Week Cash Forecast - Summary.png>)

![Monthly reporting: dashboard](<captures/EN/32 - Agent Monthly Reporting - Dashboard.png>)

All 55 screenshots are in [`captures/`](captures), in French. 45 of them also exist in English, in [`captures/EN/`](<captures/EN>): 01 to 38, 40 to 42 and 52 to 55.

## How it works

- The agents run locally, with Claude Code.
- They start from standard exports: FEC, Salesforce exports, a CSV budget, or historical accounts.
- They produce an Excel workbook driven by formulas, with a user guide and controls, plus a summary note. The reporting agent adds a PowerPoint deck.
- Every output is reconciled with reference figures, then reviewed before it is sent.
- The agents' code is not published. This repository shows what they produce on fictitious data.

## Data

This repository is a **test bench on fictitious data**. Every example uses made-up companies ("Société X", "Store X" for the retail model; Klaro and Equinoxe for the Salesforce agent, tested in test orgs) and contains no confidential data. The inputs of the FP&A agents are in [`exemple-2026/`](exemple-2026): a FEC from January to October 2026, the budget, the headcount and the payment schedule.

On a real case, the data stays on a local machine. It goes into an AI tool only with the written consent of the company concerned.

## License

All rights reserved: see [LICENSE](LICENSE). The repository is public for viewing only. Any reuse requires my written consent.
