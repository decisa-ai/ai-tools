---
name: changeset-safety
description: Use this whenever a Decisa task would change money or live ad-platform state — budgets, bids, pausing/enabling campaigns or ads, archiving ChatGPT Ads entities (irreversible), keywords, creatives, bulk edits. Explains the changeset lifecycle (propose → review → approve → apply → audit), single vs bulk changesets, and the rule that every spend-affecting change is previewed and approved before it touches the platform. Read decisa-orientation first.
keywords: [changeset, approval, draft, budget, bid, pause, mudança, rascunho, aprovação, orçamento, lance, pausar, alteração, aplicar, archive, arquivar, excluir, irreversível]
---

# Changeset safety — never mutate spend blind

In Decisa, changes that **spend money or mutate live ad-platform state** are not
applied instantly. They go through a **changeset**: a previewable, approvable,
auditable, reversible draft. This is the single most important safety property of
the product — honor it.

The one exception is a run the user switched on in the panel: see `autopilot`.

## The lifecycle

```
DRAFT → APPROVED → APPLYING → APPLIED / FAILED → ROLLED_BACK
```

- **DRAFT** — proposed but inert. Nothing has changed on the platform.
- **APPROVED** — a human (or explicitly authorized actor) has signed off.
- **APPLYING → APPLIED/FAILED** — applied asynchronously, with **per-item failure
  isolation**: one bad item fails on its own without poisoning the rest.
- **ROLLED_BACK** — reverted.

Applying is idempotent (keyed), so a retry never double-charges or double-writes.

## The tools and the order to call them

1. **Create the draft**
   - `create_changeset` — a single change.
   - `create_bulk_changeset` — many changes in one reviewable unit.
   - `create_bulk_meta_changeset` — bulk Meta changes (applied per item).
2. **Review before doing anything else**
   - `get_changeset` — read back the full draft and show the user *exactly* what
     will change (entity, field, old → new, estimated spend impact). `list_changesets`
     to find existing ones.
   - `update_changeset` — amend a draft if the user wants changes.
3. **Move it forward only with explicit user intent**
   - `submit_changeset` → `approve_changeset` (or `reject_changeset` to kill it).
4. **Apply**
   - `apply_changeset` — kicks off async application. Then re-read with
     `get_changeset` to confirm `APPLIED` and inspect any per-item `FAILED` results.

## Irreversible: archiving (ChatGPT Ads only)

ChatGPT Ads has no delete — **archive is the removal, and it cannot be undone**:
an archived campaign, ad group or ad never serves again. Decisa supports it only
on ChatGPT Ads ad accounts today; other platforms refuse it (pause there instead).

- `archive_campaign`, `archive_ad_group`, `archive_ad` — each drafts an archive of
  one entity. Get the id from `list_campaigns` / `list_campaign_structure` first and
  confirm the platform is ChatGPT Ads.
- The draft is marked irreversible. Before `submit_changeset` → `approve_changeset`
  → `apply_changeset`, tell the user in plain words that it cannot be undone and
  wait for a clear yes. If they only want to stop spend, use `pause_campaign`,
  `pause_ad_group` or `pause_ad` — those are reversible.
- Never try to "delete" through `create_changeset` with a delete item on a
  campaign update: Decisa refuses it and points to the archive tools.
- The same applies to `archive_openai_custom_audience` and
  `archive_openai_product_feed`: irreversible, confirm first.

## Irreversible: finishing a Google A/B test

`end_google_experiment` stops the test for good and `promote_google_experiment`
overwrites the original campaign with the test version. Neither can be undone, so
get the same clear yes before approving.

## Account-wide ChatGPT Ads changes

These target the whole ChatGPT Ads account, not one campaign, and still go
through the same draft → approve → apply flow:

- `pause_openai_ad_account` stops delivery on EVERY campaign — say so plainly.
  `activate_openai_ad_account` reverses it (it does not re-enable paused
  campaigns).
- Spending ceilings: read `list_openai_spend_limits` first, then
  `set_openai_daily_spend_limit`, `delete_openai_daily_spend_limit`,
  `create_openai_spend_limit_window`, `update_openai_spend_limit_window`,
  `delete_openai_spend_limit_window`. Amounts are micros. The daily-limit draft
  is pinned to the configuration it read; if someone changes the limits before
  it is applied, the apply fails instead of overwriting — re-draft it.
- Audience members (`add_openai_custom_audience_members` /
  `remove_openai_custom_audience_members`) are personal data: Decisa hashes
  them before storing or sending, and the draft shows only counts. Never paste
  the raw list back to the user or into other tools. The only actions that run
  without a draft are `cancel_openai_custom_audience_operation` and
  `resume_openai_custom_audience_operation`, which only stop or continue a
  membership change that was already approved.

## Rules for an agent operating this flow

- **Always preview before approving or applying.** Call `get_changeset` and present
  the diff to the user. Never approve+apply in one silent step.
- **Get explicit go-ahead for anything that spends money.** "Pause this $400/day
  campaign" → draft it, show it, wait for a clear yes.
- **Report failures honestly.** After apply, surface any items that came back
  `FAILED` with their reason — don't claim success because the changeset "applied"
  when items inside it failed.
- **Prefer bulk for related edits** so the user reviews and approves one coherent
  unit instead of many scattered changes.
- **Most changes are reversible — say so, except archives.** Pauses, budgets and
  bids can be undone with a new change, but treat that as a safety net, not a
  license to skip review. An archive (above) can never be undone: say so before
  the user approves it.

## What this is NOT for

Pure reads (ROAS, insights, lists, evidence) never need a changeset — see the
`roas-investigation` skill. Account/workspace config and attribution reads also
sit outside this flow. Changesets are specifically for spend- and platform-state
mutations.
