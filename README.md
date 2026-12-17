# Awesome-OCR-Bill-Capture-AP-Automation

# Top OCR Bill Capture & AP Automation Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Invoice Extraction, Three-Way Matching & Self-Hosted AP Workflows*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **OCR Bill Capture & AP Automation**. These tools turn vendor invoices, bills, and receipts into structured data—vendor, invoice number, date, line items, tax—then route them through matching, coding, and approval workflows so finance teams pay the right amount to the right vendor without manual keying.

**Examples** include Xero Smart Document Capture, Dext, Hubdoc, AutoEntry, Veryfi, Nanonets, Bill.com, Stampli, Rossum, Tipalti, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine and growing open-source presence**, concentrated in **extraction libraries and reference AP agents** rather than turnkey platforms. **universal-doc-reader** provides offline, layout-agnostic extraction of metadata and line items from bills and invoices with a <30 MB footprint . **docket-idp** extracts invoices, receipts, and contracts into validated JSON with field-level source citations and EU e-invoice export . **Akaunting** and **BigCapital** are self-hosted accounting platforms with bill management and AP workflows . The gap versus SaaS is **managed matching, approval routing, and ERP sync**—Tipalti's AI agents handle PO matching, approval routing, and ERP sync resolution , while open-source tools require you to assemble extraction, validation, and workflow orchestration.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Xero Smart Document Capture](https://blog.xero.com/)**  
  **Automated capture and extraction** from receipts and bills uploaded, emailed, or photographed—creates transactions automatically, matches documents to existing transactions, and **learns your patterns over time** . **2026 additions**: automatic tax extraction from uploaded documents, credit note support through to transaction creation, auto-matching toggle, user permissions for upload/view-only access, and attachment deletion alerts . **Coming**: bills created directly into awaiting approval or awaiting payment state, bank statement extraction, notes and item codes . **Best for**: Xero users wanting native capture without a third-party tool.

- **[Dext](https://dext.com/)**  
  **Practice capture platform** for bookkeepers—receipts, bills, and statements into the ledger . **Pricing**: quote-based per client with **10-client minimum**; add-ons at **$7.50/client/month**; annual toggle 13% off; 14-day trial . **Strengths**: receipts, bills, and statements all covered; automated publishing to accounting software . **Limitations**: base price quote-based, credit quantities unpublished . **Best for**: bookkeeping practices with a client list clearing the minimum.

- **[Hubdoc (Xero)](https://hubdoc.com/)**  
  **Xero and QuickBooks Online bookkeeping capture**—creates transactions with the source document attached . **Pricing**: **$12/month standalone after 30-day trial**; unlimited usage and multiple collaborators; no document, user, or client limits listed . **Mobile app**: snap photos, extract supplier name, amount, invoice number, due date; syncs to Xero, QuickBooks Online, and BILL for payment processing . **Limitations**: narrow—not built for enterprise AP; single-account product . **Best for**: businesses whose books are in Xero or QuickBooks Online wanting one published monthly cost.

- **[AutoEntry (Sage)](https://www.autoentry.com/)**  
  **Automated data entry** for accountants—captures bills, invoices, expenses, receipts, bank and credit card statements from scanned/photographed images . **Integration**: QuickBooks, Xero, Sage, Reckon, KashFlow, and more . **Key features**: **duplicate document detection**; checks that figures add up on invoices; **learns how you process invoices**—remembers split coding (e.g., mobile bill to "Telephone" and "Insurance") . **Pricing**: credits-based, no long-term contracts, unused credits roll over . **Best for**: practices wanting duplicate detection and learning-based coding with flexible credit pricing.

- **[Veryfi](https://www.veryfi.com/)**  
  **Document intelligence and OCR API platform** extracting structured JSON from any document at enterprise scale . **Authentication**: CLIENT_ID, Username, API_KEY, CLIENT_SECRET with HMAC-SHA256 request signing (signatures valid 30 minutes) . **SDKs**: Python, Node.js, Java, PHP, Ruby, Go, .NET/C# . **Document types**: receipts, invoices, purchase orders, bank statements . **Security**: SOC 2 Type 2 certified; encrypted in transit and at rest . **Best for**: developers embedding receipt and invoice capture via API.

- **[Nanonets](https://nanonets.com/)**  
  **AI-agent AP automation**—reads vendor invoices in any format, performs **2-way and 3-way PO matching**, applies GL coding rules, routes exceptions, and syncs with ERPs . **Claimed accuracy**: 99%+ on vendor invoices, receipts, POs, and bank statements without templates . **Integrations**: SAP S/4HANA, Oracle ERP Cloud, Microsoft Dynamics 365, NetSuite, QuickBooks Online, Xero, Sage Intacct . **Customer results**: 90% time savings, 10x faster invoice processing, 80% cost saving . **Best for**: teams wanting AI-agent AP automation with pre-built ERP integrations.

- **[Bill.com](https://www.bill.com/)**  
  **Connected AP workflow**—invoices captured in one place, tied to the right business, routed to the appropriate approver, tracked through payment . **Multi-entity operations** supported . **AI capture**: helps capture invoice details to reduce data entry . **Customer result**: one firm got **about half the time back** from bill pay because it is not typing almost anything in . **Best for**: businesses with steady invoice volume wanting connected capture-to-payment workflows.

- **[Stampli](https://www.stampli.com/)**  
  **AI-driven AP and procure-to-pay automation**—invoice capture, coding, approvals, vendor management, payments, corporate cards, aligned to the company's ERP as the system of record . **Expense Management**: brings company card spend and employee reimbursements into the same review, approval, and AP Review flow . **Coding separation**: employees choose categories they recognize (Travel, Lodging); finance manages GL accounts, ERP items, departments, subsidiaries behind the scenes . **Routing**: based on card vs. reimbursement, amount, department, org hierarchy, configured fields . **Best for**: teams wanting AP and expense management unified in one workflow.

- **[Rossum](https://rossum.ai/)**  
  **AI-powered document processing** specialized in transactional documents—invoices, purchase orders, contracts—with cognitive data capture, validation workflows, and integration extensions . **Eurofins case study**: **130K+ invoices processed monthly**, **30%+ productivity increase** across 21 countries . **Results**: **38.2% automation rate** with **50-second average processing time**; duplicate detection before invoices reach Coupa; automated validations against business rules, supplier and entity master data; 14 languages in Latin script with six non-Latin languages planned . **Best for**: enterprises with high-volume, multi-country invoice processing.

- **[Tipalti](https://tipalti.com/)**  
  **AI-powered AP automation** with **agentic AI** at every step . **Supplier Onboarding**: self-service Supplier Hub; Tax Scan Agent extracts W-9 data; bank detail validation . **Invoice Capture & Coding**: header and line-item extraction including foreign currency and VAT; Invoice Coding Agent assigns GL accounts based on similar bills; Peppol e-invoice acceptance in supported European markets . **PO Matching**: two- and three-way matching; reads line descriptions in context so wording differences don't block matches; tolerance thresholds . **Approval routing**: Bill Approvers Agent uses AI and predefined workflows; approvers can review and approve from email . **Payments**: 200+ countries, 120 currencies, 50+ payment methods . **ERP sync**: ERP Sync Resolution Agent diagnoses failures and guides fixes . **Pricing**: starting at **$99/month** with unlimited users; transaction pricing per invoice and payments . **Best for**: global businesses wanting end-to-end AP automation with supplier onboarding and worldwide payments.

## Open-Source GitHub Projects

- **[universal-doc-reader](https://pypi.org/project/universal-doc-reader/)**  
  **Offline, lightweight (<30 MB footprint), layout-agnostic document processing** library and CLI (MIT) . **Zero cloud models, zero data transmission**: RapidOCR ONNX Runtime CPU models (~12.3 MB) . **Universal layout engine**: dynamic table detection via whitespace gutters and vertical projection; dense glued token slicing (e.g., HSN + batch numbers); two-tier header decomposition (compound/stacked headers); signature-line fallback for obscured headers . **API**: `udr.read()` auto-routes invoice vs. receipt; `read_invoice()` and `read_receipt()` shortcuts; `DocumentPipeline` for batch processing . **CLI**: `doc-reader /path/to/invoice.jpg` prints structured JSON . **Best for**: developers wanting offline, private, lightweight extraction of bill metadata and line items with no cloud dependency.

- **[docket-idp](https://pypi.org/project/docket-idp/)**  
  **Python library for invoice, receipt, and contract OCR extraction with LLMs** (Apache-2.0) . **Extraction pipeline**: text from cheapest source (PDF text layer → OCR → vision model); classification (keyword rules → TF-IDF → LLM); extraction into Pydantic schema with **verbatim source citations** for every value; validation (arithmetic to the cent, dates, IBAN, VAT, tax-ID check digits) . **Export**: EU e-invoices checked against official rules (`xrechnung-ubl`); refuses invalid or unreviewed results . **Statuses**: `succeeded`, `needs_review`, `failed` . **Batch**: `process_batch()` keeps input order, one failure never stops the rest, checkpointed reruns . **Critical limitation**: on a 198-scan real-world corpus, **35% of "succeeded, no review" documents had at least one wrong field**, mostly degraded thermal receipts . **Best for**: developers wanting LLM-assisted extraction with source citations and validation—accepting the documented accuracy caveat.

- **[Akaunting](https://github.com/akaunting/akaunting)**  
  **Modular business ERP and self-hosted accounting software** (PHP) . **Double-entry bookkeeping** with general ledger and chart of accounts; **module-based architecture** with marketplace for third-party apps . **AP capability**: implements recording of business bills and receipts from vendors to monitor company spending . **Multi-tenant data isolation** and role-based access control . **Best for**: small businesses wanting self-hosted accounting with bill management.

- **[BigCapital](https://github.com/bigcapitalhq/bigcapital)**  
  **Cloud accounting management system** (TypeScript) tracking assets, liabilities, and equity through a digital ledger . **Multi-tenant** with multi-branch tracking and regional currency settings . **Bank feed management**: secure token exchanges and webhook processing for automated transaction synchronization and rule-based categorization . **AP workflow**: manages end-to-end accounts payable from recording vendor bills to processing payments . **Best for**: developers wanting a self-hosted accounting foundation with AP workflow and bank feed integration.

### Additional Strong Open-Source Options

- **Open-source AP agent repositories (GitHub)** — Multiple public repositories implement invoice-to-pay agents with OCR/VLM extraction, three-way matching, approvals, fraud checks, ERP mock posting, evals, and audit logs . These are **reference architectures**, not production platforms—evaluate maturity and documentation before adopting.
- **Deterministic invoice extraction (GitHub)** — Project using native PDF text layers rather than OCR—no OCR noise, no brittle rules, no vendor lock-in . **Best for**: teams with digital PDFs wanting deterministic extraction without ML.

**Frameworks for building custom systems**: For **offline, lightweight bill metadata and line-item extraction**, **universal-doc-reader** provides a <30 MB footprint with layout-agnostic parsing and batch processing . For **LLM-assisted extraction with source citations and EU e-invoice export**, **docket-idp** validates arithmetic and dates while flagging uncertain fields for review—accepting the documented 35% silent-wrong-answer rate on degraded thermal receipts . For **self-hosted accounting with bill management**, **Akaunting** or **BigCapital** provide the ledger and AP foundation . For **reference AP agent architectures** with three-way matching and approval workflows, the GitHub topic search surfaces multiple Python implementations . **No open-source project matches Tipalti's agentic AI** (Invoice Capture Agent, Invoice Coding Agent, PO Matching Agent, Bill Approvers Agent, ERP Sync Resolution Agent) or **Rossum's 38.2% automation rate at 50-second average processing time** across 21 countries .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Extraction libraries vs. AP platforms are distinct**: universal-doc-reader and docket-idp **extract** structured data from bills and invoices . Akaunting and BigCapital **record and manage** bills within accounting ledgers . Nanonets, Tipalti, Rossum, and Bill.com **orchestrate** matching, approval routing, and ERP sync . These solve different problems and are often combined.
- **docket-idp has a documented silent-wrong-answer rate**: On a 198-scan real-world corpus, **35% of "succeeded, no review" documents had at least one wrong field**, mostly degraded thermal receipts . Do not assume extraction accuracy without review—the `needs_review` status exists for a reason.
- **universal-doc-reader is offline by design**: It uses RapidOCR ONNX models (~12.3 MB) with zero network traffic . This is a privacy advantage but means no LLM-assisted extraction—only layout-based parsing.
- **Open-source AP agent repositories are reference architectures**: GitHub topic search surfaces multiple Python implementations with OCR/VLM extraction, three-way matching, and approval workflows . These are **not production-hardened platforms**—evaluate documentation, test coverage, and maintenance activity before adopting.
- **SaaS pricing models vary significantly**: Hubdoc is **$12/month standalone** ; Dext is quote-based with a 10-client minimum ; Tipalti starts at **$99/month** with unlimited users but charges per transaction ; Nanonets and Rossum are quote-based enterprise contracts . Model total cost against your invoice volume and entity count.

---

**Made for AP managers, bookkeepers, and developers evaluating OCR bill capture and accounts payable automation infrastructure.**  
Let's be honest about the gap between open-source extraction libraries and commercial AP orchestration platforms.
