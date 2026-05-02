# AGENTS.md — Agent Instructions for sdrx-frontend

This repository contains only the SDRx frontend that was split out of the old monorepo.

## Repository Overview

| Area | Location | Notes |
|---|---|---|
| Angular app | `src/`, `public/`, `angular.json` | Single Angular 19 application |
| CI/CD | `.github/workflows/` | Deploys dev and prod bundles to S3 + CloudFront |
| Runtime config | `public/runtime-config.js` | Sets the SDR API base URL |

## Layout

```
src/                  # Angular application source
public/               # Static assets copied into the build
.github/workflows/    # Dev and prod deployment workflows
angular.json          # Angular build and serve configuration
package.json          # Root package manifest and scripts
```

## Branch Mapping

| Branch | Environment |
|---|---|
| `dev` | Development deployment |
| `main` | Production deployment |

## Tech Stack

- Node 24
- Angular 19
- TypeScript 5.8
- Karma + Jasmine for unit tests
- AWS S3 + CloudFront for static hosting

## Common Commands

Run from the repository root.

```bash
npm ci
npm run start
npm run build
npm run watch
npm run test
npm run test:coverage
```

## Deployment

Both workflows build the Angular app, stage the browser bundle, and sync it to the `apps/sdrx/` prefix in the target S3 bucket.

Required secrets:
`AWS_DEV_ROLE_ARN`, `AWS_PROD_ROLE_ARN`, `AWS_REGION`, `AWS_DEV_BUCKET_NAME`, `AWS_PROD_BUCKET_NAME`, `AWS_DEV_CLOUDFRONT_ID`, `AWS_PROD_CLOUDFRONT_ID`

The production bundle uses a base href of `/apps/sdrx/`, so the deployed site must be served from that route.

## Code Conventions

- Keep TypeScript strict and follow the existing Angular standalone-component style.
- Preserve the runtime configuration contract exposed through `window.__SDR_CONFIG__`.
- Do not add new top-level dependencies without updating `package.json`.

## Git Workflow

Agents must not commit directly to `main` or `dev`.

Preferred flow:
1. Create an issue.
2. Create a feature branch.
3. Open a PR into `dev`.
4. Promote `dev` to `main` after verification.

## Guardrails

- Do not commit `dist/`, `coverage/`, `deploy/`, or `node_modules/`.
- Do not hardcode or log secrets.
- Keep workflow changes aligned with the actual standalone repo structure.
