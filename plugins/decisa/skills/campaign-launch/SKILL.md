---
name: campaign-launch
description: Use this when a user wants to create or build out an ad campaign in Decisa on Google, Meta, or TikTok — campaigns, ad groups/ad sets, ads, creatives, keywords, or extensions — or to organize ad videos and images by target audience (persona, topic per video, test or sequence). Explains the per-platform hierarchy, the order to build it, and the hard rule that anything turning on spend goes through the changeset flow. Read decisa-orientation and changeset-safety first.
keywords: [campaign, ad, adset, "criar campanha", anúncio, "conjunto de anúncios", orçamento, "google ads", "meta ads", tiktok, lançar, criativos, vídeos, "público-alvo", persona, "sequência de vídeos"]
---

# Campaign launch

Building a campaign in Decisa means assembling a platform-specific hierarchy, then
turning on spend **only** through the reviewed changeset flow. Decisa's job is to
translate each platform faithfully with strong defaults — not to flatten them.

## Preconditions

- Workspace has `campaign_management_enabled` (activates after the first ad-platform
  OAuth + first sync). If campaign tools are unavailable, the account isn't connected
  yet — guide the user to connect it (`link_ad_account`, `generate_connection_link`).
- Confirm which **ad account** and which **platform**. Use `list_campaigns` /
  `list_campaign_structure` to see what already exists and avoid duplicates.

## The hierarchy (build top-down)

**Google**
- `create_google_campaign` (Search) or `create_google_pmax_campaign` (Performance Max)
- → `create_google_ad_group`
- → `create_google_responsive_search_ad` and/or keywords (`add_google_keywords`,
  `add_keyword`)
- PMax instead uses asset groups (`get_google_pmax_asset_groups`,
  `update_google_pmax_asset_group`); Shopping uses
  `create_google_shopping_listing_group_tree`
- Extensions: `create_google_sitelink`, `create_google_callout`,
  `create_google_structured_snippet`
- Targeting: `set_google_geo_targeting`, `set_google_language_targeting`

**Meta**
- `create_meta_campaign` → `create_meta_adset` → `create_meta_ad`
- Creative: `create_meta_creative` (upload assets via
  `create_meta_creative_upload_intent` / `upload_meta_ad_image` / `upload_meta_video`)
- From a creative Decisa keeps: `send_creative_to_meta`, then pass the returned
  `image_hash`, `video_id` or `cards` (a carousel) to `create_meta_creative`. Give the
  ad exactly the creative's name: that is how Decisa shows where it runs.
- Remarketing: `create_meta_custom_audience` with a `rule` (visited a page, watched a
  video, interacted with Facebook or Instagram), one source per audience. List them in
  the targeting of `create_meta_adset`, leave out people who already converted, and
  use its frequency cap so nobody sees the same ad too often. Read the sizes with
  `list_meta_custom_audiences` before promising reach: very small audiences don't run.
- Audiences: `create_meta_custom_audience`, `create_meta_lookalike_audience`;
  validate interests with `validate_meta_interests` / `get_meta_interest_suggestions`

**TikTok**
- `create_tiktok_campaign` (TikTok campaign tooling is thinner than Google/Meta —
  set expectations accordingly)

**ChatGPT Ads** (ads inside ChatGPT conversations; only when the workspace has it)
- `create_openai_campaign` drafts the whole launch in one changeset: campaign,
  ad group and a chat-card ad (title ≤50 chars, body ≤100, landing page and a
  REQUIRED `image_url`: public JPEG/PNG/WebP, square, ≥640×640 — ChatGPT Ads
  rejects a chat card without an image, so ask the user for one before drafting;
  the draft is refused without it), all created PAUSED. Budget lives on the campaign
  only. Bidding: `clicks` (default; no `max_bid` = automatic), `conversions`
  (needs a ChatGPT Ads conversion event) or `impressions` (needs a CPM `max_bid`).
- Geo targeting: find market / region ids with `search_openai_geo_locations`;
  audiences come from `list_openai_custom_audiences` (create an exclusion list
  with `create_openai_custom_audience` + `add_openai_custom_audience_members`).
- Grow or fix what exists without relaunching: `create_openai_ad_group` (new
  ad group, PAUSED) and `create_openai_ad` (new chat card, PAUSED, image
  required) inside an existing campaign; `update_openai_campaign` (name, dates,
  targeting), `update_openai_ad_group` (bidding, product set) and
  `update_openai_ad` (headline, body, landing page, image — sends the card back
  to review). Check a card with `preview_openai_ad`, and if it is rejected or not
  serving read `get_openai_landing_page_crawl`. ChatGPT Ads ad groups have no
  budget or targeting: change those on the campaign.
- Account-wide control: `pause_openai_ad_account` / `activate_openai_ad_account`,
  and spending ceilings with `list_openai_spend_limits` →
  `set_openai_daily_spend_limit` or `create_openai_spend_limit_window` (postpaid
  invoice accounts only; amounts in micros). Product ads use a feed:
  `list_openai_product_feeds`, `query_openai_feed_products`,
  `update_openai_feed_products` (prices in MINOR units, 8999 = 89.99).
- To remove a ChatGPT Ads campaign, ad group or ad for good (e.g. an orphaned,
  half-created launch), use `archive_campaign` / `archive_ad_group` / `archive_ad`.
  Archiving is irreversible — follow the changeset-safety skill and confirm with the
  user first; to stop spend temporarily, pause instead.
- Tracking: `get_recommended_tracking_template` with platform `openai`. Paid
  clicks use `utm_source=openai` — never `chatgpt`, which is organic ChatGPT
  traffic.

## Organize creatives by target audience

Decisa keeps image and video files itself, in one folder per target audience. Use it
when the user talks about who an ad is for, or has several videos to sort out. It
works without a Meta account.

An audience here is a folder that describes a person. It is **not** a targeting
audience on the ad network, such as one from `create_meta_custom_audience`.

**Start with `get_creative_next_steps`** when the user asks for help with ads or
creatives, or doesn't know where to begin. Most have never advertised: explain only
the `next` step in one or two plain sentences, offer to do it with them, and call it
again when it is done.

1. **Look first** — `list_creative_audiences`, then `get_creative_audience` for the
   persona, the creatives in order and what each one talks about. Read it before you
   write a new script, so you don't repeat a topic.
2. **One folder per audience** — `create_creative_audience` with a name and a
   description of the person: who they are, what they want, what bothers them. Ask
   the user; don't invent the persona. Refine it with `update_creative_audience`.
3. **Bring in the files** — `create_creative_upload_intent` for a file on the user's
   machine: confirm the exact file, then run the command it returns. For a file
   Decisa already keeps, `list_creative_files` → `add_creative_to_audience`. The same
   file can be in several audiences.
   For a carousel, send 2 to 10 images without an audience, then join them in order
   with `create_creative_carousel`. It works like any other creative.
4. **One topic per creative** — say in a few words what it talks about, such as the
   objection it answers. Set it when adding the file, or later with
   `update_audience_creative`.
5. **Choose how the folder is used** (the mode of the audience):
   - **test** (default): compare creatives and keep the best. Plan it with
     `create_creative_test`: say what each one is and let the user choose which go in,
     from any audience, even one already in another test. Then create one ad per
     creative, link them with `start_creative_test`, follow with `get_creative_test`
     and close with `finish_creative_test`. Nothing is decided before 7 full days.
     If one has a small mistake (a word, a price), do not restart: create the corrected
     ad in the same ad set, then record the swap with `replace_creative_test_piece`. It
     keeps its letter, the old numbers stay apart and that version needs 7 days again.
     The swap turns no ad on or off; do that only with the user's yes.
     For a conclusive answer, have Meta split the audience: see
     `get_creative_split_test_plan`.
   - **sequence**: each creative answers the next objection. Set the order with
     `order_audience_creatives`, sending every item id exactly once.

**The sequence is a plan until you build the ads.** No network enforces the order. On
Meta you can get close: one ad set per stage, with audiences of increasing age (such
as 7, 14 and 30 days) that leave out the earlier stage. Show the audiences, texts and
budget first, create everything PAUSED, and turn it on only after a clear yes.

Except for `send_creative_to_meta`, which only copies the file to the ad account,
nothing here reaches an ad network. None of it creates an ad or spends money.

These changes apply at once, with no changeset to review:
- `remove_creative_from_audience` keeps the file. `rename_creative_file` only changes
  its name.
- `archive_creative_audience` keeps the files, but no tool brings the folder back.
  Confirm first.
- `delete_creative_file` is permanent. Confirm the exact file. It is refused while an
  audience still uses the file.

To watch a file that is already in a Meta ad account, use
`list_meta_creative_library` → `get_meta_creative_playback`. The links to files are
temporary: share them now, don't save them. If there is no video link, offer the
Facebook link it returns.

## Order of operations

1. **Clarify intent** — objective, daily/lifetime budget, audience, geo, and the
   landing URL. Don't invent a budget; ask.
2. **Build the structure** with sensible defaults, narrating each step.
3. **Wire tracking** — make sure the destination URL carries the right UTM /
   tracking template so conversions attribute back (see `attribution-setup` and
   `get_recommended_tracking_template`).
4. **Turn on spend through a changeset** — budgets, bids, and enabling
   (`update_campaign_budget`, `update_ad_group_budget`, `update_meta_bid_controls`,
   `enable_campaign`, `enable_ad`, …) are spend-affecting. Draft → preview →
   approve → apply per the `changeset-safety` skill. Never enable a campaign or set
   a budget silently.

## Guardrails

- **Default to paused / draft.** Assemble everything, then get explicit approval
  before anything can spend.
- **Show the full plan before approval** — structure, budget, targeting, and the
  estimated daily spend — so the user is deciding with eyes open.
- **Strong defaults, stated assumptions.** When you pick a bid strategy, match type,
  or audience default, say so and why, so the user can correct it.
- **Duplicate to iterate** — `duplicate_meta_campaign` / `duplicate_meta_adset` /
  `duplicate_meta_ad` are safer than rebuilding from scratch when testing variants.
