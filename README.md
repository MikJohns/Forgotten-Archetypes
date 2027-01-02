# Forgotten Archetypes

A fan-made add-on for [Rogue Duelist Expanded](https://github.com/tKwNw/Rogue-Duelist-Expanded) by MikJohns. Five playable duelists and ten themed packs.

[Download the mod ZIP](https://github.com/MikJohns/Forgotten-Archetypes/releases/latest/download/Forgotten-Archetypes.zip) · [Report a problem](https://github.com/MikJohns/Forgotten-Archetypes/issues)

## Duelists and pack covers

Select an image to see it at full size. Each row shows the new character portrait alongside their personal pack and support booster.

| Duelist portrait | Duelist pack | Support booster |
| :---: | :---: | :---: |
| [<img src="nix.png" width="235" alt="Nix Vale portrait">](nix.png)<br>**Nix Vale** | [<img src="nix-draft.png" width="235" alt="Alien pack featuring Alien Warrior">](nix-draft.png)<br>**Alien** | [<img src="nix-booster.png" width="235" alt="First Contact featuring Cosmic Fortress Gol'gar">](nix-booster.png)<br>**First Contact** |
| [<img src="kit.png" width="235" alt="Kit Relay portrait">](kit.png)<br>**Kit Relay** | [<img src="kit-draft.png" width="235" alt="Watt pack featuring Wattcobra">](kit-draft.png)<br>**Watt** | [<img src="kit-booster.png" width="235" alt="Live Wire featuring Wattchimera">](kit-booster.png)<br>**Live Wire** |
| [<img src="sol.png" width="235" alt="Sol Ash portrait">](sol.png)<br>**Sol Ash** | [<img src="sol-draft.png" width="235" alt="Hazy Flame pack featuring Hazy Flame Cerbereus">](sol-draft.png)<br>**Hazy Flame** | [<img src="sol-booster.png" width="235" alt="Cinder Crown featuring Hazy Flame Basiltrice">](sol-booster.png)<br>**Cinder Crown** |
| [<img src="elias.png" width="235" alt="Elias Rook">](elias.png)<br>**Elias Rook** | [<img src="elias-draft.png" width="235" alt="Last Responder">](elias-draft.png)<br>**Last Responder** | [<img src="elias-booster.png" width="235" alt="City of the Damned">](elias-booster.png)<br>**City of the Damned** |
| [<img src="mina.png" width="235" alt="Mina Bell">](mina.png)<br>**Mina Bell** | [<img src="mina-draft.png" width="235" alt="Trick or Treat">](mina-draft.png)<br>**Trick or Treat** | [<img src="mina-booster.png" width="235" alt="Midnight Matinee">](mina-booster.png)<br>**Midnight Matinee** |

## Installation

1. Use Rogue Duelist 0.2.75 and Expanded 4.0.0 with all five eras enabled. Back up your save between runs.
2. Download **Forgotten-Archetypes.zip** from Releases. Leave it zipped. The GitHub source archives are not game installers.
3. Open **Mods → Install a mod…**, select the ZIP, and review the code before trusting it. Enable Expanded first, then Forgotten Archetypes. Choose a separate save for testing.
4. Restart, choose **Start modded**, then search for the duelist by name in **New Run**.

### Missing individual card pictures?

Forgotten Archetypes uses the card pictures installed by Rogue Duelist and Expanded. Version 0.3.3 also retries broken custom deck editor thumbnails using installed artwork.

1. Check that Expanded 4.0.0 is enabled first with all five eras. Under Expanded's device settings, try Compact artwork, restart and choose **Start modded**.
2. If pictures are still blank, open Expanded's **Installation information** and use **Repair installation** or **Retry**. Offline users may need the matching complete All-in-One-Offline ZIP. Keep the artwork cache until you have a way to restore the files.
3. If the same cards still fail, [report the card names](https://github.com/MikJohns/Forgotten-Archetypes/issues) with a screenshot, game and mod versions, device, artwork quality and where the picture went missing.

## Choose your starter

| Duelist | Pack | First play to try |
| --- | --- | --- |
| Nix Vale | First Contact | Send a Level 4 Alien to the graveyard with “A” Cell Recombination Device. Summon Alien Ammonite to revive it and make Cosmic Fortress Gol'gar. |
| Kit Relay | Live Wire | Attack directly with Wattcobra to find a Watt. Pair a Level 4 Thunder with Wattfox for Wattchimera. Save Wattkeeper for recovery. |
| Sol Ash | Cinder Crown | Use Hazy Pillar to summon Peryton without a tribute. Keep another FIRE monster in hand to pay for Peryton, then use two Level 6 FIRE monsters for Basiltrice. |
| Elias Rook | Last Responder | Ritual Summon Slayer using Revenants from the field to banish a Special Summoned monster. |
| Mina Bell | Trick or Treat | Set Jiangshi, then flip it to search. Pair two Level 3 monsters for Alucard to destroy a Set card. |

Each duelist starts with four fixed cards and opens two personal packs and two support boosters. Fixed cards go into the starting collection and deck, not necessarily your opening hand.

## Cover art and compatibility

The ZIP includes original portrait wrappers. The small JavaScript module in code/main.js draws alternate covers from locally installed card art. It needs no external service and does not change duel rules or saves. All ten illustrated covers were verified on Windows with Rogue Duelist 0.2.75 and Compact artwork. Linux and mobile remain unverified.

## The Midnight Shift • v0.3.1

Five duelists, ten packs. Download **Forgotten-Archetypes.zip** from Releases and install it through Mods with Expanded 4.0.0 and all five eras enabled. Replace any earlier test copy and restart. The cover script requires trust.

### New since v0.2.1

* **Elias Rook • Vendread** starts with Zombie Crystal, Revendread Slayer, Revendread Origin, Vendread Revenants and Vendread Houndhorde. **Last Responder** supplies Ritual materials. Use Revenants or Houndhorde from the field to give Slayer a banish effect. **City of the Damned** helps you find another Ritual and rebuild from the graveyard.
* **Mina Bell • Ghostrick** brings Dark Orb, Jiangshi, Mummy, Mansion and Alucard. **Trick or Treat** pairs face-down tricks with Level 3 monsters for Alucard. **Midnight Matinee** adds defensive cards and more Xyz options, including Angel of Mischief.
* Two new portraits, four clock-themed pack wrappers and four more covers drawn from installed card art. The gallery now shows all five duelists in game.

### Changes from the v0.3.0 test build

* Both Vendread packs replace Vendread Revolution with Pre-Preparation of Rites for easier access to Origin and Slayer.
* Rebuilt Trick or Treat after the game rejected 500 consecutive draft attempts. Eleven Level 3 support monsters help meet the nine-monster requirement. Jiangshi, Lantern, Mary and Scare round out the commons. Mummy, Alucard, Mansion, Jackfrost, Angel of Mischief and Stein are rare.
* Midnight Matinee swaps Parade for Quaking Mirror Force, Renovation for Ghoul and Break for Swords of Revealing Light. Mary moves to common and Specter to rare.
* Nix, Kit and Sol retain their v0.2.1 portraits and card pools. No changes to duel rules or saves.

Tested solo drafts and early interactions on Rogue Duelist 0.2.74. Full campaigns, multiplayer and alternate era combinations remain untested. Please report the duelist, challenge level and starting pool with any issues.


## Chapter posters

### Aliens, Watts & Hazy Flames

![Nix, Kit and Sol](Aliens-Watts-Hazy-Flames.png)

| Nix Vale | Kit Relay | Sol Ash |
| --- | --- | --- |
| [![Nix-First-Contact](Nix-First-Contact.png)](Nix-First-Contact.png) | [![Kit-Live-Wire](Kit-Live-Wire.png)](Kit-Live-Wire.png) | [![Sol-Cinder-Crown](Sol-Cinder-Crown.png)](Sol-Cinder-Crown.png) |

### The Midnight Shift

![Elias and Mina](The-Midnight-Shift.png)

| Elias Rook | Mina Bell |
| --- | --- |
| [![Elias-Last-Responder](Elias-Last-Responder.png)](Elias-Last-Responder.png) | [![Mina-Midnight-Matinee](Mina-Midnight-Matinee.png)](Mina-Midnight-Matinee.png) |

