# Store Page and Demo

- Check the specific [Steamworks event page](https://partner.steamgames.com/doc/marketing/upcoming_events/nextfest) for status, eligibility and deadlines.
- The figures below describe historical cohorts. Use the cited study population and dates when comparing results.
- Strongest predictor of Next Fest wishlist gains is **pre-fest wishlist total** (Spearman r = 0.825). Below **~2,000** pre-fest wishlists, results cluster at the bottom tier.
- Demos launched well before the fest earned **~2.5x** more wishlists than demos launched at fest start.
- Demo→wishlist conversion: median **19.3%** (30th %ile 15.9%, 70th %ile 23.2%). Correlation between conversion rate and total wishlists earned is **weak** — do not tune design around the ratio.
- A demo is a **separate App ID** linked to the base game; disable achievements, use shared Cloud saves.
- Valve publishes **no** demo length target — "15–25 minutes" and "first 60–120 seconds" are unverified (see Basics).

## Basics

### When the store page should go live

The commonly repeated guidance is that the Steam page should be live **6–12+
months before launch** to start wishlist accrual.

> **Status: unverified.** This figure comes from a scoping pass that preceded
> this corpus, not from any dated source in it. No corpus source states a
> page-live lead time.
> What *is* verified is the underlying mechanic: wishlist accrual takes
> calendar time, the New Releases Queue fires once, and Popular Upcoming and
> Discovery Queue key off wishlist totals and velocity — see
> [marketing-and-wishlists.md](marketing-and-wishlists.md). The direction
> ("earlier than you think") is sound; the specific 6–12 month band is not
> sourced here.

The defensible version of the rule: the page must be live long enough before
launch to accumulate the wishlist base your revenue target implies, and long
enough before Next Fest to clear that event's eligibility and benchmark
requirements. Both are calendar constraints that cannot be compressed by
working harder.

### Steam Next Fest schedule

For a release plan, open the [Steamworks event index](https://partner.steamgames.com/doc/marketing/upcoming_events/nextfest).
Check each edition independently. Record its status, registration cutoff and
time zone, demo submission and press preview dates, and eligibility rules.
Leave missing dates unresolved. Avoid inferring deadlines from earlier editions.

For example, as checked on 2026-12-12,
[February 2027](https://partner.steamgames.com/doc/marketing/upcoming_events/nextfest/feb_2027)
was cancelled. For [June 2027](https://partner.steamgames.com/doc/marketing/upcoming_events/nextfest/june_2027),
registration closes April 25, 2027 at 11:59 pm PDT. Recheck before scheduling.

### Valve's own demo guidance

(Source: Steamworks Documentation, "Demos,"
https://partner.steamgames.com/doc/store/application/demos, fetched
2026-07-26.)

**Mechanics.** A demo is a separate App ID linked to the base game, with its
own depots and builds, application type set to "Demo," and the base game's App
ID entered in its config. Shared content should live in a shared depot mounted
into both apps. Disable achievements (use shared Steam Cloud saves instead);
use the overlay/friends API to link to the full game's store page. Steam
auto-generates a library link from demo to full game.

**Quality.** "Customers are generally using the demo to make a purchase
decision on your game. Make sure that what you put out there is high quality
and measures up to the real experience."

**Timing.** Launch-day release is one valid approach; pre-release is
recommended specifically when "customers need to touch the game to really
understand it."

**Length.** Valve gives a principle, not a number: "balance giving the
customer enough content to get them excited, without giving away so much that
they feel like they've experienced everything the game has to offer."

> **On "15–25 minute loop" and "strong first 60–120 seconds."** Both figures
> come from the internal scoping note, **not** from any dated source in this
> corpus. Valve publishes no length target, and no corpus source supplies one.
> Treat both as **unverified**. The underlying reasoning in the scoping note —
> that median demo playtime runs well under the intended length, so the
> opening minutes carry disproportionate weight — is consistent with the
> verified demo-conversion data below, but the specific minute counts are not
> sourced. Design against your own telemetry instead: measure where players
> actually stop.

## Advanced

### Next Fest wishlist benchmarks

(Source: How To Market A Game, "Benchmarks: How Many Wishlists Can I Get From
Steam Next Fest," 2025-03-26 — survey-based, n = 170–174 usable responses per
metric.)

Outcome tiers: Diamond 10,000+; Gold 7,000–9,999; Silver 1,000–6,999; Bronze
0–999 wishlists gained.

**Strongest predictor is pre-fest wishlist total** (Spearman r = 0.825):

| Pre-fest wishlists | n | Min | 30th %ile | Median | 70th %ile | Max |
|---|---|---|---|---|---|---|
| 0-999 | 71 | 41 | 179 | 322 | 485 | 5,880 |
| 1K-10K | 60 | 74 | 549 | 1,006 | 1,722 | 15,614 |
| 10K-100K | 36 | 515 | 2,584 | 5,215 | 9,633 | 17,342 |
| 100K+ | 7 | 5,990 | 9,989 | 12,882 | 27,661 | 57,074 |

Pre-fest **velocity** also correlates (r = 0.819): 0–10 wishlists/day → median
358 earned; 11–100/day → 1,470; 100+/day → 10,229.

**Headline recommendation: at minimum ~2,000 wishlists before Next Fest** for
meaningfully better odds. Below that, results cluster near Bronze.

This is the counterintuitive part worth internalizing: Next Fest amplifies
existing momentum rather than creating it. Entering with nothing produces a
median of 322 wishlists. Entering with 10K–100K produces a median of 5,215.

### Demo conversion metrics

- **Demo Conversion Rate** (played-and-wishlisted ÷ total demo players;
  r = 0.457 to overall success): 30th %ile 12%, **median 16.33%**, 70th %ile
  20%.
- **Page Conversion Rate** (played-and-wishlisted ÷ total wishlisters): sweet
  spot 20–30%.
- **Demos launched well before the fest** (vs. at fest start) earned **~2.5x**
  more wishlists on average — though the correlation is weaker (r = -0.205).

### Do not over-read the demo conversion ratio

(Source: How To Market A Game, "Most people will play your demo and not
wishlist it and that is ok," 2026-06-30.)

Demo-to-wishlist conversion: **median 19.3%**, 30th %ile 15.9%, 70th %ile
23.2% (worked example: 713 players → 175 wishlists = 24.5%). The correlation
between conversion rate and total wishlists earned is **weak** — some titles
earned 15,000+ wishlists at under 15% conversion; others earned ~1,000 at 30%+.

Zukowski's core advice: do not tune game design around a low ratio. Demo
players skew toward highly-engaged genre "sickos" who try everything, not a
representative buyer sample; their real value is seeding word-of-mouth and
creator pickup. Despite variable conversion, his position is that demos remain
"the most powerful marketing tool for generating wishlists" available to an
indie developer.

The practical read: **total wishlists earned is the outcome metric; conversion
rate is a diagnostic**, and a weak one. A demo that reaches 10x more players
at half the conversion rate is the better outcome.

### Scale context

June 2026 Next Fest is reported to have hosted **4,200+ demos**, described as
a record (Source: Tech Insider, 2026 — found via search snippet only, not
independently fetched; **unverified**). Whatever the exact number, the fest is
crowded enough that arriving with no pre-existing audience is the dominant
failure mode, which is what the r = 0.825 pre-fest correlation above measures.

## Cases

Named momentum cases (Source: How To Market A Game, "Games that used momentum
for Steam Next Fest Success," 2026-07-14 — single-game, self- or
press-reported figures illustrating the "recent spike beats slow accumulation"
pattern, **not typical outcomes**):

- **Cat Mail Co.** — 5,293 pre-fest wishlists → 42,000 gained during the fest
  (established team, wholesome/crafting genre).
- **Speak** — 694 pre-fest wishlists → ~13,000 gained, via a viral TikTok
  campaign (developer reported "1 million views") plus the developer's prior
  game *The Matriarch*.
- **I AM YOUR BEAST** — 60,000 wishlists in 2 weeks via an announcement plus
  demo timed to the PC Gaming Show, published by Strange Scaffold.

Full lane detail:
[../corpus/production-business-live/steam-visibility-mechanics.md](../corpus/production-business-live/steam-visibility-mechanics.md).

Practitioner cases on scoping a demo-able slice and on recognizing when
outside help is needed: [../cases/README.md](../cases/README.md),
[../cases/a-short-hike.md](../cases/a-short-hike.md),
[../cases/animal-well.md](../cases/animal-well.md).

## Checklist

- [ ] Confirm the edition, registration, eligibility and build deadlines with Steamworks.
- [ ] Choose demo timing based on build readiness and the current event requirements.
- [ ] Demo is a separate App ID, achievements disabled, shared Cloud saves,
      store-page link wired through the overlay API.
- [ ] Demo length is set from your own playtest telemetry, not from an
      unverified minute count.
- [ ] Success is measured in **total wishlists earned**, not conversion rate.

## Sources

- Steamworks Documentation, "Demos." https://partner.steamgames.com/doc/store/application/demos — no doc date; fetched 2026-07-26.
- Steamworks Documentation, event pages linked above, checked 2026-12-12.
- Chris Zukowski (How To Market A Game), "Benchmarks: How Many Wishlists Can I Get From Steam Next Fest" (2025-03-26). https://howtomarketagame.com/ — accessed 2026-07-26.
- Chris Zukowski, "Most people will play your demo and not wishlist it and that is ok" (2026-06-30). https://howtomarketagame.com/2026/06/30/nobody-plays-demos-and-that-is-ok/ — accessed 2026-07-26.
- Chris Zukowski, "Games that used momentum for Steam Next Fest Success" (2026-07-14). https://howtomarketagame.com/ — accessed 2026-07-26.
- Tech Insider, "Steam Next Fest June 2026: 4,200+ Demos Mark Record Event" (2026) — snippet only, **unverified**; accessed 2026-07-26.

**Marked unverified in this document:** the "store page live 6–12+ months
pre-launch" lead time, the "15–25 minute demo loop" and
"first 60–120 seconds" targets (internal scoping note only; Valve publishes no
length guidance); the 4,200+ June 2026 demo count (search snippet only). The
named momentum cases are self- or press-reported single-game figures, not
survey data. `partner.steamgames.com` pages show no visible publish date;
"fetched" dates are given instead.
