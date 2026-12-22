# Curing Chamber Doors: Pressure Safety and TSSA Inspection for an In-House Retread Shop

- Slug: `curing-chamber-door-safety-tssa-inspection-ontario`
- Pillar: C (in-house retreading for fleet operators)
- Published: 2026-12-22
- Stacked on: the steel cord corrosion post from this run (`blog/steel-cord-corrosion-casing-retreadability`), which is stacked on #156 and the open PRs below it.
- Hero: Adobe Stock #259641504 (industrial pressure gauge, "The equipment of the boiler-house…"), free tier, licensed through Adobe for creativity. Saved as `curing-chamber-door-safety-tssa-inspection-ontario-hero.jpg` (1600px). Canva `generate-image` was tried first this run and failed with the `jobId` output-schema error.

## Duplicate check
Checked `blog/` and open PRs. The Ontario workplace safety post gives TSSA and CRN one paragraph; no post covers door interlocks, the certificate of inspection or inspection intervals. That post is linked.

## Claim → source (web search 2026-12-22; page fetches blocked by the network policy, so these rest on search excerpts)
| Claim | Source |
|---|---|
| Operator killed opening an autoclave at about 5 psig; Toronto retread vessel blew open May 1977, no one hurt; most accidents from improper operation and poor maintenance | [National Board, "Ensuring Safe Operation of Vessels With Quick-Opening Closures"](https://www.nationalboard.org/index.aspx?pageID=164&ID=183) |
| Interlock, depressurization check, alarm, visible gauge; "certain that all pressure has been dissipated"; wear items | National Board, same article and ["Quick Actuating Closures"](https://www.nationalboard.org/index.aspx?pageID=164&ID=205) |
| Design must be registered before a vessel is manufactured for use in Ontario | [O. Reg. 220/01](https://www.ontario.ca/laws/regulation/010220) |
| Valid certificate of inspection needed; insurer or TSSA inspects; start about 60 days before expiry | [TSSA, Boiler & Pressure Vessel Owners](https://www.tssa.org/boiler-pressure-vessel-owners) |
| Quick-opening door vessel 1 year; ordinary pressure vessel 3 years | [TSSA code adoption document BPV-25-01 R1, 13 May 2026, Table 1](https://www.tssa.org/downloads/bpv-cad-amendment-bpv-25-01-r1-final-13may2026-signed-0) |
| About 14,000 lb on a 60" door at 5 psi | Our arithmetic: π × 30² ≈ 2,827 sq in × 5 psi ≈ 14,137 lb |

## Reviewer notes
- **Business question for Ash: are our own chambers CRN-registered for Ontario?** This post tells buyers to ask every supplier, including us. `electric-curing-chamber.html` advertises a hydraulic pressure test and a Chartered Engineer certificate but doesn't mention a CRN or TSSA. Have the answer ready before this goes live, or hold the PR.
- One TSSA scope-of-services bulletin showed a 2-year interval for quick-opening doors. I used 1 year because the May 2026 code adoption document and TSSA's owner page both show it.
- No source stated how TSSA classifies a retread chamber specifically, so the post tells readers to confirm it.
- The National Board page has two versions that mix up details of the Toronto and Montmagny, Quebec incidents. I used only what the Toronto account supports.

## Article text
A fleet that brings retreading in-house takes on a machine most truck shops have never owned: a pressure vessel big enough to hold a rack of tires, with a door that opens after every cycle. In normal use it is routine equipment. The risk is concentrated in one moment, when someone goes to open that door.

This is a planning guide, not legal or engineering advice. Confirm the requirements for your chamber with Ontario's Technical Standards and Safety Authority (TSSA) before you order.

## Why "almost zero" isn't zero

Pressure acts on every square inch of the door. A 60-inch chamber door has an area of about 2,800 square inches. At just **5 psi**, that is roughly **14,000 pounds of force** pushing outward. On a gauge scaled for curing pressure, 5 psi can look like almost nothing.

The National Board of Boiler and Pressure Vessel Inspectors has published a review of accidents involving quick-opening closures. In one, an operator was killed opening an autoclave that was still venting, with about 5 psi showing on the gauge. The same review lists a vessel used for curing retreaded tires that blew open in Toronto in May 1977. By the Board's account nobody was hurt, but the vessel was badly damaged.

Those are old cases and equipment has improved since. The Board's conclusion still applies: most accidents with these closures come from **improper operation and poor maintenance**.

## What the door system should do

National Board guidance on quick-actuating closures sets out what to look for:

- **No pressure until the door is fully locked.** An interlock should prevent the vessel from being pressurized until the closure is fully engaged.
- **No unlocking until the pressure is gone.** The closure shouldn't release until the vessel is depressurized. At least one safety device should confirm the vessel is at atmospheric pressure first.
- **A warning on manual systems.** Where the mechanism is manual, an audible or visible alarm should signal an attempt to pressurize with the door partly engaged, or to open it under pressure.
- **A pressure gauge the operator can see** from where they work the door.

Ask any chamber supplier, including us, to show you how the door meets each point. "It has a lock ring" describes the lock. It doesn't tell you what stops the lock from being released early.

## What Ontario requires of the owner

Boilers and pressure vessels in Ontario fall under Ontario Regulation 220/01, administered by TSSA. For an owner, three things matter most.

**Design registration.** A pressure vessel can't be manufactured for use in Ontario unless its design is registered with TSSA. Buyers usually meet this as the Canadian Registration Number, or CRN. A test certificate from the factory is useful, but it isn't the same thing as a registered design. Settle this in writing before you order, not when the chamber is on your dock.

**A certificate of inspection.** Owners need a valid certificate for each regulated vessel they operate, and can't run it without one.

**Periodic inspection.** TSSA's code adoption document, most recently amended in May 2026, sets the maximum interval by type of vessel. An ordinary pressure vessel is on a three-year interval. A **pressure vessel fitted with a quick-opening door is on a one-year interval**. If your chamber falls in that class, inspection is an annual event. Ask TSSA to confirm how your specific chamber is classified.

If the vessel is insured under boiler and machinery coverage, the insurer does the inspection. If not, the owner books it with TSSA. TSSA's guidance is to start about 60 days before the certificate expires.

## Build it into the shop

- **Write a door procedure and post it at the chamber.** The core rule from the National Board is that nobody attempts to open the door until they are certain all the pressure has gone.
- **Never rush the vent.** If production is waiting on the chamber, fix the schedule. Our [cure cycle guide](precure-cure-cycle-time-temperature-pressure.html) explains why the cycle takes the time it does.
- **Never bypass an interlock.** A sticking interlock means the chamber is out of service until it is repaired.
- **Inspect the wearing parts.** National Board guidance points to bearing surfaces, gaskets, hinges, lugs and pins. Log what you find.
- **Stop for a leaking door seal.** A leak can be a sign of a worn gasket or a door that isn't seating properly.
- **Plan for the inspection.** Schedule the shutdown and keep casings moving around it. Our post on [turnaround and spare inventory](retread-turnaround-spare-tire-inventory.html) covers the buffer you need.

## Questions to ask before you buy

- Is this chamber's design registered for use in Ontario, and what is the CRN?
- If not, who is responsible for getting it registered, and how long will that take?
- What prevents pressurizing with the door partly locked?
- What prevents unlocking under residual pressure, and how is that device tested?
- Which door parts wear, what are the limits, and are spares stocked?
- What will our insurer or TSSA need to see at the first inspection?

An outside retreader handles all of this out of sight. Running your own line means it becomes your job, and it belongs in the plan next to the equipment cost. It is manageable work: one certificate, a regular inspection and a door procedure that everyone follows. Our [Ontario workplace safety checklist](ontario-in-house-retread-shop-workplace-safety.html) covers guarding, lockout and noise for the rest of the line.
