# Trade Huddle

[![CI](https://github.com/MarcosIvan/trade-huddle/actions/workflows/ci.yml/badge.svg)](https://github.com/MarcosIvan/trade-huddle/actions/workflows/ci.yml)
[![CodeQL](https://github.com/MarcosIvan/trade-huddle/actions/workflows/codeql.yml/badge.svg)](https://github.com/MarcosIvan/trade-huddle/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/MarcosIvan/trade-huddle/badge)](https://scorecard.dev/viewer/?uri=github.com/MarcosIvan/trade-huddle)

Trade ideas, a trade finder and a trade analyzer for **Sleeper redraft fantasy
football leagues**, and now **NBA points leagues** too.

**Use it:** open **https://marcosivan.github.io/trade-huddle/**, type your
Sleeper username and pick a league. No sign-up, no
download. Want to look around first? Open the
[demo league](https://marcosivan.github.io/trade-huddle/?demo) (fictional data).

For your league, Trade Huddle:

1. **Builds your team**: your current roster, arranged into the best starting
   lineup for your league's slots, plus a **"This week"** lineup that uses each
   player's opponent. In the NBA it lists every game left this week and builds
   the lineup on each player's best projected game, for lock-in scoring.
2. **Suggests three trades** that make _your_ team and the partner's team
   better, stay fair for both sides and keep both rosters' positions balanced.
3. **Finds deals around one player or a position** (trade finder): pick one
   of your players to sell, search by name for one on another team to get, or
   ask for a top player at a position (a top 10 RB, say), optionally offering
   one of yours, and see the best deals.
4. **Analyzes any trade you build**, player by player, with a fairness
   traffic light.
5. **Ranks each position's leaders** (Leaders tab): the league's top 30 at
   each position, free agents included, by trade value or by fantasy points
   this season.
6. **Works the waiver wire** (Free agency tab): every free agent in your
   league by position, with season stats or this week's projection, three
   pick ideas (add one free agent, drop one of your players) and a pick
   analyzer with the same indicators as the trade analyzer.
7. **Shows each player's latest news**: the newspaper icon beside a name
   opens the 5 most recent reports from Sleeper (practice, injuries, games).
8. **Opens a player card**: click a name to see his season totals, his
   rank in fantasy points at his position and overall, his season week by week,
   with fantasy points under your league's scoring, rushing and receiving
   (passing for QBs), his playing time (snap share in the NFL, minutes in
   the NBA), each number colored against what the position usually does,
   and every opponent, past and to come, marked from a great to a brutal
   matchup, as in the weekly lineup.
9. **Reports on the league's trades**: every completed trade this season,
   with who is ahead by value today and by points scored since.
10. **Maps the league**: every team's rank with its roster, its lineup and
    its starters and bench at each position (position needs), and each
    team's chances of making the playoffs, from the rest of the season
    simulated.

Every number is computed under **your league's own scoring rules**.

> Independent open-source project. Not affiliated with or endorsed by Sleeper.

---

## How it works

```
Every day at 08:00 UTC (GitHub Actions)             In the visitor's browser
───────────────────────────────────────             ─────────────────────────────
pipeline/ (Python)                                  web/ (Next.js static export)
  └─ Sleeper public API                               ├─ data/nfl/stats.json
       ├─ player directory                            ├─ Sleeper API (live):
       ├─ last season's totals, preseason             │    user → leagues → league,
       │  projections and draft ADP                   │    rosters, users, matchups, trades
       ├─ this season, week by week                   ├─ score games with the
       └─ schedule and weekly projections             │  league's scoring rules
          ↓                                           ├─ value players, build lineups
     web/public/data/nfl/stats.json ── deployed ──►   └─ search and rate trades
     (raw stats, no league data)       to GitHub Pages     (in a Web Worker)
```

- The daily job only builds a **league-independent** stats file.
- Everything league-specific runs in the browser, straight against Sleeper's
  public API, so rosters are always current. A **Refresh rosters** button
  re-reads them after a trade.
- There is no server, no database, no login and **no API key**.

## How value works

Two numbers matter, and the design decisions behind them are recorded in
[`docs/adr/`](docs/adr).

**Points per game (Pts/g)**: expected points per game from here on, under your
league's scoring. It starts from Sleeper's preseason projection (or last
season) and moves toward this season's games as they pile up: the prior keeps
`8 / (8 + games)` of the weight, so 73% after 3 games and 50% after 8. Part of
each game's points comes from the targets and carries behind them, so a lucky
touchdown counts less, and 30% comes from Sleeper's projection for his next
game when he is expected to play it. Calibrated with a backtest on 2024 and 2025
([ADR 0001](docs/adr/0001-value-model-calibration.md),
[ADR 0003](docs/adr/0003-market-prior.md),
[ADR 0011](docs/adr/0011-next-game-projection.md)).

**Trade value (1 to 40, one decimal)**: what a player is worth in a trade. It
combines several measures, each compared across the league
([ADR 0007](docs/adr/0007-composite-trade-value.md),
[ADR 0010](docs/adr/0010-market-calibrated-trade-value.md),
[ADR 0013](docs/adr/0013-trade-value-scale.md),
[ADR 0027](docs/adr/0027-mid-season-trade-value.md)):

| Part                                              | Weight |
| ------------------------------------------------- | ------ |
| Expected points per game                          | 30     |
| Points above a free agent (scarcity)              | 25     |
| Share of his NFL offense's targets and carries    | 15     |
| This season                                       | 10     |
| Draft market (ADP; fades as games are played)     | 10     |
| Last 3 games                                      | 5      |
| Proven base (preseason projection or last season) | 5      |

In the NBA the same recipe applies without the usage measure (its weight goes
to expected points and scarcity), with the **last 12 games** as recent form and
a market discount for centers the draft market rates low
([ADR 0020](docs/adr/0020-nba-model-and-sport-per-league.md)).

Scarce positions are scaled up (running backs, and quarterbacks in superflex),
injured players keep part of their value (a player out this week keeps 88%,
doubtful 92%, as trade markets price them), and nobody goes below 1. A player
out long term (IR, PUP) is judged on last season rather than on a preseason
projection that already left out the games he misses, so his absence is
discounted once. Values sit on a curve that keeps lesser players closer to the
top, as trade markets do: a player worth a quarter of the best player's raw
value shows about a third of 40. A star
(drafted in the top 60) off to a slow start keeps part of the value of his
draft rank at his position, half of it after 3 games and less after that. The
weights were calibrated against a market of real trade values, and checked
again at mid-season
([ADR 0035](docs/adr/0035-trade-value-closer-to-the-market.md)). A rookie is
judged on his own games sooner than a veteran. The **Player Score** (0-100,
next to each name) adds how important the player is to his fantasy team.

**Fairness** compares trade value on each side. With as many players on each
side, every player counts in full; in an uneven trade (2-for-1, 3-for-2) the
extra players on the bigger side (its lesser ones) count 30%, so two good
players do not add up to a star.
Green is fair (90% or more), yellow could work (75-89%), red means don't.

## Trade ideas and the trade finder

A deal is suggested only if:

- **both teams get better**: starters plus bench depth (20% of what the best
  backup at each position scores above a free agent); starters may dip at most
  0.5 pts/game, and only when depth makes up for it;
- it is **at least 85% fair** and never costs you more than 10% of the trade
  value you send;
- **positions stay sound on both rosters**: every position you send comes
  back in the deal or is covered by a spare you already have, nobody is left
  short of starters, and nobody piles up a position (no third QB in a one-QB
  league). Kickers and defenses are not traded.
- it **keeps your roster balanced**: no position drops further below, or
  climbs further above, a balanced roster of your league's size (all spots but
  kickers, defenses and IR; 13 in a 15-spot league: 2 QB, 4 RB, 5 WR and 2 TE
  with one flex, and in superflex one more QB and one fewer WR). Players in
  your league's IR spots don't count, as Sleeper lists them.
- a team sending a **starter** at a position it gets nobody back at keeps a
  **starter-level** player there (as good as the league's last starter at that
  position).

Deals are always **even**, so nobody needs a free agent to fill a spot:

- **2-for-2**, the usual real trade and the first choice: you give some value
  at one position and get about as much at another (high RB + low TE for high
  TE + low RB, or two good players for a star and a lesser bench player that
  balances the values);
- **1-for-1** at different positions (never RB for RB), with trade values
  within 90% of each other.

Two players of alike value at the same positions for two others are left
out. A roster with many good players leans to packing them into stars; one
with few leans to turning a star into more good players. That is a
preference in the ranking, not a rule.

Trade ideas show **three** deals: fair first, then 2-for-2 before 1-for-1,
then those where your starters gain more than the partner's, then those in
your roster's lean, then the best matches (each side getting the best player
at a position where it is weak). The last card goes to the best fair 1-for-1
when the other two are 2-for-2 and one passes every rule. When fewer than
three deals pass, the nearest ones fill the list
([ADR 0014](docs/adr/0014-even-trade-ideas.md)). Each card says in one line why the deal
helps: where each team climbs among the league's teams, at a position or in
starting lineups, and what it costs you
([ADR 0038](docs/adr/0038-why-each-trade-idea-helps.md)). The **trade finder** applies the same rules, shapes and
ranking around one player and also always shows three deals, starring every
true match ([ADR 0008](docs/adr/0008-trade-finder.md)). Asked for a position,
it only builds 2-for-2 deals that bring you a player in the chosen tier
([ADR 0025](docs/adr/0025-finder-by-position-and-leaders.md)).
The **trade analyzer** shows any deal in one card: fairness on top, then what
you send and what you receive, each with what it gains or loses in trade
value, points per game and the last 3 games (received minus sent). Each
player also shows his bye week and how easy his schedule is for the rest of
the regular season and for the league's playoff weeks, ranked among every
team's and colored green (easier) to red (harder). The schedule is only
information: it never changes trade value or fairness
([ADR 0026](docs/adr/0026-schedule-in-the-analyzer.md)).
**Pick ideas** follow the same value-first rule: only free agents worth more
than the player dropped, green when the move gains at least 1 point of trade
value without weakening your starters or bench, never piling up a position
(no third QB for a receiver); each idea adds and drops someone different. The **pick analyzer** shows any add/drop
with the trade analyzer's indicators
([ADR 0029](docs/adr/0029-free-agency-tab.md)).

## For developers

How the pieces fit together: [docs/architecture.md](docs/architecture.md).
Why the model works the way it does: [decision records](docs/adr/README.md).
Want to help? See [CONTRIBUTING.md](CONTRIBUTING.md).

### Run it locally

Requirements: Python 3.12 and Node 22.

```bash
# 1. Build the stats file (writes web/public/data/nfl/stats.json)
python -m venv .venv
.venv/bin/pip install --require-hashes -r pipeline/requirements.txt
.venv/bin/pip install --no-deps -e pipeline
.venv/bin/python -m trade_huddle_data build

# 2. Run the site
cd web
npm ci
npm run dev                       # http://localhost:3000
```

The demo league works without the stats build: open
`http://localhost:3000/?demo`. To regenerate it: `python tools/make_demo.py`.

Checks, from `web/`: `npm run lint`, `npm run typecheck`, `npm test`,
`npm run format:check`, `npm run build` (which also adds the Content
Security Policy to every page, see
[ADR 0009](docs/adr/0009-content-security-policy.md)). End-to-end tests run
Playwright against that build, served like GitHub Pages, with Sleeper's API
mocked (hostile names included); each test fails on any CSP violation or page
error, and axe checks WCAG 2.1 AA in both themes:

```bash
npx playwright install chromium   # once
NEXT_PUBLIC_BASE_PATH=/trade-huddle npm run build
NEXT_PUBLIC_BASE_PATH=/trade-huddle npm run test:e2e
```

The value model's backtests run with
`npm run backtest` (and `backtest:scarcity`, `backtest:teammates`,
`backtest:weekly`, `backtest:schedule`, `backtest:matchups`) after building the past seasons they use with
`python -m trade_huddle_data build --season 2024` (and `2025`). The NBA's runs
with `npm run backtest:nba`, on seasons built with `--sport nba`
([ADR 0022](docs/adr/0022-nba-calibration.md)). The pipeline's own checks
are in [`pipeline/README.md`](pipeline/README.md). The **CI** workflow
([`ci.yml`](.github/workflows/ci.yml)) runs all of them (except the
backtests), plus
`npm audit --omit=dev --audit-level=high` (blocking; dev tools only warn,
see [ADR 0016](docs/adr/0016-npm-audit-production-only.md)) and a gitleaks scan of the git history for
secrets, on every pull request and every push to `main`. To check for
secrets before each commit too: `pip install pre-commit && pre-commit install`
(see [`.pre-commit-config.yaml`](.pre-commit-config.yaml)).

### Deploy your own copy

Not needed to use the site. If you want your own:

1. Fork the repository.
2. _Settings → Pages → Build and deployment → Source:_ **GitHub Actions**.
3. _Actions → Build and deploy → Run workflow_. After that it runs every day
   (GitHub may start it hours late) and on every push to `main`, which keeps
   the published data. To build at a fixed time, call the dispatch API from an
   outside scheduler ([ADR 0044](docs/adr/0044-daily-build-on-time.md)).
4. Open `https://<your-user>.github.io/<repo-name>/`.
5. Optional, to show up on Google: add the site to
   [Google Search Console](https://search.google.com/search-console) as a
   _URL prefix_ property, choose the **HTML tag** method and copy only the
   `content` value into a repository variable named
   `GOOGLE_SITE_VERIFICATION` (_Settings → Secrets and variables → Actions →
   Variables_). Run the workflow again, verify, then submit `sitemap.xml`.

The canonical link, link previews and `sitemap.xml` use the address GitHub
Pages reports, so a fork or a custom domain needs no code change.

The workflow needs no secrets.

### Optional: export to Google Sheets

`tools/sheets_export.py` writes a league's weekly stats and a per-player
summary to a Google Sheet. The website does not need it.

1. In Google Cloud, enable the **Google Sheets API** and **Google Drive API**,
   create a **service account**, and download its JSON key.
2. Save the key next to the project as `google-service-account.json`.
   It is git-ignored. **Never commit it.**
3. Share your sheet with the service account's `client_email` as an Editor.
4. Run (see [`.env.example`](.env.example)):

```bash
pip install -r tools/requirements-sheets.txt
export SLEEPER_LEAGUE_ID=your_league_id
export SPREADSHEET_ID=your_sheet_id
python tools/sheets_export.py
```

On Windows PowerShell use `$env:SLEEPER_LEAGUE_ID="..."` instead of `export`.

## Security

This repository is public on purpose, so it is built to contain nothing
sensitive. Details in [SECURITY.md](SECURITY.md).

## Limitations

- Built for **redraft** leagues. Dynasty and keeper leagues work, but age,
  future outlook and draft picks are ignored (the site shows a notice).
- **IDP** positions are not valued yet.
- Trade value weights are product choices checked against the market and real
  examples; only the points-per-game model is backtested.

## Project layout

```
web/                       the website (Next.js, React, TypeScript; static export)
  src/lib/model/           value model, lineups, trade search (plain TypeScript, tested)
  src/components/          React components
  scripts/backtest/        backtests of the value model
pipeline/                  stats builder (Python package, run by GitHub Actions)
tools/                     demo league generator, optional Google Sheets export
docs/architecture.md       how the site, the model and the pipeline fit together
docs/adr/                  architecture decision records
docs/                      the original prototype (HTML/CSS/JS), kept as reference
.github/workflows/         CI, deploy, CodeQL and Scorecard workflows
```

## License

[MIT](LICENSE)
