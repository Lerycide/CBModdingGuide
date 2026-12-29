---
title: Nondestructive Modding
layout: default
nav_order: 6
---

# Nondestructive Modding

{: .highlight }

> This section is considerably more advanced and requires familiarity with Godot and GDScript.

When looking at the mod's metadata, we can specify modified files to include, or modified folders to include. This means that we can directly edit currently-existing files in the project, add that to the list of modified files, and the mod will include our changes in export. While this is a quick and easy way to modifying things, it is not without some caveats:

* It complicates distribution of the mod's source files.
* If we want to make another mod in the same project, we have to be cautious about assuming vanilla behavior for a file that was previously modified.
* If we use [version control](VersionControl) like Git, we have to manually include all files outside of the mod folder that we modified.
* If another mod wants to modify the same file, there will be mod conflicts, which will probably result in the game crashing.
* For larger project sizes, this can quickly make it difficult to keep track of every single file we've changed.

Instead, we want to make as little changes to everything else, preferring to make changes dynamically (which is to say, once the mod is loaded). We have full control of what goes inside our mod folder, so we put all our changes here and then write code to replace vanilla files only when the mod runs. And, despite what a lot of these methods might imply, they don't directly modify the vanilla file so they won't have any lingering effects when we later on decide to play the game without mods.

The only issue is that some files are stubborn and will refuse to update properly, but here is a list of tricks that I have picked up from modding that may be of help.

## take_over_path

The `take_over_path` method will replace an asset by specifying a path to the new asset the game should use instead. As an example, suppose we want to change `TownHall.tscn` because we made substantial changes to this file.

In our mod metadata script, we need to declare a constant preloading or modified file:

```gdscript
const TOWN_HALL = preload("res://mods/mod_name/TownHall.tscn")
```

and in `init_ocntent()` add the following code, so that we get something like

```gdscript
func init_content():
	TOWNHALL.take_over_path("res://world/maps/interiors/TownHall.tscn")
```

For this to work, our modified file must continuously loaded into memory, which is why we had to declare it a constant and preload the file. Now, whenever the game needs to reference Town Hall, it will instead pick our modified file.

There are downsides to this approach, of course:

* It does not work for certain files (especially anything in AutoLoad or resources that make changes several layers deep) or menus that go through `MenuHelper.gd`
* If another mod wants to modify this file whichever one gets loaded last will "win", but at least it doesn't immediately cause crashes
* This can be taxing if we load too many assets (especially images and sound files) into memory

 But for the most part this works for a lot of files. This should be our first choice whenever possible because it is simple and straightforward to do.

## Script/Class Patching

{: .highlight }
> This is more well-known as class patching because this is necessary for scripts that use `class_name`, but this also extends to most scripts in general, so script patching is a more appropriate name.

This specific formatting of doing class patching probably originated from Yukitty's mod utils, and while this mod does its own patching method, it's worth learning how to do this directly.

Certain script files, especially class scripts, can be very resilient and refuse to be modified. So instead we can modify the file directly and take advantage of the `reload` functionality built into Godot scripts. We're effectively writing instructions on how the script file itself should be modified. This approach also has the advantage of minimizing mod conflicts: we're only going to make changes to some lines of code, so if another mod needs to use this for some reason, we wouldn't have the mods argue over who should be given priority.

As an example, suppose we want to edit `Battle.gd` via script patching. First, add `Battle.gd` to the modified files list in our mod's `metadata.tres`. We don't really need to make changes, we just need a clean copy of this script exporting along with our mod. Then, we make a new script file in our mod folder and name it something like `BattlePatch.gd`. Then, Then, in `BattlePatch.gd`, paste in the following code:

```gdscript
static func patch():
	var script_path = "res://battle/Battle.gd"
	var patched_script : GDScript = preload("res://battle/Battle.gd")

	if !patched_script.has_source_code():
		var file : File = File.new()
		var err = file.open(script_path, File.READ)
		if err != OK:
			push_error("Check that %s is included in Modified Files"% script_path)
			return
		patched_script.source_code = file.get_as_text()
		file.close()

	var code_lines:Array = patched_script.source_code.split("\n")
	
	# if the script to patch has class_name in it
	var class_name_index = code_lines.find("class_name Battle")
	if class_name_index >= 0:
		code_lines.remove(class_name_index)
	
	# apply changes here
	var code_index = code_lines.find("		if fast_travel_flee and args.get(\"drop_items_on_defeat\", true):")
	if code_index >= 0:
		code_lines[code_index + 1] = "			pass"

	patched_script.source_code = ""
	for line in code_lines:
		patched_script.source_code += line + "\n"
	Battle.source_code = patched_script.source_code
	var err = Battle.reload()
	if err != OK:
		push_error("Failed to patch %s." % script_path)
		return
	
```

What this does is, first it reads the script file, and splits it into an array of strings named `code_lines`, so that one element is one line of this code. Then, if the script has a class declaration (`class_name Battle`), we need to remove it because classes are already loaded by the game, and Godot does not like declaring a class with the same name (which is what happens when we reload the script). 

Then, we apply changes, typically by finding for specific whole lines of code, including tabs and spaces. If we want to include special characters such as `"` being present in the code, we have to include a backslash, to write it as `\"`. Then, we find if this is in `code_lines`, make changes on that element in `code_lines` or insert, and so on. Then, we turn `code_lines` into a single string by manually inserting line breaks, changing the `Battle.gd` source code (which is precisely this string representation of the script file), and force reload it.

Sometimes the script file will still refuse to cooperate, especially when there's lingering data present that needs to remain loaded. In such a situation, we use `.reload(true)` to force reload, such as `var err = Battle.reload(true)`. We want to avoid doing this when we can, as it's usually better to just remove these and reload everything again.

In the event that we need to insert multiple lines of code, we can write a function that generates an array, because we can't declare any variables or constants in `BattlePatch` due to how it's written. Here's an example of this:

```gdscript
static func get_code(block:String) -> String:
	var code_blocks:Dictionary = {}
	code_blocks["code_1"] = """
	if true:
		return false
	"""
	code_blocks["code_2"] = """
	func do():
		pass
	"""
	return code_blocks[block]
```

Then, we can just use `get_code("code_1")` or `get_code("code_2")` when we find the right spot to do so.

Now, to actually run this, head on over to our mod's metadata script and add the following:

```gdscript
const BattlePatch = preload("res://mods/mod_name/BattlePatch.gd")
```

and then, in `init_content`, do something like this:

```gdscript
func init_content():
	BattlePatch.patch()
```

Some AutoLoad scripts still will refuse to cooperate, and in that case we have to find another way to achieve what we want to do or give up on it. AutoLoads are loaded first as the game is booted, usually before mods and DLC are loaded, so it is quite unlikely that we will be able to change these. But it is still possible sometimes, though that usually means `take_over_path` will also not work for those cases.

## Scene Injection

This, along with file injection, is the least invasive approach, in that whenever a scene or a specific object in the scene is loaded, we dynamically make changes, so any other mod that uses `take_over_path` on the same file won't immediately cause conflicts. This also minimizes the amount of things we save in our mod folder, because we only need to save changes to the scene and not need to include the whole scene.

The main downside is this is not always the best thing to do especially if it's a substantial change anyway, not to mention this is somewhat convoluted and error-prone. Note that scene injection was originally from Yukitty's mod utils, which is why mod utils has a very similar feature.

Suppose that we want to add a vase somewhere in `GramophoneInterior.tscn`. For this, we need to declare somewhere in the mod metadata's script the path to this file:

```gdscript
const GRAMOPHONE_INTERIOR_PATH = "res://world/maps/interiors/GramophoneInterior.tscn"
```

Then, under `init_content`, we need to connect to a specific signal, and the easiest way is through hijacking `DLC.gd`:

```
func init_content():
	DLC.get_tree().connect("node_added", self, "_on_node_added")
```

Signals are a built-in feature of Godot, where whenever certain events happen they will emit a signal. Any other object that listens to this signal (which requires connecting to the source that produces this signal) can then run some code when the signal is emitted. In this case, whenever any node gets added into the `SceneTree` (and there are going to be a lot of that), we will run the method  `_on_node_added`:

```gdscript
func _on_node_added(node: Node):
	var node_scene_path = node.filename

	if node_scene_path == GRAMOPHONE_INTERIOR_PATH:
		if not node.is_connected("ready", self, "_on_Gramophone_Interior_ready" ):
			node.connect("ready", self, "_on_Gramophone_Interior_ready", [node], CONNECT_DEFERRED)
```

What we're looking for is the root node of `GramophoneInterior.tscn` being added, but this is before it is `ready` (when we can safely do things), so remember this distinction. We check the path rather than the node itself because nodes created via script can take on any name by default. Then, we make sure that we've already not connected to this signal, which can happen if this node gets loaded a second time. Then, we connect, making sure to only connect when it's safe, and only connect when the `ready` signal is emitted. Again, this will be some time after the node gets added, but waiting for it and all its children nodes to be ready first is the safest time to make changes.

Finally, somewhere in the script we add the method `_on_Gramophone_Interior_ready`:

```gdscript
func _on_Gramophone_Interior_ready(scene: Node):
	var vase = load("res://world/objects/rigid_physics/Vase1.tscn").instance()
	scene.add_child(VASE)
```

{: .highlight }
> When adding a `.tscn` file, make sure to `instance` it first to unpack it from a `PackedScene` to a bunch of nodes that we can actually work with.

## Node Injection

This is very similar to scene injection, but this time we want to run code whenever a specific type of node gets loaded. This is also a technique that originated from Yukitty's mod utils.

As an example, suppose we want to print into console the unique id of any `EncounterConfig` that gets loaded. We will start with doing the same thing as we did for scene injection. In the mod's metadata script, under `init_content()` add

```gdscript
func init_content():
	DLC.get_tree().connect("node_added", self, "_on_node_added")
```

then, add the method `_on_node_added`:

```gdscript
func _on_node_added(node: Node):
	if node is EncounterConfig:
		print(node.unique_id)
```

Of course, we can use this information to get something done, like check if the flag for this encounter is already toggled, and if not do something, and so on. Just beware of the concept of scene inheritance: when a script extends from another script, it is an element of both. For instance, `NPC.gd` is an `NPC` class, and `HumanNPC.gd` is a `HumanNPC`, but if we have some `HumanNPC.tscn` file, its root node is both a `HumanNPC` and  a `NPC` type object. Because of this, we sometimes need to also check if they have the same script:

```gdscript
func _on_node_added(node: Node):
	if node is HumanNPC and node.get_script() == HumanNPC.get_script():
		pass
```

## File Injection

This is principally similar to scene injection but is done very differently. It works especially well for `.tres` resource files such as monster forms or moves We keep these resource files loaded into memory and directly change them in memory. This takes advantage of the built-in `Datatables` class in the decomp, which caches a whole directory of files into memory, and whenever the game needs to reference these files it will use whatever was already cached rather than load the file directly.

We can take advantage of this by using the fact that `Datatable` objects are basically dictionaries, and dictionaries are mutable in GDScript, and dictionary assigning is reference-based, meaning if we have a dictionary and assign it to both `var_x` and `var_y`, if we modify `var_y` this will also be reflected in `var_x`.

First, if it isn't yet, somewhere in `init_content` we call `Datatables` to the folder where we want to make changes. As an example, suppose I want to nerf Khepri, because that abomination deserves it. `khepri.tres` is the monster species resource file which stores its base stats. This is in the folder `res://data/monster_forms`, so in our mod's metadata file we do something like this:

```gdscript
var monster_forms:Dictionary = {}

func init_content():
	monster_forms = Datatables.load("res://data/monster_forms/").table
	var khepri = monster_forms["khepri"]
	khepri.ranged_attack = 1
```

Doing this loads all files in  `res://data/monster_forms/` into the cache stored by `Datatables`. So now, we can just directly access and edit `khepri.tres` through this, because resource files are also referential.

Magikrab is somewhat awkward because it's on its own separate folder, `res://data/monster_forms_secret/`, so that requires doing this whole thing again just for one monster.

Moves are a lot harder to work with because some monster forms reference moves such as when included in their level-up moveset as a sub-resource (such as when they learn this move alongside a new move slot) It won't necessarily update those when we make changes, as they're one layer too deep. So what we have to do is modify the moves first via the same method, then modify the monsters, then finally do something like this:

```gdscript
for form in monster_forms:
	# update all moves so subresources properly update
	var initial = form.initial_moves
	for i in initial.size():
		var move_name = Datatables.get_db_key(initial[i])
		initial[i] = all_moves[move_name]

	var level = form.tape_upgrades
	for i in level.size():
		if level[i] is BattleMove:
			var move_name = Datatables.get_db_key(level[i])
			level[i] = all_moves[move_name]
		elif level[i] is TapeUpgradeMove:
			var move_name = Datatables.get_db_key(level[i].sticker)
			level[i].sticker = all_moves[move_name]
```

