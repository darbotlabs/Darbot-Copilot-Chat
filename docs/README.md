# Darbot Copilot Chat documentation

This is the repository-owned documentation hub for the Darbot Copilot Chat application.
It complements rather than replaces the root [README](../README.md) and the
component-specific guides already maintained with the source.

## Evidence and renderer

- **Extracted facts** are marked `[Extracted]`. They are verified against source files in this
  repository at revision `9a0434fd3cfddf567fb4dbf3003804c87f765997`.
- **Inferences** are marked `[Inference]`. They describe a likely workflow from extracted
  facts and are not API guarantees.
- No repository-owned MkDocs, Docusaurus, VitePress, Jekyll, or other documentation
  renderer is configured. The [landing page](./index.html) is therefore a framework-free
  static HTML preview; the detailed documents use Markdown and can be read directly on
  GitHub. **[Extracted: repository file inventory and `.github/workflows/`]**

## Start here

1. Read the [root setup instructions](../README.md#instructions).
2. Install the required SDKs and configure an AI service.
3. Start the backend and frontend from `scripts/`.
4. Open `http://localhost:3000`; check backend health at
   `https://localhost:40443/healthz`.

**[Extracted]** The setup scripts write API keys to .NET user secrets, create
`webapi/appsettings.Development.json`, and create `webapp/.env`.
See [`scripts/Configure.ps1`](../scripts/Configure.ps1) and
[`scripts/configure.sh`](../scripts/configure.sh).

### Windows quick start

```powershell
cd scripts
.\Install.ps1
.\Configure.ps1 -AIService AzureOpenAI -APIKey <API_KEY> -Endpoint <AZURE_OPENAI_ENDPOINT>
.\Start.ps1
```

For OpenAI, omit `-Endpoint` and use `-AIService OpenAI`. The configuration script requires
`-CompletionModel` and `-EmbeddingModel` only when overriding its defaults. **[Extracted:
`scripts/Configure.ps1`, `scripts/Variables.ps1`]**

### Linux/macOS quick start

```bash
cd scripts
./configure.sh --aiservice AzureOpenAI --apikey <API_KEY> --endpoint <AZURE_OPENAI_ENDPOINT>
./start.sh
```

Install prerequisites first with `./install-apt.sh` on Ubuntu/Debian or
`./install-brew.sh` on macOS. For OpenAI, omit `--endpoint` and use
`--aiservice OpenAI`. **[Extracted: `scripts/install-apt.sh`, `scripts/install-brew.sh`,
`scripts/configure.sh`, `scripts/start.sh`]**

### Requirements

- **[Extracted]** The .NET projects in the solution target `net8.0`; use a .NET SDK capable
  of building that target. Evidence: `webapi/CopilotChatWebApi.csproj`,
  `memorypipeline/CopilotChatMemoryPipeline.csproj`, and the other project files listed by
  `CopilotChat.sln`.
- **[Extracted]** The frontend uses React 18, TypeScript 5.5, and Yarn 1 scripts. Evidence:
  `webapp/package.json`.
- **[Extracted]** An OpenAI or Azure OpenAI API key is required. The configuration defaults
  are `gpt-4o` and `text-embedding-ada-002`. Evidence: `scripts/Variables.ps1`.

## Architecture

| Component | Repository source | Verified responsibility |
| --- | --- | --- |
| Frontend | [`webapp/`](../webapp/) | React 18 application that starts on port 3000 in development and calls the backend URI from `REACT_APP_BACKEND_URI`. |
| Web API | [`webapi/`](../webapi/) | ASP.NET Core controllers, SignalR, authentication/authorization, Semantic Kernel, Kernel Memory, MCP, browser automation, plugins, and Swagger. |
| Memory pipeline | [`memorypipeline/`](../memorypipeline/) | Worker project for distributed Kernel Memory document ingestion. |
| Shared library | [`shared/`](../shared/) | Shared service and memory configuration types used by the backend components. |
| Plugins | [`plugins/`](../plugins/) | Optional plugin services and authentication examples. |
| Import tool | [`tools/importdocument/`](../tools/importdocument/) | Command-line document import utility. |

**[Extracted: `CopilotChat.sln`, `webapi/Program.cs`, project manifests, and
`webapp/package.json`]**

**[Inference]** A normal chat request flows from the React client to a Web API controller,
through Semantic Kernel and Kernel Memory services, while SignalR relays updates to clients.
This flow is inferred from the service registration and hub/controller inventory; inspect the
controller and service implementations for current behavior.

## Configuration

| Area | Primary source | Notes |
| --- | --- | --- |
| AI providers, memory, storage, prompts, plugins, CORS, authentication | [`webapi/appsettings.json`](../webapi/appsettings.json) | Keep secrets in .NET user secrets or Key Vault, not committed JSON. |
| Generated development backend and frontend settings | [`scripts/Configure.ps1`](../scripts/Configure.ps1), [`scripts/configure.sh`](../scripts/configure.sh) | The scripts configure `appsettings.Development.json`, user secrets, and `webapp/.env`. |
| Frontend backend URL and optional test credentials | [`webapp/.env.example`](../webapp/.env.example) | The default backend URI is `https://localhost:40443/`. Never commit real test credentials. |
| Azure AD | [Root Azure AD instructions](../README.md#optional-enable-backend-authentication-via-azure-ad) | Authentication types exposed in base configuration are `None` and `AzureAd`. |
| Distributed memory services | [`memorypipeline/README.md`](../memorypipeline/README.md), [`docker/docker-compose.yaml`](../docker/docker-compose.yaml) | The supplied compose topology includes Qdrant and RabbitMQ. |
| Production settings | [`PRODUCTION.md`](../PRODUCTION.md), [`SECURITY_GUIDE.md`](../SECURITY_GUIDE.md) | Follow the deployment and security guidance before exposing a service. |

## Main APIs and workflows

**[Extracted]** Development mode exposes Swagger at `/swagger`, a health endpoint at
`/healthz`, and the SignalR hub at `/messageRelayHub`. Evidence:
[`webapi/Program.cs`](../webapi/Program.cs).

The Web API controllers expose these main route groups:

| Area | Representative routes | Source |
| --- | --- | --- |
| Chats and messages | `POST /chats`, `GET /chats`, `GET /chats/{chatId}`, `POST /chats/{chatId}/messages` | `webapi/Controllers/ChatHistoryController.cs`, `webapi/Controllers/ChatController.cs` |
| Documents and memories | `POST /documents`, `POST /chats/{chatId}/documents`, `GET /chats/{chatId}/memories` | `webapi/Controllers/DocumentController.cs`, `webapi/Controllers/ChatMemoryController.cs` |
| Participants, archives, plugins | `/chats/{chatId}/participants`, `/chats/{chatId}/archive`, `/pluginManifests` | Controllers under `webapi/Controllers/` |
| Browser sessions | `/api/Browser/sessions`, plus start, stop, navigate, screenshot, execute, and content routes | [`webapi/Controllers/BrowserController.cs`](../webapi/Controllers/BrowserController.cs), [`BROWSER_GUIDE.md`](../BROWSER_GUIDE.md) |
| MCP | `/api/MCP/server/*`, `/api/MCP/connections*`, `/api/MCP/messages`, `/api/MCP/tools` | [`webapi/Controllers/MCPController.cs`](../webapi/Controllers/MCPController.cs), [`MCP_GUIDE.md`](../MCP_GUIDE.md) |
| Service and health | `/info`, `/authConfig`, `/maintenanceStatus`, `/healthz` | Service and maintenance controllers plus `webapi/Program.cs` |
| Speech | `/speechToken` | `webapi/Controllers/SpeechTokenController.cs` |

The executable Swagger UI is the authoritative contract for the running revision. These
route lists are an entry point, not a replacement for request/response schemas.

### Common workflows

- **Chat and collaboration:** create or load a chat, then send messages and receive updates
  through HTTP and SignalR. Evidence: chat controllers and
  [`webapi/Hubs/MessageRelayHub.cs`](../webapi/Hubs/MessageRelayHub.cs).
- **Document ingestion:** upload documents through the API. The default memory
  configuration uses in-process orchestration; distributed orchestration uses the optional
  memory pipeline. Evidence: `webapi/appsettings.json`, `webapi/README.md`, and
  `memorypipeline/README.md`.
- **Browser automation:** create a browser session, start it, navigate, inspect, or act, and
  stop it. See [`BROWSER_GUIDE.md`](../BROWSER_GUIDE.md).
- **MCP:** configure the server or a connection, connect, then exchange messages and use
  tools. See [`MCP_GUIDE.md`](../MCP_GUIDE.md) and the implemented controller.

## Build, lint, and test

Run commands from the repository root unless a working directory is shown.

| Purpose | Verified command |
| --- | --- |
| Build the .NET solution | `dotnet build CopilotChat.sln` |
| Check .NET formatting | `dotnet format CopilotChat.sln --verify-no-changes` |
| Install frontend dependencies reproducibly | `yarn install --frozen-lockfile` (in `webapp/`) |
| Build frontend | `yarn build` (in `webapp/`) |
| Check frontend formatting | `yarn format` (in `webapp/`) |
| Lint frontend | `yarn lint` (in `webapp/`) |
| Run frontend unit tests non-interactively | `yarn test --watchAll=false` (in `webapp/`) |
| Run integration tests | `dotnet test integration-tests/ChatCopilotIntegrationTests.csproj --logger trx` |
| Run browser tests | `yarn playwright test` (in `webapp/`; requires the running-service test setup) |

**[Extracted: `webapp/package.json`, `.github/workflows/copilot-build-frontend.yml`,
`.github/workflows/copilot-run-integration-tests.yml`,
`.github/workflows/copilot-test-e2e.yml`, and `CONTRIBUTING.md`]**

## Troubleshooting

- If chats fail to load while Azure AD is enabled, confirm the browser account and the
  configured tenant match; private browsing or clearing credentials may help.
- If the frontend cannot reach the backend, verify that
  `https://localhost:40443/healthz` returns `Healthy` and accept the local development
  certificate when required.
- If Yarn behaves unexpectedly, check for Yarn 2 or later; the frontend declares
  `yarn@1.22.19`.
- If a completion model rejects requests, verify that the configured deployment supports
  chat completions.
- Browser and MCP setup failures have specialized diagnostics in
  [`BROWSER_GUIDE.md`](../BROWSER_GUIDE.md#troubleshooting) and
  [`MCP_GUIDE.md`](../MCP_GUIDE.md#troubleshooting).

**[Extracted: root `README.md`, `BROWSER_GUIDE.md`, `MCP_GUIDE.md`, and
`webapp/package.json`]**

## Guide index

- [Setup and full project README](../README.md)
- [Browser integration](../BROWSER_GUIDE.md)
- [MCP integration](../MCP_GUIDE.md)
- [Production deployment](../PRODUCTION.md)
- [Security](../SECURITY_GUIDE.md)
- [Backend](../webapi/README.md)
- [Frontend](../webapp/README.md)
- [Memory pipeline](../memorypipeline/README.md)
- [Plugins](../plugins/README.md)
- [Integration tests](../integration-tests/README.md)
- [Document import tool](../tools/importdocument/README.md)

## Source evidence index

Substantive documentation claims above were checked against this revision:
`9a0434fd3cfddf567fb4dbf3003804c87f765997`.

| Claim group | Source paths |
| --- | --- |
| Runtime composition | `webapi/Program.cs` |
| Project/framework inventory | `CopilotChat.sln`, all checked-in `*.csproj` files |
| Frontend commands and dependencies | `webapp/package.json`, `webapp/.env.example` |
| Setup and generated configuration | `scripts/Install.ps1`, `scripts/Configure.ps1`, `scripts/configure.sh`, `scripts/start.sh`, `scripts/start-backend.sh`, `scripts/start-frontend.sh` |
| Backend defaults and configuration | `webapi/appsettings.json`, `webapi/README.md` |
| API route inventory | `webapi/Controllers/`, `webapi/Hubs/MessageRelayHub.cs` |
| Distributed workflow | `memorypipeline/README.md`, `docker/docker-compose.yaml` |
| CI/build/lint/test commands | `.github/workflows/copilot-build-frontend.yml`, `.github/workflows/copilot-run-integration-tests.yml`, `.github/workflows/copilot-test-e2e.yml`, `CONTRIBUTING.md` |
| Troubleshooting | `README.md`, `BROWSER_GUIDE.md`, `MCP_GUIDE.md` |

