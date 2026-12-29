# Charts

Every chart has its own folder with one JSON file per week. `metadata_billboard.json` lists the charts.

## Fields of a chart in `metadata_billboard.json`

| Field | Meaning |
|---|---|
| `name` | Name of the chart, the same as in the M14N database |
| `folder` | Folder with the files of this chart |
| `prefix` | Start of every file name. The date follows, for example `hot100-2026-12-26.json` |
| `size` | Number of places on the chart. The points depend on it |
| `start_date` | First week of the chart. The files can start later, for example for Summer Songs |
| `end_date` | Last week. Only for charts that ended |
| `weight` | How much the chart counts in the overall rankings. Required |

## Points and weight

A song earns points for every week on a chart: ((`size` + 1 - place) × `weight`)².

The Global 200 has the weight 1 and all other charts have 2. The Global 200 has twice as many places as the Hot 100, so with these weights a number 1 earns the same on both charts.

## Before adding a field

Some tools in `adjorno/m14n` stop at a field they do not know. Add it to both `BBChartMetadata` classes there first.
