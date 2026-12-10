# CX Command Centre — Customer Support Analytics Dashboard

> **Case study.** This repository describes a tool I designed and built for the social-media customer support team at a B2B SaaS billing company, where I work as a Subject Matter Expert.
> The tool works on real customer conversations, so **this repository contains no source code, no company data and no customer data**. It explains what the dashboard does, how each metric is defined, and how it is built.

---

## The problem

Our support team works across seven channels: email, Google Play, App Store, Instagram, Facebook, X and Google Business Profile. The ticketing tool could export every ticket to Excel, but the export didn't answer the questions team leads actually ask:

- Are we replying within our **1-hour first-response target**, counted only during **support hours**?
- Which **channels** and **topics** are driving negative sentiment this month compared with last month?
- What are customers **actually complaining about**, in their own words (English, Hinglish and Hindi)?
- Can I **trust** a number in a leadership review? Which tickets is it based on, and which were left out?

Answering them meant building manual spreadsheet reports, and the definitions could differ from person to person.

## What I built

**CX Command Centre** is a dashboard packaged as a **Chrome extension**. A team lead uploads the ticketing-tool export (.xlsx or .csv). The dashboard rebuilds every metric from that file inside the browser, so **no customer data ever leaves the laptop** and no internet connection is needed.

### 1. Overview
- Tickets are split into **Actionable** (real customer issues) and **Non-Actionable** (marketing, internal, payment-gateway and test emails). The exclusion list can be edited.
- Two headline KPIs, each compared with the previous period:
  - **Average First Response Time**, counted in working hours (10 AM to 7 PM IST) against a 1-hour target.
  - **Average Ticket Closure Time.**
- A channel mix chart, plus a daily or weekly ticket trend coloured by agent-tagged sentiment.
- A **topics table**, a **channel table** (breach rates and star ratings), a **per-agent service-level table** (deliberately labelled "not a ranking") and **data-quality counts**.
- Each channel can be opened as its own dashboard.

### 2. What customers are saying
- **Negative, actionable** tickets are grouped into the top complaint themes: pricing, money deducted or refunds, app not working, missing features, and others.
- Grouping uses a **rule-based classifier** with keyword stems in **English, Hinglish and Hindi**. The message text and the agent's label are scored separately, and specific concerns win over general dislike.
- Each theme shows a short example quote, with links, emails, tax IDs and phone numbers **automatically redacted**.

### 3. Explainable numbers
- **Every number is clickable**: it opens the exact tickets behind it.
- Each metric has a **"How?"** panel showing what was counted and what was left out (for example, tickets closed without a reply).
- A **Definitions** page documents every formula, so a number in a review can always be checked.

### 4. Tickets
- A searchable, filterable ticket list.
- A ticket page shows response times, agent labels, the ticket's **history across exports**, and the original spreadsheet row.
- Personal data is **masked according to the viewer's role**.

### 5. Imports and data quality
- Columns are mapped automatically, and every row is checked: new, updated, time-only change, unchanged, older, or rejected.
- Rows that need review are flagged.
- A file that was already imported is blocked, using a **SHA-256 fingerprint** of the file.

### 6. Google Play reviews
- Imports Play Console review reports.
- Ratings are split into **negative (1 to 3 stars)** and **positive (4 to 5 stars)**, and into **written reviews** and **star-only ratings**.
- Shows negative ratings **by app version** and the share of negative reviews that got a developer reply.
- **Call-back notes:** when the team calls an unhappy reviewer, they log notes and get an **AI summary** of the call (outcome, customer mood, whether the review will be updated). The summary comes from a model running **on the same computer**, and a guard check flags any number the AI added that wasn't in the notes.

## Metric definitions (highlights)

| Metric | Definition |
|---|---|
| Actionable ticket | A ticket is non-actionable only if **all** of its agent labels are in the excluded list. Every other ticket, including unlabelled ones, is actionable. |
| First Response Time (FRT) | Working seconds between creation and first reply, counting only **10:00 to 19:00 IST**. A ticket created after hours starts its clock at 10 AM. Averaged over actionable tickets that got a reply. |
| FRT breach rate | Actionable tickets with FRT over 1 working hour ÷ actionable tickets that got a reply. Exactly 1 hour counts as met. |
| Closure time | Last action time minus creation time (calendar time), for closed actionable tickets. |
| Closed without reply | Tickets closed directly ÷ closed tickets. |
| Reopen rate | Closed tickets reopened at least once ÷ closed tickets. |
| Sentiment share | Agent-tagged Negative, Neutral or Positive ÷ tickets with a tag. This is never mixed with star ratings. |
| Period comparison | Shown only when the previous period has 10 or more tickets and is fully covered by the data. Rates are compared in percentage points, counts in %, and times as a difference. |

## How it's built

```mermaid
flowchart LR
  A["Ticketing tool export<br/>.xlsx / .csv"] --> B["Import & validation<br/>column mapping, row checks,<br/>SHA-256 duplicate blocking"]
  B --> C[("PostgreSQL in the browser<br/>PGlite / WebAssembly")]
  C --> D["SQL metrics layer<br/>working-hours function, breach,<br/>percentiles, period compare"]
  D --> E["React dashboard<br/>ECharts, drill-downs,<br/>How? panels"]
  F["Play Console<br/>review reports"] --> B
  C --> G["IndexedDB<br/>local persistence"]
```

- **Frontend:** React, Tailwind CSS (light and dark themes), Apache ECharts
- **Data:** PostgreSQL compiled to WebAssembly (**PGlite**) running inside the browser, with **Drizzle ORM** and hand-written SQL:
  - versioned migrations
  - a custom `working_seconds()` function for SLA hours
  - JSONB, `DISTINCT ON` views, `percentile_cont`, and `FILTER` aggregates
- **Files:** ExcelJS (XLSX) and PapaParse (CSV), a Web Crypto SHA-256 fingerprint for each file, and gzip compression
- **Packaging:** Vite build, delivered as a Chrome extension (Manifest V3) with offline storage in IndexedDB
- **Privacy:** everything stays on the laptop, with role-based masking of personal data and an audit log
- **Languages:** text normalisation (NFKC) and Unicode-aware matching for English, Hinglish and Hindi

## Why it matters

- **One definition per metric:** team leads, management and agents read the same numbers, defined in one place.
- **Refresh in one step:** upload a new export and every number is recalculated. No manual pivot tables.
- **Auditable KPIs:** any figure can be traced to individual tickets, so reviews can focus on root causes.
- **Voice of the customer:** top complaint themes per channel, to feed SOP updates and product feedback.
- **Privacy by design:** customer data never leaves the laptop.

## Roadmap

These items are planned but **not yet built**:
- AI-assisted concern grouping
- Resolution verification
- Customer-recovery tracking

---

*Built by Kratika Kukreja · [LinkedIn](https://www.linkedin.com/in/kratikakukreja-5935b714a)*
