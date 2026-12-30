# H3 Cookbook

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) ![GitHub](https://img.shields.io/github/stars/ZQM-Computing/h3-cookbook?style=social)
[![CI](https://github.com/ZQM-Computing/h3-cookbook/actions/workflows/ci.yml/badge.svg)](https://github.com/ZQM-Computing/h3-cookbook/actions/workflows/ci.yml)


## Purpose and scope

An **H3 geospatial indexing and hexagonal aggregation cookbook** for point-to-cell conversion, spatial binning, visualization, resolution comparisons, and DuckDB integration. Deterministic fixtures and automated checks illustrate the documented patterns for GIS analysts and data engineers. Choose cell resolution and aggregation methods based on the analytical question, scale, and privacy context; aggregated geography can still carry disclosure risk.

Data scientists, urban planners, and logistics analysts who aggregate point data into hierarchical global cells. H3 uses mostly hexagonal cells with a small number of pentagons; cell area and shape vary by location, so H3 should not be treated as an equal-area grid.

## Status

**Status:** Active, public.

**What this repository is:** H3 hexagonal hierarchical grid patterns — point-to-cell indexing, binning and aggregation, visualization, grid comparisons, and DuckDB integration.

**What it contributes:** Part of the ZQM Computing public geospatial portfolio. This repository provides runnable H3 examples and supporting documentation; its suitability for a specific workflow depends on the user's data, runtime, and validation requirements. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository provides runnable H3 examples and automated checks. CI results apply to the tested commit and environment; they do not establish production deployment or end-to-end integration. This repository is standalone — no other repository or deployment depends on it.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Python 3.11+
The project installation includes `h3`, `duckdb`, `matplotlib`, `numpy`, and `pandas`. The DuckDB example also installs/loads the H3 community extension at runtime.

```bash
pip install -e .
```

## Quickstart

```bash
# Index a point and inspect its cell — self-contained, synthetic data
python examples/01-indexing/run.py

# Aggregate points into cells
python examples/02-aggregation/run.py
```

## Examples / Patterns

### Usage

Each pattern is a self-contained, runnable example. Start from the
[Quickstart](#quickstart), then open any entry in the [Patterns](#patterns)
table and run it end to end. Copy the pattern into your own project and
swap in your data — the patterns are reference implementations, not a
package to install.

### Patterns

| # | Example | What it demonstrates |
| --- | --------- | ---------------------- |
| 01 | `01-indexing` | Point → H3 cell and cell → point round-trips |
| 02 | `02-aggregation` | Binning synthetic points and aggregating counts by cell |
| 03 | `03-visualization` | Static and interactive maps of H3 grids (center cell + neighbors) |
| 04 | `04-comparison` | H3 cell area and hierarchy across selected resolutions |
| 05 | `05-duckdb-integration` | H3 in analytical SQL via the DuckDB H3 community extension |
| 06 | `06-performance` | Single-run synthetic timing demonstration: indexing, cell centers, aggregation, and grid-disk calls |

### Repository layout

```text
h3-cookbook/
├── examples/
│   ├── 01-indexing/run.py
│   └── ... (one run.py per pattern, 6 total)
├── tests/
│   └── test_patterns.py     # py_compile syntax checks for every example
├── pyproject.toml
├── README.md
├── LICENSE
└── CONTRIBUTING.md
```

## Validation

### Validation

```bash
python -m pip install -e .
python -m pip install pytest ruff
python -m ruff check examples tests
python -m ruff format --check examples tests
python -m pytest -q
```

CI installs the declared runtime dependencies, enforces Ruff lint and formatting checks across `examples/` and `tests/`, and executes all six examples, checks expected output markers, validates generated PNG artifacts, and compiles every example. The DuckDB integration test installs and loads the H3 community extension, so it also requires network access to the DuckDB extension repository. Example 06 reports one local timing pass over synthetic data; it has no repeated trials, warm-up protocol, confidence intervals, or cross-machine controls and should not be used as a comparative performance benchmark.

### Documentation and validation

For setup instructions, reproducible examples, data provenance, CRS/SRID assumptions, security guidance, and dependency labels, follow the [ZQM geospatial repository documentation standard](https://github.com/ZQM-Computing/geospatial-cookbooks/blob/main/docs/repository-documentation-standard.md).

The configured CI workflow is the source of truth for automated checks. A passing workflow establishes only that its checks passed for that commit; it does not certify production deployment or prove that every dependency and operating environment was covered.

## Coordinate reference systems and spatial semantics

### Coordinate reference systems and spatial semantics

H3 indexes latitude/longitude coordinates on a global spherical grid. Validate input coordinate order and units before indexing; do not pass projected easting/northing values as latitude/longitude. H3 cells are not equal-area: cell area and shape vary by location, and pentagons are present. Resolution selection, boundary behavior, and aggregation semantics must match the analytical question. H3 aggregation does not itself anonymize location data.

## Data provenance and licensing

### Data provenance and licensing

The cookbook examples use deterministic synthetic fixtures. They demonstrate indexing and aggregation behavior, not observed population, traffic, asset, or environmental patterns. When adapting the examples, retain source provenance, coordinate reference, resolution, aggregation method, and uncertainty. Repository code is MIT-licensed; H3, DuckDB, Python dependencies, and external datasets retain their own licenses and terms.

## Performance and operational limits

### Performance and operational limits

CI exercises bounded fixtures and checks the documented examples. It does not benchmark large-scale indexing, memory use, query throughput, or distributed execution. Performance depends on point count, resolution, aggregation strategy, geometry conversion, DuckDB extension behavior, and hardware. Choose resolution and partitioning with representative data rather than extrapolating from synthetic fixtures.

## Security

### Security and privacy

Fine-resolution H3 cells can still identify or expose sensitive locations. Apply aggregation thresholds, spatial coarsening, suppression, and access controls appropriate to the data before publishing cell counts or maps. Treat external datasets and file paths as untrusted, and do not commit private location data or credentials.

## Relationships

### Relationships

- **Embedded analytics:** [DuckDB Spatial cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) documents related query patterns.
- **Geospatial index:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the wider ZQM Computing cookbook series.
- The repository is standalone; these links are documentation references, not runtime dependencies.

### More from this series

- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — PostGIS SQL examples: spatial indexing, joins & KNN, SRID management, vector tiles, data quality, partitioning
- [duckdb-spatial-cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) — DuckDB Spatial patterns for analytical geospatial SQL: GeoParquet, spatial joins, KNN, H3 aggregation — no server required
- [pgrouting-cookbook](https://github.com/ZQM-Computing/pgrouting-cookbook) — pgRouting network analysis on PostGIS: shortest path, driving distance, isochrones, turn restrictions, traffic-aware routing
- [geopandas-cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) — GeoPandas/Shapely patterns for Python geospatial workflows: spatial joins, CRS handling, overlays, interpolation, performance
- [gdal-cookbook](https://github.com/ZQM-Computing/gdal-cookbook) — GDAL/OGR command-line patterns: conversion, reprojection, clipping, mosaicking — runnable examples
- [stac-cookbook](https://github.com/ZQM-Computing/stac-cookbook) — STAC patterns for geospatial data discovery: catalogs, item validation, search API, bulk operations, cloud deployment
- [maplibre-cookbook](https://github.com/ZQM-Computing/maplibre-cookbook) — MapLibre GL JS patterns for frontend vector tile rendering: custom layers, 3D terrain, performance tuning, interactive maps
- [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) — Cloud Optimized GeoTIFF patterns: creation, validation, TiTiler serving, xarray integration, performance benchmarking
- [geoparquet-cookbook](https://github.com/ZQM-Computing/geoparquet-cookbook) — GeoParquet patterns for columnar geospatial analytics: partitioning, predicate pushdown, DuckDB/Spark integration
- [qgis-resources](https://github.com/ZQM-Computing/qgis-resources) — QGIS expressions, PyQGIS snippets, Processing scripts, styles, and QField field-collection guides
- [geospatial-api-reference](https://github.com/ZQM-Computing/geospatial-api-reference) — OGC API – Features reference implementation with FastAPI and PostGIS backends
- [ollama-fleet-cookbook](https://github.com/ZQM-Computing/ollama-fleet-cookbook) — Ollama fleet operations: model management, health checks, load-spreading, VRAM budgeting, dependency-light RAG
- [proxmox-ceph-operations](https://github.com/ZQM-Computing/proxmox-ceph-operations) — Proxmox VE + Ceph operations runbooks: health checks, backup discipline, OSD replacement, upgrade checklists
- [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) — Umbrella index for all ZQM geospatial pattern repos

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. Package metadata requires Python 3.11+; CI tests Python 3.12 on the configured self-hosted Linux runner, running Ruff and pytest. Current workflow results apply only to the exact tested commit. Markdown-only changes are excluded by workflow path filters.

### Roadmap

- Parent/child traversal patterns for drill-down dashboards
- H3 + GeoParquet: storing cell IDs as partition columns
- Compact vs. uncompacted set trade-offs at scale

## Contributing

See [CONTRIBUTING.md](https://github.com/ZQM-Computing/h3-cookbook/blob/main/CONTRIBUTING.md). Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

### License

MIT — see LICENSE file.

*Part of [ZQM Computing](https://github.com/ZQM-Computing) — geospatial engineering, scientific computing, and infrastructure patterns; the geospatial arm of [ZQM Labs](https://zqmlabs.com), makers of Z's Quests & Mischief location games.*

<!-- ZQM-FOOTER-START -->
<!-- markdownlint-disable MD033 -->
---

<p align="center">
  <em>Geospatial engineering · Scientific computing · Reproducible patterns</em><br>
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a> •
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-FOOTER-END -->
