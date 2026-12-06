# Virginia Utility Patent Innovators Pure Gold v2 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Patent Innovator v2 Directory** (16,852,208 total rows across 1.56M patent innovator lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "bank" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Virginia Utility Patent Innovators Pure Gold v2 2026"
```

## Sample Schema

Columns: `title`, `ip_type`, `identifier`, `owner`, `ip_class`, `entity_cat`, `location`, `status`, `year`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/global-patent-innovator-v2-lists
* All 13.8M+ buyable datasets: https://specstream.ai/data
* Query.Farm DuckDB connector: https://query.farm/products/orchard/connectors/specstream/

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
