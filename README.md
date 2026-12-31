# The Sims-Like — tile-map and editor prototype

An early Unity/C# experiment inspired by life-simulation and building games. It focuses on prototyping the world representation and tooling rather than recreating a complete commercial game.

## Core implementation
- `Assets/Scripts/TileMap/MapGenerator.cs`: configurable rectangular tile generation and outline spacing.
- `Assets/Editor/MapEditor.cs`: custom Unity Inspector calling the generator.
- `Assets/Scripts/Managers/ClickManager.cs`: input/raycast and early object-placement plumbing.
- `Assets/Scenes/Demo.unity`: demonstration scene.

The generator uses two nested loops, so creating the grid takes time proportional to the number of tiles. The custom editor demonstrates early interest in tools that shorten iteration for designers.

## Reproduction and limits
Archived editor version: **Unity 5.6.1f1**. Open a copy with the original editor when available; importing directly into a modern version can require migration. The object-placement path is incomplete, and neither a playable simulation nor a modern build is claimed. Included Standard Assets remain third-party material.
