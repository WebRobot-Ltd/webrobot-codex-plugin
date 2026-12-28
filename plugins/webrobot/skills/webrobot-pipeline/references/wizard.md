# Interactive pipeline designer

Part of the `webrobot-pipeline` skill: its rules (positional args, HTTP first, compliance) apply here too.

## Interactive pipeline designer (wizard) endpoints

The console's Pipeline Designer drives a server-side Camoufox tab, records actions as a trace, and infers selectors with PTA + LLM.

| Tool | Endpoint | Purpose |
|---|---|---|
| `cmfOpen_1` (`url`, `country`, `geo`) | `POST /tenant/wizard/cmf/open` | open a Camoufox tab → `{session_id, current_url, html}` |
| `cmfStep_1` (`session_id`, `actions`) | `POST /tenant/wizard/cmf/step` | replay actions (`Click`, `Type`, `Wait`, `WaitFor`, `Scroll`, `Back`) → new HTML |
| `cmfStatus_1`, `cmfResume_1`, `cmfClose_1` (`sessionId`) | `/tenant/wizard/cmf/{sessionId}` | status / resume a parked session / release (idle TTL ~5 min) |
| `wizardProxy_1` (`url`, `strategy`) | `GET /tenant/wizard/proxy` | static snapshot fetch, no live session |
| `wizardInferSegment_1` (`url`, `segmentation_prompt`, `html`) | `POST /tenant/wizard/infer-segment` | PTA + LLM repeating-container selector for `flatSelect` |
| `wizardInferFields_1` (`url`, `intent`, `container_selector`, `stage_name`, `html`) | `POST /tenant/wizard/infer-fields` | `{selector, as, method}` list |
| `wizardInferSelector_1`, `wizardInferBodySelector_1` | `POST /tenant/wizard/infer-selector`, `/infer-body-selector` | one selector from an intent / the article body |
| `wizardInferActions_1` (`url`, `intent`, `stage_name`) | `POST /tenant/wizard/infer-actions` | click/type/wait trace for an intent |
| `wizardConsolidateSelectors_1`, `wizardRelaxSelectors_1`, `wizardSuggestFieldNames_1` | `POST /tenant/wizard/...` | harden / generalize selectors, name fields |
| `wizardInferOddsStructure_1` | `POST /tenant/wizard/infer-odds-structure` | odds market structure for `oddsSelect` |
| `wizardValidate` (`yaml`) | `POST /tenant/wizard/validate` | sample run of a pipeline → record count + rows |
| `cmfAwaitResolution_1` (`sessionId`), `listCaptchaNotifications_1`, `resolveCaptchaNotification_1` (`id`) | `/tenant/wizard/cmf/...`, `/tenant/notifications/captcha` | a captcha parks the session until a person solves it |

Treat `session_id` as opaque (it encodes the owning pod; round-trip it as returned). LLM steps use the caller org's own LLM credentials (`cloud_credentials`), not pod-wide keys. PTA segment inference ranks repeating-wrapper candidates algorithmically (majority tag, semantic class names, `data-testid` groups, forum post wrappers, comment-row patterns) and lets an LLM pick one.

Recorded actions go into `fetch` (and explore/join) traces as an actions list, as in the examples above. Use the wizard when the site is JS-heavy or needs multi-step navigation and selectors aren't obvious; write YAML by hand for stable pages with known selectors.
