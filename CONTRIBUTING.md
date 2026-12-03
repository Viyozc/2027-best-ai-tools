# Contributing

Thank you for helping keep **2027 Best AI Tools** accurate and useful.

## What we accept

- **Mainstream AI tools** with a clear AI feature (chat, generation, copilot, transcription, RAG, agents, etc.).
- **Factual one-line descriptions** based on the product’s own site or documentation.
- **Working official URLs** (homepage or primary product page, not unofficial mirrors).

## What we do not accept

- Pay-to-play placement, invented rankings, or “#1” claims without a citable source.
- Tools that are not meaningfully AI-assisted in the category you place them in.
- Affiliate-only landing pages, scraper sites, or broken links.
- Unverified pricing, user counts, or award language.

## Honest categorization

If a product is a calculator, game, checklist, or fan site without a core AI workflow, put it in **Also from us — other free tools** (or propose a new honestly named section). Do not label those as AI tools.

## How to submit a change

1. Fork the repository and edit `README.md` and, if applicable, `data/catalog.json` (keep them in sync).
2. Verify the official URL loads (HTTP 200 in a browser; automated 403 bots are OK if the site is live).
3. Open a pull request with:
   - Tool name and URL
   - Category
   - One-line description (English)
   - Date you checked the link

## Style

- Use sentence case in descriptions.
- Prefer the vendor’s product name.
- Mark maintainer-owned entries with `Maintainer` in the JSON file; in README they appear inline in the matching category.

## Repository metadata (maintainers)

If you have repo admin rights, set the public description and topics in GitHub Settings → General, or run:

```bash
gh repo edit Viyozc/2027-best-ai-tools \
  --description "A curated, factual list of mainstream AI tools for 2027 — grouped by category, with verified links. Not sponsored rankings." \
  --add-topic ai --add-topic artificial-intelligence --add-topic awesome-list \
  --add-topic awesome --add-topic tools --add-topic curated-list \
  --add-topic llm --add-topic productivity --add-topic machine-learning
```