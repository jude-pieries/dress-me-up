# "Dress Me Up" — Phased Build Plan

A roadmap for building the app, structured so the **core try-on feature ships first** and the harder, more regulated, more speculative features come in deliberate later phases.

---

## The strategic picture (read this first)

Before the phases, three decisions will make or break this build:

**1. The core feature is the hardest thing in the app.** Constructing a 3D representation of a person from a photo and draping a garment on it *with accurate size, length and fit* is a frontier computer-vision problem. Google (Doppl), Amazon, Zalando, 3DLOOK, Revery.ai and others have spent years on it. You should **not** build this from scratch. The plan assumes you integrate existing try-on models/APIs and focus your effort on the product around them.

**2. "3D picture" vs. what's actually pragmatic.** There are two very different technical paths:

- **2D image-based try-on** (diffusion models such as IDM-VTON, OOTDiffusion, or the TryOnDiffusion approach): you feed a photo of the person + a photo of the garment, and get back a photorealistic image of them wearing it. Achievable today, looks great, relatively cheap.
- **True 3D reconstruction + cloth simulation** (parametric body models like SMPL-X, monocular reconstruction like PIFuHD/ICON, then physically simulating fabric draping): much harder, much slower, much more expensive — but this is what you actually need for *accurate* fit/size/length.

My recommendation: **ship 2D photorealistic try-on as the v1 "core," and treat true 3D + fit accuracy as a later, separately-scoped phase.** It gets you a wow-factor product in front of users far sooner.

**3. Size/fit is a separate sub-problem from "show me wearing it."** A picture doesn't tell you if a size 12 will fit. Accurate fit recommendation needs body *measurements* + the garment's *size spec*. That's its own engine (companies like Bold Metrics, Fit Analytics and 3DLOOK exist purely to do this). Keep it mentally separate from the visual try-on.

---

## If you only build one thing (the true MVP)

> Take a photo of yourself + a photo of a garment → get a photorealistic image of you wearing it, with a basic colour/length preview and a rough size suggestion.

Everything else in your list is an enhancement layered on top of that loop. Get that loop working and loved before touching commerce, banking, or logistics.

---

## Phase 0 — Foundation & feasibility (2–4 weeks)

**Goal:** de-risk before writing the real app.

- **Feasibility spike on try-on.** Build a throwaway prototype calling 2–3 try-on options (a hosted API and an open-source model you self-host) and judge quality on real photos. This single decision drives your whole stack and cost model.
- **Build-vs-buy decision** for: try-on rendering, body-measurement extraction, and avatar generation.
- **Privacy & data architecture.** You'll be handling body photos, and later bank data, calendars and location — among the most sensitive PII there is. Decide on-device vs. cloud processing, encryption, retention, and consent flows now. (NZ Privacy Act 2020 / GDPR if you have EU users.)
- **Pick the platform.** Mobile-first (iOS/Android, likely React Native or Flutter for one codebase) with a cloud backend for the heavy ML.
- **Define the data model** for users, garments, outfits, stores, and recommendations so later phases slot in cleanly.

**Deliverable:** a quality verdict on try-on, a chosen stack, and a privacy design doc.

---

## Phase 1 — CORE: "See yourself in a garment" (the headline feature)

**Goal:** deliver the feature you asked to come first.

- Photo capture / upload of the user (guided shots for best results).
- Photo capture / upload of a garment (t-shirt, pants, scarf, etc.).
- **Try-on rendering** → produce a realistic image of the user wearing the garment.
- **Colour preview** — let the user see the garment in available colourways.
- **Length & fit preview** — visualise different sizes/lengths (initially visual approximation, not guaranteed accuracy).
- **Basic size suggestion** — from rough measurements (from the photo and/or a few user-entered numbers like height) + garment size chart.
- Save looks; simple gallery.

> ✅ Covers your core ask: *"construct a 3D picture… dress a garment… suggest size, colour, length and fit by showing you a 3D image of you wearing the garment."*

**Tech notes:** start with 2D diffusion try-on. If you committed to true 3D, this phase roughly doubles in effort — be honest with yourself about that. Size suggestion in v1 can be a simple rules engine over a size chart; accuracy improves in Phase 6.

---

## Phase 2 — Styling intelligence (accessories & complementary items)

**Goal:** turn a single garment into a styled look.

- **Accessory & complementary-item suggestions** for a chosen garment (colour theory + style rules + a recommendation model that improves with data).
- Suggestions drawn from a catalogue — **start with ONE store/catalogue** (your own data or a single affiliate feed). Multi-store comes in Phase 3.
- Categorise suggestions by the buckets you described: **on special**, **premium quality**, and **user-prompted** ("show me something bold / formal / under $50").
- Let users try the accessories on in the same try-on view.

> ✅ Covers: *"suggest accessories that complement the garment"* and the *special / premium / random-prompt* sourcing buckets (single-store version).

**Tech notes:** a cold-start recommender (rules + embeddings on garment images) is fine before you have behavioural data. Don't over-engineer the ML here early.

---

## Phase 3 — Commerce, budget & savings

**Goal:** make it a shopping tool, across multiple stores.

- **Multi-store catalogue integration** via official APIs / affiliate feeds (e.g. retailer APIs, affiliate networks). *Avoid scraping competitors' sites* — it's a terms-of-service and legal minefield; use sanctioned feeds.
- **Budget-driven outfit assembly** — "dress me for $150" → optimiser picks a coherent outfit within budget.
- **"Stretch the budget"** — show what an extra $X unlocks.
- **Savings calculator** — compute how much following the cross-store suggestions saves vs. buying everything in one store.
- **Time-saved estimate** — model the rough hours saved vs. shopping in person (travel + browsing + fitting), shown as an estimate with stated assumptions.

> ✅ Covers: *budget dress-up, extra-spend suggestions, cross-store savings, multi-store sourcing,* and *time-saved estimate.*

**Tech notes:** budget assembly is a constrained optimisation / knapsack-style problem — very tractable. The time-saved figure should be transparent ("based on ~Xh average shopping trip") so it reads as honest, not made-up.

---

## Phase 4 — Financial wellbeing layer (handle with care)

**Goal:** the "should you actually buy this?" conscience. **This is the most legally sensitive phase — sequence it deliberately.**

- **Bank / expense awareness** via *open banking with explicit consent* (in NZ this is the emerging open-banking framework; elsewhere, providers like Plaid/Akahu/TrueLayer). Never screen-scrape banking credentials.
- **Affordability nudges** — given balance + upcoming planned expenses, flag whether a dress-up is sensible.
- **Consequence reminders** if the user proceeds anyway — framed supportively, not preachily.
- The "**food on the table matters more than dressing up**" message: this is a genuine wellbeing nudge. Design the tone carefully and with empathy — a heavy-handed version will feel judgmental and drive users away.

> ✅ Covers: *financial advice from bank balance + planned expenses, persistence reminders, "cut corners / essentials first" messaging.*

> ⚠️ **Major caveat — get advice before building this.** Telling someone whether a purchase is a good financial idea can legally constitute **regulated financial advice**. In New Zealand that brings the Financial Markets Conduct regime and the FMA into play; most jurisdictions have an equivalent. Strongly consider framing this as **neutral budgeting information** ("here's your balance and what's coming up") rather than **advice** ("you should / shouldn't buy"), and run it past a lawyer. This framing choice may decide whether the feature is even viable. I'm not a lawyer and this isn't legal advice — treat it as a flag to investigate, not a conclusion.

---

## Phase 5 — Proactive styling & shopping logistics

**Goal:** the app starts working *for* you.

- **Behavioural learning** — after observing buying patterns, proactively show *"here's how this week's specials would look on you."*
- **Store-visit sequencing** — once a look is finalised, suggest the order to visit stores based on **live traffic** and **in-store stock availability** (Maps/Directions APIs + store inventory data).
- **Calendar-aware dress-up day planning** — read the user's calendar + their to-dos for the day, and produce a plan: when to leave, estimated arrival times per stop, fitted around existing commitments.

> ✅ Covers: *proactive "you in the latest specials," store-visit sequencing by traffic/stock,* and *calendar-based dress-up day planning with departure/arrival times.*

**Tech notes:** sequencing is a travelling-salesman-with-time-windows problem layered on a maps routing API. Calendar planning needs OAuth into Google/Apple calendars. Stock availability is the weak link — depends entirely on retailers exposing it; degrade gracefully when they don't.

---

## Phase 6 — Accuracy & true 3D (the long game)

**Goal:** make fit recommendations trustworthy, not just pretty.

- Upgrade from 2D try-on to **true 3D body reconstruction + garment draping** if quality demands it.
- **Measurement extraction** (from photos and/or guided AR scan) feeding a real **size-recommendation engine**.
- Returns/fit feedback loop to train the size model on real outcomes.

This is deliberately last because it's the highest-effort, lowest-immediate-payoff work — and you can learn a lot about whether users even care about precise fit from Phases 1–5 first.

---

## Feature → phase traceability (so nothing got dropped)

| Your requirement | Phase |
|---|---|
| Construct a 3D picture of the person | 1 (visual), 6 (true 3D) |
| Dress a garment on the person | 1 |
| Suggest size, colour, length, fit visually | 1 (basic), 6 (accurate) |
| Suggest complementary accessories | 2 |
| Accessories from same or other stores | 2 (single), 3 (multi) |
| Sourcing: on special / premium / random prompt | 2 |
| Dress-up within a budget | 3 |
| "What you can do for extra spend" | 3 |
| Savings vs. single-store buying | 3 |
| Time-saved-vs-in-person estimate | 3 |
| Financial advice from bank + planned expenses | 4 |
| Persistence reminders / consequences | 4 |
| "Food on the table > dressing up" nudge | 4 |
| Proactive "you in the latest specials" | 5 |
| Store-visit sequencing (traffic, stock) | 5 |
| Calendar-based dress-up day planning | 5 |

---

## Suggested stack (starting point, not gospel)

- **Client:** React Native or Flutter (one codebase, camera-heavy).
- **Backend:** Python (FastAPI) — best ecosystem for the ML pieces.
- **Try-on ML:** hosted try-on API to start; self-hosted open-source model (IDM-VTON / OOTDiffusion class) as you scale to control cost.
- **3D (Phase 6):** SMPL-X body model; PIFuHD/ICON-class reconstruction; cloth simulation.
- **Commerce:** retailer/affiliate feeds (not scraping).
- **Open banking:** Akahu (NZ), or Plaid/TrueLayer (international) — consent-based.
- **Maps/routing:** Google Maps Platform (Directions + traffic).
- **Calendar:** Google Calendar API / Apple EventKit via OAuth.
- **Data/infra:** Postgres + object storage for images, a vector store for style embeddings.

---

## The hard truths worth internalising

1. **Photorealistic try-on quality is the entire product.** If it looks uncanny, nothing downstream matters. Spend disproportionate effort here in Phase 1.
2. **Each later phase is effectively its own startup's worth of complexity** (open banking, maps logistics, multi-retailer commerce). Resist building them in parallel.
3. **Privacy is existential, not a checkbox.** Body photos + bank data + location + calendar in one app is a breach-magnitude profile. Minimise what you store; prefer on-device where you can.
4. **The financial-advice feature may need to be reframed as neutral budgeting info** to be legally viable — decide this *before* building it.
5. **"In-store stock availability" and "competitor specials" depend on data you may not be able to get** cleanly. Design those features to degrade gracefully.
6. **Timelines:** even leaning hard on existing models, a polished Phase 1 is realistically several engineer-months, and the full vision is a multi-year effort for a small team. Phasing is what keeps you shipping value the whole way.
