<p align="center">
  <img src="logo.svg" alt="roomsplit logo" width="96">
</p>

# roomsplit

Split rent fairly between roommates based on room size and perks. No signup, no spreadsheet, no math fights.

![roomsplit screenshot](screenshot.png)

## Who it's for

Roommates moving into a new place who need a defensible answer to "who pays what?" — especially when one bedroom is twice the size of another or comes with its own bathroom.

## How to use

1. Open `index.html` in any modern browser.
2. Enter the total monthly rent.
3. Add each bedroom with its square footage, how many people sleep in it, and toggle its perks (private bath, great light, walk-in closet).
4. The fair split appears instantly, with a per-person amount for shared rooms.
5. Hit **Copy split summary** and paste it straight into the group chat.

## How the math works

Each room's share is proportional to its square footage, bumped by a percentage premium for each perk (defaults: private bath +15%, great light +5%, walk-in closet +5% — all adjustable). Shares are then scaled so they add up exactly to the rent, and a room's price divides evenly among its occupants.

## Features

- **Size-weighted split** with perk premiums you can tune
- **Shared rooms** — set occupancy and get a per-person figure
- **Live bar chart** comparing room shares at a glance
- **Copy summary** — one click produces a clean text breakdown for the group chat
- **6 currencies**, responsive layout, keyboard-accessible perk toggles
- **Private by design** — no backend, no analytics, nothing leaves the page

## Tech

Single self-contained HTML file. No build step, no dependencies. The logo is an original SVG mark made for this project.
