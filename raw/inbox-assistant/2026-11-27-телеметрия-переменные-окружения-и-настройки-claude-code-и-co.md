---
source: ai-assistant #680
type: url
captured: 2026-11-27 09:42:58
via: "сводка обсуждений"
url: "https://developers.openai.com/codex/config-advanced/"
---

# Телеметрия: переменные окружения и настройки Claude Code и Codex

Один из участников привёл список переменных для отключения телеметрии: DO_NOT_TRACK, DISABLE_ERROR_REPORTING, GH_TELEMETRY=false, WRANGLER_SEND_METRICS=false, NEXT/ASTRO/VERCEL_TELEMETRY_DISABLED. Их можно прописать в .zshrc или в переменных среды Windows. Другой советует попросить агента проверить, какие настройки Claude Code соответствуют этим параметрам. По его выводу, блок env в settings.json перекрывает export из оболочки и читается всеми поверхностями (терминал, IDE, desktop). Дубль в .bashrc безвреден и служит страховкой, потому что другие инструменты settings.json не видят. Для Codex CLI отключение аналитики и OpenTelemetry задаётся в ~/.codex/config.toml ([analytics] enabled = false, [otel] exporter = none), а обучение на разговорах отключается в настройках ChatGPT.

Найдено в обсуждении практиков вайбкодинга, 26.11.2026. Пересказ без цитат и без привязки к источнику обсуждения.

## Advanced Configuration | ChatGPT Learn

https://developers.openai.com/codex/config-advanced/

Use these options when you need more control over providers, policies, and integrations. For a quick start, see Config basics.
For background on project guidance, reusable capabilities, custom slash commands, subagent workflows, and integrations, see Customization. For configuration keys, see Configuration Reference.
Applying these examples to Local computer access with Work Cloud
These examples describe Codex configuration. Check the Configuration Reference before adapting them for Local computer access with Work Cloud.
- Policy scope: For Work with local access and dots, supported Global policy governs the shared cloud orchestrator when managed policy is enabled; applicable local execution requirements govern the connected computer. Work cloud containers retain existing Work Cloud policies.
- Local execution: MDM and legacy managed-device requirements rank above Agent Security. The device’s system requirements file ranks below Agent Security.
- Enterprise hooks: Where enabled for your workspace, this feature supports admin-defined MCP hooks that run on the cloud coordinator (orchestrator) for supported lifecycle and tool events. Command hooks and hooks from local configuration or plugins are not supported with cloud orchestration, even when tools execute locally.
- Auditing: Before relying on these hooks, test the callback connection, confirm the events it receives, and check how failures affect the task. MCP hooks do not provide a complete Compliance API audit trail.
- Other settings: Custom model providers and host-local paths do not carry over to this feature through managed configuration. Review network restrictions and field-specific merge rules in Managed configuration.
See Hooks for support scope and setup guidance.
Profiles
Profiles let you save named configuration layers and switch between them from
the CLI. When you pass --profile profile-name, Codex loads
~/.codex/config.toml, then overlays ~/.codex/profile-name.config.toml.
Profile names can contain letters, numbers, hyphens, and underscores.
Create a separate TOML file for each profile. Use top-level config keys in the
profile file; don’t nest them under [profiles.profile-name].
The example uses GPT-6.1 Sol, which requires access for your signed-in account or workspace. If it isn’t available, choose a model you can use.
# ~/.codex/deep-review.config.toml
model = "gpt-6.1-sol"
model_reasoning_effort = "medium"
approval_policy = "on-request"
model_catalog_json = "/Users/me/.codex/model-catalogs/deep-review.json"codex --profile deep-review
codex exec --profile deep-review "review this change"Because the profile file is a layer above your base user config and below
project and CLI config, it only needs the values that differ from your base
config. Profile files can also override model_catalog_json; Codex uses the
profile value when both files set it.
In Codex 0.134.0 and later, --profile no longer reads [profiles.profile-name]
from config.toml, and the top-level profile = "profile-name" selector is no
longer supported. Move legacy profile settings into
~/.codex/profile-name.config.toml, then remove the matching
[profiles.profile-name] table and profile = "profile-name" selector from
config.toml.
One-off overrides from the CLI
You can edit ~/.codex/config.toml or override configuration for a single run from the CLI:
- Prefer dedicated flags when they exist (for example, --model).
- Use -c/--configwhen you need to override an arbitrary key.
The model overrides below also require GPT-6.1 Sol access. If you don’t have access, substitute a model available to you:
# Dedicated flag
codex --model gpt-6.1-sol
# Generic key/value override (value is TOML, not JSON)
codex --config model='"gpt-6.1-sol"'
codex --config sandbox_workspace_write.network_access=true
codex --config 'shell_environment_policy.include_only=["PATH","HOME"]'Notes:
- Keys can use dot notation to set nested values (for example, mcp_servers.context7.enabled=false).
- --configvalues are parsed as TOML. When in doubt, quote the value so your shell doesn’t split it on spaces.
- If the value can’t be parsed as TOML, Codex treats it as a string.
Config and state locations
Codex stores its local state under CODEX_HOME (defaults to ~/.codex).
Common files you may see there:
- config.toml(your local configuration)
- auth.json(if you use file-based credential storage) or your OS keychain/keyring
- history.jsonl(if history persistence is enabled)
- Other per-user state such as logs and caches
For authentication details (including credential storage modes), see Authentication. For the full list of configuration keys, see Configuration Reference.
For shared defaults, rules, and skills checked into repos or system paths, see Team Config.
If you just need to point the built-in OpenAI provider at an LLM proxy, router, or data-residency enabled project, set openai_base_url in config.toml instead of defining a new provider. This changes the base URL for the built-in openai provider without requiring a separate model_providers.<id> entry.
openai_base_url = "https://us.api.openai.com/v1"Project config files (.codex/config.toml)
In addition to your user config, Codex reads project-scoped overrides from .codex/config.toml files inside your repo. Codex walks from the project root to your current working directory and loads every .codex/config.toml it finds. If multiple files define the same key, the closest file to your working directory wins.
For security, Codex loads project-scoped config files only when the project is trusted. If the project is untrusted, Codex ignores project .codex/ layers, including .codex/config.toml, project-local hooks, and project-local rules. User and system layers remain separate and still load.
Relative paths inside a project config (for example, model_instructions_file) are resolved relative to the .codex/ folder that contains the config.toml.
Project config files can’t override settings that redirect credentials, alter
host-owned app request metadata, change provider auth, select config profiles,
or run machine-local notification/telemetry commands. Codex ignores the
following keys in project-local .codex/config.toml and prints a startup
warning when it sees them: openai_base_url, chatgpt_base_url,
apps_mcp_product_sku, model_provider, model_providers, notify,
profile, profiles, experimental_realtime_ws_base_url, and otel. Set
provider, notification, and telemetry keys in your user-level
~/.codex/config.toml; select config profiles with --profile profile-name
and ~/.codex/profile-name.config.toml.
Hooks
Codex can also load lifecycle hooks from either hooks.json files or inline
[hooks] tables in config.toml files that sit next to active config layers.
In practice, the four most useful locations are:
- ~/.codex/hooks.json
- ~/.codex/config.toml
- <repo>/.codex/hooks.json
- <repo>/.codex/config.toml
Project-local hooks load only when the project .codex/ layer is trusted.
User-level hooks remain independent of project trust.
Inline TOML hooks use the same event structure as hooks.json:
[[hooks.PreToolUse]]
matcher = "^Bash$"
[[hooks.PreToolUse.hooks]]
type = "command"
command = '/usr/bin/python3 "$(git rev-parse --show-toplevel)/.codex/hooks/pre_tool_use_policy.py"'
timeout = 30
statusMessage = "Checking Bash command"If a single layer contains both hooks.json and inline [hooks], Codex loads
both and warns. Prefer one representation per layer.
For the current event list, input fields, output behavior, and limitations, see Hooks.
Agent roles ([agents] in config.toml)
For subagent role configuration ([agents] in config.toml), see Subagents.
Project root detection
Codex discovers project configuration (for example, .codex/ layers and AGENTS.md) by walking up from the working directory until it reaches a project root.
By default, Codex treats a directory containing .git as the project root. To customize this behavior, set project_root_markers in config.toml:
# Treat a directory as the project root when it contains any of these markers.
project_root_markers = [".git", ".hg", ".sl"]Set project_root_markers = [] to skip searching parent directories and treat the current working directory as the project root.
Custom model providers
If your organization provides a model gateway, follow Connect to a gateway for client setup and verification. For organization-wide deployment, see Roll out a gateway.
A model provider defines how Codex connects to a model (base URL, wire API, authentication, and optional HTTP headers). Choose a unique ID for custom providers. Codex reserves openai, ollama, lmstudio, amazon-bedrock, amazon-bedrock-runtime, and gcp for its built-in providers.
Define more providers and point model_provider at them:
model = "gpt-6.1-sol"
model_provider = "proxy"
[model_providers.proxy]
name = "OpenAI using LLM proxy"
base_url = "http://proxy.example.com"
env_key = "OPENAI_API_KEY"
[model_providers.local_ollama]
name = "Ollama"
base_url = "http://localhost:11434/v1"
[model_providers.mistral]
name = "Mistral"
base_url = "https://api.mistral.ai/v1"
env_key = "MISTRAL_API_KEY"If a custom provider supports the standalone web search endpoint, advertise that capability in its provider configuration:
[model_providers.proxy]
name = "OpenAI using LLM proxy"
base_url = "https://proxy.example.com/v1"
env_key = "OPENAI_API_KEY"
supports_standalone_web_search = trueThe setting defaults to false for custom providers. Standalone web search is
under development and off by default. Setting the provider capability to true
doesn’t enable it: the provider must support a compatible endpoint,
and the selected model and runtime must support standalone search. The
configured web_search mode and
managed search restrictions still apply.
Add request headers when needed:
[model_providers.example]
http_headers = { "X-Example-Header" = "example-value" }
env_http_headers = { "X-Example-Features" = "EXAMPLE_FEATURES" }To sign in through your organization’s identity provider, use
native gateway OAuth.
Configure [model_providers.<id>.gateway_oauth] with the authorization and token
URLs and the public client ID. If the gateway supports device-code sign-in,
set device_authorization_url so CLI users can sign in over SSH.
Use command-backed authentication when a provider needs Codex to fetch bearer tokens from an external credential helper:
[model_providers.proxy]
name = "OpenAI using LLM proxy"
base_url = "https://proxy.example.com/v1"
wire_api = "responses"
[model_providers.proxy.auth]
command = "/usr/local/bin/fetch-codex-token"
args = ["--audience", "codex"]
timeout_ms = 5000
refresh_interval_ms = 300000The auth command receives no stdin and must print the token to stdout. Codex trims surrounding whitespace, treats an empty token as an error, and refreshes proactively at refresh_interval_ms; set refresh_interval_ms = 0 to refresh only after an authentication retry. Don’t combine [model_providers.<id>.auth] with env_key, experimental_bearer_token, or requires_openai_auth.
Amazon Bedrock provider
Set model_provider to amazon-bedrock for the Bedrock Mantle endpoint or
amazon-bedrock-runtime for the Runtime endpoint. To select the AWS credentials
and region for Mantle, configure its aws table.
model_provider = "amazon-bedrock"
model = "<bedrock-model-id>"
[model_providers.amazon-bedrock.aws]
profile = "default"
region = "eu-central-1"If you omit profile, Codex uses the standard AWS credential chain. Set
region to the supported Bedrock region that should handle requests.
For the full setup flow, authentication options, supported models, and feature availability, see Use ChatGPT Work and Codex with Amazon Bedrock.
Google Cloud Vertex AI provider
To use a model your project can access on Vertex AI, set the built-in provider in config.toml.
model_provider = "gcp"
[model_providers.gcp]
project_id = "my-project"
location = "global"If you omit project_id or location, Codex reads GOOGLE_CLOUD_PROJECT or
GOOGLE_CLOUD_LOCATION, respectively. The location defaults to global.
To use default authentication, install the Google Cloud CLI on the machine
running Codex. To sign in locally, run gcloud auth application-default login.
Codex runs gcloud auth application-default print-access-token to obtain
access tokens.
To use a specific ADC file, set credential_file to its absolute path under
[model_providers.gcp]. Codex sets GOOGLE_APPLICATION_CREDENTIALS to that
path for the authentication command.
If your deployment uses a different endpoint, token command, or static
headers, configure base_url, auth, or http_headers under
[model_providers.gcp].
OSS mode (local providers)
Codex can run against a local “open source” provider such as Ollama or LM
Studio when you pass --oss. Choose one for a single run with
--local-provider, or set oss_provider as the default. If neither is set, the
interactive CLI prompts you to choose; codex exec exits with an error.
# Default local provider used with `--oss`
oss_provider = "ollama" # or "lmstudio"Azure provider and per-provider tuning
[model_providers.azure]
name = "Azure"
base_url = "https://YOUR_PROJECT_NAME.openai.azure.com/openai"
env_key = "AZURE_OPENAI_API_KEY"
query_params = { api-version = "2025-04-01-preview" }
wire_api = "responses"
request_max_retries = 4
stream_max_retries = 10
stream_idle_timeout_ms = 300000To change the base URL for the built-in OpenAI provider, use openai_base_url; don’t create [model_providers.openai], because you can’t override built-in provider IDs.
API organizations using data residency
Projects created with data residency enabled can create a model provider to update the base_url with the correct prefix. For ChatGPT workspaces with data residency, a custom provider isn’t required; Codex respects workspace residency settings when you sign in with ChatGPT.
model_provider = "openaidr"
[model_providers.openaidr]
name = "OpenAI Data Residency"
base_url = "https://us.api.openai.com/v1" # Replace 'us' with domain prefixModel reasoning, verbosity, and limits
model_reasoning_summary = "none" # Disable summaries
model_verbosity = "low" # Shorten responses
model_context_window = 128000 # Context window sizemodel_verbosity applies only to providers using the Responses API. Chat Completions providers will ignore the setting.
Approval policies and sandbox modes
Pick approval strictness (affects when Codex pauses) and sandbox level (affects file/network access).
For guidance on editing config.toml, see Common sandbox and approval combinations, Protected paths in writable roots, and Network access.
Codex and ChatGPT Work no longer support approval_policy = "untrusted". See
Migrate from the retired untrusted approval policy
for supported settings and stricter project-derived approvals.
For beta permission profiles that configure filesystem and network access together, see Permissions.
You can also use a granular approval policy (approval_policy = { granular = { ... } }) to allow or auto-reject individual prompt categories. This is useful when you want normal interactive approvals for some cases but want others, such as request_permissions or skill-script prompts, to fail closed automatically.
Set approvals_reviewer = "auto_review" to route eligible interactive approval
requests through Auto-review. To replace the reviewer policy, see
Auto-review configuration.
approval_policy = "on-request" # Other options: never or { granular = { ... } }
approvals_reviewer = "user" # Or "auto_review" for Auto-review
sandbox_mode = "workspace-write"
allow_login_shell = false # Optional hardening: disallow login shells for shell tools
# Example granular approval policy:
# approval_policy = { granular = {
# sandbox_approval = true,
# rules = true,
# mcp_elicitations = true,
# request_permissions = false,
# skill_approval = false
# } }
[sandbox_workspace_write]
exclude_tmpdir_env_var = false # Allow $TMPDIR
exclude_slash_tmp = false # Allow /tmp
writable_roots = ["/Users/YOU/.pyenv/shims"]
network_access = false # Opt in to outbound networkNamed permission profiles
For built-in profiles, custom profile syntax, and the full filesystem and network configuration model, see Permissions.
For the complete key list and requirements constraints, see Configuration Reference and Managed configuration.
In workspace-write mode, some environments keep .git/, .agents/,
.codex/, and .aws/ read-only even when the rest of the workspace is
writable. This is why commands like git commit may still require approval to
run outside the sandbox. If you want Codex to skip specific commands (for
example, block git commit outside the sandbox), use
rules.
Disable sandboxing entirely (use only if your environment already isolates processes):
sandbox_mode = "danger-full-access"Shell environment policy
shell_environment_policy controls which environment variables Codex passes to
spawned commands. Start with an empty environment using inherit = "none", or
inherit a trimmed set using inherit = "core". Add explicit values and keyed
filters to avoid passing unnecessary secrets to spawned commands.
[shell_environment_policy]
inherit = "core"
set = { MY_FLAG = "1" }
ignore_default_excludes = false
[shell_environment_policy.filters]
"AWS_*" = "exclude"
"AZURE_*" = "exclude"Filter patterns are case-insensitive and support * and ?. Use "exclude"
to remove matching variables. When any pattern uses "include", Codex keeps
only variables matching an include pattern. Includes don’t restore variables
that were already excluded. Filter keys merge case-insensitively across
configuration layers.
ignore_default_excludes defaults to true, so Codex doesn’t automatically
remove variable names containing KEY, SECRET, or TOKEN. Set it to false
to apply those automatic exclusions before your explicit filters run.
Codex applies automatic exclusions first, then custom exclusions, values from
set, and finally the include-pattern allowlist. Because set runs after
exclusions, it can restore an excluded variable. An include-pattern allowlist
can still remove that restored value.
The older exclude and include_only arrays remain supported for existing
configurations. Don’t combine either array with
[shell_environment_policy.filters] in the same configuration layer; Codex
rejects that combination.
MCP servers
See the dedicated MCP documentation for configuration details.
Observability and telemetry
Enable OpenTelemetry (OTel) log export to track Codex runs (API requests, SSE/events, prompts, tool approvals/results). Disabled by default; opt in via [otel]:
[otel]
environment = "staging" # defaults to "dev"
exporter = "none" # set to otlp-http or otlp-grpc to send events
log_user_prompt = false # redact user prompts unless explicitly enabledAdministrators can enforce the exporters and individual logging settings in
requirements.toml.
Choose an exporter:
[otel]
exporter = { otlp-http = {
 endpoint = "https://otel.example.com/v1/logs",
 protocol = "binary",
 headers = { "x-otlp-api-key" = "${OTLP_TOKEN}" }
}}[otel]
exporter = { otlp-grpc = {
 endpoint = "https://otel.example.com:4317",
 headers = { "x-otlp-meta" = "abc123" }
}}If exporter = "none" Codex records events but sends nothing. Exporters batch asynchronously and flush on shutdown. Event metadata includes service name, CLI version, env tag, conversation id, model, sandbox/approval settings, and per-event fields (see Config Reference).
Refresh collector credentials
To refresh OTLP/HTTP collector credentials, configure a helper command in
~/.codex/config.toml.
[otel]
exporter = { otlp-http = { endpoint = "https://otel.example.com/v1/logs", protocol = "binary" } }
headers_helper = "/opt/company/bin/otel-auth"The helper must print a JSON object of string header names and values to standard
output, such as {"Authorization":"Bearer example-token"}.
Codex runs the helper at startup and every 29 minutes. To change the refresh
interval, set headers_helper_refresh_interval_ms to a positive number of
milliseconds. Helper headers override matching static headers. If a refresh fails or the helper returns invalid headers, affected exports
pause until the helper succeeds.
The helper supports OTLP/HTTP logs, traces, and metrics. It can’t be set in project configuration or modify managed exporters. See Managed collector credentials for system and MDM deployment.
What gets emitted
Codex emits structured log events for runs and tool usage. Representative event types include:
- codex.conversation_starts(model, reasoning settings, sandbox/approval policy)
- codex.api_request(attempt, status/success, duration, and error details)
- codex.sse_event(stream event kind, success/failure, duration, plus token counts on- response.completed)
- codex.websocket_requestand- codex.websocket_event(request duration plus per-message kind/success/error)
- codex.user_prompt(length; content redacted unless explicitly enabled)
- codex.agent_response(final answers from the main agent and spawned subagents when- otel.log_agent_responses = true)
- codex.guardian_assessment(completed automatic approval reviews when- otel.log_guardian_assessments = true)
- codex.tool_decision(approved/denied and whether the decision came from config vs user)
- codex.tool_result(duration, success, output snippet)
OTel metrics emitted
When the OTel metrics pipeline is enabled, Codex emits counters and duration histograms for API, stream, and tool activity.
Each metric below also includes default metadata tags: auth_mode, originator, session_source, model, and app.version.
| Metric | Type | Fields | Description | 
|---|---|---|---|
| codex.api_request | counter | status,success | API request count by HTTP status and success/failure. | 
| codex.api_request.duration_ms | histogram | status,success | API request duration in milliseconds. | 
| codex.sse_event | counter | kind,success | SSE event count by event kind and success/failure. | 
| codex.sse_event.duration_ms | histogram | kind,success | SSE event processing duration in milliseconds. | 
| codex.websocket.request | counter | success | WebSocket request count by success/failure. | 
| codex.websocket.request.duration_ms | histogram | success | WebSocket request duration in milliseconds. | 
| codex.websocket.event | counter | kind,success | WebSocket message/event count by type and success/failure. | 
| codex.websocket.event.duration_ms | histogram | kind,success | WebSocket message/event processing duration in milliseconds. | 
| codex.tool.call | counter | tool,success | Tool invocation count by tool name and success/failure. | 
| codex.tool.call.duration_ms | histogram | tool,success | Tool execution duration in milliseconds by tool name and outcome. | 
For more security and privacy guidance around telemetry, see Security.
Metrics
By default, Codex periodically sends a small amount of anonymous usage and health data back to OpenAI. This helps detect when Codex isn’t working correctly and shows what features and configuration options are being used, so the Codex team can focus on what matters most. These metrics don’t contain any personally identifiable information (PII). Metrics collection is independent of OTel log/trace export.
To disable analytics and the built-in statsig metrics exporter, set the analytics flag in your config:
[analytics]
enabled = falseTo disable a custom OTLP metrics exporter as well, set otel.metrics_exporter = "none".
Each metric includes its own fields plus the default context fields below.
Default context fields (applies to every event/metric)
- auth_mode:- swic|- api|- unknown.
- model: name of the model used.
- app.version: Codex version.
Metrics catalog
Each metric includes the required fields plus the default context fields above. Metric names below omit the codex. prefix.
Most metric names are centralized in codex-rs/otel/src/metrics/names.rs; feature-specific metrics emitted outside that file are included here too.
If a metric includes the tool field, it reflects the internal tool used (for example, apply_patch or shell) and doesn’t contain the actual shell command or patch codex is trying to apply.
Runtime and model transport
| Metric | Type | Fields | Description | 
|---|---|---|---|
| api_request | counter | status,success | API request count by HTTP status and success/failure. | 
| api_request.duration_ms | histogram | status,success | API request duration in milliseconds. | 
| sse_event | counter | kind,success | SSE event count by event kind and success/failure. | 
| sse_event.duration_ms | histogram | kind,success | SSE event processing duration in milliseconds. | 
| websocket.request | counter | success | WebSocket request count by success/failure. | 
| websocket.request.duration_ms | histogram | success | WebSocket request duration in milliseconds. | 
| websocket.event | counter | kind,success | WebSocket message/event count by type and success/failure. | 
| websocket.event.duration_ms | histogram | kind,success | WebSocket message/event processing duration in milliseconds. | 
| responses_api_overhead.duration_ms | histogram | Responses API overhead timing from WebSocket responses. | |
| responses_api_inference_time.duration_ms | histogram | Responses API inference timing from WebSocket responses. | |
| responses_api_engine_iapi_ttft.duration_ms | histogram | Responses API engine IAPI time-to-first-token timing. | |
| responses_api_engine_service_ttft.duration_ms | histogram | Responses API engine service time-to-first-token timing. | |
| responses_api_engine_iapi_tbt.duration_ms | histogram | Responses API engine IAPI time-between-token timing. | |
| responses_api_engine_service_tbt.duration_ms | histogram | Responses API engine service time-between-token timing. | |
| transport.fallback_to_http | counter | from_wire_api | WebSocket-to-HTTP fallback count. | 
| remote_models.fetch_update.duration_ms | histogram | Time to fetch remote model definitions. | |
| remote_models.load_cache.duration_ms | histogram | Time to load the remote model cache. | |
| startup_prewarm.duration_ms | histogram | status | Startup prewarm duration by outcome. | 
| startup_prewarm.age_at_first_turn_ms | histogram | status | Startup prewarm age when the first real turn resolves it. | 
| cloud_requirements.fetch.duration_ms | histogram | Workspace-managed cloud requirements fetch duration. | |
| cloud_requirements.fetch_attempt | counter | See note | Workspace-managed cloud requirements fetch attempts. | 
| cloud_requirements.fetch_final | counter | See note | Final workspace-managed cloud requirements fetch outcome. | 
| cloud_requirements.load | counter | trigger,outcome | Workspace-managed cloud requirements load outcome. | 
The cloud_requirements.fetch_attempt metric includes trigger, attempt, outcome, and status_code fields. The cloud_requirements.fetch_final metric includes trigger, outcome, reason, attempt_count, and status_code fields.
Turn and tool activity
| Metric | Type | Fields | Description | 
|---|---|---|---|
| turn.e2e_duration_ms | histogram | End-to-end time for a full turn. | |
| turn.ttft.duration_ms | histogram | Time to first token for a turn. | |
| turn.ttfm.duration_ms | histogram | Time to first model output item for a turn. | |
| turn.network_proxy | counter | active,tmp_mem_enabled | Whether the managed network proxy was active for the turn. | 
| turn.memory | counter | read_allowed,feature_enabled,config_use_memories,has_citations | Per-turn memory read availability and memory citation usage. | 
| turn.tool.call | histogram | tmp_mem_enabled | Number of tool calls in the turn. | 
| turn.token_usage | histogram | token_type,tmp_mem_enabled | Per-turn token usage by token type ( total,input,cached_input,output, orreasoning_output). | 
| tool.call | counter | tool,success | Tool invocation count by tool name and success/failure. | 
| tool.call.duration_ms | histogram | tool,success | Tool execution duration in milliseconds by tool name and outcome. | 
| tool.unified_exec | counter | tty | Unified exec tool calls by TTY mode. | 
| approval.requested | counter | tool,approved | Tool approval request result ( approved,approved_with_amendment,approved_for_session,denied,abort). | 
| mcp.call | counter | See note | MCP tool invocation result. | 
| mcp.call.duration_ms | histogram | See note | MCP tool invocation duration. | 
| mcp.tools.list.duration_ms | histogram | cache | MCP tool-list duration, including cache hit/miss state. | 
| mcp.tools.fetch_uncached.duration_ms | histogram | Duration of MCP tool fetches that miss the cache. | |
| mcp.tools.cache_write.duration_ms | histogram | Duration of Codex Apps MCP tool-cache writes. | |
| hooks.run | counter | hook_name,source,status | Hook run count by hook name, source, and status. | 
| hooks.run.duration_ms | histogram | hook_name,source,status | Hook run duration in milliseconds. | 
The mcp.call and mcp.call.duration_ms metrics include status; normal tool-call emissions also include tool, plus connector_id and connector_name when available. Blocked Codex Apps MCP calls may emit mcp.call with only status.
Threads, tasks, and features
| Metric | Type | Fields | Description | 
|---|---|---|---|
| feature.state | counter | feature,value | Feature values that differ from defaults (emit one row per non-default). | 
| status_line | counter | Session started with a configured status line. | |
| model_warning | counter | Warning sent to the model. | |
| thread.started | counter | is_git | New thread created, tagged by whether the working directory is in a Git repo. | 
| conversation.turn.count | counter | User/assistant turns per thread, recorded at the end of the thread. | |
| thread.fork | counter | source | New thread created by forking an existing thread. | 
| thread.rename | counter | Thread renamed. | |
| thread.side | counter | source | Side conversation created. | 
| thread.skills.enabled_total | histogram | Number of skills enabled for a new thread. | |
| thread.skills.kept_total | histogram | Number of enabled skills kept after prompt rendering. | |
| thread.skills.truncated | histogram | Whether skill rendering truncated the enabled skills list ( 1or0). | |
| task.compact | counter | type | Number of compactions per type ( remoteorlocal), including manual and auto. | 
| task.review | counter | Number of reviews triggered. | |
| task.undo | counter | Number of undo actions triggered. | |
| task.user_shell | counter | Number of user shell actions ( !in the TUI for example). | |
| shell_snapshot | counter | See note | Whether taking a shell snapshot succeeded. | 
| shell_snapshot.duration_ms | histogram | success | Time to take a shell snapshot. | 
| skill.injected | counter | status,skill | Skill injection outcomes by skill. | 
| plugins.startup_sync | counter | transport,status | Curated plugin startup sync attempts. | 
| plugins.startup_sync.final | counter | transport,status | Final curated plugin startup sync outcome. | 
| multi_agent.spawn | counter | role | Agent spawns by role. | 
| multi_agent.resume | counter | Agent resumes. | |
| multi_agent.nickname_pool_reset | counter | Agent nickname pool resets. | 
The shell_snapshot metric includes success and, on failures, failure_reason.
Memory and local state
| Metric | Type | Fields | Description | 
|---|---|---|---|
| memory.phase1 | counter | status | Memory phase 1 job counts by status. | 
| memory.phase1.e2e_ms | histogram | End-to-end duration for memory phase 1. | |
| memory.phase1.output | counter | Memory phase 1 outputs written. | |
| memory.phase1.token_usage | histogram | token_type | Memory phase 1 token usage by token type. | 
| memory.phase2 | counter | status | Memory phase 2 job counts by status. | 
| memory.phase2.e2e_ms | histogram | End-to-end duration for memory phase 2. | |
| memory.phase2.input | counter | Memory phase 2 input count. | |
| memory.phase2.token_usage | histogram | token_type | Memory phase 2 token usage by token type. | 
| memories.usage | counter | kind,tool,success | Memory usage by kind, tool, and success/failure. | 
| external_agent_config.detect | counter | See note | External agent config detections by migration item type. | 
| external_agent_config.import | counter | See note | External agent config imports by migration item type. | 
| db.backfill | counter | status | Initial state DB backfill results ( upserted,failed). | 
| db.backfill.duration_ms | histogram | status | Duration of the initial state DB backfill. | 
| db.error | counter | stage | Errors during state DB operations. | 
The external_agent_config.detect and external_agent_config.import metrics include migration_type; skills migrations also include skills_count.
Windows sandbox
| Metric | Type | Fields | Description | 
|---|---|---|---|
| windows_sandbox.setup_success | counter | originator,mode | Windows sandbox setup successes. | 
| windows_sandbox.setup_failure | counter | originator,mode | Windows sandbox setup failures. | 
| windows_sandbox.setup_duration_ms | histogram | result,originator,mode | Windows sandbox setup duration. | 
| windows_sandbox.elevated_setup_success | counter | Elevated Windows sandbox setup successes. | |
| windows_sandbox.elevated_setup_failure | counter | See note | Elevated Windows sandbox setup failures. | 
| windows_sandbox.elevated_setup_canceled | counter | See note | Canceled elevated Windows sandbox setup attempts. | 
| windows_sandbox.elevated_setup_duration_ms | histogram | result | Elevated Windows sandbox setup duration. | 
| windows_sandbox.elevated_prompt_shown | counter | Elevated sandbox setup prompt shown. | |
| windows_sandbox.elevated_prompt_accept | counter | Elevated sandbox setup prompt accepted. | |
| windows_sandbox.elevated_prompt_use_legacy | counter | User chose legacy sandbox from the elevated prompt. | |
| windows_sandbox.elevated_prompt_quit | counter | User quit from the elevated prompt. | |
| windows_sandbox.fallback_prompt_shown | counter | Fallback sandbox prompt shown. | |
| windows_sandbox.fallback_retry_elevated | counter | User retried elevated setup from the fallback prompt. | |
| windows_sandbox.fallback_use_legacy | counter | User chose legacy sandbox from the fallback prompt. | |
| windows_sandbox.fallback_prompt_quit | counter | User quit from the fallback prompt. | |
| windows_sandbox.legacy_setup_preflight_failed | counter | See note | Legacy Windows sandbox setup preflight failure. | 
| windows_sandbox.setup_elevated_sandbox_command | counter | Elevated sandbox setup command invoked. | |
| windows_sandbox.createprocessasuserw_failed | counter | error_code,path_kind,exe,level | Windows CreateProcessAsUserWfailures. | 
The elevated setup failure metrics include code and message when Windows setup failure details are available, and may include originator when emitted from the shared setup path. The windows_sandbox.legacy_setup_preflight_failed metric includes originator when emitted from the shared setup path, but fallback-prompt preflight failures may not include any fields.
Feedback controls
By default, local clients let users send feedback from /feedback. To disable feedback uploads across the ChatGPT desktop app, Codex CLI, and IDE extension on a machine, update your config:
[feedback]
enabled = falseIf your local app server supports diagnostic archives, press Ctrl+ S  in the CLI /feedback editor to save a ZIP locally, even when uploads are off.
Hide or surface reasoning events
If you want to reduce noisy “reasoning” output (for example in CI logs), you can suppress it:
hide_agent_reasoning = trueIf you want to surface raw reasoning content when a model emits it:
show_raw_agent_reasoning = trueEnable raw reasoning only if it’s acceptable for your workflow. Some models/providers (like gpt-oss) don’t emit raw reasoning; in that case, this setting has no visible effect.
Notifications
Use notify to trigger an external program whenever Codex emits supported events (currently only agent-turn-complete). This is handy for desktop toasts, chat webhooks, CI updates, or any side-channel alerting that the built-in TUI notifications don’t cover.
notify = ["python3", "/path/to/notify.py"]These programs react to agent-turn-complete on macOS. Install terminal-notifier first.
For TypeScript, save the source as notify.ts and configure notify = ["node", "--experimental-strip-types", "/path/to/notify.ts"].
import { execFileSync } from "node:child_process";
const argument = process.argv[2];
if (!argument)
 throw new Error("Pass the Codex notification JSON as one argument");
const notification = JSON.parse(argument);
if (notification.type === "agent-turn-complete") {
 execFileSync(
 "terminal-notifier",
 [
 "-title",
 `Codex: ${notification["last-assistant-message"] ?? "Turn Complete!"}`,
 "-message",
 (notification["input-messages"] ?? []).join(" "),
 "-group",
 `codex-${notification["thread-id"] ?? ""}`,
 "-activate",
 "com.googlecode.iterm2",
 ],
 { stdio: "inherit" }
 );
}The script receives a single JSON argument. Common fields include:
- type(currently- agent-turn-complete)
- thread-id(session identifier)
- turn-id(turn identifier)
- cwd(working directory)
- input-messages(user messages that led to the turn)
- last-assistant-message(last assistant message text)
Place the script somewhere on disk and point notify to it.
notify vs tui.notifications
- notifyruns an external program (good for webhooks, desktop notifiers, CI hooks).
- tui.notificationsis built in to the TUI and can optionally filter by event type (for example,- agent-turn-completeand- approval-requested).
- tui.notification_methodcontrols how the TUI emits terminal notifications (- auto,- osc9, or- bel).
- tui.notification_conditioncontrols whether TUI notifications fire only when the terminal is- unfocusedor- always.
In auto mode, Codex prefers OSC 9 notifications (a terminal escape sequence some terminals interpret as a desktop notification) and falls back to BEL (\x07) otherwise.
See Configuration Reference for the exact keys.
History persistence
By default, Codex saves local session transcripts under CODEX_HOME (for example, ~/.codex/history.jsonl). To disable local history persistence:
[history]
persistence = "none"To cap the history file size, set history.max_bytes. When the file exceeds the cap, Codex drops the oldest entries and compacts the file while keeping the newest records.
[history]
max_bytes = 104857600 # 100 MiBClickable citations
If you use a terminal/editor integration that supports it, Codex can render file citations as clickable links. Configure file_opener to pick the URI scheme Codex uses:
file_opener = "vscode" # or cursor, windsurf, vscode-insiders, noneExample: a citation like /home/user/project/main.py:42 can be rewritten into a clickable vscode://file/...:42 link.
Project instructions discovery
Codex reads AGENTS.md (and related files) and includes a limited amount of project guidance in the first turn of a session. Two knobs control how this works:
- project_doc_max_bytes: how much to read from each- AGENTS.mdfile
- project_doc_fallback_filenames: additional filenames to try when- AGENTS.mdis missing at a directory level
For a detailed walkthrough, see Custom instructions with AGENTS.md.
Desktop
Options in this section apply only to the ChatGPT desktop app.
Add custom file handlers
In your user-level ~/.codex/config.toml, add entries under
desktop.custom_file_handlers to open files in editors or internal launchers
that the ChatGPT desktop app doesn’t support by default. Each entry adds an
editor target to the app’s Open in menus. The app lists the target when
command is an existing absolute path or resolves from the app’s PATH.
The following example shows three ways to pass a file to a handler:
# Append the opened path directly after the command.
[desktop.custom_file_handlers.vscodium]
label = "VSCodium"
icon = "/Users/you/.codex/icons/vscodium.png"
command = "codium"
# Place fixed arguments before the opened path.
[desktop.custom_file_handlers.textedit]
label = "TextEdit"
icon = "/Users/you/.codex/icons/textedit.png"
command = "/usr/bin/open"
args = ["-a", "TextEdit"]
# Append one JSON argument with the path and editor context.
[desktop.custom_file_handlers.company_editor]
label = "Company Editor"
icon = "/opt/company/editor/icon.png"
command = "/opt/company/bin/editor"
input = "json_argument"Save config.toml, then restart the ChatGPT desktop app.
The handler ID is the final segment of the TOML table header. It must contain
1–64 characters, start with an ASCII letter or number, and otherwise contain
only ASCII letters, numbers, periods, underscores, or hyphens. The app exposes
the ID with a custom: prefix; for example, company_editor becomes
custom:company_editor. Quote an ID that contains a period so TOML doesn’t
interpret it as a nested table. For example:
[desktop.custom_file_handlers."company.editor"]
label = "Company Editor"
icon = "/opt/company/editor/icon.png"
command = "/opt/company/bin/editor"Each handler supports these fields:
| Field | Required | Description | 
|---|---|---|
| label | Yes | Display name in the app. | 
| icon | Yes | Bundled app icon such as apps/vscode.png, base64data:image/...URL,file:URI, or absolute local image path. An unsupported source uses the default VS Code icon. | 
| command | Yes | Executable path or command name to detect and launch. | 
| args | No | String array inserted between commandand the file input. Defaults to[]. | 
| input | No | How the app sends file input: path,json_argument, orjson_stdin. Defaults topath. | 
| supports_ssh | No | Whether to offer the handler for files in SSH workspaces. Defaults to false. Usejson_stdinwhen the handler needs remote host and path details. | 
The input value controls what follows args:
- pathappends the path as the final command argument.
- json_argumentappends a JSON object with- target,- path,- appPath, and- location. The- locationvalue is an object with 1-based- lineand- columnvalues, or- null.
- json_stdinwrites the JSON object to standard input instead of adding an argument. It also includes- hostConfig,- remoteWorkspaceRoot, and- remotePath; these fields are- nullwhen they don’t apply.
For example, company_editor can receive this argument when the user opens a
specific source location:
{
 "target": "custom:company_editor",
 "path": "/repo/src/index.ts",
 "appPath": null,
 "location": { "line": 12, "column": 3 }
}Selecting a custom handler as the preferred editor persists the choice the same way as selecting a built-in editor, including per-project preferences.
TUI options
Running codex with no subcommand launches the interactive terminal UI (TUI). Codex exposes some TUI-specific configuration under [tui], including:
- tui.notifications: enable/disable notifications (or restrict to specific types)
- tui.notification_method: choose- auto,- osc9, or- belfor terminal notifications
- tui.notification_condition: choose- unfocusedor- alwaysfor when notifications fire
- tui.animations: enable/disable ASCII animations and shimmer effects
- tui.alternate_screen: control alternate screen usage (set to- neverto keep terminal scrollback)
- tui.show_tooltips: show or hide onboarding tooltips on the welcome screen
tui.notification_method defaults to auto. In auto mode, Codex prefers OSC 9 notifications (a terminal escape sequence some terminals interpret as a desktop notification) when the terminal appears to support them, and falls back to BEL (\x07) otherwise.
See Configuration Reference for the full key list.

## Data controls in ChatGPT | OpenAI Help Center

https://help.openai.com/en/articles/7730893

Overview
Data controls let you choose whether your conversations help train OpenAI models. You can also use them to export data, manage shared links, and manage other data settings available to your account.
Available controls depend on whether you are signed in, your plan, and your workspace settings.
Find your data controls
Open Settings and select Data controls to manage the options available to your account.
The privacy center explains your privacy options and helps you find the settings that manage them. You can still manage those settings from the Settings menu in ChatGPT.
Turn off Improve the model for everyone
On personal workspaces with ChatGPT Free, Plus, or Pro, data sharing is enabled by default. You can turn off Improve the model for everyone and keep your chat history.
Trusted Access on personal accounts
Trusted Access programs like Daybreak Blue support more sensitive work. During Daybreak sessions on your personal account, we may use content from your interactions to improve our models even when “Improve the model for everyone” is off. This helps us to strengthen safeguards against cyber misuse. Your “Improve the model for everyone” setting still applies to your other activity when not in a Trusted Access session (see “Accessing Daybreak”).
Voice mode has a separate control for sharing data for model training. The Privacy Portal has more information about your privacy options.
Web (signed in)
- Open your profile menu. 
- Select Settings. 
- Select Data controls. 
- Turn off Improve the model for everyone. 
iOS and Android
- If you see a Home tab, select it. Open the sidebar. 
- Select your profile icon to open Settings. 
- Select Data controls. 
- Turn off Improve the model for everyone. 
When you’re signed in, Improve the model for everyone applies to your account across web and mobile devices.
Signed-out use
When using ChatGPT without signing in, open Settings and turn off Improve the model for everyone. Your choice is saved in that browser.
Manage model training for Codex conversations
If you use Codex with a personal ChatGPT account, you can review or change your model-training preference in ChatGPT on the web:
- Open Settings. 
- Select Data controls. 
- Select Improve the model for everyone to change whether your chats help train the model. 
By default, OpenAI does not use content from ChatGPT Business, Enterprise, or Edu workspaces to train its models. Available controls depend on your plan and workspace policies.
If you need help finding your model-training settings, contact OpenAI Support. Include your plan, workspace, and the steps you’ve tried. Remove sensitive information from screenshots before sharing them.
What happens to saved chats
Turning off Improve the model for everyone does not delete or hide saved chats.
- Regular chats remain in history. 
- Archived chats remain archived. 
- Locked chats remain saved but are hidden from the regular sidebar, Search, recents, notifications, and previews. Your Improve the model for everyone setting and applicable workspace policies continue to apply. 
- Project chats remain in their projects. 
Archiving a chat does not change whether it can be used to train OpenAI models. Your Improve the model for everyone setting continues to apply.
Temporary chat
While they remain temporary, these chats:
- do not appear in your chat history 
- do not create or update memories 
- are not used to improve OpenAI models 
- may be retained for up to 30 days for safety purposes 
Before the conversation begins, choose whether the temporary chat is personalized. A personalized temporary chat can use existing memories, custom instructions, and plugins, subject to your account and workspace settings. You can turn personalization off when you start the chat.
If you save a temporary chat, it becomes a regular chat in your history and follows your account’s personalization and model-improvement settings.
For more information about temporary chat, see: Temporary chat in ChatGPT.
Export your data
Signed-in ChatGPT Free, Go, Plus, and Pro users can request a copy of their data from ChatGPT settings. You can also use the OpenAI Privacy Portal.
Self-service data export is not available for ChatGPT Business, Enterprise, or ChatGPT for Healthcare workspaces and should be directed to the workspace owner. Eligible ChatGPT Edu workspaces may allow exports when an administrator enables them.
For more data export instructions and availability, see: Exporting your ChatGPT history and data.
Delete your account
Signed-in ChatGPT Free, Go, Plus, and Pro users can delete their account from their ChatGPT settings. Deleting your OpenAI account is permanent and affects its associated data and subscriptions. Self-service account deletion is not available in managed workspaces and should be directed to the workspace owner. Contact your organization for help with a managed account.
For account-deletion instructions and important billing information, see: Deleting your ChatGPT account.
Memory and safety context
Memory controls how ChatGPT personalizes responses. Model-training controls determine whether eligible content can be used to improve OpenAI models. These are separate settings.
Turning off memory or personalization does not disable safety features that may use limited, safety-relevant context in rare, high-risk situations to help ChatGPT respond more safely.
For more information about Memory, see: Memory in ChatGPT.
Managed workspaces
By default, OpenAI does not use content from ChatGPT Business, Enterprise, Edu, or ChatGPT for Healthcare workspaces to train its models.
By default, API inputs and outputs are not used to train our foundation models. Separately, we may use API content from a limited subset of API customers for safety-classifier training and safety evaluations. See the API Platform FAQ on our Enterprise Privacy page for details about these uses and which customers they apply to.
Managed workspaces can also have organization-level retention, Memory, compliance, and access settings.
Your organization’s privacy, retention, and access policies still apply.
For more information about enterprise privacy, see: Enterprise privacy at OpenAI.
Ads controls
Where ads are available, separate controls can determine how ads are personalized.
For more information about ads, see: Ads in ChatGPT.
FAQ
Can I change the Improve the model for everyone setting?
Yes, when the setting is available for your account. Parent or guardian settings and workspace controls may limit whether you can change it.
Does turning off model training delete my chats?
No. Delete a chat or your account separately when you want to remove content.
What happens if I submit feedback after opting out of training?
If you choose to provide feedback, such as selecting thumbs up or thumbs down on a response, the entire conversation associated with that feedback may be used to train OpenAI models. For more information, see: How your data is used to improve model performance.
