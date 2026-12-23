# IP Geolocation API: Free and Paid Options Compared Honestly — Prices, Limits, and When IPstack Is Worth Paying For

You need to turn an IP address into a location. Maybe also the network behind it, a timezone, or a fraud signal. The honest answer up front: for a surprising number of projects, a free IP geolocation API is genuinely good enough, and I'll point you at the best ones without asking for anything. Paid makes sense for specific reasons — HTTPS in production, commercial rights, deeper data, and billing that doesn't hard-fail when you spike. If you already know you're in that camp, here's the paid option this article covers in detail:

👉 [IPstack on apilayer — compare plans and grab an access key](https://apilayer.com?fpr=li-5f6bd9)

One disclosure before anything else: the apilayer links in this article are affiliate links. If you subscribe through one, I earn a commission and you pay nothing extra. That cuts both ways — the free services below are legitimately good, and I'll say so where they are, because a reader who buys the wrong tool and refunds it helps nobody.

## IPstack's plans: everything apilayer currently lists

IPstack is apilayer's IP geolocation product. Here is the full plan list from its official page, with the feature differences that actually change what you can build:

| Plan | Price | What it adds (or lacks) |
| --- | --- | --- |
| Free | $0 | Location module, HTTPS, JSON/XML. No Time Zone, Connection, or Currency modules. No commercial use. |
| Starter | $12.99/mo | Time Zone, Connection and Currency modules unlock. Commercial use allowed. Standard support. |
| Professional | $59.99/mo | Same feature set as Starter, cheaper per-request overages. |
| Enterprise | $99.99/mo | Security module (proxy/threat detection) and bulk endpoint — up to 50 IPs per request. |

Request quotas per tier are shown on the signup page itself; what's public on the pricing table is the overage rate for each extra request beyond your monthly allowance: $0.0010392 on Starter, $0.00047992 on Professional, $0.00019998 on Enterprise. The Free tier has no overage billing — you stop at your cap rather than getting surprise charges. You also get automatic email and dashboard notifications at 75%, 90%, and 100% of your allowance, which is more warning than most APIs give you.

👉 [IPstack plans and sign-up on apilayer](https://apilayer.com?fpr=li-5f6bd9)

## The four questions that actually separate free from paid

Forget feature checklists for a second. Every decision about an IP geolocation API comes down to four things, and it's worth seeing how the free options fail each one.

**Can you call it from an HTTPS page?** The free endpoint at ip-api.com is HTTP only — 256-bit SSL is reserved for their paid tier. On any site served over HTTPS, a plain HTTP API call gets blocked by the browser as mixed content. That alone disqualifies it for most production websites.

**Is commercial use allowed?** ip-api's free tier explicitly forbids it. OpenIPData licenses its output CC0, so commercial use is fine there. Paid plans like IPstack bundle commercial rights from Starter up.

**What does the limit look like when you hit it?** ip-api throttles at 45 requests per minute per IP, returns HTTP 429, and bans you for an hour if you keep pushing. A fixed daily quota simply runs out. IPstack instead bills overages at a published per-request rate, so a traffic spike costs money instead of breaking your site — you decide which trade you prefer.

**How deep is the data?** A free API typically returns country, city, coordinates, ASN. Paid tiers add timezone details with DST transitions, currency, connection type, hostname lookup, and security signals. Whether you need any of that depends entirely on what you're building.

## The free contenders, judged fairly

**ip-api.com** has been running since 2012 and is the easiest thing on this list to try: no key, no registration, one curl and you're done. Response times are genuinely fast — under 50 milliseconds in most of the world, on Anycast-backed servers in the US, EU and APAC. It supports XML, CSV, JSONP, batch requests, and localized responses in eight languages including Chinese and Japanese. But it's HTTP-only on the free tier, capped at 45 requests per minute, and non-commercial only. Their Pro fixes all three at €13.3/month, but if you're paying anyway, compare it against the alternatives below.

**OpenIPData** is the strongest free option for real production use. No key, no daily limit on single lookups, HTTPS, open CORS, IPv4 and IPv6, and CC0-licensed output you can ship in a paid product. The team publishes its own accuracy score rather than vague claims: tested against 14,591 devices with known locations, it gets the country right 97.7% of the time and the city right 65.3%. That city number is worth internalizing — city-level IP geolocation is hard everywhere, not just here. It also returns 45 fields including risk scoring, VPN/hosting/bot flags, and abuse history, and its database rebuilds twice a day. For batch work there are limits: 100 addresses per GET, 1,000 per POST, capped at 2 requests per second.

**ipgeolocation.io** has the richest response of the key-based services: full timezone objects with DST start/end dates, currency, languages, country metadata, optional DMA codes, and user-agent parsing. A standard lookup costs 1 API credit; security and abuse modules cost extra. Its free tier allows about 1,000 lookups a day per its own pricing page as of early December 2026. If you want deep timezone and locale data on a budget, it's a strong pick — just note you need to sign up and manage a key.

**ipinfo.io Lite** is unlimited on the free tier but returns country only — no city. Fine for region-blocking or language redirects; useless for anything city-shaped.

**REST Countries' IP API** is a smaller, deliberately simple surface: one GET endpoint, three independent data sources cross-referenced with fallback, a demo key so you can test without an account, and a consistent response shape where unknown values come back as null instead of missing keys. Rate limiting kicks in around 20 requests per 10 seconds, and browser calls only work if your hostname is whitelisted on your key — server-side calls are unaffected.

## What IPstack actually gives you

The pitch is speed plus modules: results in milliseconds in JSON or XML, located at first glance with an access key, with hostname lookup and security insights (proxy detection, threat levels) available depending on tier. The bulk endpoint handles up to 50 addresses per request on Enterprise. Every request requires a valid access key — there's no anonymous tier — and rate limits follow your subscription.

Third-party signal is decent but not worshipful. It sits at 4.5 out of 5 across 142 reviews on G2, where users consistently praise fast responses and integration ease, and note the documentation has improved markedly. The same reviews flag the honest weaknesses: accuracy on mobile IPs can drift, especially on 4G/5G networks (true of every IP database, but worth knowing before you promise pinpoint city data), and the free tier's request volume and field access are tight. If free-tier prototyping is your main phase, pair IPstack's free key with one of the no-key services above and burn the free quota only where you need its specific fields.

## Side by side

| Service | Key needed | Free allowance | City-level data | Commercial use |
| --- | --- | --- | --- | --- |
| OpenIPData | No | No daily limit (2 req/s for batches) | Yes | Yes, CC0 |
| ip-api.com | No | 45 req/min, HTTP only | Yes | No |
| ipwho.is | No | ~1,000/day | Yes | Yes |
| ipgeolocation.io | Yes | ~1,000/day | Yes | Yes |
| ipinfo.io Lite | Yes | Unlimited | Country only | With attribution |
| IPstack (apilayer) | Yes | Free tier for testing | Yes | From Starter ($12.99/mo) |

## Which one for your situation

A weekend script, a CLI tool, or something running server-side on a personal project: ip-api.com or OpenIPData, and don't pay for anything.

A commercial website served over HTTPS with modest lookup volume: OpenIPData is hard to argue with — free, CC0, HTTPS, no key. If you also want structured timezone/currency data and support behind you, IPstack Starter at $12.99/month is the cheapest key-based option here with commercial rights.

Fraud checking, content personalization, or anything where a hard rate limit failing in production would cost more than a subscription: this is where paid plans earn their keep. IPstack's overage billing means a spike degrades your budget, not your uptime, and the Security module (Enterprise tier) adds proxy and threat detection in the same call.

Bulk enrichment of large IP lists: OpenIPData's POST endpoint (1,000 per call) or, on the paid side, IPstack Enterprise's 50-per-request bulk endpoint — for millions of addresses, OpenIPData also lets you download the database and query locally, which is the right answer at that scale regardless of budget.

## Before you click subscribe

Three things worth knowing about apilayer's billing model. First, overages are automatic — past 100% of your allowance, extra requests bill at the per-request rate for your tier rather than cutting you off, so set your plan according to your real traffic, not your average month. Second, the email notifications at 75% and 90% give you time to upgrade before overage charges start. Third, switching from monthly to yearly billing goes through their contact page rather than a self-serve toggle, so pick your billing cycle deliberately at signup.

If that trade — published overage rates, no hard cutoffs, commercial rights, and module depth — matches what you're building:

👉 [IPstack on apilayer — start on the free key, upgrade when traffic demands it](https://apilayer.com?fpr=li-5f6bd9)

And if it doesn't, the free options above will carry you further than most articles would have you believe. That's the whole point of comparing them honestly.
