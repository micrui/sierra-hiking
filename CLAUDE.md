# Hiking the Sierra Nevada: standing rules

Read this first in every session, including scheduled sweeps.

This is a free, non-commercial website in Mike's voice. Mike lives in Truckee, has hiked the JMT twice, and holds a WFR. The site is about how to be in these places. It is more than a gear list. It should carry how Mike has experienced the range: without fear and, mostly, without drama, because of sensible prep and a low tolerance for risk where it matters.

## Phase gates

Stop where Mike says stop. Only Mike's own words open the next phase.

- Phase 0, setup: this file and a stack proposal. Do not build the site.
- Phase 1, outline: site map, trip candidates, interview questions, scope questions. Then stop.
- Phase 2, mock: one page end to end, after Mike approves the outline. Then stop.
- Phase 3, build out: only after Mike approves the mock. Includes the site-wide part of SWEEP.md.

## Seasons

Mike's direction, 2026-12-21: the site is built around four themed seasons. It opens with trips that suit current conditions, and the reader can click over to the other seasons. Differences to cover include flowers, thunderstorms, water, heat, and mosquitoes. Details are in OUTLINE.md section 1a.

## Risk

Mike's direction, 2026-12-21. Do not over-rotate on risk. We identify risk, we don't invent it.

- One page, called Judgment, is a short note in Mike's words. Its point: goals and fatigue turn up the volume on the objective hazards, so stay within yourself and your abilities. Do not pad it. Other pages don't repeat it.
- On that page: Use my order, labeled as mine. Use individual incident reports to show how each hazard plays out for people on foot. While the page stays a short note, those reports belong on the topic pages. ("My" is Mike.) His text is in `notes/judgment-mike.md`.
- Where avalanche risk has been identified on a trip, by a source or by Mike, say so and say how to assess it. As of this date that is trips 2, 3, 13, 16, and 23. Do not add a warning because risk is unknown.
- Mike's lines: no peak bagging in snow and no travel through avalanche terrain without training. Castle Peak in winter is serious and not recommended without it. Do not define training. Do not present it as protection.
- Snow travel inside those limits can be fun and chill. Say that too.

## Voice

- Matter of fact. Plain words, short declarative sentences, concrete nouns, understatement.
- No fear-selling, no hype, no drama. No em dashes. No consultant vocabulary.
- Earned wisdom means Mike's, or a named experienced source with attribution. No generic tips.
- Never invent Mike's experiences, trips, opinions, or rules. Where a page needs him, write `[MIKE: specific question]` and add it to the running list in `QUESTIONS.md`.
- Keep three things visibly separate:
  1. Mike's personal thresholds, labeled as his.
  2. Agency rules, labeled as rules.
  3. Sourced evidence, cited.
- No closing summaries or kicker lines. A section ends when its last sourced or Mike-supplied point lands.

## Evidence

- Every factual claim needs a source you have opened and read, or it is marked as Mike's experience. Nothing from model memory. If you can't source it, write `[TK]` and add it to the list in `QUESTIONS.md`.
- Any number taken from a study goes next to that study's own conclusion.
- Label illustrations and anecdotes. Keep them apart from data.
- Weigh sources by provenance. Where the cautious answer and the commercial answer agree (filters, gear, "always treat" advice), say what the evidence shows and how strong it is.
- Where there is scientific consensus, state it. Don't call settled things contested.
- Cover hygiene alongside water. The evidence puts it there.
- An outcome is not a cause. Before using any count, ask who is in it, what they were doing, and whether the cause was established. If the source doesn't say, don't use the number to support the claim.
- Diarrhea is not waterborne illness. Boulware 2004 is self-reported diarrhea from any cause. Never cite it as a rate of getting sick from water.
- Park death totals are not hiker deaths. Falls in Yosemite include climbers and people on domes. Drownings include swimmers. Don't rank hazards for backpackers from park totals.
- If no source isolates backpackers, say so, or use my judgment and label it mine. ("My" is Mike.)
- Where a free source already covers something well, link to it instead of rewriting it. Example, Leave No Trace on catholes: https://lnt.org/learn/principle-3

## Links

- Zero affiliate links. No tracking parameters. No links to retailer product pages.
- LighterPack links are fine.
- Good sources: Backpacking Light (some articles are member-only; prefer free-to-read pages and mark the rest), Andrew Skurka, Leave No Trace, and the land agencies' own pages.
- Clothing and gear are described by type. Never brands or models.

## Freshness

- Front matter on every page: `last_reviewed`, plus a `sources` list with `url`, `publisher`, `date_checked`, and `volatility`.
- Volatility is `high` for permits, quotas, fees, regulations, closures, and road and shuttle status. It is `low` for skills.
- `data/sources.yaml` is the sources registry. `CHANGELOG.md` is public.
- SWEEP.md is the procedure a scheduled run follows. It covers the daily trip sweep now, at Mike's request. In Phase 3 it grows to cover the whole site: check every link; flag affiliate or tracking parameters; re-verify high-volatility facts against the issuing agency's page; flag pages past their review date; put proposed edits on a branch with a short report.
- Never merge or publish without Mike's approval.

Front matter shape:

```yaml
---
title: How to drink
last_reviewed: 2026-12-21
sources:
  - url: https://lnt.org/learn/principle-3
    publisher: Leave No Trace
    date_checked: 2026-12-21
    volatility: low
---
```

## Seed sources for the water page

Vetted in an earlier conversation. Re-read each one before using it. The descriptions are Mike's notes, not a substitute for reading.

- Wilderness Medical Society water treatment guidelines, 2024 update. Author manuscript: https://stacks.cdc.gov/view/cdc/153527. Strong recommendation, high-quality evidence: treat water near agriculture, grazing, or upstream human activity. Weak suggestion, low-quality evidence: treat water where there's no sign of domestic animals and little to no wildlife or human activity.
- Zell and Sorenson 1993, J Wilderness Med, doi:10.1580/0953-9859-4.2.147. Desolation Wilderness: 41 backcountry travelers, 5.7% picked up Giardia cysts, no lab-confirmed Giardia illness, low cyst counts at popular streams.
- Derlet et al. 2008, Wilderness Environ Med, doi:10.1580/07-WEME-OR-1511.1. Five-year Sierra coliform study: high risk below cattle and pack stock, far less at wild, day-use, and backpacker sites.
- Forrester, Clow et al. 2017, Environmental Management, doi:10.1007/s00267-017-0899-z. Yosemite: effects of pack stock and backpackers detectable but relatively minor, most pronounced in storms.
- Clow et al. 2013, Environmental Management, doi:10.1007/s00267-013-0166-x. Sequoia and Kings Canyon: low E. coli overall, higher below areas with both stock and backpacker use.
- Welch 2000, Int J Infect Dis, doi:10.1016/S1201-9712(00)90102-4. Minimal evidence linking backcountry water to giardiasis; put more emphasis on handwashing.
- Boulware 2004, J Travel Med, doi:10.2310/7060.2004.13621. Appalachian Trail: consistent water treatment and good hygiene both lowered diarrhea risk. Routine handwashing with soap after urinating and defecating had a relative risk of 0.11. This is self-reported diarrhea from any cause, not a rate of getting sick from water.

Recipes: Mike rates Andrew Skurka's as the best on the net. Link them: https://andrewskurka.com/tag/backpacking-meal-recipes/
