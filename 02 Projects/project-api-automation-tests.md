# API automation tests

## Summary

Проект для автоматизации API-проверок, чтобы быстрее ловить регрессии в сервисах, стабилизировать релизы и сократить объем ручной проверки backend-сценариев.

## Status

- State: active
- Owner: Alexander
- Repo: `~/workspace/QA/api-tests` (branch from `main`; convention `topic/domain/method`). Backend source of truth for contracts: `~/workspace/backend`.
- Main stack: async `pytest` + `httpx` + `pydantic` + `allure` + `faker`. Four-layer pattern (clients / schemas / factories / conftest). TestMO for manual scenarios; Keycloak-gated RBAC.

## Goals

- Построить понятный и поддерживаемый набор API autotests.
- Покрыть критические backend-сценарии и контракты.
- Сделать тесты надежными для локального запуска и CI.
- Свести к минимуму flaky-поведение.

## Constraints

- Тесты должны быть читаемыми и легко расширяемыми.
- Предпочтение отдается простым сценариям, явным assertions и предсказуемым данным.
- Нельзя жертвовать стабильностью ради "красивой" архитектуры.
- Хелперы и абстракции добавлять только там, где они реально упрощают поддержку.

## Current Focus

- **user_service**: пофайловый разбор и стабилизация завершены (2026-06-01) — 9/9 public-эндпоинтов покрыты зелёными smoke positive-тестами; xfail/skip разобраны; retire throwaway-Keycloak-user → standing `.env` аккаунт. См. [[2026-06-01 Kal Sense user_service test triage and .env regular-user refactor]].
- Завести follow-up баги (404-vs-400 ×5; generate_signed_url 422; admin-gate unlock/reset_mfa).
- Следующие сервисы на разбор (например agents_service — есть skip «folders 422»).

## Open Questions

- Где будет жить основной репозиторий проекта?
- Нужен ли отдельный слой API/helpers для подготовки тестовых данных?
- Какой набор тестов должен стать обязательным smoke suite?
- Какие окружения будут целевыми: local, staging, test, prod-like?

## References

- [[01 System/AI Workflow]]
- [[01 System/Karpathy Style Prompting]]
- [[04 Knowledge/api-testing-strategy]]
- [[04 Knowledge/api-automation-project-scope]]

## Related Notes

- [[05 Memory/Conversations]]
- [[05 Memory/Decisions]]
- [[2026-06-01 Kal Sense user_service test triage and .env regular-user refactor]]
- [[Use .env standing account for the regular-user test fixture]]

## Next Steps

- Определить первый smoke-набор API-сценариев.
- Добавить ссылку на репозиторий, когда он будет выбран.
- Зафиксировать conventions по fixtures, test data, assertions и retries.
