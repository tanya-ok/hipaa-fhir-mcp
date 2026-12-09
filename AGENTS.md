# AGENTS.md

Guidance for AI coding agents (Claude Code, Cursor, Copilot, Aider, etc.) working on this repository. Humans should also read this; it is the shortest path to a coherent change.

## Local maintainer instructions

- At the start of every task, check whether `AGENTS.local.md` exists in the repository root.
- If it exists, read it and follow it together with this file. It is git-ignored: never commit it and never quote it in tracked files, commit messages, issues or pull requests.
- It may add restrictions. It must not relax or contradict this file. If the two conflict, follow this file and report the conflict to the maintainer.

## What this repo is

`hipaa-fhir-mcp` is a portfolio / open-source prototype of a HIPAA-oriented MCP server that exposes FHIR R4 tools to AI agents over stdio.

It is a **prototype**, not a production system. The "HIPAA scope statement" table in `README.md` is the source of truth for what is in and out of scope. Read it before proposing changes that touch security, transport, or data flow.

## Stack

| | |
|---|---|
| Language | TypeScript (strict), ESM, Node.js 26+ |
| MCP | `@modelcontextprotocol/sdk` over stdio |
| HTTP | `axios` (TLS 1.2+ enforced) |
| Validation | `zod` |
| Test | `vitest` |
| Build | `tsc` to `dist/` |

Package manager: `pnpm` (lockfile `pnpm-lock.yaml` committed). The version is pinned in `package.json` via the `packageManager` field; Corepack picks it up; since Node 25 it is not bundled, so install it with `npm install -g corepack`. Do not migrate to npm or yarn without an explicit ask.

## Commands

```fish
pnpm install
pnpm dev            # tsx src/server.ts
pnpm typecheck      # tsc --noEmit
pnpm test           # vitest run
pnpm build          # tsc -> dist/
pnpm start          # node dist/server.js (after build)
```

To exercise the server interactively:

```fish
pnpm dlx @modelcontextprotocol/inspector pnpm exec tsx src/server.ts
```

## Layout

| Path | Purpose |
|---|---|
| `src/server.ts` | MCP server entry point (stdio) |
| `src/http-server.ts`, `src/http.ts` | Streamable HTTP entry point and transport (tokens, demo mode, rate limit) |
| `src/mcp.ts` | Transport-independent MCP server factory and tool registration |
| `src/stdio.ts` | Stdio transport that audits pre-handler rejections |
| `src/config.ts` | zod-validated env, fails fast on missing values |
| `src/audit/logger.ts` | Structured audit log, keyed HMAC-SHA-256 patient id hashing |
| `src/fhir/client.ts` | HTTP FHIR client (axios), swappable for HealthLake |
| `src/fhir/schemas.ts` | Bounded response schemas and the shared patient id schema |
| `src/fhir/types.ts` | Minimal FHIR R4 types used by the tools |
| `src/tools/*.ts` | The fifteen exposed MCP tools and their zod input schemas |
| `src/security/patient-policy.ts` | Deny-by-default patient and tool grants, checked before any FHIR request |
| `src/security/smart-backend.ts` | SMART Backend Services client authentication (implemented) |
| `src/security/oauth.ts` | SMART-on-FHIR OAuth 2.1 + PKCE stub |
| `src/security/spiffe.ts` | SPIFFE Workload API stub |
| `src/security/kms.ts` | KMS envelope encryption stub |
| `tests/*.test.ts` | Unit tests against stub FHIR clients and a local HTTP fixture |
| `docs/hipaa-compliance-mapping.md` | Control-by-control HIPAA mapping |

## Hard rules

These rules are non-negotiable. Do not relax them, even temporarily, even in tests.

1. **No PHI in logs.** `patient_id` is only ever written as a keyed HMAC-SHA-256 digest (`AUDIT_HMAC_KEY`). No name, DOB, address, or free-text clinical content goes to stdout, the audit log, or any other sink. If you add a log line that includes a patient identifier or response body, you are introducing a HIPAA §164.312(b) violation.
2. **Never disable TLS verification.** No `NODE_TLS_REJECT_UNAUTHORIZED=0`, no axios `httpsAgent: { rejectUnauthorized: false }`. Fix the certificate, not the check.
3. **Every tool invocation emits exactly one audit record**, including failures. The audit logger is the boundary; do not bypass it for "small" tools.
4. **Synthetic data only.** The default `FHIR_BASE_URL` is the public SMART sandbox at `https://r4.smarthealthit.org`. Do not commit fixtures, tests, or examples that point at real PHI.
5. **Production posture is documented as gaps, not faked.** `oauth.ts`, `spiffe.ts`, and `kms.ts` are deliberate stubs. Do not replace them with mock-success implementations that look real - someone reading this as a HIPAA reference would be misled. If you implement one for real, update the gap row in `docs/hipaa-compliance-mapping.md` in the same PR.
6. **No new dependencies without justification.** Each new dependency is a supply-chain surface. Prefer the standard library or an existing dependency.

## Validation with zod

`zod` is the only input-validation library in this repo. Use it at every boundary where untrusted or external data enters the program. Specifically:

- **Tool inputs** from MCP callers: each tool in `src/tools/*.ts` exports its `Input` schema (e.g. `GetPatientInput`); `server.ts` passes `Schema.shape` to `registerTool` so the SDK validates before calling the handler. Do not bypass this.
- **Environment variables**: `src/config.ts` parses `process.env` through a zod schema and fails fast on startup. Add new env vars there, never read `process.env` directly from feature code.
- **FHIR responses**: parse responses from `HttpFhirClient` against the FHIR types in `src/fhir/types.ts` before handing them to a tool. The sandbox is helpful but not always conformant; treat its responses as untrusted.

Conventions:

- Put schemas next to the code that uses them, not in a global `schemas/` directory.
- Name them `<Thing>Input`, `<Thing>Schema`, or `<Thing>Output`. Export the inferred type with `type Foo = z.infer<typeof FooSchema>`.
- Use `.parse()` for the fail-fast path. Use `.safeParse()` only when you need to map a validation failure to a structured response (e.g. an MCP error result). Do not use `.passthrough()` or `.catchall()` to silence schema gaps - tighten the schema.
- Never paste a FHIR response into a string-templated log line. If you need to surface a field, parse it first and log only the parsed fields you allow.

## Adding a new tool

Follow [`docs/agents/adding-a-tool.md`](docs/agents/adding-a-tool.md). It lists every file a read-only tool touches, in order, and the commands that define done. `get_goals` is the reference implementation.

Agent branches (`agent/*`) are checked by `scripts/risk-tier.mjs --agent` in CI: forbidden paths or lost test assertions fail the PR.

## Conventions

- All committed artifacts (code, comments, commit messages, PR descriptions, docs) are in **English**.
- Never use em dashes (U+2014) or en dashes (U+2013). Use a hyphen, comma, period, or new bullet.
- Commits: `type(scope): Subject` where `type` is one of `feat fix docs ci chore refactor test security perf` (`security`, never `sec`). Subject capitalized, no trailing period, ~50-72 chars.
- Branches: `feat/...`, `fix/...`, `docs/...`, `chore/...`. Never push directly to `main` - PR only.
- Default to no comments. Add a comment only when the *why* is non-obvious (a hidden constraint, a workaround, a security invariant).
- Do not add features beyond the task. Do not "improve" surrounding code in a bug-fix PR.

## Model routing

- Bulk mechanical work (reading many files, classification, summaries, first drafts) goes to a local model when one is available. Design decisions and the final review stay with the strongest available model and a human reviewer.
- Optional local helpers, not required for contributors: `ask-local` (one local model call over files or stdin), `quorum` (several local models answer one design question, a chair summarizes), `pair` (an independent second reader for a brief). They are personal scripts of the maintainer and are not part of this repository. Without them, do the work directly.
- Local model output is a draft: spot-check it against the source and never present it as verified.

## Definition of done

A change is done when all of the following hold:

- `pnpm typecheck` passes.
- `pnpm test` passes.
- `pnpm build` produces `dist/` cleanly.
- Any new tool registers itself, validates input with zod, and emits an audit record on every invocation including failure.
- The HIPAA scope table in `README.md` and the control table in `docs/hipaa-compliance-mapping.md` remain accurate.
- The change is in a feature branch with a passing CI run, and the PR description states the HIPAA impact (or "none, internal refactor").
