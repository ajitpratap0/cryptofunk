# CryptoFunk Agent Instructions

These instructions extend the user's global policy. This repository can execute real-money trades; safety constraints below are mandatory. Read `docs/agent-guidance.md` for ports, data flow, configuration, database, and troubleshooting details.

## Safety boundary

- PAPER is the default. Never run `task run-live`, set LIVE mode, place real orders, or use real exchange credentials without Ajit's explicit confirmation.
- The risk agent must approve a strategy before live execution.
- Ask before `task db-reset`, destructive migrations, Kubernetes apply/deploy, touching secrets, or restarting MCP/external services.
- Do not expose, copy, invent, or migrate API keys or gateway tokens.
- Inspect existing user changes and active agents; work in an isolated branch/worktree and one owned file scope.

## Project

CryptoFunk is a Go multi-agent trading system coordinated through MCP. Analysis and strategy agents emit signals, the orchestrator aggregates weighted votes, the risk agent can veto, and the order executor supports paper and live modes.

- Module: `github.com/ajitpratap0/cryptofunk`.
- Go version: inspect `go.mod` (currently Go 1.25.0).
- Task is the authoritative runner; inspect `Taskfile.yml` before selecting commands.
- Current roadmap and blockers live in `TASKS.md`; do not rely on old completion percentages.

## Core commands

```bash
task build
task validate
task test
task test-unit
task test-integration
task test-fast
task lint
task check
```

`task test` includes race detection and coverage. Use a focused test while iterating:

```bash
go test -v -run TestPlaceMarketOrder ./internal/exchange/...
```

Local infrastructure commands such as `task docker-up`, `task db-migrate`, and `task dev` mutate local state or start services. Use them only when the task requires it and inspect state first. `task db-reset` always requires approval.

## Architecture

- `cmd/orchestrator/`: MCP orchestration and weighted consensus.
- `cmd/mcp-servers/`: market data, technical indicators, risk analysis, and order execution.
- `cmd/agents/`: analysis, strategy, and risk-agent executables.
- `cmd/api/`, `cmd/telegram-bot/`, `cmd/migrate/`: API, notifications, migrations.
- `internal/`: agent, exchange, risk, market, MCP, database, LLM, config, metrics, and validation packages.
- `migrations/`: PostgreSQL/TimescaleDB/pgvector schema history.
- `deployments/`: Kubernetes, Prometheus, and Grafana assets.
- `web/dashboard/`: Next.js/React dashboard.
- `web/explainability/`: Vite/React decision-explainability UI.

Internal MCP servers use Streamable HTTP at `/mcp`; external providers may use legacy SSE. Preserve the `MCPServerConfig.Type` distinction and do not route in-cluster clients through `localhost`.

## Implementation conventions

- Use zerolog and write MCP server logs to stderr.
- Wrap Go errors with operation context.
- Validate all external and user input at boundaries.
- Use UUIDs for business entities and existing serial/time-series patterns where established.
- cinar/indicator v2 is channel-based; preserve channel consumption and cancellation behavior.
- All `CRYPTOFUNK_*` environment variables can override config. Treat environment-driven LIVE mode as security-sensitive.
- Verify `trading_mode` at the final order boundary; fail safe to PAPER.

## Testing and review

- Run Go tests with race detection; integration tests use the `integration` build tag via the documented Task target.
- Auth, exchange, order execution, risk, trading-mode, and secret-handling changes require targeted security review.
- Trading logic needs paper-mode coverage, circuit-breaker cases, and risk-veto behavior.
- MCP changes need transport, metrics-port, health, and configuration coverage.
- Frontend changes use each app's checked-in npm lockfile and its documented typecheck/build/test scripts.

## Deployment and operations

- Review Kubernetes diffs before any apply; deployment requires approval.
- MCP server metrics are opt-in via `--metrics-port`; keep Prometheus ports aligned with deployment config.
- Health, readiness, and metrics endpoints are documented in `docs/agent-guidance.md`.
- Do not start, stop, or restart shared MCP servers or external services without asking.

## Git and completion

- Use the repository's Conventional Commit and PR workflow.
- Never bypass hooks, force-push protected branches, or commit `.env` files.
- Before completion, run `task check` plus task-specific integration/frontend checks and report any unavailable external-service validation.
