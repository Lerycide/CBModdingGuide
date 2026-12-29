---
title: Displaying NPC Colors
layout: default
parent: Miscellaneous
---

## NPC Randomization

Sometimes you just need a random-looking NPC, for whatever reason. Create a new script file in the mod folder, call it something like `RandomizeHumanNPC.gd`. Paste in the following:

```gdscript
tool 
extends "res://world/npc/HumanNPC.gd"

export (String) var randomizer_seed = "" setget set_randomizer_seed

func _ready():
	apply_apperance()

func set_randomizer_seed(new_seed:String):
	randomizer_seed = new_seed
	apply_apperance()

func apply_apperance():
	var rand = Random.new(randomizer_seed)
	randomize_sprite(rand)
	pronouns = rand.rand_int(2)
```

Then, drag this new script into any existing `HumanNPC` node in the scene. Note that doing so will clear already-existing properties in the Inspector so proceed with caution.

Add in any string value for `randomizer_seed` so that their appearance will remain consistent, as otherwise reloading the scene (such as by entering and exiting) will rerandomize this appearance. Unless this is exactly what you want, in which case just leave it blank.

