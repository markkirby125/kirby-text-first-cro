# Text-First Conversion Rate Optimization (CRO) & Hero Architecture

Operational framework for engineering high-converting, low-friction landing page hero sections by establishing typography as the visual carrier, eliminating decorative graphics, demolishing objections above the fold, and choreographing the visitor scan path. **Scope note:** §1–§10 govern the hero viewport and above-the-fold value/discount hierarchy; §11–§20 extend to adjacent conversion surfaces (post-description conversion hardware, in-line collection widgets, the SERP/title-tag CTR surface, the off-site review surface, the DOM-native lead-magnet document, the paid-traffic advertorial presell page, multi-page pricing parity audits and checkout promo clutter defense, pricing transparency tables, GBP conversion gates, spec-dense structured product descriptions, and authentic in-situ/ingredient photography); §21 codifies the Page-Job Wireframe Split (`10-Point Service Page` vs. `10-Point Blog Post`). When embedding standalone interactive Gemini HTML study aids or SSR utility microsite calculators/magnets, route the asset build to [`kirby-gemini-interactive-study-pages`](../../kirby-gemini-interactive-study-pages/SKILL.md) or [`kirby-linkable-microsite-factory`](../../kirby-linkable-microsite-factory/SKILL.md).

---

## 1. The Time-to-Convince Cost Model & The Amplification Test

### 1.1 The Fundamental CRO Law
> **"Every unvetted or decorative visual added to a hero section increases the time required to convince a prospect to convert."**

Humans communicate and transact through language. Text is the primary carrier of value, intent, capability, and proof. 
* When an unvetted or decorative visual is inserted into the above-the-fold viewport, it forces the human visual cortex to parse layout, iconography, colors, and spatial geometry before or during the reading process.
* This split-second cognitive detour raises cognitive friction, dilutes attention, and increases the bounce rate ("pogo-sticking").
* **The Capability Exception:** Authentic proof assets that directly substantiate physical competence (such as in-situ trade photography defined in Section 7.1) are the structured exception, functioning as instant capability verification rather than decorative fluff.

### 1.2 The Amplification vs. Decoration Test
Every element placed in the hero section must pass this binary test:

| Classification | Definition | Conversion Impact | Action |
|---|---|---|---|
| **Amplification** | An asset that directly clarifies, substantiates, or speeds up comprehension of the core proposition (e.g., authentic in-situ work photo for a local service, or deliberate typographic contrast). | Accelerates conversion; lowers doubt. | **Retain & Stage** |
| **Decoration (Vanity)** | An asset added because a designer or stakeholder felt text-only was "too minimal" or "boring", or generic AI-generated illustrations, stock photos, or abstract 3D shapes. | Increases time-to-convince; depresses conversion. | **Eliminate Immediately** |

### 1.3 The "Too Boring / Too Minimal" Fallacy
When a team complains that a text-first page looks "boring", the defect is never the absence of a graphic. The failure lies in:
1. **Weak Typographic Hierarchy:** Flat font scales, inadequate line-height, or lack of typographic presence.
2. **Ambiguous Messaging:** Vague slogans instead of clear problem-solution framing.
3. **Absence of Staging:** Failure to direct the eye through deliberate contrast, whitespace, and optical positioning.

### 1.4 The Local Trust Paradox (Utilitarian vs. Corporate Agency Templates)
* **The Empirical Observation:** Local homeowners with urgent problems (e.g., 11 p.m. pest emergency, burst pipe) are actively repelled by generic, over-designed corporate templates that signal out-of-town lead brokers or AI-generated sites.
* **The Counter-Intuitive Finding:** A clean, functional, utilitarian website that looks 10-15 years established with a real local phone number and authentic work photos frequently converts at a higher rate than a modern "polished" design.
* **The Distinction:** This is NOT permission for ugly or broken sites. The key differentiator is visual authenticity, operational presence, and zero corporate varnish.
*(Source: Caleb Ulku, "How To Stop Being Invisible On Google". September 2026.)*

### 1.5 The Rotating Carousel / Slider Ban
* **The Reported Split-Test:** Split-tests reportedly show (single-source, unverified) that auto-rotating image carousels and multi-slide hero sliders disorient searchers, elevate cognitive friction, spike bounce rates, and destroy conversion velocity. 
* **The Proposed Mechanism (unverified explanation):** Hero viewport attention is singular. Moving sliders force the human visual cortex to constantly re-parse changing spatial elements, interrupting the visitor's reading rhythm and obscuring the primary value proposition.
* **The Rule:** Strictly ban rotating image sliders, carousels, or animated hero banners. The hero viewport must feature a static, high-contrast, text-dominant anchor.
*(Source: Caleb Ulku, "Can A Service Area Business Rank #1 On Google?". October 2026.)*

### 1.6 The 4-Step Customer Process Architecture
* **The Failure of Corporate Platitudes:** Generic corporate slogans (*"We take pride in our craft"*, *"Customer satisfaction is our mission"*) communicate zero operational differentiation. Every competitor claims to care about quality.
* **The Linear Progress Framework:** Replace generic fluff with an explicit, numbered 4-step customer journey high on the page:
  * **Step 1: Free Consultation / Scope Definition** (friction-free initial touchpoint).
  * **Step 2: 3D Design / Transparent Quote** (removing ambiguity).
  * **Step 3: Site Preparation / Operational Staging** (demonstrating technical competence).
  * **Step 4: Installation / Handover** (delivering completed outcome).
* **Conversion Impact:** Chronological process steps lower visitor anxiety, eliminate fear of the unknown, and accelerate the decision to call.
*(Source: Caleb Ulku, "Can A Service Area Business Rank #1 On Google?". October 2026.)*

### 1.7 The Discount Transparency Block (Visual Layout & CRO Hierarchy)
*Source: Edward Sturm Ep. 1206 (David Quaid, Harpreet Singh, Gagan Ghotra). Machine-readable LLM extraction rules live in `../../kirby-aiseo-skill/SKILL.md` Module 2 §2.49.*

* **The Scavenger Hunt Friction Trap:** When promotional visitors land on a product or landing page and see ambiguous discount claims ("Up to 50% Off Select Items") without explicit numbers, they immediately bounce to search engines or coupon aggregators to find the "real code." Once visitors leave the page to hunt for codes, directional split-test indicators show up to 68% fail to return.
* **The Visual Hierarchy Standard:** Replace vague banners with a high-contrast, text-dominant **Discount Transparency Block** positioned immediately adjacent to the primary CTA and price anchor:
  1. **Dual Price Anchor:** Prominently display the struck-through Original Retail Price (`MSRP: $299`) alongside the active Promotional Price (`$199`) in Tier 1 high-contrast typography.
  2. **Explicit Dollar & Percentage Savings:** Print exact net savings in bold badge format (`Save $100 (33% OFF)`). Do not force the user to perform mental math.
  3. **1-Click Copy Code & Deep-Link Parameter:** Render the exact coupon code inside a dedicated styled badge with a 1-click clipboard copy trigger (`BF2026`) and an auto-apply URL mechanism (`?promo=BF2026`) that persists directly into the checkout cart.
  4. **Unambiguous Validity Window:** State the exact UTC expiration deadline (`Valid through 2026-12-01 04:59:59 UTC (11:59 PM EST, Nov 30)`) to create legitimate urgency without deceptive countdown scripts.
  5. **Exclusion Transparency (Zero Asterisks):** List explicit eligibility rules directly below the code in micro-copy (e.g., *"Valid on all annual subscriptions; excludes enterprise custom tiers"*). Eliminating checkout surprises increases completed checkout velocity by up to 24% (directional split-test indicator).

### 1.8 The 3–4 Scannable Bullet Point Orientation Block (Sub-H1 Anchor)
*Source: The SEO Meta Study / The Edward Show Ep. 1191/1207 (Krešimir Ćorluka; Zenodo DOI: 10.5281/zenodo.22768160).*

* **The Cognitive Parsing Problem:** Visitors scan web pages in an F-shaped or Z-shaped pattern rather than reading comprehensive paragraphs. When a hero section presents a long prose subhead, prospects experience cognitive friction and bounce before reaching the call to action.
* **The Orientation Standard:** Position an explicit, tightly formatted block of **3 to 4 scannable bullet points** immediately beneath the `<h1>` or primary subhead (or directly beneath the BLUF capsule where one applies), before the primary CTA:
  1. **Bullet 1 — Core Capability:** State the exact operational outcome delivered (*"Automated ledger reconciliation for multi-currency transactions"*).
  2. **Bullet 2 — Speed-to-Value:** Define the time or setup commitment required (*"Zero onboarding delay — connects with Xero/QuickBooks in 60 seconds"*).
  3. **Bullet 3 — Primary Objection Dismantler:** Neutralize the visitor's core anxiety (*"No contract, no per-seat surcharge, cancel anytime"*).
  4. **Bullet 4 (Optional) — Verified Benchmark:** Provide a concrete quantitative proof point (*"Reduces month-end closing hours by 65%"*).
* **BLUF (Bottom Line Up Front) Capsule (Directional, Unverified):** Where the page answers one clear question, put one capsule between the `<h1>` and the first bullets: the answer, the primary entity and the intent it resolves, plus a why-us clause on bottom-of-funnel pages. Length follows [kirby-aiseo-skill](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.28 and [kirby-direct-response-copywriting](../../kirby-direct-response-copywriting/SKILL.md) §7.3 (20-45 words, aim 20-25 on yes/no answers); those skills own the capsule rule, not this section's source. Where their 25-word front-load is already met, also name the entity within the first 50-70 words of the page; that window has no recorded source and is a working heuristic only. State only facts the page supports; never invent a claim or proof point to fill the slot. Skip it where no single answer leads. Advisory only; not a §10 gate item.
* **Dual Scanning Utility:** This concise bullet array serves human visual scanners and simultaneously feeds structured entity facts to search engine query parsers and AI summary crawlers before the fold.

### 1.9 The Viewport-Match Test & NavBoost 13-Month SERP Centerpiece Mirroring (Pre-Gate, unscored)
*Sources: Kasra Dash Nov 2026 core-update breakdown + SERP Centerpiece Mirroring (`kb_get("seo.onpage.geo_and_ctr")`, `kb_get("seo.local.service_pages_and_trust")`). Pre-gate for §10; does not change the 10/11 score. Viewport size and required items: `../../kirby-aiseo-skill/SKILL.md` Module 1 §1.6.*

**2-Minute Incognito Check:** Search the target commercial query in an incognito window, log the dominant **13-month NavBoost SERP centerpiece module** and the **top-3 ranking viewports**, mirror that archetype immediately above the fold, and echo the above-fold proof directly in your `<title>`. Without scrolling, can a first-time visitor see the exact instrument they searched for? A hero that opens with a generic banner, long intro, or text wall above the primary conversion instrument fails (pogo-sticking risk).

| SERP Centerpiece Archetype | Instrument that must be visible without scrolling |
|---|---|
| **`local` — Urgent / Emergency Service** (burst pipe, locksmith, boiler breakdown) | **True `tel:` button ONLY (never form-first for urgent)** + **sticky mobile call bar** + direct `/how-our-prices-work` link beside Call CTA + 3 proof anchors (rating, `24/7`/real arrival time, `1hr` SLA) |
| **`local` — Planned / Non-Urgent Service** | Clickable `tel:` link + short quote/booking flow, `"from £X"` price floor / 3 real job prices, `/how-our-prices-work` link, genuine review proof |
| **`visual`** (remodeling, landscaping, design) | Authentic in-situ project gallery / before-after proof immediately visible above the fold (static/click-through, never auto-rotating carousel) |
| **`demo`** (software walkthroughs, physical procedures) | Embedded playable product/job demonstration video above the fold |
| **`def`** (informational / PAA-dominated / Alternatives Hub) | Direct `20–25w` BLUF answer capsule / PAA definition block (or on `[Competitor] Alternatives` Hubs per `../../kirby-aiseo-skill/SKILL.md` Module 2 §2.50, Quick Answer BLUF or top rows of the semantic HTML `<table>` leaderboard) |
| **`ecom`** (commercial catalog / product) | Scannable product/price grid or live SKU offer card with specs above the fold |
| Tool / estimator | The calculator/estimator itself (§17), not a description of it |
| B2B / consulting | Benefit-carrying CTA to quote or booking (§6.2, §17) |

**Fails:** (1) hero image or headline depicts something other than the query's service or fails to mirror the dominant SERP centerpiece module (generic stock/AI banner; §1.2 Decoration); (2) conversion instrument or reviews first appear after a text block; (3) urgent local page leads with a multi-field contact form instead of `tel:` + sticky mobile call bar; (4) instrument present but hidden behind a tab, carousel (§1.5), or modal.
**Fix order:** move instrument up, delete decorative banner, replace with in-situ proof photo (§7.1/§20), shorten the intro to the §1.8 bullets. Do not add competing links (§6.4; the sole local-service exception is the `/how-our-prices-work` Pricing Transparency Hub link beside the Call button).

---

## 2. Text as the Visual Carrier

In a text-first architecture, typography does not merely convey information—**the typography is the visual**.

```
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│   [Eyebrow / Context Anchor]                                     │
│                                                                  │
│   YOUR ACCOUNTS.                                                 │
│   AUTOMATICALLY BALANCED.                                        │
│   ── High-contrast, scaled display type (visual centerpiece)     │
│                                                                  │
│   Subhead demolishing primary objection (time/complexity)        │
│                                                                  │
│   [Benefit-Carrying CTA Button]   [Universal Category Anchors]   │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 2.1 Overlapping Semi-Transparent Letterforms
To elevate text into the primary aesthetic hook:
* Utilize subtle gradient fills, precise letter-spacing, or delicate overlapping semi-transparent letterforms where descenders and ascenders interact (no frosted panels or blurred backdrops; keep the §2.4 contrast floors).
* This provides visual sophistication and artistic polish without introducing distracting illustration assets.

### 2.2 The Optical Raise
* **The Rule:** Do **not** vertically center hero copy within the viewport.
* **Execution:** Offset the entire hero block slightly upward (approximately 35–40% from the viewport ceiling). 
* **Mechanism:** The human eye scans downward. An optical raise creates generous lower breathing room, establishing immediate dominance for the headline before pulling the eye down toward secondary anchors.

### 2.3 The Line-Taper Silhouette Rule
When formatting a multi-line display headline:
* **The Rule:** Line 2 must be visually shorter than Line 1 (an inverted pyramid / tapered silhouette).
* **Failure Mode:** A bottom line that extends wider than the top line creates an awkward visual shelf that breaks forward reading momentum.
* **Verification:** Ensure line breaks guide the eye smoothly into the subhead.

### 2.4 Partial-Contrast Headlines (Tech-Fatigue Defense)
When addressing modern markets suffering from tech jargon overload (e.g., "AI fatigue"):
* **Mechanism:** Apply high contrast (100% opacity, bold weight) to the **core outcome or benefit**, while dimming the mechanism or technical enabler (e.g., secondary weight or subdued tint).
* **Accessibility Floor:** Even dimmed clauses must maintain at least the WCAG 2.1 AA contrast floor (minimum 4.5:1 for body, 3:1 for large display type ≥ 18pt/24px) against the background canvas per [Accessible Contrast](../../kirby-accessible-contrast/SKILL.md). Never drop opacity to illegible levels.
* **Result:** Prospects parse the emotional relief or business payoff first, registering the technical mechanism only as secondary confirmation.

---

## 3. Reading-Order Choreography & Contrast-Tier Staging

### 3.1 The Three-Tier Contrast Architecture
Control the visitor's scan path through disciplined luminance and contrast tiers:

1. **Tier 1: The Core Value Proposition (`<h1>`)**
   - Maximum visual weight, highest contrast ratio against the background canvas (minimum 4.5:1 for AA, 7:1 for AAA per [Accessible Contrast](../../kirby-accessible-contrast/SKILL.md) — held to a stricter standard than the baseline 3:1 large-text floor to maximize visual dominance).
   - Captured within the first 500ms of arrival.
2. **Tier 2: The Credibility Anchor or Secondary Curiosity Driver**
   - Company name, trust badge, or counter-intuitive brand pairing.
   - Positioned deliberately to provoke the "Why?" inquiry (e.g., a mortgage company instructing "Quit your job").
3. **Tier 3: The Directional Action / Low-Contrast Navigational Cue**
   - Subhead objection remover, directional arrow, or subtle CTA.
   - Intentionally subdued so it is discovered *after* the premise has been absorbed.

### 3.2 Whitespace as an Active Structural Force
* Surrounding text with radical whitespace isolates the message from noise.
* Adding a visual asset (such as an AI illustration of a person at a desk) shatters this choreography, pulling the eye away from the copy and destroying the curiosity sequence.

---

## 4. Above-the-Fold Immediate Objection Demolition

### 4.1 The First-Doubt Interception
Every product or service introduces a primary operational doubt in the prospect's mind within 2 seconds of reading the value proposition. The hero subhead must destroy this doubt immediately:

| Product Category | Primary Customer Doubt / Objection | Immediate Demolition Subhead |
|---|---|---|
| **Tracking / Analytics** | "I will have to spend hours manually tagging, sorting, and categorizing." | *"It all happens automatically across every transaction in real time."* |
| **Complex Software / AI** | "I'll have to configure complex settings or manage broken agent loops." | *"Human experts work alongside autonomous agents to handle the work for you."* |
| **Consulting / Services** | "This is going to lock me into a costly long-term contract." | *"First month is completely free. No commitment, cancel with one click."* |
| **Financial / High Ticket** | "I'll be subjected to aggressive sales phone calls." | *"Instant transparent quote online. Zero spam, zero phone calls."* |
| **Competitor Alternatives / Switching** | "Migrating away from our current provider will break active production and lose brand history." | *"Keep your momentum: export raw Figma files and run a 2-week parallel pilot before your notice window closes."* |

* **The 5-Step Operational Switching SOP (BOFU Alternatives Migration Friction Demolition — Rob Hoffman / `../../kirby-aiseo-skill/SKILL.md` §2.50 Block 13):**
  On `[Competitor] Alternatives` and `1v1 Versus` pages, prospects convinced on price and quality still stall on silent migration anxiety (*"switching will be a pain"*). Include an explicit, chronological 5-step operational handoff SOP:
  1. **Verify Contract Notice & Renewal Windows:** Audit the incumbent portal (e.g., Superspace/billing settings) for 30/60/90-day auto-renewal notice deadlines and unused credit rollover locks before giving notice.
  2. **Close Out & Approve In-Flight Production:** Bring active sprints and open revision rounds to final approval so no half-finished deliverables are stranded mid-handoff.
  3. **Export Editable Raw Working Files (Not Flattened Exports):** Download native source files (**editable Figma files, design tokens, component libraries, After Effects/Premiere project files**, raw code/data — never just flattened PDFs or PNGs) while the incumbent subscription is still live.
  4. **Transfer Approved & Rejected Brand Context:** Package brand guidelines, historical creative winners, and rejected concepts so the incoming team skips the 30-day learning curve.
  5. **Run a 2-Week Parallel Overlap Pilot:** Execute 1–2 real production projects with the new provider in parallel before the incumbent contract terminates, aiming for zero downtime.

For full 17-step objection sequences deeper on the page, see [Direct Response Copywriting](../../kirby-direct-response-copywriting/SKILL.md).

### 4.2 Universal Category-Applicability Framing
When displaying supporting chips, tags, or use-case badges beneath the hero:
* **The Rule:** At least **two** categories must be universally applicable to 100% of your target audience (e.g., *Groceries* and *Home Utilities* for consumer finance; *Authentication* and *Database* for developer tooling).
* **Risk:** Showing only niche or specialized edge cases (e.g., *Weddings* or *Yacht Charters*) causes non-matching prospects to self-select out and bounce.

---

## 5. The "You"-First Reframing Audit

### 5.1 The Vanity vs. Outcome Matrix
Prospects do not care about the company, the founder, or how clever the software is. They care about their problems, their time, and their money.

```
❌ VENDOR-CENTRIC (BANNED):
"The Best Automated Bookkeeping Software for Modern Teams"
(Vague, superlative, talks about 'The Software')

✅ USER-CENTRIC (MANDATED):
"Your Accounts. Automatically Reconciled Every Evening."
(Direct, talks about 'Your Accounts', proves concrete outcome)
```

### 5.2 Reframing Protocol
1. **Purge Superlatives:** Strip all instances of "Best", "Leading", "Premier", "All-in-One", or "#1".
2. **Subject Inversion:** Replace sentences opening with "We deliver", "Our platform provides", or "Built for" with sentences opening with "Your", "You get", or direct active verbs.
3. **Connect to Subhead:** Ensure the opening pronoun of the subhead binds directly to the prospect's daily workflow.

---

## 6. Benefit-Carrying CTAs vs. Deliberate Exclusivity Withholding

### 6.1 Banned Vague CTA Verbs
The following CTA button labels are banned across all hero sections:
* ❌ `"Get Started"` (Banal, communicates zero value, signals upcoming onboarding friction)
* ❌ `"Learn More"` (Signals homework, reading, and deferred utility)
* ❌ `"Submit"` (Bureaucratic, cold, transactional)
* ❌ `"Click Here"` (Clueless, amateurish)

### 6.2 The Benefit-Carrying Replacement Standard
Every CTA button must finish the mental sentence: *"I want to..."*
* ✅ `"Reconcile My Accounts"`
* ✅ `"Claim My Free Audit"`
* ✅ `"Automate My Workflow"`
* ✅ `"Get Instant Pricing"`

### 6.3 Deliberate CTA Withholding (Exclusivity & Ego Architecture)
In premium, closed-ecosystem, or high-status offerings (e.g., venture accelerators, private masterminds, elite technical guilds):
* **The Principle:** Placing an aggressive, neon-colored CTA button above the fold signals desperation and commoditization.
* **The Execution:**
  - Withhold the primary CTA button from the central hero stage.
  - Utilize intellectual markers: serif italic emphasis on target identity (e.g., *formidable founders*), academic-style footnote cues (`[1]`), or quotes from respected domain authorities.
  - Position an understated, low-contrast action link in the top navigation or allow the visitor to self-navigate down the page.
  - **Psychological Trigger:** Signals an exclusive club that screens visitors, compelling high-status prospects to lean in and qualify themselves.

### 6.4 The In-Content Internal Link Friction Rule & Top-30% 4-CTA Quad-Pack Choreography
* **The Cognitive Friction Trap**: Internal links within conversion landing pages are attention leaks. Placing links to secondary blog posts, category archives, or unrelated services directly above or adjacent to the primary conversion area distracts prospects from the conversion goal.
* **The Mandate (Ep. 1173, Pricing Transparency Hub & Comparison Cluster Carve-Outs)**: Keep in-content internal links on dedicated BOFU service/booking conversion pages **strictly near-zero** (`../../kirby-aiseo-skill/SKILL.md` §10.11F). Two explicit carve-outs apply:
  1. **Pricing Transparency Hub Carve-Out (Local Service Pages — `kb_get("seo.local.service_pages_and_trust")`):** A single direct link to **`/how-our-prices-work`** placed immediately beside the primary Call button above the fold is explicitly permitted (and recommended on local service pages) so urgent/price-sensitive callers can verify call-out fees and 3 real job costs without bouncing back to the SERP.
  2. **Comparison Cluster Carve-Out (`[Competitor] Alternatives` Hubs & `1v1 Versus` pages — `../../kirby-aiseo-skill/SKILL.md` §2.50):** Structured internal links to sibling `1v1 vs` comparison pages are permitted inside competitor breakdown cards and the below-the-fold decision matrix, provided the **above-the-fold hero viewport contains zero competing internal links**.
* **The Top-30% 4-CTA Quad-Pack (BOFU Alternatives Conversion Choreography — Rob Hoffman):**
  To convert high-intent `[Competitor] Alternatives` traffic into ~10+ weekly demo bookings without triggering banner blindness, deploy four distinct, non-pushy CTA formats within the **top 30% of the page**:
  1. **Header CTA:** Persistent top-navigation action button (`"Book an Intro Call"` / `"Book a Call"`).
  2. **In-Text Native Link in `Key Takeaways`:** Contextual hyperlinked text CTA (`"Book a demo"`) embedded at the end of the final bullet inside the `<h2> Key Takeaways` executive block.
  3. **Mid-Content Visual Banner CTA:** High-contrast inline conversion banner placed immediately after the intro/Key Takeaways block (and repeated after the `#1` host-brand evaluation card with ROI proof + 15-day money-back guarantee, and after the `"How to Choose"` shortlist rubric).
  4. **Floating Sticky Sidebar CTA:** Viewport-pinned left or right rail card (*"Top-notch design awaits... Book a call"*) that remains continuously accessible as the buyer scrolls through all 12 competitor evaluations.

---

## 7. The SaaS Dashboard Trap & Two-Branch Decision Rule

To reconcile visual assets with [SEO Telemetry & Attribution Tracking](../../kirby-seo-telemetry/SKILL.md), audit all hero sections against this deterministic two-branch protocol:

```
                      ┌────────────────────────────┐
                      │ What is the business type? │
                      └─────────────┬──────────────┘
                                    │
            ┌───────────────────────┴───────────────────────┐
            ▼                                               ▼
   [Local Trade / Physical]                        [Software / SaaS / Knowledge]
            │                                               │
   AUTHENTIC IN-SITU PHOTO                         TEXT-FIRST HERO MANDATE
   • Real technician at work                       • Zero dashboard screenshots
   • High contrast, static                         • Bold typography is the visual
   • Proves capability instantly                   • Immediate objection demolition
```

### 7.1 Branch 1: Local Trades & Real-World Services
* **Asset:** Authentic in-situ photography of the technician or specialist actively executing the work (e.g., roofer installing flashing, technician in server rack).
* **Rationale:** A customer seeking emergency plumbing or physical infrastructure needs instant proof that the provider is real, local, equipped, and competent.

### 7.2 Branch 2: Software, SaaS, & Digital Products (The Dashboard Trap)
* **The Anti-Pattern:** Pasting an application UI dashboard screenshot, metrics graph, or table layout into the hero section.
* **Why It Destroys Conversion:**
  - To a new prospect, a dashboard is visual clutter consisting of 50 unfamiliar buttons, columns, and data points.
  - It visually screams: *"Look at how much complex software you will need to learn before getting value."*
* **The Mandate:** Use the **Text-First Hero**. Banish product screenshots below the fold, where they can be introduced alongside structured walkthrough steps.

### 7.3 Static Proof vs. Rotating Sliders in Branch 1
* **The Mandate:** In Branch 1 (§7.1), authentic in-situ trade photos must be **static**, never placed inside an auto-rotating carousel or multi-slide hero banner (see the reported split-test ban in §1.5). Pair the static proof photo with an immediate value proposition, prominent phone CTA, and a 4-step linear process bar (§1.6) below the hero.
*(Source: Caleb Ulku, "How To Stop Being Invisible On Google", Sept 2026 & "Can A Service Area Business Rank #1 On Google?", Oct 2026.)*

---

## 8. Audience Reading-Tolerance Calibration

Calibrate copy length and density in the hero section to the prospect's cognitive mode:

| Prospect Archetype | Context / State | Reading Tolerance | Hero Section Architecture |
|---|---|---|---|
| **Distressed / Urgent** (Emergency plumber, incident response) | High anxiety, zero patience | **Near Zero** | Massive phone CTA + 5-word headline + in-situ photo + £0 call-out badge. |
| **B2B Decision Maker** (CFO, VP Ops) | Evaluating operational risk | **Moderate** | Outcome-driven display type + quantitative proof ("Save 14 hrs/mo") + objection killer. |
| **Technical Specialist / Founder** (Engineers, Architects) | Seeking deep capability, wary of hype | **High** | Dense, highly specific text-first copy + structural footnotes + technical clarity without visual fluff. |

---

## 9. The Annotation Teardown Deliverable System

When providing client-facing CRO advisory or teardown audits, package findings into a structured **Annotation Deliverable**:

1. **The Hero Screenshot / Optical Map:**
   - Overlay numbered bounding boxes highlighting: (1) Headline, (2) Subhead, (3) Primary Action, (4) Distracting Visual Fluff.
2. **The 4-Point Teardown Ledger:**
   - **Point A (Visual Tax):** Identify decorative assets that inflate the time-to-convince cost.
   - **Point B (The "You" Score):** Ratio of user-centric terms ("you", "your") vs. vendor-centric terms ("we", "our", "the best").
   - **Point C (Objection Demolition Speed):** Measure the word distance between the `<h1>` and the dismantling of the primary operational doubt.
   - **Point D (CTA Intent Score):** Audit of CTA verbs against the banned list.
3. **The Text-First Refactored Wireframe:**
   - Deliver the revised copy, contrast tiers, and optical raise coordinates in clean markdown.

---

## 10. Pre-Flight Gate & 11-Point Scoring Checklist

Every hero section must score at least **10/11** before going live. **Gate scope:** items 1–10 grade the *hero viewport*; item 11 grades the page-level BOFU link budget (§6.4). The §11–§20 conversion surfaces carry their own gates — provider licensing, mobile caps, and in-line collection deal widget scan rhythm (§11), per-template price tests (§12), the FTC guardrail (§13), the per-page 10/11 export gate (§14), the §15 disclosure/CTA-friction gate, the 1:1 cross-page pricing parity audit and checkout promo clutter defense (§16), the local service transparent base-pricing table standard (§17), the GBP card second-click conversion gate (§18), and the catalog PDP spec/in-situ standards (§19–§20 are self-contained catalog surfaces) — and are not hero-gated; §21 provides **advisory, unscored** Page-Job Wireframe Split checklists (§21.1–§21.2).

- [ ] **1. Amplification Test Passed:** Zero purely decorative or vanity graphics in the hero.
- [ ] **2. Anti-Dashboard Verification:** If software/SaaS, hero contains zero UI dashboards or complex table screenshots.
- [ ] **3. Text-as-Visual Standard:** Typography possesses distinct scale, weight, and hierarchy to anchor the canvas.
- [ ] **4. Optical Raise Applied:** Hero block positioned 35–40% from the ceiling, leaving breathing room below.
- [ ] **5. Line-Taper Enforced:** Multi-line headline features a shorter bottom line than top line.
- [ ] **6. Partial-Contrast Implemented:** Secondary jargon or technical qualifiers are visually dimmed against the core outcome, and dimmed clauses still meet the §2.4 floor (≥4.5:1 body / ≥3:1 large display).
- [ ] **7. Immediate Objection Demolished:** Primary operational doubt (time/effort/friction) killed in the subhead.
- [ ] **8. "You"-First Headline Verified:** Zero platitudes or "Best X" claims; headline focuses on user outcomes.
- [ ] **9. Universal Category Anchors Present:** Supporting tags include at least two universally applicable categories.
- [ ] **10. Benefit-Carrying CTA Verified:** Button uses active, benefit-carrying phrasing (no "Get Started" or "Learn More"), OR explicit deliberate CTA withholding is documented for premium/elite club positioning per Section 6.3.
- [ ] **11. BOFU Link-Minimalism Verified:** In-content internal links on conversion landing pages conform to near-zero budgets (`../../kirby-aiseo-skill/SKILL.md` §10.11F); zero internal links competing with or distracting from the primary CTA above the fold — **sole local-service exception:** the §6.4 **Pricing Transparency Hub carve-out** permitting one direct `/how-our-prices-work` link beside the primary Call button above the fold.

Page-level DOM note (house guardrail; no ranking effect claimed; not scored in the hero gate): the hero sits inside `<main>` (or `<article>`) with semantic headings and minimal wrapper-`div` nesting (`../../kirby-ai-builder-hygiene/SKILL.md` Module 2). For post-launch CRO telemetry (`75%` scroll/attention fold promotion, `Rage click` triage, oversized cart-upsell audits, and `Audience × Impact × Ease` prioritization), route to [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 17 (Microsoft Clarity).

---

## 11. Brand Icon CTA Blocks Below Product Descriptions

*Source: The SEO Meta Study (Krešimir Ćorluka; Zenodo DOI: 10.5281/zenodo.22768160) discussed in The Edward Show Ep. 1191 (audio release, Oct 8, 2026) / Ep. 1207 (video interview, Oct 24, 2026). Controlled split test — directional benchmark, not a universal law. Application scope: digital funnels where authentication or payment friction is the conversion barrier (Branch 2 / §7.2 contexts and e-commerce checkout); the source's tested vertical and provider set are unstated — a "Continue with Google" button is meaningless on a local plumber's landing page.*

* **The Placement:** Positioning brand icon CTA blocks **beneath product descriptions** produced an **+80% conversion lift** in the source test. The mechanism: by the description's end the prospect has absorbed the value case — the icon block converts accumulated comprehension into a zero-friction action step.
* **Label-law exemption:** Icon blocks are provider-branded buttons (authentication or payment friction reducers), not copy CTAs — §6.1's banned-verb list and §6.2's "I want to…" standard govern *text* CTAs and do not apply to them. The tested provider set and vertical are unstated in the source; treat the +80% as a directional signal for authentication/payment blocks specifically.
* **Interaction with §1.2 (Amplification Test) and §10 (Hero Gate):** Icons placed after the value case are *amplification* assets (they substantiate capability and reduce action friction), not decoration — but the anti-decoration law protects the hero viewport, and the §10 checklist grades hero content and the page link budget only; these blocks live outside both by design.
* **Cautions:**
  - One split test; validate in your own funnel before treating +80% as expected.
  - Icon blocks clutter mobile layouts quickly — cap at 2–3 providers, single row, on mobile breakpoints.
  - Platform icon usage is license-bound (brand guidelines per provider); unauthorized or stale logo use creates trademark exposure.

### 11.1 In-Line Collection Page Deal Widgets (Pop-Up Ban & Grid Integration)
*Source: Edward Sturm Ep. 1206 (David Quaid, Harpreet Singh, Gagan Ghotra).*

* **The Intrusive Modal Bounce:** Firing viewport-blocking pop-up modals ("Join our newsletter for 20% off!") on collection/category pages breaks the buyer's browsing momentum, causes cumulative layout shift (CLS), and drives immediate mobile bounces.
* **The In-Line Grid Architecture:** Inject native promotional deal widgets directly into the product catalog grid:
  1. **Placement Cadence:** Replace every 6th to 8th product tile in the category grid with an in-line, full-card deal block styled to match product card dimensions.
  2. **Content Payloads:** Highlight tiered bundle savings (*"Buy Any 2 Monitors, Get $50 Off Docking Stations"*), sitewide threshold tiers (*"Spend $200, Get Free Same-Day Freight"*), or category flash deals.
  3. **Zero Layout Shift:** In-line widgets maintain natural vertical scan rhythm and load server-side without injecting blocking JavaScript overlays or modal backdrops.

---

## 12. Price Gating & CTR Protection

*Source: The SEO Meta Study (Krešimir Ćorluka; Zenodo DOI: 10.5281/zenodo.22768160) discussed in The Edward Show Ep. 1191 (audio release, Oct 8, 2026) / Ep. 1207 (video interview, Oct 24, 2026).*

* **Layer 1 — Title tags & SERP CTR Levers (`kb_get("seo.onpage.geo_and_ctr")`):** Displaying **static prices** in `<title>` tags reduced organic CTR by **`-10%` to `-15%`** (`-7%` on rental listing pages; directional) — **carve-out:** **API-dynamic live pricing** (e.g., live flight/hotel/inventory rates) delivered **`+15%` CTR** and is permitted where real-time pricing is genuinely API-driven. Never put static prices in `<title>` tags: let the title carry the value proposition and let the page reveal the price. Pair with proven SERP CTR levers: use **`"Just Updated"`** (not hardcoded calendar years), **ALL-CAPS commercial keyword** (`+17.5%` CTR), and a **decoupled `1200x630` `og:image`** carrying a high-contrast value-prop card specifically designed for SERP thumbnail clicks.
* **Layer 2 — Hero/above-the-fold (B2B enterprise & variable-scope consulting):** In custom-scoped B2B funnels where no fixed base price exists, gate custom quote calculators behind a §6.2-compliant benefit-carrying CTA in the hero ("Get Instant Pricing") that scrolls to or opens an instant interactive quote (never a multi-field interrogation form; see §17). Quantitative non-price proof in the hero ("Save 14 hrs/mo", §8) remains compatible — the penalty is attached to *price*, not numbers.
* **Layer 3 — Product detail pages & Local Service Area Businesses (B2C commodity & Branch 1 / §17):** Buyers comparison-shop on price; hiding it on a PDP or local service page behind a multi-field contact form frustrates high-intent visitors and may forfeit Google Ask Maps / AI Overview citations (see §17; that citation effect is reported, single-source and unverified). Gate the SERP title snippet (Layer 1), not the on-page pricing table.
* **Discipline:** The −15% is a title-tag measurement, not an above-the-fold copy measurement — test per template before extending it.

---

## 13. Review Language Observation and Open Invitations (Compliance-Restricted)

*Source: LLM Mastery — "Advanced LLM Visibility Hacks" (2026).*

> **⚠️ FTC guardrail — ship and obey:** Steered or incentivized review text risks violations of the FTC's Rule on the Use of Consumer Reviews and Testimonials (16 CFR Part 465, civil penalties) and platform removal; *any* incentive — even unconditional — triggers material-connection disclosure under the FTC Endorsement Guides (16 CFR Part 255). Engineered "authenticity" is detectable, and exposure is reputationally destructive. The sanctioned form below is **an open invitation to review, with the concrete language left to the customer** — never scripting text, never paying for review content, never conditioning anything on star level.

* **The Doctrine:** Retrieval and ranking systems weight review text n-grams; reviews containing the specific phrases customers actually search ("crispy fries", "tasty burger", "fixed the leak same day") carry more retrieval value than generic praise ("great service!"). Treat this as something to observe, not to request: you may not ask for those phrases.
* **Sanctioned Execution (open invitations, issued to every customer with no screening by expected sentiment; Google and other platforms that allow requests only. Never invite a Yelp review: Yelp says businesses should never ask customers to write reviews, `kirby-local-seo` Module 6 §6.12):**
  1. Physical collateral (table tents, window decals, receipts) and staff apparel invite reviews with an open invitation, not a script or a topic: *"Tell us about your visit."*
  2. NFC/QR review stands at the payment or exit point route to the platform's organic review flow. A *conditional* pre-survey (filtering who reaches the public flow) is banned — an **unconditional** internal quality survey sent to all customers is the compatible policy-safe pattern (`kirby-local-seo` Module 3 §3.16), provided public solicitation goes to everyone equally.
  3. Post-service follow-ups, sent only to customers who agreed to be contacted, use the same open invitation ("How did it go? Share your honest experience in your own words.") and never name the job, the product or the location to be mentioned.
* **Prohibited:** requesting that specific content, topics or phrases be included (Google's contributor policy says merchants should not request that specific content be included; support.google.com/contributionpolicy/answer/7400114, checked 2026-11-23), so the question prompts above must stay open invitations about the experience; providing review text for customers to copy; discounts/payment conditional on review content or star level; incentives of any kind (Google prohibits review incentives outright, so disclosure satisfies only the FTC Part 255 axis); any mechanism that suppresses unhappy customers' path to review. **Staffing note:** `kirby-local-seo` Module 3 §3.16's Staffing Doctrine covers request-process adherence only and must never be applied as solicitation pressure or tied to reviews received — the prompt goes to every customer regardless of expected sentiment.


---

## 14. DOM-Native Lead-Magnet Layouts (Bridge to kirby-ai-design-system)

*Rendering surface: the multi-page PDF guide pipeline in `../../kirby-ai-design-system/SKILL.md` Module 4. This section defines how the CRO doctrine above maps onto DOM-native page architecture — copy leads, layout follows.*

* **Copy-first invariant preserved in canvas form:** Module 4's production SOP drafts page copy into DOM text slots BEFORE styling. The §1.2 Amplification Test applies to every asset slot: a Higgsfield-generated image earns a slot only as an *authentic proof asset* (§7.1's in-situ standard) — decorative AI illustration in a lead magnet is the same vanity classification as in a hero.
* **Objection-demolition hierarchy → page sequence:** the guide's page order follows §4: the first interior page after the cover demolishes the primary operational doubt (the §4.1 table supplies the subhead patterns); each later page exists to demolish the next objection or deliver a proof point — no filler pages.
* **Contrast-tier staging → layer classes:** §3's three-tier architecture (Tier 1 `<h1>`-equivalent / Tier 2 credibility anchor / Tier 3 directional cue) maps to the canvas master-frame zones; per-page styling assigns tiers from the Brand Guidelines tokens only, and type-on-background pairs pass `../../kirby-accessible-contrast/SKILL.md` before render (≥4.5:1 body, ≥3:1 large display).
* **CTA and pricing doctrine carry over verbatim:** closing/CTA pages use §6.2 benefit-carrying button copy (§6.1 banned verbs apply), §6.3 withholding applies to premium positioning, and §12's price-gating layers apply to the guide's offer-reveal page — price never appears on the cover or in the email subject delivering the document (the title-tag equivalents).
* **"You"-first audit on every page:** §5's reframing protocol runs page-by-page; the §10 checklist grades each page archetype — a lead-magnet page is a hero viewport at document scale, so score 10/11 per page before export.

---

## 15. Native Advertorial Bridge & Presell Pages (Paid-Traffic Surface)

*Source: Sabri Suby / King Kong, "How to Go From $0 to $100k/day with Meta Ads". October 2026. Funnel topology and media-buying doctrine live in `../../kirby-paid-acquisition/SKILL.md` Module 4 — this section owns the page-level formatting rules.*

* **The surface:** an editorial presell page (listicle, case-study article, advertorial) sitting between the paid click and the offer page. Cold paid traffic must never be direct-linked to a sales page, and paid traffic must never land on a generic homepage — the presell is the bridge (paid-acquisition Module 1 §1.5, Module 4 §4.3).
* **Native editorial camouflage:** the page reads as content, not as an ad — the click was earned by a native-pattern ad (paid-acquisition Module 2 §2.2), and the page must honor that contract. Headline formats follow editorial conventions; body copy follows article architecture; the §5.2 banned-vocabulary and platitude rules apply unchanged.
* **Interaction with §1.2 (Amplification Test):** presell pages are content surfaces, so authentic proof imagery (screenshots, data, candid in-situ photos per §7.1's standard) is substantiation and earns its slot — but decorative graphics remain banned by the same anti-vanity law.
* **Interaction with §4 (objection demolition):** the presell's core job is discharging the offer page's objections *before the reader ever reaches the offer*. Sequence the article so that by the click-through moment, most of the §4.1 objection table for the offer is already demolished — the offer page then only has to convert, not re-persuade.
* **Interaction with §6 (CTA doctrine) — deliberate friction-class inversion:** the presell CTA is low-friction "Learn More"-class **by design** for the 97% not-ready-to-buy market (paid-acquisition Module 2 §2.3). This is a scoped exemption from §6.1's banned-verb list, valid only on the presell page for cold top-of-funnel traffic; the offer page the presell feeds must use §6.2 benefit-carrying CTA copy in full. Documenting the funnel stage is what licenses the exemption.
* **Carry-overs:** §3 contrast-tier staging choreographs the article's reading order; §12 price gating applies with extra force — exact prices never appear on the presell (the reveal belongs to the offer page); the retargeting pixel fires here (paid-acquisition Module 2 §2.4 Stage 4).
* **§15 gate (own gate, not hero-gated):** (1) advertorial/paid placement is disclosed per the guardrail in `../../kirby-off-page-seo/SKILL.md` Module 12 §12.7 — native camouflage is a format, never a deception license; (2) CTA friction class matches funnel stage (Learn More-class on the presell, §6.2 on the offer); (3) the page passes the §5 "you"-first audit as an article.

---

## 16. Multi-Page Checkout & Pricing Parity Audit

*Source: Zubair Trabzada, "I Built An Entire AI Marketing Team With Claude Code In 16 Minutes". October 2026.*

* **The Silent Revenue Leak:** Discrepancies between core service landing pages and secondary promotional/specials pages create instant purchase hesitation and cart abandonment.
* **The Case Finding:** Auditing a high-ticket local service business revealed that the dedicated service page listed a package at **$1,400 (Save $400)**, while the specials page listed the exact same package at **$1,500 (Save $300)**. When prospects detect conflicting pricing numbers across different URLs on the same domain, perceived trust drops to zero.
* **The Parity Pass SOP:** Run an automated cross-page verification pass across all published rates:
  1. Extract every pricing mention, package discount, and unit cost from service landing pages.
  2. Compare against `/pricing`, `/specials`, `/offers`, and ad landing pages.
  3. Enforce 1:1 numerical parity before launching paid ad campaigns or local traffic pushes.

### 16.1 Checkout Promo-Code Clutter Elimination (Cart Abandonment & Coupon Excursion Defense)
*Source: Edward Sturm Ep. 1206 (David Quaid, Harpreet Singh, Gagan Ghotra).*

* **The Empty Box Leak:** A prominent, un-collapsed "Enter Promo Code Here" input box on the final checkout screen triggers instantaneous cart abandonment. Shoppers feel they are overpaying and pause checkout to search coupon aggregators (Honey, RetailMeNot, Capital One Shopping). During this excursion, directional split-test indicators reveal 18–25% of buyers get distracted, discover negative affiliate reviews, or abandon the purchase entirely.
* **The Clutter-Free Checkout SOP:**
  1. **Collapse the Input by Default:** Hide the coupon input field behind an understated text link (*"Have a promo or gift code?"*). Only expand the input box when clicked.
  2. **Auto-Apply Query Parameters:** Pass promotional codes directly through referral and campaign URLs (`/checkout?promo=BF2026`), automatically populating the discount and rendering the savings without user intervention.
  3. **Itemized Savings Reinforcement:** Display the itemized discount directly in the order summary (`Promo Code BF2026 Applied: -$50.00`) alongside the strikethrough total, reassuring the customer they have received the maximum available discount.

---

## 17. The Transparent Base Pricing vs. Gated Form Paradox

*Source: Caleb Ulku, "Can A Service Area Business Rank #1 On Google?". October 2026.*

* **The Gated Form Trap:** Hiding all pricing behind an intrusive multi-field lead capture form (name, email, phone, and mandatory comment textareas) drives prospects straight to competitors. Prospective buyers want pricing benchmarks immediately; forcing them through an interrogation form creates immediate friction.
* **The Transparent Base Pricing Model:**
  * Publish clear, honest base price tiers directly on the page (e.g. *"Custom Built Storage Sheds starting at $3,400"*).
  * Explicitly document the variables that drive costs up or down (materials, dimensions, site access difficulty, electrical hookups, custom paint).
* **The AI Search Advantage:** Google AI Overviews and Google Ask Maps are reported (single-source, unverified) to favor local websites featuring explicit pricing tables when pulling pricing answers, reportedly citing the transparent business for *"How much does [service] cost in [city]"* queries, which the source claims funnels pre-sold buyers into the sales pipeline.

---

## 18. The GBP Card Second-Click Conversion Gate (Where the Call Button Is Absent)

*Source: Caleb Ulku, "Google's call button Is DEAD, do THIS instead." October 2026. Operational GBP photo velocity and review drip mechanics live in `../../kirby-local-seo/SKILL.md` Module 6 & Module 8 — this section owns the visual and copy conversion engineering of the GBP Knowledge Card.*

* **The UI Friction Shift:** Google reportedly removed (single-source, unverified) the direct click-to-call button from the organic Local 3-Pack preview snippet on mobile and desktop. Where the button is absent, searchers cannot dial directly from the SERP list and must click into the expanded Google Business Profile card first, so a #1 3-Pack ranking yields few or no calls unless the expanded card wins the **Second Click**.
* **The 4 Card Conversion Surfaces (Mandatory Where the Button Is Absent):**
  1. **The Cover Photo Anchor:** Never allow Google to auto-select a random exterior street-view crop or a generic stock graphic as the primary cover photo. Upload a high-contrast, authentic 16:9 operational photograph (branded work vehicle on-site, smiling field technician in uniform, or active equipment setup per §7.1's in-situ standard).
  2. **The Extracted Review Justification Snippet:** Google dynamically pulls a 1-line bolded quote from customer reviews into the 3-Pack preview. Deliver the concrete outcome and speed (*"on-site within 45 minutes"*, *"fixed our server outage same day"*) so happy customers can describe them in their own words; per §13, never ask that a review include them.
  3. **Active Offer / Vitality Post Above the Fold:** The most recent GBP Post renders directly inside the expanded card viewport. Maintain an active post featuring a concrete §4.1 objection-killing hook (e.g., *"Same-Day Diagnostic — Zero Call-Out Fee"*) paired with a direct booking link.
  4. **Chat / SMS SLA (<5 Minutes):** Business Profile chat ended on 2024-07-31 (https://support.google.com/business/answer/14919056, checked 2026-11-23) and Google Business Messages is also retired (confirm on Google's current Business Messages pages); use text message or WhatsApp where the profile offers them, or the site's own chat. Mobile prospects may choose asynchronous chat/SMS over voice calls. Enable messaging with push routing and enforce a sub-5-minute human response SLA (`../../kirby-seo-telemetry/SKILL.md` Module 10).

---

## 19. Spec-Dense Structured Product Descriptions (E-Commerce & B2B Catalogs)

*Source: The SEO Meta Study (Krešimir Ćorluka; Zenodo DOI: 10.5281/zenodo.22768160) discussed in The Edward Show Ep. 1191/1207. Controlled split test finding — directional benchmark, not a universal law; evaluated across catalog PDPs replacing sparse manufacturer text.*

* **The Empirical Finding:** In controlled e-commerce A/B testing across catalog product detail pages, converting sparse, unstructured supplier descriptions into dense, highly structured specification matrices produced an **as-reported +85% directional lift in organic traffic sessions**, accompanied by elevated completed checkout conversion velocity (directional split-test indicator; estimated ~60% of shoppers bounce permanently to competitors when leaving a product page to research missing technical specifications).
* **The Mechanism:** Thin manufacturer prose forces high-intent buyers to bounce back to Google or Amazon to research technical dimensions, hardware compatibility, material tolerances, or installation requirements.
* **The Spec-Dense Architecture:**
  1. **Outcome-Driven Feature Bullets:** 4 to 6 scannable bullet points directly beneath the price/CTA module on catalog PDPs (distinguished from the 3 to 4 bullets prescribed for hero landing viewports in §1.8), highlighting primary functional capabilities.
  2. **Structured Technical Data Table:** A native HTML table listing precise engineering specifications: exact physical dimensions, net weight, material composition, operating tolerances, input voltages, warranty durations, and industry certifications.
  3. **Compatibility Matrix:** Explicit cross-reference table specifying compatible makes, models, operating systems, and accessory dependencies.
  4. **AI Ingestion Protocol:** Ingest raw manufacturer PDF datasheets into an automated extraction pipeline (`../../kirby-aiseo-skill/SKILL.md` Module 2) to format raw specs into clean DOM tables rather than generating fluffy marketing prose.

---

## 20. Authentic In-Situ & Ingredient Photography vs. Generic White-Background Catalog Fluff

*Source: The SEO Meta Study (Krešimir Ćorluka; Zenodo DOI: 10.5281/zenodo.22768160) discussed in The Edward Show Ep. 1191/1207.*

* **The Catalog Commodity Trap:** Displaying products solely against sterile, pure-white `#FFFFFF` backgrounds or utilizing generic corporate stock photos strips away all visual proof of craftsmanship and scale. Prospects perceive white-background catalog shots as dropshipped commodities.
* **The In-Situ & Ingredient Standard:**
  1. **Contextual In-Use Photography:** Feature the physical product actively being utilized in its authentic operational environment per §7.1's in-situ capability verification standard (e.g., an industrial tool held by a working technician, outdoor apparel in rain, kitchen hardware in an active prep environment).
  2. **Raw Material & Ingredient Macro Photography:** For consumer goods, supplements, food, or textiles, showcase extreme close-up macro shots of physical ingredients, material grain, stitching, or internal assembly components.
  3. **Scale & Utility Demonstration:** Photographs must visually communicate real physical scale and texture, eliminating buyer uncertainty about build quality and dimensions.
  4. **Anti-Decoration Invariant Preserved:** Contextual photography qualifies under §1.2 as an **Amplification Asset** (substantiating capability and quality); generic stock models or AI-generated photorealistic hallucinations remain strictly banned.
  5. **Visible Effort (directional, single-source; effort proxies are unverified):** Original non-stock photos and live product demos also show the human effort behind the page. Treat them as quality evidence for buyers and human reviewers, not as a proven ranking lever.

---

## 21. Advisory Checklist Blueprints: Page-Job Wireframe Split ("10-Point Service Page" vs. "10-Point Blog Post")

*Sources: Kasra Dash ("This SEO Mistake Is ABSOLUTELY EVERYWHERE", Nov 2026) for page-job separation; paired modular rules come from their respective origins — Kasra Dash (§2.32E) and Edward Sturm (§2.35) in [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2, and Rob Hoffman ([`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.50) for BOFU comparison pages.*

Four-source synthesis — Kasra Dash Nov 2026 (single-source directional page-job observation), [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.35 (NavBoost / pogo-sticking mechanics), [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.48 (suppressing educational citations when commercial sales walls block depth), and house UX guardrails (`§1.9` remains the viewport-match test): applying blog layouts to commercial service intent is reported to trigger bounce signals, whereas burying educational research behind hard sales walls can suppress organic citations. Apply structured template separation using these **non-blocking, advisory** checklists (distinct from Hero Gate `§10`):

### 21.1 The 10-Point Service Page Blueprint (Advisory — Local & Commercial Landing Pages)
*Canonical `agent-kb` ground truth: `kb_get("seo.local.service_pages_and_trust")` & `kb_get("seo.onpage.geo_and_ctr")`. **Scannable Copy Ceiling:** Keep **urgent/emergency service pages to `400–550w`** focused on speed, price, and trust — cut `1,300–3,000w` prose walls ruthlessly.*
1. **First-Screen Service + Town `<h1>` & Claims-vs-Proof Block (Location-Scoped):** On Core 30 geo-targeted service pages and local geo landing pages (matching [`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 3 §3.6 and Module 11 §11.3 item 1 `[Service] in [Target City]` `<title>` parity where location targeting applies; Tier 1/Tier 2 pages keep §11.3 item 1's direct-commercial-match `<h1>`), state the exact service and primary city in the viewport `<h1>` (no stock smiles) paired with the §1.8 3-to-4-bullet **Claims-vs-Proof** block (last month's actual average arrival time instead of "fast"; 3 real photos of clean completed jobs instead of "tidy"; 3 real example job prices instead of "clear price"; indexable plain-text license/reg numbers instead of footer logo/PDF).
2. **Urgent `tel:` + Pricing Hub + Sticky Mobile Bar (vs. Dual Planned CTAs):** On **urgent/emergency local service pages**, lead with a **true clickable `tel:` CTA (never form-first for urgent)** + a **direct `/how-our-prices-work` link beside the Call button** (§6.4 Pricing Transparency Hub carve-out) + a **sticky mobile call bar**. On planned/non-urgent services, place high-contrast clickable **Call + Book Online** CTAs above the fold (`§6.2`, except §6.3 premium/high-status positioning where CTAs are deliberately withheld); for Day-1 5-page Service Page 1 launches a single primary CTA stays valid ([`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 4 §4.2 / Module 11 §11.3).
3. **"From" Pricing Floor, 3 Real Job Costs & Next Availability Slot:** On Branch 1 local service pages (carving out §12 Layer 2 B2B/enterprise variable-scope funnels), display transparent starting pricing (`§17`), 3 real example job costs (linked to `/how-our-prices-work`), and the next available booking or call-back time from the real booking/calendar feed — never hardcode; omit if no live source.
4. **Customer Journey Process, `/what-happens-when-you-call` & Scope Block (`What's Included` / `What Isn't`):** Eliminate buyer ambiguity below the hero with explicit inclusion/exclusion scope rules, **`/what-happens-when-you-call`** expectations (who answers, arrival window, engineer's first step on site), and **§1.6's 4-step customer journey as the default** for §21.1 local/commercial service pages (matching [`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 11 §11.3 item 5, which requires it on every Core 30 service page). A compact 3-step scope block (per [`kirby-scrappy-local-launch`](../../kirby-scrappy-local-launch/SKILL.md) Module 1) is an optional local-service variant of that journey, not a replacement for it; where `kirby-scrappy-local-launch` Module 1 says "3-step", read it as this compact variant.
5. **Intent-Split Subpage Links:** Place in the header/nav or a dedicated below-the-fold hub block (never above the fold in-content, preserving §6.4 and §10 item 11 outside the `/how-our-prices-work` carve-out) to route specialized sub-intents (`repairs` vs. `servicing` vs. `new installations`) cleanly without diluting the primary page's commercial focus.
6. **Service-Specific Review Proof, Plain-Text Accreditations & Authentic Job Photography:** Surface verified, **suburb + service matched** customer quotes (never transplant a review to a town where the job did not occur; follow `§1.8` scannable copy, §13 open-invitation & FTC guardrails, and [`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 7 Rules 3 & 8 for authentic photos and reviews), **currently-held, checkable accreditation numbers as indexable plain text where applicable (`Gas Safe`, `SRA`, `GDC`; regulator-published identifiers only) paired with verified technician names with written consent**, and unedited in-situ photos with honest alt text and no synthetic EXIF geotagging (`§7.1`, `§20`).
7. **Interactive Postcode Checker & Local Map (Banning 50-Town Footer Lists):** On Tier 3 geo-hubs and town-specific local geo service pages only (Tier 1/Tier 2 pages follow §11.3 item 1 as written; [`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 7 §7.3 Gate 0, Module 7 Rules 4 & 7, and Module 11 §11.2/§11.3), replace bloated SEO town-list footers with a genuine postcode/serviceability lookup widget ([`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 7 §7.3 Gate 0-served areas only, no persistent PII) paired with a lazy-loaded area polygon map (never a central-office pin) while preserving Rule 7 neighbor links.
8. **Pre-Booking Objection FAQs (Non-AJAX HTML Accordions):** Answer exact cost, warranty, SLA, and disruption questions immediately prior to call/booking engagement using **standard non-AJAX HTML accordions** (`div`/CSS/JS toggle or native `<details>` — **never AJAX-loaded**, so search/LLM crawlers parse answers directly in initial HTML); following [`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 7 Rule 2 and [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.49, **mandatory house guardrail (not advisory):** emit **none** of `AggregateRating` or `Review` business markup anywhere on the site, and none of `AggregateOffer` or `Offer` markup except genuine ecommerce product offers with visible prices (`Service` / `LocalBusiness` JSON-LD is unaffected).
9. **Repeated Conversion Closer:** End with a clean, friction-free **Call (`tel:`) / Book Online** terminal CTA band (except §6.3 premium/high-status positioning; `§6.2` CTA copy) matching the header promise and sticky mobile call bar.
10. **Service Telemetry Audit:** Measure scroll-depth-to-booking rate and call/form submission efficiency alongside [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 5 (Day-30 page-level call/CRM attribution) + Module 9 §9.9 (scroll-depth proxy).

### 21.2 The 10-Point Blog Post Blueprint (Advisory — Educational & BOFU-Adjacent Content)
1. **Author + Qualified Reviewer Credential Bar:** Display real, named authors and, where a genuine credential-verified reviewer exists (strongly preferred on YMYL/regulated topics), credentialed practitioner reviewers with verifiable presence, consent, and direct outbound profile links ([`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.50; [`kirby-practitioner-insight-engine`](../../kirby-practitioner-insight-engine/SKILL.md) for first-hand SME review — never fabricate personas).
2. **Visible Published & Updated Dates:** Surface accurate top-of-post recency timestamps so readers can judge the freshness of volatile cost/spec guidance (any crawler or ranking benefit is unverified).
3. **Direct Price & Answer in Opening Lines:** Answer the core query and price/scope range inside the first paragraph (`§1.8` BLUF capsule), banning 400-word background preambles.
4. **Key Takeaways Summary Box:** Place a concise bulleted executive summary card immediately beneath the opening answer for rapid visual skimming (BOFU alternatives/comparison hubs use `4–5` bullets ending with a text CTA per [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.50C).
5. **Sticky Desktop Consultation CTA Sidebar:** Keep a persistent, low-friction consultation or next-step action panel anchored cleanly on desktop viewports without blocking reading flow.
6. **Heading Hierarchy (`H1 → H2 → H3`) & Money-Page Internal Links:** Enforce one `<h1>`, question-matched `<h2>` headings with `<h3>` subtopics, and descriptive-anchor inline links feeding the target commercial/service page alongside inline contextual CTAs (e.g., `"see our prices"`, `"book an inspection"`, per §1.8 scannable copy rules and §5.2 you-first wording).
7. **Embeddable Calculator, Interactive Study Magnet & Original Visuals:** Where users compare sizing, costs, or multi-variable scenarios, embed a zero-fluff DOM tool or interactive study guide (building standalone magnets via [`kirby-gemini-interactive-study-pages`](../../kirby-gemini-interactive-study-pages/SKILL.md) or [`kirby-linkable-microsite-factory`](../../kirby-linkable-microsite-factory/SKILL.md)), paired with original photos/diagrams carrying descriptive `alt` text.
8. **Scoped Comparison Tables (`<table>`) & Explicit Evidence:** Present structured HTML comparison data rather than walls of generic prose ([`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.48).
9. **Sourced Citations & Single Clear Closing Bridge CTA:** Link to authoritative sources for every quoted number/stat alongside first-hand experience, and end with **one** clear closing bridge CTA to the matching 10-Point Service Page or BOFU Alternatives hub ([`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.50; §6.4 top-30% quad-pack and items 5/6 inline links unaffected).
10. **Scroll-Depth & Behavioral Engagement Telemetry:** Monitor post-scroll-depth-to-intake rate and pogo-sticking exits via [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 5 / Module 9 §9.9.
