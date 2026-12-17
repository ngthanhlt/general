# Poke-Breathe

A small Notion-friendly widget with two modes: a visiting Pokémon and a breathing orb.

Double-click or double-tap the widget to switch between **Play** and **Breathe**. The last selected mode is remembered.

## Play

A Pokémon drops by and stays for a while.

- Visitors change on an irregular shared schedule
- A Pokémon stays for at least 30 minutes and can remain for several hours
- The same current visitor appears across devices loading the same GitHub page
- All Pokémon species are eligible
- About 1 in 40 visitors is shiny
- Shiny Pokémon get a small yellow star marker
- Animated Pokémon Showdown sprites are used when available
- Time-of-day ambient colors change throughout the day
- Battle-style terrain is selected from the Pokémon's habitat and types
- Pokémon react to hovering, clicking/tapping, and occasional idle moments
- Each Pokémon has a deterministic temperament: calm, curious, lively, shy, or sleepy

### Terrain

Each Pokémon receives four ranked terrain options based on its habitat and types.

Possible terrain includes:

- Beach
- Beach shore
- City
- Damp cave
- Deep sea
- Desert
- Earthy cave
- Forest
- Ice cave
- Meadow
- Mountain
- River
- Route
- Thunder plains
- Volcano cave

The final terrain is selected from those four with weighted probabilities and positioned using the visible ground-contact area of the sprite.

### Animation Speed

Animated sprites use an adaptive calmer playback speed rather than always playing at their original battle speed.

Hover near the top of the Pokémon scene to reveal:

- `Slower` / `As-is`
- `#25 Pikachu`

On touch screens, tap the same area to reveal the controls temporarily.

`Slower` applies a stronger slowdown. The selected speed mode is remembered on each device.

Clicking the Pokémon number and name opens its Bulbapedia page.

### Reactions

Pokémon can respond with punctuation, music notes, hearts, stars, text faces, and occasional type-related symbols.

Their temperament influences which reactions appear and how frequently they react without locking them into one personality.

## Breathe

A breathing orb for short guided breathing sessions.

The orb expands and contracts with the current phase and displays the action and countdown inside it.

Available patterns:

- **Coherent** — 5 seconds in, 5 seconds out
- **Box** — 4 in, 4 hold, 4 out, 4 hold
- **4-7-8** — 4 in, 7 hold, 8 out
- **Relax** — 4 in, 6 out

The layout adapts to both large displays and short Notion embeds.

## Switching Modes

Double-click or double-tap anywhere in the active scene to switch between **Play** and **Breathe**.

Interactive Pokémon controls are excluded so using the speed selector or Pokémon link does not accidentally switch modes.

The last selected mode is saved locally.

## Appearance

Poke-Breathe is designed to sit quietly inside a Notion page.

- Light and dark mode support
- Responsive sizing
- Time-aware ambient colors in Play mode
- Reduced-motion support
- Soft, transparent backgrounds that blend with the surrounding page

## Files

- `index.html` — switches between Play and Breathe
- `pokemon.html` — Pokémon visitor
- `breathing.html` — breathing orb

## URL Options

### General

- `?mode=pokemon`
- `?mode=breathing`
- `?theme=light`
- `?theme=dark`

### Pokémon

- `?pokemon=25` — force a Pokémon
- `?shiny=1` — force shiny
- `?shiny=0` — force non-shiny
- `?hour=18` — preview a time-of-day background
- `?spriteMode=slower`
- `?spriteMode=as-is`
- `?spriteSlow=1.3` — manual animation slowdown
- `?terrain=off` — hide terrain
- `?terrain=meadow` — force a terrain

Other terrain names can be used in place of `meadow`.

## Sources

Pokémon data comes from [PokéAPI](https://pokeapi.co/).

Animated sprites and battle terrain assets come from [Pokémon Showdown](https://pokemonshowdown.com/) / Smogon.

Pokémon information links open on [Bulbapedia](https://bulbapedia.bulbagarden.net/).
