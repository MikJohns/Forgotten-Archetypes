# Forgotten Archetypes

A fan-made add-on for [Rogue Duelist Expanded](https://github.com/tKwNw/Rogue-Duelist-Expanded) by MikJohns. Three playable duelists, six themed packs and 77 existing cards across the pools.

[Download the mod ZIP](https://github.com/MikJohns/Forgotten-Archetypes/releases/download/v0.2.1/Forgotten-Archetypes.zip) · [Report a problem](https://github.com/MikJohns/Forgotten-Archetypes/issues)

## Duelists and pack covers

Select an image to see it at full size. Each row shows the new character portrait alongside their personal pack and support booster.

| Duelist portrait | Duelist pack | Support booster |
| :---: | :---: | :---: |
| [<img src="nix-portrait.png" width="235" alt="Nix Vale portrait">](nix-portrait.png)<br>**Nix Vale** | [<img src="nix-draft.png" width="235" alt="Alien pack featuring Alien Warrior">](nix-draft.png)<br>**Alien** | [<img src="nix-booster.png" width="235" alt="First Contact featuring Cosmic Fortress Gol'gar">](nix-booster.png)<br>**First Contact** |
| [<img src="kit-portrait.png" width="235" alt="Kit Relay portrait">](kit-portrait.png)<br>**Kit Relay** | [<img src="kit-draft.png" width="235" alt="Watt pack featuring Wattcobra">](kit-draft.png)<br>**Watt** | [<img src="kit-booster.png" width="235" alt="Live Wire featuring Wattchimera">](kit-booster.png)<br>**Live Wire** |
| [<img src="sol-portrait.png" width="235" alt="Sol Ash portrait">](sol-portrait.png)<br>**Sol Ash** | [<img src="sol-draft.png" width="235" alt="Hazy Flame pack featuring Hazy Flame Cerbereus">](sol-draft.png)<br>**Hazy Flame** | [<img src="sol-booster.png" width="235" alt="Cinder Crown featuring Hazy Flame Basiltrice">](sol-booster.png)<br>**Cinder Crown** |

## Installation

1. Use Rogue Duelist 0.2.74 and Expanded 4.0.0 with all five eras enabled. Back up your save between runs.
2. Download **Forgotten-Archetypes.zip** from Releases. Leave it zipped. The GitHub source archives are not game installers.
3. Open **Mods → Install a mod…**, select the ZIP, and review the code before trusting it. Enable Expanded first, then Forgotten Archetypes. Choose a separate save for testing.
4. Restart, choose **Start modded**, then search for the duelist by name in **New Run**.

## Choose your starter

| Duelist | Pack | First play to try |
| --- | --- | --- |
| Nix Vale | First Contact | Send a Level 4 Alien to the graveyard with “A” Cell Recombination Device. Summon Alien Ammonite to revive it and make Cosmic Fortress Gol'gar. |
| Kit Relay | Live Wire | Attack directly with Wattcobra to find a Watt. Pair a Level 4 Thunder with Wattfox for Wattchimera. Save Wattkeeper for recovery. |
| Sol Ash | Cinder Crown | Use Hazy Pillar to summon Peryton without a tribute. Keep another FIRE monster in hand to pay for Peryton, then use two Level 6 FIRE monsters for Basiltrice. |

Each duelist starts with four fixed cards and opens two personal packs and two support boosters. Fixed cards go into the starting collection and deck, not necessarily your opening hand.

## Cover art and compatibility

The ZIP includes original portrait wrappers. The small JavaScript module in code/main.js draws alternate covers from locally installed card art. It needs no external service and does not change duel rules or saves. It targets the 0.2.74 game loader. Later builds may show the portrait wrappers instead.

## Test scope

Version 0.2.1 replaces the three robot portraits with original human designs. The decks, packs and cover script are unchanged from v0.2.0, which was tested in solo drafts and opening turns for each duelist. Full campaigns, multiplayer, other mods and alternate era combinations remain untested. For feedback include your versions, duelist, challenge level and which cards appeared in the starting pool.
