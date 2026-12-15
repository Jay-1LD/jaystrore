# Store

Store is a cost-conscious e-commerce project. The first milestone is a polished, responsive storefront inspired by Apple's visual principles: clear typography, generous whitespace, strong product photography, restrained motion, and accessible interactions. Store must have its own identity and must not copy Apple's branding or page layouts.

## Principles

- Start at zero cost: prefer open-source tools and free tiers; do not introduce paid APIs or services without explicit approval.
- Build incrementally: local development first, production infrastructure later.
- Keep the code understandable, modular, accessible, responsive, and testable.
- Do not add dependencies or tools without explaining their purpose and maintenance cost.
- Never commit secrets, tokens, personal data, or local environment files.

## Planned stack

- Next.js App Router + TypeScript
- Tailwind CSS
- shadcn/ui for accessible, editable primitives
- Magic UI for selective motion and marketing-page components
- UI UX Pro Max skill for design-system guidance
- Playwright for browser testing and optional Playwright MCP for agent-driven testing

## Bootstrap

This repository currently starts as a tooling and project-planning foundation. To create the web app from the repository root:

```bash
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir --import-alias "@/*" --use-npm
```

Then initialize shadcn/ui:

```bash
npx shadcn@latest init
```

Add only the UI components the page needs. Example:

```bash
npx shadcn@latest add button card dialog sheet
npx shadcn@latest add @magicui/blur-fade @magicui/bento-grid
```

For local browser tests, install Playwright after the app exists:

```bash
npm install -D @playwright/test
npx playwright install
```

See [docs/TOOLING.md](docs/TOOLING.md), [docs/DESIGN-SYSTEM.md](docs/DESIGN-SYSTEM.md), and [AGENTS.md](AGENTS.md).
