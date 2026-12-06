# holdmark — Gemini CLI extension

[holdmark](https://holdmark.org) is a public registry of measured facts about online stores.
Every store in it publishes the same facts under the same rules, and each one is checked with a
third party instead of being written by somebody. These are not reviews: nobody writes them, and
no store can pay to look better.

This extension connects Gemini CLI to holdmark's public MCP server. It is read-only and needs no
account, no API key and no sign-in.

## Install

```sh
gemini extensions install https://github.com/aletheia-software/holdmark-gemini-extension
```

## What it adds

Three read-only tools:

| Tool | What it does |
|---|---|
| `find_stores` | List the registry and compare stores by their published facts |
| `get_store` | Read one store's full record by its domain |
| `how_holdmark_works` | How every figure is measured, and what is not measured |

A record carries whether the store delivers its orders (share the carrier recorded as delivered),
whether refunds went back to the original payment method (taken from the payment processor), bank
disputes opened for service reasons per 1,000 orders, closed answers from buyers of delivered
orders, order volume in bands and delivery times.

Every figure carries the period it covers and the source it came from. Rounding always goes
against the merchant, and a fact with no data answers `not_measured` with its reason, never "no".

## What it does not do

holdmark has no score and no ranking. It does not measure product quality, opinions or prices. Of
customer service it measures one thing only: whether the store replied when something went wrong.

A store that is not in the registry has not been judged — it has simply not connected its data.
Every response says so, so that absence is never read as a verdict.

## Links

- Registry: <https://holdmark.org>
- How it measures: <https://holdmark.org/en/metodologia/>
- API and MCP: <https://holdmark.org/en/api/>
- Terms: <https://holdmark.org/en/legal/condiciones.html> · Privacy:
  <https://holdmark.org/en/legal/privacidad.html>

Operated by Aletheia Software, S.L. (Spain).
