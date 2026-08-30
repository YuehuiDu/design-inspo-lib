# Card template

Write every card to `~/.claude/visual-library/cards/<slug>.md` using this exact
shape. Slug is `owner-repo`, lowercased, non-alphanumerics collapsed to `-`.

```markdown
---
name: <slug>
title: <human title, how you'd refer to it out loud>
url: <canonical github url>
kind: claude-skill | plugin | demo-repo | library | art-repo | tool
added: YYYY-MM-DD
stack: [three.js, webgl, react]      # runtime/deps that matter for adoption
vibe: [volumetric, retro-crt, glitch] # what it LOOKS like — the recall key
effort: low | medium | high           # honest cost to get something on screen
status: unexplored                    # unexplored | tried | shipped-with
---

## What it is

Two or three sentences. Concrete. What does it actually put on the screen.

## Best for

- Bulleted. Specific project situations, not adjectives.

## Not for

- The single most useful section for recall. When would reaching for this be
  the wrong call? Weight, license, mobile perf, learning curve, style lock-in,
  abandoned repo — name it.

## Getting started

Shortest honest path from zero to something visible. Install command, entry
demo, the one file to read first.

## Notes

Stars/last-commit if they signal health. Standout demos. Related cards as
[[other-slug]]. Anything you noticed that the README does not say.
```

## Rules for filling it in

- **Never invent.** If the repo does not tell you the vibe or the effort, say
  `unknown` and mention it in the report — do not guess to make the card look
  complete.
- **`vibe` is the recall key.** Spend the most care here. Use visual adjectives
  a person would actually say when describing a screen they want: `wireframe`,
  `iridescent`, `brutalist`, `hand-drawn`, `low-poly`, `neon-noir`, `paper`,
  `liquid`, `terminal`. Reuse tags that already exist in the index before
  minting new ones.
- **`Not for` is never empty.** If nothing else, note the license, the bundle
  size, or that it is a demo rather than a maintained library.
