# Dive Detail — Notes Tab

The **Notes** tab (note icon, brown) shows the free-text notes you recorded for a dive. It sits after the **Marine Life** tab in the dive's tab bar, before **Samples**. Notes used to be the last card of the Overview tab; a **Notes Have Moved** banner there points to this tab until you dismiss it (see [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab)).

## Reading notes

The tab shows the dive's notes in full, with no height limit, under a brown **Notes** heading. It shows a dash when no notes have been added.

The text can be selected and copied, for example to paste it into a message or another app.

When **Format notes as Markdown** is turned on (see below), the notes are shown formatted; otherwise they are shown exactly as typed.

## Editing notes

Tap the **pencil** (edit) button to open the **Edit Notes** sheet, a full-height text editor under the same brown **Notes** heading. Tap **Save** to keep your changes or **Cancel** to discard them. Spaces and blank lines at the very beginning and end of the notes are removed when you save; everything in between is kept as you typed it.

Notes are edited in this sheet only — the Overview tab's **Edit Dive** sheet no longer has a Notes field. Since BlueDive 2.4, you can also open **Edit Notes** from the dive list without opening the dive: swipe right on a dive, tap **Options**, then **Edit** → **Notes**, or use the dive's context menu (**Edit Dive** → **Notes**).

## Formatting notes with Markdown

Turn on **Settings → Dive Profile → Format notes as Markdown** (off by default) to have the Notes tab and the PDF logbook show your notes with Markdown formatting. The formatting is for display only: your notes are still saved, searched and exported exactly as you typed them, and turning the setting off shows them as plain text again.

The supported formatting includes:

| You type | You get |
|----------|---------|
| `# Title`, `## Section`, `### Subsection` | Headings |
| `**bold**`, `*italic*`, `~~struck~~` | **Bold**, *italic*, ~~strikethrough~~ |
| `` `code` `` | Inline code |
| `[BlueDive](https://example.com)` | A link |
| `- item` or `* item` | Bullet list (filled disc, hollow circle, then square as lists are nested) |
| `1. item` | Numbered list, starting from the number you type |
| `> text` | Quote, with a bar beside it |
| ```` ``` ```` or `~~~` fences | Code block |
| `---` on its own line, after a blank line | Horizontal rule |
| a pipe table (`\| A \| B \|` with a `\|---\|---\|` row) | Table, with column alignment from `:--`, `:-:` and `--:` |

A few points to know:

- **Every line break you type is kept**, as in GitHub comments, so notes written line by line read as they did in plain text.
- Otherwise standard Markdown rules apply: a line followed directly by `---` becomes a heading, and a numbered list continues across a blank line.
- HTML is shown as typed, not interpreted.
- A table too wide for the screen scrolls sideways.
- A line such as ```` ```ls``` was the command ```` is not taken for a code block: only a fence on its own line starts one.
- VoiceOver reads each list item with its marker (for example "Bullet, Green turtle" or "1., Descend").

### The format bar

When **Format notes as Markdown** is on, the **Edit Notes** sheet also helps you write Markdown (with the setting off, it is the plain editor):

- **Format bar** — buttons for **Bold**, **Italic**, **Strikethrough**, **Inline Code**, **Web Link**, a **Heading** menu (**Heading 1** to **Heading 3**), **Bulleted List**, **Numbered List**, **Quote**, **Code Block**, **Table** and **Horizontal Rule**. Each button adds the Markdown markers to the word at the cursor or to every selected line, after a line's list, heading or quote marker. Pressing it again removes them.
- **Edit / Preview** — switch to **Preview** to see the note as the Notes tab will show it, then back to **Edit** to keep typing.
- **Markdown Syntax** — the **?** button at the end of the bar opens a reference of what to type and how it looks, for every style.
- **Lists** — pressing Return on a bullet, numbered or quoted line starts the next item; on an empty item, it steps back one level (or ends the list).
- **Undo** — every button and automatic list marker can be undone and redone (on iPhone and iPad with ⌘Z, a shake or the keyboard's undo button).

The bar only edits the text you see: your notes are still saved as plain text. On iPhone and iPad, when the keyboard is closed, the first tap on a format button brings the editor back; tap again to apply it. **Strikethrough** and **Inline Code** do nothing when a `~` or `` ` `` already touches the text (for example `~20 m`), so they never start a code block by accident.

## Searching notes

Notes can be included in the dive list search with **Settings → Dive Profile → Search dive notes**. Searching works on the notes as you typed them, whether or not Markdown formatting is on. See [Searching & Filtering Dives](Filtering-Dives).

## Notes in exports

Notes are exported exactly as you typed them to BlueDive XML and UDDF. In the PDF logbook (see [Exporting a Dive](Exporting-a-Dive)):

- Notes are formatted as Markdown when **Format notes as Markdown** is on, and printed as plain text otherwise. Links stay clickable. A table too wide for the page prints one row per line.
- Notes that fit on the first page print as before, shrinking the text slightly if needed.
- Notes too long for the first page continue on extra pages titled **NOTES (CONTINUED)**, at the normal text size. Each extra page repeats the page header (dive number and rating) and the footer (signature lines).

## Related pages

- [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab)
- [Exporting a Dive](Exporting-a-Dive)
- [Searching & Filtering Dives](Filtering-Dives)
- [Settings Overview](Settings-Overview)
