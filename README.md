# Moga Viral Game

A survivors-style action game for 1 to 4 players, online or on one screen. Your hero attacks automatically: you move, dodge, pick upgrades and slow down time while hundreds of monsters close in. Beat the boss of each map and travel on to the next one with everything you have collected.

Made with Godot 4.5. This page is for downloading the game; the source code is not public.

![The Frost Wyrm boss on the frozen map](screenshots/7_boss_frozen.png)

## Features

- **5 heroes** with their own starting attack, strengths and weaknesses
- **11 abilities** to combine, with fire, water and lightning that are strong or weak depending on the map
- **Upgrades in 4 rarities**, from Common to Legendary, with exact numbers so you can compare them
- **Slow motion** that makes monsters crawl while you keep moving
- **3 maps**, each with its own boss, monsters and dangers
- **3 modes**: Survival, Circle and Darkness
- **Chests** with a spinning item reveal, golden monsters, magnets and nukes
- **Co-op for up to 4 players**, online or on one screen, with revives
- **A cosmetics shop** where the gold from your runs buys cloaks, hats and trails

## Screenshots

| Choose your hero | Pick an upgrade |
| --- | --- |
| ![Five heroes to choose from](screenshots/2_heroes.png) | ![Upgrade cards with rarities](screenshots/4_level_up_2.png) |
| **Slow motion** | **Opening a chest** |
| ![The hero leaves blue shadows while time is slow](screenshots/9_slow_motion.png) | ![A legendary item from a chest](screenshots/9_chest_3.png) |
| **Lava map: cool down in the water** | **Frozen map: warm up by a campfire** |
| ![The lava map](screenshots/3_lava.png) | ![Golden monsters around a campfire](screenshots/9_cold.png) |
| **Darkness mode** | **Four players, reviving a friend** |
| ![Only a small circle around the hero is lit](screenshots/9_dark.png) | ![Four-player co-op](screenshots/6_coop_revive.png) |

## Download and play

**[Download MogaViralGame.exe](https://github.com/hamhoum10/moga-viral-game-download/releases/latest/download/MogaViralGame.exe)** (Windows, about 94 MB), then double-click it. There is nothing to install.

Windows may say "Windows protected your PC", because the game isn't signed. Click **More info**, then **Run anyway**.

Sending it to friends? The [zip](https://github.com/hamhoum10/moga-viral-game-download/releases/latest/download/MogaViralGame-Windows.zip) is smaller (about 34 MB) and includes a short guide. All versions are on the [releases page](https://github.com/hamhoum10/moga-viral-game-download/releases/latest).

## Controls

| Player | Move | Slow motion |
| --- | --- | --- |
| 1 | WASD (arrow keys too when alone) | Space |
| 2 | Arrow keys | Enter |
| 3 | I J K L | O |
| 4 | Numpad 8 4 5 6 | Numpad 0 |

Gamepads work: pad 1 moves player 1, and so on, and A starts slow motion. It slows monsters and their shots to a crawl while heroes move as usual, then recharges for 10 seconds. Pick upgrades with the mouse or 1, 2, 3. Esc pauses.

## How a run goes

1. **Survive and grow.** Monsters drop fruit (XP) and gold. Each level lets you choose one of three cards, and gold opens chests.
2. **Handle the events.** Every 2 minutes something happens: a big monster, a swarm, a raid, a closing circle, a gold rush or sudden darkness.
3. **Beat the boss.** The map's last boss arrives at 10:00. Beating it opens a portal.
4. **Travel on.** On the next map the clock restarts, and you keep your level, abilities, items and gold.

From the second map on, the first 3 minutes are easy. At 3:00, 5:00 and every minute after, monsters are matched to your team's upgrades.

**Good to know**

- Every boss drops a free chest. Golden monsters drop a pile of gold.
- A magnet pulls in all gold and XP on the map. The rarer nuke blows up every monster, and bosses lose a quarter of their health.
- Epic upgrades raise two stats, and Legendary ones three.
- Lava heats you up until you stand in water, and the frozen map chills you until you stand by a campfire. A full bar hurts.
- Stand on a fallen friend for 10 seconds to revive them.

## Heroes and monsters

All five heroes are free.

| Hero | Role | Starts with | Strengths |
| --- | --- | --- | --- |
| Knight | Melee | Sword Slash | More health and armor |
| Ranger | Long range | Longbow | Moves faster, shoots further |
| Wizard | Spells | Fireball (Lightning on lava) | Stronger, bigger spells |
| Berserker | Rage | Boomerang Axe | More damage, attacks faster when hurt |
| Shadow | Speed and luck | Orbiting Blades | Critical hits, slow motion recharges faster |

Orcs (forest) swing axes, Demons (lava) wind up and lunge, and Blood Monsters (frozen) heal themselves when they bite. Get out of the way when they wind up. Later in a run they visit the other maps too, and a raid can bring a giant champion.

## Playing online

Everyone needs the same version of the game. One player picks **Play online with friends**, then **Host a game**, and shares a code. The others type it in and press Join.

- **Same network code:** for friends on the same Wi-Fi. A shared VPN such as Tailscale gets its own code too, and works from anywhere.
- **Internet code:** asks the router to open UDP port 24565 while you host. Not every router or provider allows it.

The host's computer runs the game, so the run ends if the host leaves. Windows may ask to allow the game through the firewall the first time you host.

## Credits

Art, sounds, music and fonts are from the Brackeys platformer pack (CC0): sprites by analogStudios_ and RottingPixels, sounds by Asbjørn Thirslund, music by Sofia Thirslund, fonts by Jayvee Enaguas. Details are in the text file inside the zip.

Soldier, Orc, Demon and Blood Monster are from the Tiny RPG Character Asset Packs 01 and 02 by Zerie (https://zerie.itch.io). Menu frames, bars and buttons are from Pixel UI pack 3 by BDragon1727 (https://bdragon1727.itch.io). Both may be used in games, but the art files may not be resold or shared on their own. BDragon1727 asks for a contribution of any amount if the game is commercial.
