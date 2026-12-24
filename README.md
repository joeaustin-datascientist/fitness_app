# FitFiction

**Make the gym fun.** FitFiction is a group gym-accountability app. You join a crew of ten and play a four-week story together. Every gym check-in unlocks the next clue, and your crew notices when you don't show up.

**[Visit the website →](https://joeaustin-datascientist.github.io/fitness_app/)**

[![FitFiction landing page](og-image.png)](https://joeaustin-datascientist.github.io/fitness_app/)

---

## Why

Most people don't quit the gym because they have the wrong plan. They quit because nobody notices when they stop going. FitFiction gives everyone a crew that notices, and a story fun enough to keep them coming back.

## How it works

1. **Join a crew.** A new crew of ten starts every Monday. Come alone or bring friends, and we fill the rest with people who share your goal.
2. **Check in at the gym.** Your phone confirms you're at your gym. A session counts after 30 minutes. Use any gym and any workout.
3. **Unlock clues.** Each check-in gives you a piece of the story that only you hold.
4. **Solve it together.** On Sunday the crew puts its clues together to crack that week's puzzle. After four weeks you reach an ending, and the more of the crew who finish, the better the ending.

**The one rule:** four sessions a week, or you lose your spot. You get at least one free freeze a month for when you're sick or travelling.

### Stories at launch

- The Heist
- The Expedition
- Murder Mystery

## What you get for showing up

- An ending for your crew's story, plus a recap card you can share
- XP for every check-in, nudge and finished round
- A streak that carries over from round to round
- Gear for your avatar that you keep for good
- A lower price on later rounds as you level up

## Pricing

| Plan     | Price            | Includes                                                   |
|----------|------------------|------------------------------------------------------------|
| First month | **Free**      | Your first story round                                      |
| 1 month  | $7.99            | One four-week story with a crew of ten                     |
| 3 months | $19.99 (about $6.66/mo) | Three stories in a row, and you keep your crew       |

Launching in the US first. **[Join the waitlist](https://joeaustin-datascientist.github.io/fitness_app/#join)** and we'll email you before the first crews start.

## Privacy

- Your gym location is only used to confirm a check-in. It is never shown to your crew.
- Check-in photos are only shared with your crew, and only when you approve each one.
- The website has no ads or analytics and sets no tracking cookies.

---

## About this repository

This repository holds the FitFiction landing page. It is a single self-contained HTML file, with fonts, images and the hero animation built in, so it needs no build step.

```
index.html     the landing page
og-image.png   the preview image shown when the link is shared
.nojekyll      tells GitHub Pages to serve the files as they are
```

### Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000.

### Deploy

The site is hosted on GitHub Pages from the `main` branch:

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*, then choose `main` and `/ (root)`.
3. Save. After a minute or two the site is live at https://joeaustin-datascientist.github.io/fitness_app/.

### Connect the waitlist form

Waitlist signups need a form backend. Until one is set, the form tells visitors that nothing was saved.

1. Create a free form at [Formspree](https://formspree.io) (or any service that accepts a POST).
2. In `index.html`, find `var CONFIG` near the bottom and fill in:

```js
var CONFIG={
  formEndpoint:'https://formspree.io/f/your-id', // where signups are sent
  privacyUrl:'',                                 // optional: link to a full privacy policy
  contactEmail:'hello@example.com'               // shows a Contact link in the footer
};
```

3. Commit and push to `main`.

## Status

FitFiction is pre-launch. The app is in development and the waitlist is open.

© 2026 FitFiction. All rights reserved.
