# Reserve Bank of Zimbabwe Exchange Rates API — reserve-bank-of-zimbabwe-exchange-rate

[![npm version](https://img.shields.io/npm/v/reserve-bank-of-zimbabwe-exchange-rate.svg)](https://www.npmjs.com/package/reserve-bank-of-zimbabwe-exchange-rate)
[![license](https://img.shields.io/npm/l/reserve-bank-of-zimbabwe-exchange-rate.svg)](https://github.com/AllRates-Today/reserve-bank-of-zimbabwe-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/reserve-bank-of-zimbabwe-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![USD/ZWG today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Frbz%3Fsource%3DUSD%26target%3DZWG&query=%24.rate&label=USD%2FZWG%20official%2C%20Reserve%20Bank%20of%20Zimbabwe&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/rbz/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Frbz%3Fsource%3DUSD%26target%3DZWG&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/rbz/)

**Official Reserve Bank of Zimbabwe (Zimbabwe) daily exchange rates for Node.js and TypeScript. The published central bank rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers Reserve Bank of Zimbabwe itself prints, every business day.**

## 🚀 Why this client?

- 🏛️ **Official rates** — Reserve Bank of Zimbabwe's own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 2024** — point-in-time tables and daily series for any past date
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number Reserve Bank of Zimbabwe itself published, fixed once printed and carrying the central bank's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Latest rates are on every plan, including free.

## 📈 Latest official table

[![Latest Reserve Bank of Zimbabwe table](https://allratestoday.com/api/open/central-bank/rbz/table.svg)](https://allratestoday.com/central-bank-rates-api/rbz/)

The image is rendered live from the keyless endpoint, so it follows the central bank's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the central bank publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-12-28 by Reserve Bank of Zimbabwe — 102 rates, first 60 shown. Updated 2026-12-28.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| AFN | ZWG | buy | 2.4851 |
| AFN | ZWG | middle | 2.5509 |
| AFN | ZWG | sell | 2.6167 |
| ARS | ZWG | buy | 60.666 |
| ARS | ZWG | middle | 61.9429 |
| ARS | ZWG | sell | 63.2197 |
| AUD | ZWG | buy | 16.7486 |
| AUD | ZWG | middle | 17.0945 |
| AUD | ZWG | sell | 17.4403 |
| BRL | ZWG | buy | 0.2103 |
| BRL | ZWG | middle | 0.2146 |
| BRL | ZWG | sell | 0.2189 |
| BWP | ZWG | buy | 1.6975 |
| BWP | ZWG | middle | 1.8302 |
| BWP | ZWG | sell | 1.9628 |
| CHF | ZWG | buy | 29.8149 |
| CHF | ZWG | middle | 30.4342 |
| CHF | ZWG | sell | 31.0534 |
| CNY | ZWG | buy | 0.2489 |
| CNY | ZWG | middle | 0.254 |
| CNY | ZWG | sell | 0.2591 |
| DKK | ZWG | buy | 0.2606 |
| DKK | ZWG | middle | 0.2659 |
| DKK | ZWG | sell | 0.2712 |
| EGP | ZWG | buy | 2.0046 |
| EGP | ZWG | middle | 2.0475 |
| EGP | ZWG | sell | 2.0903 |
| ETB | ZWG | buy | 5.9624 |
| ETB | ZWG | middle | 6.1344 |
| ETB | ZWG | sell | 6.3064 |
| EUR | ZWG | buy | 27.5506 |
| EUR | ZWG | middle | 28.1169 |
| EUR | ZWG | sell | 28.6831 |
| GBP | ZWG | buy | 32.9271 |
| GBP | ZWG | middle | 33.6004 |
| GBP | ZWG | sell | 34.2737 |
| HKD | ZWG | buy | 0.2886 |
| HKD | ZWG | middle | 0.2962 |
| HKD | ZWG | sell | 0.3038 |
| INR | ZWG | buy | 3.4713 |
| INR | ZWG | middle | 3.5424 |
| INR | ZWG | sell | 3.6134 |
| JPY | ZWG | buy | 6.0453 |
| JPY | ZWG | middle | 6.1691 |
| JPY | ZWG | sell | 6.2929 |
| KES | ZWG | buy | 4.8376 |
| KES | ZWG | middle | 4.9402 |
| KES | ZWG | sell | 5.0428 |
| LSL | ZWG | buy | 0.6627 |
| LSL | ZWG | middle | 0.6763 |
| LSL | ZWG | sell | 0.6898 |
| MUR | ZWG | buy | 1.7626 |
| MUR | ZWG | middle | 1.8044 |
| MUR | ZWG | sell | 1.8462 |
| MWK | ZWG | buy | 63.944 |
| MWK | ZWG | middle | 65.8944 |
| MWK | ZWG | sell | 67.8447 |
| MYR | ZWG | buy | 0.1547 |
| MYR | ZWG | middle | 0.158 |
| MYR | ZWG | sell | 0.1612 |

</details>

[Full table on the Reserve Bank of Zimbabwe rates page](https://allratestoday.com/central-bank-rates-api/rbz/) · Source: [Official rates published by RBZ, served by AllRatesToday](https://allratestoday.com/central-bank-rates-api/rbz/). Rates are as printed by the central bank; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install reserve-bank-of-zimbabwe-exchange-rate
```

```bash
yarn add reserve-bank-of-zimbabwe-exchange-rate
```

```bash
pnpm add reserve-bank-of-zimbabwe-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/reserve-bank-of-zimbabwe-exchange-rate`](https://www.npmjs.com/package/@allratestoday/reserve-bank-of-zimbabwe-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'reserve-bank-of-zimbabwe-exchange-rate';

const pair = await getRate('USD', 'ZWG', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official Reserve Bank of Zimbabwe rate, on the central bank's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the central bank printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the central bank does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('USD', 'ZWG', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'rbz',
  name: 'Reserve Bank of Zimbabwe',
  rate_date: '2026-11-11',   // Reserve Bank of Zimbabwe's own publication date
  source: 'USD',
  target: 'ZWG',
  rate: 26.5631,
  rate_type: 'middle',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'reserve-bank-of-zimbabwe-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'rbz',
  name: 'Reserve Bank of Zimbabwe',
  rate_date: '2026-11-11',
  rates: [
    { "base": "USD", "quote": "ZWG", "type": "middle", "value": 26.5631 },
    { "base": "USD", "quote": "ZWG", "type": "sell", "value": 27.2272 },
    { "base": "USD", "quote": "ZWG", "type": "buy", "value": 25.899 },
    // … the rest of the official table (34 currencies vs ZWG)
  ],
  disclaimer: '…'
}
```

### Table for a date

Medium plan and up. The official table for any date since 2024 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'reserve-bank-of-zimbabwe-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'USD', target: 'ZWG' });
```

**Response:**

```javascript
{
  bank: 'rbz',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Medium plan and up. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'reserve-bank-of-zimbabwe-exchange-rate';

const series = await getHistory(
  { source: 'USD', target: 'ZWG', from: '2026-01-01', to: '2026-11-11' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'rbz',
  source: 'USD',
  target: 'ZWG',
  from: '2026-01-01',
  to: '2026-11-11',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-11-11', rate: 26.5631, rate_type: 'middle', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'USD' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

Reserve Bank of Zimbabwe currently publishes rates covering **34 currencies** against the ZWG (as of the latest table):

🇦🇫 `AFN` · 🇦🇷 `ARS` · 🇦🇺 `AUD` · 🇧🇷 `BRL` · 🇧🇼 `BWP` · 🇨🇭 `CHF` · 🇨🇳 `CNY` · 🇩🇰 `DKK` · 🇪🇬 `EGP` · 🇪🇹 `ETB` · 🇪🇺 `EUR` · 🇬🇧 `GBP` · 🇭🇰 `HKD` · 🇮🇳 `INR` · 🇯🇵 `JPY` · 🇰🇪 `KES` · 🇱🇸 `LSL` · 🇲🇺 `MUR` · 🇲🇼 `MWK` · 🇲🇾 `MYR` · 🇲🇿 `MZN` · 🇳🇴 `NOK` · 🇳🇿 `NZD` · 🇷🇺 `RUB` · 🇸🇪 `SEK` · 🇸🇿 `SZL` · 🇹🇭 `THB` · 🇹🇿 `TZS` · 🇺🇸 `USD` · `XAF` · `XAU` · `XDR` · 🇿🇦 `ZAR` · 🇿🇲 `ZMW`

## 🏛️ Source

The Reserve Bank of Zimbabwe publishes the interbank exchange rate for the Zimbabwe Gold (ZiG) each business morning: bid, ask and mid rates in ZiG per unit for the US dollar, the rand and some 30 other currencies, plus gold. The ZiG replaced the Zimbabwe dollar in April 2024 and is managed against the bank's gold and foreign-currency reserves, and the RBZ interbank mid-rate is the official reference Zimbabwean banks, customs and the revenue authority use; our archive starts on the currency's first day, 8 April 2024.

- Publisher's own page: [Daily exchange rates](https://www.rbz.co.zw/index.php/research/markets/exchange-rates) · [www.rbz.co.zw](https://www.rbz.co.zw)
- Publication: every business day; the exact schedule, freshness status and any current delay are on the [Reserve Bank of Zimbabwe rates page](https://allratestoday.com/central-bank-rates-api/rbz/)
- In the API: usually by **06:20 UTC** (measured over the last 11 publications). Schedule a sync at or after that time and retry hourly until `rate_date` moves; every response carries the same figure as `available_by_utc` — see [when to poll](https://allratestoday.com/docs/#when-to-poll)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- Reserve Bank of Zimbabwe quotes **ZWG per 1 unit of foreign currency** (e.g. `base: "USD", quote: "ZWG"` means ZWG per one US dollar).
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- Precious-metal codes (`XAU`, `XAG`, `XPT`, `XPD`) are quoted **per troy ounce**.
- `rate_type` tells you which of the central bank's series a row belongs to (`middle` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official Reserve Bank of Zimbabwe rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/rbz/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('rbz')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate rbz ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); dated tables and history need the [Medium plan or higher](https://allratestoday.com/pricing/). The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If Reserve Bank of Zimbabwe does not print a pair directly, the API resolves it from the central bank's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The central bank printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via ZWG from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('USD', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `403` | Endpoint needs the [Medium plan or higher](https://allratestoday.com/pricing/) (historical dates & series) |
| `404` | Pair or date range not covered by Reserve Bank of Zimbabwe |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'reserve-bank-of-zimbabwe-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('reserve-bank-of-zimbabwe-exchange-rate');

getRate('USD', 'ZWG', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once per business day — cache the official table locally and a small monthly quota goes a long way.
- Every request counts toward your AllRatesToday quota, shared across all AllRatesToday endpoints on your key.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The central bank's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Medium and up | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Medium and up | Daily series since 2024 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/rbz.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/rbz/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [Reserve Bank of Zimbabwe rates page](https://allratestoday.com/central-bank-rates-api/rbz/) — live table, publication cadence, FAQ
- [All central bank sources](https://allratestoday.com/central-bank-rates-api/) · [Full list of 141 central banks and 68 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/reserve-bank-of-zimbabwe-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/reserve-bank-of-zimbabwe-exchange-rate)

## 📜 License

MIT
