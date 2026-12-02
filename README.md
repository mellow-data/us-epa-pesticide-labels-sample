<p align="center">
  <img src="https://mellowdata.net/logo.png" alt="Mellow Data logo" width="72" height="72">
</p>

# US EPA Pesticide Labels & Crop Compliance Rules Sample Dataset

Sample of active US EPA registered pesticide products and parsed PPLS label compliance rules built from official EPA PPIS bulk registries and stamped master label PDFs.

This repository contains a **25-row sample** (`data/sample.json`, `data/sample.jsonl`, `data/sample.csv`) exported from the live Mellow Data database (`9,244` indexed EPA PPLS rules; query `GET https://api.mellowdata.net/v1/health` for exact live counts).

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

## Query the Full Live Dataset

Check live row counts and status (no key required):

```bash
curl -s "https://api.mellowdata.net/v1/health"
```

Query EPA pesticide label rules over REST with an API key (`X-API-Key` or `Authorization: Bearer`):

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" \
  "https://api.mellowdata.net/v1/epa-labels?signal_word=CAUTION&max_rei_hours=12&limit=50"
```

### Remote MCP (`io.github.mellow-data/mellow-data-mcp`)

Published in the Official MCP Registry as `io.github.mellow-data/mellow-data-mcp` ([mellow-data/mellow-data-mcp](https://github.com/mellow-data/mellow-data-mcp)). Connect Claude Desktop, Cursor, or VS Code and call `search_epa_pesticide_labels`:

```json
{
  "mcpServers": {
    "mellow-data": {
      "type": "http",
      "url": "https://api.mellowdata.net/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

## Access & API Keys

- Live Portal & Docs: [mellowdata.net](https://mellowdata.net)
- Official MCP Server Repo: [mellow-data/mellow-data-mcp](https://github.com/mellow-data/mellow-data-mcp)
- OpenAPI 3.1 Spec: [api.mellowdata.net/openapi.json](https://api.mellowdata.net/openapi.json)
- Marketplaces: [API.market](https://api.market/store/mellow-data) | [RapidAPI](https://rapidapi.com/ealncat/api/mellow-verified-b2b-and-regulatory-data) | [Zyla API Hub (#15818)](https://zylalabs.com/api-marketplace/company+data/mellow+verified+industrial+regulatory+b2b+data+api/15818) | [Apify Store](https://apify.com/mellowbot/us-epa-ppls-pesticide-label-rules)
- Support: `hello@mellowdata.net`

## License

Sample data is derived from public US EPA registries. Code and documentation are MIT licensed; see [LICENSE](LICENSE).
