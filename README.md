# Ice

A 2D game built with [MonoGame](https://monogame.net/) (`MonoGame.Framework.DesktopGL`) targeting .NET 8.0.

## Project Structure

- `Game1.cs` — Main game loop, 1920×1080 virtual resolution scaling, fullscreen setup, and background music
- `Player.cs` — Player logic and movement
- `LevelManager.cs` — Level management and progression
- `TileMap.cs` — Tile map handling
- `ParticleManager.cs` — Particle effects
- `TimeToCompleteManager.cs` — Completion time tracking
- `UIManager.cs` — UI rendering and interaction
- `Content/` — Game assets (textures, audio, etc.)
- `Tile Maps/` — Level tile map data

## Prerequisites

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/anton-sjoberg/ice.git
   cd ice
   ```

2. Run the game:
   ```bash
   dotnet run
   ```
