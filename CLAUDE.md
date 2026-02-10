# CLAUDE.md

## Project Overview

**Puzzle Clash** is a single-file progressive web application — a multiplayer puzzle battle game built with vanilla HTML/CSS/JavaScript and Firebase for real-time online play. The entire application lives in `index.html` (approximately 800 lines).

## Repository Structure

```
/
├── index.html    # Entire application (HTML + CSS + JS)
└── CLAUDE.md     # This file
```

There is no build system, no package manager, and no separate source files. All code is embedded in `index.html`.

## Technology Stack

- **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6+)
- **Rendering:** Canvas API (2D context)
- **Audio:** Web Audio API (tone-based sound effects)
- **Backend:** Firebase 9.22.0 (Realtime Database + Anonymous Auth, loaded via CDN)
- **Font:** Google Fonts (Orbitron)
- **Storage:** localStorage for high scores

## Architecture

The codebase is organized as modules/objects within a single `<script>` tag:

| Module | Purpose |
|--------|---------|
| **Constants** (~line 205) | Grid size (12x6), timing values, color palettes, block symbols |
| **UI** (~line 211) | Screen navigation, toast notifications, DOM helpers |
| **Sound** (~line 215) | Web Audio API sound effects with toggle |
| **FirebaseLoader** (~line 221) | Dynamic CDN loading of Firebase SDK |
| **Online** (~line 227) | Matchmaking, room creation/joining, real-time game sync |
| **SeededRandom** (~line 530) | Deterministic RNG for synchronized online boards |
| **Board** (~line 537) | Core game logic — swapping, gravity, matching, scoring, rendering |
| **CPU** (~line 574) | AI opponent with weighted move evaluation |
| **Game** (~line 578) | Main controller — game loop, input handling, mode management |

### Game Modes

1. **VS CPU** — Single-player against AI opponent
2. **2P Local** — Two players on the same device
3. **Online Random** — Firebase matchmaking queue
4. **Friend Room** — Private room with 4-character code

### Key Game Mechanics

- Players swap adjacent blocks to form matches (3+ in a row/column)
- Matches are eliminated; blocks fall via gravity
- Chain combos multiply score (1.3x per chain level)
- Matches send "junk" attacks to opponent
- Junk blocks rise from the bottom
- Game ends when blocks reach the top of the board

## Development

### No Build Step Required

Open `index.html` directly in a browser or serve with any static HTTP server.

### No Tests

There is no test framework configured. Testing is manual via browser.

### No Linting/Formatting

There are no ESLint, Prettier, or other code quality tools configured.

### Firebase Configuration

Firebase config is embedded at ~line 195 in `index.html`. The project uses:
- **Project ID:** `puzzle-clash-6e5d6`
- **Region:** Asia Southeast 1
- **Services:** Realtime Database, Anonymous Authentication

## Conventions

- **Single-file architecture:** All changes go in `index.html`. Do not split into multiple files.
- **Minified variable names:** Game constants use short names (e.g., `R=12, C=6`). Follow existing naming style.
- **Module pattern:** New features should be added as objects/modules following the existing pattern.
- **No external dependencies via npm:** Libraries are loaded from CDN only.
- **Mobile-first:** The app is a PWA with mobile meta tags, safe area insets, and touch input support. Preserve mobile compatibility.
- **Canvas rendering:** Game visuals use the Canvas 2D API, not DOM elements.

## Common Tasks

- **Modify game logic:** Edit the `Board` object (~line 537)
- **Change AI behavior:** Edit the `CPU` module (~line 574)
- **Update multiplayer sync:** Edit the `Online` module (~line 227)
- **Adjust game constants:** Edit constants at ~line 205 (grid size, timings, colors)
- **Add UI screens:** Add HTML in the `<body>` section and wire up with `UI.show()`
- **Add sound effects:** Extend the `Sound` module (~line 215)
