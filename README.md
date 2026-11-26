# KVM VPS hosting from SixtyNet: what each plan costs, why the residential IP plans block ports 80 and 443, and which one to buy

SixtyNet's KVM VPS hosting starts at **$200 a year**, about $16.67 a month, for LAX-STARTER: 2 cores, 2 GB of RAM, 40 GB of NVMe and 5 TB of traffic on a 2 Gbps port. That is also the cheapest plan in the lineup that can serve a public website.

The residential IP line, which is the reason most people end up on this host at all, starts at **$260 a year** and cannot host a public site. Ports 80 and 443 are closed on every residential plan to stop the IP from being reclassified as a datacenter address. If your project is a website, you want the LAX plans. If the IP's residential character is the product, you want the residential plans and you host elsewhere.

Everything below is from SixtyNet's own plan cards plus one published test of the residential line. Prices are USD, billed annually.

> **Quick pick**
> - **Public website, app, VPN, mail, game server:** LAX-STARTER, **$200/year** for 2 cores / 2 GB / 40 GB NVMe / 5 TB. 👉 [See LAX-STARTER's current price and order it](https://sixtynet.net/aff.php?aff=39)
> - **You need a US residential IP for streaming, marketplace or e-commerce accounts:** Residential-STARTER at **$260/year**, with the port restriction accepted up front. 👉 [Check the residential plan and its IP terms](https://sixtynet.net/aff.php?aff=39)
> - **You need more than 2 GB of RAM:** LAX-MICRO at $400/year is the next step that still makes sense. The 8-core tiers are for people who already know what's eating the CPU.

## The full SixtyNet KVM VPS lineup

| Plan | Cores / RAM / NVMe | Network and traffic | Annual price (USD) | Order |
| --- | --- | --- | --- | --- |
| LAX-STARTER | 2 / 2 GB / 40 GB, 12,500 IOPS | 2 Gbps premium, 5 TB, DDoS protection | **$200** (list $240) | [Order LAX-STARTER](https://sixtynet.net/aff.php?aff=39) |
| LAX-MICRO | 4 / 4 GB / 80 GB, 12,500 IOPS | 4 Gbps premium, 10 TB, DDoS protection | **$400** (list $480) | [Order LAX-MICRO](https://sixtynet.net/aff.php?aff=39) |
| LAX-MEDIUM | 8 / 8 GB / 160 GB, 25,000 IOPS | 10 Gbps premium, 20 TB, DDoS protection | **$800** (list $960) | [Order LAX-MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| LAX-LARGE | 8 / 16 GB / 320 GB, 25,000 IOPS | 10 Gbps premium, 40 TB, DDoS protection | **$1,600** (list $1,920) | [Order LAX-LARGE](https://sixtynet.net/aff.php?aff=39) |
| Residential-STARTER | 2 / 2 GB / 40 GB, 12,500 IOPS | 2 Gbps premium, 5 TB, residential IP, ports 80/443 closed | **$260** (list $300) | [Order Residential-STARTER](https://sixtynet.net/aff.php?aff=39) |
| Los Angeles China Unicom-Premium | Network product, not a VPS | AS9929, 100M base with 3x burst, 95th-percentile billing, free BGP session | **$2,500** (list $3,000) | [See the China Unicom option](https://sixtynet.net/aff.php?aff=39) |

The last row is a transit and bandwidth product that sits on the same page. It is not a virtual server, and it is not comparable to the rows above it. It matters only if you already run hardware in Los Angeles and need China Unicom Premium (AS9929) capacity with 95th-percentile billing.

The same page continues above Residential-STARTER with larger residential tiers, and adds a China-optimised residential pair and a storage configuration. Those are listed by configuration rather than with a headline price on the card, so confirm the figure on the order form.

| Also listed | Cores / RAM / NVMe | Notes |
| --- | --- | --- |
| Residential, 4-core | 4 / 4 GB / 80 GB | 4 Gbps, 10 TB, residential IP, 80/443 closed |
| Residential, 8-core | 8 / 8 GB / 160 GB | 10 Gbps, 20 TB, residential IP, 80/443 closed |
| Residential, 16-core | 16 / 16 GB / 320 GB | 10 Gbps, 40 TB, residential IP, 80/443 closed |
| Residential AS9929, 2-core | 2 / 2 GB / 40 GB | China-optimised, 5 TB, refunds to account balance only |
| Residential AS9929, 4-core | 4 / 4 GB / 80 GB | China-optimised, 10 TB, same refund restriction |
| Storage plan | 4 / 4 GB / 300 GB RAID 10 plus 200 GB bonus | 10 Gbps, 10 TB, DDoS protection |

SixtyNet also sells mobile-IP plans with 50 GB of high-speed data. Those exist for cases where a mobile IP is the point and throughput isn't, so they don't belong in a web hosting decision.

## What the numbers on those cards mean

Two figures get confused constantly: port speed and traffic. The 2, 4 and 10 Gbps numbers are the premium network uplink for that plan. The 5 TB to 40 TB figure is the monthly allowance you can actually push through it. A 10 Gbps port with a 5 TB ceiling runs at full speed for about 70 minutes a month before the allowance is gone. Pick by traffic first, port speed second.

IOPS is the other one. The 12,500 and 25,000 figures describe storage operations per second across NVMe in RAID. For a database or a busy WordPress install, that number, not the core count, decides whether the box feels responsive.

DDoS protection is listed on all four LAX plans and on the storage plan. It is not listed on the residential plans, where the residential IP itself is the feature. If you're running anything public-facing, that's another reason the LAX line is the right side of the catalogue.

A published test of the residential line measured around 1 Gbps in practice against an advertised 10 Gbps port, on an unlabelled CPU at roughly 2 GHz, with disk I/O around 178 MB/s. Treat these boxes as network products with adequate compute, not as compute products. If your workload is CPU-bound, the money goes further elsewhere.

## KVM in one minute, and the OpenVZ question

KVM is built into the Linux kernel, which turns the host into a hypervisor. Each virtual server gets its own virtualised hardware, its own kernel, and resources that are isolated rather than pooled with the neighbours. That's why a KVM VPS can run any operating system, including Windows, FreeBSD and custom ISOs, while OpenVZ containers share the host kernel and are limited to Linux. OpenVZ is cheaper to sell because it packs more containers onto a node; KVM costs more because the isolation is real.

The practical consequence: on KVM, a noisy neighbour on the same node cannot eat your RAM. On OpenVZ, memory is shared and oversubscription is common. If a host won't tell you which one it uses, assume the cheaper one.

One naming trap. The KVM console you see in a control panel is a Keyboard, Video, Mouse remote session, the thing you use to fix a broken boot when SSH is dead. It is a remote console, not the virtualisation type. SixtyNet's panel handles OS reinstalls, reboots and that VNC console, so a bad kernel upgrade doesn't require a support ticket.

## Which plan fits which job

**A single website or a handful of small sites.** LAX-STARTER. 2 GB of RAM runs Nginx, PHP and MySQL comfortably for a site doing a few thousand visits a day. If you're installing a paid control panel, go up to LAX-MICRO, because the panel will take a large share of that 2 GB before your site loads anything.

**Docker, a small API, or a VPN endpoint.** LAX-STARTER again, or LAX-MICRO if you want headroom. Both have the traffic allowance to matter and DDoS protection in front.

**Databases and in-memory caches.** LAX-MICRO at 4 GB, or LAX-MEDIUM at 8 GB with the higher IOPS tier. RAM is the constraint, not cores.

**Streaming, marketplace seller accounts, ad verification, price scraping from a US connection.** Residential-STARTER and up. Accept that you cannot serve a page from it, and plan the architecture so the residential box does the requests while a LAX box or another host serves the front end.

**China-facing traffic.** The AS9929 residential pair, if you need both a China-optimised route and a residential IP. Note the refund condition below before you pay.

👉 [Compare the current SixtyNet plan prices side by side](https://sixtynet.net/aff.php?aff=39)

## What a year actually costs

SixtyNet prices these plans annually. There's no monthly option on the cards, so the entry ticket is twelve months whether you want it or not.

| Plan | Annual | Effective monthly | List price at renewal |
| --- | --- | --- | --- |
| LAX-STARTER | $200 | $16.67 | $240 |
| LAX-MICRO | $400 | $33.33 | $480 |
| LAX-MEDIUM | $800 | $66.67 | $960 |
| LAX-LARGE | $1,600 | $133.33 | $1,920 |
| Residential-STARTER | $260 | $21.67 | $300 |

The discount is real but modest: 17% on the LAX line, 13% on the residential starter, measured against the list price printed next to it. Budget the list price from year two and you won't get a surprise. That's the number to compare against other hosts, not the $16.67 headline.

Three years of LAX-STARTER at list price is $720. Three years at the current discounted rate is $600. Neither includes a control panel licence, which is billed separately wherever you buy it.

## Limits, and who should not buy

**Ports 80 and 443 are closed on every residential plan.** This is stated on the product card, not buried in a policy page. No public website, no Let's Encrypt HTTP validation, no webhook endpoints on 443. Some residential variants go further and reject all unsolicited probes, with access limited to whitelisted or port-forwarded devices. Read that as: secure by default, awkward by default.

**Refunds on the AS9929 residential plans go to account balance only.** Not to your card. If you're testing whether a residential IP unlocks what you need, that's the wrong product to test with.

**The money-back window is short.** Three days by the account of a published review, against an industry norm of 30. Decide before checkout.

**There is one location: Los Angeles.** No European or Asian region. If latency to Frankfurt matters, this isn't the host.

**IPv6 isn't on the plan cards,** and a test of the Astound-based residential line found none enabled. Confirm if you need it.

**CPU performance is modest.** The same test measured an unlabelled ~2 GHz part. Fine for a web front end, wrong for transcoding or CI runners.

**Residential IPs carry risk-control baggage.** The IP is the product, which means it can also be flagged, and the provider's control over that is limited.

👉 [Check availability and the current annual rate before the price changes](https://sixtynet.net/aff.php?aff=39)

## How it stacks up against other KVM hosts

| Provider | Entry configuration | Price | Billing note |
| --- | --- | --- | --- |
| SixtyNet | 2 cores / 2 GB / 40 GB NVMe / 5 TB | $200/yr | Annual only, 17% off list |
| Rad Web Hosting | 1 vCPU / 256 MB / 4 GB SSD / 1 TB | $3.19/mo | 36-month promo; list is $8.00/mo |
| Vyper Hosting | 2 vCores / 4 GB DDR5 / 50 GB NVMe | £8.00/mo | Monthly, UK or US location |
| Liquid Web | 1 vCPU / 4 GB / 120 GB / 2 TB | $17/mo | Monthly, memory-optimised tier |

Read that table with two caveats. Currencies differ and no conversion is applied, so £8 is not $8. And Rad's $3.19 is a 36-month promotional rate, which is $114.84 committed over three years, not a monthly price you can leave after one cycle. Against £8 for 4 GB of DDR5 in the UK, SixtyNet's $33.33 effective monthly for 4 GB in Los Angeles is a different product aimed at a different buyer. The residential IP is what you're paying for, and nobody in that table sells one.

## FAQ

**Can I host a website on the residential plans?**
No. Ports 80 and 443 are closed. Use a LAX plan for anything that serves pages, and keep the residential box for outbound work.

**KVM or OpenVZ?**
KVM. SixtyNet's instances are KVM, which means full isolation and the ability to install any OS or a custom ISO. OpenVZ would share the host kernel and limit you to Linux.

**Is there monthly billing?**
The plans are priced annually. If you want to try the service cheaply, the smallest annual plan is the cheapest entry, not a monthly one.

**Will 2 GB run cPanel or Plesk?**
It will start, and it will be tight. A paid panel consumes a large slice of 2 GB before your sites load. If a control panel is part of the plan, budget for LAX-MICRO.

**Can I run Windows?**
KVM supports it technically. SixtyNet doesn't advertise Windows licensing on the plan cards, so assume you bring your own licence and confirm the template list before ordering.

**Does a residential IP guarantee access to US-only services?**
No. It changes how the connection is classified. Services that fingerprint browsers, payment methods and behaviour will still catch inconsistency.

## What to do next

If your project serves pages to the public, take LAX-STARTER at $200 a year and move to LAX-MICRO the moment you add a control panel or a second busy site. If the residential IP is the entire reason you're here, take Residential-STARTER at $260 and design around the closed ports from day one.

Two things to confirm on the order form before you pay: whether renewal is billed at the $240/$300 list price, and whether the refund route for the plan you chose returns cash or account credit. The second one is already answered for the AS9929 residential pair, and the answer is credit.

👉 [Start with the plan that matches your workload](https://sixtynet.net/aff.php?aff=39)
