# Evaluating Paperclip: Value for Individual Developers and Teams

> **Research query:** What is the value of the Paperclip tool ([`paperclipai/paperclip`](https://github.com/paperclipai/paperclip))? Specifically, why would an individual developer find it valuable, and why would a team or company find it valuable?

![Infographic: When is Paperclip worth it? Compares Paperclip benefits for solo developers and teams, key limits, and a one-task pilot recommendation.](paperclip_value_infographic.png)

## Bottom line

**Paperclip lets you pick up, govern, and audit asynchronous agent work after a session ends.** It is an open-source, self-hosted **AI agent control plane** (Node.js 24.11+/Express 5 server, PostgreSQL 17 or embedded PGlite storage, React 19 UI, and a Rust `paperclip-runner` daemon) built around a **Bring Your Own Agents (BYOA)** design. Rather than shipping its own model or forcing you to rewrite agents in a proprietary SDK, Paperclip sits *above* existing coding harnesses and agent runtimes—Claude Code, OpenAI Codex, Cursor, Gemini CLI, OpenCode, Pi, Hermes, Grok Build, Kimi Code, GitHub Copilot, Google Antigravity, OpenClaw, shell processes, and HTTP endpoints—providing durable task threads, atomic checkout locks, goal hierarchy, scheduled routines, runtime-enforced review gates, brokered credentials, cost tracking, and immutable audit logs.

A key finding from inspecting the December 2026 codebase is how far Paperclip has evolved beyond its viral March 2026 "zero-human virtual company" pitch. The current platform targets **mixed human + agent workforces** across four pillars: (1) an *Agentic Task Manager* for daily work, (2) an *Org Chart for Agents* for managers, (3) *Agent Employee Training* (Skill Studio, evals, and versioned procedures) for enablers, and (4) an *Agentic OS* (multi-harness runner, sandboxes, governed MCP/app gateway, and budgets) for platform/IT teams.

- **[Value for an individual developer](#why-an-individual-developer-would-find-paperclip-valuable):** Paperclip earns its keep once you move past a single interactive terminal session into running multiple asynchronous agents, recurring background routines, or mixed harnesses across projects. The tangible savings are durable ticket-backed continuity across reboots, runtime-enforced completion checks (instead of relying on prompt obedience), scheduled routines without DIY cron scripts, zero-YAML GitHub PR review bots, and metered API spend caps. For one-off interactive coding—or for solo builders running exclusively on flat-rate Claude/ChatGPT subscriptions (which [record `$0` against Paperclip budgets](#figure-budget-stops))—it is usually unnecessary overhead.
- **[Value for a team or company](#why-a-team-or-company-would-find-paperclip-valuable):** Paperclip's deepest engineering investments address **multi-human + multi-agent accountability, confidentiality, and standardization**—problems that personal CLI tools and human issue trackers do not solve. Standout capabilities include per-human **[responsible-user attribution](#figure-shared-agent-accounts)** for shared agents (Git/GitHub and AI connections), a governed **170-connector Apps v2 / MCP tool gateway** with resource filters and optional prompt-injection filtering, **[private tasks and projects with audited break-glass](#figure-private-task-access)**, **Skill Studio + portable Git-backed company templates**, and **9 sandbox provider plugins**.
- **[Critical self-hosted due-diligence caveats](#seven-verified-self-hosted-gaps-and-security-caveats):** Code review surfaces real gaps between the enterprise vision and today's self-hosted open-source deployment. Self-hosted human auth is email/password only (federated SSO lives in Paperclip Cloud's `paperclip-id`), open self-signup (`authDisableSignUp`) defaults to `false`, the default `operator` role is overly permissive, self-hosted deployments remain single-node/filesystem-persistent, remote sandboxes and git worktrees still sit behind default-off experimental flags, GCP Secret Manager and HashiCorp Vault are `coming_soon`, plugin UIs run as unsandboxed same-origin JavaScript, and bring-your-own ticket systems (Jira/Linear/Asana on-ramps) remain planned (`⚪`). Combined with pre-`2026.416.0` **CVE-2026-41679** (CVSS 10.0 unauthenticated RCE) and extreme repo velocity (**875 commits in the 3 days** between `v2026.1214.0` and `0361d37b`), teams should treat Paperclip as high-privilege infrastructure, pilot narrowly, and [harden from day one](#mandatory-day-1-hardening-checklist-for-self-hosted-teams).

```mermaid
---
title: "Should you adopt Paperclip today?"
accTitle: "Paperclip adoption decision tree"
accDescr: "Three questions route an individual developer or engineering team to direct native tools, a solo local pilot, a hardened team pilot, or evaluating Paperclip Cloud."
config:
  layout: dagre
  flowchart:
    rankSpacing: 18
    nodeSpacing: 14
    wrappingWidth: 220
---
flowchart TD
  Q1{{"`**Async or multi-agent?**`"}}
  Q2{{"`**Team shares agents?**`"}}
  Q3{{"`**Need SSO or Jira sync?**`"}}

  NATIVE["`**Stay with native tools**<br/>Live CLI and CI suffice`"]
  SOLO["`**Try a local pilot**<br/>1–2 agents, one routine`"]
  TEAM["`**Pilot one team workflow**<br/>PR bots or one squad`"]
  CLOUD["`**Evaluate Cloud or wait**<br/>OSS lacks SSO, ticket sync`"]

  Q1 -->|No| NATIVE
  Q1 -->|Yes| Q2
  Q2 -->|No, solo| SOLO
  Q2 -->|Yes, team| Q3
  Q3 -->|No| TEAM
  Q3 -->|Yes| CLOUD

  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937

  class Q1,Q2,Q3 decision
  class SOLO,TEAM outcome
  class NATIVE,CLOUD muted
```

*Adopt Paperclip only when asynchronous continuity, recurring routines, or multi-human agent governance justify operating a dedicated control plane; teams requiring Single Sign-On (SSO) or Jira/Linear sync on day one should evaluate Paperclip Cloud or wait for open-source self-hosted (OSS) support.*

| If this describes you | Recommendation |
| --- | --- |
| You sit with one coding assistant until tests pass. | **Skip for now.** A second inbox and server add friction to a tight interactive loop. |
| You maintain several projects and spend mornings reconstructing overnight agent work. | **Run a solo local pilot** on one recurring job with 1–2 agents and measure time saved. |
| Several people delegate to shared agents, share tools, or need auditable spend and review gates. | **Pilot one hardened workflow** (zero-YAML PR review bots or one sandboxed squad) with named owners, distinct reviewers, and budgets. |
| Your issue tracker, CI, and native automations (e.g., GitHub Copilot coding agent) already cover your handoffs. | **Adopt only if Paperclip retires a manual step** or closes an accountability/governance gap. |

---

## What Paperclip Is and Where It Sits in the Stack

Paperclip is frequently misclassified as either an autonomous bot (like OpenClaw) or a code-first orchestration library (like LangGraph or CrewAI). Its documentation draws the boundary crisply (`docs/start/what-is-paperclip.md`, `README.md`): *"If OpenClaw is an employee, Paperclip is the company. The control plane doesn't run agents. It orchestrates them."*

```mermaid
---
title: "Where does Paperclip sit in the AI agent stack?"
accTitle: "Paperclip control plane ownership layers"
accDescr: "Human operators set goals, budgets, and approvals above the Paperclip control plane and Rust Runner, which orchestrate bring-your-own agent harnesses, optional remote sandboxes, and brokered GitHub and app connections."
config:
  layout: dagre
  flowchart:
    rankSpacing: 28
    nodeSpacing: 20
    wrappingWidth: 260
    subGraphTitleMargin:
      top: 6
      bottom: 18
---
flowchart TB
  BOARD["`**Human operators & board**<br/>Org chart, goals, budgets`"]

  subgraph CP["Paperclip control plane & Runner"]
    TASKS["`**Tasks & review policy**<br/>Locks, threads, status checks`"]
    CRED["`**Secrets & tool gateway**<br/>Per-human auth, MCP rules`"]
    SESS["`**Paperclip Runner (Rust)**<br/>Sessions, recovery, broker`"]
    TASKS -->|"dispatches &<br/>verifies runs"| SESS
    CRED -->|"mints run<br/>capabilities"| SESS
  end

  subgraph EXEC["Your runtimes & external systems"]
    AGENTS["`**Bring-your-own agents**<br/>Claude, Codex, Cursor, OpenClaw`"]
    SANDBOX["`**Remote sandboxes**<br/>9 providers (experimental)`"]
    TOOLS["`**GitHub & 170 apps**<br/>Brokered tokens, OIDC, MCP`"]
  end

  BOARD ==>|"assigns work &<br/>approves gates"| TASKS
  BOARD -->|"sets caps &<br/>tool policies"| CRED
  SESS -->|"runs local or<br/>gateway agents"| AGENTS
  SESS -.->|"optional<br/>sandbox run"| SANDBOX
  CRED -->|"brokers API &<br/>MCP calls"| TOOLS
  AGENTS -->|"calls gateway &<br/>managed git/gh"| TOOLS

  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3

  class BOARD outcome
  class TASKS,CRED,SESS focus
  class AGENTS,TOOLS,SANDBOX muted
  class SANDBOX proposed

  style CP fill:none,stroke:#3B78C2
  style EXEC fill:none,stroke:#6B7280
```

*Paperclip sits above your existing coding harnesses and external tools as a governed control plane, separating durable task state, Model Context Protocol (MCP) rules, and OpenID Connect (OIDC) / brokered credentials from agent execution.*

### How Paperclip Compares to Adjacent Tools

- **Versus coding harnesses (`Claude Code`, `Codex`, `Cursor`, `Gemini CLI`, `OpenCode`, `OpenClaw`):** Those are the *workers*. Paperclip invokes them via built-in or npm adapters and the Rust `paperclip-runnerd` daemon, feeds them task/goal context and skills, tracks token spend and transcripts, and resumes sessions across runs.
- **Versus orchestration frameworks (`LangGraph`, `CrewAI`, `AutoGen`):** Those are *code libraries* for programming an agent's internal reasoning graph. Paperclip operates a layer higher: you can wrap a LangGraph or CrewAI agent behind Paperclip's `process` or `http` adapter so Paperclip owns its queue, budgets, approvals, and audit trail.
- **Versus human issue trackers (`Linear`, `Jira`, `Asana`):** Pointing an agent at Jira or Linear forces you to build atomic checkout locking, short-lived run JWTs, warm session resumption, per-run cost capture, runtime-enforced review loops, and credential brokering yourself. Paperclip ships those invariants natively—at the cost of introducing a separate task surface until "Bring-your-own-ticket-system" (`⚪` planned in `ROADMAP.md`) ships.
- **Versus single-vendor automations (`GitHub Copilot` coding agent & automations, CI):** If all you need is turning a GitHub issue into a pull request or running scheduled repository workflows inside one vendor ecosystem, native GitHub tooling and deterministic CI are simpler. Paperclip wins when multiple harnesses, non-GitHub tools, or multi-party human/agent review gates must carry one piece of work through several decisions.

### Core Execution Mechanics and Practical Subtleties

In Paperclip, a **company** is an isolated workspace for people, agents, goals, permissions, and budgets. Humans act as the **board** for hiring, strategy, and budget decisions; you can ask a **CEO** agent to decompose goals and delegate, or assign concrete tasks directly. Three runtime mechanics shape day-to-day behavior:

1. **Routines create work; heartbeats run agents.** Schedules, webhooks, or API calls create assigned tasks, and assignment or follow-up wakes the assigned agent (periodic timer heartbeats are optional). By default, routines use `concurrencyPolicy = "coalesce_if_active"` and `catchUpPolicy = "skip_missed"` (`packages/db/src/schema/routines.ts`). That is ideal for a morning digest, but any webhook queue where every event must be processed needs explicit policy overrides (`always_enqueue`, `enqueue_missed_with_cap`) and delivery testing.
2. **The task carries cross-agent handoffs.** Each ticket stores its brief, parent/goal ancestry, threaded comments, revisioned Markdown documents (with passage-level comments), artifacts, and run transcripts. Adapter session resumption (`agent_task_sessions`) is uniquely keyed by `(company, agent, adapter, task)` (`packages/db/src/schema/agent_task_sessions.ts`). Resuming the *same* agent keeps warm session state, but handing a task from a Claude Code implementer to a Codex reviewer requires writing commits, test evidence, and open uncertainties into the task itself.
3. **Atomic single-ticket checkout does not prevent cross-ticket file collisions.** Checking out a task validates unresolved blockers and acquires an execution lock via conditional database update (`409 Conflict` on contention), and clearing a blocker wakes dependent work (`server/src/services/issues.ts`, `issue-dependency-wakeups.ts`). However, two *separate* tickets can still edit the same file concurrently unless you configure isolated execution workspaces/worktrees and normal merge checks.

### Stable Surface vs Opt-In Experiments

Inspecting `packages/shared/src/validators/instance.ts` separates what is production-default on self-hosted instances from what remains explicitly unsupported under `docs/guides/board-operator/experimental-features.md` (which warns that experimental features carry no compatibility, migration, or rollback guarantees):

| Maturity Status | Notable Capabilities (`packages/shared/src/validators/instance.ts`) |
| --- | --- |
| **Graduated / Default-ON (`true`)** | Native Rust Runner (`enableNativeRunner`), Apps & Connections (`enableApps`), Public MCP (`enablePublicMcp`), GitHub Review Bots (`enableGitHubReviewBots`), Agent Chat (`enableAgentChat`), Artifacts v1 (`enableArtifactsV1`), AWS Connector, Self-Managed Google Workspace Connector, workspace branch reconciliation/repair. |
| **Experimental / Default-OFF (`false`)** | Remote Environments / sandbox management (`enableEnvironments`), Managed Sandbox Only (`enableManagedSandboxOnly`), Isolated Workspaces (`enableIsolatedWorkspaces`, `enableIsolatedWorkspacesByDefault`), Worktree Run Execution (`enableWorktreeRunExecution`), Chat Connectors (Slack/Discord/Telegram/Teams), Memory Connectors (Mem0/Zep/Supermemory/Cognee/Honcho), Record Databases (`enableRecords`), Decision Queues (`enableDecisions`), Code Mode (`enableCodeMode`), Antigravity Swarm. |

---

## Why an Individual Developer Would Find Paperclip Valuable

For a solo developer, Paperclip's real value is shifting from **babysitting ephemeral terminals** to **supervising durable asynchronous work** across multiple projects or recurring chores.

### Eliminating Multi-Terminal Chaos With Durable Continuity

Maintaining two or three repositories across evenings or interruptions creates a familiar tax: remembering which terminal owned which branch, finding yesterday's reproduction command, and losing active sessions on reboot. Paperclip stores every task's brief, comments, revisioned docs, work products, and run transcripts in PostgreSQL, locks active tickets against duplicate runs, and recovers warm provider sessions across restarts via `paperclip-runnerd`. A mobile-ready web UI (`pnpm dev:mobile`) and **Agent Chat** let you kick off tasks, inspect diffs/artifacts, answer agent questions, and approve gates from your phone.

### Zero-Friction Local Start and Multi-Harness Freedom

Running `npx paperclipai@latest onboard --yes` starts a self-contained local server in `local_trusted` loopback mode backed by **embedded PostgreSQL (PGlite)**—no Docker, cloud account, or external database required. For a clean evaluation, `npx paperclipai test-drive` launches a foreground instance pre-initialized with a CEO agent against a single API key (retaining its temporary data directory and credentials after exit).

Because Paperclip is harness-agnostic, a solo builder can assign Claude Code to architecture, Codex to implementation and tests, a cheaper OpenCode/OpenRouter model to triage, and a shell `process` adapter to deterministic checks—all sharing one backlog and skill set. ACP-capable adapters (`claude_local`, `codex_local`, `gemini_local`) stream live reasoning deltas, context-window usage, and tool cards into the UI.

### Native Scheduled Routines Without DIY Cron Glue

Instead of maintaining fragile cron jobs whose logs vanish into `/var/log`, Paperclip **Routines** bind cron schedules, webhooks, or API triggers directly to an assigned agent and project, spawning tracked issues with built-in concurrency and catch-up policies. A practical first solo workflow is a morning CI-failure triage routine: a read-only agent inspects failed runs, posts the failing link, minimal reproduction, suspected cause, and links duplicate failures to existing tickets. Only when the diagnosis holds up do you assign a separate writable implementation task asking for a patch and regression test—while keeping final merge control yourself.

### Runtime-Enforced Verification Instead of Prompt Wishful Thinking

Rather than hoping an agent remembers prompt instructions to summarize work or ask for review, Paperclip enforces follow-through in the server:

| Mechanism | Failure Mode Prevented | Server-Enforced Behavior & Verified Edge Cases |
| --- | --- | --- |
| **Comment-required backstop** (`docs/guides/execution-policy.md`) | Silent completions with no summary of changes or blockers. | Every issue-bound run must post an issue comment; if omitted, the server automatically queues one `missing_issue_comment` retry before marking `retry_exhausted`. |
| **Native status arbitration** (`doc/architecture/native-status-arbitration.md`) | Agents hallucinating "done" or claiming a PR merged. | `classifyNativeEvidence()` validates model claims against durable records (work products, approvals, and **live GitHub PR merge verification**) before committing workflow state. |
| **Ordered review & approval stages** (`server/src/services/issue-execution-policy.ts`) | Unreviewed code closing directly or infinite agent ping-pong. | Intercepts `done` into `in_review`, routing through chained human/agent stages and returning `changes_requested` back to the implementer. **Two edge cases to configure carefully:** (1) a review stage listing *only* the implementer can be skipped—always pick a distinct reviewer; (2) after 3 consecutive agent change requests (`DEFAULT_MAX_REVIEW_ROUNDS`), Paperclip escalates to `responsibleUserId` or `createdByUserId` with a sticky hold—**without either set, the loop keeps cycling.** |
| **Opt-in Task Watchdog** (`doc/TASK-WATCHDOG.md`) | Multi-step subtrees silently stalling on a false blocker. | Hashes resting subtree state and wakes a server-scoped verifier agent, preventing it from bypassing formal approvals or editing unrelated tasks. |
| **Worktrees & supervised services** (`execution-workspaces-and-runtime-services.md`) | Agents clobbering your main checkout or leaving orphaned dev servers. | Isolated git worktrees and managed dev-server services exist, though `enableIsolatedWorkspaces` and `enableWorktreeRunExecution` remain **default-off experimental flags**. |

### Metered API Guardrails and Zero-YAML PR Review Bots

- **Real dollar caps for API keys:** Monthly agent/company limits and lifetime project caps warn at 80% and auto-pause at 100%, protecting solo builders from overnight API runaway bills.
- **Zero-YAML PR review bots:** Any local agent can run as a dedicated GitHub PR reviewer publishing structured `0–5` commit-bound assessments (`Paperclip Review` check runs) in advisory mode with zero GitHub Actions YAML. Even on a localhost laptop, enrolling with Paperclip Cloud relays signed webhooks outbound without ngrok or public TLS (alternatively, direct public HTTPS works without Cloud).

### Honest Solo Expectations and Caveats

Two public practitioner accounts keep expectations grounded:

- [Eric Brookfield](https://ericbrookfield.com/2026/03/28/i-stopped-prompting-ai-and-started-managing-it/) ran roughly the same 2–4 agents as before; the durable value came from retaining a backlog and feature thread across projects rather than org-chart complexity, and he paused two extra specialist roles he had added early.
- [Adriana Villela](https://adrianavillela.com/post/the-great-autonomous-ai-experiment/) got a working first pass from a single agent, found multi-agent setups needed explicit handoff instructions, and still had to step in after roughly an hour of stalled debugging to direct a rollback—the board surfaced the failure, but human judgment still had to spot the bad diagnosis.

Two additional solo gotchas matter immediately:

1. **Subscription billing blind spot:** Budgets count **`billed_cents` only** (`docs/guides/board-operator/costs-and-budgets.md`). Claude Pro/Max and ChatGPT/Codex subscription runs record `$0` and **[never trigger budget warnings or hard stops](#figure-budget-stops)** (Provider Quota Windows on the Providers tab are display-only and disconnected from budgets).
2. **Org-chart token burn:** Deep CEO → CTO → Engineer hierarchies burn tokens on coordination chatter and can devolve into corporate roleplay if goals are vague. Start flat with 1–2 concrete agents.

---

## Why a Team or Company Would Find Paperclip Valuable

While solo builders mainly gain asynchronous continuity and routines, **Paperclip's heaviest engineering investment targets multi-human organizations running shared AI agents**—solving identity, confidentiality, governance, and standardization problems that personal assistants ignore.

### Shared Agents With Responsible-User Attribution

Teams deploying shared coding or ops agents typically fall into the **"god-mode service account" trap**: every agent shares one bot GitHub token and one company API key, destroying auditability and widening blast radius. Paperclip breaks this across three subsystems:

- **Per-user managed GitHub identity (`doc/execution-github-identity.md`):** Shared agents execute `git` and `gh` under the GitHub identity of the **human whose accepted instructions they are carrying out**, propagated across continuations, retries, and delegations. Paperclip stages token-free `git`/`gh` launchers backed by a session-scoped credential broker; raw tokens never enter the long-lived provider process, ambient host SSH/Git credentials are disabled, low-trust runs never receive raw credentials, and unavailable grants fail visibly instead of silently falling back to a teammate. *(Important caveat: blocking `gh repo create`/`fork` is documented as guidance, not a hard security boundary—see [self-hosted security caveats](#seven-verified-self-hosted-gaps-and-security-caveats).)*
- **Personal vs. shared AI Connections (`doc/connections/AI-CONNECTIONS.md`):** Separates *which humans may use a credential* from *which agents may invoke it*. One shared engineering agent can bill Alice's AI account on Alice's tasks and Bob's on Bob's (`mode: "responsible_user"`), or draw from a scoped team pool (`mode: "shared"`), without changing the agent's harness.
- **User-specific secret slots (`docs/deploy/secrets.md`):** Shared agents or projects can declare `user_secret_ref` slots resolved from the responsible user's encrypted secret record at dispatch time, failing closed if missing. Note that for automated runs without an explicit human initiator, attribution can fall back to a configured responsible member or company default—verify run identity before relying on automated logs for compliance.

[The shared-agent accounts diagram](#figure-shared-agent-accounts) traces how a human-initiated task branches between responsible-user GitHub access checks and personal or team-pool AI billing.

<div id="figure-shared-agent-accounts">

```mermaid
---
title: "Whose account does a shared agent use?"
accTitle: "GitHub identity and AI billing for shared agents"
accDescr: "Managed GitHub commands use the responsible human’s identity and fail if the grant is missing. AI connections can bill a personal account or a team pool. Removing a member revokes their personal connection grants."
config:
  layout: dagre
  flowchart:
    rankSpacing: 22
    nodeSpacing: 14
    wrappingWidth: 200
---
flowchart TD
  AGENT["`**Shared agent**<br/>Human-initiated work`"]
  USER["`**Responsible user**<br/>Gave the instructions`"]
  GIT{{"`**Has GitHub access?**`"}}
  AI{{"`**AI billing mode?**`"}}
  OWN["`**User’s identity**<br/>Even on retries`"]
  FAIL["`**Access fails**<br/>No substitute`"]
  PERSONAL["`**Individual**<br/>User’s account`"]
  POOL["`**Team pool**<br/>Limited scope`"]
  LEFT["`**Personal grants**<br/>Revoked`"]
  AGENT -->|"Managed git and gh"| USER
  AGENT -->|"AI connection"| AI
  USER -->|"Needs a grant"| GIT
  GIT -->|Yes| OWN
  GIT -.->|No| FAIL
  AI -->|"Responsible user"| PERSONAL
  AI -->|Shared| POOL
  PERSONAL -->|"Member removed"| LEFT
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class AGENT,USER,OWN,PERSONAL,POOL,LEFT focus
  class GIT,AI decision
  class FAIL risk
```

_GitHub access fails if the responsible user lacks a grant, even when the team shares an AI account._

</div>

### Governed Tool and MCP Access With Prompt-Injection Defense and OIDC

Paperclip's Apps v2 substrate (`doc/connections/README.md`, `SECURITY-THREAT-MODEL.md`) centralizes third-party integration control so teams do not scatter raw OAuth tokens or direct MCP keys across developer laptops:

- **Brokered credential plane:** **170 connector modules** (`server/src/services/connectors/`) plus custom remote MCP servers resolve credentials server-side from `company_secrets` (local encryption or **AWS Secrets Manager** with metadata-only remote import and IAM workload identity). Agents hold only short-lived run JWTs.
- **Deny-by-default & quarantine:** New connections grant zero agent access until explicitly bound. Broad providers require resource filters (GitHub repo/org allowlists, Slack channels, Google Drive folders), per-action rules (`Allowed`, `Ask first` human approval gate, or `Off`), and automatic **quarantine** whenever a server exposes a new or schema-drifted write tool.
- **Prompt-injection defense (`doc/prompt-injection-prevention.md`):** Untrusted tool outputs, MCP resources, and Google Workspace content pass through built-in pattern guards plus an optional OpenRouter LLM safety classifier (default `openai/gpt-oss-safeguard-20b`, tracked in Costs, 10-second timeout, 256 KiB payload cap, failing closed to `prompt_injection_blocked` on unsafe verdicts and falling back to regex on outages).
- **Outbound OIDC Workload Identity (`docs/api/workload-identity.md`):** Companies can publish `ES256` JWKS discovery endpoints (`/oidc/companies/{companyId}/.well-known/openid-configuration`) to mint 5-minute connection-bound tokens for AWS `AssumeRoleWithWebIdentity`, eliminating static cloud IAM keys. *(Note: discovery returns `404` unless the instance has a public, port-free HTTPS address—creating an architectural trade-off with private VPN-only hosting.)*

[The GitHub approval diagram](#figure-github-approval) contrasts bound gateway calls governed by per-action rules with standard-trust shell commands that can call GitHub directly using a brokered token.

<div id="figure-github-approval">

```mermaid
---
title: "When can a GitHub action bypass approval?"
accTitle: "The limits of Paperclip’s Ask first rule"
accDescr: "The gateway can require a human decision on an action. A standard-trust shell command with a brokered token can call GitHub directly, outside that rule."
config:
  layout: dagre
  flowchart:
    rankSpacing: 24
    nodeSpacing: 18
    wrappingWidth: 225
---
flowchart TD
  PATH{{"`**Which GitHub route?**`"}}
  GATE["`**Bound connection**<br/>Resource filters apply`"]
  SHELL["`**Standard-trust shell**<br/>With a brokered token`"]
  RULE{{"`**Which action rule?**`"}}
  ASK["`**Approval**<br/>Human decides`"]
  ALLOW["`**Permitted**<br/>No prompt`"]
  OFF["`**Disabled**<br/>Blocked`"]
  DIRECT["`**Direct GitHub call**<br/>Outside Ask first`"]
  GUARDS["`**Protect branches**<br/>Require review`"]
  PATH -->|"Gateway tool"| GATE
  PATH -->|"Managed git or gh"| SHELL
  GATE -->|"Checks action"| RULE
  RULE -->|"Ask first"| ASK
  RULE -->|Allowed| ALLOW
  RULE -->|Off| OFF
  SHELL -.->|"Can call directly"| DIRECT
  DIRECT -.->|"Recommended"| GUARDS
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class PATH,RULE decision
  class GATE,ASK,ALLOW,OFF,SHELL,GUARDS focus
  class DIRECT risk
```

_Protect branches and require human review because the gateway’s “Ask first” rule only covers actions routed through it._

</div>

### Multi-Human Collaboration With Dispatch Fairness and Private Work

- **Mixed human + agent coordination & cross-department handoffs:** Humans and agents coexist as assignees, reviewers, and approvers. For example, a support-triage agent can cluster recurring complaints, a product owner validates the pattern, and a documentation agent drafts a help article linked to the investigation—requiring an editor's approval while holding zero publishing credentials.
- **4-tier fairness-bounded dispatch (`doc/heartbeat-internals.md`):** When shared agents hit concurrency limits, Paperclip prioritizes human-requested runs and human-created task trees ahead of background routines and recovery retries, while enforcing aging and recovery shares (`OLDEST_DISPATCH_SHARE`, `RECOVERY_DISPATCH_SHARE`) so neither human tasks nor recovery starve.
- **Private tasks & projects with audited break-glass (`doc/ISSUE-PRIVACY.md`):** Sensitive work (HR, M&A, security incidents) can be marked private; privacy cascades atomically across descendants, comments, attachments, search, transcripts, WebSockets, and plugins (plugins act as non-member principals with no bypass). Company owners and admins do **not** silently inherit read access: emergency inspection requires `?breakGlass=true`, which writes both an `issue.break_glass_read` audit row **and** a visible warning notice directly on the private task, while non-members continue seeing redacted timing/cost metadata for budget oversight.
- **Multi-organization isolation & offboarding:** One deployment isolates multiple business units, and removing a departing team member automatically sweeps their personal connection grants (`sweepMemberConnectionAccess` in `server/src/services/access.ts`).

[The private task access diagram](#figure-private-task-access) contrasts audited break-glass reads and redacted non-member views with an authorized shared agent that can still copy facts to external tools.

<div id="figure-private-task-access">

```mermaid
---
title: "What does a private task protect?"
accTitle: "Private task access and the limits of confidentiality"
accDescr: "Non-members see redacted timing and cost information. An emergency read by an owner or administrator creates both an audit entry and a task warning. Authorized agents can still copy facts elsewhere."
config:
  layout: dagre
  flowchart:
    rankSpacing: 28
    nodeSpacing: 18
    wrappingWidth: 220
---
flowchart TD
  TASK["`**Private task**<br/>Subtasks inherit privacy`"]
  META["`**Redacted view**<br/>Timing and cost`"]
  ADMIN["`**Emergency read**<br/>Requires break-glass`"]
  AGENT["`**Shared agent**<br/>Reads contents`"]
  AUDIT["`**Audit log**<br/>Records the read`"]
  NOTICE["`**Task warning**<br/>Visible to readers`"]
  LEAK["`**Disclosure risk**<br/>Shared memory<br/>or external tools`"]
  TASK -->|"Non-member view"| META
  TASK -->|"Owner or admin<br/>in emergency"| ADMIN
  TASK -->|"Authorized read"| AGENT
  ADMIN -->|"Writes"| AUDIT
  ADMIN -->|"Also shows"| NOTICE
  AGENT -.->|"May share facts"| LEAK
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class TASK,ADMIN,AGENT focus
  class META,AUDIT,NOTICE outcome
  class LEAK risk
```

_A private task limits who can read it, yet an authorized agent can still disclose its contents._

</div>

### Organizational Standardization Through Skill Studio and Portable Teams

Most teams struggle with "prompt sprawl"—bespoke local prompts that drift across engineers. Paperclip turns procedures into managed organizational assets:

- **Skill Studio & evals (`doc/skills-and-teams-catalog.md`):** Teams author, version, and restore org-wide `SKILL.md` bundles classified by trust tier (`markdown_only`, `assets`, `scripts_executables`), test changes against saved inputs, and pin exact immutable skill versions per run. For example, a missed edge case in a CSV export can become a standing regression test for your reviewer skill.
- **Portable Git company packages (`importing-and-exporting.md`):** Entire setups (`COMPANY.md`, `AGENT.md`, `PROJECT.md`, `SKILL.md`, `.paperclip.yaml`) export to Git with secret scrubbing and import with collision handling (`rename`/`skip`/`replace`) and **pause-on-import** enabled by default.
- **Real-world dogfooding evidence (PRs [#22995](https://github.com/paperclipai/paperclip/pull/22995) & [#22996](https://github.com/paperclipai/paperclip/pull/22996)):** Paperclip's own GitHub Review Bot caught a concrete discrepancy where a setup guide claimed review bots worked without an experimental toggle while `instance-settings.ts` still defaulted `enableGitHubReviewBots` to `false`. The immediate follow-up PR flipped the default and updated the guide; Paperclip tracked successive reviews on one task while binding each GitHub check run strictly to the reviewed commit SHA. While public threads cannot measure missed bugs or net time saved, this demonstrates verifiable, commit-bound review checking claims against surrounding code.

### Remote Sandboxing and Enterprise Observability

Nine sandbox provider plugins (`boxd`, `cloudflare`, `createos`, `daytona`, `e2b`, `exe-dev`, `kubernetes`, `modal`, `novita`) plus instance policies (`executionMode: "kubernetes"`, `enableManagedSandboxOnly`) let platform teams move untrusted agent execution off laptops. Opt-in OpenTelemetry (`OTEL_EXPORTER_OTLP_ENDPOINT`), Sentry monitoring, and full activity logs provide standard operational hooks.

---

## Costs and Self-Hosted Security Boundaries

Reconciling Paperclip's documentation with its actual server code highlights **critical operational nuances and seven self-hosted gaps** every evaluator must weigh before adoption.

### Budget Mechanics as Guardrails Rather Than Billing Firewalls

New dollar policies (`docs/guides/board-operator/costs-and-budgets.md`, `server/src/services/budgets.ts`) default to an 80% warning and a 100% hard stop (company/agent windows reset on UTC calendar months; project budgets are lifetime by default and isolate stops to that project). Four details matter in practice:

1. **Spend can overshoot the cap:** Providers often report costs only when a run finishes, and stopping in-flight work takes time—Paperclip is not a provider invoice ceiling.
2. **Concurrency reservation is off by default:** `reservationCents` defaults to `0`. Configure it on tight budgets to stop parallel starts from slipping past remaining headroom (note that reservation holds apply to `$0` subscription runs too).
3. **Unpriced usage halts work by default:** `unpricedUsagePolicy` defaults to `block`. A complete usage receipt without a reliable price opens a hard stop that **cannot be bypassed by raising the budget**—you must resolve pricing or switch to `allow`.
4. **Subscriptions record `$0`:** [As noted above](#honest-solo-expectations-and-caveats), flat-rate Claude/Codex seats never trip budget thresholds.

[The budget stops diagram](#figure-budget-stops) traces the launch-time reservation path and post-run pricing checks that separate metered caps, flat-rate subscription runs, and default unpriced-usage blocks.

<div id="figure-budget-stops">

```mermaid
---
title: "When can Paperclip stop work over cost?"
accTitle: "Budget decisions before a run and after usage is reported"
accDescr: "Reservations can hold launches even for subscriptions. Billed spend counts toward dollar limits. Flat-rate subscription runs add zero dollars. An unpriced receipt blocks work by default."
config:
  layout: dagre
  flowchart:
    rankSpacing: 25
    nodeSpacing: 14
    wrappingWidth: 205
---
flowchart TD
  WHEN{{"`**Which budget check?**`"}}
  HOLD["`**Reservation**<br/>Off by default`"]
  START["`**May block runs**<br/>Even flat-rate ones`"]
  USAGE{{"`**Reliable price?**`"}}
  PRICE{{"`**Billing model?**`"}}
  BILL["`**Dollar budget**<br/>Counts billed cents`"]
  CAP["`**Default limits**<br/>Warn at 80%<br/>Pause at 100%`"]
  FLAT["`**Claude or Codex**<br/>Flat rate adds $0`"]
  QUOTA["`**Provider quota**<br/>Display only`"]
  MISS["`**Default stop**<br/>Unpriced usage`"]
  FIX["`**Fix pricing**<br/>Or allow unpriced<br/>usage`"]
  WHEN -.->|"Optional at launch"| HOLD
  HOLD -.->|"Budget too low"| START
  WHEN -->|"Complete usage receipt"| USAGE
  USAGE -->|Yes| PRICE
  PRICE -->|Metered| BILL
  PRICE -->|Subscription| FLAT
  USAGE -.->|"No"| MISS
  BILL -->|"Triggers"| CAP
  FLAT -->|"No budget trigger"| QUOTA
  MISS -->|"A higher cap<br/>cannot lift it"| FIX
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class WHEN,USAGE,PRICE decision
  class HOLD,BILL,CAP,FLAT,QUOTA,FIX focus
  class START,MISS risk
```

_Flat-rate runs add zero dollars but can face reservation holds, while unpriced usage blocks work by default._

</div>

### Seven Verified Self-Hosted Gaps and Security Caveats

1. **No self-hosted human SSO & open self-signup default:** Although the README's Pillar 4 cites *"SSO, GRC, RBAC & cost controls,"* `server/src/auth/better-auth.ts` configures **email-and-password authentication only** in OSS; federated OIDC sign-in (`paperclip-id` at `id.paperclip.ing`) lives in Paperclip Cloud. Moreover, `authDisableSignUp` in `server/src/config.ts` defaults to `false` unless explicitly set via `PAPERCLIP_AUTH_DISABLE_SIGN_UP=true`.
2. **Overly permissive default `operator` RBAC role:** Inspecting `grantsForHumanRole()` (`server/src/services/company-member-roles.ts`) shows that the default `operator` role (and legacy `"member"` invites) receives **14 broad permissions**—including `agents:create`, `agents:configure`, `skills:create`, `environments:manage`, `users:invite`, `tools:manage_connections`, and `tools:admin`. Teams requiring least privilege must explicitly narrow human grants.
3. **High-consequence RCE blast radius (CVE-2026-41679):** Prior to `2026.416.0`, Paperclip suffered a **CVSS 10.0 unauthenticated Remote Code Execution** chain combining open self-signup, auth-flow escalation, and a missing instance-admin check on company import to run arbitrary host commands via process adapters. Patched in `2026.416.0`+, it remains a stark reminder: never expose an agent control plane directly to the public internet; run behind VPN/Tailscale or private networking and keep releases current.
4. **Explicitly documented DLP, secret, shell-escape, and isolation boundaries:**
   - *Shell `git`/`gh` [bypasses gateway `"Ask first"`](#figure-github-approval) (`doc/execution-github-identity.md`):* Blocking `gh repo create`/`fork` is guidance, **not a security boundary**—any standard-trust command receiving a brokered token can call the GitHub API directly. Pair with narrow repository scopes, protected branches, and required human reviews.
   - *Low-trust preset ≠ runtime sandbox (`docs/guides/board-operator/github-review-bots.md`):* Clicking **Change to low trust agent** applies Paperclip API containment only; on self-hosted instances it does **not** provision a sandbox. Configure sandbox/workspace isolation separately before reviewing untrusted external PRs. Furthermore, running remote native ACPX (including Claude Code) or OpenCode in self-hosted sandboxes currently requires an operator-supplied provider pack (`PAPERCLIP_RUNNER_REMOTE_PROVIDER_PACK_PATH`), whereas Codex with managed MCP works without one.
   - *Task ACLs are not DLP (`doc/ISSUE-PRIVACY.md`):* A shared agent legitimately [reading a private task](#figure-private-task-access) could write learned facts to shared memory or external tools (`trust-agent`). Isolate sensitive workloads onto dedicated trusted agents and workspaces.
   - *Secret masking & prompt-injection limits (`docs/deploy/secrets.md`, `doc/prompt-injection-prevention.md`):* Log redaction (`***REDACTED***`, exact match, `>= 8` chars) prevents accidental leaks but cannot stop a compromised agent from base64-encoding a secret; prompt-injection classifiers are best-effort and cannot roll back an external write that already ran.
5. **Cloud touchpoints & single-node self-hosted topology:**
   - One-click managed GitHub App / OAuth connections (and zero-ngrok localhost review bots) require **enrolling your self-hosted instance with Paperclip Cloud** as a sealed OAuth/webhook relay (`doc/connections/GITHUB.md`; tokens seal to your instance's X25519 key and store locally). Air-gapped or zero-Cloud teams must configure manual GitHub Apps + direct public HTTPS ingress or PATs.
   - Self-hosted architecture assumes a **single-node, filesystem-persistent** server (even `docs/deploy/aws-ecs.md` deploys a single ECS task over RDS + EFS).
   - **GCP Secret Manager** and **HashiCorp Vault** remain `coming_soon` (`docs/deploy/secrets.md`); only `local_encrypted` and `aws_secrets_manager` run today.
   - **Outbound OIDC discovery** returns `404` unless the server has a public, port-free HTTPS URL, conflicting with private-only network isolation.
6. **Unsandboxed plugin UIs and default opt-out telemetry:** Plugin UI bundles execute as **same-origin ES modules** inside the main frontend (`doc/plugins/PLUGIN_SPEC.md`)—manifest capabilities gate worker RPCs only, so treat every installed plugin as fully trusted code. Anonymous usage telemetry is enabled by default (`PAPERCLIP_TELEMETRY_DISABLED=1` or `DO_NOT_TRACK=1` disables it).
7. **Second-backlog friction and rapid code churn:** Bring-your-own ticket systems (Jira/Linear/Asana) remain `⚪` planned in `ROADMAP.md`, forcing teams to decide which system owns status. Meanwhile, ~290 commits/day and daily canaries mean teams should pin stable releases and avoid building critical processes on default-off experimental flags.

---

## Side-by-Side Value Matrix

| Dimension | Individual Developer | Team / Company |
| --- | --- | --- |
| **Primary pain solved** | Managing 3–20 async agent sessions across reboots, projects, and recurring chores without babysitting terminal tabs. | Turning unattributed, ad hoc personal agent usage into governed, auditable, shared organizational capacity. |
| **Highest-leverage features** | Zero-config `onboard --yes` (PGlite); multi-harness BYOA; scheduled routines; comment/evidence/review backstops; zero-YAML PR bots; mobile UI. | Per-human GitHub & AI-account attribution; 170-connector Apps v2/MCP gateway + resource filters & quarantine; private tasks with audited break-glass; Skill Studio + portable templates; 9 sandbox providers; OIDC workload identity. |
| **Cost & infra profile** | Free locally (MIT); zero hosting cost; pay only LLM API keys or existing CLI subscriptions. | Free OSS self-hosted (single-node Docker/ECS + Postgres + optional S3/EFS + sandbox/LLM costs) or waitlist Paperclip Cloud. |
| **Budget enforcement reality** | Effective for metered API keys (configure `reservationCents`); **blind to flat-rate subscriptions** (`$0`). | Effective for company/project/agent API caps and stopping runaway loops—same `$0` blind spot for subscription seats and slight overshoot latency. |
| **Biggest friction / risk** | Overkill for quick live coding; org-chart token burn; fast churn on experimental flags. | No self-hosted SSO; permissive default `operator` role; single-node scaling; no Jira/Linear on-ramp yet; RCE/exfiltration blast radius if misconfigured. |
| **Recommended stance** | **Adopt selectively** once async multi-agent work or recurring routines outgrow raw terminals. | **Pilot narrowly first** (PR review bots or one hardened squad); evaluate Paperclip Cloud if SSO and managed multi-tenant ops are mandatory. |

---

## A Fair Adoption Test and Day-1 Hardening Checklist

Compare Paperclip against the simplest workflow you would actually run (interactive CLI, deterministic CI, or native GitHub Copilot automations).

### Four-Step Quantitative Pilot for Solo Developers or Teams

1. **Pick one recurring, verifiable workflow.** Keep repositories, models, and acceptance criteria identical across baseline and pilot. *Solo:* morning read-only CI build triage. *Team:* advisory-only GitHub PR Review Bot (`low_trust_review` preset) on one repository, or one sandboxed squad with personal GitHub attribution and Skill Studio.
2. **Start flat and stress-test failure paths.** Use 1 agent + 1 human reviewer (never self-review; set a responsible human so 3-round review escalations do not loop forever). Deliberately test a rejected review, a repeated routine trigger, and an interrupted session to verify the next owner can resume from the ticket alone. For local evaluation, use `npx paperclipai test-drive`.
3. **Measure real net value.** Track accepted outcomes, false alarms, rework, human wait time, and human minutes spent supervising and administering Paperclip (separate from one-time setup). Divide *total* run spend (including retries) by accepted outcomes, and audit for missed defects.
4. **Apply an explicit keep/drop rule.** Keep Paperclip only if time and handoffs saved outweigh administration and extra token spend at equal quality—or if it supplies a required accountability/governance control. *Illustrative math:* saving 6 minutes across 10 accepted tasks/week frees 60 minutes; if maintaining the board costs 40 minutes/week, net gain is 20 minutes/week before model/hosting costs, taking 6 weeks to pay back a 2-hour setup. Substitute your own measurements.

### Mandatory Day-1 Hardening Checklist for Self-Hosted Teams

- **Network & auth:** Deploy in `authenticated` mode behind a private network (Tailscale, VPN, or private ALB)—never directly on the public internet. Set `PAPERCLIP_AUTH_DISABLE_SIGN_UP=true`, `PAPERCLIP_SECRETS_STRICT_MODE=true`, and `PAPERCLIP_TELEMETRY_DISABLED=1`.
- **RBAC & plugins:** Explicitly narrow member grants instead of relying on [the default 14-permission `operator` role](#seven-verified-self-hosted-gaps-and-security-caveats). Install only vetted plugins given same-origin frontend execution.
- **Secrets & isolation:** Back secrets with AWS Secrets Manager (or rigorously back up `master.key` alongside PostgreSQL for `local_encrypted`). Configure real sandbox/workspace isolation separately from the `low_trust_review` preset before exposing untrusted external PRs, and enforce narrow GitHub repo scopes + branch protection rulesets.
- **Release discipline & Cloud choice:** Pin stable releases, avoid building critical workflows on default-off experimental flags (`enableRecords`, `enableChatConnectors`, `enableMemoryConnectors`, `enableWorktreeRunExecution`), and consciously evaluate Paperclip Cloud if federated SSO (`paperclip-id`), managed multi-tenancy, or zero-ops sandbox/webhook relay infrastructure are non-negotiable.

---

## Evidence Limits and Sources

17 December 2026 · Assessment of [`paperclipai/paperclip`](https://github.com/paperclipai/paperclip) at commit `0361d37b` (10,058 commits; MIT license, Paperclip Labs, Inc.), cross-checked against release [`v2026.1214.0`](https://github.com/paperclipai/paperclip/tree/v2026.1214.0), public pull requests, security advisories, and practitioner accounts.

**Evidence limits:** This assessment audited source code, schemas, tests, internal engineering specs, and operator docs at `0361d37b` (December 17, 2026) and `v2026.1214.0` (December 14, 2026), alongside public PRs, CVE advisories, and practitioner write-ups. We did not deploy a live instance, execute the test suite, or run empirical productivity benchmarks; the pilot plan and ROI illustration are evaluation templates.

### Primary Codebase Sources

Audited in `paperclipai/paperclip` at `0361d37b`:

- **Positioning, architecture & roadmap:** `README.md`, `ROADMAP.md`, `docs/start/what-is-paperclip.md`, `docs/start/core-concepts.md`, `docs/start/architecture.md`, `doc/architecture/paperclip-runner.md`, `packages/shared/src/validators/instance.ts`, `docs/guides/board-operator/experimental-features.md`.
- **Tasks, routines, sessions & verification:** `packages/db/src/schema/issues.ts`, `packages/db/src/schema/routines.ts`, `packages/db/src/schema/agent_task_sessions.ts`, `server/src/services/issues.ts`, `server/src/services/issue-dependency-wakeups.ts`, `server/src/services/routines.ts`, `docs/guides/execution-policy.md`, `server/src/services/issue-execution-policy.ts`, `doc/architecture/native-status-arbitration.md`, `doc/TASK-WATCHDOG.md`, `doc/heartbeat-internals.md`.
- **Budgets, identity, connectors & privacy:** `docs/guides/board-operator/costs-and-budgets.md`, `server/src/services/budgets.ts`, `doc/execution-github-identity.md`, `doc/connections/GITHUB.md`, `docs/guides/board-operator/github-review-bots.md`, `doc/connections/AI-CONNECTIONS.md`, `doc/connections/README.md`, `doc/connections/SECURITY-THREAT-MODEL.md`, `doc/prompt-injection-prevention.md`, `docs/api/workload-identity.md`, `doc/ISSUE-PRIVACY.md`, `server/src/services/access.ts`.
- **Auth, RBAC, deployment, plugins & catalogs:** `server/src/auth/better-auth.ts`, `server/src/config.ts`, `server/src/services/company-member-roles.ts`, `docs/deploy/deployment-modes.md`, `docs/deploy/secrets.md`, `docs/deploy/aws-ecs.md`, `doc/plugins/PLUGIN_SPEC.md`, `doc/skills-and-teams-catalog.md`, `docs/guides/board-operator/importing-and-exporting.md`, `packages/plugins/sandbox-providers/`, `server/src/services/connectors/`.

### External and Public Sources

- **Dogfooding & PR history:** Paperclip PRs [`#22995`](https://github.com/paperclipai/paperclip/pull/22995) and [`#22996`](https://github.com/paperclipai/paperclip/pull/22996); maintainers' write-up ([How Paperclip Reviews Its Own PRs](https://paperclip.app/blog/how-paperclip-reviews-its-own-prs/)).
- **Security advisories:** **CVE-2026-41679** (CVSS 10.0 unauthenticated RCE in `@paperclipai/server` / `paperclipai` prior to `2026.416.0`; NIST NVD, Oasis Security, SentinelOne, GitHub advisories).
- **Practitioner accounts & alternatives:** [Eric Brookfield](https://ericbrookfield.com/2026/03/28/i-stopped-prompting-ai-and-started-managing-it/), [Adriana Villela](https://adrianavillela.com/post/the-great-autonomous-ai-experiment/), community discussions (`r/PaperclipAI`, `r/ClaudeCode`, Hacker News), and [GitHub Copilot coding agent & automations docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/kick-off-a-task).
