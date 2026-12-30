# Last Stop · Manhattan

**[Windows releases](https://github.com/fra84x/last-stop-manhattan/releases)**　·　[Player guide](PLAYER-GUIDE.md)　·　[Benchmarks](BENCHMARKS.md)　·　[Credits](CREDITS.txt)

You have fourteen rounds, seven infected closing in and a yellow cab between you and the first one. Fight through five waves in Times Square, then make it to the subway at **42nd Street**.

![First-person combat on a rain-soaked street in Times Square](Images/Combat.png)

> The Windows installer is being tested before public release. The game will be available from Releases.\n\n## Play the demo

Last Stop is a free, single-player survival horror game for Windows. It runs offline. The demo contains blood, horror scenes and flashing lights.

1. Select **Last-Stop-Manhattan-Setup-Win64.exe** under **Assets** on the [release page](https://github.com/fra84x/last-stop-manhattan/releases). The automatic *Source code* archives contain this page and screenshots.
2. Run the installer, read the [terms](TERMS.txt) and choose an installation folder. A desktop shortcut is optional. Start **Last Stop Manhattan** from the Windows Start menu.
3. Press **2** for English or **1** for Italian. Press **Enter** at the title screen to start. Use **L** on the title screen or while paused to switch languages. The Siren speaks Italian with subtitles in your chosen language.

[Language selection](Images/Language.png)　·　[Controls](Images/Controls.png)

## Survive the first wave

You start at 100 health. Walk over weapons and supplies to collect them. Green medical kits restore up to 35 health. If you have full health, the kit stays on the ground. After the fifth wave, follow the marker to the subway. Choose **Endless Survival** if you want to keep fighting.

| Action | Controls |
| --- | --- |
| Move, sprint, jump | WASD, Shift, Space |
| Look around | Mouse, touchpad or arrow keys |
| Fire | Left click or Ctrl |
| Aim | Right click or E |
| Select a weapon | 1, 2, 3 or mouse wheel |
| Reload | R |
| Flashlight, map | F, M |
| Controls, pause | F1, Esc |
| Photo mode, quick shot | O, K |
| Frame rate, graphics | F4, F7 |

Playing on a laptop? You can keep moving with **W**, turn with the **arrow keys** and fire with **Ctrl**. This also works when the touchpad ignores swipes while you type.

## Explore Midtown

| Times Square by day | The Siren | West 44th Street |
| --- | --- | --- |
| [![Daylight at One Times Square](Images/Daylight.png)](Images/Daylight.png) | [![A close-up of the Siren](Images/Siren.png)](Images/Siren.png) | [![The Theater District after dark](Images/Theaters.png)](Images/Theaters.png) |

Press **F10** on the title screen to explore without enemies. Use **T** to switch to daylight. Press **P** to pause and use the arrow keys to browse 39 viewpoints. At the title screen, **F8** opens the character gallery.

The walkable area covers Midtown from 42nd to 47th Street between Sixth and Eighth Avenues. The skyline and bridges extend beyond that area. The city combines New York public data with original models. Vehicles are stationary. Some signs, storefronts and street details are fictional. All screenshots come from the game.

## Graphics and performance

You need 64-bit Windows, DirectX 12, a graphics card with Shader Model 6 support and current drivers. The Windows build includes the runtime. No editor or online account is required.

Open **F7** to select an image reconstruction mode. On supported RTX cards, **F6** compares DLSS Super Resolution and TSR at the same internal resolution. Try DLAA for close-ups. Press **F7**, then **B** at the title screen to run all five waves as a benchmark.

| Output | Preset | Average over five waves |
| --- | --- | ---: |
| 1920 × 1200 | Ultra · DLSS Quality | 107.7 fps |
| 2560 × 1600 | Ultra · DLSS Quality | 75.0 fps |
| 3840 × 2160 | Ultra · DLSS Performance | 50.8 fps |

These [benchmark results](BENCHMARKS.md) were measured offscreen on a GeForce RTX 5070 Laptop GPU using scripted inputs in real time. Frame generation was off. Performance varies with hardware, power settings and the scene.

## Verify the download

This demo is unsigned. Windows may show an unknown publisher warning. Before running the installer, compare the result of this PowerShell command with the SHA-256 value on the release page.

```powershell
Get-FileHash -Algorithm SHA256 .\Last-Stop-Manhattan-Setup-Win64.exe
```

[Report a problem](https://github.com/fra84x/last-stop-manhattan/issues) with your game version, graphics card, resolution and the steps that reproduce it. Please remove any personal information from screenshots or logs before posting.
