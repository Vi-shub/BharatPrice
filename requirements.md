# BharatPrice — Product Requirements Document

## Project Overview

**BharatPrice** is an AI-powered Price Intelligence and Smart Listing Platform designed for India's 12M+ kirana stores, small sellers, and MSMEs. It democratizes market intelligence by combining real-time government mandi data, AI-driven pricing insights, and multi-platform listing automation — empowering small businesses to compete with e-commerce giants using data-driven decision making.

### Problem Statement

India's unorganized retail sector — comprising kirana stores, street vendors, and small sellers — contributes ~80% of total retail revenue, yet operates with:

- **Zero access** to real-time market intelligence or pricing data across regions
- **No tools** for competitive price benchmarking across mandis, platforms, and regions
- **Manual, time-consuming** product listing processes for online marketplaces
- **Language barriers** that exclude non-English speakers from digital commerce tools
- **No AI-powered negotiation leverage** when dealing with suppliers and wholesalers

This leads to suboptimal pricing, missed revenue opportunities, higher procurement costs, and exclusion from the growing digital commerce ecosystem.

### Prior Work & Evolution

This project evolves from our **Amazon Sambhav Hackathon 2024** submission — an AI-powered pipeline that automates the creation of Amazon product listings from Instagram content using OCR and Gemini AI. That project demonstrated:

- Instagram content scraping and product extraction
- OCR-based price and detail extraction using Gemini AI
- Automated Amazon listing generation with an Amazon clone UI
- A working prototype with Next.js, Tailwind CSS, and LLMs

📹 **Demo Video (Amazon Sambhav 2024):** [https://www.youtube.com/watch?v=SdiwcHXR88I](https://www.youtube.com/watch?v=SdiwcHXR88I)

**BharatPrice takes this foundation further** — evolving from a single-platform listing tool into a comprehensive price intelligence and multi-platform commerce engine for India's 63M+ MSMEs, now powered entirely by AWS services (Amazon Bedrock, Amazon Q, Textract, and more).

---

## Market Research & Analysis

### The Indian Retail Landscape — Why This Problem Matters Now

| Metric | Value | Source |
|--------|-------|--------|
| Kirana stores in India | **12+ million** | IBEF, 2024 |
| MSMEs in India | **63+ million** | Ministry of MSME, 2024 |
| Unorganized retail share of total retail | **~80%** | EY India Retail Report, 2024 |
| India's total retail market size | **$950 billion** (2024) | IBEF |
| E-commerce market size (India) | **$112 billion** (2025 est.) | Bain & Company |
| ONDC sellers onboarded | **700,000+** (Early 2025) | PolicyCircle |
| Agmarknet mandis tracked | **3,000+** across India | data.gov.in |
| WhatsApp users in India | **500+ million** (largest market globally) | Meta, 2024 |
| Internet users in India | **900+ million** (projected 2025) | TRAI |
| Indian voice AI market | **$1.82 billion** (projected 2030) | TechArc |

### Competitive Landscape

| Existing Solution | What It Does | Gap BharatPrice Fills |
|---|---|---|
| **Agmarknet Portal** (Gov) | Raw mandi price tables | No AI insights, no forecasting, no alerts, no multilingual support |
| **Ninjacart / DeHaat** | Agri supply chain | Focused on supply chain logistics, not price intelligence for end sellers |
| **Udaan** | B2B commerce for kiranas | Closed ecosystem, does not provide cross-market intelligence or ONDC integration |
| **IndiaMART** | B2B marketplace | Lead generation only, no AI pricing, no listing automation |
| **PriceTracker tools** | E-commerce price tracking | Only track Amazon/Flipkart, do not cover mandis or government data |
| **BharatPrice (Ours)** | **End-to-end price intelligence + multi-platform listing + AI copilot** | **Combines government data, AI intelligence, multi-platform listing, voice support — all in one** |

### Key Market Insights from Research

1. **Price asymmetry is the #1 problem:** Small sellers consistently purchase at 15-30% above optimal prices due to lack of cross-mandi intelligence (RSIS International, 2025).
2. **ONDC is the future of Indian e-commerce:** Government is pushing ONDC to account for 25% of all e-commerce by 2030 (TreeLife, 2025). Very few tools help sellers list on ONDC.
3. **Vernacular voice is critical:** 70%+ of India's next billion internet users prefer non-English interfaces (TrueFan AI). Voice-first design is essential for Tier 2/3 adoption.
4. **Agentic AI is the next frontier:** McKinsey projects agentic commerce will be a $1 trillion opportunity by 2030. BharatPrice is one of the first to apply agentic AI to Indian market buying.
5. **Festival-driven demand:** Indian retail is heavily seasonal (Diwali, Holi, harvests). AI that factors in India's unique festival calendar provides a critical edge over generic solutions.
6. **Amazon Sambhav 2024 winner** ("WorldWise") won by solving multi-channel e-commerce problems with AI — BharatPrice takes this further with real-time price intelligence.

---

## Why AI is Essential for BharatPrice

AI is not an add-on in BharatPrice — it is the **core enabler** that makes this solution possible. Without AI, the following capabilities would be impossible or impractical:

### 1. Natural Language Price Intelligence (Amazon Bedrock)
**Without AI:** Sellers would need to manually query databases, read tables, and interpret charts — something most kirana owners cannot or will not do.
**With AI:** Sellers ask in plain Hindi: *"Kya aaj pyaaz khareedna chahiye?"* and get an instant, data-backed answer considering mandi prices, weather, and festival demand.

### 2. Automated Product Listing from Social Media (Amazon Bedrock + Textract)
**Without AI:** Sellers spend 30-60 minutes manually creating each product listing — writing titles, descriptions, and entering details.
**With AI:** Instagram post → OCR extracts price/details → Bedrock generates optimized listings for Amazon + ONDC in under 30 seconds. This is the foundation proven in our Amazon Sambhav 2024 project.

### 3. Agentic Supplier Negotiation (Amazon Bedrock Agents)
**Without AI:** Sellers call 3-5 suppliers, manually compare quotes, and negotiate one-by-one — time-consuming and inefficient.
**With AI:** An autonomous agent researches market prices, compares supplier options, and recommends the best deal with full reasoning — something impossible without multi-step AI reasoning.

### 4. Price Anomaly Detection (ML + Statistical Analysis)
**Without AI:** Price manipulation and hoarding go undetected across 3000+ mandis — no human team can monitor this scale.
**With AI:** Algorithms analyze millions of price points daily, detect statistical anomalies, cross-reference with supply data and festival calendars, and flag manipulation in real-time.

### 5. 22-Language Voice Support (Bhashini + Amazon Bedrock)
**Without AI:** Building support for 22 Indian languages would require massive manual translation teams.
**With AI:** Speech-to-text (Bhashini ASR), language understanding (Bedrock), and text-to-speech (Bhashini TTS) enable seamless multilingual support at near-zero marginal cost.

### 6. Demand Forecasting (Amazon Bedrock + Historical Analysis)
**Without AI:** Sellers rely on gut feeling and experience to predict demand — leading to 20-30% overstocking or stockout rates.
**With AI:** Combining historical price data, weather forecasts, festival calendars, and social media trends enables 7-14 day demand forecasting with measurable accuracy.

### AWS AI Services — Why Each One is Used

| AI Capability | AWS Service | Why This Service |
|---|---|---|
| **Foundation Model for pricing insights** | Amazon Bedrock (Claude/Nova) | Enterprise-grade LLMs with RAG; supports contextual data injection for factual responses |
| **Autonomous multi-step reasoning** | Amazon Bedrock Agents | ReAct-style agent orchestration for negotiation workflows; no other service supports this |
| **Text extraction from images** | Amazon Textract | Purpose-built OCR for documents, price tags, and receipts; higher accuracy than generic OCR |
| **Product identification from photos** | Amazon Rekognition | Pre-trained visual recognition models for shelf scanning and product categorization |
| **Personalized recommendations** | Amazon Personalize | User-specific pricing and product recommendations based on behavioral data |
| **Business intelligence chat** | Amazon Q | Enterprise copilot optimized for business questions with RAG over proprietary data |

---

## Hackathon Evaluation Criteria Alignment

This section maps how BharatPrice addresses each judging criterion:

### Ideation & Creativity — 30%

| Sub-Criterion (10% each) | How BharatPrice Addresses It |
|---|---|
| **Novelty of the idea** | First platform combining government mandi data + AI price intelligence + agentic negotiation + ONDC listing in one tool. No existing solution covers this full spectrum. |
| **Alignment with track & problem statement** | Directly addresses Track 01 "AI for Retail, Commerce & Market Intelligence" — price intelligence, demand forecasting, AI copilots for small businesses, market trend analysis. |
| **Solution uniqueness & relevance** | Unique combination of: (1) Agentic AI for supplier negotiation, (2) Bhashini integration for 22 Indian languages, (3) ONDC multi-platform listing from social media, (4) Price anomaly detection for market transparency. |

### Technical Aptness & Feasibility — 30%

| Aspect | How BharatPrice Addresses It |
|---|---|
| **Technical approach** | Serverless microservices on AWS (Lambda, DynamoDB, Bedrock, Textract, Q). Proven architecture patterns with clear component boundaries. |
| **Plausibility** | Core pipeline (Instagram → listing) already built and demonstrated at Amazon Sambhav 2024. All data sources are publicly available APIs. All AWS services are production-ready. |
| **Constraints acknowledged** | (1) Agmarknet API has daily updates, not real-time — mitigated with caching. (2) Bhashini has language coverage limits — prioritized top 10 languages. (3) ONDC is evolving — built generic adapter for schema changes. |

### Impact — 20%

| Aspect | How BharatPrice Addresses It |
|---|---|
| **Potential impact** | Targets 12M+ kirana stores and 63M+ MSMEs. Can reduce pricing errors by 15-30%, saving thousands of crores annually across India's retail sector. |
| **Clarity of beneficiaries** | 5 clearly defined user personas: Kirana owners, online sellers, agricultural traders, D2C brands, and street vendors. Each with specific pain points and measurable outcomes. |

### Business Feasibility — 20%

| Aspect | How BharatPrice Addresses It |
|---|---|
| **Go-to-market** | Phase 1: Free tool for price checking → builds user base. Phase 2: Freemium model with premium AI features (copilot, negotiator). Phase 3: B2B partnerships with kirana networks (e.g., Kirana Club has 600K+ members). |
| **Value proposition** | "Know the right price, list on any platform, negotiate like a pro — all in your language." Saves 5+ hours/week per seller. |
| **Sustainability** | Revenue streams: (1) Premium AI features subscription ₹199-499/month, (2) ONDC listing facilitation fees, (3) Supplier lead generation commissions, (4) Government partnerships for market transparency dashboards. |

---

### Target Users

| User Persona | Description | Key Pain Point |
|---|---|---|
| **Kirana Store Owner** | Runs a neighborhood grocery store, manages 500-2000 SKUs | Does not know if their purchase price is competitive or if prices will change |
| **Small Online Seller** | Sells on Amazon/Flipkart, wants to expand to ONDC | Manually creates listings, no multi-platform intelligence |
| **Agricultural Trader** | Buys from farmers, sells in mandi or to retailers | No cross-mandi price visibility, susceptible to price manipulation |
| **D2C Brand Owner** | Small brand selling directly to consumers | Lacks competitive pricing data, struggles with demand forecasting |
| **Street Vendor** | Sells perishable goods, very price-sensitive | No access to digital tools, needs voice/WhatsApp interface |

---

## Functional Requirements

### FR-1: Real-Time Mandi Price Dashboard

**Description:** Aggregate and display live commodity prices from 3000+ Indian agricultural markets (mandis) using the government's Agmarknet API.

#### User Stories

- **US-1.1:** As a kirana store owner, I want to see today's prices for vegetables and groceries across nearby mandis so that I can buy from the cheapest source.
  - *Acceptance Criteria:*
    - Dashboard shows prices for 200+ commodities from Agmarknet API
    - Prices update daily with min/max/modal price for each commodity
    - User can filter by state, district, market, and commodity
    - Price trends displayed as interactive time-series charts (7-day, 30-day, 90-day)

- **US-1.2:** As a trader, I want to compare prices across multiple mandis in different states so that I can identify arbitrage opportunities.
  - *Acceptance Criteria:*
    - Side-by-side comparison of up to 5 mandis for a selected commodity
    - Price difference percentage and potential margin shown
    - Map-based visualization of prices across India using color-coded heatmaps

- **US-1.3:** As a seller, I want to receive price alerts when a commodity crosses a target price so that I can act quickly.
  - *Acceptance Criteria:*
    - Users can set price thresholds (above/below) for specific commodities and markets
    - Alerts delivered via in-app notification, email, or WhatsApp
    - Alert history is viewable in the dashboard

### FR-2: AI-Powered Price Advisor

**Description:** An intelligent advisor powered by Amazon Bedrock that analyzes market data, competitor pricing, and seasonal patterns to recommend optimal pricing strategies.

#### User Stories

- **US-2.1:** As a seller, I want AI-generated pricing recommendations for my products so that I maximize my profit while staying competitive.
  - *Acceptance Criteria:*
    - AI considers mandi prices, competitor rates, demand trends, and seasonal calendar
    - Recommendations include suggested price, reasoning, and confidence score
    - Supports both retail and wholesale pricing recommendations

- **US-2.2:** As an agricultural trader, I want demand forecasts for the next 7-14 days so that I can plan my inventory purchases.
  - *Acceptance Criteria:*
    - Forecasts generated using historical mandi data, weather data, and festival calendar
    - Shows predicted price range with high/low/expected values
    - Accuracy metric displayed alongside predictions

- **US-2.3:** As a user, I want to ask pricing questions in natural language and get data-backed answers so that I don't need to analyze charts myself.
  - *Acceptance Criteria:*
    - Chat-based interface powered by Amazon Bedrock
    - Understands queries like "Should I stock up on onions this week?" or "What will tomato prices do next month?"
    - Responses cite actual data sources (mandi prices, trends, weather)

### FR-3: Smart Listing Generator (Social Media → Multi-Platform)

**Description:** Automatically extract product information from Instagram posts and generate optimized product listings for Amazon and ONDC.

#### User Stories

- **US-3.1:** As a social media seller, I want to convert my Instagram product posts into Amazon-ready listings automatically so that I save time.
  - *Acceptance Criteria:*
    - User provides Instagram post URL or uploads image
    - System extracts: product name, description, price, images using OCR (Amazon Textract) and AI (Amazon Bedrock)
    - Generates formatted listing with title, bullet points, description, and pricing

- **US-3.2:** As a seller, I want to publish my listing to ONDC (India's open commerce network) with one click so that I reach more customers.
  - *Acceptance Criteria:*
    - Generated listing can be pushed to ONDC catalog via ONDC Seller APIs
    - Listing follows ONDC schema requirements
    - Seller can review and edit before publishing

- **US-3.3:** As a seller, I want AI to suggest the optimal price for my listing based on market intelligence so that I'm competitively priced.
  - *Acceptance Criteria:*
    - AI cross-references extracted price with competitor data
    - Shows recommended price with justification
    - Considers platform-specific fees (Amazon vs ONDC) in recommendation

### FR-4: Snap & Compare (OCR-Based Price Intelligence)

**Description:** Sellers photograph any product or price tag and instantly get cross-market price comparisons.

#### User Stories

- **US-4.1:** As a kirana owner, I want to take a photo of a supplier's price list and instantly compare it with mandi prices so that I know if I'm getting a fair deal.
  - *Acceptance Criteria:*
    - Camera/upload interface captures the image
    - Amazon Textract extracts text and prices from the image
    - AI matches products to commodity database and returns comparison data
    - Shows: your price vs mandi average vs platform prices

- **US-4.2:** As a user, I want bulk price extraction from a supplier catalog image so that I can compare multiple items at once.
  - *Acceptance Criteria:*
    - Supports multi-item extraction from a single image
    - Results displayed in a comparison table
    - Option to export comparisons as CSV/PDF

### FR-5: Agentic Price Negotiator

**Description:** An autonomous AI agent powered by Amazon Bedrock Agents that negotiates procurement prices with suppliers on behalf of small sellers.

#### User Stories

- **US-5.1:** As a kirana store owner, I want an AI agent to find me the best deal from multiple suppliers so that I get the lowest procurement cost.
  - *Acceptance Criteria:*
    - User specifies: commodity, quantity, preferred delivery date, and max budget
    - Agent queries supplier database and available market data
    - Returns top 3 sourcing options with price, supplier rating, and estimated delivery
    - Agent can simulate negotiation rounds with reasoning displayed step-by-step

- **US-5.2:** As a seller, I want to see a transparency log of the agent's negotiation actions so that I trust the recommendations.
  - *Acceptance Criteria:*
    - Full action log showing: suppliers contacted, prices compared, reasoning at each step
    - User can set constraints (max price, preferred suppliers, geography)

### FR-6: Multilingual Voice Support (Bhashini Integration)

**Description:** Voice-based price queries in 22 Indian languages using India's government Bhashini API.

#### User Stories

- **US-6.1:** As a non-English-speaking seller, I want to ask price queries in my language (Hindi, Tamil, Telugu, etc.) and get responses in my language so that I can use the platform without barriers.
  - *Acceptance Criteria:*
    - Supports 22 Indian languages via Bhashini ASR (Automatic Speech Recognition) and TTS (Text-to-Speech)
    - Voice input converted to text → processed → response generated in same language
    - Works via web app microphone and WhatsApp voice notes

- **US-6.2:** As a vendor, I want voice-based alerts read out to me about price changes so that I don't need to read notifications.
  - *Acceptance Criteria:*
    - Price alerts delivered as audio in user's preferred language
    - Configurable through user profile settings

### FR-7: Price Anomaly Detection

**Description:** ML-powered monitoring system that detects suspicious price patterns, potential hoarding, or market manipulation across mandi data.

#### User Stories

- **US-7.1:** As a consumer advocate, I want to be alerted when commodity prices show manipulation patterns so that authorities can investigate.
  - *Acceptance Criteria:*
    - System analyzes daily prices across 3000+ mandis for statistical anomalies
    - Flags: sudden spikes with stable supply, price uniformity across distant mandis, pre-festival hoarding patterns
    - Generates anomaly reports with severity score and supporting data

- **US-7.2:** As a government official, I want access to a transparency dashboard showing market health indicators so that I can monitor fair pricing.
  - *Acceptance Criteria:*
    - Dashboard with market health score per region
    - Historical anomaly timeline
    - Exportable reports for regulatory use

### FR-8: AI Business Copilot (Amazon Q Integration)

**Description:** A personal AI business advisor for sellers, powered by Amazon Q, that provides daily actionable intelligence.

#### User Stories

- **US-8.1:** As a seller, I want a daily AI briefing on what actions to take today so that I make better business decisions.
  - *Acceptance Criteria:*
    - Daily notification with: restocking recommendations, pricing actions, demand alerts
    - Considers: current inventory (if connected), market trends, weather, upcoming festivals
    - Natural language summary: "Good morning! Onion prices dropped 12% — restock now. Holi is in 10 days, start stocking colors and sweets."

- **US-8.2:** As a seller, I want to ask business strategy questions and get data-backed advice so that I can grow my business.
  - *Acceptance Criteria:*
    - Conversational interface via Amazon Q
    - Supports questions like: "Should I start selling online?", "What new products should I add for monsoon season?"
    - Responses include relevant market data and reasoning

### FR-9: WhatsApp Bot Interface

**Description:** A WhatsApp-based conversational interface for sellers who prefer messaging.

#### User Stories

- **US-9.1:** As a kirana owner who is not tech-savvy, I want to get price information by just messaging on WhatsApp so that I don't need to learn a new app.
  - *Acceptance Criteria:*
    - Bot understands: "onion price in pune" → returns today's mandi prices
    - Supports text and voice note input (via Bhashini integration)
    - Can send price comparison images and charts as media messages

- **US-9.2:** As a seller, I want to list a product on ONDC by just sending a photo and description on WhatsApp so that listing is effortless.
  - *Acceptance Criteria:*
    - Send product image + caption → AI extracts details → creates draft listing
    - Seller confirms via WhatsApp reply → listing goes live on ONDC

---

## Non-Functional Requirements

### NFR-1: Performance
- Dashboard should load within 2 seconds on 4G connection
- AI responses should be generated within 5 seconds
- OCR processing should complete within 3 seconds per image

### NFR-2: Scalability
- Architecture must support 100K+ concurrent users
- Serverless backend (AWS Lambda) should auto-scale based on demand
- DynamoDB tables configured with on-demand capacity

### NFR-3: Security
- All API keys encrypted via AWS Secrets Manager
- User authentication via Amazon Cognito
- HTTPS enforced on all endpoints
- No real customer data stored — synthetic/demo data only for prototype

### NFR-4: Accessibility & Inclusivity
- Support for 22 Indian languages via Bhashini
- Voice-first design for low-literacy users
- WhatsApp as primary interface for Tier 2/3 users
- Mobile-responsive design (80%+ users expected on mobile)

### NFR-5: Reliability
- 99.9% uptime target using AWS managed services
- Graceful degradation if Agmarknet API is unavailable (show cached data)
- Error handling with user-friendly messages in regional languages

### NFR-6: Data Privacy
- No personally identifiable information (PII) stored beyond authentication
- All market data sourced from publicly available APIs
- Compliance with India's Digital Personal Data Protection Act, 2023

---

## Data Sources

| Source | Type | Usage |
|--------|------|-------|
| **Agmarknet API** (data.gov.in) | Government Open Data | Real-time mandi commodity prices |
| **Bhashini API** (bhashini.gov.in) | Government AI Service | Multilingual speech-to-text and text-to-speech |
| **ONDC APIs** | Open Commerce Protocol | Product listing and catalog management |
| **OpenWeather API** | Public API | Weather data for demand forecasting |
| **Indian Festival Calendar** | Public Dataset | Seasonal demand prediction |

---

## AWS Services Mapping

| Feature | AWS Service | Purpose |
|---------|-------------|---------|
| AI Price Advisor | **Amazon Bedrock** | Foundation model inference for pricing intelligence |
| Agentic Negotiator | **Amazon Bedrock Agents** | Autonomous multi-step AI agent workflows |
| Business Copilot | **Amazon Q** | Conversational business intelligence |
| OCR Engine | **Amazon Textract** | Extract text/prices from images |
| Product Detection | **Amazon Rekognition** | Identify products in shelf/catalog images |
| Recommendations | **Amazon Personalize** | Personalized product and pricing recommendations |
| Backend Compute | **AWS Lambda** | Serverless API handlers and data pipelines |
| Database | **Amazon DynamoDB** | Store market data, user profiles, listings |
| Object Storage | **Amazon S3** | Store images, documents, ML artifacts |
| Notifications | **Amazon SNS** | Push alerts via SMS, email, WhatsApp |
| Frontend Hosting | **AWS Amplify** | Host and deploy Next.js web application |
| Authentication | **Amazon Cognito** | User sign-up, sign-in, and access control |
| Monitoring | **Amazon CloudWatch** | Application monitoring and logging |
| Secrets | **AWS Secrets Manager** | Securely store API keys and credentials |
