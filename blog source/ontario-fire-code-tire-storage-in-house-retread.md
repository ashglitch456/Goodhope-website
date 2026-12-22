# Ontario Fire Code and Tire Storage: What a Fleet Should Check Before Stockpiling Casings

- Slug: `ontario-fire-code-tire-storage-in-house-retread`
- Pillar: C (in-house retreading for fleet operators), with a regulatory angle
- Published: 2026-12-22
- Stacked on: the curing chamber door safety post from this run (`blog/curing-chamber-door-safety-tssa-inspection-ontario`), which is stacked on the corrosion post, then #156 and the open PRs below it.
- Hero: Adobe Stock #583725381 ("New tires, Car tires at warehouse"), free tier, licensed through Adobe for creativity. It shows passenger tires; no unused truck-tire warehouse photo turned up in the free tier. Saved as `ontario-fire-code-tire-storage-in-house-retread-hero.jpg` (1600px). Canva `generate-image` was tried first this run and failed with the `jobId` output-schema error.

## Duplicate check
Checked `blog/` and open PRs. No existing post mentions the Ontario Fire Code. The casing storage post covers TIA storage practice for casing condition, not fire rules, and is linked.

## Claim → source (web search 2026-12-22; page fetches blocked by the network policy, so these rest on search excerpts)
| Claim | Source |
|---|---|
| Indoor and outdoor storage sections replaced, effective Jan 1, 2026 | [O. Reg. 87/25](https://www.ontario.ca/laws/regulation/r25087); [O. Reg. 213/07](https://www.ontario.ca/laws/regulation/070213) |
| Indoor: 425 m³ trigger; 500 m² / 30 m piles; 1.8 m aisles; 600 mm and 914 mm clearances; NFPA 13 over 250 m²; posted pile height; 4A:80B extinguishers per 500 m² within 25 m | O. Reg. 87/25, Subsection 3.2.1; [ontariofirecode.com Section 3.2](https://ontariofirecode.com/ontario-fire-code/ontario-fire-code/division-b-acceptable-solutions/part-3-outdoor-and-indoor-storage/section-3-2-indoor-storage/) (updated March 2026) |
| Outdoor: 300 m³ trigger; 3 m / 100 m² piles; 6 m spacing; 15 m setbacks; access, water, fire safety plan; no hot work or burning | O. Reg. 87/25, Subsection 3.3.1; [ontariofirecode.com Section 3.3](https://ontariofirecode.com/ontario-fire-code/ontario-fire-code/division-b-acceptable-solutions/part-3-outdoor-and-indoor-storage/section-3-3-outdoor-storage/) |
| Building Code: 2 h fire separation above 375 m³ | [O. Reg. 332/12](https://www.ontario.ca/laws/regulation/120332/v38) |
| 11R22.5 is about 1.06 m × 0.28 m | Manufacturer data sheets (Apollo and Toyo commercial tire data) |
| Tire-count equivalents | Our arithmetic: 1.062² × 0.284 ≈ 0.32 m³ per tire in a straight stack |

## Reviewer notes
- **Please open the current O. Reg. 213/07 on e-Laws and check the figures, the outdoor ones especially.** I could only read search excerpts. The 15 m setback appeared on a page with no visible 2026 update date, and a later amendment (O. Reg. 382/26) also showed up in the results.
- The province's 2024 Building Code Compendium page prints the 375 threshold as m². The regulation text uses m³, so the post uses m³.
- The tire counts are our own estimates and are labelled that way in the post.

## Article text
A fleet that sends its casings out holds few tires at any one time. A fleet with its own retread line holds several kinds at once: casings waiting for inspection, casings in process, finished retreads, new tires and scrap waiting for pickup. All of it is fuel if there is a fire.

Ontario's Fire Code has specific rules for tire storage, and its indoor and outdoor storage sections were rewritten with effect from January 1, 2026. This guide covers the thresholds worth knowing at the planning stage. It isn't legal advice. Your local fire department enforces the code and is the right place to confirm how it applies to your building.

## The three numbers to know

- **425 m³ indoors (Fire Code).** The indoor tire storage rules apply to buildings used to store tires where the bulk volume in one fire compartment is more than 425 cubic metres.
- **375 m³ indoors (Building Code).** A tire storage area intended for more than 375 cubic metres must be separated from the rest of the building by a fire separation with a rating of at least two hours. This matters when you build, renovate or change how a space is used.
- **300 m³ outdoors (Fire Code).** The tire yard rules apply once the bulk volume stored outside is more than 300 cubic metres.

## How many truck tires is that?

The codes count volume, not tires. As a rough guide, an 11R22.5 is about 1.06 m in diameter and 0.28 m wide. Lying flat in a straight stack, it takes up about 0.32 cubic metres of space, including the hole in the middle. By our arithmetic:

- 425 m³ is roughly **1,300 truck tires**
- 375 m³ is roughly **1,170**
- 300 m³ is roughly **940**

Treat these as planning estimates. Tires stored loosely, laced or on racks take up more space each, so you would reach the limit with fewer of them. Many first-stage in-house lines will sit well below these figures. A multi-terminal fleet that pulls every casing to one site could pass them sooner than expected.

## What applies above the indoor threshold

Once the Fire Code's indoor tire rules apply, the main requirements include:

- **Pile size:** no single pile larger than 500 m² in area or longer than 30 m.
- **Aisles and clearances:** at least 1.8 m between piles, and at least 600 mm between piles and walls or columns.
- **Sprinklers:** an NFPA 13 sprinkler system where the floor area of the tire storage location is more than 250 m², with at least 914 mm between the top of the piles and the sprinkler deflectors.
- **Pile height:** no higher than the height the sprinkler system was designed for, with the maximum posted where people can see it.
- **Extinguishers:** multi-purpose dry chemical units rated 4A:80B for every 500 m² of floor area, with no more than 25 m of travel to reach one.

Sprinklers are the item that can change a project. A system designed for ordinary shop contents isn't necessarily designed for stacked tires, so have a fire protection engineer check it against your planned pile height before you sign a lease.

## What applies in the yard

Above 300 m³ outdoors, individual piles are limited to 3 m high and 100 m² in area, with at least 6 m of clear space between them. The rules also set 15 m setbacks from buildings and property lines and require fire access routes, a water supply and a fire safety plan. Hot work and open burning are prohibited in the yard.

A fleet yard already full of trailers may not have that space to give. Outdoor storage is also hard on casings, as we explain in [casing storage before retreading](casing-storage-before-retreading-tia-standards.html).

## Below the threshold still isn't zero risk

Falling under these volumes means the tire-specific rules may not apply. The general Fire Code, your insurer's conditions and common sense still do. In a retread shop, that means a few habits:

- **Keep tire storage away from ignition sources**, including buffing, wire grinding, hot work and battery charging.
- **Control rubber dust.** Buffing dust is its own hazard. See our post on [combustible buffing dust](buffing-dust-collection-combustible-hazard.html).
- **Move scrap out on a schedule.** Rejected casings add volume and earn nothing.
- **Tell your insurer** before the line starts, not after.

## Design the volume out

The cheapest way to meet a storage rule is often to hold fewer tires. An in-house line gives you that control, because you set the pace of the work:

- **Inspect on arrival.** Casings that fail go straight to scrap and never join the pile.
- **Size the casing buffer to the line.** Start from weekly throughput, not from the space available. Our [line sizing guide](in-house-retread-line-sizing.html) has the method.
- **Set a maximum for each stage** and mark it on the floor. Our [shop layout guide](in-house-retread-shop-layout-casing-flow.html) shows where each buffer belongs.
- **Spread storage across terminals** if central stock is what pushes you over. See [multi-terminal casing logistics](multi-terminal-fleet-in-house-retread-casing-logistics.html).

## Before you commit to a building

- Estimate your peak tire volume in cubic metres, counting every tire in the compartment and not just casings.
- Ask the landlord for the sprinkler design basis and the building's approved use.
- Ask the municipal building department whether tire storage or retreading would be a change of use.
- Walk the plan through with the local fire department.
- Share the same numbers with your insurer.

None of these steps is difficult early on. They get expensive when they come up after the equipment is installed.
