# Emulation compatibility

We tested the English patch on an original Japanese Xbox and on Android with a Retroid Pocket Nova. Emulator results vary with the device, emulator version and graphics driver. The version numbers below identify specific tests and reports.

## Native Windows alternative to xemu

If you’re running into issues with xemu on Windows, we recommend trying [SMT NINE Recomp](https://github.com/gymzatan/smt-nine-recomp) by gymzatan. It runs the game natively on 64-bit Windows 10 and 11 and supports the RC3 patch used for v1.0.0 [starting with v0.2.0](https://github.com/gymzatan/smt-nine-recomp/issues/6#issuecomment-7790641528).

You’ll need your own Japanese game disc image. You can add English during the [first build](https://github.com/gymzatan/smt-nine-recomp#first-installation) or open **Config → Import / update language…** in an existing local build. Choose **English**, select the RC3 patch and matching Japanese XISO, then save and restart. You can also import a verified RC3 ISO.

For problems specific to the Windows port, see the [Recomp issue tracker](https://github.com/gymzatan/smt-nine-recomp/issues).

## Xbox 360 and XeFu

Xbox 360 backward compatibility is unsupported. On our test console, the Japanese game passed New Game, but the English release froze at the title menu. Experimental builds also failed before the first conversation. We haven’t confirmed the cause. [Compatibility report](https://github.com/randomprojectsfactory/shin-megami-tensei-nine-english/issues/7)

## xemu and other desktop emulators

We can’t guarantee a full playthrough on desktop emulators. On xemu, players may encounter slowdowns, looping video, broken animations, audio problems and loading hangs. Players have reported a hang during demon fusion on **0.8.139**, and a freeze at the first save terminal on **0.8.136**. The save reporter successfully saved at the same terminal in the Japanese game, and the first-save fix from RC2 carries forward into RC3. Please include your patch version when reporting a recurrence. [Desktop release](https://github.com/xemu-project/xemu/releases/tag/v0.8.139) · [Fusion report](https://github.com/randomprojectsfactory/shin-megami-tensei-nine-english/issues/2) · [Save report](https://github.com/randomprojectsfactory/shin-megami-tensei-nine-english/issues/1)

On Steam Deck, a player using xemu 0.8.136 saw garbled portraits and location labels after the first Legion battle in both RC3 and the original Japanese game. [Steam Deck report](https://github.com/randomprojectsfactory/shin-megami-tensei-nine-english/issues/8)

xemu lists NINE as **Playable**. The report behind that rating covers the first chapter on Windows with xemu 0.8.75. It also records menu and title-screen artifacts when upscaling. If those appear, try native resolution (1×). [xemu compatibility report](https://xemu.app/titles/41540002/)

## HakuX on Android

These instructions cover HakuX 1.3.0. Add the patched XISO to your game library. Older setup guides may describe the previous emulator core. HakuX 1.0 introduced a new Xbox kernel implementation and Vulkan renderer. In 1.3, the separate **Dashboard** button accepts a user-supplied Xbox dashboard 5960 ZIP for dashboard and Xbox Live setup. Launch NINE from its game entry. [Official releases](https://github.com/rfandango/hakuX/releases/latest) · [Core change](https://github.com/rfandango/hakuX/releases) · [Dashboard setup](https://github.com/rfandango/hakuX/releases/tag/v1.3.0)

- **Qualcomm Adreno.** Our best results so far have been on the Snapdragon-based Retroid Pocket Nova using StevenMXZ’s **Turnip v27.0.0-R3** (release tag **v40**). In **Settings → GPU driver**, select the installed package or the system driver. Use a build that supports your GPU. [Tested Turnip release](https://github.com/StevenMXZ/Adreno-Tools-Drivers/releases/tag/v40)
- **PowerVR, Samsung Xclipse and Arm Mali/Immortalis.** Start with the system driver. HakuX describes support for these GPU families as experimental. If you try a different driver, check that its publisher explicitly supports your GPU and HakuX version. Turnip is for Adreno. Do not use on Mali. [HakuX GPU and driver support](https://github.com/rfandango/hakuX/releases)

## Reporting a problem

Try the same action in the unpatched Japanese game with the same device, emulator version, driver and settings. Tell us where it happened, what you did, and what happened next in each version. If you could only test the English patch, say so. On Android, include the device model and the name and version shown under **Settings → GPU driver**. [Report a patch issue](https://github.com/randomprojectsfactory/shin-megami-tensei-nine-english/issues)

If both versions fail in the same way under emulation, we can’t currently offer a fix through the translation patch. Please report the comparison to the emulator maintainers. If changing the graphics driver changes the outcome, include both driver versions.
