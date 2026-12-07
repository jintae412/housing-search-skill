# Scoring and tiers

## Contents
- The four layers
- Default scorecard criteria
- Scales
- Combining commutes and anchor groups
- Weights and the weighted score
- Tiers
- Unknowns force Questionable
- Custom-criteria lifts
- Area scoring vs listing scoring
- Worked example

---

## The four layers

1. **Dealbreakers cut.** Applied first. A cut listing gets no score, only a
   line in the cut list naming the dealbreaker it hit.
2. **Scorecard.** Every criterion scored 1–5 with the profile's weights.
3. **Tier.** The headline: Strong / Good / Stretch / Questionable.
4. **Overrides.** Unknowns force Questionable; allowed custom criteria can
   lift a tier, with a written reason.

The scorecard explains the tier. The tier is what the household triages on.
Neither is a tally to maximize; a listing can be excellent while missing one
criterion.

---

## Default scorecard criteria

| Criterion | Level | Measured from |
|---|---|---|
| **Price** | unit | Monthly cost compared like-for-like with the profile's budget (see below) |
| **Safety** | area → block | City safety data for the area; adjust for the block only when finer data exists, otherwise use the area band and say so |
| **Travel: <anchor group>** | unit | Real travel time from the exact address to the anchors in that group, at the time and by the mode in the profile |
| **Building** | building | Verification Level 3 findings |
| **Unit features** | unit | Must-haves met and nice-to-haves present |
| **Custom criteria** | per definition | See setup-interview.md → custom-criteria framework |

Drop any default the household says doesn't matter. Add one row per custom
criterion.

**Price, like-for-like:** if the profile's budget *includes* utilities, add
estimated utilities to rents that exclude them; if it *excludes* utilities,
compare rent alone. Add any recurring required fees. Where a concession
exists (e.g., one month free), score on **net-effective** rent but show the
gross rent too; renewals are usually priced off the gross.

**How to measure:**
- **Travel time:** use a directions or maps tool, or a transit trip
  planner in a browser, at the profile's day and time. Without one,
  estimate from known lines and walking distance and mark the number
  **estimate**.
- **Safety:** the city guide names the data source; the profile records
  the band edges.
- Anything not measured directly is marked **inferred**; anything seen at a
  viewing is marked **observed**.

---

## Scales

Write the concrete meaning of each step into `profile.md` during setup so
scores stay comparable across rounds. Defaults to propose:

**Price** (relative to the profile, not the market):
| 5 | 4 | 3 | 2 | 1 |
|---|---|---|---|---|
| ≤ 85% of target | 86–100% of target | target → midpoint of target–max | midpoint → max | over max (cut) |

**Travel time** (per anchor):
| 5 | 4 | 3 | 2 | 1 |
|---|---|---|---|---|
| < 15 min | 15–30 | 31–45 | 46–60 | > 60 |

A member's **max acceptable** time is a dealbreaker (cut). A commute within
the max that scores 2 or less is a **long commute**: a soft spot, not a cut.
For driving anchors, route at the real departure time and score the middle of
the estimate range.

**Safety:** map the source's index or crime rate onto five bands; record the
band edges so every area is scored the same way.

**Building:** 5 = clean record, responsive landlord · 3 = some open
violations, mixed reviews · 1 = serious open violations (usually a cut
instead; see verification.md).

---

## Combining commutes and anchor groups

An **anchor group** is a set of anchors that share a purpose and are scored
in one row, e.g., "Travel: weekday commute" covering Adult 1's office and
Adult 2's campus. Each group has its own weight. Trips with very different
frequencies (daily vs weekly) go in separate groups.

Within a group, use the rule recorded in `profile.md`:
- **Worst-member (default):** the group's score is the *lowest* member's
  score. Protects whoever has the hardest trip.
- **Weighted:** each member's anchor carries its own weight within the group.

Always show each member's actual minutes in the listing file, not just the
combined score. "Adult 1: 22 min, Adult 2: 51 min" is the line they'll
discuss.

---

## Weights and the weighted score

`weighted score = Σ(score × weight) ÷ Σ(5 × weight)`, shown as a percentage.

A criterion that couldn't be scored shows **—** and is left out of both
sums; say which rows are missing next to the percentage. A missing row
usually means an unknown, so the listing is Questionable anyway.

**Safety band edges:** set them in Stage A from the city guide's safety
source and record them in `profile.md`. If none are recorded yet, set them
the first time safety is scored and tell the household.

When the household states weights in words, translate and read back:
"price ×2, safety ×2, commute ×1, building ×1, youth access ×1.5. That puts
custom criteria at 20% of the total. Right?"

---

## Tiers

**Order (for sorting and lifts): Strong > Good > Stretch > Questionable.**
Sort by tier, then by weighted score within a tier.

Defaults, overridable in `profile.md`:

| Tier | Weighted score | Also required |
|---|---|---|
| **Strong** | ≥ 80% | No unknowns; rent at or under target; no criterion below 3; no long commute. *Contact this week.* |
| **Good** | ≥ 65% | Passes everything for Strong except **one** soft spot, which is named (slightly over target, one long commute, an older building) |
| **Stretch** | < 65%, or more than one soft spot, or outside the approved areas | A real compromise that might still be worth it. Name it in the first line. |
| **Questionable** | any | Overrides everything above when an unknown applies (next section) or a scam signal is inconclusive |

---

## Unknowns force Questionable

A listing is **Questionable until resolved** if any of these are true, and
its draft inquiry asks about each one:

- Address or cross streets hidden
- Fees not stated, unclear, or possibly illegal in this city
- No interior photos, or photos that look like a different unit
- Not verified live this round (and not confirmed by the user today)
- Availability date missing or vague
- Building history couldn't be checked
- Any fact needed to apply a dealbreaker is missing (floor of a walk-up,
  pet policy for a household with pets)

Never guess a missing fact. Look on the management company's own page first;
if it's there, say where it came from.

---

## Custom-criteria lifts

Allowed lifts: **Good → Strong** and **Stretch → Good**. No others.

Only for criteria marked **Can lift tier? yes** in the profile, and only when:
- that criterion scores 5 (or the profile's stated threshold);
- rent is within the max and every commute is within its member's max;
- no unknown applies: **a lift never overrides Questionable**.

A lift can override the score band and one soft spot. It can't override
dealbreakers or unknowns. Write one line: "Lifted to Strong: 10 min from
where most of the youth live; numbers alone say Good."

The reverse also applies: if a listing scores well on numbers but a heavily
weighted custom criterion is 1–2, say so in *Watch out for*.

---

## Area scoring vs listing scoring

- **Areas (Stage A):** typical rent for their unit type, area safety, travel
  from the area's main transit hub, and every area-level custom criterion.
- **Listings (Stage B):** recompute everything address-specific: actual
  rent and fees, exact travel times including the walk to the station, the
  block where data allows, building, unit features, unit-level custom
  criteria, **and calculated custom criteria (places-you-go, people-to-you)
  from the exact address**. Only **judgment** custom criteria carry over
  unchanged from the area score.

A listing can beat or trail its area. When it differs by a tier or more, say
why ("5-min walk to an express stop; the area score assumed 15").

---

## Worked example

Profile: target $3,200, max $3,600, budget excludes utilities; two adults
(max commute 60 min each); worst-member rule. Weights: price 2, safety 2,
weekday commute 1, weekly event 1, building 1, hosting space 1 (can lift:
no).

| Criterion | Fact | Score | Weight |
|---|---|---|---|
| Price | $3,150, no fees, heat incl. | 4 | 2 |
| Safety | Area band 4 (no finer block data) | 4 | 2 |
| Travel: weekday commute | Adult 1: 28 min · Adult 2: 47 min → worst | 2 | 1 |
| Travel: weekly event | Car, Sat 9 AM: 30–45 min → 38 | 3 | 1 |
| Building | 2 open minor violations, decent reviews | 3 | 1 |
| Hosting space | ~240 sq ft living room, fits ~10 (inferred) | 4 | 1 |

Weighted: (8 + 8 + 2 + 3 + 3 + 4) ÷ 40 = **70%**. Tier: **Good**, with one
soft spot: Adult 2's 47-minute commute, within the 60-minute max but scoring
2. Not Strong: under 80%, and a long commute.
