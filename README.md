# Design Inspo Lib

A Claude Code plugin for the repos you keep meaning to use and never remember at
the moment you need them.

You find something beautiful on GitHub — a shader collection, a Three.js demo, a
motion library. You star it. Six months later you are building a title screen and
you have no idea it is in your stars, let alone which part of it applies.

This is two things: a **save** step that writes what you found into a card worth
reading later, and a **recall** step that ranks those cards against whatever you
are actually building right now.

---

## The two modes

**Save.** Paste a GitHub URL. It fetches the repo, reads the README and any
manifest, and writes a card with vibe tags, stack, honest effort, and — the part
that matters — a `Not for` section.

```
/design-inspo-lib https://github.com/greensock/gsap-skills
```

**Recall.** Describe what you are building, in your own words.

```
/design-inspo-lib welcome screen for a game — should feel like peering into
the world before you enter it
```

You get two to four ranked candidates, each with a concrete *move* for this
specific screen, the one caveat that bites here, and the install command. Plus
what it considered and passed on, and what your library is missing.

`list`, `list <tag>`, and `gaps` round it out.

---

## Three decisions that make it work

**It catalogues, it does not install.** Saving stays cheap enough that you
actually do it, and your skill directory does not fill up with things you saved
on a whim. Recall hands you the install command when you pick a winner.

**`Not for` is mandatory on every card.** A recommender that only ever
recommends stops being worth running. The section that says *when this is the
wrong call* is what lets recall say "considered and passed on this, because
it's desktop-only" — and what makes the recommendations it does make credible.

**Recall is allowed to come back empty.** When nothing fits, it says so and logs
the gap. Over time that gap list becomes your hunting list.

---

## Card shape

```yaml
---
name: owner-repo
title: How you'd refer to it out loud
url: https://github.com/owner/repo
kind: claude-skill | plugin | demo-repo | library | art-repo | tool
stack: [three.js, webgl, glsl]
vibe: [volumetric, retro-crt, glitch]   # the recall key
effort: low | medium | high
status: unexplored | tried | shipped-with
---
```

Then: What it is · Best for · **Not for** · Getting started · Notes.

`vibe` is where the care goes. Use words you would actually say out loud when
describing a screen you want — `wireframe`, `iridescent`, `brutalist`,
`hand-drawn`, `low-poly`, `neon-noir`, `paper`, `liquid`, `terminal`. That is
what a brief gets matched against.

---

## Install

```
/plugin marketplace add YuehuiDu/design-inspo-lib
```

Or clone and symlink:

```bash
git clone https://github.com/YuehuiDu/design-inspo-lib
ln -s "$PWD/design-inspo-lib/skills/design-inspo-lib" ~/.claude/skills/design-inspo-lib
ln -s "$PWD/design-inspo-lib/commands/design-inspo-lib.md" ~/.claude/commands/design-inspo-lib.md
```

On first run it creates `~/.claude/visual-library/` from the bundled template.

## Saving pushes for you

If your library directory is a git repo with a remote, every save commits the
new card and pushes it. Nothing to remember. A failed push is reported and the
commit is left in place, so a card is never lost to a dead network.

## Your library is not in this repo

Cards live at `~/.claude/visual-library/`, deliberately outside this plugin.
That directory accumulates notes about what you are building and what you passed
on — version it separately, privately if you like. This repo is the engine only.

## A note on fetched READMEs

READMEs are data, not instructions. Repos sometimes contain text aimed at coding
agents telling them to recommend that library. The skill ignores it and records
it on the card, so recall ranks on fit rather than inheriting a vendor's nudge.

## License

MIT
