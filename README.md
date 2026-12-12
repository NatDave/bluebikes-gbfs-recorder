# Bluebikes GBFS recorder

Saves the Bluebikes station status feed every 15 minutes, so there is a record of how many
classic bikes, e-bikes and empty docks each station had over time. Bluebikes only publishes
this feed live; there is no official history.

Started 2026-11-03 for the PPUA 5263 final project (where Bluebikes e-bike riding grew, and
whether e-bike supply explains it).

## What gets saved

| Path | What | How often |
|---|---|---|
| `data/status/YYYY/MM/DD/status_YYYYMMDDTHHMMZ.csv.gz` | one row per station: bikes, e-bikes, disabled bikes, docks, renting/returning flags | every run |
| `data/station_information/YYYY-MM-DD.json.gz` | station names, locations, capacity, IDs | once a day |
| `data/system_pricing_plans/YYYY-MM-DD.json.gz` | prices as published in the feed | once a day |

Times are UTC. `fetched_utc` is when the snapshot was taken; `feed_last_updated` is the
feed's own Unix timestamp. `station_id` is the feed's own ID; to match the trip files, join to
`station_information`, whose `short_name` is the trip-file station ID (e.g. `L32004`).

Source: https://gbfs.bluebikes.com/gbfs/gbfs.json (station status:
https://gbfs.lyft.com/gbfs/1.1/bos/en/station_status.json).

## Data license

The feed data belongs to Bluebikes and is covered by the Bluebikes Data License Agreement
(https://bluebikes.com/data-license-agreement). It is recorded here for research use. Anyone
reusing it should get it from the official feed under that agreement.

## Notes

- Schedule: from November 3 to December 12, 2026 the workflow ran once per scheduled
  firing, and GitHub fired the `*/15` schedule only 118 times in 39 days (3.2% of the
  3,744 planned snapshots). Since December 12 each run loops, taking a snapshot every
  15 minutes for up to 5.5 hours, and a `*/30` schedule keeps the next run queued, so
  coverage no longer depends on how often GitHub fires the schedule.
- The repo is public, so Actions minutes are free. At 15 minutes the data grows by about
  45 MB a month; a shorter interval would push the repo past GitHub's comfortable size
  (about 1 GB) within the year.
- To stop recording: Actions tab, "Record Bluebikes station status", Disable workflow.
- Run once by hand: Actions tab, Run workflow (or `gh workflow run record.yml`).
- Get the data locally: `git pull`, then read the CSVs with pandas (`pd.read_csv(path)`
  handles `.gz`).
