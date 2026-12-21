# Deploying the backend

How to set up PoliAule's backend from nothing, in order. If it's already running and you only need to ship a change, go to [Day-to-day changes](#day-to-day-changes).

For how the pieces work together, see [architecture.md](./architecture.md). For the API itself, see [api.md](./api.md).

## What gets deployed

| Piece | Name | Where | Job |
|---|---|---|---|
| R2 bucket | `poliaule-data` | Cloudflare | Production data |
| R2 bucket | `poliaule-data-beta` | Cloudflare | Beta data |
| API Worker | `poliaule-api` | `api.poliaule.com` | Serves the production bucket |
| API Worker | `poliaule-api-beta` | `api-beta.poliaule.com` | Serves the beta bucket |
| Cron Worker | `poliaule-cron` | `workers.dev` | Starts the occupancy fetch on GitHub |
| 4 workflows | `.github/workflows/fetch-*.yml` | GitHub Actions | Scrape PoliMi, upload to R2 |
| 1 workflow | `.github/workflows/deploy-classrooms.yml` | GitHub Actions | Puts `data/classrooms.json` in the matching bucket when it changes on `beta` or `main` |

R2 is Cloudflare's S3-compatible storage. Nothing here uses its S3 API, so you **don't** need S3 access keys: the Workers read it through a binding, and the workflows write to it with `wrangler` and a Cloudflare API token.

Once set up, the Workers deploy themselves from this repository through Cloudflare's Workers Builds: a push to `beta` that changes `workers/api/` deploys `poliaule-api-beta`, and a push to `main` deploys `poliaule-api` (for `workers/api/`) and `poliaule-cron` (for `workers/cron/`). The very first deploy is by hand, in steps 4 and 8, because a Worker has to exist before it can be connected ([step 10](#10-connect-the-workers-to-the-repository)).

## All the secrets at a glance

| Name | Lives in | Required | What it is |
|---|---|---|---|
| `CLOUDFLARE_API_TOKEN` | GitHub Actions secret | Yes | Writes to R2 and purges the cache ([step 5](#5-cloudflare-api-token)) |
| `CLOUDFLARE_ACCOUNT_ID` | GitHub Actions secret | Yes | Your Cloudflare account ID |
| `TELEGRAM_BOT_TOKEN` | GitHub Actions secret | No | Bot that sends the alerts |
| `TELEGRAM_CHAT_ID` | GitHub Actions secret | No | Chat that receives them |
| `BETA_OCCUPANCY_BACKEND_ENABLED` | GitHub Actions **variable** | No | `true` makes beta run its own fetch. Anything else, or unset, means it copies production's |
| `MAPBOX_TOKEN` | API Worker secret, set **twice** (production and beta) | Yes, for the map | Public `pk.` token, served by `/v1/config` |
| `GITHUB_TOKEN` | Cron Worker secret | Yes | Fine-grained GitHub token that can start workflows |
| `TRIGGER_SECRET` | Cron Worker secret | No | Password for starting a fetch over HTTP |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Cron Worker secrets | No | Same values as on GitHub; alert when the Worker can't start the workflow |

The Telegram values are needed in both places because GitHub and Cloudflare don't share secrets.

## 1. Before you start

You need:

- A Cloudflare account with the `poliaule.com` zone active on it. The Workers' custom domains can only be created on a zone in the same account.
- R2 enabled on that account: dashboard → **R2** → complete the checkout. It's a subscription even if you stay in the free tier (10 GB of storage, 1 million writes and 10 million reads a month).
- Admin access to the GitHub repository, with the workflows present on `main`, its default branch.
- A [Mapbox](https://console.mapbox.com/) account.
- Node, and the GitHub CLI (`gh`) signed in with `gh auth login`.

Workers' free plan is enough: the cron Worker uses 2 of the 5 cron triggers it allows per account.

Install the Workers' dependencies and sign in to Cloudflare:

```bash
cd workers/cron && npm ci
```

```bash
cd ../api && npm ci
```

```bash
npx wrangler login
```

```bash
npx wrangler whoami
```

`whoami` prints the **account ID**. Keep it for step 6, and check that it's the right account.

**Run the commands in steps 2 to 4 from `workers/api`.**

## 2. Create the R2 buckets

```bash
npx wrangler r2 bucket create poliaule-data
```

```bash
npx wrangler r2 bucket create poliaule-data-beta
```

If wrangler offers to add the bucket to your config file, say no: `wrangler.toml` already has both.

Leave public access off. Only the API Worker needs to read the buckets.

### Expire old files

Nothing deletes old objects from the buckets, so lifecycle rules have to. Occupancy files go after 7 days and run logs after 90:

```bash
npx wrangler r2 bucket lifecycle add poliaule-data expire-occupancy occupancy/occupation_ --expire-days 7
```

```bash
npx wrangler r2 bucket lifecycle add poliaule-data expire-logs logs/ --expire-days 90
```

```bash
npx wrangler r2 bucket lifecycle add poliaule-data-beta expire-occupancy occupancy/occupation_ --expire-days 7
```

```bash
npx wrangler r2 bucket lifecycle add poliaule-data-beta expire-logs logs/ --expire-days 90
```

The days count from an object's last upload, and the hourly run uploads every current day again, so live days never expire while fetching works. Keep the prefix `occupancy/occupation_`, not `occupancy/`, or `occupancy/list.json` would expire too.

Check with:

```bash
npx wrangler r2 bucket lifecycle list poliaule-data
```

## 3. Upload classrooms.json

`data/classrooms.json` is edited by hand in this repository. Once everything is set up, the Deploy Classrooms workflow uploads it whenever it changes on `beta` or `main`, but it needs the GitHub secrets from step 6, so this first upload is by hand:

```bash
npx wrangler r2 object put poliaule-data/classrooms.json --file ../../data/classrooms.json --content-type application/json --remote
```

```bash
npx wrangler r2 object put poliaule-data-beta/classrooms.json --file ../../data/classrooms.json --content-type application/json --remote
```

Don't forget `--remote`. Without it, wrangler writes to a local simulation on your computer and still reports success.

Everything else in the buckets comes from the workflows in step 7.

## 4. Deploy the API Worker

First make sure `api.poliaule.com` and `api-beta.poliaule.com` have no CNAME record in the zone's DNS; a leftover one blocks the custom domain. Don't create any records: the deploy adds the DNS record and the certificate itself.

Deploy beta, then production:

```bash
npm run deploy:beta
```

```bash
npm run deploy
```

The production deploy warns that several environments are defined and none was chosen. That's expected: production is the top-level config.

### The Mapbox token

In Mapbox, create a **new** public token (the default one can't be restricted). Keep the default public scopes, and add URL restrictions for every origin that shows the map: `https://poliaule.com`, `https://beta.poliaule.com`, `https://dev.poliaule.com` and `http://localhost:5173` for local development.

Set it on both Workers; each command asks for the value:

```bash
npx wrangler secret put MAPBOX_TOKEN
```

```bash
npx wrangler secret put MAPBOX_TOKEN --env beta
```

### Check

```bash
curl -i https://api.poliaule.com/v1/config
```

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://api.poliaule.com/v1/classrooms
```

Both should answer `200`; repeat with `api-beta`. `/v1/config` answers `503` until the Mapbox token is set. The other routes answer `404` until step 7 fills the buckets. A brand new domain can take a few minutes before its certificate works.

## 5. Cloudflare API token

This is what lets GitHub Actions write to R2. In the Cloudflare dashboard: **My Profile → API Tokens → Create Token → Create Custom Token**.

| Type | Permission | Access | Limited to |
|---|---|---|---|
| Account | Workers R2 Storage | Edit | Your account |
| Zone | Cache Purge | Purge | `poliaule.com` only |

It doesn't need permission to edit Workers, since the workflows never deploy them. Workers Builds deploys with a token of its own ([step 10](#10-connect-the-workers-to-the-repository)). Copy the token now; Cloudflare shows it only once.

The cache purge also needs the **zone ID**, which is hardcoded in all five workflows. If you recreated the zone or moved it to another account, the ID has changed: copy the new one from the zone's Overview page and replace `7ba55951cabeecf5f38d0c35762ea451` in `.github/workflows/`.

## 6. GitHub secrets

**Optional, for alerts:** create a bot by messaging [@BotFather](https://t.me/BotFather) on Telegram, which gives you the bot token. Send your bot any message, then open `https://api.telegram.org/bot<TOKEN>/getUpdates` in a browser: the number in `message.chat.id` is the chat ID. Without these two, the workflows still run, but nobody is told when one fails.

From anywhere in this repository, set each one; `gh` asks for the value:

```bash
gh secret set CLOUDFLARE_API_TOKEN
```

```bash
gh secret set CLOUDFLARE_ACCOUNT_ID
```

```bash
gh secret set TELEGRAM_BOT_TOKEN
```

```bash
gh secret set TELEGRAM_CHAT_ID
```

```bash
gh variable set BETA_OCCUPANCY_BACKEND_ENABLED --body false
```

Check the names with `gh secret list` and `gh variable list`. Or do the same on GitHub, under **Settings → Secrets and variables → Actions**; the last one goes in the **Variables** tab.

## 7. Fill the buckets

Run the workflows by hand once. These contact PoliMi's servers, so leave the `no_delay` option off.

Opening hours go first, because the occupancy fetch uses them to decide which days to skip:

```bash
gh workflow run fetch-opening-hours.yml --ref main
```

Wait for it to finish (`gh run watch`), then start the others:

```bash
gh workflow run fetch-occupancy.yml --ref main
```

```bash
gh workflow run fetch-graduation-sessions.yml --ref main
```

```bash
gh workflow run fetch-photos.yml --ref main
```

Occupancy takes about 3 minutes. The first photo run uploads every photo to both buckets, so expect it to take much longer than the usual 10 minutes.

"No previous run log found", "No previous occupancy found" and "No manifest in R2 yet" are normal on a first run.

**Open one run's "Purge API cache" step and look for `"success": true`.** A failed purge doesn't fail the job, so a wrong zone ID or a missing permission shows up only there.

## 8. Deploy the cron Worker

GitHub's own scheduler ran hours late, so this Worker starts the occupancy workflow instead. The other three workflows still use GitHub's `schedule:`.

### Create the GitHub token

On GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.

- **Resource owner:** `SummaCristian`
- **Repository access:** only `PoliAule-Backend`
- **Repository permissions:** **Actions → Read and write**
- **Expiration:** the default is 30 days. Pick a longer one and put the date in your calendar: **when this token expires, the hourly fetch stops.**

### Deploy

```bash
cd ../cron
```

```bash
npm run deploy
```

If this is the account's first Worker on `workers.dev`, wrangler asks you to choose a subdomain. Then set the token:

```bash
npx wrangler secret put GITHUB_TOKEN
```

Recommended, because it's the only alert you get if the GitHub token expires:

```bash
npx wrangler secret put TELEGRAM_BOT_TOKEN
```

```bash
npx wrangler secret put TELEGRAM_CHAT_ID
```

Optional, to start a fetch over HTTP. Use a long random value, such as the output of `openssl rand -hex 32`. Without it, the endpoint answers `403` to everyone.

```bash
npx wrangler secret put TRIGGER_SECRET
```

### Check

With `TRIGGER_SECRET` set, start a run using the URL the deploy printed:

```bash
curl -X POST -H "Authorization: Bearer <TRIGGER_SECRET>" https://poliaule-cron.<subdomain>.workers.dev/
```

It should answer `dispatched`, and a new run should appear in:

```bash
gh run list --workflow fetch-occupancy.yml --limit 3
```

Without it, wait for the next scheduled hour and run the same `gh` command. Cron triggers fire at 03:00 UTC and hourly from 05:00 to 19:00 UTC, and a new one can take up to 15 minutes to become active.

## 9. Final check

Each of these should answer `200`, on both `api` and `api-beta`:

```bash
for host in api api-beta; do for route in config classrooms opening-hours graduation-sessions occupations; do echo "$host/$route $(curl -s -o /dev/null -w '%{http_code}' https://$host.poliaule.com/v1/$route)"; done; done
```

Then:

- [ ] Both buckets have their lifecycle rules
- [ ] A "Purge API cache" step says `"success": true`
- [ ] A run started by the cron Worker finished successfully
- [ ] The Campus map loads on poliaule.com and beta.poliaule.com
- [ ] The GitHub token's expiry date is in your calendar

## 10. Connect the Workers to the repository

So that merging deploys them. For each Worker, in the dashboard: **Workers & Pages →** the Worker **→ Settings → Build → Connect**, and pick this repository. Cloudflare's GitHub app needs access to it; if it's not in the list, add it to the app's repository access on GitHub.

| Worker | Production branch | Path | Deploy command | Build watch path |
|---|---|---|---|---|
| `poliaule-api` | `main` | `workers/api` | `npx wrangler deploy` | `workers/api/*` |
| `poliaule-api-beta` | `beta` | `workers/api` | `npx wrangler deploy --env beta` | `workers/api/*` |
| `poliaule-cron` | `main` | `workers/cron` | `npx wrangler deploy` | `workers/cron/*` |

For all three:

- **Build command:** `npm run typecheck`, so a type error stops the deploy. Cloudflare installs the dependencies itself first.
- **Path** (under Advanced settings) must be the Worker's folder: at `/` there's no `package.json` or `wrangler.toml` and the build fails.
- **API token:** pick **Create new token** the first time and reuse it for the other two. Don't reuse another project's token: deleting it there would stop these deploys.
- **After connecting,** under **Settings → Build**: set the build watch path, so pushes that only touch scripts or docs don't redeploy, and turn off builds for non-production branches, so `dev` doesn't upload preview versions.

Connecting doesn't deploy anything; the next push that matches does. A push with no changed files (`git commit --allow-empty`) builds every connected Worker whatever the watch paths, which is a quick way to test the setup.

## The frontend

The web app lives in its own repository, [PoliAule](https://github.com/SummaCristian/PoliAule), deployed by Cloudflare Pages on every push: `main` to `poliaule.com`, `beta` to `beta.poliaule.com`, `dev` to `dev.poliaule.com`. Nothing here deploys it. It needs no secrets: it picks its API from the hostname (`api.poliaule.com` on poliaule.com, `api-beta.poliaule.com` elsewhere, unless its "Use Beta Backend" setting is off) and gets the Mapbox token from `/v1/config`.

## Day-to-day changes

| You changed | Do this |
|---|---|
| `workers/api` | Merge into `beta`, which deploys `poliaule-api-beta`; check beta, then merge into `main`, which deploys `poliaule-api` |
| `workers/cron`, including the schedule | Merge into `main`, which deploys `poliaule-cron` |
| `data/classrooms.json` | Merge into `beta`, check beta, then merge into `main`. Each push uploads that branch's copy to its bucket and purges the API's cache (Deploy Classrooms workflow), and `fetch.py` reads the copy on `main` |
| `scripts/fetch*.py` or a workflow | Merge to `main`. The cron Worker and GitHub's schedules run `main` only |

Each build's log is under the Worker's **Deployments** tab in the dashboard. To deploy by hand anyway, run `npm run deploy` (or `npm run deploy:beta`) in the Worker's folder. Deploying, by hand or by a build, keeps a Worker's secrets. Setting a secret takes effect immediately, with no deploy needed.

**To undo a Worker deploy,** run `npx wrangler rollback` in its folder (add `--env beta` for the beta API). This restores code only, not what's in R2, and the next push that changes the Worker deploys again: revert the commit too.

**To replace a secret,** create the new token, run the same `secret put` or `gh secret set` command again, check that a run works, and only then revoke the old one.

## When something breaks

| Symptom | Likely cause |
|---|---|
| Hourly runs stopped, no new runs on GitHub | The cron Worker's `GITHUB_TOKEN` expired. Run `npx wrangler tail` in `workers/cron` at the next hour: `401` means expired or wrong, `403` or `404` means missing permission or repository access |
| Opening hours, photos and graduation stopped, occupancy fine | GitHub turns off `schedule:` workflows in public repositories after 60 days without activity. Re-enable each with `gh workflow enable <file>` |
| Upload steps fail with an authentication error | `CLOUDFLARE_API_TOKEN` is expired, revoked or lacks R2 Edit, or `CLOUDFLARE_ACCOUNT_ID` is wrong |
| Uploads work but a changed photo still looks old | The purge failed; check the step's output. Photos are cached for 30 days, also in each visitor's browser, which a purge can't reach. JSON recovers by itself in 3 minutes |
| `/v1/config` answers `503` | `MAPBOX_TOKEN` isn't set on that environment |
| `/v1/config` is fine but the map is blank | The Mapbox token's URL restrictions don't include that site |
| An API route answers `404` | The file isn't in that environment's bucket: run its workflow (Deploy Classrooms for `classrooms.json`, on `beta` or `main`) |
| A merge didn't update a Worker | Its build was skipped (the push didn't change its watch path) or failed: look at the Worker's **Deployments** tab. A build that fails at once usually has the wrong path, or its API token was deleted |
| Deploy fails on the custom domain | There's already a DNS record for that hostname, or the zone is in another account |

`python scripts/read_logs.py`, from the repository root, prints a table of recent occupancy runs.

## Deploying under another domain or account

These values are hardcoded and need changing:

| Value | Where |
|---|---|
| API domains | `workers/api/wrangler.toml`, the purge URLs in all five workflows; in the PoliAule repository, `config.js`, `vite.config.js` (`API_HOSTS`), `index.html` (preconnect) and `scripts/build-beta.sh` |
| Site domains | Only in the PoliAule repository: `config.js` (`STABLE_HOSTNAMES`), `utils/env.js`, `index.html`, `public/_headers`, `public/robots.txt`, `public/sitemap.xml` |
| Zone ID | All five workflows |
| Bucket names | `workers/api/wrangler.toml`, `workers/api/seed-local-r2.sh`, all five workflows |
| GitHub owner and repository | `[vars]` in `workers/cron/wrangler.toml` |

In a fork, GitHub turns scheduled workflows off by default; enable them from the Actions tab.
