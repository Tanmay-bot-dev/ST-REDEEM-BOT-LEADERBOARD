# ST REDEEM BOT leaderboard proxy setup

The GitHub Pages site is static, so it cannot safely hide the bot webhook URL. This repository now contains `worker.js`, a Cloudflare Worker that keeps the webhook URL on the server and returns the JSON to the leaderboard page.

## Important security step

The previous webhook URL was exposed in the public `index.html`. Treat it as compromised. Before using this setup, revoke/rotate that webhook in Telebot Creator and obtain a fresh URL. Do not paste the URL into GitHub, this README, a public issue, or a chat.

## Deploy the Worker

1. Sign in to Cloudflare and open **Workers & Pages**.
2. Choose **Create application** → **Create Worker**.
3. Give it a name such as `st-redeem-leaderboard`, then deploy the starter Worker.
4. Open the Worker editor and replace its code with the contents of this repository's `worker.js`. Save and deploy.
5. In the Worker, open **Settings** → **Variables and Secrets**.
6. Add a secret named exactly `ST_REDEEM_API_URL`. Its value must be the fresh private webhook URL from Telebot Creator. Save it and redeploy if Cloudflare asks.
7. Copy the Worker URL. It will look like `https://your-worker-name.your-subdomain.workers.dev`.

## Connect the website

1. Open `index.html` in GitHub and edit the `API_URL` line.
2. Replace `PASTE_YOUR_CLOUDFLARE_WORKER_URL_HERE` with the Worker URL you copied.
3. Commit the change.
4. Open the Mini App with a cache-busting query such as `?v=1` and test both tabs.

Do not add the Telebot Creator webhook URL to `index.html`. Only the Cloudflare Worker URL belongs there.

## What the Worker does

- Accepts requests only from this GitHub Pages origin.
- Keeps the Telebot Creator webhook URL in a Cloudflare secret.
- Checks that the source returns both `weekly` and `all_time` arrays.
- Does not cache leaderboard responses or log the secret.

The Worker is prepared in this repository, but it is not live until it is deployed in a Cloudflare account and the secret is configured.
