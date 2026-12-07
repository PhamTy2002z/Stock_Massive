<div align="center">

<img src="apps/web/public/visgnite-mark.svg" alt="VisgniteAI logo" width="72">

# VisgniteAI

**A self-hosted research desk for Vietnamese stocks.**

Follow a watchlist, compare companies, and investigate questions about the stocks
you own or watch in Alpha Desk.

[Quickstart](#quickstart) · [What you can do](#what-you-can-do) ·
[Self-hosting](#self-hosting) · [Contributing](#contributing) · [License](#license)

</div>

## What you can do

Start with a few tickers you follow and work from a market move to a research
question within the same workspace.

| If you want to… | Use… |
| --- | --- |
| Keep a short list of companies to follow | **Watchlist** to save tickers and return to them from your account. |
| Understand a company in context | **Stock data** to review prices, volume, and financials, then compare with sector peers. |
| Find unusual trading activity | **Volume spike reports** to see flagged tickers, how much of the market was evaluated, and how fresh the data is. |
| Ask a question and come back to it later | **Alpha Desk** to run a research conversation with streamed updates and saved threads. A configured model provider is required. |

For example, open a company from your watchlist, review its recent volume, and
ask Alpha Desk how its move compares with sector peers. The available data
depends on your upstream providers and the snapshots collected so far.

## Quickstart

Use Docker with Compose v2, Node.js 22, and pnpm 9. Docker runs FastAPI,
PostgreSQL, and Redis. Next.js runs on your machine during development.

> This branch still depends on Vnstock 4.x. The provider retired authentication
> for that version, which can block fresh installations or data collection.
> See the [Vnstock migration notice](https://vnstocks.com/onboard-member/migration).

Clone the repository and create your local configuration files.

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

Open the web workspace and create an account. The API applies migrations on
startup, and a new database starts empty. Use `pnpm logs:api` if the API does
not start and `pnpm stop` to stop Docker services while preserving data.

## Architecture

Next.js serves the workspace. FastAPI exposes routes under `/api/v1` and uses
PostgreSQL for application data, Redis for caching and rate limiting, and
Alembic for schema changes.

The collector writes normalized snapshots for a defined universe of tickers.
The [serving-path reference](docs/serving-path.md) identifies which endpoints
read the store and which consult a provider. See
[the streaming topology](docs/streaming-topology.md) for the Alpha Desk
request and event flow.

## Self-hosting

Use `pnpm dev:full` to run the development stack entirely in Docker. For
production, use the [production Compose file](docker-compose.prod.yml). Set
`DATABASE_URL` and `AUTH_SECRET` before starting it. Enable the `db` profile
if PostgreSQL will run on the same host. The
[root package scripts](package.json) list available local commands.

## Contributing

Use `develop` as the integration branch for code changes. Follow
[the repository guide](AGENTS.md) for the branch workflow and verification
requirements. Run backend tests with `make -C apps/api test` in a configured
Python 3.12 environment. Run frontend checks with
[the web package scripts](apps/web/package.json). The
[evaluation guide](docs/agents/eval-battery.md) covers paid model evaluations.

## License

The source code is available under the [MIT license](LICENSE). Market data is
subject to the terms of its providers.
