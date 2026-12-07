# VisgniteAI

VisgniteAI is a self-hosted research workspace for Vietnamese equities. Build a
watchlist, review company financials and market data, and ask research questions
in Alpha Desk. The repository is named Stock Massive.

## What you can do

Use the workspace to track the stocks you follow and compare them with sector
peers. Volume spike reports include data coverage and freshness. Alpha Desk
stores conversation threads and streams updates as answers are generated. Enable
it and configure a model provider to use the chat features.

## Run locally

Install Docker with Compose v2, Node.js 22, and pnpm 9. The development workflow
runs PostgreSQL, Redis, and FastAPI in Docker and Next.js on your machine.

> This branch still depends on Vnstock 4.x. The provider retired authentication
> for that version, which can block fresh installations or data collection.
> See the [Vnstock migration notice](https://vnstocks.com/onboard-member/migration).

Clone the repository and create private configuration files from the templates.

```sh
git clone https://github.com/PhamTy2002z/Stock_Massive.git
cd Stock_Massive
cp .env.example .env
cp apps/web/.env.example apps/web/.env.local
openssl rand -base64 32
```

Set `AUTH_SECRET` in the root `.env` to the generated value. Use
[the environment template](.env.example) to configure data providers and Alpha
Desk. Set `POSTGRES_PORT` if the default database port is in use.

```sh
pnpm dev:web:install
pnpm dev
```

| Service | Default address |
| --- | --- |
| Web workspace | [localhost:3000](http://localhost:3000) |
| API health | [localhost:8000/health](http://localhost:8000/health) |
| Interactive API docs | [localhost:8000/docs](http://localhost:8000/docs) |
| PostgreSQL | `localhost:5432` |

The API applies database migrations on startup. A new database starts empty.
Provider-backed features depend on upstream access and collected data. Use
`pnpm dev:full` to run the frontend in Docker too, `pnpm logs:api` to inspect
the API, and `pnpm stop` to stop Docker services while preserving data. See
[the root scripts](package.json) for additional commands.

## Architecture

Next.js serves the workspace. FastAPI exposes routes under `/api/v1` and uses
PostgreSQL for application data, Redis for caching and rate limiting, and
Alembic for schema changes.

The collector writes normalized snapshots for a defined universe of tickers.
The [serving-path reference](docs/serving-path.md) identifies which endpoints
read the store and which consult a provider. See
[the streaming topology](docs/streaming-topology.md) for the Alpha Desk
request and event flow.

## Development and deployment

Use `develop` as the integration branch for code changes. Follow
[the repository guide](AGENTS.md) for the branch workflow and verification
requirements. Run backend tests with `make -C apps/api test` in a configured
Python 3.12 environment. Run frontend checks with
[the web package scripts](apps/web/package.json). The
[evaluation guide](docs/agents/eval-battery.md) covers paid model evaluations.

The [production Compose file](docker-compose.prod.yml) defines deployment
services. Set `DATABASE_URL` and `AUTH_SECRET` before starting it. Use the
`db` profile if PostgreSQL will run on the same host.

## License

The source code is available under the [MIT license](LICENSE). Market data is
subject to the terms of its providers.
