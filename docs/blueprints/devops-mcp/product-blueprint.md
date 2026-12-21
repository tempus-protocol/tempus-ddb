# B2A Gate for DevOps Agents over MCP — Product Blueprint

*Based on the B2A (Bot-to-Agent / Bot-to-Action) toll gate pattern from [tempus-ddb](https://github.com/tempus-protocol/tempus-ddb), adapted for custom and standard Model Context Protocol (MCP) servers controlling GitHub PRs, repository changes, and Slack/Discord alerts.*

---

## Tagline
**Ensure opening a Pull Request or dispatching a production alert always requires an unforgeable cryptographic permit, never an ambient tool with direct API access.**

---

## The Problem
Modern autonomous agent runtimes—including **OpenClaw**, **Hermes Agent (Nous Research)**, **Cursor**, **Claude Desktop**, **Windsurf**, **OpenHands**, and **Aider**—interact with external environments through the Model Context Protocol (MCP) or custom function calling.

Today, teams commonly expose MCP tools that directly open GitHub Pull Requests, merge code, or post alerts to Slack. If those MCP tools hold `GITHUB_TOKEN` (a personal access token), or `SLACK_BOT_TOKEN` in the same memory space or process handling the agent:
1. **Prompt Injection & Indirect Poisoning:** An agent reading an untrusted GitHub issue, pull request diff, or dependency manifest containing malicious hidden instructions can be tricked into exfiltrating data, opening backdoored PRs, or pinging unauthorized webhooks.
2. **Hallucination & Infinite Loops:** A malfunctioning loop in an autonomous agent (e.g. OpenClaw or OpenHands running overnight) can spam dozens of duplicate PRs or flood internal Slack channels.
3. **Ambient Authority:** The agent holds *ambient privilege*. Any tool call it generates is executed immediately by the MCP server without cryptographic verification of intent or policy compliance.

---

## The Solution: The B2A Toll Gate
Introduce a cryptographic toll gate between the agent runtime and destructive/state-changing external tools:

```text
┌──────────────┐         Signed Intent         ┌──────────────┐
│  AI Agent    │ ────────────────────────────► │  Tempus Gate │
│ (OpenClaw /  │                               │ (Policy &    │
│  Hermes /    │ ◄──────────────────────────── │  Permits)    │
│  Cursor)     │      Single-Use Permit        └──────────────┘
└──────┬───────┘                                       ▲
       │                                               │
       │ Consume Permit                                │ Signed
       ▼                                               │ Receipt
┌──────────────┐      External Side Effect     ┌───────┴──────┐
│ MCP Executor │ ────────────────────────────► │ GitHub/Slack │
│ (Isolated    │   (Create PR / Send Alert)    │ (External    │
│  Token)      │                               │  Service)    │
└──────────────┘                               └──────────────┘
```

1. **Intent Signing:** The agent signs its exact intended action (`github.create_pull_request`, target repo `acme/infrastructure`, branch, title, diff hash) using its local Ed25519 workload key.
2. **Policy Evaluation & Single-Use Permit:** The Gate validates the intent against a deterministic, signed policy bundle (permitted repos, allowed branches, TTL and input limits, approved executors). If valid, it mints an expiring, single-use signed permit.
3. **Isolated MCP Execution:** An isolated executor process validates and atomically consumes the permit, then executes the real write. Use [Tempus Guard for GitHub](https://github.com/tempus-protocol/tempus-github-app) (`tempus-github-app`) for a GitHub App executor with short-lived installation tokens and the "Verified by Tempus" check; the in-tree `tempus-github-executor` reference uses a scoped `GITHUB_TOKEN` you provide.
4. **Tamper-Evident Receipts:** The Executor signs the outcome and the Gate signs an immutable execution receipt, stored in an append-only event stream verified offline.

---

## Target Audience
* **Platform & DevOps Engineering Teams:** Equipping developer agents (Cursor, Windsurf, Aider, OpenHands) with write access to repositories while guaranteeing branch protection and PR boundaries.
* **Autonomous Operations Teams:** Running autonomous runtimes like **OpenClaw** or **Hermes Agent** on infrastructure tasks, requiring cryptographic proof that every commit or alert conformed to policy.
* **Security & Compliance Officers (CISOs):** Requiring mathematical audit trails that prove who requested an action, what policy authorized it, and what external artifact was created.

---

## Why Tempus B2A Gate vs Traditional MCP Inline Checks?

| Dimension | Inline MCP Tool Checks / MCP Proxies | Tempus B2A Gate Architecture |
|---|---|---|
| **Trust Domain** | The same process inspects input, checks rules, and executes. | **Decoupled:** The Gate authorizes; a distinct isolated process executes. |
| **Credential Storage** | `GITHUB_TOKEN` lives in memory accessible to the tool host. | **Strictly Isolated:** Tokens live only in the executor process; never visible to the agent or chat prompt. |
| **Replay & Loop Resistance** | Repeated tool calls within quota limits succeed repeatedly. | **Cryptographic Single-Consumption:** Once consumed, a second outcome for the same permit is rejected (single-instance executor). |
| **Tamper Evidence** | Server log lines (easily forged, truncated, or lost). | **Signed Receipt:** The Executor signs the outcome and the Gate signs the receipt; verifiable offline with the gate's pinned public key (`verify-receipt` / `verify-bundle`), without trusting server logs; it detects altered or forged receipts, not omitted ones. |
| **Prompt Injection Defense** | System prompts ("Do not touch repo X") can be bypassed by jailbreaks. | **Mathematical Constraint:** The Gate rejects any intent outside signed policy, regardless of model conviction. |

---

## Supported Ecosystems & Runtime Integrations

### 1. OpenClaw
OpenClaw agents run autonomous tool-execution loops. By configuring OpenClaw to call the Tempus autonomous MCP server (`tempus_list_agents`, `tempus_list_policies`, `tempus_request_action_signed`, `tempus_commit_outcome_signed`), OpenClaw can request permits without holding repository secrets. The agent signs intents locally; the MCP process never receives a private-key path.

### 2. Hermes Agent (Nous Research)
Hermes 2 and Hermes 3 function-calling models execute structured JSON schemas. Hermes generates the signed intent envelope; the isolated executor handles the downstream GitHub/Slack interaction.

### 3. Cursor, Windsurf & Claude Desktop
Using the standardized `mcpServers` configuration (`cookbooks/mcp_cursor_claude_quickstart.md`), developer agents operate in autonomous mode with zero credential exposure in developer terminals.

### 4. OpenHands & Aider
Software engineering agents generating pull requests can route their output through `tempus-github-executor`, preventing unauthorized push actions on sensitive repositories.

---

## Build vs. Use Tempus DDB Out-of-the-Box

Tempus DDB already ships the core protocol and a reference executor; the other adapters
live in `contrib/executors/` (unpublished, deprecated in 0.8.0, removed in 0.9.0):
* **Packaged Reference Executor:**
  * `tempus-github-executor`: GitHub writes (issues, pull requests) with a scoped token held only in the executor environment. The HTTP, GitHub and Slack transports refuse HTTP redirects (a 3xx is not followed and `Authorization` is not forwarded; the error names only the status code and target host). Use [Tempus Guard for GitHub](https://github.com/tempus-protocol/tempus-github-app) (`tempus-github-app`) for GitHub App installation tokens, permit-bound pushes and the "Verified by Tempus" check.
* **Repository Contrib Executors:**
  * `tempus-http-executor`: HTTPS POST/PUT and webhooks, with an SSRF guard and an allowlist required for auth headers.
  * `tempus-slack-executor`: scoped Slack message and alert dispatch.
  * `tempus-payment-executor`: pluggable payment reference with a mock transport; connect your own provider.
* **Autonomous MCP Server:** Exposed via `tempus mcp start` in autonomous mode. The default tools accept locally signed payloads; admin and destructive tools stay behind `TEMPUS_ADMIN_TOOLS=1` / `TEMPUS_DESTRUCTIVE_TOOLS=1`.
* **Quickstart Verification:** Run the README walkthrough or `python examples/full_agent_flow.py` to test end-to-end local permit issuance in seconds.
