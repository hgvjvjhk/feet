# Barnyard Zombie Survival - Complete Game Architecture Plan

## Overview
A browser-based 3D FPS zombie survival game built with Three.js, featuring wave-based gameplay, multiple weapons, and a barnyard setting.

---

## Technology Stack

| Component | Technology | Rationale |
|-----------|------------|-----------|
| 3D Rendering | Three.js | Best balance of performance, features, and ease of use for browser 3D |
| Game Logic | Vanilla JavaScript ES6+ | No build tools needed, runs directly in browser |
| UI Layer | HTML5/CSS3 | Clean separation from 3D canvas |
| Audio | Web Audio API | Spatial audio for immersive experience |
| Physics | Custom collision detection | Lightweight, sufficient for FPS mechanics |

---

## Project File Structure

```
feet/
├── index.html              # Main game page
├── css/
│   └── styles.css          # UI styling, HUD, menus
├── js/
│   ├── main.js             # Entry point, game initialization
│   ├── game/
│   │   ├── Game.js         # Main game loop, state management
│   │   ├── InputManager.js # Keyboard/mouse handling
│   │   └── AudioManager.js # Sound effects, music
│   ├── player/
│   │   ├── Player.js       # Player controller, health, movement
│   │   ├── Camera.js       # First-person camera with mouse look
│   │   └── WeaponManager.js# Weapon switching, inventory
│   ├── weapons/
│   │   ├── Weapon.js       # Base weapon class
│   │   ├── MeleeWeapon.js  # Knife, axe base
│   │   ├── RangedWeapon.js # Gun base with ammo
│   │   ├── Knife.js        # Fast, low damage
│   │   ├── FireAxe.js      # Slow, high damage
│   │   ├── Pistol.js       # Balanced, common ammo
│   │   ├── Shotgun.js      # High damage, spread, slow
│   │   └── AssaultRifle.js # Automatic, medium damage
│   ├── enemies/
│   │   ├── Zombie.js       # Base zombie class
│   │   ├── BasicZombie.js  # Standard enemy
│   │   ├── FastZombie.js   # Quick but weak
│   │   ├── TankZombie.js   # Slow, high HP
│   │   └── ZombieSpawner.js# Wave management, spawning logic
│   ├── world/
│   │   ├── Scene.js        # Three.js scene setup
│   │   ├── Lighting.js     # Atmospheric lighting
│   │   ├── Map.js          # Barnyard layout
│   │   ├── Buildings.js    # Barn, shed, farmhouse
│   │   ├── Props.js        # Hay bales, fences, tractors
│   │   └── AmmoCrate.js    # Collectible ammo spawns
│   ├── ui/
│   │   ├── HUD.js          # Health, ammo, wave display
│   │   ├── Crosshair.js    # Dynamic crosshair
│   │   └── GameMenu.js     # Start, pause, game over screens
│   └── utils/
│       ├── Collision.js    # AABB and raycast collision
│       ├── ObjectPool.js   # Performance optimization
│       └── MathUtils.js    # Vector helpers
└── assets/
    └── README.md           # Note: All assets generated procedurally
```

---

## Core Systems Architecture

### 1. Game Loop and State Management

```
Game States:
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   MENU      │───>│   PLAYING   │───>│  GAME_OVER  │
└─────────────┘    └─────────────┘    └─────────────┘
       ^                  │                  │
       │                  v                  │
       │           ┌─────────────┐           │
       │           │   PAUSED    │           │
       │           └─────────────┘           │
       └─────────────────────────────────────┘
```

**Game Loop Structure:**
- Fixed timestep: 60 FPS target
- Delta time compensation for smooth movement
- Separate update and render phases

### 2. Player Controller System

**Movement:**
- WASD: Directional movement
- Shift: Sprint (1.8x speed, drains stamina)
- Space: Jump (with gravity)
- Mouse: Look around (pointer lock)

**Player Stats:**
```javascript
{
  health: 100,
  maxHealth: 100,
  stamina: 100,
  speed: 5,
  sprintMultiplier: 1.8,
  jumpForce: 8,
  gravity: 20
}
```

### 3. First-Person Camera

- Pointer Lock API for mouse capture
- Smooth mouse look with sensitivity settings
- Camera bob while walking/running
- Pitch clamped to prevent over-rotation
- Attached to player collision capsule

### 4. Weapon System

**Weapon Hierarchy:**
```
Weapon - base
├── MeleeWeapon
│   ├── Knife      - damage: 25, range: 2m, speed: fast
│   └── FireAxe    - damage: 60, range: 2.5m, speed: slow
└── RangedWeapon
    ├── Pistol     - damage: 20, ammo: 12/60, semi-auto
    ├── Shotgun    - damage: 80, ammo: 6/24, pump, spread
    └── AssaultRifle - damage: 15, ammo: 30/120, full-auto
```

**Ammo Types:**
- Pistol ammo (shared with assault rifle for simplicity)
- Shotgun shells
- Ammo crates spawn randomly, contain random ammo type

**Weapon Switching:**
- 1-5 keys for direct selection
- Mouse wheel to cycle
- Brief switch animation delay

### 5. Zombie AI System

**Zombie Types:**

| Type | Health | Speed | Damage | Spawn Wave |
|------|--------|-------|--------|------------|
| Basic | 50 | 3 | 10 | 1+ |
| Fast | 30 | 6 | 8 | 3+ |
| Tank | 200 | 2 | 25 | 5+ |

**AI Behavior State Machine:**
```
     ┌──────────────────────────────────┐
     v                                  │
┌─────────┐   detect   ┌──────────┐   attack range   ┌──────────┐
│  IDLE   │──────────>│  CHASE   │─────────────────>│  ATTACK  │
└─────────┘           └──────────┘                  └──────────┘
                           │                              │
                           │ lost sight                   │ cooldown
                           v                              │
                     ┌──────────┐                         │
                     │  WANDER  │<────────────────────────┘
                     └──────────┘
```

**Pathfinding:**
- Simple steering behavior toward player
- Obstacle avoidance using raycasts
- No complex navmesh needed for open barnyard

### 6. Wave System

**Wave Progression:**
```javascript
// Wave Formula:
// zombieCount = baseCount + wave * 2
// zombieHealth = baseHealth * 1 + wave * 0.1
// zombieSpeed = baseSpeed * 1 + wave * 0.05
// spawnRate = baseRate * 1 - wave * 0.02 -- Faster spawns
```

**Wave Flow:**
1. Wave announcement (3 second countdown)
2. Zombies spawn from map edges
3. Kill all zombies to complete wave
4. 10-second break for looting/reloading
5. Next wave begins

**Special Events (every 5 waves):**
- Boss wave: Extra Tank zombies
- Swarm wave: Double Fast zombies
- Ammo bonus: Extra crates spawn

### 7. Barnyard Map Design

**Map Layout - Top-Down View:**
```
┌────────────────────────────────────────────────────────┐
│                    SPAWN ZONE - North                  │
│  ┌─────────┐                              ┌─────────┐  │
│  │         │         HAY BALES            │  SILO   │  │
│  │  SHED   │           ░░░░               │         │  │
│  │         │         ░░░░░░               └─────────┘  │
│  └─────────┘                                           │
│                                                        │
│        TRACTOR                                         │
│          ▓▓                    ┌───────────────────┐   │
│                                │                   │   │
│   FENCE LINE                   │      BARN         │   │
│   ═════════                    │                   │   │
│                                │                   │   │
│                                └───────────────────┘   │
│                                                        │
│    ┌─────────────┐                                     │
│    │             │        WATER TROUGH                 │
│    │  FARMHOUSE  │            ▒▒▒                      │
│    │   - start   │                                     │
│    └─────────────┘                                     │
│                    SPAWN ZONE - South                  │
└────────────────────────────────────────────────────────┘
```

**Map Dimensions:** 80m x 60m playable area

**Key Locations:**
- **Farmhouse**: Player spawn, good defensive position
- **Barn**: Large interior, ammo crate spawn point
- **Shed**: Tight space, risk/reward for loot
- **Hay bales**: Dynamic cover
- **Tractor**: Climbable for height advantage

**Ammo Crate Spawns:** 5 fixed locations that respawn crates every 2 waves

### 8. 3D Graphics Approach

**Visual Style:**
- Low-poly aesthetic but with smooth shading
- Warm, slightly desaturated color palette
- Procedurally generated geometry (no external models)
- Atmospheric fog for depth

**Building Construction:**
- Box geometry with beveled edges
- Textured using canvas-generated textures
- Simple normal maps for wood grain effect

**Zombie Appearance:**
- Capsule body with limbs
- Animated using skeletal-like transforms
- Green-tinted skin, tattered clothing colors
- Ragdoll on death

**Lighting:**
- Directional light (sun, warm orange)
- Hemisphere light (ambient)
- Point lights in buildings
- Optional: Flashlight attachment to weapons at night

### 9. UI/HUD Design

**HUD Layout:**
```
┌─────────────────────────────────────────────────────┐
│ WAVE 5                                KILLS: 47     │
│                                                     │
│                                                     │
│                                                     │
│                        +                            │
│                   - crosshair -                     │
│                                                     │
│                                                     │
│                                                     │
│ ████████████░░░░  HP: 75/100                        │
│ RIFLE  30/120 ▮▮▮▮▮▮▮▮▮▮                            │
└─────────────────────────────────────────────────────┘
```

**Menu Screens:**
- Main Menu: Start, Controls, Settings
- Pause Menu: Resume, Restart, Main Menu
- Game Over: Score, Waves Survived, Play Again

### 10. Audio System

**Sound Categories:**
- Weapon sounds (fire, reload, melee swing)
- Zombie sounds (groans, attack, death)
- Ambient (wind, creaking barn)
- UI feedback (pickup, wave start)

**Implementation:**
- Web Audio API with AudioContext
- Spatial audio for 3D positioning
- Procedural sounds using oscillators where possible
- Optional: Load audio files for key effects

---

## Implementation Order

The following is the recommended build order for Code mode:

### Phase 1: Foundation
1. Set up index.html with Three.js CDN import
2. Create basic Three.js scene with camera and renderer
3. Implement pointer lock and first-person camera controls
4. Add basic ground plane and skybox

### Phase 2: Player
5. Create player controller with WASD movement
6. Add jumping and gravity
7. Implement sprint and stamina
8. Add player collision with world

### Phase 3: Map
9. Build barnyard ground with grass texture
10. Create farmhouse geometry
11. Create barn geometry
12. Add shed, silo, and props
13. Place hay bales and fences
14. Add lighting setup

### Phase 4: Weapons
15. Create base weapon class
16. Implement knife (melee)
17. Implement fire axe (melee)
18. Implement pistol with shooting
19. Implement shotgun with spread
20. Implement assault rifle with auto-fire
21. Add weapon switching system
22. Create weapon view models (first-person arms)

### Phase 5: Enemies
23. Create basic zombie with model
24. Implement zombie AI (chase, attack)
25. Add zombie damage and death
26. Create fast zombie variant
27. Create tank zombie variant
28. Implement zombie spawner

### Phase 6: Game Systems
29. Create wave management system
30. Implement difficulty scaling
31. Add ammo crate system
32. Create health pickup system

### Phase 7: UI
33. Create HUD (health, ammo, wave)
34. Implement crosshair
35. Create main menu
36. Create pause menu
37. Create game over screen

### Phase 8: Polish
38. Add hit feedback effects
39. Implement screen shake
40. Add muzzle flash effects
41. Create blood splatter particles
42. Add zombie death animations
43. Implement audio system
44. Add ambient sounds
45. Performance optimization
46. Final testing and balance

---

## Technical Considerations

**Performance Targets:**
- 60 FPS on mid-range hardware
- Max 50 zombies on screen
- Object pooling for bullets and particles
- LOD for distant objects

**Browser Compatibility:**
- Chrome, Firefox, Edge, Safari
- Pointer Lock API required
- WebGL 2.0 preferred, fallback to 1.0

**Mobile Note:**
- Not designed for mobile (requires mouse/keyboard)
- Could add touch controls in future iteration

---

## Controls Reference

| Key | Action |
|-----|--------|
| W/A/S/D | Move forward/left/backward/right |
| Mouse | Look around |
| Left Click | Attack/Fire |
| Right Click | Aim (optional zoom) |
| R | Reload |
| Shift | Sprint |
| Space | Jump |
| 1-5 | Select weapon |
| Scroll | Cycle weapons |
| E | Interact/Pickup |
| Escape | Pause menu |

---

## Ready for Implementation

This plan provides a complete roadmap for building the Barnyard Zombie Survival game. Switch to Code mode to begin implementation following the phase order outlined above.
