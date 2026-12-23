# AgentHQ

> **Autonomous Agent Workspace & Engineering Bot Platform**\
> A multi-agent virtual office featuring Kanban boards, scheduled routines, a human-in-the-loop (HITL) approval inbox, omnichannel messaging, and an isolated engineering coding sandbox.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![GitHub App](https://img.shields.io/badge/GitHub%20App%20API-181717?style=flat-square&logo=github&logoColor=white) ![Composio](https://img.shields.io/badge/Composio-Integrations-6C5CE7?style=flat-square) ![Trigger.dev](https://img.shields.io/badge/Trigger.dev-Background%20Jobs-8B5CF6?style=flat-square) ![Upstash](https://img.shields.io/badge/Upstash-Redis%20%26%20Box-00E9A3?style=flat-square) ![Slack](https://img.shields.io/badge/Slack%20API-4A154B?style=flat-square&logo=slack&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram%20API-26A5E4?style=flat-square&logo=telegram&logoColor=white)

---

## Overview

**AgentHQ** (Nov 2026 – Dec 2026) is an autonomous agent workspace built to orchestrate AI bots safely alongside human teams. It combines a visual virtual office with strict governance controls so teams can delegate repository workflows, cross-app SaaS actions, and recurring operational tasks without losing oversight.

---

## Key Features

* **Multi-Agent Virtual Office Workspace**

  * Interactive **Kanban boards** to assign, track, and manage autonomous agent tasks.
  * **Scheduled routines & recaps** for automated recurring workflows and status digests.
  * **"Waiting On Me" HITL Approval Inbox** with structured action previews and approve/reject decision logic to govern sensitive autonomous bot actions before execution.

* **Omnichannel Messaging Runtime**

  * Unified bot runtime supporting **in-app chat**, **Slack**, and **Telegram** message handlers.
  * Orchestrates asynchronous background task runs via **Trigger.dev**, with **Supabase** state persistence and **Upstash Redis** rate limiting.

* **Automated Engineering Coding Run Pipeline**

  * Executes repository workflows inside an isolated **Coding Sandbox** powered by **Upstash Box**.
  * Integrates a **GitHub App client** for branch, commit, and pull request automation.
  * Connects **Composio** app tools to trigger cross-app SaaS actions seamlessly.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework & Language** | Next.js, TypeScript |
| **Auth & Database** | Supabase (Auth & PostgreSQL) |
| **Background Jobs & Infra** | Trigger.dev, Upstash Redis, Upstash Box |
| **AI & Integrations** | AI Gateway, Composio, GitHub App API |
| **Messaging & Tunnels** | In-App Chat, Slack API, Telegram API, ngrok |

---

## System Architecture

AgentHQ is organized into five core layers connecting the **Workspace User** to autonomous bots, integrations, and platform services:

```text
┌──────────────────────────────────────────────────────────────────────┐
│                         1. AI OFFICE WORKSPACE                       │
│  Workspace Entry (page.tsx) ──▶ Office Snapshot Loader (load.ts)     │
│        ├── Demo Office Data (mock-data.ts) [fallback]                │
│        └── Office State Provider (office-provider.tsx)               │
│  Bot & Team Config ──▶ Bot Avatar (bot-avatar.tsx)                   │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│                         2. WORK & APPROVALS                          │
│  Kanban Boards (board-view.tsx)  |  Waiting On Me Inbox              │
│  Approval Decision Logic         |  Approval Action Previews         │
│  Routines & Recap (dispatch-routines.ts)                             │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│                        3. CHAT & BOT RUNS                            │
│  Messaging Channel Runtime ◀── Slack / Telegram Handlers             │
│  Bot Chat Panel (bot-chat.tsx) ──▶ Bot Chat API (route.ts)           │
│        ├── Bot Chat Context                                          │
│        └── Task Run Starter (start.ts) ──▶ Background Bot Runner     │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│                  4. INTEGRATIONS & ENGINEERING                       │
│  Engineering Coding Run (engineering-run.ts)  |  Composio App Tools  │
│        ├── Coding Sandbox (sandbox.ts)                               │
│        └── GitHub Installation Link (install.ts) ──▶ GitHub App      │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│                       5. PLATFORM SERVICES                           │
│           Rate Limiting (ratelimit.ts)  |  Supabase Auth & DB        │
└──────────────────────────────────────────────────────────────────────┘
```

### Architecture Breakdown

1. **AI Office Workspace:** Loads the initial workspace snapshot with fallback demo data, manages shared state via `Office State Provider`, and renders bot/team configurations and avatars.
2. **Work & Approvals:** Powers the Kanban boards, scheduled routine/recap dispatching, and the **Waiting On Me** human-in-the-loop (HITL) approval inbox with action previews and decision logic.
3. **Chat & Bot Runs:** Unifies in-app bot chat (`Bot Chat Panel` → `Bot Chat API`) with Slack and Telegram handlers through the `Messaging Channel Runtime`, starting and executing asynchronous runs via the `Task Run Starter` and `Background Bot Runner`.
4. **Integrations & Engineering:** Drives the `Engineering Coding Run` pipeline inside an isolated `Coding Sandbox`, resolves GitHub installation tokens via the `GitHub App Client`, and invokes cross-app SaaS actions through `Composio App Tools`.
5. **Platform Services:** Provides shared infrastructure for authentication, state/run persistence (**Supabase Auth & Database**), and **Rate Limiting** (**Upstash Redis**).

> **Visual Diagram:** If you commit your diagram image to the repo (e.g., `docs/architecture.jpg`), you can embed it directly here with:\
> `![AgentHQ Architecture](docs/architecture.jpg)`

---

## Getting Started

### Prerequisites

* **Node.js** `18+` (LTS recommended)
* **npm**, **pnpm**, or **yarn**
* A **Supabase** project (Auth & Database)
* Credentials for **AI Gateway**, **Trigger.dev**, **Upstash** (Box & Redis), **Composio**, **GitHub App**, **Slack**, and **Telegram** (as needed for enabled features)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/DevDesignWin/AgentHQ.git
   cd AgentHQ
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure environment variables** Copy the example template and fill in your credentials:

   ```bash
   cp .env.example .env.local
   ```

4. **Run the development server**

   ```bash
   npm run dev
   ```

   Open <http://localhost:3000> in your browser.

---

## Environment Variables

Create a `.env.local` file in the root directory based on `.env.example`. *(Never commit real secrets to version control.)*

```env
# App URLs & Tunneling
NEXT_PUBLIC_SITE_URL=
CHAT_PUBLIC_URL=
NGROK_DOMAIN=

# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
SUPABASE_SECRET_KEY=
SUPABASE_DB_URL=

# AI Gateway & Background Jobs
AI_GATEWAY_API_KEY=
TRIGGER_PROJECT_REF=
TRIGGER_SECRET_KEY=

# Composio
COMPOSIO_API_KEY=

# Telegram
TELEGRAM_BOT_TOKEN=
TELEGRAM_BOT_USERNAME=
TELEGRAM_WEBHOOK_SECRET_TOKEN=

# Slack
SLACK_CLIENT_ID=
SLACK_CLIENT_SECRET=
SLACK_SIGNING_SECRET=
SLACK_ENCRYPTION_KEY=

# GitHub App
GITHUB_APP_ID=
GITHUB_APP_SLUG=
GITHUB_APP_PRIVATE_KEY=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GITHUB_WEBHOOK_SECRET=

# Upstash (Coding Sandbox & Rate Limiting)
UPSTASH_BOX_API_KEY=
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=
```

---

## Author

**Debojit Roy**\
GitHub: [@DevDesignWin](https://github.com/DevDesignWin)

---

## License

This project is open source and available under the [MIT License](LICENSE).
