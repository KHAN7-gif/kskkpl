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

Admin changes are stored in that browser's localStorage. Public updates use the manual snapshot publication workflow below; admin edits do not sync automatically. The static admin path is not authentication; server-side access control is needed before using it for confidential data.

Hosting configuration and credentials are excluded from this repository.

## Spectator tools

Overview includes team/state search, followed teams saved on the device, and a date selector with Live, Upcoming and Completed matches. Dates use Malaysia time. Outside tournament dates the view shows an empty state and an explicit button to browse the tournament; demo dates are never presented as today.

Teams show a qualification label. Qualification is confirmed only when the group is complete. Match Remarks includes **Share** (native share or a copyable link) and **Save card** (PNG). Links use `#match=ID`. A scoring guide is available in Teams, Standings and About.

## Full backup and public snapshots

In **Admin → About → Tournament data**, export a JSON backup or import a previous backup. Import validates the tournament structure and score records, then asks before replacing local data. Export your current data first. The data label can be Demo or Official; exporting does not publish or clear data.

To update the public website, upload the exported **tournament.json** to the repository root and commit it to `main`. After GitHub Pages deploys, the public view checks this file every 30 seconds. It shows the snapshot timestamp and keeps existing data if the network or validation fails. Admin drafts are never overwritten by this feed. Without a published snapshot the original demo remains visible. This is manual snapshot publication, not automatic real-time admin synchronisation. No backend or credentials are embedded in the website.

For browser integration checks, start `python -m http.server 8767` and run `node tests/spectator.cjs` with Playwright and Chromium installed. Set `TEST_BASE_URL` to use another local test server.
