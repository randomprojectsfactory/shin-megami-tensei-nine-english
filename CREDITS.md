# Credits

Thanks to the original *Shin Megami Tensei NINE* development team at Atlus, Nextech and their partner studios. The game’s staff roll credits the people who made it.

**Random Projects Factory** coordinated this English release, tested it on an original Japanese Xbox and a Retroid Pocket Nova, and documented issues encountered in play. Two native English-speaking copywriters reviewed the English draft. Thank you to both reviewers for their time and care.

## Earlier NINE work

- **RayCharlizard’s smt-nine-tools project** documented NINE’s scripts, executable strings and halfwidth text rendering. Its extraction and reinsertion tools were a starting point for this patch. The upstream documentation also credits Mikan22, tge-was-taken and aqiu384 for earlier NINE research, tools and data. [Project and full credits](https://github.com/RayCharlizard/smt-nine-tools)
- **MrRichard999** made an early English proof of concept for NINE. It provided a useful comparison when investigating the original executable and script formats. [Proof-of-concept listing](https://www.zophar.net/translations/XBox/english/shin-megami-tensei-nine.html)
- **Alexander Hollins (ggnosis)** wrote an independent English script used as a reference when checking the Japanese. Readers can find that work under the author’s own byline. [GameFAQs guide](https://gamefaqs.gamespot.com/xbox/562730-shin-megami-tensei-nine/faqs/76606/n-n-route-chapter-1)

## Tools and technical references

- **in**, the original author of `extract-xiso`, and the **XboxDev** maintainers made the tool used to inspect and prepare Xbox disc images. [extract-xiso](https://github.com/XboxDev/extract-xiso)
- **Joshua MacDonald and the xdelta contributors** made `xdelta3`, which creates and applies the downloadable patch. [xdelta](https://github.com/jmacd/xdelta)
- The **LLVM**, **Capstone** and **Unicorn** projects provided tools for compiling, inspecting and checking changes to the game’s text routines. [LLVM](https://llvm.org/) · [Capstone](https://www.capstone-engine.org/) · [Unicorn](https://www.unicorn-engine.org/)
- The **Cxbx-Reloaded** project’s Xbox texture-format definitions helped identify interface artwork. **Pillow** and **NumPy** were used to examine the textures. [Cxbx-Reloaded](https://github.com/Cxbx-Reloaded/Cxbx-Reloaded) · [Pillow](https://python-pillow.org/) · [NumPy](https://numpy.org/)

Thanks also to the **xemu** and **HakuX** developers for the emulators used during testing. [xemu](https://xemu.app/) · [HakuX by rfandango](https://github.com/rfandango/hakuX)

## PC recompilation

Many thanks to [gymzatan](https://github.com/gymzatan) and the [SMT NINE Recomp](https://github.com/gymzatan/smt-nine-recomp) contributors for bringing our English translation to Windows. [English patch support](https://github.com/gymzatan/smt-nine-recomp/issues/6#issuecomment-7790641528) began with v0.2.0.
