# Leadmorrow

An AI lead generation and outreach platform. Describe a type of business and a city, and Leadmorrow finds matching businesses, cleans and ranks them, writes a personal message for each one, and tracks the replies.

**Live:** [leadmorrow.tech](https://leadmorrow.tech) · Final-year project, COMSATS University Islamabad, Attock Campus

![Leadmorrow home page with sample data](documentation/images/home.png)

## What it does

1. **Finds leads** from Google Maps, Facebook Pages, Yelp and Yellow Pages through Apify, or from a CSV file. The maximum cost is shown before a search starts.
2. **Cleans and ranks them.** It normalises phone numbers and websites, merges duplicates, looks for public contact details and ranks leads against the user's offer.
3. **Writes messages** with an LLM for up to 200 businesses per campaign. Checks reject invented facts, numbers and links.
4. **Waits for approval.** A person approves the exact text, and nothing is sent without it.
5. **Sends and follows up** by email from the user's own mailbox, within daily limits. Follow-ups stop on a reply or opt-out.

WhatsApp, LinkedIn and Messenger are assisted: the system prepares the text and the user sends it. SMS and the Retell AI calling agent are built and tested with simulated providers.

| Campaigns | Message approval |
| --- | --- |
| ![Campaign list](documentation/images/campaigns.png) | ![Message approval](documentation/images/approve.png) |

Screenshots use sample data.

## Architecture

![Architecture: React, Node.js gateway, n8n workflows, PostgreSQL and external services](documentation/images/architecture.png)

| Layer | Technology |
| --- | --- |
| Dashboard | React 18, Vite |
| API gateway | Node.js, Firebase Authentication |
| Automation | n8n |
| Database | PostgreSQL 15 |
| AI | Groq |
| Deployment | Docker, Caddy, Linux server |

## Test results

Results from the final-year project report, December 2026. They were measured on the private development version, which is newer than this copy, so some tests here are out of date and fail:

| Test | Result |
| --- | --- |
| Automated server tests | 1,280 run: 1,277 passed, 3 skipped |
| Dashboard page tests | 440 passed |
| 100 simulated concurrent users | No errors, about 3.7 seconds |
| Ranking 199 leads | Reduced from 20 to about 5 seconds |

## Team

- **Muhammad Fahad:** backend, including the API gateway, database, n8n workflows, LLM checks, sending services, server tests and deployment
- **Shahan Waheed:** frontend, including the visual design, all dashboard pages, accessibility and page tests

Requirements, system design and integration testing were shared.

## Repository layout

| Folder | Contents |
| --- | --- |
| `dashboard/` | React application |
| `scripts/` | Node.js gateway and services |
| `database/` | Schema and migrations |
| `workflows/` | n8n workflow exports |
| `tests/` | Server and database tests |
| `deployment/` | Production setup and [runbook](deployment/RUNBOOK.md) |

This repository is a cleaned public copy. Day-to-day development, internal notes and real data stay in a private repository. Copy `.env.example` to `.env` to set your own keys.
