# Testing and known limitations

## What the coverage percentage counts

The 86 main-script files in RC1 contain 394,232 entries whose Japanese source includes kana or kanji. Of these, **394,232** are localized, giving **100%**. Both protagonist routes are included, so a line stored for both routes counts twice. Menus stored in the executable, the separate hacking text pack, and lettering embedded in artwork fall outside this calculation. Gameplay testing is reported separately below.

## Release checks

Version 1.0.0 uses the unchanged RC3 patch.

Applying the public-format xdelta to the supported Japanese XISO reproduced the intended RC3 disc byte for byte. All 3,515 files matched the release inventory, including all 71 files changed since RC2.

On an original Xbox, we checked both battle overlays, found **Metal Ring** in the Demon World tavern weapon shop, and completed the city terminal round trip as **Azuma Kei**. After the home dialogue, Dive returned control in Idea Space. A save made to a spare slot loaded after a cold boot.

Offline, we checked all 207 distinct roster names at the battle overlays’ original 18-pixel size. Both the demon Status panel and the Healing Shop have room for the full names. Some compact lists still use narrower lettering where the level or HP value occupies the next column.

All five captioned endings decoded at the original dimensions and timing, and the audio matched the source. A CRT playback check of the final captions is still pending. The executable preloads the same 13.91 MiB as RC2.

Two earlier emulator reports were closed without confirmation on the affected setups. Please report any recurrence with your emulator and patch versions. [Shinjuku fusion](https://github.com/randomprojectsfactory/shin-megami-tensei-nine-english/issues/2) · [Kichijoji Mall](https://github.com/randomprojectsfactory/shin-megami-tensei-nine-english/issues/4)

## Manual battle commands

On an original Xbox running the game from the hard drive, we saw repeated freezes in Chapter 3 after using Right on the D-pad in Manual mode and confirming an attack. The Rakshasa fight also froze with the Japanese game. We finished the fight using Auto and ordinary manual attacks without the shortcut.

If you encounter this, select the move directly or leave the party on Auto. We haven’t confirmed the cause or how widely it applies.

## Earlier RC2 checks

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
