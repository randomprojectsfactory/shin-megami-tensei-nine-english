# RC2 testing

## What the coverage percentage counts

The 86 main-script files in RC1 contain 394,232 entries whose Japanese source includes kana or kanji. Of these, **394,232** are localized, giving **100%**. Both protagonist routes are included, so a line stored for both routes counts twice. Menus stored in the executable, the separate hacking text pack, and lettering embedded in artwork fall outside this calculation. Gameplay testing is reported separately below.

## RC2 checks

Applying the standalone RC2 patch to the supported Japanese XISO reproduced the intended English image byte for byte. On an original Xbox, the tester confirmed the five-letter surname in play, the restored conversation log and its lower scroll boundary, the chapter-end Load label, and the expanding yellow choice box.

## Gameplay testing

During development, the English patch was playtested on Android through HakuX on a Retroid Pocket Nova and on a Japanese original Xbox. The original Xbox testing included a softmodded setup and a burned DVD. These play sessions span several development revisions. Individual story branches, battles and hardware configurations can still reveal issues.

## Final dialogue checks

Both protagonist routes were checked against the game data. For district NPCs and Navi, the development checks covered 76,481 dialogue calls. The game's own text routines were exercised offline on 12,278 distinct encoded bubble templates. The checks compared every glyph and measured each line at the game's normal font size, including the height of continuation pages.

- A word no longer splits at a hyphen across an A-button press in the checked NPC and Navi dialogue. The 25 single-word final pages include laughter, a drawn-out punchline, an “Interested?” prompt, and two developer-menu flags.
- The display checks also covered 319 phone dialogue rows, 169 alternate caption rows, 116 location titles, and 442 hacking portrait pages.
- The field-menu tests found 34 entries that still narrow in a developer flag menu.

The original game's screen-edge border is visible in emulation and on original hardware. A photo of the full screen helps distinguish that border from text that crosses a dialogue box.

## Reporting feedback

Please [open an issue](https://github.com/randomprojectsfactory/shin-megami-tensei-nine-english/issues/new/choose) with the chapter, speaker or menu, platform, patch version, and a few words from the line. For emulator-specific rendering issues, include the emulator version and internal resolution. Mark story spoilers so players can avoid them.
