# Каркас артефактов лабораторной 4

Этот файл разделяет артефакты по ролям. В записи оставлены пункты проверки и отсутствующие артефакты; он не заявляет о выполненной реализации.

## AI Engineer

Папка: `ml/prompts_v2/`

- [ ] Промпты v2 по типам ошибок отчёта.
- [ ] До/после eval для каждой итерации.
- [ ] A/B-сценарии и выгруженные результаты в `docs/experiments/lab4.md`.
- [ ] Отчёт стоимости в `docs/ml-cost.md`.
- [ ] Контракт tool и обработка timeout в `ml/tools/`.
- [ ] ADR и `docs/ml-changes.md`.

## Delivery

- [ ] CI/CD pipeline: `.github/workflows/deploy.yml`.
- [ ] Staging compose: `compose.staging.yml`.
- [ ] Описание окружений: `docs/environments.md`.
- [ ] Мониторинг: `monitoring/`.
- [ ] Лимиты: `backend/limits/`.
- [ ] Guards и права: `backend/guards/`.

## Quality & Safety

- [ ] Quality-gates: `.github/workflows/quality-gates.yml`.
- [ ] Golden dataset и пороги регрессии.
- [ ] Набор атак: `docs/quality/security-report-1.md`.
- [ ] Интеграционные тесты критических UC: `tests/`.
- [ ] Повторный прогон и закрытие атак: `docs/quality/security-report-2.md`.

## Формат работы

Для каждой роли создаётся отдельная ветка и PR с заголовком:

`Lab4: [Role] — Infrastructure Deliverables`
