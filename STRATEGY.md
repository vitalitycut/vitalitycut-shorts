# Channel strategy

The performance review task rewrites this file every 3 days from real YouTube numbers in Metricool. The daily autopilot reads it before picking topics.

_Last updated: 2026-12-19. Data: Metricool now reports Dec 13–15: **113, 29 and 38 channel views**, one 12:00 ET Short each day (cold weather, achilles, plant milk). Channel total through Dec 15: **4,044 views** (**+180 since the Dec 16 review**). Daily average: Dec 1–5 **101**, Dec 10–12 **46**, Dec 13–15 **60**. Dec 16–18 have no Metricool view figures yet; all three posts show **PUBLISHED**, so 60 Shorts are live. YouTube's public counter, read through vidIQ's free channel lookup on the morning of Dec 19, shows **4,069 views, 2 subscribers, 60 videos**. That is only 25 more than Metricool's Dec 15 total, so Dec 16–18 may be very weak, but the two counters may not update together: wait for Metricool before judging those videos. **Subscribers: 2** (unchanged since Nov 17). Metricool still returns **no per-video stats** (13th review in a row; the video query for Oct 23–Dec 19 returned 0 rows). Patterns below come from 15 single-upload days, so they're tentative._

_Monetization (YPP): 2 / 1,000 subs (0.2%) and 4,044 / 10M Shorts views in 90 days (0.040%; 0.020% of the 20M bar from Feb 1, 2027). Fan-funding tier: 2 / 500 subs (0.4%), 4,044 / 3M views (0.13%). The whole channel is inside the 90-day window, so 4,044 is also the 90-day total (through Dec 15, the last reported day)._

## Posting: 1 a day at 12:00 ET (Metricool cap)
October and November each stopped at exactly **20 posts** ("You have reached your Metricool account limit"). That fits a **20-a-month cap that resets on the 1st** (inferred, not confirmed with Metricool). December has used **18 of ~20** (Dec 1–18, all PUBLISHED), so two posts are probably left until Jan 1 unless the owner raises the plan.

Until the owner upgrades the plan, or writes "Metricool limit raised" at the top of this file:
- **Schedule 1 a day at 12:00 ET**, only that day's post, and confirm it with `getScheduledPosts`. Put any `ERROR` at the top of the run summary. If a post errors before Dec 20, the cap is lower than 20: stop and report.
- **Last 2 December posts (both already made):**
  1. Dec 19 `2026-12-13-zinc-cold-trials` (27.4s, 7 beats, x-vs-y, Hype Check). Title: "Hype Check: zinc for a cold #shorts".
  2. Dec 20 (Sunday) `2026-12-17-walk-after-big-meal` (23.8s, 6 beats, what-happens-when, Stronger for Longer). Title: "What a walk does after a big holiday meal #shorts".
- **Dec 21–31: don't attempt posts** unless the plan is raised. Make 1 video every other day so January opens with a buffer: evergreen or New Year habit topics only, nothing that goes stale in two weeks.
- **January line-up:** post the strongest new myth-or-claim video on **Fri Jan 1**, and save another strong one for **Sun Jan 3** (Sunday test, Experiments #2). `2026-11-10-night-shift-body-clock` is the spare, retitled without "read this"; don't open the month with it. Still dropped: the stale AHA-abstract videos (`energy-drink-reports`, `bp-night-dip-wearable`) and `clocks-fall-back-sleep` (out of season).
- **If the limit is raised before Jan 1:** post buffer videos right away, 1 a day at first, then build back to 3 a day as new videos are made.
- **Retitle any backlog video that says "read this" when you schedule it.** Metricool sets the title at scheduling. Use a question or a claim to check, and keep any number matching the script.

## Series (owner request, Nov 18; keep this section in every rewrite)
Every new video belongs to one of 6 named series (Myth or Fact, Food on Trial, Body Clock, Stronger for Longer, Her Health, Hype Check). The rules are in `PIPELINE.md` step 5b, and the channel copy is in `CHANNEL.md`. Channel views on single-upload days, by series (Dec 1–15; coffee on Dec 1 and modern-life gut on Dec 10 had no series):
- **Hype Check: 578 and 33** (turmeric, glucosamine). The average (306) is meaningless with one spike and one flop. Zinc (Dec 19) is the tie-breaker.
- **Food on Trial: avg 110** (oatmeal 82, eggs 189, ultra-processed food 60). The steadiest series: no day under 60. Tea and berries (Dec 16) not reported yet.
- **Body Clock: avg 86** (lonely sleep waves 151, night owl 21). Sleep score (Dec 17) not reported yet.
- **Her Health: 77** (midlife; 1 video). Due another episode in January.
- **Myth or Fact: avg 76** (cold weather 113, plant milk 38). Holiday weight (Dec 18) not reported yet.
- **Stronger for Longer: avg 49** (four-minute strength 15, bones 102, achilles 29). The weakest series so far.

## What's working
No per-video data (Metricool's YouTube video stats return empty). Channel daily views (Metricool YTEV02) on days with exactly **one** upload are the closest thing to a per-video number. They also include the tail of the last few days' Shorts, so a big day lifts the next 1–2 days.

| Day | Short (12:00 ET) | Hook (beat 1) / title | Series, format, length | Channel views that day |
|---|---|---|---|---|
| Dec 6 (Sun) | turmeric-knee-pain | "Turmeric for knee pain? Not so fast." / "Hype Check: turmeric for knee pain" | Hype Check, myth-vs-fact, 28.8s, 7 beats | **578** |
| Dec 5 | eggs-brain-alzheimers | "If you never eat eggs, read this." / "Eggs 5x a week and Alzheimer's risk" | Food on Trial, quick-explainer, 32.2s, 7 | **189** |
| Dec 4 | lonely-sleep-waves | "Deep sleep waves can get lonely with age." | Body Clock, 24s, 6 | **151** |
| Dec 13 (Sun) | cold-weather-catch-cold | "Cold weather gives you a cold? Half true." / "Myth or Fact: cold weather gives you a cold?" | Myth or Fact, quick-explainer, 22.6s, 6 | **113** |
| Dec 7 | bones-walking-vs-sport | "If you only walk for your bones..." / "Is walking enough for your bones?" | Stronger for Longer, x-vs-y, 33.4s, 8 | **102** |
| Dec 3 | oatmeal-cholesterol-myth | "Eating oatmeal for your cholesterol?" | Food on Trial, myth-vs-fact, 34.4s, 8 | **82** |
| Dec 8 | midlife-wellbeing-not-hormones | "Not every 40s slump is perimenopause." | Her Health, x-vs-y, 24.2s, 6 | **77** |
| Dec 1 | coffee-gut-motility | "Coffee most days? Your gut may have noticed." | (pre-series), what-happens-when, 32.9s, 7 | **66** |
| Dec 12 (Sat) | upf-two-weeks-brain | "Two weeks of ultra-processed food. Then a scan." / "Food on Trial: 2 weeks of ultra-processed food" | Food on Trial, what-happens-when, 34.8s, 7 | **60** |
| Dec 10 | modern-life-gut | "If you live a modern life, read this." / "Is modern life thinning out your gut bacteria?" | (pre-series), 29.4s, 7 | **44** |
| Dec 15 | plant-milk-swap-nutrients | "Swapped dairy for plant milk? Myth or fact?" / "Myth or Fact: plant milk is a straight swap?" | Myth or Fact, myth-vs-fact, 29.6s, 7 | **38** |
| Dec 11 | glucosamine-memory-question | "Your joint supplement just got a question mark." / "Hype Check: glucosamine and your memory" | Hype Check, 3-things, 37.8s, 8 | **33** |
| Dec 14 | achilles-shot-vs-sham | "Achilles pain? A fake shot did as well." / "Achilles pain: did a fake shot work as well?" | Stronger for Longer, x-vs-y, 41.6s, 8 | **29** |
| Dec 9 | night-owl-working-life | "Night owl is more than a sleep quirk." | Body Clock, 3-things, 40.6s, 8 | **21** |
| Dec 2 | four-minute-strength | "Four minutes a day helped people over 65." | Stronger for Longer, 22.2s, 6 | **15** |

- **Over 37 seconds keeps failing, whatever the format.** Night owl (40.6s, 3-things) 21, achilles (41.6s, x-vs-y) 29, glucosamine (37.8s, 3-things) 33: average **28**, and 3 of the 4 lowest days. The twelve videos of 22–35s average **126**, with a median of **80**. Achilles wasn't a 3-things list, so length looks like the likelier problem. Only 3 long videos, so it's still tentative, but it's the clearest pattern here.
- **Short isn't enough on its own:** four-minute strength (22.2s) got 15 and plant milk (29.6s) got 38.
- **Beliefs people already hold or ask about do best:** turmeric for knee pain 578, eggs 189, cold weather and colds 113, oatmeal for cholesterol 82. Plant milk (38) and glucosamine (33) raised a nutrition or memory worry most viewers weren't asking about. Achilles (29) is a narrow injury.
- **Sundays:** the two December Sundays got **578 and 113**, 1st and 4th of 15. Dec 13 beat the days on either side (60 and 29). The other 13 days average **70**. Two Sundays with strong topics can't separate the day from the topic; Dec 20 is the next test.
- **Everyday food is steady:** eggs 189, oatmeal 82, coffee 66, ultra-processed food 60, plant milk 38 (avg **87**) against a median of **66** across all 15 days. Single named foods and drinks (eggs, oatmeal, coffee) average 112.
- **Broad, abstract subjects are weak:** "modern life" 44, "ultra-processed food" 60. Name one thing the viewer can picture.
- **Number-first hooks** are still weak: Dec 2 "Four minutes a day…" got 15, and Nov 6 "8,200 adults…" got 23. Figures belong in beat 2.
- **Reach is still low.** Without turmeric, December averages **73** a day (1,020 / 14). Dec 13–15 (60 a day) was a little better than Dec 10–12 (46), but only because of the Sunday. Topic changes alone haven't moved the baseline, and 100,000 a day needs a much bigger change than a better topic mix (see Owner action).
- **3 a day vs 2 a day:** views per upload were **47 at 2 a day** (Oct 23–26: 327 views / 7 uploads) and **54 at 3 a day** (Oct 27–Nov 5: 1,606 / 30). Per-video views did **not** drop at 3 a day, so there's no case for going back to 2. December's 1 a day averages **107 per upload** (1,598 / 15), or 73 without turmeric. Total daily views were higher at 3 a day (about 161) than at 1 a day (107). Keep **3 a day as the target** once the cap is lifted.
- **Slot (08:00 / 12:00 / 18:00):** can't be compared. There are no per-video rows, and every December post is at 12:00.
- **Subscribers: 2**, both gained Nov 17. The 1,598 views reported for Dec 1–15 brought none, so the end-card CTAs aren't converting.

## Do more of
- **Claims people already believe or ask out loud**, checked in under 35 seconds: "Does X work for Y?", "Is it true that…?" (cold weather, eggs, turmeric). Test before writing: would a viewer have said this sentence to a friend? If not, pick another topic.
- **Hooks that name the exact thing plus the reason people care**, in beat 1 **and** in the title. Never hide it behind a category word ("your supplement", "your diet").
- **Everyday single foods and drinks** (Food on Trial): about **1 in 3** new videos. One named food per video, varying the food and the angle.
- **Debunks (Hype Check / Myth or Fact): about 1 in 3** new videos. Use strong evidence (a review or trial) and keep the Reality check beat. Rotate the pushback wording and **never copy "Not so fast" or "Half true" exactly.**
- **Common aches and everyday complaints** (back, sleep, gut, energy) as the "who it's for", not a specific diagnosis or injury.
- **New Year habits for the January buffer** (walking, strength basics, sleep routine, protein, cutting back on drinking). Frame them as habits or myths to check, never as weight-loss pressure.
- **Videos of 22–30s:** aim for the short end, with the answer landing by beat 3.
- **A subscribe reason tied to the series in the last beat.** Reword it every time.
- **Voiceover videos:** the moment any recording appears in `voice/`, it goes first (none yet; `voice/` only holds USED.txt).

## Do less of
- **Anything over 35s:** 21, 29 and 33 views. Treat **35s as a hard ceiling** until per-video data says otherwise.
- **3-things lists:** both tried in December were also over 37s, so the format isn't proven bad. Rest it in this buffer; if it comes back, keep it under 32s.
- **Narrow injuries and clinic treatments** (achilles injections).
- **New worries about a product** viewers weren't asking about (glucosamine and memory, plant-milk nutrient gaps). They did poorly, and they're harder to keep fair when the evidence is observational or modelled.
- **Category or abstract hooks:** "your joint supplement", "modern life", "ultra-processed food".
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
Last 3 new scripts: x-vs-y (Dec 13, zinc, 27.4s, 7 beats, Hype Check), quick-explainer (Dec 15, holiday weight, 31.6s, 8, Myth or Fact), what-happens-when (Dec 17, walk after a meal, 23.8s, 6, Stronger for Longer). Format, series and length all varied.
- Keep the `"format"` and `"series"` fields on every script.
- Next new videos: **myth-vs-fact**, then **x-vs-y**, then **quick-explainer**. Never repeat a format on consecutive new videos.
- Next series: **Food on Trial**, then **Her Health**, then **Body Clock** or **Myth or Fact**.
- Length: next 3 new videos roughly **29s (7 beats)**, **24s (6 beats)**, **33s (8 beats)**. No two in a row within 3s of each other; stay within **22–35s**.

Posting rate: **1 a day while Metricool caps at 20/month; 3 a day once the limit is raised.**

## Keep it monetizable
Since July 16, 2026, YouTube doesn't monetize repetitive or templated content with little variation between videos ("inauthentic content"). Every video must look and read different from the last one:
- Change the palette, particle style, tag line, label wording and beat structure each time (use 6, 7 and 8 beats).
- Vary length between about 22 and 35 seconds (longer videos have flopped, see Do less of).
- Vary the hook pattern. "If you ___, read this" is close to a template; rest it, in titles too. The debunk lead must not become a template either. Never use "___? Not so fast." twice in a row or more than once in any 5 videos, and alternate debunks with how-tos, comparisons and explainers. Change the pushback line, format and palette on every debunk.
- Make each one teach something specific; never pad with generic lines.
- Don't let one topic area dominate. Debunks must cover different products and complaints (not a run of joint supplements: turmeric and glucosamine were both joints, so no joint supplement before mid-January), and food staples must not become a run of "study says food X linked to Y". No more than 1 Hype Check and no more than 1 Food on Trial in any 2 consecutive posts.
- The "[thing] for [complaint]?" hook must not become a template either: use it in at most 1 of any 3 new videos, and phrase the others differently while still naming the thing.
- Series are labels, not templates: format, palette, hook and length still change every episode.
- Owner voiceover videos (from `voice/`) add a human, non-templated element; use any that are available first. **None recorded yet.** This is still the biggest anti-template safeguard left unused.
- Same-day videos must differ in format, hook style, palette and tag line. Vary the "The study" / middle label wording (keep the Reality check beat itself) and the CTA line.

## Experiments queue (Dec 19–21, then January)
**Results from last time:** (1) *Length or list format?* Achilles (41.6s, not a list) got 29, so the over-35s problem isn't only the 3-things format. The short videos split (113 and 38), so the 35s ceiling stays as a working rule, not a proven one. (2) and (3) are still running, below.
1. **Does naming the thing plus the complaint bring back the turmeric result?** Dec 19 zinc matches turmeric on series, title pattern and length (27.4s vs 28.8s), on a question people already ask. Above ~200: make this hook the first choice for debunks. Under ~80: treat turmeric as a one-off and stop designing around it.
2. **Is Sunday better?** Dec 20 walk-after-a-meal comes from the weakest series (Stronger for Longer, avg 49), so it's a tough, useful test. Above ~110: Sunday probably helps, so put the strongest video on Sunday Jan 3 and every Sunday after. Under ~70: the topics did the work, so stop planning around the day. Zinc's tail from Saturday can inflate Dec 20; compare the two days together.
3. **A belief people say out loud, in under 30 seconds** (make Dec 21, post in January): a **Food on Trial** myth-vs-fact, ~29s, 7 beats, on one everyday food or drink and one thing people already say about it. Write the hook as the sentence people actually say, not "___? Not so fast." Compare with the 112 single-food average.

**Owner action needed:** (a) **Per-video stats:** reconnect the YouTube account in Metricool (video stats have never synced; raised every review since Nov 10). **Or approve vidIQ credits:** the connected vidIQ account's analytics tool advertises per-video views and average view duration for 5 credits a call. Don't spend vidIQ credits until the owner writes "vidIQ credits OK" at the top of this file; the free `vidiq_user_channels` lookup (0 credits) is fine for subscriber and total-view counts. (b) **Raise the Metricool plan** or hand-upload videos: posting will probably stop after Dec 20 until Jan 1. (c) **Record a script from `VOICE_SCRIPTS.md`** into `voice/`. Sixty text-only videos have brought 2 subscribers, and a human voice is the biggest change not yet tried.
