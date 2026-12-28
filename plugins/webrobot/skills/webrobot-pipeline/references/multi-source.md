# Multi-source pipelines

Part of the `webrobot-pipeline` skill: its rules (positional args, HTTP first, compliance) apply here too.

## Multi-source pipelines (`sources:` + `match:`)

**Preferred form for any comparison or merge across several sources** (price comparison, catalogue vs competitors, listings from several portals): ONE pipeline with `sources:` + a common tail + `match:`. Do not run separate jobs and join their outputs afterwards.

Each `sources.<name>` is its own mini `pipeline:`; rows are tagged with a **`source`** column (the map key) and unioned; the top-level `pipeline:` runs on the union; `match:` groups rows by key. **`sources:` is a MAP, not a list** (a list fails with `MismatchedInputException ... ["sources"]`). Use `match: key:` (NOT `on:`, which YAML 1.1 turns into a boolean). `match:` is a top-level block, not a stage: don't look for it in the catalog.

- **Match on a NORMALIZED code, never the raw title** (retailers phrase titles differently).
- The platform adds the `source` column: never write `'x' AS source` inside a source's pipeline (a second `source` column fails with AMBIGUOUS_REFERENCE), and **keep `source` in every tail `SELECT`** (`SELECT *, …` or `SELECT source, …`): `match:` counts sources by it.
- Known issue: after the union, `transformRow` LLM stages such as `sentiment` may read empty text. Run them **inside each source's `pipeline:`**, before the union.
- **`sql_query` goes only at the END of a pipeline** (the common tail, or the end of a source's own `pipeline:`), never before a stage that fetches (`fetch`/`wget`/`*Join`/`*Explore`): it rebuilds rows with only the selected columns, so the fetched pages are dropped and a later `$url` fetch gets nothing. To fetch a list of URLs, filter the file first and `load_csv` it.

## Recipe: compare a customer's catalogue with competitors (price intelligence)

The customer's own products come from **their own system** (a file or export they provide) — never collect the customer's own shop. Competitors come from the **source catalog**.

1. Load the catalogue as a dataset: `uploadDatasetJson(name="my_catalogue", filename="catalogue.csv", dataset_type="input", content="sku,name,price\n...")` → `filePath`.
2. `catalogSources(domain=...)` for each competitor; check `legal_status`; build each source from its `selectors` recipe with the catalog's fetch method (`wget`, or `resilientFetch` for a `browser` source). Point it at the **category/listing page** the user names; more pages = one source per site with the explore stage that follows the next-page link.
3. One multi-source pipeline: the catalogue is just another source (`load_csv`); every source ends with the same text columns `name`, `url`, `price`; a common `sql_query` tail derives the same normalized key everywhere; `match:` builds one row per key with the offers of every source.
4. The key decides everything: "Barolo DOCG 2022 Prunotto 0,75 ℓ", "Barolo Prunotto" and "Barolo DOCG 2022 Prunotto" must meet. Removing only spaces and punctuation is NOT enough (digits and "ℓ" stay). Use distinctive words only: lowercase, letters only, drop the category's generic words, and keep the field that must match (e.g. the vintage) as a separate suffix:
   ```sql
   SELECT source, name, url, price_eur, vintage,
          concat(regexp_replace(
                   regexp_replace(translate(lower(name), 'àáâäèéêëìíîïòóôöùúûü', 'aaaaeeeeiiiioooouuuu'),
                                  '\\b(barolo|docg|doc|riserva|anni|anno|magnum|cassetta|legno|cl|ml|lt|l)\\b', ' '),
                   '[^a-z]+', ''),
                 '|', coalesce(vintage, '')) AS match_key
   FROM (SELECT DISTINCT source, name, url,
                CAST(regexp_replace(CASE WHEN price LIKE '%,%' THEN replace(replace(price, '.', ''), ',', '.') ELSE price END,
                                    '[^0-9.]', '') AS DOUBLE) AS price_eur,
                coalesce(nullif(regexp_extract(name, '(19|20)[0-9]{2}', 0), ''),
                         nullif(regexp_extract(url, '(19|20)[0-9]{2}', 0), '')) AS vintage
         FROM df)
   ```
   then `match: { key: match_key, collect: [source, name, price_eur, vintage, url], min_sources: 2 }`. Before running, check that two sample names from DIFFERENT sources give the same key. The price parsing handles both `1.234,50 €` and `€1234.50`; fields one source lacks stay as columns, not in the key.
5. Run it, read the table with `queryDatasetByTask`, propose price changes, and let the user apply them in their own system.

```yaml
sources:
  catalogue:
    pipeline:
      - { stage: load_csv, args: [{ path: "<filePath from uploadDatasetJson>", header: "true" }] }
  competitor_a:
    pipeline:
      - { stage: wget, args: ["https://competitor-a.example/category/barolo"] }
      - { stage: flatSelect, args: [".product-item", [ {selector: ".product-name", method: text, as: name},
                                                       {selector: ".price", method: text, as: price},
                                                       {selector: "a.product-link", method: "attr:href", as: url} ]] }
  # … one source per competitor, built the same way from its catalog recipe
pipeline:
  - stage: sql_query
    args: ["<the key SQL above>"]
match: { key: match_key, collect: [source, name, price_eur, vintage, url], min_sources: 2 }
output: { format: parquet, mode: overwrite, path: "${OUTPUT_PARQUET_PATH}" }
```
