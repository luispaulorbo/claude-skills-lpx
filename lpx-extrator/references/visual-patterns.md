# Visual Patterns Reference

Rules for identifying and naming visual patterns from screenshots. Use this file during MODO VISUAL analysis.

---

## Hero Patterns

### FullBleedImageHero
**Signals:** Full-width photo or illustration fills the entire hero area, typically edge-to-edge with no visible padding. Text overlaid on top.
**Overlay:** Almost always has a dark or gradient overlay to ensure text readability.
**Text position:** Usually bottom-left, center, or left-center.
**Example:** Greencore hero — aerial photo, dark gradient overlay, white text bottom-left.
**Extract:** Overlay type + opacity estimate, text position, CTA position.

### VideoBackgroundHero
**Signals:** Moving background (if described), film grain texture, play button overlay, or explicit "video" label in the design.
**Clue in prints:** Motion blur in background, or a "pause" icon visible.
**Extract:** Same as FullBleedImageHero + note video aspect.

### GradientMeshHero
**Signals:** Soft, blurred gradient blobs in background. Often purple/blue/pink or brand-colored. No photography.
**Examples:** Linear, Vercel, Stripe landing pages.
**Extract:** Color blend description, whether mesh is animated (if noted).

### SplitHero
**Signals:** Hero clearly divided into two halves — text on one side, visual on the other. Usually 50/50 or 60/40.
**Extract:** Which side has text, image treatment on visual side, proportion.

### MinimalTextHero
**Signals:** Hero is mostly whitespace with large typography. No background image. Possibly a small accent element.
**Extract:** Typography treatment, accent element description.

---

## Navigation Patterns

### FloatingTransparentNav
**Signals:** Nav appears to float above the hero with a transparent/blur background. Doesn't touch edges.
**Pill tabs:** Links inside pill/rounded containers.
**Example:** Greencore — semi-transparent pill containers for each nav item.
**Extract:** Tab shape (pill vs plain), CTA button style, logo position.

### StickyScrollNav
**Signals:** Nav is at top, likely becomes solid/white on scroll (inferred from solid background color).
**Extract:** Background color when solid, height, shadow.

### TransparentOnScroll
**Signals:** Nav is transparent on hero, becomes solid further down. Common in full-bleed hero sites.

### InlineSolidNav
**Signals:** Nav has a solid background from the start, integrated into page flow (not floating).

---

## Card Patterns

### OverlayImageCard
**Signals:** Full-bleed image fills the card. Text is overlaid on the image, usually at the bottom, with a dark gradient for readability.
**Shape:** Usually Rounded (16px) or Soft (8px).
**Example:** Greencore solution cards — photo fills card, gradient bottom, white title + text.
**Extract:** Overlay gradient direction, text position, corner radius estimate, any icon badges.

### TopImageCard
**Signals:** Image occupies the top portion of the card (typically 40–60% height). Text below on white/light background.
**Extract:** Image ratio, corner radius of image vs card, text padding.

### MinimalTextCard
**Signals:** No image. Clean card with icon, title, description. Often white background with subtle border or shadow.
**Extract:** Icon style (line / filled / emoji), shadow level, border treatment.

### FeatureIconCard
**Signals:** Large icon or illustration at top/center, followed by title and short description. Often in 3 or 4 column grids.
**Extract:** Icon size, icon style, whether cards have borders/shadows or are borderless.

### AvatarTestimonialCard
**Signals:** Contains a person's photo (avatar), quote text, and name/role. Often star ratings.
**Extract:** Avatar shape (circle / square rounded), quote style (large quotation marks / plain), layout direction.

### HorizontalCard
**Signals:** Image on left, text on right (or reversed). Wide format, not square.
**Extract:** Image proportion (how wide), text content typical structure.

### GlassCard
**Signals:** Semi-transparent background with blur effect (glassmorphism). Visible backdrop-blur.
**Usually on:** Dark or image backgrounds.
**Extract:** Border opacity, blur estimate, background opacity.

### StatCard
**Signals:** Large number/metric prominently displayed with a small label. Simple, data-focused.
**Extract:** Number size, label style, whether there's an icon or trend indicator.

---

## Button Patterns

### PrimaryPillButton
**Signals:** Fully rounded (border-radius: 9999px), solid fill, brand primary color.
**Example:** Greencore "JOIN US" — bright green pill, white text.
**Extract:** Color (primary/accent/dark), presence of icon, size.

### PrimaryRoundedButton
**Signals:** Slightly rounded (8–16px radius), solid fill. More serious/corporate feel than pill.
**Extract:** Radius estimate, color, size.

### SecondaryOutlineButton
**Signals:** Transparent fill, visible border matching brand color or neutral.
**Extract:** Border color, text color, radius.

### GhostTextButton
**Signals:** No fill, no border. Just text, often with an arrow or underline on hover.
**Example:** "Discover our solutions →" style CTAs.
**Extract:** Text color, icon type (arrow / chevron / none).

### IconPillButton
**Signals:** Pill button with a small icon on the left (leaf, arrow, play, etc.) before the text.
**Example:** Greencore "Discover our solutions" with leaf icon.
**Extract:** Icon type and color, whether icon has its own circle container.

### SemitransparentNavButton
**Signals:** Inside a floating nav, semi-transparent background (frosted glass effect), usually light text.
**Extract:** Background opacity estimate, border presence.

---

## Section Layout Patterns

### SplitSection
**Signals:** Section divided into two clear columns — one with text/headline, one with visual content (cards, image, video).
**Example:** Greencore "Innovating the way you grow" — left: headline + body + CTA, right: 3 cards grid.
**Extract:** Text column width proportion, visual side content type, vertical alignment.

### CenteredGridSection
**Signals:** Centered heading above a symmetric grid of items (cards, features, testimonials).
**Extract:** Grid columns (2/3/4), card type used, heading alignment.

### FullBleedSection
**Signals:** Background extends edge-to-edge (often dark or image), content inside a centered container.
**Extract:** Background treatment, content max-width.

### AlternatingSection
**Signals:** Multiple rows, each alternating image-left/text-right and text-left/image-right.
**Extract:** Image style, spacing between alternating rows.

### StatsSection
**Signals:** Row of large numbers/metrics, often centered, separated from other content.
**Extract:** Number size, label size, separator treatment (vertical line / whitespace).

### LogoStripSection
**Signals:** Row of partner/client logos, usually grayscale or low-opacity on a light background.
**Extract:** Logo opacity, spacing, whether there's a heading above.

---

## Image Style Patterns

### Editorial Photography
**Signals:** High-quality, intentional composition. Strong light. Natural or controlled environment. Subjects posed but not stock-photo-obvious.
**Example:** Greencore — aerial drone photography, professional nature/agriculture shots.

### Lifestyle Photography
**Signals:** People in natural contexts, candid or semi-candid. Warm, approachable.

### Product Photography
**Signals:** Object-focused, clean background or minimal context. High detail.

### Documentary Photography
**Signals:** Raw, real-world. Less polished, more authentic. Often used in NGO/social impact sites.

### Illustration/Icon-based
**Signals:** No photos. Custom illustrations or consistent icon sets carry the visual weight.

---

## Background Sequence Analysis

When reviewing multiple screenshots of the same site, document the background rhythm:
1. Note the background of each section in order
2. Identify the repeating pattern (e.g., White → Tint → White → Dark → White)
3. A consistent rhythm signals intentional design — document it exactly

**Example for Greencore:**
```
Section 1 (Hero): FullBleedImage + dark overlay
Section 2 (Solutions): White (#fff), clean
[inferred] Section 3: likely light tint or dark for contrast
```

---

## Overlay Analysis

When text appears on top of an image:

**DarkGradientBottom:** Gradient from transparent at top to dark (~rgba(0,0,0,0.7)) at bottom. Most common for card text overlay.
**DarkGradientBottomLeft:** Same but angled — covers bottom-left area. Used in hero sections where text is positioned there.
**DarkOverlayFull:** Solid semi-transparent dark layer over entire image. Used when text needs to be readable anywhere on the image.
**ColorTint:** Brand color semi-transparent overlay. Less common, used for branded visual consistency.
**None:** No overlay — image and text coexist only with shadow or background color contrast.

---

## Eyebrow / Section Label Patterns

### PillBadge
**Signals:** Small pill/rounded container with a short label (2-4 words). Often includes a small icon.
**Example:** Greencore "Our solutions" — white pill with leaf icon + text.
**Extract:** Background color (white/brand/tint), icon type, text size.

### SmallCapsLabel  
**Signals:** Small all-caps text with wide letter-spacing above the heading. No container.
**Extract:** Color (brand/neutral), letter-spacing estimate.

### ColoredAccentLine
**Signals:** A short horizontal line or bar in brand color before the heading.

### NoEyebrow
**Signals:** Section heading stands alone with no label above.
