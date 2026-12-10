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

<details>
<summary><strong>Where to get the original game files</strong></summary>

The launcher does not include or distribute the original Pet Racer game files. You will need to obtain and install the game separately.

For reference, I personally downloaded the English version and Russian versions from [My Abandonware](https://www.myabandonware.com/game/pet-racer-dxr#downloads) while testing the launcher. It worked with the versions I tested. This is an independent third-party website; the link is provided as a personal recommendation, not as an advertisement or official partnership. I cannot guarantee the safety, integrity or continued availability of files hosted there. Download and use them at your own discretion.

If you use a disc image, you may need a disc-image mounting utility such as DAEMON Tools or Alcohol 120%.

</details>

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

The rights to these works belong to the authors of the original projects. Component and license information is collected in [Third-party notices](assets/THIRD_PARTY_NOTICES.md).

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

---

<details>
<summary><strong>Security, components and build information</strong></summary>

### Build

The launcher was developed with assistance from ChatGPT and built using **Microsoft Visual Studio 2022**, **C#**, **WPF** and **.NET 8**.

It is published as a self-contained application that includes the .NET 8 runtime and required framework components. This accounts for the relatively large launcher executable. The installer was created with **Inno Setup**.

### Third-party components

The Community Fix files were downloaded from their original public repositories and included without modification:

- [Ultimate ASI Loader v10.0.5](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases/tag/v10.0.5) by ThirteenAG (winmm.dll)
- [Pet Racer Widescreen & FOV Fix v1.3](https://github.com/alphayellow1/AlphaYellowWidescreenFixes/releases/tag/petracer) by AlphaYellow (PetRacerWidescreenFix.asi and .ini)

The component sources, file list and license information are documented in [THIRD_PARTY_NOTICES.md](assets/THIRD_PARTY_NOTICES.md).

### Security checks

The launcher executable, installer, bundled Community Fix files and supporting scripts were reviewed with the assistance of ChatGPT. The review included file properties, hashes, executable structures, component origins and script contents.

The launcher and installer were also checked separately with VirusTotal. Each report showed **1 detection out of 67 engines**, with the same generic VBA32 detection. The other 66 engines reported no detection.

- [Launcher - VirusTotal](https://www.virustotal.com/gui/file/34aa0d407ab6f1f23f1ebee406baad3369d0939519722bd0cbf9dbd21ef1a02a/detection)
- [Installer - VirusTotal](https://www.virustotal.com/gui/file/062cf42dae7e26f2049b537e2e8871e98d7a4a518938ea2c47329686e22f768/detection)

VBA32 uses the generic label BScope.Trojan.Win32.Generic. This is an antivirus detection name, not a confirmed identification of a specific Trojan. No other engine reported a detection in these scans.

The launcher and installer are not digitally signed. As this is a free community project, I have chosen not to purchase a commercial code-signing certificate.

These checks are not a professional security audit or a guarantee that the software is completely free of vulnerabilities.

This is my first GitHub project and my first experience creating and maintaining a repository. I have tried to make it accurate, transparent and safe, but there may still be mistakes or inaccuracies. If you have suggestions, questions or spot something that should be corrected, feel free to join the Discussions or open an Issue.
</details>

---

<div align="center">

For everyone who still remembers Pet Racer.

</div>
