<div align="center">

# WebRobot plugin for OpenAI Codex

### Tell Codex what your business needs to know. Get the data, the answers, the agents that keep watching, and the app to share it.

[Install](#install) · [What you can ask](#what-you-can-ask) · [Demos](https://www.webrobot.eu/demos) · [Report a problem](https://github.com/WebRobot-Ltd/webrobot-codex-plugin/issues)

<img src="assets/result.gif" width="800" alt="Example result: open public tenders scored against a company profile, then the market by region">

<sub>Example result from TED and ANAC open data, sped up. It was recorded with the WebRobot plugin in another coding
assistant, so the screen in Codex looks different.</sub>

</div>

Use the [WebRobot](https://www.webrobot.eu) data and agent platform from Codex: build and run data pipelines over
public web pages, files and open-data APIs; query the datasets they produce with SQL; design, run and schedule agents
that work on your data; fine-tune open-weight models and serve them; publish vertical apps. It runs on WebRobot's cloud
or on your own (BYOC).

The plugin is a set of skills plus the hosted WebRobot MCP server, `https://mcp-data.webrobot.eu/mcp`. It has no code of
its own and starts nothing on your computer.

> Organizations enabled for the complete version can install the
> [`full` branch](https://github.com/WebRobot-Ltd/webrobot-codex-plugin/tree/full), which can also read the public pages that need a
> real browser.

## Before you start

You need a WebRobot account that belongs to an organization. Accounts open by invitation:
[request yours with the code `CODEX`](https://www.webrobot.eu/register?ref=CODEX).

> **Trial: €1 for up to 3 months.** Write *"€1 trial"* in the request. It runs in your own cloud account, and your
> cloud and AI model costs stay with your providers. Nothing renews by itself. Places are limited and we choose the
> participants; the full conditions are on the [request page](https://www.webrobot.eu/register?ref=CODEX).

## Install

**Codex CLI** (needs [Git](https://git-scm.com/downloads)):

```bash
codex plugin marketplace add WebRobot-Ltd/webrobot-codex-plugin
codex plugin add webrobot@webrobot
codex mcp login webrobot
```

The last command opens the WebRobot sign-in page. Sign in and choose **Connect**: Codex then works in your organization,
with your role. No API key is needed. You can disconnect it at any time from your profile in the WebRobot console.

**Codex in the ChatGPT desktop app:** run the first command, restart the app, open the Plugins Directory, choose the
**WebRobot** source and install the plugin.

To update later: `codex plugin marketplace upgrade webrobot`.

To check the connection, ask: *Who am I on WebRobot?*

## What you can ask

Ask as you would ask a colleague:

| If you... | Say |
|---|---|
| sell products | *"Every morning compare my catalogue with these three shops and list where I am more expensive."* |
| look for public contracts | *"Each Monday collect the new EU tenders on cloud and AI and show me the best ten for us."* |
| buy from suppliers | *"Here are the price lists of this year and last year: which items went up more than 5%?"* |
| run sales or operations | *"Load this CSV and show the ten customers whose orders dropped most since last quarter."* |
| follow a sector | *"Collect the news and vacancies of these companies every day, and write me one page on Friday."* |
| want to launch a data product | *"Turn this dataset into an app with search, charts and a monthly subscription."* |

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

- Pipelines built with this plugin fetch public pages over plain HTTP: no browser automation, no logins, no paywalls.
- WebRobot agents may connect only to WebRobot's own MCP servers.
- The skills ask for your confirmation before actions that spend money: job and agent runs, fine-tuning, model serving
  and publishing.

## Data

Requests go to WebRobot with the access you gave when you signed in, and your data stays in your WebRobot organization.
What the tools answer is read by the model you use in Codex. [Privacy policy](https://www.webrobot.eu/trust/privacy).

## Notes

This is WebRobot's own plugin. It is not made or endorsed by OpenAI.

## Feedback

Something does not work, or you miss a use case? [Open an issue](https://github.com/WebRobot-Ltd/webrobot-codex-plugin/issues).
If the plugin was useful to you, a star helps other people find it.

## License

[MIT](LICENSE). Support: support@webrobot.eu
