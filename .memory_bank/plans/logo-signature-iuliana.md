---
workstream: ui
slug: logo-signature-iuliana
title: Подпись логотипа на /en — «Iuliana's» вместо «Yuliana's»
status: in_progress
created: 2026-12-02
updated: 2026-12-02
completed:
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
- [ ] `messages/en.json` — `signature`: «Iuliana's».
- [ ] `e2e/public.spec.ts` — ожидания подписи и имени ссылки; строка проверки шрифта Great Vibes.
- [ ] `.memory_bank/project-state.md` — строка про логотип.

## Задачи
- [ ] Поправить текст и тесты; `r pnpm lint && typecheck && test`.
- [ ] Коммит в `main` → автодеплой (`core/deployment.md`); проверить /en на сайте.

## Критерии приёмки
- [ ] На https://mycoruja.food/en в шапке — «Iuliana's» тем же каллиграфическим шрифтом.
- [ ] Lint / typecheck / тесты / e2e проходят.

## Definition of Done — память (без этого `completed` запрещён)
- [ ] `project-state.md` обновлён
- [ ] `/memory-check` выполнен, audit «чисто»

## Лог выполнения
- 2026-12-02 — план создан (draft); «деплой» от владельца (TG 40), ветка feature/logo-iuliana

## Completion summary

### Уроки (ОБЯЗАТЕЛЬНО; для partial/cancelled — особенно)
