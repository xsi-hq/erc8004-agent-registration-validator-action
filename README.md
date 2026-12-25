# ERC-8004 Agent Registration Validator (Apify)

Product page: https://xsi-hq.github.io/paid-apify-catalog/erc8004-agent-registration-validator/

GitHub Action that runs the public Apify Actor [xsi/erc8004-agent-registration-validator](https://apify.com/xsi/erc8004-agent-registration-validator) and writes the dataset rows to results.json.

The Actor is paid per event on Apify and is billed to the Apify account whose token you provide. No Base USDC wallet is needed.

## Usage

~~~yaml
name: Run ERC-8004 Agent Registration Validator
on:
  workflow_dispatch:

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - id: result
        uses: xsi-hq/erc8004-agent-registration-validator-action@v1
        with:
          apify-token: ${{ secrets.APIFY_TOKEN }}
          domains: |
            example.com
          max-charge-usd: '0.50'
      - uses: actions/upload-artifact@v4
        with:
          name: erc8004
          path: erc8004
~~~

Store your Apify API token as a repository secret named APIFY_TOKEN (Settings, Secrets and variables, Actions). You can create a free Apify account and copy the token from Apify Console, Settings, API & Integrations.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| apify-token | yes |  | Apify API token of the account that runs and pays for the Actor (pay per event on Apify). |
| domains | no |  | Domains to check, one per line. Optional if urls is set. |
| urls | no |  | Direct HTTPS URLs of the document to validate, one per line. Optional if domains is set. |
| output-dir | no | erc8004 | Directory where results.json is written. |
| max-charge-usd | no | 1 | Maximum amount in USD the Actor run may charge to the Apify account, at least 0.01. Sent as maxTotalChargeUsd. |
| timeout-seconds | no | 600 | Maximum time to wait for the Actor run, from 30 to 3600 seconds. |

## Outputs

| Output | Description |
|---|---|
| row-count | Number of dataset rows written to results.json. |
| error-count | Number of dataset rows that carry an error. |
| results-json | Path of results.json. |
| output-dir | Directory containing the result files. |

## Price

Pricing is set by the Actor on Apify and can change: see the [pricing page](https://apify.com/xsi/erc8004-agent-registration-validator/pricing). On the FREE plan, read from the public Apify API on 2026-12-25, one report costs $0.001. max-charge-usd caps what one run can charge.

## Links

- Actor on the Apify Store: https://apify.com/xsi/erc8004-agent-registration-validator
- Apify MCP tool for AI agents: https://mcp.apify.com?tools=xsi/erc8004-agent-registration-validator
- XSI-Ai: https://xsi-ai.com

## n8n workflow

Importable n8n workflow: [n8n/erc8004-agent-registration-validator-n8n.json](n8n/erc8004-agent-registration-validator-n8n.json). It calls the public paid Apify Actor [xsi/erc8004-agent-registration-validator](https://apify.com/xsi/erc8004-agent-registration-validator) at `https://api.apify.com/v2/acts/xsi~erc8004-agent-registration-validator/run-sync-get-dataset-items` with a `maxTotalChargeUsd` cap. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required. This file is not an n8n library listing.

## Make blueprint

Importable Make blueprint: [make/erc8004-agent-registration-validator-make.json](make/erc8004-agent-registration-validator-make.json). In the Make Scenario Builder, open the three dots menu, choose Import blueprint, and select this file. It uses the Make HTTP module to call the public paid Apify Actor [xsi/erc8004-agent-registration-validator](https://apify.com/xsi/erc8004-agent-registration-validator) at `https://api.apify.com/v2/acts/xsi~erc8004-agent-registration-validator/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## Activepieces flow

Importable Activepieces flow: [activepieces/erc8004-agent-registration-validator-activepieces.json](activepieces/erc8004-agent-registration-validator-activepieces.json). In Activepieces, open Automations, choose Import Flow, and select this file. It uses the Activepieces HTTP piece to POST to the public paid Apify Actor [xsi/erc8004-agent-registration-validator](https://apify.com/xsi/erc8004-agent-registration-validator) at `https://api.apify.com/v2/acts/xsi~erc8004-agent-registration-validator/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## License

MIT
