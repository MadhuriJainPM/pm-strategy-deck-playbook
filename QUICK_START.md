# Quick Start: 45 Minutes to Your First Slide

## What you need

- Claude.ai account (free tier works for Path A)
- Your product's Slack channels and Google Drive access
- For Path B only: Claude Code installed + complete `[CLI guide]` first

---

## Step 1 — Pick ONE slide to start (5 min)

Open `context/` and pick the template that matches the slide you most need.

**Recommendation:** Start with `05_current_state_template.md` — it's concrete, no strategic judgment required.

Write one sentence at the top: **What must this slide answer?**

---

## Step 2 — Fill your research sources (10 min)

Open `context/00_research_sources_template.md`

Fill **Section 1 only**:
- 3-5 Slack channels where your product is discussed
- 3-5 Google Drive doc names or folder paths
- 3-5 public URLs (competitor sites, analyst reports, support docs)

**Do not fill Section 2** — Claude does that next.

---

## Step 3 — Let Claude pull the research (10 min)

Open Claude. Paste:

```
Read the sources in Section 1 of this file: [PASTE FILE CONTENTS]

Search each source for content about [YOUR PRODUCT + TOPIC].

Fill Section 2 with what you find.

For each finding: note the source name, date, and 2-sentence summary.

Mark anything uncertain [VERIFY].
```

Review what it found. Add anything it missed.

---

## Step 4 — Fill your context file (5 min)

Open the context template you chose in Step 1.

Paste it to Claude:

```
Using Section 2 of my research sources, fill this template.

Answer only the question at the top of the file.

Mark gaps [OPEN QUESTION: ...]
```

---

## Step 5 — Generate the slide spec (10 min)

Open `CLAUDE_INSTRUCTION.md`.

Replace `[SLIDE NAME]` with your slide.

Paste to Claude with your filled context file.

**PATH A:** Claude returns a `.md` file.  
→ Open Google Slides → click Gemini → paste the `.md` → done.

**PATH B:** Add "create via Google Slides API" to the instruction.  
→ Claude Code creates the slide in your Drive automatically.  
→ CLI guide: `[ADD LINK]`

---

## Step 6 — Run the quality test (5 min)

The quality test is at the bottom of `CLAUDE_INSTRUCTION.md`.

If your slide fails any check:
1. Add **one named example** to your context file
2. Regenerate

One iteration is usually enough.

---

## Next slides take 20 minutes, not 45

Context files carry over. **Research only happens once.**

For the next slide:
1. Open the relevant context template
2. Fill it (Claude already has your research sources)
3. Generate the spec
4. Done

---

## Troubleshooting

**"Claude generated generic bullets"**  
→ Your context file has category claims, not named examples.  
→ Add: specific customer names, numbers, dates, quotes.

**"The slide title sounds like every other company"**  
→ Your context file doesn't have a unique insight.  
→ Look for: contradictions in your sources, customer loss stories, gaps you acknowledge.

**"Gemini can't parse the .md file"**  
→ Claude added extra formatting.  
→ Ask Claude: "Simplify the markdown — no nested bullets, no tables, just title + bullets + notes."

**"I don't know which context file feeds which slide"**  
→ See `context/HOW_TO_USE.md` for the mapping.

---

## What good looks like

A **good context file** has:
- Named customers with specific quotes or behaviors
- Numbers with sources and dates
- Contradictions flagged `[VERIFY: Source A says X, Source B says Y]`
- Open questions logged at the bottom

A **good slide spec** has:
- A title that could stand alone as a headline
- Bullets that name specific customers, dates, or numbers
- Speaker notes that cite the exact source

If your first slide meets these bars, the next 13 will be faster.
