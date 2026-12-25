# BlockFlow for LeviLauncher Android

## Introduction

BlockFlow animates blocks as you place them. Each new block slides, pops, or
settles into position, and a burst of particles marks where it landed. When you
punch a block, it shakes or jolts. BlockFlow runs on the client and is made for
[LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android).

## Features

- **Placement styles:** Pop Up & Settle, Grow, Classic (A Good Place), Custom,
  Random Preset, Resource Pack, and more. Choose Off for no animation.
- **Placement particles:** a burst of textured fragments of the placed block.
- **Punch reaction:** Shake or Jolt while you break a block, with an optional
  progressive mode that grows with each hit.
- **Impact ring:** an optional ring effect when a block lands.
- **Resource pack rules:** per-block animations through the A Good Place format.
- **Creative-mode breaking** is supported.

## System Requirements

| Requirement | Value |
| --- | --- |
| Platform | Android, 64-bit ARM (`arm64-v8a`) |
| Launcher | LeviLauncher Android with Preloader and Mod Menu |
| Minecraft Bedrock | 1.26.70.3 |

## Installation

1. Install [LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android/releases)
   with Preloader support.
2. Download `BlockFlow.mcmod` from the
   [release page](https://github.com/Zxwmwmwm/BlockFlow-LL-Android/releases) and import it
   through the launcher's mod manager.
3. Enable **BlockFlow**, then launch Minecraft 1.26.70.3.

## Configuration

Open **Mod Menu → BlockFlow → Animation**.

| Setting | Range | What it does |
| --- | --- | --- |
| Animation Style | list | Motion used for each placed block. Off disables it. |
| Distance | 0.05 to 0.60 blocks | Travel distance for Pop Up, and drift for Classic. |
| Intensity | 0.10 to 2.50 × | Strength of the Grow scale and the Custom pose. 1.0 is the default. |
| Duration | 0.05 to 2.00 s | How long one placement animation takes. |
| Easing | −0.99 to 0.99 | Shape of the motion. Negative eases in, positive starts fast. |
| Placement Particles | on / off | Particle burst on placement. |
| Particle Delay | 0 to 2.0 s | Wait before the particle burst appears. |
| Impact Ring | on / off | Ring effect on landing. |
| Punch Reaction | Off / Shake / Jolt | Motion while a block is being broken. |
| Progressive Punch Reaction | on / off | Makes the punch reaction grow with each hit. |
| Use Resource Pack Rules | on / off | Applies per-block animations from resource packs. |

Custom styles have their own sliders, and five preset slots save them.

## Credits & Acknowledgements

- **[Zxwmwmwm](https://github.com/Zxwmwmwm):** BlockFlow development.
- **[LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android):**
  native mod support and the in-game Mod Menu.
- **[Preloader for Android](https://github.com/LiteLoader/preloader-android):**
  native mod loading.

## Contact & Troubleshooting

Report bugs on the [issues page](https://github.com/Zxwmwmwm/BlockFlow-LL-Android/issues).
Include your BlockFlow version, your Minecraft and LeviLauncher versions, the
setting involved, and the steps to reproduce the problem.
