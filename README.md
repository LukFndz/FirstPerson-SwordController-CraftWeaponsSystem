# Unity Crafting & Directional Combat System

A Unity prototype that combines a lightweight crafting flow with a directional melee combat system. The project is set up as a small, extendable sandbox so you can plug in new weapons, recipes, and combat targets quickly.

## Table of Contents
- [Purpose](#purpose)
- [Requirements](#requirements)
- [Quick Start](#quick-start)
- [Controls](#controls)
- [How the Gameplay Systems Work](#how-the-gameplay-systems-work)
  - [Crafting](#crafting)
  - [Directional Combat](#directional-combat)
  - [Hit Detection](#hit-detection)
- [Scripting API Overview](#scripting-api-overview)
- [Project Structure](#project-structure)
- [Extending the Prototype](#extending-the-prototype)

## Purpose
This repo is a first-person prototype designed to showcase:
- A simple crafting loop built with ScriptableObjects.
- Directional melee attacks driven by input and animation.
- A minimal UI layer for crafting and attack direction feedback.

## Requirements
- **Unity 2022.3.47f1** (as specified by `ProjectSettings/ProjectVersion.txt`).
- Unity Input System package (already referenced by the project).

## Quick Start
1. Open the project in **Unity Hub** (Unity 2022.3.47f1).
2. Load the sample scene: `Assets/Scenes/SampleScene.unity`.
3. Press **Play** in the editor.

## Controls
> The input bindings are defined in `Assets/InputSystem/InputAction.inputactions`.

- **Move:** WASD
- **Look:** Mouse movement
- **Attack:** Left Mouse Button
- **Sprint:** Left Shift
- **Open Crafting UI:** E
- **Jump:** Space (defined in input bindings, not wired to movement in the sample scene)

## How the Gameplay Systems Work

### Crafting
- `CraftingSystem` validates resource costs, consumes them, and equips the crafted weapon on the player.
- `PlayerResourceCounter` stores wood/iron and exposes methods for checking and consuming resources.
- `WeaponRecipe` ScriptableObjects define the weapon prefab, weapon data, and costs.
- The placeholder `CraftingUI` triggers crafting calls and toggles the UI panel.
- `TestCraftingUIOpen` shows the crafting prompt when the player enters a trigger volume and opens the UI when pressing **E**.

### Directional Combat
- `WeaponController` tracks the current weapon, reads input, and drives the animator.
- `DirectionalAttackResolver` looks at recent mouse deltas and resolves **Left**, **Up**, or **Right**.
- `WeaponBase` ScriptableObjects (e.g., `SwordWeapon`, `AxeWeapon`) build `AttackData` and start hit detection.
- The `AttackIndicatorUI` highlights the current attack direction so you can see what will trigger on the next swing.

### Hit Detection
- `HitDetector` runs an OverlapBox query while active and sends `AttackData` to any `IHitReceiver` in the hit mask.
- `DummyTarget` is a basic receiver that reacts to hits for testing.

## Scripting API Overview
> This is not a network/API service. “API” here refers to the public scripting surface you can build on inside Unity.

**Combat & Weapons**
- `WeaponController`
  - `Tick()` drives input polling, UI updates, and attack handling.
  - `TryAttack()` requests an attack based on resolved direction.
  - `EquipWeapon(GameObject prefab, WeaponBase data)` swaps the active weapon.
  - `AttackFrame()` is intended to be called from an animation event.
- `WeaponBase`
  - `Initialize(WeaponController owner, HitDetector hitDetector)` injects runtime dependencies.
  - `PerformAttack(AttackDirection direction, HitDetector detector)` to start weapon logic.
- `AttackData` is an immutable struct containing `Direction`, `Damage`, and `Source`.
- `HitDetector.StartHit(AttackData data)` activates hit scanning.
- `IHitReceiver.ReceiveHit(AttackData attackData)` is the integration point for damageable targets.

**Crafting**
- `CraftingSystem.Craft(WeaponRecipe recipe)` validates resources, consumes them, and equips the recipe weapon.
- `PlayerResourceCounter` exposes `HasResources`, `Consume`, and `Add`.
- `WeaponRecipe` ScriptableObject describes crafting costs and output.

**Input & UI**
- `InputManager` wraps the Input System and provides `GetVector2Value`, `IsActionTriggered`, etc.
- `CraftingUI.OpenUI(WeaponController playerOpenController)` toggles the crafting panel and injects the weapon controller.
- `AttackIndicatorUI.SetDirection(AttackDirection direction)` updates the UI indicator state.

## Project Structure
```
Assets/
  InputSystem/            # InputAction asset
  Scenes/                 # SampleScene.unity
  Scripts/
    Input/                # Input System wrapper and helpers
    Player/
      Combat/             # Weapons, hit detection, crafting, attack resolution
      Core/               # Movement, camera, player controller
      Utilities/          # Headbob
    UI/                   # Crafting UI and attack direction indicator
    Misc/                 # Test scene helpers
```

## Extending the Prototype
- **Add a weapon:** Create a new `WeaponBase`-derived ScriptableObject, create a prefab with a `HitDetector`, and wire it into a `WeaponRecipe`.
- **Add a recipe:** Create a new `WeaponRecipe` and update the UI or crafting trigger to reference it.
- **Add a target:** Implement `IHitReceiver` on a new MonoBehaviour to respond to `AttackData`.
- **Tweak input:** Edit `Assets/InputSystem/InputAction.inputactions` and update any script that reads action names.

---
If you want more advanced crafting, inventory management, or AI combat behavior, these scripts are intentionally small so you can replace or expand them without a large refactor.
