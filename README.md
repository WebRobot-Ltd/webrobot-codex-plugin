# WebRobot AI Lab for OpenAI Codex (complete version)

Use the [WebRobot](https://www.webrobot.eu) data and agent platform from Codex: build and run data pipelines over
public web pages, files and open-data APIs; query the datasets they produce with SQL; design, run and schedule agents
that work on your data; fine-tune open-weight models and serve them; publish vertical apps. It runs on WebRobot's cloud
or on your own (BYOC).

> **This is the `full` branch: the complete version, on `https://mcp-pro.webrobot.eu/mcp`.** Pipelines can also use a real
> browser and rotating exits for the public pages that need them. It works only for the organizations enabled for it. The
> standard version is on the [`main` branch](https://github.com/WebRobot-Ltd/webrobot-codex-plugin).

The plugin is a set of skills plus the hosted WebRobot MCP server. It has no code of its own and starts nothing on your
computer.

## Before you start

You need a WebRobot account in an organization enabled for the complete version: it is included with a paid plan
and with the trial. Accounts open by invitation: [request yours with the code `CODEX`](https://www.webrobot.eu/register?ref=CODEX).

> **Trial: €1 for up to 3 months.** Write *"€1 trial"* in the request. It runs in your own cloud account, and your
> cloud and AI model costs stay with your providers. Nothing renews by itself. Places are limited and we choose the
> participants; the full conditions are on the [request page](https://www.webrobot.eu/register?ref=CODEX).

## Install

**Codex CLI** (needs [Git](https://git-scm.com/downloads)):

```bash
codex plugin marketplace add WebRobot-Ltd/webrobot-codex-plugin --ref full
codex plugin add webrobot@webrobot
codex mcp login webrobot
```

The last command opens the WebRobot sign-in page. Sign in and choose **Connect**: Codex then works in your organization,
with your role. You can disconnect it at any time from your profile in the WebRobot console.

If you had the standard version, remove it first:

```bash
codex plugin remove webrobot@webrobot
codex plugin marketplace remove webrobot
```

To check the connection, ask: *Who am I on WebRobot?*

### With an API key instead

Where nobody can sign in, for example on a server, use a key (`key_id:secret`) from
[Developer → API](https://www.webrobot.eu/dashboard/api). Install the plugin for its skills, leave its own server signed
out, put the key in the `WEBROBOT_API_KEY` environment variable and add this to `~/.codex/config.toml`:

```toml
[mcp_servers.webrobot-key]
url = "https://mcp-pro.webrobot.eu/mcp"
env_http_headers = { "X-API-Key" = "WEBROBOT_API_KEY" }
```

## Example workflows

- **Collect data:** *Build a pipeline that collects the books and prices from books.toscrape.com into a dataset.* The
  plugin chooses the stages, tests the pipeline on a small sample, saves it and runs it after your confirmation.
- **Ask your data:** *Upload this CSV to WebRobot and tell me the average price by country.*
- **Put an agent to work:** *Create an agent that reads my latest dataset every Monday and writes a summary.*
- **Find a problem:** *Show my latest job runs and explain why the failed ones failed.*

## Skills

| Skill | Use it for |
|---|---|
| `webrobot-setup` | Connecting, checking the account, finding the right tool for a task |
| `webrobot-overview` | What the platform does and how its parts fit together |
| `webrobot-pipeline` | Writing, validating and running pipelines |
| `webrobot-datasets` | Uploading and querying datasets with SQL |
| `webrobot-agents` | Agent profiles, runs, schedules and triggers |
| `webrobot-fine-tuning` | Fine-tuning open-weight models on a dataset and serving them |
| `webrobot-app-builder` | Vertical apps, from a description to a live app |
| `webrobot-app-hosting` | Hosting your own containers on a cluster in your cloud account (preview) |
| `webrobot-python-extension` | Inline Python transforms inside a pipeline |

## Safety

- Pipelines collect public pages only: no logins, no paywalls. Pages that need JavaScript or a regional exit are read with
  a real browser; captchas are handed to a person.
- WebRobot agents may connect only to WebRobot's own MCP servers.
- The skills ask for your confirmation before actions that spend money: job and agent runs, fine-tuning, model serving
  and publishing.

## Data

Requests go to WebRobot with the access you gave when you signed in, or with your API key, and your data stays in your WebRobot organization.
What the tools answer is read by the model you use in Codex. [Privacy policy](https://www.webrobot.eu/trust/privacy).

## Notes

This is WebRobot's own plugin. It is not made or endorsed by OpenAI.

## License

MIT. Support: support@webrobot.eu
