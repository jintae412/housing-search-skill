# Household profile

<!-- Written by housing-search-copilot during setup. Edit freely; the skill
re-reads this at the start of every conversation. No SSNs, account numbers,
or document contents belong in this file. -->

**Search folder:** ~/housing-search/
**City guide:** references/cities/<city>.md | city-guide.md
**Created:** YYYY-MM-DD · **Last updated:** YYYY-MM-DD

## Household

| Member | Role | Notes (accessibility, pets, constraints) |
|---|---|---|
| Adult 1 | | |
| Adult 2 | | |

**Pets:**
**Car:** yes / no (if yes: parking preference and budget)

## Anchors (per member)

| Member | Anchor (place / landmark) | How often | When (day, time) | Mode | Max acceptable |
|---|---|---|---|---|---|
| Adult 1 | | daily | Mon–Fri 8:30 AM | transit | 45 min |

**Anchor groups:** (e.g., weekday commute = Adult 1 office + Adult 2 campus; weekly event)
**Combine within a group by:** worst-member (default) | weighted (weights: …)

## Budget and unit

- **Target rent:** $ · **Absolute max:** $ · utilities included in these? yes / no
- **Unit type:** (in order of preference)
- **Move-in:** YYYY-MM-DD (flexible ± N weeks?) · **Hard lease-end:** YYYY-MM-DD or none
- **Timing mode:** planning / warm-up / active · **Overrides:** (e.g., "show listings now regardless")
- **Round cadence (active):** every N days · **Scheduled runs:** yes / no

## Dealbreakers (cut before scoring)

-

## Nice-to-haves (add points, never cut)

-

## What would make a place feel right: in their words

> "…"

## Search criteria and weights

<!-- One "Travel" row per anchor group (anchors sharing a purpose, e.g. weekday commute). -->
| Criterion | Level | Kind | Scale (5 → 1) | Weight | Can lift tier? | Cut below |
|---|---|---|---|---|---|---|
| Price | unit | calculated | ≤85% target … over max | 2 | no | over max |
| Safety | area→block | data (source: …) | band edges: … | 2 | no | |
| Travel: weekday commute | unit | calculated | <15 / 15–30 / 31–45 / 46–60 / >60 | 1 | no | per-member max |
| Building | building | lookups | clean … serious violations | 1 | no | |
| Unit features | unit | listing-fact | | 1 | no | |

## Custom criteria

<!-- One block per criterion. See references/setup-interview.md →
custom-criteria framework. -->

### <Name>
- **Definition (their words):** "…"
- **Level:** area / building / unit · **Kind:** places-you-go / people-to-you / listing-fact / judgment
- **Origins or anchors (if calculated), with rough share each:**
- **Scale:** 5 = … · 4 = … · 3 = … · 2 = … · 1 = …
- **Weight:** · **Can lift tier?** · **Cut below:**
- **Household ratings (judgment kinds, by area):**

## Areas

<!-- The approved shortlist lives in areas.md; this records their input to Stage A. -->
- **Want considered:**
- **Excluded (and what would change their mind):**

## Settings

- **Browser use:** allowed / not allowed / not asked yet
- **CSV export each round:** yes / no
- **Network post:** drafted? communities:
- **Affordable lotteries:** include / don't / not applicable

## Rules learned

<!-- Added the same turn a correction happens. Format:
- YYYY-MM-DD: <rule>. Their words: "…". Why: <one line>. -->
