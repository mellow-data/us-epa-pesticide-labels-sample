<p align="center">
  <img src="https://raw.githubusercontent.com/mellow-data/mellow-data-mcp/main/assets/logo.png" alt="Mellow Data logo" width="72" height="72">
</p>

# US EPA Pesticide Labels & Crop Compliance Rules Sample Dataset

Sample of active US EPA registered pesticide products and parsed PPLS label compliance rules built from official EPA PPIS bulk registries and stamped master label PDFs.

This repository contains a **25-row sample** (`data/sample.json`, `data/sample.jsonl`, `data/sample.csv`) exported directly from the live production database (**16,069 rules** as of 2026-12-01, updated weekly).

## Common Use Cases

- Check approved crop or application sites and target pests for any active EPA registration number (`epa_reg_no`)
- Screen field worker safety windows using Restricted-Entry Intervals (`rei_hours`), Pre-Harvest Intervals (`phi_days`), and toxicity signal words
- Verify active ingredient percentages and application rates inside agronomy and regulatory compliance workflows

## Schema (17 columns in sample)

`record_id`, `epa_reg_no`, `product_name`, `registrant_name`, `registration_date`, `product_status`, `record_type`, `crop_site`, `target_pests_json`, `signal_word`, `rei_hours`, `phi_days`, `application_rates_json`, `active_ingredients_json`, `rotational_crop_restriction`, `tank_mix_notes`, `label_pdf_url`

See `schema/record.schema.json` (JSON Schema Draft-07) for the full record contract.

## Sample Preview (first 5 rows)

| epa_reg_no | product_name | registrant_name | crop_site | signal_word | rei_hours |
| --- | --- | --- | --- | --- | --- |
| 100-1700 | Vibrance Total | SYNGENTA CROP PROTECTION, LLC | BEANS (NAVY) (SEED TREATMENT) | CAUTION | 48 |
| 100-1700 | Vibrance Total | SYNGENTA CROP PROTECTION, LLC | BEANS (PINTO) (SEED TREATMENT) | CAUTION | 48 |
| 100-1700 | Vibrance Total | SYNGENTA CROP PROTECTION, LLC | BEANS (TEPARY) (SEED TREATMENT) | CAUTION | 48 |
| 100-1700 | Vibrance Total | SYNGENTA CROP PROTECTION, LLC | BEANS (ADZUKI) (SEED TREATMENT) | CAUTION | 48 |
| 100-1700 | Vibrance Total | SYNGENTA CROP PROTECTION, LLC | BEANS (KIDNEY) (SEED TREATMENT) | CAUTION | 48 |

## Query the Full Live Dataset (16,069 Rules)

No API key is required for 5-row preview queries over REST or Remote MCP.

### REST API

```bash
curl -s "https://mellow-edge-api.seris-omarchakib.workers.dev/v1/epa-labels?crop_site=corn&limit=5"
```

Pass an API key in `X-API-Key` for up to 100 rows per request:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" \
  "https://mellow-edge-api.seris-omarchakib.workers.dev/v1/epa-labels?signal_word=CAUTION&max_rei_hours=12&limit=50"
```

### Remote MCP (`io.github.mellow-data/mellow-data-mcp`)

Published in the Official MCP Registry as `io.github.mellow-data/mellow-data-mcp` ([mellow-data/mellow-data-mcp](https://github.com/mellow-data/mellow-data-mcp)). Use tool `search_epa_pesticide_labels` from Claude Desktop, Cursor, or VS Code:

```json
{
  "mcpServers": {
    "mellow-data": {
      "type": "http",
      "url": "https://mellow-edge-api.seris-omarchakib.workers.dev/mcp"
    }
  }
}
```

## Access & API Keys

- **Live Portal & Interactive Inspector:** [mellow-data-portal.pages.dev](https://mellow-data-portal.pages.dev)
- **Official MCP Server Repo:** [mellow-data/mellow-data-mcp](https://github.com/mellow-data/mellow-data-mcp) (`io.github.mellow-data/mellow-data-mcp`)
- **OpenAPI 3.1 Spec:** [openapi.json](https://mellow-edge-api.seris-omarchakib.workers.dev/openapi.json)
- **RapidAPI:** [Mellow Data on RapidAPI](https://rapidapi.com/ealncat/api/mellow-verified-b2b-and-regulatory-data)
- **Zyla API Hub (`#15818`):** [Mellow Data on Zyla Hub](https://zylalabs.com/api-marketplace/company+data/mellow+verified+industrial+regulatory+b2b+data+api/15818)
- **API.market (`mellow-data-api`):** [Mellow Data on API.market](https://api.market/store/mellow-data)

## License

Sample data is derived from public US EPA registries. Code and documentation are MIT licensed; see [LICENSE](LICENSE).
