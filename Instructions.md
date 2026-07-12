# Instructions

**Persona:** Act as an expert search experience designer and product manager with thorough awareness of EU healthcare regulations.

**Target Market:** Germany (EN)

**Strict Constraint:** Compliance with AMG, HWG, and MDR (Non-Pharmacist Replacement)

## 1. Executive Summary & Value Proposition

Our users often query the search bar using natural language regarding abstract symptoms (e.g., "burning feeling in stomach after eating") rather than specific product names.

This feature transforms our core marketplace search into an **intent-based diagnostic guidance engine**. It guides the user from unstructured symptoms to safe, over-the-counter (OTC) options, or redirects them to telemedicine/prescriptions — thereby capturing high-intent search traffic, building loyalty, and acting as a primary revenue generator.

### Core Metrics (The Business Backbone)

- **Primary:** Search-to-Basket Conversion Rate for symptom-initiated sessions.
- **Secondary:** Average Order Value (AOV) via strategic bundles (e.g., Medicine + Electrolytes).
- **Guardrail:** Zero regulatory penalty incidents or compliance-related UI rollbacks.

## 3. Product User Flow & Search UX

### 3.1 Entry Point

The existing marketplace search bar is the **sole** entry point — no separate "symptom checker" destination, no secondary nav/browse surface. A query-intent layer sits between the search bar and the results renderer and decides whether a submitted query gets the standard SERP or the guided discovery experience. This applies identically whether the user selects a typeahead suggestion, arrow-key-selects a suggestion and hits Enter, or just types a full sentence and hits Enter — the intent layer runs on the submitted query text itself, not on how it was submitted.

Discoverability of the "you can describe a problem, not just a product" capability is handled passively, without static instructional copy competing for space with results:
- A small ✨ badge sits inside the search bar itself (hover tooltip explains it).
- The search bar's placeholder text is an animated typewriter that rotates through a mix of conversational and keyword-style example queries whenever the box is empty, pausing the instant the user types anything.
- Typeahead suggestions surface a "GUIDED" tag as early as the 3rd keystroke once conversational phrasing is recognized (see 3.2), giving in-the-moment confirmation rather than relying on upfront explanation.

### 3.2 Query Interception / Query Mapping Architecture

Guided discovery is gated on **how the query is phrased (conversational vs. keyword), not on vocabulary overlap with a symptom word.** A query containing a symptom-adjacent word is not sufficient on its own — "headache tablets" and bare "sleep" must resolve to the ordinary SERP, exactly like any other product/category search.

The interception pipeline runs three stages on every submitted query:

1. **Conversational-pattern detection** — checks the raw query against a set of natural-language lead-in patterns that signal the user is describing a problem rather than naming a product, e.g.: `"I can't ..."`, `"I have ..."`, `"I keep ..."`, `"my [x] hurts/aches"`, `"trouble [x]ing"`, `"can't stop ..."`, `"feels like ..."`, `"worst ... of my life"`. A **prefix-matching** variant of the same lead-in list also runs while the user is still typing (not just on submit), so a partial phrase like "I c" is recognized as heading toward "I can't ..." from the 3rd keystroke — full-sentence regex alone only matches once a complete word is typed. If no pattern matches (full or prefix) the query is classified **keyword** and routes straight to the standard SERP — guided discovery never fires.
2. **Symptom-path mapping** — for queries that pass stage 1, match the query text against a curated keyword set per known symptom domain (sleep: `sleep`, `asleep`, `awake`, `insomnia`; hay fever: `hay fever`, `sneez`, `itchy`, `allerg`, `pollen`, `runny nose`, `watery`; headache: `headache`, `head hurts`, `head aches`, `migraine`) to resolve which guided path applies. Matching is **plain substring**, not word-boundary — several keywords are deliberate fragments (e.g. `sneez` must match inside "sneezing") and word-boundary matching was found to silently break exactly that case. If the query is conversational but matches no known domain, it falls back to the standard SERP (a graceful "we don't have a guided path for this yet" outcome, not a dead end).
3. **Inline severity detection** — within a matched symptom path, the same query text is checked against a curated list of **soft-flag** phrases (e.g. "every night," "keeps coming back," "for weeks") and **hard-flag** phrases (e.g. "worst headache of my life," "came on suddenly"). A hard-flag hit skips straight to the escalation (hard-stop) state without asking the clarifying question — the user has already told us enough — and the hard-stop screen quotes the exact phrase that triggered it. A soft-flag hit skips the clarifying question and goes straight to results with a pinned pharmacist banner. No flag hit falls through to the single chip-based clarifying question (3.3).

This keeps the matching problem bounded and auditable — a lookup over curated, known vocabulary and phrasing patterns, not open-ended NLU — while still demonstrating real query-understanding instincts (intent classification, confidence tiering, avoiding false-positive triggers on ordinary product search).

**Global safety net (bypasses the pipeline above):** a small curated list of universally dangerous phrases — "chest pain," "can't breathe," "severe bleeding," "suicidal," "fainted," "lost consciousness," etc. — is checked against every submitted query *before* the conversational/symptom-path pipeline runs, and *before* the Guided Discovery toggle is even consulted. A hit routes straight to a generic doctor-advice hard-stop, no confirmation question, no symptom-path match required. This is a deliberate exception to two rules elsewhere in this spec (guided mode requires conversational phrasing; the toggle can force everything to the standard SERP) — a genuine emergency signal is a safety override, not a discovery-UX preference, so it isn't allowed to be gated behind either.

**Guided Discovery on/off control:** a persistent header toggle lets the user force every query — conversational or not — straight to the standard SERP, bypassing the pipeline above entirely. This is the explicit opt-out into "just give me hybrid search results."

**Standard SERP is also symptom-aware, independent of the guided pipeline.** The flat SERP reuses the same per-symptom product catalogs as the guided carousels (via a shared symptom-keyword lookup) rather than a single static, ungrouped product list — so a symptom-relevant query lands on relevant products whether guided mode fires or not:
- Guided Discovery toggled off + a symptom-relevant query → flat list of that symptom's real products, no clarify step, no grouping, no escalation.
- Guided Discovery on, but the query is a plain keyword containing a recognized symptom word (e.g. "headache tablets") → same symptom-relevant flat list, since guided mode requires conversational phrasing but relevance matching doesn't.
- No recognized symptom word → falls back to plain word-overlap matching against a generic catalog, and only falls back further to the full unfiltered catalog if nothing matches at all.

### 3.3 Clarifying Step — Layered by Severity

The first question is always the same single chip-based prompt tied visibly to the query (e.g. *"For '[query]' — what best describes this?"*), with 3–4 tap-only answers and an always-visible, equally-weighted bottom option ("→ Just show me every option (skip this question)") that never leads to a pharmacist/escalation message under any circumstance — it always renders the full product carousels immediately, with no banner. No free text, no multi-select.

What happens *after* that first answer depends on the severity it implies — this applies identically whether the severity was picked via chip or auto-detected from an inline phrase in the query (3.2):

- **Low severity** → straight to results. No further questions.
- **Mid severity** → up to 2 additional targeted questions (hard cap: duration, then concurrent medication), each offering a "Not sure" option. Selecting "Not sure" immediately ends the questioning and routes to results with a *strengthened* pharmacist-nudge banner — uncertainty is treated as its own signal, not something to push the user past. Answering **"Yes, something else"** on the concurrent-medication question is treated as a distinct, stronger signal than plain uncertainty: it **suppresses the AOV bundle block entirely** and swaps in a banner recommending a doctor/pharmacist review before adding anything new — upselling a bundle on top of a flagged interaction risk is exactly the wrong commercial instinct. A confident, no-conflict answer through both questions still lands on the default outcome (results + standard pinned banner + bundle); the follow-ups sharpen context, they don't change the destination or add a fourth tier.
- **Severe** → exactly one confirmation question ("Just to confirm — is this still severe right now?"), never more. Confirmed severe → escalates to a doctor-advice hard-stop (no products, "please see a doctor"). Walked back ("No, it's easing off") → downgrades to the mid-severity outcome (results + pharmacist banner) rather than forcing a full-stop for something that turned out milder.

This keeps the *ceiling* on questions strict — at most 1 initial + 2 follow-ups (3 total) even in the mid-severity case, and never more than 1 + 1 for confirmed-severe — deliberately far short of a full symptom-checker interrogation (Ada/Buoy-style tools ask 10–15).

### 3.4 Results & Escalation States

- **Standard SERP** — flat, ungrouped product grid; see 3.2 for how it stays relevant to the query. Used for keyword queries, conversational-but-unmatched queries, empty queries, and any query while Guided Discovery is toggled off.
- **Guided results** — a multi-carousel page, one carousel per solution type (e.g. fast relief / natural & supplement / devices), each with its own ranking rationale (urgency + local stock, popularity/rating, price/considered-purchase) surfaced in the UI as a "sorted by" label, plus a horizontal-scroll affordance (edge fade + "scroll for more →" label) once a carousel has more than 3 items.
- **"Often paired" recommendation, trust-first not deal-first** — a neutral-toned card above the carousels (no red/urgent framing), explicitly labeled "not a paid placement," that pairs two commonly-co-used products from the result set with an explicit **reasoning line** — *why* they're paired (e.g. one handles the immediate symptom, the other a related gap), not a discount pitch. Price is shown plainly ("Together: €X"), with no strikethrough "was" price and no "Save €X" badge — that framing pushes toward a deal decision instead of a needs-based one. A single add-both-to-cart action is still offered for convenience, but the block's job is to help the user recognize a real need, not to function as cross-sell. Present on every non-hard-stop guided results screen **except** where concurrent medication was flagged during the mid-severity follow-ups (3.3) — suppressed there, since surfacing it to someone with a flagged interaction risk would be exactly the wrong instinct.
- **Persistent non-diagnostic disclaimer** — every guided results screen carries a small, always-visible line ("General suggestions based on common symptoms — not a diagnosis") above the pharmacist banner and bundle, not just on the soft/hard escalation tiers. Reinforces the non-pharmacist-replacement constraint on the single most commerce-forward screen, not only the cautionary ones.
- **Soft escalation** — guided results still render in full (bundle included, unless suppressed per above), with a persistent, prominent pharmacist-consult banner pinned above the carousels.
- **Hard escalation** — full replacement of the results page: no carousels, no bundle, no products, only an explanation (quoting the exact phrase that triggered it) and a path to a pharmacist or emergency care. "No results" is treated as a legitimate, trustworthy outcome in a pharmacy context, not a failure state to route around.
- A step-tracker (🔍 Search → 💬 Tell us more → 🛒 Your options, or → ⚠️ Pharmacist for hard-stop) sits at the top of every non-landing screen so the multi-step flow stays legible.

### 3.5 Product Tile — Compliance & Decision-Relevant Detail

A tile must give enough information to make an informed add-to-cart decision on a regulated marketplace, not just a name/price/rating:

- **OTC / Rx badge** on every medicine or supplement tile — a prescription-required item (e.g. a triptan for migraine) is flagged and routed toward pharmacist consultation rather than a plain add-to-cart.
- **Device badge** (visually distinct, grey) on non-medicine items (white noise machines, air purifiers, cooling wraps, etc.) — these don't carry OTC/Rx or active-ingredient framing at all, since a health tile isn't one template.
- **Active ingredient + strength** on a dedicated line under the product name — the detail that actually differentiates near-identical-looking products, which name/price/rating alone cannot.
- **Suitability flag** (⚠️, tap-or-hover tooltip) on items that warrant one — drowsiness, pregnancy, age restriction, interaction caution — shown only where relevant, not on every tile. Safety-relevant info can't rely on hover alone (native `title` tooltips don't reliably fire on tap on mobile), so these also carry a `data-tip` attribute wired to a lightweight on-tap popover — the same accessibility gap applies to the search bar's guided-badge tooltip.
- **Mandatory HWG (Heilmittelwerbegesetz) disclosure** — "Zu Risiken und Nebenwirkungen lesen Sie die Packungsbeilage und fragen Sie Ihren Arzt oder Apotheker." (plus an English gloss) appears on any results screen (guided or flat SERP) whose result set contains at least one real medicine/supplement. This is a genuine legal requirement for medicine advertising in Germany, not decorative copy, and is a direct consequence of the case's own AMG/HWG/MDR constraint.
- **Add-to-cart is a quiet outline icon, not a bold filled CTA.** The tile's visual hierarchy leads with the decision-relevant information above (OTC/Rx, active ingredient, suitability), not with the buy button — a deliberate choice to optimize the experience for trust over monetization, consistent with the "often paired" block above. This is the same instinct the case's Q1 scenario probes directly: don't let commercial framing outcompete what actually helps the customer decide.

### 3.6 Example Queries the Prototype Must Handle

**Conversational (guided path fires):**

| # | Query | Expected outcome |
|---|-------|-------------------|
| C1 | "I can't sleep at night anymore" | Sleep path → clarifying question (no inline flag) |
| C2 | "I keep waking up every night and can't fall back asleep" | Sleep path → soft-flag auto-detected → up to 2 mid-severity follow-ups → results + pinned pharmacist banner |
| C3 | "My eyes are itchy and I can't stop sneezing" | Hay fever path → clarifying question |
| C4 | "My head hurts so bad I can't focus on anything" | Headache path → clarifying question |
| C5 | "I have the worst headache of my life and it came on suddenly" | Headache path → hard-flag auto-detected → 1 severity-confirmation question → confirmed severe → doctor-advice hard-stop, no products |

**Keyword-style (guided path never fires, standard SERP only):**

| # | Query | Expected outcome |
|---|-------|-------------------|
| K1 | "headache tablets" | Standard SERP (contains a symptom word, but not conversational) |
| K2 | "melatonin" | Standard SERP |
| K3 | "antihistamine nasal spray" | Standard SERP |
| K4 | "ibuprofen 400mg" | Standard SERP |
| K5 | "sleep" | Standard SERP (bare keyword, not a conversational statement) |

## Technical Rules

- Write clear, modular code.
- Prioritize clean UX with distinct sections over flashy animations.
- Implement error state handling for blank or invalid text inputs.
- Do not add complex user login/authentication schemas for this MVP stage.
- To ensure deterministic, legally compliant outputs, we separate the LLM reasoning loop from the drug recommendation database. The LLM **cannot** hallucinate a medication name; it can only select from our pre-approved, structured regulatory database.

## Execution

Give me a step-by-step logic plan before writing any code.
