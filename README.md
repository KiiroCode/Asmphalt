# Asmphalt

A 2D top-down racing game written from scratch in **x86 assembly** (MASM syntax), for DOS: 320 × 200, video mode 13h, three laps against a bot.

## What is in it

- A track assembled from straight and corner pieces laid on an 8 × 5 grid: the bot reads the same list of pieces to find its way.
- Wall collisions detected by pixel colour, so the car cannot leave the track.
- An ice section on which the car cannot turn.
- An opponent that follows the circuit, with player and bot collisions.
- A screen showing the keys, then a countdown before the race.

The hardest parts were the collisions between the two cars, and transparent pixels in the car sprite.

## Controls

| Key | Action |
|---|---|
| `Z` `Q` `S` `D` | Drive (AZERTY layout) |
| `*` | Quit |

## Files

| File | Role |
|---|---|
| `game.asm` | The game: circuit, player, bot, collisions, laps |
| `libgfx.asm` | Drawing library: video modes, sprites |
| `VOITURE.INC` | Car sprites |

## Building

The two `.asm` files are separate modules, to be assembled with a MASM-compatible assembler, linked together, and run in DOSBox (developed with 0.74-3). `game.asm` includes `LIBGFX.INC`, a short file of `extern` declarations for the routines of `libgfx.asm`. It is not in this repository yet, so you need to write it before assembling.

## Next

A circuit editor, diagonal steering, and `W A S D` controls for QWERTY keyboards.

## Licence

Public domain ([Unlicense](LICENSE)). Code comments are in French.
