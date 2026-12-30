![PungusCats](images/banner_overhead.jpg)

# PungusCats wiki

How the mod works, where each cat spawns, build costs and the config options.

| Cats | Living with them | Setup |
|---|---|---|
| [Wild cats by biome](#wild-cats-by-biome) | [Tamed cats](#living-with-a-tamed-cat) | [Installing](#installing) |
| [Fur lengths](#fur-lengths) | [The cat's own menu](#the-cats-own-menu), [the cat teaser](#the-cat-teaser) | [Configuration](#configuration) |
| [How tough a cat is](#how-tough-a-cat-is) | [Lap cats](#lap-cats) | [Multiplayer](#multiplayer-and-compatibility) |
| [Taming](#taming) | [Furniture](#furniture) | [Known issues](#known-issues) |
| [Catnip](#catnip) | [Cat food](#cat-food) | [Credits](#credits) |
| [Loki](#loki) | [Comfort](#comfort) | |

## Installing

Install with a mod manager (Thunderstore, r2modman, Gale), or copy `PungusCats.dll` into `BepInEx/plugins`. The models and textures are packed inside the DLL, so there is nothing else to copy. The only requirement is BepInExPack Valheim.

## Wild cats by biome

Each biome has its own cats, and they only spawn there. Most cats also come in a fluffy and an extra fluffy version, which are rarer than the short-haired ones. The long-haired versions are not pictured below; see [Fur lengths](#fur-lengths) for what they look like.

![One cat from each biome](images/coats_by_biome.jpg)

### Meadows

| ![Tabby](images/coats/Cat_Tabby.jpg) | ![Striped Tabby](images/coats/Cat_Tabby_2.jpg) |
|:-:|:-:|
| Tabby | Striped Tabby |

### Black Forest

| ![Grey](images/coats/Cat_Grey.jpg) | ![Smoky Grey](images/coats/Cat_Grey1.jpg) |
|:-:|:-:|
| Grey | Smoky Grey |

### Swamp

| ![Muddy Stray Cat](images/coats/Cat_Muddy.jpg) | ![Water Cat](images/coats/Cat_Grey_Water.jpg) |
|:-:|:-:|
| Muddy Stray Cat | Water Cat (rare) |

![Water Cat](images/water_cat.jpg)

The Water Cat is pale blue and glows a little. It is much rarer than the Muddy Stray.

### Mountains

| ![Fluffy Black and White](images/coats/Cat_BlkWht_Fluffy.jpg) | ![Extra Fluffy Black and White](images/coats/Cat_BlkWht_ExtraFluffy.jpg) | ![Galaxy Cat](images/coats/Cat_Grey_Galaxy_ExtraFluffy.jpg) |
|:-:|:-:|:-:|
| Fluffy Black and White | Extra Fluffy Black and White | Galaxy Cat (rare, night only) |

![Galaxy Cat](images/galaxy_cat.jpg)

Only long-haired cats spawn in the Mountains. The Galaxy Cat glows blue and violet, and only spawns at night.

### Plains

| ![Calico](images/coats/Cat_Cali.jpg) | ![Loxen Tabby](images/coats/Cat_Tabby_Lox.jpg) | ![Loxen Grey](images/coats/Cat_Grey_Lox.jpg) |
|:-:|:-:|:-:|
| Calico | Loxen Tabby | Loxen Grey |
| ![Loxen Black](images/coats/Cat_Black_Lox.jpg) | ![Loxen Ginger](images/coats/Cat_Ging_Lox.jpg) | ![Loxen Calico](images/coats/Cat_Cali_Lox.jpg) |
| Loxen Black | Loxen Ginger | Loxen Calico |

![Loxen Calico](images/loxen_cat.jpg)

Calicos spawn anywhere in the Plains. Loxen cats only spawn in Fuling villages, one at a time. They have lox fur and a Fuling shaman feather ruff, and come in five colours.

### Mistlands

| ![Bengal](images/coats/Cat_Bengal.jpg) | ![Ginger](images/coats/Cat_Ging.jpg) | ![Spotted](images/coats/Cat_Spot.jpg) |
|:-:|:-:|:-:|
| Bengal | Ginger | Spotted |

### Ashlands

| ![Black](images/coats/Cat_Black.jpg) | ![Fire Cat](images/coats/Cat_Grey_Fire.jpg) |
|:-:|:-:|
| Black | Fire Cat (rare) |

![Fire Cat](images/fire_cat.jpg)

The Fire Cat has a pale coat with patches that glow like embers.

### Deep North

Norwegian Forest cats spawn here. The natural coat is the most common. The other six are rarer.

| ![Natural](images/coats/Cat_Maincoon.jpg) | ![Orange](images/coats/Cat_Maincoon_Orange.jpg) | ![Black Smoke](images/coats/Cat_Maincoon_Black.jpg) | ![Silver](images/coats/Cat_Maincoon_Silver.jpg) |
|:-:|:-:|:-:|:-:|
| Natural | Orange | Black Smoke | Silver |
| ![White](images/coats/Cat_Maincoon_White.jpg) | ![Tortoiseshell](images/coats/Cat_Maincoon_Tortie.jpg) | ![Tuxedo](images/coats/Cat_Maincoon_Tuxedo.jpg) |   |
| White | Tortoiseshell | Tuxedo |   |

![An orange Norwegian Forest cat at home](images/norwegian_forest.jpg)

## Fur lengths

Most coats come in three lengths. The Loxen coat only exists for the five Plains colours.

| ![Tabby](images/coats/Cat_Tabby.jpg) | ![Fluffy Tabby](images/coats/Cat_Tabby_Fluffy.jpg) | ![Extra Fluffy Tabby](images/coats/Cat_Tabby_ExtraFluffy.jpg) | ![Loxen Tabby](images/coats/Cat_Tabby_Lox.jpg) |
|:-:|:-:|:-:|:-:|
| Short | Fluffy | Extra Fluffy | Loxen |

## How tough a cat is

Health and damage depend on the biome the cat comes from.

| Home biome | Health | Damage multiplier |
|---|--:|--:|
| Meadows | 50 | 1 |
| Black Forest | 100 | 1.5 |
| Swamp | 175 | 2.2 |
| Mountains | 250 | 3 |
| Plains | 375 | 4 |
| Mistlands | 500 | 5.2 |
| Ashlands | 700 | 6.5 |
| Deep North | 850 | 7.5 |

You can change all of these in the config (Cat Stats, Biome Tiers).

## Taming

![Taming a wild cat with catnip](images/taming.jpg)

### Getting close

Wild cats run away if you run within about 10 m of them, or walk within about 3 m. If you crouch you can get right up to them. A scared cat runs for a few seconds, then ignores you for a bit before it can be scared again.

### Feeding

Cats tame the same way as other Valheim animals: stay near them and give them fish (raw fish, cooked fish or grilled neck tail). The hover text shows how far along the taming is.

Catnip makes it faster. Look at a wild cat and use catnip from your hotbar. Each one gives 10% taming and keeps the cat fed for five minutes. You have to wait a minute before using another on the same cat.

## Catnip

![A wild cat rolling in catnip](images/catnip_wild.jpg)

### Wild catnip

Catnip grows in small patches of two to four plants in the Meadows, Black Forest, Plains and Mistlands. The patches aren't spread evenly, so you may find several close together and then none for a while.

The game only places plants the first time an area is explored. Areas you explored before installing this version won't have any, so in an old world you need to travel somewhere new.

### Wild cats and catnip

A calm wild cat within 40 m of catnip will walk over to it, lie down and roll around for 20 to 45 seconds. Then it loses interest for a few minutes. This works with wild, planted and potted catnip, as long as the plant hasn't been picked. Up to three cats will share a plant. The cat doesn't use the plant up, and you can still scare it off by running at it.

### Growing your own

1. Craft Catnip Seeds at the workbench from 3 dandelions (makes 2).
2. Plant the seeds with the cultivator, on cultivated ground in the Meadows, Black Forest, Plains or Mistlands. The Catnip Sapling grows into a plant you can pick again and again.
3. Or build Potted Catnip (4 stone, 1 catnip seed) and pick it indoors. Your own cats like to roll around next to it too.

Picking catnip raises your Farming skill, and the scythe works on planted and wild catnip.

## Living with a tamed cat

Tamed cats can follow you and fight. What they attack depends on their tactics setting. Each cat also has a small inventory.

<img src="images/cat_panel.jpg" alt="The cat panel" align="right" width="220">

Your cats show up in a panel on the right of the screen, each with a small portrait. It lists their name, health and stamina, what it's doing, its tactics, and how rested and fed it is.

When a cat isn't following you it will use whatever furniture is around. It sleeps in beds and boxes, eats and drinks from bowls, and uses scratching posts and cat trees. Cats also sit on chairs, thrones and rocks, jump up on tables, chests, wardrobes and crafting stations, climb trees, chase birds and rub against your legs. Sometimes they attack Hugin.

<br clear="right">

| ![Cats around the house](images/house.jpg) | ![A cat claims the throne](images/throne.jpg) |
|:-:|:-:|
| Cats in the house | Cat on a throne |

## The cat's own menu

Look at a tamed cat from close up. Press E to open its inventory, or Shift+E to open its menu. You don't need the cat teaser for this.

| Menu | What it does |
|---|---|
| Tactics | Passive, Defensive or Aggressive. |
| State | Idle, Follow or Stay Home. |
| Follow distance | How close the cat stays when it follows you. |
| Area | Sets where the cat's home is and how far it may wander from it. |
| Tasks | Standing jobs such as hunting, patrolling and gathering. |
| Work | Fishing. |
| Commands | One-off orders: clear the task, deposit its inventory, return home or sleep. |
| Sit Nearby | The cat sits down beside you. |
| Come to Lap | Only shows up while you are sitting down. |

## The cat teaser

The teaser gives orders from a distance, to any of your cats nearby.

The cat teaser is a feather wand with a little bell. Craft it at the workbench from 2 wood, 3 feathers and 1 leather scrap.

Use it from your hotbar to open a menu of nearby cats. Pick a cat to see its orders.

| ![Picking a cat with the teaser](images/teaser_picker.jpg) | ![Orders for one cat](images/teaser_commands.jpg) |
|:-:|:-:|
| Pick a cat | Give it an order |

| Order | What it does |
|---|---|
| Follow, Idle, Stay Here | Whether the cat comes with you, wanders about, or stays put. |
| Set Home | Where the cat lives. |
| Summon | Calls the cat to you. |
| Inventory | Opens the cat's inventory. |
| Tactics | Passive, Defensive or Aggressive. |
| Tasks | A standing job such as hunting (None stops it), or a one-off: Deposit Inventory to drop off what it's carrying, Return Home, or Sleep to send it to bed. |
| Sit Nearby | The cat sits down beside you. |
| Come to Lap | Only shows up while you are sitting down. |

## Lap cats

![A cat on the player's lap](images/lap.jpg)

Sit on a chair, a bench or a throne and press L. The nearest free cat will come and sit on your lap. Press L again to make it get down. You can do the same from the teaser menu with Come to Lap. The key can be changed in the config.

## Furniture

All cat furniture is in the Furniture tab of the hammer's build menu. Catnip saplings are planted with the cultivator.

![Cat trees, a scratching post, beds and bowls](images/furniture.jpg)

Beds belong to one cat. Look at a bed and press Shift+E to assign it to a cat, and that cat will sleep there. Players can't sleep in cat beds.

Fill a food bowl with cat food or fish and your cats come to eat. Water bowls don't need filling.

| Piece | Cost |
|---|---|
| Cat Box House | 20 fine wood, 5 deer hide |
| Cardboard Box | 6 wood, 2 leather scraps |
| Cat Rug | 4 leather scraps, 2 deer hide |
| Scratching Post | 8 wood, 2 deer hide |
| Scratching Tower | 10 wood, 3 deer hide |
| Cat Tree | 10 core wood, 10 wood, 5 troll hide |
| Tall Cat Tree | 10 core wood, 16 fine wood, 6 wolf pelt |
| Cat Condo | 10 core wood, 24 fine wood, 6 lox pelt |
| Branch Cat Tree (indoor) | 12 wood, 4 deer hide |
| Potted Cat Tree (indoor) | 6 core wood, 18 fine wood, 5 wolf pelt |
| Old Oak Cat Tree (outdoor) | 12 core wood, 10 wood, 1 acorn |
| Pine Lookout (outdoor) | 16 core wood, 8 fine wood, 2 pine cone |
| Round Cat Bed | 6 leather scraps, 4 wood |
| Cat Bed (square) | 6 leather scraps, 6 wood |
| Hide beds, round or square | 4 hide, 4 or 6 wood |
| Cat Food Bowl | 1 iron |
| Cat Water Bowl | 3 stone, 1 resin |
| Glazed bowls (red, green, cream) | 3 stone, 1 resin |
| Potted Catnip | 4 stone, 1 catnip seeds |
| Catnip Sapling (cultivator) | 1 catnip seeds |

The hide beds come in leather scrap, deer hide, troll hide, bjorn hide, wolf pelt, lox pelt, scale hide and asksvin hide.

![Branch, Potted, Old Oak and Pine Lookout cat trees](images/tree_shaped.jpg)

| ![A cat in its bed](images/bed.jpg) | ![The cat condo next to a throne](images/cat_tree.jpg) |
|:-:|:-:|
| Round bed | Cat condo |

## Cat food

A food bowl holds 10 servings. A cat eats a serving every few seconds while it is at the bowl. Eating gives it a buff for 10 minutes that heals it and makes its attacks stronger. The bowl gives the buff of the best food you've put in since it was last empty.

| Buff | Healing | Attack damage |
|---|---|---|
| Fed | 1 health every 5 seconds | +5% |
| Well fed | 2 health every 5 seconds | +10% |
| Hearty meal | 3 health every 5 seconds | +15% |
| Feast | 4 health every 5 seconds | +20% |
| Royal feast | 5 health every 5 seconds | +25% |

Pressing E on a bowl uses cat food first, then fish. You can also use a food on the bowl from your hotbar.

### Wet cat food

Made in a cauldron. Each biome has its own, and it only takes one of the listed ingredients. Each one is 4 servings.

| Food | Any one of these | Buff |
|---|---|---|
| Meadows | 2 boar meat, 2 deer meat, 2 neck tail, 1 raw fish, 1 perch | Fed |
| Black Forest | 2 bjorn meat, 1 pike | Well fed |
| Swamp | 3 entrails, 1 trollfish | Well fed |
| Ocean | 1 serpent meat, 1 tuna, 1 giant herring, 1 coral cod, 1 pufferfish | Hearty meal |
| Mountain | 2 wolf meat, 1 tetra | Hearty meal |
| Plains | 2 lox meat, 2 chicken meat, 1 grouper | Feast |
| Mistlands | 2 hare meat, 2 seeker meat, 1 raw anglerfish, 1 anglerfish | Feast |
| Ashlands | 2 asksvin meat, 2 volture meat, 1 bonemaw meat, 1 magmafish | Royal feast |
| Deep North | 2 moose meat, 2 seal blubber, 1 northern salmon | Royal feast |

### Dry cat food

Made in a cauldron from 1 catnip and 3 of any one of these: raspberries, blueberries, cloudberries, lingonberries, vineberries, carrots, turnips, onions or kale. That makes 2 sacks. Each one is 5 servings and gives the Fed buff.

### Fish

A plain fish, raw or cooked, is 2 servings.

## Comfort

While you're in shelter, you get 1 comfort for each different biome your tamed cats within 10 m come from. A Meadows cat and a Swamp cat give 2. Two Meadows cats give 1.

You can turn this off or change the amount and radius in the config.

## Loki

![Loki](images/coats/Cat_Loki.jpg)

Loki is a Norwegian Forest cat with a crown. He doesn't spawn in the wild. Buy Loki's Crown from Haldor for 1500 coins and use it from your inventory to spawn him, already tamed. This uses up the crown.

## Configuration

The config file is `BepInEx/config/Pungus.PungusCats.cfg`. On a server with Lock Configuration on, everyone uses the server's settings.

| Section | Setting | Default | What it does |
|---|---|---|---|
| 1 - General | Lock Configuration | On | Only server admins can change the config. |
| 2 - Wild Cats | Run Startle Distance | 10 | Wild cats bolt when you run closer than this (m). |
| | Walk Startle Distance | 3 | Wild cats bolt when you walk closer than this (m). |
| | Startle Seconds | 3 | How long a startled cat runs. |
| | Calm Seconds | 6 | How long a cat ignores you after bolting. |
| | Catnip Fed Seconds | 300 | How long catnip keeps a wild cat content. |
| | Catnip Taming Percent | 10 | Taming progress each catnip gives at once. |
| | Catnip Cooldown Seconds | 60 | How long a cat ignores more catnip. |
| | Catnip Attraction Range | 40 | How far away wild cats notice grown catnip (m). 0 turns it off. |
| | Wild Catnip Percent | 30 | Chance that a newly explored 64 x 64 m area grows a patch of catnip. 0 turns it off. Read when a world loads. |
| 3 - Cat Comfort | Enabled | On | Tamed cats add comfort. |
| | Comfort Per Biome | 1 | Comfort for each home biome among nearby tamed cats. |
| | Radius | 10 | How close a cat has to be to count (m). |
| 4 - Cat Movement | Special Idle Percent | 20 | How often an idle is a special one, like licking or stretching. |
| 5 - Cat Stats | Biome Tiers | Meadows=50:1 ... DeepNorth=850:7.5 | Health and damage multiplier for each home biome. |
| 6 - Controls | Call Cat To Lap | L | Calls the nearest tamed cat onto your lap while you sit. |
| 7 - Hugin | Cats Attack Hugin | On | Cats now and then pounce on Hugin. |
| | Attack Chance Percent | 15 | Chance an idle cat goes for Hugin. |
| 8 - Diagnostics | (several) | Off | Extra logging for bug reports. Leave these off. |

## Multiplayer and compatibility

Install the same version on the server and on every client. Multiplayer works, but it has had less testing than single player.

PungusCats works alongside PungusSouls and loads after it if both are installed. Other mods that change creature AI or taming in general may conflict.

## Known issues

- Cats sometimes need a few tries to reach a crowded cat tree.
- In very built-up bases a cat can get stuck on a terrain edge for a moment before it finds a way out.

## Credits

- Stray cat models and animations by Red Deer, licensed for this mod.
- Norwegian Forest cat model licensed for this mod.
- ItemManager, PieceManager and CreatureManager by Blaxxun and Azumatt.
