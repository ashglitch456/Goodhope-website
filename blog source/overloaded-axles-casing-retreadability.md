# Overloaded Axles: How Extra Weight Costs You Retreadable Casings

- Slug: `overloaded-axles-casing-retreadability`
- Published: 2026-12-31
- Stacked on: `blog/starting-up-in-house-retread-line-first-weeks`
- Pillar: B (economics and casing yield)
- Hero: Adobe Stock #384977742 (aerial photo of a loaded scrap truck at a weigh station), free tier, licensed through Adobe for creativity, cropped to 1600x900. Canva `generate-image` was tried first this run and failed with the `jobId` output-schema error.

## Please check before merging
- **The tire-life table comes from a 2008 ballot draft of TMC RP 235A**, not the published version. The post says so. Swap in the published figures if you have them.
- **The axle example is our own arithmetic:** 19,100 kg is 42,108 lb, divided by 8 tires is 5,264 lb. 5,840 ÷ 5,264 is 1.11, which gives the "about 11% more" line. It uses one tire size and load range.
- **Check the 19,100 kg limit** against the current O. Reg. 413/05. It comes from the January 2024 provincial guide.
- The weighing and record-keeping steps are partly our own suggestions. The post marks steps 4 and 5 that way.

## Duplicate check
No post on `main` or in open PRs #177 to #182 is about overloading. The underinflation, dual matching and load rating posts are related, and this one links to them.

## Claim → source
From web searches on 2026-12-31. Page fetches are blocked by the network policy, so these rest on search excerpts, not the full pages.

| Claim | Source |
|---|---|
| Main reason for casing rejection is underinflation or overloading; hidden damage often found by shearography at intake | [Overdrive](https://www.overdriveonline.com/equipment/article/14890269/long-live-your-tires-part-2-proper-maintenance-and-retreading) |
| Overloading causes excessive heat; heat damage is cumulative and irreversible | [Bridgestone bulletin, NHTSA copy](https://static.nhtsa.gov/odi/tsbs/2021/MC-10189819-0001.pdf) |
| Heat factors are additive; heat can stop a casing being retreaded | [Bridgestone](https://commercial.bridgestone.com/en-us/truck-and-bus/resources/manage-tire-heat-buildup) |
| 20% underinflation/overload shortens life 30%; 40% shortens it about 50% | [TMC RP 235A, 2008 ballot draft](http://higherlogicdownload.s3.amazonaws.com/TMCCONNECT/800693ba-be1e-4270-b529-e98b2936c5c3/UploadedImages/RP%20235A(T)_bal%20Guidelines%20for%20PRessure%20Maintenance.pdf) |
| Tandem, dual tires, spread 1.8 m or more: 19,100 kg | [Ontario guide, January 2024](https://ontruck.org/wp-content/uploads/2024-Ontario-VWD-Public-Guidebook_public.pdf) |
| 11R22.5 load range G, dual: 5,840 lb at 105 psi | [NHTSA interpretation citing the Tire and Rim Association](https://www.nhtsa.gov/interpretations/12-003091-giordano-std-no-120) |
| Same tire, dual: 5,205 lb at 90 psi | Michelin load table (10,410 lb per dual pair), found through a search for 11R22.5 load tables; the search didn't tie the figure to one URL |
| 5 psi difference in duals changes circumference by up to 5/16 inch; the other tire carries more | [Heavy Duty Trucking](https://www.truckinginfo.com/articles/mismatched-duals), [FleetOwner](https://fleetowner.com/for-the-driver/on-the-road/article/21185091/tire-pressure-imbalance-why-its-a-problem) |
| Ontario axle limit is the lowest of several; tire sidewall ratings used where the axle rating isn't verified; tire width limit | [O. Reg. 413/05](https://www.ontario.ca/laws/regulation/050413), [O. Reg. 368/17](https://www.ontario.ca/laws/regulation/r17368) |
| US rule on tire load limits; February 2026 clarification changes no requirements | [49 CFR 393.75](https://www.law.cornell.edu/cfr/text/49/393.75), [Federal Register, 2026-02-19](https://www.federalregister.gov/documents/2026/02/19/2026-03260/parts-and-accessories-necessary-for-safe-operation-tire-load-markings) |
| Air suspension pressure tracks axle weight; needs calibration; accuracy varies by gauge | [Overdrive](https://www.overdriveonline.com/business/article/14879782/the-weighting-game), [BlueInk Tech](https://blueinktech.com/blog/how-to-read-truck-weights-using-a-pressure-gauge-on-an-air-suspension) (vendor) |

## Article text
A tire can have full tread, correct pressure at the last check and no visible damage, and still fail inspection at the retread shop. One common reason is weight. Somewhere in its life, it carried more than it was built for.

A tire maker's business development manager told *Overdrive* that the main reason casings are rejected for retreading is that the tire was underinflated or overloaded at some point. We've covered [underinflation](underinflation-casing-life-in-house-retread.html) separately. This guide is about the load side.

## Why weight ruins a casing

A loaded tire flexes every time it turns. More weight means more flex, and more flex means more heat.

Bridgestone's technical bulletin on tire heat says overloading causes excessive heat build-up. It also says heat damage is cumulative and can't be undone. Its fleet guidance adds that the causes of heat add together, so an overloaded tire that is also a little soft and running fast is in much worse shape than any one of those would suggest.

That's the part that matters for retreading. New tread doesn't repair a casing that has been cooked. The damage can also be hidden: trade press notes that it often shows up only when the retreader inspects the casing with shearography. Our guide to [non-destructive casing inspection](casing-inspection-ndt-shearography-xray.html) explains how that works.

## What it does to tire life

A 2008 draft of a recommended practice from the Technology & Maintenance Council (TMC) puts numbers on it:

| Constant underinflation or overload | Effect on tire life |
|---|---|
| 20% | About 30% shorter |
| 40% | About 50% shorter |

Treat these as a guide, not a forecast for your trucks. They describe a tire that runs that way all the time, and we've only seen the draft.

Notice that TMC puts underinflation and overload in the same row. A tire's load limit depends on its pressure, so too much weight and too little air are the same problem from the tire's point of view.

## A legal axle can still overload a tire

This one catches people out. Passing the scale doesn't prove every tire is within its limit.

Take a tandem axle with dual tires. Ontario's 2024 guide to vehicle weights lists up to 19,100 kg for a tandem with dual tires and a spread of 1.8 m or more. That's about 42,100 lb over eight tires, or roughly 5,260 lb each if the weight is shared perfectly.

Now look at what a common 11R22.5 load range G tire can carry in a dual position:

| Cold pressure | Load limit per tire, dual | Even share at 19,100 kg |
|---|---|---|
| 90 psi | 5,205 lb | About 5,260 lb: slightly over |
| 105 psi | 5,840 lb | About 5,260 lb: within the limit |

The same axle, at the same legal weight, is fine at one pressure and overloaded at the other. Your tires may have different ratings, so use the load table from your tire's maker.

The weight is also rarely shared perfectly. At 105 psi in this example, a tire carrying about 11% more than its even share is already at its limit. Two things push it there:

- **Mismatched duals.** If one tire of a pair is softer or smaller, the other carries more. TMC's guidance says a 5 psi difference can change circumference by up to 5/16 inch. See [matching dual tires](dual-tire-matching-retreads-new-tires.html).
- **Uneven loading.** Freight stacked to one side or one end puts more weight on some tires than others. A scale that weighs whole axles won't show a side-to-side problem.

## What the rules say

**Ontario.** Under the weights and dimensions regulation, O. Reg. 413/05, more than one limit applies to an axle and the lowest one counts. Where the manufacturer's axle rating isn't verified, the maximum loads marked on the tire sidewalls are added up and used in its place. There's also a limit based on tire width. Fitting a lower-rated tire can therefore lower what the axle may legally carry.

**United States.** Section 393.75 bars running a vehicle with more weight on a tire than its marked load limit. A rule published in February 2026 clarified that the federal carrier rules don't themselves require the sidewall marking. The agency said it didn't change existing requirements. If a tire has no marking, the load limit comes from the published tables.

Weight rules have exceptions and permits, so check the current text for your vehicles.

A retread carries the casing's rating forward, not a new one. We explain how in [load and speed ratings on retreads](retread-load-speed-ratings-casing.html).

## How to catch it early

1. **Weigh loaded units by axle.** Do it for your heaviest regular runs first. If you can weigh each wheel end, do that too.
2. **Set pressure from the load, not from habit.** Find the heaviest load each axle really carries, look it up in the tire maker's table, and set the cold pressure to suit.
3. **Use the suspension gauge as a warning.** On air suspension, bag pressure rises with axle weight. A gauge has to be calibrated against a real scale, and accuracy varies a lot by type. It's good for spotting a problem before the truck leaves the yard, not for proving a legal weight.
4. **Record overloads against the tires.** If a unit comes back with an overweight ticket, write down the unit, axle and date. Look harder at those casings when they come off.
5. **Look for patterns in rejected casings.** If one route or one trailer group produces most of the rejects, check its loads before you blame the tire brand.

Steps 4 and 5 are our suggestions. They're easiest for a fleet that sees its own casings, because the person inspecting the tire can look up the truck it came from. A fleet that sends casings away can ask its retreader for reject reasons by serial number. Our guide to [casing salvage rate](casing-salvage-rate-in-house-retread-kpi.html) shows how to track the results.

## What to do with a casing you suspect

Don't guess from the outside. A casing with a known overload history should get a full inspection before anyone spends tread rubber on it. Start with our [5-point casing check](casing-inspection-5-point-check.html), and add shearography if you have access to it.

If you see signs of heat or a distorted bead, don't put new tread on it until someone qualified has cleared it.

## Getting more life out of your casings?

We supply [inspection spreaders](../inspection-spreader.html), [repair tools](../repair-tools.html), [consumables](../consumables.html) and [retreading machinery](../machinery.html) manufacturer-direct, with local Ontario service and one transparent all-in Canadian price. Tell us your tire sizes and monthly volume, and we'll help you work out what you need.
