# PM Strategy Deck Playbook

## What this is

A methodology for building product strategy decks using Claude + Gemini. Developed while building a WhatsApp channel deep-dive for Salesforce Marketing Cloud Next leadership.

**The core insight:**

Most AI-generated decks fail not because of bad prompts but because of bad context. If you give Claude disorganized research, it produces generic slides. This repo shows how to structure your research so Claude generates slide specs that survive leadership scrutiny — and Gemini turns them directly into slides.

The difference is specificity. "WhatsApp customers want better AI" is generic. "Natura stayed with Blip citing real-time throughput (15k msg/sec vs. our 8k) and no confidence in Agentforce migration path" is specific. Claude can only generate the second type if you give it structured context files with named customers, numbers, and sources.

## How the workflow works

```
  YOU fill context files        →    Claude reads them        →    Gemini builds slides
  (your product's research)          generates slide specs         (paste .md into Gemini)
  context/*.md                        prompts/*.md                  Google Slides ✓
```

**PATH A (manual):** Claude generates a `.md` spec → you paste it into Gemini in Google Slides → slide created  
**PATH B (automated):** Claude Code calls Google Slides API directly  
Full CLI guide: https://docs.google.com/document/d/1BaHRbUlAbJNhT5KfMs0LwtbxtPTbsCNuC3kA6FaD3JU/edit?tab=t.0

## What's in this repo

- **context/** — 15 research templates (00–14). Fill these for your product.
- **assets/** — Salesforce brand guidelines (colors, fonts, layouts)
- **examples/whatsapp/** — Complete worked example showing the methodology from research through to final slide specs.
- **CLAUDE_INSTRUCTION.md** — The single instruction to give Claude once your context files are filled.
- **QUICK_START.md** — 45 minutes to your first slide.
- **PATH_B_SETUP.md** — (Optional) Advanced setup for automated slide creation via Google Slides API

No scripts, no dependencies. Just templates and instructions.

## The only rule

**Fill your context files before asking Claude for anything.**

- Specific context → slides leadership trusts
- Empty context → generic slides anyone could write

A filled context file has named customers, specific numbers, dated sources, and flagged contradictions. An empty one has [PLACEHOLDER] and wishful thinking.

## Get started

→ **[QUICK_START.md](QUICK_START.md)** — 45 minutes to your first slide

## Why this works

Three reasons:

1. **Separation of research and generation:** You do the research. Claude does the writing. This prevents hallucination.

2. **Explicit source tracking:** Every claim in your context files cites a Slack thread, Drive doc, or customer conversation. Claude inherits this rigor.

3. **Quality test built in:** The instruction file includes a 4-point checklist. If your slide spec fails any check, you know exactly what to add to your context file.

## Real example: WhatsApp project

See `examples/whatsapp/` for the full case study:
- 13 Slack channels → research_sources.md
- 6 context files filled (product evolution, competitive analysis, strengths/gaps)
- 3 Claude-generated slide specs → Gemini → Google Slides

Time invested: ~18 hours (vs. 40+ hours traditional deck-building)

Key insight: Named examples beat category claims every time. "Major Brazilian bank stayed with competitor citing [specific gap]" is 10x more credible than "some enterprise customers prefer alternatives."

## License

Internal use only. Adapt for your product, share with your team.
