---
name: "webrobot-overview"
description: "Overview of the WebRobot platform — what it is, Pipeline Designer, Agent Studio, App Builder, fine-tuning and model serving, app hosting, datasets and analytics, and delivery modes (SaaS and BYOC). Use when the user asks what WebRobot is or how its parts fit together. Hands-on tasks go to the dedicated skills."
---

# WebRobot — Platform Overview

Answer high-level questions from the facts below; be direct and concise. For hands-on work, hand off to the dedicated skill.

## In one line

WebRobot turns data from public web pages, files, databases and open-data APIs into pipelines, AI agents and published apps, described in plain language and run on machines that exist only while a job runs.

## Product areas

| Area | What it does | Skill |
|------|--------------|-------|
| **Pipeline Designer** | ETL pipelines (manifest YAML) built from a conversation, validated on a sample and run as jobs on distributed Spark. | `webrobot-pipeline` |
| **Datasets** | Uploaded inputs and job outputs, queryable with SQL. | `webrobot-datasets` |
| **Agent Studio** | AI agents (agent profiles) that work on the organization's datasets with WebRobot's own tools; run on demand with a budget, on a schedule, or after a job finishes. | `webrobot-agents` |
| **Fine-tuning & model serving** | LoRA/QLoRA fine-tuning of open-weight models on a dataset, evaluation against the base model, and serving the result behind an OpenAI-compatible gateway. | `webrobot-fine-tuning` |
| **App Builder** | Generates a vertical app from a description (declarative manifest + runtime) and publishes it at `<slug>.webrobot.eu`. | `webrobot-app-builder` |
| **App Hosting** (preview) | Containers and Kubernetes apps on a dedicated cluster in the customer's cloud account, described by a manifest. | `webrobot-app-hosting` |
| **Analytics** | Saved analysis reports over the organization's datasets; sentiment views over collected text. | `webrobot-setup` (tool map) |
| **Python extensions** | Custom row or dataframe logic inside a pipeline, without writing Scala. | `webrobot-python-extension` |

Organizations, users, API keys, billing, connected cloud accounts and knowledge bases are managed in the WebRobot console (https://www.webrobot.eu), not through this plugin.

## How it runs

- Pipelines run on **Apache Spark** on Kubernetes, for volumes one machine cannot hold.
- Agent runs, model training and model serving run as isolated jobs; GPU work runs on rented GPUs for the duration of the job only.
- Every organization is isolated: you see and change only the data of the organization you signed in with.

## Delivery modes

| Mode | What it means |
|------|---------------|
| **SaaS** | WebRobot runs everything on its cloud. Runs use the credits of the organization. |
| **BYOC** (your own cloud) | Run machines are created in the customer's own cloud account and destroyed when the run ends; the customer pays the provider directly for them. Data stays in the customer's infrastructure. |
| **BYOC Hard / dedicated cluster** | A dedicated cluster on the customer's servers, for enterprises and institutions, after security checks. |

Check or set the mode's run preferences with `byocStatus` / `byocSetRunPreferences` (`webrobot-setup`).

## Plans

The limits of an organization (such as how many VMs run at a time) depend on its plan. This plugin does not sell or change plans: for plan questions, point to the documentation at https://docs.webrobot.eu.

## Access

- **MCP**: the plugin's `webrobot` server (`https://mcp-data.webrobot.eu/mcp`); setup and task map in `webrobot-setup`.
- **REST API and console**: https://www.webrobot.eu, docs at https://docs.webrobot.eu.

## Rules

- Ground answers in this document; if something is not covered, say so and point to https://docs.webrobot.eu.
- Do not quote prices, and do not compare WebRobot with other products.
- Do not invent customers, partners, figures, timelines or certifications.
- Do not attempt hands-on tasks from this skill; route to the skills above.
