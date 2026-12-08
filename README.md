# Shin Megami Tensei NINE — English translation

An unofficial English patch for the Japanese original Xbox game. Release candidate 2 covers story and NPC dialogue, demon negotiations, items, menus and the hacking interface. Across both protagonist routes, **100% of the main-script entries that originally contained Japanese text are localized**. We welcome corrections before the final release.

> [!WARNING]
> **Desktop xemu compatibility:** A full playthrough is unverified. Players have reported graphics problems and a fusion loading hang on xemu 0.8.139, the latest release as of December 2, 2026. See the [emulation compatibility notes](EMULATION.md) for known issues, Android setup and how to report a problem.

<a id="play-rc1"></a>

## Play RC2

RC2 includes both earlier hotfixes. You can enter the full name **Azuma Kei**, read recent conversations under **NAVI → View log**, and play with more memory available after startup.

You’ll need a disc image made from your own copy of the Japanese game. Download `SMT-NINE-English-RC2.xdelta` from the release, check that your source image matches the listed SHA-256, and apply the patch to create a separate English image. The guide includes the commands and the checksum for the finished image. [RC2 release](https://github.com/randomprojectsfactory/shin-megami-tensei-nine-english/releases/tag/v1.0.0-rc.2) · [Patching instructions](PATCHING.md)

### Checksums

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| Japanese source XISO | 2,188,050,432 | `9f040606b4af02a9d8a32d3d0175da189f3556b0c2541d953a39c69bca8c2521` |
| RC2 patch | 9,217,403 | `4eca786539131f2633e9fe3c48ffc2c1971c92909b8f2c018d6d116ddb37e8b9` |
| English RC2 XISO | 2,204,762,112 | `656f7388482dfb2ea6875593893c11dda3f0b626b0d06b0aacf8d492a04b1cc1` |

[Downloadable checksums](SHA256SUMS.txt)

## Reading and playing

Most conversations now wait for you to press **A**. Longer NPC messages use extra pages so the letters stay readable. Demon negotiation answers still fit on a single selectable row, and timed choices keep their countdown. Some menu and map labels use shorter names. [Translation notes](TRANSLATION-NOTES.md)

The project has been playtested in HakuX on a Retroid Pocket Nova running Android and on a softmodded Japanese Xbox, including from a burned DVD. A faint border can appear at the edge of the picture on either setup. It’s also visible in the original Japanese game. [Testing and known limitations](TESTING.md)

## Screenshots

These scenes were captured in xemu at the original 640 × 480 resolution.

| Emi asks for an entry number | Baraki calls with directions to Shinjuku |
| --- | --- |
| ![Emi asking for an entry number in an English dialogue bubble](images/emi-opening-dialogue.png) | ![Baraki giving directions in an English terminal message](images/baraki-terminal-call.png) |

## Feedback

If a line sounds wrong or runs outside its box, please include the chapter, location, and the words you saw. A photo is especially helpful for a layout issue. Let us know whether you were playing on a console or an emulator. [Report an issue](https://github.com/randomprojectsfactory/shin-megami-tensei-nine-english/issues/new/choose)

## License

You may share the team’s original contributions for free with credit. Shared adaptations must use the same license and identify their changes. Commercial use is limited to the verified-rightsholder exception, and AI training requires separate written permission. [Project license](LICENSE.MD) · [Third-party notices](NOTICE.md) · [Credits](CREDITS.md)
