---
EXAMPLE: This is a Claude-generated slide spec from the WhatsApp project.

This is what Step 2 produces — Claude read the context files and generated this.
You paste this into Gemini in Google Slides.

Compare with context/06_competitive_landscape_template.md to see what input produced this output.
---

Open my Google Slides deck and add a new slide:
https://docs.google.com/presentation/d/1dut_PH3E08H89BzU6oD0axzWSWGhw_HU-H01ouInzmA

Create a competitive landscape slide with the following 
exact content and structure:

## SLIDE TITLE
"We Win on Architecture — Competitors Win on Speed & Trust"

## COMPARISON TABLE
4 columns + 1 row label column:

Column headers:
| Category | Salesforce MoC (Global, LATAM+India) | Blip (LATAM) | Infobip (Global) | Gupshup (India) |

---
SECTION HEADER ROW: "PLATFORM ARCHITECTURE"
(dark navy background #032D60, white bold text, 
spans all columns)
---

ROW 1: Cross-Cloud Unified
Sub-label: Marketing + Service on single WhatsApp #
  Salesforce: ✅ Only platform
              Single # with UCP routing
  Blip:       ❌ Marketing only
  Infobip:    ❌ Point solution
  Gupshup:    ❌ Marketing focus

ROW 2: Omnichannel
Sub-label: WhatsApp + SMS + Email orchestration
  Salesforce: ✅ Native unified
              4 channels in Journey Builder
  Blip:       🟡 WhatsApp-first
  Infobip:    ✅ 20+ channels (CPaaS)
  Gupshup:    🟡 Multi-channel

ROW 3: Pricing Model
Sub-label: Usage-based vs subscription
  Salesforce: 🔜 PayGo Oct '26
              Gap: requires Data Cloud today
  Blip:       ✅ Usage-based today
  Infobip:    ✅ CPaaS pricing
  Gupshup:    ✅ Usage-based

---
SECTION HEADER ROW: "META FEATURES"
---

ROW 4: Payments
Sub-label: PIX, Boleto, UPI — in-WhatsApp purchases
  Salesforce: ✅ Brazil + India
              CRM integrated
  Blip:       ❓ Needs verification
  Infobip:    ❓ Needs verification
  Gupshup:    ✅ India (UPI)

ROW 5: Flows
Sub-label: In-chat forms, surveys, bookings
  Salesforce: ✅ Supported, CRM direct
              ⚠️ 15-20 min manual setup
  Blip:       ✅ 10-sec AI generation
              Builder Assistant (no CRM data)
  Infobip:    ❓ Needs verification
  Gupshup:    ❓ Needs verification

---
SECTION HEADER ROW: "INTELLIGENCE & PERSONALIZATION"
---

ROW 6: Real-Time CRM Data
Sub-label: Balance, orders, loyalty in messages
  Salesforce: ✅ Native to CRM
              e.g. "Your balance is $12,450"
  Blip:       ❌ Static text, CSV only
  Infobip:    ❌ External platform
  Gupshup:    ❌ External platform

ROW 7: Advanced Personalization
Sub-label: Dynamic content, automation triggers
  Salesforce: ✅ Einstein Recommendations
              Cart abandonment triggers
  Blip:       🟡 Basic segments only
  Infobip:    ❓ Needs verification
  Gupshup:    ❓ Needs verification

---
SECTION HEADER ROW: "AI & SCALE"
---

ROW 8: Agentic AI
Sub-label: Autonomous resolution capability
  Salesforce: ✅ Agentforce — CRM-grounded
              Trust Layer
              ⚠️ Gap: no file attachments
  Blip:       🟡 AI Agent (ChatGPT-powered)
              Builder Assistant
              ❌ No CRM grounding
  Infobip:    🟡 Bot builder only
  Gupshup:    🟡 Conversational AI

ROW 9: Throughput
Sub-label: Messages per hour capacity
  Salesforce: 🟡 Outbound: 15M/hr ✅
              Inbound: 15-20k/hr ⚠️
              Target: 100k-200k/hr Q3 '26
  Blip:       ✅ Proven enterprise scale
              Powers Bradesco + Natura
  Infobip:    ✅ Enterprise global scale
  Gupshup:    ✅ India high-volume scale

## POSITIONING STATEMENT BOX
Place directly below the table, 
full width, light blue background #E8F4FD,
dark navy text, centered:

"Salesforce MoC is the only platform that unifies 
Marketing and Service on a single WhatsApp number 
with native CRM data and autonomous AI resolution. 
Competitors win on execution speed, pricing 
simplicity, and regional trust — today."

## FOOTNOTE
Bottom of slide, small grey text, left-aligned:
"❓ = needs field validation before external use  |  
Full Meta feature comparison → [link]  |  
Data as of April 24, 2026"

## DESIGN RULES
- Slide dimensions: 16:9 widescreen
- Salesforce logo: top right corner
- Table column widths: 
  Category column = 22% width
  Each competitor column = 19.5% width
- Section header rows: 
  Background #032D60, white bold text, 
  12pt font, spans all 5 columns
- Data rows: 
  Alternating white and #F8F8F8
  Main cell text: 10pt bold
  Sub-label in category column: 8pt grey italic
  Cell detail text: 9pt regular
- Score colors:
  ✅ text: #2E844A (green)
  🟡 text: #E07C00 (orange)  
  ❌ text: #EA001E (red)
  🔜 text: #0070D2 (blue)
  ❓ text: #706E6B (grey italic)
- ⚠️ gap notes: 8pt #E07C00 orange, 
  shown on separate line below main cell content
- NO bottom insight columns
- NO additional text blocks
- Keep it clean — one table, 
  one positioning statement, one footnote