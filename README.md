# Banner Studio

A static web app that turns formatted plain text into styled image cards. Export as PNG, zip, or PowerPoint. No server, no accounts, no tracking. Text never leaves your browser.

Live demo: https://databybrian.github.io/banner-cards/

![Sample card made with Banner Studio](examples/sample-card.png)

*A sample card, made from [`sample.txt`](sample.txt). The same text produces the editable deck in [`examples/sample.pptx`](examples/sample.pptx).*

## Features

- **Live preview**: cards rebuild as you type
- **Four sizes**: Wide 16:9, Square 1:1, Story 9:16, Instagram 4:5
- **Auto-fit**: text shrinks to hold the exact card ratio (Wide at 3x exports exactly 1920×1080)
- **Accent colour**: name or hex, with swatches
- **Exports**:
  - PNG per card, or a zip of all cards (2x or 3x)
  - **PowerPoint (editable)**: real text boxes and shapes, always 16:9, with a title slide and your original text in the speaker notes
  - **PowerPoint (images)**: one picture per slide, in the card's own shape
- **Slide theme**: dark (matches the cards) or light
- **Extras**: optional footer for a source or handle, a text-size slider, a solid-background option, and an option to put the title on the first PNG
- **Copy / Share**: clipboard or your device's share sheet, with a fallback to download
- **Offline**: all libraries are bundled in `lib/`, no CDN

## Try it in one minute

1. Open the [live demo](https://databybrian.github.io/banner-cards/).
2. Copy the contents of [`sample.txt`](sample.txt) and paste them into the box.
3. Pick an accent colour and a size.
4. Save a PNG, a zip, or a PowerPoint.

## Input format

Plain text, one card per block. A blank line starts a new card.

```
# Deck title

## Sep 2026 | Card title
Sep 2026 | **Amina Otieno** starts testing beans from farms around **Kisumu**.
Oct 2026 | The first public tasting draws about 200 people.
> Highlight box title
> First point
> Second point

## Jan 2027 | What comes next | projected
Jan 2027 | A second blend is planned, but the date is not confirmed.

A plain card keeps your lines as written.
Words in **stars** take the accent colour.
```

| Line | What it does |
| --- | --- |
| `# Title` | The deck title. Shown above the cards, and as the first slide in the editable PowerPoint |
| `## Dates \| Title` | Starts a timeline card with a date chip and a title |
| `\| projected` at the end of a `##` line | Makes a dashed amber card for upcoming or unconfirmed items |
| `Date \| text` | One event row, with the date in its own column |
| `> text` | Highlight box. The first `>` line is its title, the rest are points |
| `**words**` | Colours names, places and organisations in the accent colour |
| No `##` line | A plain card that keeps your lines as written |

Rules that keep the cards clean:

- No stars before the `|`, in the `##` line, or in the title.
- Don't repeat the date inside the sentence. Merge events from the same day into one row.
- Two to four rows per card reads best, with short sentences.

If a block has three or more lines that all contain `|` and no `##` line, the first line is used as the card header.

## Format any story with a chatbot

[`PROMPT.md`](PROMPT.md) is a ready-made prompt. Paste it into any chatbot with your story, choose TIMELINE or PLAIN mode, and paste the answer into the studio. Use the code block's Copy button so the `##` symbols are kept.

## What's in the repo

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `lib/` | html2canvas, JSZip and PptxGenJS, bundled |
| `PROMPT.md` | The chatbot prompt for formatting stories |
| `sample.txt` | A ready example to paste in |
| `examples/` | A sample PNG and PowerPoint made from `sample.txt` |
| `LICENSE` | MIT |

## Run it locally

No build step. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Notes

- Saving, copying and the share sheet depend on the browser and device. On some phones the share sheet works while clipboard copy doesn't. If one fails, the page says so and saves a PNG instead.
- The editable PowerPoint uses the Calibri font, so text can wrap slightly differently from the PNGs. Open the deck in PowerPoint to check long cards.
- Everything runs in your browser. Your text is never uploaded.

## Licence

MIT. See `LICENSE`.
