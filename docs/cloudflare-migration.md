# Vercel to Cloudflare migration guide

## Current status

All four Astro apps build as static sites. I ran `bun run build` from the repository root; the four builds succeeded and each reported `output: "static"`.

| App | Current output | Current routes | Production domain configured |
| --- | --- | --- | --- |
| STP | Static | `/`, `/services/`, and generated redirect pages | `https://sithembe.co.za/` |
| LME | Static | `/` and generated redirect pages | `https://livhuandmusa.co.za/` |
| LMS | Static | `/` | `https://lmsgas.co.za/` |
| SRL | Static | `/` | `https://srlproperty.co.za/` |

Astro defaults to prerendering routes at build time. STP makes this explicit with `output: "static"`; LME, LMS, and SRL use Astro's static default. There are no `prerender = false` routes, API route files, or server adapters in the apps. The existing routes are therefore deployable as static assets without adding the Cloudflare Astro adapter or changing application code for static rendering.

SRL's Cloudflare zone is active, and inbound and outbound email have been tested successfully. Its [Wrangler configuration](../apps/srl/wrangler.jsonc) is prepared for production on `srlproperty.co.za` and `www.srlproperty.co.za`, with `dev.srlproperty.co.za` as the testing environment. The site has not yet been deployed to Workers; deploying production will move web traffic from the current origin to the Worker.

### STP contact flow

STP uses direct WhatsApp links for enquiries. This requires no API endpoint, email service, or server runtime; verify the WhatsApp links on the deployed preview as part of the migration.

## Environment variables

The four static sites need **no application environment variables**. STP's direct WhatsApp links use the phone number configured in the site source; they do not need a secret or backend.

If Wrangler deploys from CI, provide these as protected deployment credentials (not application variables):

| Variable | Purpose | Needed when |
| --- | --- | --- |
| `CLOUDFLARE_ACCOUNT_ID` | Selects the Cloudflare account for deployment | Wrangler deploys from CI |
| `CLOUDFLARE_API_TOKEN` | Authorizes Wrangler to deploy | Wrangler deploys from CI; store as a protected CI secret |

An interactive `wrangler login` can be used for local deploys instead. A connected Cloudflare build integration may manage authorization without exposing these as application variables.

## Recommended target

Use **Cloudflare Workers Static Assets** for each site. Cloudflare's current Astro guidance supports a static Astro build with a Wrangler config pointing at `dist`; no Worker entrypoint or Astro server adapter is needed for the sites as they exist today. Keep the four apps as separate deployments so each custom domain, rollback, and build can be managed independently.

If you prefer the Pages dashboard workflow, Pages can also serve static output. For this monorepo, keep the repository root as the build root so the `@repo/tailwind` workspace package is available, and set each project's output directory to its own `apps/<app>/dist`. The steps below use Workers Static Assets.

## Step-by-step migration

1. **Inventory the current Vercel projects.** Record each production domain, Vercel project/build settings, environment variables, redirects, and any preview/protection settings. The domains to migrate are `sithembe.co.za`, `livhuandmusa.co.za`, `lmsgas.co.za`, and `srlproperty.co.za`.

2. **Confirm the static build locally.** From the repository root, run:

   ```sh
   bun install --frozen-lockfile
   bun run build
   ```

   Confirm each `apps/<app>/dist` contains the generated `index.html` and assets. Do not configure SPA fallback: these are prerendered multi-page Astro sites.

3. **Verify the STP contact flow.** STP enquiries use direct WhatsApp links. Confirm each link opens the expected WhatsApp conversation and has the intended prefilled message; no email/API service is required for this flow.

4. **Create a Wrangler config for each app.** SRL's config is prepared at `apps/srl/wrangler.jsonc`. Add a config for each remaining app with a unique Worker name. For example:

   ```jsonc
   {
     "name": "stp-group-stp",
     "compatibility_date": "2026-12-09",
     "assets": {
       "directory": "./dist"
     }
   }
   ```

   Repeat with unique names for the remaining apps. There is no `main` entrypoint because these deployments serve static assets only. Keep the compatibility date current when you create the configs.

5. **Prepare the deployment toolchain.** Install and pin Wrangler as a root development dependency so local and CI deploys use the same version. Authenticate locally with Wrangler, or create a Cloudflare API token with the minimum Workers deployment permissions and save it as a protected CI secret. Do not put credentials in `.env`, source files, or the built `dist` output.

6. **Deploy each app to a preview URL first.** For SRL, the `dev` Wrangler environment is configured to serve `dev.srlproperty.co.za`. Build from the repository root, then deploy from the SRL app directory:

   ```sh
   bun run build --filter=srl
   cd apps/srl
   bunx wrangler deploy --env dev
   ```

   Confirm that the `dev.srlproperty.co.za` hostname is available for the Worker and has no conflicting DNS record. Test the preview before deploying production. The production config binds both the root and `www` domains to the Worker; deploying it is the SRL website cutover. For CI, provide `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` as protected deployment secrets.

7. **Test each preview before attaching domains.** Check the homepage, built assets, generated redirects, mobile layout, forms/contact links, 404 handling, sitemap/robots files where present, canonical URLs, and browser console/network errors. Verify old URLs redirect as expected; recreate any Vercel redirect behavior in Cloudflare Redirect Rules. STP's `vercel.json` includes legacy redirects, so compare those destinations and path patterns during this step.

8. **Set up custom domains and DNS in Cloudflare.** Add each known domain to the correct Worker as a custom domain. If moving authoritative DNS to Cloudflare, copy and verify all DNS records first, especially MX, SPF, DKIM, and other email-related records. Do not change nameservers until those records are checked. Enable/verify HTTPS and wait for certificates to become active.

9. **Cut traffic over gradually.** Lower DNS TTL before the change if possible, deploy and verify the Cloudflare versions, then update nameservers or the relevant DNS records according to the chosen setup. Keep Vercel projects and their deployments available during propagation as a rollback target. Do not delete the Vercel projects until traffic and form/contact behavior are confirmed.

10. **Verify after cutover and clean up.** Check each domain from an external network, confirm HTTPS, redirects, caching, sitemap/robots, and email/DNS records. Monitor Cloudflare analytics and any Worker logs. Once stable, remove obsolete Vercel environment variables and project settings, but retain a record of the old configuration for rollback.

## Recommended CI/CD plan

Use GitHub Actions with Wrangler. This fits the four-site Bun/Turborepo monorepo and keeps deployment tied to the two requested branches. The SRL Wrangler configuration is prepared; a GitHub Actions deployment workflow still needs to be added and configured before deployments can run automatically.

| Branch/event | Purpose | Deployment |
| --- | --- | --- |
| Pull request targeting `dev` or `master` | Validate proposed changes | Run workspace tests and all four production builds; do not deploy |
| Push/merge to `dev` | Shared testing branch | For the SRL rollout, deploy `srlproperty-dev` to `dev.srlproperty.co.za` |
| Push/merge to `master` | Production branch | For the SRL rollout, deploy `srlproperty` to `srlproperty.co.za` and `www.srlproperty.co.za` |

### Setup and operating flow

1. The SRL Wrangler config uses separate `srlproperty-dev` and `srlproperty` environments. Add equivalent configs for the other sites when they are ready to migrate.
2. Run the shared Tailwind package tests as a merge check. The stale token assertions have been updated to match the current theme.
3. Add a GitHub Actions workflow triggered by pull requests to `dev`/`master` and pushes to `dev`/`master`. Use Bun `1.3.11` to match `packageManager`, run `bun install --frozen-lockfile`, run `bun run test` with `packages/tailwind` as the working directory, then run `bun run build` from the repository root.
4. On pushes to `dev`, deploy SRL to `dev.srlproperty.co.za`. Verify the preview and contact links before merging the tested work.
5. Protect `master` so production changes arrive through reviewed pull requests from `dev`. On merges/pushes to `master`, deploy SRL to its production custom domains.
6. Add `CLOUDFLARE_ACCOUNT_ID` and a narrowly scoped `CLOUDFLARE_API_TOKEN` as GitHub Actions environment secrets. Use separate GitHub environments for staging and production; optionally require an approval for the production environment.
7. Roll back by reverting the release commit on `master` and allowing Actions to redeploy, or use Cloudflare's deployment rollback while investigating.

For the first SRL rollout, keep the deployment limited to SRL while building from the monorepo root so its shared workspace dependency is available. Expand the workflow to the other sites after SRL staging and production are verified.

## Follow-up recommendations

- Add explicit `output: "static"` to LME, LMS, and SRL only if you want the static intent made visible in config; it is not required for their current builds.
- Set the `site` URL for LMS to `https://lmsgas.co.za/` and SRL to `https://srlproperty.co.za/`. This is not required to serve static files, but it is needed for reliable absolute/canonical URLs and sitemap generation when configured.
- Consider adding a sitemap integration for sites that need XML sitemaps; only STP currently has `@astrojs/sitemap` configured.

## References

- [Astro on-demand rendering and static prerendering](https://docs.astro.build/en/guides/on-demand-rendering/)
- [Cloudflare: deploy Astro to Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/astro/)
- [Cloudflare Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/)
