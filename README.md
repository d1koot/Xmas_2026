<p align="center"><a href="https://xmas.kosmos.day/"><img src="title.jpg" width="560" alt="Happy holidays at kosmos day!"></a></p>

<h1 align="center">Happy holidays at kosmos day!</h1>

<p align="center"><a href="https://xmas.kosmos.day/">Open the card</a> · <a href="README_ru.md">Русский</a> · <a href="CREDITS.md">Credits</a></p>

Roll a snowball along the bottom of the window and send it into either edge. The snow scatters to reveal two paper cards pinned to a corkboard.

## Build a snowman

Roll a snowball in either direction. Release it before the edge and it will stay put, then start melting after 12 seconds. Snowmen start melting after 28 seconds. Moving a melting figure does not restart its timer. Start a new ball on a clear patch of snow, lift it over the first and let go. Two balls make a little snowman. Add a third for a scarf, or place a fourth on top to turn the whole figure back into one snowball. You can build several snowmen. Roll a ball all the way to either edge to open the board.

## Explore the board

- **New Year Happens** — Tap the bullfinch or the caption to play the greeting. Switch between RU and EN to keep roughly the same point in the video. Russian plays first.
- **Santa hat** — Tap the hat to put it on the bird or take it off. Tap bare cork to tape the same sticker somewhere else.
- **Open Stars** — Tap the red star or the caption to browse 15 GitHub repositories ranked by total stars on 28 December 2026, followed by three Kosmos Global picks. Counts are a fixed snapshot. Links open in a new tab.

Drag either card to swing it around its pin. A drag or a long press will not open the card. Press Enter on the snow scene to skip to the board. Use Tab and Enter or Space to activate controls. The back arrow or Esc returns one screen at a time outside fullscreen mode.

## Run locally

Download and extract the project. Open [public/index.html](public/index.html) with the media and CSS in place. To test over HTTP with Python 3, run this from the repository root and visit [localhost:8000](http://localhost:8000/).

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory public
```

## Edit and publish

| Path | Contents |
| --- | --- |
| [public/index.html](public/index.html) | Canvas snow, pointer handling, card physics, inline SVG, video controls and both repository lists |
| [public/board.css](public/board.css) | Board layout, paper, hit areas and Open Stars typography |
| [public/media](public/media/) | Bird, cork, wood grain, star field and separate RU_.mp4 and EN_.mp4 files |
| [wrangler.jsonc](wrangler.jsonc) | Cloudflare static asset directory |

Replace the videos using the existing filenames or update both source paths. When refreshing the ranking, update the list, source date and credits together. Publish the contents of public with the media folder intact. No build step or GitHub token is required.
