# Contributing to survival-kit 🧰

Welcome! **survival-kit** is a modular toolkit for portable, offline-friendly survival and utility workflows in the zenOS ecosystem. The repository is linked from [dev-master](https://github.com/k-dot-greyz/dev-master) as submodule `dex/09-repos/survival-kit`.

This document defines how to contribute while keeping the repo boundary-clean and architecture-agnostic. For a one-line overview, see [README.md](./README.md).

---

## 📦 Repository overview

**survival-kit** is in **early scaffold** (initial commit). The layout below reflects the **intended** structure as modules land; paths marked *(planned)* do not exist yet.

| Area | Technology / notes |
|------|-------------------|
| Core runtime *(planned)* | [Rust](https://www.rust-lang.org/) — hardened server-side logic, calculations, and automation |
| Web UI *(planned)* | [Astro](https://astro.build/) + [Vite](https://vitejs.dev/) + minimal [TypeScript](https://www.typescriptlang.org/) |
| Content model *(planned)* | JSON card modules with dynamically assigned variable content; web-standard, WCAG 2.2+ friendly |
| Integration | Open piping endpoints (typed events / REST) — no hard coupling to dev-master or other submodules |
| Platforms | Mobile and desktop targets (per dex registry metadata) |

### Layout

| Path | Purpose |
|------|---------|
| `README.md` | Project overview |
| `CONTRIBUTING.md` | This file — contributor workflow and architecture standards |
| `crates/` *(planned)* | Rust workspace members (core logic, CLI, adapters) |
| `web/` *(planned)* | Astro/Vite frontend (cards, hydration, export) |
| `schemas/` *(planned)* | JSON Schema / card manifest definitions validated at boundaries |
| `fixtures/` *(planned)* | Sample card payloads and golden test vectors |

> **Monorepo pointer:** After merging here, bump the submodule pointer in dev-master using [`dex/04-scripts/bump-submodule.sh`](https://github.com/k-dot-greyz/dev-master/blob/main/dex/04-scripts/bump-submodule.sh) (documented in dev-master `dex/03-docs/guides/SUBMODULE_BUMP.md`).

---

## 🌌 1. The Prime Directive: Pure Code in Submodules, Guides in Superproject

This repository is a **standalone git submodule**. Internal monorepo orchestration must never be committed here.

### ⚠️ The Boundary Violation Rule

**NEVER commit internal documentation, fork-specific guides, or monorepo-specific configurations into this repository.**

* **Why?** survival-kit may be consumed outside dev-master. Polluting it with zenOS session notes, fork runbooks, or superproject SOPs causes PR rejections and leaks internal workflow details.
* **The Standard**: Keep this repo limited to **product code, schemas, tests, fixtures, and product-facing docs** (`README.md`, `CONTRIBUTING.md`, and future project docs that describe *this* toolkit only).
* **Move to superproject**: Private guides, fork setup, agent session notes, and dev-master orchestration docs belong under `dev-master/dex/03-docs/guides/` (see [SUBMODULE_CONTRIBUTING_WORKFLOW.md](https://github.com/k-dot-greyz/dev-master/blob/main/dex/03-docs/guides/SUBMODULE_CONTRIBUTING_WORKFLOW.md)).

**Allowed here:** engine/UI code, JSON card schemas, test fixtures, and root-level product documentation.

**Not allowed here:** `SUBMODULE_MANAGEMENT.md`, `AGENT_RAM` exports, dev-master dex paths as runtime defaults, or any doc whose primary audience is monorepo maintainers.

---

## 🔄 2. The Fork-and-PR Workflow

### Step 1: Configure Remotes

Ensure your clone has the canonical upstream and your fork (if applicable):

```bash
git remote -v

# If upstream is missing, add it
git remote add upstream https://github.com/k-dot-greyz/survival-kit.git
```

> If `origin` already points at `k-dot-greyz/survival-kit`, push your branch to `origin` and open the PR directly; add a personal fork remote only when contributing from a non-canonical clone.

### Step 2: Create a Clean Feature Branch

Branch off the latest upstream default branch (`main`):

```bash
git fetch upstream
git checkout -b feat/your-feature-name upstream/main
# examples: docs/add-contributing-workflow, feat/cards-export-api
```

Use conventional prefixes: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`, `test/`.

### Step 3: Implement Pure Code Changes

* No `.env`, credentials, or local logs in commits.
* No monorepo-only markdown or dev-master path hardcoding in domain logic.
* Validate all external payloads at the system edge (see Section 3).
* Prefer configuration via env vars, CLI flags, or injected config — not magic strings.

### Step 4: Run Pre-Commit Audit Checks

Complete the checklist in Section 5 before staging.

### Step 5: Commit and Push

```bash
git commit -m "feat(cards): add JSON export endpoint with schema validation"
git push -u origin HEAD
```

Use [Conventional Commits](https://www.conventionalcommits.org/): `type(scope): message`.

### Step 6: Open a Pull Request

```bash
gh pr create --repo k-dot-greyz/survival-kit --base main \
  --title "feat(cards): short summary" \
  --body "$(cat <<'EOF'
## Summary
- …

## Test plan
- [ ] …
EOF
)"
```

---

## 🏛️ 3. GlitchWorks Agnostic Architecture Protocol

All development in survival-kit must adhere to the **GlitchWorks Agnostic Architecture Protocol** (see dev-master `/architecture-base` and [AGENTS.md](https://github.com/k-dot-greyz/dev-master/blob/main/AGENTS.md)).

### 3.1. Zero Hardcoding (Dynamic State Configuration)

* **Rule**: No magic strings, static network ports, or fixed directory paths in domain logic.
* **Application**: Card templates, API endpoints, storage paths, and feature flags load from environment variables, config files, or dependency injection at startup — never from dev-master paths baked into Rust/TS sources.

### 3.2. Polymorphism by Default (Interface-Driven Contracts)

* **Rule**: Depend on abstractions, not concretions.
* **Application**: Core logic talks to storage, telemetry, and external services through traits/interfaces (`ILogger`, storage adapters, card renderers). Swap SQLite for file-backed or remote storage without touching UI or card orchestration code.

### 3.3. Open Piping (Strict Inter-Process Communication)

* **Rule**: Communicate via strictly typed, isolated message events — not shared mutable globals.
* **Application**: Use typed JSON payloads, SSE, or custom DOM/`postMessage` events (e.g. `survival-kit:card-updated`) for UI ↔ core sync. Stream updates should send **changed fields only** (MIDI-style delta sync), with full schema negotiated at handshake.

### 3.4. Boundary Validation (The "Hostile Edge")

* **Rule**: Never trust incoming payloads.
* **Application**: Validate card imports, API bodies, and config files with JSON Schema or equivalent at the edge before domain processing. Malformed input returns typed errors — no panics, no partial state corruption.

### 3.5. State Hydration & Dehydration

* **Rule**: Systems must export and restore truth from snapshots.
* **Application**: Implement `exportState()` / `loadState(payload)` (or equivalent) for kit configuration, active cards, and session context. Serialized state must be standard JSON (or MessagePack) for offline carry and agent handoff.

### 3.6. Graceful Degradation (Predictable Failure)

* **Rule**: Fail safely and transparently when dependencies break.
* **Application**: Use `Result`-style error handling in Rust; catch and surface failures in TS. Missing network, storage, or optional modules should degrade to read-only/offline modes with clear user feedback — not host crashes.

### 3.7. Agnostic Telemetry & Observability

* **Rule**: Domain logic emits telemetry without knowing the sink.
* **Application**: Inject a logger/telemetry provider. Core modules log structured events; the host decides stdout, file, or remote webhook — zero feature-module changes when swapping providers.

---

## 🧪 4. Local Development & Verification

### Scaffold phase (current)

Until `Cargo.toml` / `package.json` land, verify boundary hygiene and git cleanliness:

```bash
# From repository root
git status
git diff --check          # trailing whitespace / conflict markers

# Optional: validate markdown links if markdown-link-check is installed
# npx markdown-link-check CONTRIBUTING.md README.md
```

### When the Rust workspace lands

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

### When the Astro/Vite frontend lands

```bash
cd web
npm install
npm run lint
npm run build
# npm test   # when a test script is added
```

Run the commands documented in `README.md` once they exist; update this section in the same PR that introduces each toolchain.

---

## 📋 5. Pre-Commit Submodule Audit Checklist

Before committing:

1. **Misplaced files**
   * Run `git status`.
   * Any `.md`/`.yaml` describing **dev-master** workflows, agent sessions, or fork-only setup?
   * *Action:* Move to `dev-master/dex/03-docs/guides/` and unstage here.

2. **Diff scope**
   * Run `git diff --name-status upstream/main` (or `origin/main` if upstream is unset).
   * Unrelated files? *Action:* `git restore <file>`.

3. **Diff noise**
   * Run `git diff`. Formatting-only churn, debug prints, or commented-out code?
   * *Action:* Clean before commit.

4. **Architecture spot-check**
   * New config values env-driven?
   * External I/O behind interfaces?
   * Payloads validated at the edge?

---

## 🛠️ 6. Cleaning Up History After a Boundary Leak

If internal docs were committed and pushed:

```bash
git reset --soft upstream/main
# Move misplaced docs to dev-master; discard junk with git restore <file>
git commit -m "feat(module): clean implementation"
git push origin your-feature-branch --force
```

Only force-push branches you own; coordinate if others are based on the leaked commits.

---

🧰 *Keep the kit portable, the pipes typed, and the monorepo docs out of the submodule.*
