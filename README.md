# Sharpshooter

Sharpshooter is a first-person shooter (FPS) game developed in Unity where the player explores a 3D map, collects ammo, and fights enemies using three different weapons. The game is a step up from an earlier 2D project, Sky Path, moving into 3D with a first-person camera, enemy AI, a weapon system, and a more complex gameplay loop. The map is imported from the Unity Asset Store, so most of the development time went into gameplay systems and scripting rather than level designing.

In this shooter, the player must make decisions: each weapon is different from the other, ammo is limited so shots can't be wasted, the two enemy types need different responses (robots must be dealt with up close, while turrets must be avoided or destroyed from range), and a destroyable spawn gate gives the player a way to stop the robot waves instead of fighting forever.

## Features
- First-person player controller with movement, camera look, and shooting
- Three balanced weapons (pistol, machine gun, and sniper rifle) built on Scriptable Objects
- Two enemy types with different behaviours: Robots (chase and attack in melee) and Turrets (stay in place and fire laser projectiles from a distance)
- Destroyable spawn gate that creates robots at intervals and triggers an explosion when destroyed
- Ammo and weapon pickups placed around the world
- Health systems for the player (represented through shield UI bars) and enemies
- Main menu, pause menu, game over screen, and win condition
- Explosion effects and sound effects for feedback

## Built With
- Unity engine
- C#
- Visual Studio Code
- Unity Asset Store 

## Project Structure & Scripts
- `PlayerHealth.cs` — Stores the player's current health, handles damage from robot attacks and turret lasers, and triggers the game over sequence through the Game Over Manager
- `WeaponSO.cs` — Scriptable Object storing each weapon's data (weapon prefab, damage, fire rate, and ammo capacity)
- `Weapon.cs` — Attached to weapon objects to handle shooting behavior, muzzle flash, raycasts from the camera, and applying damage
- `ActiveWeapon.cs` — Manages switching weapons, equipping newly picked weapons, firing based on player input, tracking ammo, and enforcing fire-rate limits
- `Pickups.cs` — Tracks ammo boxes and weapons in the world, refills ammo on pickup, and sends references to the active weapon when switching
- `SpawnGate.cs` — Spawns robot prefabs at a fixed interval, has its own health, stops spawning when destroyed, and triggers an explosion


## What I Learned
- 3D game design in Unity and C#
- Object-oriented design (pickup inheritance and shared health scripts)
- Data-driven design (Scriptable Objects)
- Balancing gameplay systems through play testing (weapon damage, fire rates, enemy health, spawn rate, and ammo availability)

## Controls

| Action | Key / Input |
| :--- | :--- |
| **Move Forward** | `W` |
| **Move Back** | `S` |
| **Move Left** | `A` |
| **Move Right** | `D` |
| **Sprint** | `L Shift` |
| **Jump** | `Spacebar` |
| **Aim** | `Mouse` |
| **Fire** | `Left Mouse Button (LMB)` |
| **Open scope** | `Right Mouse Button (RMB)` |
| **Pause Game** | `P` |

## Possible Improvements
- More weapons and more enemy types
- Multiple levels and boss enemies
- Better AI
- Sound and visual polish
- Performance optimisation

**Windows build:** https://drive.google.com/drive/folders/143NwG8QArRJmDs4RzlHh92d0UJrUTsYQ?usp=sharing

**Web build:** https://divyanshu-khoiya29.itch.io/sharp-shooter

**Gameplay video:** https://youtu.be/pAxDal3rvNo

**Note:** Play windows build for better visuals


##Screenshots


<img width="1917" height="1078" alt="Screenshot 2026-12-26 151851" src="https://github.com/user-attachments/assets/93bdf3f9-341e-436a-9494-d6434157e61f" />

<img width="1917" height="1078" alt="Screenshot 2026-12-26 151856" src="https://github.com/user-attachments/assets/b637bb49-2334-4fb5-ad7b-0d24b0039595" />


<img width="1917" height="1078" alt="Screenshot 2026-12-26 151920" src="https://github.com/user-attachments/assets/2a440e6d-f66d-4948-8202-9da338bcfd24" />



