# Mori's Library
A 2D action boss-rush game set inside a magical library, built on a hand-crafted C++ engine.

![banner](Project/assets/banner.png)

![Language](https://img.shields.io/badge/language-C%2B%2B-blue)
![Release](https://img.shields.io/badge/release-1.0.0-brightgreen)

**[Download (Windows)](https://github.com/Git-Mere/Mori-s-library/releases/tag/1.0.0)** · **[Gameplay video](https://youtu.be/XoSEWcx3OYI)**

## Highlights

- Hand-written C++ engine on OpenGL 4.5 with no third-party engine
- Collisions among 5 collider shapes resolved by polymorphic double dispatch onto 15 pairwise routines
- 7 bosses built as finite state machines with 24 attack states, with bullet patterns generated from polar coordinates
- Data-driven content: 148 sprite files and 156 animation files read by the engine's own parsers

## My Role

Team of 4 (DigiPen game project, Sep 2023 - Jul 2024). I was the **Game and Engine Design Leader**: I built and maintained the C++ engine (rendering, components, game states, collision, content pipeline) and wrote the engine manual, while three teammates built bosses and art on top of it.

## Features

- **Custom C++ game engine** — hand-built rendering pipeline, component system, game state manager, and collision detection written from scratch with no third-party engine
- **5+ distinct boss stages** — each book in the library holds a unique boss with its own attack patterns and phases (Slime, Fighter, Sphinx, Summoner, Captain, Lucifer, and more)
- **Parrying mechanic** — deflect enemy projectiles at the precise moment to open a counter-attack window
- **Dash-and-attack combat** — movement and combat on separate bindings for deliberate, readable controls
- **Custom GLSL shaders** — per-stage visual effects including noise distortion, whirl, dark vignette, hit flash, and atmospheric basement effects

## Demo

[![Watch the video](https://img.youtube.com/vi/XoSEWcx3OYI/0.jpg)](https://youtu.be/XoSEWcx3OYI)

## Built With

- **C++** — core language for the engine and all game content; chosen to have direct control over memory, rendering, and performance without an off-the-shelf engine
- **GLSL** — hand-written vertex and fragment shaders for per-stage visual effects (noise, whirl, basement atmosphere, hit flash, and more)
- **Visual Studio** — IDE and build system; the project ships as a `.sln` / `.vcxproj` solution
- **Aseprite** — pixel art and sprite animation authoring for all in-game assets

## Getting Started

### Play (no build required)

1. Go to the [Releases](https://github.com/Git-Mere/Mori-s-library/releases/tag/1.0.0) page.
2. Download **Release.zip**.
3. Extract and run the executable inside.

**Controls**

| Key | Action |
|-----|--------|
| Arrow keys | Move |
| `Z` | Dash / Attack |
| `X` | Parry |

### Build from source

**Prerequisites**
- Windows
- Visual Studio with the C++ Desktop Development workload

**Steps**

1. Clone or download the repository.
2. Open `Project/Mori's Library.sln` in Visual Studio.
3. Build the solution and run.

## What I Learned

**Building an engine subsystem by subsystem.**
Starting from a blank project meant every system — `GameStateManager` for scene transitions, `GameObjectManager` and component-based `GameObject` hierarchy for entity logic, and a texture / sprite / animation pipeline for Aseprite asset playback — had to exist before a single frame of game content could appear on screen. The tightest challenge was the rendering loop: the graphic pipeline had to upload mesh and texture data to the GPU, bind the correct GLSL shader per object, and maintain draw order correctly. Debugging failures here showed up as blank screens or corrupted quads, with no error message to point at the cause; tracing the pipeline stage by stage taught me to reason about GPU state explicitly.

**Writing collision detection from first principles.**
Rather than using a physics library, I implemented separate routines for rectangle, circle, line, polygon, and point collisions. Edge cases — particularly line-vs-polygon intersections and the tight timing window of the parrying hit detection — didn't reveal themselves until tested against actual boss attack trajectories. Working through those failures made the math concrete in a way isolated exercises hadn't.

**Maintaining a shared engine layer while teammates build content on top of it.**
Three teammates built boss content and art while I maintained the engine. Keeping base interfaces such as `Component`, `Skill`, and `GameState` stable enough that teammates could extend the engine without breaking one another's work — under a real project deadline — was a practical lesson in API design that textbook exercises don't replicate.

## License

No license has been specified for this repository.