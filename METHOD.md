# Method and limitations

## Method

- Official host pages only. Sales pages, renewal pricing pages and the cart selection an official page links to.
- Entry shared plan and, where clearly published, entry managed WordPress plan per host.
- Prices are recorded in the currency as published. No currency conversion. Where a page shows only a dollar sign, the dataset says so and does not label it CAD or USD.
- Intro price, intro term, renewal price, renewal term, monthly billing price, term required, included summary, official source URL and date checked per row.
- A figure shown without a label is not recorded as a renewal price. A total divided by a monthly rate is noted as derived, not quoted.
- `not_published_clearly` means the official pages read did not state the field clearly in extracted text. It does not mean the host has no such price.

## Limitations

- 8 hosts, 13 rows. Not a complete census of Canadian hosting, not a ranking, and no performance, support or uptime testing.
- Plan selectors and carts do not always render in text extraction. Websavers' shared price table and CanSpace's billing cycle label are the clearest gaps in the December 2026 check.
- Promotions change fast. HostPapa's Essentials intro changed between 2026-12-13 and 2026-12-16. Check the official page before buying.
- Taxes, domain costs, addons and price changes after the date checked are out of scope.
- HostUpon's row is dated 2026-12-13 because a fresh fetch failed on 2026-12-16.
- The publisher, DotMoose, sells hosting and appears in the dataset. Rows are included whether or not they favour DotMoose, and every row can be checked against its source URL.

## Updates

Re-read the official URL, update only what the page now shows, set `date_checked` to the date actually read, and note the change. Never relabel a stale row with a new date.
