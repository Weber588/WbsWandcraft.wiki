# What is WbsWandcraft?
WbsWandcraft is a Minecraft plugin for Paper MC servers, that adds a survival friendly magic casting system to the game in the most vanilla way possible: **items only**.

## Features
This plugin is (unsurprisingly) built around the use of wands to use magic, but contains a variety of item-driven features to give players control over how magic works for them!

### Wands
_Main article: Wands_
Wands are containers for your spells, that you can craft and edit at an Artificing Table, a craftable block/workstation for working with magic.

Each type of wand has a different control scheme or casting style, allowing players to choose how best they want to use magic. At an Artificing Table, the player can open the wand's inventory and swap out spell scrolls & modifiers to choose what spells it casts, in what order, and with what controls.

The wand types are:
* Basic
* _Apprentice (Not implemented)_
* Sorcery
* Wizardry
* Mage 
* Wildenwand
* Broomstick
* Barbarian
* _Overload (Not implemented)_
* _Magician (Not implemented)_
* _Mimic (Not implemented)_

### Spell Scrolls
_Main article: Spells_

Spell Scrolls are items that contain a single castable spell. When put in a Wand, using the wand applies any modifiers to it, and then consumes Mana or other costs to cast.

Spell Scrolls can be created at the Artificing Table using their Spellbook, once they've learnt a certain spell. 

To learn spells, players can unlock via a number of (configurable) vanilla features, including:
* Advancements
* Entering certain structures
* Taking/dealing damage of specific types & amounts
* Killing certain mobs
* Breaking/placing certain amounts of blocks
* Right clicking a pre-made scroll found in loot, villager trades, or Piglin bartering

Spells have up to two spell types, from the following list:
_Main article: Spell Types_
* Arcane
* Nature
* Nether
* End
* Sculk
* Void

### Spellbook
_Main article: Spellbook_

The spellbook is the central guide & utility item for the plugin. It contains details on Wands and Spells that you can craft at the Artificing table, guides you on how to unlock spells, and allows you to cast spells directly!

Once the player has unlocked a spell, they can cast it from their spellbook directly, by turning to the page of that spell and holding shift + right click for up to 5 seconds. It's not as useful for combat or quick casting, but it lets you give them a try, or just use the lesser-needed spells without needing a wand.

### Artificing Table
_Main article: Artificing Table_

### Hats
_Main article: Hats_

### _Trinkets & Equipment (Not implemented)_
_Main article: Equipment_

## Resource Pack (Optional)
This plugin comes with a built-in (optional) resource pack that's built at runtime, allowing config changes to affect visuals in real time without needing to manage or understand resource pack files. 

If you also use the excellent [Resource Pack Manager](https://www.spigotmc.org/resources/resource-pack-manager.118574/) by MagmaGuy, the resource pack will be automatically uploaded, hosted, and distributed for you without any hassle. If you find this feature useful, consider donating to him [here](https://www.patreon.com/magmaguy)!

### I don't want to use the Resource Pack!
That's fine! All items are mapped to vanilla textures that look close to the real texture. It may not be as easy to spot which wand you're using at a glance, or which spell you're looking at, but the plugin was built with vanilla purists in mind -- it's fully playable even if you reject the resource pack.

## Inspiration/Design Philosophy
This plugin draws inspiration from Noita for its wand & spell system, but hopes to provide a unique perspective on how magic can be introduced to Minecraft with minimal impact to the world or controls.

It also draws lesser inspiration from Hexcasting and Ars Nouveau, as two mods that 

## Why not a mod?
I get a bunch of questions asking me why this isn't a mod on Fabric/Forge, and is instead just a plugin with a resource pack.

Firstly, and most importantly -- I'm a plugin dev. I don't really have the drive or time to learn a new system that, in honesty, I barely use myself. Client side only mods are great, but I've played fully modded servers maybe 3 times in my life. I just prefer the ease of a vanilla client and a modded server!

I have nothing against fully modded server-client stacks, this is just about what I can do as a dev with a full time job! Fabric & Forge are powerful frameworks that are great for what they do -- but as a small-time dev, it's just not for me!

Beyond that:
* Plugins (via the Spigot/Paper API) are more stable. I have plugins written in 1.13 (2018) that still work in 2025, that require no changes to their code. Even when I do need to make updates between versions, it's almost always a one-liner or a name change. Very few client-server mods can claim the same.
* Ease of use. When someone wants to try this plugin, they just join a server. No files, no configs, no incompatible versions, just join and it works.