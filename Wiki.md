![PungusCats](images/banner_overhead.jpg)

# PungusCats wiki

Everything about the mod in one page: where to find each cat, how to tame one, what tamed cats do, the furniture, and the config file.

| Cats | Living with them | Setup |
|---|---|---|
| [Wild cats by biome](#wild-cats-by-biome) | [Tamed cats](#living-with-a-tamed-cat) | [Installing](#installing) |
| [Fur lengths](#fur-lengths) | [The cat teaser](#the-cat-teaser) | [Configuration](#configuration) |
| [How tough a cat is](#how-tough-a-cat-is) | [Lap cats](#lap-cats) | [Multiplayer](#multiplayer-and-compatibility) |
| [Taming](#taming) | [Furniture](#furniture) | [Known issues](#known-issues) |
| [Loki](#loki) | [Comfort](#comfort) | [Credits](#credits) |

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

The Muddy Stray is a white cat that has clearly been rolling around in the swamp. The Water Cat glows faintly and is much rarer.

### Mountains

| ![Fluffy Black and White](images/coats/Cat_BlkWht_Fluffy.jpg) | ![Extra Fluffy Black and White](images/coats/Cat_BlkWht_ExtraFluffy.jpg) | ![Galaxy Cat](images/coats/Cat_Grey_Galaxy_ExtraFluffy.jpg) |
|:-:|:-:|:-:|
| Fluffy Black and White | Extra Fluffy Black and White | Galaxy Cat (rare, night only) |

It's too cold for short hair up here, so only long-haired cats live in the Mountains. The Galaxy Cat only comes out at night.

### Plains

| ![Calico](images/coats/Cat_Cali.jpg) | ![Loxen Tabby](images/coats/Cat_Tabby_Lox.jpg) | ![Loxen Grey](images/coats/Cat_Grey_Lox.jpg) |
|:-:|:-:|:-:|
| Calico | Loxen Tabby | Loxen Grey |
| ![Loxen Black](images/coats/Cat_Black_Lox.jpg) | ![Loxen Ginger](images/coats/Cat_Ging_Lox.jpg) | ![Loxen Calico](images/coats/Cat_Cali_Lox.jpg) |
| Loxen Black | Loxen Ginger | Loxen Calico |

Calicos roam the open Plains. Loxen cats are different: they only turn up in Fuling villages, one at a time. They have shaggy, lox-like fur and a ruff of Fuling shaman feathers, and they come in five colours.

### Mistlands

| ![Bengal](images/coats/Cat_Bengal.jpg) | ![Ginger](images/coats/Cat_Ging.jpg) | ![Spotted](images/coats/Cat_Spot.jpg) |
|:-:|:-:|:-:|
| Bengal | Ginger | Spotted |

### Ashlands

| ![Black](images/coats/Cat_Black.jpg) | ![Fire Cat](images/coats/Cat_Grey_Fire.jpg) |
|:-:|:-:|
| Black | Fire Cat (rare) |

### Deep North

The Deep North has the Norwegian Forest cat, a big long-haired breed. The natural coat is the most common, and the other six are rarer.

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

A cat is as tough as the place it grew up in. A Meadows tabby is a pet; a cat from the Deep North can hold its own against most things up there. Health and damage are set by the cat's home biome:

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

Wild cats are nervous. Run towards one and it bolts once you get within about 10 m. Walking gets you to about 3 m, and crouching lets you creep right up to it. A startled cat runs off for a few seconds and then ignores you for a little while.

### Feeding

Cats tame the same way as other Valheim animals: stay near them and give them fish (raw fish, cooked fish or grilled neck tail). The hover text shows how far along the taming is.

Catnip makes it much quicker. Look at a wild cat and use catnip from your hotbar. Each bundle gives 10% taming right away and keeps the cat happy for five minutes. After that the cat ignores catnip for a minute.

### Growing catnip

1. Craft Catnip Seeds at the workbench from 3 dandelions (makes 2).
2. Plant the seeds with the cultivator. The Catnip Sapling grows into a plant you can pick again and again.
3. Or build Potted Catnip (4 stone, 1 catnip seed) and pick it indoors. Cats like to roll around next to it too.

## Living with a tamed cat

Once tamed, a cat becomes a companion. It follows you around. It defends you, or goes looking for trouble, depending on its tactics. It also has a small inventory of its own.

<img src="images/cat_panel.jpg" alt="The cat panel" align="right" width="220">

Your cats show up in a panel on the right of the screen, each with a small portrait. It lists their name, health and stamina, what it's doing, its tactics, and how rested and fed it is.

When it's not following you, a cat gets on with its own life. It sleeps in its bed, eats and drinks at the bowls, sharpens its claws on scratching posts, climbs cat trees and naps in boxes. It will also sit on chairs and thrones, perch on rocks, climb real trees, chase birds and rub against your legs. Now and then one gets fed up with Hugin and pounces on him.

<br clear="right">

| ![Cats around the house](images/house.jpg) | ![A cat claims the throne](images/throne.jpg) |
|:-:|:-:|
| Cats around the house | Someone has claimed the throne |

## The cat teaser

The cat teaser is a feather wand with a little bell. Craft it at the workbench from 2 wood, 3 feathers and 1 leather scrap.

Use it from your hotbar and a ring of your nearby cats appears. Pick one to see what you can tell it to do.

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

Sit on a chair, a bench or a throne and press L. The nearest free cat comes over and settles on your lap. Press L again and it gets down. You can do the same from the teaser menu with Come to Lap. The key can be changed in the config.

## Furniture

All cat furniture is in the Furniture tab of the hammer's build menu. Catnip saplings are planted with the cultivator.

![Cat trees, a scratching post, beds and bowls](images/furniture.jpg)

Beds belong to one cat. Look at a bed and press Shift+E to assign it to a cat, and that cat will sleep there. Players can't sleep in cat beds.

Fill a food bowl with fish and your cats come to eat (each fish is two servings). Water bowls don't need filling.

| Piece | Cost |
|---|---|
| Cat Box House | 20 fine wood, 5 deer hide |
| Cardboard Box | 6 wood, 2 leather scraps |
| Cat Rug | 4 leather scraps, 2 deer hide |
| Scratching Post | 8 wood, 2 deer hide |
| Scratching Tower | 10 wood, 3 deer hide |
| Cat Tree | 20 wood, 6 deer hide |
| Tall Cat Tree | 28 wood, 8 deer hide |
| Cat Condo | 24 wood, 6 fine wood, 6 deer hide |
| Round Cat Bed | 6 leather scraps, 4 wood |
| Cat Bed (square) | 6 leather scraps, 6 wood |
| Hide beds, round or square | 4 hide, 4 or 6 wood |
| Cat Food Bowl | 1 iron |
| Cat Water Bowl | 3 stone, 1 resin |
| Glazed bowls (red, green, cream) | 3 stone, 1 resin |
| Potted Catnip | 4 stone, 1 catnip seeds |
| Catnip Sapling (cultivator) | 1 catnip seeds |

The hide beds come in leather scrap, deer hide, troll hide, bjorn hide, wolf pelt, lox pelt, scale hide and asksvin hide, so you can match them to the rest of your base.

| ![A cat in its bed](images/bed.jpg) | ![The cat condo next to a throne](images/cat_tree.jpg) |
|:-:|:-:|
| Round bed | Cat condo |

## Comfort

Tamed cats near you make your home a bit cosier. While you're sheltered, you get 1 comfort for each different home biome among the tamed cats within 10 m. A Meadows tabby and a Swamp muddy cat give 2. Two Meadows tabbies only give 1.

You can turn this off or change the amount and radius in the config.

## Loki

![Loki](images/coats/Cat_Loki.jpg)

Loki is a Norwegian Forest cat wearing a crown, and he never turns up in the wild. Haldor sells Loki's Crown for 1500 coins. Use it from your inventory and Loki appears next to you, already tamed and named. The crown is used up.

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
