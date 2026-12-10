# Channel strategy

The performance review task rewrites this file every 3 days from real YouTube numbers in Metricool. The daily autopilot reads it before picking topics.

_Last updated: 2026-12-10. Data: **best day yet, from one Short.** Metricool now reports Dec 4–6: **151, 189 and 578 channel views**, one 12:00 ET Short each day. Dec 6 was turmeric (Hype Check, "Turmeric for knee pain? Not so fast."). Channel total through Dec 6: **3,527 views** (**+915 since the Dec 7 review**; Dec 3 was revised from 85 to 82). Dec 7 isn't reported yet, and Dec 8–9 have no view figures. Dec 7, 8 and 9 all show **PUBLISHED** in Metricool, so 51 Shorts are live. **Subscribers: 2** (unchanged since Nov 17). Metricool still returns **no per-video stats** (10th review in a row, re-checked Oct 23–Dec 10). The video list returns 3 October titles with every stat empty, so all patterns below come from days with a single upload, and they're tentative._

_Monetization (YPP): 2 / 1,000 subs (0.2%) and 3,527 / 10M Shorts views in 90 days (0.035%; 0.018% of the 20M bar from Feb 1, 2027). Fan-funding tier: 2 / 500 subs (0.4%), 3,527 / 3M views (0.12%). The whole channel is still inside the 90-day window, so 3,527 is also the 90-day total._

## Posting: 1 a day at 12:00 ET (Metricool cap)
October and November each stopped at exactly **20 posts** ("You have reached your Metricool account limit"). December posts keep going through, which fits a **20-a-month cap that resets on the 1st** (still inferred, not confirmed with Metricool). December has used **9 of ~20** (Dec 1–9), so 1 a day lasts to about **Dec 20**, then pauses until Jan 1 unless the owner raises the plan.

Until the owner upgrades the plan, or writes "Metricool limit raised" at the top of this file:
- **Schedule 1 a day at 12:00 ET**, only that day's post, and confirm it with `getScheduledPosts`. Put any `ERROR` at the top of the run summary. If a post errors before Dec 20, the cap is lower than 20: stop and report.
- **Backlog order (changed this review: glucosamine moves up to test the turmeric result; night-shift moves to the end because Dec 9 was also a night-owl/work Body Clock video):**
  1. Dec 10 `2026-11-08-modern-life-gut` (29s, 3 shifts). **Retitle**: no "If you live a modern life, read this". Use a question, e.g. "Is modern life thinning out your gut bacteria? #shorts" (keep within 60 characters).
  2. Dec 11 `2026-12-08-glucosamine-memory-question` (37.8s, 3-things, **Hype Check**). Title in the turmeric pattern: "Hype Check: glucosamine and your memory #shorts".
  3. Dec 12 `2026-12-04-upf-two-weeks-brain` (35s, Food on Trial)
  4. Dec 13 `2026-12-05-cold-weather-catch-cold` (22.6s, **first Myth or Fact**)
  5. Dec 14 `2026-12-06-achilles-shot-vs-sham` (41.6s, Stronger for Longer)
  6. Dec 15 `2026-12-07-plant-milk-swap-nutrients` (29.6s, Myth or Fact)
  7. Dec 16 `2026-12-09-polyphenol-plate-heart` (26.2s, Food on Trial)
  8. Dec 17 `2026-11-10-night-shift-body-clock` (32s). Retitle: no "If you work nights, read this".
  Dec 18–20: new videos (see below). Drop the stale AHA-abstract ones (`energy-drink-reports`, `bp-night-dip-wearable`).
- **Retitle every "read this" backlog video when you schedule it.** Metricool sets the title at scheduling. Use a question or a claim to check, and keep any number matching the script.
- **New videos: make 1 every other day** until the unposted backlog is down to 5. There are 8 waiting now and only ~11 December slots. A new **Hype Check or Myth or Fact debunk of a popular supplement or remedy** may jump the queue, to the next free slot after Dec 11.

## Series (owner request, Nov 18; keep this section in every rewrite)
Every new video belongs to one of 6 named series (Myth or Fact, Food on Trial, Body Clock, Stronger for Longer, Her Health, Hype Check). The rules are in `PIPELINE.md` step 5b, and the channel copy is in `CHANNEL.md`. Channel views on single-upload days, by series:
- **Hype Check: 578** (turmeric, Dec 6; 1 video)
- **Body Clock: 151** (lonely sleep waves, Dec 4; night-owl Dec 9 not reported yet)
- **Food on Trial: avg 136** (oatmeal 82, eggs 189)
- **Stronger for Longer: 15** (four-minute strength, Dec 2; bones Dec 7 not reported yet)
- **Her Health:** midlife (Dec 8), not reported yet. **Myth or Fact:** first episode Dec 13.

## What's working
No per-video data (Metricool's YouTube video stats return empty). Channel daily views (Metricool YTEV02) on days with exactly **one** upload are the closest thing to a per-video number. Views were 0–3 a day on Nov 18–29 with no uploads, so nearly all of each day's views come from that day's and the last few days' Shorts.

| Day | Short (12:00 ET in Dec) | Hook (beat 1) / title | Series, format, length | Channel views that day |
|---|---|---|---|---|
| Dec 6 (Sun) | turmeric-knee-pain | "Turmeric for knee pain? Not so fast." / "Hype Check: turmeric for knee pain" | Hype Check, myth-vs-fact, 28.8s, 7 beats | **578** |
| Dec 5 | eggs-brain-alzheimers | "If you never eat eggs, read this." / "Eggs 5x a week and Alzheimer's risk" | Food on Trial, quick-explainer, 32.2s, 7 | **189** |
| Dec 4 | lonely-sleep-waves | "Deep sleep waves can get lonely with age." | Body Clock, 24s, 6 | **151** |
| Nov 8 (Sun) | exercise-variety | "Same workout every week? Read this." | —, 7 beats | **112** |
| Dec 3 | oatmeal-cholesterol-myth | "Eating oatmeal for your cholesterol?" | Food on Trial, myth-vs-fact, 34.4s, 8 | **82** |
| Dec 1 | coffee-gut-motility | "Coffee most days? Your gut may have noticed." | (pre-series), what-happens-when, 32.9s, 7 | **66** |
| Nov 6 | bmi-brain-aging | "8,200 adults. 24 years. 3 brain takeaways." | —, 3-things | **23** |
| Dec 2 | four-minute-strength | "Four minutes a day helped people over 65." | Stronger for Longer, 22.2s, 6 | **15** |

- **Debunking a popular remedy was the biggest day ever: 578 views, about 5.7x the Dec 1–5 average (101).** The turmeric Short named a supplement people already buy and a common complaint (knee pain), then pushed back on it in the first line ("Not so fast."). The title gave the series and the claim: "Hype Check: turmeric for knee pain". **This is one data point.** Views were also climbing all week (66, 15, 82, 151, 189), and it was a Sunday. Dec 11 glucosamine is the repeat test.
- **Daily views are rising with steady posting:** Dec 4–6 averaged **306 a day** from 1 upload a day, more than any 3-a-day stretch in Oct–Nov (about 160–180 a day).
- **Number-first hooks are still the weakest:** 23 and 15 views, against an average of **213** for the other 5 December days. Figures belong in beat 2.
- **Everyday food staples are steady but not breakout:** oatmeal 82, coffee 66, eggs 189. They're reliable, but below the debunk.
- **Length shows no clear effect:** 24s got 151 and 22s got 15; 28.8s got 578 and 34.4s got 82. Hook and topic matter more than length here.
- **3 a day vs fewer:** average views per upload were **about 55–61 at 3 a day** (Oct 27–Nov 7) vs **48 at 2 a day**, so per-video views did **not** drop at 3 a day, and there's no case for going back to 2. December's 1 a day averages **180 per upload** (Dec 1–6), but the channel is older now and the content and titles changed, so this doesn't show that fewer uploads are better. Keep **3 a day as the target** once the cap is lifted, and recheck per-upload views in the first week.
- **Slot (08:00 / 12:00 / 18:00):** can't be compared. There are no per-video rows, and every December post is at 12:00.
- **Subscribers: 2**, both gained Nov 17. None came from the 9 December posts, even on the 578-view day, so the end-card CTAs aren't converting yet.

## Do more of
- **Hype Check / Myth or Fact debunks of things people already buy or do for a common complaint.** Examples: a joint, sleep, gut or energy supplement, a kitchen remedy, a viral wellness habit. Lead with the claim as a question, then a short pushback in beat 1. Rotate the pushback wording ("Not so fast.", "Check the label first.", "The trials disagree.", "Half true."). **Never copy "Not so fast" exactly.** Aim for **about 1 in 3** new videos, and only from strong evidence (a review or trial), with the Reality check beat.
- **Titles in the "Series: thing for promise" pattern** when they fit in 60 characters, e.g. "Hype Check: turmeric for knee pain". Vary the order and wording across videos so they don't look templated.
- **Everyday food staples** (Food on Trial): about 1 in 4 new videos, varying the food and the angle.
- **Hooks that put the viewer's habit, food or ache first**, with any number held until beat 2.
- **Common aches and everyday complaints** (knees, back, sleep, gut, energy) as the "who it's for". Keep the hook broad and name a narrow group (over-65s, night workers) in beat 2.
- **A subscribe reason tied to the series in the last beat** (e.g. "Follow for the next supplement on trial"). Reword it every time; 0 subscribers from 1,081 December views means the current CTAs aren't working.
- **Voiceover videos:** the moment any recording appears in `voice/`, it goes first (none yet).

## Do less of
- **Number-first hooks** ("8,200 adults…", "Four minutes a day…"): 23 and 15 views, still the two weakest days.
- **"If you ___" / "read this" hooks and titles.** Two backlog videos still use them (modern-life-gut, night-shift); retitle them at scheduling. Eggs (189) still had "If you never eat eggs, read this" on screen; new scripts must not.
- **Exercise-study topics told as a lab result** (Dec 2: 15). Frame fitness as a habit or a myth to check.
- **Two similar topics within a week** (e.g. night-owl work years Dec 9 and night-shift work), which looks repetitive.
- **Heart and blood-pressure topics:** at most 1 every 2 days.
- **Mouse/lab-only studies:** at most 1 every 3 days.
- **Short-shelf-life news** (conference abstracts): the backlog now waits a week or more.
- **Repeated CTA wording:** never reuse a CTA phrase from the last 10 videos.

## Format mix
Last 3 new scripts (Dec 7–9): myth-vs-fact (29.6s, 7 beats, Myth or Fact), 3-things (37.8s, 8, Hype Check), what-happens-when (26.2s, 6, Food on Trial). Format, length and series all vary. Good.
- Keep the `"format"` and `"series"` fields on every script.
- Next new videos: **myth-vs-fact** (the turmeric winner's format), then **x-vs-y**, then **quick-explainer**. Never repeat a format on consecutive new videos.
- Length: next 3 new videos roughly **29s (7 beats)**, **34s (8 beats)**, **24s (6 beats)**. No two in a row within 3s of each other; stay within 22–45s.

Posting rate: **1 a day while Metricool caps at 20/month; 3 a day once the limit is raised.**

## Keep it monetizable
Since July 16, 2026, YouTube doesn't monetize repetitive or templated content with little variation between videos ("inauthentic content"). Every video must look and read different from the last one:
- Change the palette, particle style, tag line, label wording and beat structure each time (use 6, 7 and 8 beats).
- Vary length between about 22 and 45 seconds.
- Vary the hook pattern. "If you ___, read this" is close to a template; rest it, in titles too. The new debunk lead must not become a template either. Never use "___? Not so fast." twice in a row or more than once in any 5 videos, and alternate debunks with how-tos, comparisons and explainers.
- Make each one teach something specific; never pad with generic lines.
- Don't let one topic area dominate. Debunks must cover different products and complaints (not a run of joint supplements), and food staples must not become a run of "study says food X linked to Y". No more than 1 Hype Check and no more than 1 Food on Trial in any 2 consecutive posts.
- Series are labels, not templates: format, palette, hook and length still change every episode.
- Owner voiceover videos (from `voice/`) add a human, non-templated element; use any that are available first. **None recorded yet.** This is still the biggest anti-template safeguard left unused.
- Same-day videos must differ in format, hook style, palette and tag line. Vary the "The study" / middle label wording (keep the Reality check beat itself) and the CTA line.

## Experiments queue (Dec 10–12)
1. **Does the debunk win repeat?** Dec 11 glucosamine (Hype Check, supplement people take for joints, titled "Hype Check: glucosamine and your memory"). Compare its day's channel views with turmeric (578) and the Dec 1–5 average (101). If it lands above ~300, raise debunks to 1 in 2 new videos; if it's near 100, the turmeric day was mostly the Sunday/momentum lift.
2. **Retitled backlog test:** Dec 10 modern-life-gut posts with a question title instead of "If you live a modern life, read this". Compare with the Dec 4–5 average (170). (Its on-screen hook still says "read this", so this tests the title only.)
3. **Subscriber test:** on the next new script, make the last beat a series-specific reason to follow (e.g. "Follow: one supplement on trial every week"). Check whether YTEV05 (subscribers gained) moves above 0 on its posting day. Also read the Dec 7 bones (Stronger for Longer, habit-question title) and Dec 8 midlife (narrow Her Health hook) results when Metricool reports them; they were last review's broad-vs-narrow hook test.

**Owner action needed (raised every review since Nov 10):** (a) reconnect the YouTube account in Metricool: per-video stats have never synced, so videos can't be ranked directly, and channel stats lag 3–4 days; (b) raise the Metricool plan or hand-upload extra videos. The 20-post cap holds the channel at 1 a day, and posting will stop around Dec 20 until Jan 1, just as daily views reached ~300; (c) record any script in `VOICE_SCRIPTS.md` into `voice/`.
