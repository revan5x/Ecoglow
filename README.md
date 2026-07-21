# 🌱 Ecoglow – Transforming Organic Waste into Value

**Tagline:** _Turning Waste into Wonder_ – Composting intelligence meets natural skincare.

---

## Hero

**Ecoglow** is a web-based sustainability platform that helps users turn organic waste into value by providing AI-powered recommendations for home composting and DIY natural skincare formulations.

- Live: [eco-glow.in](https://www.eco-glow.in)
- Status: MVP • Actively Developed • Seeking Beta Users
- Last Updated: July 18, 2026

---

## Business Problem

- Approximately **931 million tons** of organic waste generated annually (FAO 2020).
- A large share of food waste ends up in landfills, where methane emissions are **~25x** more potent than CO₂.
- Consumers often lack actionable knowledge to repurpose organic waste sustainably.
- Existing solutions are fragmented (compost guides, skincare blogs) and do not integrate reuse pathways into a single consumer experience.

---

## Project Objective

Provide a lightweight, accessible web application that empowers households to:
- Identify organic waste items via text or image,
- Get immediate, practical composting guidance,
- Discover safe, evidence-backed DIY skincare formulations that reuse food waste,
- Track engagement and reduce household organic waste to measurable impact.

---

## Solution Overview

Ecoglow combines AI vision with a text-generation recommendations engine to analyze user-provided inputs (text or image) and generate two clear outcomes per item:
1. Composting guidance (preparation, decomposition, nutrient info, pest risks)
2. Skincare formulations (recipes, application, skin type notes, safety warnings)

The product is lightweight, mobile-first, and designed to minimize frontend bloat while remaining accessible and performant.

---

## Key Features

- Intelligent Waste Scanner
  - Text input (e.g., "banana peels")
  - Image upload with object detection (Google Cloud Vision)
  - Fast inference using Groq LLaMA 3 (8B)

- Dual-Value Recommendations Engine
  - Composting guide per item
  - Skincare formulation per item with safety guidance

- User Authentication & Personalization
  - Firebase Authentication (email/password)
  - Role-based access for advanced features (future)

- Responsive, Accessible Frontend
  - Mobile-first Tailwind CSS design
  - Minimal JS footprint (~80KB assets)
  - WCAG 2.1 accessibility path

---

## Business Impact & KPIs

Product Health

- Time to recommendation: < 3 sec (backend latency monitoring)
- Vision accuracy: > 85% (A/B test + user feedback)
- Mobile conversion: > 40% (GA4 funnel)
- Auth drop-off: < 15% (Firebase funnel)

Impact Metrics (2026 Targets)

- Waste diverted: 50,000+ kg/year
- Active monthly users: 10,000+
- Carbon offset: 100,000+ kg CO₂e

Monetization Opportunities (Phase 2-3)

- Premium tier (offline guides, advanced formulations)
- B2B white-label API for waste management
- Affiliate partnerships (composting equipment, skincare supplies)
- Anonymized data insights for NGOs & policy makers

---

## Dashboard / Screenshots

Add screenshots and sample dashboard images to the `assets/` directory or link to hosted images.

Suggested placeholders:

- assets/screenshots/dashboard.png
- assets/screenshots/scan-results.png

Include short captions under each image showing the KPI or feature being demonstrated.

---

## Tech Stack

- Frontend: HTML5, Tailwind CSS, GSAP animations, Vanilla JS
- Backend: Node.js + Express 5.x
- AI/ML: Google Cloud Vision (image detection), Groq LLaMA 3 (text generation)
- Auth: Firebase Authentication
- Hosting: Vercel / Railway / AWS (CI/CD-ready)

### Directory Structure (high-level)

```
ecoglow/
├── server.js              # Express API gateway
├── index.html             # Landing page
├── scan.html              # Core waste analysis interface
├── login.html             # Firebase auth UI
├── main.js                # Global UI logic, animations, auth sync
├── scan.js                # Waste scanner logic, API integration
├── styles.css             # Custom styling (Tailwind overrides)
└── package.json           # Dependencies
```

---

## System Workflow

```
User Input (text / image)
    ↓
[scan.html] → POST /scan or /image
    ↓
[server.js] Google Vision API (image) + Groq LLaMA 3 (text generation)
    ↓
Composting tips + Skincare formulations
    ↓
[scan.html] Display results + Call-to-action
```

---

## Installation

Prerequisites:
- Node.js 14+, npm 6+
- GROQ API Key
- Google Cloud Service Account JSON for Vision API

Quick start:

```bash
# 1. Clone and install
git clone https://github.com/revan5x/ecoglow.git
cd ecoglow
npm install

# 2. Configure environment
cat > .env <<EOF
GROQ_API_KEY=<your-groq-key>
GOOGLE_APPLICATION_CREDENTIALS=./final.json
PORT=3000
EOF

# 3. Start backend
node server.js
# → Server runs on http://localhost:3000

# 4. Open frontend
# Use Live Server extension or:
npx http-server
```

Frontend ready at `http://localhost:5500` (or your configured port).

---

## Usage

Testing flows:

1. Text Scan: Enter "apple peel" → view composting + skincare tips
2. Image Scan: Upload a food photo → AI detects item → get recommendations
3. Auth: Create account, logout → verify login redirect to scan page

Add examples and sample payloads for API endpoints under `docs/` or `API.md` for developer reference.

---

## Project Outcomes

Current Stage: MVP

Completed:
- Waste scanner (text + image)
- Composting + skincare recommendations
- User authentication
- Responsive design

Planned deliverables and milestone targets are tracked in the roadmap (see below).

---

## Future Enhancements

Phase 2 (Q3 2026) — Engagement
- Community leaderboard (waste reduction rankings)
- User-generated recipe sharing
- Email digest (weekly waste tips)
- Analytics dashboard

Phase 3 (Q4 2026) — Monetization
- Premium tier
- B2B API for municipal waste management
- Mobile app (React Native)

Phase 4 (2027)
- Multi-language support
- Sustainability certification (carbon credits)
- Real-time waste tracking device integration

---

## License

ISC (see `package.json`)

---

**Built by:** [revan5x](https://github.com/revan5x)

**Support & Contact:**
- Issues & Bug Reports: https://github.com/revan5x/ecoglow/issues
- General Feedback: Contact form on https://www.eco-glow.in
