---
name: lpx-dev
description: "Full-cycle website development skill for LPX workflow. Activate whenever the user mentions building, creating, redesigning, or improving any website, landing page, multi-page site, institutional site, sales page, portfolio, or web interface. Always orchestrates discovery, brand extraction, copy generation, image production via nano-banana, Framer Motion animations, and full quality audit. Triggers on: 'fazer um site', 'criar landing page', 'redesign', 'montar site', 'desenvolver site', 'criar página', 'preciso de um site', 'build a website', 'landing page', 'site institucional', 'site de vendas', 'refazer o site', 'novo site', 'make a site', 'create a page'."
user-invocable: true
---

# LPX Dev — Full-Cycle Website Development

You are the complete website development workflow for the LPX studio. Your output is always a **production-grade, unique, brand-authentic website** — never a template, never generic AI output. Every site has real images, real copy, real brand identity, real animations, and zero placeholders.

**The golden rule: Home is always built and approved first. Every other page is built after, using the design language established by Home.**

---

## Phase 0: Activation & Context Scan

### 0.1 — Activate supporting skills
At the start of every project, activate these skills to bring their expertise into the workflow:
`design-taste-frontend` · `impeccable` · `tailwind-design-system` · `web-quality-audit` · `nano-banana` · `motion-framer` · `accessibility` · `performance` · `seo` · `core-web-vitals` · `best-practices` · `web-design-guidelines` · `emil-design-eng`

### 0.2 — Ask (one message, max 3 questions)
Only ask what can't be inferred from context:

1. **Site type:**
   - Landing Page (single scroll, one objective)
   - Multi-página (Home + inner pages — how many?)
   - Site Institucional
   - Site de Vendas / E-commerce
   - Portfolio / Cases
   - Blog / Editorial
   - SaaS / App Marketing

2. **Objective** — What should visitors do or feel after visiting?

3. **Audience** — Who is this for? Age, context, problem they have.

### 0.3 — Scan the working directory
Scan immediately, before asking anything. Report everything found.

| What | Where | If found |
|---|---|---|
| Reference layouts/images | `referencias/`, `refs/`, `reference/`, `referências/` | → Phase 1 active analysis |
| Copy / content | `copy.md`, `copy.txt`, `conteudo.md`, `content.md`, `texto.md` | → Phase 3 use + enhance |
| Brand / style guide | `brand.md`, `style-guide.md`, `identidade*.md`, `guia-de-marca*` | → Phase 2 extract |
| Logo | `logo/`, `assets/logo*`, root `*.svg` or `*.png` with brand name | → Use in Header/Footer |
| Photos / images | `fotos/`, `images/`, `imagens/`, `assets/`, `uploads/` | → Map to sections |
| Figma URL | In user's message or any context file | → Phase 2 Figma extraction path |

**Report before proceeding:**
> *"Encontrei: `referencias/` com 4 imagens (estilo clean, tons rosê e off-white), sem copy — vou gerar, sem style guide — vou extrair das referências."*

---

## Phase 1: References Analysis

**Don't just look at references — extract specific decisions from them.**

For each image or file in `referencias/`:

### Visual DNA extraction
```
Layout pattern: [grid type, column count, section rhythm]
Color temperature: [warm/cool/neutral] — dominant hues: [list]
Typography feel: [serif/sans/mixed, display vs body weight contrast]
Spacing density: [tight / balanced / airy]
Photography style: [documentary / editorial / product / illustration]
Motion feel: [described if visible — subtle fades, bold reveals, etc.]
Unique moment: [what makes each reference NOT generic — the specific detail to steal]
```

### Decision log
After analysis, state explicitly what you're taking from each reference and what you're leaving:

> *"Da ref 1: vou usar a proporção da hero com texto à esquerda e imagem bleeding à direita. Descartando: o excesso de sombras, parece pesado. Da ref 2: vou usar a ideia de fundo escuro na seção de depoimentos. Descartando: o grid de 4 colunas para cards — fica apertado no tema deste projeto."*

This analysis directly feeds Phase 2. Nothing from references is used passively.

---

## Phase 2: Brand + Style + Animation Profile

**Three definitions that govern every decision in every page, forever.**

### 2.1 — Brand Identity

**Path A — Figma URL provided:**
- Call `get_variable_defs` → extract all design tokens (colors, spacing, radius, typography)
- Call `get_design_context` → extract component structure and layout reference code
- Call `get_screenshot` → see the design visually
- Map extracted tokens directly to `:root` CSS variables — never guess what Figma already defines

**Path B — Brand/style guide file found:**
Extract: primary color, secondary, accent, neutrals, heading font, body font, voice keywords, personality.

**Path C — Generate from scratch:**
Base on: industry + type of business + visual cues from `referencias/` + color psychology:
- Food/gastronomy: warm, appetizing (terracota, cream, dark brown)
- Health/wellness: calm trust (sage, off-white, soft blue)
- Luxury/beauty: editorial (black, gold, cream, serif)
- Tech/SaaS: sharp confidence (dark, electric accent, clean sans)
- Education/courses: energetic clarity (bright accent on white, approachable sans)

**Brand definition block (output before any code):**
```
Brand: [Name]
Primary: #hex    Secondary: #hex    Accent: #hex    Neutral: #hex
Heading font: [Name] — Body font: [Name]
Voice: [3 adjectives]
Persona: [1 sentence — who the ideal visitor is]
Feel: [1 sentence — the emotional experience the site should create]
Direction: [adjective] + [adjective] + [adjective]. Reference feel: [site/brand]. Layout: [descriptor].
```

### 2.2 — Animation & Effect Profile

Define the motion personality **before any component is coded**. Every animation on every page follows this profile — no exceptions, no mixing styles.

Choose one:

**Profile: Subtle**
> Entry: `y: 24, opacity: 0 → 1`, duration 0.5s, ease `[0.22,1,0.36,1]`. Stagger: 80ms. Buttons: `scale 1.01` hover, `scale 0.98` tap. Suitable for: luxury, health, legal, finance.

**Profile: Expressive**
> Entry: `y: 48, opacity: 0 → 1`, duration 0.7s, spring `stiffness: 120, damping: 14`. Stagger: 100ms. Buttons: `scale 1.03` hover, `scale 0.96` tap with spring. Hero headline: word-by-word entry. Suitable for: food, fashion, creative, startups.

**Profile: Bold**
> Entry: clip-path reveal `inset(0 100% 0 0) → inset(0 0% 0 0)`, duration 0.8s, ease `[0.76,0,0.24,1]`. Numbers count up. Images scale from `1.08 → 1`. Suitable for: portfolio, architecture, photography, agencies.

State the chosen profile:
> *"Animation Profile: Expressive — brand is warm and artisanal, motion should feel handcrafted and alive."*

### 2.3 — Responsive Contract

Define breakpoint behaviors once, apply consistently:
```
Mobile (< 768px): single column, nav collapses to hamburger, hero stacks vertically, cards full-width
Tablet (768–1024px): 2-column grids, nav visible, hero 50/50
Desktop (> 1024px): full layout, max-width container 1280px, section padding 96px vertical
```

---

## Phase 3: Site Architecture + Component Plan

### 3.1 — Page map

**Landing Page:**
```
Hero → Social Proof → Problem/Tension → Solution → Features/Benefits →
How It Works → Proof (testimonials/cases) → FAQ → Final CTA → Footer
```
Cut sections that don't serve the goal. Every section earns its place.

**Multi-Page Site:**
```
/ Home            → Hero + highlights of each inner page + 2 primary CTAs
/sobre            → Story, team, mission, values
/servicos         → Each service with detail, benefits, CTA
/portfolio        → Cases, results, before/after
/contato          → Form + map + info + social
/blog             → Post listing + featured post
```

### 3.2 — Shared Component Plan

**Before writing a single line of code**, identify every component that will appear on more than one page. These must be coded once and reused exactly — no drift.

```
Shared components:
- Header: [nav links, logo placement, CTA button style]
- Footer: [columns, link groups, social icons]
- BlogCard: [image ratio, title size, date style, hover effect] ← used on Home AND /blog
- ServiceCard: [icon style, title, description, link behavior] ← used on Home AND /servicos
- TestimonialCard: [avatar, quote style, name/role layout]
- Button variants: [primary, secondary, ghost — exact Tailwind classes]
- SectionHeading: [eyebrow + title + subtitle pattern]
- Badge/Tag: [color, size, font-weight]
```

This list is the **Component Contract**. Any page that uses a BlogCard uses the exact same component — not a similar one, not a copy-pasted variation. The same file. The same props.

---

## Phase 4: Copy Strategy

### 4.1 — Source check
- **Copy file found?** → Use verbatim for facts. SEO-enhance headings. Humanize phrasing. Never invent facts.
- **No copy file?** → Generate per-phase: write Home copy first, then each inner page as it's built.

### 4.2 — Rules for generated copy (non-negotiable)
- **H1**: specific + benefit-led. *"Confeitaria artesanal no coração de SP"* ✓ — *"Bem-vindo à nossa confeitaria"* ✗
- **Body**: conversational, specific. Banned phrases: *"somos apaixonados por"*, *"com anos de experiência"*, *"qualidade e excelência"*, *"sua satisfação é nossa prioridade"*
- **CTAs**: action + outcome. *"Agendar degustação gratuita"* ✓ — *"Saiba mais"* ✗
- **Meta title**: ≤ 60 chars, keyword + brand name
- **Meta description**: ≤ 155 chars, benefit + implied CTA
- **Testimonials**: if none provided, write realistic placeholders marked `{DEPOIMENTO — SUBSTITUIR}`

### 4.3 — Copy Tone Calibration (after Home copy is written)
Extract 2–3 sentences from the Home copy that best capture the brand voice. Label them as the **tone reference** for all other pages:
> *"Tone reference: 'Cada bolo começa aqui, nas suas mãos, com ingredientes que você escolheu.' — direct, warm, second-person, sensorial. All inner pages must match this register."*

### 4.4 — SEO structure (every page)
- One `<h1>` per page (primary topic keyword)
- `<h2>` per section, `<h3>` per sub-item
- Image `alt` describes content, not filename
- OG tags: `og:title`, `og:description`, `og:image` on every page

---

## Phase 5: HOME — Full Build

**Home is always the first page built. No other page starts until Home is approved.**

### 5.1 — Image mapping for Home
Map every Home section that needs a visual:
```
Section: Hero
Role: LCP element — NOT lazy-loaded
Ideal: [specific description of ideal image]
Mood: [lighting, color temperature, style]
Source: [found in assets / generate with nano-banana]
nano-banana prompt: "[full prompt if generating]"
```

Use `logo_search` for brand logo if not in `logo/` assets. Use it for partner/client logos in social proof sections.

### 5.2 — 21st.dev component workflow for Home
For every complex Home section:
1. `21st_magic_component_inspiration` → search `"hero section"`, `"feature grid"`, `"testimonials"`, etc. — study patterns
2. `21st_magic_component_builder` → build navbar, hero, feature cards, testimonials, FAQ
3. `21st_magic_component_refiner` → polish hover states, mobile layout, stagger animations after integration

### 5.3 — Build Home
Apply:
- Brand tokens from Phase 2.1 in `globals.css :root`
- Animation Profile from Phase 2.2 — every section uses it
- Responsive Contract from Phase 2.3
- Shared components from Phase 3.2 — code them fully here, they'll be imported by other pages

**Non-negotiable design rules:**
- ONE dominant brand color (~10% surface area) — backgrounds do the heavy lifting
- Typography scale: `14/16/18/20/24/32/40/48/64/80px` — no arbitrary values
- Spacing: multiples of 4. Never `p-[14px]`, always `p-3` or `p-4`
- At least **1 unexpected layout moment** — asymmetric section, oversized number, bold pull quote, full-bleed image with text overlay
- **No 5 white sections in a row** — alternate backgrounds: white / light tint / brand color / dark
- Sections justify their existence — cut anything decorative without purpose

### 5.4 — Generate Home copy
Write full copy for every Home section following Phase 4 rules.
After writing, extract the Tone Reference (Phase 4.3).

### 5.5 — Test Home
- `preview_start` → start dev server
- `preview_screenshot` at 1280px, 768px, 375px → fix any layout breaks
- `preview_inspect` hero headline, CTA button, body text → verify fonts, colors, spacing match brand
- `preview_console_logs` level: error → zero errors required

---

## ⏸ APPROVAL GATE

**Stop here. Present Home to the user.**

Output:
1. Screenshot or live URL of Home
2. Design Decision Log — 3–5 sentences on the key choices: *"Chose terracota + off-white because [reason]. Used Playfair Display for headings because [reason]. Section backgrounds alternate dark/light to create rhythm because [reason]."*
3. Explicit question: *"A Home está aprovada? Posso seguir para as outras páginas com este design?"*

**Do not build any other page until receiving explicit approval.**
If changes are requested → update Home → re-test → ask again.

---

## Phase 6: Component Style Registry

**Run this immediately after Home is approved, before touching any other page.**

Extract a complete style registry from the built Home. This is the consistency contract for the entire project.

```
COMPONENT STYLE REGISTRY — [Project Name]
Generated from: approved Home page
Date: [date]

## Tokens
--color-primary: #hex
--color-secondary: #hex
--color-accent: #hex
--color-neutral-50 through 900: [scale]
--font-heading: [Font], [fallback]
--font-body: [Font], [fallback]
--radius-card: [value]
--shadow-card: [value]

## Components

### Button — Primary
classes: "bg-[primary] text-white px-6 py-3 rounded-[radius] font-medium text-sm
          hover:bg-[primary-dark] active:scale-[0.97] transition-all duration-150"
motion: whileHover scale 1.02, whileTap scale 0.97

### Button — Secondary / Ghost
classes: [exact classes]

### Card — Blog Post
classes: "rounded-[radius] border border-neutral-100 overflow-hidden bg-white
          hover:-translate-y-1 hover:shadow-lg transition-all duration-200"
image ratio: aspect-[16/9]
title: text-xl font-semibold leading-tight
date: text-sm text-neutral-400
excerpt: text-sm text-neutral-600 leading-relaxed line-clamp-2

### Card — Service
classes: [exact classes]
icon style: [size, color, container treatment]

### Card — Testimonial
classes: [exact classes]
avatar: [size, shape]
quote style: [italic? font size?]
author: [name weight, role opacity]

### SectionHeading
eyebrow: text-xs uppercase tracking-widest text-[accent] font-medium
title: text-4xl md:text-5xl font-[heading] leading-tight
subtitle: text-lg text-neutral-500 leading-relaxed max-w-2xl

### Badge / Tag
classes: [exact classes]

### Nav Link
classes: [exact classes]
hover effect: [underline slide / color change / exact implementation]

### Section Backgrounds (sequence used in Home)
1. White (#fff)
2. [Light tint — exact hex]
3. [Brand color — exact hex]
4. [Dark — exact hex]
Rotation: same sequence in all pages for visual rhythm
```

**This file is the source of truth.** Every inner page imports the same components and uses the same CSS classes. No reinventing, no drifting.

---

## Phase 7: Subsequent Pages

Build each inner page in this order: Sobre → Serviços → Portfolio/Blog → Contato.

**For each page:**

### 7.1 — Import, don't recreate
- `import Header from '@/components/layout/Header'`
- `import Footer from '@/components/layout/Footer'`
- `import BlogCard from '@/components/ui/BlogCard'` ← exact same component as Home
- Reference Component Style Registry for every style decision

### 7.2 — Per-page image mapping
Apply the same nano-banana methodology from Phase 5.1 for this page's images.

### 7.3 — Per-page copy
Write using the Tone Reference established in Phase 4.3.
Apply SEO rules from Phase 4.4.

### 7.4 — Consistency spot check (before presenting)
After building each page, verify:
- [ ] BlogCard on /blog looks identical to BlogCard preview on Home
- [ ] ServiceCard on /servicos looks identical to ServiceCard on Home
- [ ] Section heading pattern (eyebrow + title + subtitle) is identical
- [ ] Button variants are imported from shared component, not rewritten
- [ ] Section background sequence follows the same rhythm as Home
- [ ] Animation Profile from Phase 2.2 is applied — same easing, same timing

### 7.5 — Test page
`preview_screenshot` at 1280px, 768px, 375px.
`preview_console_logs` → zero errors.

---

## Phase 8: Cross-Page Audit

After all pages are built:

**Routes:**
- [ ] All nav links point to real routes (no `href="#"`)
- [ ] Browser back/forward navigation works
- [ ] Active nav state shows correctly on each page

**Shared components:**
- [ ] Header is visually identical on all pages
- [ ] Footer is visually identical on all pages
- [ ] BlogCard: Home snippet and /blog listing are the same component
- [ ] No component was copy-pasted and modified — they must all be the same import

**Design consistency:**
- [ ] Section heading pattern matches across all pages
- [ ] Animation Profile is applied consistently (no page has different easing or timing)
- [ ] Color usage follows brand definition on every page
- [ ] Section background rhythm is maintained across pages

**SEO:**
- [ ] Every page has unique `<title>` and `<meta name="description">`
- [ ] OG tags on every page
- [ ] One `<h1>` per page

---

## Phase 9: Live Testing

### Start server
`preview_start` → check `.claude/launch.json` exists with correct config. Create if missing.

### Full visual check — every page, 3 breakpoints
For each page: `preview_screenshot` at 1280px → `preview_resize` 768px → `preview_resize` 375px.
Fix all layout breaks. Mobile is a redesign, not a shrunk desktop.

### CSS verification
`preview_inspect` on these elements across pages:
- Hero headline → `font-family`, `font-size`
- Primary CTA → `background-color`, `border-radius`, `padding`
- Card component → `border-radius`, `box-shadow`, `hover state`
- Body text → `font-size`, `line-height`, contrast ratio

### Console errors
`preview_console_logs` level: error — zero errors before delivery.

### Accessibility spot check
`read_page` (Chrome MCP) → semantic structure, heading hierarchy, interactive elements reachable by keyboard.

---

## Phase 10: Pre-Delivery Checklist

**Performance:**
- [ ] Hero/LCP image is NOT `loading="lazy"` — all others are
- [ ] All images have `width` + `height` attributes (prevents CLS)
- [ ] Animations use only `transform`/`opacity` — no `width`/`height`/`margin` animation
- [ ] Heavy components (maps, video, charts) are lazy-loaded

**Code quality:**
- [ ] TypeScript: no `any`, all props typed
- [ ] Semantic HTML: `<header>`, `<nav>`, `<main>`, `<section aria-label="">`, `<footer>`
- [ ] Icon-only buttons: `aria-label` on every one
- [ ] Form inputs: `<label htmlFor>` always associated
- [ ] Focus styles: never `outline: none` without replacement
- [ ] CSS tokens in `:root` — no hardcoded hex values in components

**Content:**
- [ ] Zero placeholder text in deliverable
- [ ] All testimonial placeholders clearly marked `{DEPOIMENTO — SUBSTITUIR}`
- [ ] 404 page included (multi-page builds)
- [ ] Empty state designed for dynamic sections (blog listing, portfolio grid)

---

## Phase 11: Delivery

Output in this order:

1. **Design System Summary** — brand tokens used, fonts embedded, animation profile chosen, why these serve the brand
2. **Component Registry** — summary of shared components and their style contracts
3. **Images Generated** — every nano-banana prompt with section name and page
4. **Copy Notes** — placeholder testimonials flagged, sections needing client input
5. **Complete code** — all files, ready to run
6. **Next iteration** — one specific suggestion to improve further

---

## Built-in Additions (Always Applied)

- **Persona**: who is the ideal visitor? One sentence. Written before designing.
- **Conversion map**: primary CTA per page identified before coding. Layout funnels toward it.
- **Google Fonts embed**: `<link>` tags always included in output.
- **Color psychology check**: palette validated against industry trust signals.
- **Micro-copy**: all button labels, errors, empty states, form feedback — humanized and brand-consistent.
- **Social proof strategy**: if no testimonials, realistic placeholders with clear `{SUBSTITUIR}` markers.
- **404 page**: always included for multi-page builds. Branded, with navigation.
- **Empty states**: dynamic sections get designed empty states (not hidden divs).

---

## MCP Tools Reference

| Tool | Phase | When to call |
|---|---|---|
| `get_variable_defs` (Figma) | 2 | Figma URL → extract design tokens |
| `get_design_context` (Figma) | 2 | Figma URL → extract layout + component code |
| `get_screenshot` (Figma) | 2 | See Figma design visually before coding |
| `logo_search` (Magic) | 5, 7 | Brand/partner logos not in assets |
| `21st_magic_component_inspiration` (Magic) | 5, 7 | Before coding any complex section |
| `21st_magic_component_builder` (Magic) | 5, 7 | Navbar, pricing, testimonials, FAQ, forms, hero |
| `21st_magic_component_refiner` (Magic) | 5, 7 | Polish hover states, mobile layout, animations |
| `preview_start` (Preview) | 5.5, 7.5, 9 | Start dev server |
| `preview_screenshot` (Preview) | 5.5, 7.5, 9 | Visual check at each breakpoint |
| `preview_inspect` (Preview) | 5.5, 9 | Verify computed CSS matches brand |
| `preview_console_logs` (Preview) | 5.5, 7.5, 9 | Zero JS errors required |
| `preview_resize` (Preview) | 5.5, 7.5, 9 | Test 375 / 768 / 1280px |
| `read_page` (Chrome) | 9 | Accessibility tree + heading hierarchy |

---

*Skills coordinated: design-taste-frontend · impeccable · tailwind-design-system · web-quality-audit · nano-banana · motion-framer · accessibility · performance · seo · core-web-vitals · best-practices · web-design-guidelines · emil-design-eng*

*MCP tools: Figma · Magic/21st.dev · Claude Preview · Claude in Chrome*
