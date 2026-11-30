# KSKKPL · Lawn Bowls Championship

Static lawn bowls tournament webapp with English navigation, fixtures, results, group standings and team profiles.

Live website: https://khan7-gif.github.io/kskkpl/

## Navigation

- **Overview:** tournament progress and group summaries.
- **Schedule:** fixtures, filters and the knockout bracket.
- **Results:** completed matches, newest first, with stage filters and end-by-end Remarks.
- **Group Standings:** points, shot difference, qualification, position movement, Last 5 and next opponents.
- **Teams:** team profiles, three players per team, photos and statistics.
- **About:** format, scoring, dates, breaks and a guide to the app.

Phone and tablet layouts include a hamburger menu, popup filters and compact, scrollable standings.

## Format and current demo progress

64 teams in eight groups of eight; triples, eight rinks, 13 Ends and estimated 90-minute slots. Each group plays a full single round robin. A win earns 2 points, a draw 1 and a loss 0. The top four in each group qualify for the Round of 32. Tied knockout matches continue with extra Ends until a winner is decided.

Group A has completed six rounds. Groups B–H have completed all seven. There are 220 completed group matches, four remaining group fixtures and 32 unplayed knockout fixtures. The schedule runs from 28 January to 1 February 2027 in Malaysia time (UTC+8).

## Run and validate

Run `python -m http.server 3000` from the repository root. Open `http://localhost:3000/` for the public view or `/admin/` for the admin view.

Run `node tests/validate.cjs` to check fixture uniqueness, standings, qualification, knockout progression, scoring, navigation and display helpers.

## Files and storage

The public application is at the repository root. `admin/` contains the admin application; `flags/` and `players/` contain local image assets.

Admin changes are stored in that browser's localStorage and are not yet synced to the public demo. The static admin path is not authentication; server-side access control is needed before using it for confidential data.

Hosting configuration and credentials are excluded from this repository.
