# Ethan y la Mansión Encantada

A voice-controlled 2D puzzle/adventure game built with Godot 4 and the Web Speech API. Play as Ethan and use your voice to solve puzzles in a haunted mansion.

## Status

🟡 **Pre-implementation** — spec and implementation plan written; coding not yet started.

## Tech stack

- Godot 4.x (HTML5 export)
- Web Speech API (browser-native voice recognition)
- Vanilla JavaScript (`web/voice.js`)
- Jest (JS unit tests)
- GUT (GDScript unit tests)
- GitHub Pages (hosting)

## Documentation

- **Design spec:** [docs/superpowers/specs/2026-05-16-voice-haunted-mansion-design.md](docs/superpowers/specs/2026-05-16-voice-haunted-mansion-design.md)
- **Implementation plan:** [docs/superpowers/plans/2026-05-16-voice-haunted-mansion.md](docs/superpowers/plans/2026-05-16-voice-haunted-mansion.md)

## Local development (after Task 1 is executed)

1. Open `project.godot` in Godot 4
2. Press F5 to run
3. Browser opens automatically with the game

## Tests

- JS parser tests: `npm test`
- GDScript tests: open Godot, run GUT panel

## Deployment

Pushed to GitHub Pages via `.github/workflows/deploy.yml` on every push to `main`.
