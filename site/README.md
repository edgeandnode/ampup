# ampup.sh

The [ampup.sh](https://ampup.sh) website, built with [Astro](https://astro.build) and deployed on Vercel. It serves:

- `/`: the landing page (`src/pages/index.astro`)
- `/install`: the installer script behind `curl … | sh` (`public/install`). It downloads the `ampup` binary for the current platform from this repo's GitHub releases and runs `ampup init`.
- `/api/{amp,ampup}/latest` and `/api/{amp,ampup}/tags/{version}`: Vercel functions (`api/`) that proxy GitHub's release API with a server-side token. `ampup` uses them (`AMPUP_API_URL` in `ampup/src/github.rs`) for release lookups on `edgeandnode/amp` and `edgeandnode/ampup` when it has no GitHub token, and older `ampup` versions use them for every lookup on those repos, so keep these paths and responses stable.
- `/docs` and `/docs/*`: permanent redirects to [docs.ampdb.com](https://docs.ampdb.com/) (`vercel.json`)
- `/logo.svg` (used by the repo's README) and `/favicon.svg`

## Development

Use `pnpm` from this folder:

```sh
pnpm install
pnpm dev      # dev server
pnpm build    # production build to dist/
pnpm preview  # serve the production build
```

The `/api` routes only run on Vercel (or with `vercel dev`).

## Deployment

The site deploys to ampup.sh from the Vercel project connected to this repo, with Root Directory set to `site`. The API functions need a `GITHUB_TOKEN` environment variable on Vercel. `vercel.json`'s `ignoreCommand` skips a build when nothing in `site/` changed since the last deployment, and always builds when Vercel has no previous deployment to compare against (a branch's first push).
