# How to Use Context Templates

## Two types of files:

### 1. INPUT (YOU fill this):
- **`00_research_sources_template.md`** — Your master source inventory
  - Fill Section 1 manually (or use Slackbot to batch-fetch)
  - Claude Code fills Section 2 by searching your sources

### 2. OUTPUTS (CLAUDE CODE fills these):
- **`output_templates/*.md`** — 14 templates for synthesized findings
  - Claude Code reads your research sources
  - Organizes findings into these structured templates
  - You review and add nuance

---

## Workflow order

### Foundation (do first)
**00** → Research sources (YOU fill Section 1 before anything else)

### Claude Code fills these next (in any order):

#### Why it matters
**01-03** → Market, customer problem, business case

#### How you got here + where you are
**04-05** → History + current state

#### Honest assessment
**06-09** → Competitive, strengths, gaps, customer evidence

#### Where you're going
**10-12** → Vision, migration journey, roadmap

#### What you need
**13-14** → Investment, leadership decisions

---

## Mapping: Context file → Slide

| File | Location | Feeds Slide # | Slide Name |
|---|---|---|---|
| 00_research_sources | context/ | All | Master source inventory |
| 01_market_opportunity | output_templates/ | 1 | Market opportunity |
| 02_customer_problem | output_templates/ | 2 | Customer problem |
| 03_business_case | output_templates/ | 3 | Business case |
| 04_product_evolution | output_templates/ | 4 | Product evolution |
| 05_current_state | output_templates/ | 5 | Current state |
| 06_competitive_landscape | output_templates/ | 6 | Competitive landscape |
| 07_our_strengths | output_templates/ | 7 | Our strengths |
| 08_honest_gaps | output_templates/ | 8 | Honest gaps |
| 09_customer_evidence | output_templates/ | 9 | Customer evidence |
| 10_strategic_direction | output_templates/ | 10 | Strategic direction |
| 11_migration_journey | output_templates/ | 11 | Migration journey |
| 12_roadmap | output_templates/ | 12 | Roadmap |
| 13_investment_gaps | output_templates/ | 13 | Investment gaps |
| 14_leadership_decisions | output_templates/ | 14 | Leadership decisions |

---

## What "filled" means

A filled context file has:

✅ **Named customers** with specific behaviors or quotes  
✅ **Numbers** with sources and dates  
✅ **Contradictions** flagged `[VERIFY: Source A says X, Source B says Y]`  
✅ **Open questions** logged at the bottom

A placeholder context file has:

❌ Generic category claims ("enterprise customers want...")  
❌ Numbers without sources  
❌ No acknowledgment of gaps or unknowns

---

## Tips

1. **Start with 00_research_sources first.** It's your master index. Claude will reference it for every other file.

2. **Fill 05_current_state early.** It's the easiest (concrete data, no judgment calls) and builds confidence.

3. **Don't skip the open questions.** They're not failures — they're your research backlog. Leadership respects "we don't know yet" more than guesses.

4. **Name customers even if you anonymize later.** "Major Brazilian bank" is better than "enterprise customers" — but only if you know which bank while writing.

5. **One iteration is usually enough.** If Claude generates generic bullets, add one specific example to your context file and regenerate. Don't iterate 5 times — fix the input.
