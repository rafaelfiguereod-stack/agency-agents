# AGENT-STATUS.md
**Produced by**: ORCHESTRATOR agent  
**Date**: 2026-05-03  
**Repo**: agency-agents (fork of msitarzewski/agency-agents)  
**Analysis mode**: Read-only — no code edits performed

---

## 1. SYSTEM OVERVIEW

### What This Repo Is

**The Agency** is a curated library of 185+ Markdown-based AI agent personality definitions, organized across 14 specialist divisions. It is not a running application — it is a **prompt library + orchestration doctrine** designed to be installed into agentic coding tools (Claude Code, GitHub Copilot, Cursor, Gemini CLI, Windsurf, Aider, OpenCode, OpenClaw, Qwen Code, Kimi Code).

Each agent file is a `.md` document with YAML frontmatter (`name`, `description`, `color`) and structured sections: Identity, Core Mission, Critical Rules, Technical Deliverables, Workflow Process, and Success Metrics.

### Core Components

| Component | Location | Purpose |
|-----------|----------|---------|
| Agent Definitions | `engineering/`, `design/`, `marketing/`, `sales/`, `product/`, `project-management/`, `testing/`, `support/`, `spatial-computing/`, `specialized/`, `finance/`, `game-development/`, `academic/`, `paid-media/` | The agent library itself |
| NEXUS Strategy | `strategy/` | Multi-agent orchestration doctrine (7-phase pipeline) |
| Install Scripts | `scripts/install.sh`, `scripts/convert.sh` | Copy agents to local tool config dirs |
| Lint Script | `scripts/lint-agents.sh` | Validates frontmatter and recommended sections |
| Integration Stubs | `integrations/` | Per-tool output directories (currently empty except mcp-memory example) |
| MCP Memory Guide | `integrations/mcp-memory/` | Pattern for adding session memory to any agent |
| Examples | `examples/` | Multi-agent workflow walkthroughs |
| Strategy Playbooks | `strategy/playbooks/` | Phase-by-phase activation sequences (Phases 0-6) |
| Strategy Runbooks | `strategy/runbooks/` | Pre-built configs for 4 named scenarios |

### Agent Division Summary

| Division | Agent Count | Key Purpose |
|----------|-------------|------------|
| Engineering | 29 | Full-stack development, DevOps, security, data |
| Marketing | 30 | Social media, SEO, content, China market, e-commerce |
| Specialized | 41 | Orchestration, identity, sales pipelines, compliance, domain-specific |
| Game Development | 20 | Unity, Unreal, Godot, Blender, Roblox |
| Design | 8 | UI/UX, brand, visual storytelling |
| Testing | 8 | QA, performance, accessibility, reality-checking |
| Sales | 8 | Outbound, deal strategy, pre-sales |
| Paid Media | 7 | PPC, programmatic, tracking |
| Project Management | 6 | Studio orchestration, Jira, sprint management |
| Support | 6 | Analytics, finance, infrastructure, legal |
| Spatial Computing | 6 | XR/AR/VR, visionOS, WebXR |
| Product | 5 | Sprint prioritization, trend research, feedback |
| Finance | 5 | Bookkeeping, FP&A, investment, tax |
| Academic | 5 | Anthropology, geography, history, narrative, psychology |

**Total: ~184 agents across 14 divisions**

---

## 2. ACTIVE INTEGRATIONS AND DEPENDENCIES

### Tool Integration Status

| Tool | Integration Dir | Converted Files Present | Status |
|------|----------------|------------------------|--------|
| Claude Code | `integrations/claude-code/` | README only | NOT GENERATED — requires `./scripts/install.sh --tool claude-code` |
| GitHub Copilot | `integrations/github-copilot/` | README only | NOT GENERATED |
| Antigravity | `integrations/antigravity/` | README only | NOT GENERATED — requires `./scripts/convert.sh --tool antigravity` first |
| Gemini CLI | `integrations/gemini-cli/` | README only | NOT GENERATED |
| OpenCode | `integrations/opencode/` | README only | NOT GENERATED |
| Cursor | `integrations/cursor/` | README only | NOT GENERATED |
| Aider | `integrations/aider/` | README only | NOT GENERATED |
| Windsurf | `integrations/windsurf/` | README only | NOT GENERATED |
| OpenClaw | `integrations/openclaw/` | README only | NOT GENERATED |
| Qwen Code | `integrations/qwen/` | README only | NOT GENERATED |
| Kimi Code | `integrations/kimi/` | README only | NOT GENERATED |
| MCP Memory | `integrations/mcp-memory/` | Example `.md` present | PARTIAL — example only, no MCP server configured |

**Critical finding**: All integration output directories contain only READMEs. `convert.sh` has never been run in this local clone. No agents have been installed to any tool.

### External Dependencies

The agent system itself has zero runtime dependencies — it is pure Markdown + bash scripts. However, specific agents reference external systems that must be configured externally:

| Agent | External Dependency | Status |
|-------|-------------------|--------|
| Sales Data Extraction Agent | PostgreSQL database, Excel file directory watcher | Unvalidated — no DB schema or connection config present in repo |
| Data Consolidation Agent | PostgreSQL (same DB as above) | Unvalidated |
| Report Distribution Agent | SMTP/email service, PostgreSQL audit log, STGCRM branding | Unvalidated — references "STGCRM" brand not defined in repo |
| MCP Memory integration | External MCP server with `remember`, `recall`, `rollback`, `search` tools | Unvalidated — no server wired in this clone |
| Accounts Payable Agent | Crypto/fiat payment APIs | Unvalidated |
| Feishu Integration Developer | Feishu/Lark Open Platform credentials | Unvalidated |

### NEXUS Orchestration Dependencies

The NEXUS pipeline (via `strategy/`) expects these artifacts to exist at runtime — none are pre-created in the repo:

- `project-specs/<project>-setup.md` — project specification input file
- `project-tasks/<project>-tasklist.md` — Senior PM output (Phase 1)
- Architecture docs and CSS foundation — ArchitectUX output (Phase 2)

These are **runtime artifacts** generated during a live orchestrated session, not static repo files. This is by design, not a defect.

---

## 3. PER-AGENT TASK ASSIGNMENTS

### The Three Named Agents from `.agent-task.md`

The `.agent-task.md` file references three agents by name: **get-shit-done**, **Vane**, and **codeburn**. These names do **not** correspond to any agent files present in this repository. They are custom agent identities intended to be defined or mapped by the user operating this repo. Based on the routing logic in `.agent-task.md`, the closest matching canonical agents from The Agency library are:

#### get-shit-done (Runtime Error Handler)
**Mapped role**: Fixes runtime errors, broken flows, and implementation failures.  
**Canonical equivalents in this repo**:
- `specialized/agents-orchestrator.md` — Pipeline controller, retry logic, error recovery
- `testing/testing-reality-checker.md` — Evidence-based quality gate, defaults to NEEDS WORK
- `engineering/engineering-incident-response-commander.md` — Production incident management
- `engineering/engineering-rapid-prototyper.md` — Fast fixes, MVP-speed iteration

**Assigned tasks** (based on orchestrator routing rules):
1. Receive escalations for any agent or integration that produces a runtime error
2. Attempt remediation up to 3 retries before escalating to ORCHESTRATOR
3. Log all error attempts and outcomes to `.agent-output.log`
4. Coordinate with codeburn when the error is integration-level vs. code-level

#### Vane (Security Risk Handler)
**Mapped role**: Flags and resolves security risks.  
**Canonical equivalents in this repo**:
- `engineering/engineering-security-engineer.md` — Threat modeling, secure code review
- `engineering/engineering-threat-detection-engineer.md` — SIEM rules, ATT&CK mapping
- `specialized/agentic-identity-trust.md` — Agent identity, authentication, trust verification
- `specialized/blockchain-security-auditor.md` — Smart contract audit
- `specialized/compliance-auditor.md` — SOC2, ISO 27001, HIPAA

**Assigned tasks**:
1. Review all agent files for prompt injection risks before merge (see SECURITY.md)
2. Flag any agent referencing API keys, credentials, or sensitive tokens
3. Audit shell scripts (`install.sh`, `convert.sh`, `lint-agents.sh`) before execution
4. Review externally-integrated agents (Accounts Payable, Sales Pipeline) for credential exposure
5. Escalate to ORCHESTRATOR if a security issue cannot be resolved inline

#### codeburn (Integration Failure Handler)
**Mapped role**: Diagnoses and fixes integration failures between agents and external systems.  
**Canonical equivalents in this repo**:
- `engineering/engineering-backend-architect.md` — API design, system integration
- `engineering/engineering-devops-automator.md` — CI/CD, pipeline integration
- `engineering/engineering-feishu-integration-developer.md` — External platform integration
- `specialized/specialized-mcp-builder.md` — MCP server tooling
- `testing/testing-api-tester.md` — API validation

**Assigned tasks**:
1. Diagnose integration failures between the Sales Pipeline agents (Extraction → Consolidation → Distribution)
2. Validate MCP memory integration when an MCP server is configured
3. Verify convert.sh and install.sh complete successfully across all 11 tool targets
4. Confirm STGCRM branding and email config referenced by Report Distribution Agent is resolvable
5. Test PostgreSQL schema compatibility for Sales Data Extraction and Consolidation agents

---

## 4. BLOCKERS AND RISKS

### Critical Blockers (Prevents Any Agent From Being Used)

| # | Blocker | Severity | Affected Scope | Recommended Routing |
|---|---------|----------|---------------|---------------------|
| B1 | **Integration output not generated** — `convert.sh` has never been run. All `integrations/` subdirs (except mcp-memory) contain READMEs only. No agents are installed anywhere. | CRITICAL | All 11 tool integrations | codeburn: run `./scripts/convert.sh` then `./scripts/install.sh` |
| B2 | **Auth not logged in** — `.agent-output.log` shows `Not logged in · Please run /login`. If this is a Claude Code session, no agent can execute without authentication. | CRITICAL | Runtime execution | get-shit-done: resolve auth before any agent is spawned |

### High-Priority Risks (May Break at Runtime)

| # | Risk | Severity | Affected Agents | Recommended Routing |
|---|------|----------|----------------|---------------------|
| R1 | **Sales pipeline has no database** — Sales Data Extraction, Data Consolidation, and Report Distribution agents all reference PostgreSQL but no schema, migration file, or connection config exists in the repo. | HIGH | Sales Pipeline (3 agents) | codeburn: create or link PostgreSQL schema and connection config |
| R2 | **STGCRM brand undefined** — Report Distribution Agent hardcodes "STGCRM branding" in email templates but no brand definition or template exists in the repo. | HIGH | Report Distribution Agent | codeburn: define brand templates or remove hardcoded reference |
| R3 | **MCP memory server not wired** — The MCP memory integration guide assumes an external MCP server exposing `remember`, `recall`, `rollback`, `search`. No server is configured for this clone. Any agent using the memory pattern will silently skip memory calls. | MEDIUM | Any agent using workflow-with-memory.md pattern | codeburn: configure MCP memory server in Claude Code settings |
| R4 | **No project-specs directory** — NEXUS orchestration requires `project-specs/<project>-setup.md` as its trigger input. Directory does not exist. | MEDIUM | NEXUS-Full / NEXUS-Sprint modes | get-shit-done: create `project-specs/` and a starter spec before invoking orchestrator |
| R5 | **Shell scripts untested on Windows** — The repo is cloned to a Windows path. `install.sh` and `convert.sh` are bash scripts that use `nproc` (Linux) and `sysctl` (macOS) for core count detection. Running under Git Bash/WSL may work but is not officially supported for all paths. | MEDIUM | scripts/install.sh, scripts/convert.sh | codeburn: test under WSL or Git Bash; verify path handling for Windows home dir (`~`) |
| R6 | **Prompt injection surface** — 184 agent files accepting arbitrary user project context. Malicious project specs could attempt to override agent instructions. | LOW (current state) / HIGH (in production) | All agents | Vane: review Critical Rules sections of all agents for injection hardening |
| R7 | **Accounts Payable Agent — autonomous payment execution** — This agent is designed to execute payments across crypto, fiat, and stablecoins autonomously. No guardrails, approval flow, or human-in-the-loop checkpoint is visible in the agent definition. | HIGH | specialized/accounts-payable-agent.md | Vane: add mandatory human approval gate before any payment execution |

### Low-Priority Observations

| # | Observation | Notes |
|---|------------|-------|
| O1 | `engineering/engineering-minimal-change-engineer.md` exists in the directory but is NOT listed in README.md agent roster. May be a newer addition not yet documented. | Low |
| O2 | `specialized/specialized-chief-of-staff.md` exists in directory but is NOT in README.md roster. | Low |
| O3 | Strategy directory (`strategy/`) contains a full NEXUS doctrine but is not cross-linked from README.md navigation. New users may miss it. | Low |
| O4 | Agent count mismatch: README says "144 Specialized Agents" in one place and "147 agents" in Acknowledgments. Actual count is 184+. README stats are outdated. | Low |

---

## 5. CROSS-AGENT DEPENDENCIES

### NEXUS Pipeline Dependencies (Sequential)

```
Phase 0: Trend Researcher → Feedback Synthesizer → UX Researcher → Analytics Reporter
              ↓
Phase 1: Studio Producer → Senior Project Manager → Sprint Prioritizer → UX Architect
              ↓                    ↓
         Brand Guardian     Backend Architect → Finance Tracker
              ↓
Phase 2: DevOps Automator → Frontend Developer → Backend Architect → UX Architect
              ↓
Phase 3: [Developer Agent ↔ Evidence Collector] (per-task loop, max 3 retries)
              ↓
Phase 4: Reality Checker → Performance Benchmarker → API Tester → Legal Compliance Checker
              ↓
Phase 5: Growth Hacker → Content Creator → [All Marketing Agents] → DevOps Automator
              ↓
Phase 6: Analytics Reporter + Infrastructure Maintainer + Support Responder (ongoing)
```

### Sales Pipeline Dependencies (Sequential, External DB Required)

```
Sales Data Extraction Agent (watches Excel dir → PostgreSQL)
              ↓
Data Consolidation Agent (reads PostgreSQL → generates dashboard views)
              ↓
Report Distribution Agent (reads views → emails territory reps)
```
All three share a PostgreSQL database. Failure in extraction blocks consolidation and distribution.

### Orchestrator → All Agents

`specialized/agents-orchestrator.md` is the meta-agent that spawns all other agents. It maintains pipeline state and drives the Dev↔QA retry loop. It is the single point of coordination failure — if the orchestrator loses context, the pipeline stalls.

### Memory Integration Pattern (Optional Cross-Session)

Any agent + `integrations/mcp-memory/` pattern → MCP Server → Any receiving agent.  
This is optional. When not configured, agents operate statelessly (each session starts cold).

---

## 6. GUARDRAILS

The following rules govern all agents working in this repository. No exceptions.

### 6.1 No Overlapping Edits

- **One agent edits one file at a time.** No two agents may modify the same agent `.md` file simultaneously.
- **Division ownership**: Each division owns its own directory. Cross-division edits require ORCHESTRATOR approval.
  - Security concerns in any file → Vane reviews before merge
  - Runtime errors in any file → get-shit-done remediates before re-activating
  - Integration failures → codeburn diagnoses before marking resolved
- **Strategy files are read-only** at runtime. `strategy/nexus-strategy.md`, `strategy/QUICKSTART.md`, and `strategy/EXECUTIVE-BRIEF.md` may not be modified by agents during pipeline execution.
- **Agent task file is read-only**: `.agent-task.md` is the briefing document. No agent may edit it.

### 6.2 No Key Exposure

- **Zero credentials in agent files.** No API keys, tokens, database connection strings, passwords, or OAuth secrets may appear in any `.md` file, including comments.
- **No secrets in shell scripts.** `install.sh`, `convert.sh`, `lint-agents.sh` must not hardcode credentials. All sensitive values must come from environment variables.
- **MCP server config** (when added to Claude Code settings) must not be committed to this repo.
- **Vane is the security authority.** Any agent encountering a potential credential is required to stop work and route to Vane immediately.
- SECURITY.md is the canonical security policy. All contributors and agents operate under it.

### 6.3 No Deletions Without Approval

- **No agent file may be deleted** without explicit ORCHESTRATOR sign-off and a documented reason.
- **No integration output directory may be cleared** without codeburn confirming the regeneration path.
- **No strategy or runbook file may be removed** without confirming no active pipeline references it.
- Deprecation preferred over deletion: move retired agents to a `deprecated/` subdirectory rather than removing them.

### 6.4 Validate Before Merge

- ORCHESTRATOR validates all agent outputs before any merge or installation step.
- Quality gate: `scripts/lint-agents.sh` must pass with zero errors on all modified agent files before they are considered complete.
- Evidence required: testing agents (Reality Checker, Evidence Collector) must produce explicit PASS with screenshots or test output — not assertions.

### 6.5 Routing Protocol

| Issue Type | Route To | Escalate If Unresolved |
|-----------|----------|----------------------|
| Runtime errors, broken execution | get-shit-done | ORCHESTRATOR after 3 retries |
| Security risks, credential exposure, prompt injection | Vane | ORCHESTRATOR immediately if HIGH severity |
| Integration failures, external system connection issues | codeburn | ORCHESTRATOR after diagnosis |
| Quality gate failures | Reality Checker | get-shit-done for remediation |
| Cross-division conflicts | ORCHESTRATOR | N/A — ORCHESTRATOR is the authority |

---

## 7. RECOMMENDED IMMEDIATE ACTIONS

Priority order for the operating team:

1. **Resolve auth** — `.agent-output.log` shows `Not logged in`. Run `/login` before any agent can execute. (get-shit-done)
2. **Run conversion** — Execute `./scripts/convert.sh` to generate all integration output files. Then `./scripts/install.sh` to deploy agents to the desired tool. (codeburn)
3. **Create project-specs directory** — Add `project-specs/` with at least one `<project>-setup.md` if intending to use NEXUS orchestration. (get-shit-done)
4. **Audit Accounts Payable Agent** — Add a mandatory human approval checkpoint before any payment action is taken. Do not deploy this agent without that gate. (Vane)
5. **Define Sales Pipeline DB schema** — Either provide a PostgreSQL schema/migration file or mark the Sales Data Extraction → Consolidation → Distribution pipeline as blocked until infrastructure is ready. (codeburn)
6. **Test scripts on Windows** — Validate `install.sh` and `convert.sh` under Git Bash or WSL given the Windows environment. (codeburn)

---

*ORCHESTRATOR analysis complete. No code was modified. All findings are read-only observations.*
