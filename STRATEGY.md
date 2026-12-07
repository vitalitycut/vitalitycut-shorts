# Channel strategy

The performance review task rewrites this file every 3 days from real YouTube numbers in Metricool. The daily autopilot reads it before picking topics.

_Last updated: 2026-12-07. Data: **the restart is reaching viewers.** Metricool now reports Dec 1–3: **66, 15 and 85 channel views** (one 12:00 ET Short each day). Channel total through Dec 3: **2,612 views** (**+166 since the Dec 4 review**). Nov 30 and Dec 4 onward aren't reported yet. Dec 4, 5 and 6 all show **PUBLISHED** in Metricool, so 48 Shorts are live. **Subscribers: 2** (unchanged since Nov 17). Metricool still returns **no per-video rows** (9th review in a row; re-checked Oct 23–Dec 7), so all patterns below come from days with a single upload, and they're tentative._

_Monetization (YPP): 2 / 1,000 subs (0.2%) and 2,612 / 10M Shorts views in 90 days (0.026%; 0.013% of the 20M bar from Feb 1, 2027). Fan-funding tier: 2 / 500 subs (0.4%), 2,612 / 3M views (0.087%). The whole channel is still inside the 90-day window, so 2,612 is also the 90-day total._

## Posting: 1 a day at 12:00 ET (Metricool cap)
October and November each stopped at exactly **20 posts** ("You have reached your Metricool account limit"). December posts keep going through, which fits a **20-a-month cap that resets on the 1st** (still inferred, not confirmed with Metricool). December has used **6 of ~20** (Dec 1–6), so 1 a day lasts to about Dec 20.

Until the owner upgrades the plan, or writes "Metricool limit raised" at the top of this file:
- **Schedule 1 a day at 12:00 ET**, only that day's post, and confirm it with `getScheduledPosts`. Put any `ERROR` at the top of the run summary. If a post errors before Dec 20, the cap is lower than 20: stop and report.
- **Order for the rest of the backlog** (Dec 4 lonely-sleep, Dec 5 eggs and Dec 6 turmeric are now PUBLISHED):
  1. Dec 7 `2026-11-12-bones-walking-vs-sport` (33s, x-vs-y). **Retitle** (the Clip Desk title is an "If you only walk…" hook), e.g. "Is walking enough for your bones? #shorts".
  2. Dec 8 `2026-12-03-midlife-wellbeing-not-hormones` (24s, x-vs-y, Her Health)
  3. Dec 9 `2026-12-01-night-owl-working-life` (41s, 3-things, Body Clock)
  4. Dec 10 `2026-11-08-modern-life-gut` (29s). Retitle: no "If you live a modern life, read this".
  5. Dec 11 `2026-11-10-night-shift-body-clock` (32s). Retitle: no "If you work nights, read this".
  Drop the stale AHA-abstract ones (`energy-drink-reports`, `bp-night-dip-wearable`). From Dec 12, post new videos (one made the day before): Dec 12 `2026-12-04-upf-two-weeks-brain` (35s, Food on Trial), Dec 13 `2026-12-05-cold-weather-catch-cold` (22.6s, **first Myth or Fact**), Dec 14 `2026-12-06-achilles-shot-vs-sham` (41.6s, Stronger for Longer).
- **Retitle the "read this" backlog when scheduling.** The Metricool title is set at scheduling. Use a question or bold claim, and keep any number matching the script.
- **Make 1 new video a day**, with no more than ~5 days of backlog: findings go stale and the cap limits posting.

## Series (owner request, Nov 18; keep this section in every rewrite)
Every new video belongs to one of 6 named series (Myth or Fact, Food on Trial, Body Clock, Stronger for Longer, Her Health, Hype Check); rules in `PIPELINE.md` step 5b, channel copy in `CHANNEL.md`. When per-video data arrives, compare views and subscribers by series. Live so far: Stronger for Longer (Dec 2: 15 views that day), Food on Trial (Dec 3: 85; Dec 5 eggs, not reported yet), Body Clock (Dec 4), Hype Check (Dec 6). Queued: Her Health (Dec 8), Myth or Fact (Dec 13, the first episode).

## What's working
No per-video data (Metricool's YouTube video list returns empty). Channel daily views (Metricool YTEV02) on days with exactly **one** upload are the closest thing to a per-video number:

| Day | Short (all 12:00 ET except Nov) | Hook / title | Series, format, length | Channel views that day |
|---|---|---|---|---|
| Nov 8 | exercise-variety | "Same workout every week? Read this." | —, 7 beats | **112** |
| Dec 3 | oatmeal-cholesterol-myth | "Eating oatmeal for your cholesterol?" / "Food on Trial: oatmeal vs cholesterol" | Food on Trial, myth-vs-fact, 34s, 8 beats | **85** |
| Dec 1 | coffee-gut-motility | "Coffee most days? Your gut may have noticed." | (pre-series), what-happens-when, 33s, 7 beats | **66** |
| Nov 6 | bmi-brain-aging | "8,200 adults. 24 years. 3 brain takeaways." | —, 3-things | **23** |
| Dec 2 | four-minute-strength | "Four minutes a day helped people over 65." | Stronger for Longer, 22s, 6 beats | **15** |

- **Restart confirmed.** Posting days were 15–85 views against a 0–2/day floor with no uploads (Nov 22–29). Fresh uploads still drive almost all views.
- **Hooks about the viewer's own everyday habit or food outperformed number-first or age-narrowed hooks by about 4.6x**: 88 views/day average (112, 85, 66) vs 19 (23, 15). The two weak ones both led with a figure ("8,200 adults", "Four minutes… over 65"), and Dec 2 also narrowed the audience to over-65s in the hook and title. 5 data points, so this is a lead, not a rule.
- **Everyday food and drink staples keep winning.** Coffee (66) and oatmeal (85) in December; the 3 best November days (269–346) also had coffee, dairy, olive oil and peanuts. The weakest December day (15) was an exercise study.
- **Length:** 33–34s (66, 85) beat 22s (15), but the hook and topic changed too, so this can't be separated yet.
- **3 a day vs fewer:** average views per upload were **61 at 3 a day** (10 days, 184 views/day), 48 at 2 a day, and **60 at 1 a day** (5 days: 23, 112, 66, 15, 85). Views per video did **not** drop at 3 a day, so there's no case for going back to 2. Keep **3 a day as the target** once the Metricool cap is lifted.
- **Slot (08:00 / 12:00 / 18:00):** can't be compared. Without per-video rows, the only same-day split would be by slot, and every December post is 12:00.
- **Subscribers: 2**, both gained Nov 17. None from the 6 December posts reported so far, so no CTA or series has earned a subscriber yet.

## Do more of
- **Everyday food and drink staples** (coffee, eggs, oats, dairy, bread, olive oil, nuts, tea, fruit): about **1 in 3** new videos (Food on Trial), varying the food and the angle.
- **Hooks that put the viewer's habit first**, e.g. "Coffee most days? …", "Eating oatmeal for your …?", "Same workout every week?". Rotate the wording: question, "Your ___", bold claim to bust, "Not every ___".
- **Broad-audience framing in beat 1 and the title.** If a study is in a specific group (over-65s, menopause, night workers), name the group in beat 2, not the hook, unless the series is built for that group (Her Health).
- **Evergreen findings:** the backlog waits up to a week to post.
- **Myth or Fact:** the first episode (cold weather, Dec 13) is queued. Make one more in the next 3 new videos, busting a common food or fitness rule.
- **Voiceover videos:** the moment any recording appears in `voice/`, it goes first (none yet).

## Do less of
- **Number-first hooks** ("8,200 adults…", "Four minutes a day…"): 23 and 15 views, the two weakest posting days. Move figures to beat 2 or later.
- **"If you ___" / "read this" hooks and titles.** 3 of the 5 remaining backlog videos still use them in Clip Desk; retitle at scheduling. New scripts since Dec 1 avoid them; keep it that way.
- **Exercise-study topics told as a lab result** (Dec 2: 15). Frame fitness as a habit the viewer can check against ("Is walking enough for…?"), not as trial results.
- **Heart and blood-pressure topics:** at most 1 every 2 days.
- **Mouse/lab-only studies:** at most 1 every 3 days.
- **Short-shelf-life news** (conference abstracts).
- **Repeated CTA wording:** never reuse a CTA phrase from the last 10 videos.

## Format mix
Last 3 new scripts (Dec 4–6): what-happens-when (35s, 7 beats, Food on Trial), quick-explainer (22.6s, 6, Myth or Fact), x-vs-y (41.6s, 8, Stronger for Longer). Format, length and series all vary. Good.
- Keep the `"format"` and `"series"` fields on every script.
- Next new videos: **myth-vs-fact** and **3-things** (both unused in the last 3), then what-happens-when. Never repeat a format on consecutive new videos.
- Length: next 3 new videos roughly **30s (7 beats)**, **38s (8 beats)**, **25s (6 beats)**. No two in a row within 3s of each other, and stay within 22–45s.

Posting rate: **1 a day while Metricool caps at 20/month; 3 a day once the limit is raised.**

## Keep it monetizable
Since July 16, 2026, YouTube doesn't monetize repetitive or templated content with little variation between videos ("inauthentic content"). Every video must look and read different from the last one:
- Change the palette, particle style, tag line, label wording and beat structure each time (use 6, 7 and 8 beats).
- Vary length between about 22 and 45 seconds.
- Vary the hook pattern. "If you ___, read this" is close to a template; rest it, in titles too. The habit-first lead above must also rotate its wording, never "___ most days?" twice in a row.
- Make each one teach something specific; never pad with generic lines.
- Don't let one topic area dominate. The food-staple lead must not become a run of near-identical "study says food X linked to Y" videos: alternate myth-busts, how-tos and comparisons, and vary the foods. No more than 1 Food on Trial in any 2 consecutive posts.
- Series are labels, not templates: format, palette, hook and length still change every episode.
- Owner voiceover videos (from `voice/`) add a human, non-templated element; use any that are available first. **None recorded yet.** Still the biggest anti-template safeguard left unused.
- Same-day videos must differ in format, hook style, palette and tag line. Vary the "The study" / middle label wording (keep the Reality check beat itself) and the CTA line.

## Experiments queue (Dec 7–9)
1. **Hook test, broad vs narrow:** Dec 7 bones posts as a broad habit question ("Is walking enough for your bones?"). Dec 8 midlife keeps a narrow hook ("Not every 40s slump is perimenopause."). Compare each day's channel views with the habit-hook average (88) and the number/narrow average (19).
2. **Length test (carried over):** Dec 4 lonely-sleep (24s) vs Dec 5 eggs (32s) vs Dec 6 turmeric (29s), by channel views once Metricool reports those days. Eggs is also the first food staple with a question/claim title instead of "If you…, read this"; if it lands near 66–85, that supports the food lead.
3. **Number-in-beat-2 test:** on the next new script whose finding has a striking number, open with the habit ("Walk every day?") and put the number in beat 2. Compare with Dec 2 (15 views).

**Owner action needed (raised every review since Nov 10):** (a) reconnect the YouTube account in Metricool, since per-video stats have never synced and channel stats lag 3–5 days, so videos can't be ranked; (b) raise the Metricool plan or hand-upload extra videos: the 20-post cap holds the channel at 1 a day, while 3 a day earned ~184 views/day with no drop per video; (c) record any script in `VOICE_SCRIPTS.md` into `voice/`.
