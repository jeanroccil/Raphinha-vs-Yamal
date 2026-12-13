# Data dictionary and provenance

Collected November 23, 2026, with matches through November 22, 2026.

## League player totals

Unit of observation: **one player, one club, one competition, one season-to-date
snapshot**. Both rows use FotMob's LaLiga 2026/2027 player-page **Season
performance → Total** section; header appearances/starts/minutes identify
exposure. Values are manually transcribed from displayed pages, not an API
export. Basic exposure and output counts agree with Opta Analyst.

| Field | Unit / definition |
|:--|:--|
| `player`, `club`, `season`, `competition` | Snapshot identifiers. Season is 2026/2027; competition is La Liga. |
| `through_date` | Latest included completed match, November 22. |
| `retrieved_date` | Collection date, November 23; not proof that every website widget shares the same update time. |
| `provider`, `source_url`, `collection_method` | Publication, live source page, and collection route. |
| `appearances`, `starts` | Matches played and matches started; count. |
| `minutes` | Displayed season playing minutes. Use this provider's denominator with its counts. |
| `goals`, `assists` | Goals and conventional credited assists; counts, not fantasy assists. |
| `penalty_goals` | Penalty goals scored, not penalties attempted or won. |
| `xg` | FotMob Season performance Expected goals, in expected goals. |
| `npxg` | FotMob Season performance Non-penalty xG, in expected goals. Includes non-penalty set pieces. |
| `xa` | FotMob Expected assists (xA), in expected assists; retain native label and do not substitute xAG. |
| `shots`, `shots_on_target` | Provider's displayed totals; counts. Shots include blocked attempts. |
| `chances_created` | Provider's Chances created, count. In Opta definitions this includes assists and key passes; not a third independent contribution on top of both. |
| `big_chances_created` | Provider's Big chances created, count; a subset/aspect of creation, not independent of xA or chances. |
| `successful_dribbles` | Successful dribbles, count; does not measure every progressive carry. |
| `line_breaking_passes` | Provider's Line-breaking passes, count; not interchangeable with progressive passes. |
| `touches_opposition_box` | Touches in opposition box, count. |
| `tackles`, `interceptions`, `recoveries` | Provider's displayed event counts. These do not fully capture defensive positioning or pressing. |
| `possession_won_final_third` | Provider's Possession won final 3rd, count; a limited high-recovery measure. |

League sources:

- [Raphinha, FotMob](https://www.fotmob.com/players/696679/raphinha)
- [Lamine Yamal, FotMob](https://www.fotmob.com/players/1467236/lamine-yamal)
- [Raphinha, Opta Analyst](https://theanalyst.com/players/1383/raphinha)
- [Lamine Yamal, Opta Analyst](https://theanalyst.com/players/1403/lamine-yamal)
- [Official La Liga scoring crosscheck](https://www.laliga.com/en-US/stats/laliga-easports/scorers/team/fc-barcelona)
- [Official La Liga assist crosscheck](https://www.laliga.com/en-US/stats/laliga-easports/assists)

## Champions League totals

Unit: one player-season-competition snapshot from UEFA's official statistics.
`total_attempts` is UEFA's native attempt count; do not silently merge it with a
different provider's shot field. `distance_km` is UEFA's displayed distance
covered in kilometers; it is not an intensity, sprint, or pressing metric.
`penalty_goals` is UEFA Penalties scored. Exposure and goals/assists agree with
Opta Analyst. No UEFA xG/xA data were collected here.

- [Raphinha, UEFA](https://www.uefa.com/uefachampionsleague/clubs/players/250112880--raphinha/statistics/)
- [Lamine Yamal, UEFA](https://www.uefa.com/uefachampionsleague/clubs/players/250176450--lamine-yamal/statistics/)

## Team results

Unit: one Barcelona competitive fixture. `barcelona_goals` and `opponent_goals`
always describe Barcelona's perspective, regardless of venue. `venue` is
Home/Away for Barcelona. `match_id` is a project identifier built from the date
and competition, not the provider's match ID. Seventeen fixtures cover all
13 league matches and four Champions League matches displayed by the official
club results page through the cutoff. Friendlies and Joan Gamper are excluded.

- [Official FC Barcelona results](https://www.fcbarcelona.com/en/football/first-team/results)

## Match template

Unit: one player-fixture scaffold row. There are two rows for each of the
17 collected fixtures. Context fields come from the fixture table; every
player-stat cell is **uncollected** and empty. `verification_status` starts as
`not_collected`. Fill only verified observations; a confirmed absence has zero
minutes, whereas missing information remains NA. A player's absence is not a
zero per-90 rate. Use NA for an undefined rate with zero minutes.

`started` should be 1 for a verified start and 0 otherwise. Match `source_url`
must identify the evidence for that player-fixture row. This template has no
shot coordinates or substitution-stint information and cannot estimate on/off
team effects without additional tables.

## Derived metrics

All count rates equal `90 * sum(count) / sum(minutes)` within the same
competition and provider. `non_penalty_goals = goals - penalty_goals`;
`np_goals_assists = non_penalty_goals + assists`; `npxg_xa = npxg + xa`.
These attacking sums are individual summaries, not distinct goals for the team.
`nominal_minutes_share` divides player minutes by 13 x 90 and excludes added
time; it is an availability description, not replacement value.

## Audit and limitations

`source_audit.csv` records observed alternatives, chosen values, and decisions.
The differences do not establish why publishers disagree. In particular:

- Official La Liga profile widgets show different match/minute coverage from
  current leaderboards, so the profiles are excluded from rate calculations.
- FBref's indexed minute totals differ, and its live pages could not be
  retrieved. No FBref values enter the analysis tables.
- FotMob's Yamal shot map shows 9.34 xG while its season-performance total
  shows 9.35. The latter is retained consistently; no values are averaged.
- Understat's 2026 Barcelona URL returned an error page. No Understat values
  enter the tables, and no previous season is substituted.

Sources are live pages and may change. This is a documented, frozen snapshot,
not a claim of a permanent downloadable historical edition. These publications
may share underlying feeds, so agreement is not multiple independent samples.
All comparisons are descriptive. Public totals omit important tactical and
off-ball contributions, and season-level rows cannot supply match-level
uncertainty or a causal absence effect.

Definitions: [FotMob FAQ](https://www.fotmob.com/faq),
[Opta event definitions](https://www.statsperform.com/opta-event-definitions/).
