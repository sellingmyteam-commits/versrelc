# Relc.OS — Games-only Vercel build

This version is configured as a static Vite/React deployment for Vercel.

- Build command: `npm run build`
- Output directory: `dist`
- No Express server is started.
- No database/live-server functionality is required for the frontend deployment.
- SPA routes are rewritten to `index.html`.

The original server/source files are retained in the repository for reference, but they are not used by the Vercel build.
