# Anika's Portfolio

Personal website for Anika, Medical Sciences at Western University. Two sides: an academic portfolio (including AI × Healthcare: a research paper on 4H leukodystrophy and a muscle-controlled robotic hand) and a creative side (Ani Krafts, photobooth, journey, guestbook).

Little extras: the money plant in the top left grows across the page as you scroll, like a progress bar (click the pot to water it), clicking empty space makes a flower bloom, and the robotic hand demo closes when you hold the button.

## Editing content

Almost everything you'd want to change lives in one place: the `CONTENT` object near the bottom of `index.html`. Edit text there, or drop new photos into `photos/` and point a `src` at them (for example `"photos/dance.jpg"`).

Anything in `[square brackets]` is a placeholder still waiting for real content.

Handy fields:
- `updates`: add a line at the top whenever something happens
- `projects`: add a card (set `wide:true` and `img` for a full-width card with a photo)
- `boothSeconds`: how long each photobooth photo shows
- `journey`: milestones on the creative side

## Colours

Tea Garden palette, set as CSS variables at the top of the stylesheet:

| Name  | Hex     |
|-------|---------|
| Blush | #F4DDD5 |
| Rose  | #ECB7B3 |
| Slate | #8E929B |
| Sage  | #A4B8AC |
| Mist  | #DCE1DA |

## Running it

No build step. Open `index.html` in a browser, or host the folder with GitHub Pages.

## Link preview

`og-image.png` is the picture shown when the link is shared. The `og:image` tag in `index.html` points to `https://PS12007.github.io/anika-portfolio/og-image.png`. If your repo has a different name or you add a custom domain, update that one line.
