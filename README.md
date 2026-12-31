# Moga Viral Game

A survivors-style action game for 1 to 4 players, online or on one screen. Your hero attacks automatically: you move, dodge, pick upgrades and slow down time while hundreds of monsters close in. Beat the boss of each map and travel on to the next one with everything you have collected.

Made with Godot 4.5. This page is for downloading the game; the source code is not public.

![The devil sets the floor on fire around the healing circle](screenshots/20_devil_fight.png)

## Features

- **7 heroes** with their own starting attack, strengths and weaknesses
- **13 abilities** to combine, with fire, water and lightning that are strong or weak depending on the map
- **13 weapon evolutions** to discover: a level 5 ability plus the right item becomes a super weapon
- **Kill streaks** that fill a frenzy meter, and **cursed shrines** that trade a hard wave for an epic chest
- **Talents, quests and an evolution book**, so every run leaves you with something
- **Upgrades in 4 rarities**, from Common to Legendary, with exact numbers so you can compare them
- **Slow motion** that makes monsters crawl while you keep moving
- **4 maps**, always in the same order, each with its own boss, monsters and dangers: forest, snow, toxic tunnels and lava
- **A last fight against the devil** in an arena in the sky, with a story and an ending
- **A comic look** with light, fog, glow and shadows, which gets simpler by itself on a slow computer
- **Bosses all the time**: small ones drop epic chests, big ones drop golden chests
- **Hordes** that attack from two sides and keep growing
- **3 modes**: Survival, Circle and Darkness, and a harder one for those who beat the devil
- **Monsters that belong to their map**: orcs and a monk in the forest, beasts of ice in the snow, rats in the tunnels, demons and laser eyes in the lava
- **A minimap** with chests, shrines, bosses and the portal
- **Chests** with a spinning item reveal and an item for every player, golden monsters, magnets and very rare nukes
- **Co-op for up to 4 players**, online or on one screen, with revives
- **A cosmetics shop** where the gold from your runs buys cloaks, hats and trails

## Screenshots

![The main menu, with the devil in front of the moon](screenshots/17_menu_1.png)

| Choose your hero | Pick an upgrade |
| --- | --- |
| ![Seven heroes to choose from](screenshots/2_heroes.png) | ![Upgrade cards with rarities](screenshots/4_level_up_2.png) |
| **New: the Toxic Tunnels** | **New: the Rat King** |
| ![Rats, a crocodile and a waterfall of poison](screenshots/21_tunnels.png) | ![The Rat King sends his rats through marked lanes](screenshots/21_rat_king.png) |
| **New: the Vampire** | **The boss of the frozen map** |
| ![The Vampire's claws, and the monk who spins his stick](screenshots/21_vampire.png) | ![The Frost Wyrm](screenshots/7_boss_frozen.png) |
| **Weapon evolutions** | **Frenzy and a cursed shrine** |
| ![An evolution card on the level-up screen](screenshots/4_evolution_card.png) | ![Golden edges during a frenzy, and purple monsters around a shrine](screenshots/3_shrine_frenzy.png) |
| **Great waves and flying axes** | **Quests** |
| ![Two evolved weapons, Tsunami and Axe Cyclone](screenshots/3_evolved_axe_wave.png) | ![The list of quests with progress bars](screenshots/2_quests.png) |
| **Slow motion** | **Opening a chest** |
| ![The hero leaves blue shadows while time is slow](screenshots/9_slow_motion.png) | ![A legendary item from a chest](screenshots/9_chest_3.png) |
| **Lava map: cool down in the water** | **Frozen map: warm up by a campfire** |
| ![The lava map](screenshots/3_lava.png) | ![Golden monsters around a campfire](screenshots/9_cold.png) |
| **Small and big bosses** | **A golden chest** |
| ![Bosses with health bars, and the three kinds of chest](screenshots/9_bosses.png) | ![A golden chest about to burst open](screenshots/9_golden_1.png) |
| **Darkness mode** | **Four players, reviving a friend** |
| ![Only a small circle around the hero is lit](screenshots/9_dark.png) | ![Four-player co-op](screenshots/6_coop_revive.png) |
| **The story begins** | |
| ![An angel greets the hero](screenshots/15_opening_5_greeting.png) | |

## Download and play

**[Download MogaViralGame-Windows.zip](https://github.com/hamhoum10/moga-viral-game-download/releases/latest/download/MogaViralGame-Windows.zip)** (Windows, about 53 MB). Unzip all of it, then open `MogaViralGame.exe`. Keep the files together in one folder: the game needs the `.dll` files next to it. There is nothing to install.

Windows may say "Windows protected your PC", because the game isn't signed. Click **More info**, then **Run anyway**.

All versions are on the [releases page](https://github.com/hamhoum10/moga-viral-game-download/releases/latest).

## Controls

| Player | Move | Slow motion |
| --- | --- | --- |
| 1 | WASD (arrow keys too when alone) | Space |
| 2 | Arrow keys | Enter |
| 3 | I J K L | O |
| 4 | Numpad 8 4 5 6 | Numpad 0 |

Gamepads work: pad 1 moves player 1, and so on, and A starts slow motion. It slows monsters and their shots to a crawl while heroes move as usual, and using the same button again stops it early. Then it pauses for 3 seconds and recharges faster and faster, 10 seconds in all after a full use. Pick upgrades with the mouse or 1, 2, 3, and press R to draw new cards. Esc pauses. Volume sliders for sound and music are in the main menu and the pause menu, and the **Story** button plays the opening again.

## How a run goes

1. **Survive and grow.** Monsters drop green apples (XP) and gold. Each level lets you choose one of three cards, and gold opens chests.
2. **Handle the events.** Every 2 minutes something happens: a small boss, a swarm, a raid, a closing circle, a gold rush or sudden darkness.
3. **Hunt bosses for chests.** Small bosses start at 1:45 and keep coming about every 75 seconds. The map's own big boss visits at 3:30 and 7:00, and every 2 and a half minutes if you stay after 10:00.
4. **Beat the boss.** The map's last boss arrives at 10:00. Beating it opens a portal.
5. **Travel on.** On the next map the clock restarts, and you keep your level, abilities, items and gold.
6. **Beat the devil.** After the fourth map the portal leads to him. Stay behind him when he swings, inside the green circle when the floor burns, and behind a rock when he sends his wave. When he flies, defeat his army. When he is tired, attack.

Monsters get faster every minute and harder to push away. They also measure your power: from 5:00 on the first map, and 3:00 on the others, they are matched to your team's upgrades.

**Good to know**

- A small boss drops an epic chest: always Epic or better. A big boss drops a golden chest: always Legendary. Golden monsters drop a pile of gold.
- Monsters with a green outline always drop a health potion. Health hardly comes back by itself, so go and get them.
- Laser eyes show a thin line before they fire: step off it. Rocks stop the beam. Wizards mark a circle, and a fireball lands on it one second later.
- After 1:30, slimes split in two. The Slime King splits three times.
- A magnet pulls in all gold and XP on the map. The nuke, a legendary find, blows up every monster, and bosses lose a quarter of their health.
- Epic upgrades raise two stats, and Legendary ones three.
- Lava heats you up until you stand in water. Cooling down from above 50% heat boils some of that water away: arrive at 80% and the pool gets 30% smaller. It slowly refills.
- In the toxic tunnels, gas and the bites of rats fill a poison bar. Past half it eats your health: breathe at a vent of fresh air. Stay away from green waterfalls and grates that hiss.
- After 10 minutes acid floods the tunnels: run to the middle. The gates shut behind you, and the Rat King climbs out of the sewer. When a lane lights up, leave it: his rats run through it, and armor doesn't help.
- When the ground cracks under you in the Elder Treant's fight, step away: his roots hold you in place for a moment. You can still fight.
- The Frost Wyrm's breath runs over the ground as frost. Get out of its way, or you are frozen for a moment and can't move or fight. Nothing hurts you inside the ice, but the monsters come closer.
- The Magma Titan tears rocks out of the ground and throws them. The shadow shows where they land. He also curls up and rolls at you: lure him into a wall and he is dazed.
- The bars of a boss lie on top of each other. The red one is the last.
- The frozen map chills you until you stand by a campfire. Above 50% cold you slow down, to half speed when the bar is full.
- A full heat or cold bar hurts.
- The monk of the forest punches along a line with his stick. When he spins it over his head, shots bounce off and some fly back: blades, lightning and other magic still hurt him.
- Frozen ponds on the snow map are slippery: you start slowly, glide on when you stop, and get a bit faster.
- Slimes that shoot and wizards use the power of their map: roots hold you in the forest, ice slows or freezes you in the snow, poison fills your bar in the tunnels, and fire keeps burning on you in the lava until you stand in water.
- Stand on a fallen friend for 10 seconds to revive them.

## Evolutions

Raise an ability to level 5 and get its item, from a chest or an upgrade card. The next level-up then offers the evolution as a golden card.

| Ability | Item | Becomes |
| --- | --- | --- |
| Sword Slash | War Hammer | Whirlwind |
| Longbow | Piercing Spear | Dragon Bow |
| Fireball | Spell Book | Meteor Storm |
| Boomerang Axe | Swift Rapier | Axe Cyclone |
| Magic Bolt | Time Crystal | Star Swarm |
| Orbiting Blades | Body Armor | Blade Fortress |
| Knife Fan | Sharp Knife | Thousand Knives |
| Flame Burst | Heart Potion | Supernova |
| Tidal Wave | Swift Boots | Tsunami |
| Frost Aura | Wide Lens | Blizzard |
| Lightning | Hourglass | Thunder God |
| Combat Drone | Tech Chip | Drone Swarm |
| Guardian Shield | Magnet | Mirror Shield |

## Frenzy, shrines and progress

- **Frenzy:** quick kills fill the meter at the top right. When it is full, everyone attacks 50% faster and runs faster for 8 seconds. Each frenzy needs more kills than the last. Every 50 kills in one streak also drop coins.
- **Cursed shrines:** stand on one to take its mission. The rarer the shrine, the harder the mission and the better the prize. Rare (blue): beat every purple monster for an epic chest. Epic (purple): hold its circle for 20 seconds for a golden chest. Legendary (gold): beat the wave without being hit for two golden chests; after a hit only an epic chest is left. Each wave is bigger than the one before.
- **Gold:** you spend what you find on chests during the run. When it ends, a tenth of all the gold you found goes to the shop and talents.
- **Talents:** spend gold on small upgrades that last forever and help every hero.
- **Quests:** 15 goals over all your runs. They pay gold, and some give cloaks, hats and trails that can't be bought.

## Heroes and monsters

All seven heroes are free.

| Hero | Role | Starts with | Strengths |
| --- | --- | --- | --- |
| Knight | Melee | Sword Slash | More health and armor |
| Ranger | Long range | Longbow | Moves faster, shoots further |
| Wizard | Spells | Fireball (Lightning on lava) | Stronger, bigger spells |
| Berserker | Rage | Boomerang Axe | More damage, attacks faster when hurt |
| Shadow | Speed and luck | Orbiting Blades | Critical hits, slow motion recharges faster |
| Engineer | Technology | Combat Drone | Drones hit harder with each Tech upgrade |
| Vampire | Speed and blood | Sword Slash | The fastest hero. Every kill heals 1 health, up to 4 a second |

Orcs (forest) swing axes, Demons (lava) wind up and lunge, and Blood Monsters (frozen) heal themselves when they bite. Get out of the way when they wind up. Later in a run they visit the other maps too, and a raid can bring a giant champion.

## Playing online

Everyone needs the same version of the game. One player picks **Play online with friends**, then **Host a game**, and shares a code. The others type it in and press Join.

- **Host a game** opens a room with a 6-letter code. It works over the internet, with nothing to set up and no account.
- **Host on this Wi-Fi only** works without internet. Its 7-letter code is only for friends on the same network.

Rooms use Epic Online Services, which connects players directly or through its relay servers.

The host's computer runs the game, so the run ends if the host leaves. Windows may ask to allow the game through the firewall the first time you host.

## Credits

Art and fonts are from the Brackeys platformer pack (CC0): sprites by analogStudios_ and RottingPixels, fonts by Jayvee Enaguas. Details are in the text file inside the zip.

Weapon, armor, potion, spell book and chest icons are from Free 16x16 Weapon RPG Icons and Free 16x16 Assorted RPG Icons by Kurt Gabriel Sotelo (https://merchant-shade.itch.io), both CC0.

All the music is by AlkaKrab (https://alkakrab.itch.io): Hidden Springs, Odin's Whisper, Throne of the Fjords, Shadowforge Convergence and Abyssal Tyrant. It may be used in games, also ones that are sold, but the songs may not be shared on their own, and open-source games need the author's permission first.

The sound effects are from the [400 Sounds Pack](https://ci.itch.io/400-sounds-pack) by Chequered Ink (CC0).

Soldier, Orc, Demon and Blood Monster are from the Tiny RPG Character Asset Packs 01 and 02 by Zerie (https://zerie.itch.io). The Knight, the Wizard, the Engineer and the Vampire are changed from that Soldier. The cyborg hero and his drones are from Free 3 Cyberpunk Sprites and Free Drones Pack by CraftPix.net (https://craftpix.net), under their free licence (https://craftpix.net/file-licenses/). Menu frames, bars and buttons are from Pixel UI pack 3 by BDragon1727 (https://bdragon1727.itch.io). All of these may be used in games, but the art files may not be resold or shared on their own. BDragon1727 asks for a contribution of any amount if the game is commercial.
