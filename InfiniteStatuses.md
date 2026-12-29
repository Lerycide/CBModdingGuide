---
title: Infinite Statuses
layout: default
parent: Miscellaneous
---

# Infinite Statuses

Typically, infinite status effects are exclusive to the Gauntlet. But what if you could spread evil elsewhere?

{: .highlight }

> Some status effects may crash the game due to how they affect animations or change sprite colors before transformation occurs, so make sure to test them out first in battle.

## EncounterConfig

This allows adding infinite statuses (both player and enemy side) for a specific encounter. Create a new script file, save it somewhere in the mod folder, and paste this in:

```gdscript
extends EncounterConfig

export (Array, Resource) var player_inf_statuses
export (Array, Resource) var enemy_inf_statuses

func get_config():
	var config = .get_config()
	var team_inf_statuses = {0: player_inf_statuses, 1: enemy_inf_statuses}
	config.team_inf_statuses = team_inf_statuses
	return config

```

When we want to add an encounter, drag this script to an `EncounterConfig` node on the scene. Note that doing so will clear already-existing properties in the Inspector so proceed with caution.

Both `player_inf_statuses` and `enemy_inf_statuses` will accept any status effect `.tres` file.

## Encounter Area

What if instead you could set it so that any battle that happens within a region will apply infinite status effects? This is great for simulating weather effects or for giving wild monsters the opportunity to be evil.

Create a new script file, save it somewhere in the mod folder, and paste this in:

```gdscript
extends Area

export (Array, Resource) var player_inf_statuses
export (Array, Resource) var enemy_inf_statuses

var is_player_present: bool = false
var locked: bool = false

func _ready():
	for status in player_inf_statuses:
		assert (status is StatusEffect)
	for status in enemy_inf_statuses:
		assert (status is StatusEffect)

	monitoring = true
	monitorable = false
	collision_mask = 4
	connect("body_entered", self, "_on_body_entered")
	connect("body_exited", self, "_on_body_exited")	
	get_tree().connect("node_added", self, "_on_node_added")

func _on_body_entered(body: Node):
	if body == WorldSystem.get_player():
		is_player_present = true
		if not body.is_connected("tree_exiting", self, "_on_Player_tree_exiting"):
			body.connect("tree_exiting", self, "_on_Player_tree_exiting")


func _on_body_exited(body: Node):
	if body == WorldSystem.get_player() and not locked:
		is_player_present = false

func _on_node_added(node: Node):
	if not node is Battle:
		return
	if not is_player_present:
		return
	locked = false
	
	if "team_inf_statuses" in node.args:
		node.args.team_inf_statuses[0].append_array(player_inf_statuses)
		node.args.team_inf_statuses[1].append_array(enemy_inf_statuses)
	else:
		node.args.team_inf_statuses = {0:player_inf_statuses, 1:enemy_inf_statuses}
	is_player_present = false

func _on_Player_tree_exiting():
	locked = true

```

Then, in the scene, add an `Area` node and attach this script by dragging it into the node. Then, add a child `CollisionShape` node and set the *Collision Shape* to Box Shape.

The code is a bit more convoluted since we only want code to run when the player is inside. Additionally, because battles are a scene transition, when we move back to wherever the player was, the code will check if it's still inside the `Area` node.
