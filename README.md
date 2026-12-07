# Housing Search Copilot

A Claude skill that runs your household's rental search the way a sharp,
local friend would. It learns what the whole household needs, opens every
listing before trusting it, ranks places honestly against *your* criteria,
not just price and bedrooms, and never sends, signs, or pays for anything on
your behalf.

Listing sites filter on price and bedrooms. They can't filter on "both of our
commutes," "where the people we serve actually live," or "a living room that
fits ten people." This does.

---

## What it does

| Step | What happens | How you start it |
|---|---|---|
| **0: City check** | Loads its guide for your city, or researches your city with you and writes one | Automatic |
| **1: Setup** | A short interview in rounds; deeper questions come later when they matter | Automatic on first run |
| **2: Areas** | Scores neighborhoods against your household and your criteria. You approve the shortlist | *"Which neighborhoods should we look at?"* |
| **3: Listings** | Finds listings in approved areas, removes duplicates, checks each is real and available, scores and ranks them, writes each up. **Then stops.** | *"Run a search"* · *"Find us apartments"* |
| **4: After the search** (optional) | Inquiry drafts, viewing checklists, application prep, non-sensitive form filling, lease read-through | *"Draft a message for the Astoria one"* |

It also knows **when** to search: months out it does neighborhood and market
research (listings would be gone by your move-in), and it switches to full
listing rounds about six weeks before move-in. All of that can be overridden.

## What it never does

- Send a message, email, or form to a landlord or broker (it drafts; you send)
- Pay, sign, or agree to anything
- Type or upload your SSN, bank details, pay stubs, tax returns, or ID
- Create accounts or log in for you
- Call something "verified" that it couldn't actually check

If anyone asks you to pay before a viewing and a lease, it stops and flags a
likely scam.

---

## Install

**Claude (claude.ai / desktop / Cowork):**
1. Download `housing-search-copilot.skill` (from Releases), or zip this folder.
2. Go to **Customize → Skills** and upload it.
3. Start a new conversation: *"Help us find an apartment."*

**Claude Code:** copy this folder to `~/.claude/skills/housing-search-copilot/`
(or `.claude/skills/` in a project).

**Other agents that support Agent Skills:** drop the folder into their skills
directory. The skill describes capabilities ("if a browser is available"),
not specific tool names.

Works best with **file access** (so your search folder persists) and a
**browser** (many listing sites block plain page fetching). Without a browser it
still works, but it labels listings it couldn't open as unverified.

---

## Your first run

Have rough answers ready for:
- Who's moving (roles are enough, no names needed), pets, accessibility needs
- Target rent and absolute max
- Unit type, move-in date, any hard lease-end date
- Where each person goes regularly and how they get there
- Dealbreakers

Optional, but this is where it gets good: **custom criteria.** A ministry or
community you serve, a kid's school, a relative you care for, hosting space.
It turns each one into something it can actually score: travel times for
places you go, travel times *for the people who come to you*, facts from the
listing, or your own judgment.

## What it creates

```
~/housing-search/
├── profile.md          your household, criteria, weights, and rules it's learned
├── areas.md            the neighborhood shortlist
├── sources.md          saved searches and management-company sites
├── LISTINGS.md         ledger: contacted, toured, applied, declined, gone, cut
├── listings.csv        optional export for sharing in Sheets/Excel
└── 2027-06-02/         one folder per search round
    ├── _index.md       ranked list, cut list, next steps
    └── Astoria - 31-xx 30th St 3R.md
```

Every correction you give ("stop showing walk-ups above the 3rd floor")
becomes a rule in `profile.md`, so it doesn't make the same mistake twice.

---

## Cities

| City | Guide |
|---|---|
| New York City metro (5 boroughs, Hudson/Bergen NJ, Westchester) | `references/cities/nyc-metro.md` |

For any other city it researches with you first and writes a `city-guide.md`
into your search folder. To add a built-in guide, follow
`references/city-research.md` and open a PR with
`references/cities/<city>.md`.

---

## Repo layout

```
SKILL.md                     the workflow Claude follows
references/
  setup-interview.md         interview rounds + custom-criteria framework
  scoring.md                 dealbreakers, scorecard, tiers
  verification.md            live check, scam check, building history, no-browser mode
  after-the-search.md        optional help after the search
  city-research.md           how to research a new city
  cities/nyc-metro.md        NYC guide (dated; re-checked when stale)
templates/                   blank versions of every file it writes
evals/                       test scenarios + fixtures
```

## Testing

`evals/evals.json` holds scenarios (first run, unknown city, a pay-first scam,
"just send it," no-browser mode, corrections, custom-criteria tier lifts, a
thin market) with expected behaviors. Run each in a fresh conversation with
only this skill loaded and check the transcript and files against the list.

## Credits

Structure inspired by
[job-skill-copilot](https://github.com/abeyang/job-skill-copilot): the
setup-then-search-then-stop flow, verify-before-shortlisting, the ledger,
and turning corrections into rules.

## Disclaimer

Not legal or financial advice. The city guides summarize tenant rules as of
their *Last verified* date. Laws change, so check the linked official sources.

## License

MIT. See [LICENSE](LICENSE).
