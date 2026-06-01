# Use .env standing account for the regular-user test fixture

## Status

accepted

## Context

- In `~/workspace/QA/api-tests`, the regular-user fixtures (`user_headers`, `user_auth_context`, `user_token` in root `tests/conftest.py`, plus `temporary_non_admin_session` in `tests/user_service/conftest.py`) built their token by **creating a throwaway user**, activating it via the Keycloak Admin REST API, and setting a known password (`create_activate_login` in `src/helpers/fresh_user_helper.py`).
- This was fragile and broke on the QA env: Keycloak now issues `CONFIGURE_TOTP` (not `UPDATE_PASSWORD`) as the new-user required action, so a hard `assert "UPDATE_PASSWORD" in requiredActions` ERRORed; the flow also hit Keycloak 429 rate-limits.
- Root cause of the whole approach: **creating a user emails the password to that user**, and there is no API to retrieve it — so the only way to "log in as a fresh user" was to bypass the email flow via Keycloak admin, which is what kept breaking.

## Decision

- Retire the throwaway-Keycloak-user approach for the **regular** role. The regular-user fixtures now **log in directly with the standing `.env` account** (`USER_IDENTITY` / `USER_PASSWORD` / `USER_ORG`).
- Teardown is a no-op (`_FRESH_USER_STATE.clear()`) — the standing account is persistent and must **never** be deleted.
- Tests that merely need *a non-admin token* use this. Tests where an admin only *operates on* a created user keep the `temporary_user` fixture (admin token, no password needed).

## Consequences

- good: removes Keycloak activation, the `UPDATE_PASSWORD`/`CONFIGURE_TOTP` assertion, and 429 flakiness; simpler fixture; 0 regressions across the 13 dependent test files (A/B-verified).
- good: `org_id` for super_admin-gated endpoints is sourced from `admin_auth_context.org.id` (super_admin's own Kaleidoo token has empty `org.id`).
- bad: the standing `.env` user is NOT freshly-empty — any test that assumed a pristine/zero-data or zero-permission regular user no longer holds (none did, except a pre-existing failure unrelated to this change).
- bad: RBAC tests must still `pytest.skip` when `user_identity == admin_identity`.

## Alternatives Considered

- Keep creating throwaway users but relax the `UPDATE_PASSWORD` assertion / make it `FreshUserError`→skip — rejected: still hits 429 and the email-password problem; only converts ERROR to SKIP without restoring coverage.
- Probe Keycloak/Mongo to mint a fresh user with a known password — rejected: more complexity, still fights the emailed-password design.
