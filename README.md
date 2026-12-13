# elifeceerdem.github.io

Personal website of Elif Ece Erdem, served by GitHub Pages at https://elifeceerdem.github.io/.

## Layout

| Path | What it is |
|---|---|
| `index.html` | The homepage. A single page with inline CSS and no build step. |
| `img/projects/*.svg` | One illustration per research project, shown on the cards. |
| `img/profile.jpg` | Portrait (480 px, made from `photo.gif`). |
| `img/og-image.png` | Preview image shown when the link is shared (LinkedIn, Slack…). |
| `img/favicon.svg` | Tab icon. |
| `cv/index.html` | The CV as an A4, print-ready HTML page. It is the source of the PDF. |
| `cv/Elif-Ece-Erdem-CV.pdf` | The CV PDF linked from the site. |
| `links/index.html` | The QR-code landing page used on posters. |

`papers/` is in `.gitignore`. Keep local copies of manuscripts there, including ones under review. It is never published.

## Updating

- **New paper:** add a `.pub` block to the Publications list in `index.html`. Write your own name in `<b>…</b>`. Add the same entry to `cv/index.html`.
- **New project card:** copy an `<article class="card">` block. Put a 480×300 SVG in `img/projects/`.
- **Rebuild the CV PDF** after editing `cv/index.html`:

  ```bash
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
    --no-pdf-header-footer --virtual-time-budget=15000 \
    --print-to-pdf="$PWD/cv/Elif-Ece-Erdem-CV.pdf" "file://$PWD/cv/index.html"
  ```

  You can also open `cv/index.html` in Chrome, choose Print → Save as PDF, and turn headers and footers off.
