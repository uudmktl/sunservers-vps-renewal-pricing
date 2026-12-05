# SunServers review: is the $2.99 VPS enough, why is there no published renewal price, and should you take shared or VPS? (full plan table, refund and uptime terms)

SunServers sells KVM VPS from $2.99/mo, shared hosting from $1.00/mo and dedicated hardware from $79.99/mo, with a 30-day money-back window on most product lines and servers in six US and Indian cities. The figure you won't find anywhere on the site is the renewal price. It isn't published for any VPS tier, so $2.99 is a first-term number with no stated end date. Get that number from support in writing before you pay.

Below is the full plan table, which tier fits which job, what the refund and uptime terms actually exclude, where the servers sit, and what the small review base says.

> **Quick pick.** Comfortable on a command line: VPS Launch at $2.99/mo, 1 vCPU / 2 GB RAM / 50 GB NVMe / 1 TB traffic, unmanaged with full root. One small site and no server admin: shared Basic at $1.00/mo. A real application with concurrent users: VPS Growth at $10.99/mo for 3 vCPU and 8 GB RAM. 👉 [Start with the $2.99 VPS Launch plan](https://bill.sunservers.net/aff.php?aff=14)

## Every plan SunServers lists

| Plan | Core specs | Price | Billing | Order |
| --- | --- | --- | --- | --- |
| Shared Basic | 5 domains, 20 GB NVMe, 10 GB bandwidth, daily backups, free SSL, free migration | $1.00/mo | Monthly | [Order Shared Basic](https://bill.sunservers.net/aff.php?aff=14) |
| Shared Pro | 10 domains, 110 GB NVMe, 20 GB bandwidth | $3.67/mo | Monthly | [Order Shared Pro](https://bill.sunservers.net/aff.php?aff=14) |
| Shared Business | 15 domains, 210 GB NVMe, 30 GB bandwidth | $14.50/mo | Monthly | [Order Shared Business](https://bill.sunservers.net/aff.php?aff=14) |
| WordPress Basic | 1 site, 10 GB storage, 5 GB bandwidth | $2.99/mo | Monthly | [Order WordPress Basic](https://bill.sunservers.net/aff.php?aff=14) |
| VPS Launch | 1 vCPU, 2 GB DDR4, 50 GB NVMe, 1 TB traffic, KVM, root | $2.99/mo | Monthly | [Order VPS Launch](https://bill.sunservers.net/aff.php?aff=14) |
| VPS Startup | 2 vCPU, 6 GB RAM, 100 GB NVMe, 5 TB traffic | $5.99/mo | Monthly | [Order VPS Startup](https://bill.sunservers.net/aff.php?aff=14) |
| VPS Growth | 3 vCPU, 8 GB RAM, 200 GB NVMe, 10 TB traffic | $10.99/mo | Monthly | [Order VPS Growth](https://bill.sunservers.net/aff.php?aff=14) |
| VPS Conglomerate (top tier) | 12 vCPU, 96 GB RAM, 400 GB NVMe, 30 TB traffic | $49.99/mo | Monthly | [Order the top VPS tier](https://bill.sunservers.net/aff.php?aff=14) |
| Reseller Starter | 10 cPanel accounts, 250 GB NVMe | $6.99/mo | Monthly | [Order Reseller Starter](https://bill.sunservers.net/aff.php?aff=14) |
| Reseller Budget | 50 cPanel accounts, 400 GB NVMe | $18.99/mo | Monthly | [Order Reseller Budget](https://bill.sunservers.net/aff.php?aff=14) |
| Reseller Unlimited | 100 cPanel accounts, 2 TB bandwidth, free WHMCS | $39.99/mo | Monthly | [Order Reseller Unlimited](https://bill.sunservers.net/aff.php?aff=14) |
| Dedicated Limited Servers | Dual Xeon E5-2697v3 (28 cores), 128 GB DDR4, 500 GB SSD, 30 TB, 10 GbE | $79.99/mo | Monthly, non-refundable | [Order the dedicated server](https://bill.sunservers.net/aff.php?aff=14) |

Three things the table can't settle. First, the VPS lineup has seven tiers and published tables disagree on the price of the largest ones, with one listing the 12 vCPU plan at $65.99 rather than $49.99, so check the cart total. Second, reseller prices also vary between listings (Starter appears as both $6.99 and $9.99), so confirm before paying. Third, the shared bandwidth column is quoted in gigabytes here; a comparison table elsewhere prints the same plans in terabytes, which would be a different product. Confirm the number on the order page.

Email hosting and IPv4 leasing are sold as separate product categories inside the client portal. Their plan prices aren't tied to a name anywhere I could verify, so they stay out of the table rather than get a made-up number. WordPress also has Pro and Deluxe tiers above Basic.

## Which tier fits which job

A brochure site, portfolio, landing page or a WordPress blog with almost no traffic belongs on shared Basic at $1.00. Storage isn't the constraint: 20 GB NVMe covers a lot of pages. Bandwidth is, at 10 GB. A handful of image-heavy pages with a few hundred visitors a month will eat into that, and Pro at $3.67 only lifts you to 20 GB. If you expect traffic, budget for Business at $14.50 or skip to a VPS.

One WordPress site where you'd rather not assemble the stack yourself fits WP Basic: 1 site, 10 GB storage, 5 GB bandwidth, listed at $2.99. Need a second site? Shared Pro at $3.67 is cheaper than stacking WordPress plans.

Anything that needs root goes to VPS Launch. Node, Laravel queue workers, Docker, a VPN endpoint, a staging copy of a live site: 1 vCPU and 2 GB RAM handles those, and it won't handle a production WooCommerce store. For a real application with a database and steady concurrency, VPS Growth at $10.99 (3 vCPU, 8 GB, 200 GB NVMe, 10 TB traffic) is the sensible middle. VPS Startup at $5.99 is for the in-between case: a plugin-heavy WordPress site or a small API.

Agencies should look at reseller plans by account count rather than storage. Starter covers 10 cPanel accounts, Budget 50, and the 100-account tier at $39.99 lists a free WHMCS licence, which normally costs $15–25/mo on its own. "Unlimited" storage on that tier will have a fair-use ceiling nobody publishes, so ask before you park client backups there.

Dedicated is the $79.99 box: 28 cores, 128 GB DDR4, 500 GB SSD, 30 TB on a 10 GbE port, for high-traffic sites and database-heavy workloads. It's the one plan explicitly marked non-refundable. You can't benchmark it and send it back.

One product-wide caveat: VPS and dedicated servers are unmanaged, with no managed tier published. If "root access" reads as a chore rather than a feature, none of the VPS plans are right for you.

## Renewal pricing: the number nobody publishes

Both independent reviews of this host flag the same gap. Renewal prices and billing details aren't consistently published, and the plan pages print a monthly figure without stating a minimum term. That leaves three questions to send support before checkout:

1. What does this exact tier cost on the second invoice, and is the renewal price different from the first-term price?
2. Is there a setup fee?
3. Is the advertised price monthly, annual-only, or first-term-only?

Pay monthly until you have written answers. Prepaying a year to lock in a price you can't see is a bad trade, and there's a second reason for caution: a deal listing notes that the brand says it started in 2019 while the domain was registered in 2024. That doesn't prove anything about reliability, but it means the company history is unverified. A hosting directory puts the customer base at roughly 2,340 clients, which is small next to the majors. Start with one monthly invoice. 👉 [Check current VPS tiers and cart totals](https://bill.sunservers.net/aff.php?aff=14)

## Refunds and uptime: read the exclusions

The 30-day money-back window covers most product lines. It excludes dedicated servers, IPv4 leasing, setup fees, domains and software licences, and cancelling less than seven days before the service date can carry a fee of up to 50%. The $79.99 dedicated plan is marked non-refundable on the plan itself.

Uptime comes in two versions. Service pages state 99.99% network uptime; a separate FAQ states 99.9% and calls it SLA-backed. Both sets of terms exclude scheduled maintenance and events outside the provider's control, including DDoS attacks and upstream network failures. No compensation schedule is published, so a month that lands at 99.5% produces no credit and no refund route. Vultr and DigitalOcean both publish SLA credit terms for downtime, which is the practical difference between a guarantee and a number on a page.

Treat 99.99% as a target rather than a contract, and keep your own off-server backups on VPS and dedicated plans. Shared hosting includes daily backups; an unmanaged VPS does not back itself up. 👉 [Compare plans inside the 30-day window](https://bill.sunservers.net/aff.php?aff=14)

## Where the servers are, and who should care

Six datacenter cities: Dallas, Miami, New York Metro, Los Angeles, Mumbai and Pune. The published VPS offer deploys in Dallas and Mumbai. Dallas runs 106,866 sq ft with N+1 power redundancy and N+2 cooling, the kind of detail that separates an operated facility from a resold rack.

There is nothing in Europe, Southeast Asia or Australia. If your visitors are in Frankfurt, Singapore or Sydney, the round trip to Dallas or Mumbai is a physical distance no plan upgrade fixes. Ping a test server from your region before you commit to an annual term, or start monthly and measure.

For an Indian audience the Mumbai and Pune nodes are a genuine advantage over US-only hosts, and the India phone line suggests the market is more than an afterthought.

## Support and what the reviews actually say

Support runs 24/7 over live chat and email, with phone numbers in the US (+1-469-453-8235) and India (+91-8329797449). The site mentions support awards without naming who issued them, and publishes no first-response target, ticket resolution time or escalation path. Ask a pre-sales question and time the reply; that tells you more than an award badge.

The review base is thin enough that it should be read as anecdotes. Trustpilot shows 4.1 from six reviews, two of them in the last 12 months, and notes the company hasn't invited customers recently, so the score may not be representative. HostAdvice says outright that it doesn't have enough data to review the brand properly and carries four user reviews.

What those roughly ten reviews describe: replies that arrive quickly and solve the problem, clean IPv4 subnets on VPS and email, a custom CMS migrated without downtime, a 6 GB VPS stable for six months after a skeptical purchase, and Windows hosting running a SaaS project better than expected. A directory's collected feedback mentions a couple of minor outages, one slow response and an outage that wasn't communicated well. Ten reviews is not a reputation, in either direction.

## Who shouldn't buy SunServers

- **Sites with a European or Southeast Asian audience.** No nodes in either region, and latency is the one thing a bigger plan can't fix.
- **Anyone who wants the host to manage the server.** No managed VPS or managed dedicated tier is published.
- **Buyers who need a renewal price on the page before ordering.** Hetzner, Vultr and DigitalOcean all publish flat monthly pricing and SLA credit terms, and all three have wider geographic coverage. If predictable billing matters more than the $2.99 entry price, one of them is the better fit.
- **Anyone who needs phone support outside US and India business hours.**

## FAQ

**Will the price go up at renewal?** The site doesn't say. No renewal price is published for any VPS tier, so the honest answer is that you have to ask and get it in writing. Don't assume $2.99 continues.

**Can I get a refund?** 30 days on most product lines. Dedicated servers, IPv4 leasing, setup fees, domains and licences are excluded, and late cancellations can carry a fee of up to 50%.

**Is the VPS managed?** No. You get KVM virtualisation, full root access and instant deployment, and you handle the software stack.

**Which locations can I pick?** Six cities overall (Dallas, Miami, New York Metro, Los Angeles, Mumbai, Pune); the published VPS offer runs in Dallas and Mumbai.

**Can I run Windows?** A Windows VPS category exists in the client portal, and reviewers mention Windows shared hosting. The Windows plan specs aren't published, so confirm the image and licensing with sales.

**Do they sell email hosting and IPv4 addresses?** Yes, both are separate categories in the billing portal. Prices sit in the cart.

## Before you pay

Run this list once, in order:

1. Renewal price for your exact tier, in writing.
2. Setup fee and minimum billing term.
3. The bandwidth figure on shared plans, in GB, on the order page.
4. Whether your specific product is inside the 30-day refund.
5. A ping test from your audience's region.

Then pick by job: one small site, shared Basic. One WordPress site, WP Basic. Root and a custom stack, VPS Launch. A production app, VPS Growth. Client accounts, reseller. Sustained high traffic, the dedicated box, with the non-refundable label in mind. 👉 [Pick your plan and confirm the renewal price first](https://bill.sunservers.net/aff.php?aff=14)
