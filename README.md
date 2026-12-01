# BuyVM New York: which slices are in stock, what does 10 TB of storage cost, and how good is the NYC network? (Full price table)

New York is one of BuyVM's three locations, and the cheapest way in is a **$24/year Slice 512** with unmetered bandwidth on a 1 Gbps port. A **10 TB block storage slab in New York lists at $50/month**, and on 14 November 2026 that SKU was showing sold out. Popular configurations sell out regularly, so the order button being grey is normal weather rather than a glitch.

Below is the full slice line with prices, the New York storage options, what a first year actually costs once the paid add-ons are counted, the January 2026 peering incident in NYC and how it was resolved, and the workloads where you should buy somewhere else.

> **Quick pick:** for one small New York box doing VPN, proxy, monitoring or a couple of Docker containers, the **Slice 512 at $24/year** covers it: 512 MB RAM, 10 GB SSD, 1 Gbps unmetered, one IPv4. It is annual-only, so there is no monthly option.
> 👉 [See the current Slice 512 listing and New York stock](https://my.frantech.ca/aff.php?aff=7343)

## BuyVM New York plans and prices

Every slice runs on KVM with custom kernel and ISO support, ships with one IPv4, five free snapshots per location, and a DirectAdmin licence restricted to BuyVM IPs. Cores are fair-share below the 4 GB tier and dedicated from Slice 4096 upward.

| Plan | CPU / RAM | Disk | Price and billing | Order |
| --- | --- | --- | --- | --- |
| Slice 512 | 1 fair-share core / 512 MB | 10 GB SSD | $24/year, annual only | [Order Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 1024 | 1 fair-share core / 1 GB | 20 GB SSD | $3.50/month | [Order Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 2048 | 1 fair-share core / 2 GB | 40 GB SSD | $7/month | [Order Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 4096 | Dedicated core / 4 GB | 80 GB SSD | $15/month | [Order Slice 4096](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 8 GB | 2 cores / 8 GB | 160 GB | $30/month | [Order High Volume 8 GB](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 28 GB | 7 cores / 28 GB | 560 GB | $105/month | [Order High Volume 28 GB](https://my.frantech.ca/aff.php?aff=7343) |

The high-volume line scales between those two ends; a 12 GB configuration is listed at $45/month. All of them run unmetered on 1000 Mbps ports.

Prices above come from BuyVM's published plan pages and independent trackers checked in November 2026. The order page is the only number that counts at checkout. Two figures floating around aggregator sites are not real: a €3/month "Starter" block on one review page, and a Switzerland plan at $1,740/year on another. BuyVM publishes three locations and none of them is in Switzerland.

## What you can actually buy in New York

BuyVM's own location list is Las Vegas, New York, and Roost in Luxembourg. Singapore shows up in older directory listings and some reviews still mention Miami; neither appears on the current datacenter list, and both should be treated as stale data.

New York sells the same slice line as the other two facilities, plus block storage as a separate product with its own SKU. The New York 10 TB slab is listed at **$50.00/month**, matching the $5 per TB per month rate that applies across the storage line: 256 GB for $1.25/month, 1 TB for $5/month, 10 TB for $50/month. Availability for that New York 10 TB SKU has cycled sold out, restocked, sold out, with the most recent check on 14 November 2026 at 08:26 showing sold out.

Stock is the recurring caveat with this host. Popular slices and popular cities sell out and stay that way for weeks at a time, and storage plans are among the items that go out of stock most often. Two practical consequences: check the New York selector before you get attached to a configuration, and if you need a specific size in a specific city on a specific date, have a fallback plan.

Slabs attach to a slice in the same facility over an InfiniBand RDMA fabric with NVMe read and write buffers, and they can be detached, moved and reattached to another slice in that facility without a reboot. Limits worth knowing before you design around them: a maximum of eight slabs per server, 10 TB per slab, upgrades allowed, downgrades not. If you need to shrink, you order a new slab and move the data yourself.

## What a New York VPS actually costs in year one

Annualised, the slice line looks like this:

- Slice 512: $24 per year
- Slice 1024: $42 per year at $3.50/month
- Slice 2048: $84 per year at $7/month
- Slice 4096: $180 per year at $15/month
- Slice 4096 plus a 1 TB slab: $20/month, or $240 per year

That last combination is the one people build media servers and backup targets on, and $20/month for 4 GB of RAM, 80 GB of local SSD and a terabyte of separate block storage is hard to match elsewhere once egress fees enter the picture.

The add-ons push the number up, and they are easy to miss because they are ordered separately rather than bundled:

- **DDoS-filtered IP: $3/month per IP**, added at checkout.
- **Automatic nightly backups: 10% of the instance base price**, with a $0.50/month minimum on the two smallest slices, keeping seven days of restores. On a Slice 2048 that is $0.70/month; on a 28 GB high-volume plan it is $10.50/month.
- **Extra IPv4 addresses are paid.** One is included.
- **No free tier and no hourly billing.** You pay monthly or yearly, and Slice 512 is yearly only.

A realistic small production box in New York, meaning Slice 2048 with a filtered IP and nightly backups, comes to about $10.70/month. Budget that rather than the $7 headline.

Two billing rules matter more than the price. Downgrades are not offered, only upgrades, because shrinking a drive risks data loss. And refunds are narrow: three days, first PayPal or credit card order only, with account credit explicitly not withdrawable. Cancelling before the due date converts the remainder of the cycle into account credit rather than money back, and when a cancellation runs, the data and the backups are destroyed along with the IPs.

👉 [Price a 4 GB slice with a 1 TB slab at $20/month](https://my.frantech.ca/aff.php?aff=7343)

## How good is the New York network?

Every slice gets a 1 Gbps port with no transfer meter, which is the single most common reason people move to this host from providers that bill egress. The peering is the part worth reading carefully.

In January 2026 a user running MikroTik CHR on a New York VPS reported packet loss and slow throughput to networks BuyVM reaches over NYIIX, naming Cloudflare, Fastly and Netflix specifically. A ticket opened on the Wednesday had no reply at the time of posting. The situation resolved later, and the resolution is the interesting part: BuyVM depeered from Cloudflare, Cloudflare traffic began routing via Cogent instead, and the connection worked again. That reads as a single transit-path problem that was fixed, not as evidence that New York is a bad location. It does illustrate the failure mode to expect, where a specific path degrades and the fix arrives without a ticket update.

Support hours are published as 07:00–16:00 GMT-7 Monday to Friday, 08:00–12:00 Saturday, closed Sundays and US holidays, with prompt replies not guaranteed outside those hours. That is consistent with a small team, and it is the thing to weigh if you need someone awake at 3 a.m. your time.

DDoS filtering is a paid add-on but a substantial one. Three dollars per month per IP buys always-on scrubbing rated at 3.5+ Tbps and 700+ million packets per second, pooled per location and delivered through Path.net. BuyVM's published mitigation example is a 200 Gbit/s, 57.6 Mpps attack against a Minecraft community that stayed online without nullroutes. The covered categories include volumetric floods, TCP and UDP floods, NTP, DNS, SSDP and SNMP amplification, and resource-exhaustion patterns like Slowloris. The SLA is 99.9% uptime and it explicitly excludes downtime caused by application-layer floods; service credits live in the terms of service rather than on a marketing page.

Two more network details. Each VPS gets a routed /64 IPv6 block, with larger subnets available on request according to community documentation. BGP is not documented as a product; one user in that January thread runs BGP on a New York CHR instance to work around CGNAT, so ask support directly if your plan depends on announcing your own space.

👉 [Add Path.net DDoS filtering to a New York IP for $3/month](https://my.frantech.ca/aff.php?aff=7343)

## Who should not buy a New York slice

This is a self-managed KVM box with a good panel and no managed layer. The Stallion control panel handles reboots, ISOs, networking, snapshots and slab migration, and that is close to the whole feature surface. There is no application marketplace, no Kubernetes integration, no autoscaling API, and no object storage product; Frantech has said an object store may come later, and today it does not exist.

Skip it if any of these describe you:

- You want someone else to run the server, patch it and answer the phone.
- Your architecture assumes S3-compatible object storage as a first-class primitive.
- You need to scale up and down by the hour, or provision from Terraform.
- You need low latency in Asia-Pacific. Three locations, none of them in the region.
- You need enterprise contracting and a compliance department on the other end.
- You expect to downgrade a plan later, or get a cash refund after the three-day window.

There is also a size floor worth respecting. The 10 GB disk on the entry slice is one round of updates away from full, and fair-share CPU on the 1 GB and 2 GB tiers means a neighbour compiling something will be visible in your timings. If your workload is CPU-sensitive, the 4 GB tier is where dedicated cores start.

## BuyVM New York FAQ

**Is there a test IP for the New York location?**
No current one is published. Old speedtest hostnames and IPs circulate from years ago and say nothing about today's routing. Open a ticket and ask for a current test address if you need to measure latency from your own network before ordering.

**Where in New York is the facility?**
BuyVM lists the location as New York, New York. No street address or specific carrier hotel is published, so treat claims about which building it sits in as unverified.

**Can I downgrade a slice or a slab?**
No. Upgrades only, on both. The stated reason is that shrinking a drive risks data loss. To go smaller on storage, order a new slab and migrate the data yourself.

**Is there hourly billing?**
No. Monthly or yearly only, and Slice 512 is yearly only.

**What is the refund policy?**
Three days, first PayPal or credit card order only. Account credit cannot be withdrawn, and cancelling early turns the remaining cycle into credit rather than a refund.

**Can I pay with Alipay?**
No. PayPal and credit cards are the supported methods.

**Are backups included?**
No. Nightly backups are 10% of the base price with a $0.50 minimum and seven days of retention. Five free snapshots per location are included on every plan, and those are manual rollback points rather than a backup system.

**How much IPv6 do I get?**
A routed /64 per VPS.

## Which New York plan fits your workload

The decision rules are short because the line is short.

- One box for a VPN, a proxy exit, uptime monitoring or an IRC bouncer: **Slice 512 at $24/year** is the whole answer. Ten gigabytes of disk is the constraint to watch.
- A small site, a couple of Docker containers, or anything where you want the free DirectAdmin licence to be usable: **Slice 2048 at $7/month**. DirectAdmin wants at least 1 GB of RAM to behave, so the licence is a real perk from the 1 GB tier up.
- Anything CPU-sensitive, a build agent, a game server, a small SaaS backend: **Slice 4096 at $15/month**, where cores stop being fair-share.
- A media library, offsite backup target or download box: **Slice 4096 plus a 1 TB slab at $20/month**, with the option to grow the slab to 10 TB without a reboot.

Before you pay, confirm two things on the order page: that the location selector says New York rather than Las Vegas, and that the configuration you want is actually in stock. Stock moves, and the New York 10 TB slab on 14 November 2026 was a sold-out SKU, so if storage is the reason you are here, check it first.

👉 [Check New York stock and current slice prices](https://my.frantech.ca/aff.php?aff=7343)
