# ADR 0044: The daily build starts at 05:00 in Brasília, and the values change only then

- Status: accepted
- Date: 2026-11-30

## Context

The daily build used GitHub's `schedule` trigger. GitHub starts scheduled runs
whenever it has room, not at the time asked. Moving the cron off the hour and
earlier (`17 9`, then `17 5`) did not help: over three weeks, the runs set for
05:17 UTC started between 12:00 and 16:00 UTC, 7 to 10 hours late. That is
mid-morning in Brasília, while people use the site, so trade values changed in
the middle of a negotiation as soon as someone reloaded the page.

Pushes to `main` caused the same problem: each merge rebuilt the stats files
from Sleeper, so values also changed whenever a pull request was merged.

## Decision

- **The daily build is started from outside GitHub.** A scheduler
  ([cron-job.org](https://cron-job.org)) calls the `workflow_dispatch` API
  every day at 05:00 `America/Sao_Paulo` (08:00 UTC). GitHub starts dispatched
  runs within seconds. At 05:00 the late NBA games have ended too.
- **The `schedule` trigger stays as a fallback.** A `plan` job first looks for a
  successful `workflow_dispatch` run created since 08:00 UTC that day. If there
  is one, the run stops there. If not, the scheduler failed, so the run builds
  and deploys anyway, even when GitHub starts it late, and leaves a warning on
  the run.
- **A push reuses the published data.** It downloads the `stats.json` files
  already on GitHub Pages and only rebuilds the site, so merged code goes live
  without changing any value. If the files can't be downloaded (a new copy of
  the site), it builds them.
- Manual runs (_Actions → Build and deploy → Run workflow_) always build fresh
  data.

The scheduler holds a fine-grained personal access token, limited to this
repository, with only **Actions: read and write**. That is enough to start a
workflow and nothing else. The workflow itself still needs no secrets.

### Scheduler settings

- URL: `https://api.github.com/repos/<owner>/<repo>/actions/workflows/deploy.yml/dispatches`
- Method: `POST`, body `{"ref":"main"}`
- Headers: `Accept: application/vnd.github+json`,
  `Authorization: Bearer <token>`, `X-GitHub-Api-Version: 2022-11-28`,
  `Content-Type: application/json`
- Schedule: every day at 05:00, time zone `America/Sao_Paulo`
- Success is HTTP `204`. Turn on the scheduler's failure email.

## Consequences

- The values change once a day, at about 05:05 in Brasília, or when someone
  runs the workflow by hand.
- When the token expires, the dispatch fails with `401`. The fallback still
  builds that day (late), and the run shows the warning. Renew the token in
  the scheduler before it expires.
- A fix to the data pipeline merged during the day only changes the data the
  next morning. Run the workflow by hand to ship it sooner.
- A fork without its own scheduler keeps working on the fallback alone, with
  GitHub's delay.
