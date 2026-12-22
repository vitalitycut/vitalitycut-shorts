# Channel strategy

The performance review task rewrites this file every 3 days from real YouTube numbers in Metricool. The daily autopilot reads it before picking topics.

_Last updated: 2026-12-22. Data: Metricool now reports Dec 16–18: **90, 26 and 40 channel views**, one 12:00 ET Short each day (tea and berries, sleep score, holiday weight). Channel total through Dec 18: **4,200 views** (**+156 since the Dec 19 review**). Daily average: Dec 1–7 **169** (101 without turmeric), Dec 8–14 **54**, Dec 15–18 **49**. Dec 19–21 have no view figures yet; Dec 19 (zinc) and Dec 20 (walk after a meal) both show **PUBLISHED**, so 62 Shorts are live. **Subscribers: 3** (Metricool's Dec 21 row; it was 2 from Nov 17 to Dec 20). Metricool still returns **no per-video stats** (14th review in a row; the video query for Oct 23–Dec 22 returned 0 rows). Patterns below come from 18 single-upload days, so they're tentative._

_Monetization (YPP): 3 / 1,000 subs (0.3%) and 4,200 / 10M Shorts views in 90 days (0.042%; 0.021% of the 20M bar from Feb 1, 2027). Fan-funding tier: 3 / 500 subs (0.6%), 4,200 / 3M views (0.14%). The whole channel is inside the 90-day window, so 4,200 is also the 90-day total (through Dec 18, the last reported day)._

## Posting: 1 a day at 12:00 ET (Metricool cap)
October and November each stopped at exactly **20 posts** ("You have reached your Metricool account limit"). That fits a **20-a-month cap that resets on the 1st** (inferred, not confirmed with Metricool). December has used **20 of ~20** (Dec 1–20, all PUBLISHED).

Until the owner upgrades the plan, or writes "Metricool limit raised" at the top of this file:
- **Dec 22–31: don't attempt posts.** Make 1 video every other day (next: Dec 23, Dec 25, Dec 27, Dec 29) so January opens with a buffer: evergreen or New Year habit topics only, nothing that goes stale in two weeks.
- **From Jan 1: schedule 1 a day at 12:00 ET**, only that day's post, and confirm it with `getScheduledPosts`. Put any `ERROR` at the top of the run summary. If a post errors before Jan 20, the cap is lower than 20: stop and report.
- **January line-up:**
  1. **Fri Jan 1:** `2026-12-19-coffee-dehydrates-you` (Food on Trial, myth-vs-fact, 29.2s). It names a drink in beat 1, the strongest pattern so far (see What's working).
  2. **Sat Jan 2:** `2026-12-21-heating-pad-vs-ibuprofen` (Her Health, x-vs-y, 24.4s).
  3. **Sun Jan 3:** the strongest buffer video made Dec 23–29 that names one food, drink or everyday object in beat 1 (Sunday test, Experiments #2). Not Food on Trial (Jan 1 already is).
  4. After that, buffer videos in the order made, keeping the series and format rules below. `2026-11-10-night-shift-body-clock` is the spare, retitled without "read this"; don't use it in the first week. Still dropped: the stale AHA-abstract videos (`energy-drink-reports`, `bp-night-dip-wearable`) and `clocks-fall-back-sleep` (out of season).
- **If the limit is raised before Jan 1:** post buffer videos right away, 1 a day at first, then build back to 3 a day as new videos are made.
- **Retitle any backlog video that says "read this" when you schedule it.** Metricool sets the title at scheduling. Use a question or a claim to check, and keep any number matching the script.

## Series (owner request, Nov 18; keep this section in every rewrite)
Every new video belongs to one of 6 named series (Myth or Fact, Food on Trial, Body Clock, Stronger for Longer, Her Health, Hype Check). The rules are in `PIPELINE.md` step 5b, and the channel copy is in `CHANNEL.md`. Channel views on single-upload days, by series (Dec 1–18; coffee on Dec 1 and modern-life gut on Dec 10 had no series):
- **Hype Check: 578 and 33** (turmeric, glucosamine). One spike and one flop; zinc (Dec 19) is the tie-breaker, not reported yet.
- **Food on Trial: avg 105** (oatmeal 82, eggs 189, ultra-processed food 60, tea and berries 90). Still the steadiest series: no day under 60, and tea and berries (90) was the best day of Dec 10–18.
- **Her Health: 77** (midlife; 1 video). Heating pad vs ibuprofen opens January.
- **Body Clock: avg 66** (lonely sleep waves 151, night owl 21, sleep score 26). Two weak results in a row.
- **Myth or Fact: avg 64** (cold weather 113, plant milk 38, holiday weight 40). Two weak results in a row.
- **Stronger for Longer: avg 49** (four-minute strength 15, bones 102, achilles 29). Walk after a meal (Dec 20) not reported yet.

## What's working
No per-video data (Metricool's YouTube video stats return empty). Channel daily views (Metricool YTEV02) on days with exactly **one** upload are the closest thing to a per-video number. They also include the tail of the last few days' Shorts, so a big day lifts the next 1–2 days.

| Day | Short (12:00 ET) | Hook (beat 1) / title | Series, format, length | Channel views that day |
|---|---|---|---|---|
| Dec 6 (Sun) | turmeric-knee-pain | "Turmeric for knee pain? Not so fast." / "Hype Check: turmeric for knee pain" | Hype Check, myth-vs-fact, 28.8s, 7 beats | **578** |
| Dec 5 | eggs-brain-alzheimers | "If you never eat eggs, read this." / "Eggs 5x a week and Alzheimer's risk" | Food on Trial, quick-explainer, 32.2s, 7 | **189** |
| Dec 4 | lonely-sleep-waves | "Deep sleep waves can get lonely with age." | Body Clock, 24s, 6 | **151** |
| Dec 13 (Sun) | cold-weather-catch-cold | "Cold weather gives you a cold? Half true." | Myth or Fact, quick-explainer, 22.6s, 6 | **113** |
| Dec 7 | bones-walking-vs-sport | "If you only walk for your bones..." | Stronger for Longer, x-vs-y, 33.4s, 8 | **102** |
| Dec 16 | polyphenol-plate-heart | "What happens when tea and berries add up?" / "Food on Trial: tea, berries and your heart" | Food on Trial, what-happens-when, 26.2s, 6 | **90** |
| Dec 3 | oatmeal-cholesterol-myth | "Eating oatmeal for your cholesterol?" | Food on Trial, myth-vs-fact, 34.4s, 8 | **82** |
| Dec 8 | midlife-wellbeing-not-hormones | "Not every 40s slump is perimenopause." | Her Health, x-vs-y, 24.2s, 6 | **77** |
| Dec 1 | coffee-gut-motility | "Coffee most days? Your gut may have noticed." | (pre-series), what-happens-when, 32.9s, 7 | **66** |
| Dec 12 (Sat) | upf-two-weeks-brain | "Two weeks of ultra-processed food. Then a scan." | Food on Trial, what-happens-when, 34.8s, 7 | **60** |
| Dec 10 | modern-life-gut | "If you live a modern life, read this." | (pre-series), 29.4s, 7 | **44** |
| Dec 18 | holiday-weight-five-pounds | "Everyone gains five pounds over the holidays?" / "Myth or Fact: 5 pounds every holiday season?" | Myth or Fact, quick-explainer, 31.6s, 8 | **40** |
| Dec 15 | plant-milk-swap-nutrients | "Swapped dairy for plant milk? Myth or fact?" | Myth or Fact, myth-vs-fact, 29.6s, 7 | **38** |
| Dec 11 | glucosamine-memory-question | "Your joint supplement just got a question mark." | Hype Check, 3-things, 37.8s, 8 | **33** |
| Dec 14 | achilles-shot-vs-sham | "Achilles pain? A fake shot did as well." | Stronger for Longer, x-vs-y, 41.6s, 8 | **29** |
| Dec 17 | sleep-score-chasing | "Checking your sleep score every morning?" / same title | Body Clock, myth-vs-fact, 30.2s, 7 | **26** |
| Dec 9 | night-owl-working-life | "Night owl is more than a sleep quirk." | Body Clock, 3-things, 40.6s, 8 | **21** |
| Dec 2 | four-minute-strength | "Four minutes a day helped people over 65." | Stronger for Longer, 22.2s, 6 | **15** |

- **Naming one food or drink in beat 1 is the clearest pattern.** Coffee, oatmeal, eggs, turmeric, plant milk, tea and berries: avg **174**, or **93 without turmeric** (median 86). The other 12 days average **59** (median 42). That's about **1.6x**, even leaving out the turmeric spike. Plant milk (38) is the only one under 60.
- **Over 35 seconds still fails.** Night owl (40.6s) 21, achilles (41.6s) 29, glucosamine (37.8s) 33: avg **28**. The 15 videos of 22–35s average **111** (median 77).
- **Inside 22–35s, length doesn't pick winners.** 22–27s: avg 89 (5 videos). 27–32s: avg 145 with turmeric, **37** without (median 40). 32–35s: avg 100. The "aim for the short end" rule isn't supported; topic matters far more than a few seconds.
- **Question vs statement hooks: no difference.** Question hooks average 60 without turmeric (8 videos); statement hooks average 77 (9 videos). Don't choose hooks by punctuation; choose by what's named.
- **A belief people say out loud isn't enough by itself.** "Everyone gains five pounds over the holidays" (40) is exactly that kind of sentence, yet it flopped, as did sleep score (26). Both are about the viewer's habits or body in general, not one thing they can picture on a plate or in their hand. Holiday weight also sits close to weight-loss topics, which this channel avoids pushing.
- **Reach is falling, not flat.** Daily views fell from 169 (Dec 1–7) to 54 (Dec 8–14) to 49 (Dec 15–18). Even without turmeric, week 1 averaged 101. Topic changes alone haven't held the baseline, and 100,000 a day needs a much bigger change than a better topic mix (see Owner action).
- **3 a day vs 2 a day:** views per upload were **47 at 2 a day** (Oct 23–26: 327 views / 7 uploads) and **55 at 3 a day** (Oct 27–Nov 5: 1,606 / 29; one Oct 31 post failed). Per-video views did **not** drop at 3 a day, so there's no case for going back to 2. December's 1 a day averages **97 per upload** (1,754 / 18), or 69 without turmeric. Total daily views were higher at 3 a day (about 161) than at 1 a day (97). Keep **3 a day as the target** once the cap is lifted.
- **Slot (08:00 / 12:00 / 18:00):** can't be compared. There are no per-video rows, and every December post is at 12:00.
- **Sundays:** Dec 6 (578) and Dec 13 (113) were both above the days around them. Dec 20 is the next data point, not reported yet.
- **Subscribers: 3.** One gained around Dec 20–21 (Metricool's subscriber-gain column is empty for those days), after 1,754 December views brought none through Dec 18. End-card CTAs still aren't converting.

## Do more of
- **One named food, drink or everyday object in beat 1 and in the title** ("Coffee…", "Eggs…", "Tea and berries…", "Turmeric…"). This is now the first test for every topic: can the hook name one thing the viewer can picture? If not, pick another topic.
- **Bring the named-thing hook into other series**, so Food on Trial doesn't have to carry it alone: Body Clock (caffeine timing, a bedtime snack, a nap), Stronger for Longer (stairs, a backpack, a resistance band), Hype Check (one product by name), Her Health (a heating pad, iron-rich food).
- **Everyday single foods and drinks** (Food on Trial): about **1 in 3** new videos, one named food per video, varying the food and the angle.
- **Debunks (Hype Check / Myth or Fact): about 1 in 3** new videos. Use strong evidence (a review or trial) and keep the Reality check beat. Rotate the pushback wording and **never copy "Not so fast" or "Half true" exactly.**
- **Common aches and everyday complaints** (back, sleep, gut, energy, cramps) as the "who it's for", not a specific diagnosis or injury.
- **New Year habits for the January buffer** (walking, strength basics, sleep routine, protein, cutting back on drinking). Frame them as habits or myths to check, never as weight-loss pressure. Each still needs a named thing in beat 1.
- **A subscribe reason tied to the series in the last beat.** Reword it every time.
- **Voiceover videos:** the moment any recording appears in `voice/`, it goes first (none yet; `voice/` only holds USED.txt).

## Do less of
- **Anything over 35s:** 21, 29 and 33 views. **35s stays a hard ceiling.**
- **Abstract or general-habit topics with nothing to picture:** "modern life" 44, "your sleep score" 26, "holiday weight" 40, "four minutes a day" 15.
- **Weight-gain and weight-change topics.** Holiday weight (40) didn't pay off, and they drift toward weight-loss pressure. Skip them in the New Year buffer.
- **3-things lists:** both tried in December were also over 37s, so the format isn't proven bad. Keep resting it through the buffer.
- **Narrow injuries and clinic treatments** (achilles injections).
- **New worries about a product** viewers weren't asking about (glucosamine and memory, plant-milk nutrient gaps).
- **Category hooks** ("your joint supplement", "ultra-processed food"), **identity-label hooks** ("Night owl is…", "If you work nights…") and **number-first hooks** ("8,200 adults…", "Four minutes a day…"). Figures belong in beat 2.
- **"If you ___" / "read this" hooks and titles.** New scripts must not use them.
- **Exercise-study topics told as a lab result.** Frame fitness as a habit or a myth to check.
- **Two similar topics within a week.**
- **Heart and blood-pressure topics:** at most 1 every 2 days.
- **Mouse/lab-only studies:** at most 1 every 3 days.
- **Short-shelf-life news** (conference abstracts): the backlog waits a week or more.
- **Repeated CTA wording:** never reuse a CTA phrase from the last 10 videos.

## Format mix
Last 3 new scripts: what-happens-when (Dec 17, walk after a meal, 23.8s, 6 beats, Stronger for Longer), myth-vs-fact (Dec 19, coffee dehydrates you, 29.2s, 7, Food on Trial), x-vs-y (Dec 21, heating pad vs ibuprofen, 24.4s, 6, Her Health). Format, series and length all varied.
- Keep the `"format"` and `"series"` fields on every script.
- Next new videos: **quick-explainer** (Dec 23), then **what-happens-when** (Dec 25), then **myth-vs-fact** (Dec 27). Never repeat a format on consecutive new videos.
- Next series: **Body Clock** (Dec 23), then **Hype Check** or **Stronger for Longer** (Dec 25), then **Myth or Fact** (Dec 27). Food on Trial and Her Health were the last two; neither again until Dec 27 at the earliest.
- Length: next 3 new videos roughly **31s (8 beats)**, **26s (6 beats)**, **29s (7 beats)**. No two in a row within 3s of each other; stay within **22–35s**.

Posting rate: **1 a day while Metricool caps at 20/month; 3 a day once the limit is raised.**

## Keep it monetizable
Since July 16, 2026, YouTube doesn't monetize repetitive or templated content with little variation between videos ("inauthentic content"). Every video must look and read different from the last one:
- Change the palette, particle style, tag line, label wording and beat structure each time (use 6, 7 and 8 beats).
- Vary length between about 22 and 35 seconds (longer videos have flopped, see Do less of).
- Vary the hook pattern. "If you ___, read this" is close to a template; rest it, in titles too. The debunk lead must not become a template either. Never use "___? Not so fast." twice in a row or more than once in any 5 videos, and alternate debunks with how-tos, comparisons and explainers. Change the pushback line, format and palette on every debunk.
- **Naming a thing in beat 1 is a rule about content, not a sentence template.** Put the named thing in different positions and sentence shapes: a quote ("'Coffee dehydrates you.'"), a comparison ("Heating pad or ibuprofen?"), a what-happens ("What a walk does…"), a plain claim. Never start 2 videos in a row with the same word pattern.
- Make each one teach something specific; never pad with generic lines.
- Don't let one topic area dominate. Debunks must cover different products and complaints (turmeric and glucosamine were both joints, so no joint supplement before mid-January), and food staples must not become a run of "study says food X linked to Y". No more than 1 Hype Check and no more than 1 Food on Trial in any 2 consecutive posts.
- The "[thing] for [complaint]?" hook must not become a template either: use it in at most 1 of any 3 new videos, and phrase the others differently while still naming the thing.
- Series are labels, not templates: format, palette, hook and length still change every episode.
- Owner voiceover videos (from `voice/`) add a human, non-templated element; use any that are available first. **None recorded yet.** This is still the biggest anti-template safeguard left unused.
- Same-day videos must differ in format, hook style, palette and tag line. Vary the "The study" / middle label wording (keep the Reality check beat itself) and the CTA line.

## Experiments queue (Dec 22–24, results read in January)
**Results from last time:** (1) *Zinc vs turmeric* and (2) *Is Sunday better?* can't be read yet: Metricool has no view figures for Dec 19–20. Read them at the next review. (3) *A belief people say out loud, in under 30s:* the coffee video was made Dec 19 (29.2s, Food on Trial myth-vs-fact) and posts Jan 1. Holiday weight (Dec 18, also a spoken belief) got 40, so spoken beliefs alone aren't enough; the coffee result will show whether a named drink makes the difference.
1. **Does the named-thing hook work outside Food on Trial?** Make the **Dec 23 Body Clock** quick-explainer (~31s, 8 beats) about one thing the viewer can picture tied to sleep or energy (for example caffeine timing, a bedtime snack, or a phone in bed), named in beat 1 and the title. It posts in early January. Compare it with the Body Clock average (66) and the named-food average (93 without turmeric). Above ~90: use the named-thing hook in every series. Under ~50: the effect is Food on Trial's topics, not the hook.
2. **Is Sunday better?** (carried over) Read Dec 20 when it reports; compare Dec 19–20 together because zinc's tail can lift Sunday. Then the Jan 3 Sunday post (a named-thing video, not Food on Trial) is the next test. Above ~110 on both: put the strongest video on every Sunday. Under ~70: stop planning around the day.
3. **Zinc vs turmeric** (carried over) Read Dec 19 when it reports. Above ~200: make "[named product] for [common complaint]?" the first choice for Hype Check, within the 1-in-3 limit. Under ~80: treat turmeric as a one-off.

**Owner action needed:** (a) **Per-video stats:** reconnect the YouTube account in Metricool (video stats have never synced; raised every review since Nov 10). **Or approve vidIQ credits:** the connected vidIQ account's analytics tool advertises per-video views and average view duration for 5 credits a call. Don't spend vidIQ credits until the owner writes "vidIQ credits OK" at the top of this file; the free `vidiq_user_channels` lookup (0 credits) is fine for subscriber and total-view counts. (b) **Raise the Metricool plan** or hand-upload videos: posting has stopped from Dec 21 until Jan 1, and daily views are already falling. (c) **Record a script from `VOICE_SCRIPTS.md`** into `voice/`. Sixty-two text-only videos have brought 3 subscribers, and a human voice is the biggest change not yet tried.
