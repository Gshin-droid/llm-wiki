---
source: ai-assistant #762
type: url
captured: 2026-12-02 16:13:26
via: "сводка обсуждений"
url: "https://developers.cloudflare.com/ai-gateway/features/unified-billing/"
---

# Cloudflare AI Gateway + Unified Billing и Code Mode MCP

Советуют единый API и общий баланс для GPT, Claude и Gemini без отдельных подписок, а Code Mode для MCP сокращает расход контекстных токенов на описание инструментов. Сами участники уточняют: это оплата по фактическим токенам, а не дополнительные лимиты, так что больший объём токенов не гарантирован. Полезно для управления расходами и при работе с кодинг-агентами и MCP.

Найдено в обсуждении практиков вайбкодинга, 29.11.2026. Пересказ без цитат и без привязки к источнику обсуждения.

## Unified Billing · Cloudflare AI Gateway docs

https://developers.cloudflare.com/ai-gateway/features/unified-billing/

Unified Billing allows users to call Workers AI and connect to various AI providers (such as OpenAI, Anthropic, and Google AI Studio) and receive a single Cloudflare bill. To use Unified Billing, you must purchase and load credits into your Cloudflare account in the Cloudflare dashboard, which you can then spend with AI Gateway.
A 5% fee is applied to all credits purchased through Unified Billing. For example, a $100 credit purchase will result in a $105 charge. Inference pricing from providers is passed through with no markup — you pay the same per-token rates as you would directly with the provider.
- Ensure your Cloudflare account has sufficient credits loaded.
- Ensure you have authenticated your AI Gateway.
- To use credits for Workers AI, set your gateway's Workers AI Billing setting to Unified billing.
If the dashboard displays a permission notice, contact your account administrator. Request access to purchase credits and configure auto top-up.
To load credits for AI Gateway:
- 
In the Cloudflare dashboard, go to the AI Gateway page. Go to AI Gateway ↗The Credits Available card on the top right shows how many AI Gateway credits you have on your account currently. 
- 
In Credits Available, select Manage. 
- 
If needed, add a credit or debit card in Billing. If your primary payment method is PayPal, Apple Pay, or Google Pay, make the card your primary payment method. 
- 
Select Top-up credits. 
- 
Add the amount of credits you want to purchase, then select Confirm and pay. 
You can configure AI Gateway to automatically replenish your credits when they fall below a certain threshold. To configure auto top-up:
- 
In the Cloudflare dashboard, go to the AI Gateway page. Go to AI Gateway ↗
- 
In Credits Available, select Manage. 
- 
Select Setup auto top-up credits. 
- 
Choose a threshold and a recharge amount for auto top-up. 
If prompted, complete your bank's card verification before enabling auto top-up.
When your balance falls below the set threshold, AI Gateway will automatically apply the auto top-up amount to your account.
When a request reaches AI Gateway, credentials are resolved in this order:
- Provider key on the request — if the request carries credentials AI Gateway recognizes for the provider and endpoint, AI Gateway uses those credentials. BYOK and Unified Billing are not consulted.
- BYOK (stored key) — if no provider key is on the request and the gateway has a stored key for the provider under the defaultalias, that key is used.
- Unified Billing — if neither of the above applies and Unified Billing fallback is allowed, the request is served with Cloudflare-managed credentials and billed against your Cloudflare credit balance.
For third-party providers supported by Unified Billing, AI Gateway recognizes the following request credentials on provider-native endpoints:
| Provider | Endpoint | Request credentials | 
|---|---|---|
| Anthropic | Messages ( /anthropic/v1/messages) | x-api-key: <PROVIDER_API_KEY> | 
| Anthropic | Chat completions ( /anthropic/v1/chat/completions) | Authorization: Bearer <PROVIDER_API_KEY> | 
| Google AI Studio | Native :generateContent,:streamGenerateContent, and:embedContent | keyURL query parameter | 
| Google AI Studio | Chat completions | Authorization: Bearer <PROVIDER_API_KEY> | 
| Google AI Studio | Other endpoints | x-goog-api-key: <PROVIDER_API_KEY> | 
| Google Vertex AI | Provider-native endpoints | Authorization: Bearer <ACCESS_TOKEN>or service account credentials inAuthorization | 
| OpenAI, Groq, and xAI | Provider-native endpoints | Authorization: Bearer <PROVIDER_API_KEY> | 
For Anthropic Messages, send your provider key in x-api-key. AI Gateway does not recognize Authorization: Bearer as provider credentials on this endpoint. A bearer header alone does not prevent stored-key lookup or Unified Billing fallback.
To prevent Unified Billing fallback, require provider credentials. If AI Gateway cannot find applicable request or stored credentials, it returns error 2044.
Turn on Require provider credentials to prevent Unified Billing fallback for third-party providers. Third-party provider requests must use credentials supplied with the request or stored on the gateway. Requests without applicable credentials return an HTTP 400 response instead of using Cloudflare-managed credentials.
- 
Log in to the Cloudflare dashboard ↗︎ and go to AI > AI Gateway. Go to AI Gateway ↗
- 
Select your gateway. 
- 
Go to Settings and turn on Require provider credentials. 
- 
Confirm the change. 
Send a PUT request to update the gateway. Include byok_only: true in the request body.
To require provider credentials for one third-party provider request, set the cf-aig-no-wholesale header to true. This header can prevent Unified Billing fallback but cannot relax the gateway setting. If Require provider credentials is on, setting the header to false has no effect.
Workers AI requests do not use provider credentials. This setting does not block these requests or change the gateway's configured Workers AI billing mode.
Unified Billing works in two ways: through the AI binding or through the HTTP API. Both deduct credits from your account automatically without requiring provider API keys.
To use credits for Workers AI, configure the gateway's Workers AI billing setting as Unified billing. Workers AI requests routed through that gateway deduct from your prepaid credit balance in real time. In the AI binding, include the gateway ID in the third argument to env.AI.run(). For REST API requests, include the cf-aig-gateway-id header. Prepaid credits provide access to Workers AI models that otherwise require the Workers Paid plan and provide higher rate limits for frontier models.
Call any model listed in the model catalog using env.AI.run(). This includes both Workers AI models and third-party models from providers like OpenAI, Anthropic, and Google.
Refer to the binding reference for the full API surface.
Call a supported provider through the AI Gateway REST API without passing a provider API key.
Use the Cloudflare API to call third-party models. Pass your Cloudflare API token in the Authorization header:
Refer to REST API for more details on all available endpoints.
Machine Payments provides an alternative to prepaid Unified Billing credits by allowing clients to pay for inference from a stablecoin wallet by including the Cloudflare-specific Payment-Method: x402 header.
AI Gateway returns a 402 Payment Required response with the payment requirements. An x402-compatible client authorizes the payment and retries the request with a PAYMENT-SIGNATURE header. If the request does not include Payment-Method: x402, AI Gateway follows the normal credential precedence and may deduct the inference cost from your Unified Billing credit balance.
For eligibility requirements, supported models, the transaction flow, and a REST API example, refer to Machine Payments.
You can also call providers directly through provider-native endpoints using the cf-aig-authorization header to authenticate:
The HTTP API supports the following providers:
Set spend limit rules on individual gateways to cap spend, scoped by model, provider, or custom metadata dimensions like user or team.
Zero Data Retention (ZDR) routes Unified Billing traffic through provider endpoints that do not retain prompts or responses. ZDR only applies to Unified Billing requests that use Cloudflare-managed credentials. It does not apply to BYOK or other AI Gateway requests.
ZDR does not control AI Gateway logging. To disable request/response logging in AI Gateway, update the logging settings separately in Logging.
Refer to the model catalog to check whether a model supports Zero Data Retention (ZDR).

## Code Mode: give agents an entire API in 1,000 tokens

https://blog.cloudflare.com/code-mode-mcp/

Code Mode: give agents an entire API in 1,000 tokens
This post is also available in Italiano, 日本語, 한국어, 繁體中文, 简体中文, and Tiếng Việt.
Model Context Protocol (MCP) has become the standard way for AI agents to use external tools. But there is a tension at its core: agents need many tools to do useful work, yet every tool added fills the model's context window, leaving less room for the actual task.
Code Mode is a technique we first introduced for reducing context window usage during agent tool use. Instead of describing every operation as a separate tool, let the model write code against a typed SDK and execute the code safely in a Dynamic Worker Loader. The code acts as a compact plan. The model can explore tool operations, compose multiple calls, and return just the data it needs. Anthropic independently explored the same pattern in their Code Execution with MCP post.
Today we are introducing a new MCP server for the entire Cloudflare API — from DNS and Zero Trust to Workers and R2 — that uses Code Mode. With just two tools, search() and execute(), the server is able to provide access to the entire Cloudflare API over MCP, while consuming only around 1,000 tokens. The footprint stays fixed, no matter how many API endpoints exist.
For a large API like the Cloudflare API, Code Mode reduces the number of input tokens used by 99.9%. An equivalent MCP server without Code Mode would consume 1.17 million tokens — more than the entire context window of the most advanced foundation models.
Code mode savings vs native MCP, measured with tiktoken
You can start using this new Cloudflare MCP server today. And we are also open-sourcing a new Code Mode SDK in the Cloudflare Agents SDK, so you can use the same approach in your own MCP servers and AI Agents.
Server‑side Code Mode
This new MCP server applies Code Mode server-side. Instead of thousands of tools, the server exports just two: search() and execute(). Both are powered by Code Mode. Here is the full tool surface area that gets loaded into the model context:
[
 {
 "name": "search",
 "description": "Search the Cloudflare OpenAPI spec. All $refs are pre-resolved inline.",
 "inputSchema": {
 "type": "object",
 "properties": {
 "code": {
 "type": "string",
 "description": "JavaScript async arrow function to search the OpenAPI spec"
 }
 },
 "required": ["code"]
 }
 },
 {
 "name": "execute",
 "description": "Execute JavaScript code against the Cloudflare API.",
 "inputSchema": {
 "type": "object",
 "properties": {
 "code": {
 "type": "string",
 "description": "JavaScript async arrow function to execute"
 }
 },
 "required": ["code"]
 }
 }
]
To discover what it can do, the agent calls search(). It writes JavaScript against a typed representation of the OpenAPI spec. The agent can filter endpoints by product, path, tags, or any other metadata and narrow thousands of endpoints to the handful it needs. The full OpenAPI spec never enters the model context. The agent only interacts with it through code.
When the agent is ready to act, it calls execute(). The agent writes code that can make Cloudflare API requests, handle pagination, check responses, and chain operations together in a single execution. 
Both tools run the generated code inside a Dynamic Worker isolate — a lightweight V8 sandbox with no file system, no environment variables to leak through prompt injection and external fetches disabled by default. Outbound requests can be explicitly controlled with outbound fetch handlers when needed.
Example: Protecting an origin from DDoS attacks
Suppose a user tells their agent: "protect my origin from DDoS attacks." The agent's first step is to consult documentation. It might call the Cloudflare Docs MCP Server, use a Cloudflare Skill, or search the web directly. From the docs it learns: put Cloudflare WAF and DDoS protection rules in front of the origin.
Step 1: Search for the right endpoints
The search tool gives the model a spec object: the full Cloudflare OpenAPI spec with all $refs pre-resolved. The model writes JavaScript against it. Here the agent looks for WAF and ruleset endpoints on a zone:
async () => {
 const results = [];
 for (const [path, methods] of Object.entries(spec.paths)) {
 if (path.includes('/zones/') &&
 (path.includes('firewall/waf') || path.includes('rulesets'))) {
 for (const [method, op] of Object.entries(methods)) {
 results.push({ method: method.toUpperCase(), path, summary: op.summary });
 }
 }
 }
 return results;
}
The server runs this code in a Workers isolate and returns:
[
 { "method": "GET", "path": "/zones/{zone_id}/firewall/waf/packages", "summary": "List WAF packages" },
 { "method": "PATCH", "path": "/zones/{zone_id}/firewall/waf/packages/{package_id}", "summary": "Update a WAF package" },
 { "method": "GET", "path": "/zones/{zone_id}/firewall/waf/packages/{package_id}/rules", "summary": "List WAF rules" },
 { "method": "PATCH", "path": "/zones/{zone_id}/firewall/waf/packages/{package_id}/rules/{rule_id}", "summary": "Update a WAF rule" },
 { "method": "GET", "path": "/zones/{zone_id}/rulesets", "summary": "List zone rulesets" },
 { "method": "POST", "path": "/zones/{zone_id}/rulesets", "summary": "Create a zone ruleset" },
 { "method": "GET", "path": "/zones/{zone_id}/rulesets/phases/{ruleset_phase}/entrypoint", "summary": "Get a zone entry point ruleset" },
 { "method": "PUT", "path": "/zones/{zone_id}/rulesets/phases/{ruleset_phase}/entrypoint", "summary": "Update a zone entry point ruleset" },
 { "method": "POST", "path": "/zones/{zone_id}/rulesets/{ruleset_id}/rules", "summary": "Create a zone ruleset rule" },
 { "method": "PATCH", "path": "/zones/{zone_id}/rulesets/{ruleset_id}/rules/{rule_id}", "summary": "Update a zone ruleset rule" }
]
The full Cloudflare API spec has over 2,500 endpoints. The model narrowed that to the WAF and ruleset endpoints it needs, without any of the spec entering the context window.
The model can also drill into a specific endpoint's schema before calling it. Here it inspects what phases are available on zone rulesets:
async () => {
 const op = spec.paths['/zones/{zone_id}/rulesets']?.get;
 const items = op?.responses?.['200']?.content?.['application/json']?.schema;
 // Walk the schema to find the phase enum
 const props = items?.allOf?.[1]?.properties?.result?.items?.allOf?.[1]?.properties;
 return { phases: props?.phase?.enum };
}
{
 "phases": [
 "ddos_l4", "ddos_l7",
 "http_request_firewall_custom", "http_request_firewall_managed",
 "http_response_firewall_managed", "http_ratelimit",
 "http_request_redirect", "http_request_transform",
 "magic_transit", "magic_transit_managed"
 ]
}
The agent now knows the exact phases it needs: ddos_l7 for DDoS protection and http_request_firewall_managed for WAF.
Step 2: Act on the API
The agent switches to using execute. The sandbox gets a cloudflare.request() client that can make authenticated calls to the Cloudflare API. First the agent checks what rulesets already exist on the zone:
async () => {
 const response = await cloudflare.request({
 method: "GET",
 path: `/zones/${zoneId}/rulesets`
 });
 return response.result.map(rs => ({
 name: rs.name, phase: rs.phase, kind: rs.kind
 }));
}
[
 { "name": "DDoS L7", "phase": "ddos_l7", "kind": "managed" },
 { "name": "Cloudflare Managed","phase": "http_request_firewall_managed", "kind": "managed" },
 { "name": "Custom rules", "phase": "http_request_firewall_custom", "kind": "zone" }
]
The agent sees that managed DDoS and WAF rulesets already exist. It can now chain calls to inspect their rules and update sensitivity levels in a single execution:
async () => {
 // Get the current DDoS L7 entrypoint ruleset
 const ddos = await cloudflare.request({
 method: "GET",
 path: `/zones/${zoneId}/rulesets/phases/ddos_l7/entrypoint`
 });
 // Get the WAF managed ruleset
 const waf = await cloudflare.request({
 method: "GET",
 path: `/zones/${zoneId}/rulesets/phases/http_request_firewall_managed/entrypoint`
 });
}
This entire operation, from searching the spec and inspecting a schema to listing rulesets and fetching DDoS and WAF configurations, took four tool calls.
The Cloudflare MCP server
We started with MCP servers for individual products. Want an agent that manages DNS? Add the DNS MCP server. Want Workers logs? Add the Workers Observability MCP server. Each server exported a fixed set of tools that mapped to API operations. This worked when the tool set was small, but the Cloudflare API has over 2,500 endpoints. No collection of hand-maintained servers could keep up.
The Cloudflare MCP server simplifies this. Two tools, roughly 1,000 tokens, and coverage of every endpoint in the API. When we add new products, the same search() and execute() code paths discover and call them — no new tool definitions, no new MCP servers. It even has support for the GraphQL Analytics API.
Our MCP server is built on the latest MCP specifications. It is OAuth 2.1 compliant, using Workers OAuth Provider to downscope the token to selected permissions approved by the user when connecting. The agent only gets the capabilities the user explicitly granted.
For developers, this means you can use a simple agent loop and still give your agent access to the full Cloudflare API with built-in progressive capability discovery.
Comparing approaches to context reduction
Several approaches have emerged to reduce how many tokens MCP tools consume:
Client-side Code Mode was our first experiment. The model writes TypeScript against typed SDKs and runs it in a Dynamic Worker Loader on the client. The tradeoff is that it requires the agent to ship with secure sandbox access. Code Mode is implemented in Goose and Anthropics Claude SDK as Programmatic Tool Calling.
Command-line interfaces are another path. CLIs are self-documenting and reveal capabilities as the agent explores. Tools like OpenClaw and Moltworker convert MCP servers into CLIs using MCPorter to give agents progressive disclosure. The limitation is obvious: the agent needs a shell, which not every environment provides and which introduces a much broader attack surface than a sandboxed isolate.
Dynamic tool search, as used by Anthropic in Claude Code, surfaces a smaller set of tools hopefully relevant to the current task. It shrinks context use but now requires a search function that must be maintained and evaluated, and each matched tool still uses tokens.
Each approach solves a real problem. But for MCP servers specifically, server-side Code Mode combines their strengths: fixed token cost regardless of API size, no modifications needed on the agent side, progressive discovery built in, and safe execution inside a sandboxed isolate. The agent just calls two tools with code. Everything else happens on the server.
Get started today
The Cloudflare MCP server is available now. Point your MCP client at the server URL and you'll be redirected to Cloudflare to authorize and select the permissions to grant to your agent. Add this config to your MCP client:
{
 "mcpServers": {
 "cloudflare-api": {
 "url": "https://mcp.cloudflare.com/mcp"
 }
 }
}
For CI/CD, automation, or if you prefer managing tokens yourself, create a Cloudflare API token with the permissions you need. Both user tokens and account tokens are supported and can be passed as bearer tokens in the Authorization header.
More information on different MCP setup configurations can be found at the Cloudflare MCP repository.
Looking forward
Code Mode solves context costs for a single API. But agents rarely talk to one service. A developer's agent might need the Cloudflare API alongside GitHub, a database, and an internal docs server. Each additional MCP server brings the same context window pressure we started with.
Cloudflare MCP Server Portals let you compose multiple MCP servers behind a single gateway with unified auth and access control. We are building a first-class Code Mode integration for all your MCP servers, and exposing them to agents with built-in progressive discovery and the same fixed-token footprint, regardless of how many services sit behind the gateway.
