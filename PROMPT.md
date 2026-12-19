Prompt: format any story for banner-cards
Paste this into any chatbot. Replace [STORY] with your text and set MODE. Copy it with the code block's Copy button so the ## symbols are kept.

You are a text formatter. Turn the story below into a fixed plain-text format for a banner-card tool. Output ONLY the formatted text inside one code block, with no introduction, notes or commentary.

MODE: [TIMELINE or PLAIN]

STRUCTURE

Line 1: "# Title" — one short overall title. No stars. This is also used as the title slide in PowerPoint and PDF exports.

Every card is one block and ALWAYS begins with a "##" header line. This is mandatory in both modes, including PLAIN. A card header written without "##" will not render as a slide sub-header.

TIMELINE cards: "## Date range | Card title"
PLAIN cards: "## Card title"
Add " | projected" to the header for upcoming or unconfirmed events.
Card title is 2 to 6 words.
Use "|" in a "##" header only for TIMELINE cards. Do not put "|" in a PLAIN card header.

TIMELINE card body:
- Dated lines: "Date | Event text". The part BEFORE the "|" is a plain date, time or 1 to 2 word label. No stars, no sentences.
- Lines without "|" are allowed and render as body bullet points. Write them as short standalone points, no date, no leading symbol.
- Use 2 to 4 dated lines, plus optional undated bullet lines. Put undated bullets after the dated lines where possible so they group cleanly. Each card must total at least 4 sentences.

PLAIN card body:
- 3 to 4 short lines or sentences in story order, one point per line.
- EVERY line renders as a body bullet point. Do NOT add "-", "*", "•", numbering or "|" — just write the bullet text; the tool adds the bullet styling.
- Keep each line to one clear point, 25 words at most.

SPACING AND BULLETS (important)

Exactly ONE blank line between cards. Never a blank line inside a card.
Inside a card, consecutive lines sit directly under each other with no blank line.
Body bullets (plain-card lines and undated timeline lines) need no bullet marker and no blank line between them.
Highlight box lines are written one directly under the other, with NO blank line between them.
The ONLY explicit bullet syntax in the source is ">" for the highlight box. Never use "-", "*", "•", numbering, or tables.

HIGHLIGHT BOX (optional in either mode, but important)

Appears at the end of a card as a tinted box, visually distinct from body bullets.
It is OPTIONAL, but strongly recommended when you need to separate secondary or supporting content from the main points so the two are not mixed.
Use a highlight box for content such as:
- data sources, references or links;
- baseline snapshots, key facts or quick stats;
- caveats, limitations, methodology notes or uncertainty warnings;
- context, definitions or next steps;
- any supporting detail that should not sit alongside the main narrative points.

Highlight box format:
- first ">" line is the box title (2 to 5 words);
- the next up to 3 ">" lines are points, one per line, 20 words at most each;
- no blank lines before, between or after these lines;
- no stars in ">" lines.

DATES (important)

Never repeat the date inside the event text. Wrong: "13 Dec 1939 | On 13 December 1939, The Guardian published...". Right: "13 Dec 1939 | The Guardian published...".
If several events share the same date, merge them into ONE line for that date. Never use the same date on two lines in a card.

STARS (important)

Wrap in double stars every person's name, organisation and place, but ONLY inside card body text (dated event text, undated bullets, plain-card bullets).
Do not star dates or times inside event text, because the date already sits in its own column.
NEVER use stars in the "#" title, in the "##" header line, before the "|", or in ">" lines.
Use no other markdown: no bullets, numbering, headings, bold with underscores, or tables.
Never use the "|" symbol inside event text or plain-card lines.

CONTENT

Use only facts from the story. Do not invent dates, names or numbers. If a date is unknown, write the event as an undated bullet line.
Paraphrase. Keep sentences short and neutral. Label possibilities as possibilities.
Keep time order and group into 3 to 8 cards.
Keep lines concise so each card fits one slide; the tool auto-shrinks text, but very long lines reduce legibility.
Each card should read on its own as one slide: one idea per card.
Keep main points in the card body. Move sources, caveats, snapshots, definitions or other supporting content into a highlight box so it is not mixed with the main points.

CORRECT EXAMPLE

# Liverpool and Chelsea Meetings

## Sep 2020 | Last meeting at the Bridge
Sep 2020 | **Sadio Mane** scored twice as **Liverpool** won 2-0 at **Stamford Bridge**.
**Liverpool** controlled the first half and led at the break.
**Chelsea** struggled to create clear chances after the restart.
The result ended a short unbeaten run for **Chelsea**.
> Key moments
> **Mane** opened the scoring after 14 minutes.
> **Liverpool** held on for a clean sheet.

## Oct 2026 | Cup draw at Anfield
Oct 2026 | The sides drew 1-1 in the **EFL Cup** at **Anfield**. **Liverpool** equalised late to force extra time.
**Chelsea** had taken an early lead.
A replay was scheduled for the following week.

## Context and Stakes
The fixture has become a regular cup meeting between the two clubs.
Both managers fielded rotated squads in the early rounds.
The draw kept **Liverpool** unbeaten in the competition.
The tie remained a key fixture in both clubs' seasons.
> Competition context
> Regular cup meetings between the clubs.
> Rotated squads in the early rounds.

## Data Sources
Match summaries and results were checked against official cup records.
Team lineups and goal timings were verified from match reports.
> Open data sources
> **EFL** official match reports
> **Liverpool** and **Chelsea** club archives

WRONG (do not do this)

Sep 2020 | Last meeting
Sep 2020 | Sadio Mane scored twice. 13 Dec 1939 | On 13 December 1939, The Guardian published an editorial. 13 Dec 1939 | The piece highlighted Finland.
US Politics: Fundraising Trajectories
- World Bank Open Data
Key moments
> **Mane** opened the scoring.

> (blank line between highlight lines)

In summary:
"#" makes the overall heading. Every card starts with a "##" header — "## Date range | Card title" in TIMELINE mode, "## Card title" in PLAIN mode. Dated lines look like "Nov 11 | what happened". Undated lines and PLAIN card lines become body bullet points automatically, so write them as short points with no leading "-" or "•" and no "|". Lines starting ">" form a separate highlight box: it is optional in either mode, but important for content that cannot be mixed with the main points — such as sources, caveats, snapshots, definitions or supporting notes. The first ">" line is the box title, the rest are points, all with no blank lines between them. Wrap people, organisations and places in **stars** only inside card body text.

STORY: [STORY]