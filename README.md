# Holi Warriors V20

A friendly, non-violent Holi competition prototype for Cloudflare Workers.

## Game rules

- Single player: 3 vs 3 by default (you + 2 friendly AI vs 3 AI).
- Multiplayer: N human players vs N AI opponents, up to 4 human players.
- Left joystick: movement.
- Right joystick: 360° aim + automatic water-balloon throwing.
- Successful hit: +10 team points.
- At 10 received hits: player is out for 10 seconds, then returns with hits reset.
- Default round: 3 minutes.
- Available times: 1, 2, 3, 5, 10 minutes, or custom seconds.
- Maps: Jungle, Sand, Space.
- Controls: Start, Pause, Resume, Restart, Main Menu.

## Android-friendly deployment

You do not need to edit the code on your phone.

1. Create a GitHub repository and upload the contents of this folder to it.
2. In Cloudflare Dashboard open **Workers & Pages**.
3. Choose **Create application** and **Import an existing Git repository**.
4. Select the GitHub repository.
5. The repository already contains `wrangler.jsonc`, `package.json`, `public/`, and `src/worker.js`.
6. Use the repository root as the project root.
7. Leave the build command empty.
8. Use `npx wrangler deploy` as the deploy command if Cloudflare asks for one.
9. Deploy.
10. Open the resulting `workers.dev` URL in Chrome on your Android phone.

Cloudflare's Workers Builds can import GitHub/GitLab repositories and deploy them automatically. The Wrangler configuration declares the Durable Object binding used for multiplayer rooms.

## Important

This is a game prototype. The Cloudflare Worker is the multiplayer room coordinator. Test single-player first, then test multiplayer with two devices.

## Files

- `public/index.html` — game UI and client
- `src/worker.js` — Cloudflare Worker + Durable Object room
- `wrangler.jsonc` — Worker and Durable Object configuration
- `package.json` — Wrangler dependency
