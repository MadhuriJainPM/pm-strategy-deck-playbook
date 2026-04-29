# Instruction for Claude — Generate Slide Specs

Copy this instruction and paste it to Claude once you have filled your context files.

---

## The instruction

Read all files in this order:

1. `context/00_research_sources_template.md` — your source inventory
2. `context/output_templates/[relevant context file]` — depends on which slide
3. `assets/brand_guide.md` — Salesforce brand guidelines

Then generate a Gemini-ready slide spec for: **[SLIDE NAME]**

---

## Rules for the slide spec

### Slide title
One declarative statement. Not a topic label.

- ✅ GOOD: "Meta Direct customers face $2M+ Data Cloud costs — blocking 80% of UCP migrations"
- ❌ BAD: "Migration Challenges"

### Body
3-5 bullets, max 12 words each.

Every bullet must name a **specific fact, number, customer, or date**.  
No bullet that a competitor could also write about their product.

- ✅ GOOD: "Natura (15 WABAs): kept 6 highest-volume numbers on Blip — migration risk too high"
- ❌ BAD: "Enterprise customers face migration complexity"

### Speaker notes
Three sentences:

1. **The "so what"** in plain English (why this slide matters)
2. **Where this data came from** (Slack thread, Drive doc, customer conversation)
3. **The question this slide will prompt from leadership** (so you can prepare the answer)

### Quality test

The spec passes if:

- ☐ Every claim has a **named source** or **named customer**
- ☐ The title works as a **standalone statement** (could be a tweet)
- ☐ A skeptical VP cannot say **"so what?"** or **"where did this come from?"**
- ☐ No words: "leverage", "synergy", "world-class", "best-in-class", "innovative", "robust"

---

## Format

Output as a structured `.md` file that I can paste directly into Gemini in Google Slides.

Use this structure:

```markdown
# SLIDE TITLE
[Declarative statement]

## DESIGN NOTES (for Gemini)
- Use Salesforce brand colors: Dark Blue (#032D60), Blue (#0B5CAB), Orange (#E69138)
- Title: Avant Garde Demi SFDC, 26pt, bold
- Body: Salesforce Sans, 20pt
- 16:9 slide format

## CONTENT
- Bullet 1 [specific, named, sourced]
- Bullet 2
- Bullet 3

## SPEAKER NOTES
**So what:** [One sentence]
**Source:** [Slack thread / Drive doc / customer name + date]
**Leadership will ask:** [The predictable follow-up question]
```

---

## PATH B (optional — automated)

After generating the spec, you can call the Google Slides API using `.claude/skills/gws-slides-creator/` to create the slide directly in Google Slides.

Reference guide: https://docs.google.com/document/d/1BaHRbUlAbJNhT5KfMs0LwtbxtPTbsCNuC3kA6FaD3JU/edit?tab=t.0

---

## Repeat for each slide

The context files carry across — **you only do the research once**.

For the next slide, just change `[SLIDE NAME]` and point to the relevant context file.
