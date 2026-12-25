# Facebook Ads

## Switch from Apify's Facebook Ads Scraper in 10 seconds

**From $0.10/1K Meta ads, all-in, $0 start, no login. 34x cheaper than the most used Facebook ads library scraper on Apify.** Change one Actor ID and keep your input:

```diff
- run = client.actor("apify/facebook-ads-scraper").call(run_input=run_input)
+ run = client.actor("deepmine/meta-ad-library").call(run_input=run_input)
```

<!-- price-sync: actor=deepmine/meta-ad-library -->
| Price per 1,000 ads | This Actor | `apify/facebook-ads-scraper` | Cheaper |
| --- | ---: | ---: | ---: |
| Free | **$0.13** | $5.80 | 44x |
| Starter | **$0.13** | $5.00 | 38x |
| Scale | **$0.11** | $4.20 | 38x |
| Business | **$0.10** | $3.40 | 34x |
| Start fee | **$0** | None listed | |

USD per 1,000 ads, Apify Store list prices checked December 24, 2026. The headline is the smallest gap of the four plans, rounded down. Add-ons of the other Actor are left out. You need an Apify account and token to run it.

**Input mapping:** `startUrls`, `resultsLimit`, `isDetailsPerAd`, `activeStatus`, `sorting` and the date filters are read as they are. Ad details are in the price. Not offered: product prices from the advertiser's store.

**Ready to import:** [n8n](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/n8n/meta-ads.json), [Make](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/make/meta-ads.json) and [MCP](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/mcp/meta-ads.json) files for this job, the [switch guide](https://preternix.com/switch/facebook-meta/) on [preternix.com](https://preternix.com), or [all templates](https://preternix.com/templates/).

Collect public ads from the Meta Ad Library by advertiser, keyword or library URL.

> **Coming from the older [Facebook Ads](https://apify.com/deepmine/facebook-ads) Actor?** It is deprecated on Apify. Change the Actor ID to `deepmine/meta-ad-library` and keep your input: `advertisers`, `country`, `maxAdsPerQuery` and `activeStatus` have the same names, and an ad costs $0.13 instead of $0.45 per 1,000 on Starter. All examples here use the new Actor.

> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

### Switch from Curious Coder in 10 seconds

Change the Actor ID to `deepmine/meta-ad-library`. The last column says what happens to a saved input.

<!-- price-sync: ignore -->
| You use today | Starter | Business | Cheaper | Your input |
| --- | ---: | ---: | ---: | --- |
| `curious_coder/facebook-ads-library-scraper` | $0.75 to **$0.13** | $0.75 to **$0.10** | **5x** | `urls`, `count` and `limitPerSource` are read as they are |

USD per 1,000 results, Apify Store list prices checked December 24, 2026. "Cheaper" is the smallest gap over the Free, Starter, Scale and Business plans, rounded down. Start fees and add-ons of the other Actors are left out. Compare a small run with the columns your code reads before you move a schedule.

## Copy-paste quickstart

Each snippet runs [Meta Ad Library](https://apify.com/deepmine/meta-ad-library) by its permanent Actor ID, `wzZZyjZ3cBiGxpCix`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("wzZZyjZ3cBiGxpCix").call(  # Meta Ad Library
    run_input={
        "searchQueries": ["protein powder"],
        "country": "US",
        "maxAdsPerQuery": 10,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.mts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('wzZZyjZ3cBiGxpCix').call( // Meta Ad Library
  {
    searchQueries: ['protein powder'],
    country: 'US',
    maxAdsPerQuery: 10,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/wzZZyjZ3cBiGxpCix/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchQueries":["protein powder"],"country":"US","maxAdsPerQuery":10}'
```

**n8n** (copy the block, click the canvas, press Ctrl+V)

```json
{
  "nodes": [
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.apify.com/v2/acts/wzZZyjZ3cBiGxpCix/run-sync-get-dataset-items?maxTotalChargeUsd=0.05",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "{\"searchQueries\":[\"protein powder\"],\"country\":\"US\",\"maxAdsPerQuery\":10}",
        "options": {
          "timeout": 310000
        }
      },
      "id": "c480ec3a-3ff1-5b08-96bd-c234ea5ce162",
      "name": "Meta Ad Library",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        0
      ]
    }
  ],
  "connections": {}
}
```

Open the node and create a **Bearer Auth** credential with your Apify token. Every result row becomes one n8n item.

**Make** (add the **HTTP** app, module **Make a request**)

| Setting | Value |
| --- | --- |
| URL | `https://api.apify.com/v2/acts/wzZZyjZ3cBiGxpCix/run-sync-get-dataset-items?maxTotalChargeUsd=0.05` |
| Method | `POST` |
| Header | Name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` |
| Body type | `Raw`, content type `JSON (application/json)` |
| Request content | `{"searchQueries":["protein powder"],"country":"US","maxAdsPerQuery":10}` |
| Parse response | `Yes` |
| Timeout | `300` |

Add an **Iterator** on `Data` to get one bundle per row. The n8n node and the Make module wait up to 5 minutes. For longer runs, start the run with `/runs` and read its dataset when it has finished.

**Claude, Cursor and other MCP clients** (sign in to Apify when asked)

```json
{
  "mcpServers": {
    "apify-meta-ad-library": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=call-actor,deepmine/meta-ad-library"
    }
  }
}
```

`call-actor` is the tool that accepts a spend cap, so ask your assistant to cap the run at $0.05.

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 24, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, 10 active US ads for one keyword.
- [`advertiser-active-ads.json`](examples/presets/advertiser-active-ads.json): 25 active ads from one advertiser Page ID, with ad details.
- [`instagram-video-ads.json`](examples/presets/instagram-video-ads.json): 25 US video ads shown on Instagram for one keyword.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/meta-ad-library` works too (`deepmine~meta-ad-library` in REST URLs).

## Quick start

Set `APIFY_TOKEN` in your shell using your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one example from the repository root. Each live invocation starts a separate run and may incur charges.

| Client | Install | Run |
| --- | --- | --- |
| [Python 3.11+](examples/python/run.py) | `python3 -m pip install 'apify-client>=2.5,<4'` | `python3 examples/python/run.py` |
| [Node.js 20+](examples/node/run.mjs) | `npm install --no-save --package-lock=false apify-client@2` | `node examples/node/run.mjs` |
| [curl 7.55+ and Bash](examples/curl/run.sh) | Use the system curl and Bash | `bash examples/curl/run.sh` |

Use `--dry-run` to print the input without installing the SDK, setting a token, or starting a run. To use your own input, pass its JSON file path as an argument. The SDK examples wait for the run to finish. For runs that could take more than five minutes, use an SDK or the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) instead of the synchronous HTTP request.

## Example input

Fetch up to five active US ads for the advertiser in the Actor’s example. See the [Actor input form](https://apify.com/deepmine/meta-ad-library/input-schema) for more options.

```json
{
  "advertisers": [
    "15087023444"
  ],
  "country": "US",
  "maxAdsPerQuery": 5,
  "activeStatus": "active"
}
```

## Output fields

Selected dataset fields. Availability varies by record and input settings.

| Field | Meaning |
| --- | --- |
| `pageName` | Advertiser page name |
| `adText` | Ad copy when available |
| `headline` | Ad headline when available |
| `adLibraryUrl` | Ad Library detail URL |
| `landingUrl` | Destination link when available |
| `platforms` | Platforms listed for the ad |
| `isActive` | Whether the ad is active |

## Pricing

USD per 1,000 events, checked December 24, 2026. Your Apify plan sets the price. Check [current pricing](https://apify.com/deepmine/meta-ad-library/pricing) before running at scale.

| Event | Free | Starter | Scale | Business | Platinum | Diamond | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Ad | $0.13 | $0.13 | $0.11 | $0.10 | $0.10 | $0.10 | One ad delivered to the dataset. |

## SDK examples

The [Python](examples/python/run.py) and [Node.js](examples/node/run.mjs) scripts load [the example JSON](examples/input.json) and read the token from `APIFY_TOKEN`. These are the functions they use to start a run and read its dataset.

**Python**

```python
def run_actor(payload, token):
    from apify_client import ApifyClient

    client = ApifyClient(token=token)
    run = client.actor("deepmine/meta-ad-library").call(run_input=payload)
    # apify-client 3 returns the run as an object, older versions as a dict
    if run is not None and not isinstance(run, dict):
        run = {"status": run.status, "defaultDatasetId": run.default_dataset_id}
    if not run or run["status"] != "SUCCEEDED" or not run["defaultDatasetId"]:
        raise RuntimeError("Actor run did not succeed; check Apify Console.")
    return list(client.dataset(run["defaultDatasetId"]).iterate_items())
```

**Node.js**

```javascript
export async function runActor(payload, token) {
  const { ApifyClient } = await import('apify-client');
  const client = new ApifyClient({ token });
  const run = await client.actor("deepmine/meta-ad-library").call(payload);
  if (run?.status !== 'SUCCEEDED' || !run.defaultDatasetId) {
    throw new Error('Actor run did not succeed; check Apify Console.');
  }
  const dataset = client.dataset(run.defaultDatasetId);
  const records = [];
  for (let offset = 0; ; ) {
    const { items, total } = await dataset.listItems({ offset, limit: 1000 });
    records.push(...items);
    offset += items.length;
    if (items.length === 0 || offset >= total) return records;
  }
}
```

## MCP

Merge [mcp/config.json](mcp/config.json) into your MCP client configuration and replace `YOUR_APIFY_TOKEN` in your local copy. The [Apify MCP server](https://docs.apify.com/mcp) runs via `npx` with Node.js 22 or later.

```json
{
  "mcpServers": {
    "meta-ad-library": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@0.23.0",
        "--tools",
        "deepmine/meta-ad-library",
        "--no-telemetry-enabled"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Example prompt: Fetch up to five active US ads for advertiser 15087023444. Return ad links and headlines.

## n8n

Import [n8n/workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to run the HTTP Request node and read the dataset.

## FAQ

**Can I search without knowing an advertiser?**  
Yes. Send a list of terms in `searchQueries` instead of `advertisers`. Set `country` for the market you want.

**Can I preview the input without a run?**  
Yes. Append `--dry-run` to any command in the quick start.

The example code is available under the [MIT License](LICENSE).
