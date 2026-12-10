---
workstream: ui
slug: logo-signature-iuliana
title: Подпись логотипа на /en — «Iuliana's» вместо «Yuliana's»
status: partial
created: 2026-12-02
updated: 2026-12-10
completed:
pause_reason: подпись в проде и проверена (22a32ae, владелец «а все ок»); гейт памяти не «чисто» — после обновления project-state 10 сводок core LAGGING (не сверялись с октября), сверка — отдельный объём
resume_trigger: ответ владельца «да» на сверку 10 сводок (TG 53, 69; лучше на common) → audit «чисто» → completed
review_after: 2026-12-23
---

## Цель
На английской версии сайта подпись в логотипе — «Iuliana's» (сейчас «Yuliana's»).

## Источник задачи
Владелец в Telegram 02.12.2026 (сообщение 36, снимок шапки /en): «А можешь изменить на Iuliana`s?».

## Скоуп — что входит
- Текст подписи на /en и имя ссылки-логотипа для экранного диктора («Recipe Book Iuliana's»).

## Скоуп — что НЕ входит
- Русская подпись «Юлианы», шрифт, размеры и положение подписи (ADR-0033).

## Файлы к изменению
- [x] `messages/en.json` — `signature`: «Iuliana's».
- [x] `e2e/public.spec.ts` — ожидания подписи и имени ссылки; строка проверки шрифта Great Vibes.
- [x] `.memory_bank/project-state.md` — строка про логотип.

## Задачи
- [x] Поправить текст и тесты; `r pnpm lint && typecheck && test`.
- [x] Коммит в `main` → автодеплой (`core/deployment.md`); проверить /en на сайте.

## Критерии приёмки
- [x] На https://mycoruja.food/en в шапке — «Iuliana's» тем же каллиграфическим шрифтом.
- [x] Lint / typecheck / тесты / e2e проходят.

## Definition of Done — память (без этого `completed` запрещён)
- [x] `project-state.md` обновлён
- [ ] `/memory-check` выполнен, audit «чисто» — выполнен; осталось 10 LAGGING (см. pause_reason)

## Лог выполнения
- 2026-12-02 — план создан (draft); «деплой» от владельца (TG 40), ветка feature/logo-iuliana
- 2026-12-02 — 22a32ae: CI ветки зелёный → fast-forward main → publish → сервер взял :stable; https://mycoruja.food/en показывает «Iuliana's» (проверено curl, 20:16 по Лондону); владелец: «а все ок»

## Completion summary
Подпись логотипа на /en — «Iuliana's» (`messages/en.json` `Site.signature`), e2e `e2e/public.spec.ts` и память (`project-state.md`, `domain/screens.md`) обновлены. Русская подпись не тронута.

### Уроки (ОБЯЗАТЕЛЬНО; для partial/cancelled — особенно)
- В момент переключения сервера владелец увидел «502» на секунды → `anti-patterns.md` №59.
