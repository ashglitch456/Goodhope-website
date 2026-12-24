# Electrical Approval for Retread Equipment in Ontario: What to Check Before You Order

- Slug: `electrical-approval-retread-equipment-ontario`
- Published: 2026-12-24
- Pillar: C (in-house retreading for fleet operators), with equipment-buying advice
- Stacked on: `blog/school-bus-fleet-retreading-in-house`
- Hero: Adobe Stock #382954124 (electrician testing a control cabinet), free tier, licensed through Adobe for creativity, cropped to 1600x900. Canva `generate-image` was tried first and failed with the `jobId` output-schema error.

## Duplicate check
Checked `blog/`, open PRs #160 and #161, and the older PRs that never reached `main`. No published post covers ESA electrical approval; the workplace safety, TSSA and electricity-rate posts cover other topics.

## Claim → source
From web searches on 2026-12-24. Page fetches are blocked by the network policy, so these rest on search excerpts, not the full pages.

| Claim | Source |
|---|---|
| No person shall use, advertise, display, sell or offer for sale an unapproved electrical product or device | [O. Reg. 438/07, s. 5(1)](https://www.ontario.ca/laws/regulation/070438) |
| Rule 2-022 (no use or sale of unapproved equipment) and Rule 2-024 (approval) | [ESA, Product Safety Regulation](https://esasafe.com/electrical-products/product-safety-regulation/) |
| Three approval routes: certified, field evaluated, or determined by ESA not to present a hazard | [ESA, 2024 Ontario Amendments](https://esasafe.com/assets/files/esasafe/pdf/amendments/2024/2024-Ontario-Amendments-Final.pdf) |
| Bodies must be accredited by the Standards Council of Canada; ESA lists accepted marks; products with withdrawn marks can be unapproved | [ESA, Search for an Approval Mark](https://esasafe.com/electrical-products/recognized-certification-marks/) |
| CE and FCC are not recognized approvals; stop and have unapproved equipment evaluated | [ESA Toolbox Talks, Nov 2025](https://esasafe.com/assets/files/esasafe/pdf/Contractor/Toolbox-Talks-Nov-2025.pdf) |
| SPE-1000 scope, examples, not a substitute for certification, late-2025 edition | [ANSI Blog on CSA SPE-1000-2025](https://blog.ansi.org/ansi/csa-spe-1000-2025-field-evaluation-code/); [SCC bulletin](https://scc-ccn.ca/accreditation/bulletins/update-csa-spe-10002025-inspection-requirements) |
| Hazardous locations excluded from SPE-1000 | [CSA SPE-1000-2025 listing, ANSI Webstore](https://webstore.ansi.org/standards/csa/csaspe10002025) |
| Field evaluation covers the specific unit | ESA material and a university safety guide quoted in search results; [University of Waterloo, Electrical Safety Certification](https://uwaterloo.ca/safety-office/occupational-health-safety/electrical-hazards/electrical-safety-certification) |
| Almost all electrical work needs a notification; whoever does the work files it | [ESA, Notifications and Inspections](https://esasafe.com/notifications-and-inspections/) |

## Reviewer notes
- **Confirm before merge:** the post tells buyers to ask every supplier, "including us", for approval marks and wiring documents. Please make sure you are ready to answer that for each machine you quote.
- I could not tie "covers the specific unit" to one exact page, so please spot-check it.
- Electricians' in-house exemptions are left as "ask ESA", because I found them only on a contractor's website.
- PR #124 (a used-equipment post merged into a stacked branch, never on `main`) overlaps on ESA approval. This post is written fresh and covers new purchases.
- The ordering checklist and scheduling advice are our own reasoning, and the checklist is labelled that way in the post.

## Article text
Most planning for an in-house retread line covers floor space, compressed air and power supply. One question often gets missed until the machine is on the shop floor: is it electrically approved for use in Ontario?

A buffer, a tire builder, an electric curing chamber and an extruder gun are all electrical equipment. In Ontario, that means each one needs a recognized approval before it is used. The time to sort this out is before you sign the purchase order.

This is a planning guide, not legal advice. Confirm the details for your machines with the Electrical Safety Authority (ESA).

## The rule

Ontario Regulation 438/07, the Product Safety regulation under the Electricity Act, says no person shall use, advertise, display, sell or offer for sale an electrical product or device unless it has been approved under the regulation. The Ontario Electrical Safety Code has a matching rule, Rule 2-022, with the approval routes set out in Rule 2-024.

The word "use" matters. The rule doesn't stop at the seller. A fleet that runs an unapproved machine has a problem too.

## Three ways a machine can be approved

Ontario's 2024 amendments to the electrical code list three routes. Equipment is deemed approved if it is:

| Route | What it means | What you'd look for |
|---|---|---|
| Certified | A recognized certification body has certified the product | A recognized certification mark on the machine |
| Field evaluated | A recognized agency has evaluated the equipment itself | A field evaluation label on that unit |
| Determined by ESA | ESA has determined it does not present a hazard to people or property | Written confirmation from ESA |

ESA says the certification body or field evaluation agency must be accredited by the Standards Council of Canada. ESA also publishes a list of the marks it accepts, and warns that a product carrying a mark that has since been withdrawn can count as unapproved. Check the mark against the current list instead of relying on a logo that looks familiar.

## A CE mark is not enough

Industrial machinery is often supplied with a CE mark. ESA's guidance to contractors names CE and FCC as marks that can look similar to an approval but are not recognized for electrical safety. A CE-marked machine may be well built. It still needs one of the three routes above before it goes into service in Ontario.

## Where field evaluation fits

Specialized shop machinery is often built in small numbers or adapted to a customer's voltage and layout. Field evaluation exists for cases like that.

The document behind it is CSA SPE-1000, the *Model Code for the field evaluation of electrical equipment*. It covers construction, testing and marking when certification is impracticable or unavailable. Its examples include custom-built equipment, equipment made on a non-repetitive basis, and equipment already on site awaiting approval. A new edition came out in late 2025, so ask any agency you contact which edition it is working to.

Three limits to know about:

- **It covers the unit that was evaluated.** A label on one machine doesn't approve the next one you buy.
- **It isn't full certification.** SPE-1000 says field evaluation is not meant as a substitute for a regular certification program.
- **Hazardous locations are excluded.** If part of your shop is classified as a hazardous location, equipment for that area needs a different route. Raise this early if you're planning around [cement and solvent storage](in-house-retread-shop-layout-casing-flow.html) or [buffing dust](buffing-dust-collection-combustible-hazard.html).

## Approval and installation are separate steps

An approved machine still has to be connected properly. ESA requires almost all electrical work to be reported through a notification of work, and whoever does the work files it. If you hire a licensed electrical contractor, they file. If you plan to use your own maintenance electricians, ask ESA what applies to your site first.

Keep the other approvals on their own lines in your project plan as well. Electrical approval does not cover:

- pressure equipment, which falls under TSSA. See [curing chamber doors and TSSA inspection](curing-chamber-door-safety-tssa-inspection-ontario.html);
- machine guarding, lockout and pre-start reviews. See [workplace safety for an in-house retread shop](ontario-in-house-retread-shop-workplace-safety.html);
- air and noise. See [air and noise approvals](ontario-air-noise-approval-in-house-retread-shop.html).

## What to ask before you order

These questions are our own checklist. Put them to every supplier, including us.

- Does this exact model carry a certification mark accepted in Ontario? Can you send a photo of the nameplate?
- If not, who arranges the field evaluation, who pays for it, and when does it happen?
- If the evaluator asks for changes, who does the work?
- What voltage, phase and frequency is the machine built for, and does that match our service?
- Can we have the wiring diagrams and a list of the main electrical components? An evaluator is likely to want them.
- Do the control panel, heaters, motors and any accessories fall under the same approval, or do some arrive separately?

Write the answers into the purchase order. "Approved for use in Ontario before final payment" is much easier to agree on before the machine ships than after it arrives.

## Where it goes in the schedule

Put electrical approval between delivery and commissioning, and leave time for corrections. A machine waiting on a label takes up floor space and holds up operator training. If you're buying several machines, ask whether one agency visit can cover them all.

If you already have a machine running without a recognized mark, ESA's guidance to contractors is to stop and have it evaluated by a recognized agency. Finding that out yourself is better than having an inspector or an insurer raise it.

For the rest of the budget and timeline, see [what it costs to set up a retread shop](cost-to-set-up-tire-retread-shop.html) and [bringing tire work in-house in stages](phasing-in-house-tire-program-repair-casing-retread.html).
