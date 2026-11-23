---
name: search-console
description: Use this when a user asks about organic Google Search in Decisa — which searches or pages bring organic traffic, lost visibility, or how organic and paid demand compare. Gives the read path, how to explain coverage gaps, and the guardrails. Read decisa-orientation first.
keywords: [search console, gsc, organic, seo, busca orgânica, tráfego orgânico, búsqueda orgánica, tráfico orgánico]
---

# Search Console — read organic search safely

Search Console data shows how a site performs in organic Google Search. It has
**no revenue**, so never use it to calculate or adjust ROAS. Treat it as evidence
for a hypothesis, then verify with attribution data before suggesting a change.

## Read path

1. `list_search_console_properties` — find the followed site and its id.
2. `get_search_console_summary` — read totals, the previous period, coverage, and
   freshness first.
3. `list_search_console_queries` — find the searches behind the change.
4. `list_search_console_pages` — find the landing pages behind the change.

If no site is followed, call `list_available_search_console_properties`. Linking
with `link_search_console_property` starts a background import of up to 90 days,
so tell the user the data will not be ready immediately.

## How to read the numbers

- **Headline numbers come from the summary totals.** Query and page rows do not add up to
  them, because Google anonymizes some searches and returns only the top rows.
- **Report `coverage.query_click_share`** whenever you draw a conclusion from
  queries. A low share means the visible terms may not represent the whole.
- **`coverage.truncated_days` above zero** means low-traffic terms are missing on
  those days.
- **Check `freshness.range_is_complete`.** Search Console finalizes data with a
  delay, so never describe the latest days as a drop before checking this.
- **Dates are Pacific Time.** Say so when comparing them with other Decisa reports.
- **A lower position is better.**

## Organic and paid together

An organic term with strong clicks does not prove paid spend on it is wasted, and
a gap does not prove a new campaign will pay back. Present either as a hypothesis
and say what would confirm it, such as a controlled test with attributed revenue.
Any resulting campaign change must follow the draft flow in `changeset-safety`.

## Actions that need explicit intent

- `sync_search_console_property` queues an import of missing days.
- `unlink_search_console_property` **permanently deletes** that site's stored data.
- `disconnect_search_console` revokes access and **permanently deletes** all stored
  Search Console data in the workspace. It does not affect Google Ads.

Confirm with the user before unlinking or disconnecting. Connecting the Google
account itself happens in the Decisa app, because it needs a browser redirect.
