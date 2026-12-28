# Manifest: complete example, validation caveats, shortcuts

Part of the `webrobot-pipeline` skill: its rules (positional args, HTTP first, compliance) apply here too.

## Complete working example: Dataset → Pipeline → Project → Job

Step 1, upload the input rows (a `kind: Dataset` document alone has no data). Call `uploadDatasetJson`:

```json
{ "name": "demo-seed-urls", "dataset_type": "input", "filename": "seed.csv",
  "content": "url\nhttps://books.toscrape.com/catalogue/page-1.html\nhttps://books.toscrape.com/catalogue/page-2.html\n" }
```

Step 2, `manifestApply` with this `yaml`:

```yaml
kind: Dataset
metadata:
  name: demo-seed-urls          # matches the uploaded dataset by name → reused
spec:
  format: csv
  datasetType: input
---
kind: Pipeline
metadata:
  name: demo-books-listing
  category: ref:data_engineer   # agent category (auto-created if missing)
spec:
  pipeline:
    - stage: load_csv
      args:
        - { path: "${INPUT_CSV_PATH}", header: "true" }
    - stage: wget
      args: ["$url"]
    - stage: flatSelect
      args:
        - "article.product_pod"
        - - { selector: "h3 a", method: "attr:title", as: "title" }
          - { selector: ".price_color", method: "text", as: "price" }
          - { selector: "h3 a", method: "href", as: "url" }
  output: { format: parquet, mode: overwrite, path: "${OUTPUT_PARQUET_PATH}" }
---
kind: Project
metadata:
  name: demo-books
spec:
  description: Book listing demo
---
kind: Job
metadata:
  name: demo-books-job
  project: ref:demo-books
spec:
  agent: ref:demo-books-listing
  input:
    dataset: ref:demo-seed-urls
  description: Collect the seeded listing pages
```

The response is `{dryRun, applied: [{kind, name, status, id | agentId | jobId, ...}], errors: []}`. Read the Project `id` and the Job `jobId` from `applied` (or find them with `getAllProjects` + `getProjectJobs`). Always check `errors`: a document can fail while others succeed. Verify each stage's args with `getStage` before applying.

Step 3, run: `executeJob` with `{projectId, jobId}` → returns the `executionId`. Step 4, follow it (see "Run, monitor, read results").

## `manifestValidate` (dry run) caveats

- It rejects stage names not in the catalog and malformed `python_extensions` (stages must be a MAP keyed by function name; the `python_row_transform:` / `python_dataframe_transform:` / `python_source:` prefix must match the function's `type`). If its error text says "Call getCatalogStages", use `listStages` / `getStage`.
- It does NOT check argument shapes: that is your job via `getStage`, plus `wizardValidate` for a real sample run.
- A Job referencing a Project or Pipeline defined in the same manifest but not yet created reports "not found" in validate; that is expected and resolves at apply time.
- A Pipeline without `metadata.category` fails with "Pipeline.metadata.category is required". `metadata.category: ref:<new name>` creates the category even during validate.
- It rejects a `sql_query` placed before a fetch stage (see Multi-source).

## Faster paths without a full manifest

- `saveGeneratedPipeline` (`pipeline_name`, `pipeline_yaml` = the spec content with top-level `pipeline:`/`output:`) upserts a pipeline by name; `execute: true` also runs it (`datasetId` optional). Ask the user before `execute: true`: runs cost credits.
- `pipelineDraftPut` with `context: "etl:pipeline-designer"`, `pipeline_name`, `pipeline_yaml`, `note` puts the YAML in the user's Pipeline Designer draft slot for review before saving; `pipelineDraftGet` reads it back, `pipelineDraftDelete` clears it. Prefer the draft when the user has not explicitly asked to save.
- Existing pipelines: `getAllAgentsAcrossCategories` or `getAllAgents(categoryId)`, then `getAgentById(agentId)` for the YAML.
- Turning literals (URLs, search terms) into `$column` variables fed by an input dataset: `inferVariables_1` suggests them, `applyVariables_1` overwrites the saved pipeline's YAML.
