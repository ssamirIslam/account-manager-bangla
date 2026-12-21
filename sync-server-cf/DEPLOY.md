# Multiple Muse Sync — deploy (Cloudflare Workers, free)

One-time: create a free Cloudflare account (email + verify). No card, no domain needed.
GitHub alone cannot host this server (GitHub Pages is static-only); Workers Builds
(GitHub -> Cloudflare) still needs the Cloudflare account.

## Option A — wrangler CLI (fastest)
```bash
cd sync-server-cf
npm test
npx wrangler login     # opens browser, log in to Cloudflare, Allow
npx wrangler deploy
```
Output URL format: `https://multiple-muse-sync.<your-subdomain>.workers.dev`
(`<your-subdomain>` is chosen once per Cloudflare account.) Bake that exact URL into the app.

## Option B — dashboard / Workers Builds (no CLI)
Cloudflare dashboard -> Workers & Pages -> Create -> Import a repository ->
pick the GitHub repo, root directory `sync-server-cf`, deploy command `npx wrangler deploy`.
Or use the upstream "Deploy to Cloudflare" button in `../sync-server/README.md`
(that deploys the upstream copy, not local edits — prefer A/B with this folder).

## Immediately after deploy (important)
`ALLOW_REGISTER=first_only`: whoever registers first owns the server.
1. `curl https://multiple-muse-sync.<your-subdomain>.workers.dev/health`
   -> expect `"registrationOpen":true,"hasUsers":false`
2. Register the master username/password from the app right away.
3. `curl .../health` again -> expect `"registrationOpen":false,"hasUsers":true`

Optional stronger guard before step 2: `npx wrangler secret put INVITE_CODE`
(only if the app sends `inviteCode` on register; otherwise registration will fail).

## Notes
- Snapshot/events/blobs are opaque ciphertext to the server; encryption is client-side.
  Server stores PBKDF2 password hash + SHA-256 of device tokens only.
- Free tier (2026-12): 100k Worker + 100k DO requests/day, 5 GB DO SQLite total,
  5M rows read / 100k rows written per day. Far above single-user sync.
- No login rate-limiting in code: use a long master password.

## Update manifest (GET /update)
Serves the in-app update manifest `{version, apkUrl, notes}` from
`UPDATE_MANIFEST` in `src/index.js`. The app checks this first so update
checks never depend on api.github.com rate limits. Bump it on every app
release and commit; Workers Builds redeploys automatically. Verify:
`curl https://multiple-muse-sync.museappserver.workers.dev/update`
