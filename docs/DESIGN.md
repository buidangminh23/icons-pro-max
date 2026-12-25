# Design

## Choosing a source

- Prefer devicon `original`, then the brand's own file, then Simple Icons with the slug from `getIconSlug`. AI marks come from LobeHub, using the colour variant when there is one.
- Match connectors by the brand's source domain, never by name alone. (skills/icons-pro-max/SKILL.md)
- Keep raster icons only when they are at least 32 px.

## Rendering rules

- Brand icons keep their colours; only lucide glyphs and the `currentColor` social marks may be restyled. (skills/icons-pro-max/SKILL.md §9)
- Set one dimension and keep the other `auto`; never set both width and height on a payment or technology logo. (skills/icons-pro-max/SKILL.md §9)
- Payment marks sit on a white badge wrapper with a tuned per-logo height. (skills/icons-pro-max/SKILL.md)
- Build VietQR codes from the dynamic URL helper with the user's own data; never hardcode or screenshot a bank QR. Keep them at least 160 px with a quiet zone, with no recolour or overlay. (skills/icons-pro-max/SKILL.md)
- Never translate the text of vendor badges. (skills/icons-pro-max/SKILL.md)
- Reference Microsoft logos as `<img>` or data URI, because inlined gradient ids collide. (skills/icons-pro-max/SKILL.md)
- Import the shared component or asset path; do not inline a duplicate at call sites. (skills/icons-pro-max/SKILL.md §9)

## Accessibility

- An icon-only control has an accessible name, a brand `<img>` has real `alt`, and decorative marks next to a text label are `aria-hidden`. (skills/icons-pro-max/SKILL.md §9, §10)

## Asset files

- Validate every SVG with an XML parser; escape `aria-label` and never add a second `role`.
- In README galleries set both `width` and `height` on each `<img>`. This applies to the gallery layout, not to use of the logos in products.

## Repository and README

- Code and contributor documents are in English, with no private paths and no dependency on personal instructions. (AGENTS.md)
- README header: centred logo, centred `<h1>`, two centred badge rows at height 20.
- Show the seven skill badges (npm version, downloads, downloads per 30 days, Used by, skills.sh, views per 14 days, license); leave out any without data.
- Any alignment or spacing work follows `design-spacing-rhythm` with measured before and after.
