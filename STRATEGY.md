# Channel strategy

The performance review task rewrites this file every 3 days from real YouTube numbers in Metricool. The daily autopilot reads it before picking topics.

_Last updated: 2026-12-13. Data: **the turmeric spike didn't carry over.** Metricool now reports Dec 7–9: **102, 77 and 21 channel views**, one 12:00 ET Short each day (bones, midlife, night owl). That's an average of **67 a day**, below the Dec 1–5 average (101) and far below turmeric's 578 on Dec 6. Channel total through Dec 9: **3,727 views** (**+200 since the Dec 10 review**). Dec 10–12 have no view figures yet, so the glucosamine repeat test (Dec 11) can't be read. Dec 10, 11 and 12 all show **PUBLISHED** in Metricool, so 54 Shorts are live. **Subscribers: 2** (unchanged since Nov 17). Metricool still returns **no per-video stats** (11th review in a row; the video query for Oct 23–Dec 13 returned 0 rows). All patterns below come from days with a single upload, so they're tentative._

_Monetization (YPP): 2 / 1,000 subs (0.2%) and 3,727 / 10M Shorts views in 90 days (0.037%; 0.019% of the 20M bar from Feb 1, 2027). Fan-funding tier: 2 / 500 subs (0.4%), 3,727 / 3M views (0.12%). The whole channel is inside the 90-day window, so 3,727 is also the 90-day total (through Dec 9, the last reported day)._

## Posting: 1 a day at 12:00 ET (Metricool cap)
October and November each stopped at exactly **20 posts** ("You have reached your Metricool account limit"). That fits a **20-a-month cap that resets on the 1st** (inferred, not confirmed with Metricool). December has used **12 of ~20** (Dec 1–12, all PUBLISHED), so 1 a day lasts to about **Dec 20**, then pauses until Jan 1 unless the owner raises the plan.

Until the owner upgrades the plan, or writes "Metricool limit raised" at the top of this file:
- **Schedule 1 a day at 12:00 ET**, only that day's post, and confirm it with `getScheduledPosts`. Put any `ERROR` at the top of the run summary. If a post errors before Dec 20, the cap is lower than 20: stop and report.
- **Backlog order (changed this review: night-shift is pulled from December, and sleep-score-chasing takes its Dec 17 slot):**
  1. Dec 13 `2026-12-05-cold-weather-catch-cold` (22.6s, 6 beats, quick-explainer, **first Myth or Fact**). Title: "Myth or Fact: cold weather gives you a cold? #shorts". It's seasonal, and Dec 13 is a Sunday like the turmeric day.
  2. Dec 14 `2026-12-06-achilles-shot-vs-sham` (41.6s, 8 beats, x-vs-y, Stronger for Longer). Title it as a claim to check, e.g. "Achilles pain: did a fake shot work as well? #shorts".
  3. Dec 15 `2026-12-07-plant-milk-swap-nutrients` (29.6s, 7 beats, myth-vs-fact, Myth or Fact)
  4. Dec 16 `2026-12-09-polyphenol-plate-heart` (26.2s, 6 beats, what-happens-when, Food on Trial)
  5. Dec 17 `2026-12-11-sleep-score-chasing` (30.2s, 7 beats, myth-vs-fact, Body Clock). It's a debunk of a habit people already have (checking a sleep score), which is closer to the turmeric pattern than night-shift.
  Dec 18–20: new videos made this week (see below), debunks first.
  - **Moved out of December:** `2026-11-10-night-shift-body-clock`. The last night-work Body Clock Short (night owl, Dec 9) got **21 views**, the weakest day since Dec 2, and night-shift's on-screen hook is still "If you work nights, read this." Post it after Jan 1 at the earliest, retitled without "read this".
  - Still dropped: the stale AHA-abstract videos (`energy-drink-reports`, `bp-night-dip-wearable`) and `clocks-fall-back-sleep` (out of season).
- **Retitle every backlog video that says "read this" when you schedule it.** Metricool sets the title at scheduling. Use a question or a claim to check, and keep any number matching the script.
- **New videos: make 1 every other day (Dec 13, 15, 17)** so 3 are ready for Dec 18–20. After the 5 above, the December backlog is empty. A new **Hype Check or Myth or Fact debunk of a popular supplement, remedy or habit** goes first.

## Series (owner request, Nov 18; keep this section in every rewrite)
Every new video belongs to one of 6 named series (Myth or Fact, Food on Trial, Body Clock, Stronger for Longer, Her Health, Hype Check). The rules are in `PIPELINE.md` step 5b, and the channel copy is in `CHANNEL.md`. Channel views on single-upload days, by series (Dec 1–9):
- **Hype Check: 578** (turmeric, Dec 6; 1 video). Glucosamine (Dec 11) not reported yet.
- **Food on Trial: avg 136** (oatmeal 82, eggs 189). UPF (Dec 12) not reported yet.
- **Body Clock: avg 86** (lonely sleep waves 151, night owl 21)
- **Her Health: 77** (midlife, Dec 8; 1 video)
- **Stronger for Longer: avg 59** (four-minute strength 15, bones 102)
- **Myth or Fact:** first episode Dec 13.

## What's working
No per-video data (Metricool's YouTube video stats return empty). Channel daily views (Metricool YTEV02) on days with exactly **one** upload are the closest thing to a per-video number. They also include the tail of the last few days' Shorts, so a big day lifts the next 1–2 days.

| Day | Short (12:00 ET) | Hook (beat 1) / title | Series, format, length | Channel views that day |
|---|---|---|---|---|
| Dec 6 (Sun) | turmeric-knee-pain | "Turmeric for knee pain? Not so fast." / "Hype Check: turmeric for knee pain" | Hype Check, myth-vs-fact, 28.8s, 7 beats | **578** |
| Dec 5 | eggs-brain-alzheimers | "If you never eat eggs, read this." / "Eggs 5x a week and Alzheimer's risk" | Food on Trial, quick-explainer, 32.2s, 7 | **189** |
| Dec 4 | lonely-sleep-waves | "Deep sleep waves can get lonely with age." | Body Clock, 24s, 6 | **151** |
| Dec 7 (Mon) | bones-walking-vs-sport | "If you only walk for your bones..." / title "Is walking enough for your bones?" | Stronger for Longer, x-vs-y, 33s, 8 | **102** |
| Dec 3 | oatmeal-cholesterol-myth | "Eating oatmeal for your cholesterol?" | Food on Trial, myth-vs-fact, 34.4s, 8 | **82** |
| Dec 8 | midlife-wellbeing-not-hormones | "Not every 40s slump is perimenopause." / "Her Health: 40s slump, or not hormones?" | Her Health, x-vs-y, 24.2s, 6 | **77** |
| Dec 1 | coffee-gut-motility | "Coffee most days? Your gut may have noticed." | (pre-series), what-happens-when, 32.9s, 7 | **66** |
| Dec 9 | night-owl-working-life | "Night owl is more than a sleep quirk." / "Night owl? Your body clock and your work years" | Body Clock, 3-things, 41s, 8 | **21** |
| Dec 2 | four-minute-strength | "Four minutes a day helped people over 65." | Stronger for Longer, 22.2s, 6 | **15** |

- **The debunk is still the only breakout, and it was a one-day spike.** Turmeric's 578 was about **5.7x the Dec 1–5 average (101)**. The next three days fell to 102, 77 and 21 (avg **67**), so the spike didn't lift the baseline. That points to the video itself (or the Sunday), not channel momentum. **Dec 11 glucosamine is the deciding test.** Read it at the next review.
- **Baseline without the debunk is about 90 views per upload:** the other 8 December days average **88** (703 views). Daily views aren't trending up any more: Dec 1–5 averaged 101, Dec 7–9 averaged 67.
- **Long, list-style, identity-label hooks did worst:** night owl (41s, 3-things, "Night owl is more than a sleep quirk.") got **21**, the weakest day since Dec 2 and the longest December video. **One data point**, and it was the third day after the spike. Keep new videos under ~35s until a long one does better.
- **Number-first hooks are still the weakest:** Dec 2 "Four minutes a day…" got 15, and Nov 6 "8,200 adults…" got 23. Figures belong in beat 2.
- **Broad vs narrow hook (last review's test):** bones (broad habit question in the title) got **102**; midlife (narrow audience, women in their 40s) got **77**. The gap is small, and bones was the day after turmeric, so it's **inconclusive**.
- **Question vs statement hooks:** without turmeric there's no difference. Question-led days (coffee, oatmeal, bones) avg **83**; statement-led days (four-minute, sleep waves, eggs, midlife, night owl) avg **91**. What the question is about (a product people buy) matters more than the question mark.
- **Everyday food staples are steady:** oatmeal 82, coffee 66, eggs 189 (avg 112), above the non-debunk average of 88.
- **Length:** under 35s, no clear effect (22s got 15, 24s got 151, 29s got 578, 34s got 82). The one 41s video got 21.
- **3 a day vs 2 a day:** views per upload were **47 at 2 a day** (Oct 23–26: 327 views / 7 uploads) and **54 at 3 a day** (Oct 27–Nov 5: 1,606 / 30). Per-video views did **not** drop at 3 a day, so there's no case for going back to 2. December's 1 a day averages **142 per upload** (1,281 / 9), but 88 without turmeric. The channel is older and the content and titles changed, so this doesn't show that fewer uploads are better. Keep **3 a day as the target** once the cap is lifted.
- **Slot (08:00 / 12:00 / 18:00):** can't be compared. There are no per-video rows, and every December post is at 12:00.
- **Subscribers: 2**, both gained Nov 17. None came from 12 December posts (1,281 reported December views), so the end-card CTAs still aren't converting.

## Do more of
- **Hype Check / Myth or Fact debunks of things people already buy or do for a common complaint.** Examples: a joint, sleep, gut or energy supplement, a kitchen or cold-season remedy, a wearable or tracker habit. Lead with the claim as a question, then a short pushback in beat 1. Rotate the pushback wording ("Half true.", "Check the label first.", "The trials disagree.", "Not quite."). **Never copy "Not so fast" exactly.** Aim for **about 1 in 2 of this week's new videos** (raised from 1 in 3), because nothing else has come close to 578. Use only strong evidence (a review or trial), with the Reality check beat. If glucosamine comes in near 100, drop back to 1 in 3.
- **Titles in the "Series: thing for promise" pattern** when they fit in 60 characters, e.g. "Hype Check: turmeric for knee pain". Vary the order and wording so they don't look templated.
- **Everyday food staples** (Food on Trial, avg 112): about 1 in 4 new videos, varying the food and the angle.
- **Hooks that put the viewer's habit, food, product or ache first**, with any number held until beat 2.
- **Common aches and everyday complaints** (knees, back, sleep, gut, energy, colds) as the "who it's for".
- **Seasonal hooks in December:** colds, flu season, holiday eating, winter sleep, vitamin D. They're timely, and they suit Myth or Fact.
- **A subscribe reason tied to the series in the last beat** (e.g. "Follow: one supplement on trial every week"). Reword it every time.
- **Voiceover videos:** the moment any recording appears in `voice/`, it goes first (none yet; `voice/` only holds USED.txt).

## Do less of
- **Long list videos (3-things, 38s+):** night owl, 41s, got 21. Keep new videos at **22–35s** for now.
- **Identity-label hooks** ("Night owl is…", "If you work nights…"). They narrow the audience without naming a product or habit to check.
- **Number-first hooks** ("8,200 adults…", "Four minutes a day…"): 23 and 15 views.
- **"If you ___" / "read this" hooks and titles.** New scripts must not use them. Retitle any that are left at scheduling.
- **Exercise-study topics told as a lab result** (Stronger for Longer avg 59, the lowest series). Frame fitness as a habit or a myth to check.
- **Two similar topics within a week** (e.g. night owl Dec 9 and night-shift). That's why night-shift moved to January.
- **Heart and blood-pressure topics:** at most 1 every 2 days.
- **Mouse/lab-only studies:** at most 1 every 3 days.
- **Short-shelf-life news** (conference abstracts): the backlog waits a week or more.
- **Repeated CTA wording:** never reuse a CTA phrase from the last 10 videos.

## Format mix
Last 3 new scripts: what-happens-when (Dec 9, polyphenol, 26.2s, 6 beats, Food on Trial), myth-vs-fact (Dec 11, sleep-score, 30.2s, 7, Body Clock), plus voiceover scripts only on Dec 12. Format, length and series all vary. Good.
- Keep the `"format"` and `"series"` fields on every script.
- Next new videos: **x-vs-y** (e.g. a supplement vs what the trials found), then **quick-explainer**, then **myth-vs-fact**. Never repeat a format on consecutive new videos. Avoid 3-things until a short one beats 100.
- Length: next 3 new videos roughly **27s (7 beats)**, **33s (8 beats)**, **23s (6 beats)**. No two in a row within 3s of each other; stay within **22–35s** for now (the monetizable range below still allows up to 45s).

Posting rate: **1 a day while Metricool caps at 20/month; 3 a day once the limit is raised.**

## Keep it monetizable
Since July 16, 2026, YouTube doesn't monetize repetitive or templated content with little variation between videos ("inauthentic content"). Every video must look and read different from the last one:
- Change the palette, particle style, tag line, label wording and beat structure each time (use 6, 7 and 8 beats).
- Vary length between about 22 and 45 seconds (22–35s for now, see Format mix).
- Vary the hook pattern. "If you ___, read this" is close to a template; rest it, in titles too. The debunk lead must not become a template either. Never use "___? Not so fast." twice in a row or more than once in any 5 videos, and alternate debunks with how-tos, comparisons and explainers. With debunks rising to about 1 in 2, change the pushback line, format and palette on every one.
- Make each one teach something specific; never pad with generic lines.
- Don't let one topic area dominate. Debunks must cover different products and complaints (not a run of joint supplements: turmeric and glucosamine were both joints, so the next debunk must not be), and food staples must not become a run of "study says food X linked to Y". No more than 1 Hype Check and no more than 1 Food on Trial in any 2 consecutive posts.
- Series are labels, not templates: format, palette, hook and length still change every episode.
- Owner voiceover videos (from `voice/`) add a human, non-templated element; use any that are available first. **None recorded yet.** This is still the biggest anti-template safeguard left unused.
- Same-day videos must differ in format, hook style, palette and tag line. Vary the "The study" / middle label wording (keep the Reality check beat itself) and the CTA line.

## Experiments queue (Dec 13–15)
1. **Does the debunk win repeat?** Read Dec 11 glucosamine (Hype Check, "Hype Check: glucosamine and your memory") when Metricool reports it. Compare with turmeric (578), the non-debunk December average (88) and the Dec 10 modern-life-gut day. Above ~300: debunks stay at 1 in 2 of new videos. Near 100: the turmeric day was the topic (knee pain plus a supplement people buy) or the Sunday, so go back to 1 in 3.
2. **First Myth or Fact, seasonal, on a Sunday:** Dec 13 cold-weather (22.6s, "Cold weather gives you a cold? Half true."). Compare its day with turmeric (also a Sunday debunk, 578) and the Dec 7–9 average (67). If it beats ~200, seasonal myths join debunks as a priority.
3. **Is long the problem?** Dec 14 achilles is 41.6s, the only long video left. If it also lands under ~50 while Dec 15–16 (29.6s, 26.2s) do better, the 22–35s cap stays. Keep checking YTEV05 (subscribers gained) on each day the new series-specific CTA runs; it's been 0 since Nov 17.

**Owner action needed (raised every review since Nov 10):** (a) reconnect the YouTube account in Metricool: per-video stats have never synced, so videos can't be ranked directly, and channel stats lag 3–4 days; (b) raise the Metricool plan or hand-upload extra videos. The 20-post cap holds the channel at 1 a day, and posting will stop around Dec 20 until Jan 1; (c) record any script in `VOICE_SCRIPTS.md` into `voice/`.
