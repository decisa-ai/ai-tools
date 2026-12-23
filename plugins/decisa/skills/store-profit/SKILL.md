---
name: store-profit
description: Use this when a user who sells on a marketplace (Shopee) asks how much they really earn, which products lose money, what fees the store takes, why a payout was low, or wants to record what their products cost. Gives the sequence — stores → profit → missing costs → products → orders — and how to avoid presenting an unknown as zero. Read decisa-orientation first.
keywords: [shopee, loja, lucro, margem, custo, taxas, comissão, repasse, marketplace, vendas, profit, payout]
---

# Store profit

A marketplace panel shows sales. The seller needs what is **left** after
commission, fees, shipping, product cost, tax and ads. Decisa imports that from
connected stores every hour. All amounts are in cents.

## The sequence

1. **Check the stores** — `list_stores`. If one needs to be reconnected, or is
   still importing, say so before quoting any number. Connecting and reconnecting
   happen on the Integrations page; you cannot do them.
2. **Get the result** — `get_store_profit` for the period. Read what was left out
   before reading the profit (see below).
3. **Fill missing costs** — `list_store_product_profit` with `missing_cost` on.
   Ask the user what they pay for each product, or for their cost list, then
   record it with `set_product_costs` (up to 500 at once) and go back to step 2.
4. **Find what loses money** — `list_store_product_profit` sorted by profit,
   ascending.
5. **Explain one order** — `list_store_orders` shows every fee and whether the
   payout is released, estimated or unknown.

If a recent order is missing, `sync_store` updates the store now. It runs in the
background: check `list_stores` for the last sync before reading again.

## Reading the numbers

- **Unknown is not zero.** Products without a cost and orders without a payout are
  outside the profit, and the answer says how much they are worth. Tell the user.
  If most sales are outside, do not give the profit as a conclusion.
- **Ad spend can be unknown.** Then profit after ads is empty. Give the profit
  before ads and say so.
- **An estimated payout can still change.** Only a released one is final.
- **A large "other" fee** means Decisa could not name a charge. Point it out.
- **Never add currencies together.**

## Recording costs

- Never estimate a cost. Ask.
- Show the list back and get a clear yes before a large update.
- By default a cost fills past sales that had none and applies to new ones. Turn
  on `overwrite_past` only when the user says the old cost was **wrong**. If the
  supplier changed the price, leave it off, or past profit changes too.

## Giving advice

- A product with a loss has several ways out: price, supplier, discount, ads or
  stopping it. Say which cost weighs most and let the user choose. You cannot
  change prices or listings.
- Do not promise what a new price will do to sales.
- Store sales are **not** in campaign ROAS: the marketplace does not say which ad
  brought the buyer. For ROAS, use `roas-investigation`. Shopify orders are in
  `list_conversions`, not in store profit.
