# zm8-showcase
Game Maker 8 inspired game engine

zm8 (pronounced "zmate") is a game engine and editor for 2D and 3D games, inspired by the directness
of GameMaker 8 and written from scratch in Zig. Make sprites, objects, rooms and
scripts, press F5, and your game runs.

> This repository showcases the engine. The engine's source is not public.

## Screenshots

### A game running

A first-person prototype made with the engine.

| ![First-person view holding a crowbar](screenshots/game-crowbar.png) | ![First-person view holding a cannon, with fire effects](screenshots/game-cannon.png) |
|---|---|

### Building levels in 3D

![Room editor in 3D with the fly camera and tile hotbar](screenshots/room-editor-3d.png)

### The same room in 2D

![Room editor in 2D](screenshots/room-editor-2d.png)

### Code and object events

![Object editor with event code beside a script](screenshots/code-editor.png)

### Sprites

![Sprite editor with frame timeline and animation preview](screenshots/sprite-editor.png)

### Music

![Piano-roll music editor with voice settings](screenshots/music-editor.png)

### Data tables

![Table editor](screenshots/table-editor.png)

## One window, all the tools

- Dockable editor with visual editors for sprites, rooms, objects, tables,
  paths, fonts, sounds and music
- Built-in paint tool with animation timeline, onion skinning and collision masks
- Waveform editor and piano-roll music editor
- Code editor with highlighting, completion, signature help, formatting and
  go-to-definition
- Debugger with breakpoints, stepping, variables and watches
- Searchable built-in documentation (F1) and project-wide search (Ctrl+P)

## ZML, its own scripting language

Dynamically typed and familiar to GML users, with additions such as structs,
enums, tuples, `select` expressions, `defer` and first-class functions. When a
script isn't fast enough, drop down to native Zig modules.

## 2D and 3D

- Sprites, tiles with automatic terrain rules, surfaces, views and particles
- 3D levels built from tiles: floors, ramps, walls and ceilings, edited in a
  3D view with a first-person fly camera
- 3D drawing with lights, fog, shadows and post effects
- Custom shaders in the engine's shading language, ZSL
- Rendering on SDL3 GPU with Vulkan

## The rest of the box

- Keyboard, mouse, gamepad and rebindable input actions
- Multiplayer with host/join codes and a self-hostable relay server
- Data structures, tables, JSON, file access and included files
- Export to a packaged game
- Projects are plain files in a folder, so they diff and merge with git
