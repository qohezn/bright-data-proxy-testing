# Bright Data Test: Does Your Proxy Actually Connect, What Can You Check for Free, and Which Plan Do You Need? (With Full Price Tables and Third-Party Benchmarks)

A failed Bright Data proxy test usually has nothing to do with the proxy. The most common cause is the test target: many tools default to google.com, and Bright Data blocks search-engine requests on datacenter, ISP and residential zones, so the tool reports a proxy error while the proxy itself is working. Point the test at `https://geo.brdtest.com/welcome.txt` instead.

If it still fails, three things explain most of the rest. The port may be wrong: Bright Data now serves traffic on `44445`, and the old certificates on `22225` and `33335` expired on September 25, 2026, so anything still pointing there fails. A residential zone may be waiting on KYC, which takes one to two business days and has no exceptions. Or the account may still be sitting in Playground mode without a payment method, which blocks the proxy networks and the Web Unlocker API entirely.

Below: a five-minute connectivity check you can run in Firefox or curl, the five failure modes with the fix for each, what the free tier can and cannot test, the full public price list, and what independent benchmarks actually measured.

> **If you only want to confirm the proxy connects:** start on the free tier (5,000 credits a month, no card) or pay-as-you-go at $1.50 per 1,000 requests. To test a live proxy without KYC, buy datacenter or ISP. Residential and Web Unlocker require KYC first.
> 👉 [Start on the free tier and pay-as-you-go pricing](https://get.brightdata.com/1i6720kvc3fm)

## Web Unlocker plans, all six tiers

These are the tiers listed on the pricing page as recorded in an October 2026 review, in USD, billed monthly.

| Plan | What you get | Price | Billing | Start |
| --- | --- | --- | --- | --- |
| Free tier | 5,000 requests or records a month, one pool shared across Web Unlocker, SERP API, Web Scraper API, Scraper Studio and Browser API | $0 | Renews on the 1st, no rollover, hard stop at zero | [Start free with 5,000 monthly credits](https://get.brightdata.com/1i6720kvc3fm) |
| Pay as you go | No commitment, prepaid balance, charged only for successful requests | $1.50 per 1,000 requests | Prepaid | [Test at the $1.50 pay-as-you-go rate](https://get.brightdata.com/1i6720kvc3fm) |
| Scale $499 | 383K Web Unlocker requests included, then $1.30 per 1,000 | $499/month | Monthly, cancel anytime | [Open the $499 Scale plan](https://get.brightdata.com/1i6720kvc3fm) |
| Scale $999 | 908K requests included, then $1.10 per 1,000 | $999/month | Monthly | [Compare the $999 Scale plan](https://get.brightdata.com/1i6720kvc3fm) |
| Scale $1,999 | 2M requests included, then $1.00 per 1,000 | $1,999/month | Monthly | [See the $1,999 tier with 2M requests](https://get.brightdata.com/1i6720kvc3fm) |
| Enterprise | Custom volume, account manager, premium SLA, priority support, SSO | Custom | Contract | [Ask for Enterprise volume pricing](https://get.brightdata.com/1i6720kvc3fm) |

The break-even points are worth calculating before you pick. At $1.50 per 1,000 requests, 383K requests cost about $575 on pay-as-you-go, more than the $499 plan that includes them, so the $499 tier wins somewhere around 333K requests a month. The $999 tier overtakes $499 at roughly 767K requests, and $1,999 overtakes $999 at about 1.82M.

## Datacenter, ISP and residential pricing

Web Unlocker is a managed fetching product. If you actually want a proxy endpoint to test in a browser or your own code, this is the list that matters.

| Product | Pool | Price | Unit | Start |
| --- | --- | --- | --- | --- |
| Datacenter, dedicated | 1.3M+ IPs | From $22/month for 10 IPs to $1,300/month for 1,000 | Per IP | [Price up dedicated datacenter IPs](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter, shared | Rotating pool of about 40,000 IPs | From $14/month for 10 IPs to $900/month for 1,000, or $0.60/GB without commitment | Per IP or per GB | [Check shared datacenter and per-GB rates](https://get.brightdata.com/1i6720kvc3fm) |
| Residential | 400M+ residential IPs | $8.40/GB pay-as-you-go; $499/month for 141GB, $999 for 332GB, $1,999 for 798GB | Per GB | [Review residential plans before KYC](https://get.brightdata.com/1i6720kvc3fm) |
| ISP | 1.3M+ static residential IPs, country targeting and SOCKS5 | Not published on the public price list | Per IP | [Ask for ISP static pricing](https://get.brightdata.com/1i6720kvc3fm) |

The residential figures come from PCMag's November 2026 review. Bright Data's own FAQ uses a different example, a 40GB package with unlimited residential IPs at $500 a month, which works out near $12.50/GB. Treat both as reference points and check the number inside your account before you commit; promotional discounts on residential traffic are frequent.

## How to test a Bright Data proxy in five minutes

**Get the right credentials first.** Open the zone in your dashboard, go to the **Overview** tab, and copy the proxy host, port, zone username and zone password from the Access details section. Your Bright Data website login is not the proxy login. It only gets you into the dashboard.

**Firefox path.** Settings → Network Settings → Manual proxy configuration. Put `http://brd.superproxy.io/` in the HTTP Proxy field and `44445` in the Port field. When Firefox prompts for credentials, enter the zone username and password, not your account email. Then load `https://geo.brdtest.com/welcome.txt`. If that page returns text, the proxy works.

**curl path.** From a shell:


curl -v -x http://ZONE_USERNAME:ZONE_PASSWORD@brd.superproxy.io:44445 https://geo.brdtest.com/welcome.txt


The `-v` flag prints the response headers, which is where Bright Data puts its custom error codes and messages when a request is refused. Without it you see a generic failure and have nothing to diagnose.

**Keep one IP for a session.** Bright Data rotates the IP on every request by default, so a login flow that spans several requests will look like it is coming from different machines. Append a `-session` token to the username to hold one IP for the length of the session.

**Never use a search engine as the test target.** Testing against google.com, bing or yandex on a datacenter, ISP or residential zone returns a block, and Firefox may throw "Software is Preventing Firefox From Safely Connecting to this site." That message means the domain is on a policy block list, not that your certificate is broken. Search engines need the SERP API.

## Why your Bright Data test fails: five causes and fixes

**1. The test target is a search engine.** Bright Data blocks these requests on proxy zones by policy. Fix: switch the target URL inside your tool's configuration to the `geo.brdtest.com` address. This is a tool setting, not something Bright Data controls.

**2. You are still on port 22225 or 33335.** The certificates for those ports expired on September 25, 2026 at 00:00 UTC. Traffic still relying on them fails. Fix: move to `44445` and install the matching root certificate, which changed with the July 2026 certificate rollout. Residential, Web Unlocker API and SERP API zones all need the correct certificate for the port you use.

**3. Residential without KYC.** Residential proxies require a KYC-verified business account, and there is no automatic or no-KYC path. A Bright Data spokesperson told PCMag that even product testing with a trial account needs KYC completed first, with no exceptions, and the process takes one to two business days. Fix: test with ISP or datacenter while the check runs. Neither requires KYC.

**4. Playground mode is blocking you.** Accounts created with a personal email and no payment method cannot use the proxy networks or the Web Unlocker API during the seven-day Playground period. The proxy credentials look valid and the dashboard shows traffic limits, but requests will not go through. Fix: add a payment method, which also starts the 30-day limited trial.

**5. The domain is outside the supported use cases.** Social media and ecommerce account management stopped being a supported use case on April 1, 2026, covering platforms such as TikTok and Instagram. Fix: change the target or the workflow. No configuration change makes a blocked use case work.

## What the free trial can actually test

New accounts land in a seven-day Playground mode with no credit card required. Playground is fine for exploring the dashboard and the scraper catalog, but as noted above it will not pass proxy traffic on a personal-email account without a payment method.

Separately from the trial, every new account gets a recurring **5,000 credits a month** free tier covering Web Unlocker, SERP API, Web Scraper API, Scraper Studio and Browser API. Those credits renew on the first of each month, do not roll over, and stop hard at zero unless you add funds. The free tier also disappears once you move to a monthly plan, so it is a testing allowance, not a permanent backstop.

The trial can be extended to **30 days** with proxy and Web Unlocker access by verifying your account, which comes with a $5 credit. That option is not offered in every country. If your account does not show it, the minimum top-up to start pay-as-you-go is $10.

👉 [Add a payment method and unlock proxy traffic for 30 days](https://get.brightdata.com/1i6720kvc3fm)

## What the benchmarks say about speed and success

Two sets of numbers are worth knowing, and they measure different things.

**ScrapingTest, 20-domain benchmark, October 2026.** Overall success rate was **94.7%**, fourth among 15 ranked APIs and an A grade on its scale. Measured cost came out at **$1.55 per 1,000** because 19 of 20 domains billed at the $1.50 pay-as-you-go rate and failed requests were not charged. Average response time was **14.6 seconds**, tenth of 15, and only 7 of the 20 domains averaged under five seconds.

The strong results: linkedin.com and instagram.com both returned **100%**, where three other APIs in the same test returned nothing at all. google.com also hit 100% at an average of **3.1 seconds**, through a general Web Unlocker zone rather than the dedicated SERP product.

The weak results clustered on review and travel sites. capterra.com and trustpilot.com both came in at **80.0%**, g2.com at **83.3%**, booking.com at **86.7%**, with averages between 31 and 52 seconds. Trustpilot averaged **43.5 seconds** with a p90 hitting the 90-second timeout, and capterra averaged **51.9 seconds**, fourteenth of 15 on speed. If your project is volume scraping of review sites, latency is a real limitation, not a rounding error.

One caveat on concurrency: the test framework sent a single request at a time with a 700ms gap because the shared test zone returned **401** under parallel load. Bright Data's pricing page lists unlimited concurrent requests. The third-party test neither confirms nor disproves that.

**Bright Data's own blog, November 18, 2026.** Nine public pages, three rounds each, comparing its fetch tool against a plain HTTP client and headless Chrome. The Bright Data tool succeeded on **89% (24 of 27)** fetches. A residential-IP HTTP client managed **15%**, a sandboxed HTTP client **15%**, and sandboxed headless Chrome **11%**. FedEx, OpenAI, Perplexity, G2 and Indeed all returned 0 of 3 for the plain clients and 3 of 3 for Bright Data. Walmart search returned an HTTP 200 page reading "Robot or human?" to the plain clients. Zillow was the one page where Bright Data failed outright, returning an error with a verification-form link instead of content. This is vendor-published content and should be read with that in mind, though the test date, page list and per-domain counts are specific enough to be useful.

If your targets are LinkedIn, Instagram, Google or retail product pages, the independent data supports the pitch. If they are review aggregators and hotel booking sites at volume, budget for slow responses and test those specific domains before you commit to a monthly tier.

👉 [Run your own hardest domain at the $1.50 pay-as-you-go rate](https://get.brightdata.com/1i6720kvc3fm)

## The billing details that change what a test costs

Five different billing units run across the catalog: per request (Web Unlocker, SERP, Crawl), per record (Scraper APIs, datasets), per GB (Browser API, residential), per IP (datacenter, ISP) and per page load (Scraper Studio). A pipeline that uses three products needs three separate budget models.

Enabling **Custom Headers and Cookies** flips the zone to billing 100% of requests, including failures, and new headers need compliance approval. That single toggle can double the effective cost of a messy test run.

Datacenter proxies carry a fair-use limit of **100GB per IP per month**, and it applies to dedicated and shared IPs alike. Overage is billed separately. A "dedicated" IP is not an unmetered one.

Accounts created before May 20, 2026 may still carry a premium domains list that bills listed hard sites at a higher rate. The list only loads inside the zone, so you cannot see the rate for a specific domain from the public pricing pages. Check the zone before you estimate.

Browser API is billed per GB, and on heavy pages that works out several times more expensive than fetching the same page through Web Unlocker. If you do not need interactive browser control, Web Unlocker is the cheaper path.

## FAQ

**Can I test Bright Data without KYC?**
Yes, with ISP or datacenter proxies. Neither requires verification, and both can be tested within minutes of signup. Residential has no exception, including for product testing.

**Why do I get a 401 during testing?**
A third-party benchmark hit 401 responses on a shared test zone under parallel load and dropped to single-stream requests. Bright Data lists unlimited concurrency on its pricing page. Neither claim has been independently reconciled, so test concurrency on your own zone before designing around it.

**Is the free tier really free?**
The 5,000 monthly credits require no card. They do not roll over, they stop at zero, and they vanish once you move to a monthly plan. Proxy traffic is not part of that allowance.

**Does the trial need a credit card?**
Playground does not. The 30-day limited trial, which adds proxy and Web Unlocker access plus a $5 credit, requires account verification and a payment method.

**Can I use Bright Data as a VPN?**
No. It is a proxy network for data collection, it does not encrypt your general browsing, and the official FAQ points people who want a free VPN elsewhere.

**What payment methods are accepted?**
AliPay, credit cards, Google Pay, PayPal, Payoneer and wire transfers, plus billing through AWS Marketplace and Azure. Cryptocurrency and other anonymous payment methods are not accepted. Mobile proxies have been discontinued.

## Which option fits your case

Testing connectivity only: take the free tier, buy the smallest datacenter or shared IP package, and point the test at `https://geo.brdtest.com/welcome.txt`. You will know within ten minutes.

Testing residential or Web Unlocker: start KYC on day one, because one to two business days is a real delay in a project timeline. Use ISP or datacenter to build the integration while you wait, then switch the credentials.

Running more than roughly 333K requests a month: the $499 Scale tier beats pay-as-you-go on arithmetic alone, and $999 beats $499 above about 767K.

Scraping review sites or travel inventory at volume: test those specific domains first. The 80% success rate and 40-plus second averages in the independent benchmark are the number to plan around, not the 94.7% headline.

Three things to confirm before you pay: that your client uses port `44445` with the matching certificate, that KYC is cleared if you need residential, and which billing unit your workload actually consumes. Getting any one of those wrong produces a bill that looks nothing like the price card.

👉 [Open Bright Data and start with the plan that matches your test](https://get.brightdata.com/1i6720kvc3fm)
