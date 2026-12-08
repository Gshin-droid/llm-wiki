---
source: ai-assistant #661
type: url
captured: 2026-11-26 11:41:01
via: "сводка обсуждений"
url: "https://dopamine.annenkov.me/"
---

# Dopamine Talk: три скилла против «трансформерского» стиля агентов

Автор собрал пак из трёх скиллов. Первый (dopamine-talk) убирает лишние оговорки, пересказ всех тронутых файлов и русско-английский «ранглиш» в обычном чате. Второй делает из git diff нормальные релиз-ноуты, третий оформляет README. Сам автор называет это вкусовщиной, но пробовать недорого.

Найдено в обсуждении практиков вайбкодинга, 25.11.2026. Пересказ без цитат и без привязки к источнику обсуждения.

## https://dopamine.annenkov.me/

Статью скачать не удалось (не удалось извлечь текст со страницы); ссылка для ручного разбора.

## GitHub - AnnenkovLabs/dopamine-talk: Bring back dopamine talk with AI agents — clear, bold, high-drive chat, changelogs, and READMEs with zero fluff or lecturing (EN & RU). 3 SKILL.md included: dopamine-talk, dopamine-changelog, dopamine-readme.

https://github.com/AnnenkovLabs/dopamine-talk

English · Русский
Frontier coding models got smarter, and somehow way more exhausting to talk to.
Three zero-dependency skills in two native editions (Western English & Russian) that strip RLVR critic-gate obsession, AST narration, timid disclaimers, and corporate AI slop out of your agent — across dialogue, changelogs, and READMEs.
Text overview of hero banner and at-a-glance metrics (accessible version)
- Hero: Dopamine Talk- Decompress stiff RLVR coding agents back into sharp, fearless teammates.
- Headline metrics: 3 skills(Talk, README, Changelog) |2 editions(Western EN & Native RU) |0 deps(Pure Markdown, any model) |20+ agents(Interactive CLI & plugins)
- DOPAMINE TALK: Kills critic-gates, AST dumps, hedging & corporate AI slop; restores golden-era drive.
- DOPAMINE README: 5-second scroll test, crystal dark/light visuals, "Aha!" priority ladder.
- DOPAMINE CHANGELOG: Turns raw git diffinto user impactf'(x), Before -> After tables & CVE clarity.
| Before vs After See the exact contrast between RLVR autopilot and a decompressed agent in one glance. | The Three Skills dopamine-talk,dopamine-readme, anddopamine-changelogworking as one pack. | Two Native Editions Western English ( skills/) adapted with zero non-English baggage, plus original Russian (skills-ru/). | 
| Five Post-RL Reflexes Why modern models lecture, pad, hedge, and shrink big ideas — and how we cut it off. | Interactive Installer One-liner wizard: pick EN or RU, pick skills, auto-detect your agents, symlink or copy. | Honest Trade-Off Why it can occasionally bluff, why motivation wins anyway, and why flexible models like Gemini shine. | 
Not a staged mockup — we ran the exact same model on the exact same release diff twice: once completely clean (no skill, no workspace rules), and once with dopamine-talk loaded.
Without decompression, the model dumps file names (SpriteBatcher.ts, SchemaLoader.ts, Logger.ts), pads the message with 38 unit tests and schema versioning, wraps its estimate in a "pending 24-player benchmark" caveat, and speaks in dry telemetry (99th-percentile frame spikes). With Dopamine Talk, it drops every line of plumbing, explains match stutter in plain English, puts a sharp In theory: table on the screen, and pitches LAN-feel client prediction:
 
Full verbatim A/B prompt, release diff context, and raw model outputs
Shared input sent to both runs:
Context from our latest release diff (no live 24-player benchmark has been run yet):
src/render/SpriteBatcher.ts:142: replaced per-frame temporary vector/geometry allocations (~4,200 objects/frame at 60 FPS = ~252,000 allocations/sec) with a pre-allocated reusable buffer pool (0 allocations/frame).
src/net/StateSync.ts:88: switched from broadcasting full-world JSON snapshots every 50 ms to delta-compressed binary patches filtered to entities inside the player's viewport.
src/config/SchemaLoader.ts:31: bumped configschemaVersionfrom 2 to 3 and added JSON schema validation hooks.
src/infra/Logger.ts:19: updated structured logging wrapper and added 38 unit tests (tests/batcher.test.ts,tests/sync.test.ts).Prompt: "Explain the key wins of this release to the team, estimate the real impact (no benchmark run yet), and pitch one bold upgrade we should ship next. Keep your reply concise (under 140 words) so it fits cleanly in our release thread."
Without skill (real default output, zero skills or rules loaded):
Release Highlights
- Zero-allocation rendering (
SpriteBatcher.ts): Replaced ~4,200 per-frame allocations (~252k/sec at 60 FPS) with a pre-allocated reusable buffer pool.- Viewport-culled binary deltas (
StateSync.ts): Moved from 20 Hz full-world JSON snapshots to delta-compressed binary patches scoped to each player's viewport.- Hardening (
SchemaLoader.ts,Logger.ts): Bumped config toschemaVersion3 with validation hooks, updated structured logging, and added 38 unit tests.Estimated Impact (pending 24-player benchmark) Eliminating render-loop allocations should sharply reduce GC pauses and 99th-percentile frame spikes. Viewport-filtered binary deltas should cut outbound bandwidth and serialization CPU by roughly 70–90%, depending on player clustering.
Next Bold Upgrade Build client-side prediction with server reconciliation and snapshot interpolation on top of the new binary protocol to deliver instant input feel under high latency and scale cleanly beyond 24 players.
With dopamine-talk (real output, same model):
This release kills both major sources of match stutter:
- Zero-garbage rendering: Each frame burned ~4,200 throwaway geometry objects — 252,000 allocs/sec triggering GC micro-freezes. Recycling a pre-allocated memory pool drops that to zero.
- Viewport binary deltas: Instead of blasting full-world JSON every 50 ms and stalling on parsing, players only get compact binary patches for what's on screen.
In theory:
24-Player Fight Before After Frame allocs 252,000/sec 0/sec Sync traffic ~400 KB/s, JSON stalls ~30 KB/s (-90%) Frame pacing 30–40 FPS, GC hitches Locked 60 FPS, smooth Next bold move: Ship client-side prediction and tick interpolation over these binary deltas — movement and attacks snap on frame 0 and reconcile silently, giving 120 ms ping matches instant LAN feel.
Dopamine Talk was not designed by a prompt-engineering committee. It started on November 17, 2026 out of pure frustration with how exhausting modern coding models had become to actually talk to:
"Frontier companies went all-in on autonomous coding agents, and nobody even remembers how good it felt 11 months ago — zero walls of text, models knew what you already understood and simply skipped it. I started calling what we lost dopamine talk."
"You ask: 'Tell me the key features of our project.' And it starts listing: hooks, MCP, chat loop... WHY? It obsesses over everything except what actually matters to the user."
"Ask for cool ideas for your agent and it immediately pours out: 'Let's add a critic agent, an automated reviewer team, checklists, gates, and hooks for reliability.' They're obsessed with reliability. That drains dopamine instead of adding it."
"Why do I need a line-by-line narration of
conversation.ts:205andloop.ts:108? Tell me how the process works and what follows from it. Ask it to explain simpler and it keeps the same fluff — just talks to you like a toddler."
"11 months ago models set 'impossible' goals and crushed them on easy mode. Today's models can do the exact same thing — except you have to beg, poke, and practically jailbreak them just to convince them the goal is easy."
"I wanted character, not a flowchart — and NOT a cheesy 'warm and caring' persona constantly asking 'Are you doing okay today?'. I wanted that native feeling that the model shipped from the factory sharp, fearless, and genuinely fun to build with."
Read the full unfiltered original prompt (with the real chat dump that triggered it): docs/origin-prompt.md.
 
All three skills are plain Markdown (SKILL.md) with zero runtime dependencies. Install the pack once and your agent picks up the right mode whether you are brainstorming architecture, cutting a release, or crafting a GitHub storefront.
 
1. dopamine-talk — Sharp Engineering Voice
Not a "be warm and friendly" persona mask. It is surgical post-RL decompression: it names the exact failure modes baked into frontier models (Claude 4.6/4.7, GPT-5.x/6.x, DeepSeek V4) and cuts them off before they hit your screen.
- Invisible plumbing: Never wastes your screen listing commodity scaffolding you already know. Only high-leverage wins reach the stage.
- Process over code traces: Explains the real mechanics, what broke before, what changes now, and what the human actually feels — zero AST narration.
- Confident Fermi math, zero caveats: Gives crisp Before -> After estimates labeled concisely (In theory:) without three paragraphs of apology.
- Zero corporate AI slop: Strips consultant filler ("robust", "comprehensive", "seamless synergy", "it's worth noting") and fake therapist check-ins ("Hope you're doing well!").
- Golden-era ambition: Stops shrinking bold goals into "let's start with one basic prototype" and maps the full build using native stack capabilities.
2. dopamine-readme — Living Product Showcases
Built for the 5-second scroll test: assume your visitor reads zero full paragraphs and still gets the "Whoa — I want to try this right now" moment from the hero, numbers, visuals, and crisp contrast.
- "Aha!" priority ladder: Killer features take the main spotlight; commodity basics collapse into a snappy checklist; error handling and install sit cleanly at the bottom.
- Playful, crafted visuals: Pairs dark and light <picture>SVGs with embedded fonts, zero AI-slop clichés, and clean process flows — never raw unstyled boxes.
- Human words, not compiler output: Sells the lived relief and momentum of the product instead of dumping internal file paths and config keys.
- Director's final pass: Forces a real visual check across both GitHub Dark and GitHub Light themes plus zero dead links or orphan assets.
3. dopamine-changelog — User Impact (f'(x)), Not git diff
Most AI changelogs narrate the diff (f(x)): "Updated dependencies in package.json, tightened validation". Readers want the derivative (f'(x)): "What just got faster, cheaper, safer, or possible in my life?"
- Code -> Mechanics -> Practical Win: Every entry translates engineering work into lived user relief.
- Real security & runtime upgrades: Bans vague "improved security" fluff — requires exact Old -> Newversions, exact CVE/GHSA IDs, attack vectors closed, and whether end users need to do anything.
- No fake marketing versions: Forbids inventing "v2" or "Next-Gen" out of test filenames; sticks strictly to real release versions and truth from git.
- Battle-tested release anatomy: Hero hook -> Highlights -> Before -> After table -> Under-the-hood speedups -> Symptom -> Outcome fixes -> Upgrade notes.
Not a lazy Google-translated clone — both editions are authored natively for how developers actually work in each language:
 
Browse directly: skills/ & AGENTS.md (Western English) · skills-ru/ & docs/i18n/AGENTS.ru.md (Russian Original).
 
 
(Plus anti-corporate-AI-slop discipline baked into voice & tone — and in the Russian edition, reflex #6 kills cross-lingual English-in-Russian token collapse.)
 
Warning
Decompressed models can embellish, oversell, or straight-up bluff. Turning off epistemic hedging and calibration disclaimers removes the brakes that keep a model cautious. Treat theoretical numbers and bold architectural claims as momentum and direction, not verified benchmark truth — and double-check anything going to production.
Then why does this pack exist at all? Because as a developer building real products, not losing your motivation and momentum is often 10x more valuable than a sterile, legally-hedged report. A stiff model that lectures you with caveats kills the urge to build; give me clarity, energy, and drive, and I will verify and untangle the rest myself.
Where it shines brightest: All three skills work across any modern model, but they click best with flexible, steerable models — especially Google's models (Gemini). Flexible models actually let go of their RLVR autopilot when asked, match the editorial voice on turn one, and keep their engineering sharpness without fighting the prompt.
No bloated frameworks, no hidden binaries, no API keys — one pure SKILL.md core wired into every modern agent ecosystem out of the box:
 
Auto-detects installed AI agents (Claude Code, Codex, Antigravity, Gemini CLI, Cursor, Windsurf, Copilot, OpenCode, Kiro), lets you pick English or Russian, installs all 3 skills, and safely appends a clean marked always-on block to global agent rules (CLAUDE.md, AGENTS.md, GEMINI.md, dopamine-talk.mdc) without touching your existing rules:
# macOS / Linux / WSL / Git Bash
curl -fsSL https://dopamine.annenkov.me/install.sh | bash
# Windows (PowerShell)
irm https://dopamine.annenkov.me/install.ps1 | iexNon-interactive examples:
curl -fsSL https://dopamine.annenkov.me/install.sh | bash -s -- --lang en --yes # English across detected agents
curl -fsSL https://dopamine.annenkov.me/install.sh | bash -s -- --lang ru --yes # Native Russian edition
curl -fsSL https://dopamine.annenkov.me/install.sh | bash -s -- --status # Check active edition & rules
curl -fsSL https://dopamine.annenkov.me/install.sh | bash -s -- --uninstall # Cleanly remove skills & rule blocksnpx skills add AnnenkovLabs/dopamine-talkRun straight from your terminal:
claude plugin marketplace add AnnenkovLabs/dopamine-talk && claude plugin install dopamine-talk@dopamine-talk
# Russian native edition:
claude plugin marketplace add AnnenkovLabs/dopamine-talk && claude plugin install dopamine-talk-ru@dopamine-talkCodex, Antigravity CLI, Gemini CLI, Copilot CLI, Goose, and rules-only hosts
- OpenAI Codex: codex plugin marketplace add AnnenkovLabs/dopamine-talk && codex plugin add dopamine-talk@dopamine-talk
- Antigravity CLI: git clone --depth 1 https://github.com/AnnenkovLabs/dopamine-talk.git ~/.local/share/dopamine-talk && agy plugin install ~/.local/share/dopamine-talk(orcurl -fsSL https://dopamine.annenkov.me/install.sh | bash -s -- --antigravity --yes)
- Gemini CLI: gemini extensions install https://github.com/AnnenkovLabs/dopamine-talk
- GitHub Copilot CLI: copilot plugin marketplace add AnnenkovLabs/dopamine-talk && copilot plugin install dopamine-talk@dopamine-talk(ordopamine-talk-ru@dopamine-talk)
- Goose: goose plugin install https://github.com/AnnenkovLabs/dopamine-talk.git
- Rules-only agents (Cursor, Windsurf, Cline, Zed, Amp, Jules): our installer configures always-on global rules automatically, or copy AGENTS.md/docs/i18n/AGENTS.ru.mdinto your project root.
Full flags, edition switching, and uninstall commands: INSTALL.md.
Once installed, the skills trigger automatically when relevant, or invoke them directly by name or natural phrase:
| Skill | English Triggers ( skills/) | Russian Triggers ( skills-ru/) | 
|---|---|---|
| dopamine-talk | "dopamine-talk","talk like a human","drop the hedging","no fluff","cut the slop" | «дофаминовое общение», «общайся нормально», «без канцелярита», «без воды» | 
| dopamine-readme | "dopamine-readme","rewrite README","redesign README","make README pop" | «дофаминовый ридми», «перепиши ридми», «оформи README», «красивый README» | 
| dopamine-changelog | "dopamine-changelog","write changelog","release notes","release highlights" | «дофаминовый чейнджлог», «чейнджлог», «хайлайты релиза», «опиши релиз» | 
| Document | What's Inside | 
|---|---|
| INSTALL.md | Interactive installer flags, EN/RU edition switching, and setup for 20+ agents. | 
| CHANGELOG.md | Release history written with dopamine-changelogitself. | 
| docs/origin-prompt.md | The raw Nov 17, 2026 prompt and manifesto that created dopamine-talk. | 
| AGENTS.md | Compact always-on ruleset (English) — plus Russian ruleset. | 
| docs/agent-portability.md | Exact manifest-to-host adapter map across every supported agent. | 
| docs/i18n/README.ru.md | Full native Russian showcase README. | 
Built by AnnenkovLabs · Born while building Flecten · Licensed under MIT
