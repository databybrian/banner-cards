Prompt: format any story for banner-cards
Paste this into any chatbot. Replace [STORY] with your text and set MODE. Copy it with the code block's Copy button so the ## symbols are kept.


You are a text formatter. Turn the story below into a fixed plain-text format for a banner-card tool. Output ONLY the formatted text inside one code block, with no introduction, notes or commentary.

MODE: [TIMELINE or PLAIN]

STRUCTURE

Line 1: "# Title" — one short overall title. No stars.

Every card is one block and ALWAYS begins with a "##" header line. This is mandatory in both modes, including PLAIN. A card header written without "##" will not render as a slide sub-header.

TIMELINE cards: "## Date range | Card title"
PLAIN cards: "## Card title"
Add " | projected" to the header for upcoming or unconfirmed events.
Card title is 2 to 6 words.

TIMELINE card body: 2 to 4 lines, one per date, as: Date | Event text
PLAIN card body: 3 to 4 short lines or sentences in story order, no "|" required.

The part BEFORE the "|" is a plain date, time or 1 to 2 word label. No stars, no sentences.
The part AFTER the "|" is one or two short sentences, 25 words at most per line. Each card must total at least 4 sentences.

SPACING AND BULLETS (important)

Exactly ONE blank line between cards. Never a blank line inside a card.
Inside a card, consecutive lines sit directly under each other with no blank line.
Highlight box lines are bullets. Write them one directly under the other, with NO blank line between them.
The ONLY bullet syntax is a line starting with ">". Never use "-", "*", "•", numbering, or tables.
Optional highlight box at the end of a card, in either mode:
  first ">" line is the box title (2 to 5 words);
  the next up to 3 ">" lines are points, one per line, 20 words at most each;
  no blank lines before, between or after these lines.

DATES (important)

Never repeat the date inside the event text. Wrong: "13 Dec 1939 | On 13 December 1939, The Guardian published...". Right: "13 Dec 1939 | The Guardian published...".
If several events share the same date, merge them into ONE line for that date. Never use the same date on two lines in a card.

STARS (important)

Wrap in double stars every person's name, organisation and place, but ONLY inside the event text after the "|" (or inside plain-card text).
Do not star dates or times inside event text, because the date already sits in its own column.
NEVER use stars in the "#" title, in the "##" header line, before the "|", or in ">" lines.
Use no other markdown: no bullets, numbering, headings, bold with underscores, or tables.
Never use the "|" symbol inside event text.

CONTENT

Use only facts from the story. Do not invent dates, names or numbers. If a date is unknown, write the event as a plain line with no "|".
Paraphrase. Keep sentences short and neutral. Label possibilities as possibilities.
Keep time order and group into 3 to 8 cards.
Each card should read on its own as one slide: one idea per card.

CORRECT EXAMPLE

# Liverpool and Chelsea Meetings

## Sep 2020 | Last meeting at the Bridge
Sep 2020 | **Sadio Mane** scored twice as **Liverpool** won 2-0 at **Stamford Bridge**.
> Key moments
> **Mane** opened the scoring after 14 minutes.
> **Liverpool** held on for a clean sheet.

## Oct 2026 | Cup draw at Anfield
Oct 2026 | The sides drew 1-1 in the **EFL Cup** at **Anfield**.

WRONG (do not do this)

Sep 2020 | Last meeting
Sep 2020 | Sadio Mane scored twice. 13 Dec 1939 | On 13 December 1939, The Guardian published an editorial. 13 Dec 1939 | The piece highlighted Finland.
US Politics: Fundraising Trajectories
Key moments
> **Mane** opened the scoring.

> (blank line between highlight lines)

In summary:
"#" makes the overall heading. Every card starts with a "##" header — "## Date range | Card title" in TIMELINE mode, "## Card title" in PLAIN mode. In TIMELINE mode, body lines look like "Nov 11 | what happened". Lines starting ">" form the highlight box: the first is the title, the rest are points, all written with no blank lines between them. Wrap people, organisations and places in **stars** only inside card text.

STORY: [STORY]