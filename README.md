# Cheapest web hosting in Canada with no renewal price jump: Canadian hosting renewal prices dataset

What does Canadian web hosting actually cost at renewal, not just in the first term? This is a small, maintained dataset of entry plan intro prices, renewal prices, required terms and monthly billing prices, read from each host's own official pages.

**Publisher disclosure:** DotMoose (https://dotmoose.com) publishes this dataset and is one of the hosts in it. That is a commercial interest, stated plainly so you can weigh it. Every row carries its official source URL and the date it was checked, including DotMoose's own rows and rows where another host is cheaper on a long term.

Data: [canadian-hosting-renewal-prices.csv](canadian-hosting-renewal-prices.csv)
Method and limitations: [METHOD.md](METHOD.md)

## What the December 2026 check shows

- Long-term intro prices and monthly billing prices are different products. Several advertised prices in this dataset need a 36 month term, and the renewal price on that same term is higher.
- WHC Go was C$3.89/mo on a 36 month cart selection, renewing at $6.99/month. No 1 month cycle was shown.
- HostPapa Web Hosting Essentials was $2.95/month for a 3 year first term on 2026-12-16, renewing at $8.99/month billed $323.64. Three days earlier the same page showed $1.25/month. Intro prices move; renewal tables are the stable part.
- CanSpace Starter displayed $4.99/mo in CAD with the same price at renewal, and a $179.64 total. The billing cycle label and a monthly billing price were not clear on the page read, so this dataset records neither as published.
- Canadian Web Hosting Lite publishes regular CAD rates by term: 8.95/mo monthly, down to 5.95/mo at 2 years or longer, before a first term code.
- DotMoose Shared Starter is C$5.99/mo on monthly billing and renews at C$5.99/mo on monthly billing. DotMoose is not the cheapest row in this dataset on every term, and this dataset does not claim it is.
- Some hosts do not publish a clear renewal price on the pages read. Those fields say `not_published_clearly` instead of a guess.

## Hosts checked

DotMoose, WHC, HostPapa, CanSpace, Canadian Web Hosting, Websavers, FullHost and HostUpon. 13 plan rows. This is not a complete list of Canadian hosts and does not claim to be.

Most rows were checked 2026-12-16. HostUpon keeps a 2026-12-13 date because a fresh fetch failed on 2026-12-16; the row was not relabelled.

## Related DotMoose pages

- Canadian web hosting renewal prices study: https://dotmoose.com/5-year-cost/
- Hosting comparisons: https://dotmoose.com/compare/
- Cheap web hosting in Canada: https://dotmoose.com/cheap-web-hosting-canada/
- Hosting renewal prices, what beginners miss: https://dotmoose.com/blog/hosting-renewal-prices-what-beginners-miss/

## Update process

Prices are re-read from the official source URL in each row, the row's `date_checked` changes only when that page was actually read again, and changes are noted in the row notes. Corrections are welcome by issue or pull request, with the official URL and the date you read it. Third party review sites are not accepted as sources.

## How to cite

DotMoose, Canadian hosting renewal prices dataset, checked December 2026, https://github.com/dotmoosehosting/canadian-hosting-renewal-prices

## Licence

CC BY 4.0. See [LICENSE](LICENSE). Host names belong to their owners; this dataset is factual price information read from public official pages, with no copied marketing copy.
