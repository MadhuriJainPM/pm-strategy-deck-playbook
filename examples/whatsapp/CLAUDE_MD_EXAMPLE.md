# WhatsApp Deep Dive — Project Instructions

---
**EXAMPLE:** This is the CLAUDE.md from the WhatsApp project.  
Adapt it for your product — change the deck structure, audience, and context file names.
---

## What this project is
A product strategy deck for internal Salesforce audiences covering WhatsApp's 
evolution, current state, competitive position, and vision.

## Audience
Senior product leadership at Salesforce. Assume familiarity with SFMC 
terminology. Do not over-explain basics.

## Deck structure (4 sections)
1. Product Evolution — BSP era (2021) to present, key design decisions
2. Current Landscape & Strategy — MCE→Direct, MCE→UCP, MoC→UCP migration journeys
3. Competitive Landscape — vs Blip, Infobip, Gupshup, Twilio; AI/agentic angle
4. Vision & Gaps — what it takes to move customers to MoC, what's blocking it

## Context files — read these before writing any slide content
- context/product_evolution.md
- context/current_landscape.md
- context/competitive_landscape.md
- context/vision_and_gaps.md
- context/glossary.md

## Tone and style rules
- Executive-facing: insight-led, not feature-led
- Each slide should have ONE clear point. No walls of text.
- Use "So what?" thinking — every data point needs a so-what
- Avoid Salesforce internal jargon without explanation
- Slide titles should be declarative statements, not topic labels
  GOOD: "Direct integration removes BSP markup — but migration friction remains"
  BAD: "Migration Challenges"

## Research workflow
1. Before starting any new topic, read research_sources.md Section 1
2. Search the listed Slack channels and Drive locations for that topic
3. Fetch the relevant public URLs listed under that topic
4. Log everything found in research_sources.md Section 2
5. If two sources contradict each other, log in Section 3 — do not silently resolve
6. Write synthesized findings into the appropriate context/ file
7. Never use sources listed in Section 4

## Do not
- Do not hallucinate product capabilities — if unsure, flag with [VERIFY]
- Do not create slides beyond the 4 sections without asking
- Do not use generic category claims when specific customer examples exist
