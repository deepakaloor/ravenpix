# RavenPix

The studio site for RavenPix, an independent digital studio that follows strange
questions until they become places you can visit.

Live at https://ravenpix.com

## What is on the page

- A landing page with a logo reveal and an "Enter the raven's nest" button
- A night sky with an animated raven that follows the cursor, reacts to clicks and
  settles in the sun at dawn
- Raven calls (embedded recordings) and a quiet generated night score, with a sound switch
- Four project scenes: Flat Earth Paper, The Alien Paper, Ahonak and Change This Button
- How the studio works, a support link and a contact form that opens an email draft

## Structure

One self-contained file, `index.html`. No build step and no dependencies. Fonts load
from Google Fonts. Logos are embedded in the file.

Two settings sit at the top of the script in `index.html`:

- `CONTACT_EMAIL` is where the contact form sends its draft
- `SUPPORT_URL` is the Ko-fi link

Google Analytics (property "ravenpix.com", ID `G-WQTEQZCJ7D`) is set in the
`<head>`. It loads only on ravenpix.com and sets no analytics cookies for visitors
in the EEA, UK and Switzerland. Custom events: `enter_nest`, `raven_tap`,
`sound_on`, `sound_off`, `question_sent`.

## Deploy

GitHub Pages, from the `main` branch root. `CNAME` holds the custom domain.

© RavenPix. Curiosity creates everything.
