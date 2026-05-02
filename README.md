# SDRx Frontend

Standalone Angular 19 frontend for SDRx software-defined radio controls.

## What It Does
- Provides a UI for SDR state, tuning, and visualization
- Connects to the SDRx backend for radio control

## Scripts
- `npm run start` - start the local dev server
- `npm run build` - build production assets
- `npm run watch` - build in watch mode
- `npm run test` - run unit tests in headless Chrome
- `npm run test:coverage` - generate unit test coverage output

## Deployment
GitHub Actions deploy this app's Angular browser bundle to the `apps/sdrx/` prefix in the target S3 bucket.

The production build uses a base href of `/apps/sdrx/`, so the deployed site should be served from that route.

## Runtime Configuration
Set the API domain in `public/runtime-config.js` before deployment if needed.
