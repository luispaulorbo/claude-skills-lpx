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

## Skills disponíveis (12)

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
