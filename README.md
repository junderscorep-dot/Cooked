# COOKED — v0.1
A mobile-first 4–10 player social bluffing prototype. Five synchronized challenges, private secret objectives, final accusation and role reveal. Players talk in person; no chat or audio service.

## Deploy
1. Create a GitHub repository named `cooked` and upload these files (keep `public/index.html` inside public).
2. Install Node.js 20+ and open a terminal in the repository. Run `npm install`, then `npx wrangler login`, then `npm run deploy`.
3. Open the Workers URL printed by Wrangler on each phone. Create a room, share the link, join with unique nicknames, start with at least four players.

This uses Cloudflare Workers + a SQLite Durable Object per room, not Pages-only hosting or Firebase. No API keys in the browser. Check Cloudflare plan limits before deploying. For local development run `npm run dev`.

## Prototype limitations
No account system, rematch, host migration, room cleanup, moderation, audio or animations beyond the timer; a player who leaves cannot be replaced after start. Session is saved in local storage; clearing it loses access to that player. The host must advance results. Secret missions are checked by the server; verbal promises cannot be verified. Ties for Rat all lose points; leaderboard ties share a score but are displayed sequentially. Polling every 1.2 seconds synchronizes screens; challenge deadlines are enforced on the server when a request arrives. Prototype scoring requires playtesting. Do not use as a public matchmaking service without abuse controls and rate limits.
