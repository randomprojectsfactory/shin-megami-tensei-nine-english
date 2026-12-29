# Shin Megami Tensei NINE — English translation

An unofficial English patch for the Japanese original Xbox game. Version 1.0.0 covers story and NPC dialogue, demon negotiations, items, menus and the hacking interface. Across both protagonist routes, **100% of the main-script entries that originally contained Japanese text are localized**.

**Already playing RC3?** You have the final build. There’s no need to patch again or start a new save.

> [!TIP]
> **Playing on Windows?** We recommend trying gymzatan’s [SMT NINE Recomp](https://github.com/gymzatan/smt-nine-recomp) as a native alternative to xemu. It supports our English RC3 patch from v0.2.0 onward. [How to set up English](EMULATION.md#native-windows-alternative-to-xemu)

<!-- -->

> [!WARNING]
> **Desktop xemu compatibility:** A full playthrough is unverified. Players have reported graphics problems and a fusion loading hang on xemu 0.8.139. Xbox 360 playback through XeFu is currently unsupported. See the [emulation compatibility notes](EMULATION.md) for known issues, Android setup and how to report a problem.

<a id="play-rc1"></a>
<a id="play-rc2"></a>

<a id="play-rc3"></a>

## Play in English

All five ending movies include English captions. [Changelog](CHANGELOG.md)

You’ll need a disc image made from your own copy of the Japanese game. Download `SMT-NINE-English-RC3.xdelta` from the release, check that your source image matches the listed SHA-256, and apply the patch to create a separate English image. The guide includes the commands and the checksum for the finished image. [Download the patch](https://github.com/randomprojectsfactory/shin-megami-tensei-nine-english/releases/latest) · [Patching instructions](PATCHING.md)

### Checksums

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| Japanese source XISO | 2,188,050,432 | `9f040606b4af02a9d8a32d3d0175da189f3556b0c2541d953a39c69bca8c2521` |
| RC3 patch | 27,039,138 | `61729d907700fbd5d2ee048c3bbc8b6d09daed1fda2c526e92b5c31719b4be7d` |
| English RC3 XISO | 2,204,762,112 | `f30c8dc6eefcf7811afb4a30c792737bb77b2de5418c68419b2eea1e43ec1961` |

[Downloadable checksums](SHA256SUMS.txt)

## Reading and playing

Most conversations now wait for you to press **A**. Longer NPC messages use extra pages so the letters stay readable. Demon negotiation answers still fit on a single selectable row, and timed choices keep their countdown. Some menu and map labels use shorter names. [Translation notes](TRANSLATION-NOTES.md)

The project has been playtested in HakuX on a Retroid Pocket Nova running Android and on a softmodded Japanese Xbox, including from a burned DVD. A faint border can appear at the edge of the picture on either setup. It’s also visible in the original Japanese game. [Testing and known limitations](TESTING.md)

**Manual battle commands.** If the game freezes after you confirm an attack, try selecting the move normally without pressing Right on the D-pad to recall a command. Auto also worked in our tests. [What we observed](TESTING.md#manual-battle-commands)

## Screenshots

These scenes were captured in xemu at the original 640 × 480 resolution.

| Emi asks for an entry number | Baraki calls with directions to Shinjuku |
| --- | --- |
| ![Emi asking for an entry number in an English dialogue bubble](images/emi-opening-dialogue.png) | ![Baraki giving directions in an English terminal message](images/baraki-terminal-call.png) |

## Feedback

If a line sounds wrong or runs outside its box, please include the chapter, location, and the words you saw. A photo is especially helpful for a layout issue. Let us know whether you were playing on a console or an emulator. [Report an issue](https://github.com/randomprojectsfactory/shin-megami-tensei-nine-english/issues/new/choose)

## License

You may share the team’s original contributions for free with credit. Shared adaptations must use the same license and identify their changes. Commercial use is limited to the verified-rightsholder exception, and AI training requires separate written permission. [Project license](LICENSE.MD) · [Third-party notices](NOTICE.md) · [Credits](CREDITS.md)
