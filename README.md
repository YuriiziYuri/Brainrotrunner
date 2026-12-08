# Brainrot Runner

A mobile 3D endless runner for Android: the character runs forward automatically across
three lanes while the player swipes to dodge obstacles, collect coins and travel through biomes.

The game is built and playable: hero models with animations, three biomes with their own
roads and obstacles, menus for picking a hero and a location, music, missions and a shop.

**Unity 6000.3.27f1 (6.3 LTS)** · URP 17.3 · Input System 1.20.1 · C# · Android (portrait, IL2CPP, ARM64, minSdk 24)

## Controls

| Gesture | Action |
|---|---|
| Swipe left / right | Change lane |
| Swipe up | Jump |
| Swipe down | Slide; in mid-air, fast fall |
| Tap | Pause, restart, menu navigation |

In the editor: arrow keys or A / W / S / D, Space to jump, number keys 1 / 2 / 3 to switch biome.

## What's in the game

**Gameplay**
- Automatic run with gradual acceleration, three lanes with a queued input buffer
- Jump and slide driven by custom gravity, with the collider resized while sliding
- Three obstacle types: go around, jump over, slide under
- Endless chunk-based track: no `Instantiate` after the start
- A passable route is guaranteed by the generator — the free lane only moves to a neighbouring one
- Coins form a trail from the old free lane to the new one, hinting at the trajectory
- Collisions report the cause of the loss as text; restart without reloading the scene
- Revive after a loss, and pause

**Content**
- 10 heroes with models and animations; the choice is saved between launches
- 3 biomes: City, Tundra, Savanna — each with its own roads, obstacles, props and sky colour
- A portal for the transition between biomes
- Menu and run music, plus click, level-up and game-over sounds

**Interface**
- Splash screen, main hub, biome select, hero wardrobe, missions, shop
- HUD: score, coins, progress, pause, anchored to `Screen.safeArea`
- Menus are generated from the editor: **Brainrot → Збудувати гарне мобільне UI-меню**

## What's left

- A playtest with another player, without explaining the controls first
- The remaining biomes, up to ten as in the full concept
- Difficulty balance: score thresholds, acceleration pace, obstacle density

## Running the project

1. Open the project in Unity Hub.
2. Open `Assets/brainrotrunner/Scenes/Prototype.unity` and press Play.

APK build: **Brainrot → Build Android APK (Release)**.
Platform settings are applied by **Brainrot → Setup → 1. Apply Android Settings**.

## Structure

```
Assets/brainrotrunner/
  Config/      GameTuning, TrackPalette — numeric parameters, materials, biomes
  Materials/   track and obstacle materials
  Models/      hero, obstacle and prop models
  Scenes/      Prototype.unity
  Scripts/
    Core/         GameManager, GameTuning, GameState, Bootstrap
    Input/        SwipeDetector
    Player/       PlayerMotor, PlayerController, PlayerCollisionProbe,
                  LaneTracker, HeroSwitcher
    Camera/       FollowCamera
    World/        ChunkSpawner, TrackChunk, Obstacle, Coin, BiomePortal, TrackPalette
    Progression/  ScoreSystem, CoinSystem
    UI/           HeroSelectUI, HudView, GameOverView, SafeAreaFitter,
                  BrainrotAudioManager, BrainrotGameplaySystems
    Debug/        TuningOverlay
  Editor/      BrainrotSetup, BrainrotUIBuilder
```

The track, HUD and menus are generated in code, which keeps the scene light and means
`.unity` files never have to be merged by hand.

## Performance

The measurements on a Samsung Galaxy A80 were taken on an early grey-box build, before
models and biomes were added: 59.8 FPS according to `SurfaceFlinger`, worst frame 17.10 ms,
15 restarts in a row without a crash. The current build with art has not been measured on
a device yet.

## Documentation

- [Docs/CoreLoop.md](Docs/CoreLoop.md) — pseudocode of the game loop
