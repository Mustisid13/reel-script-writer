# Output files

Paths come from `reel-config.json` (`paths`). Defaults below.

## 1. Voiceover: `<paths.scripts>/<episode-id>/script-tagged.txt`

One line per beat, emotion tag first, in the configured language.

```text
[shocked] "A $500 AC, lost on one line. 'I'll think about it!'"
[curious] The mentor laughed. "That AC was one message away."
...
[curious] And last time?
```

## 2. `caption.txt` (in `<paths.episodes>/<episode-folder>/`)

```text
<SERIES> N/30 · <hook, 8 words or fewer> <1 emoji>
<line 2 = rehook: extra value below, not a repeat of the hook, e.g. "Copy-paste message below 👇">

<the copy-paste message or a 3-line tip>

<follow reason, e.g. "A new mistake every day at 9 AM. Follow so you don't make it.">

<disclaimer if characters or numbers are fictional>
<3-5 hashtags>
```

## 3. `automation.md` (same folder)

```markdown
# Automation — <episode-folder>

- **Schedule:** <day, date, time>.
- **Automation needed:** None | Keyword `<WORD>` → DM <freebie + link>. Follow gate: on/off.
- **Comment prompt:** none in the voiceover | keyword in the caption + on screen at the tip card.
- Reply by hand to the first 20 comments within the hour.
```

Use a keyword only with a concrete freebie (a template, checklist or script).

## 4. Render brief row

For whoever animates or edits:
`episode | title band (frame 0) | frame-0 loss prop | one-tip card | win shot`
The frame-0 prop shows the loss without showing the fix.

## Deliver to the user

Hook options (top 2 with lever scores) → final script → beat map with levels → scorecard table → file list.
