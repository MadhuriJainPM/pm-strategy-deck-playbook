# WhatsApp Deep Dive — Brand Guide

Extracted from: `assets/template.pptx`

---

## Color Palette

### Primary Colors
- **Salesforce Dark Blue**: `#032D60` — Primary brand color (headers, accent fills)
- **Salesforce Blue**: `#0B5CAB` — Secondary brand color
- **Black**: `#000000` — Primary text
- **White**: `#FFFFFF` — Background, light text

### Accent Colors
- **Orange**: `#E69138` — Highlight fills
- **Dark Orange**: `#B45F06` — Highlight text
- **Gray**: `#59575C` — Secondary text

---

## Typography

### Titles
- **Font**: Avant Garde Demi SFDC
- **Sizes**: 24pt (subtitle), 26pt (main title), 48pt (cover)
- **Default fallback**: System default when font not specified

### Body Text
- **Font**: Salesforce Sans
- **Sizes**: 
  - Regular: 20pt (body), 24pt (emphasis)
  - Small: 12pt (captions, footnotes)
- **Bold**: Use for emphasis in body text

### Special Text
- **Avant Garde Demi SFDC**: 30pt, 36pt for large display text

**Note**: Many shapes use "Default" font, which inherits from the theme. Ensure Salesforce Sans and Avant Garde Demi SFDC are available.

---

## Slide Layouts

The template provides 51 layouts. Most useful:
- **Layout 0: TITLE** — Cover slide
- **Layout 50: TITLE_AND_BODY_2_2** — Standard content slide

**Note**: Most layouts have generic names (TITLE_1, TITLE_1_1, etc.). Inspect the template visually to find the right layout for your content structure.

---

## Logo Placement

No logo shapes were auto-detected in the template. Check the template manually for:
- Salesforce logo placement guidelines
- WhatsApp logo usage rules
- Safe zones and minimum sizes

---

## Usage Notes for python-pptx

### Applying Colors
```python
from pptx.util import Pt
from pptx.dml.color import RGBColor

# Salesforce Dark Blue
shape.fill.solid()
shape.fill.fore_color.rgb = RGBColor(0x03, 0x2D, 0x60)

# Text color
run.font.color.rgb = RGBColor(0x00, 0x00, 0x00)
```

### Applying Fonts
```python
# Title
run.font.name = "Avant Garde Demi SFDC"
run.font.size = Pt(26)

# Body
run.font.name = "Salesforce Sans"
run.font.size = Pt(20)
```

### Selecting Layout
```python
# Cover slide
slide = prs.slides.add_slide(prs.slide_layouts[0])

# Content slide (verify this is the right layout)
slide = prs.slides.add_slide(prs.slide_layouts[50])
```

---

_This guide was auto-generated from the template. For definitive brand rules, consult the Salesforce Brand Guidelines._
