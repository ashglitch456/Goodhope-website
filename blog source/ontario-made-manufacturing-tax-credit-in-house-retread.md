# Ontario's 15% Manufacturing Tax Credit: Does an In-House Retread Line Qualify?

- Slug: `ontario-made-manufacturing-tax-credit-in-house-retread`
- Published: 2026-12-27
- Stacked on: `blog/rubber-fume-retread-shop-ventilation`
- Pillar: C (in-house retreading for fleets)
- Hero: Adobe Stock #659218843 (calculator, pen and printed charts on a desk), free tier, licensed through Adobe for creativity, cropped to 1600x900. Canva `generate-image` was tried first this run and failed with the `jobId` output-schema error.

## Duplicate check
Existing posts cover depreciation (CCA) and financing. A search of `blog/` found no mention of the Ontario credit, and no open PR covers it.

## Claim → source
From web searches on 2026-12-27. Page fetches are blocked by the network policy, so these rest on search excerpts, not the full pages.

| Claim | Source |
|---|---|
| Temporary 15% refundable rate, non-refundable version for non-CCPCs, changes made November 27, 2025 | [Ontario Ministry of Finance](https://www.ontario.ca/page/ontario-made-manufacturing-investment-tax-credit-and-expanded-ontario-made-manufacturing) |
| Up from 10%; eligible investments from May 15, 2025 and before January 1, 2030; $20M limit; permanent establishment | [2025 Ontario Budget annex](https://budget.ontario.ca/2025/annex.html), [EY](https://www.ey.com/en_gl/technical/tax-alerts/canada-ontario-budget-2025-26) |
| $3M maximum; $20M limit shared by associated corporations; Schedule 572 with the T2 | [BDO](https://www.bdo.ca/insights/enhanced-ontario-made-manufacturing-investment-tax-credit-what-to-know), [CRA credit page](https://www.canada.ca/en/revenue-agency/services/tax/businesses/topics/corporations/provincial-territorial-corporation-tax/ontario-provincial-corporation-tax/ontario-made-manufacturing-investment-tax-credit-en.html) |
| Credit still in place after the 2026 Ontario budget (background check, not stated in the post) | [2026 Ontario Budget](https://budget.ontario.ca/2026/chapter-1b-economy.html) |
| Post-2025 machinery is tested under Class 43 | [Doane Grant Thornton](https://www.doanegrantthornton.ca/insights/ontario-made-manufacturing-investment-tax-credit-will-your-business-qualify/) and other secondary guides |
| Class 43: machinery used in Canada primarily to manufacture and process goods for sale or lease | [CRA, classes of depreciable property](https://www.canada.ca/en/revenue-agency/services/tax/businesses/topics/sole-proprietorships-partnerships/report-business-income-expenses/claiming-capital-cost-allowance/classes-depreciable-property.html) |
| "Primarily" read as more than 50% | [CRA interpretation 2012-0470501E5, March 2013](https://taxinterpretations.com/cra/severed-letters/2012-0470501e5) |
| Goods versus service distinction | CRA Folio S4-F15-C1, as described by [Iron Finance](https://www.ironfinance.ca/guides/metalworking-equipment-financing-canada) (secondary) |
| Slower general class for non-qualifying equipment | [T2 Inc.](https://t2inc.ca/en/blog/cca-classes-and-rates) (Class 8) |
| 90% floor-space test for buildings | [CRA credit page](https://www.canada.ca/en/revenue-agency/services/tax/businesses/topics/corporations/provincial-territorial-corporation-tax/ontario-provincial-corporation-tax/ontario-made-manufacturing-investment-tax-credit-en.html) |
| Five-year repayment rule | Secondary accounting-firm commentary, including [Williams & Partners](https://williamsandpartners.com/ontario-made-manufacturing-investment-tax-credit-ommitc-enhancement-announced/) |
| Related-party purchases excluded | [Fazzari + Partners](https://fazzaripartners.com/ontario-made-manufacturing-investment-tax-credit/), [Bateman MacKay](https://www.batemanmackay.com/2-million-tax-credit-for-new-investments-in-ontario-manufacturing/) |
| Bill C-43 second reading and referral on December 7, 2026; not law | [LEGISinfo](https://www.parl.ca/legisinfo/en/bill/45-1/C-43), [Advanced Tax Services](https://advancedtax.ca/productivity-mega-deduction/) |

## Reviewer notes
- **The central point is our reading, not a ruling.** The post says a line that only retreads a fleet's own tires may not qualify. No CRA guidance on retreading turned up. Please have an accountant read this one before merging.
- The existing post `cca-tax-treatment-in-house-retread-equipment` mentions "goods for sale" but doesn't spell out the own-use problem. It may need a short update; this PR doesn't change it.
- The five-year repayment rule, the related-party exclusion and the Class 43 link come from accounting firms, not the statute.
- The $300,000 / $45,000 figure is arithmetic, not a fleet example.

## Article text
Ontario has a tax credit worth 15% of the cost of eligible manufacturing equipment. If you're pricing an in-house retread line, someone will sooner or later suggest it.

Don't put it in the budget yet. The credit is real, but a line that only retreads your own fleet's tires may not qualify.

## What the credit offers

It's called the Ontario Made Manufacturing Investment Tax Credit. The province raised the rate in 2025, and changes made on November 27, 2025 put the new version in place. The main terms:

| Term | Detail |
|---|---|
| Rate | 15%, up from 10% |
| Eligible spending | Up to $20 million a year, shared among associated corporations |
| Most you can claim | $3 million a year |
| Window for the 15% rate | May 15, 2025 to December 31, 2029 |
| Canadian-controlled private corporations | Refundable, so it can pay out even if you owe no tax |
| Other corporations with a permanent establishment in Ontario | Non-refundable, so it only reduces tax owed |
| How to claim | Schedule 572, filed with your T2 return |

As plain arithmetic, $300,000 of qualifying equipment would earn a $45,000 credit. If the equipment doesn't qualify, the credit is zero. That gap is why the next question matters.

## The catch: goods for sale or lease

For machinery bought after 2025, tax guides on the credit point to property that falls under Class 43 of the federal depreciation rules. The Canada Revenue Agency (CRA) describes that class as machinery used in Canada primarily to manufacture and process goods **for sale or lease**.

A fleet that retreads its own casings and puts them back on its own trucks isn't obviously selling or leasing anything. On a plain reading, that is a weak fit.

We looked for CRA guidance on tire retreading and found none. So this is our reading of a general rule, not a ruling. Your accountant may see it differently, and the CRA has the final say.

## Three ways a line might be used

- **Only your own tires.** The hardest case to make, for the reason above.
- **Mostly retreads you sell.** If you own the casings, retread them and sell the finished tires, the output looks much more like goods for sale. The CRA has read "primarily" as more than 50% of use, so the split between sold and own-use tires would matter.
- **Retreading casings customers own.** Less clear than it looks. The CRA separates selling goods from supplying a service, and work done on a customer's own casing could be treated as a service. Raise this one specifically.

We wouldn't take on outside work just to chase a credit. It brings [extra obligations of its own](in-house-retread-line-outside-work.html).

## Other conditions to check

- **Buildings have a separate test.** At least 90% of the floor space must be used for manufacturing or processing in Ontario at the end of the tax year. A retread bay inside a truck garage is unlikely to get there.
- **The credit can be clawed back.** Accounting firms describe a repayment rule if the property is sold, moved out of Ontario or switched to another use within five years.
- **Related-party purchases are excluded.** Equipment bought from someone you don't deal with at arm's length doesn't count.
- **Used machinery is an open question.** We didn't find a clear answer, so ask before you buy second-hand.

## The same test affects your write-off

Class 43 also sets how fast you can depreciate the equipment. If your line doesn't meet the for-sale-or-lease test, it may belong in a slower general class. Our guide to [depreciation on retread equipment](cca-tax-treatment-in-house-retread-equipment.html) covers the classes, and its point about confirming the classification applies here too.

That guide also covers Ottawa's proposed Productivity Mega Deduction, which would allow full first-year write-offs on a wider range of equipment. It could matter more to an own-use line than the Ontario credit does. The bill containing it, C-43, passed second reading in the House of Commons on December 7, 2026 and went to committee. It isn't law yet.

## What to ask your accountant

1. Will our retreading count as manufacturing or processing goods for sale or lease, given who uses the tires?
1. If some tires are sold, how should we measure and record the split?
1. If we retread casings that customers own, is that a sale of goods or a service?
1. Which depreciation class applies if the answer to the first question is no?
1. Is it worth asking the CRA for a ruling before we order?

## Build the case without it

A retread line should pay for itself on casings, volume and cost per tire. Run [those numbers](fleet-retreading-roi-in-house-payback.html) with no credit at all. If your accountant later confirms you qualify, the payback only gets shorter.

This is general information, not tax advice. We supply equipment and don't give tax opinions. Rules change, so confirm the current terms before you commit.
