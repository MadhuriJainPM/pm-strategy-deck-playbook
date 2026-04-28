# How to Use Context Templates

Fill these files in order before running any Claude instruction.

Each file feeds one or more slides.

An empty section = a gap in your product strategy, not a failure. Mark unknowns `[OPEN QUESTION: ...]` — never guess.

---

## Order

### Foundation (do first)
**00** → Research sources (fill Section 1 before searching anywhere else)

### Why it matters
**01-03** → Market, customer problem, business case

### How you got here + where you are
**04-05** → History + current state

### Honest assessment
**06-09** → Competitive, strengths, gaps, customer evidence

### Where you're going
**10-12** → Vision, migration journey, roadmap

### What you need
**13-14** → Investment, leadership decisions

---

## Mapping: Context file → Slide

| File | Feeds Slide # | Slide Name |
|---|---|---|
| 00_research_sources | All | Master source inventory |
| 01_market_opportunity | 1 | Market opportunity |
| 02_customer_problem | 2 | Customer problem |
| 03_business_case | 3 | Business case |
| 04_product_evolution | 4 | Product evolution |
| 05_current_state | 5 | Current state |
| 06_competitive_landscape | 6 | Competitive landscape |
| 07_our_strengths | 7 | Our strengths |
| 08_honest_gaps | 8 | Honest gaps |
| 09_customer_evidence | 9 | Customer evidence |
| 10_strategic_direction | 10 | Strategic direction |
| 11_migration_journey | 11 | Migration journey |
| 12_roadmap | 12 | Roadmap |
| 13_investment_gaps | 13 | Investment gaps |
| 14_leadership_decisions | 14 | Leadership decisions |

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
