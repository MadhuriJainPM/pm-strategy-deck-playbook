# Quick Start: 45 Minutes to Your First Slide

## What you need

- **Claude Code** (this guide is for Claude Code, not Claude.ai web)
- Your product's Slack channels and Google Drive access
- Optional: Slackbot access to batch-fetch threads

---

## Step 1 — Fill your research sources (15 min)

Open `context/00_research_sources_template.md`

Fill **Section 1 only**:
- 3-5 Slack channels where your product is discussed
- 3-5 Google Drive doc names or folder paths
- 3-5 public URLs (competitor sites, analyst reports, support docs)

**PRO TIP — Use Slackbot:**
Instead of manually searching Slack, ask Slackbot:
```
Get me all threads, docs, and notes about [YOUR PRODUCT AREA] from #channel-name
```
Slackbot will return a summary. Copy the relevant URLs into Section 1.

**Do not fill Section 2 yet** — Claude Code does that next.

---

## Step 2 — Let Claude Code pull the research (10 min)

In Claude Code, paste:

```
Read context/00_research_sources_template.md

Search the sources in Section 1 for content about [YOUR PRODUCT + TOPIC].

Fill Section 2 with what you find.

For each finding: note the source name, date, and 2-sentence summary.

Mark anything uncertain [VERIFY].
```

Claude Code will search your Slack channels, Drive docs, and public URLs.

Review what it found. Add anything it missed.

---

## Step 3 — Pick ONE slide to start (2 min)

Open `context/output_templates/` and pick the template that matches the slide you most need.

**Recommendation:** Start with `05_current_state_template.md` — it's concrete, no strategic judgment required.

---

## Step 4 — Let Claude Code fill your context file (5 min)

In Claude Code, paste:

```
Read context/output_templates/05_current_state_template.md

Read context/00_research_sources_template.md

Fill the template using Section 2 of my research sources.

Replace all [PLACEHOLDERS] with real data from my research.

Mark gaps as [OPEN QUESTION: ...]

Save the filled template (overwrite the original file).
```

Claude Code will:
- Read the template structure
- Pull data from your research sources (Section 2)
- Replace [PLACEHOLDERS] with specific customer names, numbers, dates
- Save the filled template back to the same file

---

## Step 5 — Generate the slide spec (10 min)

In Claude Code, paste:

```
Read CLAUDE_INSTRUCTION.md

Read assets/brand_guide.md

Read context/output_templates/05_current_state_template.md

Generate a Gemini-ready slide spec for: Current State

Follow all rules in CLAUDE_INSTRUCTION.md

Include Salesforce brand guidelines (colors, fonts) in the output.
```

Claude Code will generate a structured `.md` file with:
- Slide title (declarative statement)
- Design notes (Salesforce colors, fonts)
- 3-5 bullets with specific facts/numbers/customers
- Speaker notes with sources

---

## Step 6 — Create the slide

### PATH A: Manual (via Gemini) — Recommended for most users

**What you need:**
- Google Slides account
- Gemini in Google Slides (available to most Google Workspace users)

**Steps:**
1. Copy the generated `.md` spec from Claude Code
2. Open Google Slides
3. Click **Gemini** → "Create slide from text"
4. Paste the `.md` spec
5. Gemini creates the slide with Salesforce branding

**Done!** Your slide is created with correct colors and fonts.

---

### PATH B: Automated (via Google Slides API) — For advanced users

**⚠️ Requires technical configuration:**
- Homebrew, Google Cloud CLI, Google Workspace CLI
- Google Cloud project with Slides API enabled
- Significant setup time (30-60 minutes)

**Full setup guide:** https://docs.google.com/document/d/1BaHRbUlAbJNhT5KfMs0LwtbxtPTbsCNuC3kA6FaD3JU/edit?usp=sharing

**Once setup is complete:**

Add to your Claude Code instruction:
```
After generating the spec, create the slide directly via Google Slides API using .claude/skills/gws-slides-creator/
```

Claude Code creates the slide in your Drive automatically.

---

**Recommendation:** Start with PATH A. Only use PATH B if you need to generate 10+ slides programmatically.

---

## Step 7 — Run the quality test (5 min)

The quality test is at the bottom of `CLAUDE_INSTRUCTION.md`.

If your slide fails any check:
1. Add **one named example** to your context file
2. Regenerate

One iteration is usually enough.

---

## Next slides take 20 minutes, not 45

Context files carry over. **Research only happens once.**

For the next slide:
1. Pick a template from `context/output_templates/`
2. Ask Claude Code to fill it (it already has your research sources)
3. Generate the spec
4. Done

---

## Folder structure clarification

```
context/
├── 00_research_sources_template.md   ← YOU fill Section 1 (manually or via Slackbot)
├── HOW_TO_USE.md                      ← Read this for template mapping
└── output_templates/                  ← CLAUDE CODE fills these
    ├── 01_market_opportunity_template.md
    ├── 02_customer_problem_template.md
    ├── 05_current_state_template.md
    └── ... (14 templates total)
```

**Key distinction:**
- `00_research_sources_template.md` = YOUR input (where to search)
- `output_templates/*.md` = Claude Code's output (synthesized findings)

---

## Troubleshooting

**"Claude Code generated generic bullets"**  
→ Your research sources (Section 2) have category claims, not named examples.  
→ Add: specific customer names, numbers, dates, quotes to Section 2 first.

**"The slide title sounds like every other company"**  
→ Your context file doesn't have a unique insight.  
→ Look in your research for: contradictions, customer loss stories, gaps you acknowledge.

**"Gemini can't parse the .md file"**  
→ Claude Code added extra formatting.  
→ Ask: "Simplify the markdown — no nested bullets, no tables, just title + bullets + notes."

**"I don't know which context file feeds which slide"**  
→ Read `context/HOW_TO_USE.md` for the template-to-slide mapping.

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
