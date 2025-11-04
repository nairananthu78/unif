# Four-MCP System — Deep Technical Plan

> **Goal in one line:** Build **four** MCP servers — **GPT MCP**, **Claude MCP**, **Codex MCP**, **Claude‑Code MCP** — that can work independently by default, optionally enable **Guarded Mode** (git branch/worktree/snapshot), and (when allowed) open **VS Code diff** on the local machine; all actions are consistently **logged to Notion**.

---

## 0) Scope & Non-Goals

**In scope**
- Four MCPs only: `mcp-gpt`, `mcp-claude`, `mcp-codex`, `mcp-claude-code`.
- **Everything optional by design**, controlled via **config flags** (global, per‑MCP, per‑task overrides):
  - `git_guard` (branch/worktree/snapshot/rollback) — **off by default**
  - `diff_viewer` (launch VS Code `--diff` locally) — **off by default**
  - Notion logging — **off by default**
  - Cross-tool calling (Codex ↔ Claude-Code) with hop budget — **off by default** unless enabled
- A tiny **Relay** (WS+JWT+mTLS) is **optional**; only required if a web client (e.g., GPT in browser) must reach local MCPs.

**Out of scope**
- UI beyond VS Code diff. (We will not build a custom diff UI.)
- Hosting for third-party CLIs (you provide Codex/Claude-Code CLIs & credentials).
- Multi-user tenancy (single operator profile assumed).

---

## 1) System Overview

### 1.1 Actors
- **GPT MCP** — runs locally (or on your dev box), exposes MCP over stdio and optional outbound WebSocket to Relay for GPT web client. **Independent endpoint** (you can talk to it directly).
- **Claude MCP** — runs locally, exposes MCP over stdio for Claude Desktop. **Independent endpoint**.
- **Codex MCP** — wraps the **Codex CLI**. **Independent endpoint**: you can invoke it directly, it can read/write files (within allowlists) in Direct Mode; in Guarded Mode it honors git/snapshot/diff policies without needing other MCPs.
- **Claude‑Code MCP** — wraps **Claude Code CLI**. **Independent endpoint**, same guarantees as Codex MCP.
- **Relay** — lightweight WS router (public endpoint). Optional plumbing for web clients. (Not an MCP.)

### 1.2 Work Modes
- **Direct Mode (default):** MCP writes go straight to disk (within allowed paths). No git, no snapshots, no VS Code diff.
- **Guarded Mode (opt‑in):** On first write per task, MCP follows git guard policy: create branch/worktree → create snapshot → stage patch → (optionally) open VS Code diff → apply/rollback depending on confirmation.
  - **Diff Mode = VS Code**: Only opens on machines where the MCP process runs. GPT web **cannot** show diffs itself; it can *request* a diff and the local MCP opens VS Code.

### 1.3 High-Level Diagram (conceptual)
```
GPT (web) ──WS/JWT──▶ RELAY ──mTLS/WS──▶ GPT MCP (local) ─┬── file system (allowed paths)
                                                         │
Claude Desktop ──stdio──▶ Claude MCP (local) ────────────┤
                                                         ├── Codex MCP (bridge to codex CLI)
                                                         └── Claude‑Code MCP (bridge to claude-code CLI)
```
- Each MCP logs → **Notion** via a shared client library.
- **VS Code Diff** can be launched only by **local** MCPs (GPT MCP / Claude MCP) when `diff_viewer.enabled=true`.

---

## 2) Configuration & Feature Flags

> **Everything is optional**. All features default to **off** and can be enabled globally, per-MCP, or per-task/session at runtime.


Configuration is layered: **defaults** → **per‑MCP** → **per‑task overrides**.

### 2.1 Global schema (YAML)
```yaml
# config.yml
operator:
  name: "YOUR_NAME"
  machine_id: "devbox-01"

security:
  path_allowlist:
    read: ["/home/you/projects/**"]
    write: ["/home/you/projects/**"]
  redactions:
    - pattern: "**/*.pem"
    - pattern: "**/.env"

notion:
  enabled: false
  api_key: "${NOTION_API_KEY}"
  parent_page_id: "${NOTION_PARENT_PAGE_ID}"
  log_level: minimal # minimal | verbose

relay:
  url: "wss://relay.example.com/mcp"
  jwt_issuer: "relay"
  audience: "mcp-clients"
  ca_cert: "/etc/mcp/ca.crt"

mcp_defaults:
  mode: direct            # direct | guarded
  apply_policy:
    require_confirm: false
  git_guard:
    enabled: false
    branching:
      mode: none          # none | single_branch_per_task | worktree_per_task
      when: on_first_write  # on_first_write | manual_only
      name_template: "task/{task_id}-{date}" # placeholders allowed
    snapshot:
      policy: manual_only   # on_first_write | before_each_apply | manual_only
      label_template: "pre-{task_id}-{counter}"
    diff_viewer:
      enabled: false
      program: "code"
      args_template: ["--diff", "{left}", "{right}"]
  cross_tool:
    enabled: true
    hop_budget: 1

mcp_overrides:
  mcp-claude:
    mode: direct
    git_guard:
      enabled: false
      diff_viewer:
        enabled: true  # Claude Desktop can pop VS Code
  mcp-gpt:
    mode: direct
    git_guard:
      enabled: false
      diff_viewer:
        enabled: false # headless by default; can be turned on locally
  mcp-codex:
    mode: direct
  mcp-claude-code:
    mode: direct
```

### 2.2 Per-task override (control block)
```json
{
  "task_id": "T-248",
  "control": {
    "mode": "guarded",
    "git_guard": {
      "enabled": true,
      "branching": { "mode": "single_branch_per_task", "when": "on_first_write" },
      "snapshot": { "policy": "on_first_write" },
      "diff_viewer": { "enabled": true }
    },
    "apply_policy": { "require_confirm": true }
  }
}
```

---

## 3) API Contracts (MCP Tools)

All four MCPs expose a **common base** plus their **role‑specific** tools. All inputs accept an optional `task_id` and `control` block as above.

### 3.0 Settings API (runtime toggles)
To make options first‑class and sticky when enabled:
```json
{
  "settings.get": { "scope?": "global|mcp|session|task", "target?": "string" },
  "settings.update": { "scope": "global|mcp|session|task", "target": "string", "patch": "object" },
  "settings.reset": { "scope": "global|mcp|session|task", "target": "string" }
}
```
- **Scopes**
  - `global`: repo‑wide defaults
  - `mcp`: defaults for a specific MCP service
  - `session`: persists for the life of a live connection (sticky per conversation)
  - `task`: persists until `log.end` for the task id
- When Guarded Mode is enabled at any higher scope, **lower scopes inherit it unless explicitly disabled**.

### 3.1 Common base tools (all MCPs)
```json
{
  "fs.read": { "path": "string", "at_ref?": "string" },
  "fs.write": { "path": "string", "mode": "patch|replace", "content": "string", "apply_immediately?": "boolean" },
  "fs.search": { "query": "string", "type": "glob|regex" },

  "change.propose": { "path": "string", "patch": "string" },
  "change.apply": { "task_id": "string", "patch_id": "string" },
  "change.discard": { "task_id": "string", "patch_id": "string" },
  "change.open_diff": { "patch_id": "string", "viewer?": "code|custom" },

  "git.branch_create": { "name": "string" },
  "git.snapshot": { "label": "string" },
  "git.rollback": { "to": "string" },

  "log.start": { "task_id": "string", "agent": "string", "project": "string" },
  "log.end": { "task_id": "string", "status": "ok|error|partial", "summary": "string", "artifacts": "array" }
}
```

> **Notes**
> - When `git_guard.enabled=false`, `change.apply` writes directly (no git).
> - When `git_guard.enabled=true`, first apply triggers branch/worktree & snapshot according to policy (sticky across the chosen scope).
> - `change.open_diff` does nothing on remote/web contexts; local MCPs launch `code --diff` using temp files **only if enabled**.

### 3.2 Role-specific tools

**GPT MCP** / **Claude MCP**
```json
{
  "bridge.run_codex": { "cmd": "string", "args": "array", "stdin?": "string" },
  "bridge.run_claude_code": { "cmd": "string", "args": "array", "stdin?": "string" }
}
```

**Codex MCP**
```json
{
  "codex.run": { "cmd": "string", "args": "array", "stdin?": "string" },
  "codex.fix_diagnostics": { "files": "array" },
  "codex.refactor": { "goal": "string", "constraints?": "array" }
}
```

**Claude‑Code MCP**
```json
{
  "claudecode.run": { "cmd": "string", "args": "array", "stdin?": "string" },
  "claudecode.fix_diagnostics": { "files": "array" },
  "claudecode.refactor": { "goal": "string", "constraints?": "array" }
}
```

---

## 4) Message Flows (Canonical)

### 4.1 Claude Desktop edits with local VS Code diff
1. Client → `mcp-claude.change.propose` (patch)
2. MCP saves patch, returns `patch_id` + summary
3. Client → `change.open_diff` (opens VS Code because diff_viewer.enabled=true)
4. Client/You → `change.apply` (apply to disk)
5. MCP → Notion `log.end` with diff summary and file list

### 4.2 GPT (web) proposes change, no VS Code popup
1. GPT → Relay → `mcp-gpt.change.propose`
2. `mcp-gpt` returns unified diff text + `patch_id`
3. GPT → `change.apply` (if policy requires confirm, it gates here)
4. Optional: if you enable diff viewer *locally*, step 3 may first call `open_diff`

### 4.3 Codex lints in Direct Mode
1. Client → `mcp-codex.codex.fix_diagnostics`
2. MCP writes file edits directly (Direct Mode)
3. MCP logs to Notion (files touched)

### 4.4 Claude‑Code refactor with Guarded Mode and snapshots
1. Client → `mcp-claude-code.change.propose` + control overrides to enable guard
2. MCP creates branch/worktree on first write, snapshots (per policy)
3. Optional `open_diff` (if local MCP executing; else return patch path)
4. `change.apply` applies patch on task branch
5. Log to Notion with branch name, snapshot label

---

## 5) Security Model
- **Path allowlists** for read/write; size caps per `fs.read` and `fs.search` result.
- **Redactions** for sensitive file patterns.
- **JWT** (web client → Relay, if used) + **mTLS** (Relay → local MCPs) with pinned certs. Relay itself is **optional**.
- **Capability flags** (per MCP) for `exec`, cross-tool calls, and networked subcommands.
- **Cross-tool hop budget** to prevent infinite loops.
- **Optional logging**: when Notion is disabled, logs stay local (stdout/JSON) or to your chosen sink.

- **Path allowlists** for read/write; size caps per `fs.read` and `fs.search` result.
- **Redactions** for sensitive file patterns.
- **JWT** (web client → Relay) + **mTLS** (Relay → local MCPs) with pinned certs.
- **Capability flags** (per MCP) for `exec`, cross-tool calls, and networked subcommands.
- **Cross-tool hop budget** to prevent infinite loops.

---

## 6) Notion Logging (Shared Library)

### 6.1 Events
- `run_start(task_id, agent, project, caps)`
- `run_end(task_id, status, summary, artifacts)`
- `file_change(task_id, path, op, bytes, diff_hash?)`
- `git_guard(task_id, action, details)`

### 6.2 Storage
- One parent page per project
- Child pages per task with:
  - Properties: status, agent, branch, snapshot labels, timestamps
  - Content blocks: summaries, diffs (truncated), artifact links (patch paths)

### 6.3 Log Levels
- **minimal:** start/end + file list
- **verbose:** include diff summaries, git actions, timings

---

## 7) Dev & Repo Layout

```
repo/
  packages/
    notion-client/            # shared Notion logging lib
    config/                   # schema + loader + validation
    transport/relay-client/   # JWT + WS client
    transport/stdio/          # stdio server wrapper
    diff-tools/               # create temp files, launch VS Code, compute unified diff
  services/
    mcp-gpt/
    mcp-claude/
    mcp-codex/
    mcp-claude-code/
    relay/                    # WS router (public)
  scripts/
  docs/
```

---

## 8) Coding Standards & Indentation

**Languages**: TypeScript for servers & libs; Bash for scripts.

**Indentation**
- **TypeScript/JSON/YAML**: **2 spaces** per indent (no tabs).
- **Bash**: 2 spaces for continuations; align backslashes; avoid tabs.

**Line length**: 100 chars soft wrap.

**Naming**
- Files: `kebab-case.ts`; Classes: `PascalCase`; functions/vars: `camelCase`.
- Env vars: `SCREAMING_SNAKE_CASE`.

**Imports**: absolute from `@pkg/*` or `@svc/*` aliases.

**Error handling**: never swallow; return rich `error.code`, `hint`, `actionable`.

**Commits** (Conventional Commits)
```
feat(mcp-gpt): add change.open_diff
fix(diff-tools): normalize CRLF during patch create
chore(ci): add lint step
```

**PR policy**
- Small, reviewable, CI green, tests present. Link to Notion task id.

---

## 9) Dev Environment Setup

1. **Prereqs**: Node 20+, Git, VS Code, Codex CLI, Claude Code CLI.
2. `git clone` repo; `pnpm i` (or npm/yarn).
3. Create `.env` per service; run `pnpm -w run dev:all` (nodemon/ts-node).
4. Launch Relay: `pnpm --filter relay dev` (serves on 443 via local certs or 8443 dev).
5. Configure Claude Desktop to connect to `mcp-claude` via stdio.
6. Configure GPT (web connector) to talk to Relay (JWT audience, issuer).

---

## 10) Build & Run

**Monorepo commands**
```
pnpm -w run fmt      # prettier + eslint --fix
pnpm -w run typecheck
pnpm -w run test
pnpm -w run build
pnpm -w run dev:all  # concurrently: relay + all mcp servers
```

**Service env (example)**
```bash
# common
NOTION_API_KEY=...
NOTION_PARENT_PAGE_ID=...
RELAY_URL=wss://relay.example.com/mcp
JWT_ISSUER=relay
JWT_AUDIENCE=mcp-clients
CA_CERT=/etc/mcp/ca.crt

# mcp-claude
DIFF_VIEWER_ENABLED=true

# mcp-gpt
DIFF_VIEWER_ENABLED=false

# mcp-codex
CODEX_BIN=/usr/local/bin/codex

# mcp-claude-code
CLAUDE_CODE_BIN=/usr/local/bin/claude-code
```

---

## 11) Testing Strategy

**Unit**
- diff-tools: patch create/apply idempotency
- config loader: layering + overrides
- Notion client: event formatting

**Integration**
- Guarded Mode happy path: propose → open_diff (stub) → apply → snapshot → log
- Direct Mode: fs.write writes immediately, logs minimal
- Codex/Claude-Code: run → file changes → (guard on/off)

**End-to-End**
- From GPT web through Relay to `mcp-gpt` applying a patch
- From Claude Desktop to `mcp-claude` with VS Code diff popup

**Fixtures**
- Test repo with non-ASCII paths, CRLF files, large files skipped

---

## 12) Observability
- Structured logs (pino): `task_id`, `agent`, `mcp`, `tool`, `elapsed_ms`, `status`.
- Optional: push to Loki; dashboards for tool error rates, apply latency.
- Redaction filter for paths & secrets.

---

## 13) Failure Modes & Recovery
- Relay down → GPT web can’t reach local MCP → clear error with retry jitter.
- VS Code not installed → `open_diff` returns `viewer_unavailable`; continue.
- Git not installed (guarded mode) → guard disabled automatically; warn & fall back to Direct Mode.
- Codex/Claude‑Code crash → return stderr + code; suggest re-run.

---

## 14) Rollout Plan (Phases & Steps)

### Phase 0 — Foundations (Day 0)
- Bootstrap monorepo, Prettier/Eslint, tsconfig base, CI skeleton.
- Implement shared config + Notion lib stubs.

### Phase 1 — Relay (Half‑day)
- WS endpoint `/mcp/:service` with JWT auth.
- mTLS to local services; routing table: `service -> WS backend`.

### Phase 2 — MCP Skeletons (1 day)
- Four services exposing base tools: `fs.read`, `fs.write`, `fs.search`, `log.start/end`.
- Stdio server for `mcp-claude`; WS client for `mcp-gpt`.

### Phase 3 — Diff Tools (Half‑day)
- Create unified diff generator, temp file manager, `code --diff` launcher.
- `change.propose` + `change.open_diff` + `change.apply` without git.

### Phase 4 — Guarded Mode (1 day)
- Implement git branching/worktree, snapshot, rollback.
- Policy triggers: `on_first_write`, `before_each_apply`, `manual_only`.
- When guard off → Direct Mode unchanged.

### Phase 5 — Codex & Claude‑Code Bridges (1 day)
- Wrap CLIs with `run/fix_diagnostics/refactor`; stream stdout/stderr.
- Respect guard settings: write directly or go through guard path.

### Phase 6 — Notion Logging (Half‑day)
- Minimal → verbose levels; per-task pages; artifacts (patch paths, branches).

### Phase 7 — Cross‑Tool Calls & Hop Budget (Half‑day)
- `X-Tool-Hop` header; reject when budget exhausted.

### Phase 8 — Hardening & QA (1 day)
- Path allowlists, redactions, size caps.
- E2E tests: GPT via Relay, Claude via stdio, Codex/Claude‑Code edits.

### Phase 9 — Documentation (Half‑day)
- Operator guide + example configs.

---

## 15) Acceptance Criteria
- All four MCPs run **independently** in Direct Mode and can read/write without any other MCP.
- Guarded Mode, when enabled at any scope (global/MCP/session/task), is **sticky** for that scope and enforced for the remainder of the scope.
- VS Code diff opens **only** on local MCPs when enabled; GPT web never tries to render it.
- Notion logging can be fully disabled; when enabled, all MCPs emit consistent events.
- Cross-tool calls work with hop budget = 1 and are logged (or skipped if logging disabled).

---

## 16) Appendix — Implementation Snippets

**Launch VS Code diff**
```ts
// diff-tools/launch.ts
export async function openVsCodeDiff(leftPath: string, rightPath: string) {
  const { spawn } = await import('node:child_process');
  const p = spawn('code', ['--diff', leftPath, rightPath], { stdio: 'ignore', detached: true });
  p.unref();
}
```

**Propose → Apply (Direct Mode)**
```ts
// services/*/handlers/change.ts
export async function proposeChange(path: string, patch: string) {
  const patchId = await savePatchTemp(patch);
  const summary = summarizePatch(patch);
  return { patchId, summary };
}

export async function applyChangeDirect(path: string, patchId: string) {
  const patch = await loadPatchTemp(patchId);
  await applyUnifiedPatch(path, patch); // no git
  return { ok: true };
}
```

**Guarded apply (first write triggers branch/snapshot)**
```ts
export async function applyChangeGuarded(task: TaskCtx, targetPath: string, patchId: string) {
  if (!task.guardInitialized) {
    await ensureBranchOrWorktree(task);
    if (task.snapshotPolicy === 'on_first_write') await createSnapshot(task);
    task.guardInitialized = true;
  }
  const patch = await loadPatchTemp(patchId);
  await applyPatchOnBranch(task, targetPath, patch);
  if (task.snapshotPolicy === 'before_each_apply') await createSnapshot(task);
}
```

**Notion logging example**
```ts
await notion.runStart({ taskId, agent: 'mcp-claude', project: 'myrepo' });
// ... work ...
await notion.runEnd({ taskId, status: 'ok', summary, artifacts: [{ type: 'patch', path: '/tmp/..' }] });
```

## 17) Optionality & Independence (Contract)
- **Independence**: Each MCP is directly addressable (stdio and/or WS). Codex MCP and Claude‑Code MCP do **not** require GPT/Claude MCP to run.
- **Options**: Every feature (Relay, Notion, Guarded Mode, Diff Viewer, Cross‑tool) is **opt‑in**.
- **Stickiness**: When Guarded Mode is enabled at `global`, `mcp`, `session`, or `task` scope, it **sticks** until that scope ends or is explicitly disabled by `settings.update`.
- **Determinism**: If Guarded Mode is on, all writes follow branch/worktree/snapshot policy exactly; if off, writes are direct.

## 18) Runtime Settings Examples
```json
// Enable Guarded Mode for the current session of Codex MCP, with VS Code diffs
{
  "tool": "settings.update",
  "args": {
    "scope": "session",
    "target": "mcp-codex",
    "patch": {
      "mode": "guarded",
      "git_guard": {
        "enabled": true,
        "branching": { "mode": "single_branch_per_task", "when": "on_first_write" },
        "snapshot": { "policy": "on_first_write" },
        "diff_viewer": { "enabled": true }
      }
    }
  }
}

// Turn off Notion globally
{
  "tool": "settings.update",
  "args": { "scope": "global", "target": "notion", "patch": { "enabled": false } }
}
```

## 19) Transport Options (Optional)
- **Stdio**: default for local desktop integrations (Claude Desktop).
- **WebSocket via Relay**: only when a remote/web client needs to reach a local MCP.
- **Direct WS**: you can run Codex/Claude‑Code MCP with a public WS endpoint if you prefer; Relay not required.

