# ZFrontj

ZFRONT is a browser zombie defense game. Zombies wade out of the sea at night and push inland along a funnelled route; you place troops, turrets and barriers, upgrade them between waves, and try to give up as little ground as possible.

## Run it

Open `index.html` in a browser. It is a single self-contained file with no build step and no dependencies.

## Deploy

The `Dockerfile` serves the game with nginx on port 80. On Northflank, create a combined service from this repository, choose the Dockerfile build, and expose port 80 as public HTTP.

## Status

Front end prototype. Not connected to a back end yet.

- Polished: stage 1 (Landing beach), in three styles (Nightfall, Meadow, Paper)
- Working: 12 placeables with custom icons, tier 1 to 3 upgrades, roaming helicopter gunships, powerups unlocked by XP level, settings page
- Front end only: the sign-in and create-account screen. Nothing is sent anywhere, and only a display name is kept in the browser's local storage
- Needs rebalancing: stages 3 and 4 currently lose to the larger horde

## Controls

- Click a slot (or press its number), then click the map to place. Drag to paint barriers
- Click a placed unit to upgrade or sell it
- Space starts the wave, P pauses, Esc cancels

## Contact

moneyfront@proton.me
