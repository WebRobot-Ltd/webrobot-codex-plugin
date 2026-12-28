# Extraction recipes

Part of the `webrobot-pipeline` skill: its rules (positional args, plain HTTP, compliance) apply here too.

## Documents / PDF extraction

Fetching a PDF (or docx/xlsx) URL is transparent: the engine detects the content type and parses it into XHTML, so you pull text with the same `extract` stage.

```yaml
# single PDF
- stage: fetch
  args: ['<pdf-url>']
- stage: extract
  args: [ {selector: "body", method: text, as: doc_text} ]

# an index page → many .pdf links, all HTTP
- stage: wgetExplore            # check getStage for exact args
  args: ['<listing page address>', 'a[href$=".pdf"]', 1]
- stage: wgetJoin
  args: ['a[href$=".pdf"]']
- stage: extract
  args: [ {selector: "body", method: text, as: doc_text} ]
```


## Forum thread → one row per comment → sentiment

```yaml
pipeline:
  - stage: fetch
    args: ["https://forum.example.com/thread/12345"]
  - stage: intelligentFlatSelect                  # segmentation prompt, extraction prompt, prefix
    args:
      - "each user comment block on this forum thread"
      - "author name as author, comment text as text, post timestamp ISO-8601 as post_timestamp, permalink as post_url"
      - "c_"
  - stage: sentiment_analyze
    args: ["c_text", "default", 4000]
```

When the catalog has a recipe with `detail_segment` for the forum, prefer the deterministic `flatSelect` form over `intelligentFlatSelect`.

## LLM-assisted navigation when selectors are unknown

- **`intelligentWgetExplore`** `["next page link", <max hops>]` infers the pagination selector over HTTP; **`intelligentWgetJoin`** `["product detail link", "none", <max items>]` infers and follows the item links. Then `iextract`.
- Site search: use the results URL with the query in it (see the recipe's `search`); scripted typing in the page is not available here.
