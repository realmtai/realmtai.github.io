---
layout: post
title: "So, you need TBs of storage at the beginning of 2027?"
date: 2026-12-11
description: "What it actually costs to add 1, 2, 4 or 8 TB of storage in Canada: direct-attach M.2 NVMe SSD versus three pre-built NAS routes, priced from Canada Computers stock on 11 December 2026."
img: storage_solutions/headline.jpg
tags: [storage, nas, ssd, hardware, canadacomputers]
---

## The question

Every machine eventually runs out of room. Photos, projects, VM images, backups, that one folder you promised yourself you would clean up "next month". In early 2027 the question is not whether to add storage, it is which route to add it by, and what each terabyte really costs.

There are three obvious answers: put an M.2 NVMe SSD inside the machine, buy a pre-built NAS with drives already installed, or buy a diskless NAS and add your own drives. This post prices all of them, in steps of 1 TB, 2 TB, 4 TB and 8 TB, using live stock and pricing from Canada Computers collected on 11 December 2026. All prices are Canadian dollars before tax (13% HST in Ontario), and stock changes fast, so treat every number as a snapshot, not a promise.

The DIY NAS route is out of scope here. It deserves its own post, and maybe its own argument about why nobody needs a rackmount unit for home backups.

## How the prices were collected

- A headless-browser scraper queried Canada Computers' own search endpoints sorted by lowest price. For the M.2 route, all 16 result pages of the "internal ssd" query plus capacity-targeted queries were scanned: 328 unique products reviewed.
- For the NAS routes, all 13 pages of the NAS category (153 products), 20 pages of "harddrive" (233 products) and 12 pages of "internal hard drive" (138 products) were scanned, plus the SSD pool re-filtered for 2.5'' SATA drives.
- Only complete, purchaseable products count: shipped online or picked up in store. Enclosures, adapters, cables, heatsink accessories, USB DAS units, licences and subscriptions were excluded. New drives were preferred; open-box units are listed as cheaper alternatives where they exist.
- The NAS SSD route uses 2.5'' SATA SSDs, not M.2 drives, because that is what goes into a drive-bay NAS.

One rule shaped the whole report: the cheapest item on the page only counts if you can actually buy it. Several drives that beat everything else on price were sold out in every channel at collection time, and they are called out below because they are worth re-checking when restocked.

## The whole comparison in one chart

![All storage options merged: M.2 NVMe SSD versus pre-built NAS configurations][merged]

Four routes, four tiers, one pair of axes. The right panel is the same data on a logarithmic scale so the 1 TB to 4 TB range stays readable next to the 8 TB point. The shape of the story is already visible: the M.2 line is cheapest at the small tiers and then explodes, while the NAS routes stay flat until capacity forces you into two drives.

## Part I: M.2 NVMe SSD, straight into the machine

The simplest upgrade: one M.2 2280 NVMe drive in a free slot. No enclosure, no network, no second device.

![Cheapest purchaseable new M.2 NVMe SSD per capacity tier][m2price]

| Added | Selected drive | Price | Price per TB | Availability |
|---|---|---:|---:|---|
| 1 TB | [KLEVV C910G 1TB PCIe Gen4 M.2 2280][klevv1] | $209.99 | $209.99 | online + in store |
| 2 TB | [Lexar NQ780 2TB PCIe Gen 4x4 NVMe][lexar2] | $399.99 | $200.00 | online + in store |
| 4 TB | [KLEVV C910G 4TB PCIe Gen4 M.2 2280][klevv4] | $769.99 | $192.50 | online + in store |
| 8 TB | [WD Black SN850X 8TB w/ heatsink PCIe Gen4][sn850x8] | $2,499.99 | $312.50 | in store only |

Notes from the trenches:

- **4 TB is the value sweet spot.** Cost per terabyte falls from $209.99 at 1 TB to $192.50 at 4 TB. Going from 2 TB to 4 TB adds 2 TB for $370.00, which is $185.00 per added TB.
- **8 TB is a niche tier.** The SN850X 8 TB is the only 8 TB drive in stock in any channel, it is in-store pickup only, and it sits $1,730.00 above the 4 TB pick. The Samsung PCIe Gen5 9100 PRO 8 TB is the only one you can order online, and it costs $1,200.00 more.
- **The cheapest drives on the page were ghosts.** TeamGroup T-FORCE Z44A7Q 1 TB at $84.99 and Team Group NV5000 1 TB at $109.99 were sold out everywhere, as were the TeamGroup MP44L 2 TB ($139.99) and NV5000 2 TB ($179.99). If you see them restocked, buy them.
- **Open-box saves real money** where your store has stock: the Lexar NQ780 2 TB drops to $359.99 and the SN850X 8 TB to $2,249.99, both in-store pickup only.
- Before buying, confirm the host has a free M.2 2280 M-key slot. A Gen4 drive runs in a Gen3 slot at Gen3 speed, and the SN850X 8 TB ships with a heatsink, so check clearance in laptops or tight desktop bays.

## Part II: pre-built NAS, storage over the network

The NAS route costs more up front because you buy two things: the appliance and the drives. But the result is shared storage that every machine on the network can use, and it is the only route here that can give you redundancy.

### The appliance

For the diskless configurations, the pick is the [TerraMaster F2-212 2-bay NAS (diskless)][f2212] at $229.99, the cheapest appliance that can actually be purchased. It is in-store pickup only. The cheapest one you can also order online is the QNAP TS-233 at $359.00, which would add $129.01 to every total below. The Synology DS223J ($309.99) and Asustor Drivestor 2 Lite ($255.00) sit in between.

### Configuration A: NAS with drives installed

Sometimes the bundled unit is simply the best deal on the shelf.

| Added | Product | Price | Availability |
|---|---|---:|---|
| 2 TB | [BUFFALO LinkStation 210 2TB, 1-bay][ls2102] | $274.99 | online |
| 4 TB | [BUFFALO LinkStation 210 4TB, 1-bay][ls2104] | $346.99 | online |
| 8 TB | [LinkStation 220 8TB, 2 x 4TB][ls2208] | $654.99 | online |

- There is **no bundled 1 TB model** at Canada Computers; the smallest is the 2 TB LinkStation 210.
- At 2 TB and 4 TB these bundles beat every diskless-plus-drive combination at the same tier. $346.99 for 4 TB works out to $86.75 per TB, which is hard to argue with.
- The 8 TB LinkStation 220 ships with two 4 TB drives in a 2-bay chassis, so it can run mirrored (RAID-1). The 1-bay LinkStation 210 and 710D units have no redundancy, and they ship with standard desktop drives, not NAS-grade ones.

### Configuration B: diskless NAS plus a separate hard drive

![Pre-built NAS totals: diskless NAS plus separate internal hard drive versus LinkStation units with drives installed][nashdd]

| Added | Drive | Drive price | Total with F2-212 | Price per TB |
|---|---|---:|---:|---:|
| 1 TB | [WD Blue 1TB Mobile HDD 2.5''][wd1hdd] | $229.99 | $459.98 | $459.98 |
| 2 TB | [Seagate BarraCuda 2TB 3.5'' 7200RPM][bc2hdd] | $209.99 | $439.98 | $219.99 |
| 4 TB | [Seagate BarraCuda 4TB][bc4hdd] | $224.99 | $454.98 | $113.75 |
| 8 TB | [Seagate BarraCuda 8TB][bc8hdd] | $349.99 | $579.98 | $72.50 |

- **The 1 TB tier is broken at retail.** The only purchaseable 1 TB internal HDD costs $20.00 more than a 2 TB BarraCuda, because every cheaper 1 TB drive (WD Black 1 TB at $89.99, Seagate Barracuda 1 TB at $124.99) was sold out in every channel. At 1 TB, 2 TB is the practical floor for this route.
- **Marginal cost is where the magic is.** From 2 TB to 4 TB the drive price rises only $15.00, and from 4 TB to 8 TB only $125.00. This is the route that pays off as capacity grows.
- Open-box BarraCudas shave $21.00 off the 2 TB tier and $35.00 off the 8 TB tier, in-store only. The WD Red Plus and Seagate IronWolf are the NAS-grade (CMR) alternatives if you plan to run the drives hard.

### Configuration C: diskless NAS plus a 2.5'' SATA SSD

![Pre-built NAS totals: diskless NAS plus separate 2.5'' SATA SSDs][nasssd]

| Added | Drive(s) | Drive price | Total with F2-212 |
|---|---|---:|---:|
| 1 TB | [Team Group T-Force VULCAN Z 1TB SATA][vulcan1] | $209.99 | $439.98 |
| 2 TB | [WD Blue SA510 2TB SATA][sa5102] | $469.99 | $699.98 |
| 4 TB | [WD Blue SA510 4TB SATA][sa5104] | $899.99 | $1,129.98 |
| 8 TB | 2 x WD Blue SA510 4TB | $1,799.98 | $2,029.97 |

- Canada Computers stocks **no single 8 TB 2.5'' SATA SSD**; the SA510 and 870 EVO lines top out at 4 TB. The 8 TB tier therefore fills both bays of the 2-bay NAS with two 4 TB drives.
- This is the dearest NAS route above 1 TB by a wide margin. A new Samsung 870 EVO 4 TB costs $2,354.99 on its own, more than the entire Configuration B 8 TB build.
- Choose it when silent, low-power or shock-tolerant operation matters more than price. Otherwise the HDD route gives you the same network storage for a third of the cost at 8 TB.

## So which one wins?

| Added storage | NAS, built-in drives | NAS + HDD | NAS + SATA SSD | M.2 SSD (direct) |
|---|---:|---:|---:|---:|
| 1 TB | n/a | $459.98 | $439.98 | **$209.99** |
| 2 TB | **$274.99** | $439.98 | $699.98 | $399.99 |
| 4 TB | **$346.99** | $454.98 | $1,129.98 | $769.99 |
| 8 TB | $654.99 | **$579.98** | $2,029.97 | $2,499.99 |

- **1 TB: M.2 direct, $209.99**, if the storage is for one machine. It is less than half the price of any network-attached option. If the storage is for the whole network, there is no bundled 1 TB NAS, and the NAS + SATA SSD total of $439.98 edges the HDD total of $459.98 only because the 1 TB HDD tier is broken.
- **2 TB and 4 TB: the bundled LinkStation wins.** $274.99 and $346.99 are cheaper than any diskless NAS plus drive at the same tier, and the per-TB numbers ($137.50 and $86.75) are the best on the board for network storage.
- **8 TB: NAS + HDD wins.** TerraMaster F2-212 plus a BarraCuda 8 TB totals $579.98, which is $75.01 below the bundled LinkStation 220 and $1,920.01 below the M.2 route. At $72.50 per TB it is the cheapest network storage per terabyte in this report.
- **One channel caveat on everything:** the bundled LinkStation units are online-order only, the F2-212 is in-store pickup only, and the cheapest online-orderable diskless NAS (QNAP TS-233, $359.00) adds $129.01 to every Configuration B or C total. Check both channels before you commit.

## Caveats, because snapshots rot

- Prices, stock and links are as of 11 December 2026 and can change at any time. Re-check before buying.
- Open-box stock is per store and limited; returns and warranty follow Canada Computers' open-box policy.
- Cheaper items sold out in every channel at collection time and are worth re-checking when restocked: TeamGroup T-FORCE Z44A7Q 1 TB ($84.99), Team Group NV5000 1 TB ($109.99) and 2 TB ($179.99), Seagate FireCuda 530 1 TB ($129.99), TeamGroup MP44L 2 TB ($139.99), WD Black 1 TB 2.5'' HDD ($89.99), Seagate Barracuda 1 TB 2.5'' HDD ($124.99), Seagate BarraCuda 2TB 2.5'' HDD ($169.99) and TeamGroup GX2 1 TB SATA SSD ($89.99).
- The 1-bay LinkStation units have no redundancy. Only the 2-bay LinkStation 220, and any 2-bay diskless build with two drives, can mirror.
- The 8 TB SATA SSD configuration occupies both bays with two 4 TB drives, leaving no room to grow without replacing drives.

The full report, with every alternative, open-box price and product link from the scrape, is compiled separately as a LaTeX PDF. If this post saved you a trip to the store, or saved you from overpaying at the 8 TB tier, it did its job.

[merged]: /assets/img/storage_solutions/solutions_merged.png
[m2price]: /assets/img/storage_solutions/m2_ssd_price.png
[nashdd]: /assets/img/storage_solutions/nas_hdd_price.png
[nasssd]: /assets/img/storage_solutions/nas_sata_ssd_price.png
[klevv1]: https://www.canadacomputers.com/en/desktop-laptop-internal-ssds/296491/klevv-c910g-1tb-pcie-gen4-m-2-2280-read-5000mb-s-write-4800-mb-s-ssd-k01tbm2sp0-10g.html
[lexar2]: https://www.canadacomputers.com/en/desktop-laptop-internal-ssds/271392/lexar-nq780-2tb-m-2-2280-pcie-gen-4x4-nvme-ssd-lnq780x002t-rnnng.html
[klevv4]: https://www.canadacomputers.com/en/desktop-laptop-internal-ssds/296493/klevv-c910g-4tb-pcie-gen4-m-2-2280-read-5000mb-s-write-4800-mb-s-ssd-k04tbm2sp0-10g.html
[sn850x8]: https://www.canadacomputers.com/en/desktop-laptop-internal-ssds/269434/wd-black-sn850x-8tb-w-heatsink-pcie-gen4-nvme-m-2-ssd-wds800t2xhe.html
[f2212]: https://www.canadacomputers.com/en/personal-home-nas/269300/terramaster-f2-212-2bay-nas-diskless-f2-212.html
[ls2102]: https://www.canadacomputers.com/en/personal-home-nas/243876/buffalo-linkstation-210-2tb-1-bay-personal-cloud-network-storage-ls210d0201.html
[ls2104]: https://www.canadacomputers.com/en/personal-home-nas/243877/buffalo-linkstation-210-4-tb-nas-personal-cloud-storage-and-media-server-ls210d0401-ls210d0401.html
[ls2208]: https://www.canadacomputers.com/en/personal-home-nas/149941/linkstation-220-nas-8tb-2x4tb-personal-cloud-storage-media-server-ls220d0802.html
[wd1hdd]: https://www.canadacomputers.com/en/laptop-internal-hard-drives/123016/wd-blue-1tb-mobile-hdd-5400-rpm-sata-6-gb-s-128mb-cache-7mm-2-5-in-wd10spzx.html
[bc2hdd]: https://www.canadacomputers.com/en/desktop-internal-hard-drives/132494/seagate-barracuda-2tb-sata-3-5-7200rpm-hdd-st2000dm008.html
[bc4hdd]: https://www.canadacomputers.com/en/desktop-internal-hard-drives/111239/seagate-barracuda-4tb-internal-desktop-hdd-st4000dm004.html
[bc8hdd]: https://www.canadacomputers.com/en/desktop-internal-hard-drives/130405/seagate-barracuda-8tb-3-5-sata-hdd-st8000dm004.html
[vulcan1]: https://www.canadacomputers.com/en/desktop-laptop-internal-ssds/272475/team-group-t-force-vulcan-z-2-5-1tb-sata-iii-internal-ssd-t253tz001t0c101.html
[sa5102]: https://www.canadacomputers.com/en/desktop-laptop-internal-ssds/244036/wd-blue-sa510-2tb-sataiii-ssd-wds200t3b0a.html
[sa5104]: https://www.canadacomputers.com/en/desktop-laptop-internal-ssds/244039/wd-blue-sa510-4tb-sataiii-ssd-wds400t3b0a.html