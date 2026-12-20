# ByteVirt coupon code: which codes still validate at checkout, what every plan costs, and where the discount box hides

ByteVirt's entry price points are easy to state: the Tokyo standard plan starts at **$16.88/year**, the Los Angeles CN2 GIA entry box is **$66/year** (about $5.50/month), and the Frankfurt NAT plan is **$4/year**. The coupon codes floating around for 2026 are a different matter. Every one of them comes from community price lists, not from a standing coupon page on ByteVirt's own site, so the only test that means anything is the **Validate Code** button in the cart. Below: the four codes worth typing, the full plan sheet by location, and the limits that decide whether a $4 box or a $66 box is the right purchase.

## The short version

- **Tightest budget, just need a box somewhere**: Tokyo VPS-JP-KVM at **$16.88/year**, or Hong Kong Lite at **$12/year** if you accept that its IPv4 is registered in the US.
- **China-optimized routing on a budget**: Japan Premium (IIJ) from **$16.88/6 months**, or LA CN2 GIA at **$66/year**.
- **European landing point**: Frankfurt NAT at **$4/year**, with 20 forwarded ports and no China optimization.
- **Which code**: `WELCOME25` for a first order, `BV2026` if you're paying annually and plan to renew, `4XCFWA2AC3` as the widely-cited 20% alternative, `9YNBMBB805` for 10% site-wide.

👉 [Check current ByteVirt plan pricing and test a code in the cart](https://bytevirt.com/aff.php?aff=2324)

## ByteVirt coupon codes in circulation, and why none of them is a sure thing

Four codes appear across the price lists that get copied between GitHub repos and coupon aggregators. One more is specific to Hong Kong Lite.

| Code | Discount | Applies to | One-time or recurring |
| --- | --- | --- | --- |
| `WELCOME25` | 25% off | Monthly and annual plans, first order only | One-time |
| `BV2026` | 20% off | Annual billing, site-wide | Recurring (renewals at the same rate, per one list) |
| `9YNBMBB805` | 10% off | Site-wide, special offers excluded | Described as a recurring anniversary code |
| `4XCFWA2AC3` | 20% off | New orders, most VPS plans | New purchases |
| `KGEX7GEM3M` | 20% off | VPS-HK-KVM-Lite only | New orders |

What those lists do not tell you: ByteVirt doesn't run a permanent rotating coupon program. Promotions land around Black Friday, Chinese New Year, and company anniversaries, and they're announced through the official Telegram channel. Coupon aggregator sites are the least accurate link in that chain, and the GitHub repos that rank for this query are affiliate material that copies from each other, which is why `WELCOME25` and `BV2026` show up in a dozen places with identical wording and zero official confirmation.

`4XCFWA2AC3` is the exception worth trying first if you're not a new customer. It's the code cited most often across independent forum posts, and it's described as applying to new purchases, with the standard caveat that promotional availability shifts with stock and timing.

`KGEX7GEM3M` shows up in exactly one community write-up as a Hong Kong Lite launch code. Treat it as a maybe.

### Does a recurring code actually save money?

Yes, on anything you keep for more than a year. Take the LA CN2 GIA 512 MB plan at $66/year:

- With `BV2026` at 20% recurring: **$52.80/year, every year**. Two years: $105.60.
- With `WELCOME25` at 25% one-time: **$49.50 for year one**, then $66 if nothing else validates. Two years: $115.50.

The one-time code wins by $3.30 in year one and loses by $9.90 over two years. If you're buying a $16.88 Tokyo box for a side project, none of this matters much. If you're buying a $220/month plan, validate both before paying.

## How to apply a code, and the three places people get stuck

1. Go to the Store and pick the location and plan.
2. Hit **Order Now** and choose the billing cycle.
3. In the cart or order summary, find the **Promotional Code** field.
4. Enter the code and click **Validate Code**. The discount shows in the total before you pay.

The stuck points:

- **The field isn't there yet.** On some plans the Promotional Code box only renders after the item is in the cart and you're on the order summary page, not on the product page.
- **The code is cycle-specific.** Several of these are annual-only. If a code fails on monthly billing, switch to quarterly or annual and validate again before concluding it's dead.
- **Specials and codes don't mix.** NAT plans and anniversary blind-box offers usually reject codes outright, and two codes almost never stack. Test them one at a time and keep whichever produces the lower total.

👉 [Open the ByteVirt store and validate a code against your cart](https://bytevirt.com/aff.php?aff=2324)

## Every ByteVirt plan and price, by location

A note before the tables: these figures come from ByteVirt's store pages as reproduced in two community price lists. Where the two lists disagree I've marked the cell **check cart** rather than pick a number. Every plan includes KVM virtualization on AMD EPYC (Fair Share, meaning shared cores), one dedicated IPv4, an IPv6 /64 block, three snapshots, and one backup. Payment is Alipay, UnionPay, USDT, or PayPal, and provisioning usually takes 12 to 24 hours after payment.

### Los Angeles, CN2 GIA (VPS-LA-CN2-GIA)

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-CN2-GIA-LA | 1 / 512 MB | 15 GB SSD | 500 GB @ 100 Mbps | $66.00 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-CN2-GIA-LA | 1 / 1 GB | 20 GB SSD | 1 TB @ 300 Mbps | $12.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-CN2-GIA-LA | 2 / 2 GB | 40 GB SSD | 2 TB @ 500 Mbps | check cart | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-3072-KVM-CN2-GIA-LA | 3 / 3 GB | 60 GB SSD | 3 TB @ 500 Mbps | check cart | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-CN2-GIA-LA | 4 / 4 GB | 100 GB SSD | 4 TB @ 500 Mbps | $44.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4C8G-CN2-GIA-LA | 4 / 8 GB | 100 GB SSD | 1 TB @ 500 Mbps | $25.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8C16G-CN2-GIA-LA | 8 / 16 GB | 100 GB SSD | 10 TB @ 500 Mbps | $220.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |

The 2C/2G plan is quoted at $16.50 in one list and $24 in the other, and the 3C/3G at $33.00 versus $36.30. Two community lists, two numbers, no way to settle it here. Test IP for the line is 154.17.30.96.

### Los Angeles, Elite

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-Elite-LA | 1 / 512 MB | 15 GB SSD | 500 GB @ 500 Mbps | $20.00 / 6 months | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-Elite-LA | 1 / 1 GB | 20 GB SSD | 1 TB @ 500 Mbps | $5.50 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Elite-LA | 2 / 2 GB | 40 GB SSD | 2 TB @ 800 Mbps | $13.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-3072-KVM-Elite-LA | 3 / 3 GB | 60 GB SSD | 3 TB @ 800 Mbps | $21.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-Elite-LA | 4 / 4 GB | 60 GB SSD | 4 TB @ 800 Mbps | check cart | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8C8G-KVM-Elite-LA | 8 / 8 GB | 120 GB SSD | 8 TB @ 1 Gbps | check cart | [Order](https://bytevirt.com/aff.php?aff=2324) |

### Los Angeles, Premium (4837)

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-Premium-LA | 1 / 512 MB | 15 GB SSD* | 1 TB @ 500 Mbps* | $16.88 / 6 months | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-Premium-LA | 1 / 1 GB | 20 GB SSD | 2 TB @ 500 Mbps | $4.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Premium-LA | 2 / 2 GB | 20 GB SSD | 4 TB @ 800 Mbps | $8.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-40G-KVM-Premium-LA | 2 / 2 GB | 40 GB SSD | 4 TB @ 800 Mbps | check cart | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-3072-KVM-Premium-LA | 3 / 3 GB | 30 GB SSD | 6 TB @ 800 Mbps | check cart | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-Premium-LA | 4 / 4 GB | 40 GB SSD | 8 TB @ 800 Mbps | check cart | [Order](https://bytevirt.com/aff.php?aff=2324) |

*The two lists agree on the $16.88/6 months price for the 512 MB plan but not on its disk or transfer (15 GB / 1 TB in one, 4 GB / 750 GB in the other).

### US standard (VPS-US-KVM, Los Angeles and Salt Lake City)

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-US | 1 / 512 MB | 5 GB SSD | 1.5 TB @ 500 Mbps | $6.00 / 6 months | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-US | 1 / 1 GB | 10 GB SSD | 2.5 TB @ 500 Mbps | $6.00 / quarter | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-US | 2 / 2 GB | 20 GB SSD | 5 TB @ 500 Mbps | $2.50 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-US | 2 / 4 GB | 40 GB SSD | 15 TB @ 800 Mbps | $4.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-KVM-US | 4 / 8 GB | 80 GB SSD | 15 TB @ 800 Mbps | $8.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |

### Salt Lake City, Performance (Ryzen 7950X3D + NVMe)

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-1024-PERF-US | 1 / 1 GB | 20 GB NVMe | 2.5 TB @ 500 Mbps | $24.00 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-PERF-US | 2 / 2 GB | 30 GB NVMe | 5 TB @ 1 Gbps | $4.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-PERF-US | 2 / 4 GB | 50 GB NVMe | 15 TB @ 1 Gbps | $6.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |

### Tokyo standard (VPS-JP-KVM)

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-JP | 1 / 512 MB | 8 GB NVMe | 500 GB @ 500 Mbps | $16.88 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-JP | 1 / 1 GB | 10 GB NVMe | 750 GB @ 500 Mbps | $22.00 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-JP | 2 / 2 GB | 15 GB NVMe | 1 TB @ 500 Mbps | $8.00 / quarter | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2560-KVM-JP | 2 / 2.5 GB | 20 GB NVMe | 1.5 TB @ 500 Mbps | $3.50 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-JP | 2 / 4 GB | 40 GB NVMe | 2 TB @ 500 Mbps | $6.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-KVM-JP | 4 / 8 GB | 60 GB NVMe | 2.5 TB @ 800 Mbps | $12.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-16384-KVM-JP | 8 / 16 GB | 100 GB NVMe | 10 TB @ 800 Mbps | check cart | [Order](https://bytevirt.com/aff.php?aff=2324) |

The 2.5 GB plan is listed as 3 GB in one price sheet, and the 8C/16G plan as $40/month in one and $50/month in the other.

### Tokyo Lite (VPS-JP-KVM-Lite)

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-Lite-JP | 1 / 512 MB | 5 GB SSD | 1.5 TB @ 500 Mbps | $15.00 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-Lite-JP | 1 / 1 GB | 10 GB SSD | 2.5 TB @ 500 Mbps | $6.00 / quarter | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Lite-JP | 2 / 2 GB | 20 GB SSD | 5 TB @ 500 Mbps | $3.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-Lite-JP | 2 / 4 GB | 40 GB SSD | 15 TB @ 800 Mbps | $19.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |

### Tokyo, Premium (IIJ / NTT)

This is the one line where both price lists agree on every row, which makes it the safest purchase to recommend.

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-Premium-JP | 1 / 512 MB | 15 GB NVMe | 500 GB @ 500 Mbps | $16.88 / 6 months | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-Premium-JP | 1 / 1 GB | 30 GB NVMe | 1 TB @ 800 Mbps | $15.00 / quarter | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Premium-JP | 2 / 2 GB | 50 GB NVMe | 1.5 TB @ 1 Gbps | $25.00 / quarter | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-Premium-JP | 2 / 4 GB | 50 GB NVMe | 2 TB @ 1 Gbps | $31.00 / quarter | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-KVM-Premium-JP | 4 / 8 GB | 50 GB NVMe | 5 TB @ 1 Gbps | $25.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-16384-KVM-Premium-JP | 8 / 16 GB | 100 GB NVMe | 10 TB @ 1 Gbps | $50.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |

### Tokyo, CN2 GIA (JP-China Optimized CN2 GIA)

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-CN2-GIA-JP | 1 / 512 MB | 20 GB SSD | 250 GB @ 50 Mbps | $16.88 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-CN2-GIA-JP | 1 / 1 GB | 40 GB SSD | 500 GB @ 100 Mbps | $22.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1C2G-KVM-CN2-GIA-JP | 1 / 2 GB | 40 GB SSD | 500 GB @ 100 Mbps | $23.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-CN2-GIA-JP | 2 / 2 GB | 60 GB SSD | 1 TB @ 100 Mbps | $45.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4C8G-CN2-GIA-JP | 4 / 8 GB | 80 GB SSD | 1 TB @ 100 Mbps | $55.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4C4G-CN2-GIA-JP | 4 / 4 GB | 100 GB SSD | 2 TB @ 100 Mbps | $110.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |

Port speeds here max out at 50 to 100 Mbps and the transfer allowances are small. This is a latency product, not a throughput product.

### Japan ISP (native home-broadband IP)

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| JP-ISP 512 | 1 / 512 MB | 15 GB | 500 GB @ 300 Mbps | $25.00 / quarter | [Order](https://bytevirt.com/aff.php?aff=2324) |
| JP-ISP 1024 | 1 / 1 GB | 20 GB | 1 TB @ 300 Mbps | $10.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| JP-ISP 2048 | 2 / 2 GB | 40 GB | 2 TB @ 300 Mbps | $18.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |

### Singapore standard (VPS-SG-KVM)

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-SG | 1 / 512 MB | 8 GB NVMe | 500 GB @ 500 Mbps | $16.88 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-SG | 1 / 1 GB | 10 GB NVMe | 750 GB @ 500 Mbps | $22.00 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-SG | 2 / 2 GB | 20 GB SSD | 1 TB @ 500 Mbps | $8.00 / quarter | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2560-KVM-SG | 2 / 2.5 GB | 20 GB NVMe | 1.5 TB @ 500 Mbps | $3.50 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-SG | 2 / 4 GB | 40 GB NVMe | 2 TB @ 500 Mbps | $5.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2C4G-80G-KVM-SG | 2 / 4 GB | 80 GB NVMe | 2 TB @ 500 Mbps | $9.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-KVM-SG | 4 / 8 GB | 60 GB NVMe | 2.5 TB @ 800 Mbps | $12.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-16384-KVM-SG | 8 / 16 GB | 120 GB NVMe | 5 TB @ 1 Gbps | $30.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |

The 80 GB SG plan is listed with a 500 Mbps port in one sheet and 1 Gbps in the other, and the 2.5 GB plan as 3 GB in one of them.

### Singapore, China Optimized

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| SG-Opt 512 | 1 / 512 MB | 15 GB NVMe | 500 GB @ 500 Mbps | $15.00 / quarter | [Order](https://bytevirt.com/aff.php?aff=2324) |
| SG-Opt 1024 | 1 / 1 GB | 30 GB NVMe | 1 TB @ 800 Mbps | $10.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| SG-Opt 2048 | 2 / 2 GB | 50 GB NVMe | 1.5 TB @ 1 Gbps | $15.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| SG-Opt 4096 | 2 / 4 GB | 50 GB NVMe | 2 TB @ 1 Gbps | $20.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| SG-Opt 8192 | 4 / 8 GB | 50 GB NVMe | 5 TB @ 1 Gbps | $50.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| SG-Opt 16384 | 8 / 16 GB | 100 GB NVMe | 10 TB @ 1 Gbps | $100.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |

### Hong Kong Lite (VPS-HK-KVM-Lite)

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-Lite-HK | 1 / 512 MB | 5 GB | 1.5 TB @ 500 Mbps | $12.00 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-Lite-HK | 1 / 1 GB | 10 GB | 2.5 TB @ 500 Mbps | $6.00 / quarter | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Lite-HK | 2 / 2 GB | 20 GB SSD | 5 TB @ 500 Mbps | $2.50 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-Lite-HK | 2 / 4 GB | 40 GB | 15 TB @ 800 Mbps | $10.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-KVM-Lite-HK | 4 / 8 GB | 60 GB | 20 TB @ 1 Gbps | $20.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| HK-Lite 100T | 4 / 8 GB | 60 GB | 100 TB @ 1 Gbps | $58.88 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| HK-Lite 330T | 4 / 8 GB | 60 GB | 330 TB @ 1 Gbps | $99.99 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |

### Hong Kong standard and Hong Kong ISP

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-1024-KVM-HK | 1 / 1 GB | 10 GB NVMe RAID1 | 750 GB @ 500 Mbps | $22.00 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-HK | 2 / 2 GB | 20 GB SSD | 1.5 TB @ 500 Mbps | $3.50 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| HK-ISP 512 | 1 / 512 MB | 15 GB | 500 GB @ 500 Mbps | $5.50 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| HK-ISP 1024 | 1 / 1 GB | 20 GB | 1 TB @ 500 Mbps | $8.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| HK-ISP 2048 | 2 / 2 GB | 40 GB | 2 TB @ 500 Mbps | $15.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |

### Taiwan Lite (VPS-TW-KVM-Lite, Taipei)

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| TW-512 | 1 / 512 MB | 10 GB NVMe | 1 TB @ 500 Mbps | $11.00 / 6 months | [Order](https://bytevirt.com/aff.php?aff=2324) |
| TW-1024 | 1 / 1 GB | 10 GB NVMe | 2 TB @ 800 Mbps | $9.00 / quarter | [Order](https://bytevirt.com/aff.php?aff=2324) |
| TW-1024-10T | 1 / 1 GB | 10 GB NVMe | 10 TB @ 800 Mbps | $15.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| TW-2048 | 2 / 2 GB | 20 GB NVMe | 20 TB @ 1 Gbps | $25.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| TW-2048-80G | 2 / 4 GB | 80 GB NVMe | 20 TB @ 1 Gbps | $33.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| TW-6C-40T | 6 / 4 GB | 40 GB NVMe | 40 TB @ 2 Gbps | $50.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |
| TW-6C-100T | 6 / 4 GB | 40 GB NVMe | 100 TB @ 2 Gbps | $118.00 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |

### Istanbul, Turkey

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| TR-512 | 1 / 512 MB | 6 GB SSD | 750 GB @ 500 Mbps | $14.00 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |
| TR-1024 | 1 / 1 GB | 12 GB SSD | 1.5 TB @ 500 Mbps | $20.00 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |
| TR-2048 | 2 / 2 GB | 24 GB SSD | 3 TB @ 600 Mbps | $2.50 / month | [Order](https://bytevirt.com/aff.php?aff=2324) |

### Frankfurt, Germany, NAT (NAT-DE-KVM)

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| NAT-512-KVM-DE | 1 / 512 MB | 2 GB SSD | 1 TB @ 500 Mbps | $4.00 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |
| NAT-768-KVM-DE | 1 / 768 MB | 3 GB SSD | 1.5 TB @ 500 Mbps | $7.00 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |
| NAT-1024-KVM-DE | 1 / 1 GB | 4 GB SSD | 2 TB @ 500 Mbps | check cart | [Order](https://bytevirt.com/aff.php?aff=2324) |
| NAT-2048-KVM-DE | 2 / 2 GB | 8 GB SSD | 5 TB @ 500 Mbps | check cart | [Order](https://bytevirt.com/aff.php?aff=2324) |
| NAT-4096-KVM-DE | 4 / 4 GB | 16 GB SSD | 12 TB @ 500 Mbps | check cart | [Order](https://bytevirt.com/aff.php?aff=2324) |

### Special offers

| Plan | vCPU / RAM | Storage | Transfer @ port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| NAT special (limited stock) | 1 / 214 MB | 4 GB SSD | 428 GB @ 500 Mbps | $2.14 / year | [Order](https://bytevirt.com/aff.php?aff=2324) |

The $2.14 box is the cheapest thing ByteVirt sells, and it's a loss-leader with limited stock. One list calls the $4 German NAT plan the company's lowest price, which the $2.14 special contradicts, so treat both as current-while-stock-lasts.

## The three China-optimized tiers, and which one you're actually buying

ByteVirt's China-facing plans are not one product with one route. From cheapest to best:

- **4837 (LA Premium)**: China Unicom's standard backbone route, the entry-level optimization. 1 GB at $4/month, 2 GB at $8/month.
- **9929 / IIJ**: the mid tier. On the US side this is the Elite series; on the Japan side it's Premium with IIJ transit and NTT in DC3. Both sit above 4837 for stability during peak hours, and neither carries CN2 GIA pricing.
- **CN2 GIA**: China Telecom's premium transit. LA entry at $66/year, Tokyo entry at $16.88/month with a 50 Mbps port.

One thing I can't resolve for you: the LA Elite series is described as the 9929 route in one price list and as AS4837 return routing in another. Same product, two different backbone claims, both from community write-ups. Check the network label on the Elite store page before you order, because $5.50/month is a fine price for 9929 and a mediocre one for 4837.

Latency figures, which are community measurements rather than anything ByteVirt publishes: LA CN2 GIA runs about 150 to 160 ms to major Chinese cities, closer to 130 ms from coastal cities. For Tokyo DC3, one write-up reports roughly 38 ms from Shanghai on a China Unicom 9929 home connection. Test IPs if you want your own numbers: 154.17.30.96 (LA CN2 GIA), 154.12.190.32 (Tokyo CN2 GIA), and Looking Glass nodes for the rest (us2.lg.bytevirt.net, jp1.lg.bytevirt.net, sg1.lg.bytevirt.net, jp6.lg.bytevirt.net).

## The limits that aren't on the pricing table

**Overage is throttling, not suspension, on the plans ByteVirt documents.** Product pages for the LA Signature, Tokyo Premium, and Hong Kong Lite plans all carry the same line: port speed is limited to 1 Mbps after the monthly transfer is used up. One community write-up claims the Tokyo CN2 GIA line suspends service instead. Since the CN2 GIA plans are the ones with 50 to 100 Mbps ports and 250 GB allowances, this matters. Read the specific plan page.

**Frankfurt NAT is a shared IPv4 with 20 forwarded ports.** You get a /80 IPv6 block as well, no China optimization, and $4/year pricing. Twenty forwarded ports is enough for a tunnel endpoint or a small service; it is not enough for anything that opens connections on demand.

**Hong Kong Lite's IPv4 is registered in the United States.** The IPv6 block is the Hong Kong-native one. If a service you're targeting cares about IP geolocation, check whether it reads IPv4 or IPv6 before buying the $12/year plan. For an actual Hong Kong IP, HK-ISP starts at $5.50/month.

**ISP plans are the least flexible purchase.** The Hong Kong, Japan, and US home-broadband lines are sold for native IP behavior (streaming unlocks, scraping, account registration), and at least one write-up states the ISP series generally doesn't take refunds. IP quality on these varies by block, so a replacement IP isn't guaranteed to behave like the first one.

**Specials and anniversary boxes don't take codes and don't refund.** The $2.14 NAT special and the anniversary blind-box plans (historically around $21.40/year with randomized memory and transfer tiers) are final sale. The trade-off is real: a $2.14 box beats a $16.88 box with 25% off, if you can live with 214 MB of RAM and no recourse.

**Refunds have conditions, and they're narrower than "money back".** ByteVirt's own help center lists the requirements: the request must come within 7 days of account registration, it must be a new customer's first service, and requests more than 24 hours after registration carry a $1 processing fee. No refund on Bitcoin payments, renewals, upgraded services, orders that aren't a first service, or services where traffic has already hit 5% of the allowance or 20 GB. If a product page says the product is non-refundable, the product page wins.

👉 [Compare the Japan and Hong Kong plans before you commit](https://bytevirt.com/aff.php?aff=2324)

## Which plan fits which reader

**You just need a cheap box that stays up.** Tokyo VPS-JP-KVM at $16.88/year, or Japan Lite at $15/year if 5 GB of disk is enough. Hong Kong Lite at $12/year is cheaper again, with the IPv4 caveat above.

**You're on China Mobile.** Try the Singapore standard plan first, from $16.88/year. CMI transit routes through Singapore, so the standard SG box often performs close to an optimized plan for Mobile users. Buying SG-China Optimized at $15/month before testing that is spending money you may not need to.

**You're on Telecom or Unicom and want US west stability.** LA CN2 GIA 512 MB at $66/year is the cheapest real CN2 GIA entry in the lineup, and $5.50/month effective for GIA routing is hard to beat.

**You're on Unicom and want Japan.** Tokyo Premium (IIJ) at $16.88/6 months. Every price row on this line matches across sources, and IIJ plus NTT in DC3 is a known-good path for Unicom.

**You need a native IP for streaming or registration.** HK-ISP from $5.50/month or JP-ISP from $10/month, bought with the no-refund rule in mind. Test the IP against your target service during the first hours, not the first week.

**You care about CPU and disk speed.** Salt Lake City Performance: Ryzen 7950X3D and NVMe, $24/year for 1 GB with 2.5 TB of transfer. The 2 GB plan at $4/month with 5 TB is the value pick in that series.

**Who shouldn't buy here.** If you need guaranteed premium routing during peak hours with an SLA attached, ByteVirt isn't positioned for that. Its datacenter footprint overlaps with DMIT, a higher-priced provider on the same infrastructure, and ByteVirt's model is selling more capacity at thinner margins. That's why a CN2 GIA plan can start at $66/year. If route quality is the single priority, budget for the provider that prices it accordingly.

## FAQ

**Can I stack two codes?** Practically no. Community write-ups are consistent that codes don't combine, and the checkout will tell you in a few seconds. Enter one, validate, note the total, remove it, try the next.

**Does the discount carry into renewals?** Only if the code is recurring. `BV2026` is described as an annual 20% code with renewal at the same rate; `WELCOME25` and `4XCFWA2AC3` are new-order codes that don't touch the renewal invoice. If you're keeping the box for two years or more, recurring beats a bigger one-time discount.

**The Promotional Code field isn't appearing. What now?** Add the plan to the cart and go to the order summary. The field renders there, not always on the product page. If it's still missing on a special offer or NAT plan, that plan probably doesn't accept codes.

**Why does my code fail on a monthly plan?** Several of these are annual-only. Switch the billing cycle to quarterly or annual, validate again, then decide whether the annual commitment is worth the discount.

**Is annual always the better deal?** Compare within a product line, not across lines. The US standard 1 GB plan at $6/quarter works out to $24/year, while the Tokyo standard 1 GB is $22/year with NVMe. Annual billing is where the 20% codes land, which usually settles it.

## Before you pay

Two things to confirm in the cart, every time. First, that the code actually changed the total after you clicked Validate Code, because an expired code fails silently and you find out on the invoice. Second, whether the discount is recurring or first-order only, since that determines what you pay in year two, not year one.

Then pick the smallest plan that covers your workload. For most readers arriving on a coupon search, that's the $16.88 Tokyo box or the $12 Hong Kong Lite box, with a code applied if one validates. The $66 LA CN2 GIA plan is for people who specifically need CN2 GIA return routing, and the $4 Frankfurt NAT plan is for people who need a European IP and can live with 20 ports.

👉 [Start in the ByteVirt store and validate your code at checkout](https://bytevirt.com/aff.php?aff=2324)
