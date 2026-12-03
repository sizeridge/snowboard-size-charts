# Snowboard size charts compared (Jones, REI, Tactics)

Three published snowboard size charts, read on 2 December 2026 and lined up by rider weight, so you can see where they agree and where they split.

Interactive version with the chart and notes: https://sizeridge.com/snowboard-size-chart-comparison/
Snowboard size calculator built on the same data: https://sizeridge.com/snowboard-size-calculator/

## File

`snowboard-size-charts.csv`, one row per rider weight from 100 to 210 lb (the first line is a comment with the source and date).

| Column | Meaning |
|---|---|
| `weight_lb`, `weight_kg` | Rider weight |
| `jones_min_cm`, `jones_max_cm` | Jones Snowboards recommended length range |
| `rei_min_cm`, `rei_max_cm` | REI recommended length range. An empty max means REI prints "160+" (and up) |
| `tactics_all_mountain_cm` | Tactics all-mountain length (Tactics gives one length, not a range) |
| `midpoint_spread_cm` | Gap between the middle of each chart's range. An open "and up" range counts at its lower bound |

Each chart uses overlapping weight bands; for each weight we took the band whose middle is closest.

## What it shows

- The gap between charts stays under 4 cm at 140–160 lb and 180–190 lb, and reaches 6.5 cm at 170 lb.
- They split for light riders: at 110 lb the gap is 12.5 cm, because REI's chart runs shorter below about 140 lb.
- REI stops at "160+" from 180 lb upward; Jones keeps climbing.

## Sources

- Jones Snowboards, [What Size Snowboard Do I Need? Size Calculator + Charts](https://www.jonessnowboards.com/pages/a-guide-on-how-to-find-your-perfect-snowboard-size) (last updated September 2026)
- REI Co-op, [How to Choose a Snowboard, Expert Advice](https://www.rei.com/learn/expert-advice/snowboard.html) (read December 2026)
- Tactics, [How to Buy a Snowboard: Choosing a Snowboard Size & Style](https://www.tactics.com/info/snowboard-size-chart-and-buying-guide) (read December 2026)

The size figures belong to their publishers; check the maker's own chart for the exact board model before buying.

## License

The compilation is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reuse it freely with a link to https://sizeridge.com/snowboard-size-chart-comparison/
