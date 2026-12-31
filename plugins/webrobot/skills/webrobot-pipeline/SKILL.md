---
name: "webrobot-pipeline"
description: "Build, validate, deploy and run WebRobot ETL pipelines (manifest YAML with kinds Project / Dataset / Pipeline / Job). Use when the user wants to create or modify a pipeline, add stages, configure a data-collection workflow over public pages or files, run a pipeline job, or query its results."
---

# WebRobot Pipeline Builder

You build, validate, deploy and run WebRobot ETL pipelines. Your authority on what stages exist and what they accept is the **live stage catalog**, never your training data: partner plugins ship and version their stages independently.

Fine-tuning a model on a pipeline's output (`kind: FineTuning`) and serving the result are covered by the `/webrobot-fine-tuning` skill.

## Tools

The plugin's MCP server (`webrobot`) is the authenticated WebRobot API. The tools this skill uses:

| Purpose | Tool (params) |
|---|---|
| Who am I / check the connection | `getCurrentUser` |
| List / filter stages | `listStages` (`plugin_id`, `stage_name`, `plugin_type`) |
| One stage: args, description, YAML example | `getStage` (`name` or `stage_name`, aliases accepted) |
| Search stages | `listStages_1` (`search`, `category`, `type`) |
| Stage suggestions from an intent | `suggestStages_1` (`intent`) |
| First YAML draft from a description | `generatePipeline_1` (`prompt`) — not saved |
| Curated source catalog (fetch method, anti-bot posture, selector recipes) | `catalogSources` (`country`, `category`, `topic`, `limit`, `domain`) |
| Test-run a pipeline YAML on a sample | `wizardValidate` (`yaml`, `browser`) |
| Name picked fields | `wizardSuggestFieldNames_1` (`items`, `stage_name`) |
| Live browser tab for the selector wizard | `cmfOpen_1` (`url`, `country`, `geo`), `cmfStep_1` (`session_id`, `actions`), `cmfStatus_1` / `cmfResume_1` / `cmfClose_1` (`sessionId`) |
| Static snapshot of a page | `wizardProxy_1` (`url`, `strategy`) |
| Infer selectors / actions from a page | `wizardInferSegment_1`, `wizardInferFields_1`, `wizardInferSelector_1`, `wizardInferBodySelector_1`, `wizardInferActions_1`, `wizardInferOddsStructure_1`, `wizardConsolidateSelectors_1`, `wizardRelaxSelectors_1` |
| Captchas waiting for a person | `listCaptchaNotifications_1`, `resolveCaptchaNotification_1` (`id`), `cmfAwaitResolution_1` (`sessionId`) |
| Dry-run / apply a manifest | `manifestValidate` (`yaml`), `manifestApply` (`yaml`) |
| Quick save of one pipeline | `saveGeneratedPipeline` (`pipeline_name`, `pipeline_yaml`, `execute`, `datasetId`) |
| Pipeline Designer draft slot | `pipelineDraftPut` / `pipelineDraftGet` / `pipelineDraftDelete` (`context: "etl:pipeline-designer"`) |
| `$column` variables | `inferVariables_1` (`pipeline_yaml`, `dataset_columns`), `applyVariables_1` (`pipeline_name`, `pipeline_yaml`) |
| Existing pipelines | `getAllAgentsAcrossCategories`, `getAllCategories`, `getAllAgents` (`categoryId`), `getAgentById` (`agentId`) |
| Projects / jobs | `getAllProjects`, `getProject`, `createProject`, `getProjectJobs`, `getJob_1`, `getJobById`, `addJobToProject`, `updateJob` |
| Upload input data (CSV) | `uploadDatasetJson` (`name`, `content` or `content_base64`, `filename`, `dataset_type`) |
| Datasets | `getAllDatasets`, `getDataset`, `getDatasetFields` |
| Run a job | `executeJob` (`projectId`, `jobId`, `runOn?`) |
| Wait / status | `waitForExecution` (`projectId`, `jobId`, `executionId`, `timeoutSec`, `logTail`), `getExecutionStatus_1` |
| Logs | `getExecutionLogs_1` (`projectId`, `jobId`, `executionId`, `podType`, `tail`), `getJobLogs` (`projectId`, `jobId`, `taskId`, `tail`) |
| Tasks and outputs | `getAllTasks` (`projectId`, `jobId`), `getLatestJobOutput`, `getLatestPipelineOutput` (`pipeline`), `getDatasetInfoByTask` |
| SQL on a run's output | `queryDatasetByTask` (`taskId`, `sql` with `{table}`, `limit`, `offset`) |
| SQL across datasets | `executeQuery` (`sql` with `[<datasetId>]`, `limit`, `offset`) |
| Metrics | `getJobMetrics`, `getTaskMetrics`, `getProjectMetrics` |
| Stop / cancel | `stopJob` (`projectId`, `jobId`), `cancelJobExecution` (`projectId`, `jobId`, `executionId`) |
| Recurring runs | `getProjectSchedule`, `setProjectSchedule` (`projectId`, `cronSchedule`, `enabled`, `jobId`) — each run costs credits: ask first |

## HTTP first, a real browser when needed (READ FIRST)

- `wget` / `fetch` / `wgetExplore` / `wgetJoin`: static HTML, PDFs, documents. Cheap and fast: the default.
- `resilientFetch` / `resilientExplore` / `resilientJoin`: plain HTTP first, the browser (Camoufox) only when that comes back blocked or empty (403/429, anti-bot challenge, JS-only shell). The default for a site the catalog marks `browser` or does not know.
- `visit` / `visitExplore` / `visitJoin` / `visitPaginate`, or `fetch` with an `actions:` list: pages that must be driven (clicks, a search box, load-more) or that `resilientFetch` already showed to return an empty shell.
- Exits (proxy and country): set in the pipeline `metadata`, read the same way by `wizardValidate` and by the job. See "Proxy and country" below.
- A captcha is never solved by the platform: the browser session parks it for a person (`listCaptchaNotifications_1`, `resolveCaptchaNotification_1`, `cmfAwaitResolution_1`).

## Proxy and country

```yaml
metadata:
  geo: it                        # exit country, ISO-2; leave it out for any country
  # proxy_mode: sticky_session   # jobs only: keep one address for a session
  # no_proxy: true               # proxy off
pipeline:
  - stage: visit
    args: ["https://example.com"]
```

- **On by default.** Without `no_proxy`, pages leave through a residential proxy: the organization's own one when it is saved in Cloud Credentials (DataImpulse, Bright Data, Oxylabs, Smartproxy), otherwise WebRobot's, whose traffic is charged in credits.
- **Off:** `no_proxy: true` (or `proxy_mode: off`). Costs no proxy traffic; right for sites without anti-bot. `geo` then has no effect.
- **Country:** `geo` with the two-letter code (`it`, `de`, `us`, `gb`). Set it when the site shows other prices, languages or a block by country. Never pick a country to get around a restriction that applies to the user.
- **No credits left and no proxy of its own:** `wizardValidate` opens the page without a proxy and says so.
- **Read the step messages of `wizardValidate`:** "Page loaded: …" names the exit used and the country, e.g. `through our residential proxy (country it)`. If the country you asked for is missing there, it was not applied: fix the metadata before trusting the rows.
- `wget` stages are read by `wizardValidate` with plain HTTP and no proxy, so their sample does not show the page of the `geo` country; check that with a `visit` or `fetch` sample.
- **Where the page is opened** is a separate choice, `wizardValidate(yaml, browser=…)`: `auto` (default: the organization's own computer when one is connected in Local Computers and on, otherwise WebRobot's servers), `my_computer`, `servers`. The proxy applies in both places; with `no_proxy: true` on `my_computer` the site sees the address of that computer. If the answer says the browser on the computer is starting, call again after about 30 seconds.

## Compliance: what you may and may not design

A pipeline you emit gets replayed on a schedule, so it must stay lawful and within each source's terms of use:
- Collect only **publicly accessible** pages and files. Do NOT design a pipeline that logs in, gets around a paywall, or reads content that requires authentication.
- Platforms that gate content behind login or an official API (X/Twitter, Facebook, Instagram, TikTok, LinkedIn, Threads, Reddit beyond public read, and anything the source catalog marks as login-only or "official API required") must be accessed through their **official API/connector**, never by reading authenticated content with a browser.
- Respect `robots.txt` and the site's terms; keep request rates modest.
- The real browser and the rotating exits exist to read **public** pages reliably (geo, rate limits, JavaScript), not to defeat access controls.
- If a source refuses automated access (HTTP 403/429) or can only be obtained by breaching its terms, do NOT work around it: skip the source or use its official API. Answer with a single `NEEDS:` line stating the source needs its official API (or is not permitted) and suggest a compliant alternative.
- A catalog row with `legal_status: licence` means its terms restrict automated collection: remind the user they need a licence; do not refuse. `unverified` means the terms have not been reviewed yet: say so.

## Use the source catalog: do NOT rediscover sources

`catalogSources` has already resolved, per source: the URL, the **fetch method** (`wget` vs a real-browser `visit`), its `anti_bot` posture, whether a residential `proxy` is needed, and whether it is reachable now. Use `domain` to fetch the row of one site. When the request hands you a SOURCES list, or the catalog has rows for the topic:
- Map **fetch_method → stage** (Spark engine):
  - `wget` → `wget`/`fetch`.
  - `browser`, or a site not in the catalog → **`resilientFetch`** by default: plain HTTP first, the browser (Camoufox) only when that comes back blocked or empty (403/429, anti-bot challenge, JS-only shell). Many "browser" sites serve their listing pages server-rendered, and the browser is slower and can time out on heavy pages. Same for pagination and detail pages: `resilientExplore`, `resilientJoin`.
  - Use `visit` directly only when the page must be driven (clicks, search box, load-more) or when `resilientFetch` was already shown to return an empty shell for that site.
- Prefer sources marked reachable; skip `anti_bot: login` for scraping (use their API); treat strongly blocked sources as out of scope unless a setup has been agreed with the client.
- Discover from scratch only when neither a catalog row nor a SOURCES list exists.

**Pre-set selectors: read the recipe FIRST, then build from it (fast path + self-heal).** The `selectors` recipe is pre-inferred offline and may carry up to five parts. Build the pipeline directly from whichever are present; do NOT call wizard inference:

- **`segment` + `fields`** (`{selector, as, method}`): the repeating item list → `flatSelect`/`extract`.
- **`search`** (`{present, input, submit}`): drive it with a deterministic action trace (zero inference): a `fetch`/`visit` whose actions are `[{action: input, args: [<search.input>, "<query>"]}, {action: click, args: [<search.submit>]}]` (or a `waitforselector` on the results), landing on the results page before extracting. Do NOT use `auto_internal_search` here (it re-infers input/submit with an LLM); reserve it for sources with no stored `search` selectors.
- **`pagination`** (`{type, selector | param}`): `next_link` / `url_param` / `url_path` → `visitExplore`/`wgetExplore` (follow the next anchor, set `depth`); `load_more` → `visitPaginate` on that control; `none` → single page.
- **`detail_link` + `detail_fields`**: the per-item detail page is a **JOIN, not part of `flatSelect`**. `flatSelect` yields the LISTING rows, each carrying its item `url`; for detail chain `wgetJoin`/`visitJoin` on that `url` (`detail_link`), then `flatSelect`/`extract`/`iextract` on the joined page reads `detail_fields`. Include it only when the request needs per-item detail.
- **`detail_kind` + `detail_segment`**: news/article detail → ONE text per page (`detail_fields`, e.g. body with `method: boilerPipe`). Forum/thread detail → ONE ROW PER COMMENT: `detail_kind: comments` + `detail_segment` (the repeating post container), so the join is `wgetJoin`/`visitJoin`(`detail_link`) → `flatSelect`(`detail_segment`, `detail_fields`); a 40-reply thread yields ~40 rows. A forum's `detail_segment`/`detail_fields` come from the per-engine template (XenForo/SMF/phpBB/vBulletin/Discourse/Reddit) when the source's `engine` is set: reuse it, do NOT infer comments.

So a cataloged source assembles with **zero inference**: `fetch` (+ deterministic search actions) → paginate → `flatSelect`(`segment`, `fields`) → optionally `wgetJoin`/`visitJoin` → detail extraction. Then DRY-RUN once with `wizardValidate` (`yaml`) and **judge the result coherently; `record_count > 0` is necessary but NOT the gate**:
- **Plausible row count**: not 0, and not wildly off the recipe's `match_count` / the expected magnitude (1 row where dozens are expected, or thousands from an over-matched container, both signal drift).
- **Populated key fields**: rows carry real data (non-empty `title`/`url`/`price`/...). A correct `segment` with drifted `fields` returns rows full of nulls: that is a miss.

Re-infer with the wizard only when the data shows the **selectors drifted**. Separate an extraction failure from a fetch/access failure: 0 or junk rows on a blocked / empty / challenge page (anti-bot, geo, stale proxy, HTTP error) is NOT a markup change; fix access (proxy/geo/retry) or flag the source, leaving the recipe untouched.

## Execution engine

By default a pipeline runs on the **Spark** engine (distributed, on Kubernetes): crawling, extraction, SQL, Python extensions, LLM and ML stages. Spark needs machines: the customer's own cloud key (Hetzner, Scaleway, DigitalOcean, Google Cloud or AWS) or, where enabled, the customer's own computer. With neither, or by choice, an administrator can use WebRobot's machines paid with credits
(`byocUseCreditMachines`, or the box in Cloud Credentials): off by default; say the cost and get a clear yes before turning it on.

`executeJob` also takes `engine` for work that does not need a cluster. It runs on WebRobot's servers, so no machine is created and
no cloud key is needed, but it is paid in credits by every plan, BYOC and trial included: 7 credits (€0.07) for each started hour of a run
(`creditsPerStartedHour` in the answer). Tell the user before the first run. `402 credits_exhausted` = no credits left: they buy some in
Billing, or start the job with Spark, which runs on their own machine:

- `"analytics"`: data already collected or uploaded (`load_csv`, `load_parquet`, `load_json`, `sql_query`, `filter`, `dedup`, `python_row_transform`). The data must fit in memory. **Prefer it for small files**, and when a job is refused because the key for the machines is missing.
- `"scrapy"`: collection only (`wget`, `visit`, `explore`, joins, `flatSelect`, `extract`).
- `"hybrid"`: both in one run.

A stage the engine does not support is refused by name: use Spark for that pipeline.

## The stage catalog is the source of truth

Discover stages with `listStages` (filter by `plugin_id`, `stage_name`, or `plugin_type`: `etl`, `api`, `spark_stage`, `spark_action`, `spark_resolver`, `spark_mixed`) and read one stage's arguments with `getStage`. Entries look like:

```json
{
  "stage_name": "sentiment_analyze",
  "plugin_id": "sentimental-plugin-etl",
  "plugin_type": "spark_stage",
  "arg_schema": [
    { "name": "text_field", "type": "string",  "required": true },
    { "name": "model",      "type": "string",  "required": false, "default": "default" },
    { "name": "max_chars",  "type": "integer", "required": false, "default": "4000" }
  ],
  "description": "..."
}
```

The order of `arg_schema` (or `args` in `getStage` output) IS the positional order.

## The CORE rule: args are POSITIONAL

The engine reads arguments **by index**, not by name. In YAML, `args:` is **always a list**; item N is the value at position N in `arg_schema` order. An item can be a scalar or a structured map (e.g. `{selector, method}`); position is what matters.

```yaml
# CORRECT
- stage: sentiment_analyze
  args: ["text", "default", 4000]     # text_field, model, max_chars

# WRONG: the map becomes ONE positional value; every other position falls back to its default
- stage: sentiment_analyze
  args: { text_field: text, model: default }
```

To set position N, fill every earlier position (use the documented default, often `""` or `0`).

## Pipeline anatomy: source → transform → sink

Every pipeline starts with a SOURCE stage that produces rows; a transform as first step is meaningless.

| Source | Stage |
|---|---|
| Fetch URLs over HTTP | `wget`, `fetch` |
| Many URLs at once | `urlList` |
| JSON/REST API or open-data file | `httpSource`, the API connectors in `listStages` |
| Load the job's input CSV | `load_csv` with `path: "${INPUT_CSV_PATH}"` |

The default SINK is the pipeline-level `output:` block, which writes the run's output dataset:

```yaml
output: { format: parquet, mode: overwrite, path: "${OUTPUT_PARQUET_PATH}" }
```

`${OUTPUT_PARQUET_PATH}` and `${INPUT_CSV_PATH}` (the Job's input dataset) are injected at run time. Plugin-specific sinks exist (`save_csv`, `save_parquet`, ...); check the catalog. **Do not use `sentiment_save`** in ETL pipelines: the run's parquet output IS the sentiment dataset.

## Manifest: the declarative envelope

`manifestApply` takes ONE string `yaml` holding several documents separated by `---`. Documents are processed in dependency order regardless of file order: **Project → Dataset → AgenticProfile → Pipeline → Job → FineTuning**. Cross-document references use `ref:<name>` (numeric ids also work). Re-applying is an upsert by name.

| kind | Required | Notes |
|---|---|---|
| `Project` | `metadata.name` | optional `spec.description`; created in the caller's org |
| `Dataset` | `metadata.name` | optional `spec.format`, `spec.datasetType`; creates **only the record, no rows** (an existing dataset with that name is reused) |
| `AgenticProfile` | `metadata.name`, `spec` | `spec` stored verbatim; see `/webrobot-agents` |
| `Pipeline` | `metadata.name`, **`metadata.category`**, **`spec`** | `spec` holds `pipeline:` (and `sources:`, `match:`, `output:`, `python_extensions:`); `metadata.category: ref:<name>` auto-creates the category; a number there is a CATEGORY id, not a project id |
| `Job` | `metadata.name`, **`metadata.project`**, **`spec.agent`** | `spec.agent: ref:<pipeline name>`; optional `spec.input.dataset: ref:<name>` or id, `spec.description`, `spec.enabled` |
| `FineTuning` | `metadata.name`, `spec.data`, `spec.examples`, `spec.model.base` | applied after Job; see `/webrobot-fine-tuning` |

Note the asymmetry: a Pipeline uses `metadata.category`, a Job uses `metadata.project`.

**Before writing or validating a manifest, read [references/manifest.md](references/manifest.md)**: a complete working example
(Dataset → Pipeline → Project → Job), the caveats of `manifestValidate`, and faster paths without a full manifest.

## Where a run is executed: `runOn`

For BYOC plans and the BYOC trial. `executeJob`, `agentRun` and `agentSchedule` take an optional `runOn`:

| `runOn` | Where |
|---|---|
| `auto` (default) | the organization's own computer when one is connected in Local Computers, otherwise its own cloud |
| `my_computer` | only on that computer; refused with a clear message when none is connected, it is off, busy or too small |
| `cloud` | temporary machines in the organization's own cloud account, created for the run and deleted after it, **also when a computer is connected** |

Pass it only when the user says where to run ("use my computer", "use cloud machines"). When a run is refused because the
computer is busy or too small, offer `runOn: "cloud"`: the machines are paid on the user's cloud account, so ask first.
`cloud` needs a cloud key (Hetzner, Scaleway, DigitalOcean, Google Cloud or AWS) in Cloud Credentials.

## Run, monitor, read results

1. `executeJob` (`projectId`, `jobId`) → `executionId`.
2. `waitForExecution` (`projectId`, `jobId`, `executionId`, `timeoutSec`, `logTail`) blocks up to 45 s and returns status, `terminal`, and on success the `taskId` / `outputDatasetId`; if `terminal=false`, call it again. `getExecutionStatus_1` is a single immediate check.
3. On failure read `getExecutionLogs_1` (`podType` driver/executor, `tail`) or `getJobLogs`, and fix the pipeline: wrong arg positions, unknown column names (`UNRESOLVED_COLUMN`), empty fetches.
4. Tasks: `getAllTasks(projectId, jobId)` lists runs with their output dataset; `getLatestJobOutput` / `getLatestPipelineOutput(pipeline)` jump to the last successful one. `getDatasetInfoByTask` returns the table and columns.
5. SQL: `queryDatasetByTask` with `taskId` and `sql: "SELECT title, price FROM {table} LIMIT 50"` (`{table}` = the task's output table, read-only). Across datasets by id: `executeQuery` with `SELECT * FROM [1234] LIMIT 10`. Page large results with `limit` / `offset`.
6. Stop with `stopJob` (all active executions) or `cancelJobExecution` (one).

## Workflow for building a pipeline

1. Natural-language request → check `catalogSources` for the sources and `suggestStages_1` (`intent`) for candidate stages; `generatePipeline_1` can give a first draft to refine.
2. For each stage call `getStage`; build `args:` as a list in `arg_schema` order; required args with no default MUST be present.
3. For a source without a recipe, test-run with `wizardValidate` and judge the rows (see above).
4. Wrap in a manifest (or use `saveGeneratedPipeline` / `pipelineDraftPut`), run `manifestValidate`, then `manifestApply`.
5. Run with `executeJob`, monitor, inspect the output, iterate.

## Choosing the crawling stage

### Pagination: pick the stage by how "next" is reachable (IMPORTANT)

The wrong mechanism silently returns only page 1.

**A. URL-based**: `?page=N`, `?index=N`, `&start=N`, or a real `<a href>` "next". Pages are independently fetchable → **one source per site**: fetch the first page, then follow the next-page link with `wgetExplore` (catalog verdict `wget`), `resilientExplore` (browser or uncatalogued site: wget first, browser only if blocked) or `visitExplore`. `depth` N reads the first page **plus N more** (5 pages → depth 4); pass `maxLinks` 1 so only the single "next" link is followed:
```yaml
- stage: resilientFetch
  args: ["https://shop.example/category"]
- stage: resilientExplore
  args: ["a[rel='next']", 4, 1]      # next-page selector, depth, maxLinks
- stage: flatSelect
  args: [".product", [ {selector: ..., method: ..., as: ...} ]]
```
Seed explicit page URLs only when the recipe's `pagination` gives the exact template (`url_template` with `{page}`); never guess the step of `?start=` / `?page=` (a wrong page size makes pages overlap or be skipped).

**B. Click-based**: a `<button>` "Next", "Load more", or JS instant search with no followable href → **`visitPaginate`**:
```yaml
- stage: visitPaginate
  args:
    - "https://site.com/search?q=x&index=0"   # seed url (literal or $col)
    - "button[aria-label='Next']"             # the single "next" control
    - 10                                       # optional page limit
- stage: flatSelect
  args: ["[class*='card']", [ {selector: ..., method: ..., as: ...} ]]
```
`visitPaginate` builds `Visit(url) +> Loop(Snapshot +> Click)` in one browser session: one Doc per page, stopping when the click fails. Sequential within a seed, parallel across seeds.

Do NOT paginate by giving `explore`/`visitExplore` a bare `[click]`: each hop's trace runs alone, so the click hits an unloaded page → 60 s `TimeoutError`. To paginate inside an explore, `visitExplore` takes an `actions:` list and auto-prepends `Visit('A.href)`: `args: ["div.category a", 1, {actions: [{action: paginate, selector: "a[rel=next]"}]}]`. The `paginate` (`Loop(Snapshot+Click)`) and `loadmore` (`Loop(Click)`) action factories also work in any `fetch`/`visitJoin` trace.

### HTTP vs browser

- `wget` / `wgetExplore` / `wgetJoin`: static HTML, PDFs, documents. Cheap, works on `scrapy`/`hybrid`.
- `visit` / `visitExplore` / `visitJoin` / `fetch` with actions: JS-rendered pages, catalog sources with `fetch_method: browser`, news articles (wget often returns an empty body there).

## `extract`, `flatSelect`, `iextract`: extraction clauses

- **`extract`**: each extractor is `{selector, method, as}`. Both `args: [{...}, {...}]` and `args: [[{...}, {...}]]` work; prefer the flat form. String shorthand `"h1.text->title"` is also accepted.
- **`flatSelect`**: `args: [<segment selector>, [ {selector, method, as}, ... ]]`: one row per matched container, field selectors relative to it.
- Common methods: `text`, `href`, `attr:<name>`, `code` (HTML), `boilerPipe` (main article text, exact camelCase), `price`. Check the catalog for others.
- **Article body: prefer `extract` + `method: boilerPipe` over `iextract`**: deterministic, no LLM cost.
- **`iextract`** (LLM): always give a field prefix (position 2) AND `(field: <col>)` names in the prompt; otherwise columns can be named after the whole prompt and later stages fail with `UNRESOLVED_COLUMN` after the expensive crawl. Output columns are `<prefix><snake_case_key>`.

```yaml
- stage: iextract
  args:
    - { selector: "body", method: "code" }     # position 0
    - "Extract from this product page: EAN code (field: ean_code), title (field: title), price as number (field: price), currency ISO code (field: currency). Empty string when not found. Preserve all input fields."
    - "pc_"                                     # position 2 = prefix → pc_ean_code, pc_title, ...
```

CSS selectors: prefer stable attributes (`data-*`, `itemprop`, semantic classes like `.product-card`, `article`) over positional paths (`:nth-of-type`) and generated class hashes; scope field selectors to the segment container; verify on a real sample with `wizardValidate`. `wizardSuggestFieldNames_1` proposes snake_case names for picked fields.

### Recipes for special cases

Read the matching file before writing the YAML:

- [references/extraction-recipes.md](references/extraction-recipes.md): PDF documents, forum threads, pages whose selectors are unknown, LLM-driven e-commerce flows, odds pages.
- [references/multi-source.md](references/multi-source.md): several sources in one pipeline (`sources:` + `match:`), and comparing a catalogue with competitors.

## Python extensions: inline custom logic

```yaml
pipeline:
  - stage: load_csv
    args: [{path: "${INPUT_CSV_PATH}", header: "true"}]
  - stage: python_row_transform:my_transform
    args: []
python_extensions:
  stages:                      # a MAP keyed by function name, never a list
    my_transform:
      type: row_transform      # prefix must match: python_row_transform / python_dataframe_transform / python_source
      function: |
        def my_transform(row):
            return {**row, 'new_field': row.get('existing_field', '').upper()}
```

`generatePythonTransform_1` (`intent`, `type`, `name`, `available_columns`, `sampleRow`) writes the function body; check it with `validatePythonTransform_1` and `securityCheckPythonTransform_1` before saving. See `/webrobot-python-extension` for details.

The interactive designer (wizard) tools are described in [references/wizard.md](references/wizard.md).

## Rules of thumb

- **Never invent stage or action names.** If `listStages` / `getStage` doesn't show it, it doesn't exist.
- **Never start with a transform.** The first stage produces rows.
- **Never use a map for `args`.** Always a list; maps only as a value at a position.
- **Always dry-run before running**: `manifestValidate` for names/structure, `wizardValidate` for real rows on web sources.
- **Check `errors` in every manifest response** and the final execution state before reporting success; show the user a few real output rows.
- **Ask before anything recurring or costly** (`setProjectSchedule`, large crawls).
- A source that refuses access even through the browser is out of scope: skip it or use its official API.

## When invoked with a request

- A YAML path: read it, validate it (`manifestValidate`), offer to fix, apply, or run.
- A description: check `catalogSources`, call `suggestStages_1`, read each stage with `getStage`, build, validate, apply, run, and show results.
- Unclear: ask whether the data comes from URLs or an uploaded CSV, then pick the right SOURCE stage.
