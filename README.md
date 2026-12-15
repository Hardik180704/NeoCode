<p align="center">
  <img src="./packages/web/public/og-image.png" alt="NeoCode - open-source terminal coding agent" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/Hardik180704/NeoCode/releases">Releases</a>
  ·
  <a href="./docs/RELEASING.md">Release Guide</a>
  ·
  <a href="./CONTRIBUTING.md">Contributing</a>
  ·
  <a href="./docs/DEVELOPMENT.md">Development</a>
  ·
  <a href="./SUPPORT.md">Support</a>
  ·
  <a href="./packages/web">Landing Page</a>
</p>

# NeoCode

NeoCode is an open-source, terminal-native coding agent. It gives you streaming
AI responses, persistent sessions, PLAN and BUILD modes, local repository tools,
NeoLens codebase intelligence, themes, and optional Model Context Protocol (MCP)
integrations without pulling you out of the terminal.

It is built as a Bun monorepo with a terminal client, API server, shared package,
database package, and a Vite-powered landing page.

## Highlights

- Terminal-first coding workflow with a focused OpenTUI interface.
- PLAN mode for read-only investigation and BUILD mode for implementation.
- Persistent sessions that can be reopened from `/sessions`.
- Model selection, agent switching, login, and themes from the command menu.
- NeoLens for local code exploration, workspace search, dependency context, and
  replaying agent activity.
- MCP server discovery through project-local `.neocode/mcp.json`.
- GitHub Releases for standalone binaries on macOS, Linux, and Windows.
- Homebrew support for macOS and Linux installs.
- Static landing page in `packages/web`.

## Install

### Homebrew

```sh
brew install Hardik180704/tap/neocode
```

### macOS and Linux

```sh
curl -fsSL https://raw.githubusercontent.com/Hardik180704/NeoCode/main/install.sh | sh
```

Alpine Linux users must install the C++ runtime libraries first:

```sh
apk add --no-cache libstdc++ libgcc
```

### Windows PowerShell

```powershell
irm https://raw.githubusercontent.com/Hardik180704/NeoCode/main/install.ps1 | iex
```

Standalone binaries are also available from
[GitHub Releases](https://github.com/Hardik180704/NeoCode/releases). They include
the Bun runtime, so users do not need to install Bun or Node.js to run NeoCode.

Current binaries are unsigned. macOS may require manual approval in Privacy &
Security, and Windows may display a Microsoft Defender SmartScreen warning.
Published SHA-256 checksums and GitHub attestations can be used to verify each
download.

## Update NeoCode

Update NeoCode using the same installation method you originally used. Avoid
mixing Homebrew and standalone installations, as multiple `neocode` binaries on
your `PATH` can cause an older version to run.

### Homebrew

```sh
brew update && brew upgrade neocode
```

### macOS and Linux standalone installer

Rerun the installer to download the latest release and replace the existing
binary:

```sh
curl -fsSL https://raw.githubusercontent.com/Hardik180704/NeoCode/main/install.sh | sh
```

### Windows PowerShell standalone installer

Rerun the installer, then restart the terminal so the updated executable is
used:

```powershell
irm https://raw.githubusercontent.com/Hardik180704/NeoCode/main/install.ps1 | iex
```

Verify the installed version on any platform:

```sh
neocode --version
```

> [!NOTE]
> The `/upgrade` command manages NeoCode billing. It does not update the CLI.

## Usage

Start NeoCode from inside any project directory:

```sh
cd path/to/project
neocode
```

<p align="center">
  <img src="./.github/assets/neocode.jpeg" alt="NeoCode start screen in the terminal" width="100%" />
</p>

Common commands:

| Command | Purpose |
| --- | --- |
| `/new` | Start a new conversation |
| `/agents` | Switch between PLAN and BUILD agents |
| `/models` | Select the AI model |
| `/sessions` | Browse previous sessions |
| `/lens` | Explore the local codebase and inspect agent activity |
| `/mcp` | Inspect configured MCP servers and tool access |
| `/theme` | Change the terminal theme |
| `/login` | Sign in through the browser |

Use `API_URL` to point the CLI at a different NeoCode API during development:

```sh
API_URL=http://localhost:3000 neocode
```

## NeoLens

NeoLens is NeoCode's local codebase explorer and execution-inspection workspace.
It can be opened before a conversation to browse and search the current repository.
During a session it also tracks file reads, edits, checks, failures, dependency
relationships, model usage, duration, and estimated generation cost so you can
understand what changed and why.

Open it at any time with:

```text
/lens
```

The full-screen interface provides three views:

- **Graph** shows TypeScript dependency relationships and highlights files touched
  by the agent.
- **Workspace** provides read-only, line-numbered file previews plus capped filename
  and content search. Press `/` to search, `Enter` to open a file, `Tab` to switch
  panes, and `j`/`k` or the arrow keys to navigate.
- **Timeline** replays tool activity and summarizes changed files, failures, model
  runs, tokens, elapsed time, and estimated cost.

Use `F1`, `F2`, and `F3` to switch between Graph, Workspace, and Timeline when an
active session is available. Selecting a file or event and pressing `Enter` opens
the relevant source file in the Workspace view.

NeoLens is intentionally project-scoped and source stays on the local machine;
the Railway API receives session activity but does not receive file contents.
NeoLens respects common generated directories and root `.gitignore` rules, never
follows symbolic links, hides common credential files, rejects paths outside the
project, and caps indexing, search, and preview work to remain responsive on large
repositories. Start NeoCode inside a real repository so local paths can be resolved
safely.

## MCP Integrations

NeoCode discovers MCP servers from `.neocode/mcp.json` in the active project.
MCP is optional; without it, NeoCode's built-in local tools continue to work.

Start from the included example:

```sh
mkdir -p .neocode
cp .neocode/mcp.example.json .neocode/mcp.json
```

Every MCP tool is denied by default and must have an explicit access policy:

| Policy | Availability |
| --- | --- |
| `read` | Available in PLAN and BUILD modes |
| `write` | Available only in BUILD mode |
| `disabled` | Never exposed to the model |

The special `"*"` policy can classify every otherwise-unlisted tool from a
server, but explicit per-tool policies are recommended.

Secrets should use environment references such as `${env:GITHUB_TOKEN}`.
Resolved secret values stay in the server process and are not returned by the MCP
inspection API. Local stdio servers receive only a small safe set of inherited
process variables plus variables declared in their own `env` block.

Supported transports:

- `stdio` for local MCP server processes.
- Streamable HTTP for remote MCP servers.

MCP clients are scoped to a response or inspection request and always closed
after completion, failure, or interruption.

## Vercel AI SDK Usage

NeoCode is built on the [Vercel AI SDK](https://ai-sdk.dev). The core `ai`
package, the React bindings, provider packages, and the MCP client package are
used as follows.

### `ai` (core SDK)

| Function / Type | Where | Purpose |
| --- | --- | --- |
| `tool()` | `packages/shared/src/schemas.ts` | Defines the typed tool contracts (`readFile`, `listDirectory`, `glob`, `grep`, `writeFile`, `editFile`, `bash`) with Zod input schemas and model-facing descriptions. PLAN mode exposes only the read-only subset; BUILD mode exposes everything. |
| `streamText()` | `packages/server/src/routes/chat.ts` | Runs the chat completion against the resolved provider model with the system prompt, tools, and provider options; streams tokens, reasoning, and tool calls. Its `onFinish` captures `totalUsage` for billing. |
| `convertToModelMessages()` | `packages/server/src/routes/chat.ts` | Converts persisted `UIMessage` history into provider-agnostic model messages before generation. |
| `validateUIMessages()` | `packages/server/src/routes/chat.ts` | Validates and normalizes the merged client and persisted message list against the tool contracts before rehydrating the conversation. |
| `result.toUIMessageStreamResponse()` | `packages/server/src/routes/chat.ts` | Serializes the generation as a UI message stream response. It attaches session metadata (`mode`, `model`, duration, usage), persists finished messages to the database, prevents saving while tool calls are still pending, reports errors safely, and enqueues credit usage to Polar. |
| `DefaultChatTransport` | `packages/cli/src/hooks/use-chat.ts` | Custom HTTP transport for chat requests. It injects the bearer auth header and trims each request to only the messages that need to be merged server-side. |
| `lastAssistantMessageIsCompleteWithToolCalls` | `packages/cli/src/hooks/use-chat.ts` | Passed as `sendAutomaticallyWhen` to automatically continue the conversation once the assistant finishes issuing tool calls, which drives the agent loop. |
| `UIMessage` (type) | `packages/server/src/routes/chat-validation.ts`, `packages/cli/src/hooks/use-chat.ts` | Types the chat message shape with NeoCode-specific metadata (mode, model, duration, usage) and strongly typed tool parts. |
| `InferUITools` (type helper) | `packages/server/src/routes/chat-validation.ts`, `packages/cli/src/hooks/use-chat.ts` | Derives the UI tool part types directly from the shared tool contracts so client and server agree on tool shapes. |
| `LanguageModel` (type) | `packages/server/src/lib/models.ts` | Types the provider model instance returned by `resolveChatModel` and passed to `streamText`. |
| `LanguageModelUsage` (type) | `packages/server/src/routes/chat.ts`, `packages/server/src/routes/chat-validation.ts`, `packages/server/src/lib/credits.ts`, `packages/server/src/lib/credits.test.ts` | Types token usage so credit conversion (`calculateCreditsForUsage`) and message metadata share one billing-safe shape. |
| `ProviderOptions` (type, from `@ai-sdk/provider-utils`) | `packages/server/src/lib/models.ts` | Types provider-specific options such as Anthropic extended thinking budgets and OpenAI reasoning effort, attached per model to the stream call. |

### `@ai-sdk/react`

| Function | Where | Purpose |
| --- | --- | --- |
| `useChat()` | `packages/cli/src/hooks/use-chat.ts` | React hook powering the terminal chat session. It owns message state, streaming `status`, and `error`; executes local tools inside `onToolCall` and reports results or errors with `addToolOutput()`; and exposes `sendMessage()`, `stop()`, and `messages` to the UI for both sending and interruption. |

### `@ai-sdk/anthropic` and `@ai-sdk/openai`

| Function | Where | Purpose |
| --- | --- | --- |
| `anthropic()` | `packages/server/src/lib/models.ts` | Provider factory that instantiates Claude models (`claude-opus-4-6`, `claude-sonnet-4-6`, `claude-haiku-4-5`) as `LanguageModel` instances with thinking enabled. |
| `openai()` | `packages/server/src/lib/models.ts` | Provider factory that instantiates OpenAI models (`gpt-5.4`, `gpt-5.4-mini`, `gpt-5.4-nano`) as `LanguageModel` instances with a per-tier reasoning effort. |

### `@ai-sdk/mcp`

| Function / Type | Where | Purpose |
| --- | --- | --- |
| `createMCPClient()` | `packages/server/src/mcp/connect.ts` | Connects to configured MCP servers over either transport, with retry limits and an uncaught-error hook, returning a client handle. |
| `Experimental_StdioMCPTransport` | `packages/server/src/mcp/connect.ts` | Spawns local MCP server processes over stdio with a sanitized inherited environment, forward-logged arguments, and stderr suppressed so noisy servers cannot deadlock the JSON-RPC pipe. |
| `MCPClient` (type) | `packages/server/src/mcp/connect.ts`, `packages/server/src/mcp/runtime.ts` | Types the connected client `handle`. Its instance methods `listTools()`, `toolsFromDefinitions()`, and `close()` drive tool discovery, conversion into AI SDK tool definitions, and scoped cleanup of every client per request. |
| `ListToolsResult` (type) | `packages/server/src/mcp/runtime.ts` | Types the raw tool definition list so tools can be filtered by the per-server access policy and the active PLAN/BUILD mode, capped per server, and summarized for the `/mcp` inspector. |

## Repository Layout

| Path | Purpose |
| --- | --- |
| `packages/cli` | Terminal UI and `neocode` command |
| `packages/server` | API, auth, chat routes, billing hooks, MCP runtime, NeoLens routes |
| `packages/shared` | Shared schemas, model metadata, and NeoLens graph types |
| `packages/database` | Prisma schema, generated client, and database adapter |
| `packages/web` | Vite React landing page |
| `scripts` | Release, packaging, Homebrew, and smoke-test scripts |
| `docs` | Release and operational documentation |

## Development

See the [development guide](./docs/DEVELOPMENT.md) for prerequisites, local
PostgreSQL setup, environment variables, and the full contributor workflow.

Install dependencies:

```sh
bun install --frozen-lockfile
```

Run the API server:

```sh
bun run dev:server
```

Run the terminal client:

```sh
bun run dev:cli
```

Run the landing page:

```sh
bun run dev:web
```

Build the landing page:

```sh
bun run build:web
```

Run tests:

```sh
bun test
```

Run the complete local quality gate:

```sh
bun run check
```

## Releases

NeoCode releases publish standalone CLI archives for macOS, Linux, and Windows
through GitHub Releases. Homebrew formula updates are handled through the
configured tap repository.

See [docs/RELEASING.md](./docs/RELEASING.md) for the full release and Homebrew
process.

## Contributing

Contributions are welcome. Please read
[CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.

## License

NeoCode is released under the [MIT License](./LICENSE).
