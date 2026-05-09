# Snapmint — PM Case Study Demo

**A full-stack product analysis of Snapmint's BNPL platform, with 5 interactive feature prototypes.**

🔗 **Live Demo:** [snapmint-demo.vercel.app](https://snapmint-demo.vercel.app) *(update this link after deployment)*

---

## About This Project

This is a product management case study where I analysed Snapmint — a digital BNPL (Buy Now, Pay Later) platform that enables EMI purchases without a credit card — and identified five core experience gaps driving low retention and poor conversion.

The repo contains a single-file interactive demo showcasing all five feature prototypes, built to feel like a realistic fintech mobile application running in the browser.

**Author:** Arpita Gupta  
**Role:** Product Manager  
**College:** IIT Mandi  

---

## The Problem

Snapmint has a genuinely strong product foundation — no-card EMI backed by NPCI infrastructure. But the experience was undermining that advantage:

| # | Problem | Impact |
|---|---------|--------|
| 1 | Credit limit invisible while browsing | Checkout abandonment |
| 2 | Fragmented store experience — marketplace, partner redirects, and vouchers all mixed | Session drop-off |
| 3 | No merchant trust signals | Pre-purchase scepticism |
| 4 | No in-app EMI dispute or freeze mechanism | CIBIL damage, permanent churn |
| 5 | No persistent cart, no price certainty | Multi-item sessions abandoned |

---

## The 5 Features

Each feature was prioritised using the RICE framework and sequenced across 3 delivery phases.

| Feature | RICE Score | Phase |
|---------|-----------|-------|
| Credit Limit Visibility & Limit Extension | 270 | Phase 1 |
| Stores Revamp — Structured Discovery | 115 | Phase 1 |
| Snapmint Assured — Merchant Trust Certification | 84 | Phase 2 |
| Post-Purchase EMI Dispute Flow | 112 | Phase 2 |
| Price Lock + Bundle EMI + Cart | 42 | Phase 3 |

### Feature 1 — Credit Limit Visibility
Persistent credit dashboard on the home screen showing available balance, used vs. total progress bar, and a breakdown of Snapmint limit + user deposit. Two-path limit extension: instant UPI deposit (limit increases immediately) or algorithm-based review request with eligibility signal transparency.

### Feature 2 — Stores Revamp
Three clearly separated tabs replacing the mixed Stores section: **Partner Sites** (external stores with EMI badge), **Vouchers** (EMI-based gift cards), and **In-App Shops** (full shopping inside Snapmint, EMI guaranteed). A pre-redirect guide screen shows users exactly how to pay with Snapmint before they leave the app.

### Feature 3 — Snapmint Assured
A merchant trust certification layer: an **Assured badge** on qualifying product cards with micro trust-pills (EMI success rate, delivery speed, return window), and a full **Merchant Trust Scorecard** with composite score (0–100), AI-generated trust summary, and EMI-verified buyer reviews. Certification requires: EMI success ≥92%, on-time delivery ≥90%, dispute resolution ≥88%, rating ≥4.2★, and 100+ Snapmint transactions.

### Feature 4 — Post-Purchase EMI Dispute Flow
A fully in-app dispute system where **EMI is frozen automatically** the moment a dispute is submitted, with explicit CIBIL score protection at every stage. Four connected screens: My EMIs hub → Raise Dispute (4 issue types) → Dispute Status timeline → Three-level Escalation (merchant contact → Snapmint review → RBI grievance officer).

### Feature 5 — Price Lock + Bundle EMI + Cart
Three connected sub-features: a **persistent cart** with Cart and Saved tabs that survives app sessions; a **Bundle EMI card** that aggregates multiple items into a single monthly payment with a real-time tenure selector; and **Price Lock** that freezes a product price for 3–5 days without payment or commitment, with configurable reminder notifications.

---

## North Star Metric

> **Repeat Transaction Rate** — the percentage of users who complete a second purchase within 90 days of their first.

This is the only metric that improves only when both the pre-purchase and post-purchase experiences are working. Every feature in this project is designed to move it from a different angle.

---

## How to Run Locally

This is a **single static HTML file** — no build step, no dependencies, no server required.

```bash
# Clone the repo
git clone https://github.com/yourusername/snapmint-demo.git

# Open in browser
open index.html
```

Or just double-click `index.html` in your file explorer.

---

## Deploy to Vercel

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → New Project → Import this repo
3. Click **Deploy** — no configuration needed
4. Your demo is live instantly

---

## Deploy to GitHub Pages

1. Go to repo **Settings → Pages**
2. Set Source to **main branch → / (root)**
3. Save — live at `https://yourusername.github.io/snapmint-demo`

---

## File Structure

```
snapmint-demo/
├── index.html     # Complete interactive demo — all 4 feature prototypes
└── README.md      # This file
```

All feature styles and logic are self-contained in `index.html`. No external assets, no npm, no build tooling required.

---

## Research Methodology

1. **Direct product exploration** — Used the Snapmint app end-to-end from onboarding through post-purchase
2. **User review analysis** — Analysed reviews across Google Play Store, App Store, and consumer forums; categorised by theme (trust, credit visibility, store confusion, checkout failures, post-purchase issues)
3. **Competitive benchmarking** — Benchmarked across 5 dimensions vs. LazyPay, Bajaj Finserv EMI, and Flipkart Pay Later

All conclusions are based on public signals and first-principles reasoning. Internal analytics were not available.

---

## Contact

**Arpita Gupta**  
Product Manager · IIT Mandi  
[LinkedIn](https://linkedin.com/in/yourprofile) · [Email](mailto:your@email.com)

---

*Built as a portfolio project demonstrating end-to-end PM thinking: discovery, prioritisation, feature design, GTM strategy, and execution planning.*
