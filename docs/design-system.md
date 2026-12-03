# Design system

The brief was "a well-illustrated, crayon-drawn children's book". Kids in hospitals and their families are part of the audience, so warmth matters more than polish.

## Palette

Warm paper backgrounds, red accents, pink highlights and brown text. Light mode only, because a dark theme would fight the paper look.

| Role | Colours |
|---|---|
| Paper | `#fffcf8` `#fdf7f0` `#fbf1e6` `#f2e2cf` |
| Pink | `#fbe8e4` `#f7d9d5` `#f2c3bc` `#e79a93` |
| Red | `#c94357` `#b03a4e` `#8d2a3d` |
| Brown (text) | `#4a342a` `#7a5a47` `#a78970` `#d9c6b4` |
| Accents | honey `#e8c39e`, leaf `#7fa86a`, sky `#9cc4d8`, sun `#f2c14e` |

Body text sits only on the light backgrounds, never on the stronger pinks or reds, to keep contrast readable.

## Type

Three typefaces, and never a fourth:

- **Baloo 2**: headings, buttons and labels. Rounded and storybook-like.
- **Patrick Hand**: eyebrows, captions and tags. The logo's handwritten voice.
- **Nunito**: body text, 17px with 1.7 line height.

## The hand-made look

Five reusable techniques do all the work, so each page doesn't invent its own:

1. **Uneven corners.** Asymmetric border radii so shapes look hand-cut. Cards pick one of four shapes from a seed, so a grid doesn't repeat one shape.
2. **Flat offset shadows.** A hard shadow with no blur, like paper stuck onto the page. Buttons press down into their shadow when clicked.
3. **Paper grain.** A noise texture generated inline as SVG, with no image downloads.
4. **Crayon edges.** SVG turbulence and displacement filters that push illustration edges slightly off true, so perfect curves look hand-drawn. Used on small illustrations only, for performance.
5. **Torn and scalloped section edges** between bands of colour.

## Illustrations

Every icon and illustration is drawn in SVG in-house: hearts, cards, crayons, envelopes, books, a globe, stars and so on. They share one style: a chunky brown outline with round ends, a flat warm fill, and one or two highlight strokes. There's no icon library and no stock art, so there's nothing to license. The mascot bear is painted artwork.

## Copy

Short sentences, plain words, warm and encouraging, never clinical or guilt-tripping. Form successes replace the form with a clear confirmation panel rather than a brief toast.

## Accessibility

- Real labels on every field. Errors are announced and linked to their field.
- Decorative illustrations are hidden from screen readers.
- A visible dashed focus ring on every interactive element.
- Cards that link somewhere use a real focusable link, not a hidden overlay.
