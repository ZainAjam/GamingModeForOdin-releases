# Gaming Mode for Android Handhelds

Turns an AYN Odin 2 Pro into a console-like device: it boots into the launcher you choose, runs
one app at a time, and puts the Odin's settings in a control panel you open by holding Home.

An unofficial app, not made or supported by AYN. This repository holds public releases only, not
the source code.

## Features

- A control panel for Wi-Fi, Bluetooth, brightness, volume, performance, fan, controls and display
- A Game tab while a game is open: settings kept per game, screenshots and recording, a dark AFK
  screen, key mapping and performance figures
- Your choice of home launcher, including a built-in one made for the d-pad
- One app at a time, with a warning before closing; hidden system bars
- Wi-Fi sleep while the screen is off, an app manager, and a factory reset

## Requirements

- AYN Odin 2 Pro on stock Android 13. Other devices have not been tried.
- No accounts on the device and no other device owner during setup

## Download and install

Get the APK from [Releases](https://github.com/ZainAjam/GamingModeForAndroidHandhelds-releases/releases),
install it, open it and follow setup. The current version is **1.1**.

If you have a test copy signed with a different key, remove it first: run **Factory reset** in its
settings, then uninstall it.

## Before you install

The app becomes the **device owner** and uses the Odin's system service to change settings with
full privileges. A firmware update could break parts of it. Use it at your own risk.

To remove it, run **Factory reset** in the app's settings, then uninstall it.
