IL2MouseStick v0.2.1 — Mouse Joystick for IL-2 Sturmovik 1946
============================================================

**Download:** [IL2MouseStick-Setup-v0.2.1.zip](https://github.com/4MWIT/IL2-1946-Mouse-Stick/releases/tag/v0.2.1)

Mouse control for IL-2 Sturmovik 1946, built on IL-2 Graphics Extender (IL2GE)
and IL-2 Selector. Works with BAT, Ultrapack, HSFX, SAS Modact, Dark Blue World
and other modded 4.12.2+ installs. No vJoy and no external drivers.

1. Close IL-2 and JSGME. Extract the ZIP and run `IL2MouseStick-Setup.exe`.
2. Select the folder that contains `il2fb.exe` and click **Install**.
3. Open JSGME and enable **IL2MouseStick**.

In the game, open **Controls** and turn on **Mouse stick** in the bottom bar.
Moving the mouse deflects roll and pitch, and the stick stays where you leave it.
Hold **RMB** or **MMB** to look around without moving the stick. Releasing
**MMB** returns the view to forward. Sensitivity, curve and Invert Y sit on
the same bar and are saved to `conf.ini`.

For the cleanest result, set `mouseUse=2` under `[rts]` in `conf.ini`. The
Windows pointer then stays hidden in flight and only the HUD ring and dot are
shown.

Requirements: IL2GE (`il2ge.dll`), IL-2 Selector (`il2fb.ini`) and JSGME.
Runtime log: `il2ge/mouse-stick.log`. Installer log:
`%LOCALAPPDATA%\IL2MouseStick\setup.log`.

To remove, disable the mod in JSGME and click **Remove** in the setup app.

Support me and get access to exclusive mods: https://boosty.to/il2_4wit
