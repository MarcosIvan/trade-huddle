# Architecture decision records

Each record explains one decision about the value model or the site: the
problem, the options considered, what was chosen and how it was checked.
New decisions get the next number; an old record is not rewritten when a
later one changes it, the later one says what it replaces.

| #                                                     | Decision                                                                |
| ----------------------------------------------------- | ----------------------------------------------------------------------- |
| [0001](0001-value-model-calibration.md)               | Calibrate the value model with a backtest                               |
| [0002](0002-positional-scarcity.md)                   | Trade value as the headline number, with bench depth for scarcity       |
| [0003](0003-market-prior.md)                          | Use Sleeper's preseason projection as the prior                         |
| [0004](0004-teammate-returns.md)                      | Teammates returning from injury (tested, not enabled)                   |
| [0005](0005-weekly-lineup.md)                         | Weekly lineup from Sleeper's weekly projection and our value            |
| [0006](0006-player-score-and-fair-trades.md)          | Player Score, fair-trade traffic light and match-based trade ideas      |
| [0007](0007-composite-trade-value.md)                 | Composite trade value, value-first and position-balanced trade ideas    |
| [0008](0008-trade-finder.md)                          | Trade finder, refills and bench depth                                   |
| [0009](0009-content-security-policy.md)               | Content Security Policy by hash, in a meta tag                          |
| [0010](0010-market-calibrated-trade-value.md)         | Trade value calibrated against the market, with a reputation lift       |
| [0011](0011-next-game-projection.md)                  | Sleeper's next-game projection in the expected points                   |
| [0012](0012-player-news.md)                           | Player news from Sleeper, fetched when asked                            |
| [0013](0013-trade-value-scale.md)                     | A flatter trade value scale, one injury discount and Sleeper's IR spots |
| [0014](0014-even-trade-ideas.md)                      | Even trade ideas, no free agents and no ideal roster setting            |
| [0015](0015-player-card.md)                           | Player card with the season week by week and every matchup rated        |
| [0016](0016-npm-audit-production-only.md)             | npm audit blocks on production dependencies only                        |
| [0017](0017-dependabot-monthly-groups.md)             | Dependabot: monthly, grouped updates; security fixes right away         |
| [0018](0018-front-components.md)                      | Shared front components, logic in the model                             |
| [0019](0019-nba-data-by-game-day.md)                  | NBA stats kept by game day                                              |
| [0020](0020-nba-model-and-sport-per-league.md)        | NBA model, and the sport chosen by the league                           |
| [0021](0021-nba-weekly-lineup.md)                     | NBA weekly lineup: every game left, best game counts                    |
| [0022](0022-nba-calibration.md)                       | NBA calibration: a lighter prior and durability in trade value          |
| [0023](0023-roles-and-season-ending-injuries.md)      | Roles from the depth chart, and season-ending injuries                  |
| [0024](0024-no-qb-trade-ideas-and-lineup-warnings.md) | No QBs in one-QB trade ideas; only lineup warnings in the analyzer      |
| [0025](0025-finder-by-position-and-leaders.md)        | Trade finder by position, player search, and position leaders           |
| [0026](0026-schedule-in-the-analyzer.md)              | Bye week and schedule strength in the trade analyzer                    |
| [0027](0027-mid-season-trade-value.md)                | Mid-season trade value recalibration                                    |
| [0028](0028-new-starters-from-the-projection.md)      | New starters seen in the next game's projection                         |
| [0029](0029-free-agency-tab.md)                       | Free agency tab: free agent list, pick ideas and pick analyzer          |
| [0030](0030-nba-trade-value-early-season.md)          | NBA trade value against the early-season market                         |
| [0031](0031-even-trades-count-in-full.md)             | Even trades count every player in full                                  |
| [0032](0032-hot-stretch-is-not-a-new-job.md)          | A hot stretch is not a new job                                          |
| [0033](0033-extra-players-count-30-percent.md)        | Extra players in an uneven trade count 30%                              |
| [0034](0034-matchup-shrink-and-defense-schedule.md)   | Steadier matchup factors, and team defenses valued with their schedule  |
| [0035](0035-trade-value-closer-to-the-market.md)      | Trade value closer to the market: shorter reputation, players out       |
| [0036](0036-matchup-labels-by-rank.md)                | Matchup labels by rank                                                  |
| [0037](0037-matchup-labels-in-five-levels.md)         | Matchup labels in five levels                                           |
| [0038](0038-why-each-trade-idea-helps.md)             | Why each trade idea helps, in one line                                  |
| [0043](0043-dependency-cooldown.md)                   | Dependency updates wait 14 days after release                           |
| [0044](0044-daily-build-on-time.md)                   | The daily build starts at 05:00 in Brasília; values change only then    |

How the pieces fit together: [architecture.md](../architecture.md).
