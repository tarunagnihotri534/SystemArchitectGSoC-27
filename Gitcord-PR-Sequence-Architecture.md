# Proposal: `/pr-sequence` — Read-Only PR Merge Order Advisor

**Target repo:** `AOSSIE-Org/Gitcord-GithubDiscordBot`  
**Status:** Proposal for maintainer review (no code changed yet)

---

## 1. Problem

In repositories with many open pull requests, maintainers often merge several PRs in one session. Picking the wrong order causes unnecessary rebase conflicts, failed merges, or broken dependencies when PR B builds on PR A. Today, Gitcord's `/pr-status` shows individual PR health, but maintainers still have to open each PR on GitHub to figure out **which PR to merge first**.

## 2. Solution

Add a **read-only** slash command:

```text
/pr-sequence repo:<repo_name>
```

- Suggests a merge order for **one repository** at a time.
- **Strictly read-only:** It never merges PRs, posts comments, adds labels, or changes any state on GitHub.

---

## 3. Example Output *(Sample Data)*

> **Note:** The output below is **sample data** to illustrate the format.

```text
Suggested merge order for Gitcord-GithubDiscordBot (sample data):

Ready to merge (suggested order):
1. #311 — fix(bot): offload service.create_claim in /link to worker thread
   Reason: 2 approvals, CI passing, 0 conflicts, oldest ready PR (5d)
2. #342 — fix(bot): scope passive PR previews and suppress mentions
   Reason: 1 approval, CI passing, touches bot.py (also touched by #351 — merge #342 first)
3. #351 — feat(bot): add /review-queue command
   Reason: Depends on #342 (explicit "Depends on #342" in PR body), 1 approval, CI passing

Not ready:
- #316 — Changes requested by @maintainer
- #325 — Merge conflict with main
- #336 — CI checks failing (pytest)
- #340 — Draft PR
```

---

## 4. Ordering Rules

1. **Filter out "Not ready" PRs first:**
   - Draft PRs (`draft == True`)
   - Failing or pending CI checks (via `_compute_ci_status()` in `src/ghdcbot/engine/pr_status.py` — exact handling of `"pending"` vs `"failure"` to be confirmed with maintainer)
   - Merge conflicts (`mergeable is False` or `mergeable_state == "dirty"`)
   - Unresolved `CHANGES_REQUESTED` reviews (via `current_review_states()` in `src/ghdcbot/engine/pr_context.py`)
2. **Respect explicit dependencies (`Depends on #N`):**
   - Parse PR body for `Depends on #N` (or `Blocked by #N`, case-insensitive). If `#N` is open and ready, place `#N` before the dependent PR. If `#N` is open and *not* ready, move the dependent PR to **"Not ready"** (`Blocked by #N`).
3. **Rank remaining ready PRs:**
   - **Approvals:** More active `APPROVED` reviews first.
   - **Shared files:** If two ready PRs modify the same file(s), prefer merging the higher-ranked/smaller-blast-radius PR first and flag the overlap in the reason.
   - **Age:** Older PRs (`created_at`) first.
4. **Ties & circular dependencies:**
   - **Ties** (same dependency level, approvals, and overlap): break deterministically by oldest `created_at`, then lowest `pr_number`.
   - **Circular dependencies** (e.g., `#10` depends on `#11` and `#11` depends on `#10`): detect the cycle during topological sort, do not crash, and move both PRs to **"Not ready"** with reason `"Circular dependency (#10 <-> #11)"`.

---

## 5. Command Flow

```mermaid
flowchart TD
    A["Maintainer runs /pr-sequence repo"] --> B{"Permission & repo allowlist check"}
    B -- "Denied" --> C["Ephemeral error reply"]
    B -- "Allowed" --> D["Defer interaction + check cache/cooldown"]
    D --> E["Fetch open PRs, reviews, check runs, changed files (read-only)"]
    E --> F["Partition: Ready vs Not ready"]
    F --> G["Topological sort (Depends on #N) + cycle detection"]
    G --> H["Rank ready PRs (approvals, shared files, age, PR #)"]
    H --> I["Send formatted Discord embed"]
```

---

## 6. Code Impact

| Kind | File | Symbol / Change | Status in Current Code |
| :--- | :--- | :--- | :--- |
| **New module** | `src/ghdcbot/engine/pr_sequence.py` | Dependency parser, cycle detector, ranking, formatter | New |
| **New tests** | `tests/test_pr_sequence.py` | Unit tests for rules, ties, cycles, formatting | New |
| **Edited** | `src/ghdcbot/adapters/github/rest.py` | Add read-only `get_pull_request_files(owner, repo, pr_number)` (`GET /repos/{owner}/{repo}/pulls/{pr_number}/files`) | Verified: `/files` endpoint is not in `rest.py` yet |
| **Edited** | `src/ghdcbot/config/models.py` | Add `enable_pr_sequence: bool = False` (or under `discord` / `runtime`) | New config flag (exact section to be verified) |
| **Edited** | `src/ghdcbot/bot.py` | Register `SLASH_CMD_PR_SEQUENCE = "pr-sequence"` + autocomplete | Small registration edit |
| **Reused** | `src/ghdcbot/engine/pr_status.py` | `is_repo_allowed()`, `get_repo_suggestions()`, `_compute_ci_status()` | Verified in `pr_status.py` |
| **Reused** | `src/ghdcbot/engine/pr_context.py` | `current_review_states()` | Verified in `pr_context.py` |
| **Reused** | `src/ghdcbot/adapters/github/rest.py` | `get_pull_request()`, `get_pull_request_reviews()`, `get_pull_request_check_runs()` | Verified in `rest.py` |
| **Reused** | `src/ghdcbot/discord_command_permissions.py` | `slash_command_allowed()`, `format_slash_command_permission_denied()` | Verified in `discord_command_permissions.py` |

---

## 7. Why Existing Features Stay Safe

- **Separate module:** All sequencing logic lives in `src/ghdcbot/engine/pr_sequence.py`, isolated from `orchestrator.py`, `notifications.py`, and `pr_status.py`.
- **Read-only:** Only performs GitHub `GET` requests and sends a Discord interaction reply; never calls `github_writer` or `MutationPolicy` write paths.
- **Off by default:** Gated behind a config flag (`False` by default), so existing deployments see no behavior change until opted in.
- **No database change:** Uses no new SQLite tables or schema migrations (`SqliteStorage` untouched).
- **Small registration edit:** Only adds one slash command block in `bot.py` and one boolean field in `config/models.py`.
- **Risk note:** No change is zero-risk—the main operational risk is extra GitHub REST API calls if `/pr-sequence` is invoked repeatedly on a repo with many open PRs (mitigated below).

---

## 8. GitHub API Cost, Rate Limiting, Caching, and Cooldown

- **API cost per run:** For a repo with $N$ open PRs:
  - 1+ calls to list open PRs for that repo (Note: `GitHubRestAdapter.list_open_pull_requests()` in `rest.py` currently lists across *all* org repos; for `/pr-sequence` we should fetch only `/repos/{owner}/{repo}/pulls?state=open` directly — **to be verified** against `rest.py` helpers).
  - Up to $4N$ calls for per-PR detail (`get_pull_request` for `mergeable`), reviews, check runs, and changed files. For $N = 15$ open PRs, that is ~61 REST calls.
- **Hard limits:**
  - Cap analysis at `MAX_PRS = 25` open PRs per run (sorted by `updated_at` / `created_at`) and cap `/files` pagination at 1 page (100 files) per PR so a single command cannot exhaust GitHub quota.
- **Rate-limit guard:**
  - Check remaining GitHub API quota before/during fetches (reusing rate-limit headers / `_is_rate_limit_exhausted()` in `src/ghdcbot/adapters/github/rest.py` — exact helper exposure **to be verified**).
  - If remaining quota drops below a safety reserve (e.g. `< 100` calls) or GitHub returns `403`/`429`, abort further fetches immediately, return the last cached sequence (marked *"cached — GitHub rate limit low"*) if available, or show an ephemeral retry-later message so background syncs are never starved.
- **Bounded TTL cache:**
  - In-memory `OrderedDict` cache keyed by `(org.lower(), repo.lower())` with a 60–120s TTL and bounded max size (e.g. 64 entries, matching the bounded `OrderedDict` pattern of `PRPreviewRateLimiter` in `src/ghdcbot/engine/pr_context.py`).
  - Repeated `/pr-sequence` calls for the same repo within the TTL return the cached embed immediately with **0** GitHub API calls.
- **Cooldown (rate limiting on Discord):**
  - Per-user/guild `@app_commands.checks.cooldown(1, 30.0)` in `bot.py` (matching other heavy slash commands) plus per-repo cache deduplication so multiple maintainers in the same channel share the cached result.

---

## 9. Limits

- `/pr-sequence` is an **advisory suggestion**, not an automated merge queue.
- It **cannot detect hidden dependencies** (such as logical conflicts in business logic, shared database migrations in differently named files, or breaking API changes without `Depends on #N`).
- GitHub's `mergeable` field can occasionally be `None` right after a push while GitHub recomputes mergeability (those PRs should be marked *"Mergeability pending — re-run shortly"* rather than assumed conflict-free).

---

## 10. Tests and Rollout

1. **Tests first:** Add unit tests in `tests/test_pr_sequence.py` using fake `GitHubRestAdapter` payloads covering: ready vs. not-ready filtering, `Depends on #N` ordering, blocked dependencies, circular dependencies, shared-file tie-breaking, and `mergeable=None`.
2. **Trial on one repo:** Enable the flag on a single test/active repo first (e.g., `Gitcord-GithubDiscordBot`) and compare suggestions with maintainer judgment.
3. **Instant rollback:** Set `enable_pr_sequence: false` in config (or remove the flag) to disable the command without touching any database state.

---

## 11. Approval Request

- **Version 1 scope:** Single-repo `/pr-sequence repo:<name>`, read-only Discord embed output, explicit `Depends on #N` parsing, CI/review/conflict filtering, and shared-file overlap hints.
- **Left out of v1:** Cross-repo dependencies, automatic merging, posting comments on GitHub, and persistent SQLite caching.
- **Questions for the maintainer:**
  1. **Who can run it?** Should `/pr-sequence` be restricted to maintainers/mentors (`allow_all_by_default=False`, like `/repo-health` and `/sync`) or open to all guild members (like `/pr-status`)?
  2. **Which repos?** Should it respect `github.repos` allow/deny filtering (via `is_repo_allowed()`, same as `/pr-status`), and are there any repos to exclude?
  3. **How to rank PRs?** Are you happy with: *(Not ready filtered out) → `Depends on #N` → approvals → shared-file overlap → oldest PR*, and should PRs with **pending** CI be marked "Not ready" or shown in a separate "Waiting on CI" group?

---

## 12. Maintainer FAQ (Expected Questions & Answers)

**Q1. Will PRs with `Changes requested` be hidden?**  
No. They are still listed in the **`Not ready`** section with the reason (e.g., `Changes requested by @maintainer`). Because `current_review_states()` in `src/ghdcbot/engine/pr_context.py` tracks each reviewer's *latest* verdict, once that reviewer approves, the PR automatically moves into **`Ready to merge`**.

**Q2. Does it only list CodeRabbit-approved PRs?**  
No. It checks **all GitHub PR reviews** (`get_pull_request_reviews()`), including human maintainers—not just CodeRabbit. A human-approved PR is listed in **`Ready to merge`**, and even unapproved PRs (0 approvals, passing CI, no conflicts, no `CHANGES_REQUESTED`) can be shown below approved PRs unless you prefer requiring at least 1 human approval in v1.

**Q3. What if GitHub's `mergeable` status is `None` (still computing)?**  
GitHub sometimes returns `mergeable: None` right after a push. Instead of guessing, `/pr-sequence` places that PR in **`Not ready`** with `"Mergeability pending — re-run shortly"`.

**Q4. Won't a repo with 40+ open PRs hit GitHub's rate limit?**  
To protect GitHub quota, v1 caps analysis at `MAX_PRS = 25` open PRs per run, limits `/files` to 1 page (100 files), uses a bounded in-memory TTL cache (60–120s per `(org, repo)`), enforces a 30s Discord cooldown, and checks remaining GitHub rate-limit quota so it falls back to cached output or aborts cleanly instead of starving background syncs.

**Q5. Can `/pr-sequence` accidentally merge, comment, or change anything on GitHub or in SQLite?**  
No. It only uses read-only GitHub `GET` calls, never touches `github_writer` or `SqliteStorage`, and ships disabled by default behind a config flag.

