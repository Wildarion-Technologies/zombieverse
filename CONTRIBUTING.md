# Contributing & Workflow Guide

Thanks for keeping **ZOMBIEVERSE** clean and organized!

## Core Principles
1. **Design before code:** Do not open `03-game/` implementation work before the matching doc in `01-design/` is agreed upon.
2. **Protect the MVP:** Every new feature or idea must be labeled **`MVP`** or **`LATER`**. Move non-essential ideas to `LATER` rather than delaying the 10-minute playable build.
3. **One source of truth:** Record major choices in [05-tracking/decisions.md](05-tracking/decisions.md) and link to them elsewhere.
4. **Track asset licenses:** Any 3D model, texture, animation, font, or audio file added to the project must be entered into [02-art-and-audio/license-log.md](02-art-and-audio/license-log.md).
5. **No secrets or giant builds in Git:** Never commit `.keystore`, API keys, `.apk`/`.aab` builds, or Unity `Library/` folders.

## Commit Message Style
Use short, clear prefixes:
- `docs:` — design docs, storyboard, README, tracking updates
- `art:` — reference art, shaders, models, audio
- `feat:` — new gameplay/VR feature
- `fix:` — bug or comfort/performance fix
- `chore:` — tooling, gitignore, repo setup
