# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A **Mintlify documentation site** for **digital.morelos**, the digital services portal of the State of Morelos, Mexico. All content is written in Spanish. The site documents:

- **llave.mx** — the state's official digital identity and electronic signature system
- **Servicios vehiculares** — vehicle verification and driver's license renewal
- **Refrendo** — license/permit renewal for individuals and businesses
- **Soporte** — contact and FAQ

## Local development

```bash
# Install Mintlify CLI (first time)
npm i -g mintlify

# Start local preview
mintlify dev
```

The site runs on `http://localhost:3000` by default.

## Content structure and navigation

Navigation is declared entirely in `docs.json`. Every `.mdx` file must be registered there under a `pages` array to appear in the site. The filename (without extension) maps directly to its URL path.

```
docs.json                       ← site config and full navigation tree
introduccion.mdx                ← landing/overview page
introduccion/
  llave-mx.mdx                  ← what llave.mx is and why it's needed
firma-electronica/
  introduccion.mdx              ← electronic signature deep-dive
  crea-llave-mx-persona.mdx     ← step-by-step: persona física
  crea-llave-mx-empresa.mdx     ← step-by-step: persona moral
servicios/
  vehiculares.mdx               ← index of vehicle services
  verificacion-vehicular.mdx
  renovacion-de-licencia.mdx
  refrendo.mdx                  ← refrendo index
  refrendo-persona-fisica.mdx
  refrendo-persona-moral.mdx
soporte/
  index.mdx
  contacto.mdx
  preguntas-frecuentes.mdx
```

## Mintlify component conventions

Pages use Mintlify MDX components for rich formatting:

- `<Note>`, `<Info>`, `<Tip>`, `<Warning>` — callout boxes by severity
- `<Card>` / `<CardGroup cols={2}>` — link cards, always in pairs
- `<Steps>` / `<Step title="...">` — numbered procedural guides
- `<AccordionGroup>` / `<Accordion title="..." icon="...">` — collapsible sections (used for requirements and error troubleshooting)

`icon` props on `<Card>` and `<Accordion>` use [Lucide](https://lucide.dev/icons/) icon slugs (e.g. `"car-front"`, `"id-card"`). Using an invalid slug silently renders no icon.

Every page starts with:
1. A `# H1 title` (SEO title shown in the browser tab)
2. A `> blockquote` immediately after (becomes the meta description)

Internal links use root-relative paths without `.mdx`: e.g. `/firma-electronica/crea-llave-mx-persona`.

## Navigation structure

All pages currently live in a single flat `"Docs"` group in `docs.json`. If sections grow, split into multiple named groups (one per folder) rather than adding more pages to the flat list:

```json
{ "group": "Firma Electrónica", "pages": ["firma-electronica/introduccion", ...] },
{ "group": "Servicios", "pages": ["servicios/vehiculares", ...] }
```

## Domain context

**llave.mx** is the central dependency across the entire site — nearly every service requires it. There are two variants that must be kept clearly distinct:

| Variant | User | Linked to | Use cases |
|---|---|---|---|
| Persona física | Citizens | CURP + RFC personal | Vehicle verification, license renewal, personal refrendo |
| Persona moral | Businesses | RFC empresarial + rep. legal | Business refrendo, corporate fleet verification |

The certificates have a 2-year validity and are governed by **NOM-151-SCFI-2016**.
