# Last Stop · Player guide

## First launch

Download **Last-Stop-Manhattan-Setup-Win64.exe** from the [latest release](https://github.com/fra84x/last-stop-manhattan/releases/latest). Open it, read the terms, choose the installation folder and follow the steps. You can add a desktop shortcut. Start **Last Stop Manhattan** from the Windows Start menu.

Select **English** or **Italiano** with the arrow keys and press Enter. You can also click a language or press **1** for Italian or **2** for English. The game remembers your choice. Press **L** at the title screen, in the pause menu or in the controls menu to change it. You can switch languages while paused without restarting the current wave. The Siren speaks Italian with subtitles in your selected language.

Your language, settings, photos and high score stay in `%LOCALAPPDATA%\Last Stop Manhattan\Profilo`. Paste that path into File Explorer to find the folder. To update the game, close it and run the next installer for the same Windows account. To remove the game, use **Settings → Apps → Installed apps → Last Stop Manhattan → Uninstall**. Your profile is kept separately so you can keep playing after a reinstall.

Use Windows x64, DirectX 12, Shader Model 6 and an up-to-date graphics driver. If the Microsoft Visual C++ runtime is missing, the installer is in `Windows/Engine/Extras/Redist/en-us/vc_redist.x64.exe`.

## One way out

In the campaign, survive five waves and reach the marked exit at Times Sq – 42 St. Endless Survival keeps spawning new waves until you fall.

You start with **Pulse** and 100 health. Pick up **Burst** and **Wave** by walking over them. Collect ammo for weapons you have found. A green kit restores up to 35 health. The map shows enemies in red, medical kits in green, weapons in blue and ammo in white.

| Action | Controls |
| --- | --- |
| Move | W, A, S, D |
| Look | Mouse, touchpad or arrows |
| Sprint, jump | Shift, Space |
| Fire, aim | Left and right mouse buttons, or Ctrl and E |
| Reload | R |
| Select or cycle weapons | 1, 2, 3 or Q and the mouse wheel |
| Flashlight, map | F, M |
| Pause or go back | Esc |
| Controls, audio | F1, F2 |
| Quality preset, frame times | F3, F4 |
| Night or dusk, daylight | F5, T |
| Compare reconstruction methods, graphics | F6, F7 |
| Windowed or full screen | Alt + Enter |

In **Controls and options**, use the left and right arrows for look sensitivity, up and down for volume, and **I** to invert the vertical axis.

### Playing with a touchpad

Hold W and swipe to look around. On supported versions of Windows 11 the game asks Windows to allow touchpad input while keys are held during direct control. Your Windows preference applies in the menus. The game leaves desktop settings unchanged.

If a swipe still fails, use the arrows to turn, either Ctrl key to fire and E to aim. You can use these keys while walking. In photo mode Ctrl slows the camera and E raises it.

## Explore the city

Press **F10** from the title screen for the tour. Press **T** to switch between daylight and your previous lighting. Press P to pause and use the left and right arrows to select a viewpoint.

- **1–7** jump to Times Square, Sixth Avenue, the West 44th Street theaters, the skyscrapers, the bridges, Duffy Square and Central Park. Move right from Central Park to see the lake and Bow Bridge.
- **I** shows information about the building in the center of the view. **V** opens a nearby Google Street View panorama in your browser when available. External links need an internet connection.
- **Tab** switches between viewpoints and walking. Press **M** while walking, choose one of 18 intersections with the arrow keys, then press Enter to travel there. Fast travel is limited to the tour.
- **F9** hides the interface. **Esc** closes the map or returns to the title screen.

The playable rectangle spans roughly 470 × 582 meters, including buildings. Building interiors, subway tunnels and distant bridges are outside the playable area. Street details combine municipal data with artistic reconstruction. This is a fictional setting and is unsuitable for real navigation.

## Photograph the infected

Press **O** in combat to freeze the action and hide your weapon. Move the camera up to 23 meters from your character. Some environmental effects may continue to move.

| Action | Controls |
| --- | --- |
| Move and look | WASD and mouse |
| Descend, ascend | Q, E |
| Move slowly, move quickly | Ctrl, Shift |
| Zoom | Mouse wheel |
| Focus on the nearest face to the crosshair | Left click |
| Change aperture or keep everything in focus | Right click |
| Light the scene | T, F5 |
| Hide controls, reset camera | F9, R |
| Save a clean photo | Enter |
| Return to combat | O or Esc |

For a portrait, move in close and click the face. Use the wheel to frame the shot. At f/1.8, the background appears softer. **K** also takes a quick shot in combat, on the tour and in the character gallery. PNG files are saved at the game window resolution under `Profilo/Saved/Foto`.

## Character gallery

Press **G** at the title screen to open the gallery. **F8** takes you straight to the Siren. Switch characters with the arrows. Drag the model or use A and D to rotate it. Z or the wheel changes the framing, V changes the variant and Space cycles the motion. Press P to pause, then use comma and period to step through frames. F9 hides the controls and R resets the view.

## Graphics and benchmarking

The game starts on Ultra and selects DLSS Quality on supported RTX cards on first launch. Saved preferences apply on later starts. Press **F3** to cycle between Balanced, High, Ultra and Cinema.

Use **F7** to select DLSS Quality, Balanced, Performance or DLAA. **F6** compares DLSS with TSR at matching internal resolution. With DLAA it switches to native TSR. If NVIDIA NGX is unavailable, the game falls back to TSR. This release has no frame generation or DLSS 5 Neural Rendering.

The graphics panel shows input resolution on the left and output resolution on the right. At 2560 × 1600, DLSS Quality uses approximately 1707 × 1067 internally. Try DLAA for portraits or DLSS Balanced for a higher frame rate.

From the title screen, open F7 and press **B** for a roughly 90-second automatic run. The camera turns quickly. Esc cancels the test. The bar chart follows all five waves to the subway. For 60 fps, look for a mean of at least 60 fps and a 95th-percentile frame time of 16.67 ms or less. Press Enter to return to graphics, change the settings and press B to compare another run. Completed tests are saved under `Profilo/Saved/Prove` and leave your high score unchanged.
