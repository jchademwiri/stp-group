# STP Group

Turborepo monorepo with four [Astro v6](https://astro.build) sites. All four currently build as static sites.

| App | Path | Dev URL | Production domain in source |
| --- | --- | --- | --- |
| STP (Sithembe) | `apps/stp` | http://localhost:4321 | `https://sithembe.co.za/` |
| LME | `apps/lme` | http://localhost:4322 | `https://livhuandmusa.co.za/` |
| LMS | `apps/lms` | http://localhost:4323 | `https://lmsgas.co.za/` |
| SRL | `apps/srl` | http://localhost:4324 | `https://srlproperty.co.za/` |

See the [Cloudflare migration guide](./docs/cloudflare-migration.md) for the static-build audit, deployment steps, and environment-variable inventory.

Requires Node 22.12+.

### Shared packages

- `@repo/tailwind` - see [packages/tailwind/README.md](./packages/tailwind/README.md)
  - **Config:** `packages/tailwind/src/theme.css` (design tokens)
  - **Styles:** `packages/tailwind/src/styles.css`
  - **Layout:** `packages/tailwind/src/layouts/BaseLayout.astro`

## Commands

```sh
bun install
bun run dev          # all four sites
bun run dev:stp      # STP only
bun run dev:lme      # LME only
bun run build
```
