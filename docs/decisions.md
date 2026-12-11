# Decisions

Each decision gets the next D-number: the decision, its status and date, and the reasons. Update the docs it affects in the same change.

**D1. parlament.mt is reached through a Cloudflare fetch Worker, with our own user-agent.** _Accepted, 6 Oct 2026._
- **Why:** it is more reliable from GitHub's runners, and every request says who is asking.
- **How:** `fetch/worker.js`, started by the workflows as a preview (nothing deployed), with `PARLAMENT_VIA` pointing the app at it (`fetch/README.md`). `parlament/cache.py` uses plain `requests`, waits 2 s between requests, and stops a run's requests at the first 403.

**D2. The fetch Worker runs on the route `cf.podcast.mt/*`, so its requests name the project's domain.** _Accepted, 6 Oct 2026._
- **Why:** Cloudflare marks each request a Worker makes with the domain it runs on; the route makes that `podcast.mt`.
- **How:** the `routes` entry in `fetch/wrangler.jsonc`, on a DNS record that serves nothing.

**D3. Every Pages run re-enables its own workflow, so the nightly schedule keeps running.** _Accepted, 7 Oct 2026._
- **Why:** GitHub turns off scheduled workflows in a public repository after 60 days without activity, and the nightly run never commits.
- **How:** the last step of `pages.yml` calls the API's "enable workflow", which resets the count; the workflow's token has `actions: write` for it.


**D4. A refusal says which Cloudflare colo served it.** _Accepted, 8 Oct 2026._
- **Why:** a 403 from parlament.mt came without a hint of where the request was made from, so there was no way to see whether refusals follow particular edge locations.
- **How:** the Worker adds `x-fetch-colo` (its own colo) and `x-fetch-ray` (parlament.mt's `cf-ray`) to the pages it passes through, and the same two values to a HEAD's JSON; at the first 403 `parlament/cache.py` prints `Worker colo <colo>, cf-ray <ray>` (`unknown` if absent). Without the Worker, nothing is added.

**D5. Every run ends with a line saying which colos served its requests.** _Accepted, 8 Oct 2026._
- **Why:** D4 names the colo only at a refusal, leaving nothing to compare it with.
- **How:** `parlament/cache.py` counts the colo of every request made through the Worker; `python -m parlament` prints `colos: ARN 11, FRA 2` when it ends, also after an error. Nothing is kept between runs.

**D6. Pages builds and deploys in separate jobs.** _Accepted, 11 Dec 2026._
- **Why:** on 11 Dec `deploy-pages` ran one second after the upload and found no artifact; re-running the whole run then left two `github-pages` artifacts, which it also rejects.
- **How:** `pages.yml` has a `build` job (run, upload, keep-alive of D3) and a `deploy` job; a failed deploy is re-run alone with the artifact kept.

**D7. Workflows use the current major of each GitHub Action.** _Accepted, 11 Dec 2026._
- **Why:** the older majors ran with Node 20 deprecation warnings.
- **How:** `checkout@v7`, `setup-python@v7`, `configure-pages@v6`, `upload-pages-artifact@v5`, `deploy-pages@v5`, `upload-artifact@v7` in all three workflows.
