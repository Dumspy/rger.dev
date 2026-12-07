# rger.dev

A simple portfolio/personal site made with [Astro](https://astro.build/) and [Tailwind CSS](https://tailwindcss.com/)

## Development

```sh
nix develop      # Node 24 + pnpm 10
pnpm install
pnpm dev
```

`pnpm preview` builds the site and serves `dist/` locally through `wrangler dev`.

## Deployment

The site is static and is served by a Cloudflare Worker with static assets (see `wrangler.jsonc`). Cloudflare Workers Builds deploys it from GitHub on every push to `master`.
