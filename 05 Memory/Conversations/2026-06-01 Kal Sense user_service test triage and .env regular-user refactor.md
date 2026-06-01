# 2026-06-01 Kal Sense user_service test triage and .env regular-user refactor

## Context

- Repo: `~/workspace/QA/api-tests` (async pytest API suite for Kal Sense).
- Branch: `user_service/testmo-import/pass-csv`.
- Trigger: a `pytest -m user_service` run showed 8 xfail / 3 skip / 1 error. Went through the failing/skipped files **one by one**, deciding per test what to do (fix / accept runtime / file bug / delete).
- Authority chain used: backend source `~/workspace/backend` (contract truth) > Docs/keycloak > Outline > Docs snapshot > TestMO. All "PASS" claims backed by **live** file-scoped pytest runs against the QA cluster.

## What We Did

- **TestMO CSV** — generated `tests/user_service/testmo_import_user_service_pass_full_columns.csv` for the 9 PASS tests (note: `*.csv` is gitignored — artifact only).
- **`test_delete_user.py`** — aligned with the async user-deletion contract (backend now returns `user_status="On Deletion Process"`, msg "User deletion initiated and is being processed"; user record physically removed on workflow success → `get_user` 400/404). Fixed `wait_until_user_deleted` (terminal = 400/404 only; removed dead `"Deleted"/"Inactive"` statuses), removed `@xfail`, dropped `(TestMO 5309)` from title. **Live PASS.**
- **`test_user_integration.py`** — `test_update_user_role_forbidden_for_non_admin` was ERROR (broken KC fixture). Rewrote to use the `.env` regular user; **live 403** confirmed (RBAC enforced, no security bug). Deleted the LDAP placeholder test (`test_create_ldap_user`, TestMO 5307 — too costly to automate).
- **Root fixture refactor** (`tests/conftest.py`, `tests/user_service/conftest.py`) — `user_headers` / `user_auth_context` / `user_token` and `temporary_non_admin_session` now **log in directly with the `.env` standing regular user** instead of creating a throwaway Keycloak user. See [[Use .env standing account for the regular-user test fixture]]. **0 regressions** across all 13 dependent files (A/B-verified via `git stash`).
- **`test_negative_user.py`** — confirmed via backend source that not-found returns **400 (not 404)**; `unlock`/`reset_mfa` additionally hit a permission gate (need super_admin) + required a missing `org_id`. Fixed `UserClient.unlock_user` / `reset_user_mfa` to send `org_id`; switched the two negatives to super_admin; applied "remove status assertion + `TODO(bug)`" to all 5 not-found cases. **6 PASS.**
- **`test_unlock_reset_mfa.py`** — un-skipped both happy paths (endpoints are idempotent — no locked/MFA-enrolled precondition needed). Switched to super_admin + `org_id`, fixed brittle message assertions to substring checks. **2 PASS** (was 2 skip).
- **`test_generate_signed_url.py`** — **deleted.** Endpoint lives in `storage_routes.py` (not `user_routes.py`); handler ignores `user_id` and only signs `file_url`. It is currently unusable via gateway (422 — `GenerateURL` schema lacks the `user`/`org_id` optional fields every other user schema declares to tolerate gateway injection), and the nonexistent-user→404 test was mis-designed.

## Key Decisions

- [[Use .env standing account for the regular-user test fixture]] — retire the throwaway-Keycloak-user approach (new-user passwords are emailed and cannot be fetched programmatically).
- 404-vs-400 not-found cases: treat as a **product bug** (user files it). Temporarily drop the status assertion + leave `TODO(bug)` to restore `assert 404`; keep a soft body-message assertion so tests aren't no-ops. Do NOT amend the expectation to 400.
- Delete `test_generate_signed_url.py` rather than maintain a bug-blocked + mis-designed script (tracked by a bug ticket instead).
- Verify-before-change throughout: read backend source / run live, never guess the assertion (e.g. predicted 400 for the RBAC role-change → live showed 403).

## Assumptions

- `super_admin` authenticates **only** in the mother org "Kaleidoo"; its token returns empty `org.id`, so `org_id` for unlock/reset_mfa is sourced from `admin_auth_context.org.id` (super_admin has cross-org rights → permission gate passes).
- The `.env` regular user is acceptable for RBAC/non-admin coverage (no test genuinely needs a *freshly-created/empty* user; the one that assumed org-wide file read was a pre-existing failure, not a regression).

## Verification

- Live, file-scoped `pytest` runs against the QA cluster for every changed file (delete_user, user_integration, negative_user, unlock_reset_mfa) — all green.
- Refactor safety proven by a 13-file smoke + per-failure `git stash` A/B: every failure classified **PRE-EXISTING**, none a regression.
- Backend contract claims grounded in `~/workspace/backend` source (user_manager `services/user_manager.py`, `security_manager.py`, `schemas/manager.py`, `storage_routes.py`).

## Public-endpoint coverage (verified at session end)

- The user-service has **9 public endpoints** (NOT 11 — `generate_signed_url` and `configure_ldap` are not public; `Docs/coverage-plans/user.md` was corrected 11→9 with an out-of-scope note). See [[Use .env standing account for the regular-user test fixture]].
- **9/9 public endpoints have green, smoke-marked positive (happy-path) tests** — verified by scanning client methods + tests. Added `@pytest.mark.smoke` to `TestUnlockResetMfa` (the only positive set missing it). Nothing to add for positive coverage.
- Depth caveat: still functional-level only; 12-dim taxonomy (`coverage-plans/user.md`) leaves `B/C/D/E/H/I/J/K` GAPs on the covered endpoints (field validation, concurrency, side-effects, error handling).

## Outcome / state

- **Committed & pushed**: branch `user_service/testmo-import/pass-csv`, commit `6a06b99` (amended; 9 files — 2 conftest, `user_client`, 4 tests modified, `test_generate_signed_url` deleted, `coverage-plans/user.md`). Pushed to `origin`.
- **PR to `main`**: body drafted at `/tmp/pr-body-user-service.md`; **not yet opened** — `gh` CLI is not authenticated (run `gh auth login`, then `gh pr create --base main --body-file /tmp/pr-body-user-service.md`). GitHub compare link: https://github.com/kaleidoo-ai/qa/pull/new/user_service/testmo-import/pass-csv
- **TestMO CSVs** (gitignored artifacts, not committed): first = 9 PASS; second `testmo_import_user_service_session2_full_columns.csv` = 9 session cases (exclude the 6291/6293 rows on import if they already exist in TestMO).

## Follow-ups

- **Bugs to file** (KS): (1) not-found → 400 instead of 404 across 5 user endpoints (delete/get/get_by_id/unlock/reset_mfa); (2) `generate_signed_url` 422 — `GenerateURL` schema missing `user`/`org_id` → endpoint unusable via gateway (now untracked by any test); (3) optional — admin (Administrators role) rejected by unlock/reset_mfa gate (`role.name != "admin"`) despite contract allowing Administrators.
- **Pre-existing failures surfaced (non-user_service)**: `principals` 422 contract drift (`test_edit_files_permissions`, `test_get_file_permissions::everyone`); `test_get_file_details_org_member_can_read` 400; `test_regular_user_cannot_create_agent` 200 vs 401/403.
- **Cleanup / not-yet-done**: open the PR (gh auth); consolidate the duplicated `safe_super_admin_headers` into `user_service/conftest.py`; remove now-stale `xfail` markers in `products_service/test_rbac.py` (3 xpass); negative-coverage gaps remain for create/update/get_all/get_roles.

## References

- `~/workspace/QA/api-tests/tests/user_service/` (changed tests)
- `~/workspace/backend/user_manager/src/services/{user_manager,security_manager}.py`, `schemas/manager.py`, `api/routes/storage_routes.py`
- Related: [[project-api-automation-tests]]
