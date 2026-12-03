# Wolfinn: product brief

## What it is
Wolfinn is a one-person software studio run by Rohit. It builds custom software, websites and web apps, software consulting, data dashboards, AI assistants and workflow automation for small businesses. The website exists to make a business owner think "this person gets my problem" and then send a message.

## Who it is for
Owners and managers of small businesses (trades, clinics, cafés, shops, small manufacturers) who are not technical. They are busy, a bit wary of tech sellers, and read on their phone as often as on a laptop.

## What the site must do
1. Say plainly what Wolfinn does in the first screen.
2. Let people try each service through a live demo, because there is no client work to show yet.
3. Make contacting Rohit easy: the contact composer, or the email address.

## Brief for this redesign (December 2026)
- Improve the current site. Keep the same theme: the "Waterline" from the logo (white sky, teal water, orange moon, the wolf on its island, the orca with its moving tail).
- Make it not look like AI made it: no identical icon-card grids, no glowing badges, no icons in circles, no shouting labels, no filler.
- Pages in scope: Home, Services, Contact, Privacy. The six demo pages keep their layout and pick up the shared improvements (top bar, type, buttons, focus, motion).

## Fixed facts
- Services, always in this order: Custom software, Websites and web apps, Software consulting, Data analytics, AI assistants, Workflow automation.
- Email: admin@wolfinn.org. Contact form sends through Google Apps Script.
- Tone: calm, plain, simple, visual, little text. Say "problem", never "gap". No italics. No invented numbers, clients or reviews. No prices.
- Palette: ink #0B0D11, moon #F27A2E, tide #0E3A42, deep #032A31. Inter Tight (headings 600) and JetBrains Mono for small labels.
- Light mode is the default; the sun/moon switch sets dark mode and it persists.
- Plain HTML, CSS and JS, no build step. `css/scrollcraft.css` and `js/scrollcraft.js` are not edited.

## Page plan (shape)

### User flow
Land on Home → understand the offer in the hero → scan the six services → try a demo → come back → Contact (composer or email).
Every page ends with a clear way to reach Rohit.

### Home
1. **Hero** (keep the scene). Headline, one line under it, two buttons: "See it in action" (to the services list) and "Contact us". The water below the waterline carries the line "Below the waterline: assistants, automations and custom software, working out of sight", placed so the band has no dead space.
2. **Services as an index**, not a card grid. Six rows (not numbered: they are not a sequence), each with the name, one line and "Try the demo". Hovering or focusing a row floods it with water from the bottom (the brand's own move). No arrows on links. Two columns on wide screens, one on phones. A single line under the heading says every service has a live demo, replacing the six "LIVE DEMO" badges. Then "See all services".
3. **Why Wolfinn**: three short promises, each under a thin moon-orange rule. No icons.
4. **Ending** (keep): the wolf reads the ground, the fin works in the deep, Wolf + fin = Wolfinn, then the email with a Copy button that makes the wolf howl.

### Services
The page top with the water strip, then one row per service: name, one line, "Try the demo", and the small "how it works" flow on teal. No icons. Ends with "Not on the list? Ask anyway" and a Contact button.

### Contact
Headline, one line, then the composer (tap problems and tools, add details, live email preview, Send or Copy, direct email fallback). Keep the behaviour; tighten spacing and states.

### Privacy
Short plain-English page. Readable measure, clear headings, the sea footer.
