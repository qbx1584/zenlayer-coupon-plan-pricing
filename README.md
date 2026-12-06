# Zenlayer Coupon Code: Which Discounts Actually Apply, What the $8.72 Plan Really Costs, and Where to Enter the Code (Full Plan Table)

Zenlayer's most useful current discount is bound to your account at sign-up rather than typed into a promo box: registering through a referral link attaches 10% off every order to that account, and bare metal S-series machines are 40% off until December 31. The 20% codes on coupon aggregator sites may work at checkout, but Zenlayer hasn't confirmed any of them, and the Black Friday top-up promotion closed on December 3.

Below are the current prices for every Zenlayer plan with a published number, the difference between an account rate and a promo code, what the monthly figure leaves out, and which of the 59 locations you can deploy into without waiting on support.

> **Quick pick.** Most readers need the 1 vCPU / 1 GB box at **$8.72/mo**, or 2 vCPU / 4 GB at **$27/mo** if a database has to run next to the app. For a whole physical machine, the 4-core / 16 GB S-series at **$139.20/mo** is the entry point.
> 👉 [Open a Zenlayer account with the referral rate attached](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)

## Every Zenlayer plan with a published price

Two product lines show public pricing: Elastic Compute virtual machines and Bare Metal Cloud. Monthly figures assume the machine runs 24×7; billing runs per second, and prices on the offer pages refresh hourly.

**Elastic Compute (VM)**

| Plan | Specs | Standard | Current | Per hour | Order |
| --- | --- | --- | --- | --- | --- |
| 1 vCPU | 1 GB RAM · 20 GB NVMe | $15.50 | **$8.72 (-44%)** | $0.0121 | [ Deploy](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 2 vCPU | 4 GB RAM · 20 GB NVMe | $30 | **$27 (-10%)** | $0.0375 | [ Deploy](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 4 vCPU | 8 GB RAM · 20 GB NVMe | $56 | **$50.40 (-10%)** | $0.0700 | [ Deploy](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 8 vCPU | 16 GB RAM · 20 GB NVMe | $108 | **$97.20 (-10%)** | $0.1350 | [ Deploy](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 16 vCPU | 32 GB RAM · 20 GB NVMe | $212 | **$190.80 (-10%)** | $0.2650 | [ Deploy](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |

Every VM plan includes a 20 GB NVMe system disk and one dedicated IPv4. Public traffic is metered per GB on top of these figures.

**Bare Metal Cloud (whole physical machine)**

| Plan | Specs | Standard | Current | Per hour | Order |
| --- | --- | --- | --- | --- | --- |
| 4 cores | 16 GB RAM · 1×2 TB SATA | $232 | **$139.20 (-40%)** | ≈$0.1933 | [ Deploy](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 10 cores | 64 GB RAM · 2×960 GB SSD | $662 | **$595.80 (-10%)** | ≈$0.8260 | [ Deploy](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 16 cores | 64 GB RAM · 4×480 GB SSD | $682 | **$613.80 (-10%)** | ≈$0.8510 | [ Deploy](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 20 cores | 192 GB RAM · 2×960 GB SSD | $892 | **$802.80 (-10%)** | ≈$1.1135 | [ Deploy](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 32 cores | 768 GB RAM · 4×960 GB SSD | $1,132 | **$1,018.80 (-10%)** | ≈$1.4135 | [ Deploy](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |

Bare metal prices cover the machine and one dedicated IPv4. Bandwidth is billed separately and is not part of the monthly number. Windows Server, CentOS, Debian, Ubuntu, Rocky and AlmaLinux images are all available.

The S-series 40% runs until December 31 and covers 75 configurations across 28 cities. In the list above, only the 4-core machine carries that rate; the larger boxes sit at the 10% referral rate. Other S-series sizes in the cities the promo covers may qualify too, and the console shows the rate that applies to the city you select.

## Referral rate or promo code: which one gets applied

The 10% is not a coupon. Zenlayer attaches it to the account when you sign up through a referral link, and its offer page states the rule plainly: *"The discount is bound to your account at sign-up and applies to every order. If a platform promo beats it, you get that instead — the better deal always wins."*

That sentence explains the whole price table. Each plan displays whichever is lower, your referral rate or the region's own promotion, never both. It's why the 1 vCPU plan shows 44% off while the rest of the VM line sits at 10%, and why the 4-core bare metal shows 40% while its bigger siblings show 10%.

Third-party codes are a separate story. Coupon pages list around 13 Zenlayer offers, headlined by `HAD` for 20% off VPS across Singapore, Jakarta, Hong Kong and other locations, with usage counters like "754 users used this coupon." Those are aggregator listings. Zenlayer has not confirmed the code, and a "Verified" badge on a coupon site reflects that site's own check, not the vendor's. If `HAD` does apply to your cart, 20% off the 2 vCPU plan works out to $21.60 against the $27 shown here, so it's worth pasting in and looking at the total. Just don't assume it stacks with the account rate, because nothing published promises that it does.

Where to type it: on the console order page, the promo field sits in the Summary panel on the right. Click **Apply Promo Code**, paste the code, hit **Redeem**, then confirm the order total actually dropped. If the number doesn't move, the code doesn't cover that configuration, region or account.

Payment methods are credit card, PayPal and Alipay online, with wire transfer as an offline option.

One timing note, because it shows up in search results and it will waste your afternoon: the Black Friday promotion ran from November 2 to December 3 and included a $100 top-up credited as $150, plus $25 back on a first order through some channels. It closed on December 3. Don't plan a purchase around it.

👉 [See what your configuration costs with the referral rate applied](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)

## The table price is not the invoice

That $8.72 is compute, disk and IP only, calculated as if the instance never sleeps.

Take the 1 vCPU plan at $0.0121/h. A 30-day month is 720 hours, which gives $8.71, and that's where the monthly estimate comes from. Run the same instance eight hours a day on weekdays, about 176 hours, and compute drops to roughly $2.13. Public traffic is still metered per GB on top, and Zenlayer's Elastic Compute product page quotes data transfer from $0.002/GB in the US, with regional rates differing. The console shows the rate for your zone before you confirm.

Bare metal works the same way with a bigger gap. The $139.20 on the 4-core machine pays for hardware and one IPv4; bandwidth is a separate line item, so a bandwidth-heavy workload lands well above the sticker. The 32-core box at $1.4135/h runs $1,018.80 across 720 hours, and most readers don't need it.

There's a second caveat for anyone planning to "spin it up and see." Zenlayer's lifecycle documentation states that pay-as-you-go services are used first and billed after, and that refunds can't be requested for them. Per-second billing makes experiments cheap, not free.

## 23 cities deploy themselves, 34 need a request

Zenlayer lists 59 locations, but only 23 can be deployed straight from the plan list. Among them: Hong Kong, Singapore, Jakarta, Hanoi, Ho Chi Minh City, Kuala Lumpur, Manila, Mumbai, Frankfurt, Istanbul, Marseille, Riyadh, Bogotá, Buenos Aires, Dallas, Los Angeles, Miami, Mexico City, Santiago, São Paulo and Washington D.C.

The other 34 run on the VM platform and need to be enabled on your account first, with Tokyo, Seoul, Sydney, Paris and New York in that group. If your users are in Tokyo, plan for a support conversation before launch rather than a two-minute deploy. Bare metal stock also varies by city, so only the sizes actually present in a location appear for it.

👉 [Deploy in a self-serve city from the current plan list](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)

## Who this fits, and who should keep looking

Zenlayer makes sense if you need compute in places the big clouds treat as an afterthought: Jakarta, Hanoi, Manila, Riyadh, Istanbul, Bogotá, São Paulo. Per-second billing suits bursty workloads, and a full physical machine with no shared CPU is available in the same console as the VMs.

It's a poor fit for three kinds of buyer. If you want a managed application host with a one-click installer, this is raw infrastructure. If a money-back window matters to you, nothing on Zenlayer's plan or offer pages describes a trial or refund period, and pay-as-you-go usage is explicitly non-refundable, so ask support before committing to a long term. If you need a fixed price promise, read the customer agreement: Zenlayer may add or change fees for services you're already using with at least 30 days' notice. The referral rate is a discount on the current price, not a lock on it.

GPU servers, CDN, IP Transit, Private Connect and Cloud Connect all exist as product lines and get promoted, but no configurations or prices are published next to the compute plans. You'll price those inside the console.

## FAQ

**Is the $8.72 plan real, or a teaser?**
It's the 1 vCPU / 1 GB plan at the regional promo rate: 20 GB NVMe, one IPv4, traffic billed separately, monthly figure based on 24×7 runtime.

**Can I stack `HAD` with the 10% referral rate?**
No source promises stacking. Zenlayer's stated rule is that you get the better of the two, so the code either beats the account rate at checkout or does nothing.

**Do existing customers get any discount?**
Longer commitments on eligible compute services can carry a lower rate, and the console shows pricing for your specific configuration.

**Is there a free trial?**
Nothing on the offer pages or documentation describes one. The closest equivalent is per-second billing: create an instance, destroy it an hour later, pay for the seconds.

**Can I resize after ordering?**
Yes. Upgrades take effect immediately, downgrades at the next billing cycle, and moving from a monthly term to a longer one credits the unused days against the new term.

**Can I pay with Alipay?**
Yes, alongside credit card and PayPal. Wire transfer is available offline.

## Before you pay

Match the machine to the job. A single small service, a VPN endpoint or a scheduled worker runs fine on the $8.72 box. Anything with a database and a couple of containers belongs on 2 vCPU / 4 GB at $27, and a JVM or a busy container stack justifies 4 vCPU / 8 GB at $50.40. Bare metal is worth it only if you need the whole machine: the 4-core at $139.20 during the S-series window is the value pick, and the 10-core at $595.80 only makes sense if 64 GB of RAM and SSD storage are the actual requirement.

Then confirm two things on the order page before clicking buy: that the total in the Summary panel reflects a discount, and how traffic or bandwidth is metered in your chosen region. Prices refresh hourly, so the console number is the one that counts.

👉 [Start with the 1 vCPU plan at $8.72/mo](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)
