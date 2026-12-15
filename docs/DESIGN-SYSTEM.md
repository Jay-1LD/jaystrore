# Store design system — initial direction

## Visual direction

A premium, minimalist commerce experience with its own Store identity. The reference is Apple's clarity and product storytelling, not a pixel-perfect reproduction.

- Spacious layouts and strong visual hierarchy.
- Large, confident headings; concise product copy.
- Neutral foundation with one restrained brand accent.
- High-quality product imagery with consistent aspect ratios.
- Clear price, availability, variant, and purchase actions.
- Subtle borders and shadows; avoid excessive cards and gradients.
- Motion is brief, purposeful, and reduced when the user prefers reduced motion.

## Responsive behavior

- Design mobile-first.
- Navigation must work with keyboard and touch.
- Product grids adapt without clipping or horizontal scrolling.
- Images use stable aspect ratios to reduce layout shift.
- CTAs remain visible and usable on small screens.

## Accessibility and quality

- Semantic landmarks and heading order.
- Sufficient color contrast.
- Visible keyboard focus and accessible names.
- Do not communicate status through color alone.
- Respect `prefers-reduced-motion`.
- Test key journeys at mobile and desktop widths.

## UI library rules

- Use shadcn/ui for buttons, inputs, dialogs, menus, sheets, tabs, and other application primitives.
- Use Magic UI sparingly for hero storytelling, subtle text transitions, bento layouts, or decorative motion.
- Avoid animation-heavy effects on product grids, checkout, and forms.
- Prefer local, editable component source over runtime dependencies when using shadcn registries.
