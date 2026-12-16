# VFL operations

## Admin access

The API accepts either the Worker secret `ADMIN_TOKEN` or an active admin-account token. The browser sends it in `Authorization: Bearer …`. The admin page keeps it in memory for the current tab and does not write it to local storage.

The D1 database currently contains an active admin account named `xabbi`. Its token is stored as a SHA-256 hash and cannot be recovered from D1.

## Club editing

The admin page saves the squad in `clubs.squad_json`:

- `logo_url`: HTTPS URL for the club crest;
- `players`: first-team players;
- `substitutes`: bench players;
- each player can contain `name`, `position`, `number`, and `photo_url`.

The public site groups players by their position. A transparent PNG or WebP image gives the intended cut-out player-card appearance.

## Match workflow

1. Create the fixture and select the competition and two clubs.
2. Select the fixture in the result form.
3. Enter the final score.
4. Add one JSON event per line. A goal event can contain `minute`, `type: "goal"`, `club_id`, `player_name`, and `related_player_name` (assist provider).
5. Save. The API replaces the previous events and match player-stat rows for that fixture, then rebuilds goal and assist totals from the submitted goal events.

For additional match metrics, use `PUT /api/admin/matches/:id/stats` with an array of rows containing `club_id`, `player_name`, `saves`, `tackles`, `interceptions`, `shots`, `passes`, and `minutes`. Those values feed the public player-stats endpoint.

## Existing infrastructure

- D1 database: `vfl` (existing league data retained).
- Worker API: `vfl-api` (existing routes retained).
- Pages project: `vfl-platform`.
- The unrelated `vfc-manager` database was not deleted because the VFL database already exists and is reused by this project.
