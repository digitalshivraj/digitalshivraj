# Shivraj Chincholkar

**AI Automation and GTM Engineer** · Pune, India · [LinkedIn](https://linkedin.com/in/digitalshivraj) · [chincholkar.shivraj1@gmail.com](mailto:chincholkar.shivraj1@gmail.com)

I build the systems that find, qualify and convert customers: AI outreach, lead qualification, CRMs and the automation around them. 10+ years in digital marketing and revenue funnels, now building the software that runs them, end to end and in production.

**Open to:** freelance projects, monthly retainers and remote roles (GTM Engineer, AI Automation).

| 25+ | 469,000 | 340+ | 10+ years |
|---|---|---|---|
| systems designed and built | student records handled by one platform | hospitals and clinics listed on another | in digital marketing and growth |

---

## What I can build for your business

| Your problem | What I build | Proof |
|---|---|---|
| Cold outreach that gets no replies or damages your sender reputation | Outreach systems that research the prospect, write the email and pass it through a compliance check before anything is sent | [OutreachOS](https://github.com/digitalshivraj/outreachos), Headliner |
| Ad leads that never pick up the phone | Lead verification on WhatsApp, scoring, follow-up reminders for the sales team, and outcomes reported back to the ad platform | [Streakstone](https://streakstone.com), [lead-checks](https://github.com/digitalshivraj/lead-checks) |
| A team running on spreadsheets and WhatsApp groups | CRMs and operations platforms with roles, dashboards and reports | Mahima One, Parichay, Ledger CRM |
| Repetitive work done by hand every day | Automations on n8n and the Claude API, always with a human approval step | Headliner, Parichay, [PDF Editor](https://github.com/digitalshivraj/pdf-editor) |
| A website that brings no enquiries | Websites built for search and for AI answers, plus Google and Meta ads with proper tracking | [AI citation checker](https://github.com/digitalshivraj/ai-citation-checker), Citeloop, client sites |

**How I work:** you describe the problem, I send a written scope and price, and you get a working link to test before anything moves to a paid server.

**Start here:** [chincholkar.shivraj1@gmail.com](mailto:chincholkar.shivraj1@gmail.com). Two lines about the problem are enough.

---

## Selected work

Most of my repositories are private because they are client work or commercial products. Where a project has a live site or open code that is useful to see, it is linked. I can walk through any of the others on a call.

### Leads and outreach

#### Streakstone: lead verification for businesses that run lead ads *(Private, own product)*
*Live at [streakstone.com](https://streakstone.com) · formerly Kasauti*

A form fill is not a buyer. Streakstone checks every Meta, Google and website lead the moment it arrives, talks to the person on WhatsApp, and sends only the real ones to the sales team. Appointments are verified before they are counted.

- **Built around real cost per real lead**, replacing the ad platform's count of every submitted form
- **Six checks on every lead:** real mobile number, not a duplicate, inside the service area, real text in the answers, not a test lead, filled at human speed. The checks are open: [lead-checks](https://github.com/digitalshivraj/lead-checks)
- **WhatsApp verification runs live** on approved templates, in Marathi, Hindi, English and Arabic, and lead outcomes are reported back to Meta so the ads learn which leads were good. AI voice calling is built and tested, not yet switched on
- **Made for the sales team:** good leads reach them on WhatsApp or a sheet, with a reminder at each follow-up time
- **Self-serve onboarding** lets one operator run many client accounts. It runs on live ad leads for its first two businesses
- **Stack:** Next.js · TypeScript · Postgres · WhatsApp Cloud API · Meta Lead Ads and Conversions API · Claude API

#### [OutreachOS](https://github.com/digitalshivraj/outreachos): multi-agent outreach engine with a compliance veto *(Public, MIT)*
*Built for the Band of Agents Hackathon (June 2026) · [Demo](https://outreachos-e9mgyjq68ymhz3ubddqxtz.streamlit.app/) replays a real run; press wake-up if it is asleep*

An open-source AI outreach engine where agents review and reject each other's work before anything ships. It is a deliberation loop, not a linear pipeline.

- **Three agents on Band:** Scout (researches the prospect and picks the angle) → Copywriter (drafts three email variants) → Compliance (approves, or rejects with the exact fix required), then a human gives final approval
- **The core mechanic:** Compliance can send work *backward* to the Copywriter, so agents coordinate and disagree instead of only executing in sequence
- **Stack:** Python · Band SDK · Claude API · Streamlit
- **Why it exists:** I've run real cold-outreach campaigns. Bad AI-written outreach destroys sender reputation faster than no outreach at all. This system makes that failure mode structurally hard to ship.

#### Headliner: multi-agent cold-outreach pipeline *(Private, client work)*

A cold-outreach pipeline built for a healthcare media client that sells paid editorial placements.

- **9 coordinated agents:** Theme Mapper → Prospect Researcher (Apollo/LinkedIn enrichment) → Fit Scorer (7/10 gate) → Personalizer (trained voice corpus) → Reply Classifier → Follow-up Composer → Compliance Monitor → Scheduler → Sheets Sync / Telegram Control Hub
- **Stack:** n8n · Supabase Postgres · Instantly.ai · Claude API · Google Sheets API · Telegram Bot API
- **Design principle:** human sign-off before every send. OutreachOS is the open-source distillation of this system's core architecture, built fresh without exposing the client's pipeline or data.

### Operations platforms

#### Mahima Packers and Movers: franchise logistics platform, website and ads *(Private, client work)*
*Client site: [mahimapackers.com](https://mahimapackers.com)*

Ongoing work for a packers and movers company headquartered in Muzaffarpur, Bihar.

- **Mahima One, the logistics platform, designed and built by me:** franchise booking and head-office system with 32 screens covering booking, consignment lifecycle, exceptions, trips, payments, rate cards, public tracking and partner onboarding. Rolled out to the company's franchise partners
- **Tenant isolation** between franchises with Row-Level Security; deployed with zero open ports
- **Website:** after a full launch audit I took over the company website and its server from the previous agency, and now maintain both
- **Ads and leads:** Meta lead campaigns, with every lead verified and followed up through Streakstone
- **Stack:** Next.js · Postgres (Docker) · Cloudflare Tunnel

#### Parichay: government ID card platform *(Private, client work)*

Data collection and card generation platform for a state school programme: 420+ schools across 20 districts, about 469,000 student records, around 70 field agents.

- **AI quality-check agent** on Claude vision for student photos, with a human review queue
- **Print pipeline** that turns each school into one print-ready PDF pack
- **Stack:** Next.js · Supabase · Vercel · Claude vision · n8n

### Healthcare

#### Devdoot Care: doctor directory, OPD tokens and live queue *(Private, own product with a partner)*
*Live at [devdootcare.in](https://devdootcare.in)*

A patient takes an OPD token from home, watches the live queue on the phone and leaves only when the turn is near. Clinics and hospitals get a public page and a queue system.

- **340+ hospitals and clinics and 250+ doctors listed**, plus labs and scan centres, searchable by speciality
- **Three languages:** Marathi, Hindi and English, with Marathi first
- **Health guides** written for search, and a WhatsApp helper for choosing the right doctor
- **Stack:** Supabase (Postgres) · Cloudflare

#### CareSync: senior medication and health companion app *(Public)*

A senior-friendly medication and health companion app built solo, designed for accessibility-first use by elderly users and their caregivers.

- **Dual-role context switcher:** a single account toggles between senior and caregiver views, each with its own permissions and UI
- **Voice vitals logging:** hands-free health data entry for users who struggle with small-screen typing
- **Dynamic pill rendering** with low-stock warnings, built for real medication-adherence workflows, not a generic to-do list
- **Accessibility-first design:** large touch targets, high-contrast modes, and voice-first interaction patterns throughout
- **Stack:** JavaScript · Firebase (Hosting + backend)

### Education

#### Astra Global: AI-assisted early childhood coaching platform *(Private)*

Full-stack coaching dashboard built and deployed solo in 6 weeks.

- **48 curriculum units** across two learning levels with progress loops and celebration mechanics
- **Stack:** Next.js · Supabase (Postgres + RLS) · Vercel · TypeScript
- Owned everything: schema design, 8 migrations, seeding pipeline, auth, RLS hardening, analytics, production deployment

### AI research and tooling

#### [Local LLM lab](https://github.com/digitalshivraj/local-llm-lab): a strong open model, run and adapted on a home PC *(Public, in progress)*
*Started December 2026*

A learning build on a desktop with no graphics card (Core i5-14600K, 16 GB RAM), to work through the whole process of making a model useful: running it, measuring it, giving it knowledge and tuning it.

The plan, in order:

- **Run:** quantised open Qwen models served locally with llama.cpp
- **Measure:** a fixed set of 30 to 50 tasks, so every change is compared against a baseline
- **Adapt:** instructions and my own documents first, LoRA fine-tuning on a free cloud GPU last

**Status:** setup stage. Notes and results go into the [repository](https://github.com/digitalshivraj/local-llm-lab) as the build moves.

### Trading and fintech

#### All Rounder (TradeHub): forex trader super app *(Private, commercial)*
*Pilot live · built with a broker partner · first partner institutes onboarding on their own branded portals*

One platform for a forex trader's whole day, with a matching admin console where every trader-facing option has a backend control.

- **17 trader modules:** education and live classes, broker hub, in-platform account opening, MT5 terminal, copy trading across brokers, indicators, AI trading journal, news calendar, free tools, KYC and support
- **IB Client Book:** a master IB sees every client across every broker in one place: accounts, lots, deposits and withdrawals, equity, open trades and estimated income per broker model
- **White-label:** each partner runs its own traders, courses and students under its own brand and login
- **Stack:** Postgres · Hetzner · MT5 integration

#### PipRoute: TradingView to MT5 signal bridge *(Private, commercial)*
*Formerly MT5 Relay · first client live*

Takes a buy or sell alert from any TradingView indicator and places the same trade, with stop loss and take profit, on the trader's own MT5 account.

- **One alert, many accounts:** copy-trading fan-out from one strategy key to follower accounts, each with its own sizing
- **Prop-firm shield:** daily loss, max drawdown, max daily trades and news blackout limits enforced before an order is sent
- **Stack:** FastAPI · Postgres · MQL5 Expert Advisor · Hetzner

#### Ledger Broker CRM: forex broker back-office prototype
*Demo runs on sample data only*

Back-office CRM prototype for a forex broker: Copilot, Action Center, 32 documented business rules and a 7-level IB tree.

- **Rules written to be tested:** each business rule is documented with how it fails, the failure message, and the silent bug it prevents
- **Stack:** HTML · JavaScript · Vercel

#### MIDAS: algorithmic trading research (XAUUSD)

Institutional-style ensemble trading system: Kalman Filter, Discrete Wavelet Transform, Hidden Markov Model regime detection, Hurst Exponent, and order-flow analysis feeding an XGBoost gatekeeper with Kelly Criterion position sizing.

- **Stack:** Python · XGBoost · statsmodels · MetaTrader5 API
- Part of a closed research arc (MIDAS → APEX → ARIA). See Background below.

---

## More systems I've built

These are not shown above. All are private unless a link is given. Happy to walk through any of them on a call.

| Project | What it does | Stack | Status |
|---|---|---|---|
| **Citeloop** | Multi-tenant SEO, AEO and GEO platform: site audit engine with 34 checks, AI citation radar across Claude, OpenAI and Perplexity, and a client portal | Python · Supabase (RLS) · Next.js · CI eval gate | Built; first full scan covered 442 pages |
| **SmartDine** | QR dine-in and takeaway ordering for restaurants: table menu, parcel tokens, kitchen order tickets, counter voice announcements, UPI billing, owner reports | Vercel · Supabase | Live; first restaurants onboarding |
| **ZeroBaki** | B2B dues recovery agent for small firms | Supabase · Claude API | In build |
| **Anudan Sarathi** | Subsidy application tracking for an agri-equipment dealer: five access roles, stage-by-stage farmer tracking, Marathi interface | Vercel · Supabase | Built for a client |
| **PropDesk** | Prop firm management CRM with trader, admin and support portals | Vercel | Client demo live |
| **Broker back-office CRM** | Clickable prototype of a forex broker CRM with a multi-level IB commission engine, admin panel and client portal | Web prototype | Prototype in client review |
| **Campaign management system** | War-room dashboard with booth-level tracking, plus a field worker mobile app with role-based access, in Marathi and English | Vercel | Client demo live |
| **JanSeva** | Citizen-service CRM for an elected representative's office | Supabase | Built |
| **[PDF Editor](https://github.com/digitalshivraj/pdf-editor)** | Edits PDF text while keeping the original font, with bulk find and replace | FastAPI · PyMuPDF | Public |
| **[AI citation checker](https://github.com/digitalshivraj/ai-citation-checker)** | Asks ChatGPT, Claude and Perplexity your customers' questions and counts who gets cited: you or a competitor | Python | Public |
| **Hospital Management System** | Mobile-first HMS for small hospitals and clinics: OPD tokens, prescriptions, pharmacy, lab, billing and nursing/IPD | Vercel | Demo live |
| **AI voice call agent platform** | Multi-tenant platform where each company configures its own voice agent for multilingual calls | AI voice agent | In build |
| **Lodge guest register** | Digital guest register for lodges with real-time monitoring screens for police stations, in English and Marathi | Vercel | Demo live |
| **NGO citizen-service platform** | Bilingual website with chatbot, member registration with ID cards, directory of about 59 government schemes, grievance tracking and appointment booking | Next.js 15 · Supabase · Vercel | Built for a client |
| **Water purifier store** | Online store with full payment, part payment and cash on delivery at checkout, plus blog pages built for SEO | WordPress · WooCommerce · Razorpay | Built for a client |
| **Business websites** | Sites for a gym, a career counselling institute, trading education institutes, a snacks brand and a makhana store, with blogs and local SEO where the business needs them | Static sites · Netlify · Hostinger | Live or in client review |
| **[Kingmaker Enterprises website](https://github.com/digitalshivraj/kingmaker-website)** | Bilingual (English and Marathi) multi-page company site, live at [kingmakerenterprises.in](https://kingmakerenterprises.in) | Astro · GitHub Pages | Live |
| **Multi-LLM router** | Routes planning and review to Claude and routine work to cheaper or free models to cut token use | LiteLLM · Ollama | Personal tooling |

---

## Skills

**AI & Agents**
`Multi-Agent Systems` `Agent Orchestration` `LLM Integration (Claude API)` `Prompt Engineering` `Human-in-the-Loop Guardrails` `Agent Memory & State Design` `Band SDK` `n8n`

**Backend & Data**
`Python` `FastAPI` `Postgres` `Supabase` `Row-Level Security` `REST APIs` `Webhooks` `Google Sheets API` `SQL` `MQL5`

**Frontend & Deployment**
`Next.js` `React` `Astro` `TypeScript` `JavaScript` `WordPress / WooCommerce` `Vercel` `Hetzner` `Cloudflare Tunnel` `Git`

**GTM & Growth**
`Cold Outreach Systems` `Email Deliverability (SPF/DKIM/DMARC)` `WhatsApp Cloud API` `Google Ads` `Meta Ads` `LinkedIn Ads` `GA4` `SEO/GEO/AEO` `Funnel Analytics` `HubSpot` `CRM`

---

## Background

10+ years across digital marketing roles, including 4+ years driving revenue through paid and organic channels for a multi-city aesthetics clinic chain, now a network of 23 clinics across India and Dubai: Google/Meta/LinkedIn ads, SEO/GEO, email infrastructure, funnel analytics. I understand the GTM funnel from lead acquisition to booked revenue, and now build the AI systems that automate it.

Earlier, I built and formally closed a three-phase algorithmic trading research program on XAUUSD (gold spot), each phase testing a different hypothesis about whether short-term price direction is predictable:

- **MIDAS:** a 5-model mathematical ensemble: Kalman Filter (trend extraction), Discrete Wavelet Transform (multi-resolution signal decomposition), Hidden Markov Model (regime detection), Hurst Exponent (trend-vs-mean-reversion classification), and an Order Flow Analyzer, fed into an XGBoost gatekeeper for trade filtering with Kelly Criterion position sizing.
- **APEX:** a Transformer-based forecaster predicting short-horizon price movement directly from sequence data. Diagnosed and fixed a critical failure mode here: the model was trading on randomly-initialized weights due to a checkpoint load failure, and separately, MSE loss on a near-zero-mean target was incentivizing the model to always predict near-zero (the "safe" loss-minimizing answer, not a useful signal).
- **[ARIA](https://github.com/digitalshivraj/ARIA-V1):** a regime-adaptive reinforcement learning system using PPO agents conditioned on detected market regime.

I ran forensic walk-forward backtesting against realistic transaction costs (spread, slippage, commission) across 5 folds. Result: directional AUC of 0.5022, statistically indistinguishable from a coin flip, and negative net return per trade after friction in all 5 folds. I formally closed the program rather than keep iterating on reward functions or model architecture once the underlying premise (predictable short-term direction) failed to hold under honest evaluation. I treat the kill decision as seriously as the build decision.

---

## Currently

- Running **Streakstone** on live ad leads for its first two businesses
- Rolling out **All Rounder (TradeHub)** to partner institutes as white-label portals, and running **PipRoute** for its first client
- Building a **local LLM lab** on a desktop with no graphics card
- Open to **freelance projects, monthly retainers and remote roles** (GTM Engineer, AI Automation), India-based or remote globally
- [chincholkar.shivraj1@gmail.com](mailto:chincholkar.shivraj1@gmail.com) · [LinkedIn](https://linkedin.com/in/digitalshivraj)
