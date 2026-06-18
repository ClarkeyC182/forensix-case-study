# Forensix — AI receipt extraction & dual-country tax, built solo

> A live, production SaaS that turns a photo of a messy receipt into clean, tax-ready data for **two tax systems at once** (UK + Spain) — built end-to-end by one person.

🔗 **Live:** [forensix.app](https://www.forensix.app) · 🧠 **Stack:** Python · LLM APIs (Gemini + Anthropic) · Supabase/PostgreSQL · Stripe

---

## The problem

British self-employed people living in Spain are taxed by **both** HMRC and the Spanish Agencia Tributaria. Their receipts come in two currencies, need the correct historical exchange rate, often miss the Spanish tax ID (NIF), and an expense that's deductible in one country isn't in the other. It's hours of error-prone manual work every quarter — and no existing tool handles both countries.

## What I built

Photograph a receipt → an LLM pipeline extracts the structured data, validates it, converts the currency at the correct daily ECB rate, and produces output ready for filing on both sides. Live in production at [forensix.app](https://www.forensix.app).

## The engineering worth talking about

This is a finance product, so a hallucinated number isn't a bug — it's a liability. Most of the interesting work is about making LLM output **trustworthy**, not just making it work.

**1. Structured extraction from unpredictable documents**
- LLM pipeline (Gemini structured-JSON mode, Anthropic as fallback) that parses faded, crumpled, multi-item receipts into typed JSON — not free text.
- Handles batches of up to 200 receipts, with retry + model-fallback on API errors.
- Cleans and normalises vendors; validates the Spanish NIF/CIF against the official check-digit algorithm.

**2. An anti-hallucination guard layer** *(the part I'm proudest of)*
- Every extraction is checked before it can reach the database or the user: line items must sum to the receipt total (within tolerance), dates can't be in the future or implausibly old, amounts can't be anomalous versus the user's own history for that category.
- High-value or NIF-bearing receipts trigger a **second verification pass** against the image — gated on value so it only spends the extra API call where it matters (~10–15% of scans).
- A separate guard parses the AI advisor's responses and strips any citation (amount/date/vendor) that doesn't trace back to the user's real data — so the assistant can't invent figures.

**3. Dual-jurisdiction tax engine**
- UK (Income Tax, NI, student loans) and Spain (state IRPF + 15 regional scales, autónomo social-security brackets) calculated side by side.
- Deliberately *refuses* to calculate where it can't be accurate (Spain's foral regimes) rather than guessing — flags those for a specialist. Honesty over false coverage.

**4. The rest**
- Bank-statement (CSV) import with automatic transaction-to-receipt matching.
- Fully bilingual (English / peninsular Spanish).
- Stripe subscriptions, a partner-referral system, and "Big Four"-quality PDF/CSV exports.

## Tech

| Layer | Tech |
|---|---|
| AI | Google Gemini (structured JSON) + Anthropic, custom prompt + guard layer |
| Backend / DB | Supabase (PostgreSQL), service-role server-side |
| Payments | Stripe (subscriptions, webhooks) |
| App | Streamlit (premium dark UI) |
| Other | ReportLab (PDFs), Frankfurter/ECB rates |

## Honest status

- **Live in production**, solo-built, ~[X] months.
- **292 automated tests** passing (tax calcs across every supported region, the guard layer, exports).
- Pre-revenue, in go-to-market. I built the product *and* the engineering rigour around it on my own.

## Screenshots

<!-- Drop images into /screenshots and reference them here. You can grab these silently from the live app anytime — no mic/camera needed. -->
*Coming soon — see the live app at [forensix.app](https://www.forensix.app).*

---

## About me

I'm **Liam Clarke** — a self-taught builder with a finance & project-management background in aerospace/defence, now building with AI full-time. Native English, fluent Spanish, based in Spain.

I care about three things: shipping things that actually work, AI output you can *trust* (guardrails beat demos), and clear communication.

📫 liam@forensix.app · [LinkedIn](https://www.linkedin.com/) <!-- add your LinkedIn URL -->
