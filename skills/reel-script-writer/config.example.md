# reel-config.json

Save this as `reel-config.json` in your project root. The skill reads it first and only asks for missing fields.

```json
{
  "series": "30 days, 30 tips",
  "audience": "small shop owners who sell over WhatsApp",
  "language": "Hindi (Devanagari) with English loan words in Latin script",
  "characters": {
    "main": "Sam, a shop owner who keeps losing sales to small mistakes",
    "mentor": "Priya, calm and sharp, explains the fix",
    "rival": "the shop next door"
  },
  "format": "2D cartoon, AI voice",
  "voice": {
    "engine": "ElevenLabs v3",
    "tags": ["shocked", "sad", "firm", "curious", "fast", "happy", "smug", "excited", "confused", "warm"]
  },
  "length_seconds": [20, 25],
  "house_rules": [
    "Every episode is a dialogue between the main character and the mentor",
    "One tip per episode",
    "No product in the plot; at most one caption line",
    "Episodes stand alone, no cliffhangers",
    "Every on-screen price carries an 'example' label"
  ],
  "paths": {
    "scripts": "scripts",
    "episodes": "episodes",
    "analytics": "research"
  }
}
```

Field notes:
- `audience`: the people you want to watch, not your customers if they differ. A video about tools your viewers
  don't use will lose them.
- `house_rules`: things that must never break. The scorecard zeroes the house-rules row if one does.
- `paths.analytics`: notes on what past videos did (completion %, shares). The skill reads the latest one.
