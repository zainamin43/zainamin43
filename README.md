# Hi, I'm Zain Amin 👋

### Senior Backend Engineer · Laravel · Architecture & Performance · AWS

I design and optimize backend systems that have to hold up in production: a banking CRM, music distribution to Spotify, TikTok and Anghami, telecom carrier billing and SAP integrations. 6+ years of experience, based in Karachi, Pakistan.

---

## 🧠 What I do best

- **Make slow systems fast**: took critical queries from ~10 s to ~1 s using execution plans, targeted indexes and query rewrites (100+ line queries down to 30–40 lines).
- **Protect the live database**: a day-behind (N-1) reporting database and database views, so heavy reports never slow production.
- **Keep requests light**: Redis caching, Laravel queues with Supervisor-managed workers, and queued exports delivered as expiring email links.
- **Connect systems that weren't built to talk**: SAP, DDEX XML distribution, Telenor/Zong carrier billing and payment gateways (HBL, PayPal, Zong, Telenor).
- **Serverless media**: an S3-triggered AWS Lambda (Node.js) that converts every uploaded video to HLS (240p/360p/720p) and generates thumbnails.

## 🏗️ Selected work

> Most of this is client or company code, so the repositories are private. Happy to walk through the architecture in a call.

| Project | What it does | Engineering highlights |
|---|---|---|
| **Banking CRM** | Contact-center CRM for a leading Pakistani bank: customers, accounts, debit/credit cards, complaints, e-forms | Current work · core PHP |
| **Ritude** | Music & naat distribution: upload → moderation → distribution to Spotify, TikTok, Amazon, Deezer, Anghami | DDEX XML · chunked S3 uploads · queues · 22-table data model |
| **Koyal (koyal.pk)** | Music platform APIs and CMS | Carrier billing (daily/weekly/monthly) · Lambda HLS pipeline · S3 · reporting |
| **HR Suite** | HR management system | SAP integration (SAP data → JSON) |
| **Dicoun30** | Event ticketing | Online payment → printed QR cards → band issuance by day and package |
| **InspectoSafe** | Fire-safety inspection and equipment tracking | QR-based scanning · live inspections |
| **MyEdulogic** | School management platform | Multi-role architecture · attendance · chat · activity logs |

## 🛠️ Stack

- **Backend:** PHP · Laravel · Livewire · REST APIs · Redis · Queues
- **Databases:** MySQL · MSSQL · Oracle
- **Cloud & Ops:** AWS (EC2, S3, Lambda) · Apache · Supervisor · Git · GitLab · Docker *(personal projects)*
- **Integrations:** SAP · DDEX XML · carrier billing · payment gateways

## 📈 Currently

- Completed AWS (Solutions Architect, SysOps, Developer Associate) and Google Cloud (Associate Cloud Engineer) training tracks
- Going deeper into system design and AI-assisted development
- Building public demos of the patterns above (chunked S3 uploads, Lambda HLS transcoding)

## 📫 Connect

[LinkedIn](https://linkedin.com/in/zainamin43) · zainamin43@gmail.com
