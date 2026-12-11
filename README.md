# Devastation: Zombies

![Devastation: Zombies Banner](media/banner.png)

**Author:** Jason Thai  
**Engine / Language:** Roblox Studio, Luau

A round-based zombie survival shooter built on Roblox using Luau, featuring a custom weapons framework, server-authoritative combat validation, and wave-based AI.

## Gameplay Showcase

![Gameplay Showcase](media/RobloxScreenShot20230628_210132293.png)

![Gameplay Showcase](media/RobloxScreenShot20231106_215214820.png)

![Gameplay Showcase](media/RobloxScreenShot20231213_212250437.png)

![Gameplay Showcase](media/RobloxScreenShot20240314_140619778.png)

![Gameplay Showcase](media/RobloxScreenShot20240425_204152615.png)

![Gameplay Showcase](media/RobloxScreenShot20240509_024947766.png)

## Architecture & Key Systems

* **ReplicatedStorage (src/ReplicatedStorage)** — Shared weapon configurations, utility modules, and client-server remotes.
* **ServerScriptService (src/ServerScriptService)** — Server-authoritative game loop, combat validation, and zombie wave AI.
* **ServerStorage (src/ServerStorage)** — Server-only assets and backend modules.

## Notice

This repository contains **Luau source code only** for portfolio review. Maps, 3D models, animations, and .rbxl place files are intentionally excluded.  
© 2026 Jason Thai. All rights reserved.
