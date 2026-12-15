# Contributing to Finolo AI

Thanks for helping! This guide applies to every repository in the FinoloAI organisation.

## Where things live

| Change | Repo |
|---|---|
| Models, metrics, backtests | [finoloai-ml](https://github.com/FinoloAI/finoloai-ml) |
| API, auth, Groww, database | [finoloai-app](https://github.com/FinoloAI/finoloai-app) |
| Web UI | [finoloai-dashboard](https://github.com/FinoloAI/finoloai-dashboard) |
| Deployment, CI/CD | [finoloai-infra](https://github.com/FinoloAI/finoloai-infra) |

## Workflow

1. Open an issue first for anything bigger than a small fix.
2. Branch from `main` (`feat/…`, `fix/…`, `docs/…`).
3. Keep CI green: each repo's README lists the commands (`pytest -q`, `npm run lint && npm run build`).
4. Open a pull request using the template; one focused change per PR.
5. A maintainer reviews and merges. Images are published from `main` and deployed from finoloai-infra.

## Ground rules

- **No investment advice.** Finolo is not SEBI-registered. Do not add buy/sell/hold signals, ratings, price
  targets, forecasts on current data or "top picks". Model scores belong only in the Strategy Lab, on past
  periods. Market-wide data must respect `PUBLIC_DATA_LAG_DAYS`. If you are unsure, ask in the issue first.
- **Never commit secrets** (`.env`, API keys, Groww credentials, private keys).
- **Engine changes:** add tests, bump the version in `pyproject.toml`, tag a release (`v0.x.y`), then update
  the pin in finoloai-app's `requirements.txt`.
- **Database changes:** include an Alembic migration (`alembic revision --autogenerate`); CI checks that
  models and migrations match.
- Be kind and constructive in reviews and discussions.
