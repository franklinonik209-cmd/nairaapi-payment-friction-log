# AI API Payment Friction Log

A public, sourced dataset of developers' own reports of being unable to pay for AI APIs, harvested from public forums, posts and guides. The models are open to everyone. The payment is not: in country after country, developers report that the checkout itself is the wall, through declined cards, regulatory blocks, currency limits and billing bugs.

First published Nov 30, 2026. Updated by weekly harvest.

## What is in it

- **42 counted complaint rows** at first publication: dated, country-tagged, each with its public source. Reports span Nigeria, India, Indonesia, Vietnam and global threads, dated 2024 to 2026.
- **About 21 unique named posters.** Several rows are anonymous in their source and are marked as such.
- **2 rows name a spend amount.** Spend is the dataset's thinnest column and is reported as-is, never estimated.
- **71% of rows are API-credit payments; 29% are subscription payments** failing on the same card rails.
- **2 provider-side status incidents** are logged separately and are NOT counted as complaints.
- **An FX-spread index** (in the dataset file): what local payment gateways actually charge for frontier models, measured against official exchange rates. Latest snapshot, Nov 29, 2026: the Nigerian gateway tracked here prices at an implied rate of ₦1,573 per dollar against an official rate of ₦1,363.10, a premium of about 15.4% on headline models.

The dataset's stated target is 50 sourced complaints with 10 naming a spend. That target is not met yet. The counts above are the true counts today, and each weekly batch states its own count as it lands.

## Failure modes documented

Card declined at checkout; RBI e-mandate block (India); $0 international limit on naira cards (Nigeria); 3D Secure pass-then-loop; paid but not credited; double charge on retry; billing-page lockout; Stripe-side pre-bank block; prepaid-migration billing lockout; zero-value verification failure.

## Read the data

- [evidence-log.md](evidence-log.md): the full dataset, with every entry, its source, corroboration notes and the dated FX-spread index snapshots.
- [failure-modes.md](failure-modes.md): the 42 rows collapsed into 12 named failure modes, each mapped to the layer where the payment dies, what the developer sees, and the design answer that prevents it.

## Method and limits

- Public posts only. No private groups, no scraping behind logins, and no contact with the people in the dataset.
- Every row carries a source or it does not go in. Rows documented second-hand, through a published analysis of a thread, are flagged as such.
- A few rows were captured from forum listing pages before their individual thread URLs were recorded. Those rows link to the listing page or analysis where the report was documented. No URL in this dataset is guessed.
- Quotes are the posters' own words, lightly normalized for punctuation.
- This is a growing harvest, not a census. Absence of a country or a provider here means it has not been harvested yet, not that the problem is absent there.

## Corrections and additions

Corrections are welcome: open an issue with the public source link. New reports are added only with a dated public source, under the same rules as the existing rows.

## Who maintains this

The NairaAPI project, which is building one API key for frontier models with payment in naira. The gateway is in free beta: get a capped beta API key at https://onikanglobal.com/nairaapi.html#beta

## License

Dataset text is released under CC BY 4.0 (see LICENSE). Quoted posts remain the words of their authors, included with source links for documentation.
