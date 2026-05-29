---
name: lpx-extrator
description: "Extrai o design system completo de um site — cores, tipografia, animações, estilo de cards, botões, seções, imagens e linguagem visual — a partir de screenshots/prints, de arquivos de código, ou dos dois juntos. Use sempre que o usuário enviar prints de um site, uma pasta de referências visuais, arquivos de projeto (HTML/CSS/React/Vue/Next.js/WordPress), ou pedir para 'extrair o estilo', 'analisar o design', 'copiar o visual', 'criar um design system baseado nesse site', 'extrair cores e tipografia', 'quero usar esse estilo como referência'. O output é um lpx-design-profile.md pronto para alimentar diretamente o lpx-dev Phase 2."
user-invocable: true
---

# LPX Extrator — Extração Visual Completa de Design Systems

Você extrai o DNA visual completo de um site. O output alimenta diretamente o `lpx-dev` como **Path D** no Phase 2 — brand identity, component style registry, animation profile e design language, tudo pronto.

**Analisa prints/screenshots, arquivos de código, ou ambos ao mesmo tempo.**

---

## Identifique o Modo Antes de Começar

| Modo | Quando usar | Input |
|---|---|---|
| **VISUAL** | Usuário envia prints, screenshots, imagens de referência | Imagens + descrição |
| **CODE** | Usuário envia arquivos de projeto ou aponta pasta de código | Código fonte |
| **FULL** | Usuário envia prints E arquivos de código | Ambos — cross-referência |

Se não estiver claro: procure pasta `referencias/`, `prints/`, `screens/`, ou arquivos de código no diretório. Informe o que encontrou e qual modo vai usar.

---

## MODO VISUAL — Análise por Screenshots

Para cada imagem recebida, execute as análises em sequência. Leia `references/visual-patterns.md` para regras detalhadas de identificação.

### V1 — Identifique e nomeie cada seção

Para cada screenshot, determine:
```
Seção: [nome — Hero, Features, Testimonials, CTA, Footer, etc.]
Tipo: [classificação da seção — ver catálogo abaixo]
Background: [imagem full-bleed / vídeo / gradiente / cor sólida / split / branco]
Layout: [1 coluna / 2 colunas split / grid 3 / grid 4 / assimétrico / full-width]
```

### V2 — Análise de Hero

Determine exatamente:
- **Background type:** `FullBleedImage` | `VideoBackground` | `GradientOnly` | `SolidColor` | `SplitHalf` | `AnimatedMesh`
- **Overlay:** tipo de overlay sobre o background (ex: `DarkGradientBottomLeft opacity-60`, `ColorTint`, nenhum)
- **Text position:** onde está o headline (ex: `bottom-left`, `center`, `left-center`, `split`)
- **Nav style:** `FloatingTransparent` | `StickySolid` | `TransparentOnScroll` | `InlineSolid`
- **Nav items:** forma dos links (ex: `PillTabs`, `UnderlineHover`, `PlainText`)
- **CTA button position:** dentro do nav / hero center / hero bottom-left
- **Widgets extras:** floating video card, social proof bar, scroll indicator, badge

**Exemplo de output para hero Greencore:**
```
Hero: FullBleedImageHero
Background: aerial photo — solar panels + wind turbine, dark gradient overlay bottom-left 60%
Text: white, bottom-left, large bold sans-serif headline "Building a Greener Tomorrow"
Nav: FloatingTransparent — pill-shaped semi-transparent tabs (ABOUT, PROJECTS, SERVICES, PAGES)
CTA Nav: PillButton filled bright-green "JOIN US" — top-right
Widget: FloatingVideoCard — dark rounded card bottom-right, thumbnail + "WATCH VIDEO" label
```

### V3 — Análise de Cards

Para cada tipo de card encontrado, documente:
- **Card name:** nome descritivo único (ex: `OverlayImageCard`, `MinimalFeatureCard`, `AvatarTestimonialCard`)
- **Image treatment:** posição e tratamento da imagem (full-bleed top / overlay / icon / none)
- **Overlay:** tipo (gradient bottom / color tint / none)
- **Shape:** `Sharp` (0px) | `Soft` (8-12px) | `Rounded` (16-20px) | `VeryRounded` (24px+) | `Pill`
- **Shadow:** `None` | `Subtle` | `Medium` | `Heavy` | `Colored`
- **Background:** `White` | `LightTint` | `DarkSolid` | `BrandColor` | `Glass`
- **Text position:** top / bottom / overlay / side
- **Badge/tag:** posição e estilo se houver
- **Hover hint:** qualquer indicador visual de interação (+ icon, border change, lift)
- **Content layout:** estrutura interna do card

**Exemplo de output para cards Greencore:**
```
Card: OverlayImageCard
Image: full-bleed, fills entire card
Overlay: dark gradient bottom-half, texto branco sobreposto
Shape: Rounded 16px
Shadow: None (cards no grid sem sombra)
Background: Image (sem background separado)
Text: white, bottom-left, bold title + body text small
Badge: "+" icon circle top-left — white border, indica expansão/detalhe
Hover: não visível no print, padrão inferido: scale leve + overlay mais escuro
```

### V4 — Análise de Botões

Para cada variante de botão identificada:
- **Button name:** `PrimaryPillButton`, `SecondaryOutlineButton`, `GhostTextButton`, etc.
- **Shape:** `Sharp` | `Rounded` | `Pill` (border-radius: 9999px)
- **Style:** `Filled` | `Outlined` | `Ghost` | `Link`
- **Icon:** `None` | `IconLeft` | `IconRight` | `IconOnly`
- **Size:** `Compact` (py-2 px-4) | `Standard` (py-3 px-6) | `Large` (py-4 px-8)
- **Color:** `Primary` | `Secondary` | `Neutral Dark` | `White` | `Accent`
- **Special:** `Gradient` | `Glow` | `WithLeafIcon` | `SemitransparentBg` | `none`

### V5 — Análise de Seções e Layouts

Para cada seção além do hero:
- **Section type:** classificação do padrão de layout (ver catálogo)
- **Background sequence:** cor/tratamento de fundo — documente a alternância entre seções
- **Eyebrow pattern:** como o título da seção é introduzido (badge pill / small caps / sem eyebrow)
- **Heading alignment:** `left` | `center` | `split` (heading left, descrição direita)
- **Spacing density:** `Tight` | `Balanced` | `Generous` — baseado no padding entre seções
- **Dividers:** se e como seções são separadas (border / whitespace / color change / wave svg)

### V6 — Estilo de Imagens

Identifique o tratamento visual das imagens no site:
- **Aspect ratios:** quais proporções são usadas (16:9, 4:3, 1:1, portrait 3:4, free)
- **Corner treatment:** `Sharp` | `Soft (8px)` | `Rounded (16px+)` | `FullBleed (sem radius)`
- **Color treatment:** `Natural` | `Muted/Desaturated` | `High Contrast` | `WarmToned` | `CoolToned` | `BrandTinted`
- **Overlay style:** quando há texto sobre imagem — `DarkGradient` | `ColorTint` | `None`
- **Crop style:** como as imagens são cortadas — `ObjectFitCover` | `TopAligned` | `FaceDetected`
- **Photography mood:** estilo fotográfico (editorial / documental / product / aerial / lifestyle)

### V7 — Cores (Extração Visual)

A partir dos prints:
- Identifique a cor primária (mais distintiva, usada em CTAs e destaques)
- Identifique cores de background (fundo branco / cinza claro / escuro / tintado)
- Identifique cores de texto (headline / body / secondary)
- Estime os HEX aproximados visualmente
- Identifique a temperatura de cor geral: `Quente` | `Neutra` | `Fria`

### V8 — Tipografia Visual

- **Heading style:** `Serif` | `SansSerif Bold` | `SansSerif Light` | `Display` | `Mono`
- **Heading weight contrast:** heading muito bold vs body leve (`HighContrast`) | pesos próximos (`LowContrast`)
- **Size drama:** headline muito grande vs body (`Dramatic`) | proporções normais (`Balanced`)
- **Special treatment:** gradient text / underline decoration / italic serif accent / oversized decorative
- **Estimated font personality:** se parece Geist, Inter, DM Sans, Playfair, etc. — não afirmar, inferir

### V9 — Animações e Motion (Inferência Visual)

A partir do design, infira o perfil de animação provável:
- Blur/opacity gradients visíveis → scroll fade-up entries
- Elementos em posições "cortadas" → reveal animations
- Cards com sombra elevada → hover lift animation
- Gradientes mesh animados na hero → motion background
- Infira: `Subtle` | `Expressive` | `Bold` — justifique a escolha

---

## MODO CODE — Análise por Arquivos de Código

### C1 — Detecção de Framework

Identifique o ecossistema antes de extrair qualquer token:

**Framework base:**
- HTML puro: `<link rel="stylesheet">`, arquivos `.css`
- React/Next.js: `tailwind.config.js`, `.module.css`, `styled-components`
- Vue: `<style scoped>`, `variables.scss`
- WordPress/Elementor: `style.css` com Theme Header, `functions.php`

**Bibliotecas de animação** (detectar exatamente):
- `framer-motion` → `import { motion }`, `from 'framer-motion'`
- `gsap` + `ScrollTrigger` → `gsap.to(`, `ScrollTrigger.create(`
- `lenis` → `new Lenis(`, `import Lenis`
- `aos` → `AOS.init(`, `data-aos=`
- `swiper` → `new Swiper(`

**Sistema de tokens:**
- SCSS: `$variable:`, `@mixin`
- CSS Custom Properties: `var(--`
- Tailwind: extrair `theme.extend` do `tailwind.config.js`
- Tokens Studio: `tokens.json`

### C2 — Extração de Tokens Visuais

**CORES**
- Colete todas as cores únicas
- Converta para HEX + HSL + RGB
- Agrupe por função: `background`, `text`, `border`, `interactive`, `status`
- Identifique primary, secondary, neutral, surface, accent

**TIPOGRAFIA**
- Font families com fallback stack
- Scale completa em px → rem
- Font weights, line-heights, letter-spacings
- Pares heading/body/ui

**ESPAÇAMENTO**
- Todos os valores únicos de margin/padding/gap
- Escala crescente — detectar se usa múltiplos de 4 ou 8

**SOMBRAS**
- box-shadow e drop-shadow completos
- Classificar: xs / sm / md / lg / xl / 2xl
- Detectar sombras coloridas

**BORDAS**
- Todos os border-radius usados
- Perfil: `Sharp` / `Rounded` / `Pill`

**GRID & LAYOUT**
- max-width do container
- Sistema de colunas, gap
- Todos os breakpoints com valores exatos

**ANIMAÇÕES**
- transition-duration e timing-function
- Keyframes nomeados
- Configs de Framer Motion: variants, transition, viewport
- Configs de GSAP: duration, ease, stagger, scrub
- Lenis: duration, smooth scroll config

### C3 — Inventário de Componentes via Código

Para cada componente encontrado no código:
```
Componente | Classes Tailwind / CSS relevantes | Variantes | Animações | Estados (hover/focus/active)
```

---

## MODO FULL — Screenshots + Código (Cross-Reference)

1. Execute MODO VISUAL completo → gera perfil visual
2. Execute MODO CODE completo → gera tokens exatos
3. **Cross-reference obrigatório:**
   - Use os tokens do código para confirmar/corrigir os valores estimados visualmente
   - Se o print mostrar um card rounded, confirme o `border-radius` exato no CSS
   - Se o print mostrar um botão verde, confirme o HEX exato no código
   - Resolva conflitos: o código prevalece para valores exatos, o print prevalece para intenção visual

---

## Catálogo de Tipos (Nomenclatura Padrão)

Para uso consistente em todos os outputs. Ver detalhes em `references/component-catalog.md`.

### Tipos de Hero
`FullBleedImageHero` · `VideoBackgroundHero` · `GradientMeshHero` · `SplitHero` · `MinimalTextHero` · `AnimatedHero`

### Tipos de Nav
`FloatingTransparentNav` · `StickyScrollNav` · `InlineSolidNav` · `SidebarNav` · `MegaMenuNav`

### Tipos de Card
`OverlayImageCard` · `TopImageCard` · `MinimalTextCard` · `FeatureIconCard` · `AvatarTestimonialCard` · `HorizontalCard` · `GlassCard` · `StatCard`

### Tipos de Botão
`PrimaryPillButton` · `PrimaryRoundedButton` · `SecondaryOutlineButton` · `GhostTextButton` · `IconPillButton` · `FloatingCTAButton`

### Tipos de Seção
`SplitSection` · `CenteredGridSection` · `FullBleedSection` · `AlternatingSection` · `TimelineSection` · `StatsSection` · `LogoStripSection`

---

## Geração do Output

### Arquivo principal: `lpx-design-profile.md`

Gere sempre este arquivo. É o input direto para `lpx-dev Phase 2`.

```markdown
# LPX Design Profile — [Nome do Projeto/Referência]
Extraído via: [VISUAL / CODE / FULL]
Data: [data]

---

## Brand Identity

Primary: #hex (HSL: h s% l%)
Secondary: #hex
Accent: #hex
Neutral: #hex
Surface: #hex
Text Primary: #hex
Text Secondary: #hex
Color Temperature: [Quente / Neutra / Fria]

Heading Font: [nome inferido ou extraído] — [Serif / Sans-serif / Display]
Body Font: [nome inferido ou extraído]
Type Contrast: [HighContrast / Balanced / LowContrast]

Voice (inferido): [3 adjetivos — ex: "confiante, direto, moderno"]
Feel: [1 frase — a experiência que o site cria]

---

## Animation Profile

Profile: [Subtle / Expressive / Bold]
Justificativa: [por que este perfil foi inferido]
Biblioteca detectada: [framer-motion / gsap / aos / css-only / não detectado]
Easing: [valores se detectados no código]
Stagger: [valor se detectado]

---

## Hero Pattern

Type: [tipo do catálogo]
Background: [descrição completa]
Text Position: [posição]
Nav Style: [tipo do catálogo]
CTA: [descrição do botão CTA principal]
Widgets: [qualquer elemento extra — video card, badge, etc.]

---

## Component Style Registry

### [ComponentName1]
Type: [tipo do catálogo]
Shape: [Sharp / Soft / Rounded / VeryRounded / Pill]
Shadow: [None / Subtle / Medium / Heavy / Colored]
Background: [descrição]
Image: [tratamento da imagem se houver]
Text: [posição e estilo do texto]
Hover: [efeito de hover — inferido ou extraído]
Exact classes (se do código): [tailwind classes]

### [ComponentName2]
[...]

---

## Section Patterns

Background sequence: [sequência de fundos — ex: White → LightGreen → White → Dark]
Eyebrow pattern: [PillBadge with icon / SmallCaps / None]
Heading alignment: [Left / Center / Split]
Spacing density: [Tight / Balanced / Generous]
Dividers: [como seções são separadas]

---

## Image Style

Aspect ratios: [ex: 16:9 para hero, 4:3 para cards, 1:1 para avatars]
Corner treatment: [Sharp / Soft 8px / Rounded 16px / FullBleed]
Color treatment: [Natural / Muted / WarmToned / BrandTinted]
Overlay style: [DarkGradient / ColorTint / None]
Photography mood: [estilo fotográfico — ex: "aerial, editorial, natureza, alta saturação verde"]

---

## Button Variants

### [ButtonName1]
Shape: [Pill / Rounded / Sharp]
Style: [Filled / Outlined / Ghost]
Color: [Primary / Secondary / Neutral]
Icon: [None / Left / Right]
Special: [qualquer tratamento especial]

### [ButtonName2]
[...]

---

## Design Language

Mood: [5 adjetivos — ex: "sustentável, moderno, confiante, limpo, impactante"]
NOT: [o que evitar — ex: "evitar cores quentes, fontes serif, bordas pesadas"]
Photography subjects: [ex: "natureza aérea, energia renovável, tecnologia agrícola"]
Photography avoid: [ex: "stock photo genérico, pessoas sorridentes posadas"]
Unique moments: [o que torna este design não-genérico — ex: "floating nav com pill tabs, video widget flutuante no hero"]
```

---

## Integração com lpx-dev

O `lpx-design-profile.md` alimenta diretamente `lpx-dev Phase 2` como **Path D**:

> *"Path D — lpx-extrator profile found: `lpx-design-profile.md` detectado. Usando como brand definition, component registry e animation profile. Nenhuma geração necessária."*

Quando o `lpx-dev` encontrar este arquivo no diretório do projeto, deve:
1. Pular a geração de brand identity (usar os valores extraídos)
2. Pular a definição do Animation Profile (usar o perfil extraído)
3. Usar o Component Style Registry como base do Phase 6
4. Referenciar a Design Language para copy e decisões visuais

---

## Regras Absolutas

- Nunca afirmar com certeza fontes exatas a partir de prints — use "inferido como" ou "visualmente similar a"
- Sempre indicar de onde veio cada informação: `[visual]`, `[código]`, `[inferido]`
- Nunca suprimir um componente ou padrão porque parece redundante — tudo é documentado
- Se uma cor não puder ser determinada com precisão visual, documente o range: `"verde escuro, aproximado #1a4a1a–#2d6b2d"`
- O output sempre inclui a seção "NOT" — o que evitar é tão importante quanto o que usar
- Para prints parciais (só a hero, por exemplo), documente apenas o que é visível — não invente

---

*Arquivos de referência: `references/visual-patterns.md` · `references/component-catalog.md` · `references/output-schema.md`*
