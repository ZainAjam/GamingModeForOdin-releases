# Gaming Mode for Odin

Turns an AYN Odin 2 Pro into a console-like device: it boots into the launcher you choose, runs
one app at a time, and puts the Odin's settings in a control panel you open by holding Home.

An unofficial app, not made or supported by AYN. This repository holds public releases only, not
the source code.

![The Game tab over a game](screenshots/game-settings.jpg)

- [Setup](#setup) and [controls guide](#controls-guide)
- [Control panel](#control-panel)
- [Game tab](#game-tab)
- [Home button and closing apps](#home-button-and-closing-apps)
- [Home screen](#home-screen)
- [Settings and app manager](#settings-and-app-manager)
- [Updates](#updates)
- [Behind the scenes](#behind-the-scenes)
- [Requirements](#requirements), [install](#download-and-install) and [removal](#before-you-install)

## Setup

On first run, a few short steps turn the Odin into a console. Everything chosen here can be changed
later, and setup can be run again from **Settings → Reset**. Choosing Gaming mode launcher adds a step
for how it looks.

| What you get | Permissions, with the reason for each |
|---|---|
| ![Welcome](screenshots/setup-welcome.jpg) | ![Permissions](screenshots/setup-permissions.jpg) |

| Your home launcher | Home button behaviour |
|---|---|
| ![Choose a home launcher](screenshots/setup-launcher.jpg) | ![Home button](screenshots/setup-home-button.jpg) |

Setup also asks about **Fullscreen mode** (no notification shade, status bar or navigation bar) and
**Wi-Fi sleep**.

| Wi-Fi sleep |
|---|
| ![Wi-Fi sleep](screenshots/setup-wifi-sleep.jpg) |

A last page sums up your choices before you finish.

![Summary of choices](screenshots/setup-ready.jpg)

## Controls guide

After setup, a short guide shows where the Odin 2's buttons are and what they do, starting with
Home. **L1/R1** turn the pages and it can be skipped. Open it again from **Settings → Overview**.

| The buttons | The Home button |
|---|---|
| ![Meet your Odin 2](screenshots/guide-controls.jpg) | ![What the Home button does](screenshots/guide-home.jpg) |

## Control panel

Hold **Home** to open it over whatever is running. It works by touch or with the controller:
**L1/R1** change tabs, and **B** or a tap outside closes it. It takes the colour of your stick
lights. The volume buttons show their own bar at the bottom of the screen.

The top shows the time, date and:

- **Network:** Wi-Fi signal strength or Ethernet, not connected, and orange when there is no
  internet. Left out while Wi-Fi is off.
- **Bluetooth:** on, or connected (a dot either side). Left out while Bluetooth is off.
- **Battery:** a bolt while charging, and a plug when on power without charging, as with charging
  separation. With battery saver on, the icon turns amber with a plus.

| Tab | What is in it |
|---|---|
| **Quick** | Do not disturb and airplane mode, then brightness and the media, notification and alarm volume, then Wi-Fi and its networks, Bluetooth and its devices, USB connection notification and Quick Share |
| **Power** | Performance mode, fan (including a custom speed), battery saver, charging separation, charging LED |
| **Controls** | Controller style, L2/R2 mode, M1 and M2 buttons, joystick calibration and gamepad test, virtual mouse, vibration and its strength (a short buzz lets you try each level) |
| **Display** | Saturation, auto-rotate, force landscape, keep screen on, night light, dark theme, colour inversion, video output options, an **Ambient LED** pop-up for the stick and handle lights: a colour dial, the usual colours, which lights to change, brightness and saturation. It opens over whatever is open and works from the d-pad (press A on the dial or a slider, then use the d-pad) |
| **Apps** | Home launcher, Android settings, Odin settings, Gaming mode settings |

| Quick | Power |
|---|---|
| ![Quick tab](screenshots/panel-quick.jpg) | ![Power tab](screenshots/panel-power.jpg) |

| Controls | Display |
|---|---|
| ![Controls tab](screenshots/panel-controls.jpg) | ![Display tab](screenshots/panel-display.jpg) |

| Apps | Ambient LED pop-up |
|---|---|
| ![Apps tab](screenshots/panel-apps.jpg) | ![Ambient LED pop-up](screenshots/ambient-led.jpg) |

## Game tab

Shown while a game is open, in orange. If a screen recording is still running after you leave the
game, the tab stays with just **Stop recording**.

- **Close current game:** at the very top, closes the game on the spot.
- **This game:** performance, fan, controller style and L2/R2 mode kept for each game. They apply
  while the game is in front and your usual settings come back when you leave.
- **Capture:** screenshot and screen recording with the game's sound (saved to Movies). While
  recording, the stick lights pulse red (never in the video) and a red dot can show in the top left
  corner (it is part of the video). Each has its own switch.
- **While playing:** AFK dark screen, No alerts, and Speed up (ends background apps).
- **Key mapping:** turns buttons and sticks into touches, for games played by touch.
- **Sharing layouts:** export and import your layouts.
- **Right now:** FPS, CPU, temperature and memory, also as a floating counter.
- **How these work:** a short guide on the device.

| Settings per game, and capture | While playing |
|---|---|
| ![Per-game settings](screenshots/game-settings.jpg) | ![Capture and while playing](screenshots/game-while-playing.jpg) |

| Key mapping | Sharing layouts and performance figures |
|---|---|
| ![Key mapping](screenshots/game-key-mapping.jpg) | ![Sharing layouts and performance figures](screenshots/game-figures.jpg) |

The floating counter stays in the corner while you play. The volume bar shows when you press a
volume button.

![Floating counter and volume bar](screenshots/counter-volume.jpg)

### Key mapping editor

Add buttons, a left or right stick, or a camera stick, drag each onto the spot it should touch,
then Save. Each game can have several layouts. The sticks, d-pad and analog triggers still reach
the game as controller input too.

![Key mapping editor](screenshots/mapping-editor.jpg)

### AFK screen

Darkens the screen while the game keeps running. Press **A** three times, quickly, to come back. It
ends by itself if you leave the game.

![AFK screen](screenshots/afk.jpg)

## Home button and closing apps

- **One press** goes to your launcher. **Holding** it opens the control panel. The guide button on
  an external controller does the same.
- **Close the game or app when I press Home** (on by default): only one thing runs at a time.
  Launchers and Android and Odin settings are never closed, and apps with a background service,
  such as file sync, keep running without their window.
- **Ask me before closing it** (on by default): because unsaved progress is lost. **Cancel** or
  **B** returns to the app.
- **Recent apps** (off by default): press Home twice. Left and right choose, **A** opens, up closes
  an app and **Close all** closes them all. By touch, tap to open and swipe up to close. With the
  first switch on, there is rarely more than one app to show.

| Ask before closing | Recent apps |
|---|---|
| ![Close app prompt](screenshots/close-prompt.jpg) | ![Recent apps](screenshots/recents.jpg) |

## Home screen

The device boots into the home launcher you choose, such as ES-DE or the Odin Launcher. Or use the
built-in **Gaming mode launcher**: the time, date, network, battery and a grid of apps, made for the
d-pad. **A** opens an app; holding **A**, or **Start**, hides it or shows its info. Its look can be
changed in settings.

![Gaming mode launcher](screenshots/launcher.jpg)

## Settings and app manager

**Settings** covers Fullscreen mode, the home launcher and its home screen, the optional **Gaming mode
keyboard** (made for the d-pad: **A** types, **X** backspace, **Y** space, **Start** Enter, hold **L2** for
capitals; holding a key repeats it), the Home button, app
management, the control panel (switch off any item of any tab) and Wi-Fi sleep. Like the control panel, it takes the colour of your stick lights.
**Backup** saves the app's settings, the per-game choices and the key layouts to a file you choose and
restores them later; it leaves out your GitHub access token and anything changed on the device itself
(Odin settings, disabled apps, lights).
**Reset** has running setup again and **Factory reset**, which puts the device back as it was before
setup. With the d-pad, **Right** from the menu goes to the top of the page.

| Settings | Home launcher, with the home screen options below |
|---|---|
| ![Settings](screenshots/settings.jpg) | ![Home launcher page](screenshots/settings-launcher.jpg) |
| **Keyboard** page | The Gaming mode keyboard |
| ![Keyboard page](screenshots/settings-keyboard.jpg) | ![Gaming mode keyboard](screenshots/keyboard.jpg) |
| **Backup** page | |
| ![Backup page](screenshots/settings-backup.jpg) | |

![App management](screenshots/app-management.jpg)

**App management** has two parts. **Enable or disable apps** turns off apps you do not use, grouped by
how safe that is; parts the device needs are locked. **Apps to never close** picks the apps that
Home and Close all leave running, such as a music player.

![App manager](screenshots/app-manager.jpg)

## Updates

**Settings → About** has **Check for updates**, which looks at the releases here. When there is a
newer one, its notes and a **Download and install** button appear. The app closes once it has
installed; open it again as usual. The page also shows your version and the changelog.

![About page](screenshots/about.jpg)

## Behind the scenes

- **Fullscreen mode** (on by default): no notification shade, status bar or navigation bar. Swipes
  along the bottom edge are switched off; Home and Back on the controller keep working.
- **Wi-Fi sleep:** on battery, Wi-Fi turns off after the screen has been off for a set time
  (5 minutes to begin with) and back on when you wake the device.

## Requirements

- AYN Odin 2 Pro on stock Android 13. Other devices have not been tried.
- No accounts on the device and no other device owner during setup

## Download and install

Get the APK from [Releases](https://github.com/ZainAjam/GamingModeForOdin-releases/releases),
install it, open it and follow setup. The current version is **1.8**.

Version 1.1 has no update button: download 1.8 and install it over your copy, once. Your settings are
kept. From then on, update from **Settings → About**.

If you have a test copy signed with a different key, remove it first: run **Factory reset** in its
settings, then uninstall it.

## Before you install

The app becomes the **device owner** and uses the Odin's system service to change settings with
full privileges. A firmware update could break parts of it. Use it at your own risk.

To remove it, run **Factory reset** in the app's settings, then uninstall it.
