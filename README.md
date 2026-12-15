# Play / Breathe

A small Notion-friendly widget that switches between an animated Pokémon visitor and a breathing orb.

## Play

- A new Pokémon visitor each hour
- Animated Pokémon Showdown sprites
- Occasional shiny visitors
- Time-of-day ambient colors for dawn, morning, noon, afternoon, evening, and night
- Calm, adaptive sprite playback that tones down faster battle animations
- Hover, click, and occasional idle reactions
- Varied reactions including punctuation, music, text faces, hearts, stars, and occasional type-related symbols
- Smooth entrance and departure animations

## Breathe

Four breathing patterns:

- **Coherent** — 5 in · 5 out
- **Box** — 4 in · 4 hold · 4 out · 4 hold
- **4-7-8** — 4 in · 7 hold · 8 out
- **Relax** — 4 in · 6 out

The orb expands and contracts with each breathing phase and displays the current action and countdown.

## Switching Modes

Double-click anywhere in the active scene to switch between **Play** and **Breathe**.

The last selected mode is remembered in the browser.

## Appearance

- Designed to blend into Notion
- Light and dark theme support
- Time-aware ambient colors in Play mode
- Responsive sizing for the Pokémon visitor and breathing orb
- Reduced-motion support

## URL Options

Useful for testing or choosing a specific state:

- `?mode=pokemon`
- `?mode=breathing`
- `?theme=light`
- `?theme=dark`
- `?pokemon=25` — show a specific Pokémon
- `?shiny=0` or `?shiny=1`
- `?hour=18` — preview a specific time-of-day ambience
- `?spriteSlow=1.3` — override sprite slowdown
- `?demo=enter`
- `?demo=leave`
- `?demo=transition`

Options can be combined:

`?mode=pokemon&pokemon=25&hour=18&shiny=0`

## Sources

Play mode uses PokéAPI data and animated sprites from the PokéAPI sprites repository, including Pokémon Showdown battle animations from the Smogon community.
