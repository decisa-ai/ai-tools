---
name: attribution-setup
description: Use this when a user wants to start tracking conversions in Decisa, set up or verify attribution — UTM links, the first-party pixel, pixel event mappings, conversion triggers, or checkout webhooks — or asks for their Decisa API key or environment variables. Gives the setup order and the verification steps that prove data is actually flowing. Read decisa-orientation first.
keywords: [attribution, utm, pixel, tracking, webhook, conversion, atribuição, rastreamento, conversão, "instalar pixel", kiwify, hotmart, "api key", chave, "variáveis de ambiente", DECISA_API_KEY]
---

# Attribution setup

Attribution is Decisa's revenue-truth layer: `UtmLink → Click → Session → Order →
AttributedConversion`. Setting it up means establishing each link in that chain and
then **verifying data actually arrives** — half-configured tracking is worse than
none because it silently undercounts.

Creating the first UTM link, installing the pixel, or registering the first checkout
webhook **self-activates** `attribution_enabled` — there is no manual toggle.

## Setup order

1. **Tag the traffic — UTM links.** `create_utm_link` builds trackable short links;
   `get_recommended_tracking_template` returns the right UTM template for the
   platform. Update or remove with `update_utm_link` / `delete_utm_link`.
   **A UTM template does NOT capture the click ID.** `gclid` / `fbclid` / `ttclid`
   are appended by the ad platform's own auto-tagging, and Google has no `{gclid}`
   ValueTrack macro — so no final URL suffix can substitute for the account
   setting. Full UTM tagging with auto-tagging OFF looks perfect and loses every
   click ID. On Google, verify with `get_google_tracking_blockers` (step 8).
2. **Install the pixel.** `create_pixel` provisions the first-party tracker; embed
   it on the site. `set_pixel_focus` to make a pixel the active one for the session.
   For **Meta**, pass only the name and the Pixel ID (`external_id`), then call
   `connect_meta_pixel`: conversions go out through the connected Meta login, so there
   is no token to find or paste. Do not walk the user through Events Manager. If it
   answers `META_NOT_CONNECTED` or `PIXEL_NOT_ACCESSIBLE`, call
   `generate_connection_link`, send the user that one link, then call it again. Before
   saying it works, confirm that a real event was delivered (`list_conversions`). If
   Meta refuses it, the user can paste a token on the pixel in Decisa, and that token
   takes priority.
   For **ChatGPT Ads** (platform `openai`), pass only the name and the Pixel ID
   (`external_id`, the `pixel_id` from `list_openai_conversion_pixels`). **Never
   ask for, or pass, its Conversions API key**: Decisa refuses it on the agent
   tools. Instead call `provision_openai_pixel_key` with the pixel and the linked
   ChatGPT Ads ad account: Decisa creates the key through that connection and
   stores it, and nobody sees it. It takes effect at once (no changeset) and
   creates a key on ChatGPT Ads, so confirm with the user first. A user may also
   paste a key in Decisa (Attribution → Pixels → the pixel → Edit pixel → access
   token). `get_signals_health` shows the pixel not ready until the key is there;
   `list_openai_conversion_events` shows what ChatGPT Ads received. No event
   mapping is needed for ChatGPT Ads: signup, trial start, subscription start and
   sale go out as its standard events.
3. **Map pixel events.** `create_pixel_event_mapping` tells Decisa how site events
   (view, add-to-cart, purchase) map to canonical events. Adjust with
   `update_pixel_event_mapping` / `delete_pixel_event_mapping`.
4. **Define what counts as a conversion.** `create_conversion_trigger` (group them
   with `create_trigger_group`) sets the rules that turn raw events into conversions.
5. **Give the app its keys.** When the app sends sales or events from its server, or
   the user asks where to get their Decisa keys, call `create_workspace_api_key`. Do
   not explain how to do it in the dashboard. Pick the name yourself and keep the
   default scopes. Then finish the job:
   - If you can edit the app's environment (a git-ignored `.env`, or its hosting),
     set the variables there. Restarting or redeploying a live app needs the user's OK.
   - Otherwise reply with `env_block` in a code block, so the user gets a copy button,
     plus one line on where to paste it.

   Leave out variables the app already has. Never commit the key or put it in browser
   code. The key is shown only once: if it is lost, create another and remove the old
   one with `revoke_workspace_api_key`. `list_workspace_api_keys` shows `last_used_at`
   once the app is sending.
6. **Connect checkout webhooks** for server-side purchase truth. Decisa handles the
   major brands directly (Shopify, Stripe) plus the Brazilian info-product ecosystem
   (Kiwify, Hotmart, Cakto, Eduzz, Monetizze, Yampi, NuvemShop), with a config-driven
   generic mapper for the long tail of "-Pay" gateways. Secret rotation:
   `rotate_inbound_webhook_secret`.
7. **Set the model.** `get_attribution_config` / `set_attribution_config` controls
   the attribution model (e.g. last-click) and windows.
8. **Google only — confirm the account can be measured at all.**
   `get_google_tracking_blockers` checks the three account-level gates no report
   covers: auto-tagging (OFF = every paid click permanently loses its `gclid`),
   conversion tracking status, and the customer data terms that gate enhanced
   conversion uploads. Fix auto-tagging with `update_google_auto_tagging`, which
   returns a DRAFT changeset; `submit_changeset` → `approve_changeset` →
   `apply_changeset`.

## Verify it's actually flowing (do not skip)

- `list_recent_pixel_events` / `list_test_events` — are clicks and events arriving?
- `list_unmapped_received_events` — events arriving but **not** mapped to a known
  type. A non-empty list means you're dropping signal; add a mapping.
- `get_webhook_coverage` — the delivered-but-dropped class for checkout webhooks.
- `get_signals_health` — overall pipe health.
- `get_attribution_match_rate` — how many conversions matched back to a click. Low
  match rate after setup = something upstream (UTM template, pixel, click capture)
  is misconfigured. On Google, run `get_google_tracking_blockers` BEFORE chasing the
  pixel: an account with auto-tagging off produces exactly this symptom while every
  other check reads green.

## Guardrails

- **Prove each step before moving on.** After installing the pixel, confirm events
  land before declaring tracking "done."
- **Treat a low match rate as a setup bug, not a fact of life** — chase it back up
  the chain.
- For deeper "tracking is broken" debugging, hand off to `signals-diagnostics`. For
  "the numbers look wrong," hand off to `roas-investigation`.
