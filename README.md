# claude-skills-lpx

Skills personalizadas e curadas para Claude Code e agentes compatíveis.

## Instalação (todas de uma vez)

```bash
npx skills add luispaulorbo/claude-skills-lpx
```

Ou uma skill específica:

```bash
npx skills add luispaulorbo/claude-skills-lpx --skill site-builder-pro
```

## Skills disponíveis (14)

### 🔍 `lpx-extrator` *(custom)*
Extrai o design system completo de um site a partir de **screenshots/prints**, **arquivos de código** (React, Next.js, Vue, WordPress, HTML), ou **ambos**. Vai além de cores e tipografia — extrai o estilo nomeado de cards, botões, hero, seções e imagens. Output: `lpx-design-profile.md` pronto para alimentar o `lpx-dev` como source de verdade visual.

### 🚀 `lpx-dev` *(custom — skill principal)*
Skill de desenvolvimento web full-cycle para o workflow LPX. Cobre todo o ciclo: discovery do tipo de site → análise de identidade de marca → geração de copy com SEO → estratégia de imagens com nano-banana → animações Framer Motion → auditoria de qualidade. Verifica automaticamente pastas `referencias/`, arquivos de copy e brand guide. Sites multi-página, landing pages, institucionais, portfólios e mais.

### 🏗️ `site-builder-pro` *(custom)*
Skill orquestradora para construir páginas/sites production-grade. Coordena todas as outras skills de design, gera imagens via nano-banana quando não há fotos, aplica design não-genérico, micro-interações e auditoria de qualidade.

### 🎨 Design & UI
| Skill | O que faz |
|---|---|
| `design-taste-frontend` | Anti-slop frontend — design com identidade real, não templates |
| `impeccable` | Polish completo de UI: hierarquia, acessibilidade, motion, tokens |
| `tailwind-design-system` | Design systems escaláveis com Tailwind CSS v4 |
| `web-design-guidelines` | Revisão de UI contra boas práticas de interface |

### ⚡ Qualidade & Performance
| Skill | O que faz |
|---|---|
| `web-quality-audit` | Auditoria completa: performance, a11y, SEO, boas práticas |
| `core-web-vitals` | Otimização de LCP, INP e CLS |
| `performance` | Performance web: loading, rendering, otimização |
| `accessibility` | Auditoria WCAG 2.2, navegação por teclado, screen readers |
| `best-practices` | Segurança, compatibilidade, qualidade de código |

### 🔍 SEO
| Skill | O que faz |
|---|---|
| `seo` | Otimização para mecanismos de busca |
| `seo-audit` | Auditoria técnica de SEO completa |

---

Criado com [Claude Code](https://claude.ai/code) · [skills.sh](https://skills.sh)
