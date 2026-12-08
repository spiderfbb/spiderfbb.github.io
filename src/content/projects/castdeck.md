---
title: CastDeck
kind: Esports broadcast system
summary: An operator panel and OBS browser sources that run a whole esports broadcast, from the draft to the trophy, with live stats read straight off the game feed.
client: Local esports tournaments
role: Solo developer
year: 2026
order: 1
stack: [JavaScript, PHP, HTML, CSS, JSON, PowerShell, Node.js, Puppeteer, OBS Studio, Scrcpy]
areas: [frontend, backend, design]
figures:
  - value: '15'
    label: standby scenes, from Starting Soon to the credits
  - value: '3'
    label: bracket formats with live scores
  - value: '1'
    label: operator runs the whole show
contribution:
  - Built the operator panel and every OBS browser source on my own, in plain JavaScript and PHP.
  - Wrote the readers that take kills, deaths, assists, gold, items and kill banners off the live game.
  - Designed every on-air screen and built Stinger Studio to render the transitions in the same look.
screenshots:
  - src: ./images/castdeck/draft.jpg
    alt: Draft overlay with both teams' picks and bans, the pick timer, the map in play and the last hero's artwork filling the screen
  - src: ./images/castdeck/live-game.jpg
    alt: In-game HUD with the scoreboard, ten player panels and an alert that pops up when a team takes an objective
  - src: ./images/castdeck/operator.jpg
    alt: CastDeck operator panel with the ban and pick order, a searchable hero grid and switches for what is on stream
---

Small tournaments usually stream with a webcam and a static logo. CastDeck gives them the graphics and pace of a pro broadcast, run by one person on one laptop.

## What it does

- **Draft engine:** ban and pick phases with a timer, a last-change phase, admin override and undo, shown live on the draft overlay with the hero's art, voice line and stats on lock-in. A recap marks last game's picks as stolen, repicked or banned, and a predictor works from past matches.
- **In-game HUD:** a scoreboard and player panels with live kills, deaths, assists, levels and gold. Panels turn red while a player is down, and First Blood, multi-kills and objectives get their own alerts.
- **Analysis graphics:** a gold lead graph, lane matchups, a lane spotlight with respawn countdowns, and a board of all ten item builds that a sponsor can present.
- **Game readers:** a character recogniser I wrote reads each player's numbers off the game feed and learns from corrections. Kill banners, items, gold, respawn timers and the draft screen are read too, and the operator always has the final say.
- **Broadcast graphics:** guest and news lower thirds, upper thirds, rotating sponsors, team lineups, the result frame, MVP and champion screens, a highlights reel and rolling credits.
- **Tournament data:** a team and player database, brackets, today's schedule, match history and hero, player and team statistics.
- **Production tools:** Stinger Studio designs and renders OBS transitions as transparent video with matched sound, and PostDeck turns the live data into social media posts.

## How it works

The operator panel keeps the whole broadcast in one state object. Pages in the same browser get it at once over a `BroadcastChannel`; OBS polls a PHP endpoint that answers `304 Not Modified` when nothing has changed, so changes reach the stream within about half a second. Writes are locked, validated and accepted only from the same computer, and the server keeps a copy of everything, so a cleared browser opens straight back on the live show. Frames for the readers come from OBS WebSocket, from the phone over ADB or from a shared game window, where a kill reaches the HUD in under a second. Stinger Studio renders with Node.js and Puppeteer, and a PowerShell script adds global hotkeys. The bracket logic, the game readers and the PHP endpoints have their own tests.
