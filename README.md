# Sensitivity Tracker

[![Tests](https://github.com/spooky7135/Sensitivity-tracker/actions/workflows/tests.yml/badge.svg)](https://github.com/spooky7135/Sensitivity-tracker/actions/workflows/tests.yml)

Convert your mouse sensitivity from one game to another, so the same hand movement turns you the same distance in every game you play.

**Live site:** https://sensitivity-tracker.spooky7135.workers.dev

![Sensitivity Tracker preview](site/og-image.png)

## Features

- Converts between **75 games**, with results that update as you type
- Shows how far your mouse travels for one full turn (cm/360) and your eDPI
- A game search box that filters as you type, and works with the keyboard and screen readers
- **Rainbow Six Siege** support: a hip-fire value, one sensitivity per scope, and the exact lines to paste into `GameSettings.ini`. When Siege can't match exactly, it suggests the closest value and shows how far off it is.
- **Minecraft** support for its non-linear sensitivity slider
- A Swap button, and a Copy button
- A "Supported games" page listing every game

## How the conversion works

Every game turns a certain number of degrees for each "count" the mouse sends. That number is the game's **yaw**. From it you can work out how far the mouse travels for a full 360° turn:

```
cm/360 = 360 / (sensitivity × yaw × DPI) × 2.54
```

To keep the same cm/360 in another game at the same DPI:

```
new sensitivity = old sensitivity × old game's yaw / new game's yaw
```

Two games need more than this:

- **Rainbow Six Siege** scales sensitivity with a hidden multiplier in its settings file, and each scope uses its own FOV. Scope values follow the formula in Ubisoft's sensitivity guide and were checked in-game.
- **Minecraft** maps its slider to sensitivity along a curve rather than a straight line.

## Tech stack

| Part | Used |
|---|---|
| Front end | Plain HTML, CSS and JavaScript (no framework, no build step) |
| Database | [Supabase](https://supabase.com) (PostgreSQL) |
| Hosting | Cloudflare Workers (static assets), redeployed on every push to `main` |
| Tests | Node's built-in test runner |
| Automation | GitHub Actions |

The browser reads the games list straight from Supabase. **Row Level Security** only lets visitors read the tables, so they can't change them. That's why the publishable key in `site/supabase-client.js` is safe to have in public code.

## Project structure

```
site/                 everything the website serves
  index.html          converter page
  games.html          supported games page
  script.js           converter page logic
  games.js            supported games page logic
  sens-math.js        all conversion maths (pure functions, tested)
  game-search.js      the type-to-search game picker (tested)
  supabase-client.js  connects to the database
  style.css
tests/                automated tests for sens-math.js and game-search.js
database.sql          creates the tables, security rules and game data
design/og-card.html   source for the link preview image
.github/workflows/
  tests.yml           runs the tests on every push and pull request
  keep-supabase-awake.yml  pings the database twice a week
```

## Running it locally

The site has no build step. Serve the `site/` folder with any static server, for example:

```
cd site
python -m http.server 8000
```

Then open http://localhost:8000. You need an internet connection, because the games list loads from Supabase.

## Running the tests

Needs Node.js (version 24 is what CI uses). There are no packages to install.

```
npm test
```

## Setting up your own database

1. Create a free Supabase project.
2. Open the SQL editor and run `database.sql`. You can run it again safely later.
3. Put your project URL and **publishable** key in `site/supabase-client.js`. Never put the secret key in front-end code.

Supabase pauses free projects after 7 days with no activity. The `keep-supabase-awake.yml` workflow prevents that by making a small request every Monday and Thursday.
