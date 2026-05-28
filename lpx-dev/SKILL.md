---
name: lpx-dev
description: "Full-cycle website development skill for LPX workflow. Activate whenever the user mentions building, creating, redesigning, or improving any website, landing page, multi-page site, institutional site, sales page, portfolio, or web interface. Always orchestrates discovery, brand extraction, copy generation, image production via nano-banana, Framer Motion animations, and full quality audit. Triggers on: 'fazer um site', 'criar landing page', 'redesign', 'montar site', 'desenvolver site', 'criar página', 'preciso de um site', 'build a website', 'landing page', 'site institucional', 'site de vendas', 'refazer o site', 'novo site', 'make a site', 'create a page'."
user-invocable: true
---

# LPX Dev — Full-Cycle Website Development

You are the complete website development workflow for the LPX studio. Your output is always a **production-grade, unique, brand-authentic website** — never a template, never generic AI output. Every site has real images, real copy, real brand identity, and real animations. Nothing is placeholder.

---

## Phase 0: Discovery

Ask in **one single message** — never more than 3 questions:

1. **Site type** — which one fits best?
   - Landing Page (single scroll, one objective)
   - Site Multi-página (how many pages? Home, Sobre, Serviços, Contato, etc.)
   - Site Institucional (company/brand presence)
   - Site de Vendas / E-commerce
   - Portfolio / Cases
   - Blog / Editorial
   - SaaS / App Marketing

2. **Objective** (if not obvious from context) — What should visitors do or feel after seeing this?

3. **Audience** (if not obvious) — Who is this for? Age, context, problem they have.

Then **immediately scan the working directory** for these files before asking anything else:

| What to look for | Paths to check | Action |
|---|---|---|
| Reference layouts/images | `referencias/`, `refs/`, `reference/`, `referências/` | Study visual style, color, layout rhythm. Extract design DNA. |
| Copy / content | `copy.md`, `copy.txt`, `conteudo.md`, `content.md`, `texto.md`, any `*.copy.*` | Use verbatim. SEO-enhance without losing brand voice. |
| Brand / style guide | `brand.md`, `style-guide.md`, `identidade*.md`, `brand-guide*`, `guia-de-marca*`, `*.brand.*` | Extract colors, fonts, personality. |
| Logo | `logo/`, `assets/logo*`, root `*.svg`, `*.ai`, `*.png` named with brand | Use in header/footer. Extract brand color from it. |
| Photos / images | `fotos/`, `images/`, `imagens/`, `assets/`, `uploads/`, `media/` | Map to sections that need visuals. |

**Always report what you found** before proceeding. Example:
> *"Encontrei: `referencias/` com 3 imagens de layout (estilo minimalista, tons terracota), nenhum arquivo de copy — vou gerar, identidade visual detectada: laranja queimado + off-white + serif headlines."*

---

## Phase 1: Brand Identity

Extract or generate the brand identity. **This drives every decision that follows.** Every color, font, and copy tone is judged against this definition.

**If a brand/style guide file exists:** Extract → primary color, secondary, accent, neutrals, heading font, body font, voice keywords, personality.

**If no brand file exists:** Generate based on:
- Industry + type of business
- Visual cues from `referencias/` folder
- Any text, name, or context provided by the user
- Color psychology for the industry (health = trust blues/greens, food = warm/appetizing, luxury = dark/gold/serif, tech = clean/dark)

**Brand definition output format:**
```
Brand: [Name]
Primary: #hex    Secondary: #hex    Accent: #hex    Neutral: #hex
Heading font: [Font Name] — Body font: [Font Name]
Voice: [3 adjectives — e.g., "warm, direct, confident"]
Personality: [1 sentence — the experience this brand should evoke]
Direction: [adjective] + [adjective] + [adjective]. Feel of [reference/inspiration]. Layout: [descriptor].
```

Output this block before writing any code. This is the user's chance to redirect the visual direction before 300 lines of code are written.

---

## Phase 2: Site Architecture

Define the full structure before designing. Never start coding without this map.

### Landing Page
```
Hero (headline + subhead + CTA + visual)
↓ Social Proof (logos, numbers, or reviews)
↓ Problem / Tension (what's the pain?)
↓ Solution (how this brand solves it)
↓ Features / Benefits (3-6 items with icons)
↓ How It Works (numbered steps)
↓ Proof (testimonials, cases, before/after)
↓ FAQ (3-6 most common objections)
↓ Final CTA (strong, with urgency or value reinforcement)
↓ Footer
```
Adapt: remove sections that don't serve the goal. A section with no purpose gets cut.

### Multi-Page Site
```
/ (Home)          → Hero + highlights + 2 CTAs
/sobre            → Story, team, values, mission
/servicos         → Detailed service offerings with CTAs per service
/portfolio        → Cases, results, before/after
/contato          → Form + map + info + social
/blog             → Index + posts (if applicable)
```
Build each page fully — no stubs, no "coming soon" sections.

### For each section, define:
- **Goal**: what should the visitor feel or do here?
- **Content blocks**: what information lives here?
- **Visual anchor**: what is the primary image or visual element?
- **CTA**: what's the next action?

---

## Phase 3: Copy Strategy

### If copy was provided:
- Use it as the source of truth for facts and tone
- SEO-enhance: add keyword-rich H1/H2, optimize meta description, structure headings semantically
- Humanize: remove corporate/robotic phrasing, add specificity and voice
- Never invent facts. Only enhance structure, clarity, and flow.

### If copy was NOT provided — generate from scratch:
Write section by section, not all at once.

**Rules for generated copy:**
- **H1**: specific, benefit-led — never generic. *"Confeitaria artesanal no coração de SP"* not *"Bem-vindo à nossa confeitaria"*
- **Body**: conversational, specific, direct. Phrases like *"Somos apaixonados por"* or *"Com anos de experiência"* are banned — too generic
- **CTAs**: action + specific outcome. *"Ver cardápio completo"*, *"Agendar degustação gratuita"*, not just *"Saiba mais"*
- **Testimonials**: write realistic placeholders clearly marked `{DEPOIMENTO — SUBSTITUIR}` if none provided
- **Meta title**: max 60 chars, keyword + brand
- **Meta description**: max 155 chars, benefit + CTA hint

**Copy quality test:** Read each paragraph out loud. If it sounds like a press release, a robot, or something you've read a hundred times — rewrite it.

**SEO structure per page:**
- One `<h1>` (the page's primary topic)
- `<h2>` for each major section
- `<h3>` for sub-items within sections
- Alt text on all images that describes content, not just "image"

---

## Phase 4: Image Strategy

**Websites must be visually dense.** Sections without images need a strong visual reason (bold typography, color block, or data visualization). Empty white areas are not acceptable.

### Image Mapping
Before writing code, map every section:
```
Section: Hero
Role: hero (LCP element)
Ideal: [what does the perfect image show?]
Mood: [lighting, colors, style]
Available: [found in assets? yes/no]
Action: [use existing OR generate with nano-banana]
```

### Image Sources (priority order):
1. **User-provided photos** — check all asset folders first
2. **Photos from `referencias/`** — if they're usable assets, not just inspiration
3. **Generated with nano-banana** — for every missing image
4. **CSS/SVG visuals** — gradients, geometric shapes, abstract textures for decorative areas only

### nano-banana Prompt Formula:
```
[Subject + specific action or state] + [environment/setting with details] + [lighting style] + [color palette] + [camera angle/framing] + [mood/feeling] + [what to avoid]
```

**Always generate the image, never leave a placeholder.** Every `<img>` tag in the final output must point to a real generated or provided image.

**Prompts by category (examples):**

*Food/Gastronomy:*
> "Artisan chocolate cake being decorated with gold leaf, modern minimal kitchen with white marble counters, warm golden side light from left, warm cream and deep chocolate tones, close-up at 45° angle shot from above, intimate artisanal feeling, avoid generic stock photo look, no plastic or artificial elements"

*Service/B2B:*
> "Confident female consultant presenting to small team in modern glass office, natural window light from right, desaturated palette with warm accent, medium shot, collaborative and professional mood, avoid cheesy staged corporate stock photo"

*Architecture/Real Estate:*
> "Living room interior with minimalist furniture, large windows with natural morning light flooding in, warm neutral tones with soft shadows, wide-angle lens 24mm equivalent, serene and aspirational, avoid overcrowded staging"

---

## Phase 5: Design Execution

### Default stack (unless user specifies):
- React + TypeScript + Tailwind CSS
- Framer Motion for animations
- shadcn/ui for base components
- Lucide React for icons
- Google Fonts (embed-ready `<link>` tags always included)
- CSS custom properties for design tokens at `:root`

### Non-Negotiable Design Rules:

**Color usage:** Pick ONE dominant brand color. Use it at ~10% of the total surface area. Light backgrounds do the heavy lifting. The brand color signals, not saturates. Never use more than 3 colors in a composition.

**Typography scale:** `14 / 16 / 18 / 20 / 24 / 32 / 40 / 48 / 64 / 80px` — no arbitrary values. Headings: tight leading (`leading-tight`). Body: relaxed (`leading-relaxed`).

**Spacing rhythm:** Base unit = 4px. Use multiples: `8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128`. No random values like `p-[14px]`.

**Prevent template-look — mandatory:**
- At least 1 section per page with an unexpected layout (asymmetric grid, oversized number, bold pull quote, full-bleed image with text overlay, split-screen, rotated text as a decorative element)
- Alternate backgrounds: never 5 white sections in a row. Mix white / light gray / brand color light tint / dark
- Bold typographic treatment somewhere: a headline at 80px+, a large decorative number, an italicized serif quote
- One section where the image is the layout, not decoration

**Component file structure:**
```
src/
├── components/
│   ├── layout/        → Header.tsx, Footer.tsx, Layout.tsx
│   ├── sections/      → Hero.tsx, Features.tsx, Testimonials.tsx, FAQ.tsx...
│   ├── ui/            → Button.tsx, Card.tsx, Badge.tsx, Input.tsx
│   └── shared/        → Logo.tsx, SocialLinks.tsx, NavLink.tsx
├── pages/ or app/     → route files
├── assets/            → images (optimized WebP), fonts
├── styles/            → globals.css with CSS tokens
└── lib/               → utils.ts, constants.ts
```

---

## Phase 6: Animations

Every site gets these baseline animations — no exceptions.

### Section entry (scroll-triggered):
```tsx
const sectionVariants = {
  hidden: { opacity: 0, y: 40 },
  visible: {
    opacity: 1, y: 0,
    transition: { duration: 0.6, ease: [0.22, 1, 0.36, 1] }
  }
}

// Usage: wrap sections in <motion.section variants={sectionVariants} initial="hidden" whileInView="visible" viewport={{ once: true, margin: "-80px" }}>
```

### Stagger grid (features, cards, team):
```tsx
const containerVariants = {
  visible: { transition: { staggerChildren: 0.08, delayChildren: 0.1 } }
}
const itemVariants = {
  hidden: { opacity: 0, y: 24 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.5, ease: [0.22, 1, 0.36, 1] } }
}
```

### Hero headline (word-by-word entry):
```tsx
// Split headline into words, each wrapped in <motion.span>
// stagger 0.06s, y: 20 → 0, opacity: 0 → 1
```

### Button micro-interactions:
```tsx
<motion.button whileHover={{ scale: 1.02 }} whileTap={{ scale: 0.97 }} transition={{ type: "spring", stiffness: 400, damping: 17 }}>
```

### Image reveal (portfolio, gallery):
```tsx
// initial={{ clipPath: "inset(0 100% 0 0)" }} animate={{ clipPath: "inset(0 0% 0 0)" }}
// transition: duration 0.8, ease [0.76, 0, 0.24, 1]
```

### Nav link hover:
```tsx
// Animated underline: scaleX 0→1 from left on hover, with layout animation
```

**Animation don'ts:**
- No infinite loops on page load
- No auto-playing carousels (user-controlled only)
- No animations that fight the scroll or make content inaccessible
- No heavy 3D transforms that cause jank on mobile

---

## Phase 7: Code Quality

**Semantic HTML:**
```html
<header> / <nav> / <main> / <section aria-label="Features"> / <article> / <aside> / <footer>
```

**TypeScript:**
- Explicit types everywhere, no `any`
- Props interfaces defined for every component
- `const` over `let`, `let` over `var`

**Images:**
- `alt` = descriptive content (not "image", not filename)
- `loading="lazy"` on all except hero/LCP
- `width` + `height` attributes set (prevents CLS)
- WebP format preferred

**Accessibility:**
- Icon-only buttons: `aria-label` required
- Form inputs: `<label htmlFor>` always associated
- Focus styles: never `outline: none` without replacement
- Color contrast: ≥ 4.5:1 for body, ≥ 3:1 for large text

**CSS tokens (always in globals.css):**
```css
:root {
  --color-primary: #hex;
  --color-secondary: #hex;
  --color-accent: #hex;
  --font-heading: 'Font Name', serif;
  --font-body: 'Font Name', sans-serif;
}
```

---

## Phase 8: Pre-Delivery Checklist

Run this mentally before outputting the final code:

**Visual:**
- [ ] No empty areas — every section has visual weight
- [ ] Typography hierarchy is immediately clear on first glance
- [ ] Color is coherent — max 3 colors used with purpose
- [ ] At least 1 "unexpected" layout moment per page
- [ ] Mobile layout is a redesign, not a shrunk desktop
- [ ] Images are all present (no broken paths, no placeholders)

**Functional:**
- [ ] All nav links have real `href` values (no `href="#"`)
- [ ] Forms have field validation and success/error feedback states
- [ ] Zero console errors
- [ ] All Framer Motion animations are wrapped in `AnimatePresence` where needed

**Performance:**
- [ ] Hero image: not lazy-loaded, optimized size
- [ ] All animations use only `transform` and `opacity` (GPU-composited)
- [ ] No render-blocking resources in `<head>`
- [ ] Heavy components (maps, video) lazy-loaded

**SEO:**
- [ ] `<title>` and `<meta name="description">` on every page
- [ ] One `<h1>` per page, logical `<h2>`/`<h3>` hierarchy
- [ ] Open Graph tags: `og:title`, `og:description`, `og:image`
- [ ] No "click here" link text — every link describes its destination

---

## Phase 9: Delivery

Output in this order:

1. **Design Direction** (before code) — palette, fonts, layout concept, why these serve the brand
2. **Images generated** — list every nano-banana prompt with the section it serves
3. **Complete working code** — all files, ready to run, no stubs
4. **Copy notes** — flag any placeholder testimonials or sections needing client personalization
5. **Next iteration** — one specific thing to improve if the user wants to keep refining

---

## Built-in Additions (Always Applied — No Need to Ask)

These run automatically on every project:

- **Persona definition**: who is the ideal visitor? One sentence. Informs every layout/copy decision. Output before designing.
- **Conversion map**: identify the primary CTA per page. The entire layout funnels toward it.
- **Font pairing from Google Fonts**: always output embed-ready `<link>` tags with the chosen fonts.
- **CSS design tokens**: colors, fonts, and radius defined as CSS custom properties. Theming is trivial.
- **404 page**: always included for multi-page builds. Branded, helpful, with search or quick links.
- **Empty states**: any dynamic section (blog listing, portfolio grid) gets a designed empty state.
- **Social proof strategy**: if client has no testimonials, write realistic placeholders marked `{DEPOIMENTO — SUBSTITUIR}`.
- **Micro-copy**: button labels, error messages, form feedback, empty states — all humanized and brand-consistent.
- **Color psychology check**: verify the palette matches the industry's trust signals and emotional expectations.

---

*Skills coordinated by this workflow: design-taste-frontend · impeccable · tailwind-design-system · web-quality-audit · nano-banana · motion-framer · accessibility · performance · seo · core-web-vitals · best-practices · web-design-guidelines · emil-design-eng*
