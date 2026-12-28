# Maintaining an In-House Retread Line: What to Check Every Cure, Every Week and Every Year

- Slug: `retread-line-maintenance-schedule-in-house-shop`
- Published: 2026-12-28
- Stacked on: `blog/flat-spotted-trailer-tires-brake-skid-retreadable`
- Pillar: C (in-house retreading for fleets)
- Hero: Adobe Stock #381396150 (technician with a wrench at an industrial machine), free tier, licensed through Adobe for creativity, cropped to 1600x900. The machine isn't retread equipment. Canva `generate-image` was tried first this run and failed with the `jobId` output-schema error.

## Duplicate check
No post on `main` or in an open PR covers a maintenance schedule for the line. Existing posts cover envelopes, the cure cycle, compressed air and chamber doors one at a time, and this post links to them.

## Claim → source
From web searches on 2026-12-28. Page fetches are blocked by the network policy, so these rest on search excerpts, not the full pages.

| Claim | Source |
|---|---|
| Envelope pre-cure leak check, hot vacuum line, repair or discard, rotation, storage, weekly curing tube O-ring check | [TRMG RP-01-18, updated 11/2019, hosted by TIA](https://www.tireindustry.org/pub/?id=C65B5B3F-1866-DAAC-99FB-435962C87AB3) |
| Inspect, monitor, maintain and chart; fan and thermostat failures; gauge calibration; annual shutdown and training | [Tire Review, Preventing Chamber Fires](https://www.tirereview.com/retreaders-preventing-chamber-fires/) |
| New thermocouple test after changes to location, piping, fans, ducts, heating elements or curing temperature | [TRMG RP-01-05, Scribd copy](https://www.scribd.com/document/627918839/RP-01-05-Retread-Heat-and-Thermocouple-S-1-3); listed by [TIA](https://www.tireindustry.org/resources/reference-materials/trmg-recommended-practices/) |
| 20 to 30 percent of compressor output lost to leaks at typical sites; under 10 percent achievable | [Natural Resources Canada](https://www.nrcan.gc.ca/energy/products/reference/15122) |
| Stop motion, block parts, lock out controls | [R.R.O. 1990, Reg. 851, ss. 75 and 76](https://www.ontario.ca/laws/regulation/900851) |

## Reviewer notes
- The list of changes that need a new thermocouple test comes from a Scribd copy of TRMG RP-01-05. Please check it against the original.
- The Tire Review article is more than ten years old, and the post says so.
- Table rows marked "Our suggestion", the spare parts list and the one-owner rule are our own reasoning, not sourced findings. Please check them against the manuals for the equipment you sell.
- The Regulation 851 wording is a plain-language summary, not a quote.

## Article text
Running your own retread line means nobody else sets your turnaround time. It also means nobody else fixes the chamber when it stops.

Most fleets already know how to run a maintenance program, because they do it for trucks. A retread line needs the same habit. The published guidance covers more of it than you might expect, and much of it is free to read.

## Start with the envelopes

An envelope holds the tread against the casing while it cures. If it leaks, the cure is at risk. The Tread Rubber and Tire Repair Materials Manufacturers' Group (TRMG) has a recommended practice on envelope and curing tube care. Its main points:

- **Check for leaks before the cure.** Where your system allows, mount the envelope on the tire, connect it to vacuum and look for leaks.
- **Feel the vacuum line during the cure.** A hot line can mean a leaking exhaust valve or a leaking envelope. Check the envelope, coupler and hose when the cycle ends.
- **Keep bad envelopes out of stock.** Repair or discard a damaged envelope before anyone can use it again. Ask the envelope maker which repair material to use.
- **Rotate them.** Let a hot envelope cool before it goes through another cycle.
- **Store them properly.** Keep them off the floor, sorted by size, on racks or in bins with no burrs or rough edges. Keep spares away from light, heat and electric motors.

If you use curing tubes, the same practice says to inspect the O-rings on the vacuum lines weekly, lubricate them with high-temperature silicone grease, and replace them as needed.

You'll need spare envelopes to do any of this. A shop with only just enough can't rotate them or pull one for repair. Our guide to [envelopes and vacuum integrity](curing-envelopes-inner-outer-vacuum-integrity.html) covers the parts in more detail.

## Then the chamber

Tire Review's advice on preventing chamber fires comes down to four habits: inspect, monitor, maintain and chart. The article is more than ten years old, but the points still hold:

- Stopped fan motors and faulty thermostats can lead to a chamber fire.
- Temperature gauges should be calibrated at regular intervals, and thermostats checked.
- Envelopes should be inspected regularly.
- The plant should shut down once a year to maintain the chambers and equipment.
- Employees should be retrained every year.

Charting matters as much as the wrench work. If you record temperature and pressure for every cure, a failing fan or a drifting gauge may show up on paper before it ruins a batch.

## When a repair means a new cure test

This one is easy to miss. TRMG also has a practice on heat and thermocouple studies, which are the tests that show whether each tire position in the chamber gets the cure it needs. A copy of that document calls for a new thermocouple test after a change to any of these:

- The chamber's location
- Piping
- The fan system
- Air ducts
- Heating elements
- The curing temperature

So replacing a heating element is not only a repair. Your old cure times were set on the chamber as it was. Add a line to the repair form: "Does this need a new cure test?" We explain the test in [the precure cure cycle](precure-cure-cycle-time-temperature-pressure.html).

## Air leaks cost you all day

Natural Resources Canada says it isn't unusual for a typical industrial site to lose 20 to 30 percent of its compressor output to leaks. It says finding and fixing leaks can bring that under 10 percent.

On a retread line, air also does safety and quality work, so a leak is more than a power bill. Walk the lines when the shop is quiet and tag what you hear. There's more in [planning compressed air for a retread shop](compressed-air-in-house-retread-shop.html).

## A starting schedule

No single published document we found sets out a full schedule for a retread line. This one combines the guidance above with our own suggestions, which are marked. Your equipment manuals come first wherever they differ.

| When | What to check | Basis |
|---|---|---|
| Every cure | Envelope leak check, vacuum line, temperature and pressure chart | TRMG, Tire Review |
| Every shift | Rasp blades for wear and broken teeth, dust collection running, chamber clear of loose items | Our suggestion |
| Every week | Curing tube O-rings, if you use tubes | TRMG |
| Every month | Air leak walk, chamber fans and door seals, spare parts count | Our suggestion |
| At set intervals | Gauge calibration and thermostat checks | Tire Review; set the interval from your manuals |
| Every year | Planned shutdown for chamber and equipment maintenance, staff retraining | Tire Review |
| After a chamber change | Thermocouple test before normal production | TRMG |

Pressure equipment and dust systems may have their own inspection rules. This table doesn't replace them. See [curing chamber doors and TSSA inspection](curing-chamber-door-safety-tssa-inspection-ontario.html).

## Lock it out first

Ontario's industrial safety regulation allows a machine to be cleaned, oiled, adjusted or repaired only when any motion that could endanger a worker has stopped. Parts that could still move must be blocked. Where starting the machine could endanger someone, the controls must be locked out.

That applies to a two-minute blade change as much as to an annual shutdown.

## Decide what you'll keep on the shelf

A line stops for small parts as easily as big ones. Before you open, ask your supplier three questions about each machine:

- Which parts wear out, and how often?
- Which of them stop production if they fail?
- How long does a replacement take to arrive?

Anything that stops production and takes longer to arrive than you can afford to wait belongs on your shelf. For most shops the list starts with envelopes, rasp blades, seals and gaskets, heating elements, and a spare fan motor or belt.

This is also where a single outside source can hurt you. Ask whether common wear parts can be bought from more than one place before you buy the machine, not after. We cover that in [keeping supplier independence](in-house-retread-line-supplier-independence.html).

## Give one person the job

Checklists fail when they belong to everyone. Name one person who owns the schedule, signs the log and can stop the line when something is wrong. In a small shop it can be part of a technician's job, as long as the hours for it are in the plan.
