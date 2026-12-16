# Channel strategy

The performance review task rewrites this file every 3 days from real YouTube numbers in Metricool. The daily autopilot reads it before picking topics.

_Last updated: 2026-12-16. Data: **the debunk win did not repeat.** Metricool now reports Dec 10–12: **44, 33 and 60 channel views**, one 12:00 ET Short each day (modern-life gut, glucosamine, ultra-processed food). Glucosamine, the repeat test for turmeric (578), got **33**. Channel total through Dec 12: **3,864 views** (**+137 since the Dec 13 review**). Daily views keep sliding: Dec 1–5 averaged 101, Dec 7–9 averaged 67, Dec 10–12 averaged **46**. Dec 13–15 have no view figures yet; all three posts show **PUBLISHED**, so 57 Shorts are live. **Subscribers: 2** (unchanged since Nov 17). Metricool still returns **no per-video stats** (12th review in a row; the video query for Oct 23–Dec 16 returned 0 rows). Patterns below come from 12 single-upload days, so they're tentative._

_Monetization (YPP): 2 / 1,000 subs (0.2%) and 3,864 / 10M Shorts views in 90 days (0.039%; 0.019% of the 20M bar from Feb 1, 2027). Fan-funding tier: 2 / 500 subs (0.4%), 3,864 / 3M views (0.13%). The whole channel is inside the 90-day window, so 3,864 is also the 90-day total (through Dec 12, the last reported day)._

## Posting: 1 a day at 12:00 ET (Metricool cap)
October and November each stopped at exactly **20 posts** ("You have reached your Metricool account limit"). That fits a **20-a-month cap that resets on the 1st** (inferred, not confirmed with Metricool). December has used **15 of ~20** (Dec 1–15, all PUBLISHED), so 1 a day lasts to about **Dec 20**, then pauses until Jan 1 unless the owner raises the plan.

Until the owner upgrades the plan, or writes "Metricool limit raised" at the top of this file:
- **Schedule 1 a day at 12:00 ET**, only that day's post, and confirm it with `getScheduledPosts`. Put any `ERROR` at the top of the run summary. If a post errors before Dec 20, the cap is lower than 20: stop and report.
- **Last 5 December posts, in this order:**
  1. Dec 16 `2026-12-09-polyphenol-plate-heart` (26.2s, 6 beats, what-happens-when, Food on Trial). Title it on the foods, not "polyphenols", e.g. "Food on Trial: tea, berries and your heart #shorts".
  2. Dec 17 `2026-12-11-sleep-score-chasing` (30.2s, 7 beats, myth-vs-fact, Body Clock). Title as a question about the habit, e.g. "Checking your sleep score every morning? #shorts".
  3. Dec 18 `2026-12-15-holiday-weight-five-pounds` (31.6s, 8 beats, quick-explainer, Myth or Fact). The most seasonal one left; don't let it slip past Dec 20. Title e.g. "Myth or Fact: 5 pounds every holiday season? #shorts".
  4. Dec 19 `2026-12-13-zinc-cold-trials` (27.4s, 7 beats, x-vs-y, Hype Check). Title on the turmeric pattern: "Hype Check: zinc for a cold #shorts".
  5. Dec 20 (Sunday): **one new video**, see Experiments #3.
- **After Dec 20 the cap probably blocks posting until Jan 1.** Don't attempt posts Dec 21–31 unless the plan is raised. Keep making 1 video every other day so January opens with a buffer: evergreen or New Year habit topics only, nothing that goes stale in two weeks.
- **January backlog:** `2026-11-10-night-shift-body-clock`, retitled without "read this". Still dropped: the stale AHA-abstract videos (`energy-drink-reports`, `bp-night-dip-wearable`) and `clocks-fall-back-sleep` (out of season).
- **Retitle any backlog video that says "read this" when you schedule it.** Metricool sets the title at scheduling. Use a question or a claim to check, and keep any number matching the script.

## Series (owner request, Nov 18; keep this section in every rewrite)
Every new video belongs to one of 6 named series (Myth or Fact, Food on Trial, Body Clock, Stronger for Longer, Her Health, Hype Check). The rules are in `PIPELINE.md` step 5b, and the channel copy is in `CHANNEL.md`. Channel views on single-upload days, by series (Dec 1–12; coffee on Dec 1 and modern-life gut on Dec 10 had no series):
- **Hype Check: 578 and 33** (turmeric, glucosamine). The average (306) is meaningless with one spike and one flop.
- **Food on Trial: avg 110** (oatmeal 82, eggs 189, ultra-processed food 60). The steadiest series: no day under 60.
- **Body Clock: avg 86** (lonely sleep waves 151, night owl 21)
- **Her Health: 77** (midlife; 1 video)
- **Stronger for Longer: avg 59** (four-minute strength 15, bones 102). Achilles (Dec 14) not reported yet.
- **Myth or Fact:** cold weather (Dec 13) and plant milk (Dec 15) not reported yet.

## What's working
No per-video data (Metricool's YouTube video stats return empty). Channel daily views (Metricool YTEV02) on days with exactly **one** upload are the closest thing to a per-video number. They also include the tail of the last few days' Shorts, so a big day lifts the next 1–2 days.

| Day | Short (12:00 ET) | Hook (beat 1) / title | Series, format, length | Channel views that day |
|---|---|---|---|---|
| Dec 6 (Sun) | turmeric-knee-pain | "Turmeric for knee pain? Not so fast." / "Hype Check: turmeric for knee pain" | Hype Check, myth-vs-fact, 28.8s, 7 beats | **578** |
| Dec 5 | eggs-brain-alzheimers | "If you never eat eggs, read this." / "Eggs 5x a week and Alzheimer's risk" | Food on Trial, quick-explainer, 32.2s, 7 | **189** |
| Dec 4 | lonely-sleep-waves | "Deep sleep waves can get lonely with age." | Body Clock, 24s, 6 | **151** |
| Dec 7 | bones-walking-vs-sport | "If you only walk for your bones..." / "Is walking enough for your bones?" | Stronger for Longer, x-vs-y, 33.4s, 8 | **102** |
| Dec 3 | oatmeal-cholesterol-myth | "Eating oatmeal for your cholesterol?" | Food on Trial, myth-vs-fact, 34.4s, 8 | **82** |
| Dec 8 | midlife-wellbeing-not-hormones | "Not every 40s slump is perimenopause." | Her Health, x-vs-y, 24.2s, 6 | **77** |
| Dec 1 | coffee-gut-motility | "Coffee most days? Your gut may have noticed." | (pre-series), what-happens-when, 32.9s, 7 | **66** |
| Dec 12 (Sat) | upf-two-weeks-brain | "Two weeks of ultra-processed food. Then a scan." / "Food on Trial: 2 weeks of ultra-processed food" | Food on Trial, what-happens-when, 34.8s, 7 | **60** |
| Dec 10 | modern-life-gut | "If you live a modern life, read this." / "Is modern life thinning out your gut bacteria?" | (pre-series), 29.4s, 7 | **44** |
| Dec 11 | glucosamine-memory-question | "Your joint supplement just got a question mark." / "Hype Check: glucosamine and your memory" | Hype Check, 3-things, 37.8s, 8 | **33** |
| Dec 9 | night-owl-working-life | "Night owl is more than a sleep quirk." | Body Clock, 3-things, 40.6s, 8 | **21** |
| Dec 2 | four-minute-strength | "Four minutes a day helped people over 65." | Stronger for Longer, 22.2s, 6 | **15** |

- **Being a supplement video isn't enough.** Turmeric got 578 and glucosamine got 33, in the same series with the same title pattern. Four things differed, so the cause isn't settled: (1) turmeric's hook **named the product and the ache**, while glucosamine's on-screen hook said only "your joint supplement"; (2) turmeric asked "does it work?", while glucosamine raised a memory worry few people were already wondering about; (3) 28.8s vs 37.8s; (4) myth-vs-fact vs 3-things, and Sunday vs Friday. One spike in 12 days may also be luck in the Shorts feed.
- **The two 3-things videos over 37s are 2 of the 3 lowest days** (night owl 21, glucosamine 33). The other ten, all 22–35s, have a median of about **80**. Length and format moved together, so either could be the cause. Dec 14 achilles (41.6s, x-vs-y) separates them.
- **Everyday food is the steadiest bet:** eggs 189, oatmeal 82, coffee 66, ultra-processed food 60 (avg **99**) against a median of **72** across all 12 days. Named single foods (eggs, oatmeal, coffee: avg 112) beat the broad category (60).
- **Broad, abstract subjects are weak:** "modern life" 44, "ultra-processed food" 60. Name one thing the viewer can picture.
- **Number-first hooks** are still weak: Dec 2 "Four minutes a day…" got 15, and Nov 6 "8,200 adults…" got 23. Figures belong in beat 2.
- **The baseline is falling.** Without turmeric, December averages **76** a day (840 / 11). All of the last four reported days (Dec 9–12: 21, 44, 33, 60) were below the 72 median. Topic changes alone haven't reversed it.
- **3 a day vs 2 a day:** views per upload were **47 at 2 a day** (Oct 23–26: 327 views / 7 uploads) and **54 at 3 a day** (Oct 27–Nov 5: 1,606 / 30). Per-video views did **not** drop at 3 a day, so there's no case for going back to 2. December's 1 a day averages **118 per upload** (1,418 / 12), or 76 without turmeric. Total daily views were higher at 3 a day (about 161) than at 1 a day (118). Keep **3 a day as the target** once the cap is lifted.
- **Slot (08:00 / 12:00 / 18:00):** can't be compared. There are no per-video rows, and every December post is at 12:00.
- **Subscribers: 2**, both gained Nov 17. The 1,418 views reported for Dec 1–12 brought none, so the end-card CTAs aren't converting.

## Do more of
- **Hooks that name the exact thing plus the exact reason people use it:** "[product/food/habit] for [complaint]?" in beat 1 **and** in the title. That's what turmeric (578) and oatmeal (82) did and glucosamine (33) didn't. Never hide the product behind a category word ("your supplement", "your diet").
- **Everyday single foods and drinks** (Food on Trial): about **1 in 3** new videos (raised from 1 in 4). One named food per video, varying the food and the angle.
- **Debunks (Hype Check / Myth or Fact): back to about 1 in 3** new videos (down from 1 in 2), as the Dec 13 review set out if glucosamine came in near 100 or lower. Only pick claims people already ask ("does X work for Y?"), not a new worry about X. Use strong evidence (a review or trial) and keep the Reality check beat. Rotate the pushback wording and **never copy "Not so fast" exactly.**
- **Common aches and everyday complaints** (knees, back, sleep, gut, energy, colds) as the "who it's for".
- **Seasonal hooks through Dec 20**, then **New Year habits** for the January buffer (walking, strength basics, sleep routine, protein, cutting back on drinking). Frame them as habits, never as weight-loss pressure.
- **A subscribe reason tied to the series in the last beat.** Reword it every time.
- **Voiceover videos:** the moment any recording appears in `voice/`, it goes first (none yet; `voice/` only holds USED.txt).

## Do less of
- **3-things lists and anything over 35s:** 21 and 33 views. Keep new videos at **22–35s** and skip 3-things until the achilles result is in.
- **Category or abstract hooks:** "your joint supplement", "modern life", "ultra-processed food".
- **Scary side-effect or disease-risk angles on a product** (glucosamine and memory). They did poorly, and they're harder to keep fair when the evidence is observational.
- **Identity-label hooks** ("Night owl is…", "If you work nights…").
- **Number-first hooks** ("8,200 adults…", "Four minutes a day…").
- **"If you ___" / "read this" hooks and titles.** New scripts must not use them. Eggs (189) did well with a food title on top; modern-life (44) used the same hook and didn't.
- **Exercise-study topics told as a lab result.** Frame fitness as a habit or a myth to check.
- **Two similar topics within a week.**
- **Heart and blood-pressure topics:** at most 1 every 2 days.
- **Mouse/lab-only studies:** at most 1 every 3 days.
- **Short-shelf-life news** (conference abstracts): the backlog waits a week or more.
- **Repeated CTA wording:** never reuse a CTA phrase from the last 10 videos.

## Format mix
Last 3 new scripts: myth-vs-fact (Dec 11, sleep-score, 30.2s, 7 beats, Body Clock), x-vs-y (Dec 13, zinc, 27.4s, 7, Hype Check), quick-explainer (Dec 15, holiday weight, 31.6s, 8, Myth or Fact). Format and series vary well; the lengths are bunched at 27–32s, so spread them out.
- Keep the `"format"` and `"series"` fields on every script.
- Next new videos: **what-happens-when**, then **myth-vs-fact**, then **x-vs-y**. Never repeat a format on consecutive new videos. No 3-things for now.
- Length: next 3 new videos roughly **24s (6 beats)**, **34s (8 beats)**, **28s (7 beats)**. No two in a row within 3s of each other; stay within **22–35s** for now (the monetizable range below still allows up to 45s).

Posting rate: **1 a day while Metricool caps at 20/month; 3 a day once the limit is raised.**

## Keep it monetizable
Since July 16, 2026, YouTube doesn't monetize repetitive or templated content with little variation between videos ("inauthentic content"). Every video must look and read different from the last one:
- Change the palette, particle style, tag line, label wording and beat structure each time (use 6, 7 and 8 beats).
- Vary length between about 22 and 45 seconds (22–35s for now, see Format mix).
- Vary the hook pattern. "If you ___, read this" is close to a template; rest it, in titles too. The debunk lead must not become a template either. Never use "___? Not so fast." twice in a row or more than once in any 5 videos, and alternate debunks with how-tos, comparisons and explainers. Change the pushback line, format and palette on every debunk.
- Make each one teach something specific; never pad with generic lines.
- Don't let one topic area dominate. Debunks must cover different products and complaints (not a run of joint supplements: turmeric and glucosamine were both joints, so no joint supplement before mid-January), and food staples must not become a run of "study says food X linked to Y". No more than 1 Hype Check and no more than 1 Food on Trial in any 2 consecutive posts.
- The "[thing] for [complaint]?" hook must not become a template either: use it in at most 1 of any 3 new videos, and phrase the others differently while still naming the thing.
- Series are labels, not templates: format, palette, hook and length still change every episode.
- Owner voiceover videos (from `voice/`) add a human, non-templated element; use any that are available first. **None recorded yet.** This is still the biggest anti-template safeguard left unused.
- Same-day videos must differ in format, hook style, palette and tag line. Vary the "The study" / middle label wording (keep the Reality check beat itself) and the CTA line.

## Experiments queue (Dec 16–18, with Dec 19–20 set up)
1. **Is it length or the list format?** Read Dec 14 achilles (41.6s, x-vs-y) against night owl (21) and glucosamine (33), and against Dec 13 cold weather (22.6s) and Dec 15 plant milk (29.6s). If achilles is also under ~50 and the short ones beat the 72 median, the 35s ceiling becomes a standing rule. If achilles beats 72, the problem is more likely 3-things, and longer videos can come back.
2. **Does naming the thing plus the complaint bring back the turmeric result?** Dec 19 zinc ("Hype Check: zinc for a cold") matches turmeric on series, title pattern and length (27.4s vs 28.8s), and on a question people already ask. Above ~200: make this hook the first choice for debunks. Under ~80: treat turmeric as a one-off and stop designing around it.
3. **Sunday test with a non-supplement video:** make the Dec 20 video a **Stronger for Longer** what-happens-when, ~24s, 6 beats, on one everyday habit named in the hook (e.g. a short walk after a big holiday meal, if that day's sources support it). If it beats ~150, Sunday may have helped turmeric. Also check YTEV05 (subscribers gained), which has been 0 every reported day since Nov 17.

**Owner action needed:** (a) **per-video stats:** reconnect the YouTube account in Metricool (video stats have never synced; raised every review since Nov 10). **New option:** the owner's vidIQ account is now connected to Claude and lists the VitalityCut channel. Its analytics tool advertises views and average view duration per video for 5 credits a call (170 credits available on Dec 16), but it asks for the owner's approval before spending credits, so it has not been used. Don't spend vidIQ credits until the owner writes "vidIQ credits OK" at the top of this file. (b) Raise the Metricool plan or hand-upload extra videos: posting will stop around Dec 20 until Jan 1. (c) Record any script in `VOICE_SCRIPTS.md` into `voice/`.
