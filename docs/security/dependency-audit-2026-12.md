# Dependency audit, December 2026

Lockfile: `package-lock.json` (npm). Audit: `npm audit`.

| Package | Before | After |
|---|---|---|
| vite (direct) | 5.x | 6.4.6 |
| esbuild (via vite) | <=0.24.2 | patched (via vite 6.4.6) |
| react-router, react-router-dom (direct) | <=7.18.4 | patched 7.x (lockfile) |
| semver (transitive) | 6.0.0 - 6.3.1 | patched (lockfile) |

Audit counts: before 5 (2 moderate, 2 high, 1 critical); after 0.

Checks: `npm ci`, `npm run build` pass.

Left: nothing. Vite moved one major (5 to 6) because no patched 5.x exists.
