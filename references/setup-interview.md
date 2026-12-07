# Setup interview

## Contents
- Before the first question
- Round 1: Essentials
- Round 2: Priorities
- Round 3: Custom criteria (optional)
- The custom-criteria framework
- Just-in-time questions
- Writing profile.md and confirming
- Redoing setup

---

## Before the first question

1. **The search folder and city are already set** (Step 0).
2. **Get realistic defaults to propose.** The city guide lists rent data
   sources rather than numbers (numbers go stale). If web access exists, look
   up current typical rents for likely unit types and areas, and cite the
   month. If not, ask without proposing numbers.
3. **Say what the rounds are for** in one line each, and that Round 3 is
   optional. Then start.

Ask in short rounds. Use a multiple-choice question tool when the platform has
one, with the recommended option first. Where an answer is genuinely theirs to
word, ask free text and quote it verbatim into the profile.

---

## Round 1: Essentials (feeds Stage A and the dealbreaker filter)

1. **The household.** Who's moving: roles, not names ("Adult 1," "Adult 2,"
   "Child, 9," "Roommate," "Parent, uses a wheelchair"). Pets. Anyone who
   needs accessibility features.
2. **Budget.** A **target** rent and an **absolute max**. Ask whether
   utilities are included in those numbers. Propose from current data when
   you have it: "Right now a 1BR in most of these areas lists around X–Y; is
   your max above or below that?"
3. **Unit.** Unit type (studio / 1BR / 2BR+ / room in a share / sublet /
   lease takeover) and the minimum that works. If they're flexible, record
   the order of preference.
4. **Timing.** Move-in date or window, whether it's flexible, and any **hard
   lease-end date** (sets the deadline for the timing modes).
5. **Each member's anchors.** For every member: the places they go regularly
   (work, school, campus, worship, a parent's home, a weekly activity), **how
   often** and **at what times**, and **how they travel** (transit / car /
   bike / walk). Ask for a maximum acceptable travel time per anchor if they
   have one; that becomes a dealbreaker. Addresses or landmarks are enough.
6. **How to combine commutes.** Default: *the worst member's commute counts
   most* (a min-based score); offer *weighted average* if one member's commute
   clearly matters more. Record the choice.
7. **Hard dealbreakers.** Offer common ones to toggle: walk-up above floor N,
   no in-building laundry, pets not allowed, no elevator, ground floor,
   basement unit, tenant-paid broker fee, shared bathroom. Plus anything of
   their own.

After Round 1 there's enough to run Stage A. Offer to stop here and continue
later if they're short on time.

---

## Round 2: Priorities (feeds the scorecard weights and "Why this one")

1. **Weights.** Show the default scorecard criteria (price, safety, each
   anchor group's travel time, building quality, unit features) and ask them
   to rank or weight in plain language ("price matters twice as much as
   safety"). Translate into numeric weights and read them back.
2. **In their own words:** "What would make a place feel right when you
   walk in?" Free text, quoted verbatim. This is the load-bearing answer. It
   shapes *Why this one* and the tie-breaks.
3. **Nice-to-haves**, which add points but never cut: dishwasher, outdoor
   space, light, quiet street, near a park, gym, doorman, parking.
4. **Areas they already have in mind**, and any they want excluded (with the
   reason, and what would change their mind).
5. **Car.** Do they keep one? If yes, parking (street vs garage, cost) becomes
   a criterion, and driving anchors get driving times at realistic hours.

---

## Round 3: Custom criteria (optional)

Open with one question:

> "Is there a community, ministry, or purpose your home needs to serve, or
> anything else a listing site can't filter for? Who's involved, and where
> are they?"

Then break the answer into criteria using the framework below. Also ask about
**unit-level** custom needs that come from the same purpose (e.g., hosting a
group of 10 means a living-room-size criterion).

Examples of what people bring here, to offer if they're stuck: a ministry
or volunteer community they serve; a kid's school or after-school program;
caring for a relative; a faith community; a sports league; hosting guests
often; a home-based business needing a quiet room; a specific cultural
community or grocery access.

---

## The custom-criteria framework

Every custom criterion in `profile.md` is defined by these fields:

| Field | Meaning | Example |
|---|---|---|
| **Name** | Short label | Youth access |
| **Definition** | One line, in the user's words | "How easily the youth we work with can come over after school" |
| **Level** | `area`, `building`, or `unit` | area |
| **Kind** | How it's measured (below) | people-to-you |
| **Scale** | What 1–5 mean, concretely | 5 = <20 min transit from where most of them live … 1 = >60 min |
| **Weight** | Relative to the other criteria | 1.5 |
| **Can lift tier?** | Whether a strong score can raise a listing's tier | yes |
| **Cut below** | Optional dealbreaker threshold | 2 (a score below 2 = cut) |

### Kinds and how each is scored

- **Places-you-go** (calculated). An anchor that isn't one member's (e.g., a
  weekly event location, a central meeting point). Scored from real travel
  time, like any anchor. Record the time of day and mode.
- **People-to-you** (calculated from where *they* are). Ask where the
  people actually live or gather ("mostly south Brooklyn," "students at these
  four campuses"). Store those as **origin points with a rough share each**
  (e.g., 60% / 25% / 15%; equal if unknown). Score from *their* travel time
  to the area/listing, using the rule the user picks (share-weighted
  average, or the share of people within N minutes). If the user later says
  "most of them live near X," offer to update the shares; don't silently
  re-weight.
- **Listing-fact** (read off the listing). Size, layout, floor plan, guest
  policy, elevator, outdoor space. Example: *hosting space*: estimate
  "fits ~N people seated" from square footage, floor plan, and photos; mark
  estimates **inferred** and add "measure the main room" to that listing's
  viewing checklist.
- **Judgment** (only the user truly knows). "Would the people we serve
  want to move here?" "Does this neighborhood help our international
  outreach?" Score at the **area** level only. Draft a rating with a
  one-line reason, mark it **inferred, confirm**, and ask. The user's
  rating always wins and is stored as theirs.

### Rules

- A criterion whose answer wouldn't differ between candidate areas or units
  isn't worth scoring. Say so and drop it.
- Don't let custom criteria silently dominate: show their share of total
  weight when reading the weights back.
- Custom criteria change with the household's situation. Treat edits as
  normal, and re-run Stage A when an area-level criterion changes.

---

## Just-in-time questions

Ask these the first time they matter, not during setup:

| Trigger | Ask |
|---|---|
| First Stage B round | Can I use a browser? (Record the answer; don't re-ask.) Do you want a CSV export each round? |
| First Stage B round | Draft a "we're looking" post for your network? Which communities? |
| Entering Warm-up | Income vs the city's typical income rule; guarantor needed?; credit or rental-history concerns to plan around. **Never ask for SSNs or account numbers.** |
| First scheduled-run opportunity | Want rounds to run automatically on a cadence? |
| Income may qualify for affordable lotteries (city guide says how to tell) | Want lottery applications included as a source? |

---

## Writing profile.md and confirming

Fill [../templates/profile.md](../templates/profile.md). Then show a short
summary: household and anchors, budget, unit, timing mode, dealbreakers,
weights, custom criteria. Ask what's wrong. Fix it, then offer Stage A.

If they answered "whatever you think" to a weight or a dealbreaker, don't
record that as a decision. Offer two concrete options and let them pick.

---

## Redoing setup

Run the relevant round again when they say "redo setup" or their situation
changes: new job location, a new household member, a budget change, a moved
anchor. Update `profile.md`, then say which existing areas and listings the
change affects, and offer to re-run Stage A.
