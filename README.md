# Raphinha vs. Lamine Yamal — 2026/27

A sourced R Markdown comparison of Barcelona's two wingers. Data cover matches
through **November 22, 2026**, collected **November 23, 2026**. This is an
incomplete-season snapshot.

## Start in RStudio

1. Extract the entire ZIP into a folder.
2. Open `Raphinha_Yamal.Rproj`, then `analysis.Rmd`.
3. Install the packages once in the R console:

```r
install.packages(c("rmarkdown", "knitr", "dplyr", "tidyr", "readr", "ggplot2"))
```

4. Click **Knit → Knit to HTML**. The CSVs and Rmd are in the same folder;
   no absolute file path is needed.

The included HTML is a rendered preview. Knitting reads the frozen local CSVs,
creates `derived_laliga_metrics.csv`, and saves all six charts to `figures/` in
PNG and PDF formats. It does not refresh the websites.

## What is actually collected

| File | Contents |
|:--|:--|
| `laliga_player_totals.csv` | Two observed player-season rows; FotMob totals and advanced statistics. |
| `ucl_player_totals.csv` | Two observed player-season rows; UEFA official statistics. |
| `opta_basic_crosscheck.csv` | Four player-competition rows crosschecking appearances, minutes, goals, and assists. |
| `barcelona_results.csv` | 17 official results: 13 La Liga and four Champions League matches. |
| `source_audit.csv` | Observed discrepancies and the source-selection decisions. |
| `player_match_template.csv` | 34 scaffold rows to fill later; player statistics are uncollected blanks, not observations. |
| `DATA_DICTIONARY.md` | Field definitions, provenance, and limitations. |

## Analysis sequence

1. Separate **better performance** from **importance to the team**.
2. Compare raw goals, assists, and minutes, then rates per 90.
3. Show the penalty adjustment explicitly.
4. Compare scoring opportunities (npxG), creation (xA and chances), ball use,
   and a limited set of defensive actions. Keep the components visible.
5. Repeat the core attacking comparison in the Champions League separately.
6. Collect complete match and substitution-stint data before testing team
   dependence, consistency, uncertainty, or performance against strong opponents.

The current evidence favors Raphinha as a scorer and Yamal as a creator. Their
non-penalty goals plus assists per 90 are almost equal. Team dependence remains
unresolved; the current tables cannot estimate a causal absence effect.

## Updating the season

Update both player pages with the same competition, season, and last match.
Use FotMob's **Season performance → Total** fields for league metrics, rather
than mixing its shot-map widgets, leaderboards, and season table. Reconcile
basic counts with Opta Analyst and official league leaderboards. Record changes
in `source_audit.csv` and update the report parameters and narrative. Do not
replace missing fields with zero. This project deliberately uses a manual
snapshot rather than an automated scraping workflow.

Do not treat multiple public publications as independent feeds, do not pool
competitions without showing their separate results, and do not count related
metrics as independent votes for the better player.
