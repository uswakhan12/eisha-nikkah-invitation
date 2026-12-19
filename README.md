# Eisha & Ghous: Nikkah Invitation

A one-page digital invitation card, made for phones. Guests tap a satin bow to open it, then scroll through the details.

It is plain HTML, CSS and JavaScript. There is nothing to install or build.

## What's on the card

1. **Cover:** satin bow with "Tap to open"
2. **Invitation:** Bismillah, names, date, time and venue
3. **Countdown:** days, hours, minutes and seconds to the Nikkah
4. **Location:** drawing of Faletti's Grand and a Google Maps button
5. **The Day:** date, time and an "Add to calendar" button (Google Calendar)
6. **Closing:** "With love & duas" and the design credits

## Files

```
eisha-card/
├── index.html       the whole card: text, styling and code
├── README.md
└── img/
    ├── bow.png      satin bow on the cover
    ├── card.jpg     embossed floral card
    ├── curtain.jpg  curtains behind "The Day"
    ├── veil.jpg     soft fabric over the closed card
    └── venue.svg    drawing of Faletti's Grand
```

Keep `img` next to `index.html`, or the pictures won't load.

## View it

Double-click `index.html`, or run this from the folder:

```bash
open index.html
```

The fonts come from Google Fonts, so they need an internet connection.

## Change the details

Everything is in `index.html`. Some details appear in more than one place, so search for each one and change them all.

| To change | Where it appears |
|---|---|
| Names | `<h1 class="script">`, and the "Add to calendar" link |
| Date and time | `class="date"`, `class="when"`, `class="time"`, the calendar link and `Date.parse(...)` |
| Venue | `class="place"`, the Location section (name, city and image description), the "Get directions" link and the calendar link |
| Closing words | `With love &amp; duas` |
| Credits | `<div class="credit">` |
| Main colours | `:root{...}` near the top |
| Background around the card | `html{background:#fdf3f0}` |

Time zones:

- The countdown uses Pakistan time: `2026-12-26T12:00:00+05:00`.
- The calendar link uses UTC, which is 5 hours behind: `20261226T070000Z` is 12:00 PM in Pakistan.

The pink of the bow, flowers and curtains is part of the image files, so changing the colours in `index.html` does not change them.

## Put it online

The card works on any static host. With Cloudflare Pages:

1. In the Cloudflare dashboard, open **Workers & Pages** and click **Create application**.
2. Choose **Pages**, then the drag and drop option.
3. Name the project. The name becomes the link: `project-name.pages.dev`.
4. Upload a folder containing only `index.html` and `img`, then deploy.

To update the card later, create a new deployment in the same project. The link stays the same.

Anyone with the link can see the names, date and venue.

## Credits

Designed by [Elanora Designs](https://www.instagram.com/elanora.designs/) and [Uswa Khan](https://www.linkedin.com/in/uswa-khan-070b85260/).

Fonts: Dancing Script, Cormorant Garamond, Jost and Amiri, from Google Fonts.
