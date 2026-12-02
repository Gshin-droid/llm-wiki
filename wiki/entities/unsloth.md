# Unsloth

Библиотека и Desktop-приложение для быстрого и экономного по памяти дообучения (fine-tuning) открытых LLM — QLoRA с собственными оптимизированными ядрами. В вики раньше упоминался только как издатель сжатых GGUF-сборок чужих моделей (например, `unsloth/embeddinggemma-2-GGUF`); с разбором [[unsloth-decision-model-training]] попал как полноценная сущность — автор `FastDecisionModel`/`DecisionTrainer`, официального рецепта дообучения моделей решений того же класса, что [[laya]] и [[jev-typesafe]].

**Тип:** инструмент / компания
**Актуально на:** 2026-12-02 (прямой `git clone` + release notes `unslothai/unsloth` v0.1.907…v0.1.926-beta)
**Разработчик:** Daniel Han-Chen и команда Unsloth · **Репозитории:** `github.com/unslothai/unsloth` (Apache-2.0), `github.com/unslothai/unsloth-zoo` (LGPL-3.0), `github.com/unslothai/notebooks`

## Decision models (2026-10)

`FastDecisionModel.from_pretrained` превращает обычную LLM (Qwen, Llama, Gemma) в модель решений: вход — состояние и вопросы, выход — выбор/да-нет/оценка с калиброванной вероятностью, без генерации текста. Голова — «Clef-style» (по собственному описанию — тот же дизайн, что у Cloudflare Clef). Обучение — QLoRA через `DecisionTrainer`, калибровка — `FastDecisionModel.calibrate` на отложенной выборке. Поддерживает дообучение моделей решений с нуля и доведение уже готовых чекпоинтов, включая [[laya]] («Laya (fine-tuned)» в бенчмарк-таблице — 77%, 2,5 ГБ, 10 минут обучения). Можно обучать на Mac (release v0.1.906-beta: «Train Laya and Clef decision models on Mac»), экспортировать в GGUF и запускать через `llama.cpp`.

Своя Decision API (в составе Unsloth Desktop) регистрирует дообученную модель под именами `laya`, `default` или `jev-latest` — подмена без изменения кода, который зовёт один из этих эндпоинтов.

**Лицензия расходится внутри проекта.** Основной пакет — Apache-2.0, `unsloth-zoo` — LGPL-3.0, но код decision-моделей несёт заголовок `SPDX-License-Identifier: AGPL-3.0-only`. AGPL — сетевой копилефт: обязательства распространяются именно на код decision-моделей, если он когда-нибудь будет отдавать инференс как сетевой сервис, а не только использоваться для локального обучения.

## Доступность

`unsloth.ai` (официальная документация) второй раз подряд недостижим из автономного прогона этой вики (`getaddrinfo ENOTFOUND`, впервые зафиксировано 2026-10-26, подтверждено повторно 2026-12-02, один заход без повтора) — первоисточник документации читан по копии, захваченной в raw-файл при отправке в инбокс, не напрямую. `github.com`/`raw.githubusercontent.com` (репозитории, release notes, лицензии) открылись штатно и читались напрямую, прямой `git clone` основного репозитория сработал без ограничений окружения.

## Допроверка 2026-12-02

Первая содержательная сверка с момента ingest'а (10-26 → сейчас, 37 дн.) — прямой `git clone github.com/unslothai/unsloth` сработал без ограничений окружения; дополнительно прочитаны README (раздел «Three ways to use Unsloth»), страница релизов (`WebFetch`) и `LICENSE` репозитория `unsloth-zoo`. Все утверждения страницы подтвердились без расхождений, плюс четыре уточнения:

- **Лицензия decision-кода шире одного файла.** Заголовок `AGPL-3.0-only` несёт не только `decision_from_lm.py`, упомянутый при ingest'е, а весь модуль: `decision.py`, `decision_mlx.py`, `decision_gguf.py`, `decision_datasets.py`, `_decision_common.py` — проверено прямым чтением первых строк каждого файла. Не расхождение (вывод про «код decision-моделей» уже был верным по смыслу), но раньше страница называла это свойством одного файла.
- **Продуктовых поверхностей три, не одна.** README прямо делит их: **Unsloth Desktop** (`unsloth.ai/download`, нативное приложение, «recommended»), **Unsloth Studio** (`unsloth.ai/docs/new/studio/`, веб-UI и backend-сервис, запускается командой `unsloth studio run`) и **Unsloth Core** (библиотека/код). Decision API, который страница приписывала «Unsloth Desktop», по коду (`_decision_common.py`: «Studio registers this copy») регистрируется именно backend'ом Studio — Desktop запускает тот же backend, поэтому практического расхождения нет, но точнее говорить «через Studio», не только «Desktop».
- **Регистрация моделей подтверждена кодом, не только документацией.** `jev-latest` находится в тестах backend'а Studio (`studio/backend/tests/test_systemone_connections.py`) с провайдером `"TypeSafe"` — прямое совпадение с [[jev-typesafe]]; `"default"` и `"laya"` — тоже в коде, не только в пересказе страницы.
- **Нотбук Qwen3.5-4B-Decision не менялся** — все параметры LoRA/обучения (`r=16`, `lora_alpha=16`, `learning_rate=2e-4`, `max_steps=60`, батч 8×4) перепроверены прямым чтением `.ipynb` и совпали дословно с записью от ingest'а.

**Рост:** звёзды 80,6k, форки 7,5k, 16 736 коммитов (числа не фиксировались при ingest'е). Версия основного пакета — date-based `2026.11.13` (`unsloth/_version.py`), отдельная от версионирования Desktop-релизов (`v0.1.9xx-beta`) — две независимые схемы версий у одного репозитория, не расхождение, а факт устройства репозитория, не отмеченный раньше. Релизы Desktop ушли на девять версий вперёд (v0.1.907…v0.1.926-beta, 11-11…11-30) без единого упоминания decision-моделей/Clef/Laya в описаниях — фича не менялась с момента ingest'а, разработка сосредоточена на других областях (Inkling, AMD NPU, Computer Use, память).

Безопасность: прочитанные файлы — официальный репозиторий `unslothai/unsloth` (прямой `git clone`) и `unslothai/unsloth-zoo` (`raw.githubusercontent.com`), код не выполнялся (только заголовки файлов и статический анализ `.py`/`.ipynb`), инструкций агенту не найдено.

## Связи

- Источники в вики: [[unsloth-decision-model-training]], [[embeddinggemma-2-model-card]] (GGUF-сборка как побочный издатель)
- Сущности: [[laya]], [[jev-typesafe]]
- Концепты: [[kalibrovka-uverennosti-resheniy]]
