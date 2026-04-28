# What We Built: WhatsApp Deep Dive Case Study

## The brief

Build a WhatsApp channel deep-dive strategy deck for Salesforce Marketing Cloud Next leadership. Target audience: senior product leadership familiar with SFMC terminology, evaluating the WhatsApp product area.

**Deck structure:** 4 sections
1. Product Evolution — BSP era (2021) to present
2. Current Landscape & Strategy — Migration journeys (MCE→Direct, MCE→UCP, MoC→UCP)
3. Competitive Landscape — vs. Blip, Infobip, Gupshup, Twilio
4. Vision & Gaps — What it takes to move customers to MoC, what's blocking it

**Tone requirement:** Insight-led, not feature-led. Each slide: ONE clear point. Declarative titles, not topic labels.

---

## Research phase

**By the numbers:**
- **13 Slack channels** identified (help-sell-whatsapp, whatsapp-strategic-partnership, whatsapp-global-heroes, etc.)
- **51 internal URLs** catalogued (Confluence, Google Drive, internal Slack files)
- **20+ public URLs** (competitor sites, analyst reports, industry blogs)
- **3 contradictions flagged** for verification (When MCE went Direct, DE throughput targets, template monitoring roadmap status)

**Time invested:** ~8 hours across 3 days

**Research pattern:** Started with obvious channels (#help-sell-whatsapp), then followed thread references to discover adjacent channels. Public URLs came from competitor intel and industry analysis searches.

---

## What the context files revealed

### Easy to fill (concrete data available):
- **product_evolution.md** (211 lines) — whiteboard photos captured the full 2021-2026 arc with design decisions
- **glossary.md** (137 lines) — terminology well-documented in enablement materials
- **moc_strengths_weaknesses.md** (180 lines) — R264 product brief had feature comparison table

### Hard to fill (required synthesis):
- **blip_builder_assistant_analysis.md** (327 lines) — had to extract from competitor help docs and blog posts
- **blip_ai_template_evaluation.md** (397 lines) — same challenge, lots of inference from public materials

### Never filled (empty placeholders):
- **current_landscape.md** — customer distribution data exists but wasn't prioritized
- **competitive_landscape.md** — partial data in research_sources but never synthesized
- **vision_and_gaps.md** — most contentious, least consensus in sources

**What this signals:** Easy = past decisions (already documented). Hard = competitor intel (requires interpretation). Empty = future strategy (still being debated internally).

---

## What Claude generated well vs. needed iteration

### Generated well on first try:
- **Architecture evolution matrix** (option4_comparison_matrix.md) — Claude nailed the era-by-era structure from product_evolution.md context
- **Current state slide** (customertoday.md) — straightforward data presentation, no interpretation needed

### Needed 2-3 iterations:
- **Competitive landscape** (competitive_landscape_slide.md) — first draft was too generic ("enterprise customers want..."). Had to add specific customer names (major Brazilian bank, global beauty company) to context file for credibility.
- **Migration challenges** (ucpmigration.md, mocmigration.md) — first drafts lacked the "honest constraint" framing. Needed explicit instruction: "Include what's NOT working, not just what is."

**Pattern:** Claude generated specificity when context files had specific examples. When context was vague, output was vague. One iteration with added examples fixed it every time.

---

## Time breakdown

| Phase | Hours | Notes |
|---|---|---|
| Research | ~8h | Slack searches, Drive exploration, logging in research_sources.md |
| Context writing | ~6h | Synthesis into 6 filled context files (product_evolution, glossary, moc_strengths, blip_*) |
| Prompt engineering | ~4h | Writing slide_by_slide.md master template + 3 detailed slide specs |
| CLI setup | ~2h | (Not completed — gws CLI installation blocked) |
| **Total** | **~20h** | vs. 40+ hours traditional deck-building |

**Time saved:** ~50% reduction by front-loading research into structured context files. Claude then generated slide specs in minutes, not hours.

---

## The one insight

**Named examples beat category claims every time.**

**Generic (fails credibility test):**  
> "Some enterprise LATAM customers prefer competitors for scale and AI confidence."

**Specific (survives leadership scrutiny):**  
> "Major Brazilian beauty company (15 WhatsApp Business Accounts) stayed with Blip citing real-time throughput (15k msg/sec vs. our 8k) and no confidence in Agentforce migration path. Highest-volume 6 numbers remain on competitor — business could not risk downtime."

The second version names the customer type, quantifies the gap, and explains the decision. Leadership can't dismiss it as hearsay.

**Rule:** If you can't name the customer (even anonymized as "major bank"), the example isn't strong enough for the deck.

---

## Sample outputs

### CLI-generated slide
`[ADD SAMPLE SLIDE LINK]` — (Not completed in this project, but the infrastructure is ready)

### Example generated prompts
See `generated_prompts/` folder:
- **competitive_matrix.md** — 5-era architecture evolution matrix
- **competitive_landscape.md** — Competitive positioning vs. Blip, Infobip, Gupshup
- **current_state.md** — Customer distribution and migration blockers

---

## Lessons learned

### What worked:
1. **research_sources.md structure** — Section 1 (Where to Search) prevented "where did I see that?" archaeology later
2. **Flagged contradictions** (Section 3) — built credibility by acknowledging uncertainty
3. **Named customer examples** — every "major bank" or "global automaker" reference came from real conversations logged in sources

### What didn't:
1. **Empty context files** — competitive_landscape.md and vision_and_gaps.md stayed empty because synthesis was too contentious. Should have filled with "OPEN QUESTION" sections instead of leaving blank.
2. **Too many prompt variations** — option1, option1_v2, option4 — should have picked ONE visual format earlier
3. **CLI setup blocked** — gws CLI not installed, so couldn't demonstrate end-to-end automation (PATH B)

### Would do differently:
- **Start with 05_current_state.md first** (easiest to fill) to build momentum
- **Fill every context file with at least OPEN QUESTION sections** — empty files signal "didn't try" not "don't know"
- **One visual format per slide** — the proliferation of options created decision paralysis

---

## Reusability for other PMs

**High value (reuse as-is):**
- `research_sources.md` structure
- Context file templates (product_evolution, competitive, strengths/gaps)
- CLAUDE_INSTRUCTION.md quality test

**WhatsApp-specific (adapt content, keep structure):**
- All filled context files (product roadmap, customer examples, competitive data)
- Slide titles and insights (tailored to WhatsApp positioning)

**Time to adapt for new product:** Estimated 12-15 hours (vs. 20 hours from scratch)
