---
id: display-npc-colors
title: Displaying NPC Colors
layout: default
parent: Miscellaneous
---

# Displaying NPC Colors

NPCs don't update their colors when you try to mess with them in the editor. This is not ideal, because the color process uses numbers to index them, so you just have to know what color corresponds to which and playtest the scene to make sure they look right. Well, not anymore.

This script finds `HumanNPC` nodes in the scene and updates their color in real-time while viewing them in the editor. To use this, make a new script file in your mod folder, and name it `NPCColorDisplay.gd`. Copy the code below. Next, add a new `Node` into the scene, and drag this script to it. Close and reopen the scene and it should work. 

This is only useful in the editor and has no impact when the mod gets exported.

```gdscript
tool
extends Node

# this tool script properly displays colors for human NPCs
# add a Node to the scene and attach this script
# close and reopen the scene so new NPCs update as well

const HumanNPC = preload("res://world/npc/HumanNPC.gd")

var human_npcs:Array = []

func _ready():
	if Engine.editor_hint:
		get_all_human_npcs(get_tree().edited_scene_root)
		set_process(true)

func _process(delta):
	for npc in human_npcs:
		if npc == null or not is_instance_valid(npc):
			continue
		# don't do anything if using custom npc sprites
		if npc.sprite_body != null:
			continue
		var layers = npc.sprite.scene.layers
		for layer in layers.get_children():
			manual_refresh_layer(layer)

func get_all_human_npcs(node:Node):
	for child in node.get_children():
		if child is HumanNPC:
			human_npcs.push_back(child)
			continue
		get_all_human_npcs(child)

func manual_refresh_layer(layer: SpriteLayer):
	if not layer.sprite:
		return 
	var pdata = layer.unpack_palette()

	if layer.sprite.material == null:
		layer.sprite.material = preload("res://nodes/layered_sprite/sprite_layer_mat.tres").duplicate()
	var m = layer.sprite.material
	
	var i = 0
	for varname in layer.layer_variables:
		if not layer.colors.has(varname):
			continue
		var from_ramp = layer.variable_ramps[varname]
		var to_ramp = layer.colors[varname]
		for j in range(layer.ramp_size):
			var from_color = pdata[from_ramp * layer.ramp_size + j] if from_ramp >= 0 else layer.NULL_COLOR
			var to_color = pdata[to_ramp * layer.ramp_size + j] if to_ramp >= 0 else layer.NULL_COLOR
			m.set_shader_param("swap_from_" + str(i), from_color)
			m.set_shader_param("swap_to_" + str(i), to_color)
			i += 1
```

