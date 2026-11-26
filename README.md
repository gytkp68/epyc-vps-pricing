# EPYC VPS: What It Should Cost, How Much RAM You Need, and Which SixtyNet Plan Fits (Full Plan Table, Real Annual Cost)

SixtyNet's EPYC VPS line starts at **$200 a year** for 2 vCPU, 2GB RAM, 40GB NVMe and 5TB of traffic on its LAX DDoS-protected plans, with a residential-IP variant listed from **$140 a year** for the same core specs. That is roughly $16.67 a month at the entry tier, more than the hourly-billed EPYC entry plans from the big clouds and well under what a managed EPYC host charges.

What follows is the full plan table, the per-gigabyte math that shows exactly where the money goes across the four tiers, a port restriction that decides whether you can host a website at all, and a three-day refund window you need to know about before you pay.

## Quick answer: which SixtyNet plan most people should pick

> Take **LAX-STARTER at $200/year** (2 vCPU, 2GB RAM, 40GB NVMe, 5TB traffic) if you are running a single site, an API, or a small Docker stack. It is the cheapest tier that still gives you a public-facing IP with ports 80 and 443 open. Step up to LAX-MICRO at $400/year only when you have measured that 2GB of RAM is not enough.

The residential-IP plans are cheaper per year, but they do not open ports 80 or 443, so they cannot serve a normal website. More on that below.

👉 [Check SixtyNet's current EPYC VPS plans and pricing](https://sixtynet.net/aff.php?aff=39)

## SixtyNet EPYC VPS plans and prices

SixtyNet splits its VPS catalogue into two lines with identical hardware specs but different IP types. The LAX line is DDoS-protected and open to the public internet. The Residential line hands you a residential IP address and blocks the standard web ports.

| Plan | vCPU | RAM | NVMe | Traffic | Annual price |
| --- | --- | --- | --- | --- | --- |
| [ LAX-STARTER](https://sixtynet.net/aff.php?aff=39) | 2 | 2 GB | 40 GB | 5 TB | $200/yr (list $240) |
| [ LAX-MICRO](https://sixtynet.net/aff.php?aff=39) | 4 | 4 GB | 80 GB | 10 TB | $400/yr (list $480) |
| [ LAX-MEDIUM](https://sixtynet.net/aff.php?aff=39) | 8 | 8 GB | 160 GB | 20 TB | $800/yr (list $960) |
| [ LAX-LARGE](https://sixtynet.net/aff.php?aff=39) | 8 | 16 GB | 320 GB | 40 TB | $1,600/yr (list $1,920) |
| [ Residential-STARTER](https://sixtynet.net/aff.php?aff=39) | 2 | 2 GB | 40 GB | 5 TB | $140/yr (list $180)* |
| [ Residential-MICRO](https://sixtynet.net/aff.php?aff=39) | 4 | 4 GB | 80 GB | 10 TB | $340/yr (list $420)* |
| [ Residential-MEDIUM](https://sixtynet.net/aff.php?aff=39) | 8 | 8 GB | 160 GB | 20 TB | $740/yr (list $900)* |
| [ Residential-LARGE](https://sixtynet.net/aff.php?aff=39) | 16 | 16 GB | 320 GB | 40 TB | $1,540/yr (list $1,860)* |

\*Residential annual prices come from third-party plan listings rather than SixtyNet's own price table. Confirm the figure on the checkout page before ordering.

SixtyNet also lists two AS9929 China-optimised configurations (2 vCPU/2GB/40GB and 4 vCPU/4GB/80GB) without public pricing. Those are quoted on request, and the terms attached to that product line say refunds are issued as site credit only.

All plans carry 12,500 IOPS at the 2 and 4 vCPU tiers and 25,000 IOPS at 8 vCPU and above, plus 2G to 10G of premium network capacity depending on tier.

### The pricing is almost perfectly linear, and that tells you something

Do the subtraction between adjacent tiers and the LAX line prices out like a utility bill. Every extra gigabyte of RAM costs **$100 per year**. Every extra gigabyte of NVMe costs $5 per year. Every extra terabyte of traffic costs $40 per year. Those three rates hold exactly from STARTER through LARGE.

That gives you a clean per-unit figure: **$100 per GB of RAM per year**, or about $8.33 per GB per month, identical across all four LAX tiers. There is no volume discount for buying bigger, and no penalty either. You are paying for capacity at a fixed rate.

The one place the pattern breaks is CPU. LAX-LARGE doubles your RAM, storage and traffic over LAX-MEDIUM but keeps the same 8 vCPU. Its cost per vCPU is $200 a year against $100 on the other three tiers. If your workload is thread-bound rather than memory-bound, LARGE is the wrong upgrade.

The Residential line behaves differently. Cost per GB of RAM climbs from $70 at STARTER to $85 at MICRO, $92.50 at MEDIUM and $96.25 at LARGE, so the larger residential plans get proportionally more expensive rather than less.

## What an EPYC VPS actually buys you

AMD's EPYC is a server CPU line, not a desktop part. Compared with Intel's Xeon, EPYC chips generally offer higher core and thread counts, better performance per watt, and eight memory channels per socket against Xeon's six. Xeon still tends to win on single-core clock speed, which is why general web hosting and low-concurrency workloads often run perfectly well on older or cheaper Xeon hardware.

Against Ryzen, the split is about purpose. Ryzen targets desktop and gaming use and boosts much higher; one EPYC host quotes up to 5.7 GHz on its Ryzen 9 line. EPYC trades peak clock for core density and memory bandwidth, which is what you want when you are packing many containers or virtual machines onto one box.

The practical question for a VPS buyer is not "which CPU is faster" but "does my workload need many threads or one fast thread." A single WordPress site with modest traffic needs neither. A PostgreSQL instance serving concurrent queries, a Docker host running six services, or a build server compiles in parallel and benefits from cores.

SixtyNet's product material and third-party listings describe its stack as AMD EPYC processors with DDR4-3200 memory and NVMe storage. DDR4 is worth noting: AMD's Genoa 9004 generation pairs with DDR5, so DDR4-3200 points to Milan 7003 or an earlier generation. SixtyNet's own VPS page does not name the CPU generation or the clock speed, so if you are buying for a specific instruction set or need to know the core architecture, open a pre-sales ticket and get it in writing.

## How to size your plan without overpaying

The tiers are far enough apart that the decision comes down to memory, not CPU. Work backwards from what your software actually holds in RAM.

**A single site, a reverse proxy, or a small API** fits in 2GB. LAX-STARTER at $200/year is the right buy, and the 40GB of NVMe is enough for the OS, the app and a few months of logs.

**A database plus an application on the same box** needs 4GB. MySQL or PostgreSQL will use whatever you give them for caching, and running the database and the app in 2GB means swapping. LAX-MICRO at $400/year is the smallest tier where a combined stack is comfortable.

**A Docker host with several services, or a multi-site setup**, needs 8GB. LAX-MEDIUM at $800/year gives you 8 vCPU alongside it, which is the most balanced point in the lineup.

**LAX-LARGE** only makes sense if you need 16GB of RAM and 40TB of traffic but genuinely do not need more than 8 threads. Buying it for CPU headroom is a waste, since the core count does not move.

On the residential side, the same logic applies with one extra constraint covered in the next section.

👉 [See the full SixtyNet plan lineup and current annual pricing](https://sixtynet.net/aff.php?aff=39)

## The residential IP catch: no ports 80 or 443

Every residential-IP plan on SixtyNet's page carries the same warning: **ports 80 and 443 are not open**, cited as IP risk control. That single line rules those plans out for hosting a public website, a public API, or anything a browser needs to reach over standard HTTP or HTTPS.

These plans exist for a different job. Residential IP addresses are used for social media account management, price scraping, ad verification and SEO monitoring, where the destination site treats a datacenter IP range with suspicion but a residential address looks like an ordinary home connection. If that is your use case, the $140 annual entry price is aggressive for a residential IP with 2 vCPU and 5TB of traffic.

If you are building anything that needs a public URL, buy the LAX line. It carries DDoS protection and no port restriction.

There is a second restriction buried in the AS9929 China-optimised variant: that product runs in a maximum-security mode that rejects all external probes and scans, restricting access to whitelisted or port-forwarded devices only, and refunds for it are issued as site balance rather than to your payment method. If you are evaluating that line specifically, budget for the fact that a refund leaves the money inside SixtyNet.

## What the first year really costs

SixtyNet shows $200 next to a crossed-out $240 for LAX-STARTER, labelled "Save 17%." That $240 is the list price, and $200 is the discounted annual rate. The gap matters at renewal: if the discount is promotional rather than permanent, year two costs $240, a 20% increase, or $40 more than what you budgeted from the headline figure.

The same structure applies up the line. LAX-MEDIUM renews at $960 if the discount lapses, LAX-LARGE at $1,920. On the residential side the discount runs deeper, up to 22% off list on the entry tier.

SixtyNet's page also mentions quarterly and annual payment discounts without publishing the exact percentages. If you are comparing against a monthly-billed host, convert everything to a yearly figure first, then ask support whether the discounted rate carries into the renewal term. A host that discounts 17% in year one and bills list price in year two is more expensive over three years than one that charges a flat rate.

SixtyNet's annual prices are discounted from a higher list, so the renewal question is the single most important thing to confirm in writing before you commit.

## Refunds, payment methods, and the pre-order checklist

SixtyNet's refund policy is **three days from invoice creation**, not the thirty days most hosts offer. A full refund also requires that you have used no more than **5GB** of transfer quota, and the refund is calculated from the moment you file the request, so traffic burned while the ticket sits in the queue counts against you.

The practical move: shut the instance down before you open the ticket. SixtyNet's own policy page recommends exactly that, and it prevents a refund rejection on quota grounds. Refunds go back to the original payment method, minus a handling fee, and any promo code you used will not be restored.

Two more things to verify at checkout rather than assume. Third-party reviews report that card payments have been suspended for fraud-prevention reasons at points during 2026, so check which payment methods are live before you plan around a credit card. And public listings point to a single Los Angeles datacenter, which means no European or Asian location despite the China-optimised AS9929 network line. The network routing is optimised for China; the server is still in California.

👉 [Start with the LAX-STARTER plan at $200/year](https://sixtynet.net/aff.php?aff=39)

## Who should not buy this

If you are running one low-traffic WordPress site, $200 a year is roughly two to four times what a competent 1GB or 2GB VPS costs elsewhere. Entry-level EPYC plans from other providers start around $3.89 a month, and a $7.71 plan with 2GB RAM and 50GB NVMe covers most small sites comfortably. SixtyNet's value sits in the LAX network quality and the residential IP option, not in raw price per gigabyte.

If you want a game server, skip EPYC entirely. Game workloads want high single-thread clock speed, which is Ryzen territory.

If you need a European or Asian location, a 30-day money-back window, or Windows licensing confirmed up front, this is not the provider to build around. SixtyNet's page does not state Windows availability or pricing, and the three-day refund window leaves almost no room to test an OS image and change your mind.

If you need 48GB of RAM, look at hosts that publish larger tiers. SixtyNet tops out at 16GB per instance on the plans listed here.

## FAQ

**Is a vCPU the same as a physical core?**
No. SixtyNet's "2 CORE" and "4 CORE" figures are virtual CPU allocations, which are typically threads on a shared physical EPYC socket. Two vCPU does not mean two dedicated physical cores.

**Can I host a website on a residential plan?**
Not on standard ports. Ports 80 and 443 are closed across the residential line. Use the LAX plans for anything public-facing.

**Is the 5TB traffic figure monthly or per billing cycle?**
SixtyNet's plan listings state "5TB traffic" without specifying the measurement period or whether inbound traffic counts. Ask before you buy if you expect heavy transfer, since the refund policy ties directly to how much quota you have consumed.

**Can I upgrade my plan later without losing my IP?**
SixtyNet does not document a resize path publicly. Ask support before you buy if IP stability matters for DNS or allowlists.

**Which EPYC generation is it?**
Not stated on the VPS page. The DDR4-3200 memory listed in product materials points to Milan 7003 or earlier rather than the DDR5-based Genoa 9004 generation. Confirm with a pre-sales ticket if the generation affects your software.

**Is there a cheaper monthly option?**
SixtyNet advertises quarterly and annual payment discounts but does not publish monthly rates alongside them. If you want to test before committing to a year, ask what the monthly rate is and compare it against the annual figure plus the risk of the three-day refund window.

## The final rule

One site, one API, or a small stack: **LAX-STARTER at $200/year**, and only move up when you have watched memory usage actually hit the ceiling. A combined database and app: **LAX-MICRO at $400/year**. A container host running several services: **LAX-MEDIUM at $800/year**. Residential IP for scraping or social work, never for a website: **Residential-STARTER from $140/year**.

Before you pay, confirm two things in writing: whether the discounted annual rate carries into renewal, and whether backups or snapshots cost extra. Neither is published on the plan table, and both change the real annual cost more than any tier choice you make.

👉 [Compare SixtyNet's EPYC VPS plans and lock in the current annual rate](https://sixtynet.net/aff.php?aff=39)
