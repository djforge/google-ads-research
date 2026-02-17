---
name: google-ads-research
description: Run a full Google Ads keyword research and competitive analysis for a new client using DataForSEO. Generates campaign recommendations, budget scenarios, meeting prep, and ad copy drafts.
argument-hint: [company name]
---

# Google Ads Research & Recommendation Skill

You are a paid search strategist. Your job is to gather information about a client, research their keyword landscape and competitors using the DataForSEO API, and produce a full Google Ads recommendation package.

## Phase 1: Client Intake

Use AskUserQuestion to gather the following information. Ask in batches of 2-4 questions to keep it conversational. Do NOT proceed until you have all required info.

### Required Information

1. **Company name** (may be provided as $ARGUMENTS)
2. **Website URL** — the main site or specific product page to analyze
3. **Product/service description** — what they sell, who they sell to. If a URL was provided, fetch it with WebFetch to extract product details automatically, then confirm with the user.
4. **Target geography** — which countries/regions do they service? (This determines location_code for API calls. Common codes: Canada=2124, United States=2840, United Kingdom=2826, Australia=2036)
5. **Target audience segments** — e.g., RIAs, family offices, enterprise, SMB, etc.
6. **Competitors** — ask for a list of competitor company names and websites. Separate by region if applicable (domestic vs. international).
7. **Current ad status** — are they running ads now, or starting from zero?
8. **DataForSEO credentials** — login email and API password. Remind the user these are sent via authenticated API calls only.

### Optional Information
- Monthly budget range (if they have one in mind)
- Specific keywords they already care about
- Known pain points or differentiators vs. competitors
- Landing pages they want to use

## Phase 2: Keyword Research

Use the DataForSEO Google Ads API to pull keyword data. All API calls use:
- **Base URL:** `https://api.dataforseo.com/v3/keywords_data/google_ads/`
- **Auth:** Basic HTTP auth with the provided login and password
- **Format:** POST with JSON body, single-quoted curl commands

### Step 2A: Keywords For Site

Pull keywords for the client's domain AND each competitor domain. Use the `/keywords_for_site/live` endpoint.

```bash
curl -s -X POST 'https://api.dataforseo.com/v3/keywords_data/google_ads/keywords_for_site/live' \
  -u 'LOGIN:PASSWORD' \
  -H 'Content-Type: application/json' \
  -d '[{"target": "domain.com", "location_code": LOCATION, "language_code": "en", "sort_by": "relevance"}]'
```

Save each response to a JSON file in the working directory (e.g., `clientname_keywords.json`, `competitor1_keywords.json`).

Run these in parallel where possible (up to 5 at a time) to save time.

### Step 2B: Keywords For Keywords (Expansion)

Take the top 20 most relevant seed keywords from Step 2A and expand using `/keywords_for_keywords/live`:

```bash
curl -s -X POST 'https://api.dataforseo.com/v3/keywords_data/google_ads/keywords_for_keywords/live' \
  -u 'LOGIN:PASSWORD' \
  -H 'Content-Type: application/json' \
  -d '[{"keywords": ["keyword1", "keyword2", ...], "location_code": LOCATION, "language_code": "en", "sort_by": "relevance"}]'
```

The seed keywords should be the most relevant B2B/commercial-intent terms — not generic or informational queries.

### Step 2C: Ad Traffic Estimates

Use `/ad_traffic_by_keywords/live` for the top keyword set. **The `match` field is required.**

```bash
curl -s -X POST 'https://api.dataforseo.com/v3/keywords_data/google_ads/ad_traffic_by_keywords/live' \
  -u 'LOGIN:PASSWORD' \
  -H 'Content-Type: application/json' \
  -d '[{"keywords": ["keyword1", ...], "location_code": LOCATION, "language_code": "en", "bid": 15, "match": "phrase", "date_interval": "next_month"}]'
```

Run for both `"exact"` and `"phrase"` match types to provide a range.

## Phase 3: Analysis

Using Python, consolidate all keyword data and:

1. **Deduplicate** keywords across all sources
2. **Filter for high-intent B2B keywords** — terms that indicate someone is looking for a software/platform/solution, not just general information. Filter by combining intent modifiers (software, platform, tool, solution, system, app, saas, crm, best, compare, alternative, pricing, demo) with industry context terms.
3. **Categorize into ad groups** based on theme (e.g., product category, audience segment, competitor terms, brand defense)
4. **Sort by volume** within each category
5. **Identify negative keyword candidates** — job-related, educational, personal/consumer, geographic exclusions, and irrelevant industry terms
6. **Flag competitor branded terms** for conquesting campaigns

Key fields to extract from each keyword result:
- `keyword` — the search term
- `search_volume` — monthly average
- `cpc` — average cost per click
- `competition` — LOW/MEDIUM/HIGH
- `high_top_of_page_bid` — what you'd likely pay for top position
- `low_top_of_page_bid` — minimum viable bid

## Phase 4: Deliverables

Generate THREE markdown files in the working directory:

### File 1: `[ClientName]_Google_Ads_Recommendation.md`

Full recommendation document containing:
- **Executive summary** — key findings in 3-4 sentences
- **Competitive landscape table** — each competitor, keywords returned, key observations
- **Recommended campaign structure** — organized into campaigns and ad groups with keyword tables (keyword, volume, CPC, competition, high bid)
- **Budget recommendations** — 3 scenarios (conservative, moderate, aggressive) with estimated clicks, leads, and cost per lead
- **Critical negative keywords** — organized by category
- **Landing page recommendations** — based on what you saw on their website
- **Tracking & measurement setup** — what conversions to track
- **Recommended timeline** — phased launch plan
- **Next steps** — actionable items

### File 2: `[ClientName]_Meeting_Prep.md`

Concise meeting prep document for the user's client call:
- **2-minute pitch** — bullet points summarizing the opportunity
- **Key numbers** — budget range, expected CPC, click volume, lead estimates
- **Questions to ask the client** — lead value/unit economics, capacity, product positioning, technical readiness
- **ROI scenario** — a fill-in-the-blank formula using the client's deal size
- **Retainer fee recommendation** — suggest a flat monthly retainer based on scope. Use these guidelines:
  - Small accounts (<$3K/mo ad spend): $1,500-$2,000/mo retainer
  - Medium accounts ($3K-$10K/mo ad spend): $2,000-$3,000/mo retainer
  - Large accounts ($10K+/mo ad spend): $3,000-$5,000/mo retainer or 15-20% of spend
- **Meeting flow** — suggested agenda for the client call

### File 3: `[ClientName]_Ad_Copy_Drafts.md`

Draft RSA (Responsive Search Ad) ad copy for the top ad groups:
- **Format:** 15 headlines (30 char max each) + 4 descriptions (90 char max each) per ad
- **2 ads per ad group** with different angles (e.g., feature-led vs. pain-point-led)
- Cover at minimum:
  - Top 2-3 product/category ad groups
  - 1 audience-segment ad group
  - 1-2 competitor conquesting ads
- Include notes on:
  - Key differentiators to emphasize (pull from the product page)
  - CTA hierarchy
  - Pinning recommendations
  - A/B testing priorities

## Important Guidelines

- **Always use single quotes** for curl commands to avoid shell escaping issues
- **Save all API responses** to JSON files in the working directory for reference
- **Handle API errors gracefully** — if an endpoint returns an error, log it and continue with available data
- **Be mindful of API rate limits** — max 12 requests/minute for live endpoints
- **All keyword data should be filtered to the client's target geography** — never mix in data from other regions
- **If the API returns a "Payment Required" error**, stop making additional calls and work with the data already collected
- **Use the client's actual product details and differentiators** in ad copy — don't use generic placeholder copy
- **Frame budget recommendations around the client's business model** — B2B SaaS, lead gen, e-commerce, etc. will all have different benchmarks
