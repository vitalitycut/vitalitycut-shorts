# Channel strategy

The performance review task rewrites this file every 3 days from real YouTube numbers in Metricool. The daily autopilot reads it before picking topics.

_Last updated: 2027-01-01. Data: **no new view figures since the Dec 31 review.** Metricool's last reported day is still Dec 27 (Dec 28–31 have subscriber counts but no views). Channel total through Dec 27: **4,708 views** (**+0 since Dec 31**). **Subscribers: 3** (no change; 0 gained since Dec 20). Metricool still returns **no per-video stats** (18th review in a row; the video query for Oct 23–Jan 1 returned 0 rows), so Clip Desk stays unmatched. Nothing has posted since Dec 20 and nothing is scheduled yet for Jan 1–7, so the patterns below are unchanged and still tentative (20 single-upload days). **January posting starts today: the Jan 3–5 experiments are the first new data in two weeks.**_

_Monetization (YPP): 3 / 1,000 subs (0.3%) and 4,708 / 10M Shorts views in 90 days (0.047%; 0.024% of the 20M bar from Feb 1, 2027). Fan-funding tier: 3 / 500 subs (0.6%), 4,708 / 3M views (0.16%). The whole channel (from Oct 23) is inside the 90-day window, so 4,708 is also the 90-day total (through Dec 27, the last reported day). The window starts dropping October days from about Jan 21, so the channel needs new views just to hold this figure._

## Posting: 1 a day at 12:00 ET (Metricool cap)
October and November each stopped at exactly **20 posts** ("You have reached your Metricool account limit"). That fits a **20-a-month cap that resets on the 1st** (inferred, not confirmed with Metricool). December has used **20 of ~20** (Dec 1–20, all PUBLISHED).

Until the owner upgrades the plan, or writes "Metricool limit raised" at the top of this file:
- **December buffer is closed.** The planned **Dec 31 buffer video was never made** (no script or video in the repo as of Jan 1, 05:48 ET), so the buffer holds 6 videos (Jan 1–6), not 7.
- **From Jan 1 (today): schedule 1 a day at 12:00 ET**, only that day's post, and confirm it with `getScheduledPosts` (as of 05:48 ET on Jan 1 nothing was scheduled yet). Put any `ERROR` at the top of the run summary. If a post errors before Jan 20, the cap is lower than 20: stop and report.
- **Use the spare days to rebuild a buffer.** On Jan 1–6 the autopilot only has to schedule a buffer video, so also make **1 new video on each of Jan 2, 4 and 6** (following Format mix below) for Jan 7 onward. That keeps a 2–3 video cushion if a run fails.
- **January line-up:**
  1. **Fri Jan 1:** `2026-12-19-coffee-dehydrates-you` (Food on Trial, myth-vs-fact, 29.2s). It names a drink in beat 1, the strongest pattern so far (see What's working).
  2. **Sat Jan 2:** `2026-12-21-heating-pad-vs-ibuprofen` (Her Health, x-vs-y, 24.4s).
  3. **Sun Jan 3:** `2026-12-25-take-the-stairs-heart` (Stronger for Longer, what-happens-when, 25.4s; names the stairs in beat 1; see Experiments #2). Sundays get the strongest video available (see What's working).
  4. **Mon Jan 4:** `2026-12-23-warm-shower-before-bed` (Body Clock, quick-explainer, 31.4s). Keep it off Sunday so it tests the named-thing hook without the Sunday lift (Experiments #1).
  5. **Tue Jan 5:** `2026-12-27-carrots-night-vision` (Myth or Fact, myth-vs-fact, 23.6s; Experiments #3). Not Jan 1–2: coffee (Jan 1) is also a myth-vs-fact.
  6. **Wed Jan 6:** `2026-12-29-butter-vs-plant-oils` (Food on Trial, x-vs-y, 28.2s, 7 beats).
  7. **Thu Jan 7:** the first new January video (the one made Jan 2: Her Health or Hype Check, the slot the missing Dec 31 video was meant to fill). If none was made, make Jan 7's video fresh and post it the same day.
  8. After that, buffer videos in the order made, keeping the series and format rules below. **Every Sunday (Jan 10, 17, 24, 31) gets the strongest unposted video**: one that names a food, drink, product or everyday movement in beat 1 and is 22–30s. `2026-11-10-night-shift-body-clock` is the spare, retitled without "read this"; don't use it in the first week. Still dropped: the stale AHA-abstract videos (`energy-drink-reports`, `bp-night-dip-wearable`) and `clocks-fall-back-sleep` (out of season).
- **If the limit is raised:** post buffer videos right away, 1 a day at first, then build back to 3 a day as new videos are made.
- **Retitle any backlog video that says "read this" when you schedule it.** Metricool sets the title at scheduling. Use a question or a claim to check, and keep any number matching the script.

## Series (owner request, Nov 18; keep this section in every rewrite)
Every new video belongs to one of 6 named series (Myth or Fact, Food on Trial, Body Clock, Stronger for Longer, Her Health, Hype Check). The rules are in `PIPELINE.md` step 5b, and the channel copy is in `CHANNEL.md`. Channel views on single-upload days, by series (Dec 1–20; coffee on Dec 1 and modern-life gut on Dec 10 had no series):
- **Stronger for Longer: avg 137** (four-minute strength 15, bones 102, achilles 29, **walk after a big meal 402**). Both walking videos did well (102, 402); the two that weren't about walking flopped.
- **Hype Check: avg 223, median 59** (turmeric 578, glucosamine 33, zinc 59). Zinc settled the tie-break: turmeric was a one-off.
- **Food on Trial: avg 105** (oatmeal 82, eggs 189, ultra-processed food 60, tea and berries 90). Still the steadiest series: no day under 60. Coffee opens January.
- **Her Health: 77** (midlife; 1 video). Heating pad vs ibuprofen posts Jan 2.
- **Body Clock: avg 66** (lonely sleep waves 151, night owl 21, sleep score 26). Warm shower (Jan 4) is the test of a named object here.
- **Myth or Fact: avg 63** (cold weather 113, plant milk 38, holiday weight 38). Three general-habit hooks; it needs a named thing (Experiments #3).

## What's working
No per-video data (Metricool's YouTube video stats return empty). Channel daily views (Metricool YTEV02) on days with exactly **one** upload are the closest thing to a per-video number. They also include the tail of the last few days' Shorts, but Dec 21 (no upload, **28 views**) shows that tail is small: a day's number is mostly that day's Short.

| Day | Short (12:00 ET) | Hook (beat 1) | Series, format, length | Channel views that day |
|---|---|---|---|---|
| Dec 6 (Sun) | turmeric-knee-pain | "Turmeric for knee pain? Not so fast." | Hype Check, myth-vs-fact, 28.8s, 7 beats | **578** |
| **Dec 20 (Sun)** | walk-after-big-meal | "What a walk does after a big meal." | Stronger for Longer, what-happens-when, 23.8s, 6 | **402** |
| Dec 5 | eggs-brain-alzheimers | "If you never eat eggs, read this." | Food on Trial, quick-explainer, 32.2s, 7 | **189** |
| Dec 4 | lonely-sleep-waves | "Deep sleep waves can get lonely with age." | Body Clock, 24s, 6 | **151** |
| Dec 13 (Sun) | cold-weather-catch-cold | "Cold weather gives you a cold? Half true." | Myth or Fact, quick-explainer, 22.6s, 6 | **113** |
| Dec 7 | bones-walking-vs-sport | "If you only walk for your bones..." | Stronger for Longer, x-vs-y, 33.4s, 8 | **102** |
| Dec 16 | polyphenol-plate-heart | "What happens when tea and berries add up?" | Food on Trial, what-happens-when, 26.2s, 6 | **90** |
| Dec 3 | oatmeal-cholesterol-myth | "Eating oatmeal for your cholesterol?" | Food on Trial, myth-vs-fact, 34.4s, 8 | **82** |
| Dec 8 | midlife-wellbeing-not-hormones | "Not every 40s slump is perimenopause." | Her Health, x-vs-y, 24.2s, 6 | **77** |
| Dec 1 | coffee-gut-motility | "Coffee most days? Your gut may have noticed." | (pre-series), what-happens-when, 32.9s, 7 | **66** |
| Dec 12 (Sat) | upf-two-weeks-brain | "Two weeks of ultra-processed food. Then a scan." | Food on Trial, what-happens-when, 34.8s, 7 | **60** |
| Dec 19 (Sat) | zinc-cold-trials | "Zinc at the first sniffle? The trials disagree." | Hype Check, x-vs-y, 27.4s, 7 | **59** |
| Dec 10 | modern-life-gut | "If you live a modern life, read this." | (pre-series), 29.4s, 7 | **44** |
| Dec 15 | plant-milk-swap-nutrients | "Swapped dairy for plant milk? Myth or fact?" | Myth or Fact, myth-vs-fact, 29.6s, 7 | **38** |
| Dec 18 | holiday-weight-five-pounds | "Everyone gains five pounds over the holidays?" | Myth or Fact, quick-explainer, 31.6s, 8 | **38** |
| Dec 11 | glucosamine-memory-question | "Your joint supplement just got a question mark." | Hype Check, 3-things, 37.8s, 8 | **33** |
| Dec 14 | achilles-shot-vs-sham | "Achilles pain? A fake shot did as well." | Stronger for Longer, x-vs-y, 41.6s, 8 | **29** |
| Dec 17 | sleep-score-chasing | "Checking your sleep score every morning?" | Body Clock, myth-vs-fact, 30.2s, 7 | **26** |
| Dec 9 | night-owl-working-life | "Night owl is more than a sleep quirk." | Body Clock, 3-things, 40.6s, 8 | **21** |
| Dec 2 | four-minute-strength | "Four minutes a day helped people over 65." | Stronger for Longer, 22.2s, 6 | **15** |

- **Sundays win, 3 for 3.** Dec 6 **578**, Dec 13 **113**, Dec 20 **402**: avg **364** vs **66** on the other 17 days (median 59), about **5x**. Two of the three were also strong topics, so part of this is topic, but every Sunday beat both days next to it. Treat Sunday as the best slot of the week until Jan 3 says otherwise.
- **A named thing in beat 1 is still the clearest content pattern, and an everyday movement counts.** Food, drink or product named (coffee, oatmeal, eggs, turmeric, plant milk, tea and berries, zinc): avg **157**, or **87 without turmeric** (median 74). Walking named (bones 102, walk after a meal 402): avg **252**. The other 11 days: avg **55** (median 38). That's about **1.6x** for named foods even without turmeric, and walking is now the best-performing named thing after turmeric.
- **Named products in Hype Check aren't enough on their own:** zinc (59) named a product and a common complaint, like turmeric, and got a tenth of turmeric's views. Experiment #3 from Dec 22 ("Zinc vs turmeric", under ~80) says turmeric was a one-off; don't make "[product] for [complaint]?" Hype Check's default.
- **Over 35 seconds still fails.** Night owl (40.6s) 21, achilles (41.6s) 29, glucosamine (37.8s) 33: avg **28**. The 17 videos of 22–35s average **125** (median 77).
- **The short end looks better now.** 22–27s: avg **141**, median **102** (6 videos, incl. walk 402). 27–35s: avg 117, median **60** (11 videos, incl. turmeric 578). The medians favour shorter; aim for 22–28s on the videos you most want to win, but keep varying length (see Keep it monetizable).
- **Question vs statement hooks: still no difference.** Choose hooks by what's named, not by punctuation.
- **General-habit beliefs flop:** holiday weight 38, sleep score 26, modern life 44, four minutes a day 15. Nothing to picture.
- **Seasonal timing is mixed:** walk after a big meal (Dec 20, just before the holidays) 402 and cold weather (Dec 13) 113 did well; holiday weight (Dec 18) 38 didn't. Timely only helps when the hook also names a thing.
- **Reach bounced on one video, not a trend.** Dec 15–21 averaged 97 a day, but 40 without Dec 20. **The no-upload gap has drained the tail to almost nothing:** Dec 21 **28**, Dec 22 **13**, Dec 25 **3**, Dec 26 **1**, Dec 27 **4**. Old Shorts bring close to zero on their own, so every day without a post is a zero day, and the channel restarts cold on Jan 1. Expect single digits until then.
- **3 a day vs 2 a day (unchanged, no new data):** views per upload were **47 at 2 a day** (Oct 23–26: 327 / 7 uploads) and **55 at 3 a day** (Oct 27–Nov 5: 1,606 / 29). Per-video views did **not** drop at 3 a day, so there's no case for going back to 2. December's 1 a day averages **111 per upload** (2,213 / 20). Total daily views were higher at 3 a day (about 161) than at 1 a day (111). Keep **3 a day as the target** once the cap is lifted.
- **Slot (08:00 / 12:00 / 18:00):** can't be compared. No per-video rows, and every December post is at 12:00. Day of week is the only timing signal (Sundays, above).
- **Subscribers: 3.** The Dec 20 Sunday brought the only new subscriber since Nov 17 (one per ~2,200 December views). End-card CTAs still aren't converting.

## Do more of
- **Put the strongest video on Sunday,** every week: one that names a thing in beat 1 and is 22–30s.
- **One named food, drink, product or everyday movement in beat 1 and in the title** ("Coffee…", "Eggs…", "a walk…", "Tea and berries…"). First test for every topic: can the hook name one thing the viewer can picture or do? If not, pick another topic.
- **Everyday movements** (Stronger for Longer): walking worked twice (102, 402). Next try other movements people already do: taking the stairs, carrying groceries, standing up from a chair, a short stretch. One per video, and never two walking videos in the same week.
- **Bring the named-thing hook into the weak series:** Body Clock (warm shower is the test), Myth or Fact (Experiments #3), Her Health (a heating pad, an iron-rich food).
- **Everyday single foods and drinks** (Food on Trial): about **1 in 3** new videos, one named food per video, varying the food and the angle.
- **Debunks (Hype Check / Myth or Fact): about 1 in 3** new videos, with strong evidence (a review or trial) and the Reality check beat. Rotate pushback wording; **never copy "Not so fast" or "Half true" exactly.**
- **Common aches and everyday complaints** (back, sleep, gut, energy, cramps) as the "who it's for", not a specific diagnosis or injury.
- **New Year habits for the January buffer** (walking, strength basics, sleep routine, protein, cutting back on drinking), framed as habits or myths to check, never as weight-loss pressure. Each still needs a named thing in beat 1.
- **A subscribe reason tied to the series in the last beat.** Reword it every time.
- **Voiceover videos:** the moment any recording appears in `voice/`, it goes first (none yet; `voice/` only holds USED.txt).

## Do less of
- **Anything over 35s:** 21, 29 and 33 views. **35s stays a hard ceiling.**
- **Abstract or general-habit topics with nothing to picture:** "modern life" 44, "your sleep score" 26, "holiday weight" 38, "four minutes a day" 15.
- **"[Product] for [complaint]?" as Hype Check's default:** turmeric 578 but zinc 59. Hype Check needs a product people are actually buying right now, not just any supplement.
- **Weight-gain and weight-change topics.** Holiday weight (38) didn't pay off, and they drift toward weight-loss pressure. Skip them in the New Year buffer.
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
Last 3 new scripts: what-happens-when (Dec 25, take the stairs, 25.4s, 6 beats, Stronger for Longer), myth-vs-fact (Dec 27, carrots and night vision, 23.6s, 6, Myth or Fact), x-vs-y (Dec 29, butter vs plant oils, 28.2s, 7, Food on Trial; hook is a plain claim, "Butter lost this matchup to plant oils."). Format, series and beat count varied.
- Keep the `"format"` and `"series"` fields on every script.
- Next new videos (the Dec 31 slot moved to **Jan 2**): **3-things** or **quick-explainer** (Jan 2; a 3-things list only if it stays under 30s), then **what-happens-when** or **myth-vs-fact** (Jan 4), whichever Jan 2 isn't. Never repeat a format on consecutive new videos.
- Next series: **Her Health** or **Hype Check** (Jan 2, posts Jan 7; Hype Check only with a product people are buying for New Year, not a joint or cold remedy), then **Body Clock** or **Stronger for Longer** (Jan 4, posts Jan 8; not Food on Trial: butter posts Jan 6).
- Length: Jan 2 roughly **32–33s (8 beats)** (butter was 28.2s), then about **24s (6 beats)**. No two in a row within 3s of each other; stay within **22–35s**.
- Hook shapes used lately: a plain claim (warm shower), a quote + question (stairs), a negative claim (carrots), a verdict claim (butter lost to plant oils). Jan 2 should open with a question or a what-happens, not another claim.

Posting rate: **1 a day while Metricool caps at 20/month; 3 a day once the limit is raised.**

## Keep it monetizable
Since July 16, 2026, YouTube doesn't monetize repetitive or templated content with little variation between videos ("inauthentic content"). Every video must look and read different from the last one:
- Change the palette, particle style, tag line, label wording and beat structure each time (use 6, 7 and 8 beats).
- Vary length between about 22 and 35 seconds (longer videos have flopped, see Do less of).
- Vary the hook pattern. "If you ___, read this" is close to a template; rest it, in titles too. The debunk lead must not become a template either. Never use "___? Not so fast." twice in a row or more than once in any 5 videos, and alternate debunks with how-tos, comparisons and explainers. Change the pushback line, format and palette on every debunk.
- **Naming a thing in beat 1 is a rule about content, not a sentence template.** Put the named thing in different positions and sentence shapes: a quote ("'Coffee dehydrates you.'"), a comparison ("Heating pad or ibuprofen?"), a what-happens ("What a walk does…"), a plain claim. Never start 2 videos in a row with the same word pattern.
- Make each one teach something specific; never pad with generic lines.
- Everyday-movement videos follow the same rule: no two walking videos in the same week, and change the movement, angle, format and hook shape each time.
- Don't let one topic area dominate. Debunks must cover different products and complaints (turmeric and glucosamine were both joints, so no joint supplement before mid-January; zinc was colds, so no cold remedy before mid-January), and food staples must not become a run of "study says food X linked to Y". No more than 1 Hype Check and no more than 1 Food on Trial in any 2 consecutive posts.
- The "[thing] for [complaint]?" hook must not become a template either: use it in at most 1 of any 3 new videos, and phrase the others differently while still naming the thing.
- Series are labels, not templates: format, palette, hook and length still change every episode.
- Owner voiceover videos (from `voice/`) add a human, non-templated element; use any that are available first. **None recorded yet.** This is still the biggest anti-template safeguard left unused.
- Same-day videos must differ in format, hook style, palette and tag line. Vary the "The study" / middle label wording (keep the Reality check beat itself) and the CTA line.

## Experiments queue (posts Jan 3–5; results read at the Jan 4, 7 and 10 reviews)
**Status:** nothing has posted since Dec 20 (Metricool cap), so no experiment has a result yet. Metricool's channel views lag 3–4 days, so expect Jan 3–5 numbers at the Jan 7 review at the earliest; judge each at similar ages. All three test videos are made and scheduled in the January line-up: stairs (Sun Jan 3), warm shower (Mon Jan 4), carrots (Tue Jan 5).
1. **Named object in Body Clock, off a Sunday.** Warm shower posts **Mon Jan 4**. Compare with the Body Clock average (66) and the named-food average (87 without turmeric). Above ~90: use the named-thing hook in every series. Under ~50: the effect belongs to food topics and walking, not to the hook.
2. **Is it walking, or any everyday movement?** Take-the-stairs posts **Sun Jan 3**. Above ~200: everyday movements are a lead topic for Stronger for Longer and Sundays. Under ~80 on a Sunday: walking itself is the draw, so plan the next walking video (different angle) for Sun Jan 10.
3. **Can a named thing rescue Myth or Fact?** Carrots posts **Tue Jan 5**. Above ~90 (vs the series' 63): keep Myth or Fact only for named-thing myths. Under ~50: rest Myth or Fact for two weeks.
- Caveat for all three: after 11 days with no uploads (the tail fell to 1–4 views a day), the first January posts may start from a cold channel. Judge Jan 3–5 against Jan 1–2 as well as against December.

**Owner action needed:** (a) **Per-video stats:** reconnect the YouTube account in Metricool (video stats have never synced; raised every review since Nov 10). **Or approve vidIQ credits:** the connected vidIQ account's analytics tool advertises per-video views and average view duration for 5 credits a call. Don't spend vidIQ credits until the owner writes "vidIQ credits OK" at the top of this file; the free `vidiq_user_channels` lookup (0 credits) is fine for subscriber and total-view counts. (b) **Raise the Metricool plan** or hand-upload videos: nothing posts from Dec 21 until Jan 1, and the no-upload days fell to **28** (Dec 21), **13** (Dec 22) and then **1–4** (Dec 25–27) views. The cap should reset today (Jan 1); if today's 12:00 post errors, the cap didn't reset. At 1 a day the cap leaves no room for 3 a day in January. (c) **Record a script from `VOICE_SCRIPTS.md`** into `voice/`. Sixty-two text-only videos have brought 3 subscribers, and a human voice is the biggest change not yet tried.
