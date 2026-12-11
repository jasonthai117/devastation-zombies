# Devastation: Zombies

![Devastation: Zombies Banner](media/banner.png)

**Author:** Jason Thai  
**Engine / Language:** Roblox Studio, Luau

A story-driven military zombie shooter built on Roblox using Luau, featuring a custom tactical weapons framework, server-authoritative combat validation, and scripted narrative encounters.

## Gameplay Showcase

![Gameplay Showcase](media/RobloxScreenShot20230628_210132293.png)

![Gameplay Showcase](media/RobloxScreenShot20231106_215214820.png)

![Gameplay Showcase](media/RobloxScreenShot20231213_212250437.png)

![Gameplay Showcase](media/RobloxScreenShot20240314_140619778.png)

![Gameplay Showcase](media/RobloxScreenShot20240425_204152615.png)

![Gameplay Showcase](media/RobloxScreenShot20240509_024947766.png)

## Architecture & Key Systems

* **ReplicatedStorage (src/ReplicatedStorage)** — Shared weapon configurations, camera/visual effects modules, and client-server remotes.
* **ServerScriptService (src/ServerScriptService)** — Server-authoritative combat validation, story progression logic, and zombie AI controllers.
* **ServerStorage (src/ServerStorage)** — Server-only assets and backend modules.

## Notice

This repository contains **Luau source code only** for portfolio review. Maps, 3D models, animations, and .rbxl place files are intentionally excluded.  
© 2026 Jason Thai. All rights reserved.
