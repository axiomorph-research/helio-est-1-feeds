# HELIO-EST-1 — Live Real-Time Space Weather Forecast Feeds

**Organization:** `axiomorph-research`  
**Model ID:** `HELIO-EST-1` (v1.0 — Automated Empirical/Statistical Probabilistic Estimator)  
**Cadence:** Hourly automated UTC updates  
**Contact:** `feeds@axiomorph-research.org`

## Machine-Readable Forecast Feeds (HTTPS / JSON & CSV)

| Scoreboard Target | Format | Direct Raw Feed URL |
|---|---|---|
| **Geomagnetic Dst (3h Ahead + 90% Bounds)** | JSON | `https://raw.githubusercontent.com/axiomorph-research/helio-est-1-feeds/main/feeds/dst_scoreboard_feed.json` |
| **Geomagnetic Dst (3h Ahead + 90% Bounds)** | CSV | `https://raw.githubusercontent.com/axiomorph-research/helio-est-1-feeds/main/feeds/dst_scoreboard_feed.csv` |
| **L1 Solar Wind / IMF Bz Disturbance** | JSON | `https://raw.githubusercontent.com/axiomorph-research/helio-est-1-feeds/main/feeds/imf_bz_scoreboard_feed.json` |
| **CME Arrival Time (Earth-Directed / Glancing)** | JSON | `https://raw.githubusercontent.com/axiomorph-research/helio-est-1-feeds/main/feeds/cme_arrival_scoreboard_feed.json` |
| **Solar Flare 24h Probability (M+ / X+)** | JSON | `https://raw.githubusercontent.com/axiomorph-research/helio-est-1-feeds/main/feeds/flare_scoreboard_feed.json` |
| **SEP 24h Probability (>=10 MeV, >=10 pfu)** | JSON | `https://raw.githubusercontent.com/axiomorph-research/helio-est-1-feeds/main/feeds/sep_scoreboard_feed.json` |
| **Tamper-Evident Alert Ledger (SHA-256 Chain)** | JSONL | `https://raw.githubusercontent.com/axiomorph-research/helio-est-1-feeds/main/feeds/alerts_ledger_public.jsonl` |

## Verification & Provenance
All forecasts are strictly causal (zero lookahead), timestamped in ISO-8601 UTC at issuance, and logged prior to target realization for independent third-party verification (e.g., NASA CCMC Space Weather Scoreboards and Kyoto WDC Dst). In `feeds/alerts_ledger_public.jsonl`, each record's `sha256` is a cryptographic commitment (`SHA-256("<prev_sha256>|<canonical_json>")` with sorted keys, starting from `GENESIS`) computed at issuance prior to redacting internal diagnostics, so third parties can independently verify unbroken `prev_sha256 -> sha256` chronological continuity across the full alert history.

## Acknowledgments
Real-time observational inputs and verification references are sourced from public scientific services:
- **NASA Community Coordinated Modeling Center (CCMC)** — DONKI Space Weather Database of Notifications, Knowledge, Information, and Space Weather Scoreboards.
- **NOAA Space Weather Prediction Center (SWPC)** — Real-time DSCOVR L1 solar wind/IMF and GOES X-ray/proton telemetry.
- **World Data Center for Geomagnetism, Kyoto** — Real-time and provisional geomagnetic Dst index.

## Citation
If you use these live forecast feeds in a benchmark, paper, or scoreboard evaluation, please cite:

```bibtex
@dataset{axiomorph_helio_est_1_2026,
  author    = {Melcher, Dan and {Axiomorph Research}},
  title     = {{HELIO-EST-1: Real-Time Probabilistic Space Weather Forecast Feeds}},
  year      = {2026},
  publisher = {GitHub},
  url       = {https://github.com/axiomorph-research/helio-est-1-feeds},
  license   = {CC0-1.0}
}
```

## License
These forecast data feeds are dedicated to the public domain under [CC0 1.0 Universal](LICENSE).
