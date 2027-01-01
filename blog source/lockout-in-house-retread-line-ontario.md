# Lockout on a Retread Line: Making Machines Safe to Work On in Ontario

- Slug: `lockout-in-house-retread-line-ontario`
- Published: 2026-12-31
- Stacked on: `blog/overloaded-axles-casing-retreadability`
- Pillar: C (in-house retreading for fleets)
- Hero: Adobe Stock #435164898 (gloved worker fitting a lockout device and danger tag), free tier, licensed through Adobe for creativity, cropped to 1600x900. Canva `generate-image` was tried first this run and failed with the `jobId` output-schema error.

## Please check before merging
- **Have someone who knows Ontario safety law read this one.** It summarizes sections 42, 75 and 76 of Regulation 851 from search excerpts. We couldn't open the regulation itself.
- **Check the machine table against your own equipment.** The energy sources listed for each station are our reasoning, not a published list.
- **Be ready for the question in the last line.** The post invites buyers to ask about isolation points on any machine. Confirm which of your machines have lockable disconnects.
- The post describes a real Toronto case without naming the company. That company has since closed.
- These points are our advice, not sourced requirements: each person using their own lock, a disconnect within sight, and venting air valves. The emergency stop point is general engineering knowledge, supported by a university rule against using control circuits for lockout.

## Duplicate check
No post on `main` or in open PRs #177 to #182 is about lockout. The workplace safety and maintenance posts mention it briefly, and this one links to both.

## Claim → source
From web searches on 2026-12-31. Page fetches are blocked by the network policy, so these rest on search excerpts, not the full pages.

| Claim | Source |
|---|---|
| Toronto rubber plant case: January 20, 2023, granulator, no off switch on the machine, guilty plea, $55,000 fine, section 75 | [Canadian Occupational Safety](https://www.thesafetymag.com/ca/news/general/rubber-products-manufacturer-fined-55000-for-workplace-injury/534150), [OHS Canada](https://www.ohscanada.com/rubber-products-manufacturer-fined-55000-after-workplace-injury/) |
| Section 42: disconnect, lock out and tag; workers confirm; written procedures | [Ontario alert](https://www.ontario.ca/page/alert-electrical-lockout-using-manual-motor-controllers) |
| Section 75: motion stopped, parts blocked | [Reg. 851](https://www.ontario.ca/laws/regulation/900851), [Ontario equipment blocking alert](https://www.ontario.ca/page/alert-equipment-blocking) |
| Section 76: control switches locked out, other precautions | [Workers Health & Safety Centre](https://www.whsc.on.ca/Files/Resources/Hazard-Resource-Lines/RL_Lockout_V2_Dec-2017.aspx) |
| CSA Z460 is the Canadian standard | [CCOHS](https://ccohs.gc.ca/oshanswers/hsprograms/lockout.html) |
| Retread curing chamber pressurized to 120 psi; the death happened during tire inflation | [New Jersey FACE 01-NJ-108](https://www.nj.gov/health/workplacehealthandsafety/documents/fatal-injuries/01nj108.pdf) |
| 152 deaths, 1982 to 1997: 82%, 11%, 7% | [NIOSH 99-110](https://webarchive.library.unt.edu/web/20090116105535/http://www.cdc.gov/niosh/99-110.html) |
| Lockout steps | [Ontario farm guidance](https://www.ontario.ca/document/health-and-safety-farming-operations/lockout-procedures-farming-operations), [NIOSH 2011-156](https://cdc.gov/niosh/publications/numbered/2011-156.html), [WSCC hazard alert](https://wscc.nt.ca/sites/default/files/documents/Hazard%20Alert%20-%20Electrocution%20in%20the%20Workplace%20-%20EN.pdf) |
| Manual motor controllers need the "suitable as a motor disconnect" marking; contacts can weld | [Ontario alert](https://www.ontario.ca/page/alert-electrical-lockout-using-manual-motor-controllers) |
| Control circuits not to be used for lockout | [University of Waterloo program, March 2026](https://uwaterloo.ca/safety-office/sites/default/files/uploads/documents/hazardous-energy-control-loto-program-mar2026.pdf) |

## Article text
In January 2023, a worker at a Toronto rubber products plant was alone when a machine jammed. It was a granulator, which breaks rubber into small pieces. According to the account published by *Canadian Occupational Safety*, the worker didn't lock the machine out or switch off the power. Instead, they climbed a ladder, tried to clear the blockage with a knife, and were critically injured.

There was no off switch on the machine itself. The control panel was in another area. The company pleaded guilty and was fined $55,000.

It wasn't a retread shop, but the situation will be familiar to anyone who works with rubber machinery: a small problem, a quick fix, and a switch that's a walk away. If you're planning your own retread line, build lockout in from day one.

## What Ontario requires

Lockout means isolating a machine from its energy and putting a lock on it so nobody can turn it back on while someone is working. Most of the rules for a shop are in Regulation 851, the industrial establishments regulation:

- **Section 42** covers electrical work. The power must be disconnected, locked out and tagged. Workers must confirm that's been done before they start, and the employer must have written procedures.
- **Section 75** covers cleaning, oiling, adjusting and repairing. Any motion that could endanger a worker has to be stopped, and parts that could still move must be blocked.
- **Section 76** covers machines that could endanger someone by starting. Control switches must be locked out, along with any other precautions needed.

The Toronto fine was under section 75. The rule covers cleaning and clearing jams, not only major repairs.

This is a summary, not legal advice. Read the current regulation and have your procedures checked by someone qualified. For more detail, the Canadian standard is CSA Z460, *Control of Hazardous Energy*.

## Electricity is only one of the sources

Turning off the breaker doesn't make a retread line safe. Several machines hold energy after the power is off. This table is our own starting point. Your equipment manuals and a walk through your shop should fill in the rest.

| Station | Energy to control | When people get exposed |
|---|---|---|
| [Buffing machine](../buffing-machine.html) | Electricity, a rasp that keeps spinning, compressed air, an inflated casing | Blade changes, clearing buffings |
| [Curing chamber](../electric-curing-chamber.html) | Electricity, air pressure, heat, fan motion | Element, fan and door seal repairs |
| Tire builder | Electricity, compressed air, rotating parts | Roller cleaning and adjustment |
| Extruder gun | Electricity, heat, a turning screw | Clearing cold rubber |
| Dust collector | Electricity, fan motion, trapped dust | Bag changes, clearing blocked ducts |
| Air compressor and tank | Electricity, stored pressure | Drain, valve and hose repairs |
| Hoists and lifts | Electricity or air, gravity | Any work under a raised load |

The chamber deserves extra care. A New Jersey investigation of a death at a truck tire retread plant describes a curing chamber pressurized to 120 psi. (That death happened while inflating a tire, not at the chamber.) At that pressure, "off" and "safe" aren't the same thing. Never work on the door, piping or fittings until the pressure is fully released and a gauge you trust confirms it.

## Where lockouts go wrong

The U.S. research agency NIOSH reviewed 152 deaths linked to hazardous energy between 1982 and 1997. It sorted them by what went wrong:

| What went wrong | Share of deaths |
|---|---|
| Energy wasn't fully shut off, isolated, blocked or released | 82% |
| Energy was shut off, but not locked and tagged | 11% |
| Nobody checked that it was really off before starting | 7% |

The figures are old, but the lesson isn't. Most of these deaths didn't come down to a missing padlock. The energy was still there. Finding every source matters more than buying the lockout kit.

## A basic sequence

Ontario's lockout guidance was written for farms, but its advice carries over: identify every energy source, tell the people affected, isolate, verify, and use a written checklist when the job is complex. Put together with NIOSH's advice, a sequence for one machine looks like this:

1. **Prepare.** Get the written procedure for that machine. Tell everyone who uses it.
2. **Shut down** the normal way.
3. **Isolate every source.** Open the disconnect, close the air valve, block anything that could fall or roll.
4. **Lock and tag** each isolation point.
5. **Release what's stored.** Bleed the air, let the rasp stop, let hot parts cool.
6. **Verify.** Try the start control, read the gauges, and have a qualified person test for voltage where it applies. Return the controls to "off".
7. **Do the work.**
8. **Clear and restart.** Check that people and tools are out, take the locks off, and tell everyone before you start up.

We recommend that each person puts on their own lock and keeps the key.

## A switch that isn't a lockout point

One detail is easy to miss when a machine is installed. Ontario's labour ministry warns that a manual motor controller must not be used as a lockout point unless it's marked "suitable as a motor disconnect". The contacts inside can weld together, so the handle says "off" while power still flows.

Ask your electrician to check this on every machine. An emergency stop isn't a lockout point either. It acts on the control circuit and doesn't isolate the power.

## Design it in while the shop is still on paper

In-house lines have an advantage here. You're choosing the machines and the layout, so you can fix these things before they cost much:

- **Put a lockable disconnect at each machine,** within sight of the person working on it. The Toronto case shows what happens when it isn't handy.
- **Fit a lockable air valve that vents** at each station, so one machine can be made safe without shutting down the shop.
- **Ask suppliers for the isolation points** before you order: where they are, whether they take a lock, and how stored pressure is released.
- **Write one page per machine,** with photos of each isolation point, and post it at the machine.
- **Allow time for it.** If a blade change is planned as a five-minute job with no lockout, people will do it with no lockout.

Do this alongside your [shop layout](in-house-retread-shop-layout-casing-flow.html), your [electrical approvals](electrical-approval-retread-equipment-ontario.html) and your [start-up plan](starting-up-in-house-retread-line-first-weeks.html).

## Train for the small jobs

Your crew will probably lock out for a motor replacement without being told. The risk is in the two-minute jobs: a jam, a dull blade, a loose hose.

List those jobs by name. Practise the lockout for each one during [crew training](training-in-house-retread-crew-ontario.html), and add them to your [maintenance schedule](retread-line-maintenance-schedule-in-house-shop.html). Then watch how they're done on a busy day. If people are skipping steps, find out what makes the right way slow, and fix that.

## Planning a line of your own?

We supply [retreading machinery](../machinery.html), [consumables](../consumables.html) and [components](../components.html) manufacturer-direct, with local Ontario service and one transparent all-in Canadian price. We don't run retread shops. We equip and supply you to run your own. Ask us about the isolation points on any machine before you order.
