# Wolfinn: design system

How the site looks and behaves, and why. Read this before changing anything visual.
The brief and page plan live in `PRODUCT.md`.

## The idea
The Waterline from the logo: white sky above, teal water below, an orange moon, the wolf on its island, the orca under the surface.
The site spends its boldness in one place, the water. Everything else stays quiet: plain type, lots of space, no decoration.

## Colour
| Token | Light | Dark | Use |
|---|---|---|---|
| `--sky` | #FFFFFF | #0C0F13 | Page background |
| `--ink` | #0B0D11 | #EEF0F2 | Headings, main text |
| `--ink-2` | #4A4D53 | #B3B8BF | Body text |
| `--ink-3` | #75787D | #8D939A | Small print |
| `--moon` | #F27A2E | same | Buttons, rules, focus ring |
| `--moon-text` | #B04712 | (moon) | Orange text on white (5.6:1) |
| tide / deep | #0E3A42 / #032A31 | same | The water |
| `--mist` | #D3E3E5 | same | Text on the water (9.3:1) |

Orange text on the water uses #FF8A3D (5.3:1). Plain #F27A2E is 4.46:1 there, so it is not used for text on teal.

## Type
- Inter Tight 600 for headings, tight tracking (-0.02em). Inter Tight 400/500 for text.
- JetBrains Mono for small labels only, always in sentence case, never uppercase or letter-spaced.
- No italics anywhere (`em, i { font-style: normal }`).
- Body text stays under about 65 characters a line.

## Layout
- One content width: 1280px plus `--gutter` (`max(20px, 5vw)`) on each side. Headings, lists and the privacy text all start on the same left edge.
- Content is left-aligned. Nothing is centred except the namesake ending.
- Services are an index of rows, not cards. Two columns on wide screens, one below 860px.
- No numbering on things that are not a sequence. No icons in circles. No arrows tacked onto links.

## Motion
One moment on load, the rest answers the person.
- Page load: the hero headline, line and buttons rise in, 90ms apart (720ms, `--ease`).
- Always moving, slowly: the wave lines and the orca's tail. These are the brand.
- On hover or keyboard focus, a service row fills with water from the bottom (620ms, `--ease-io`) and its text turns light.
- Buttons press to 97% on tap. Nav links draw an orange underline.
- On touch screens there is no sticky hover: rows show a light press colour instead.
- `prefers-reduced-motion: reduce` turns off the entrance, waves, tail, and the water fill (it switches instantly instead).

Easing tokens: `--ease` cubic-bezier(.23,1,.32,1) for things arriving, `--ease-io` cubic-bezier(.65,0,.35,1) for the water.

## Interaction
- Focus ring: 2px orange outline, 3px offset, keyboard only (`:focus-visible`). Form fields get an orange border and a soft orange glow.
- Light mode is the default; the sun/moon switch sets `data-wf-theme="dark"` and remembers it.
- Every page ends with a way to reach Rohit.

## Files
- `site/css/site.css`: everything above. The redesign rules are appended at the end, in labelled blocks, so they win over older rules.
- `site/css/demo.css`: the six demo pages.
- `site/css/scrollcraft.css`, `site/js/scrollcraft.js`: the scroll engine. Do not edit.

## Checks before publishing
1. Desktop (1440) and phone (iPhone 13), light and dark: no sideways scroll, no console errors.
2. Tab through Home, Services, Contact, Privacy: every stop shows the orange ring.
3. The CSP test across all pages, and the contact form reaches its Sent state.
