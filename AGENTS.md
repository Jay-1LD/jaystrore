# Store — instructions for AI coding agents

Read this file before changing the project. Also read `docs/DESIGN-SYSTEM.md` and `docs/TOOLING.md` when relevant.

## Product direction

Build Store as an original, premium-feeling e-commerce storefront. Use Apple as inspiration for restraint, whitespace, typography, product storytelling, and polished interactions—not as a source to copy logos, text, imagery, or exact page layouts.

## Cost and scope

- Assume the budget is zero.
- Prefer free, open-source software and local development.
- Do not add paid APIs, subscriptions, hosted databases, or paid component packs without explicit user approval.
- Avoid unnecessary dependencies. Explain why each new dependency is needed.
- Do not build enterprise infrastructure before the storefront validates.

## Engineering rules

- Use TypeScript and strict types.
- Prefer Next.js App Router and server components by default; add client components only for real interactivity.
- Use semantic HTML, keyboard-accessible controls, visible focus states, and meaningful labels.
- Support mobile, tablet, and desktop. Avoid horizontal overflow.
- Respect `prefers-reduced-motion`; animation should support content, not distract.
- Use shadcn/ui for accessible application primitives. Use Magic UI selectively for marketing sections and subtle motion.
- Read installed component source and current docs before relying on a component API.
- Keep components small and reusable; avoid giant page components.
- Use design tokens rather than scattered hard-coded colors and spacing.
- Do not invent product data, prices, stock, reviews, or claims. Mark demo data clearly.
- Never expose secrets. Keep `.env*` files out of Git except explicitly safe examples such as `.env.example`.

## Workflow

1. Inspect the existing files before editing. Preserve user work.
2. State a short plan for multi-file changes.
3. Implement the smallest useful change.
4. Run lint, type checks, build, and relevant Playwright tests when available.
5. Report what changed, what was tested, and anything still incomplete.
6. Do not claim a test passed unless it was actually run.

## Git workflow

- Work on a feature branch for substantial changes.
- Do not force-push, delete branches, or overwrite user work.
- Prefer small, descriptive commits and review diffs before merging.
