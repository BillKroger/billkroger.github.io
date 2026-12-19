# Bill Kroger portfolio

The existing portfolio is a static site with a React application built into `dist/main.js`. HTML, CSS, images, and the compiled bundle are committed for GitHub Pages. This repository also includes older standalone demos under `other/`.

## Build

Use Node 24 (see `.nvmrc`). With nvm installed:

```sh
nvm install
nvm use
npm ci --ignore-scripts
npm run build
npm audit
```

`npm start` remains an alias for the production build. Commit `dist/main.js` and its generated license file whenever the source or dependencies change. The build does not publish the site. There is no application unit-test suite; CI checks a clean install, production build, committed bundle consistency, and known npm dependency vulnerabilities.

For a local preview, serve the repository with a static HTTP server. Some existing asset URLs assume the site is under `/billkroger.github.io/`; those legacy paths have not been redesigned in this security update.

## Dependency maintenance

The security cleanup removes unused direct dependencies and unused Babel CLI, CSS loaders, and development-server tooling. Babel and Webpack are updated within a compatible build setup. React 16 and the existing slider are retained to avoid combining a framework migration with the dependency fixes.

The slider package declares React 14/15 peer dependencies even though this portfolio already uses React 16. `.npmrc` retains legacy peer resolution for reproducible installs. This bypasses peer compatibility enforcement, not vulnerability scanning. Replace the legacy slider and revisit React during the planned overhaul; remove `legacy-peer-deps` once the dependency tree supports normal peer resolution.

Dependabot checks npm and GitHub Actions weekly. Its configuration also groups security updates; enable **Dependabot alerts** and **Dependabot security updates** in the repository's security settings. The build/audit workflow also runs weekly, on pull requests, and on pushes to `master`. Major version updates should be reviewed separately for compatibility.

## Publishing and remaining review

The existing `CNAME` points to `billkroger.com`. Confirm the GitHub Pages publishing source and domain/DNS configuration before merging into a branch that deploys. As observed during this review, `billkroger.com` serves a Squarespace maintenance page, while the GitHub Pages URL redirects toward the custom domain. This change does not modify domain or publishing settings.

A clean npm audit only covers dependencies in the lockfile. The HTML pages also load older third-party JavaScript directly from CDNs, including jQuery 1.x in the portfolio and legacy demos. These scripts, bundled demo libraries, and their compatibility need a separate review before relaunch. Zero npm findings is not a claim that the entire site is free of vulnerabilities.
