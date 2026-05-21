[AI Serp Intent Extractor   Search Intent Classifier](https://apify.com/trovevault/ai-serp-intent-extractor---search-intent-classifier?fpr=data)

# AI SERP Intent Extractor – Free Search Intent Classifier

Scrape Google SERPs and instantly classify **search intent** — no API key, no paid services, completely free. Enter any keyword (or list of keywords) and get structured intent data ready for SEO content strategy, keyword research, and SEO pipelines.

**100% free to run. No external API keys required.**

---

## What is Search Intent? Why does it matter?

Search intent (also called **keyword intent** or **user intent**) is the primary goal a user has when typing a query into Google. Understanding it is the foundation of modern SEO:

- **Informational** – User wants to learn ("how to lose weight", "what is SEO")
- **Transactional** – User wants to buy or take action ("buy iPhone 15", "download Spotify")
- **Commercial** – User is researching before buying ("best robot vacuum", "dyson vs shark review")
- **Navigational** – User wants a specific site ("facebook login", "netflix homepage")
- **Local** – User wants nearby businesses ("coffee shop near me", "plumber in London")
- **Comparative** – User compares options ("mac vs windows", "alternatives to Salesforce")

Matching your content type to search intent is the #1 ranking factor Google uses beyond technical SEO.

---

## What does AI SERP Intent Extractor do?

For each keyword you provide, the actor:

1. **Scrapes the Google SERP** — fetches top organic results and detects SERP features (featured snippets, shopping results, People Also Ask, local pack, and more)
2. **Classifies intent** — analyses keyword signals, SERP features, and result domain patterns to classify intent with a confidence score — no AI API needed
3. **Maps to funnel stage** — tags each keyword as top-funnel, mid-funnel, or bottom-funnel
4. **Recommends content types** — tells you what content to create (review, comparison, how-to, product page, etc.)
5. **Returns structured JSON** — ready to export to Google Sheets, Airtable, your CMS, or any SEO workflow

---

## What data does AI SERP Intent Extractor return?

| Intent analysis | SERP intelligence | Content guidance |
| --- | --- | --- |
| 🎯 Intent classification | 🔍 SERP features detected | 📝 Recommended content types |
| 📊 Confidence score (0–1) | 🏆 Top 5 organic results | 📐 Funnel stage |
| 💬 Classification reasoning | 🔗 Result URLs & snippets | — |
| 🗓️ Scrape timestamp | 🌐 SERP URL | — |

---

## What can I do with search intent data?

### SEO agencies and consultants

Automate search intent analysis for client keyword lists. Build content briefs faster by knowing exactly what type of content Google rewards for each keyword — without paying per-query AI costs. Run the actor on a **full keyword list export** from Ahrefs or SEMrush and enrich every keyword with intent classification in a single batch.

### SaaS SEO platforms

Enrich your keyword database with intent signals. Add a new dimension to keyword research tools with structured, rule-based intent data at scale and zero marginal cost.

### Content marketing teams

Prioritize your content calendar based on funnel stage. Focus bottom-funnel transactional keywords for revenue impact, top-funnel informational for awareness. Schedule the actor **monthly** to detect intent shifts as Google updates its algorithm.

### E-commerce and product teams

Identify transactional and commercial keywords to optimise product pages and category pages for maximum conversion. Map which keywords deserve a product page vs. a comparison article vs. a how-to guide.

### PPC and paid search teams

Understand organic intent before bidding. Align ad copy and landing pages with the dominant search intent for better Quality Scores and lower CPCs.

---

## Why use AI SERP Intent Extractor instead of alternatives?

| Feature | Semrush / Ahrefs / Mangools | AI SERP Intent Extractor |
| --- | --- | --- |
| Search intent classification | Available (paid tier only) | Free — no subscription |
| SERP feature detection | Limited to specific features | 9 SERP features detected |
| Confidence score | Not available | 0–1 score per keyword |
| Classification reasoning | Not available | Plain-language explanation per keyword |
| Export formats | Web UI only | JSON, CSV, Excel |
| API access | Paid API keys required | Apify API — no extra cost |
| Batch processing | Limited on free plans | Unlimited keywords per run |

---

## How much will it cost?

AI SERP Intent Extractor uses CheerioCrawler — fast HTTP scraping with built-in delays.

**Typical costs:**

- 10 keywords: < $0.01
- 100 keywords: < $0.05
- 1,000 keywords: < $0.40

**Cost tips:**

- Enable Apify Proxy (Residential) for large batches to avoid Google CAPTCHA blocks
- Run without proxy for initial testing on small keyword sets — most small batches work without it

See the [Apify pricing page](https://apify.com/pricing) for full pricing details.

---

## How does AI SERP Intent Extractor work?

Intent is classified using **three signal layers** — no external AI API required:

### Layer 1 — Keyword signals

Detects intent-bearing words and phrases directly in the keyword:

- Transactional: `buy`, `order`, `price`, `deal`, `checkout`, `subscribe`
- Commercial: `best`, `top`, `review`, `vs`, `compare`, `worth it`
- Informational: `how to`, `what is`, `guide`, `tutorial`, `tips`
- Local: `near me`, `open now`, `directions`, `in [city]`
- Navigational: `login`, `official site`, brand names, `.com`
- Comparative: `vs`, `alternative`, `or`, `better than`

### Layer 2 — SERP feature signals

Each detected feature adjusts the intent score:

- Shopping results → transactional
- Local pack → local
- Featured snippet + People Also Ask → informational
- Sitelinks → navigational
- Paid ads → transactional

### Layer 3 — Organic result domain patterns

Analyses domains and titles of the top 5 organic results:

- Amazon, eBay, Walmart → transactional
- Wikipedia, WikiHow, Reddit → informational
- Wirecutter, PCMag, G2 → commercial
- Map listings, review sites → local

---

## SERP features detected

The actor automatically detects and reports which SERP features are present for each keyword:

- `featured_snippet` — Position zero answer box
- `shopping` — Google Shopping product listings
- `people_also_ask` — Related questions accordion
- `local_pack` — Google Maps / local business results
- `knowledge_panel` — Wikipedia-style info panel
- `video_results` — YouTube / video carousels
- `image_results` — Image pack in SERP
- `paid_ads` — Presence of Google Ads
- `sitelinks` — Brand sitelinks

---

## Output example

```
{
    "keyword": "best robot vacuum cleaner",
    "intent": "commercial",
    "intent_confidence": 0.87,
    "funnel_stage": "mid-funnel",
    "content_type": ["review", "comparison", "list"],
    "serp_features": ["featured_snippet", "shopping", "people_also_ask"],
    "reasoning": "Keyword contains research signals ('best', 'review', 'vs') and SERP shows review/comparison pages. User is evaluating options before buying.",
    "organic_results": [
        {
            "position": 1,
            "title": "The 8 Best Robot Vacuums of 2024 – Reviewed",
            "url": "https://example.com/best-robot-vacuums",
            "snippet": "We tested 40+ robot vacuums to find the best for every home..."
        }
    ],
    "serp_url": "https://www.google.com/search?q=best+robot+vacuum+cleaner&hl=en&gl=us",
    "scraped_at": "2024-01-15T10:30:00.000Z"
}
```

---

## Input parameters

| Parameter | Required | Default | Description |
| --- | --- | --- | --- |
| **Keywords** | Yes | — | One or more search keywords to analyze |
| **Language** | No | English | Google search language |
| **Country** | No | United States | Google country market |

---

## Integrations

Connect your results to any tool via [Apify integrations](https://apify.com/integrations):

- **Google Sheets** — export intent analysis to spreadsheets
- **Airtable** — build a keyword intent database
- **Make (Integromat)** / **Zapier** — trigger workflows based on intent classification
- **Slack** — send keyword reports to your team
- **REST API** — pull results into your own SEO platform

---

## Frequently asked questions

**What's the difference between Informational, Commercial, and Transactional intent?**
Informational = user wants to learn. Commercial = user is comparing options before buying. Transactional = user is ready to buy or take action. Matching your content format to intent is how you rank.

**How accurate is the classification?**
The three-layer rule engine (keyword signals + SERP features + domain patterns) achieves high accuracy on clear-intent keywords. Edge cases and ambiguous queries return a lower `intent_confidence` score — use that as a signal to review manually.

**Can I analyze keywords in languages other than English?**
Yes. Set the **Language** and **Country** parameters to get localized Google results. The keyword signal layer is pattern-based and works across Latin-script languages. Non-Latin languages (Japanese, Arabic, etc.) rely more heavily on SERP feature and domain signals.

**What if Google blocks the scraper?**
For large batches (100+ keywords), enable Apify Proxy (Residential group) in the proxy configuration. Built-in polite delays (2–4 seconds per request) prevent most rate limiting on small batches.

**Can I use the output to build content briefs?**
Yes. The `content_type` field tells you what format Google rewards for each keyword (review, comparison, how-to, product page, list). The `funnel_stage` tells you where to prioritise it in your content calendar.

**How do I track intent changes over time?**
Schedule the actor to run **monthly** on your target keyword list. Compare `intent` and `serp_features` across runs to detect algorithm shifts — Google occasionally reclassifies intent for competitive keywords.

**Can I use AI SERP Intent Extractor via the Apify API?**
Yes. Use the [Run Actor](https://docs.apify.com/api/v2#/reference/actors/run-collection/run-actor) endpoint with your actor ID and input JSON. Combine with webhooks to enrich your keyword research pipeline automatically.

**Can I use AI SERP Intent Extractor through an MCP Server?**
Yes. Via the [Apify MCP server](https://mcp.apify.com), you can call this actor from any MCP-compatible AI assistant (Claude, ChatGPT, etc.) to classify search intent directly from a conversation.

**Is scraping Google SERPs legal?**
This actor fetches only the publicly visible Google search results page — the same content any browser sees. Scraping public web pages is generally permitted under major jurisdictions. Use responsibly and respect Google's terms of service for large-scale automated use.

---

## Related actors

| Actor | Description |
| --- | --- |
| [Competitor Intelligence Scraper](https://apify.com/trovevault/competitor-intelligence-scraper---funnel-pricing-conversion) | Map competitor funnels, pricing strategies, and conversion tactics — use alongside SERP intent data to build a complete content + conversion strategy |
| [Product Listing SEO Auditor](https://apify.com/trovevault/product-listing-seo-auditor) | Audit Shopify, Etsy, WooCommerce, and Amazon listings for SEO quality — apply intent insights to optimise your own product pages |
| [Shopify Products Scraper](https://apify.com/trovevault/shopify-products-scraper) | Scrape every product from any Shopify store — combine with intent data to map competitor products to search demand |

---

## Your feedback

Found a bug or have a feature request? [Open an issue](https://github.com/apify/apify-community/issues) or contact us through the Apify platform. Your feedback helps improve this actor for everyone.

*Built by [trovevault](https://apify.com/trovevault) · Built with [Apify SDK](https://docs.apify.com/sdk/js/) and [Crawlee](https://crawlee.dev/)*