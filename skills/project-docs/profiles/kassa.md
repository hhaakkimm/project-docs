# Профиль: Касса (Metrix Kassa)

Читай этот файл, если адрес `origin` содержит `kassa`. Список составлен по `backend/CLAUDE.md`, `frontend_web/CLAUDE.md` и структуре папок. Перед использованием сверь пункты с проектом: файлы могли переехать.

## Где лежат документы

- Backend: `backend/README.md`, `ARCHITECTURE.md`, `AGENTS.md`, `CLEAN_CODE.md`, `auth_and_permissions_flow.md`, `sync.md`, папки `backend/docs/` и `backend/specs/`.
- Frontend: `frontend_web/README.md`, `DEPLOY_RUNTIME_CONFIG.md`, `DEMO_MODE_SPEC.md`, `AUTH_REFACTOR_SPEC.md`, `CLAUDE.md`.
- Мобильное приложение: `kassa-app/README.md`, `BUILD.md`.
- Язык документов русский. Названия, команды и код не переводи.

## Что не переписывать

- Внешние и нормативные документы: `backend/docs/protokol_peredachi_dannyh_s_kontrolno_kassovyh_mashin_2_0_3_3.md`, `backend/docs/техтребования-ккм-полный.md`.
- Отчёты аудита, QA и ревью: `audit-*.md`, `CODE_AUDIT.md`, `CODE_ARCHITECTURE_AUDIT.md`, `SECURITY_REVIEW.md`, папка `qa-2026-11-26/`, `UX_AUDIT.md`.
- Разовые записки об инцидентах в `backend/docs/` (например `OFD_DEV_INCIDENT_2026_08_16.md`): правь только явные опечатки.

## Особые правила

- В backend правила живут в `AGENTS.md`, а `CLAUDE.md` это тонкая обёртка. Не копируй правила из `AGENTS.md` в `CLAUDE.md`. Если они расходятся, прав `AGENTS.md`.
- `docs/kassa_2_flows` в backend обновляет хук pre-commit через Claude Code. Не правь эту папку вручную без причины. Если расхождение с кодом нашлось, сообщи о нём.
- `frontend_web/CONTENT_STYLE.md` описывает тексты интерфейса (пустые состояния в 2-3 слова), а не стиль документации. Применяй его только к текстам в интерфейсе.
- В `frontend_web/CLAUDE.md` и `backend/CLAUDE.md` указаны команды запуска и проверки. Бери команды оттуда и проверяй по `package.json` и `Makefile`. Пакетный менеджер фронтенда yarn, бэкенда uv и pip.
- Документ меняют отдельным запросом на слияние для каждой части проекта (backend, frontend_web, kassa-app).

## Задача в трекере

Работа по переписыванию документации заведена как задача 4899 (клиент 25, продукт «kassa»). Ссылайся на неё в описании MR.
