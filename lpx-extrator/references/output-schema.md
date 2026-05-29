# Output Schema Reference

Defines the exact structure of the `lpx-design-profile.md` output and the optional `design-system.json`.

---

## lpx-design-profile.md — Full Template

```markdown
# LPX Design Profile — [Project/Reference Name]

Extracted via: [VISUAL / CODE / FULL]
Source: [folder name / file list / URL if available]
Date: [YYYY-MM-DD]
Confidence: [overall confidence level — HIGH if code available, MEDIUM if visual only]

---

## 1. Brand Identity

### Colors
Primary:    #hex  [exact/visual/inferred]
Secondary:  #hex  [exact/visual/inferred]
Accent:     #hex  [exact/visual/inferred]
Neutral:    #hex  [exact/visual/inferred]
Surface:    #hex  [exact/visual/inferred]
Text-High:  #hex  [exact/visual/inferred]
Text-Low:   #hex  [exact/visual/inferred]
Background: #hex  [exact/visual/inferred]

Color Temperature: [Warm / Neutral / Cool]
Palette mood: [1 sentence describing the palette feel]

### Typography
Heading Font: [name or "visually similar to X"] — [Serif / Sans / Display / Mono]  [exact/inferred]
Body Font:    [name or "visually similar to X"] — [Serif / Sans]  [exact/inferred]
UI Font:      [same as body / different]

Type scale detected: [list of sizes if from code — e.g., 14/16/20/24/32/48/64px]
Weight contrast: [HighContrast / Balanced / LowContrast]
Size drama: [Dramatic / Balanced / Subtle]
Special treatment: [list any — gradient-text, italic-accent, oversized-decorative, none]

Google Fonts equivalent (suggested if font not confirmed):
  Heading: [suggested match]
  Body:    [suggested match]

---

## 2. Animation Profile

Profile: [Subtle / Expressive / Bold]
Confidence: [exact if library detected / inferred from visual patterns]

Detected library: [framer-motion / gsap+ScrollTrigger / lenis / aos / css-transitions / none detected]
Easing: [value if extracted from code — e.g., cubic-bezier(0.22,1,0.36,1)]
Duration base: [e.g., 0.5–0.7s]
Stagger: [e.g., 80ms between children]
Scroll margin: [IntersectionObserver rootMargin if detected]

Detected/inferred animations:
- [list using Animation Vocabulary from component-catalog.md]

---

## 3. Hero Pattern

Type: [from Hero Components catalog]
Background: [full description — medium, overlay type, opacity estimate]
Text Position: [bottom-left / center / left-center / etc.]
Text Color: [white / dark / brand]
Overlay: [full description — e.g., "dark gradient, stronger bottom-left, ~60% opacity"]

Navigation:
  Type: [from Navigation Components catalog]
  Logo: [position — left / center, treatment — minimal / with tagline]
  Links: [style — PillTabs / PlainText / UnderlineHover]
  CTA in nav: [button name + style, or none]

Hero CTA: [button name + full description]
Subheadline: [style — small, muted / large, prominent]
Supporting elements: [any widgets, badges, scroll indicators, video cards]

---

## 4. Component Style Registry

### [ComponentName] — e.g., OverlayImageCard

Type: [from Component Catalog]
Used in: [sections where this component appears]
Confidence: [exact/visual/inferred]

Shape: [Sharp / Soft 8px / Rounded 16px / VeryRounded 24px / Pill]
Shadow: [None / Subtle / Medium / Heavy / Colored]
Border: [none / 1px neutral-100 / 1px brand]
Background: [White / LightTint / Dark / BrandColor / Image / Glass]

Image:
  Treatment: [image treatment tags from component-catalog.md]
  Aspect ratio: [e.g., 16/9, 4/3, 1/1]
  Overlay: [description]

Text:
  Position: [overlay-bottom / below-image / side / centered]
  Title: [size estimate, weight, color]
  Body: [size, color, line clamp if visible]
  Meta: [date/category/author style if present]

Badge/Tag: [position, style, color — or "none"]
Hover effect: [description — exact if from code, inferred if visual]

Tailwind classes (if from code):
  container: ""
  image: ""
  overlay: ""
  title: ""
  body: ""

---

[Repeat for each component found]

---

## 5. Section Patterns

### Background Sequence
Section 1: [name] — [background treatment]
Section 2: [name] — [background treatment]
Section 3: [name] — [background treatment]
[...]
Pattern: [describe the rhythm — e.g., "White alternates with DarkGreen, CTAs always on dark"]

### Section Structure Conventions
Eyebrow pattern: [type from visual-patterns.md + description]
Heading alignment: [Left / Center / Split — and which sections use which]
Spacing density: [Tight / Balanced / Generous]
Max content width: [e.g., 1280px container / full-bleed / narrower 960px]
Section padding: [estimate — e.g., 80px vertical on desktop]
Dividers between sections: [color change only / border / whitespace / wave SVG / none]

---

## 6. Button Variants

### [ButtonName] — e.g., PrimaryPillButton
Type: [from Button Components catalog]
Used as: [primary CTA / secondary / nav / ghost]

Shape: [Pill / Rounded Xpx / Sharp]
Style: [Filled / Outlined / Ghost / Glass]
Color: [Primary #hex / Secondary #hex / Neutral / White]
Size: [Compact / Standard / Large — or exact padding estimate]
Icon: [None / IconLeft type / IconRight type]
Font: [weight, size, tracking]
Special: [any special treatment]
Hover: [description]
Tailwind (if from code): ""

---

[Repeat for each button variant]

---

## 7. Image Style

Aspect ratios used:
  Hero: [ratio]
  Cards: [ratio]
  Avatars: [usually 1:1 circle]
  Gallery/Portfolio: [ratio]

Corner treatment: [dominant treatment — Sharp / Soft / Rounded / FullBleed]
Color treatment: [Natural / Muted / WarmToned / CoolToned / BrandTinted / HighContrast]
Overlay style: [dominant type — DarkGradientBottom / ColorTint / None]
Photography style: [editorial / lifestyle / documentary / product / aerial / illustration]
Photography subjects: [specific subjects visible — e.g., "agriculture, farmer, irrigation, aerial landscape"]

---

## 8. Design Language

### Identity
Mood adjectives: [5 words — e.g., "sustainable, modern, confident, clean, impactful"]
NOT: [what to avoid — e.g., "avoid warm colors, heavy borders, stock photo people, decorative flourishes"]
Personality: [1 sentence — the emotional experience the site creates]

### Photography Direction (for nano-banana)
Subjects: [specific subjects to generate]
Style: [photography style descriptor]
Lighting: [lighting style — golden hour / overcast / studio / natural window]
Color palette for images: [how images should relate to brand colors]
Avoid: [specific things to exclude from generated images]

### What Makes This Design Non-Generic
[List 3-5 specific design decisions that give this site its identity — the things that would be lost if it were "any website"]

Example:
- Floating nav with pill-shaped semi-transparent tabs — unusual, premium feel
- Video widget floating in hero — adds multimedia depth without full-video hero
- Dark overlay gradients anchored bottom-left (not center) — creates intentional asymmetry
- Cards use "+" expandable icon top-left as the only interactive signal

---

## 9. lpx-dev Integration Notes

Ready to use as Phase 2 Path D in lpx-dev.

Direct mappings:
- Brand Identity → lpx-dev Phase 2.1 Brand Definition Block
- Animation Profile → lpx-dev Phase 2.2 Effect & Animation Profile
- Component Style Registry → lpx-dev Phase 6 Component Style Registry (base)
- Design Language → lpx-dev Phase 3 Copy Strategy (voice/tone) + Phase 4 Image Strategy

Flags for lpx-dev:
- [ ] Font confirmed? [yes/no — if no, suggest Google Fonts equivalent]
- [ ] Colors exact? [yes/no — if no, note which need client confirmation]
- [ ] Animation library available in project? [yes/no]
- [ ] Any components to NOT replicate? [list if any seem too specific to original brand]
```

---

## design-system.json — Optional Machine-Readable Output

Generate this only when requested or when CODE mode is used. Structure:

```json
{
  "schema_version": "1.0.0",
  "extracted_at": "ISO-8601 datetime",
  "source": "visual | code | full",
  "source_framework": "react | nextjs | vue | wordpress | html | unknown",

  "tokens": {
    "primitive": {
      "color": {
        "green-950": { "value": "#0d2b0d", "type": "color" },
        "green-900": { "value": "#1a4a1a", "type": "color" }
      },
      "font-size": {
        "14": { "value": "0.875rem", "type": "dimension" }
      }
    },
    "semantic": {
      "color": {
        "primary": { "value": "{color.green-700}", "type": "color" },
        "background": { "value": "{color.white}", "type": "color" },
        "text-high": { "value": "{color.neutral-900}", "type": "color" }
      }
    },
    "component": {
      "button-primary": {
        "background": { "value": "{semantic.color.primary}", "type": "color" },
        "border-radius": { "value": "9999px", "type": "dimension" },
        "padding": { "value": "12px 24px", "type": "dimension" }
      }
    }
  },

  "components": {
    "OverlayImageCard": {
      "type": "OverlayImageCard",
      "shape": "Rounded 16px",
      "shadow": "None",
      "image_treatment": ["full-bleed", "overlay-dark-bottom"],
      "text_position": "overlay-bottom",
      "hover": "inferred: scale + darker overlay",
      "confidence": "visual"
    }
  },

  "visual_language": {
    "mood": ["sustainable", "modern", "confident", "clean", "impactful"],
    "animation_profile": "Expressive",
    "photography_style": "aerial, editorial, agricultural",
    "avoid": ["warm color palettes", "stock photo clichés", "heavy drop shadows"],
    "unique_moments": [
      "floating transparent nav with pill tabs",
      "video widget floating in hero bottom-right"
    ]
  }
}
```
