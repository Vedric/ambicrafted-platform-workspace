![AmbiCrafted — Local AI for incident investigation](.github/project-banner.svg)

# AmbiCrafted · AI for SRE investigations

An alert says **“PostgreSQL: too many clients already.”** Which runbook applies? What evidence supports the diagnosis? AmbiCrafted lets an on-call engineer inspect the source passages before deciding whether to accept the proposed report.

<p align="center">
  <img src="https://s3.dualstack.us-east-2.amazonaws.com/pythondotorg-assets/media/files/python-logo-only.svg" height="32" alt="Python" title="Python"> &nbsp;
  <img src="https://avatars.githubusercontent.com/u/182288589?s=200&v=4" height="32" alt="MCP" title="MCP"> &nbsp;
  <img src="https://avatars.githubusercontent.com/u/151674099?s=200&v=4" height="32" alt="Ollama" title="Ollama"> &nbsp;
  <img src="https://avatars.githubusercontent.com/u/73504361?s=200&v=4" height="32" alt="Qdrant" title="Qdrant"> &nbsp;
  <img src="https://www.postgresql.org/media/img/about/press/elephant.png" height="32" alt="PostgreSQL" title="PostgreSQL"> &nbsp;
  <img src="https://avatars.githubusercontent.com/u/156354296?s=200&v=4" height="32" alt="FastAPI" title="FastAPI"> &nbsp;
  <img src="https://react.dev/favicon.ico" height="32" alt="React" title="React"> &nbsp;
  <img src="https://avatars.githubusercontent.com/u/5429470?s=200&v=4" height="32" alt="Docker" title="Docker"> &nbsp;
  <img src="https://github.com/cncf/artwork/raw/main/projects/opentelemetry/icon/color/opentelemetry-icon-color.svg" height="32" alt="OpenTelemetry" title="OpenTelemetry"> &nbsp;
  <img src="https://avatars.githubusercontent.com/u/7195757?s=200&v=4" height="32" alt="Grafana" title="Grafana">
</p>

[Investigation flow](#investigation-flow) · [Installation](#installation) · [First session](#first-session) · [Operations](#operations) · [Qualification](#qualification)

> **Local data boundary**  
> This workspace serves one trusted operator. Incident text and model-derived extracts stay on the local inference path. Reserve external gateway aliases for public or synthetic inputs. The agent cannot execute remediation.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/welcome-dark.png">
  <img src="docs/media/welcome-light.png" alt="AURA welcome screen with annotated local controls">
</picture>

*Captured with synthetic data.* [Workspace](docs/media/workspace-dark.png) · [Assistant](docs/media/assistant-dark.png) · [Trust boundaries](docs/media/architecture-light.png) · [Capture provenance](docs/media/provenance.json)

## Investigation flow

```mermaid
flowchart TD
  A[Local alert] --> B[Extract symptoms and triage]
  B --> C[Local reasoning]
  C --> D[Read-only MCP tools]
  D --> E[Search Qdrant and read runbooks]
  E --> F[Match proposed actions to source passages]
  F --> G{Operator review in LangGraph}
  G -->|Approve| H[Deliver report]
  G -->|Decline| I[Stop without delivery]
```

A matching paragraph establishes where a recommendation came from. The operator still checks whether it applies to this service, environment and incident.

| Layer | Components | Responsibility |
| --- | --- | --- |
| Inference | LiteLLM, Ollama, PostgreSQL | Route requests, restrict virtual keys, account for usage and generate embeddings locally. |
| Evidence | Qdrant, MCP, versioned runbooks | Search the `runbooks-current` alias and read the complete passage behind a citation. |
| Review | Python, LangGraph | Checkpoint an investigation while the operator reviews the proposed diagnosis. |
| Interface | React, FastAPI, SSE | Stream progress, review evidence and manage approvals through the authenticated control API. |
| Telemetry | OpenTelemetry, Tempo, Prometheus, Grafana | Connect a trace to service health, request timing and dashboard metrics. |

<a name="install"></a>

## Installation

The reference host runs Ubuntu 24.04 amd64, including WSL2 with systemd. Check [host tools](docs/HOST-TOOLS.md) and [GPU and memory requirements](CLAUDE.md) first. Document extraction requires bubblewrap, libseccomp2 and Linux namespaces. Optional Neo4j memory requires an x86-64-v3 CPU.

Use the committed lockfiles. The reference environment uses uv 0.13.4, Node 22.23.3, npm 11.10.0, Docker Compose and Ollama 0.32.15.

```bash
export PATH="$HOME/.local/bin:$PATH"
uv python install 3.14.7 3.13.15
./plateforme prerequis
```

1. Follow the [gateway setup](gateway/README.md). Prepare the private gateway environment from `gateway/.env.example`, provision service authentication with `uv run --locked scripts/securiser_services.py` and start the six core services. The setup requires `apache2-utils`.
2. Follow the [model guide](models/README.md) and verify the model digests. Installation requires network access.
3. Create restricted credentials, review the local environment and index the runbooks.

```bash
uv run --locked scripts/plateforme.py creer-cles
# Review the repository's .envrc before granting access.
direnv allow
uv sync --locked --project agents/sre-agent --extra graphe
uv sync --locked --project mcp-servers/runbooks
uv run --locked --directory mcp-servers/runbooks indexer.py
uv run --locked scripts/plateforme.py verifier
```

## First session

### 🧭 Compare the two analysis modes

Use a synthetic alert first. The first command produces a proposal for review. The second pauses at a durable approval checkpoint.

```bash
uv run --locked --directory agents/sre-agent sre-agent 'PostgreSQL: too many clients already'
uv run --locked --directory agents/sre-agent --extra graphe sre-agent-graph 'PostgreSQL: too many clients already'
```

| Graph exit code | Meaning | Next step |
| --- | --- | --- |
| `10` | Awaiting approval | Inspect the cited evidence. Prefix the printed resume command with `uv run --locked --directory agents/sre-agent --extra graphe` to use the project environment. Keep the thread and checkpoint arguments. |
| `4` | Proposal declined | No diagnosis was delivered. Revisit the input or the source material. |

### Open the private console

<details>
<summary><strong>Build the console and install local speech</strong></summary>

```bash
uv sync --locked --all-extras --project agents/sre-agent
uv sync --locked --project mcp-servers/runbooks
uv sync --locked --project apps/control-api
uv sync --locked --project apps/voice
uv run --locked --project apps/voice voix-locale installer
cd apps/console
npm ci
npm run build
cd ../..
./plateforme installer-service --demarrer
./plateforme preparation
./plateforme ouvrir
```

The [console](http://127.0.0.1:8787) accepts a one-use ticket from `ouvrir`. Set a password in **Settings → Console password** or use `./plateforme mot-de-passe`. See [console operations](docs/CONSOLE.md) and [voice licensing](docs/VOICE.md).

</details>

Start in **Readiness**, investigate incomplete checks, then open **Missions**. Pick one of 18 presets and replace the example brief with observed facts. AURA supports local English and French speech. Voice conversations have no approval or execution authority.

[First session](docs/PERSONAL-USE.md) · [Mission walkthrough](docs/CLIENT-WORKFLOW.md) · [Saved reports](docs/AURA-ARTIFACTS.md) · [Memory](docs/MEMORY.md) · [Conversations](docs/CONVERSATIONS.md)

## Operations

The [NEXUS gateway](docs/MCP-GATEWAY.md) exposes four runbook tools and eleven read-only control tools. Start the control API before using the latter. Keep credentials out of MCP configuration and connect confidential tools only to trusted local clients.

[Grafana](docs/MONITORING.md) provides six operational views. A missing measurement and a measured zero mean different things. Probe duration measures a health check, not model latency.

```bash
uv run --locked scripts/sauvegarder.py
uv run --locked scripts/tester_restauration.py /path/to/private/backup
```

Review [recovery](docs/RECOVERY.md) and [retention](docs/OPERATIONS.md) before enabling `uv run --locked scripts/plateforme.py installer-retention`. It installs user timers for daily backups and cleanup of checkpoints and backups older than 14 days.

## Qualification

The [24 October 2026 report](docs/QUALIFICATION-2026-10-24.md) covers the reference workstation. The 73 synthetic cases were used for regression testing. None remain as unseen holdouts. Physical audio acceptance, validation on another machine and a signed release are separate milestones.

[Architecture](docs/ARCHITECTURE.md) · [Evaluation scope](evals/README.md) · [Security](SECURITY.md) · [Dependency risks](docs/DEPENDENCIES.md) · [Contributing](CONTRIBUTING.md) · [All documentation](docs/README.md)

## License

[Apache-2.0](LICENSE) covers project code. See the [diagram](apps/console/public/notices/README.txt) and [audio](apps/console/public/audio/NOTICE.md) notices for third-party terms. Source releases exclude private runtime images, model weights and operator data.
