# Provenance: Louisiana 2026 Regular Session

This repo is the archive of one finished legislative session: **Louisiana 2026 Regular Session**
(OpenStates session id `2026`, 2026-03-09 to 2026-06-01). It holds only that session's folder:

    country:us/state:la/sessions/2026/

| | |
|---|---|
| Bills | 2,616 |
| Files | 27,555 |
| Bills with roll-call votes | 1,387 |
| OpenStates' count when copied | 2,616 (API 2026-11-28) |
| Copied from | [`govbot-history/la-legislation-data`](https://github.com/govbot-history/la-legislation-data) (until 2026-11-27: `govbot-data/la-legislation`) |
| Source commit | [`dd125a0bda900466a984e8b143245fec73edeb79`](https://github.com/govbot-history/la-legislation-data/tree/dd125a0bda900466a984e8b143245fec73edeb79) (2026-11-25T02:05:51-06:00) |
| Copied on | 2026-11-29 |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/la-legislation-scraper`](https://github.com/govbot-history/la-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/la-legislation-data.git src
    git -C src checkout dd125a0bda900466a984e8b143245fec73edeb79
    diff -r src/country:us/state:la/sessions/2026 country:us/state:la/sessions/2026   # no output: identical

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
