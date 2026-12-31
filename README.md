# lightning-data

The single canonical data repository and static CDN for **[lightning.bitcoindatalabs.org](https://lightning.bitcoindatalabs.org)** (`plebdashboard-ln`), **[bitcoindatalabs.org/ln-graph-viz](https://bitcoindatalabs.org/ln-graph-viz/)**, and the Bitcoin Data Labs Lightning Network intelligence suite.

Mirrors the architecture of `orange-dev-data` while eliminating binary git bloat:
- **Small human-readable JSONs** (`reports/`, `daily_snapshot.json`, `spotlight_nodes.json`, `weekly_snapshots/`, `ln_node_types.json`, `featured_node.json`) live in `main` with clean text diffs.
- **Versioned binary Parquet tables & large Sigma graph JSONs** (`node_profile.parquet`, `channel_profile.parquet`, `node_rank.parquet`, `node_feature.parquet`, `gfree.json`, `ghigh.json`, `gall.json`) are published to immutable dated **GitHub Releases** (`ln-YYYY-MM-DD`).
- **Live Browser CDN (CORS `*`):** GitHub Actions automatically combines `main` JSONs + the latest `ln-*` Release and publishes everything to:
  **`https://bitcoindatalabs.org/lightning-data/data/`**

---

## Live CDN Endpoints

| File | URL | Cadence |
|---|---|---|
| Release Metadata | `https://bitcoindatalabs.org/lightning-data/data/release_meta.json` | Daily |
| Daily KPI Snapshot | `https://bitcoindatalabs.org/lightning-data/data/daily_snapshot.json` | Daily |
| Weekly & Monthly Reports | `https://bitcoindatalabs.org/lightning-data/data/reports/manifest.json` | Weekly / Monthly |
| Node Spotlight & Entity Types | `https://bitcoindatalabs.org/lightning-data/data/spotlight_nodes.json`, `ln_node_types.json` | Daily |
| Node & Channel Parquets | `https://bitcoindatalabs.org/lightning-data/data/{node_profile,channel_profile,node_rank,node_feature}.parquet` | Daily |
| Graph Viz Topologies | `https://bitcoindatalabs.org/lightning-data/data/graph/{gfree,ghigh,gall}.json` | Daily |

Historical dated Parquet & graph archives are preserved under [GitHub Releases](https://github.com/bitcoindatalabs/lightning-data/releases).

## License

Data: [CC BY 4.0](LICENSE). Credit: `Source: Bitcoin Data Labs (bitcoindatalabs.org)`. Helper scripts: MIT.
