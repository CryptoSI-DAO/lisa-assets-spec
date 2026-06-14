# Lisa's Assets — Full Product Specification

> **Version:** 1.0  
> **Date:** June 14, 2026  
> **Author:** CryptoSI DAO  
> **Status:** Draft — Ready for Build  

---

## 1. Overview

Lisa's Assets is a paid crypto project intelligence platform powered by 8 AI agents. Users pay for comprehensive research reports on crypto projects, which become publicly viewable once generated. The platform is built around the **Lisa Coefficient** — a composite score from 0-10 that rates any crypto project's fundamentals, tokenomics, community, code quality, risk profile, and trajectory.

### Core Loop
1. User requests a report on a project ($9.99, or crowdfund it)
2. 8 agents analyze the project in real-time
3. Report is stored permanently and becomes freely viewable by everyone
4. Reports can be refreshed monthly (re-purchase)
5. Newsletter subscribers get alerts when high-scoring projects go public

### Revenue Streams
| Stream | Price | Frequency |
|--------|-------|-----------|
| Full project report | $9.99 (or $4.99 with token) | Per report |
| Crowdfund contribution | Any amount toward $9.99 | Per report |
| Newsletter subscription | $4.99/mo (or token hold) | Monthly |
| NFT report export | Gas cost only | Per export |

---

## 2. Repository Structure

Four repositories under `CryptoSI-DAO`:

| Repo | Purpose | Hosting |
|------|---------|---------|
| `Lisa-s-Assets` | Agent code + scoring engine + data | Server (existing) |
| `lisa-assets-backend` | API layer, job queue, payments, DB | Server |
| `lisa-assets-app` | Webapp frontend (Next.js) | Vercel |
| `lisa-assets-landing` | Marketing landing page | Vercel |
| `lisa-assets-spec` | This specification document | GitHub |

---

## 3. The 8 Agents

Each agent is a specialized AI analyst with its own anime character identity, data sources, and scoring methodology.

### Specialist Agents (7)

| # | Agent | File | Focus | Score Range |
|---|-------|------|-------|-------------|
| 1 | 🎯 TruthSeeker | `subnet_oracle.py` | Subnet fundamentals, validator health, network security | 0-10 |
| 2 | 📊 MavenMetrics | `emission_metrics.py` | Token emissions, inflation rate, distribution schedule | 0-10 |
| 3 | 💰 TokenLogic | `subnet_economics.py` | Economic sustainability, yield vs inflation, staking dynamics | 0-10 |
| 4 | 🌊 LiquidEdge | `stake_flow.py` | Liquidity depth, stake flow trends, validator concentration | 0-10 |
| 5 | 🔥 HypePulse | `hype_pulse.py` | Community sentiment, social volume, engagement metrics | 0-10 |
| 6 | 👨‍💻 CodeCrafter | `code_crafter.py` | Code quality, commit activity, audit coverage, dev health | 0-10 |
| 7 | ⚠️ RiskEye | `risk_eye.py` | Smart contract risk, vulnerability assessment, exploit history | 0-10 |

### Meta Agent (1)

| # | Agent | Focus | Score Range |
|---|-------|-------|-------------|
| 8 | 👑 Lisa Kim | Temporal synthesis — reads all 7 agents' current + historical scores, computes trajectory, momentum, and predictive improvement | 0-10 |

**Lisa Kim's Behavior:**
- **First-time projects:** Weights the 7 agents into the composite Lisa Coefficient
- **Repeat projects (2+ reports):** Adds temporal trajectory layer — improvement rate over time, momentum direction, and a predictive score ("projected 8.5 by next quarter at current rate")
- **Lisa's score carries the highest weight** in the final coefficient — she's the synthesizer
- Her NFT card is the "boss card" — rarest and most valuable

### Agent Card Templates (for NFT export)
Each agent has a visual card template featuring:
- The agent's anime portrait (from `branding/` folder)
- Project logo (from CoinGecko API)
- Project name + ticker
- The agent's individual score for that project
- Lisa Coefficient overall score
- Date of analysis
- Neon yellow/black/white brand styling

The **highest-scoring agent** for a given project determines which card NFT is minted. If Lisa Kim herself scores highest, her boss card is minted.

---

## 4. Data Sources

| Source | Usage | Tier |
|--------|-------|------|
| CoinGecko API | Project logos, prices, market cap, basic info | Free (10-30 calls/min) |
| Bittensor Substrate | TAO subnet data (validators, emissions, stake) | Free (on-chain) |
| Ethereum RPC | ETH protocol data (TVL, contract reads) | Free (public RPCs) |
| GitHub API | Repo stats for CodeCrafter (commits, stars, contributors) | Free |
| Social APIs | HypePulse sentiment (Twitter/X volume, Discord counts) | Free tier |
| Internal DB | Historical Lisa Coefficient scores (for Lisa Kim agent) | Self-hosted |

**Rate limiting strategy:** CoinGecko free tier is sufficient — reports are generated at most once per project per month. Cache logos and basic project info aggressively in the DB.

---

## 5. Backend Architecture

### Tech Stack
- **Language:** Python (FastAPI)
- **Database:** PostgreSQL (self-hosted Supabase)
- **Job Queue:** Celery + Redis (or simpler: FastAPI BackgroundTasks for MVP)
- **Storage:** PostgreSQL (report JSON) + Supabase Storage (NFT images)
- **Hosting:** Server (same machine as agents)

### API Endpoints

#### Reports
```
GET    /api/projects                    # List all projects (CoinGecko-style vertical list)
GET    /api/projects/{coingecko_id}     # Project detail + latest report
POST   /api/projects/{coingecko_id}/report   # Request new report (paid)
GET    /api/projects/{coingecko_id}/history  # Historical reports for this project
GET    /api/reports/{report_id}         # Full report detail
POST   /api/reports/{report_id}/refresh # Refresh stale report (>30 days)
```

#### Crowdfunding
```
GET    /api/crowdfunds                  # List active crowdfunding pools
POST   /api/crowdfunds                  # Create new crowdfund for a project
POST   /api/crowdfunds/{pool_id}/contribute  # Contribute toward a report
GET    /api/crowdfunds/{pool_id}        # Pool status (raised / goal / contributors)
```

#### Payments
```
POST   /api/payments/checkout           # Initiate payment (returns tx details)
POST   /api/payments/verify             # Verify on-chain payment, unlock report
GET    /api/payments/methods            # Available payment methods + discounts
```

#### Newsletter
```
POST   /api/newsletter/subscribe        # Subscribe (free or paid)
POST   /api/newsletter/unsubscribe
GET    /api/newsletter/subscriptions    # User's subscription status
```

#### NFT Export
```
POST   /api/reports/{report_id}/mint-nft   # Mint report as NFT card
GET    /api/nft/templates                   # Available agent card templates
```

#### Social
```
POST   /api/reports/{report_id}/share     # Generate shareable link with preview image
GET    /api/reports/{report_id}/share/{token}  # Public share view
```

### Report Generation Pipeline

```
User requests report
        │
        ▼
┌─────────────┐
│  Validation │ ── Already exists & fresh (<30 days)? → Return cached
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Payment    │ ── Crowdfund complete? → Full price credit
│  Check      │ ── Token discount? → Verify wallet hold
└──────┬──────┘
       │
       ▼
┌─────────────┐     ┌──────────────────┐
│  Job Queue  │ ──▶ │ Agent Runner     │
│             │     │                  │
│  Status:    │     │  1. TruthSeeker  │
│  "queued"   │     │  2. MavenMetrics │
│             │     │  3. TokenLogic   │
│  Poll:      │     │  4. LiquidEdge   │
│  GET /status│     │  5. HypePulse    │
│             │     │  6. CodeCrafter  │
│             │     │  7. RiskEye      │
│             │     │  ──────────────  │
│             │     │  8. Lisa Kim     │ ◀── reads 1-7 + history
│             │     └────────┬─────────┘
│             │              │
│             │              ▼
│             │     ┌──────────────────┐
│             │     │  Store Report    │
│             │     │  - JSON in DB    │
│             │     │  - Status: public│
│             │     │  - Timestamp     │
│             │     └────────┬─────────┘
└─────────────┘              │
                             ▼
                    ┌──────────────────┐
                    │  Notifications   │
                    │  - Webhook/poll  │
                    │  - Newsletter    │
                    │  - Social card   │
                    └──────────────────┘
```

### Report JSON Schema
```json
{
  "report_id": "uuid",
  "project": {
    "coingecko_id": "bitcoin",
    "name": "Bitcoin",
    "symbol": "BTC",
    "logo_url": "https://...",
    "current_price_usd": 67000,
    "market_cap_usd": 1300000000000
  },
  "lisa_coefficient": 8.2,
  "lisa_verdict": "Strong fundamentals with improving trajectory...",
  "agents": {
    "truth_seeker": {"score": 8.5, "max": 10, "notes": ["..."], "raw_data": {}},
    "maven_metrics": {"score": 7.2, "max": 10, "notes": ["..."], "raw_data": {}},
    "token_logic": {"score": 8.0, "max": 10, "notes": ["..."], "raw_data": {}},
    "liquid_edge": {"score": 7.8, "max": 10, "notes": ["..."], "raw_data": {}},
    "hype_pulse": {"score": 9.1, "max": 10, "notes": ["..."], "raw_data": {}},
    "code_crafter": {"score": 8.3, "max": 10, "notes": ["..."], "raw_data": {}},
    "risk_eye": {"score": 8.0, "max": 10, "notes": ["..."], "raw_data": {}},
    "lisa_kim": {
      "score": 8.2,
      "max": 10,
      "notes": ["..."],
      "trajectory": {
        "previous_score": 7.4,
        "previous_date": "2026-05-01",
        "improvement": 0.8,
        "momentum": "improving",
        "projected_score": 8.8,
        "projection_date": "2026-09-01"
      }
    }
  },
  "strongest_agent": "hype_pulse",
  "created_at": "2026-06-14T12:00:00Z",
  "funded_by": ["user_1", "user_2", "user_3"],
  "status": "public"
}
```

---

## 6. Payment System

### Pricing

| Payment Method | Chain | Price | Discount |
|---------------|-------|-------|----------|
| USDC | Base | $9.99 | None |
| USDT | Base | $9.99 | None |
| CRDD | Arbitrum | $4.99 | 50% |
| SOONAK | Solana | $4.99 | 50% |
| LISA | Base | $4.99 | 50% |

### Payment Flow (On-Chain Verification)

```
1. User clicks "Generate Report" → selects payment method
2. Backend generates unique payment address or smart contract call
3. User sends exact amount from their connected wallet
4. Backend polls chain for payment confirmation (or webhook)
5. Payment confirmed → report job starts
6. Report stored as "paid by [wallet]"
```

### Crowdfunding Payment Flow

```
1. User creates crowdfund pool for a project
2. Pool has: project_id, goal_amount ($9.99), raised_amount, contributors[]
3. Any user can contribute any amount (stablecoin or token)
4. Token contributions valued at 50% price equivalent
5. When raised_amount >= goal_amount → report auto-generates
6. If never reached → contributions are NOT refunded (made clear in UI)
7. No time limit on crowdfund pools
```

### Newsletter Pricing

| Tier | Price | What You Get |
|------|-------|-------------|
| Free | $0 | Email alert when project scores 8.5+ (just name + score) |
| Paid | $4.99/mo | Email alert when project scores 7.0+ (includes mini-analysis + early access 24h before free tier) |
| Token Hold | Hold 10K+ LISA/SOONAK/CRDD | Same as paid tier, free (verified via wallet connect) |

Newsletter is a **convenience notification layer** — all scores are public, subscription just saves users from checking the site daily.

---

## 7. Webapp Frontend (lisa-assets-app)

### Tech Stack
- **Framework:** Next.js 14 (App Router)
- **Styling:** Tailwind CSS
- **Auth:** Supabase Auth (email + wallet connect)
- **Wallet:** RainbowKit / wagmi (Base, Arbitrum, Solana)
- **Hosting:** Vercel
- **State:** React Query (server state) + Zustand (UI state)

### Pages

```
/                           → Redirect to /browse
/browse                     → CoinGecko-style vertical project list
/project/[id]               → Project detail + latest report
/project/[id]/history       → Historical reports + trajectory chart
/crowdfund                  → Active crowdfunding pools
/crowdfund/[pool_id]        → Contribute to a pool
/dashboard                  → User's purchased reports + subscriptions
/dashboard/notifications    → Alert history
/dashboard/wallet           → Connected wallet + token holdings
/report/[id]                → Full report view (public after generation)
/report/[id]/mint           → NFT mint interface
/auth/login                 → Login (email or wallet)
/auth/signup                → Signup
/account                    → Account settings
```

### Browse Page Layout (CoinGecko-style)

```
┌─────────────────────────────────────────────────────────┐
│  🔍 Search projects...          [Wallet] [Dashboard]    │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  #   Logo   Name         Symbol   Lisa Coeff   Updated  │
│  ─────────────────────────────────────────────────────  │
│  1   [🟡]   Lido          LDO      8.4 ▲ +0.6   2h ago  │
│  2   [🔵]   Aave          AAVE     7.9 ▲ +0.3   1d ago  │
│  3   [🟣]   EigenLayer    EIG      5.1 ▼ -0.2   3d ago  │
│  4   [🟢]   Ethena        ENA      5.9 ▲ +0.1   5d ago  │
│  ...                                                     │
│                                                          │
│  [Load More]                                             │
│                                                          │
│  ─────────────────────────────────────────────────────  │
│  Don't see your project? [Request Report → $9.99]       │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

Features:
- Sortable by: Lisa Coefficient (default), recent update, alphabetical
- Sparkline showing coefficient history (if 2+ reports exist)
- ▲▼ indicators showing trajectory direction
- Search bar with autocomplete (CoinGecko project list)
- "Request Report" CTA for unlisted projects

### Report Page Layout

```
┌─────────────────────────────────────────────────────────┐
│  [Project Logo]  Lido (LDO)           Lisa Coefficient   │
│                                        ┌─────┐           │
│  $2.45 (+3.2%)    Market Cap: $2.1B   │ 8.4 │  ▲ +0.6   │
│                                        └─────┘           │
│  ─────────────────────────────────────────────────────  │
│                                                          │
│  👑 Lisa Kim: "Strong fundamentals with improving        │
│     trajectory. Risk profile manageable..."              │
│                                                          │
│  ┌─ Agent Scores ───────────────────────────────────┐   │
│  │  🎯 TruthSeeker    ████████░░ 8.5                 │   │
│  │  📊 MavenMetrics   ███████░░░ 7.2                 │   │
│  │  💰 TokenLogic     ████████░░ 8.0                 │   │
│  │  🌊 LiquidEdge    ████████░░ 7.8                 │   │
│  │  🔥 HypePulse      █████████░ 9.1 ⭐ highest     │   │
│  │  👨‍💻 CodeCrafter   ████████░░ 8.3                 │   │
│  │  ⚠️ RiskEye        ████████░░ 8.0                 │   │
│  │  👑 Lisa Kim       ████████░░ 8.4                 │   │
│  └──────────────────────────────────────────────────┘   │
│                                                          │
│  [📈 Trajectory]  [🔗 Share]  [🖼️ Mint NFT]  [🔄 Refresh]│
│                                                          │
│  ┌─ Trajectory ─────────────────────────────────────┐   │
│  │  May 2026: 7.8                                    │   │
│  │  Jun 2026: 8.4 (+0.6)                             │   │
│  │  Projected Sep: 8.8                               │   │
│  │  Momentum: ▲ Improving                            │   │
│  └──────────────────────────────────────────────────┘   │
│                                                          │
│  ┌─ Full Analysis ──────────────────────────────────┐   │
│  │  [Expandable agent notes, raw data, charts]       │   │
│  └──────────────────────────────────────────────────┘   │
│                                                          │
│  Report generated Jun 14, 2026                           │
│  Funded by: 3 contributors                               │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### Social Sharing
- Shareable URLs generate a preview card image (server-side rendered)
- Twitter/X card shows: project logo, Lisa Coefficient, top agent, Lisa Kim verdict
- Discord/Telegram embed support
- "Share to earn" potential (future: referral discounts)

### NFT Mint Interface
- User sees a preview of their agent card NFT (highest-scoring agent)
- Card shows: agent portrait, project logo, score, date, Lisa Coefficient
- Mint button → wallet transaction on Base
- Minted NFTs are viewable on OpenSea
- Collection: "Lisa's Assets Reports" on Base

---

## 8. Landing Page (lisa-assets-landing)

### Tech Stack
- **Framework:** Next.js (static export) or plain HTML/CSS/JS
- **Hosting:** Vercel
- **Style:** Premium, dark-themed, neon yellow accents, anime Lisa hero

### Sections
1. **Hero:** Lisa Kim anime portrait, tagline ("8 AI agents. One coefficient. Zero bias.")
2. **How It Works:** 3-step visual (Request → Agents Analyze → Report Generated)
3. **Meet the Agents:** Grid of 8 agent cards with portraits + descriptions
4. **Pricing:** Report pricing table (with/without token discount)
5. **Crowdfunding Explainer:** Visual of how pooling works
6. **Newsletter CTA:** Email signup form
7. **Footer:** Links to all repos, CryptoSI DAO, socials

---

## 9. Authentication & User Accounts

### Auth Methods
- **Email + password** (Supabase Auth)
- **Wallet connect** (RainbowKit — Base, Arbitrum, Solana)
- **Optional:** Link wallet to email account

### User Profile
```json
{
  "user_id": "uuid",
  "email": "user@example.com",
  "wallet_address": "0x...",
  "subscriptions": {
    "newsletter_free": true,
    "newsletter_paid": false,
    "newsletter_via_token": true
  },
  "purchased_reports": ["report_id_1", "report_id_2"],
  "crowdfund_contributions": ["pool_id_1"],
  "nft_mints": ["nft_id_1"]
}
```

---

## 10. Database Schema

### Tables

```sql
-- Projects
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  coingecko_id TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  symbol TEXT NOT NULL,
  logo_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Reports
CREATE TABLE reports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id),
  lisa_coefficient FLOAT NOT NULL,
  lisa_verdict TEXT,
  agent_scores JSONB NOT NULL,
  strongest_agent TEXT,
  status TEXT DEFAULT 'generating', -- generating, public, failed
  paid_by_wallet TEXT,
  crowdfund_pool_id UUID,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  expires_at TIMESTAMPTZ DEFAULT NOW() + INTERVAL '30 days'
);

-- Crowdfund Pools
CREATE TABLE crowdfund_pools (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id),
  goal_amount DECIMAL(10,2) DEFAULT 9.99,
  raised_amount DECIMAL DEFAULT 0,
  token_discount BOOLEAN DEFAULT FALSE,
  status TEXT DEFAULT 'active', -- active, funded, expired
  created_by UUID,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  funded_at TIMESTAMPTZ
);

-- Contributions
CREATE TABLE contributions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  pool_id UUID REFERENCES crowdfund_pools(id),
  wallet_address TEXT NOT NULL,
  amount DECIMAL NOT NULL,
  token TEXT,
  tx_hash TEXT,
  chain TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Newsletter Subscriptions
CREATE TABLE newsletter_subscriptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT NOT NULL,
  tier TEXT DEFAULT 'free', -- free, paid, token_hold
  wallet_address TEXT,
  token_balance_verified BOOLEAN DEFAULT FALSE,
  stripe_customer_id TEXT,
  status TEXT DEFAULT 'active',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- NFT Mints
CREATE TABLE nft_mints (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  report_id UUID REFERENCES reports(id),
  wallet_address TEXT NOT NULL,
  agent_card TEXT NOT NULL, -- which agent template
  tx_hash TEXT,
  chain TEXT DEFAULT 'base',
  token_id TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Payment Records
CREATE TABLE payments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  report_id UUID REFERENCES reports(id),
  wallet_address TEXT NOT NULL,
  amount DECIMAL NOT NULL,
  token TEXT NOT NULL,
  chain TEXT NOT NULL,
  tx_hash TEXT UNIQUE,
  discount_applied BOOLEAN DEFAULT FALSE,
  verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 11. Build Phases

### Phase 1 — MVP (Weeks 1-3)
- Backend API with report generation pipeline
- Webapp with CoinGecko-style browse + report views
- USDC payment on Base (simplest path)
- Email auth (Supabase)
- Newsletter free tier (email on 8.5+ scores)
- Landing page

### Phase 2 — Crypto Native (Weeks 4-6)
- Wallet connect (RainbowKit)
- Token discounts (LISA on Base first, then SOONAK + CRDD)
- NFT report export (agent card templates + Base minting)
- Social sharing with preview cards
- Newsletter paid tier

### Phase 3 — Community (Weeks 7-8)
- Crowdfunding pools
- Newsletter token-hold verification
- Historical trajectory charts
- Report refresh flow
- Mobile responsive polish

---

## 12. Technical Constraints

- **No GPU required** — agents are API + rule-based, not ML training
- **Server budget:** Existing 6-core/11GB VPS (agents + backend + PostgreSQL)
- **Vercel:** Free tier sufficient for frontend initially
- **CoinGecko free tier:** Sufficient (low request volume, aggressive caching)
- **Base chain primary** for payments + NFTs (low gas, LISA deployed there)
- **Supabase self-hosted** for DB + Auth (already running on server)

---

## 13. Brand Guidelines

- **Primary color:** Neon yellow `#e7f900`
- **Background:** Black `#111111`
- **Text:** White `#ffffff`
- **Font:** Inter or Geist Sans (clean, modern)
- **Style:** Futuristic, premium, anime-influenced, crypto-native
- **Tone:** Bold, cheeky, data-driven — no FUD, no shilling

---

## 14. Open Questions (to resolve during build)

1. **CoinGecko project matching** — How to map CoinGecko IDs to Bittensor subnets / ETH protocols? Manual mapping table or fuzzy matching?
2. **Report staleness** — 30 days is the default expiry. Should users see a "stale" badge or auto-hide old reports?
3. **Rate limiting on report generation** — Limit how many reports a single user can request per day to prevent API abuse?
4. **Multi-chain payment verification** — Which library for cross-chain tx checking? (ethers.js for Base/Arb, @solana/web3.js for Solana)
5. **NFT royalty** — Should secondary sales of agent card NFTs pay royalty to CryptoSI DAO?
