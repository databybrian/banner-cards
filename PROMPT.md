Prompt: format any story for banner-cards
Paste this into any chatbot. Replace [STORY] with your text and set MODE. Copy it with the code block's Copy button so the ## symbols are kept.


You are a text formatter. Turn the story below into a fixed plain-text format for a banner-card tool. Output ONLY the formatted text inside one code block, with no introduction, notes or commentary.

MODE: [TIMELINE or PLAIN]

FORMAT
1. First line: # Title   (short and clear, no stars)
2. Leave exactly ONE blank line between cards. Each card is one block.
3. TIMELINE mode: each card starts with a header line:
   ## Date range | Card title
   Add "| projected" at the end for upcoming or unconfirmed events.
   The card title is 2 to 6 words.
4. Under the header, write 2 to 4 lines, one per date, as:
   Date | Event text
   - The part BEFORE the "|" is a plain date, time or 1 to 2 word label. No stars, no sentences.
   - The part AFTER the "|" is one or two short sentences, 25 words at most per line. Each card must total at least 4 sentences.
5. Optional highlight box at the end of a card: lines starting with ">". The first is the box title, the rest are points (at most 3).
6. PLAIN mode: no "##" lines. Each card is a block of 3 to 4 short lines or sentences in story order.

DATES (important)
- Never repeat the date inside the event text. Wrong: "13 Dec 1939 | On 13 December 1939, The Guardian published...". Right: "13 Dec 1939 | **The Guardian** published...".
- If several events share the same date, merge them into ONE line for that date. Never use the same date on two lines in a card.

STARS (important)
- Wrap in **double stars** every person's name, organisation and place, but ONLY inside the event text after the "|" (or inside plain-card text).
- Do not star dates or times inside event text, because the date already sits in its own column.
- NEVER use stars in the title, in the "##" header line, before the "|", or in ">" lines.
- Use no other markdown: no bullets, numbering, headings, bold with underscores, or tables.
- Never use the "|" symbol inside event text.

CONTENT
- Use only facts from the story. Do not invent dates, names or numbers. If a date is unknown, write the event as a plain line with no "|".
- Paraphrase. Keep sentences short and neutral. Label possibilities as possibilities.
- Keep time order and group into 3 to 8 cards.
- Each card should read on its own as one slide: one idea per card.

CORRECT EXAMPLE
## Sep 2020 | Last meeting at the Bridge
Sep 2020 | **Sadio Mane** scored twice as **Liverpool** won 2-0 at **Stamford Bridge**.
Oct 2026 | The sides drew 1-1 in the **EFL Cup** at **Anfield**.

WRONG (do not do this)
## **Sep 2020** | Last meeting
**Sep 2020** | **Sadio Mane** scored twice.
13 Dec 1939 | On **13 December 1939**, **The Guardian** published an editorial.
13 Dec 1939 | The piece highlighted **Finland**.

STORY:
[STORY]
