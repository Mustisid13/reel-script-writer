# reel-script-writer

A [Claude Code](https://claude.com/claude-code) skill that writes short vertical video scripts (Reels, Shorts, TikTok)
for completion rate and shares, and scores each one before you see it.

It won't promise a million views; nothing can. It works on the two signals platforms push on: how many viewers
finish the video, and how many send it to someone.

## What it does

1. Finds one specific loss in your topic (an amount, a time, an item) and one tip.
2. Writes 5 hooks in 5 different shapes and scores them on 5 levers: withhold, stakes, break prediction,
   about them, believable.
3. Maps the beats on a "start at 70, spike to 90 by 10 seconds, no middle climax" arc with a loop ending.
4. Writes the voiceover with emotion tags for TTS.
5. Scores it out of 100 and rewrites anything under 80.
6. Writes the script, caption, automation note and a render brief row.

## Install

Copy the skill folder into your project or user skills directory:

```bash
git clone https://github.com/Mustisid13/reel-script-writer.git
```

```bash
mkdir -p ~/.claude/skills && cp -r reel-script-writer/skills/reel-script-writer ~/.claude/skills/
```

Then create `reel-config.json` in your project (see `skills/reel-script-writer/config.example.md`) and ask Claude
to "write the reel about ...".

## Files

| File | Holds |
|---|---|
| `SKILL.md` | Workflow and gotchas |
| `hooks.md` | The 5 levers, 9 hook shapes, emotion palette |
| `structure.md` | Beat sheet, loop rules, timing |
| `scorecard.md` | The 100-point gate with a worked example |
| `output.md` | File templates |
| `config.example.md` | Your characters, language, rules, paths |

The point weights are a starting guess. Compare scores against your real completion rates after a few posts and
adjust them.

## License

MIT
