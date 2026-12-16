# Multica (multica-ai)

**Тип:** организация / продукт
**Актуально на:** 2026-12-16

## Что это
Организация multica-ai публикует репозиторий [[karpathy-skills-claude-md|andrej-karpathy-skills]] (188.8k звёзд на GitHub на момент ingest 07-07). Связана со смежным open-source проектом Multica — для запуска coding-агентов. Автор ведёт X под ником @jiayuan_jy. Marketplace-дистрибуцию плагина для Claude Code ведёт форк `forrestchang/andrej-karpathy-skills`.

## Продукт Multica — допроверка 2026-08-17
Ежедневный процесс закрытия пробелов. Прежний открытый вопрос ("собственно продукт не изучен отдельно") закрыт: официальный `github.com/multica-ai` доступен напрямую (домен `multica.ai` не проверялся). Основной репозиторий `multica-ai/multica` (46.2k звёзд, 5.9k форков, Go-бэкенд + Next.js фронтенд + Electron-десктоп + CLI) — open-source, self-hostable платформа для делегирования задач нескольким coding-агентам как «тиммейтам»: единая доска, назначение issue агенту, логи выполнения с таймстампами и токенами, git-интеграция (GitHub/GitLab/Gitea/Forgejo), self-hosting через Docker Compose/Helm либо облачная версия на `multica.ai`/десктоп-приложение (macOS/Windows/Linux). Поддерживает 20 агентов, включая Claude Code, Codex, Cursor Agent, GitHub Copilot CLI, OpenCode, Grok, Kimi и другие. Подтверждено двумя независимыми фетчами страницы репозитория (совпадающие цифры и формулировки).

Побочно подтверждён рост исходного репозитория гайдлайнов: `andrej-karpathy-skills` — 203k+ звёзд на 08-17 (188.8k на 07-07), но это не первичная проверка, а попутное наблюдение из того же фетча организации — при отдельной сверке [[karpathy-skills-claude-md]] стоит подтвердить цифру напрямую.

## Допроверка 2026-10-08 (ежедневный процесс закрытия пробелов)

Повторное истечение порога (08-17 → сейчас, 52 дн.). `raw.githubusercontent.com/multica-ai/multica/main/README.md` и `LICENSE`, плюс страница репозитория — прочитаны напрямую.

**Рост, не расхождение:** звёзды **46.2k → 52.1k**, форки **5.9k → 6.8k**; число поддерживаемых агентов выросло **20 → 26** (добавились Qwen Code, Trae CLI и другие). Новое, чего страница не знала: отдельный **мобильный клиент (Expo / React Native)** помимо web/Electron-десктоп/CLI; бэкенд на PostgreSQL 17 (`pgcrypto` + `pg_trgm`) не был указан.

**Уточнение, меняющее формулировку «open-source, self-hostable»:** лицензия — не чистый Apache 2.0, а собственная **Multica License** (полный текст Apache 2.0 + дополнительные условия, Part I поверх Part II). Ключевое ограничение: без отдельной коммерческой лицензии **нельзя предоставлять Multica как хостинг-сервис третьим лицам** — дословно «you may not use the Multica source code to provide a hosted service to third parties», причём бесплатность не освобождает от этого правила. Самостоятельный self-hosting внутри одной организации (в том числе с несколькими workspace) коммерческой лицензии не требует — сценарий со страницы («self-hosting через Docker Compose/Helm») под это ограничение не попадает. Отдельно — запрет менять логотип/название/копирайт в UI без письменного branding waiver (не касается запуска без UI — только backend/daemon/CLI). Формулировка «open-source» выше не удаляется, но нуждается в этой оговорке: это source-available с ограничением на перепродажу хостинга, не permissive-лицензия.

Деталь — первая содержательная сверка страницы с момента её создания (08-17), не просто переустановка даты.

## Допроверка 2026-12-16 (ежедневный процесс закрытия пробелов)

Повторное истечение порога (10-08 → сейчас, 69 дн.). Прямой `git clone github.com/multica-ai/multica` сработал без ограничений окружения; `LICENSE`, `server/ee/LICENSE` + `server/ee/README.md`, `README.md` (разделы «Supported agent CLIs», стек) прочитаны напрямую, число звёзд/форков — через `WebFetch` страницы репозитория (прямой `git clone`/`curl` к GitHub API без них).

**Рост, не расхождение:** звёзды **52.1k → 60.6k**, форки **6.8k → 8.0k**, 7 457 коммитов (не замерялись раньше); число поддерживаемых агентных CLI выросло **26 → 31** — новые: Antigravity, Hermes, Pi, CodeBuddy, DevEco Code, Kiro CLI, Qoder CN, QwenPaw, Reasonix, **DeepSeek Harness** (`dsh` — та же вики уже держит страницу [[deepseek-harness]], прямое пересечение каталогов двух инструментов), Oh-My-Pi, MiniMax Code, Dim, Huawei Cloud CodeArts, ZeroClaw, Muse Code, Devin CLI, Amp, Factory Droid, ZCode. Не рост — явный отказ: **Gemini CLI снят из поддержки**, README дословно «Gemini CLI is not supported; it was removed from the built-in tools» (был в списке на момент 08-17/10-08).

**Новая находка, которой страница не знала вообще: граница лицензии внутри самого репозитория.** `server/ee/` и `packages/ee/` исключены из текста `LICENSE` корня репозитория («The Multica License does not apply to the files in the `server/ee/` and `packages/ee/` directories») и покрыты отдельным `server/ee/LICENSE` («Multica EE License — Interim Terms») — свободное использование и модификация без ключа и платы сейчас, но будущие версии EE-файлов могут потребовать лицензионный ключ или оплату (версии, уже полученные, сохраняют прежние условия). Архитектурная граница реальная, не декларативная: открытый код не может импортировать `server/ee` (проверяется тестом `TestOpenSourceCodeDoesNotImportEE`), есть отдельный билд-тег `oss` для сборки сервера без EE-кода. На сейчас единственная EE-фича — `projectfolder` («Project folders»), условие хостинга то же, что у основной Multica License (внутреннее использование в одной организации лицензии не требует).

Попутно — впервые названо юрлицо-производитель: «Index Labs (Hong Kong) Limited» (из обеих лицензий), раньше вики знала только автора `@jiayuan_jy` в X.

Деталь не меняет прежний вывод про лицензию ("source-available с ограничением на перепродажу хостинга, не permissive"), только расширяет его на EE-слой тем же правилом.

## Связи
- Источник: [[karpathy-skills-claude-md]]
- Публикует: [[llm-coding-guidelines]]
