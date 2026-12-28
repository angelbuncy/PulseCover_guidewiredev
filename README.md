# PulseCover

An **AI-powered parametric insurance platform** for the gig economy — providing delivery workers with automated, no-claims-filing income protection that triggers instantly during adverse weather or disruption events.

---

## Overview

Traditional insurance is too slow for gig workers. PulseCover replaces manual claims with **parametric triggers**: pre-defined thresholds (rainfall, temperature, disruption index) that automatically disburse compensation when conditions are met — no paperwork, no delays.

---

## Features

- **AI Dynamic Pricing** — Random Forest model generates personalized premiums based on historical weather volatility and worker risk profiles
- **Parametric Auto-Triggers** — Claims fire automatically when environmental thresholds are crossed
- **Fraud Detection** — Logistic Regression flags location drift (GPS mismatch with triggered weather zone)
- **Real-Time Risk Meter** — Predictive score helps workers decide when to purchase coverage
- **Weekly Subscription Model** — Aligns with weekly payout cycles of delivery platforms (Swiggy, Zomato, UberEats)
- **Admin Portfolio Dashboard** — Monitor total exposure, high-risk zones, and fraud queues

---

## Parametric Triggers

| Trigger | Threshold | Compensation Type |
|---------|-----------|------------------|
| Precipitation | Rainfall > 50mm/hr | Missed shift income |
| Heat Stress | Temperature > 42°C | Heat exposure compensation |
| Disruption Index | High-impact local events (protests, closures) | Service disruption payout |

---

## Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React.js, Tailwind CSS, Framer Motion |
| Backend | FastAPI (Python), Pydantic |
| Database | MongoDB (with in-memory fallback for demo) |
| ML Engine | Scikit-Learn (Random Forest, Logistic Regression), Pandas, NumPy |

---

## Project Structure

```
PulseCover_guidewiredev/
├── index.html          # Frontend entry point
└── README.md
```

> **Note:** This repository contains the frontend prototype. The FastAPI backend and ML engine are developed separately.

---

## User Personas

**The Delivery Partner (e.g., Rohit)** — Works 10+ hours daily. Income drops ~40% during monsoons or heat waves. Needs affordable, automated coverage without manual paperwork.

**The Platform Admin** — Monitors total portfolio exposure, identifies high-risk zones, and manages fraud queues using AI-generated insights.

---

## Workflow

1. **Onboarding** — Worker connects profile and selects a coverage zone
2. **AI Quote** — System calculates a personalized premium
3. **Active Monitoring** — Backend continuously polls environmental data
4. **Automatic Trigger** — Threshold met → claim fires instantly
5. **Instant Payout** — Funds disbursed to worker's wallet automatically
