# Component Catalog — Naming Conventions

Standardized names and descriptions for every component type extracted by lpx-extrator. Use these names consistently in all `lpx-design-profile.md` outputs.

---

## Hero Components

| Name | Description | Key Attributes |
|---|---|---|
| `FullBleedImageHero` | Full-width photo/illustration as background | overlay type, text position, nav style |
| `VideoBackgroundHero` | Looping video as background | overlay, autoplay indication, fallback image |
| `GradientMeshHero` | Animated or static gradient blobs | colors, animation presence |
| `SplitHero` | Two-column layout, text+visual | proportion (50/50, 60/40), visual side treatment |
| `MinimalTextHero` | Typography-dominant, minimal visual | headline size, accent elements |
| `AnimatedHero` | Hero with prominent entrance animations | animation type, elements animated |
| `IllustrationHero` | Custom illustration as primary visual | illustration style, position |

---

## Navigation Components

| Name | Description | Key Attributes |
|---|---|---|
| `FloatingTransparentNav` | Floats above content, transparent/blur bg | tab shape, CTA style, logo placement |
| `StickyScrollNav` | Sticks on scroll, solid background | bg color, height, shadow |
| `TransparentOnScroll` | Transparent on hero → solid on scroll | transition behavior |
| `InlineSolidNav` | Part of page flow, solid from start | bg color, border bottom |
| `SidebarNav` | Vertical sidebar navigation | width, collapse behavior |
| `MinimalLogoNav` | Just logo + one or two links | minimal, often for landing pages |

---

## Card Components

| Name | Description | Visual Clues |
|---|---|---|
| `OverlayImageCard` | Full-bleed image, text overlaid with gradient | dark gradient at bottom/side |
| `TopImageCard` | Image on top, text content below | clear visual/content division |
| `MinimalTextCard` | No image, icon + title + text | clean, often with subtle border |
| `FeatureIconCard` | Large centered icon + description | prominent icon treatment |
| `AvatarTestimonialCard` | Quote + person photo + name/role | avatar shape, quote marks |
| `HorizontalCard` | Image left/right, text opposite | landscape orientation |
| `GlassCard` | Semi-transparent, blur backdrop | glassmorphism signals |
| `StatCard` | Large metric/number + small label | data-focused, minimal |
| `PricingCard` | Plan name + price + features list + CTA | tiered, often with "popular" badge |
| `CaseStudyCard` | Project result + client logo + image | portfolio/agency context |
| `TeamCard` | Person photo + name + title | portrait image, social links |
| `BlogPostCard` | Thumbnail + date + title + excerpt | content-focused, list context |
| `CategoryCard` | Icon or image + category name | navigation-forward |

---

## Button Components

| Name | Shape | Style | Notes |
|---|---|---|---|
| `PrimaryPillButton` | Pill (9999px) | Filled | Main CTA, brand color |
| `PrimaryRoundedButton` | Rounded (8-16px) | Filled | More formal than pill |
| `PrimarySharpButton` | Sharp (0-4px) | Filled | Corporate/enterprise |
| `SecondaryOutlineButton` | Any | Outlined | Secondary action |
| `GhostTextButton` | None | Ghost | Tertiary, link-like |
| `IconPillButton` | Pill | Filled | Has icon before text |
| `IconOutlineButton` | Any | Outlined | Icon + text, secondary |
| `IconOnlyButton` | Circle or Square | Any | No text, icon only |
| `FloatingCTAButton` | Pill | Filled | Fixed position, always visible |
| `SemitransparentButton` | Any | Glass/Frosted | For use on images/dark bg |
| `NavCTAButton` | Usually Pill | Filled, accent | In navigation, stands out |

---

## Section Components

| Name | Layout | Background | When Used |
|---|---|---|---|
| `SplitSection` | 2 col (text + visual) | White or tint | Features, about |
| `CenteredGridSection` | Centered heading + grid | White | Features, team, pricing |
| `FullBleedSection` | Edge-to-edge bg, centered content | Dark, image, or brand color | CTA, testimonials |
| `AlternatingSection` | Rows alternating left/right | White | Services, case studies |
| `StatsSection` | Row of metrics | White or dark | Social proof |
| `LogoStripSection` | Row of partner logos | White or light | Trust section |
| `TimelineSection` | Vertical or horizontal timeline | White | Process, history |
| `FAQSection` | Accordion list | White or light | Support, objections |
| `TestimonialsSection` | Carousel or grid of quotes | Light, dark, or brand | Social proof |
| `CTASection` | Centered headline + button | Dark, brand color, or gradient | Conversion |
| `HeroSection` | See Hero components | Image, video, gradient | Top of page |
| `FooterSection` | Multi-column links + info | Dark | Bottom of every page |

---

## Image Treatment Tags

Use these tags in the Component Style Registry when documenting image treatments:

| Tag | Meaning |
|---|---|
| `full-bleed` | Image fills its container completely, no padding/radius |
| `rounded-sm` | 8px border radius on image |
| `rounded-md` | 16px border radius on image |
| `rounded-lg` | 24px+ border radius on image |
| `circle-crop` | Circular crop (for avatars) |
| `portrait-crop` | Taller than wide, face-focused |
| `overlay-dark-bottom` | Dark gradient over bottom half |
| `overlay-dark-full` | Semi-transparent dark over whole image |
| `overlay-brand-tint` | Brand color at low opacity over image |
| `muted-treatment` | Desaturated or low-contrast processing |
| `warm-treatment` | Warm color grade applied |
| `sharp-crop` | No softening, high contrast, editorial |

---

## Typography Treatment Tags

| Tag | Meaning |
|---|---|
| `display-serif` | Large serif font for headlines |
| `bold-sans` | Heavy weight sans-serif headline |
| `light-body` | Very light weight (300) body text |
| `high-contrast-pair` | Dramatic size/weight difference H vs body |
| `gradient-text` | CSS gradient applied to text |
| `italic-accent` | Italic serif used for emphasis/decoration |
| `oversized-decorative` | Heading used as background visual element |
| `underline-accent` | Decorative underline on key words |
| `mono-accent` | Monospace font for code/technical accent |
| `caps-eyebrow` | Small caps + wide tracking for section labels |

---

## Animation Vocabulary

Use these terms when documenting detected or inferred animations:

| Term | Description |
|---|---|
| `fade-up-entry` | Element fades in while moving up from below |
| `fade-in-entry` | Element fades in with no movement |
| `clip-reveal` | Content revealed by expanding clip-path |
| `scale-in` | Element scales from smaller to normal size |
| `stagger-children` | Multiple items enter in sequence |
| `word-by-word` | Headline words enter one by one |
| `count-up` | Numbers animate from 0 to final value |
| `hover-lift` | Card/button lifts on hover (translateY + shadow) |
| `hover-scale` | Element scales slightly on hover |
| `parallax-scroll` | Element moves at different speed than scroll |
| `sticky-nav-transition` | Nav changes style on scroll |
| `image-zoom-hover` | Image zooms in subtly on hover |
| `underline-slide` | Underline slides in on link hover |
| `background-animate` | Background gradient/mesh animates continuously |

---

## Confidence Levels

Always tag extracted information with confidence level:

| Tag | Meaning |
|---|---|
| `[exact]` | Value confirmed from code |
| `[visual]` | Estimated from screenshot — high confidence |
| `[inferred]` | Deduced from design patterns — medium confidence |
| `[approximated]` | Rough estimate — flag for client confirmation |
