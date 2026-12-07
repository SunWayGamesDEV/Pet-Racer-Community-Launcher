<div align="center">

![Pet Racer Community Launcher](assets/PetRacer_GitHub_Banner_EN_1280x400.png)

# Pet Racer Community Launcher

**A small community project for a classic racing game from 2001.**

[English](README.md) · [Русский](README_RU.md)

</div>

---

As a kid, I really enjoyed playing Pet Racer. Many years later, I wanted to return to the game and make it a little easier to run on modern versions of Windows.

That is how this small Community Launcher came to be. The idea is simple: make it easier to configure the game, install useful community fixes and launch it, so players can get back to racing instead of digging through files and settings.

## Download

**[CLauncher installer](https://github.com/SunWayGamesDEV/Pet-Racer-Community-Launcher/releases)**

## What the launcher can do

- Widescreen display support, including 16:9 and 2K (2560×1440). Full-screen 2K operation has been tested.
- Apply compatibility fixes for modern versions of Windows.
- Manage game profiles and launch options.
- Install and configure Community Fix components.

The available features depend on the game version. Details will be provided in the description of the corresponding release.

## Screenshots

![Pet Racer Community Launcher - English](assets/01_Launcher_English.png)

![Display settings](assets/03_Settings_Display.png)

<details>
<summary><strong>More screenshots</strong></summary>

![Automation settings](assets/04_Settings_Automation.png)

### Gameplay

The game can run in both the classic 4:3 format and widescreen 16:9. Full-screen operation at 2560×1440 (2K) has also been tested.

![Pet Racer - 4:3 format](assets/05_Gameplay_4x3.png)

![Pet Racer - 16:9 format](assets/06_Gameplay_16x9.png)

</details>

## Community Fix

This project uses Community Fix components to support widescreen resolutions. Many thanks to their authors:

- [Pet Racer Widescreen & FOV Fix by AlphaYellow](https://github.com/alphayellow1/AlphaYellowWidescreenFixes)
- [Ultimate ASI Loader by ThirteenAG](https://github.com/ThirteenAG/Ultimate-ASI-Loader)

The rights to these works belong to the authors of the original projects. Component and license information is collected in [Third-party notices](docs/THIRD_PARTY_NOTICES.md).

## Important

- This is an unofficial community project and is not affiliated with Techland.
- Pet Racer remains the property of its respective rights holders.
- This repository contains only the launcher, its releases and project information. Original game files are not distributed here.
- Please read the release notes before installing an update.

<details>
<summary><strong>A little project history</strong></summary>

The launcher originally started as a small PowerShell fix that made it easier to run the game on modern operating systems and added 16:9 support.

Later, I decided to turn it into a more complete application: I created a graphical interface, added profile management features (in the Russian version) and extra compatibility options. The launcher was eventually ported to C# to make further development and maintenance easier.

I also adapted the launcher for different versions of the game, because some versions have a built-in profile creation menu while others have an incomplete one.

The main goal has remained the same: preserve the familiar gameplay while removing unnecessary complications from running an older game on modern systems.

</details>

<details>
<summary><strong>Technical information and acknowledgements</strong></summary>

Pet Racer is a 32-bit Windows game. Some compatibility components are also designed for 32-bit systems and are distributed under the terms of their original projects.

The authors of third-party components and links to their licenses are listed in [THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md).

</details>

---

<div align="center">

For everyone who still remembers Pet Racer.

</div>
