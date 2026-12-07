# Agent Guidelines for rger.dev

## Commands

- **Dev**: `pnpm dev` or `pnpm start`
- **Build**: `pnpm build`
- **Lint/Format**: `pnpm lint` (runs Prettier on ./src)
- **Preview**: `pnpm preview` (builds, then serves `dist/` with `wrangler dev`)
- **Deploy**: automatic via Cloudflare Workers Builds on push to `master`
- **No test suite configured**

## Code Style

- **Formatting**: Prettier with semi:false, singleQuote:true, Tailwind CSS class sorting
- **TypeScript**: Strict mode (astro/tsconfigs/strict), use path aliases (@components/_, @assets/_)
- **Imports**: Use path aliases for components/assets, relative imports for same directory
- **Types**: Define Props interfaces in Astro components with `interface Props`
- **Naming**: camelCase for variables/functions, PascalCase for components
- **Constants**: Use `as const` for readonly objects (see src/constants.ts)
- **Astro**: Frontmatter first, then template; use semantic HTML and accessibility attributes
- **Tailwind**: Use utility classes, extend the theme in src/styles/global.css
- **No comments in code** unless documenting complex logic

## Stack

Astro 7 (static output, no adapter), TypeScript, Tailwind CSS v4, astro-icon for icons. Hosted as a Cloudflare Worker with static assets (`wrangler.jsonc`), deployed by Workers Builds from GitHub. Dev shell via `nix develop` (Node 24, pnpm 10)
