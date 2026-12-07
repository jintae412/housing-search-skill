# City guide: New York City metro

**Last verified:** 2026-12-06. Rules and laws below were checked against the
linked official sources on that date. Re-check *Rules and laws* if this date
is more than ~6 months old. Tenant law here changes often.

**Coverage:** the five boroughs (Manhattan, Brooklyn, Queens, Bronx, Staten
Island), plus the commuter belt: Hudson County NJ (Jersey City, Hoboken,
Weehawken, Union City, West New York), Bergen County NJ (Fort Lee,
Edgewater, Cliffside Park, Englewood), and southern Westchester (Yonkers, New
Rochelle, Mount Vernon). NJ and Westchester follow **different laws**. See the
state sections.

## Contents
1. Geography and getting around
2. Listing sources
3. Rules and laws: NYC
4. Rules and laws: New Jersey and Westchester
5. Verification lookups
6. Scam patterns
7. Timing
8. Costs beyond rent
9. Application norms
10. Safety and rent data for scoring
11. Tenant help

---

## 1. Geography and getting around

- **Transit is the default commute mode.** Score travel time door to door
  (walk to station + wait + ride + transfers + walk), at the hour members
  actually travel. Express vs local stops can shift a travel score.
- **Subway lines matter more than distance.** An area 5 miles out on an
  express line can beat one 2 miles out on a single local line. Check
  service changes and weekend reroutes for anchors used on weekends.
- **Crosstown and outer-borough-to-outer-borough trips are slow**
  (e.g., Queens ↔ Brooklyn). Households with anchors in two outer boroughs
  should test those routes specifically.
- **NJ commuter belt:** PATH (Hoboken/JC ↔ Lower and Midtown Manhattan), NY
  Waterway ferries, NJ Transit buses into Port Authority (Bergen County). Bus
  times swing heavily with Lincoln Tunnel / GWB traffic.
- **Driving:** parking is scarce and expensive in most of Manhattan and
  inner Brooklyn/Queens; alternate-side street-cleaning rules apply.
  **Congestion pricing** charges vehicles entering Manhattan south of 60th
  St (peak passenger-car toll was $9 with E-ZPass at launch in Jan 2025;
  [NYC311](https://portal.311.nyc.gov/article/?kanumber=KA-03612)). Include
  it for any driving anchor in that zone. Bridge/tunnel tolls apply to
  NJ ↔ NY trips.

---

## 2. Listing sources

| Priority | Source | Use for | Notes |
|---|---|---|---|
| 1 | **StreetEasy** | Main discovery in NYC; partial NJ | Most complete NYC inventory; filters for area, price, beds, no-fee; price history; days on market. **Often blocks automated fetching**; a real browser works best. Save filtered search URLs in `sources.md`. |
| 1b | Zillow / HotPads / Trulia, RentHop, Apartments.com | Gap-filling and dedupe; better NJ/Westchester coverage | RentHop ranks listings by quality signals; Apartments.com strong on large managed buildings |
| 2 | **Management-company sites** | Large rental buildings in approved areas | Most reliable status and fees; often no broker. Record confirmed ones in `sources.md` |
| 3 | **Leasebreak** | Lease takeovers and short-term leases | Often below market and flexible dates |
| 3 | **Listings Project**, SpareRoom, Roomies | Rooms, sublets, shares | Check sublet legality: the tenant usually needs landlord consent |
| 3 | **NYC Housing Connect** ([housingconnect.nyc.gov](https://housingconnect.nyc.gov)) | Income-restricted affordable lotteries | Only if household income may fall in a lottery's band. Long timelines; apply broadly |
| 4 | Craigslist, Facebook Marketplace & groups | Leads only | Highest scam risk; full Level 2 check on everything. Facebook requires the user's own login |
| 5 | **Network** | Church, ministry, school, work, alumni, neighborhood groups | Some units change hands before they're ever listed. Draft a "we're looking" post |

---

## 3. Rules and laws: NYC

| Rule | What it means for the search | Source |
|---|---|---|
| **FARE Act** (Local Law 119 of 2024), effective June 11, 2025 | Landlords can't pass their broker's fee to tenants. A broker who lists with the landlord's permission works for the landlord, so the **tenant doesn't pay that fee**. A tenant pays only a broker *they* hired. Landlords must **disclose all tenant-paid fees** in listings and before signing. A listing charging a tenant broker fee is a red flag; verify which side hired the broker. | [DCWP FAQ](https://www.nyc.gov/assets/dca/downloads/pdf/about/FAQ-Broker-Fees.pdf), [Rent Guidelines Board](https://rentguidelinesboard.cityofnewyork.us/resources/apartment-hunting/broker-info/) |
| **Application / screening fees** (NY RPL §238-a) | No application fees; background/credit check fee is capped at the **lesser of actual cost or $20**, and must be waived if the applicant provides a check from the past 30 days | [NY Assembly tenant guide](https://nyassembly.gov/write/upload/req/tenants_rights_nys.pdf), [NYC Tenants Bill of Rights](https://comptroller.nyc.gov/reports/nyc-tenants-bill-of-rights/) |
| **Security deposit** (HSTPA 2019) | **Max one month's rent**; returned with an itemized statement within 14 days of move-out | [NY AG: Changes in NYS rent law](https://ag.ny.gov/sites/default/files/changes-in-nys-rent-law.pdf) |
| **Late fees** | Only after rent is 5+ days late; capped at $50 or 5% of monthly rent, whichever is less | NY AG guide above |
| **Bedbug disclosure** | Vacancy leases must include the building's bedbug history (form DBB-N) | [HCR](https://hcr.ny.gov/leases), [HPD bedbugs](https://www.nyc.gov/site/hpd/services-and-information/bedbugs.page) |
| **Flood disclosure** (RPL §231-b), effective June 21, 2023 | Every residential lease must disclose flood history and current flood-zone risk | [HCR notice](https://hcr.ny.gov/system/files/documents/2023/08/2023-c-4-new-york-state-real-property-law-section-231-b-compliance.pdf) |
| **Rent stabilization** | Roughly a million NYC apartments (a large share of all rentals) are rent-stabilized; increases are set annually by the Rent Guidelines Board. A unit's **current tenant** can request its rent history from DHCR (applicants can't) | [HCR rent history request](https://portal.hcr.ny.gov/app/ask), [NYC rent stabilization](https://www.nyc.gov/site/mayorspeu/programs/rent-stabilization.page) |
| **Good Cause Eviction** (2024) | Covers many unregulated units; sets a "local rent standard" for reasonable renewal increases and limits no-cause non-renewals | [NYC Good Cause](https://www.nyc.gov/content/tenantprotection/pages/good-cause-eviction) |
| **Fair Chance Housing** (Local Law 24), effective Jan 1, 2025 | Most providers can't consider criminal history except in limited cases and only after a conditional offer | [HCR summary](https://hcr.ny.gov/system/files/documents/2025/03/2025-b-3-new-york-city-fair-chance-housing-law-local-law-24.pdf) |
| **Source of income** | Discrimination based on lawful income source (vouchers, benefits) is illegal in NYC and NYS. For voucher holders, income requirements generally may apply only to the tenant's share of rent | NYC Human Rights Law / NYC Commission on Human Rights |

---

## 4. Rules and laws: New Jersey and Westchester

**New Jersey (Hudson / Bergen):**
- **Security deposit max 1.5 months' rent**; returned within 30 days
  ([NJ DCA Security Deposit Law](https://www.nj.gov/dca/codes/publications/pdf_lti/sdepsit_law.pdf)).
- **Rent control is municipal.** Jersey City and Hoboken have rent-control /
  rent-leveling ordinances; many towns don't. Check the
  [NJ DCA rent control survey](https://nj.gov/dca/home/misc/Rent_Control_Survey.xlsx)
  and the city's own office (e.g.,
  [Jersey City Landlord/Tenant Relations](https://www.jerseycitynj.gov/cms/one.aspx?pageId=9290189)).
- Broker-fee and application-fee norms differ from NYC. **The FARE Act
  doesn't apply.** Ask who pays any broker fee before viewing.
- Tenant handbook: [NJ DCA Truth in Renting](https://www.nj.gov/dca/codes/publications/pdf_lti/t_i_r.pdf).

**Westchester:** NYS statewide rules (application fee cap, one-month deposit,
flood disclosure) apply; FARE Act and NYC-only laws don't. Some
municipalities have rent stabilization (ETPA) for older buildings. Verify per
town.

---

## 5. Verification lookups

| Check | Tool |
|---|---|
| Housing code violations, complaints, registration | [HPD Online](https://hpdonline.nyc.gov) |
| Building permits, DOB violations, illegal conversions | NYC DOB (BIS / DOB NOW) |
| Landlord portfolio and track record | [Who Owns What (JustFix)](https://whoownswhat.justfix.org) |
| NY broker / salesperson license | [NY DOS licensee search](https://appext20.dos.ny.gov/lcns_public/lic_name_search_frm/bus_name_search_frm) |
| Rent-stabilized building? | Rent Guidelines Board's published rent-stabilized building lists (by borough); a stabilized vacancy lease must include a DHCR lease rider |
| Rent-stabilization history | [DHCR request](https://portal.hcr.ny.gov/app/ask) (mailed to the unit, ~20 business days, so mainly useful after moving in) |
| Flood risk | [FloodHelpNY](https://www.floodhelpny.org), NYC Flood Hazard Mapper |
| Tenant reviews | Openigloo, StreetEasy building pages, Google reviews of the management company |
| Street-level check | Google Street View; compare facade, windows, entry with listing photos |
| Complaints history | NYC 311 service-request data |

NJ: municipal code-enforcement offices; NJ Real Estate Commission licensee
search for brokers.

---

## 6. Scam patterns

Per [NYC DCWP](https://www.nyc.gov/site/dca/consumers/10-worst-everyday-scams.page)
and common reports:
- **Fake agent / copied listing:** someone copies a real listing's photos at
  a lower price and asks for a deposit to "hold" it before a viewing.
- **"I'm out of the country"** owner who'll mail keys after payment.
- **Bait listings:** a real-looking, underpriced unit that's "just rented"
  when you call, followed by pricier alternatives (often with a fee).
- **Illegal fees after FARE:** "application fee" over $20, a broker fee for
  a landlord-hired broker, or fees renamed ("admin," "move-in," "processing").
- **Illegal units:** basement or cellar units without a legal certificate of
  occupancy, or illegally subdivided apartments. Safety risk (fire, flooding)
  and little tenant protection.
- **Payment by Zelle/wire/crypto/gift card/cash** to an individual.

---

## 7. Timing

- Most listings are posted **2–6 weeks before availability**; well-priced
  units often go within days. Active mode should start ~6 weeks out.
- **Peak season is roughly May–September** (students, new grads, relocations):
  most inventory, most competition, highest rents.
- **November–February** is slower: fewer listings, more room to negotiate,
  more concessions (e.g., a free month in larger buildings). Net-effective
  rent ≠ gross rent; score on what they'll actually pay.
- Lease-takeover and sublet inventory spikes around semester ends.

---

## 8. Costs beyond rent

- **Utilities:** electric (Con Edison in most of NYC; PSEG Long Island in the
  Rockaways; PSE&G in most of NJ) and
  internet are usually tenant-paid; heat and hot water are often included in
  older buildings, not in newer ones with in-unit systems. Gas varies.
- **Renter's insurance:** often required by large buildings.
- **Moving:** stair carry and elevator reservations add cost in walk-ups and
  big buildings; some buildings require a mover's insurance certificate.
- **Laundry:** in-unit vs building vs laundromat changes weekly time and cost.
- **Transit:** OMNY fare cap; PATH and NJ Transit are separate fares.
- **Parking:** garage spots in desirable areas cost a lot; street parking
  means alternate-side moves.

---

## 9. Application norms

- **Income rule:** most landlords want annual income ≥ **40× monthly rent**;
  guarantors usually ≥ **80×**. These are customs, not laws (and see the
  voucher rule in §3).
- **Guarantors:** personal (often must live in the tri-state area) or
  institutional services (e.g., TheGuarantors, Insurent, Leap) for a fee.
- **Documents commonly requested:** photo ID, recent pay stubs or offer
  letter, employer verification letter, recent bank statements, last year's
  tax return, landlord reference. **The skill lists these; the household
  handles the documents.**
- Many buildings take the first complete qualified application, so speed
  beats polish.

---

## 10. Safety and rent data for scoring

- **Safety:** NYPD [CompStat 2.0](https://compstat.nypdonline.org) (precinct
  data), [NYC Crime Map](https://maps.nyc.gov/crime). Third-party
  neighborhood safety indexes exist; if you use one, record its method and
  keep using the same source for every area. Map onto 1–5 bands and write the
  band edges into `profile.md` so rounds are comparable.
- **Rent levels:** StreetEasy rental reports and its data dashboard (medians
  by area and unit type); third-party rent heat maps. Use the household's
  unit type, not the overall median, and note the month of the data.
- Area averages hide a lot of variation within the area; re-score at the
  listing level in Stage B.

---

## 11. Tenant help

- **Mayor's Office to Protect Tenants** / **NYC 311** (call 311, ask for the
  Tenant Helpline)
- **Met Council on Housing** tenant rights hotline
- **Housing Court Answers**
- **DCWP** for FARE Act / broker-fee complaints
- **NY Attorney General** tenant guides
- NJ: **NJ DCA Landlord-Tenant Information Service**; municipal rent-leveling
  offices
