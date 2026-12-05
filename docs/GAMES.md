# Known Game Configuration Paths

This document lists common configuration file locations for popular games. ReFrame uses these paths when searching for config files.

Paths use environment variable placeholders: `%USERPROFILE%`, `%APPDATA%`, `%LOCALAPPDATA%`, `%PROGRAMFILES%`, `%PROGRAMFILES(X86)%`.

---

## Template

When adding a new game:

```markdown
### Game Name

**Engine:** Unreal Engine 4 / Source / Unity / Custom / Unknown

| Platform | Config Path                                           | Format |
| -------- | ----------------------------------------------------- | ------ |
| Steam    | `%LOCALAPPDATA%\GameName\Config\GameUserSettings.ini` | INI    |

**Key settings:**

| Key         | Effect                | Recommended (mid) | Recommended (high) | Overrides engine default? |
| ----------- | --------------------- | ----------------- | ------------------ | ------------------------- |
| ResolutionX | Horizontal resolution | 1920              | 2560               | No                        |

**Engine overrides:** List any keys where this game's behaviour differs from the engine default.
For each override, explain WHY the engine default is wrong for this game (e.g. reset on launch,
custom scaler, broken implementation, deliberate rebalance by the developer).

**Notes:** Version-specific caveats, known bugs, or other considerations.
```

---

## Noita

**Engine:** Falling Everything Engine (custom, in-house at Nolla Games)

| Platform | Config Path                                                               | Format |
| -------- | ------------------------------------------------------------------------- | ------ |
| Steam    | `%USERPROFILE%\AppData\LocalLow\Nolla_Games_Noita\save_shared\config.xml` | XML    |
| GOG      | `%USERPROFILE%\AppData\LocalLow\Nolla_Games_Noita\save_shared\config.xml` | XML    |
| itch.io  | `%USERPROFILE%\AppData\LocalLow\Nolla_Games_Noita\save_shared\config.xml` | XML    |

> **Note:** The `config.xml` inside the game installation folder is a stub with defaults only. The live user config is always in `AppData\LocalLow\Nolla_Games_Noita\save_shared\config.xml`.

**Key settings:**

| Key                                                 | Effect                                    | Recommended (performance) | Recommended (quality) |
| --------------------------------------------------- | ----------------------------------------- | ------------------------- | --------------------- |
| `rendering_filmgrain`                               | Film grain overlay                        | `0`                       | `0`                   |
| `rendering_pixel_art_antialiasing`                  | Temporal AA for pixel art                 | `0`                       | `1`                   |
| `rendering_low_quality`                             | Master low-quality rendering flag         | `1`                       | `0`                   |
| `rendering_low_resolution`                          | Reduced internal resolution               | `1`                       | `0`                   |
| `vsync`                                             | VSync (0=off, 1=on, 2=adaptive)           | `0`                       | `0`                   |
| `framerate`                                         | Frame-rate cap                            | Match monitor Hz          | Match monitor Hz      |
| `graphics_settings.textures_resize_to_power_of_two` | Force textures to power-of-two dimensions | `1`                       | `0` (see note)        |
| `internal_size_w`                                   | Game world viewport width (affects zoom)  | Match display width       | Match display width   |
| `rendering_cosmetic_particle_count_coeff`           | Cosmetic particle density multiplier      | `0.5`                     | `1`                   |

### Noita: Engine Overrides

| Key                                                 | Default Behaviour           | Issue                                                                                                              | What to do                                                                                                     |
| --------------------------------------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| `graphics_settings.textures_resize_to_power_of_two` | `1`                         | Corrupts UI element scaling at 32:9 (e.g. 5120×1440) — HUD elements break or disappear                             | Set to `0` for any non-standard or ultrawide resolution. Leave at `1` for 16:9.                                |
| `internal_size_w`                                   | Not auto-matched to display | Setting this below the display width (e.g. 2560 on a 5120-wide panel) zooms the camera in rather than pillarboxing | Always set `internal_size_w`, `window_w`, and `backbuffer_width` to the same value matching the display width. |

### Noita: Ultrawide (32:9) Setup

Noita does not natively support 32:9. The community **superwide** mod removes pillarboxing:

1. Download `superwide.zip` (32:9) or `superwide-spanned-hud.zip` (32:9 + wide HUD) from the [PCGamingWiki community file library](https://community.pcgamingwiki.com/files/file/1447-noita-ultrawide-mod/).
2. Extract into `<game install>\mods\` so the result is `mods\superwide\mod.xml`.
3. Enable the mod in Noita's in-game mod menu.
4. Set `graphics_settings.textures_resize_to_power_of_two="0"` in `save_shared\config.xml`.
5. Set `internal_size_w`, `window_w`, and `backbuffer_width` to your display width (e.g. `5120`).

> **Achievement note:** Enabling non-translation mods disables Steam and GOG achievements unless a mod-restriction bypass mod is also active.

**Notes:**

- HDR is forced off by the engine and cannot be enabled while the game is running.
- The game binary is 64-bit only; OpenGL 3.0 is the rendering API.
- `rendering_filmgrain` is recommended Off in all goals — it degrades the crispness of pixel art.

**Sources:** [PCGamingWiki — Noita](https://www.pcgamingwiki.com/wiki/Noita), [PCGamingWiki Community — Noita Ultrawide Mod](https://community.pcgamingwiki.com/files/file/1447-noita-ultrawide-mod/)

---

## Ark: Survival Evolved

**Engine:** Unreal Engine 4 (heavily modified)

| Platform | Config Path                                                            | Format |
| -------- | ---------------------------------------------------------------------- | ------ |
| Steam    | `%LOCALAPPDATA%\Ark\Saved\Config\WindowsNoEditor\GameUserSettings.ini` | INI    |
|          | `%LOCALAPPDATA%\Ark\Saved\Config\WindowsNoEditor\Engine.ini`           | INI    |

### Ark: Engine Overrides

Ark ships a heavily customised UE4 scalability and rendering pipeline. Several standard UE4 engine defaults either do not apply, are overwritten on launch, or have been rebalanced by the developers.

| Key                        | UE4 Engine Default  | Ark Behaviour                                      | What to do                                                                                                         |
| -------------------------- | ------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `sg.ResolutionQuality`     | Edit directly       | **Reset on launch** by Ark's graphics menu         | Set via the in-game Graphics slider, not INI. Direct INI edits will be overwritten.                                |
| `sg.ShadowQuality`         | Edit directly       | **Reset on launch** by Ark's graphics menu         | Same — use in-game slider.                                                                                         |
| `sg.TextureQuality`        | Edit directly       | **Reset on launch** by Ark's graphics menu         | Same — use in-game slider.                                                                                         |
| `sg.EffectsQuality`        | Edit directly       | **Reset on launch**                                | Same — use in-game slider.                                                                                         |
| `sg.PostProcessQuality`    | Edit directly       | **Reset on launch**                                | Same — use in-game slider.                                                                                         |
| `bUseVSync`                | `False` recommended | Works as expected in `GameUserSettings.ini`        | Safe to set `False` via INI.                                                                                       |
| `FrameRateLimit`           | Set to monitor Hz   | Works — set in `[/Script/Engine.GameUserSettings]` | Safe to set via INI.                                                                                               |
| `r.Streaming.PoolSize`     | `1000`–`4000`       | Not reset by the game menu — INI edit persists     | Safe to set in `Engine.ini` under `[/Script/Engine.Engine]`. Scale with VRAM.                                      |
| `r.Shadow.RadiusThreshold` | Not exposed         | Not reset — INI edit persists                      | Set in `Engine.ini`. Higher values (e.g. `0.05`) reduce shadow draw calls; lower (e.g. `0.005`) increases quality. |
| `r.DepthOfFieldQuality`    | Not exposed         | Not reset — INI edit persists                      | `0` disables depth-of-field blur (performance gain, especially outdoors).                                          |
| `grass.DensityScale`       | Not exposed         | Not reset — INI edit persists                      | `0.6`–`0.8` (mid) / `1.0` (high). Grass is a significant CPU/GPU cost in Ark.                                      |
| `foliage.DensityScale`     | Not exposed         | Not reset — INI edit persists                      | `0.6`–`0.8` (mid) / `1.0` (high).                                                                                  |

**Key settings (INI-safe — not reset on launch):**

| Key                        | File             | Recommended (mid) | Recommended (high) |
| -------------------------- | ---------------- | ----------------- | ------------------ |
| `bUseVSync`                | GameUserSettings | `False`           | `False`            |
| `FrameRateLimit`           | GameUserSettings | Match monitor Hz  | Match monitor Hz   |
| `r.Streaming.PoolSize`     | Engine.ini       | `2000`            | `4000`             |
| `r.Shadow.RadiusThreshold` | Engine.ini       | `0.03`            | `0.008`            |
| `r.DepthOfFieldQuality`    | Engine.ini       | `0`               | `0`                |
| `grass.DensityScale`       | Engine.ini       | `0.7`             | `1.0`              |
| `foliage.DensityScale`     | Engine.ini       | `0.7`             | `1.0`              |

**Notes:**

- **Two config files matter:** Changes to scalability groups (textures, shadows, effects) must go through the in-game Graphics menu or they will be overwritten. Performance-focused INI tweaks go in `Engine.ini` and are persistent.
- **[/Script/Engine.Engine] section** in `Engine.ini` is where most persistent rendering CVars should be placed.
- Ark's version history matters: some CVars behaved differently before the UE4 upgrade patches (late 2020+). These recommendations are for post-upgrade builds.
- **Sources:** [Ark Official Forums](https://survivetheark.com/), community benchmarks on r/playark.

---

## Elden Ring

| Platform | Config Path                                          | Format |
| -------- | ---------------------------------------------------- | ------ |
| Steam    | `%APPDATA%\EldenRing\<SteamID64>\GraphicsConfig.xml` | XML    |

**Key settings:**

| Key            | Effect                                 | Recommended (mid) | Recommended (high) |
| -------------- | -------------------------------------- | ----------------- | ------------------ |
| `ScreenMode`   | 0=windowed, 1=borderless, 2=fullscreen | `2`               | `2`                |
| `AntiAliasing` | TAA (default), SMAA                    | `0` (low TAA)     | `2` (high TAA)     |
| `MotionBlur`   | Enable/disable motion blur             | `0` (off)         | `0` (off)          |
| `Raytracing`   | Enable ray tracing                     | `0`               | `1` (if RTX 3080+) |

**Notes:** Elden Ring does not have a built-in FPS cap; use RTSS or NVIDIA/AMD driver cap to limit to refresh rate.

---

## Cyberpunk 2077

| Platform  | Config Path                                                      | Format |
| --------- | ---------------------------------------------------------------- | ------ |
| Steam/GOG | `%LOCALAPPDATA%\CD Projekt Red\Cyberpunk 2077\UserSettings.json` | JSON   |
|           | `%USERPROFILE%\AppData\Local\CD Projekt Red\Cyberpunk 2077\`     |        |

**Key settings (JSON path → value):**

| JSON Key                | Effect                    | Recommended (mid) | Recommended (high) |
| ----------------------- | ------------------------- | ----------------- | ------------------ |
| `RayTracing.Enabled`    | Enable ray tracing        | `false`           | `true` (RTX only)  |
| `DLSS.Enabled`          | Enable DLSS (NVIDIA only) | `true`            | `true`             |
| `DLSS.DLSSMode`         | DLSS quality mode         | `2` (Balanced)    | `1` (Quality)      |
| `FidelityFX.EnableFSR2` | Enable FSR 2 (AMD/all)    | `true`            | `false` (use DLSS) |

---

## Counter-Strike 2

| Platform | Config Path                                                                                 | Format |
| -------- | ------------------------------------------------------------------------------------------- | ------ |
| Steam    | `%PROGRAMFILES(X86)%\Steam\userdata\<SteamID>\730\local\cfg\cs2_user.cfg`                   | CFG    |
|          | `%PROGRAMFILES(X86)%\Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg\` | CFG    |

**Key settings:**

| Setting              | Effect                   | Recommended                |
| -------------------- | ------------------------ | -------------------------- |
| `fps_max`            | Frame rate cap           | Match monitor refresh rate |
| `r_dynamic_lighting` | Dynamic lighting quality | `0` (competitive) / `1`    |
| `mat_queue_mode`     | Async material loading   | `2`                        |

---

## Dead Island 2

**Engine:** Unreal Engine 4 (4.25)

| Platform   | Config Path                                                                   | Format |
| ---------- | ----------------------------------------------------------------------------- | ------ |
| Steam      | `%LOCALAPPDATA%\DeadIsland\Saved\Config\WindowsNoEditor\GameUserSettings.ini` | INI    |
| Epic       | `%LOCALAPPDATA%\DeadIsland\Saved\Config\WindowsNoEditor\GameUserSettings.ini` | INI    |
| Steam/Epic | `%LOCALAPPDATA%\DeadIsland\Saved\Config\WindowsNoEditor\Engine.ini`           | INI    |

**Key settings — GameUserSettings.ini (`[/Script/Engine.GameUserSettings]`):**

> ⚠️ DI2 uses a **0–4 scalability range** (not the standard UE4 0–3). Adjusting any setting in the in-game Graphics menu will overwrite `sg.*` values in this file. For persistent overrides, use `Engine.ini` CVars instead.

| Key                        | Effect                               | Recommended (mid) | Recommended (high)     |
| -------------------------- | ------------------------------------ | ----------------- | ---------------------- |
| `sg.AntiAliasingQuality`   | TAA quality (0–4)                    | `2`               | `4`                    |
| `sg.ShadowQuality`         | Shadow quality (0–4)                 | `2`               | `4`                    |
| `sg.TextureQuality`        | Texture streaming quality (0–4)      | `2`               | `4`                    |
| `sg.EffectsQuality`        | Particle and effects quality (0–4)   | `2`               | `4`                    |
| `sg.ShadingQuality`        | Material shading complexity (0–4)    | `2`               | `4`                    |
| `sg.PostProcessQuality`    | Post-process effects quality (0–4)   | `2`               | `4`                    |
| `sg.ViewDistanceQuality`   | LOD and draw distance (0–4)          | `2`               | `4`                    |
| `sg.FoliageQuality`        | Foliage density and quality (0–4)    | `2`               | `4`                    |
| `sg.SSRQuality`            | Screen-space reflections (0–4)       | `1`               | `4`                    |
| `sg.SSAOQuality`           | Ambient occlusion detail (0–4)       | `1`               | `4`                    |
| `sg.IndirectShadowQuality` | Capsule shadow quality (0–4)         | `2`               | `4`                    |
| `sg.SignificanceQuality`   | Off-screen object significance (0–4) | `2`               | `4`                    |
| `bUseVSync`                | In-game VSync                        | `False`           | `False`                |
| `FrameRateLimit`           | Frame rate cap (Hz)                  | Monitor Hz        | Monitor Hz − 3 for VRR |

**Key settings — Engine.ini (`[/Script/Engine.Engine]`):**

| Key                             | Effect                                        | Recommended (mid) | Recommended (high) |
| ------------------------------- | --------------------------------------------- | ----------------- | ------------------ |
| `r.MotionBlurQuality`           | Motion blur (0 = off)                         | `0`               | `0`                |
| `r.DepthOfFieldQuality`         | Depth of field (0 = off)                      | `0`               | `0`                |
| `r.SceneColorFringeMax`         | Chromatic aberration max intensity (0 = off)  | `0`               | `0`                |
| `r.FilmGrain`                   | Film grain overlay (0 = off)                  | `0`               | `0`                |
| `r.LensFlare`                   | Engine lens flare halos (0 = off)             | `0`               | `0`                |
| `r.MaxAnisotropy`               | Anisotropic filtering level                   | `8`               | `16`               |
| `r.HZBOcclusion`                | GPU occlusion culling (1 = on)                | `1`               | `1`                |
| `r.Streaming.PoolSize`          | Texture streaming pool (MB)                   | `2000`            | `8000`             |
| `r.Shadow.RadiusThreshold`      | Min radius for dynamic shadows (lower = more) | `0.03`            | `0.008`            |
| `r.Shadow.MaxResolution`        | Max shadow map resolution per light           | `2048`            | `4096`             |
| `r.ReflectionCaptureResolution` | Baked reflection capture resolution           | `128`             | `256`              |

### Dead Island 2: Engine Overrides

| Key                     | UE4 Engine Default          | DI2 Behaviour                                                                                                        | What to do                                                                                  |
| ----------------------- | --------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `sg.*` scalability keys | Edit directly in INI        | **Overwritten** when the player changes any setting in the in-game Graphics menu                                     | Safe to set via INI, but warn user. For persistent changes use `Engine.ini` CVars directly. |
| FSR 2                   | Not present in standard UE4 | DI2 ships FSR 2.1 natively — **known crash bug**: opening the inventory menu while FSR 2 is enabled crashes the game | Always recommend keeping FSR 2 off. Flag the bug if user asks about upscaling.              |
| `sg.*` range            | 0–3                         | DI2 uses **0–4**                                                                                                     | Use 0–4 values; do not cap recommendations at 3.                                            |

**Notes:**

- All four post-process comfort settings (`r.MotionBlurQuality`, `r.DepthOfFieldQuality`, `r.SceneColorFringeMax`, `r.FilmGrain`) are recommended off regardless of goal — they are the primary motion sickness and visual fatigue triggers in a first-person melee game.
- At 5120×1440 or higher, increase `r.Streaming.PoolSize` significantly — texture pop-in is more visible at ultrawide/super-ultrawide resolutions.
- FOV (70°–100°), head bob, and camera shake can only be set via the in-game menu.
- **Sources:** [PCGamingWiki — Dead Island 2](https://www.pcgamingwiki.com/wiki/Dead_Island_2), ReFrame live session data.

---

## Apex Legends

**Engine:** Source (Modified — Respawn/Titanfall)

| Platform       | Config Path                                                            | Format         |
| -------------- | ---------------------------------------------------------------------- | -------------- |
| Steam / EA App | `%USERPROFILE%\Saved Games\Respawn\Apex Legends\Local\videoconfig.txt` | JSON key-value |
| Steam / EA App | `%USERPROFILE%\Saved Games\Respawn\Apex Legends\Local\autoexec.cfg`    | CFG            |

**Key settings — videoconfig.txt:**

| Key                     | Effect                                                | Performance | Balanced | Quality |
| ----------------------- | ----------------------------------------------------- | ----------- | -------- | ------- |
| `setting.fullscreen`    | Display mode (0=windowed, 1=fullscreen, 2=borderless) | `1`         | `1`      | `1`     |
| `setting.gpu_mem_level` | Texture quality (0=low, 1=med, 2=high)                | `0`         | `1`      | `2`     |
| `setting.shadow_detail` | Shadow quality (0=low, 1=med, 2=high)                 | `0`         | `1`      | `2`     |
| `setting.csm_enabled`   | Cascaded shadow maps (0=off, 1=on)                    | `0`         | `1`      | `1`     |
| `setting.ssao_enabled`  | Ambient occlusion (0=off, 1=on)                       | `0`         | `0`      | `1`     |
| `setting.model_quality` | Model detail (0=low, 1=med, 2=high)                   | `0`         | `1`      | `2`     |

**Key settings — autoexec.cfg (console vars, create if absent):**

| Key            | Effect                            | Recommendation  |
| -------------- | --------------------------------- | --------------- |
| `fps_max`      | Frame rate cap                    | Monitor Hz + 10 |
| `cl_showfps 4` | Detailed FPS + frame time overlay | Optional        |

**Notes:**

- Apex runs EasyAntiCheat. Both config files are EAC-safe.
- Uncapped FPS in lobby/menus causes runaway GPU heat — always set `fps_max` in autoexec.cfg.
- Disabling `setting.csm_enabled` alongside `setting.shadow_detail 0` is the competitive standard for maximum consistent frame time.
- NVIDIA Reflex is available in Settings > Video — enable + Boost for measurable input lag reduction.
- **Sources:** [PCGamingWiki — Apex Legends](https://www.pcgamingwiki.com/wiki/Apex_Legends)

---

## Baldur's Gate 3

**Engine:** Divinity Engine 4.0 (Larian Studios)

| Platform    | Config Path                                                                      | Format         |
| ----------- | -------------------------------------------------------------------------------- | -------------- |
| Steam / GOG | `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\PlayerProfiles\Public\config.lsx` | LSX (XML-like) |

**Key settings:**

| Key              | Effect                                 | Performance | Balanced | Quality |
| ---------------- | -------------------------------------- | ----------- | -------- | ------- |
| `TextureQuality` | Texture resolution (0=low … 3=ultra)   | `1`         | `2`      | `3`     |
| `ShadowQuality`  | Shadow quality (0=low … 3=ultra)       | `1`         | `2`      | `3`     |
| `SSAOEnabled`    | Ambient occlusion (0=off, 1=on)        | `0`         | `1`      | `1`     |
| `Bloom`          | Bloom post-process (0=off, 1=on)       | `0`         | `1`      | `1`     |
| `SSREnabled`     | Screen-space reflections (0=off, 1=on) | `0`         | `0`      | `1`     |

**Notes:**

- Act 2 (Shadow-Cursed Lands) is the most GPU-expensive area — shadow quality is the primary lever. Expect 20–40% lower FPS vs Act 1 at the same settings.
- Act 3 (Lower City) has high VRAM pressure. Users with < 8 GB VRAM should reduce TextureQuality to 1.
- DLSS 3 (RTX) and FSR (AMD/all) are available in Settings > Display. FSR 1.0 is the only FSR version available — quality is noticeably lower than FSR 2+.
- Patch 5/7 significantly improved CPU performance in the Lower City.
- **Sources:** [PCGamingWiki — Baldur's Gate 3](https://www.pcgamingwiki.com/wiki/Baldur%27s_Gate_3)

---

## Call of Duty: Black Ops 6

**Engine:** IW Engine 9 (Treyarch / Infinity Ward)

| Platform                      | Config Path                                                 | Format                   |
| ----------------------------- | ----------------------------------------------------------- | ------------------------ |
| Steam / Battle.net / Xbox App | `%LOCALAPPDATA%\Activision\Call of Duty\players\config.cfg` | CFG (Quake-style `seta`) |

**Key settings:**

| Key                     | Effect                                     | Performance | Balanced   | Quality    |
| ----------------------- | ------------------------------------------ | ----------- | ---------- | ---------- |
| `seta r_textureQuality` | Texture quality (0=low … 3=ultra)          | `1`         | `2`        | `3`        |
| `seta r_shadowQuality`  | Shadow quality (0=low … 3=ultra)           | `0`         | `1`        | `2`        |
| `seta r_ssao`           | Ambient occlusion (0=off, 1=on)            | `0`         | `1`        | `1`        |
| `seta r_reflections`    | Screen-space reflections (0=low … 3=ultra) | `0`         | `1`        | `2`        |
| `seta com_maxfps`       | Frame rate cap (0=unlimited)               | Monitor Hz  | Monitor Hz | Monitor Hz |
| `seta r_filmUseToneMap` | Film-style tone mapping (0=off, 1=on)      | `0`         | `1`        | `1`        |

**Notes:**

- Config is protected by Ricochet anti-cheat. All keys listed here are Ricochet-safe.
- BO6 introduced Omnimovement — a wider FOV (100–110) aids tracking the faster omnidirectional movement.
- `r_filmUseToneMap 0` brightens mid-tones, improving visibility of enemies in dark areas — common competitive choice.
- DLSS 4 (RTX), FSR 4, and XeSS are available in-game under Graphics > Upscaling.
- **Sources:** [PCGamingWiki — Call of Duty: Black Ops 6](https://www.pcgamingwiki.com/wiki/Call_of_Duty:_Black_Ops_6)

---

## Dota 2

**Engine:** Source 2 (Valve — shares engine with CS2)

| Platform | Config Path                                                                         | Format          |
| -------- | ----------------------------------------------------------------------------------- | --------------- |
| Steam    | `%PROGRAMFILES(X86)%\Steam\userdata\<SteamID>\570\local\cfg\video.txt`              | Valve video.txt |
| Steam    | `%PROGRAMFILES(X86)%\Steam\steamapps\common\dota 2 beta\game\dota\cfg\autoexec.cfg` | CFG             |

> **Note:** The install directory is named `dota 2 beta` even for the retail release.

**Key settings — video.txt:**

| Key                         | Effect                            | Performance | Balanced | Quality |
| --------------------------- | --------------------------------- | ----------- | -------- | ------- |
| `setting.gpu_mem_level`     | Texture quality (0=low … 3=ultra) | `0`         | `2`      | `3`     |
| `setting.shadow_quality`    | Shadow quality (0=low … 3=ultra)  | `0`         | `1`      | `3`     |
| `setting.ambient_occlusion` | Ambient occlusion (0=off, 1=on)   | `0`         | `0`      | `1`     |
| `setting.antialias_mode`    | Anti-aliasing mode (0–8)          | `0`         | `2`      | `6`     |
| `setting.water_quality`     | Water rendering quality (0–2)     | `0`         | `1`      | `2`     |

**Notes:**

- Dota 2 is CPU-bound during complex teamfights (Roshan fights, high-level tournaments). GPU settings have limited impact during peak combat moments — CPU optimisation matters more.
- Vulkan launch option (`-vulkan`) can improve CPU overhead on some systems; add via Steam > Properties > Launch Options.
- **Sources:** [PCGamingWiki — Dota 2](https://www.pcgamingwiki.com/wiki/Dota_2)

---

## Enshrouded

**Engine:** Keen Engine (Keen Games)

| Platform | Config Path                                                      | Format          |
| -------- | ---------------------------------------------------------------- | --------------- |
| Steam    | `%USERPROFILE%\AppData\Local\Keen Games\Enshrouded\graphics.cfg` | CFG (key=value) |

**Key settings:**

| Key               | Effect                                | Performance | Balanced | Quality |
| ----------------- | ------------------------------------- | ----------- | -------- | ------- |
| `ResolutionScale` | Render resolution % (50–100)          | `75`        | `90`     | `100`   |
| `ShadowQuality`   | Shadow quality (0=low … 3=ultra)      | `1`         | `2`      | `3`     |
| `TextureQuality`  | Texture resolution (0=low … 3=ultra)  | `1`         | `2`      | `3`     |
| `FoliageDensity`  | Foliage density (0=low … 3=ultra)     | `1`         | `2`      | `3`     |
| `VolumetricFog`   | Volumetric fog (0=off, 1=low, 2=high) | `0`         | `1`      | `2`     |

**Notes:**

- The Shroud (the game's signature fog-of-curse mechanic) is a significant GPU cost area — volumetric fog and particle effects are heavier inside Shroud zones. Expect 10–30% lower FPS in Shroud vs clear-sky areas.
- Enshrouded supports dedicated multiplayer servers up to 24 players. Simulation load scales with player count.
- DLSS (NVIDIA), FSR (AMD), and XeSS (Intel) are available in Settings > Graphics > Upscaling.
- **Sources:** [PCGamingWiki — Enshrouded](https://www.pcgamingwiki.com/wiki/Enshrouded)

---

## Fortnite

**Engine:** Unreal Engine 5 (Epic Games — custom build)

| Platform         | Config Path                                                                   | Format |
| ---------------- | ----------------------------------------------------------------------------- | ------ |
| Epic Games Store | `%LOCALAPPDATA%\FortniteGame\Saved\Config\WindowsClient\GameUserSettings.ini` | INI    |
| Epic Games Store | `%LOCALAPPDATA%\FortniteGame\Saved\Config\WindowsClient\Engine.ini`           | INI    |

**Key settings — GameUserSettings.ini (`[/Script/FortniteGame.FortGameUserSettings]`):**

| Key                      | Effect                     | Performance | Balanced   | Quality    |
| ------------------------ | -------------------------- | ----------- | ---------- | ---------- |
| `sg.ShadowQuality`       | Shadow quality (0–3)       | `0`         | `1`        | `3`        |
| `sg.TextureQuality`      | Texture quality (0–3)      | `1`         | `2`        | `3`        |
| `sg.EffectsQuality`      | Effects quality (0–3)      | `1`         | `2`        | `3`        |
| `sg.PostProcessQuality`  | Post-process quality (0–3) | `0`         | `1`        | `3`        |
| `sg.ViewDistanceQuality` | View distance (0–3)        | `1`         | `2`        | `3`        |
| `FrameRateLimit`         | Frame rate cap             | Monitor Hz  | Monitor Hz | Monitor Hz |

**Notes:**

- Epic resets some `sg.*` values to defaults in seasonal patches — verify settings after each major update.
- **Lumen** (UE5 global illumination) is available in Performance settings but is server-side controlled per match type — cannot be forced on in standard modes.
- Performance Mode (DX11 renderer) in Settings > Video > Rendering Mode offers a significant FPS improvement on lower-end hardware at the cost of visual quality.
- **Sources:** [PCGamingWiki — Fortnite](https://www.pcgamingwiki.com/wiki/Fortnite)

---

## Grand Theft Auto V

**Engine:** RAGE (Rockstar Advanced Game Engine 5.x)

| Platform          | Config Path                                                 | Format |
| ----------------- | ----------------------------------------------------------- | ------ |
| Steam             | `%USERPROFILE%\Documents\Rockstar Games\GTA V\settings.xml` | XML    |
| Epic Games Store  | `%USERPROFILE%\Documents\Rockstar Games\GTA V\settings.xml` | XML    |
| Rockstar Launcher | `%USERPROFILE%\Documents\Rockstar Games\GTA V\settings.xml` | XML    |

**Key settings:**

| Key (XML attribute)  | Effect                                                         | Performance | Balanced | Quality |
| -------------------- | -------------------------------------------------------------- | ----------- | -------- | ------- |
| `TextureQuality`     | Texture quality (0=normal, 1=high, 2=very high)                | `0`         | `1`      | `2`     |
| `ShaderQuality`      | Shader complexity (0=normal, 1=high, 2=very high)              | `0`         | `1`      | `2`     |
| `ShadowQuality`      | Shadow quality (0=off, 1=normal, 2=high, 3=very high, 4=ultra) | `1`         | `2`      | `4`     |
| `ReflectionQuality`  | Reflection quality (0–3)                                       | `0`         | `1`      | `3`     |
| `GrassQuality`       | Grass detail (0=off, 1=normal, 2=high, 3=ultra)                | `0`         | `1`      | `3`     |
| `PostFX`             | Post-processing effects (0=off, 1=normal, 2=high, 3=ultra)     | `1`         | `2`      | `3`     |
| `MotionBlurStrength` | Motion blur intensity (0.0–1.0)                                | `0`         | `0`      | `0`     |

**Notes:**

- `settings.xml` is overwritten by the in-game Graphics menu. Edit only while GTA V is fully closed.
- Population Density and Population Variety (pedestrian and vehicle count) are significant CPU cost levers — only adjustable in-game.
- The 2022 Enhanced Edition added DLSS 3, FSR 2, and ray tracing on PC.
- **Sources:** [PCGamingWiki — Grand Theft Auto V](https://www.pcgamingwiki.com/wiki/Grand_Theft_Auto_V)

---

## Immortals Fenyx Rising

**Engine:** Ubisoft Anvil (AnvilNext 2.0)

| Platform          | Config Path                                                               | Format |
| ----------------- | ------------------------------------------------------------------------- | ------ |
| Ubisoft Connect   | `%USERPROFILE%\Documents\Immortals Fenyx Rising\ImmortalsFenyxRising.ini` | INI    |
| Steam             | `%USERPROFILE%\Documents\Immortals Fenyx Rising\ImmortalsFenyxRising.ini` | INI    |
| Epic Games Store  | `%USERPROFILE%\Documents\Immortals Fenyx Rising\ImmortalsFenyxRising.ini` | INI    |
| Xbox Game Pass PC | `%USERPROFILE%\Documents\Immortals Fenyx Rising\ImmortalsFenyxRising.ini` | INI    |

**Key settings:**

| Key                  | Effect                                                | Performance | Balanced  | Quality   |
| -------------------- | ----------------------------------------------------- | ----------- | --------- | --------- |
| `WindowMode`         | Display mode (1=Fullscreen, 2=Borderless, 3=Windowed) | `1`         | `1`       | `1`       |
| `MotionBlur`         | Motion blur (0=off, 1=on)                             | `0`         | `0`       | `0`       |
| `DOF`                | Depth of field camera blur (0=off, 1=on)              | `0`         | `0`       | `0`       |
| `KeepStandardAspect` | Force 16:9 pillarbox (0=off/ultrawide, 1=on)          | `0`         | `0`       | `0`       |
| `AutoFOV`            | Automatic Hor+ aspect FOV scaling (0=off, 1=on)       | `1`         | `1`       | `1`       |
| `FOVScale`           | FOV multiplier (1.0 = 100%)                           | `1.00000`   | `1.00000` | `1.00000` |
| `IsFpsLimitEnabled`  | Internal frame limiter switch (0=off, 1=on)           | `0`         | `0`       | `0`       |
| `MaxFPS`             | Target frame cap (engine ceiling is 90)               | `90`        | `90`      | `90`      |
| `VSyncMode`          | In-game VSync (0=off, 1=on)                           | `0`         | `0`       | `0`       |
| `HDREnabled`         | HDR rendering (0=off, 1=on)                           | `0`         | `1`       | `1`       |
| `AdaptiveQuality`    | Dynamic resolution scaling (0=off, 1=on)              | `1`         | `0`       | `0`       |
| `Cloud`              | Volumetric clouds (0=low, 1=very high, 2=ultra)       | `0`         | `1`       | `1`       |
| `Shadow`             | Shadow resolution and cascades (0–5)                  | `2`         | `3`       | `4`       |
| `Antialiasing`       | Temporal Anti-Aliasing (0–3)                          | `2`         | `3`       | `3`       |
| `Texture`            | Environment texture resolution (0–4)                  | `2`         | `3`       | `4`       |
| `CharacterTexture`   | Character texture detail (0–2)                        | `1`         | `2`       | `2`       |
| `TextureFiltering`   | Anisotropic filtering (0=low, 1=med, 2=16x)           | `1`         | `2`       | `2`       |
| `Environment`        | Geometry and draw distance (0–5)                      | `2`         | `4`       | `5`       |
| `Character`          | Character geometry detail (0–3)                       | `1`         | `2`       | `3`       |
| `Effects`            | Particle effects and powers (0–5)                     | `2`         | `4`       | `5`       |
| `Water`              | Water detail and physics (0–2)                        | `1`         | `2`       | `2`       |
| `Rain`               | Rain and weather effects (0–3)                        | `1`         | `2`       | `3`       |
| `SSAO`               | Ambient occlusion (0=off, 1=on)                       | `0`         | `1`       | `1`       |
| `PixelDensity`       | Internal render scale factor (1.0 = native)           | `0.85000`   | `1.00000` | `1.00000` |

### Immortals Fenyx Rising: Engine Overrides

| Key                  | Default Behaviour                                          | Issue                                                                                                      | What to do                                                                                                                          |
| -------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `MaxFPS`             | In-game slider max and engine ceiling is 90 FPS            | If `IsFpsLimitEnabled=1`, engine clamps `MaxFPS` to 90 and resets higher values on launch or menu exit     | Set `IsFpsLimitEnabled=0` in INI; cap FPS via NVIDIA Control Panel (237 for 240Hz G-Sync panels) to prevent runaway GPU oscillation |
| `KeepStandardAspect` | Default may lock to 16:9                                   | Forces black bars / pillarboxing on 21:9 and 32:9 displays                                                 | Set `KeepStandardAspect=0` in INI                                                                                                   |
| `WindowMode`         | Game-specific enum: 1=Fullscreen, 2=Borderless, 3=Windowed | Differs from many other Anvil titles. 3 is **Windowed**, not Fullscreen. Confirmed via in-game screenshot. | Use `WindowMode=1`. Combine with DXVK `dxvk.allowFse=True` to promote to Vulkan exclusive fullscreen transparently                  |

### Immortals Fenyx Rising: DXVK 3.1 (Vulkan Translation Layer)

> **Requires DXVK 3.1+.** DXVK 2.3.1 does not expose `VK_EXT_swapchain_colorspace` on NVIDIA drivers — HDR is silently inert (swapchain runs SDR `R8G8B8A8_UNORM`). DXVK 3.1 fixes this when combined with `dxvk.allowFse=True`.

Place `d3d11.dll`, `dxgi.dll`, and `dxvk.conf` in `%GAME_DIR%`.

**Confirmed `dxvk.conf`:**

```ini
# --- Swapchain & Presentation ---
dxgi.syncInterval = 0
dxgi.numBackBuffers = 3
dxgi.maxFrameLatency = 0
dxvk.allowFse = True

# --- Latency (NVIDIA Reflex via VK_NV_low_latency2) ---
dxvk.latencySleep = Auto

# --- DX11 Behaviour ---
d3d11.enableRt = True
d3d11.relaxedBarriers = True
d3d11.allowMapFlagNoWait = True

# --- HDR Path ---
# Confirmed active: VK_FORMAT_R16G16B16A16_SFLOAT / VK_COLOR_SPACE_EXTENDED_SRGB_LINEAR_EXT
dxgi.enableHDR = True
dxvk.hdr = 1
dxvk.hdrMetaData = 1

# --- DXVK 3.1 Pipeline & Descriptor Engine ---
dxvk.enableGraphicsPipelineLibrary = True
dxvk.useRawSsbo = True

# --- Queue Scheduling ---
dxvk.gpuQueuePriority = 2

# --- Async (Ubisoft/Anvil requires this OFF) ---
dxvk.enableAsync = False

# --- Debug HUD (disable for normal play) ---
# dxvk.hud = full
# dxvk.debug = 1
```

**Confirmed swapchain (from `ImmortalsFenyxRising_d3d11.log`):**

| Property     | Value                                     |
| ------------ | ----------------------------------------- |
| Format       | `VK_FORMAT_R16G16B16A16_SFLOAT` (HDR)     |
| Color space  | `VK_COLOR_SPACE_EXTENDED_SRGB_LINEAR_EXT` |
| Present mode | `VK_PRESENT_MODE_IMMEDIATE_KHR` (FSE)     |
| Buffer size  | `5120x1440`                               |
| Image count  | `3`                                       |

**DXVK config notes:**

- `dxvk.allowFse=True` is **mandatory for HDR**. Without it, `VK_EXT_swapchain_colorspace` is not negotiated and the swapchain runs SDR regardless of `dxgi.enableHDR`.
- `dxvk.latencySleep=Auto` engages `VK_NV_low_latency2` (NVIDIA Reflex). Confirmed active on RTX 4070 SUPER / NVIDIA 616.64.
- `dxgi.maxFrameLatency=0` (no override) is correct when Reflex is active. Setting `=1` creates redundant latency management that conflicts with Reflex frame timing.
- `d3d11.enableRt` and `dxvk.gpuQueuePriority` are valid parsed keys in DXVK 3.1 — confirmed in `Effective configuration` log. Not present in 2.3.1.
- `dxvk.enableAsync=False` is required. Anvil's synchronous shader usage causes mid-frame stalls with async compilation enabled.
- The pipeline shader cache (`%LOCALAPPDATA%\dxvk\*.dxvk.bin`) builds progressively. Expect hitches in early sessions. Cache reaches ~7,000+ shaders and ~40 MB after 2–3 hours of varied gameplay.
- The game benchmark results panel reports `Borderless` even with `WindowMode=1` + `allowFse=True`. This is a D3D11-layer reporting artefact — VRR, HDR, and direct flip are confirmed active at the Vulkan level.

### Immortals Fenyx Rising: NVIDIA App Settings

| Setting               | Value               | Notes                                                                                                          |
| --------------------- | ------------------- | -------------------------------------------------------------------------------------------------------------- |
| Low Latency Mode      | **On** (not Ultra)  | Use On when `dxvk.latencySleep=Auto` is active. Reflex supersedes Ultra; running both conflicts.               |
| Max Frame Rate        | **237** (for 240Hz) | 3 FPS below panel max keeps GPU within VRR window; prevents oscillation above 240Hz.                           |
| Monitor Technology    | G-SYNC Compatible   | Engage VRR. Combine with in-game VSync=0 and NVCP VSync=On.                                                    |
| Vertical Sync         | **On**              | Driver-level VSync acts as ceiling above VRR range. In-game VSync must be Off simultaneously.                  |
| Power Management Mode | Prefer Max Perf     | Prevents GPU clock step-down in light scenes, reducing frame time oscillation.                                 |
| RTX HDR               | **Off**             | RTX HDR synthesises HDR from SDR. Native HDR via DXVK is already active — enabling both corrupts tone mapping. |
| Smooth Motion         | Off                 | Frame interpolation adds latency; incompatible with G-Sync and Reflex goals.                                   |

### Immortals Fenyx Rising: Ultrawide (21:9 / 32:9) & Eye Comfort Setup

1. **Ultrawide Rendering:** Set `KeepStandardAspect=0`. Gameplay renders across full 21:9 and 32:9. Cutscenes remain 16:9 pillarboxed by design.
2. **Peripheral Eye Comfort:** Set `MotionBlur=0` and `DOF=0`. On ultrawide, motion blur creates heavy peripheral smearing; depth-of-field forces artificial eye refocusing — both cause visual fatigue and nausea.
3. **FOV Calibration:** Keep `AutoFOV=1` and `FOVScale=1.00000`. Values above 1.0 on 32:9 create peripheral fish-eye distortion.
4. **Frame Pacing:** Set `IsFpsLimitEnabled=0` (bypasses the 90 FPS engine ceiling). Cap via NVIDIA Control Panel at 237 FPS for 240Hz G-Sync setups.
5. **HDR on DXVK:** Requires DXVK 3.1 + `dxvk.allowFse=True` + `WindowMode=1`. DXVK 2.x does not activate the HDR swapchain path on NVIDIA.

**Performance reference (RTX 4070 SUPER / Ryzen 7 5800X3D / 5120×1440):**

| Session             | MIN    | AVG    | MAX     | Notes                                   |
| ------------------- | ------ | ------ | ------- | --------------------------------------- |
| Cold (first launch) | 3 FPS  | 87 FPS | 245 FPS | Shader cache empty, compilation hitches |
| Warm (2–3 sessions) | 27 FPS | 87 FPS | 221 FPS | Cache at ~7,600 shaders / 40.5 MB       |

**Notes:**

- Intro splash videos (`UbisoftLogo.webm`, `ANVIL_Logo.webm`, `videos\en\Epilepsy.webm`, `videos\en\WarningSaving.webm`) can be renamed to `.bak` to skip startup logos.
- `WindowMode` enum is **game-specific**: 1=Fullscreen, 2=Borderless, 3=Windowed. This is the **opposite** of many Anvil titles and confirmed via in-game Settings screenshot.
- **Sources:** [PCGamingWiki — Immortals Fenyx Rising](https://www.pcgamingwiki.com/wiki/Immortals_Fenyx_Rising), [DXVK GitHub](https://github.com/doitsujin/dxvk), ReFrame live session data (2026-09-08).

---

## League of Legends

**Engine:** Riot Engine (custom)

| Platform            | Config Path                                                               | Format |
| ------------------- | ------------------------------------------------------------------------- | ------ |
| Riot Games Launcher | `%USERPROFILE%\Documents\League of Legends\Config\game.cfg`               | INI    |
| Riot Games Launcher | `%USERPROFILE%\Documents\League of Legends\Config\PersistedSettings.json` | JSON   |

**Key settings — game.cfg:**

| Key                  | Effect                                                | Performance | Balanced   | Quality    |
| -------------------- | ----------------------------------------------------- | ----------- | ---------- | ---------- |
| `WindowMode`         | Display mode (0=windowed, 1=borderless, 2=fullscreen) | `2`         | `2`        | `2`        |
| `ShadowQuality`      | Shadow quality (0=off, 1=low, 2=med, 3=high)          | `0`         | `1`        | `3`        |
| `EnvironmentQuality` | Environment detail (0–3)                              | `0`         | `1`        | `3`        |
| `EffectsQuality`     | Spell/particle effects (0–3)                          | `0`         | `1`        | `3`        |
| `CharacterQuality`   | Champion model detail (0–3)                           | `1`         | `2`        | `3`        |
| `fps_cap_value`      | Frame rate cap (fps_cap must = Custom)                | Monitor Hz  | Monitor Hz | Monitor Hz |

**Notes:**

- League of Legends is CPU-bound; the GPU is rarely the bottleneck except at maximum quality settings or 4K.
- ARAM has significantly more on-screen ability effects than Summoner's Rift — `EffectsQuality` is the most impactful setting in ARAM specifically.
- Colourblind mode is available in Accessibility settings (in-game only) — an important accessibility consideration.
- **Sources:** [PCGamingWiki — League of Legends](https://www.pcgamingwiki.com/wiki/League_of_Legends)

---

## Marvel Rivals

**Engine:** Unreal Engine 5 (NetEase)

| Platform | Config Path                                                             | Format |
| -------- | ----------------------------------------------------------------------- | ------ |
| Steam    | `%LOCALAPPDATA%\MarvelRivals\Saved\Config\Windows\GameUserSettings.ini` | INI    |
| Steam    | `%LOCALAPPDATA%\MarvelRivals\Saved\Config\Windows\Engine.ini`           | INI    |

**Key settings — GameUserSettings.ini:**

| Key                      | Effect                         | Performance | Balanced   | Quality    |
| ------------------------ | ------------------------------ | ----------- | ---------- | ---------- |
| `sg.ShadowQuality`       | Shadow quality (0–3)           | `0`         | `1`        | `3`        |
| `sg.TextureQuality`      | Texture quality (0–3)          | `1`         | `2`        | `3`        |
| `sg.EffectsQuality`      | Particle/effects quality (0–3) | `0`         | `1`        | `3`        |
| `sg.PostProcessQuality`  | Post-process effects (0–3)     | `0`         | `1`        | `3`        |
| `sg.ViewDistanceQuality` | View distance (0–3)            | `1`         | `2`        | `3`        |
| `FrameRateLimit`         | Frame rate cap                 | Monitor Hz  | Monitor Hz | Monitor Hz |

**Notes:**

- `sg.EffectsQuality 0` is the most impactful performance setting. Marvel Rivals has extremely high particle density from hero abilities — effects quality directly affects frame time consistency during teamfights.
- DLSS 4 Multi-Frame Generation (RTX), FSR 4, and XeSS are available in-game. These are the primary recommended optimisation path on capable hardware.
- Per-hero VFX reduction (in-game > Accessibility > Reduce Particle Effects) can further reduce visual noise without affecting core settings.
- **Sources:** [PCGamingWiki — Marvel Rivals](https://www.pcgamingwiki.com/wiki/Marvel_Rivals)

---

## Minecraft (Java Edition)

**Engine:** Minecraft Java Engine (JVM-based)

| Platform              | Config Path                             | Format                      |
| --------------------- | --------------------------------------- | --------------------------- |
| Official Launcher     | `%APPDATA%\.minecraft\options.txt`      | Key:value (colon-separated) |
| Third-party launchers | `<instance_dir>\.minecraft\options.txt` | Key:value                   |

> **Note:** Third-party launchers (Prism, MultiMC, ATLauncher) use isolated instance directories. Each instance has its own `options.txt`.

**Key settings:**

| Key                    | Effect                                                            | Performance   | Balanced      | Quality       |
| ---------------------- | ----------------------------------------------------------------- | ------------- | ------------- | ------------- |
| `renderDistance`       | Chunk render distance (2–32 chunks)                               | `8`           | `12`          | `16`          |
| `simulationDistance`   | Chunk simulation distance (5–32; separate from render since 1.18) | `6`           | `10`          | `12`          |
| `maxFps`               | Frame rate cap (260=unlimited)                                    | Monitor Hz+10 | Monitor Hz+10 | Monitor Hz+10 |
| `graphicsMode`         | Rendering quality (0=fast, 1=fancy, 2=fabulous)                   | `0`           | `1`           | `1`           |
| `particles`            | Particle density (0=all, 1=decreased, 2=minimal)                  | `2`           | `1`           | `0`           |
| `entityDistanceFactor` | Entity render distance multiplier                                 | `0.5`         | `1.0`         | `1.0`         |
| `mipmapLevels`         | Mipmap filtering (0=off, 4=max)                                   | `4`           | `4`           | `4`           |
| `ao`                   | Ambient occlusion (0=off, 1=on)                                   | `0`           | `1`           | `1`           |

**JVM arguments (set in launcher):**

| Argument           | Recommendation                                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------------------------- |
| `-Xmx`             | 4–6 GB vanilla; 6–8 GB modded                                                                                 |
| `-Xms`             | Match `-Xmx` to prevent heap resize stutters                                                                  |
| Aikar's G1GC flags | Apply at all tiers — eliminates GC-pause stutters; see [aikar.co/mcflags.html](https://aikar.co/mcflags.html) |

**Recommended performance mods (Fabric):**

| Mod          | Effect                                                          |
| ------------ | --------------------------------------------------------------- |
| Sodium       | Replaces renderer; typically 2–5× FPS vs vanilla                |
| Lithium      | Server-side logic optimisation (pathfinding, AI, chunk ticking) |
| Iris Shaders | Shader pack support for Sodium-based installs                   |

**Notes:**

- `renderDistance` is by far the dominant performance variable — more impactful than all GPU settings combined.
- `simulationDistance` can be set lower than `renderDistance` without visual impact; distant chunks render but don't tick.
- Minecraft Java Edition with Sodium is a fundamentally different performance profile from vanilla.
- **Sources:** [Minecraft Wiki — Options.txt](https://minecraft.wiki/w/Options.txt), [Aikar JVM flags](https://aikar.co/mcflags.html)

---

## PUBG: Battlegrounds

**Engine:** Unreal Engine 4

| Platform | Config Path                                                                | Format |
| -------- | -------------------------------------------------------------------------- | ------ |
| Steam    | `%LOCALAPPDATA%\TslGame\Saved\Config\WindowsNoEditor\GameUserSettings.ini` | INI    |
| Steam    | `%LOCALAPPDATA%\TslGame\Saved\Config\WindowsNoEditor\Engine.ini`           | INI    |

> **Note:** The internal project name is `TslGame` — all config paths use this name regardless of display name.

**Key settings — GameUserSettings.ini:**

| Key                      | Effect                     | Performance | Balanced   | Quality    |
| ------------------------ | -------------------------- | ----------- | ---------- | ---------- |
| `sg.TextureQuality`      | Texture quality (0–3)      | `1`         | `2`        | `3`        |
| `sg.ShadowQuality`       | Shadow quality (0–3)       | `0`         | `1`        | `3`        |
| `sg.EffectsQuality`      | Effects quality (0–3)      | `1`         | `2`        | `3`        |
| `sg.PostProcessQuality`  | Post-process quality (0–3) | `0`         | `1`        | `3`        |
| `sg.ViewDistanceQuality` | View distance (0–3)        | `2`         | `3`        | `3`        |
| `FrameRateLimit`         | Frame rate cap             | Monitor Hz  | Monitor Hz | Monitor Hz |

**Key settings — Engine.ini:**

| Key                       | Effect                 | Recommendation |
| ------------------------- | ---------------------- | -------------- |
| `r.MotionBlurQuality=0`   | Disable motion blur    | All tiers      |
| `r.DepthOfFieldQuality=0` | Disable depth of field | All tiers      |

**Notes:**

- BattlEye anti-cheat does not scan config INI files. All keys listed are BattlEye-safe.
- `sg.FoliageQuality` is intentionally omitted — low foliage reduces grass cover used for concealment and provides an unfair competitive advantage.
- `sg.ViewDistanceQuality` should stay at 2+ — reducing it causes enemies to pop in at close range.
- **Sources:** [PCGamingWiki — PUBG: Battlegrounds](https://www.pcgamingwiki.com/wiki/PUBG:_Battlegrounds)

---

## Rust

**Engine:** Unity

| Platform | Config Path                         | Format          |
| -------- | ----------------------------------- | --------------- |
| Steam    | `%APPDATA%\Roaming\Rust\client.cfg` | CFG (key value) |

> **Note:** `client.cfg` is the authoritative config source. The in-game settings menu writes here. Edit only while Rust is fully closed.

**Key settings:**

| Key                          | Effect                                      | Performance | Balanced | Quality |
| ---------------------------- | ------------------------------------------- | ----------- | -------- | ------- |
| `graphics.quality`           | Overall quality preset (0–5)                | `1`         | `3`      | `5`     |
| `graphics.shaderlod`         | Shader detail (100–600)                     | `100`       | `400`    | `600`   |
| `graphics.shadow_cascades`   | Shadow cascades (0=off, 1=low, 2=high)      | `0`         | `1`      | `2`     |
| `graphics.shadow_distance`   | Shadow draw distance (10–400)               | `40`        | `150`    | `400`   |
| `graphics.terrain_quality`   | Terrain detail (50–200)                     | `50`        | `100`    | `200`   |
| `gfx-enable-gfx-jobs`        | Multi-threaded rendering jobs (0=off, 1=on) | `1`         | `1`      | `1`     |
| `gfx-enable-native-gfx-jobs` | Native GPU job scheduling (0=off, 1=on)     | `1`         | `1`      | `1`     |

**Notes:**

- `gfx-enable-gfx-jobs 1` and `gfx-enable-native-gfx-jobs 1` should be enabled at all tiers — 20–40% FPS gain on 6+ core CPUs with negligible downside.
- `graphics.shadow_distance 40` (performance) eliminates shadow rendering overhead almost entirely. Competitive players commonly use 40–80.
- Max Gibs (`grass.forceredraw`): the ragdoll/giblet cap progressively degrades performance over a long session as the limit accumulates. Reduce it in-game if FPS degrades over time.
- EasyAntiCheat does not scan `client.cfg`. All keys listed are EAC-safe.
- **Sources:** [PCGamingWiki — Rust](https://www.pcgamingwiki.com/wiki/Rust)

---

## Valheim

**Engine:** Unity

| Platform | Config Path                                          | Format                 |
| -------- | ---------------------------------------------------- | ---------------------- |
| Steam    | Windows registry: `HKCU\Software\IronGate\Valheim\`  | Registry (PlayerPrefs) |
| Steam    | `%APPDATA%\..\LocalLow\IronGate\Valheim\boot.config` | boot.config            |

> **Note:** Valheim uses Unity's PlayerPrefs system — settings are stored in the Windows registry under a hashed key, not a flat file. The in-game settings menu writes to this location. `boot.config` accepts Unity command-line args evaluated at startup.

**Key settings — boot.config:**

| Key                            | Effect                        | Recommendation                              |
| ------------------------------ | ----------------------------- | ------------------------------------------- |
| `gfx-enable-gfx-jobs=1`        | Multi-threaded rendering jobs | All tiers — 20–40% FPS gain on 6+ core CPUs |
| `gfx-enable-native-gfx-jobs=1` | Native GPU job scheduling     | All tiers                                   |

**In-game settings (written to registry via Unity PlayerPrefs):**

| Setting         | Effect                         | Performance | Balanced | Quality |
| --------------- | ------------------------------ | ----------- | -------- | ------- |
| Shadow Quality  | Shadow detail                  | Low         | Medium   | High    |
| Shadow Distance | Shadow draw distance           | 40          | 80       | 150     |
| LOD Bias        | Level-of-detail aggressiveness | 1.0         | 2.0      | 3.0     |
| Terrain Quality | Terrain mesh detail            | Low         | Medium   | High    |

**Notes:**

- The most impactful optimisation is adding `gfx-enable-gfx-jobs=1` and `gfx-enable-native-gfx-jobs=1` to `boot.config` — significant FPS gain on multi-core CPUs from Valheim's Unity build.
- Performance varies significantly by biome: Mistlands (dense procedural fog) and Plains (open terrain + high entity count) are the heaviest biomes. Mistlands specifically causes GPU pressure from fog shaders.
- **Sources:** [PCGamingWiki — Valheim](https://www.pcgamingwiki.com/wiki/Valheim)

---

## Valorant

**Engine:** Unreal Engine 4 (Riot Games custom build)

| Platform            | Config Path                                                         | Format |
| ------------------- | ------------------------------------------------------------------- | ------ |
| Riot Games Launcher | `%LOCALAPPDATA%\VALORANT\Saved\Config\Windows\GameUserSettings.ini` | INI    |
| Riot Games Launcher | `%LOCALAPPDATA%\VALORANT\Saved\Config\Windows\Engine.ini`           | INI    |

> **Note:** The `Windows` subdirectory matches the Windows platform code, not a user folder.

**Key settings — GameUserSettings.ini:**

| Key                     | Effect                     | Performance | Balanced   | Quality    |
| ----------------------- | -------------------------- | ----------- | ---------- | ---------- |
| `sg.TextureQuality`     | Texture quality (0–3)      | `0`         | `2`        | `3`        |
| `sg.ShadowQuality`      | Shadow quality (0–3)       | `0`         | `1`        | `3`        |
| `sg.EffectsQuality`     | Effects quality (0–3)      | `0`         | `1`        | `3`        |
| `sg.PostProcessQuality` | Post-process quality (0–3) | `0`         | `1`        | `3`        |
| `FrameRateLimit`        | Frame rate cap             | Monitor Hz  | Monitor Hz | Monitor Hz |

**Notes:**

- Valorant is CPU-bound, not GPU-bound. GPU settings have limited impact on frame rate for most users — CPU and `FrameRateLimit` matter more.
- Vanguard anti-cheat does not scan INI config files. All keys listed are Vanguard-safe.
- Vanguard requires TPM 2.0 and Secure Boot on Windows 11. If the game fails to launch, check BIOS settings.
- NVIDIA Reflex is available in Settings > Video. Strongly recommended — Valorant is latency-sensitive.
- **Sources:** [PCGamingWiki — Valorant](https://www.pcgamingwiki.com/wiki/Valorant)

---

## Warframe

**Engine:** Evolution Engine (Digital Extremes)

| Platform                  | Config Path                      | Format          |
| ------------------------- | -------------------------------- | --------------- |
| Steam / Epic / Standalone | `%LOCALAPPDATA%\Warframe\EE.cfg` | CFG (key=value) |

> **Note:** `EE.cfg` is rewritten on every game exit. Edit only while Warframe is fully closed and verify changes were not overwritten on next launch.

**Key settings:**

| Key                         | Effect                                  | Performance | Balanced   | Quality    |
| --------------------------- | --------------------------------------- | ----------- | ---------- | ---------- |
| `Graphics.RenderSpec`       | Quality preset (0=low … 3=ultra)        | `1`         | `2`        | `3`        |
| `Graphics.ShadowQuality`    | Shadow quality (0=off … 4=ultra)        | `0`         | `2`        | `4`        |
| `Graphics.TextureStreaming` | Texture streaming (0=off, 1=on)         | `0`         | `1`        | `0`        |
| `Graphics.ParticleSystem`   | Particle quality (0=low, 1=med, 2=high) | `0`         | `1`        | `2`        |
| `Graphics.DX11`             | DX11 renderer (0=DX10, 1=DX11)          | `1`         | `1`        | `1`        |
| `Graphics.RefreshRate`      | Frame rate cap                          | Monitor Hz  | Monitor Hz | Monitor Hz |

**Notes:**

- `Graphics.ParticleSystem` is the most impactful setting for endgame content (Steel Path, Arbitrations, Netracells) — Warframe abilities produce extreme particle density. High particle quality in late-game missions can cause severe frame drops.
- `Graphics.TextureStreaming 0` (off) on 16 GB+ RAM + fast SSD eliminates mid-mission texture pop-in at the cost of longer initial load times.
- `EE.cfg` overwrite: always verify settings survive a game restart before assuming the edit persisted.
- DLSS (since 2022) and FSR (since 2021) are available in Options > Display > Upscaling.
- **Sources:** [PCGamingWiki — Warframe](https://www.pcgamingwiki.com/wiki/Warframe), [Warframe Wiki — EE.cfg](https://warframe.fandom.com/wiki/EE.cfg)

---

## World of Warcraft

**Engine:** Blizzard WoW Engine

| Platform             | Config Path                                                      | Format            |
| -------------------- | ---------------------------------------------------------------- | ----------------- |
| Battle.net (Forever) | `%PROGRAMFILES(X86)%\World of Warcraft\_forever_\WTF\Config.wtf` | WTF (key "value") |
| Battle.net (Retail)  | `%PROGRAMFILES(X86)%\World of Warcraft\_retail_\WTF\Config.wtf`  | WTF               |
| Battle.net (Classic) | `%PROGRAMFILES(X86)%\World of Warcraft\_classic_\WTF\Config.wtf` | WTF               |
| Battle.net (PTR)     | `%PROGRAMFILES(X86)%\World of Warcraft\_ptr_\WTF\Config.wtf`     | WTF               |

> **Note:** `Config.wtf` is reset to defaults if the game client detects file corruption or version mismatch. Keep a backup copy.

**Key settings:**

| Key                        | Effect                                         | Performance | Balanced   | Quality    |
| -------------------------- | ---------------------------------------------- | ----------- | ---------- | ---------- |
| `SET gxTextureLodBias`     | Texture mipmap bias (lower = sharper; -3 to 3) | `0`         | `-1`       | `-3`       |
| `SET graphicsSpellDensity` | Spell visual density in group content (1–10)   | `3`         | `5`        | `10`       |
| `SET shadowMode`           | Shadow quality (0=off, 1=on)                   | `1`         | `1`        | `1`        |
| `SET shadowTextureSize`    | Shadow map resolution (512–4096)               | `512`       | `1024`     | `2048`     |
| `SET farclip`              | View distance (177–2133)                       | `400`       | `1000`     | `2133`     |
| `SET environmentDetail`    | Environment detail density (0.5–2.0)           | `0.5`       | `1.0`      | `2.0`      |
| `SET waterDetail`          | Water rendering quality (0–3)                  | `0`         | `2`        | `3`        |
| `SET SSAO`                 | Ambient occlusion (0=off, 1=on)                | `0`         | `1`        | `1`        |
| `SET maxFPS`               | Foreground frame rate cap                      | Monitor Hz  | Monitor Hz | Monitor Hz |
| `SET maxFPSbk`             | Background frame rate cap                      | `30`        | `30`       | `30`       |

**Notes:**

- `graphicsSpellDensity` is the single most impactful setting for raid performance — high-end raid encounters (Mythic) have hundreds of simultaneous spell effects. Value 3 is the competitive standard in progression raiding.
- `maxFPSbk 30` ensures WoW does not consume full GPU resources when alt-tabbed.
- DLSS 4 and FSR 3.1 are available in System > Advanced. Setting a "Raid" graphics preset (lower `graphicsSpellDensity`) vs a "World/Questing" preset is a common practice.
- **Sources:** [PCGamingWiki — World of Warcraft](https://www.pcgamingwiki.com/wiki/World_of_Warcraft), [Wowpedia — Config.wtf](https://wowpedia.fandom.com/wiki/Config.wtf)

### World of Warcraft: Eye-Comfort & Ultrawide (32:9 / 21:9) Setup

On 32:9 Super Ultrawide monitors (e.g. 5120×1440), playing World of Warcraft with default settings introduces visual fatigue, nausea from camera shaking, and neck strain from HUD elements pushed to the 49-inch outer bezels.

**Eye-Comfort CVars:**

| CVar                                     | Recommended | Reason                                                                                 |
| ---------------------------------------- | ----------- | -------------------------------------------------------------------------------------- |
| `SET cameraShake "0"`                    | `0`         | Eliminates environmental/spell earthquake screen shakes across the 49" panel           |
| `SET cameraBobbing "0"`                  | `0`         | Eliminates camera head-bobbing / sway while moving                                     |
| `SET cameraPivot "0"`                    | `0`         | Disables abrupt camera collision bounce / snaps near doorways and walls                |
| `SET cameraSmoothTrackingStyle "0"`      | `0`         | Prevents automated sudden camera recentring                                            |
| `SET CameraReduceUnexpectedMovement "1"` | `1`         | Enables built-in motion sickness dampener for sudden camera motions                    |
| `SET ffxGlow "0"`                        | `0`         | Disables intense full-screen bloom glare that causes eye strain across wide FOV        |
| `SET ffxDeath "0"`                       | `0`         | Keeps world coloured upon death, avoiding jarring high-contrast monochrome flashes     |
| `SET screenEdgeFlash "0"`                | `0`         | Disables red low-health / aggro strobe pulses along the 32:9 peripheral edges          |
| `SET ResampleQuality "3"`                | `3`         | Engages FidelityFX Super Resolution 1.0 (required for CAS sharpening pass)             |
| `SET ResampleAlwaysSharpen "1"`          | `1`         | Forces CAS sharpening at 100% native resolution, preventing ciliary refocusing fatigue |
| `SET ResampleSharpness "0.5"`            | `0.5`       | Inverted 0.0–2.0 scale (0.0=max, 2.0=min); 0.5 provides ~75% crisp clarity at 1440p    |

**21:9 Centred HUD Setup on 5120×1440 (32:9):**

1. **Native Aspect Clamping:** A 21:9 box on a 5120×1440 screen corresponds to 3440×1440, leaving an 840px margin on both the left and right sides.
2. **UI Scaling:** Set `SET useUiScale "1"` and `SET uiScale "0.711111"` in `Config.wtf` for crisp 1:1 pixel font mapping.
3. **Blizzard Edit Mode (Recommended):** Use **Esc > Edit Mode**, create a new layout, and anchor Action Bars, Chat, Player/Target frames, Minimap, Buffs, and Quest Tracker within the central 21:9 boundary (leaving the outer 840px left and right clear for peripheral immersion). This is 100% native and combat-safe (no frame taint).
4. **Window Centring Addons (Non-Combat UI):** Third-party anchor mods that intercept secure action bars (such as `CenterWoWFrames` or `Siz UltraWide CenteredUI`) cause severe combat taint exceptions (`[ADDON_ACTION_BLOCKED]`), causing action bars to disappear in combat. For moving pop-up UI panels (Character sheet, Spellbook, Bags) without touching secure action bars, use **[BlizzMove](https://www.curseforge.com/wow/addons/blizzmove)** instead.

---

## Fallout 4

| Platform | Config Path                                                    | Format |
| -------- | -------------------------------------------------------------- | ------ |
| Steam    | `%USERPROFILE%\Documents\My Games\Fallout4\Fallout4Prefs.ini`  | INI    |
|          | `%USERPROFILE%\Documents\My Games\Fallout4\Fallout4Custom.ini` | INI    |

**Key settings (`[Display]` section):**

| Key                     | Effect                    | Recommended                  |
| ----------------------- | ------------------------- | ---------------------------- |
| `iPresentInterval`      | 0 = VSync off, 1 = on     | `0` (use driver sync)        |
| `iSize H` / `iSize W`   | Resolution                | Match display                |
| `fShadowDistance`       | Shadow draw distance      | `2500`–`4000`                |
| `iShadowMapResolution`  | Shadow map resolution     | `2048` (mid) / `4096` (high) |
| `uExterior Cell Buffer` | World cell pre-load count | `36` (default: 36)           |

> **Note:** Always edit `Fallout4Custom.ini` rather than `Fallout4.ini` — the launcher overwrites the base ini on launch.

---

## Star Trek Online

**Engine:** Cryptic Engine (proprietary)

| Platform   | Config Path                                                 | Format |
| ---------- | ----------------------------------------------------------- | ------ |
| Steam      | `%GAME_DIR%\Star Trek Online\Live\localdata\gameprefs.pref` | CFG    |
| Arc / Epic | `%GAME_DIR%\Live\localdata\gameprefs.pref`                  | CFG    |

**Key settings:**

| Key                        | Effect                                 | Recommended (performance) | Recommended (quality)     |
| -------------------------- | -------------------------------------- | ------------------------- | ------------------------- |
| `GfxSettings.Fullscreen`   | Display mode: 0=windowed, 1=fullscreen | `1`                       | `1`                       |
| `GfxSettings.MonitorIndex` | Target monitor index                   | `0` (or `1`, etc.)        | `0` (or `1`, etc.)        |
| `GfxSettings.DeviceType`   | Forced rendering API device type       | `Direct3D11`              | `Direct3D11`              |
| `GfxSettings.MaxFPS`       | Frame rate cap (0=uncapped)            | Match monitor Hz          | `0` (or match monitor Hz) |
| `GfxSettings.DefaultFov`   | Baseline Field of View                 | `55`                      | `75`                      |
| `FOV.Ground`               | Ground mission Field of View           | `55`                      | `70`                      |
| `FOV.Space`                | Space mission Field of View            | `60`                      | `75`                      |

**Manual-only settings:**

| Setting                | Location                                    | Recommendation | Reason                                                          |
| ---------------------- | ------------------------------------------- | -------------- | --------------------------------------------------------------- |
| Shadow Quality         | Options > Graphics > Shadows                | Off or Low     | Heavy CPU/GPU rendering cost in dense hubs and fleet battles.   |
| Lighting Quality       | Options > Graphics > Lighting Quality       | Low or Medium  | Deferred shading and bloom increase rendering load.             |
| Anti-Aliasing          | Options > Graphics > Anti-Aliasing          | Off or FXAA    | MSAA has high VRAM bandwidth requirements.                      |
| Visual Effects Quality | Options > Graphics > Visual Effects Quality | Low or Medium  | High particle density in space combat causes major frame drops. |

**Notes:**

- Star Trek Online utilizes the Cryptic Engine. Granular sub-settings like shadow details and particle quality are not exposed in the configuration file directly and must be configured via the in-game Options menu.
- If settings fail to save or the file is corrupted, deleting `gameprefs.pref` will force the game launcher or client to regenerate a fresh default copy.
- Always check that `gameprefs.pref` is not marked as Read-Only in its Windows file properties if your settings are resetting on launch.

## Middle-earth: Shadow of Mordor

**Engine:** LithTech Jupiter EX (Modified)

| Platform | Config Path                                                      | Format |
| -------- | ---------------------------------------------------------------- | ------ |
| Steam    | `%USERPROFILE%\Documents\WB Games\Shadow of Mordor\render.cfg`   | CFG    |
|          | `%USERPROFILE%\Documents\WB Games\Shadow of Mordor\settings.cfg` | CFG    |
| GOG      | `%USERPROFILE%\Documents\WB Games\Shadow of Mordor\render.cfg`   | CFG    |
|          | `%USERPROFILE%\Documents\WB Games\Shadow of Mordor\settings.cfg` | CFG    |

**Key settings:**

| Key                                      | File         | Effect                                                    | Recommended (performance) | Recommended (quality)   |
| ---------------------------------------- | ------------ | --------------------------------------------------------- | ------------------------- | ----------------------- |
| `Render.Setting.AmbientOcclusionQuality` | render.cfg   | Ambient Occlusion quality: 0=Off, 1=Low, 2=Medium, 3=High | `0.000000` (Off)          | `3.000000` (High)       |
| `Render.Setting.DepthofFieldToggle`      | render.cfg   | Depth of Field blur toggle: 0=Off, 1=On                   | `0.000000` (Off)          | `1.000000` (On)         |
| `Render.Setting.FrameRateLimit`          | render.cfg   | FPS Cap: 0=30 FPS, 1=60 FPS, 2=100 FPS, 3=Uncapped        | `3.000000` (Uncapped)     | `3.000000` (Uncapped)   |
| `Render.Setting.LightingQuality`         | render.cfg   | Lighting quality: 0=Low, 1=Medium, 2=High, 3=Ultra        | `1.000000` (Medium)       | `3.000000` (Ultra)      |
| `Render.Setting.MeshQuality`             | render.cfg   | Geometric details: 0=Low, 1=Medium, 2=High, 3=Ultra       | `1.000000` (Medium)       | `3.000000` (Ultra)      |
| `Render.Setting.MotionBlurQuality`       | render.cfg   | Motion blur quality: 0=Off, 1=Low, 2=Medium, 3=High       | `0.000000` (Off)          | `0.000000` (Off)        |
| `Render.Setting.OITToggle`               | render.cfg   | Order Independent Transparency: 0=Off, 1=On               | `0.000000` (Off)          | `1.000000` (On)         |
| `Render.Setting.ShadowQuality`           | render.cfg   | Shadow detail level: 0=Low, 1=Medium, 2=High, 3=Ultra     | `1.000000` (Medium)       | `3.000000` (Ultra)      |
| `Render.Setting.TessellationToggle`      | render.cfg   | Ground terrain tessellation: 0=Off, 1=On                  | `0.000000` (Off)          | `1.000000` (On)         |
| `Render.Setting.TextureFiltering`        | render.cfg   | Texture anisotropic filtering: 0=Low ... 3=Ultra          | `1.000000` (Medium)       | `3.000000` (Ultra)      |
| `Render.Setting.TextureQuality`          | render.cfg   | Texture resolution quality: 0=Low ... 3=Ultra             | `2.000000` (High)         | `3.000000` (Ultra)      |
| `Render.Setting.VegetationQuality`       | render.cfg   | Vegetation detail level: 0=Low ... 4=Ultra                | `1.000000` (Medium)       | `4.000000` (Ultra)      |
| `Windowed`                               | settings.cfg | Window mode: 0=Fullscreen, 1=Windowed, 2=Borderless       | `0.000000` (Fullscreen)   | `2.000000` (Borderless) |

**Notes:**

- **HD Content Pack DLC:** Ultra textures (`Render.Setting.TextureQuality` `"3.000000"`) require downloading the free HD Content pack DLC on Steam/GOG. Furthermore, running Ultra textures requires at least 6GB of VRAM (8GB+ recommended) to avoid paging stutter.
- **Progression Bug (Big Game):** Uncapped frame rates (`Render.Setting.FrameRateLimit` `"3.000000"`) can block progression in the "Big Game" hunt mission. If this occurs, set it back to `2.000000` (100 FPS) or `1.000000` (60 FPS) until the mission is passed.
- **Ultrawide & Custom Resolutions:** If the game displays at stretched or incorrect aspect ratios, change `"Render.Setting.AspectRatioLock"` in `render.cfg` from `"1.000000"` to `"0.000000"`.
- **Read-Only Config:** If settings revert on launch, check that the `WB Games\Shadow of Mordor` folder and configuration files are not flagged as "Read-only" in Windows.

## Beast of Reincarnation

**Engine:** Unreal Engine 5

| Platform | Config Path                                                                     | Format |
| -------- | ------------------------------------------------------------------------------- | ------ |
| PC       | `%LOCALAPPDATA%\BeastOfReincarnation\Saved\Config\Windows\GameUserSettings.ini` | INI    |

**Key settings:**

| Key                            | Effect                                      | Recommended (performance) | Recommended (quality) |
| ------------------------------ | ------------------------------------------- | ------------------------- | --------------------- |
| `sg.ResolutionQuality`         | Internal render resolution scale %          | `67`                      | `100`                 |
| `sg.ShadowQuality`             | Virtual Shadow Maps resolution & cascades   | `1`                       | `4`                   |
| `sg.GlobalIlluminationQuality` | Lumen Global Illumination detail            | `0`                       | `4`                   |
| `sg.ReflectionQuality`         | Lumen Reflection detail                     | `1`                       | `4`                   |
| `sg.PostProcessQuality`        | Bloom, depth of field, & lens flare quality | `1`                       | `4`                   |
| `sg.TextureQuality`            | Texture streaming pool allocation           | `2`                       | `4`                   |

**Notes:**

- Config options are serialized inside a compressed binary container (`/Script/BeastOfReincarnation.AibouSaveDataContainer`) at `%LOCALAPPDATA%\BeastOfReincarnation\Saved\SaveGames\borSaveDataConfig.sav`.
- **Ultrawide 21:9 / 32:9 Fix (NexusMods #17)**: UE4SS + `StableCameraCpp` C++ camera plugin; removes pillarbox side bars and unlocks native 32:9 Super Ultrawide (5120x1440) rendering with `FOV=90.0`.
- **Native NVIDIA DLSS Frame Generation Bridge (NexusMods #12)**: Installed under `%GAME_DIR%\BeastOfReincarnation\Binaries\Win64\NativeDLSSG_Streamline\` via `amd_fidelityfx_dx12.dll` proxy, enabling native DLSS 3 Frame Generation on RTX 40-series GPUs.
- **DLSS 4.5 Binaries Update (NexusMods #49)**: Upgrades standard `nvngx_dlss.dll` to version 3.7+ / 4.5 for enhanced temporal reconstruction stability.
- **File Attributes / Exit Crash Fix**: Do not apply the Windows `ReadOnly` attribute to `Engine.ini` or `GameUserSettings.ini`. When the engine attempts to execute its shutdown `SaveConfig()` routine on exit, read-only file handles trigger an `ACCESS_DENIED` fatal crash.

---

## Crimson Desert

**Engine:** BlackSpace Engine (Pearl Abyss)

| Platform | Config Path                                                      | Format |
| -------- | ---------------------------------------------------------------- | ------ |
| PC       | `%LOCALAPPDATA%\Pearl Abyss\CD\save\user_engine_option_save.xml` | XML    |

**Key settings:**

| Key                                 | Effect                                               | Recommended (performance) | Recommended (quality) |
| ----------------------------------- | ---------------------------------------------------- | ------------------------- | --------------------- |
| `_upscaleResolution`                | DLSS/FSR render scale percentage (50%, 59%, 67%, AA) | `50%`                     | `67%`                 |
| `_shadowQualityLevelSelect`         | Shadow map cascade and resolution quality            | `Medium`                  | `Ultra`               |
| `_postProcessingQualityLevelSelect` | Post-process bloom & lens flare quality              | `Medium`                  | `Ultra`               |
| `_effectQualityLevelSelect`         | VFX particle density and lighting flashes            | `Medium`                  | `Ultra`               |
| `_enableHDR`                        | High Dynamic Range display output                    | `False`                   | `True`                |

**Notes:**

- Config settings are saved in XML format at `%LOCALAPPDATA%\Pearl Abyss\CD\save\user_engine_option_save.xml`.
- Supports NVIDIA DLSS 4.5, DLSS Frame Generation, and Reflex.

---

## World of Warcraft / Project Ascension

**Engine:** Blizzard WoW Engine (Modified WotLK 3.3.5a Client for Project Ascension)

| Platform             | Config Path                                                      | Format |
| -------------------- | ---------------------------------------------------------------- | ------ |
| Battle.net (Retail)  | `%PROGRAMFILES(X86)%\World of Warcraft\_retail_\WTF\Config.wtf`  | WTF    |
| Battle.net (Classic) | `%PROGRAMFILES(X86)%\World of Warcraft\_classic_\WTF\Config.wtf` | WTF    |
| Project Ascension    | `%GAME_DIR%\Launcher\resources\ascension-live\WTF\Config.wtf`    | WTF    |

**Key settings:**

| Key                     | Effect                                   | Recommended (performance) | Recommended (quality) |
| ----------------------- | ---------------------------------------- | ------------------------- | --------------------- |
| `SpellQueueWindow`      | Cast queue buffer latency tolerance (ms) | `100`                     | `150`                 |
| `farclip`               | Terrain and world render draw distance   | `777`                     | `1277`                |
| `groundEffectDensity`   | Ground clutter foliage density           | `32`                      | `256`                 |
| `groundEffectDist`      | Ground clutter draw distance             | `70`                      | `140`                 |
| `extShadowQuality`      | Dynamic shadow map quality               | `1`                       | `5`                   |
| `componentTextureLevel` | Character gear/model texture resolution  | `5`                       | `9`                   |
| `Sound_EnableHardware`  | Legacy hardware audio acceleration flag  | `0`                       | `0`                   |
| `Sound_NumChannels`     | Active audio mixing channels             | `64`                      | `128`                 |

**Notes:**

- **Project Ascension Client**: Runs on a customized Wrath of the Lich King (3.3.5a) engine binary supporting HD texture packs, wide FOV adjustments (`camerafov`), custom smooth nameplates, and memory-patched engine limits.
- **Spell Queue Latency Tuning**: The 3.3.5a engine defaults `SpellQueueWindow` to `401`ms. On modern low-latency connections, reducing this to `100–150`ms eliminates input lag and prevents miscasts during fast APM rotations.
- **Audio Acceleration Caveat**: `Sound_EnableHardware "1"` uses legacy DirectSound hardware acceleration, which causes audio crackling or crashes on Windows 10/11. Always force `Sound_EnableHardware "0"`.

---

## Aniimo

**Engine:** Unity 2022.3 (IL2CPP) with XRender Scriptable Render Pipeline

| Platform | Config Path                                     | Format                 |
| -------- | ----------------------------------------------- | ---------------------- |
| Steam    | `HKCU\Software\Aniimo\Aniimo`                   | Registry (PlayerPrefs) |
| Steam    | `%GAME_DIR%\Aniimo_Data\boot.config`            | boot.config (txt)      |
| Steam    | `%USERPROFILE%\AppData\LocalLow\Aniimo\Aniimo\` | Diagnostic logs (txt)  |

> **Note:** Aniimo stores its primary graphical settings as Unity PlayerPrefs in the Windows registry under `HKCU\Software\Aniimo\Aniimo`. Keys use Unity hash suffixes and must be edited while the game is fully closed.

**Key settings (Registry):**

| Key                                          | Effect                         | Recommended (performance)     | Recommended (quality)         |
| -------------------------------------------- | ------------------------------ | ----------------------------- | ----------------------------- |
| `CBT2_aoQuality_h1207271230`                 | Ambient Occlusion quality      | `0` (Off)                     | `3` (High)                    |
| `CBT2_ssrQuality_h2115069410`                | Screen-Space Reflection        | `0` (Off)                     | `2` (High)                    |
| `CBT2_FrameGeneration_h1717330342`           | DLSS 3 Frame Generation        | `"On"`                        | `"On"`                        |
| `CBT2_dlssModeInt_h286288869`                | DLSS Super Resolution mode     | `3` (Performance)             | `1` (Quality)                 |
| `CBT2_Antialiasing_h1715425529`              | Anti-aliasing method           | `"DeepLearningSuperSampling"` | `"DeepLearningSuperSampling"` |
| `CBT2_supportXGIProbe_h3576054414`           | Bake Global Illumination Probe | `0` (Off)                     | `1` (On)                      |
| `CBT2_mainLightShadowQuality_h3843041155`    | Shadow quality                 | `1` (Low)                     | `3` (High)                    |
| `CBT2_AnimationQuality_h1599077734`          | Animation update fidelity      | `1` (Low)                     | `3` (High)                    |
| `CBT2_ClientPuppetCountLimit_h3086980518`    | Wild creature draw limit       | `30`                          | `50`                          |
| `CBT2_ClientEnvObjectCountLimit_h1200965978` | Environment object draw limit  | `50`                          | `150`                         |

**Key settings (boot.config):**

| Key                                           | Effect                                   | Recommended                               |
| --------------------------------------------- | ---------------------------------------- | ----------------------------------------- |
| `memorysetup-main-allocator-block-size`       | Main thread allocator block size         | `33554432` (32MB)                         |
| `memorysetup-thread-allocator-block-size`     | Worker thread allocator block size       | `33554432` (32MB)                         |
| `memorysetup-gfx-main-allocator-block-size`   | Graphics command recording block size    | `33554432` (32MB)                         |
| `memorysetup-gfx-thread-allocator-block-size` | Graphics worker thread block size        | `33554432` (32MB)                         |
| `memorysetup-cache-allocator-block-size`      | Temporary cache allocator block size     | `8388608` (8MB)                           |
| `memorysetup-bucket-allocator-granularity`    | Sub-allocator cache alignment            | `16`                                      |
| `gc-max-time-slice`                           | Max incremental GC frame time slice (ms) | `1` (eliminates 144Hz/240Hz frame spikes) |
| `hdr-display-enabled`                         | Native HDR display output                | `1` (if HDR panel active)                 |
| `gfx-enable-gfx-jobs=1`                       | Multi-threaded rendering jobs            | `1` (Default)                             |
| `gfx-enable-native-gfx-jobs=1`                | Native GPU job dispatch                  | `1` (Default)                             |

> [!WARNING]
> **Game Update Overwrite Caveat:**
> Because `boot.config` resides inside `%GAME_DIR%\Aniimo_Data\boot.config`, any game update, patch, or Steam file integrity verification will reset `boot.config` to developer defaults. These settings should be backed up and re-applied following game updates.

**Depth of Field and Motion Blur Notes:**

- **XRender Pipeline:** Motion blur and depth of field are integrated into XRender passes without standalone registry switches in the current client build.
- **Blur Mitigation:** Keep Anti-Aliasing set to `DeepLearningSuperSampling` (DLSS Quality) to eliminate temporal blur from standard TAA. Enable DLSS 3 Frame Generation (`"On"`) for ultra-smooth frame pacing on high refresh monitors.
- **In-Game Camera:** Set Camera Shake / Screen Shake and Camera Follow Smoothing to 0 in game options to prevent velocity-induced camera blur and disorientation.
- **Sources:** [Steam Store — Aniimo](https://store.steampowered.com/app/4126040/Aniimo/), [PCGamingWiki — Aniimo](https://www.pcgamingwiki.com/wiki/Aniimo)

---

## Diablo IV

**Engine:** Blizzard Fenris Engine (Prism DirectX 12 renderer)

| Platform       | Config Path                                        | Format |
| -------------- | -------------------------------------------------- | ------ |
| Battle.net     | `%USERPROFILE%\Documents\Diablo IV\LocalPrefs.txt` | txt    |
| Steam          | `%USERPROFILE%\Documents\Diablo IV\LocalPrefs.txt` | txt    |
| Xbox Game Pass | `%USERPROFILE%\Documents\Diablo IV\LocalPrefs.txt` | txt    |

> **Note:** Diablo IV stores all client graphics, audio, and device configurations in `LocalPrefs.txt` in `%USERPROFILE%\Documents\Diablo IV\`. Settings use a `Key "Value"` format. Edits must be made while the game is closed.

**Key settings:**

| Key                           | Effect                                                                | Recommended (performance) | Recommended (quality) |
| ----------------------------- | --------------------------------------------------------------------- | ------------------------- | --------------------- |
| `TextureQuality`              | Texture streaming mipmap level (0=Low, 1=Med, 2=High, 3=Ultra)        | `1`                       | `3`                   |
| `TextureFilterQuality`        | Anisotropic filtering (0=Bilinear, 1=2x, 2=4x, 3=8x, 4=16x)           | `2`                       | `4`                   |
| `ShadowQuality`               | Shadow map resolution (0=Low, 1=Med, 2=High, 3=Highest)               | `1`                       | `3`                   |
| `FogQuality`                  | Volumetric fog resolution (0=Low, 1=Med, 2=High)                      | `0`                       | `2`                   |
| `GTAOQuality`                 | Ground Truth Ambient Occlusion (0=Off, 1=Low, 2=Med, 3=High, 4=Ultra) | `1`                       | `4`                   |
| `FullResReflections`          | Full-resolution screen space reflections (0=Half, 1=Full)             | `0`                       | `1`                   |
| `Distortion`                  | Spell distortion, explosion warping, heat haze (0=Off, 1=On)          | `0`                       | `0`                   |
| `ChromaticAberration`         | Edge color fringing filter (0=Off, 1=On)                              | `0`                       | `0`                   |
| `DisableChromaEffects`        | Disable peripheral RGB SDK polling (0=On, 1=Off/Disabled)             | `1`                       | `1`                   |
| `Raytracing`                  | Master DXR ray tracing toggle (0=Off, 1=On)                           | `0`                       | `1`                   |
| `RaytracedReflectionsQuality` | Ray-traced reflections (0=Off, 1=Medium, 2=High)                      | `0`                       | `2`                   |
| `RaytracedShadowsQuality`     | Ray-traced contact & sun shadows (0=Off, 1=Medium, 2=High)            | `0`                       | `1`                   |
| `RaytracedFoliage`            | Ray-traced shadows for foliage and grass (0=Off, 1=On)                | `0`                       | `1`                   |
| `RaytracedParticles`          | Ray-traced particle lighting (0=Off, 1=On)                            | `0`                       | `1`                   |
| `ResolutionScaling`           | Upscaler mode (0=None, 1=FSR1, 2=FSR2, 3=DLSS, 4=XeSS, 5=FSR3)        | `3`                       | `3`                   |
| `DLSS`                        | DLSS Super Resolution mode (0=DLAA, 1=Quality, 2=Balanced)            | `2`                       | `1` (or `0` DLAA)     |
| `DLSSG`                       | NVIDIA DLSS 3 Frame Generation (0=Off, 1=On)                          | `1`                       | `1`                   |
| `SharpenDLSS`                 | DLSS / DLAA reconstruction sharpening strength                        | `1.5`                     | `2.0`                 |
| `SkipIntroMovie`              | Skip opening Blizzard logos and intro cinematics                      | `1`                       | `1`                   |

### Diablo IV: Depth of Field & Blur Elimination

- **Motion Blur & Depth of Field:** The Fenris engine does not feature an exposed `MotionBlur` or `DepthOfField` toggle in `LocalPrefs.txt`. Depth of field is strictly applied to cinematic cutscenes.
- **Removing In-Game Blur:**
  - Set `Distortion "0"` to completely remove optical screen warping, heat shimmer, and shockwave blur from combat spells.
  - Set `FullResReflections "1"` to eliminate half-resolution SSR noise, temporal dither, and reflection grain.
  - Ensure `ChromaticAberration "0"` is set to prevent color dispersion and edge blur.
  - Use **DLSS Quality** or **DLAA** with `SharpenDLSS "2.0"` to eliminate temporal softness caused by standard TAA.
- **In-Game Accessibility Option:** In **Options → Accessibility / Gameplay**, set **Screen Shake** to `Off`. This stabilizes the camera during critical attacks and explosions, preventing camera-induced motion blur.
- **Ultrawide (32:9):** Diablo IV natively supports 21:9 and 32:9 (5120×1440). To keep HUD elements within comfortable peripheral view, navigate to **Options → Gameplay → HUD Centering** and select your preference.
- **Stutter Fix:** Always set `DisableChromaEffects "1"`. Continuous polling of Razer Chroma or Corsair iCUE RGB devices is known to cause severe micro-stuttering and disconnects during zone transitions.

**Sources:** [PCGamingWiki — Diablo IV](https://www.pcgamingwiki.com/wiki/Diablo_IV), [Blizzard Support](https://us.battle.net/support/en/article/334208), [NVIDIA GeForce — Diablo IV Ray Tracing Guide](https://www.nvidia.com/en-us/geforce/news/diablo-iv-ray-tracing-dlss-3-out-now/)

---

## Fable Anniversary

**Engine:** Unreal Engine 3 (Lionhead modified Wellington build)

| Platform | Config Path                                                     | Format |
| -------- | --------------------------------------------------------------- | ------ |
| Steam    | `%GAME_DIR%\WellingtonGame\Config\WellingtonSystemSettings.ini` | INI    |
| Steam    | `%GAME_DIR%\WellingtonGame\Config\WellingtonEngine.ini`         | INI    |
| Steam    | `%GAME_DIR%\WellingtonGame\Config\WellingtonInput.ini`          | INI    |
| Steam    | `%GAME_DIR%\WellingtonGame\Config\WellingtonGame.ini`           | INI    |
| Steam    | `%GAME_DIR%\Engine\Config\BaseInput.ini`                        | INI    |

> **Note:** On Steam, Fable Anniversary stores and reads active runtime settings directly in its installation directory (`%GAME_DIR%\WellingtonGame\Config\`). Legacy UE3 paths under `Documents\My Games\UnrealEngine3` are not used by the game. If settings reset on launch, set `WellingtonSystemSettings.ini` to read-only. Keep `WellingtonEngine.ini` writable. All config files must be encoded as UTF-8 without BOM (ANSI/ASCII); saving with a UTF-8 BOM corrupts section headers (e.g. `ï»¿[URL]` or `ï»¿[Engine.PlayerInput]`) and breaks game initialization or input bindings.

**Key settings:**

| Key                        | Effect                                  | Recommended (performance)       | Recommended (quality)           |
| -------------------------- | --------------------------------------- | ------------------------------- | ------------------------------- |
| `ResX`                     | Horizontal resolution                   | `2560`                          | `5120`                          |
| `ResY`                     | Vertical resolution                     | `1440`                          | `1440`                          |
| `DepthOfField`             | Camera focal depth of field             | `False` (Desktop) / `True` (TV) | `False` (Desktop) / `True` (TV) |
| `AllowRadialBlur`          | Radial screen blur on sprint and impact | `False` (Desktop) / `True` (TV) | `False` (Desktop) / `True` (TV) |
| `Bloom`                    | Lionhead HDR bloom and scene exposure   | `True`                          | `True`                          |
| `bUseSpecularBloom`        | Specular highlight bloom                | `False`                         | `False`                         |
| `UseVsync`                 | In-engine vertical sync                 | `False`                         | `False`                         |
| `MaxSmoothedFrameRate`     | Engine frame rate limiter (FPS cap)     | `144`                           | `144`                           |
| `MinSmoothedFrameRate`     | Minimum frame smoothing clamp floor     | `60`                            | `60`                            |
| `Acceleration`             | Mouse stick-emulation look acceleration | `1.0`                           | `1.0`                           |
| `Smoothing`                | Mouse look smoothing interpolation      | `0.0`                           | `0.0`                           |
| `EscapeVelocityStrength`   | Mouse look stopping drift inertia       | `0.0`                           | `0.0`                           |
| `CameraSensitivity`        | System camera rotation sensitivity      | `0.35` (Mouse) / `1.0` (Pad)    | `0.35` (Mouse) / `1.0` (Pad)    |
| `XboxTypeS_RightX`         | Gamepad right stick horizontal look pan | `Speed=1.4 DeadZone=0.08`       | `Speed=1.4 DeadZone=0.08`       |
| `XboxTypeS_RightY`         | Gamepad right stick vertical look tilt  | `Speed=1.1 DeadZone=0.08`       | `Speed=1.1 DeadZone=0.08`       |
| `MaxAnisotropy`            | Anisotropic texture filtering           | `8`                             | `16`                            |
| `MaxShadowResolution`      | Dynamic shadow resolution               | `1024`                          | `2048`                          |
| `MaxMultisamples`          | Multi-sample anti-aliasing (MSAA)       | `1`                             | `1`                             |
| `DynamicLights`            | Real-time dynamic lights                | `True`                          | `True`                          |
| `DynamicShadows`           | Dynamic entity shadows                  | `True`                          | `True`                          |
| `bEnableMouseSmoothing`    | Mouse input smoothing                   | `False`                         | `False`                         |
| `bViewAccelerationEnabled` | Mouse view acceleration                 | `False`                         | `False`                         |

### Fable Anniversary: Ultrawide (32:9), Controller Responsiveness & Eye Comfort Setup

Fable Anniversary uses Unreal Engine 3 which natively implements Vert- cropping at aspect ratios wider than 16:9, cutting off vertical field of view. Furthermore, default right analog stick deadzones and mouse stick emulation introduce noticeable camera lag and motion fatigue.

1. **Flawless Widescreen Installation:** Download and install [Flawless Widescreen](https://www.flawlesswidescreen.org/) (tested on v1.0.15).
2. **Plugin Activation:** In the Plugins list, search for and activate the **Fable Anniversary** plugin.
3. **Aspect Ratio & FOV:** Ensure **FOV Fix** and **Remove Letterbox** are enabled to restore Hor+ rendering across 5120×1440. Set **FOV Fine adjustment** to **`+0.50`** (note: the slider steps by 0.5 initially, then in 0.25 increments; `+0.50` is the optimal baseline) to widen the camera view and prevent peripheral optical stretching.
4. **Critical 32:9 WSGF Bug Warning (HUD Fix):** On 32:9 resolutions (5120×1440), **do NOT enable "HUD Fix" or "HUD Constrained to 16x9"** in Flawless Widescreen. As verified by WSGF, enabling HUD Fix on 32:9 causes all in-game menus (inventory, levelling, pause) to produce a black screen and strips the entire HUD upon returning to the game. Leave both HUD options unchecked on 32:9.
5. **Frame Pacing & Framerate Cap Unlock:** By default, `WellingtonEngine.ini` clamps maximum frame rate to 62 FPS. Setting `MaxSmoothedFrameRate=144` and `MinSmoothedFrameRate=60` unlocks smooth 60FPS+ / 144Hz performance. Keep in-engine `UseVsync=False` to prevent frame pacing stutter.
6. **Camera Smoothing, Gamepad Stick Tuning & Nausea Elimination:**
   - **Gamepad Right Stick Tuning:** In `WellingtonInput.ini`, update `XboxTypeS_RightX` to `Speed=1.4 DeadZone=0.08` and `XboxTypeS_RightY` to `Speed=1.1 DeadZone=0.08`. The stock 20% deadzone (`0.2`) and slow turning rate (`1.0`/`0.8`) make camera panning feel sluggish and heavy. Reducing deadzone to 8% and raising speed creates responsive, fluid camera control on Xbox and Luna controllers. Keep `CameraSensitivity=1.0` in `WellingtonSystemSettings.ini` when using gamepads.
   - **Mouse Emulation Tuning:** Setting `Acceleration=1.0`, `Smoothing=0.0`, and `EscapeVelocityStrength=0.0` under `[MobileInputZone]` in `WellingtonGame.ini` removes artificial joystick emulation lag and stopping drift. In `BaseInput.ini`, set `bEnableMouseSmoothing=False` and `bViewAccelerationEnabled=False`.
   - **Camera Centering Mechanic:** Note that the 2014 Anniversary remaster does _not_ offer an in-game "Camera Follow: Off" menu toggle (which was exclusive to the 2005 TLC release). The remaster uses hardcoded spring-damper camera tethering (`CAMERA_MODE_STRING_AND_CAGE`). Tapping **LT (Left Trigger)** instantly re-centers the camera directly behind the Hero.
   - **Control Scheme:** In **Options → Controls**, switch layout to **Traditional (TLC)** to decouple character direction from mouse aim.
7. **Visual Comfort & Viewing Distance Differentiation:**
   - **Mandatory Bloom (`Bloom=True`):** Lionhead's UE3 rendering pipeline couples scene tone mapping and exposure to the bloom filter. Setting `Bloom=False` breaks luminance calculations, turning the 3D game world and menus pitch black with only a central pinprick of light.
   - **Desktop Ultrawide Profile (<1m viewing distance on 32:9):** Disable Depth of Field (`DepthOfField=False`) and Radial Blur (`AllowRadialBlur=False`). On an ultra-wide panoramic monitor, focal blur creates continuous eye-refocusing fatigue and peripheral nausea.
   - **Steam Link / Couch TV Profile (3m+ viewing distance on 16:9):** Enable Depth of Field (`DepthOfField=True`) and Radial Blur (`AllowRadialBlur=True`). At living-room viewing distances, focal blur provides cinematic atmospheric depth without causing optical strain.

**Sources:** [PCGamingWiki — Fable Anniversary](https://www.pcgamingwiki.com/wiki/Fable_Anniversary), [WSGF — Fable Anniversary](https://www.wsgf.org/dr/fable-anniversary/en), [Flawless Widescreen](https://www.flawlesswidescreen.org/), [Steam Community — Fable Anniversary Tweaks](https://steamcommunity.com/sharedfiles/filedetails/?id=227181048)

---

## Minecraft Dungeons

**Engine:** Unreal Engine 4 (UE 4.25)

| Platform                        | Config Path                                                                                                                          | Format |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------ |
| Steam                           | `%LOCALAPPDATA%\Dungeons\Saved\Config\WindowsNoEditor\GameUserSettings.ini`                                                          | INI    |
| Steam                           | `%LOCALAPPDATA%\Dungeons\Saved\Config\WindowsNoEditor\Engine.ini`                                                                    | INI    |
| Microsoft Store / Game Pass     | `%LOCALAPPDATA%\Packages\Microsoft.Lovika_8wekyb3d8bbwe\LocalCache\Local\Dungeons\Saved\Config\WindowsNoEditor\GameUserSettings.ini` | INI    |
| Microsoft Store / Game Pass     | `%LOCALAPPDATA%\Packages\Microsoft.Lovika_8wekyb3d8bbwe\LocalCache\Local\Dungeons\Saved\Config\WindowsNoEditor\Engine.ini`           | INI    |
| Minecraft Launcher (Standalone) | `%LOCALAPPDATA%\Dungeons\Saved\Config\WindowsNoEditor\GameUserSettings.ini`                                                          | INI    |

> **Note:** Minecraft Dungeons configuration files are stored in `%LOCALAPPDATA%\Dungeons\` (Steam / Standalone) or under the `Microsoft.Lovika_8wekyb3d8bbwe` package folder (Windows Store / Game Pass).

**Key settings:**

| Key                              | Effect                               | Recommended (performance)  | Recommended (quality)      |
| -------------------------------- | ------------------------------------ | -------------------------- | -------------------------- |
| `ResolutionSizeX`                | Horizontal resolution                | `2560`                     | `5120`                     |
| `ResolutionSizeY`                | Vertical resolution                  | `1440`                     | `1440`                     |
| `AspectRatioAxisConstraint`      | FOV aspect ratio axis constraint     | `AspectRatio_MaintainYFOV` | `AspectRatio_MaintainYFOV` |
| `r.MotionBlurQuality`            | Motion blur sampling quality         | `0`                        | `0`                        |
| `r.MotionBlur.Max`               | Maximum motion blur distortion       | `0`                        | `0`                        |
| `r.DepthOfFieldQuality`          | Depth of field camera blur           | `0`                        | `0`                        |
| `r.SceneColorFringeQuality`      | Chromatic aberration color fringing  | `0`                        | `0`                        |
| `r.Tonemapper.GrainQuantization` | Film grain filter                    | `0`                        | `0`                        |
| `r.BloomQuality`                 | Glow and specular bloom intensity    | `0`                        | `1`                        |
| `r.Streaming.PoolSize`           | Texture streaming allocation (MB)    | `2000`                     | `4000`                     |
| `FrameRateLimit`                 | Maximum frame rate cap               | `60.000000`                | `144.000000`               |
| `bUseVSync`                      | In-engine VSync                      | `False`                    | `False`                    |
| `sg.ResolutionQuality`           | Internal rendering scale percentage  | `85.000000`                | `100.000000`               |
| `sg.ViewDistanceQuality`         | View distance and LOD scale          | `2`                        | `3`                        |
| `sg.AntiAliasingQuality`         | Temporal anti-aliasing (TAA) quality | `2`                        | `3`                        |
| `sg.ShadowQuality`               | Dynamic shadow resolution            | `1`                        | `3`                        |
| `sg.PostProcessQuality`          | Post-processing pipeline quality     | `1`                        | `2`                        |
| `sg.TextureQuality`              | Texture filtering and mipmaps        | `2`                        | `3`                        |
| `sg.EffectsQuality`              | Visual and particle effect density   | `1`                        | `3`                        |
| `sg.FoliageQuality`              | Grass and foliage density            | `1`                        | `3`                        |

### Minecraft Dungeons: Ultrawide (32:9) & Eye Comfort Setup

1. **Hor+ FOV Fix (Engine.ini):** Open `Engine.ini` and append the following block:
   ```ini
   [/script/engine.localplayer]
   AspectRatioAxisConstraint=AspectRatio_MaintainYFOV
   ```
   By default, Unreal Engine 4 cuts off the vertical viewport (Vert-) on ultrawide monitors. Adding `AspectRatio_MaintainYFOV` ensures the camera preserves vertical height and expands horizontally, granting a true 32:9 isometric view across 5120×1440.
2. **Eliminating Motion Blur & Edge Distortion:** Minecraft Dungeons does not include an in-game motion blur or chromatic aberration switch. Add these lines to `Engine.ini` under `[SystemSettings]`:
   ```ini
   [SystemSettings]
   r.MotionBlurQuality=0
   r.MotionBlur.Max=0
   r.DepthOfFieldQuality=0
   r.SceneColorFringeQuality=0
   r.Tonemapper.GrainQuantization=0
   r.BloomQuality=1
   ```
3. **In-Game Accessibility & Screen Shake:** In **Settings → Accessibility**, set **Screen Shake** to `Off`. This stabilizes the isometric camera during TNT explosions and boss attacks, preventing nausea and visual fatigue.
4. **21:9 HUD Positioning & Scale:** Minecraft Dungeons centers the primary health and artifact hotbar horizontally at the bottom of the screen. In **Settings → Display / Accessibility**, set **HUD Scale** to `85%–90%` to keep interface elements sharp and well-proportioned within the central 21:9 viewing zone. Enable **High Contrast Outlines** to keep heroes and allies distinct across wide panoramic screens.

**Sources:** [PCGamingWiki — Minecraft Dungeons](https://www.pcgamingwiki.com/wiki/Minecraft_Dungeons), [Minecraft Dungeons Feedback](https://feedback.minecraft.net/hc/en-us/articles/360044158652), [PCGamingWiki Community — Minecraft Dungeons Ultrawide Fix](https://community.pcgamingwiki.com/files/file/1905-minecraft-dungeons-fov-changer/)

---

## Star Wars: Outlaws

**Engine:** Snowdrop (DirectX 12)

| Platform                                   | Config Path                                                     | Format    |
| ------------------------------------------ | --------------------------------------------------------------- | --------- |
| Ubisoft Connect / Steam / Epic Games Store | `%USERPROFILE%\Documents\My Games\Outlaws\graphic settings.cfg` | CFG (Lua) |
| Ubisoft Connect / Steam / Epic Games Store | `%USERPROFILE%\Documents\My Games\Outlaws\state.cfg`            | CFG (Lua) |

> **Note:** Configuration files are stored as Lua-style key-value tables in `%USERPROFILE%\Documents\My Games\Outlaws\`. Files are encoded strictly as UTF-8 without BOM with LF line endings.

**Key settings:**

| Key                     | Effect                                  | Recommended (performance) | Recommended (quality)                 |
| ----------------------- | --------------------------------------- | ------------------------- | ------------------------------------- |
| `dof2`                  | Depth of field blur                     | `"Off"`                   | `"High"` (or `"Off"` for eye comfort) |
| `chromatic aberration`  | Lens chromatic aberration               | `false`                   | `false`                               |
| `vignette`              | Peripheral edge darkening               | `false`                   | `false`                               |
| `motion blur`           | Camera and object motion blur           | `false`                   | `false`                               |
| `lens cinematic effect` | Anamorphic streaks and lens flares      | `"Off"`                   | `"Low"` (or `"Off"` for eye comfort)  |
| `frameGeneration2`      | DLSS 3 Frame Generation                 | `"2x"`                    | `"2x"` (`"Off"` for Steam Link)       |
| `scaleType`             | Upscaler backend                        | `"DLSS"`                  | `"DLSS"`                              |
| `scaleQuality`          | Temporal upscaling preset               | `"Balanced"`              | `"Quality"`                           |
| `customFPSLimit`        | In-engine frame-rate limiter            | `144`                     | `144` (`60` for Steam Link)           |
| `rtdiffuse`             | Ray-traced diffuse indirect lighting    | `"Low"`                   | `"Medium"` / `"High"`                 |
| `rtspec`                | Ray-traced specular reflections         | `"Low"`                   | `"Medium"` / `"High"`                 |
| `rtxdi`                 | RTX Direct Illumination path tracing    | `"Off"`                   | `"Off"`                               |
| `nvReflex`              | NVIDIA Reflex low-latency mode          | `"On"`                    | `"On"` (`"Off"` for Steam Link)       |
| `rayReconstruction`     | DLSS Ray Reconstruction neural denoiser | `false`                   | `true` (`"Off"` with Reflex)          |

### Star Wars: Outlaws: Ultrawide (32:9) & Steam Link Streaming Setup

1. **Ultrawide (5120×1440) Eye Comfort:** On super-ultrawide 32:9 monitors, optical refocusing strain and peripheral smearing are major causes of visual fatigue. Setting `dof2 = "Off"`, `["chromatic aberration"] = false`, `vignette = false`, and `["lens cinematic effect"] = "Off"` removes artificial blurring and edge distortions across peripheral panels.
2. **DLSS Frame Generation (90+ FPS):** On RTX 40-series cards, enabling `frameGeneration2 = "2x"` combined with `scaleQuality = "Quality"` and `nvReflex = "On"` achieves 90+ FPS in dense open-world environments across 5120×1440.
3. **Steam Link 1080p Streaming (Flat 60 FPS):** When streaming over Steam Link, set `windowMode = "Borderless"` in `state.cfg` to prevent capture black screens and display mode reset crashes. Disable Frame Generation (`frameGeneration2 = "Off"`) to avoid stream latency, set a flat `customFPSLimit = 60`, disable in-game VSync (`presentInterval = "Off"`), and reallocate the 73% pixel reduction headroom into High-quality ray-traced lighting, particles, and vegetation.
4. **NVIDIA Reflex & Steam Link Clothing Glitch:** When streaming under Steam Link's DX12 backbuffer capture hook (especially with DLSS Ray Reconstruction active), NVIDIA Reflex (`nvReflex = "On"`) can cause frame queue race conditions where character clothing textures invert in colour (e.g. Kay's black pants turning white with inverted trim). Set `nvReflex = "Off"` to resolve this buffer desynchronisation.

**Sources:** [PCGamingWiki — Star Wars Outlaws](https://www.pcgamingwiki.com/wiki/Star_Wars_Outlaws)

---

## Aion 2

**Engine:** Unreal Engine 5 (DirectX 12)

| Platform | Config Path                                                            | Format |
| -------- | ---------------------------------------------------------------------- | ------ |
| Steam    | `%LOCALAPPDATA%\AION2\Saved_Steam\Config\Windows\GameUserSettings.ini` | INI    |
| Steam    | `%LOCALAPPDATA%\AION2\Saved_Steam\Config\Windows\Engine.ini`           | INI    |

> **Note:** Configuration files are located in `%LOCALAPPDATA%\AION2\Saved_Steam\Config\Windows\`. Files are encoded as UTF-8 without BOM with CRLF line endings.

**Key settings:**

| Key                              | Effect                                                   | Recommended (performance) | Recommended (quality) |
| -------------------------------- | -------------------------------------------------------- | ------------------------- | --------------------- |
| `bUseVSync`                      | In-game vertical synchronisation                         | `False`                   | `False`               |
| `FrameRateLimit`                 | In-engine frame rate cap (0 = uncapped)                  | `144.000000`              | `144.000000`          |
| `sg.MassiveGameQuality`          | Mass player battle & siege scalability                   | `1`                       | `3`                   |
| `sg.TextureQuality`              | Texture streaming quality (0–4)                          | `3`                       | `4`                   |
| `sg.GlobalIlluminationQuality`   | Lumen Global Illumination quality (0–4)                  | `1`                       | `3`                   |
| `sg.ReflectionQuality`           | Lumen reflection quality (0–4)                           | `1`                       | `3`                   |
| `sg.ShadowQuality`               | Virtual Shadow Maps (VSM) quality (0–4)                  | `1`                       | `3`                   |
| `r.ngx.dlss.enable`              | NVIDIA DLSS Super Resolution plugin                      | `1`                       | `1`                   |
| `r.NGX.DLSS.Quality`             | DLSS preset (1 = Performance, 2 = Balanced, 3 = Quality) | `1`                       | `3`                   |
| `r.Streamline.DLSSG.Enable`      | NVIDIA Streamline DLSS 3 Frame Generation                | `1`                       | `1`                   |
| `r.Reflex.Enable`                | NVIDIA Reflex Low Latency system                         | `1`                       | `1`                   |
| `r.Streaming.PoolSize`           | Texture streaming pool budget in MB                      | `2000`                    | `4000`                |
| `r.MotionBlurQuality`            | Camera and object motion blur (0 = off)                  | `0`                       | `0`                   |
| `r.DepthOfFieldQuality`          | Depth of field focal blurring (0 = off)                  | `0`                       | `0`                   |
| `r.SceneColorFringeQuality`      | Chromatic aberration lens fringing (0 = off)             | `0`                       | `0`                   |
| `r.Tonemapper.GrainQuantization` | Film grain noise overlay (0 = off)                       | `0`                       | `0`                   |
| `r.LensFlareQuality`             | Lens flare and streak artifacts (0 = off)                | `0`                       | `0`                   |

### Aion 2: Ultrawide (32:9), DLSS Quality & Frame Generation Setup

1. **Ultrawide (5120×1440) Eye Comfort:** On 32:9 super-ultrawide panels, wide peripheral blurring and chromatic fringing cause vestibular disorientation and severe eye fatigue. Disabling `r.MotionBlurQuality=0`, `r.DepthOfFieldQuality=0`, `r.SceneColorFringeQuality=0`, and `r.Tonemapper.GrainQuantization=0` ensures crystal-clear edge fidelity across the entire horizontal field of view.
2. **DLSS Quality & Streamline Frame Generation (60+ FPS):** On RTX 40-series cards (e.g. RTX 4070 SUPER), setting `r.ngx.dlss.enable=1`, `r.NGX.DLSS.Quality=3`, and `r.Streamline.DLSSG.Enable=1` reconstructs 5120×1440 from an internal 3413×960 render buffer and interpolates generated frames, delivering 90–144 FPS with minimal GPU load. If the game UI defaults to Performance mode upon first detection, set the in-game dropdown (**Settings → Graphics → Super Resolution**) to **Quality** and toggle **Frame Generation** to **On**. Frame Generation requires Hardware-Accelerated GPU Scheduling (HAGS) enabled in Windows 11.
3. **Massive Encounter Scalability:** NCSoft's custom `sg.MassiveGameQuality` regulates player model LODs, animation tick decimation, and particle budgets during world boss and siege events. Setting to `3` maintains high fidelity while preventing draw call saturation on 8-core CPUs like the Ryzen 7 5800X3D.

**Sources:** [Unreal Engine Docs — Scalability Reference](https://docs.unrealengine.com/5.0/en-US/scalability-reference-for-unreal-engine/), [PCGamingWiki — Unreal Engine 5](https://www.pcgamingwiki.com/wiki/Engine:Unreal_Engine_5)

---

## Tainted Grail: The Fall of Avalon

**Engine:** Unity (HDRP)

| Platform | Config Path                                                                                                | Format   |
| -------- | ---------------------------------------------------------------------------------------------------------- | -------- |
| Steam    | `%USERPROFILE%\AppData\LocalLow\Questline\Fall of Avalon\<SteamAccountID>\Saved\PlayerPrefs.data`          | JSON     |
| Steam    | `%USERPROFILE%\AppData\LocalLow\Questline\Fall of Avalon\<SteamAccountID>\Unsynchronized\PlayerPrefs.data` | JSON     |
| Steam    | `HKCU\Software\Questline\Fall of Avalon`                                                                   | Registry |
| Steam    | `%STEAM_LIBRARY%\common\Tainted Grail The Fall of Avalon\Fall of Avalon_Data\boot.config`                  | Text     |

> **Note:** Settings are split between `Saved\PlayerPrefs.data` (accessibility, HUD, camera, audio) and `Unsynchronized\PlayerPrefs.data` (graphics, upscaling, FOV, refresh rate). The Steam Demo installs to `Tainted Grail The Fall of Avalon Demo` while sharing the same `LocalLow\Questline\Fall of Avalon\` directory.

**Key settings:**

| Key / Setting                       | File                              | Effect                                       | Recommended (performance) | Recommended (quality)  |
| ----------------------------------- | --------------------------------- | -------------------------------------------- | ------------------------- | ---------------------- |
| `DOF`                               | `Unsynchronized/PlayerPrefs.data` | Depth of field post-processing blur          | `false`                   | `false`                |
| `Fog` / `Fog_low` / `Fog_high`      | `Unsynchronized/PlayerPrefs.data` | Atmospheric fog quality (0 = Low, 1 = High)  | `0` / `true` / `false`    | `1` / `false` / `true` |
| `MotionBlur`                        | `Saved/PlayerPrefs.data`          | Camera and object motion blur                | `false`                   | `false`                |
| `ChromaticAberration`               | `Saved/PlayerPrefs.data`          | Peripheral colour fringing                   | `false`                   | `false`                |
| `Vignette`                          | `Saved/PlayerPrefs.data`          | Screen-edge darkening vignette               | `false`                   | `false`                |
| `Accessibility_HeadBobbing_Allowed` | `Saved/PlayerPrefs.data`          | First-person camera oscillation              | `false`                   | `false`                |
| `Setting_ShowHealthVignette`        | `Saved/PlayerPrefs.data`          | Low-health red screen-edge vignette          | `false`                   | `false`                |
| `Setting_CompactWidescreenUI`       | `Saved/PlayerPrefs.data`          | Native compact widescreen HUD centring       | `true`                    | `true`                 |
| `Accessibility_MenuUIScale`         | `Saved/PlayerPrefs.data`          | HUD and menu UI scale percentage             | `90.0`                    | `100.0`                |
| `Settings_HorizontalFOV`            | `Unsynchronized/PlayerPrefs.data` | Horizontal field of view in degrees          | `95.0`                    | `100.0`                |
| `UpScalingType_DLSS`                | `Unsynchronized/PlayerPrefs.data` | NVIDIA DLSS Super Resolution                 | `true`                    | `true`                 |
| `Screenmanager Fullscreen mode_*`   | Registry (`PlayerPrefs`)          | Display mode (0 = exclusive, 1 = borderless) | `0`                       | `1`                    |

### Tainted Grail: The Fall of Avalon: Ultrawide (32:9) & Eye Comfort Setup

1. **60+ FPS at 5120×1440:** Enable **DLSS Quality** (`UpScalingType_DLSS = true`), set **Fog** to Low (`Fog = 0`, `Fog_low = true`, `Fog_high = false`), and lower **Vegetation** (Medium/High) and **VFX Quality** (Medium) in-game. Add `-force-d3d12` to Steam Launch Options to reduce Unity HDRP CPU draw-call stutters.
2. **Eye Comfort (`motion_comfort`):** Set `DOF = false`, `MotionBlur = false`, `ChromaticAberration = false`, `Vignette = false`, `Accessibility_HeadBobbing_Allowed = false`, and `Setting_ShowHealthVignette = false`, with `Settings_HorizontalFOV` between `95.0` and `100.0`.
3. **21:9 / 16:9 HUD Centring:** Keep `Setting_CompactWidescreenUI = true` for native ultrawide HUD centring and lower `Accessibility_MenuUIScale` to `90.0` if bottom notifications clip. If strict 21:9 framing or title-screen bar removal is needed, use the community _Ultrawide Fixes_ BepInEx plugin (`TargetAspect = 2.333333` in `BepInEx/config/ks.tgfoa.ultrawide-fixes.cfg`).

**Sources:** [PCGamingWiki — Tainted Grail: The Fall of Avalon](https://www.pcgamingwiki.com/wiki/Tainted_Grail:_The_Fall_of_Avalon), [Nexus Mods — Tainted Grail: The Fall of Avalon](https://www.nexusmods.com/taintedgrailthefallofavalon)

---

## Adding More Games

Create a pull request adding a new section to this file following the template above. Include:

- Verified config file paths (tested on a real installation)
- Key names confirmed against current game version
- Source citation (official game docs, community wiki, benchmark article)
