# Shinseiki Odysselya I & II — English Fan Translations

English fan translations of **Shinseiki Odysselya** and **Shinseiki Odysselya II**,
two Super Famicom RPGs from VIC TOKAI. Patches for both games share this
repository’s [Releases page](https://github.com/mlastes1987/odysselya-eng/releases).

## The story

A mysterious traveler awakens in an unfamiliar world with no memory of her past. Her search for answers becomes a journey across ages, where ancient civilizations, strange creatures, and the legends of the gods are closer than they seem.

## Project status

*Updated December 5, 2026.*

- **Shinseiki Odysselya — English v0.91** fixes garbled window borders after
  saving to the third slot and polishes 19 dialogue entries. The title screen
  reads **eng v0.91**. The patch includes English for all 5,301 extracted
  dialogue entries, translated menus, and the Assist menu. The v0.91 package
  includes the English walkthrough through the ending and an English-labeled
  550 BC world map. Later chapters still need broader playtesting, and some
  title, chapter, and credits graphics remain in Japanese.
- **Shinseiki Odysselya II** is in development. The **December 4 playtest**
  includes English for all **6,758 text entries in the current script
  index**. Recent updates improve name spacing in battle, the party panel,
  Status, and the save and load screens. Chest messages show item names with
  punctuation, and magic victories show English captions when a school is
  learned or levels up. The opening has been tested through the exit from
  Sparta. Later scenes and remaining menu, battle, and graphics text still
  need in-game testing.

The project-specific development tools are private.

### Assist menu in the first game

Press **Select+B** during free movement to open **Assist**. You can turn
random encounters on or off and set battle EXP and G to **1×**, **2×**, or
**3×**. Story battles still occur. Choose **Exit** or press **B** to return to
the game. Settings last for the current play session.

## Community

Follow development and ask about playtesting on Discord. If you spot
untranslated, clipped, or overlapping text, include the build version,
location or menu, and a screenshot if you have one. [Join our Discord](https://discord.gg/DwR2jxj5b)

## Public tools & acknowledgments

This project uses [translate-retro-game](https://github.com/minhnhattonthat/translate-retro-game) by [minhnhattonthat](https://github.com/minhnhattonthat), a public toolkit and workflow for retro-game translation.

It includes ROM and text utilities, emulator-based testing, screenshot tools, and patch creation. Visit the repository to get the tools and read the setup instructions and license.

## Applying a patch

Download and extract the ZIP for your game. Use a BPS-compatible patcher
to apply the **.bps** file to the matching **unmodified, unheadered Japanese
ROM**. Start the resulting ROM from a cold boot.
[GitHub Releases](https://github.com/mlastes1987/odysselya-eng/releases)

| Super Famicom game | ROM size in bytes | SHA-1 |
| --- | ---: | --- |
| Shinseiki Odysselya (Japan) | 1,572,864 | `581de180568d85e4fd6f06c800caeff0e74d43fe` |
| Shinseiki Odysselya II (Japan) | 3,145,728 | `dcbc42a7385d25a1b35791d2a1088a8d46f873bb` |

The releases contain patches and documentation. The project uses AI
assistance for translation and development. The original games are
copyright VIC TOKAI. This is an unofficial fan project.
