# Poke-Breathe

A small Notion-friendly widget with two modes: an hourly Pokémon visitor and a breathing orb.

## Play

- A new Pokémon visitor each hour
- The same visitor stays for the full hour
- All available Pokémon species are eligible
- Occasional shiny visitors, marked with a small yellow star
- Animated Pokémon Showdown sprites
- Time-based ambient colors for dawn, morning, noon, afternoon, evening, and night
- Battle-style terrain matched to each Pokémon
- Hover, click, and occasional idle reactions
- Smooth entrance and departure animations

### Terrain

Each Pokémon gets four ranked terrain options based on its PokéAPI habitat and types.

The most suitable terrain appears most often:

- **Rank 1:** 52%
- **Rank 2:** 26%
- **Rank 3:** 14%
- **Rank 4:** 8%

Terrain options include:

- Meadow
- Forest
- Route
- City
- Beach
- Beach shore
- River
- Deep sea
- Desert
- Mountain
- Thunder plains
- Damp cave
- Earthy cave
- Ice cave
- Volcano cave

The terrain is positioned from the Pokémon's visible ground-contact area rather than from the sprite canvas, helping different body shapes and poses sit naturally on the battlefield.

### Animation Speed

Pokémon Showdown sprites were designed for battle, so their original animation can be quite fast.

Poke Breathe automatically calms each animation based on:

- the original GIF frame speed
- total loop length
- Pokémon temperament
- time of day

Naturally slower animations stay closer to their original timing, while faster battle animations are slowed more.

Hover near the speed control above the Pokémon to switch between:

- **Slower** — a stronger calming effect
- **As-is** — the normal adaptive calm speed

The selected setting is remembered in the browser.

### Reactions

Each Pokémon has a temperament:

- Calm
- Curious
- Lively
- Shy
- Sleepy

Temperament influences its reactions without limiting it to a single mood.

Reactions can include punctuation, music, simple
