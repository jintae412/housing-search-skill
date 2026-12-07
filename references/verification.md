# Verification

## Contents
- Why this step matters most
- Level 1: Live check
- Level 2: Scam check
- Level 3: Building history
- How dead and fake listings look
- No-browser fallback
- The Verified line
- Delegated research

---

## Why this step matters most

Listings stay up after units rent. Brokers post "bait" units to collect leads.
Scammers copy real listings at lower prices. A shortlist that includes any of
these costs the household an evening, sometimes money, and the credibility
that makes the rest of the list worth reading.

**A listing gets a file only after clearing Levels 1 and 2**, except that a
listing that couldn't be opened live or hides its address, with no scam
signal, gets a **Questionable** file with an `UNVERIFIED` line. Level 3 runs
on every listing that gets a file. A hard scam signal is enough to cut even
when the listing was never opened (e.g., the user forwards the message).

---

## Level 1: Live check

Open the listing's own page **in this round**, and read off it:

- Status shows available (not "rented," "in contract," "off market,"
  "no longer available")
- Rent, as displayed
- Fees, as displayed (and any fee disclosure the city requires)
- Available / move-in date
- Address or cross streets, unit number if shown
- Listed-by: owner, management company, or broker (and the broker's name/firm)

Prefer the management company's own page when one exists: it's the most
reliable source for status and fees. If a listing link fails, search the
source site and the management company's site for the same address before
concluding it's gone; listings get relisted under new URLs.

Don't count as live: search-result snippets, aggregator cards, cached pages,
screenshots someone sent, or a subagent's summary.

---

## Level 2: Scam check

Run every item. Any **hard** signal → cut as likely scam, with the signal
named. Two or more **soft** signals → Questionable at best, and the inquiry
draft probes them.

**Hard signals (cut):**
- Money requested before an in-person (or verified live video) viewing:
  a deposit "to hold," "keys mailed after payment"
- Payment by Zelle, wire, gift card, crypto, or cash to an individual
- Any fee or deposit above the city's legal limits (city guide)
- "Landlord is abroad/away," "can't show it, but you can drive by"
- The same photos appear on another listing at a different address or a much
  higher price (reverse image search when anything else looks off)
- Address doesn't exist, or Street View shows a clearly different building
  than the photos
- Broker claims a license the official lookup doesn't show (in cities that
  license brokers)

**Soft signals (probe):**
- Rent more than ~20% under the area's typical rent for that unit type with
  no stated reason
- Hidden address on a non-broker listing
- Contact only by text or an off-platform messenger; refuses phone calls
- Pressure to decide today; "many applicants"
- Listing text copied from elsewhere, odd grammar, generic photos
- A fee that may be illegal in this city (check the city guide)

**Hidden address:** check what you can (cross streets, building photos,
broker license), mark the rest not checked, and file it as Questionable.

**Tools:** Street View and reverse image search (Google Lens, TinEye) need a
browser. Without one, mark those checks **not checked**; never imply them.

**Also check:**
- The building looks like the photos (Street View, the building's own site)
- The unit type is legal for residential use when the city guide flags
  illegal conversions (e.g., unpermitted basement units are a safety risk)

---

## Level 3: Building history

Use the lookups listed in the city guide. Typical checks:

| Check | Looking for |
|---|---|
| Housing code violations / complaints | Open heat/hot water, pest, mold, lead, structural violations, and how fast they close |
| Landlord portfolio | Same owner's other buildings: pattern of violations, lawsuits, evictions |
| Tenant reviews | Recurring complaints: heat, repairs, deposits, management responsiveness |
| Regulated-rent status | Whether the unit may be rent-regulated (affects future increases) |
| Flood risk / history | Flood zone, past flooding; required disclosures |
| Required disclosures | Whatever the city mandates (e.g., bedbug history) |

Results feed the **Building** score. If the lookups couldn't be run, the
listing is Questionable (building history unchecked). **Cut outright** for: multiple open
serious violations (heat, pests, structural) or a landlord whose portfolio
shows a clear pattern of them. Otherwise, note findings in the listing file
under *Building history* with the source and date checked.

---

## How dead and fake listings look

- Status label changes to rented / off market, but the page stays up
- The URL redirects to a search results page or the site's home page
- Price or photos changed since the last round (re-verify, don't assume)
- The same unit reappears under a different broker with a fee added
- A listing with no activity for a long time on a site that shows days on
  market: treat as stale until the inquiry confirms it

---

## No-browser fallback

When there's no browser (the household declined, or the platform lacks one):

1. Use page fetching and web search. **Many listing sites block plain
   fetching** or render with JavaScript; record which sources were
   unreachable in the round's `_index.md`.
2. Run what still works: address existence via search or a geocoder,
   broker license lookups, building-history lookups. Street View and reverse
   image search usually need a browser: mark them **not checked**.
3. Label every listing that couldn't be opened live:
   `**Verified:** UNVERIFIED: not opened live this round (<reason>)`.
   These are **Questionable** until checked (by you, or by the user saying
   they opened it today).
4. Give the user a 30-second check for each unverified listing: open the
   link, confirm "available," confirm rent and fees match, glance at the
   address on a map.
5. Never write "verified," "live," or "available" for something that wasn't
   checked, in the file or in chat.

---

## The Verified line

Every listing file has exactly one, stating what was and wasn't checked:

```
**Verified:** Live on <source> as of <YYYY-MM-DD> · scam check passed ·
building history checked (<sources>) · fees: <as shown / not shown>
```

or

```
**Verified:** UNVERIFIED: <source> blocked fetching · scam check partial
(address + license OK; photos not checked) · building history checked
```

---

## Delegated research

When subagents gather listings, their caveats are instructions, not
footnotes. "Page blocked," "price only seen on an aggregator," "couldn't find
unit number" are exactly the claims to go check before writing anything up.
Passing findings through while ignoring caveats is how phantom listings reach
a shortlist.
