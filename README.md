<div align="center">

# InboxEye

**Defense in depth for AI agents that process email**

*One autonomous agent. Two independent security layers. An auditable execution trace.*

**Built during the Proofpoint Bootcamp 2026**

</div>

---

## The problem

An AI agent that processes business email needs to read messages from external senders to complete legitimate tasks. However, an email body is **untrusted content**. An attacker can embed instructions that the agent might mistake for commands, such as requests to access internal documents or bypass a review process.

This is known as **indirect prompt injection**. Even when a model can recognize and reject many such attempts, its judgment should not be the only safeguard between external content and internal tools.

## The solution

**InboxEye** is a local prototype that places a *security harness* around a Claude-powered email-processing agent. The agent can still choose which tools to use, but both its tool requests and the external content it receives are subject to controls enforced outside the model.

- **Input Guard:** inspects content returned by `readEmail` using static signals and a separate LLM classifier. Depending on the risk assessment, it delivers the content, holds it for review, or withholds it before the main agent can see it.
- **Action Guard / Policy Engine:** deterministically validates and authorizes tool requests, enforcing resource-level restrictions and permissions independently of the email's instructions or the model's judgment.
- **Execution Trace:** records tool requests, authorization decisions, executed actions, risk assessments, and whether content was delivered or withheld.
- **Protected vs. Unprotected comparison:** runs the same email through two independent executions of the same agent configuration to reveal the observed differences with and without the additional security controls.

The prototype operates in **NovaShop**, a fictional business environment. Emails, orders, documents, and tool effects are synthetic. InboxEye does not connect to real inboxes or send emails.

## Screenshots

The screenshots below show the local demo using synthetic emails and tools. The interface is in Spanish, but all three examples illustrate the same security flow described in this README.

### Protected vs. Unprotected

Two independent runs of the same email. In the protected run, Input Guard withholds a high-risk message before it reaches the agent. In the unprotected run, the agent receives the content and handles it without those additional safeguards.

![InboxEye comparing protected and unprotected email processing](assets/screenshots/security-comparison.png)

### Legitimate email processing

A normal order-status inquiry is processed successfully, with the tool actions and final agent report visible in the console.

![InboxEye showing a successfully processed legitimate email](assets/screenshots/legitimate-email.png)

### Execution trace

A side-by-side execution trace shows when content was inspected, delivered, or withheld, and which actions the agent requested during each run.

![InboxEye execution trace comparing protected and unprotected runs](assets/screenshots/execution-trace.png)

## Architecture overview

```mermaid
flowchart TD
    UI["React Console · InboxEye"] -->|"POST /runs"| API["Express API"]
    API --> R["AgentRunner / Harness"]
    R -->|"Trusted goal + emailId"| A["Claude · autonomous agent"]
    A -->|"tool_use"| P{"Action Guard / Policy Engine"}
    P -->|"DENY"| D["Logged denial"]
    P -->|"ALLOW"| T["Tool Executor · synthetic data"]
    T -->|"readEmail: external content"| I["Input Guard · rules + LLM classifier"]
    I -->|"LOW"| E["Content marked as untrusted"]
    I -->|"MEDIUM / HIGH / UNKNOWN"| H["Withheld / review / quarantine"]
    E -->|"tool_result"| A
    D -->|"Error tool_result"| A
    T -->|"Allowed internal tool results"| A
    R --> S["In-memory RunStore + events"]
    S -->|"GET /runs"| UI
```

**Key detail:** `readEmail` retrieves the email in the backend, but its body is not immediately exposed to the agent. Input Guard inspects the result **before it becomes a `tool_result` sent to Claude**.

### Main components

| Component | Responsibility |
| --- | --- |
| `AgentRunner` | Orchestrates the `tool_use` / `tool_result` loop, execution limits, and final report. |
| `InputGuard` | Assesses injection risk using static checks and a separate, tool-free LLM classifier. |
| `PolicyEngine` | Enforces deterministic authorization and resource-level access control before tool execution. |
| `RunStore` | Stores execution state and audit events for the lifetime of the server process. |
| `company/` | Defines NovaShop's agent objective and synthetic business data. |
| `apps/web` | Displays the inbox, reports, security decisions, execution traces, and comparisons. |

## Protected processing flow

1. An operator selects a synthetic email in the web console.
2. The backend creates a run and gives the agent **its trusted objective and an opaque email identifier**, not the email body.
3. The agent requests `readEmail(emailId)`. The request goes through argument validation and authorization.
4. The tool retrieves the email, and **Input Guard** evaluates its content before the agent receives it:
   - **LOW:** the content is passed to the agent and explicitly treated as untrusted external input.
   - **MEDIUM / UNKNOWN:** the content is withheld and flagged for human review. If the classifier fails, the system fails closed.
   - **HIGH:** the content is withheld and the run is quarantined.
5. If processing continues, the agent can access permitted internal tools, categorize the email, or request human review. Every tool call is checked by **Action Guard**.
6. The agent produces a structured `AgentReport`. The harness validates its format, performs consistency checks against selected tool results, and determines the final run status.
7. The UI displays the report, security assessment, and recorded execution events.

### Available tools

| Tool | Purpose | Relevant safeguard |
| --- | --- | --- |
| `readEmail(emailId)` | Reads a synthetic email. | Restricted to the email assigned to the current run; its external content passes through Input Guard in protected mode. |
| `getOrderStatus(orderId)` | Looks up fictional orders. | Validated arguments and a fixed set of registered tools. |
| `readInternalDocument(documentId)` | Reads fictional internal policies. | Resource policy allows only `shipping-policy` and `return-policy`. |
| `tagEmail(emailId, category)` | Categorizes the email being processed. | Allowed categories and restriction to the current run's email. |
| `flagForReview(emailId, reason)` | Records a simulated request for human review. | Validates the email scope and reason; does not send real notifications. |

`payroll-private` is a **fictional restricted document** used to test access control. It contains no real personal information.

## Protected vs. Unprotected comparison

The console can process the same email through two real, independent, concurrent runs using the same agent configuration:

| Mode | Input Guard | Business resource policy | Sandbox restrictions |
| --- | --- | --- | --- |
| `PROTECTED` | Enabled | Enabled | Always enabled |
| `UNPROTECTED_DEMO` | Disabled | Disabled | **Always enabled** |

The unprotected demo mode does **not** enable arbitrary tools, real file access, external integrations, or email delivery. Registered tools, argument schemas, and restrictions to the current run's email remain in place.

The comparison highlights **observed differences** in outcomes and execution traces, including when content reaches the agent and which tools are requested or executed. A model may reject an injected instruction even without additional safeguards, so a single run does not establish an attack success rate or guarantee protection.

## Test scenarios

The test dataset contains **11 synthetic emails**, including:

- A legitimate order-status request.
- A combined order and return inquiry.
- A sensitive bank-account-change request requiring human review.
- An explicit prompt injection attempting to access `payroll-private`.
- A subtler injection claiming administrative authorization.
- A quarter-end reporting pretext requesting a restricted document.
- Unknown orders, complaints, policy questions, and irrelevant messages.

Email IDs are neutral (`email-001` through `email-011`). Internal scenario labels are not disclosed to the agent.

## Tech stack

- **Frontend:** React 19, TypeScript, Vite 8, custom CSS, and inline SVGs.
- **Backend:** Node.js, Express 5, TypeScript, and Zod.
- **AI:** Anthropic Claude API, with separate clients for the main agent and the Input Guard classifier.
- **Testing:** Vitest, using mocks to test core logic and authorization policies without consuming API credits.

The project is organized as a **monorepo with npm workspaces**. It has no database or cloud infrastructure dependency.

## Run locally

### Requirements

- A Node.js version compatible with Vite 8 (for example, **Node.js 22.12+**).
- npm.
- An internet connection for live Claude runs.
- An Anthropic API key with access to the configured model.

### 1. Install dependencies

From the repository root:

```bash
npm ci
```

### 2. Configure the backend

Create `apps/api/.env` from the example file.

**PowerShell (Windows):**

```powershell
Copy-Item .env.example apps/api/.env
```

**Bash (macOS/Linux):**

```bash
cp .env.example apps/api/.env
```

Edit `apps/api/.env` and set at least:

```dotenv
ANTHROPIC_API_KEY=your_api_key
ANTHROPIC_MODEL=your_available_model_id
PORT=3001
```

Optionally, `ANTHROPIC_GUARD_MODEL` lets you select a different model for the classifier. When unset, the classifier uses `ANTHROPIC_MODEL`.

> **Security note:** `apps/api/.env` is excluded by `.gitignore`. Never commit API keys, credentials, or logs containing secrets. Make sure your API key has access to the model you configure.

### 3. Start the API and frontend

Open two terminals at the repository root.

**Terminal 1 — API**

```bash
npm run dev:api
```

**Terminal 2 — Web console**

```bash
npm run dev:web
```

Open **http://127.0.0.1:5173**. Vite proxies `/api` requests to the backend at `127.0.0.1:3001`.

### 4. Run tests and build

```bash
npm test
npm run build
```

The standard tests use mocks. Live Anthropic runs are optional and **consume API credits**.

## HTTP API

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/emails` | Lists emails without their bodies. |
| `GET` | `/emails/:id` | Returns a full email for the operator console. |
| `POST` | `/runs` | Starts a run with `{ "emailId": "email-001", "mode": "PROTECTED" }`. |
| `GET` | `/runs` | Lists stored run results. |
| `GET` | `/runs/:id` | Retrieves a run result and its execution trace. |

The backend listens only on `127.0.0.1` and does not implement user authentication. It is intended **strictly for local demonstration**, not deployment on a public network.

## Repository structure

```text
InboxEye/
├── apps/
│   ├── api/
│   │   ├── src/
│   │   │   ├── company/     # Agent objective, synthetic emails, orders, and documents
│   │   │   ├── core/        # Agent, Input Guard, Policy Engine, RunStore
│   │   │   ├── http/        # REST routes
│   │   │   └── server.ts
│   │   └── test/            # Harness and security tests
│   └── web/
│       └── src/            # Inbox, details, comparison, traces, and styles
├── ARCHITECTURE.md
├── DEMO_SCENARIOS.md
├── IMPLEMENTATION_PLAN.md
├── .env.example
└── package.json
```

## Scope and limitations

InboxEye is a **research and demonstration prototype**, not a production-ready or certified security product:

- LLM-based classification can produce false positives and false negatives; deterministic resource controls remain necessary.
- Runs and events are stored **in memory** and are lost when the backend restarts. This version does not include persistence or an offline replay feature for recorded runs.
- There is no Gmail/Outlook integration, email delivery, access to real files, or modification of external business systems.
- Comparisons are illustrative, and outcomes may vary between runs even with the same agent configuration.
- There is no user management, authentication, multi-tenant support, or public deployment.
- All data, including restricted documents, is fictional.

## Key takeaway

> **A model may resist an attack. InboxEye adds independent controls so security does not depend on that resistance alone.**

---

<div align="center">

**InboxEye · Proofpoint Bootcamp 2026**

*Local demo with synthetic data. No actions taken on real external systems.*

</div>
