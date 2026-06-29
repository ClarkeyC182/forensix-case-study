# Forensix — AI receipt extraction, analytics & dual-country tax, built solo

> A live, production SaaS that turns a photo of a messy receipt into clean, queryable, tax-ready data — and lets you *talk to an AI about your own spending*. Built end-to-end by one person, for two tax systems at once (UK + Spain).

🔗 **Live:** [forensix.app](https://www.forensix.app) · 🧠 **Stack:** Next.js / React / TypeScript · Python tax engine · LLM APIs (Gemini + Anthropic) · Supabase/PostgreSQL · Stripe

---

## The problem

British self-employed people living in Spain are taxed by **both** HMRC and the Spanish Agencia Tributaria. Receipts come in two currencies, need the correct historical exchange rate, often miss the Spanish tax ID (NIF), and an expense deductible in one country isn't in the other. Hours of error-prone manual work every quarter — and no existing tool handles both countries.

## What it does

- 📸 **Snap-to-data.** Photograph any receipt → **item-level** extraction (vendor, every line item, IVA/VAT, currency, NIF, date) as structured JSON, not free text.
- 📚 **Batch processing.** Up to **15 receipts in one go**, not one at a time.
- 🤖 **Talk to your money.** A conversational AI advisor you can *ask about your own spending* — grounded in your real transaction data, with a guard layer that stops it inventing figures.
- 📊 **Spending analytics.** Spend heatmaps, category breakdowns, automatic **subscription/recurring-payment detection**, and irregular-spend flags.
- 🏦 **Bank reconciliation.** Import a bank statement (CSV) and it **reconciles rows against your existing entries** (date + amount) so the same purchase isn't double-counted.
- 🌍 **Dual-country tax.** UK and Spain side by side — 15 regional Spanish IRPF scales, autónomo social-security brackets.
- 💱 **Multi-currency.** GBP/EUR at the correct **daily ECB rate** for each receipt's date.
- 📄 **Exports.** Big-Four-quality PDF reports and a "Gestor Pack" (CSV + original images) an accountant can file straight from.
- 🇬🇧🇪🇸 **Fully bilingual** (English / peninsular Spanish).

## The engineering worth talking about

It's a finance product, so a hallucinated number isn't a bug — it's a liability. Most of the interesting work is making LLM output **trustworthy**, not just making it work.

**1. Structured extraction from unpredictable documents.** LLM pipeline (Gemini structured-JSON mode, Anthropic fallback) parsing faded, crumpled, multi-item receipts into typed JSON. Batches of 15, with retry + model-fallback on API errors. Vendor normalisation; NIF/CIF validated against the official check-digit algorithm.

**2. An anti-hallucination guard layer** *(the part I'm proudest of).* Every extraction is checked before it can reach the database or the user: line items must sum to the total (within tolerance), dates can't be future or implausible, amounts can't be anomalous versus the user's own history. High-value or NIF-bearing receipts trigger a **second verification pass** against the image — gated on value so it only spends the extra call where it matters.

**3. Conversational AI over personal financial data.** The advisor answers questions about the user's real spending. A separate guard parses every response and **strips any cited amount, date or vendor that doesn't trace back to the user's actual data** — so the assistant literally cannot make numbers up. (This is the bit most relevant to any "AI you can trust on real user data" problem — e.g. scoring CVs.)

**4. Dual-jurisdiction tax engine.** UK (Income Tax, NI, student loans) and Spain (state IRPF + 15 regional scales, autónomo SS) computed side by side. Deliberately **refuses to calculate** where it can't be accurate (Spain's foral regimes) and flags those for a specialist — honesty over false coverage.

## Tech

| Layer | Tech |
|---|---|
| AI | Google Gemini (structured JSON) + Anthropic, custom prompt + guard layer |
| Backend / DB | Supabase (PostgreSQL), service-role server-side |
| Payments | Stripe (subscriptions, webhooks) |
| App | Next.js / React / TypeScript (premium dark UI); Python tax engine vendored via a bridge |
| Other | ReportLab (PDFs), Frankfurter/ECB rates |

## Honest status

- **Live in production**, built solo, end-to-end.
- **307 automated tests** passing — tax calculations across every supported region, the guard layer, and exports.
- Pre-revenue, in go-to-market. I built the product *and* the engineering rigour around it on my own.

## Screenshots

<!-- Drop images into /screenshots and reference them here. Grab them silently from the live app anytime — no mic/camera needed. -->
*Coming soon — see the live app at [forensix.app](https://www.forensix.app).*

---

## About me

I'm **Liam Clarke** — a commercial-finance & bid professional in aerospace/defence (Thales) who taught himself to build with LLMs and shipped a production AI product solo. Native English, working Spanish (B2), based in Spain.

I care about three things: shipping things that actually work, AI output you can *trust* (guardrails beat demos), and clear communication.

📫 liam@forensix.app · [LinkedIn](https://www.linkedin.com/in/liammjclarke/) · [GitHub](https://github.com/ClarkeyC182)
