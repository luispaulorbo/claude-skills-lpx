# claude-skills-lpx

Skills personalizadas para Claude Code e agentes compatíveis.

## Instalação

```bash
npx skills add seu-usuario/claude-skills-lpx
```

Ou para instalar uma skill específica:

```bash
npx skills add seu-usuario/claude-skills-lpx --skill site-builder-pro
```

## Skills disponíveis

### `site-builder-pro`
Skill orquestradora que coordena todas as skills de design e qualidade para construir páginas e interfaces production-grade. Nunca entrega resultado com cara de site genérico de IA.

**Dispara automaticamente quando você pede:**
- "faz uma landing page para..."
- "cria um dashboard..."
- "monta uma página de pricing..."
- "desenvolve um componente de..."

**O que aplica automaticamente:**
- Geração de imagens via nano-banana (quando não há fotos)
- Design não-genérico (design-taste-frontend + impeccable + emil-design-eng)
- Micro-interações com Framer Motion spring physics
- Consistência Tailwind (tailwind-design-system)
- Auditoria de qualidade: WCAG AA, SEO, Core Web Vitals

---

Criado com [Claude Code](https://claude.ai/code) + [skills.sh](https://skills.sh)
