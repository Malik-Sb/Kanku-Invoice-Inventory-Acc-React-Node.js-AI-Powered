# Kanku-Invoice-Inventory-Acc-React-Node.js-AI-Powered
Complete, self-hosted invoicing, inventory, double-entry accounting and payroll platform Tech Stack: React 19 + Node.js + TypeScript stack, deployed with a single Docker command. No monthly SaaS fees. No per-seat tax. No vendor holding your customers’ financial data hostage.
Runs entire back-office: sales documents, purchases, inventory, payroll, payments, banking, period-end close and audit-ready financial statements 
Live Demo: https://kanakku.dreamsmarketplace.com/admin/login
Username: admin@demo.kanakku.local  ·  Password: Demo123$
•	Simplified banking & reconciliation (v2.9) — expand any bank transaction, pick or correct how it should be posted, and save. Re-explaining a transaction automatically voids the old ledger posting and books the new one in a single atomic transaction, so your books never drift. Rows created from a source document show a read-only link back to that invoice, bill or expense.
•	Line-item custom fields (v2.8) — add your own columns (HSN Code, Batch Number, Serial Number, MPN, Expiry…) to the item table of invoices, purchases, POs, quotations, credit/debit notes and delivery challans. Values print on the document and auto-fill from the matching product field, so HSN or batch data is entered once and flows everywhere.
•	Unified Items & one-dropdown Taxes (v2.7) — the Product/Service split is gone; an item is one lean form with a single “Track inventory” switch. Tax Rates and Tax Groups merged into one Taxes page, and each document line now has a single Tax dropdown.
•	Automatic India GST splits (v2.7) — select one “GST 18%” and the engine derives CGST 9% + SGST 9% intra-state (UTGST for union territories) or IGST 18% inter-state, based on the customer’s state. GSTR-style component reporting keeps working.
•	Customer account credit (v2.5) — grant a customer a running credit balance, properly posted to the ledger as a liability (not a cosmetic discount), then redeem it as a payment method on any future invoice. Voids and deletions restore the balance automatically.
•	Staff Activity report + public quotation links (v2.5) — see invoices created, updated, deleted and total value per staff member; share quotations through a token-gated public link, exactly like invoices.
•	Pharmacy A5 landscape invoice template (v2.6) — a dense 210×148 mm print layout alongside the existing formats, plus tappable UPI payment QR codes on print and view templates.
•	Modern, maintainable stack — React 19 (Vite + Tailwind), Node.js 20 + TypeScript API, PostgreSQL 16 with Prisma ORM. Clean code, no legacy baggage.
•	Real double-entry accounting — every document posts to a true ledger. P&L, Balance Sheet and Trial Balance are generated automatically, not bolted on.
•	6 country accounting packs in one codebase — India (GST), UK, EU, US, Australia and New Zealand, each with a pre-built chart of accounts and tax handling, plus an opening-balance cutover wizard.
•	Payroll built in — pay runs, payroll profiles, time tracking, timesheet approvals and leave, all posting to the same ledger. No second system to reconcile.
•	AI-powered document processing — upload a receipt, bill or invoice and let AI extract (OCR) line items, amounts, tax and vendor automatically, then surface smart insights from your financial data.
•	Audit-ready by design — period-end close and lock, a full audit log of every change, and e-invoice support.
•	One-command Docker deploy — go from download to a running instance in minutes on your own VPS.
•	Self-hosted & white-label ready — own the source
Stack	Legacy PHP, jQuery	React 19, Node.js 20, TypeScript, PostgreSQL 16
Accounting	Invoice list + totals	True double-entry ledger engine
Statements	Sales summaries	P&L, Balance Sheet, Trial Balance, AR/AP aging
Tax	One flat tax field	6 country packs, auto GST/VAT handling, filing reports
Inventory	Quantity counter	FIFO / LIFO / Weighted-Average valuation, GRN, movement history
Payroll	Not included	Pay runs, timesheets, leave — posted to the ledger
Deployment	Manual FTP + cPanel	One Docker command

Built for real businesses
Perfect for small businesses, startups, retailers, wholesalers, pharmacies, service providers, accounting firms and agencies who want professional invoicing and accounting without the recurring SaaS bill — and developers who want a solid, modern foundation to customize or white-label.

Core capabilities
Sales & invoicing
•	Professional invoices with live status (Paid, Sent, Partially Paid, Draft)
•	Quotations with one-click convert to invoice, plus public token-gated quotation links
•	Proforma invoices, credit notes & debit notes
•	Delivery challans for fulfillment tracking
•	Recurring invoices on a cron schedule
•	Customisable, branded invoice templates — including a Pharmacy A5 landscape layout and thermal receipts
•	Public payment links — your customers pay without logging in
•	PDF export, email sharing, WhatsApp send & automated reminders
•	eSignature & digital signature support
•	Discounts, per-document multi-currency and tappable UPI payment QR codes




Inventory & purchasing
•	Unified Items catalog with categories & brands — one lean form, one “Track inventory” switch
•	Real-time stock tracking & movement history
•	Low-stock alerts so you never run dry
•	Inventory adjustments
•	Purchase orders, bills & Goods Received Notes (GRN)
•	Supplier management through a unified Contacts module
•	FIFO, LIFO and Weighted-Average Cost valuation
Double-entry finance & reporting
•	Real ledger engine behind every transaction, with a full chart of accounts and manual journal entries
•	Profit & Loss, Balance Sheet, Trial Balance
•	AR / AP aging derived from the ledger
•	Budgets, cost centers, projects & dimensional P&L
•	Fixed-asset register with depreciation
•	Bank reconciliation & transaction matching
•	Period-end close & lock, plus a complete audit log of every change
•	Customer account credit posted as a real ledger liability
•	Staff Activity, collections, budget-variance and cash-flow forecast reports
•	12+ reports out of the box, with date-range filters and one-click PDF export
•	GST / VAT / tax configuration, e-invoices and filing reports (GSTR-1 / GSTR-3B)
Payroll & HR
•	Pay runs and payroll profiles, posted straight to the ledger
•	Time tracking and timesheet approvals
•	Leave management
Payments & banking
•	Razorpay & Stripe with your own keys and verified webhooks
•	Offline / manual payment recording
•	Bank transactions, always-editable explain & reconciliation
•	Petty cash management
•	Per-document multi-currency for international customers and suppliers




AI features
•	Receipt & bill data extraction — AI auto-fills line items, amounts and tax
•	Document / invoice OCR into structured data
•	Smart insights and summaries from your financial data
Integrations & extensibility
•	Xero & QuickBooks sync
•	Custom fields & forms — at document level and per line item, so you can add HSN, batch or serial columns without touching core code
•	Role-based access control & user management, with a configurable default landing page per role
•	Approval workflows for invoices, expenses, purchases and transactions
Tech stack
•	Frontend: React 19 · Vite · Tailwind CSS
•	Backend: Node.js 20 · TypeScript
•	Database: PostgreSQL 16 · Prisma ORM
•	Deployment: Docker (one-command)
•	6 months support
•	Documentation & setup 
A VPS or server that can run Docker. Deployment is a single command — full setup 
Which countries’ taxes are supported?
India (GST), UK, EU, US, Australia and New Zealand out of the box, with an opening-balance cutover wizard to migrate cleanly.
Is it really double-entry, or just reports?
Really double-entry. Every invoice, bill, payment, payroll run and bank line posts journal entries to a chart of accounts — the Trial Balance, P&L and Balance Sheet are derived from those postings, so they always tie out.
