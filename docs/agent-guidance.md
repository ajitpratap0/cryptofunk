# CryptoFunk Agent Reference

Read this file for architecture and operational context. Safety and completion rules live in `../AGENTS.md` and take precedence.

## Data flow

```text
External MCP market data
  -> MCP orchestrator
  -> internal MCP servers (market, indicators, risk, orders)
  -> analysis and strategy agents
  -> weighted consensus
  -> risk-agent veto and position sizing
  -> paper/live order execution
  -> PostgreSQL + TimescaleDB + pgvector
  -> Prometheus + Grafana + AlertManager
```

Internal servers use Streamable HTTP (`POST /mcp` JSON-RPC and `GET /mcp` streaming). External CoinGecko-style providers may use legacy SSE. `MCPServerConfig.Type` is `http` for internal servers and `sse` for legacy external providers; both use the URL field.

## Ports

| Port | Service |
|---:|---|
| 8080 | REST/WebSocket API |
| 8081 | Orchestrator, status, and metrics |
| 8090-8094 | Market, order, risk, technical-indicator, and Polymarket MCP servers |
| 9101-9102 | Technical and trend agent metrics |
| 9104-9109 | Sentiment, orderbook, reversion, arbitrage, risk, and Polymarket agent metrics |
| 9110-9114 | MCP server metrics |

Port 9103 is intentionally unused. MCP server metrics are disabled unless `--metrics-port` is supplied. Keep `deployments/prometheus/prometheus.yml` consistent with executable flags.

## Service and package map

- `internal/agents`: common agent infrastructure.
- `internal/orchestrator`: voting and consensus.
- `internal/exchange`: exchange abstraction and paper mock.
- `internal/risk`: veto, sizing, and safety calculations.
- `internal/market`: market clients and cache.
- `internal/indicators`: cinar/indicator adapters.
- `internal/db`: pgxpool database layer.
- `internal/llm`: Bifrost/LLM integration.
- `internal/memory`: semantic and procedural agent memory.
- `internal/metrics`, `internal/audit`, `internal/alerts`: operational controls.
- `internal/config`, `internal/validation`, `internal/deps`: boundaries and wiring.

Standalone MCP server processes use the shared internal MCP package. They register raw tools and run on the documented default port. Keep transport responses free of stdout log noise; zerolog writes to stderr.

## Database

The primary schema includes trading sessions, positions, orders, trades, agent signals/status, LLM decisions, candlesticks, and performance metrics. TimescaleDB backs time-series tables; pgvector backs embeddings. The connection pool is configured in `internal/db/db.go`.

Migrations live under `migrations/`. Inspect `task db-status` before changes. `task db-backup` is the recovery step before an approved destructive reset or migration. Never run `task db-reset` without approval.

## Trading mode and risk

Paper exchange behavior models slippage, market impact, and partial fills. Live exchange behavior can reach real accounts. Config and environment overrides can select the mode, so enforcement must occur at the final execution boundary as well as config parsing.

Circuit breakers halt trading for conditions such as excessive drawdown, volatility, or order rate. Preserve the risk agent's veto authority and test failure-safe behavior.

## Configuration

Configuration lives under `configs/`; environment variables prefixed `CRYPTOFUNK_` override it through Viper. Consult `.env.example` for names but never copy values from private environment files.

In Kubernetes, agents use service DNS names for internal MCP URLs rather than localhost. Preserve the existing `CRYPTOFUNK_MCP_INTERNAL_*_URL` override scheme and `/mcp` suffix.

## Frontends

`web/dashboard` is a Next.js 15/React 19 app. Typical checks are `npm run type-check`, `npm run test`, and `npm run build`.

`web/explainability` is a Vite/React app. Typical checks are `npm run test:run` and `npm run build`.

Inspect each current `package.json` and lockfile before running commands or changing animation dependencies; do not infer package state from old guidance.

## Health and observability

Expected local endpoints include:

```text
http://localhost:8081/health
http://localhost:8081/liveness
http://localhost:8081/readiness
http://localhost:8081/api/v1/status
http://localhost:8081/metrics
http://localhost:8080/health
```

Prometheus commonly runs at 9090, Grafana at 3000, and AlertManager at 9093. Treat these as local defaults and verify current configuration before diagnosis.

For an unresponsive MCP server, inspect process state and stderr, then use its health endpoint. Do not restart shared services without approval. For database failures, inspect compose status and readiness before considering migration or reset actions.

## Further reading

- `TASKS.md`: current roadmap and implementation priorities.
- `docs/MCP_INTEGRATION.md`: MCP architecture.
- `docs/LLM_AGENT_ARCHITECTURE.md`: agent model and orchestration.
- `docs/OPEN_SOURCE_TOOLS.md`: technology rationale.
