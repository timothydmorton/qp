# Milestones (Steel Thread) — Research Coach Agent System MVP

This list is **informed by the Steel Thread philosophy**: build a thin, end-to-end path that proves the architecture and de-risks the hardest integrations early, then widen coverage iteratively.  The "steel thread" philosophy is described here: https://www.rubick.com/steel-threads/.

## Recommendation: start with this `qp` framework (not a fresh implementation)

**Recommendation**: **Build on the existing `qp` repo**, and evolve it into the Research Coach MVP.

### Why this repo is a good starting point

- **Working chat product “spine” already exists**: React UI, model selection, streaming completions, tool execution plumbing, and chat persistence via the Cloudflare Worker.
- **Tool framework is already a first-class concept** (`src/assistants/*`, `src/tools/getTools.ts`, `src/qpcommon/tools/*`). Your MVP needs “targeted GitHub file retrieval” and “summarization” tools—this architecture fits.
- **Back-end has the right shape for MVP**: a Worker with rate limiting, size validation, and a persistence layer (D1 + R2). Extending the Worker with GitHub OAuth endpoints and project/user tables is a straightforward next step.

### What’s missing (and will be built as steel threads)

- **User authentication/identity** (GitHub OAuth) and (eventually) **role-based authorization** (system manager/admin/PI/student).
- **Hybrid GitHub integration**:
  - **User-scoped access** (OAuth user token) for reading *student-accessible repos*.
  - **App/admin-scoped access** (GitHub App installation token) for reading *admin-controlled repos* (PI materials + system prompt / guidance repo).
- App-side linkage of “student ↔ project ↔ repo(s)” with safe allowlists (repo + path + size).
- **Session management** features: session summaries stored, session limits (frequency/duration), and organization-level usage visibility.
- **Prompt/tool lifecycle management**: prompts stored and versioned in an admin GitHub repo (source of truth), with safe caching + rollback by Git history (no in-app editing required for MVP).
- **Operational auditability**: logs of repo/file access and troubleshooting signals.

### When a fresh implementation would be better

Only choose a fresh build if you want to **change the overall platform shape** (e.g., not chat-first, not tool-driven, not Worker-based), or if you want a strongly opinionated full-stack framework (e.g., Next.js/Remix) for server-rendered UI and auth patterns. For the MVP described in `plans/mvp_description.md`, the existing `qp` foundation is a net accelerator.

## Steel-thread milestones

Each milestone below is designed to end with a **demoable “thread”** that exercises the system end-to-end. The goal is to always have something that runs, even if it’s narrow.

### Milestone 0 — “Walking skeleton” for the MVP (1 assistant, 1 environment)

- **Goal**: A minimal “research-coach” app mode exists alongside existing assistants, with a single hardcoded system prompt and a basic UI route.
- **Dependencies**: None.
- **Thread demo**: Open the web app → pick “research-coach” → send a message → get a streamed response → chat persists and reloads.
- **Exit criteria**:
  - `research-coach` appears as an app selection (or subdomain) and can chat end-to-end.
  - Chats persist via Worker and reload correctly.

### Milestone 1 — GitHub OAuth login (identity steel thread)

- **Goal**: Users can sign in with GitHub; the backend can identify the user for subsequent requests and can make GitHub API calls **as that user** (for user-scoped repo reads).
- **Dependencies**: Milestone 0.
- **Thread demo**: Click “Sign in with GitHub” → complete OAuth → return to app logged-in → backend returns “whoami” and can call a simple GitHub endpoint as the user.
- **Exit criteria**:
  - OAuth flow implemented (PKCE recommended).
  - Session mechanism exists (cookie session or signed token) and is validated by Worker endpoints.
  - Basic user record stored (GitHub user id, login, display name, avatar).
  - OAuth access token storage/handling is in place for MVP (short-lived where possible; clear revocation story).

### Milestone 2 — GitHub App install + “admin repo” content retrieval (PI materials + prompt source-of-truth thread)

- **Goal**: The system can retrieve files from a designated **admin-controlled GitHub repo** (and/or PI materials repo) using a **GitHub App installation token**. This repo is the **source of truth for the research-coach prompts and guidance**.
- **Dependencies**: Milestone 0.
- **Thread demo**: Admin installs the GitHub App on the org / selected repos → app confirms installation → research-coach loads its system prompt from the admin repo → chat response reflects the loaded prompt.
- **Exit criteria**:
  - GitHub App is created/configured with least-privilege permissions needed for prompt/policy reads (e.g., repo contents read).
  - Install/authorization status is persisted server-side (single-org MVP).
  - A short “system manager runbook” exists for configuring OAuth + GitHub App (redirect URLs, permissions/scopes, secrets, key rotation/revocation).
  - “Prompt loader” exists: system prompt (and optionally tool availability config) is fetched from the admin repo.
  - Prompts are cached server-side with a simple refresh strategy (e.g., TTL + manual refresh endpoint), and prompt provenance is recorded (repo + path + ref/commit).
  - Clear user-facing diagnostics exist for “app not installed / repo not granted / permission missing”.

### Milestone 3 — Project + repo linking model + onboarding (configuration thread)

- **Goal**: Define and persist the linkage: (single) org → projects → linked repos (PI materials + student repo URLs) → which users are assigned to which project.
- **Dependencies**: Milestone 1 and Milestone 2.
- **Thread demo**: Admin creates a project record and links:
  - PI materials repo URL (admin-scoped read via GitHub App)
  - Student repo URL (user-scoped read via OAuth token)
  - Allowed paths (optional at first)
  Student logs in → selects assigned project → “connection checks” validate that required repos/paths are accessible.
- **Exit criteria**:
  - Minimal CRUD for projects/repo links exists (repo by GitHub URL is sufficient for MVP).
  - Minimal assignment exists (manual role/project assignment is acceptable for MVP).
  - A student can select an assigned project.
  - The server can answer: “Which repos/paths may this user access for this project?” split by access mode (admin-scoped vs user-scoped).
  - Onboarding feedback is clear: success, missing install, missing repo permission, or missing path.

### Milestone 4 — Targeted GitHub file retrieval tool (core capability steel thread)

- **Goal**: Implement a tool that retrieves *specific files/paths* from approved repos, with safe defaults, respecting access boundaries:
  - PI/admin repos are read via GitHub App installation token.
  - Student repos are read via the **user’s OAuth token** and therefore must be **user-accessible**.
- **Dependencies**: Milestone 3.
- **Thread demo**: In chat, the assistant requests:
  - `pi_repo:/policies/interaction.md` (admin-scoped)
  - `student_repo:/README.md`
  and the tool returns file contents (with size limits).
- **Exit criteria**:
  - GitHub API access works for the linked repos via the appropriate token type (admin vs user).
  - The tool enforces allowlist rules (repo + path + size), with conservative defaults.
  - Failure modes are explicit and actionable in the UI (e.g., “You don’t have access to this repo on GitHub”, “App not installed”, “Path not allowed”, “File too large”).
  - Logging records “who accessed what” at the file level (user, project, repo, path, timestamp, success/failure).

### Milestone 5 — Coaching behavior + “not a coding assistant” enforcement (behavior steel thread)

- **Goal**: Research Coach behavior is implemented and driven by the **prompt/guidance loaded from the admin repo**, with guardrails: leading questions, progress checks, no code generation.
- **Dependencies**: Milestone 4.
- **Thread demo**: Student asks for direct code; assistant refuses and pivots to coaching; assistant can reference PI policies in its guidance.
- **Exit criteria**:
  - System prompt is loaded from the admin repo in production flow (not hardcoded).
  - The agent reliably avoids code generation (policy + regression tests/examples).
  - The coach can incorporate PI materials (policy/background) when responding (via targeted retrieval).

### Milestone 6 — Session summaries stored and continuously updated (session thread)

- **Goal**: Each session generates and updates a summary stored server-side.
- **Dependencies**: Milestone 5.
- **Thread demo**: Have a 10–15 message chat → open “Session Summary” panel → see summary update after each assistant response → reload page and summary persists.
- **Exit criteria**:
  - Summary generation implemented (could be an LLM call or heuristic first).
  - Summary stored in DB and tied to session/chat id + project + user.
  - Basic “session list” view shows recent sessions and summaries for PI/admin.
  - Each new session starts with the prior summary (or a concise carry-forward) included in the coach context.

### Milestone 7 — Usage controls: session length/frequency + org-level budgets (limits thread)

- **Goal**: Encourage independent work with **pedagogical usage limits** (lightweight at first; enforcement can be partial).
- **Dependencies**: Milestone 6.
- **Thread demo**: Student exceeds message/time budget → assistant explains limits and gives “next steps” → UI shows next-available time.
- **Exit criteria**:
  - Backend can apply basic per-user/per-project limits (messages/time window), with clear UX.
  - Limits can be configured without a UI (e.g., a config file in the admin repo, or server-side env/config for MVP).
  - Minimal usage visibility exists for admin/system manager (even if just aggregate counts + basic logs for MVP).

### Milestone 8 — Operational troubleshooting + auditability (ops thread)

- **Goal**: Make the system easy to operate and debug: permission issues, missing installs, and file access auditing are visible and actionable.
- **Dependencies**: Milestone 4.
- **Thread demo**: Student can’t access student repo → UI shows exact reason (user lacks access) → admin can verify app install for PI/prompt repo → audit log shows attempted and successful accesses.
- **Exit criteria**:
  - Audit log exists for tool-based file retrieval (who/what/when/success).
  - A “connection/health” check page or panel exists for admins (install status, prompt fetch status, last errors).
  - Prompt provenance and rollback story are clear (Git history in admin repo; cached with recorded ref/commit).

### Milestone 9 — PI + admin workflows (end-user product thread)

- **Goal**: Implement the minimum flows described in the MVP doc.
- **Dependencies**: Milestone 6.
- **Thread demo**:
  - Manual role assignment to create a PI and student is sufficient for MVP.
  - Student selects PI + project; begins coached session with correct repo access.
- **Exit criteria**:
  - PI/admin can view recent sessions and summaries for assigned students/projects.
  - Revoking a project assignment or removing a repo link is enforced for subsequent tool calls.
  - (Optional, post-MVP) approval flows implemented with clear UI states.

### Milestone 10 — Hardening and release readiness (confidence thread)

- **Goal**: Improve reliability, security posture, and test coverage for core flows.
- **Dependencies**: Milestone 9.
- **Thread demo**: Automated test suite runs and covers:
  - auth + project membership checks
  - repo/path allowlist enforcement
  - session summary persistence
  - limit enforcement
- **Exit criteria**:
  - Integration tests for the “main steel thread” pass.
  - Security checks: token storage, least privilege, audit logs, and clear user-facing disclosures (summaries stored, limits, non-coding coach).

## Suggested “first steel thread” to build immediately

If you want a single guiding thread to start tomorrow, do this:

- **Thread**: GitHub login (user token) + GitHub App install (admin token) → choose a project → assistant reads *one PI policy file* (admin-scoped) + *one student README file* (user-scoped) via targeted retrieval → provides coaching (no code) → saves an updated session summary.
- **Why**: It forces early integration of the hardest/riskiest parts (hybrid GitHub access + allowlists + behavior + summary storage) while staying narrow and demoable.


