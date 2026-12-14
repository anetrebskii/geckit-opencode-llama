# OpenCode + Ollama for GeckIt

Independent GeckIt assistant library for Ollama models through OpenCode. Owns an authenticated loopback `opencode serve` process. Native OpenCode history remains available in the terminal and survives GeckIt restarts.

## Setup

Install [OpenCode](https://opencode.ai/docs/) and [Ollama](https://docs.ollama.com/), then start Ollama with a text model available. Put `opencode` on the PATH visible to GeckIt. `GECKIT_OPENCODE_BIN` can select an absolute executable path. The library detects OpenCode 1 or 2 and uses the matching HTTP protocol; native verification covers **1.18.35 and 2.0.25**.

OpenCode 2 discovers available Ollama models automatically. The existing GeckIt **Model** selector shows the enabled Ollama catalog, including Qwen, Gemma, Kimi and Llama. The first request waits for discovery to finish. Select a model there for each conversation; **Default** uses OpenCode's default when it belongs to Ollama, otherwise the first available Ollama model. Other providers are excluded. A removed selection reports an error instead of silently substituting another model.

For OpenCode 1, merge an Ollama provider into your existing `opencode.json` or `opencode.jsonc` without overwriting existing settings:

```json
{
  "model": "ollama/qwen3:8b",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama",
      "options": { "baseURL": "http://127.0.0.1:11434/v1" },
      "models": { "qwen3:8b": { "name": "Qwen 3 8B" } }
    }
  }
}
```

Choose a model with tool support for coding tasks. Capacity is displayed only when OpenCode reports it. Credentials stay in OpenCode and Ollama. This library stores no keys, downloads no models and changes no global configuration. Ollama models ending in `:cloud` use Ollama's cloud service; their presence in the picker does not imply local inference. See [OpenCode's Ollama setup](https://opencode.ai/docs/providers/#ollama).

## Install or update in GeckIt

Open **Settings > Libraries > Add library** and paste:

```text
https://github.com/anetrebskii/geckit-opencode-llama
```

Enable **OpenCode + Ollama** in **Settings > Assistants**, select it for a new task, then choose a model in **Model**. For an existing installation, use **Settings > Libraries > Check now > Apply update**, then reopen the new-task dialog. The repository name and plugin/session IDs remain stable so existing installations and conversations continue to work.

The repository includes `geckit-plugin.json` and a prebuilt `index.mjs` at its root. GeckIt installs without running npm or build scripts. OpenCode and Ollama must be installed separately.

## Behavior

- Streams text, reasoning and tool activity, including incremental text updates. GeckIt displays submitted user messages immediately; the live driver does not echo them again when native history arrives. Saved OpenCode history retains every submission, including repeated identical messages.
- A turn that finishes without a final text reply reports an error with retry/model guidance. Reasoning remains in steps; the library does not turn it into an answer or retry automatically.
- Supports approval replies and questions with several question cards, including OpenCode 2 question forms. Each card submits one selected label or a custom answer; multi-select questions currently accept one selection per card. Other form types report an explicit unsupported-form error.
- **Manual** asks before tools run. Allow for session remembers matching permission patterns only for that conversation until the library unloads; native replies remain once so other conversations cannot inherit the grant. **Plan** uses OpenCode's plan agent and denies editing tools and shell execution. **Auto** lets the tools that only look run on their own - reading a file, searching, listing and asking a question - and still asks about running a command, changing a file and opening a page. There is no safety reviewer behind it, so nothing that changes anything is let through on its own. Choosing Auto while a card is up sends that card back to be asked about again under the same rule.
- Native listing includes OpenCode sessions in each exact project folder, including terminal sessions and sessions originally using another model. Follow-up messages use the Ollama model selected in GeckIt. Search, read, rename, fork, links and deletion use native OpenCode history. Deleting a conversation removes it from OpenCode too.
- Stop cancels the current generation; another message can follow. Unloading stops owned drivers and server. No other OpenCode server is reused or stopped.
- OpenCode 2 renews its completion wait every minute so long-running work survives the HTTP client's five-minute header deadline. Transient connection errors and HTTP 429/500/502/503/504 retry safe reads and completion waits up to three times, after 1, 2 and 4 seconds. Prompt submission, tools and approval replies are never replayed. Stop and unload cancel pending retries. Native model errors and disconnected event streams still report failure.
- Reports context and costs from OpenCode. Costs are API-equivalent estimates, not a verified bill; unknown quotas remain omitted. Metadata reflects OpenCode's model catalog.
- GeckIt instruction switch adds an owned system prompt on subsequent messages; disabling it removes that prompt. OpenCode 2 stores it as a session-owned instruction entry. Project instruction files are untouched.
- Text correction uses a temporary native session with all tools denied, then removes it.
- Image input, native goals, remote control, SSH execution and browser selection are unavailable. Existing MCP status and connect/disconnect controls use OpenCode.

## Provider icon

Small monochrome outline based on the [official Ollama mark](https://github.com/ollama/ollama/blob/main/docs/ollama-logo.svg).

## Development and checks

### Logs

Updated GeckIt hosts pass a scoped logger to `create(context)`. This library records server startup/disposal, HTTP request outcomes and turn/send outcomes without prompts, replies, authorization headers or backend bodies. Limits are remembered model capacities: `limits.cache.returned` explicitly reports `backendCheck: false`; it does not contact a remote quota service. Missing logging on older hosts is a no-op.

`transport.request.retry` records retry count, delay and failure code/status. `session.wait.renewed` records expected completion-observer renewal; these renewals are debug events and do not mean model generation failed.

The file is `<GeckIt userData>/provider-logs/plugin-opencode-llama.jsonl`, with one `.jsonl.1` backup (2 MiB each). On macOS the installed app uses `~/Library/Application Support/geckit/`; development uses `geckit-local/`. Full logger contract and other platform paths are in the [provider guide](https://github.com/anetrebskii/geckit/blob/main/docs/provider-plugins.md#local-diagnostic-logs).

Node 22+:

```sh
npm ci
npm run build
npm test
# Optional: real OpenCode server with an isolated local mock model, no paid calls
npm run test:native
```

No runtime dependencies; esbuild bundles local sources into the committed `index.mjs`. Importing the entry and calling `create()` do not launch processes or make requests, so GeckIt can validate an update alongside the loaded library.

Deterministic tests cover the provider contract, namespace round trips, all Ollama model families, selection/defaults, catalog readiness, metadata, unknown quotas, streaming, approvals/questions, cancellation, startup/model/stream failures, native history, folder isolation, fork cutoff, correction and instruction cleanup. Native tests pass with OpenCode 1.18.35 and 2.0.25 using a non-Llama model served by an isolated mock. The actual Ollama catalog was read without inference. Model quality, hardware performance and installed-library desktop/phone visual review remain unverified.

Protocol references: [server API](https://opencode.ai/docs/server/), [current generated schemas](https://github.com/anomalyco/opencode/tree/dev/packages/sdk/js/src/v2). This adapter was independently written for GeckIt; no OpenCode runtime source was copied. License: [MIT](LICENSE).
