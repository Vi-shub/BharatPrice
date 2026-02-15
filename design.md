# BharatPrice — Technical Design Document

> **Project:** BharatPrice — AI-Powered Price Intelligence & Smart Listing Platform for Indian Small Sellers
> **Track:** AI for Retail, Commerce & Market Intelligence
> **Prior Work:** Evolved from Amazon Sambhav Hackathon 2024 submission ([Demo Video](https://www.youtube.com/watch?v=SdiwcHXR88I)) — an AI pipeline that auto-creates Amazon listings from Instagram content using OCR and Gemini AI. BharatPrice extends this into a full price intelligence and multi-platform commerce engine, now built entirely on AWS.

---

## Design Philosophy — Why These Technical Choices

This design document outlines the technical architecture, component design, API contracts, and deployment strategy for BharatPrice. Every technical decision is made with three goals in mind:

1. **Feasibility:** Use production-ready AWS services and publicly available data APIs — no custom ML training required for MVP
2. **Scalability:** Serverless-first architecture that costs near-zero at prototype scale but supports millions of users
3. **India-first:** Multi-language support, WhatsApp as primary interface, offline-tolerant design for Tier 2/3 connectivity

### Where AI Fits in the Architecture

AI is used at **every critical decision point** in BharatPrice — it is not a decorative layer but the core reasoning engine:

| Layer | AI Role | Without AI |
|---|---|---|
| **Data Ingestion** | Anomaly detection on 3000+ mandi data streams | Manual review of price tables (impossible at scale) |
| **User Interaction** | Natural language queries in 22 languages | Complex SQL-like filters and tables |
| **Listing Generation** | Auto-extract product info from images and generate multi-platform listings | 30-60 min manual work per listing |
| **Pricing** | Contextual recommendations using market + weather + festival data | Gut-feeling pricing, 15-30% suboptimal |
| **Procurement** | Agentic negotiation across multiple suppliers | Manual phone calls to 3-5 suppliers |
| **Forecasting** | Time-series + contextual demand prediction | Reactive ordering, frequent stockouts |

---

## 1. System Architecture

BharatPrice follows a **serverless, event-driven microservices architecture** built entirely on AWS, designed for high scalability, low cost, and rapid development.

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                                   │
│                                                                         │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────────────┐     │
│   │  Next.js Web  │    │  WhatsApp    │    │  Voice (Bhashini)    │     │
│   │  Application  │    │  Bot Client  │    │  via WhatsApp/Web    │     │
│   └──────┬───────┘    └──────┬───────┘    └──────────┬───────────┘     │
│          │                   │                       │                   │
└──────────┼───────────────────┼───────────────────────┼───────────────────┘
           │                   │                       │
           ▼                   ▼                       ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         API GATEWAY LAYER                               │
│                                                                         │
│                    ┌─────────────────────┐                              │
│                    │  Amazon API Gateway  │                              │
│                    │  (REST + WebSocket)  │                              │
│                    └─────────┬───────────┘                              │
│                              │                                          │
└──────────────────────────────┼──────────────────────────────────────────┘
                               │
           ┌───────────────────┼───────────────────────┐
           ▼                   ▼                       ▼
┌─────────────────┐ ┌──────────────────┐  ┌────────────────────┐
│  Price Service   │ │ Listing Service  │  │  AI/Agent Service  │
│  (AWS Lambda)    │ │ (AWS Lambda)     │  │  (AWS Lambda)      │
│                  │ │                  │  │                    │
│ • Mandi prices   │ │ • Instagram      │  │ • Price Advisor    │
│ • Price compare  │ │   extraction     │  │ • Negotiator Agent │
│ • Anomaly detect │ │ • ONDC publish   │  │ • Business Copilot │
│ • Alerts engine  │ │ • Listing CRUD   │  │ • Voice queries    │
└────────┬─────────┘ └────────┬─────────┘  └────────┬───────────┘
         │                    │                      │
         ▼                    ▼                      ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         DATA & AI LAYER                                 │
│                                                                         │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐  ┌────────────────────┐    │
│  │ DynamoDB │  │    S3     │  │ Bedrock  │  │   Amazon Q         │    │
│  │          │  │           │  │          │  │                    │    │
│  │ • Prices │  │ • Images  │  │ • Claude │  │ • Business Copilot │    │
│  │ • Users  │  │ • Docs    │  │ • Nova   │  │ • RAG over market  │    │
│  │ • Listings│ │ • Exports │  │ • Agents │  │   data             │    │
│  └──────────┘  └───────────┘  └──────────┘  └────────────────────┘    │
│                                                                         │
│  ┌──────────┐  ┌───────────┐  ┌─────────────┐  ┌────────────────┐     │
│  │ Textract │  │Rekognition│  │ Personalize │  │     SNS        │     │
│  │          │  │           │  │             │  │                │     │
│  │ • OCR    │  │ • Product │  │ • Recommend │  │ • SMS Alerts   │     │
│  │ • Prices │  │   detect  │  │   engine    │  │ • Email Alerts │     │
│  └──────────┘  └───────────┘  └─────────────┘  └────────────────┘     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      EXTERNAL DATA SOURCES                              │
│                                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌───────────┐  │
│  │  Agmarknet   │  │   Bhashini   │  │    ONDC      │  │ Weather   │  │
│  │  (data.gov)  │  │   (Gov AI)   │  │   (Commerce) │  │ API       │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  └───────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Architecture Principles

| Principle | Implementation |
|-----------|---------------|
| **Serverless-First** | All compute via AWS Lambda — no servers to manage, pay-per-use |
| **Event-Driven** | DynamoDB Streams + SNS for async workflows (price alerts, notifications) |
| **API-First** | All services exposed via API Gateway for frontend and bot consumption |
| **Multi-Channel** | Same backend serves Web, WhatsApp, and Voice interfaces |
| **Data Sovereignty** | All data stored in AWS `ap-south-1` (Mumbai) region |
| **Cost-Optimized** | Serverless + on-demand DynamoDB = near-zero cost at low scale |

---

## 2. Component Design

### 2.1 Price Intelligence Engine

The core engine responsible for ingesting, processing, and serving market price data.

#### Data Flow

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────┐
│  Agmarknet   │────▶│  Lambda: Price   │────▶│  DynamoDB:   │
│  API (Daily) │     │  Ingestion       │     │  PriceTable  │
└──────────────┘     └──────────────────┘     └──────┬───────┘
                                                      │
                     ┌──────────────────┐              │
                     │  Lambda: Anomaly │◀─────────────┘
                     │  Detector        │
                     └────────┬─────────┘
                              │
                     ┌────────▼─────────┐
                     │  SNS: Alert      │
                     │  Notifications   │
                     └──────────────────┘
```

#### DynamoDB Table: `MandiPrices`

| Attribute | Type | Description |
|-----------|------|-------------|
| `PK` | String | `MARKET#<market_id>` |
| `SK` | String | `COMMODITY#<commodity_id>#DATE#<yyyy-mm-dd>` |
| `state` | String | State name |
| `district` | String | District name |
| `market` | String | Market/mandi name |
| `commodity` | String | Commodity name |
| `variety` | String | Variety/grade |
| `minPrice` | Number | Minimum price (₹/quintal) |
| `maxPrice` | Number | Maximum price (₹/quintal) |
| `modalPrice` | Number | Modal/most-common price |
| `arrivalDate` | String | ISO date of price arrival |
| `GSI1PK` | String | `COMMODITY#<commodity_id>` (for commodity-first queries) |
| `GSI1SK` | String | `DATE#<yyyy-mm-dd>#MARKET#<market_id>` |

#### Anomaly Detection Algorithm

```
For each commodity C in each market M:
  1. Fetch 30-day price history for C in M
  2. Calculate rolling mean (μ) and standard deviation (σ)
  3. If today's price > μ + 2.5σ → Flag as SPIKE anomaly
  4. If today's price < μ - 2.5σ → Flag as CRASH anomaly
  5. Cross-reference with nearby markets:
     - If price spike is isolated to one market → HIGH severity
     - If spike is regional → MEDIUM severity (likely supply issue)
  6. Check festival calendar proximity:
     - If spike is within 7 days of major festival → EXPECTED
  7. Generate anomaly report with severity score (0-100)
```

### 2.2 AI Price Advisor (Amazon Bedrock)

#### Architecture

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────┐
│  User Query  │────▶│  Lambda: AI      │────▶│  Amazon      │
│  (Chat/Voice)│     │  Advisor Handler │     │  Bedrock     │
└──────────────┘     └──────────────────┘     │  (Claude 3)  │
                              │                └──────┬───────┘
                     ┌────────▼─────────┐             │
                     │  Context Builder: │             │
                     │  • Mandi prices   │◀────────────┘
                     │  • Weather data   │
                     │  • Festival cal.  │
                     │  • History        │
                     └──────────────────┘
```

#### Bedrock Prompt Template

```
System: You are BharatPrice AI, a pricing intelligence assistant for Indian 
small sellers and kirana store owners. You analyze real-time mandi prices, 
market trends, weather data, and seasonal patterns to provide actionable 
pricing advice.

Always:
- Cite specific mandi prices and dates in your analysis
- Consider regional variations in pricing
- Factor in upcoming festivals and weather forecasts
- Provide clear, actionable recommendations
- Respond in the user's preferred language

Context Data:
{mandi_prices_json}
{weather_forecast}
{festival_calendar}
{historical_trends}

User Query: {user_query}
```

#### Bedrock Model Configuration

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| Model | `anthropic.claude-3-sonnet` | Best balance of quality and speed |
| Max Tokens | 1024 | Sufficient for pricing advice |
| Temperature | 0.3 | Low for factual, data-driven responses |
| Top-P | 0.9 | Slight diversity in recommendations |

### 2.3 Smart Listing Generator

#### Pipeline Flow

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────┐
│  Instagram   │────▶│  Lambda:     │────▶│  Amazon      │────▶│  Amazon  │
│  Post URL /  │     │  Content     │     │  Textract    │     │  Bedrock │
│  Image Upload│     │  Fetcher     │     │  (OCR)       │     │  (Parse) │
└──────────────┘     └──────────────┘     └──────────────┘     └────┬─────┘
                                                                     │
                     ┌───────────────────────────────────────────────▼┐
                     │  Extracted Data:                                │
                     │  • Product name    • Price                     │
                     │  • Description     • Category                  │
                     │  • Images          • Attributes                │
                     └───────────────────────────┬────────────────────┘
                                                 │
                          ┌──────────────────────┬┘
                          ▼                      ▼
                   ┌──────────────┐      ┌───────────────┐
                   │  Amazon      │      │  ONDC Seller  │
                   │  Listing     │      │  API          │
                   │  Format      │      │  (Catalog)    │
                   └──────────────┘      └───────────────┘
```

#### Listing Data Schema

```json
{
  "listingId": "uuid-v4",
  "source": "instagram",
  "sourceUrl": "https://instagram.com/p/...",
  "extractedData": {
    "productName": "Organic Turmeric Powder",
    "description": "100% pure, farm-fresh turmeric...",
    "price": 249,
    "currency": "INR",
    "category": "Grocery & Gourmet Foods",
    "images": ["s3://bucket/img1.jpg"],
    "attributes": {
      "weight": "500g",
      "organic": true,
      "origin": "Karnataka"
    }
  },
  "generatedListings": {
    "amazon": {
      "title": "...",
      "bulletPoints": ["...", "..."],
      "description": "...",
      "suggestedPrice": 249,
      "competitorAvgPrice": 280
    },
    "ondc": {
      "catalogItem": { ... },
      "suggestedPrice": 229,
      "ondcCategoryId": "..."
    }
  },
  "priceIntelligence": {
    "marketAverage": 265,
    "recommendedPrice": 249,
    "priceConfidence": 0.87,
    "reasoning": "Priced 6% below market average for competitive positioning"
  },
  "status": "draft",
  "createdAt": "2026-02-15T15:00:00Z"
}
```

### 2.4 Agentic Price Negotiator (Amazon Bedrock Agents)

#### Agent Architecture

```
┌──────────────────────────────────────────────────────────┐
│                  BEDROCK AGENT: NegotiatorBot             │
│                                                          │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────┐ │
│  │ Action Group:  │  │ Action Group:  │  │ Action     │ │
│  │ SupplierSearch │  │ PriceCompare   │  │ Group:     │ │
│  │                │  │                │  │ Negotiate  │ │
│  │ • Search DB    │  │ • Get mandi    │  │            │ │
│  │ • Filter by    │  │   prices       │  │ • Compare  │ │
│  │   location     │  │ • Get platform │  │   offers   │ │
│  │ • Check rating │  │   prices       │  │ • Rank by  │ │
│  │                │  │ • Calculate    │  │   value    │ │
│  │                │  │   margins      │  │ • Suggest  │ │
│  └────────┬───────┘  └────────┬───────┘  └─────┬──────┘ │
│           │                   │                 │        │
│           └───────────────────┼─────────────────┘        │
│                               ▼                          │
│                    ┌─────────────────────┐               │
│                    │  Orchestration      │               │
│                    │  (ReAct Reasoning)  │               │
│                    └─────────────────────┘               │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

#### Agent Workflow

```
Step 1: UNDERSTAND
  → Parse user request: commodity, quantity, location, budget constraints

Step 2: RESEARCH
  → Fetch current mandi prices for requested commodity
  → Fetch prices from nearby markets (50km, 100km, 200km radius)
  → Retrieve historical price trend (is price rising or falling?)

Step 3: IDENTIFY SOURCES
  → Query supplier database for available suppliers
  → Filter by: location proximity, rating, price history
  → Rank suppliers by estimated value score

Step 4: COMPARE & NEGOTIATE
  → Compare supplier prices vs mandi prices
  → Calculate potential savings per supplier
  → Factor in: transport cost, bulk discount, payment terms
  → Generate negotiation talking points for user

Step 5: RECOMMEND
  → Return top 3 recommendations with:
    - Supplier details
    - Quoted/estimated price
    - Savings vs market average
    - Risk assessment (new supplier vs trusted)
    - Suggested negotiation points
```

### 2.5 Bhashini Voice Integration

#### Voice Processing Pipeline

```
┌───────────────┐     ┌──────────────┐     ┌──────────────┐
│  User Voice   │────▶│  Bhashini    │────▶│  Language     │
│  Input        │     │  ASR API     │     │  Detection    │
│  (Hindi/Tamil)│     │  (Speech→    │     │  + Text       │
│               │     │   Text)      │     │  Extraction   │
└───────────────┘     └──────────────┘     └──────┬───────┘
                                                   │
                      ┌──────────────┐             │
                      │  BharatPrice │◀────────────┘
                      │  Core Logic  │
                      │  (Pricing    │
                      │   Engine)    │
                      └──────┬───────┘
                             │
                      ┌──────▼───────┐     ┌──────────────┐
                      │  Bhashini    │────▶│  Voice/Text   │
                      │  TTS API    │     │  Response to  │
                      │  (Text→     │     │  User         │
                      │   Speech)   │     └──────────────┘
                      └──────────────┘
```

#### Supported Languages

| Language | Bhashini Code | Priority |
|----------|---------------|----------|
| Hindi | `hi` | P0 — Day 1 |
| English | `en` | P0 — Day 1 |
| Tamil | `ta` | P1 — MVP |
| Telugu | `te` | P1 — MVP |
| Bengali | `bn` | P1 — MVP |
| Marathi | `mr` | P1 — MVP |
| Gujarati | `gu` | P2 — Post-MVP |
| Kannada | `kn` | P2 — Post-MVP |
| Malayalam | `ml` | P2 — Post-MVP |
| Punjabi | `pa` | P2 — Post-MVP |

---

## 3. API Design

### 3.1 Core REST APIs

#### Price APIs

```
GET    /api/v1/prices
       ?commodity={name}&state={state}&market={market}&date={yyyy-mm-dd}
       → Returns filtered mandi prices

GET    /api/v1/prices/compare
       ?commodity={name}&markets={market1,market2,market3}
       → Returns side-by-side price comparison

GET    /api/v1/prices/trends
       ?commodity={name}&market={market}&period={7d|30d|90d}
       → Returns price trend data with chart-ready format

GET    /api/v1/prices/anomalies
       ?state={state}&severity={high|medium|low}
       → Returns detected price anomalies

POST   /api/v1/prices/alerts
       Body: { commodity, market, threshold, direction, channel }
       → Creates a price alert subscription
```

#### AI Advisor APIs

```
POST   /api/v1/advisor/chat
       Body: { query, language, context }
       → Returns AI-generated pricing advice

POST   /api/v1/advisor/forecast
       Body: { commodity, market, period }
       → Returns demand/price forecast

POST   /api/v1/advisor/recommend-price
       Body: { productName, category, currentPrice, targetPlatform }
       → Returns AI pricing recommendation
```

#### Listing APIs

```
POST   /api/v1/listings/extract
       Body: { sourceUrl | imageBase64, sourceType: "instagram" }
       → Returns extracted product data via OCR + AI

POST   /api/v1/listings/generate
       Body: { extractedData, targetPlatforms: ["amazon", "ondc"] }
       → Returns generated listings for each platform

POST   /api/v1/listings/publish
       Body: { listingId, platform: "ondc" }
       → Publishes listing to ONDC network

GET    /api/v1/listings/:id
       → Returns listing details and status
```

#### Agent APIs

```
POST   /api/v1/agent/negotiate
       Body: { commodity, quantity, location, maxBudget, preferences }
       → Initiates agentic negotiation, returns session ID

GET    /api/v1/agent/negotiate/:sessionId
       → Returns negotiation status, action log, and results

GET    /api/v1/agent/negotiate/:sessionId/log
       → Returns detailed step-by-step agent reasoning log
```

#### Voice & Bot APIs

```
POST   /api/v1/voice/query
       Body: { audioBase64, language }
       → Processes voice input via Bhashini, returns text + audio response

POST   /api/v1/whatsapp/webhook
       Body: { WhatsApp webhook payload }
       → Handles incoming WhatsApp messages and voice notes
```

### 3.2 Response Format (Standard)

```json
{
  "success": true,
  "data": { ... },
  "metadata": {
    "timestamp": "2026-02-15T15:00:00Z",
    "source": "agmarknet",
    "language": "en",
    "requestId": "uuid"
  },
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150
  }
}
```

---

## 4. Frontend Design

### 4.1 Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Framework | **Next.js 14** (App Router) | SSR for SEO, API routes, optimized performance |
| Styling | **Tailwind CSS** | Rapid UI development, responsive design |
| Charts | **Recharts** | React-native charting for price trends |
| Maps | **Leaflet** | Open-source maps for regional price heatmaps |
| State | **Zustand** | Lightweight state management |
| Hosting | **AWS Amplify** | One-click deploy for Next.js |

### 4.2 Page Structure

```
/                           → Landing page + hero section
/dashboard                  → Main price intelligence dashboard
/dashboard/prices           → Mandi price explorer with filters
/dashboard/compare          → Multi-market price comparison
/dashboard/trends           → Price trend charts and forecasts
/dashboard/anomalies        → Price anomaly alerts and reports
/advisor                    → AI Price Advisor chat interface
/listings                   → Smart Listing Generator
/listings/create            → Create new listing from Instagram/image
/listings/:id               → View/edit generated listing
/negotiator                 → Agentic Price Negotiator interface
/copilot                    → AI Business Copilot (Amazon Q)
/settings                   → User preferences, language, alerts
```

### 4.3 Dashboard Wireframe Layout

```
┌─────────────────────────────────────────────────────────────┐
│  🔶 BharatPrice    [Dashboard] [Advisor] [Listings] [🔔] [👤]│
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────────────────────┐  ┌──────────────────────┐│
│  │    📊 Today's Price Summary    │  │  🤖 AI Quick Insight  ││
│  │                              │  │                      ││
│  │  🧅 Onion    ₹28/kg  ▲ 5%   │  │  "Tomato prices      ││
│  │  🍅 Tomato   ₹45/kg  ▼ 12%  │  │   expected to fall   ││
│  │  🥔 Potato   ₹22/kg  ─ 0%   │  │   next week due to   ││
│  │  🌾 Wheat    ₹2400/q ▲ 3%   │  │   increased supply   ││
│  │                              │  │   from Karnataka"    ││
│  └──────────────────────────────┘  └──────────────────────┘│
│                                                             │
│  ┌──────────────────────────────────────────────────────────┤
│  │    📈 Price Trend (7 Days)                               │
│  │                                                          │
│  │    ₹50 ┤                                                 │
│  │    ₹45 ┤        ╭──╮                                     │
│  │    ₹40 ┤    ╭───╯  ╰──╮                                  │
│  │    ₹35 ┤───╯          ╰──╮                               │
│  │    ₹30 ┤                  ╰───                           │
│  │        └──────────────────────────                       │
│  │         Mon  Tue  Wed  Thu  Fri  Sat  Sun                │
│  └──────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────────────────┐  ┌────────────────────────────┤
│  │  🗺️ Regional Price Map    │  │  ⚠️ Anomaly Alerts         │
│  │                          │  │                            │
│  │   [India Heatmap]        │  │  🔴 Onion spike in Pune    │
│  │   showing commodity      │  │     +40% in 2 days        │
│  │   prices by region       │  │  🟡 Rice unusual pattern   │
│  │                          │  │     in AP markets          │
│  └──────────────────────────┘  └────────────────────────────┤
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Data Pipeline Design

### 5.1 Price Data Ingestion Pipeline

```
Schedule: Every day at 06:00 AM IST (via Amazon EventBridge)

Step 1: EventBridge triggers Lambda: PriceIngestionFunction
Step 2: Lambda calls Agmarknet API with date = today
Step 3: Parse API response → normalize commodity names and units
Step 4: Batch write to DynamoDB: MandiPrices table
Step 5: Trigger anomaly detection Lambda via DynamoDB Stream
Step 6: If anomalies found → publish to SNS topic → alert subscribers
Step 7: Update price cache in DynamoDB for fast dashboard queries
```

### 5.2 Listing Generation Pipeline

```
Step 1: User submits Instagram URL or uploads image
Step 2: Lambda downloads image → stores in S3
Step 3: Amazon Textract extracts text from image
Step 4: Amazon Rekognition identifies product category
Step 5: Amazon Bedrock (Claude) generates:
        - Product title
        - Description and bullet points
        - Category mapping
        - Attribute extraction
Step 6: Price Intelligence Engine suggests optimal price
Step 7: Generate platform-specific listings (Amazon + ONDC format)
Step 8: Return draft listings for user review
Step 9: On user approval → publish to ONDC via API
```

---

## 6. Security Design

### 6.1 Authentication & Authorization

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────┐
│  User Login  │────▶│  Amazon Cognito  │────▶│  JWT Token   │
│  (Email/Phone│     │  User Pool       │     │  Issued      │
│   /Google)   │     │                  │     │              │
└──────────────┘     └──────────────────┘     └──────┬───────┘
                                                      │
                     ┌──────────────────┐             │
                     │  API Gateway     │◀────────────┘
                     │  (JWT Validator) │
                     └──────────────────┘
```

### 6.2 Security Measures

| Layer | Measure |
|-------|---------|
| **Transport** | HTTPS/TLS 1.3 enforced on all endpoints |
| **Authentication** | Amazon Cognito with MFA support |
| **Authorization** | IAM roles with least-privilege Lambda execution roles |
| **Secrets** | AWS Secrets Manager for all API keys and credentials |
| **Data** | DynamoDB encryption at rest (AWS managed keys) |
| **Input Validation** | Server-side validation on all API inputs |
| **Rate Limiting** | API Gateway throttling: 100 req/sec per user |
| **Monitoring** | CloudWatch alarms for anomalous API patterns |

---

## 7. Deployment Strategy

### 7.1 Infrastructure as Code

All infrastructure provisioned via **AWS CDK (TypeScript)** for reproducibility.

```
bharat-price/
├── infrastructure/
│   ├── lib/
│   │   ├── api-stack.ts          # API Gateway + Lambda
│   │   ├── database-stack.ts     # DynamoDB tables
│   │   ├── ai-stack.ts           # Bedrock, Textract config
│   │   ├── storage-stack.ts      # S3 buckets
│   │   ├── auth-stack.ts         # Cognito setup
│   │   └── monitoring-stack.ts   # CloudWatch dashboards
│   └── bin/
│       └── app.ts
├── backend/
│   ├── functions/
│   │   ├── price-ingestion/
│   │   ├── price-advisor/
│   │   ├── listing-generator/
│   │   ├── negotiator-agent/
│   │   ├── voice-handler/
│   │   └── whatsapp-webhook/
│   └── shared/
│       ├── bedrock-client.ts
│       ├── dynamodb-client.ts
│       └── bhashini-client.ts
├── frontend/
│   ├── app/                      # Next.js App Router
│   ├── components/
│   ├── lib/
│   └── public/
├── requirements.md
├── design.md
└── README.md
```

### 7.2 CI/CD Pipeline

```
GitHub Push → AWS Amplify Auto-Build → Deploy
  ├── Frontend: Next.js build → Amplify Hosting
  └── Backend:  CDK synth → CloudFormation deploy
```

---

## 8. Cost Estimation (Prototype/Demo)

| Service | Free Tier / Estimated Cost | Usage |
|---------|---------------------------|-------|
| AWS Lambda | Free tier: 1M requests/month | Backend functions |
| DynamoDB | Free tier: 25 GB + 25 WCU/RCU | Price and listing data |
| S3 | Free tier: 5 GB | Image storage |
| Bedrock (Claude) | ~$0.003 per 1K input tokens | AI advisor, listing gen |
| Textract | Free tier: 1000 pages/month | OCR processing |
| Amplify | Free tier: 12 months | Frontend hosting |
| Cognito | Free tier: 50K MAU | Auth |
| **Total (Prototype)** | **< $5/month** | Well within free tier |

---

## 9. Future Roadmap

| Phase | Timeline | Features |
|-------|----------|----------|
| **MVP (Hackathon)** | Feb 2026 | Dashboard, AI Advisor, Listing Gen, OCR Compare |
| **Phase 2** | Mar 2026 | WhatsApp Bot, Bhashini Voice, ONDC live integration |
| **Phase 3** | Apr 2026 | Agentic Negotiator, Anomaly Detection, Business Copilot |
| **Phase 4** | Jun 2026 | Mobile App (React Native), GeM integration, credit scoring |
| **Phase 5** | Q3 2026 | Pan-India rollout, partnerships with kirana networks, ONDC seller app |
