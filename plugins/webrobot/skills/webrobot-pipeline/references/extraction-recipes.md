# Extraction recipes

Part of the `webrobot-pipeline` skill: its rules (positional args, HTTP first, compliance) apply here too.

## Documents / PDF extraction: use `wget`, not the browser

Fetching a PDF (or docx/xlsx) URL is transparent: the engine detects the content type and parses it into XHTML, so you pull text with the same `extract` stage.

```yaml
# single PDF
- stage: wget
  args: ['<pdf-url>']
- stage: extract
  args: [ {selector: "body", method: text, as: doc_text} ]

# an index page → many .pdf links, all HTTP
- stage: wgetExplore            # check getStage for exact args
  args: ['<index-url>', 'a[href$=".pdf"]', 1]
- stage: wgetJoin
  args: ['a[href$=".pdf"]']
- stage: extract
  args: [ {selector: "body", method: text, as: doc_text} ]
```

## Forum thread → one row per comment → sentiment

```yaml
pipeline:
  - stage: wget
    args: ["https://forum.example.com/thread/12345"]
  - stage: intelligentFlatSelect                  # segmentation prompt, extraction prompt, prefix
    args:
      - "each user comment block on this forum thread"
      - "author username as author, comment text as text, post timestamp ISO-8601 as post_timestamp, permalink as post_url"
      - "c_"
  - stage: sentiment_analyze
    args: ["c_text", "default", 4000]
output: { format: parquet, mode: overwrite, path: "${OUTPUT_PARQUET_PATH}" }
```

When the catalog has a recipe with `detail_segment` for the forum, prefer the deterministic `flatSelect` form over `intelligentFlatSelect`.

## LLM-assisted navigation when selectors are unknown

- **`intelligentWgetExplore`** `["next page link", <max hops>]` infers the pagination selector over HTTP; **`intelligentWgetJoin`** `["product detail link", "none", <max items>]` infers and follows the item links. Then `iextract`.
- Site search: use the results URL with the query in it when there is one; otherwise drive the search box (below).

## LLM-driven e-commerce flow: fetch + auto_internal_search → intelligentExplore → intelligentJoin → iextract

Use when CSS selectors are unknown or brittle.

**Internal search is an action, not a stage.** `auto_internal_search:` on `fetch` builds `Visit(url) → InternalSearchAction(query, prompt) → Snapshot()`. There is no `internalSearch` or `intelligentAction` stage, and `internalSearch` is NOT a registered action factory: `- action: internalSearch` in a manual trace fails the whole pipeline ("ActionFactory 'internalSearch' not found"). For a manual trace use registry actions (`input`, `click`, `waitforselector`, `wait`, `scroll`, ...):

```yaml
- stage: fetch
  args:
    - "https://shop.example.com/"
    - - { action: input, args: ["input[type=search]", "pikachu"] }
      - { action: click, args: ["button[type=submit]"] }
      - { action: waitforselector, args: [".results .product-card"] }
```

`wget` upstream of a search action fails with "No current page available" (no live DOM).

- **`intelligentExplore`** `["next page link", <max hops>]`: picks the row whose URL looks like a results page and lets the LLM infer the pagination selector. Run it AFTER the search fetch, or it infers footer/menu links from the homepage.
- **`intelligentJoin`** `["product detail link", "none", <max items>]`: infers the item-link selector and follows each (2nd arg is an action prompt, e.g. "click product link" for tab/button flows).
- Split form: `inferNavigationSelector` / `inferJoinSelector` / `inferSelector` write `_nav_selector` / `_join_selector` / `_inferred_selector` columns for downstream `$`-references.

```yaml
pipeline:
  - stage: fetch
    args:
      - "https://shop.example.com/"
      - auto_internal_search: { query: "pikachu", prompt: "Find the product search input in the site header and submit" }
  - stage: intelligentExplore
    args: ["next page link", 2]
  - stage: intelligentJoin
    args: ["product detail link", "none", 10]
  - stage: iextract
    args:
      - "product name as name, price (with currency) as price, stock status as stock, image URL as image_url"
      - "prod_"
output: { format: parquet, mode: overwrite, path: "${OUTPUT_PARQUET_PATH}" }
```

Cost ladder: `auto_internal_search` (LLM resolves selectors only) and `intelligentExplore`/`intelligentJoin` (one selector each) are cheap; `browser_use` is a full agent and costly.

## Bookmakers / odds extraction

- **Odds are lazy-loaded**: the fetch/visit trace MUST click the market/accordion and `waitForSelector` the odds container BEFORE extraction.
- **Align names**: emit a consistent `event` column and per-outcome odds columns so `oddsNormalize` / `surebetFinder` / `sql_query` can group by event + outcome.
- **Default scope**: only the most popular market (match winner / 1X2 / moneyline) unless asked otherwise.
- **Multi-source by default**: arbitrage needs ≥2 books, so build a `sources:` map (one per bookmaker), then union + `surebetFinder`, even if the user names one site. The validator checks one source at a time; that is not a reason to author single-source.

`oddsSelect` produces one row per outcome per market (all selectors supplied up front). Args (re-check `getStage`): `markets` (required) `[{label, sectionSelector, rowSelector, fields:[{selector, method, as}]}]` (`rowSelector` relative to `sectionSelector`, fields relative to each row; `label` → `market_type` column) and optional `enabled` (subset of labels). Rows without non-empty `selection` and `odds` are dropped. `wizardInferOddsStructure_1` can infer the structure from a section's HTML.

```yaml
- stage: fetch
  args:
  - https://<bookmaker>/event/...
  - - {action: click, selector: '.market-accordion'}
    - {action: waitForSelector, selector: '.market .outcome'}
- stage: oddsSelect
  args:
  - markets:
    - label: "Match Winner"
      sectionSelector: ".market[data-market='1x2']"
      rowSelector: ".outcome"
      fields:
      - {selector: ".name", method: text, as: selection}
      - {selector: ".price", method: text, as: odds}
    enabled: ["Match Winner"]
```
