# Zero-LLM n8n Workflows & Deterministic B2B Engines (Apify + MCP)

Production-ready, plug-and-play **n8n workflow templates** powered by **deterministic, zero-LLM Python APIs** on Apify (all MCP-compatible). Built for teams using **n8n Cloud**, **n8n Self-Hosted**, **Make**, and **AI Agents** who want reliable B2B data and document automation without LLM number hallucinations, browser-scraping breakages, or local CLI dependencies.

## Live Interactive Demos (Try in 5 Seconds — No Sign-Up)
Test the deterministic parsers directly in your browser before importing any workflow:
- **[Resume/CV Parser & ATS Job Match Scorer Demo](https://huggingface.co/spaces/Sir3x/zero-llm-resume-ats-demo)** (Workflow #09)
- **[PDF Invoice & Bank Statement Accounting Demo](https://huggingface.co/spaces/Sir3x/zero-llm-accounting-demo)** (Workflows #02 & #05)
- **[Contract Redline & Legal Risk Diff Demo](https://huggingface.co/spaces/Sir3x/zero-llm-contract-redline-demo)** (Workflow #08)

## Included Workflows (9 Ready-to-Import JSONs)

| # | Workflow Template | What It Solves | Apify Engine (Pay-Per-Event + MCP) |
|---|---|---|---|
| **01** | [`01-b2b-hiring-intelligence-7-ats.json`](./01-b2b-hiring-intelligence-7-ats.json) | Turn company domains or work emails into **0–100 hiring intent scores**, detected tech stacks (80+ tools), B2B buying signals, and outreach hooks across **7 ATS** (Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Recruitee, Teamtailor) — zero browser scraping / zero WAF blocks. | [B2B Hiring Intelligence (7 ATS)](https://apify.com/s.poplujniy/b2b-hiring-intelligence-multi-ats) |
| **02** | [`02-pdf-invoice-parser-accounting.json`](./02-pdf-invoice-parser-accounting.json) | Watch **Gmail** for incoming PDF invoices/receipts → deterministic extraction (vendor, VAT/Tax ID, dates, US/EU currencies, line items, IBAN) + **automated math reconciliation** (`subtotal + tax == total`) → **Google Sheets** & **Slack**. | [Universal PDF Invoice & Receipt Parser](https://apify.com/s.poplujniy/universal-pdf-invoice-json-parser) · [Live Demo](https://huggingface.co/spaces/Sir3x/zero-llm-accounting-demo) |
| **03** | [`03-sec-edgar-10k-10q-rag-extractor.json`](./03-sec-edgar-10k-10q-rag-extractor.json) | Fetch official **SEC EDGAR** 10-K / 10-Q / 8-K filings by ticker → normalized **XBRL financials** (Revenue, YoY Growth %, Net Income, EPS, Cash, Debt) + clean **Item 1, Item 1A, Item 7** text ready for RAG / AI agents. | [SEC EDGAR Filings & XBRL Extractor](https://apify.com/s.poplujniy/sec-edgar-filings-ai-json-extractor) |
| **04** | [`04-docx-pptx-template-filler-to-pdf.json`](./04-docx-pptx-template-filler-to-pdf.json) | **n8n Form** → fill Word (`.docx`, full Jinja2 table loops) or PowerPoint (`.pptx`) templates with JSON + render pixel-accurate **PDF** via headless LibreOffice → archive in **Google Drive**, email via **Gmail**, notify **Slack**. | [DOCX & PPTX Template Filler → PDF](https://apify.com/s.poplujniy/docx-pptx-template-filler-pdf) |
| **05** | [`05-bank-statement-pdf-csv-accounting.json`](./05-bank-statement-pdf-csv-accounting.json) | Parse PDF & CSV bank statements (US/EU formats) into categorized B2B transactions + **automated balance check** (`opening + credits - debits == closing`) + QuickBooks/Xero-ready CSV export. | [Bank Statement PDF & CSV Parser](https://apify.com/s.poplujniy/bank-statement-pdf-json-parser) · [Live Demo](https://huggingface.co/spaces/Sir3x/zero-llm-accounting-demo) |
| **06** | [`06-universal-pdf-toolkit-unlock-watermark.json`](./06-universal-pdf-toolkit-unlock-watermark.json) | Watch **Gmail** for PDFs → **unlock password-protected PDFs**, merge, split, compress, watermark, rotate, inspect, or extract/fill AcroForm fields in **n8n Cloud** → **Google Drive** & **Slack**. | [Universal PDF Toolkit API](https://apify.com/s.poplujniy/universal-pdf-toolkit-api) |
| **07** | [`07-crm-lead-cleaner-fuzzy-deduplicator.json`](./07-crm-lead-cleaner-fuzzy-deduplicator.json) | Clean messy CRM/outbound lead lists: normalize names, domains, and **E.164 phones**, flag disposable/role emails, **fuzzy-deduplicate** companies (`Stripe, Inc.` == `Stripe LLC`), and export clean CSV + `merge_map`. | [CRM & Lead List Cleaner + Fuzzy Deduplicator](https://apify.com/s.poplujniy/crm-lead-cleaner-fuzzy-deduplicator) |
| **08** | [`08-contract-redline-diff-legal-qa.json`](./08-contract-redline-diff-legal-qa.json) | Compare `.docx` or `.pdf` contract versions (v1 vs v2) → structured clause diffs, **10 high-risk legal clause flags** (Indemnity, Liability Cap, Auto-Renewal, Termination), and a visual HTML redline report routed to Slack. | [Contract & Document Redline Diff Engine](https://apify.com/s.poplujniy/contract-redline-diff-engine) · [Live Demo](https://huggingface.co/spaces/Sir3x/zero-llm-contract-redline-demo) |
| **09** | [`09-resume-cv-parser-ats-scorer.json`](./09-resume-cv-parser-ats-scorer.json) | Watch **Gmail** for PDF/DOCX resumes → extract candidate profile, years of experience, and 120+ skills + compute a **0–100 ATS Job Match Score** → alert recruiters in Slack on strong matches. | [Resume & CV Parser + ATS Scorer](https://apify.com/s.poplujniy/resume-cv-parser-ats-scorer) · [Live Demo](https://huggingface.co/spaces/Sir3x/zero-llm-resume-ats-demo) |

---

## Quick Start (2 Minutes)
1. **Import any workflow:** Download any `.json` workflow file from this repository and import it into n8n (`Workflows → Import from File` or copy/paste directly onto the canvas).
2. **Add your Apify token:** Create a free [Apify account](https://apify.com) and set the `APIFY_TOKEN` environment variable in n8n (or paste your token in the HTTP Request node's `token` query parameter).
3. **Run immediately:** Every workflow includes sample inputs or a built-in demo file so you can click **Execute Workflow** and verify real output in seconds.

## Use with AI Agents (MCP)
All 9 engines are published on Apify Store with native **Model Context Protocol (MCP)** support — you can connect them directly to **Claude Desktop**, **Cursor**, **Windsurf**, or **n8n AI Agent** nodes via the [Apify MCP Server](https://apify.com/s.poplujniy).

## Pricing Philosophy
Every engine uses transparent **Pay-Per-Event** pricing ($0.01–$0.025 per processed document/company) with **zero charge on errors or misses**.

## Self-Hosted Docker Suites (Zero-LLM Commercial Kits)
Prefer to run these engines **100% locally on your own VPS / Docker** with a drag-and-drop Web UI, Swagger REST API, and zero per-call cloud costs?
- **[Zero-LLM Accounting & Document Parser Suite ($49)](https://payhip.com/b/lrCq0)** — PDF Invoices, Receipts & Bank Statements (PDF/CSV) → JSON + QuickBooks/Xero CSV ([also on itch.io](https://spoplujniy.itch.io/zero-llm-self-hosted-accounting-document-parser-suite))
- **[Zero-LLM Contract Redline & Legal Risk Diff Engine ($49)](https://payhip.com/ZeroLLMDigitalStudio)** — DOCX/PDF/TXT v1 vs v2 diff + 10 automated legal risk flags + visual HTML redline reports
- **[Zero-LLM Resume/CV Parser & ATS Job Match Scorer ($39)](https://payhip.com/ZeroLLMDigitalStudio)** — PDF/DOCX resume parser + 120+ skills + 0–100 Job Match Scorer

## Need Custom Automation or Setup?
Need a custom n8n workflow, deterministic PDF/invoice/bank-statement parser, or Apify/CRM data pipeline tailored to your stack? Hire me directly on Fiverr:

- **Custom n8n Workflows, API Integrations & Python Pipelines:** [Order on Fiverr](https://www.fiverr.com/spoplujniy/build-custom-n8n-workflow-automations-api-integrations-and-python-pipelines)
- **Python PDF, Invoice & Bank Statement Parsers (JSON / Excel / QuickBooks):** [Order on Fiverr](https://www.fiverr.com/spoplujniy/build-python-pdf-invoice-bank-statement-and-document-parser-to-json-or-excel)
- **Web Scraping, Apify Actors & CRM Lead Cleaning Pipelines:** [Order on Fiverr](https://www.fiverr.com/spoplujniy/build-python-web-scraping-apify-actors-and-crm-lead-cleaning-pipelines)

## License
MIT — free to copy, modify, and use in commercial client automations.
