<p align="center">
  <a href="https://xmas.kosmos.day/"><img src="title.jpg" width="560" alt="First Christmas at kosmos.day!"></a>
</p>

<h1 align="center">First Christmas at kosmos.day!</h1>

<p align="center">
  <strong>Roll a snowball.</strong> A Christmas video greeting awaits at the edge of the screen.
</p>

<p align="center">
  <a href="https://xmas.kosmos.day/"><strong>xmas.kosmos.day</strong></a> ·
  <a href="https://kosmos.day/">kosmos.day</a> ·
  <a href="README_ru.md" lang="ru">Русский</a>
</p>

---

## About

An interactive card celebrating the first Christmas at kosmos.day on December 25, 2026. Snow settles along the bottom of the screen. Two glowing arrows rise with the snow to show where to start rolling.

The snowball picks up snow as it rolls, leaving a trail behind it. When it hits either edge, it breaks apart and reveals a video greeting in Russian or English.

## Controls

| Action | Mouse or touch | Keyboard |
| --- | --- | --- |
| Open the video | Drag or swipe left or right along the snow at the bottom of the screen. | Press **Enter** on the snow scene. |
| Change language | Select **RU** or **EN** in the upper-right corner. | Use **Tab** to focus a language button, then press **Space** or **Enter**. |
| Return to the snow | Select the back arrow in the upper-left corner. | Press **Esc** outside fullscreen mode. |

If playback does not start automatically, use the player’s **Play** button.

Russian plays by default. Switching languages preserves the approximate position as a percentage of the video’s duration. Returning to the snow resets playback and restores the animated arrows. The selected language stays active until the page reloads.

## Stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-663399?logo=css&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Canvas 2D](https://img.shields.io/badge/Canvas%202D-253047) ![SVG](https://img.shields.io/badge/SVG-FFB13B?logo=svg&logoColor=black) ![MP4](https://img.shields.io/badge/MP4-394150)

The entire site lives in [Xmas.html](Xmas.html). Canvas 2D renders the snow and particles. SVG draws the dot-matrix lettering and seven-segment numerals. Both MP4 videos are embedded in the HTML and play through the browser’s native controls.

<details>
<summary><strong>Customizing the animation and replacing videos</strong></summary>

| Component | Where to edit |
| --- | --- |
| Title and date | Inline SVG inside `h1` and `time.date`. Update the visible artwork, `aria-label`, `datetime` and the page title together. |
| Snowfall and accumulation | `flake()`, `snowfall()` and `settle()` control the particles and the snow surface. |
| Snowball and impact | `roll()`, `shatter()` and `tick()` control growth, movement, fragments and the delay before playback. |
| Language and playback | `#cinema` contains both video elements. `openFilm()` and the language button handlers control playback. |

### Replace a video

| Version | Element | Original file | Resolution | Duration |
| --- | --- | --- | --- | --- |
| Russian | `#film-RU` | `RU_.mp4` | 1920 × 1080 | 17.59 s |
| English | `#film-EN` | `EN_.mp4` | 640 × 360 | 16.92 s |

1. Back up `Xmas.html`. Prepare a 16∶9 MP4 with H.264 video and AAC audio.
2. Find the video element by ID. To keep the page self-contained, replace only the Base64 payload after `data:video/mp4;base64,` in its `src` attribute. Keep the closing quote.
3. For separate media files, replace the entire `src` value with a relative path such as `media/RU_.mp4`. Publish that file alongside the HTML in the matching directory.
4. Check both swipe directions, switch languages during playback and while paused, then return to the snow and confirm that the arrows reappear.

</details>
