# Google Ads: Men's Health, testosterone (Search), Dec 8, 2026 · not built, hold until the men's page is live

A build sheet for whoever pushes this live, in the same shape as the IV iron sheet (`GOOGLE-ADS-IRON.md`). **Nothing is built in the account and nothing is live.** It goes with the Meta set (`LAUNCH-MENS.md`).

The campaign has four ad groups, ranked by how close the searcher is to booking. **Three go on at launch (MHG1, MHG2, MHG3). MHG4 is written and starts paused.**

| | Ad group | The searcher | At launch |
|---|---|---|---|
| 1 | MHG1 TRT in Barrie | has decided he wants treatment | On |
| 2 | MHG2 testosterone test | wants a number | On |
| 3 | MHG3 men's health clinic | wants a clinic nearby, need not yet named | On |
| 4 | MHG4 low testosterone signs | is reading, not booking | Paused |

- **How many ads:** one responsive search ad per ad group, so three ads live. Each ad holds 15 headlines and 4 descriptions that Google mixes per search, so the variations sit inside the ad. Google allows up to three ads per ad group; at Barrie's volume a second ad splits a handful of clicks a day and neither learns.
- **Dec 8, later (Peter):** description 1 in MHG1, MHG3 and MHG4 is his line, word for word; MHG2 he okayed as shown. The headline "Full Check: $295 + HST" became "Men's Health Checkup" in MHG2, MHG3 and MHG4 at his word; the price stays in the descriptions and in MHG1's "First Check: $295 + HST". Each ad group's first description is pinned to position 1, so the line he chose is the one that always shows. Unpin it to let Google rotate all four.
- **Why MHG4 waits:** it has the most searches and the weakest intent, so it would spend the day's budget on readers before the other three get their clicks. Switch it on only if the first three leave budget unspent for a week. Meta already does this job (MH22, MH23).
- **Character limits:** every headline ≤30 characters, every description ≤90, every sitelink ≤25 with lines ≤35, every path ≤15. All checked by `gen/r9/check_google.py GOOGLE-ADS-MENS.md`.
- **Guardrails, the same as the Meta set:**
  - no outcome promised, and nothing that tells the searcher he has low testosterone;
  - no drug or brand names anywhere;
  - no comparison with other providers;
  - the nurse practitioner is not named;
  - one price only, the first check ($295 + HST). No program or medication price.
- **Claims** are the Meta set's fact base, which is the men's page's own: no referral, no family doctor needed, first visit within a week, bloodwork (total and free testosterone), a body composition scan, 30 minutes with a nurse practitioner, two visits, results on a dashboard, a free info call, $295 + HST, Huronia Road.
- **Not known:** how many of these searches happen in Barrie. The account's last keyword export (Oct 13) has no testosterone terms. Keyword Planner, set to Barrie + 40 km, answers it in five minutes and should set the budget.

## Before launch

1. **The men's page has to be live.** Checked Dec 8: `https://www.beoptimal.ca/services/mens-health` is not among the live site's routes. The site answers every address, so it looks live and is not. Google reviews the landing page along with the ad, so build the ads only once it is up.
2. **Final URLs:** `https://www.beoptimal.ca/services/mens-health/start`, with `?h=trt` for MHG1 and `?h=energy` for MHG4. The page already has both titles built.
3. **The page has to say what the ad says.** MHG1 says testosterone replacement therapy is offered in Barrie; the page opened with `?h=trt` has to say the same.
4. **Conversion tracking:** fire a Google Ads conversion on a booked first visit, and a second one on a booked info call. Start on Maximize clicks, then switch to Maximize conversions after about 30 bookings.
5. **"New in Barrie" and "within a week" have to be true** for as long as the headlines that say so are on.

## Campaign settings

| Setting | Value |
|---|---|
| Campaign name | `Men's Health · Barrie · Book now · Search` |
| Type / goal | Search · Leads (a booked first visit) |
| Networks | Search only. Turn **off** Search partners and the Display Network. |
| Locations | Barrie + 40 km radius, **"Presence: people in or regularly in"** |
| Language | English |
| Budget | As set by Peter |
| Bidding | Maximize clicks with a $5.00 max CPC cap, then Maximize conversions once tracking has data. Move the cap after week one |
| Ad schedule | All days, 6 AM–11 PM |
| Final URL | `https://www.beoptimal.ca/services/mens-health/start` |
| Display path | `beoptimal.ca/mens-health/barrie` |
| Final URL suffix | `utm_source=google&utm_medium=cpc&utm_campaign={campaignid}&utm_term={keyword}&utm_content={creative}` |
| Ad names | `MHG1-RSA` … `MHG4-RSA` (one responsive search ad per ad group) |

## MHG1 · TRT in Barrie (men who want treatment)

**Display path:** `beoptimal.ca/trt/barrie`

**Final URL:** `https://www.beoptimal.ca/services/mens-health/start?h=trt`

**Keywords** (phrase match unless the brackets mean exact):
- `[trt barrie]`
- `[trt clinic barrie]`
- `[testosterone replacement therapy barrie]`
- `[testosterone clinic barrie]`
- `"trt clinic"`
- `"trt near me"`
- `"testosterone replacement therapy"`
- `"testosterone therapy"`
- `"testosterone clinic"`
- `"low t clinic"`
- `"trt ontario"`
- `"hormone therapy for men"`

**Headlines (15):**
1. TRT in Barrie, In Person *(pin to position 1)*
2. Testosterone Therapy in Barrie
3. New in Barrie
4. No Referral Needed
5. No Family Doctor Needed
6. First Visit Within a Week
7. See If You Qualify
8. Total and Free Testosterone
9. 30 Minutes With an NP
10. Treatment Only If It's Right
11. First Check: $295 + HST
12. Free Info Call First
13. Book Your First Visit
14. On Huronia Road, Barrie
15. Regular Bloodwork on Treatment

**Descriptions (4):**
1. Testosterone blood test, body scan, and full checkup. *(pin to position 1)*
2. Testosterone replacement therapy, in person in Barrie. No referral needed.
3. First check $295 + HST. Treatment only if the numbers and symptoms call for it.
4. First visit within a week. Not sure yet? Start with a free info call.

## MHG2 · Testosterone test (men who want a number)

**Display path:** `beoptimal.ca/testosterone/barrie`

**Final URL:** `https://www.beoptimal.ca/services/mens-health/start`

**Keywords** (phrase match unless the brackets mean exact):
- `[testosterone test barrie]`
- `[testosterone blood test barrie]`
- `"testosterone test"`
- `"testosterone blood test"`
- `"testosterone test near me"`
- `"testosterone level test"`
- `"check testosterone levels"`
- `"get testosterone checked"`
- `"low testosterone test"`
- `"male hormone test"`
- `"hormone test for men"`

**Headlines (15):**
1. Testosterone Test in Barrie *(pin to position 1)*
2. Tested Within a Week
3. No Referral Needed
4. No Family Doctor Needed
5. Total and Free Testosterone
6. Men's Health Checkup
7. Bloodwork and a Body Scan
8. 30 Minutes With an NP
9. A 10-Minute Blood Draw
10. Age, or Testosterone?
11. If It's Normal, We Say So
12. Results on Your Dashboard
13. Book Online Today
14. Free Info Call First
15. On Huronia Road, Barrie

**Descriptions (4):**
1. Get your testosterone tested in Barrie within a week. No referral needed. *(pin to position 1)*
2. Total and free testosterone, a body scan and 30 minutes with an NP.
3. The full check is $295 + HST. If it's normal, we say so.
4. Two visits, in person on Huronia Road. Not sure? Start with a free info call.

## MHG3 · Men's health clinic (men looking for a clinic nearby)

**Display path:** `beoptimal.ca/mens-health/barrie`

**Final URL:** `https://www.beoptimal.ca/services/mens-health/start`

**Keywords** (phrase match unless the brackets mean exact):
- `[mens health clinic barrie]`
- `[mens clinic barrie]`
- `"mens health clinic"`
- `"mens clinic near me"`
- `"mens hormone clinic"`
- `"male hormone clinic"`
- `"mens wellness clinic"`
- `"andropause clinic"`
- `"andropause treatment"`

**Headlines (15):**
1. Men's Health Clinic in Barrie *(pin to position 1)*
2. Testosterone Checks for Men
3. TRT, Now in Barrie
4. No Referral Needed
5. No Family Doctor Needed
6. First Visit Within a Week
7. Bloodwork and a Body Scan
8. 30 Minutes With an NP
9. Men's Health Checkup
10. Age, or Testosterone?
11. Measured, Not Guessed
12. NP-Led, In Person
13. Free Info Call First
14. Book Online Today
15. On Huronia Road, Barrie

**Descriptions (4):**
1. A men's health clinic in Barrie that starts with a testosterone check. *(pin to position 1)*
2. Bloodwork, a body scan and 30 minutes with a nurse practitioner.
3. No referral needed. First visit within a week. The full check is $295 + HST.
4. In person on Huronia Road. Not sure yet? Start with a free info call.

## MHG4 · Low testosterone signs (men who are still reading) · starts paused

**Display path:** `beoptimal.ca/low-t/barrie`

**Final URL:** `https://www.beoptimal.ca/services/mens-health/start?h=energy`

**Keywords** (phrase match only, no broad):
- `"low testosterone symptoms"`
- `"signs of low testosterone"`
- `"symptoms of low testosterone in men"`
- `"low t symptoms"`
- `"low testosterone in men"`
- `"do i have low testosterone"`
- `"andropause symptoms"`

**Headlines (15):**
1. Is It Low Testosterone? *(pin to position 1)*
2. Age, or Testosterone?
3. Find Out in Barrie
4. A Blood Test Can Settle It
5. Tested Within a Week
6. No Referral Needed
7. No Family Doctor Needed
8. Total and Free Testosterone
9. Bloodwork and a Body Scan
10. 30 Minutes With an NP
11. Men's Health Checkup
12. If It's Normal, We Say So
13. Testosterone Checkup in Barrie
14. Free Info Call First
15. On Huronia Road, Barrie

**Descriptions (4):**
1. Tired, low energy or libido? Get a testosterone checkup in Barrie. *(pin to position 1)*
2. Total and free testosterone, a body scan and 30 minutes with an NP.
3. No referral needed. First visit within a week. The full check is $295 + HST.
4. If it's normal, we say so. Not sure yet? Start with a free info call.

## Assets (campaign level)

**Sitelinks:**

| Text | Line 1 | Line 2 |
|---|---|---|
| Book the First Visit | Bloodwork, body scan, NP visit | $295 + HST, no referral needed |
| Free Info Call | Ask anything first | Before booking a visit |
| How It Works | Two visits, in person in Barrie | Results on your dashboard |
| Find the Clinic | 630 Huronia Rd, Unit 5, Barrie | In person, no referral needed |

Each sitelink needs its own address on the live men's page (the booking button, the info-call button, the "How it works" section, the clinic section). Fill these in once the page is up.

**Callouts:** No Referral Needed · No Family Doctor Needed · First Visit Within a Week · NP-Led, In Person · Bloodwork and Body Scan · Free Info Call · Local in Barrie

**Structured snippet** (header: Services): Testosterone Bloodwork · Body Composition Scan · NP Consultation · Testosterone Therapy

Also add a **call asset** ((437) 370-0291, clinic hours only) and a **location asset** (the Google Business Profile, 630 Huronia Rd, Unit 5).

## Negative keywords (campaign level, phrase match)

- **Do not add "free".** The IV iron campaign has it, but here it would block "free testosterone", which is the name of the lab test.
- **Jobs and training:** jobs, job, career, salary, course, training, certification
- **Shopping, not a clinic:** booster, boosters, supplement, supplements, pills, buy, order online, for sale, amazon, walmart, gnc, naturally, foods, diet
- **Home kits and labs:** home test, at home, kit, mail order, lifelabs, dynacare, ohip
- **Bodybuilding:** steroids, sarms, cycle, bodybuilding, stack
- **Not this page:** women, woman, female, teen, teenager, boys, child, dog, cat
- **Readers:** wikipedia, reddit, chart, by age, definition, what is, side effects
- **Drug and brand names:** androgel, depo-testosterone, delatestryl, testim, natesto, cypionate, enanthate, viagra, cialis, sildenafil, tadalafil
  - Drug names stay negative. Those searchers want drug information or a product, not a first visit, and Google restricts the terms.

## Policy notes for the person launching

- Google classes this under **Healthcare and medicines**. Read Dec 8, 2026:
  - Its published list of prescription drug terms does **not** include the plain word "testosterone". The list calls itself non-exhaustive. It does include brand names (AndroGel, Depo-Testosterone, Delatestryl, Testim), so those stay out of the ads, the keywords and the page.
  - For campaigns targeting Canada, Google's page on restricted drug terms says prescription drug terms may be used in ad text and landing pages without certification, and that bidding on them as keywords needs certification. Online pharmacies and telemedicine need certification in Canada (LegitScript or NABP, then Google's own). An in-person clinic is not mentioned.
- **So the expected result is approval, possibly "Eligible (limited)"**, which is normal for health topics. If a keyword or an ad is **disapproved for prescription drug terms**, the fallback is to move that ad group to wording without the word: "TRT", "low T", "men's hormone health". MHG1's and MHG3's first headlines already work that way.
- Keep **hCG** and **DHEA** off the landing page: Google lists both under unapproved substances in some contexts.
- No "cure", no "guaranteed", no before-and-after claims. The landing page must match the ad: a first check, no referral, Barrie. Don't run these ads to the homepage.
- **First-week checks:**
  - search terms report (add negatives daily; watch for supplement and drug-name searches)
  - impression share by ad group (if MHG1 and MHG2 are under about 50%, the budget is the limit, and MHG4 stays off)
  - cost per booked first visit against Meta's
