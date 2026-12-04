# The Coin Game VR — Motion Controls

**v1.2.3 | PCVR | OpenXR | Community mod**

[![Mod ZIP downloads](https://img.shields.io/github/downloads/BamaSuperman/The-Coin-Game-VR-Motion-Controls/v1.2.3/TheCoinGameVR-MotionControls-v1.2.3-Windows-x64.zip?label=Mod%20downloads&color=brightgreen)](https://github.com/BamaSuperman/The-Coin-Game-VR-Motion-Controls/releases/tag/v1.2.3)

Experience The Coin Game in VR with tracked motion-controller hands! Explore the island, visit arcades, drive golf carts, race go-karts, take limo rides and enjoy amusement park attractions.

Built upon [Hoshi82's original The Coin Game VR](https://github.com/Hoshi82/TheCoinGameVR). Special thanks to Hoshi82 for creating the VR foundation that made this expansion possible.

[Hoshi82’s v0.0.91 release](https://github.com/Hoshi82/TheCoinGameVR/releases/tag/v0.0.91) adapts this fork’s motion-control work and adds Valve Index bindings. That separate build was tested on a Bigscreen Beyond 2e with Index controllers; this fork’s v1.2.3 ZIP was tested on Quest 3 with Virtual Desktop and VDXR.

[![Watch the full gameplay trailer](https://img.youtube.com/vi/Y_0AfL_tDPo/hqdefault.jpg)](https://www.youtube.com/watch?v=Y_0AfL_tDPo)

https://github.com/user-attachments/assets/3a322e85-b17a-48e8-8dad-cb2bfcff679b

**[Watch the full trailer](https://www.youtube.com/watch?v=Y_0AfL_tDPo)** · **[Releases](https://github.com/BamaSuperman/The-Coin-Game-VR-Motion-Controls/releases)** · **[Buy me a coffee](https://buymeacoffee.com/bamasuperman)**

## Features
- Tracked motion-controller hands and controller-directed interaction with machines and menus.
- Item and ticket pickup.
- Motion-controlled Skee-Ball, basketball, Laser Tag and Power Puck.
- Controller-driven vehicles.
- Smooth and snap turning, teleport movement and seated height adjustment.
- Expanded watch message reader and in-game VR settings.

- <img width="1672" height="941" alt="Neon Arcade VR Controller Guide" src="https://github.com/user-attachments/assets/d5d6a65e-60e2-45f5-aa1f-8f87a2f0a8fc" />


Some arcade machines retain the original aiming controls.

**In development:** I’m working on more immersive motion controls for all of the physical games in The Coin Game.

## Download and installation

**[Download v1.2.3 for Windows x64 (ZIP)](https://github.com/BamaSuperman/The-Coin-Game-VR-Motion-Controls/releases/download/v1.2.3/TheCoinGameVR-MotionControls-v1.2.3-Windows-x64.zip)**. Do not install GitHub's automatically generated source-code ZIP.

1. Install the [Microsoft Visual C++ v14 Redistributable (x64)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/).
2. Close the game and back up your saves and existing mod files.
3. In Steam, right-click The Coin Game and select **Manage → Browse local files**.
4. Install [MelonLoader v0.7.3](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.3) separately for the game.
5. Extract the motion-control ZIP directly into the game folder containing `TheCoinGame.exe`. Avoid duplicate VR mod DLLs.
6. Connect your headset, activate your OpenXR runtime and launch the game through Steam.

For Virtual Desktop, VDXR is the tested OpenXR runtime.

## Controller controls

| Input | Action |
| --- | --- |
| Left thumbstick | Walk / steer vehicle |
| Left trigger | Run / vehicle brake |
| Left grip | Open watch menu |
| Y | Pause menu |
| Hold left thumbstick click | Aim and release to teleport when enabled |
| Right thumbstick | Turn / seated aim tilt when enabled |
| Right thumbstick click | Toggle thumbstick camera pitch |
| Right trigger | Interact / aim / select / accelerate |
| Right grip | Pick up items and tickets |
| A | Confirm / jump / vehicle handbrake |
| B | Cancel / exit machine or vehicle |
| Both thumbstick clicks | Open or close VR settings |
| F9 (keyboard) | Recenter headset yaw |

See the README included in the release ZIP for detailed setup and controls.

## Tested configuration

| Component | Tested |
| --- | --- |
| Game | Steam v1.0.11 |
| OS | Windows 10 |
| Headset | Meta Quest 3 |
| Connection | Virtual Desktop |
| Runtime | VDXR |
| Loader | MelonLoader 0.7.3 |

Other headsets and runtimes, a clean installation on a second PC, and multiplayer compatibility remain unverified.

## Multiplayer compatibility — untested

Koopzy (Koopz8) develops a separate multiplayer mod:
- [GitHub](https://github.com/Koopz8/tcg-multiplayer)
- [Nexus Mods](https://www.nexusmods.com/thecoingame/mods/9)

Compatibility with this VR mod has not been tested. Multiplayer VR is not a confirmed feature. Community testing is welcome; back up saves before experimenting.

## Troubleshooting and feedback

Check the OpenXR runtime, MelonLoader version, mod installation paths and `MelonLoader/Latest.log` if VR fails to start. Report your game version, headset, runtime, reproduction steps and relevant log excerpts with personal paths removed.

[Issues](https://github.com/BamaSuperman/The-Coin-Game-VR-Motion-Controls/issues)

## Credits and license

- **Hoshi82** — original VR mod and OpenXR foundation. [Original project](https://github.com/Hoshi82/TheCoinGameVR).
- **BamaSuperman** — motion-control expansion, development direction and gameplay testing.
- **OpenAI Codex and ChatGPT** — AI-assisted development and documentation.
- **Koopzy** — independent multiplayer mod.
- **LavaGang** — [MelonLoader](https://github.com/LavaGang/MelonLoader).
- **Khronos Group** — [OpenXR](https://github.com/KhronosGroup/OpenXR-SDK).
- **devotid** — [The Coin Game](https://store.steampowered.com/app/598980/The_Coin_Game/).

Original source: MIT, © 2026 Hoshi82. See [LICENSE](LICENSE). Third-party components retain their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the release package notices.

The fork's inherited source and build documentation may not yet reflect the motion-control binaries. Use the packaged README for this release.

## Support development

The mod is free. If you enjoy my additional VR modding work, optional support is appreciated but never required.

[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/bamasuperman)

This is an unofficial experimental community mod, not affiliated with or endorsed by the game developer or publisher. Enjoy the island in VR!
