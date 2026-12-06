# Channel strategy

The performance review task rewrites this file every 3 days from real YouTube numbers in Metricool. The daily autopilot reads it before picking topics.

_Last updated: 2026-12-04 (05:50 ET). Data: **posting restarted and works.** Dec 1, 2 and 3 at 12:00 ET all show **PUBLISHED** in Metricool (coffee-gut, four-minute-strength, oatmeal), so 45 Shorts are now live. Channel totals through Nov 29: **2,446 views total** (**+7 since the last review**: Nov 25–29 = 2, 0, 1, 2, 2). Metricool has **not reported channel views for Nov 30 or later**, so the restart's effect can't be measured yet. **Subscribers: 2** (unchanged since Nov 17). Metricool still returns **no per-video rows** (8th review in a row; re-checked Oct 23–Dec 4), so no video can be ranked and every pattern below is tentative._

_Monetization (YPP): 2 / 1,000 subs (0.2%) and 2,446 / 10M Shorts views in 90 days (0.024%; 0.012% of the 20M bar from Feb 1, 2027). Fan-funding tier: 2 / 500 subs (0.4%), 2,446 / 3M views (0.08%). The whole channel is inside the 90-day window, so 2,446 is also the 90-day total._

## Posting: 1 a day at 12:00 ET (Metricool cap)
October and November each stopped at exactly **20 posts** ("You have reached your Metricool account limit"). The December posts went through, which fits a **20-a-month cap that resets on the 1st** (still inferred, not confirmed with Metricool). December has used **3 of ~20**, so 1 a day lasts to about Dec 20.

Until the owner upgrades the plan, or writes "Metricool limit raised" at the top of this file:
- **Schedule 1 a day at 12:00 ET**, only that day's post, and confirm it with `getScheduledPosts`. Put any `ERROR` at the top of the run summary. If a post errors before Dec 20, the cap is lower than 20: stop and report.
- **Order for the rest of the backlog** (lengths still alternate):
  1. Dec 4 `2026-11-08-lonely-sleep-waves` (24s, 6 beats) ← scheduled Dec 4 06:49 ET, PENDING
  2. Dec 5 `2026-11-14-eggs-brain-alzheimers` (32s, quick-explainer, food staple) ← scheduled Dec 5 06:43 ET as "Eggs 5x a week and Alzheimer's risk #shorts", PENDING
  3. Dec 6 `2026-12-02-turmeric-knee-pain` (29s, myth-vs-fact, Hype Check) ← scheduled Dec 6 06:49 ET as "Hype Check: turmeric for knee pain #shorts", PENDING
  4. Dec 7 `2026-11-12-bones-walking-vs-sport` (33s, x-vs-y)
  5. Dec 8 `2026-12-03-midlife-wellbeing-not-hormones` (24s, x-vs-y, Her Health)
  6. Dec 9 `2026-12-01-night-owl-working-life` (41s, 3-things, Body Clock)
  7. Dec 10 `2026-11-08-modern-life-gut` (29s)
  8. Dec 11 `2026-11-10-night-shift-body-clock` (32s): Body Clock 2 days after night-owl, fine.
  Drop the stale AHA-abstract ones (`energy-drink-reports`, `bp-night-dip-wearable`). From Dec 12, post new videos (one made the day before). First up: Dec 12 `2026-12-04-upf-two-weeks-brain` (35s, what-happens-when, Food on Trial), then Dec 13 `2026-12-05-cold-weather-catch-cold` (22.6s, quick-explainer, **first Myth or Fact**), then Dec 14 `2026-12-06-achilles-shot-vs-sham` (41.6s, x-vs-y, Stronger for Longer).
- **Retitle the "read this" backlog when scheduling.** The Metricool title is set at scheduling, so don't reuse the Clip Desk title for eggs, modern-life or night-shift. Use a question or bold claim instead, e.g. "Eggs 5x a week and Alzheimer's risk #shorts" or "Do eggs help an aging brain? #shorts" (keep any number matching the script).
- **Make 1 new video a day** (the backlog is 8 usable videos, enough to Dec 11). Don't build more than ~5 days of backlog: findings go stale and the cap limits posting.

## Series (owner request, Nov 18; keep this section in every rewrite)
Every new video belongs to one of 6 named series (Myth or Fact, Food on Trial, Body Clock, Stronger for Longer, Her Health, Hype Check); rules in `PIPELINE.md` step 5b, channel copy in `CHANNEL.md`. When per-video data arrives, compare views and subscribers by series. So far live: Stronger for Longer (Dec 2), Food on Trial (Dec 3). Queued: Hype Check, Her Health, Body Clock. **Myth or Fact has no episode yet.**

## What's working
No per-video data yet (Metricool's YouTube video list returns empty). Channel daily views (Metricool YTEV02), grouped by how many Shorts went up that day:

| Uploads that day | Days | Avg channel views/day | Per upload |
|---|---|---|---|
| 0 (Nov 9–29, Nov 18 missing) | 20 | 3 (17, 5, 6, 4, 5, 1, 2, 1, 11, 3, 3, 1, 2, 2, 1, 2, 0, 1, 2, 2) | — |
| 1 (Nov 6, Nov 8) | 2 | 68 (23 and 112) | 68 |
| 2 (Oct 24–26, Oct 31) | 4 | 97 | 48 |
| 3 (Oct 27–30, Nov 1–5, Nov 7) | 10 | 184 | 61 |
| 1 (Dec 1–3, restart) | 3 | not reported yet | — |

- **Fresh uploads drive almost all views.** With no uploads the channel sat at 0–2 views/day for Nov 22–29. Each new Short was worth ~50–70 views on its first day and little after.
- **3 a day didn't lower views per upload** (61 vs 48 at 2 a day, 68 at 1 a day). No case for going back to 2. **Keep 3 a day as the target once the Metricool cap is lifted**; while capped, 1 a day.
- **The 3 best days (Nov 2: 346, Nov 7: 307, Nov 1: 269) all had everyday food/drink staples** (olive oil before carbs; peanuts → brain; coffee vs decaf → dementia, full-fat dairy myth). Heart/BP-heavy days (Nov 3–5) averaged 151. 3 days, no per-video split: **still only a lead.**
- **Weakest single-upload day:** stats-first hook "8,200 adults. 24 years. 3 brain takeaways." (Nov 6): 23 views vs 112 for "Same workout every week? Read this." (Nov 8). One comparison only.
- **Subscribers: 2**, both gained Nov 17. Too few to credit any CTA or series.
- **Slot (08:00 / 12:00 / 18:00) can't be compared** without per-video views; all December posts are 12:00.

## Do more of
- **Everyday food and drink staples** (coffee, dairy, eggs, oats, bread, olive oil, nuts, tea, fruit): on all 3 best days. About **1 in 3** videos (Food on Trial).
- **A first Myth or Fact episode** within the next 3 new videos: busting a popular fitness or food rule with a bold-claim hook.
- **Personal habit hooks** that name something the viewer does, rotating the wording (question, "Your ___", bold claim to bust, "Not every ___").
- **Evergreen findings:** the backlog waits up to a week to post, so prefer results that stay true for weeks.
- **Women's health / midlife:** about 1 every 2–3 days.
- **Voiceover videos:** the moment any recording appears in `voice/`, it goes first (none yet).

## Do less of
- **"If you ___" / "read this" hooks and titles.** 4 of the 8 remaining backlog videos use them in their Clip Desk titles. The three new Dec scripts avoided them ("Night owl is more than a sleep quirk.", "Turmeric for knee pain? Not so fast.", "Not every 40s slump is perimenopause."); keep it that way and retitle the old ones at scheduling.
- **Stats-first study hooks** ("8,200 adults. 24 years…"). Sample size goes in beat 2 or later.
- **Heart and blood-pressure topics:** at most 1 every 2 days.
- **Mouse/lab-only studies:** at most 1 every 3 days.
- **Short-shelf-life news** (conference abstracts).
- **Repeated CTA wording:** never reuse a CTA phrase from the last 10 videos.

## Format mix
Last 3 new scripts (Dec 1–3): 3-things (41s, 8 beats), myth-vs-fact (29s, 7), x-vs-y (24s, 6). Length and format are varying again, and all three have `series`. Good.
- Keep the `"format"` and `"series"` fields on every script.
- Next new videos: **what-happens-when** and **quick-explainer** (unused since Nov 15), then myth-vs-fact for the first Myth or Fact episode. Never repeat a format on consecutive new videos.
- Length: next 3 new videos roughly **35s (7 beats)**, **22s (6 beats)**, **44s (8 beats)**. No two in a row within 3s of each other.

Posting rate: **1 a day while Metricool caps at 20/month; 3 a day once the limit is raised.**

## Keep it monetizable
Since July 16, 2026, YouTube doesn't monetize repetitive or templated content with little variation between videos ("inauthentic content"). Every video must look and read different from the last one:
- Change the palette, particle style, tag line, label wording and beat structure each time (use 6, 7 and 8 beats).
- Vary length between about 22 and 45 seconds.
- Vary the hook pattern. "If you ___, read this" is close to a template; rest it, in titles too.
- Make each one teach something specific; never pad with generic lines.
- Don't let one topic area dominate. The food-staple lead must not become a run of near-identical "study says food X linked to Y" videos: alternate myth-busts, how-tos and comparisons, and vary the foods.
- Series are labels, not templates: format, palette, hook and length still change every episode.
- Owner voiceover videos (from `voice/`) add a human, non-templated element; use any that are available first. **None recorded yet.** Still the biggest anti-template safeguard left unused.
- Same-day videos must differ in format, hook style, palette and tag line. Vary the "The study" / middle label wording (keep the Reality check beat itself) and the CTA line.

## Experiments queue (Dec 4–6)
1. **Did the restart work?** When Metricool reports Dec 1–3, compare each day's channel views with the 1-upload baseline (23 and 112) and the no-upload floor (~2). Under 20 on a posting day means the Short got almost no reach: check the YouTube URL is live and public.
2. **Length test:** Dec 4 lonely-sleep (24s) vs Dec 5 eggs (32s) vs Dec 6 turmeric (29s), by same-day and next-day channel views. Needs per-video data to be conclusive.
3. **Title test:** Dec 5 eggs goes out with a question/bold-claim title instead of "If you never eat eggs, read this". Compare its first-day channel views with Dec 4 and Dec 6.

**Owner action needed (raised every review since Nov 10):** (a) reconnect the YouTube account in Metricool, since per-video stats have never synced and channel stats lag ~5 days, so videos can't be ranked; (b) raise the Metricool plan or hand-upload extra videos: the 20-post cap holds the channel at 1 a day when 3 a day earned ~184 views/day; (c) record any script in `VOICE_SCRIPTS.md` into `voice/`.
