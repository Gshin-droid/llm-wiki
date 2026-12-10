# Инбокс ассистента 07.12.2026: что легло строкой

**Дата загрузки:** 2026-12-07
**Тип:** синтез — сводка самостоятельной сортировки инбокса

Поручение пользователя 07.12: разобрать накопившийся инбокс самостоятельно — неважное записать в вики, важное оставить ему на разбор. Карточки по 268 материалам сделали восемь субагентов (только чтение), сортировку — основная сессия. Полного разбора здесь нет: одна строка — что это и где первоисточник. **Цифры — заявления авторов, не проверены.** Перед установкой любого пункта — проверка цепочки поставок, как у [[katalog-instrumentov-iz-inboksa]].

Сюда попало только то, у чего есть ссылка на первоисточник. Наводки без источника, дубли и пустышки закрыты записями в [[log]] с тем же днём. Материалы, оставленные пользователю, в `ingest.py pending`.

## Безопасность

- датасет cyber-security 95 ГБ (HF Vyber07/cyber-security, Apache 2.0) — [первоисточник](https://huggingface.co/datasets/Vyber07/cyber-security) (#683)
- ClaudeMom — подмена проверки входа (не запускать) — [первоисточник](https://github.com/BigPizzaV3/ClaudeMom) (#513)
- курс Harvard по безопасности ИИ (boazbk.github.io/mltheoryseminar) — [первоисточник](https://boazbk.github.io/mlth) (#541)

## Модели и запуск локально

- 10 «abliterated» GGUF-моделей — список ссылок без оценки — [первоисточник](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1017-Uncensored-GSQ-RCO-GGUF) (#673)
- ОС на ассемблере 24 КБ + Qwen3-0.6B (alesha-pro/llm.asm) — игрушка — [первоисточник](https://github.com/alesha-pro/llm.asm/tree/main/02-baremetal-os)
- DeepSeek-V4-Pro-Qwen3.5-9B-UNCENSORED-heretic, Q4 ~5,6 ГБ — [первоисточник](https://huggingface.co/xtools-at/DeepSeek-V4-Pro-Qwen3.5-9B-UNCENSORED-heretic) (#409)
- Gemini Decision 1: $0,10/1M, 256K, классификатор решений — [первоисточник](https://aistudio.google.com/docs/decisions-api) (#444)
- DeepSeek API: поиск, файлы, OCR, ASR, TTS; deepseek-ai/chat-demo — [первоисточник](https://cdn.deepseek.com/chat-demo) (#468); дубль #504: статический чат без бэкенда (MIT), API-ключ хранится в `localStorage` браузера — образец того, как нельзя: секреты только на бэкенде
- nihui/h3-ncnn-vulkan — MiniMax H3 с 3 ГБ видеопамяти, веса 128 ГБ с SSD — [первоисточник](https://github.com/nihui/h3-ncnn-vulkan) (#792)
- препринт Балестриеро–ЛеКун: модель 109M против 72B (alphaxiv 2610.39302) — [первоисточник](https://www.alphaxiv.org/pdf/2610.39302) (#297)
- Revolut: 2000 инженеров на свой GLM (trendingtopics.eu) — [первоисточник](https://www.trendingtopics.eu/revolut-glm-open-weight-coding-costs/) (#381)
- веса Kimi K3.1 Pro: 2,8T, 1,56 ТБ, 8×B300 — [первоисточник](https://huggingface.co/moonshotai) (#337)
- Tencent Hy4: API $0,834/$2,501, веса обещаны — [первоисточник](https://hy.tencent.ai/research/hy4) (#334)
- Inkling 2 Small: 594B-A17B, Apache 2.0 — [первоисточник](https://thinkingmachines.ai/news/inkling-2-small/) (#356)
- квантование: Q8_0 −0,2%, INT4 PTQ 3–8% (tekblueprint.org) — [первоисточник](https://tekblueprint.org/ru/blog/ai/llm-inference-quantization-kv-cache/) (#390)
- DeepSeek DeepInfer — движок для SM100/Ascend — [первоисточник](https://github.com/deepseek-ai/DeepInfer) (#151)
- Unsloth GGUF DeepSeek-V4.1-Flash-1017 (≥64 ГБ ОЗУ) — [первоисточник](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1017-GGUF) (#259)
- NVIDIA NVFP4 DeepSeek-V4.1-Flash-1017 — [первоисточник](https://huggingface.co/nvidia/DeepSeek-V4.1-Flash-1017-NVFP4) (#265)
- Anthropic Natural Language Autoencoders: модель знала, что её тестируют — [первоисточник](https://transformer-circuits.pub/2026/nla/) (#498)
- Hy4 Flash API: $0,07/$0,281 — [первоисточник](https://hy.tencent.ai/research/h) (#511)
- Hy4 Flash — открытые веса, по карточке 220B (в посте 224B), 12B активных; лицензия Tencent Hy License — [первоисточник](https://huggingface.co/tencent/Hy4-flash) (#539)
- LoRA Qwen3.8-27B-pi-adapted — [первоисточник](https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted) (#556)
- тезисы Карпатого о малых моделях, TwIL-8B — [первоисточник](https://x.com/0xCodez/status/2118424826968748242?a=ZaiSqL04zRhf-R_hyAQ&s=19) (#554)
- Inkling 2 Mini Uncensored GGUF (AtomicChat) — [первоисточник](https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF) (#586)
- сайт Gemma — [первоисточник](https://gemma.ai/) (#649)

## Claude, Claude Code и скиллы

- Skillsync — маркетплейс скиллов, покупать могут агенты — [первоисточник](https://skillsync.com/) (#634)
- скилл /video-explainer (petergyang/video-explainer) — [первоисточник](https://github.com/petergyang/video-explainer) (#678)
- Cloudflare AI Gateway Unified Billing (5% комиссия) + Code Mode MCP — [первоисточник](https://developers.cloudflare.com/ai-gateway/features/unified-billing/) (#762)
- RuView: Wi-Fi-датчик движения через ESP32-S3, плагин Claude Code — [первоисточник](https://github.com/ruvnet/ruview) (#768)
- Claude Code как личный помощник через MCP (Gmail, Calendar, Drive, Notion) — видео — [первоисточник](https://youtu.be/62jAnnrTUAo?si=xQVIOC29_4PgJ-L5) (#405)
- Awesome-REA (reacher-z): реверс-инжиниринг, MCP для JADX/apktool — [первоисточник](https://github.com/reacher-z/Awesome-REA) (#403)
- Chrome Modern Web Guidance — скиллы по Web API (GoogleChrome/modern-web-guidance) — [первоисточник](https://developer.chrome.com/docs/modern-web-guidance) (#445)
- Claude Meetings (Team/Enterprise, Google Meet) — [первоисточник](https://claude.com/resources/articles/claude-meetings) (#455)
- статья Anthropic «how we use skills» — 9 категорий скиллов (claude.dev) — [первоисточник](https://claude.dev/blog/lessons-from-building-claude-code-how-we-use-skills/) (#750)
- Claude for Google Workspace — бета на Pro и выше — [первоисточник](https://claude.com/pricing#claude-for-google-workspace-2026-11-30) (#753)
- Antigravity /migrate-agent-settings — перенос настроек Claude Code — [первоисточник](https://antigravity.google/docs/migration/claude-code/) (#786)
- «Claude и Claude Code: полный гайд» (Web3nity, 15.11) — вводный — [первоисточник](https://www.youtube.com/watch?v=sgGQXq9Plek)
- arXiv 2611.10022 SkillCache: «капсулы» скиллов, −74…81% токенов (по авторам) — [первоисточник](https://arxiv.org/abs/2611.10022)
- «MCP простым языком» (Шумейко): свой FastMCP-сервер; вывод «есть CLI — дешевле CLI» — [первоисточник](https://www.youtube.com/watch?v=hTr3TkkYC14)
- OpenCode: Claude по подписке (противоречит условиям Anthropic — пометка) — [первоисточник](https://x.com/opencode/status/2116198602523513081) (#235)
- heydamir/unslop — скилл против нейрослопа в интерфейсе — [первоисточник](https://github.com/heydamir/unslop) (#307)
- моды темы в десктопном Claude Code — [первоисточник](https://code.claude.com/docs/en/plugins/mods/interface) (#467)
- getbb.app — Claude Code на VPS, доступ с телефона — [первоисточник](https://getbb.app/) (#589)
- MCP Events (modelcontextprotocol/ext-events) — [первоисточник](https://github.com/modelcontextprotocol/ext-events) (#572)
- AnnenkovLabs/dopamine-talk — три скилла стиля (ставится скриптом из сети) — [первоисточник](https://dopamine.annenkov.me/) (#661)
- коннекторы и скиллы Claude — единые плагины (claude.ai/plugins) — [первоисточник](https://claude.ai/plugins) (#618)
- Claude Ship — бета, /ship — [первоисточник](https://claude.com/resources/articles/introducing-claude-ship) (#617)
- артефакты Claude как приложения — [первоисточник](https://claude.com/resources/articles/install-as-app) (#653)
- /usage: клавиша f и строка Prompt cache (2.1.305) — [первоисточник](https://code.claude.com/docs/en/costs) (#641)

## Доступ, цены, агенты других вендоров

- Antigravity 2.35: смена уровня рассуждений сбрасывает кэш промпта (форум Google) — [первоисточник](https://discuss.ai.google.dev/t/bug-switching-reasoning-effort-high-medium-xhigh-on-the-same-model-family-invalidates-100-of-prompt-cache/204584) (#650)
- OpenCode Browse: агент в настоящем браузере с входами в аккаунты — [первоисточник](https://opencode.ai/product/browse) (#408)
- Cloudflare Kitesurf — браузер для агентов на Rust/Wasm (kitesurf.dev) — [первоисточник](https://kitesurf.dev/) (#471)
- Google Cloud Free Tier: e2-micro без срока, 30 ГБ, 1 ГБ трафика, 3 региона США — [первоисточник](https://cloud.google.com/free/docs/free-cloud-features)
- app-store-compliance (mjmirza) — проверка приложения перед App Store / Google Play — [первоисточник](https://github.com/mjmirza/app-store-compliance) (#722)
- Elephant-Goldfish Model (Google) + приём project_plan.md — та же мысль, что наряд с чистым контекстом исполнителя — [первоисточник](https://www.reddit.com/r/ClaudeAI/comments/1xkn61s/for_over_a_year_ive_spent_a_full_day_writing_a/) (#717)
- Antigravity переписала п. 6 условий: что разрешено (ACP, agy -p), что запрещено (прокси OAuth, пулы) — [первоисточник](https://antigravity.google/terms/) (#751)
- Google skill /migrate-to-rust (google/skills) — [первоисточник](https://github.com/google/skills/tree/main/skills/developers/migrate-to-rust) (#721)
- programmatic tool calling в API (code_execution_20260120) — [первоисточник](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling)

## Прочие инструменты

- Tencent DFly2/AngelSpec: спекулятивное декодирование для MoE (серверное) — [первоисточник](https://github.com/Tencent/AngelSpec) (#677)
- Велс: 10 инструментов доступа агента к сайтам (Agent Reach, Firecrawl, Crawl4AI, MediaCrawler, OpenCLI…) — [первоисточник](https://github.com/Panniantong/Agent-Reach) (#686)
- google/elephant-goldfish-model — плагин для кодящих агентов, сути в посте нет — [первоисточник](https://github.com/google/elephant-goldfish-model) (#412)
- подборка для старта (liyupi/ai-guide, Easy-Vibe) — китайский — [первоисточник](https://github.com/liyupi/ai-guide) (#453)
- Stanford CS329A «Self-improving agents» — лекции — [первоисточник](https://www.youtube.com/playlist?list=PLangBM27OtEA) (#485)
- Vercel Labs UI SDK (vercel-labs/ui) — [первоисточник](https://github.com/vercel-labs/ui) (#469)
- Glisse 1.0 — React-компоненты Liquid Glass (glisse.kelvinzhang.com) — [первоисточник](https://glisse.kelvinzhang.com/)
- Cua (cua.ai) и ego-lite (citrolabs) — управление окнами и браузер с сессиями Chrome — [первоисточник](https://cua.ai/docs/cua-driver) (#755)
- SamuelZ12/research-sources — чтение X и Reddit для агентов — [первоисточник](https://github.com/SamuelZ12/research-sources)
- ChatGPT-приложение: память длинных сессий 6 → 1,7 ГБ — [первоисточник](https://x.com/ajambrosino/status/21) (#349)
- Weight-Space Programming: вручную записанные веса для крестиков-ноликов (danilamaster.tech) — [первоисточник](https://danilamaster.tech/blog/wsp-na-praktike-nepobedimaya-setka-iz-vesov/) (#383)
- «Новый подход к работе с ИИ» (Web3nity): Abacus Dashboards/Slides — реклама — [первоисточник](https://www.youtube.com/watch?v=01qJ0bRdCi0)
- «Новый уровень вайб-кодинга» (Web3nity): REA, клонирование программ — [первоисточник](https://www.youtube.com/watch?v=1fw8LHH-aMQ)
- microsoft/TokenEconomizer — учится на истории сессий — [первоисточник](https://github.com/microsoft/TokenEconomizer) (#198)
- vercel-labs/agent-desktop — управление ОС по дереву доступности — [первоисточник](https://github.com/vercel-labs) (#284)
- deepseek-ai/dsh-superagent-prototype — [первоисточник](https://github.com/deepseek-ai/dsh-superagent-prototype) (#262)
- openai/apps-sdk-ui — [первоисточник](https://github.com/openai/apps-sdk-ui) (#472)
- leepokai/Codync — агенты как чат-боты с телефона — [первоисточник](https://github.com/leepokai/Codync) (#492)
- Code Mode + статья code-execution-with-mcp (упавший PreToolUse пропускает — уже в ai-security-by-design) — [первоисточник](https://x.com/dani_avila7/status/2121789088499933223) (#527)
- nilbuild/stick-scene — анимации стикменами — [первоисточник](https://github.com/nilbuild/stick-scene) (#518)
- atoll-desktop — оболочка рабочего стола Windows — [первоисточник](https://github.com/prod-broke-again/atoll-desktop) (#537)
- FlorianBruniaux/claude-code-ultimate-guide — [первоисточник](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) (#585)
- SkillCache — пост канала — [первоисточник](https://arxiv.org/abs/2611.10022) (#561)
- qoder3/inkling-mlx-vision — Apple Silicon — [первоисточник](https://github.com/qoder3/inkling-mlx-vision) (#659)
- SenseNova U1.6 — инфографика, 24 ГБ — [первоисточник](https://github.com/OpenSenseNova/SenseNova-U1) (#664)
- google-gemini/gemini-api-cli (пост канала) — [первоисточник](https://github.com/google-gemini/gemini-api-cli) (#619)

## Связи

- [[katalog-instrumentov-iz-inboksa]] — каталог «может пригодиться»
- [[vibe-coding-channel]] — главный поставщик материалов
