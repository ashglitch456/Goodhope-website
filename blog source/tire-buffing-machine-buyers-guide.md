# Tire Buffing Machines: A Buyer's Guide for Truck Tire Retread Shops

- Slug: `tire-buffing-machine-buyers-guide`
- Published: 2026-12-23
- Pillar: A (product and equipment education)
- Branched off: `main` (no open blog PRs)
- Hero: Adobe Stock #437353491 ("worker is working on a lathe machine in a factory"), free tier, licensed through Adobe for creativity. It shows a metal lathe, not a tire buffer; the opening paragraph makes the lathe comparison. Canva `generate-image` was tried first and failed with the `jobId` output-schema error.

## Duplicate check
Checked `blog/`, open PRs (none) and the older PRs that never reached `main`. `buffing-rasping-casing-prep-bond-quality` covers the process and `rasp-blade-selection-guide` covers blades; neither is about choosing the machine. Stranded PR #79 (buffing profile and crown radius) overlaps on the TIA profile targets only.

## Claim → source (web search 2026-12-23; page fetches blocked by the network policy, so these rest on search excerpts)
| Claim | Source |
|---|---|
| Three objectives of buffing; undertread 2/32 to 5/32 in; even within 1/32 in; crown texture not above #4; 20 psi ±5 | [TIA RP-01-01, Tire Profiling for Retreading (updated 11/2019)](https://www.tireindustry.org/pub/?id=C62B5B48-1866-DAAC-99FB-F932FD7587CB) |
| Consult tire maker and retread supplier on texture, undertread and crown radius | [USTMA, Care and Service of Commercial Truck and Bus Tires](https://www.ustires.org/system/files/files/2024-05/Truck%20Bus%20Care%20and%20Service%20FINAL%20CLEAR%20COPY.pdf) |
| Wide-base buff radius 67 in ±2 | [TRIB, Successfully Retreading Wide Base Tires](https://www.retread.org/copy-of-mold-cure-vs-pre-cure) |
| Radius range 350 to 1,250 mm | [Matteuzzi RAS 28-RC](https://www.matteuzzi-srl.com/machines_and_complete_tyre_retreading_plants/buffing_machines/ras_28_69.html) |
| Radius range 250 to 2,500 mm; 9 bar air | [Taray retreading equipment](https://www.taray.com/retreading-equipment) |
| About 16 kW total power on a basic truck buffer | [Truck buffer listing](https://melionindustry.en.made-in-china.com/product/oBamAMUDTJrY/China-Tire-Buffing-Machine-for-Truck-Retreading-Recap.html) |
| 56 kW total, 30 kW rasp motor, 18 to 28 casings an hour, 8 bar; multiple radii; belt sensing | [Matteuzzi RAS 90 DC4 Ultra](https://www.matteuzzi-srl.com/machines_and_complete_tyre_retreading_plants/buffing_machines/ras_90_dc4_ultra_63.html) |
| Our machine's specs | `buffing-machine.html` on this site |
| 67 in is about 1,700 mm | Arithmetic: 67 × 25.4 = 1,702 |

Unsourced shop reasoning, stated in general terms: manual versus programmable trade-offs, the curing chamber usually being the bottleneck, and the pre-purchase checklist.

## Reviewer notes
- **Wide-base fit.** Our product page lists a 14 to 35 inch buffing radius, and TRIB's wide-base figure is 67 inches. The post tells wide-base buyers to talk to us first. Please confirm what the 14 to 35 inch figure measures and whether the machine can do wide-base casings.
- The TIA text came through garbled in places in the search excerpts. Please check the four table values against the PDF.
- No manufacturer is named in the post, and no prices are given.

## Article text
A tire buffing machine works a lot like a lathe. The casing is mounted on a hub, inflated and turned, and a powered rasp takes the worn tread off to a set shape. The difference is that a lathe cuts solid metal. A buffer cuts rubber sitting a few millimetres above steel belts, and if it goes too deep the casing may be finished.

We've covered [why buffing decides bond quality](buffing-rasping-casing-prep-bond-quality.html) in a separate guide. This one is about the machine: what it has to be able to do, how the published specs vary, and what to check before you buy.

## Start with the targets, not the brochure

The Tire Industry Association (TIA) publishes a recommended practice on tire profiling for retreading, RP-01-01. It gives buffing three jobs: size the casing to the new tread or the mold, shape the crown to the correct radius, and prepare the surface so rubber will bond to it. It also puts numbers on the result, and those numbers are the best spec sheet you can take to a supplier.

| What the machine must hold | TIA RP-01-01 target |
|---|---|
| Rubber left over the top belt (undertread) | 2/32 to 5/32 inch (about 1.5 to 4 mm) |
| Evenness of undertread across the belts | Within 1/32 inch (about 1 mm) |
| Crown buff texture | No coarser than #4 on the reference scale |
| Inflation of the mounted casing | 20 psi, plus or minus 5 psi |

The second row is the demanding one. Leaving the right average thickness isn't enough. The rubber has to be even from one belt edge to the other, which means the buffed radius has to follow the belts of that particular casing. The U.S. Tire Manufacturers Association's care and service manual adds that the tire maker and your retread supplier should be consulted on texture, undertread and crown radius. Where their figures differ from a general guideline, use theirs.

## Radius range: check it against your tires

A buffer shapes the crown along an arc, and each machine has a smallest and largest arc it can cut. Published ranges differ widely. One truck buffer on the market lists 350 to 1,250 mm. Another lists 250 to 2,500 mm.

This matters most if you run wide-base singles. The Tire Retread & Repair Information Bureau (TRIB) gives a buff radius of about 67 inches, plus or minus 2, for wide-base tires. That is roughly 1,700 mm, outside the range of the first machine above. If wide-base casings are part of your mix, ask for the radius range in writing. Our [wide-base retreading guide](wide-base-single-tires-retreading-fleet-guide.html) covers the rest of what changes with those tires.

## Power and throughput

Bigger motors remove rubber faster, and the range is wide. Published figures for truck buffers run from 13 kW on our own machine and about 16 kW on another basic model to 56 kW on a high-output automatic one with a 30 kW rasp motor. The maker of that larger machine lists average output of 18 to 28 casings an hour, floor to floor.

Few in-house lines need that pace. In many shops the curing chamber sets the limit, and a buffer that far outruns the chamber is money sitting idle. Work out how many casings you need to finish in a shift first. Our guide to [sizing an in-house line](in-house-retread-line-sizing.html) walks through the arithmetic. Then ask each supplier for time per casing on your tire size, including loading and unloading.

## Manual, templated or automatic

- **Manual and semi-automatic machines** rely on the operator to set the radius, watch the depth and stop in time. They cost less and are simpler to maintain, and they depend heavily on training.
- **Programmable machines** store a profile for each casing type and repeat it. Some handle several radii in one cycle, covering the crown and the shoulders.
- **Machines with belt sensing** measure the rubber left above the steel and cut to that depth. This helps most when casings arrive in mixed brands and conditions, because belt depth varies between them.

Whichever type you choose, a digital undertread gauge is worth having. It replaces a judgement call with a reading, and a reading can go in the casing's record.

## What to check before you buy

- **Tire sizes.** Confirm the bead diameters and section widths, not just "truck tires". Ask what hub segments come with the machine and what the extra ones cover. Our guide to [rims, flanges and expandable hubs](curing-rim-flange-expandable-hub-selection.html) explains how sizing works across the line.
- **Rasp and blades.** Ask which hub and blade types it takes, how long a blade change takes, and who stocks the blades locally. Blades wear constantly. See [rasp blade selection](rasp-blade-selection-guide.html).
- **Dust collection.** The buffer produces most of the shop's rubber dust and it has to be captured at the source. Budget for the [dust collector](../dust-collector-cyclone-filter.html) with the buffer, not after it. Rubber dust is also a [combustible-dust hazard](buffing-dust-collection-combustible-hazard.html).
- **Air and electrical supply.** Published air requirements for truck buffers sit around 7 to 9 bar. Check that against your [compressed air](compressed-air-in-house-retread-shop.html), and confirm the voltage and phase before the machine ships.
- **Guarding and controls.** Look at the guards over the rasp and the drive, the emergency stop, and how the machine is locked out for a blade change. Our [Ontario workplace safety guide](ontario-in-house-retread-shop-workplace-safety.html) covers what the rules expect.
- **A trial buff.** Ask to see a casing like yours buffed. Measure undertread at the centre and at both belt edges, and compare the texture with a reference sample. This tells you more than any brochure.

## Where our machine fits

Our [buffing machine](../buffing-machine.html) is built for truck and bus casings from 6.50-14 to 12.00-24.5. It draws 13 kW, turns the tire at 40 RPM, runs on 7 to 8 bar shop air, and has a digital radius and undertread gauge. That suits a repair-and-retread shop or a fleet line better than a plant finishing hundreds of tires a day. Its listed buffing radius runs from 14 to 35 inches, so if you plan to retread wide-base singles, talk to us before you order.
