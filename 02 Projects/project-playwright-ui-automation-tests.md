# Playwright UI automation tests

## Summary

Проект для автоматизации UI-проверок с помощью `Playwright`, чтобы быстрее ловить регрессии, стабилизировать релизы и сократить ручной smoke/regression.

## Status

- State: active
- Owner: Alexander
- Repo:
- Main stack: Playwright, TypeScript, UI E2E automation

## Goals

- Построить понятный и поддерживаемый набор UI e2e-тестов.
- Покрыть критические пользовательские сценарии.
- Сделать тесты надежными для локального запуска и CI.
- Свести к минимуму flaky-поведение.

## Constraints

- Тесты должны быть читаемыми и легко расширяемыми.
- Предпочтение отдается простым сценариям и явным ожиданиям.
- Нельзя жертвовать стабильностью ради "красивой" архитектуры.
- Page Object Model использовать только там, где он реально упрощает поддержку.

## Current Focus

- Определить стартовый набор критических UI-сценариев.
- Зафиксировать соглашения по структуре тестов.
- Подготовить wiki-слой для решений, паттернов и истории сессий.

## Open Questions

- Где будет жить основной репозиторий проекта?
- Нужен ли отдельный слой API/helpers для подготовки тестовых данных?
- Какой набор тестов должен стать обязательным smoke suite?
- Какие окружения будут целевыми: local, staging, preview, prod-like?

## References

- [[01 System/AI Workflow]]
- [[01 System/Karpathy Style Prompting]]
- [[04 Knowledge/playwright-testing-strategy]]
- [[04 Knowledge/playwright-project-scope]]

## Related Notes

- [[05 Memory/Conversations]]
- [[05 Memory/Decisions]]

## Next Steps

- Определить первый smoke-набор сценариев.
- Добавить ссылку на репозиторий, когда он будет выбран.
- Зафиксировать conventions по locators, fixtures и retries.
