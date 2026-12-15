# Store UI tooling

All tools below have free/open-source paths. Verify current licenses and package instructions before each major upgrade.

## 1. shadcn/ui

Purpose: accessible, editable React components copied into this repository.

After creating the Next.js app:

```bash
npx shadcn@latest init
npx shadcn@latest add button card dialog dropdown-menu input sheet
```

Official docs: https://ui.shadcn.com/docs/installation/next

## 2. Magic UI

Purpose: optional animated components for marketing sections. It is built on the shadcn registry workflow; initialize shadcn first.

```bash
npx shadcn@latest add @magicui/blur-fade @magicui/bento-grid @magicui/marquee
```

Only install components actually used. Avoid Pro/private registry components and do not buy Magic UI Pro.

Docs: https://magicui.design/docs/installation

## 3. UI UX Pro Max

Purpose: design intelligence for styles, palettes, typography, UX guidelines, and stack-specific advice.

Recommended CLI installation (run locally in the project environment):

```bash
npm install -g ui-ux-pro-max-cli
uipro init --ai claude
```

Use the current official installation guide: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill

Important: this installs files for the selected agent environment; it does not install a skill into ChatGPT's core. Check Claude Desktop's current support and configuration separately rather than assuming Claude Code skill folders are automatically loaded by Desktop.

## 4. Playwright

Purpose: repeatable browser tests for navigation, product browsing, cart interactions, responsive layout, and checkout flows.

After the app exists:

```bash
npm install -D @playwright/test
npx playwright install
```

Docs: https://playwright.dev/docs/intro

## 5. Playwright MCP (optional)

Purpose: let a supported AI client inspect and interact with a running browser. Requires Node.js 20+ and downloads browser binaries on first use.

For Claude Desktop on Windows, merge this into the existing Claude Desktop config at `%APPDATA%\\Claude\\claude_desktop_config.json`. Do not replace other existing MCP entries:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

Restart Claude Desktop after saving. Official guide: https://playwright.dev/docs/mcp/clients/claude-desktop

For Claude Code, the project-level `.mcp.json` in this repository provides the Playwright server configuration.

## Cost guardrails

- Do not use Magic UI Pro or paid registries.
- Do not add paid image, analytics, hosting, database, or AI APIs without explicit approval.
- Registry components are copied into the project; review their code and dependencies before accepting updates.
- MCP tools can access browser pages; only use them on sites and accounts the user authorizes.
