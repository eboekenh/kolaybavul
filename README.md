# KolayBavul

A packing assistant in Turkish, English and German. Choose the number of days and the weather, and it creates a list you can check off.

**Live demo:** https://kolaybavul.netlify.app

## Why

Packing is hardest at the start, when nothing is on the list yet. KolayBavul begins with a list that fits the trip, so there is only something to check, remove or add.

## Features

- Packing list based on trip length and weather. Clothes, underwear and socks are counted from the number of days.
- Several trips side by side, each with its own progress
- Own items in five categories
- Turkish, English and German. The page starts in the language of the browser.
- Trips and progress stay in the browser. No account, no server.

## How the translation works

The Turkish text on the page is the key for the English and German text. Lists are stored once and translated when they are shown, so switching the language keeps every checked item.

## Limits

- Data is stored in one browser (`localStorage`) and is not synced between devices.
- The rules know weather and trip length, not the purpose of the trip.
- There are no automated tests in this repository yet.

## Run it locally

```bash
python3 -m http.server 8000
```

Open http://127.0.0.1:8000. Everything is in `index.html`: HTML, JavaScript, and Tailwind CSS and Font Awesome from a CDN.
