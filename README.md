<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-nascar</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-nascar/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-nascar/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-nascar/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-nascar?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/nascar/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-nascar</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

NASCAR schedules, results, standings, lap times and pit stops as ordinary DuckDB tables,
fetched on demand from the JSON feeds behind nascar.com for the three national series: the
**NASCAR Cup Series**, the **NASCAR O'Reilly Auto Parts Series** (formerly Xfinity) and the
**NASCAR Craftsman Truck Series**. It needs no credentials, and it does not rehost or persist
a NASCAR dataset.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/nascar/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'nascar' AS nascar (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-nascar@v0.3.1 vgi-nascar'
);

-- The current season's schedule covers all three national series.
SELECT count(DISTINCT series_id) = 3 AS populated
FROM nascar.main.current_schedule;

-- Every current standings row has a driver and a non-negative points total.
SELECT count(*) > 0 AND bool_and(
  points >= 0
) AND count(driver_id) = count(*) AS valid
FROM nascar.main.current_standings;

-- Ryan Blaney won the 2026 Cup Series Championship Race (race 5601).
SELECT driver_name
FROM nascar.main.race_results(5601, season := 2026)
WHERE finishing_position = 1;
```

## Documentation

- **[Orchard: vgi-nascar](https://query.farm/products/orchard/connectors/nascar/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/nascar/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
