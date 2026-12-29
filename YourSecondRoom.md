---
id: your-second-room
title: Your Second Room
layout: default
nav_order: 2
---

# Your Second Room

Now that you're got some experience, let's try to explore some other concepts and make a second room. This time we'll try to do the following:

* More Gridmap changes
* Adding 2D sprites properly
* Wired puzzles
* Adding spawners

If you haven't done [the previous tutorial](YourFirstRoom) yet, I would suggest doing so, since this guide assumes some things that were already established. This time let's try to modify the very empty `CaveRoom.tscn` we made previously. For consstency sake I'll name the root node `CaveRoom`.

## Gridmaps Part 2

This scene doesn't have that much space to work with, so this will be an exercise on adding in some terrain.

We'll extend the terrain by adding in the right grid maps. This involves using the following major components:

![](assets\03-vertical_tiles_final.png)

Here, we will use `wall_top` for the top part, `wall_medium` for the repeatable middle bits, and `wall_bottom` for the bottommost part. If the terrain is only 1 tile tall, use `wall_small` instead.

There are four major wall components:

![](assets\03-tiles_type.png)

We'll primarily be using `1` for the edges, `2` as an alternate edge, `3` for outside corners, and `4` for inside corners. Here's an example of it for the top layer:

![](assets\03-styles_sample.png)

This image highlights when we use each of the components. We then extend this below through using the middle and bottom layers. As for the hollow space inside, we only need to cover the top layer, primarily using `world_cave_floor_5`. We can use `world_cave_floor_4` to add some variation in the terrain. There is also a light terrain we can use as "paths" (or realistically patches of light dirt), with `world_cave_path` as transitions from the dark brown to the light brown, and `world_dirt_floor` for the light dirt itself.

We can also take a look at what's already present in our Grid Map as an example, though the bottom isn't used since the lowest layer is somewhat obscured by the environment's fog, and some people think it looks better just using the medium part as the lowest layer. Even the game itself is inconsistent with this, if you look at overworld chunks in New Wirral.

 So now let's expand this terrain into something bigger. If you need an example, I made mine something like this.

![](assets\03-bigger.png)

If we run this scene it will look like a platform surrounded by void. If you want them to feel more like a cave, you can look at example scenes, such as `WoodsCave1.tscn` or `MarshCave2.tscn`. We can also add in decorative elements such as stalagmites, fences, or train tracks as a layer above the floor.

{: .highlight }

> A small tip to make terrains look good is to add variations in elevation. Even as simple as having some of the floor be one tile higher can make a big difference. The image below has a visually more interesting landscape, and that's even before adding in the patches of light dirt and the decorative elements!
>
> ![](assets\03-bigger_variated.png)

You could consider deleting the `QuestLocationLayer` node. This gray box with an NPC appearance in the editor indicates where certain quests, such as unidentified signals, rogue fusions, etc. can spawn. For now, we have no use for this node, so you can get rid of it.

Now that we have some more room to add in random stuff, let's do exactly that. 

## Sprites

We'll add in a sprite and put it in the ground as extra decoration. For this one I'll pick a poster and make it look like it's just lying on the floor. This is also helpful for creating posters in interiors.

Add in a `Sprite3D` node into the scene and make sure it's a child of the `Props` node, just for organization purposes. Select this newly-created node to view it in the inspector. Next, on the file system dock, search for `ranger_poster` and choose whichever one you want, then drag that to the texture property in the inspector. Next, navigate to the pixel size property and set it to `0.125`. This is the default scale used by the game and means every 8 pixels of this texture equals 1 tile. Since we're putting this in the ground, rotate it to the proper orientation. This can be done in two main ways:

* When in Select mode or Rotate mode, select the red circle that appears and drag around. Hold `Ctrl` so it snaps to 15 degrees rotation.
* In the inspector, expand the transform property. Under rotation degrees, set the `x` value to `-90`.

Position it so it's slightly above the floor. This floor is at `y = 0`, but leaving it there results in z-fighting or z-bashing (regardless of actual axis names) where the sprite and the floor fight against each other for what should be rendered, resulting in flickering. To fix this, make sure the sprite's translation `y` value is slightly higher up, like a value of `0.01`. We can also rotate it along the xz-plane by dragging along the green circle or by setting the rotation degrees `y` value.

It's not quite done yet, so we have to do a bit of tweaking to fix lighting issues. While still in the inspector, expand the flags property. Under shaded, check the box.

There is also an option here for billboarding. If set to enabled, it will always face the camera. If set to Y-Billboard, it will try to face the camera, but not when you move up or down. For now, keep it disabled since we don't want these features.

If you want to layer a sprite on top, sometimes it's not enough for one to have a higher translation `y` value; there may still be some camera angles where one would appear on top of the other. When this happens, you have to adjust the render priority, also under the flags. The one with the highest render priority will display on top; when there are two sprites with the same render priority whichever will be displayed on top is based on their distance from the camera.

{: .highlight }

>There is an alternate way of doing these through materials, and this is what's typically used instead due to how they're imported. Over in the inspector for the Sprite3D, right click on the texture property name itself (not the texture to its right), and select Copy Property. Scroll down and expand the geometry option. There is a material override property you will see. Click on what's next to it, which should say `[empty]` , and select `New Spatial Material`. Click this again to see the material in the inspector.
>
>While here, under flags set transparent and unshaded to true. Under albedo, right click on the texture property name itself and click Paste Property.
>
>While this seems like we're doing more work, there may be times when you want to add in extra effects like giving it a more metallic, reflective look, or making it glow, or even use custom shaders. These effects you can only achieve by making materials.
>
>> CAUTION: If you copy a material on to a different Sprite3D, editing either will affect both. Keep this in mind if you're thinking of copying over materials to different objects.

## Wired Puzzles

With that done, let's add in a very simple "puzzle", just to get the basics of wired components. This one will be a simple switch on the floor that, when activated, will unlock a chest / ranger cache.

For organization purposes, first add in a new `Spatial` node to the scene and rename it to `Wired`. This will be the parent of all wired components that we'll be adding in.

Next, in the file system dock search for `FloorButton.tscn` and add it in the scene. We want this switch to activate the one time it's activated, so in the inspector set Stick to true by checking the box. Doing so turns the switch color green. Keeping this off means it will turn off once there is nothing on top of it. If this is what you want instead, make sure to add in an object that can keep it pressed, like a `LiftableCrate.tscn`.

Next, add in a chest. We have multiple options but let's use `Chest1.tscn`. In the inspector, for the *Opened Flag* property make sure to input a string name, like `your_mod_name_second_room_chest` or something like that.

The chest has a default loot table, but if we want to make changes we don't modify this directly because it will affect all instances of that loot table. So instead, search for `chest_misc.tres` in the FileSystem dock, duplicate it, and rename the copy to something else like `cave_room_chest.tres` and move it somewhere to our mod folder. 

Feel free to tinker with this as you desire. As an example, suppose that we add a Respool as a guaranteed item we can get from this chest. Search for `respool.tres` in the FileSystem dock, making sure you pick the one under the `items` folder. Picking the wrong resource file may result in crashes in playtesting so be careful of this!

Drag this resource to the *Guaranteed Items* property value. It should then say Array (size 1). Click on this to expand it further. Next, under the *Guaranteed Item Amounts* Property, click on the value, then press on the arrow up at the right to make it an array of size 1. The first entry should be labeled 0. Set this value to whatever you want. I'm feeling generous, so let's set it to 3. 

Add a `Wire` node as child of the `Chest` node. In the inspector, for the input property, click the button thing next to it and select `FloorButton` in the menu that appears. Once done, there should be a red line connecting the button and the chest, like this:

![](assets\03-wired.png)

If we test out the scene, stepping on the switch will unlock the chest. But it's also missing a little something, which is that pan to the chest and puzzle complete sound effect. So, let's fix that. In the file system dock, search for `WiredSecretBehavior.tscn`, and add it in as a child node to `Chest`, and move the `Wire` node to be a child of `Chest`. The node structure should look like this:

```
Chest
|_ WiredSecretBehavior
   |_ Wire
```

If we test out the scene, upon hitting the floor button the camera will center to the chest and play the chime.

One more thing, we want to make sure this switch stays pressed even if we leave the area and return another time. Add in a `WireFlag` node as child node to `FloorButton`, so the node structure should look like this:

``` 
FloorButton
|_ WireFlag
```

Select the `WireFlag` node, and under the inspector put in a string value for the flag property. It should be unique enough that other mods won't accidentally retrigger it. A standard good practice is to prefix it with the mod's internal name, such as `modname_cave_chest` or something like that.

## Spawners

What's a cave without some monsters? Let's go add some naturally spawning ones. For the sake of organization, make a new `Spatial` node to the scene and rename it to `Spawners`. Add a child `Spawner` node to this; upon doing so, you'll have a rectangular region in which monsters can spawn. Move this around and change the bounds of this region to control the bounds in which monsters can spawn.

{: .highlight }

> As much as possible, make sure that this region does not intersect with any rigid body or liftable object. The game can sometimes force spawn a monster and delete those objects, which can be a problem if you're designing a puzzle that makes use of them.

Keep all the properties at default for now, though importantly we don't have a spawn profile yet. This spawn profile resource determines what types of monsters can spawn.

As is typical, the easiest way to create our own custom spawner is to just duplicate an already-existing resource, such as `new_wirral_park.tres`, and rename this new copy to something else like `cave_room_spawns.tres` and then move it inside our mod folder.

Over on the inspector, we have three main properties to worry about. The first is *Habitat Name*, which is mainly used by the bestiary. You can leave it blank; in fact, some spawn profiles don't even have a habitat name (such as `office.tres`) so it's fine if we also leave it blank. The second is *Habitat Overworld Chunks*, which is used by bestiary-related side quests. Again, we can leave this blank, especially if we're making a new area. The *Habitat Endless* property determines if the spawner should continue attempting to spawn new encounters as we clear currently-existing ones. Make sure that *Level Scale Override Key* has a value of `monster`.

The last one is all the way at the bottom, under the Monster Spawner subheading. Here you can specify:

* *Monster Form*, which is the species resource file.
* *World Monster*, which is the `.tscn` file for the monster's overworld NPC scene (for vanilla scenes it's under `world/monsters`) If none is provided, the monster only appears as a backup encounter.
* *Weight*, which affects how often the monster spawns relative to other monsters in the spawn pool. The true probability is this weight divided by the sum of all weight values, but whether or not they have an oveworld spawn profile will affect this.
* *Hour Min* and *Hour Max* applies restrictions on when the monster can spawn. Setting it to default values means the monster can spawn at any time of the day. 

As an example, I'll make it so that only Trapwurm and Picksie can spawn. Set *Num Species* to 2 since there are only 2 of them. For species 0, use `terracooka.tres`, `Terracooka.tscn` respectively. And on species 1, use `picksie.tres` for monster form and and leave world monster blank, by right click > Clear.

If you want to add new spawners, duplicate the spawner node we just made, move it somewhere else, and then reshape the box.

Now, this is all well and good but we have no control over the region settings, which affects the background music, the location name (when viewed on a map), and the default level of all encounters.

If we select the root node of the scene, the *Default Region Settings* in the inspector is a resource file that controls exactly this. We can just make a duplicate of this file, or make a new `RegionSettings` file. Either way, place this in our mod folder and rename it to something like `cave_room_region_settings.tres`. Then, on the Scene dock, select the root node `CaveRoom` and set *Default Region Settings* to this new file.

*Region Name* is for the pop up that appears at the top of the screen when entering for the first time. *Music Day* and *Music Night* are the background music that play for this, so find the appropriate music file under `res://music`. *Battle Background* sets the background scene to be used for all battles by default, via `res://battle/backgrounds` or by searching for `Battle` in the FileSystem dock. *Battle Level* controls the default level. *Spawn Profile* is used here for summoning moves like Call For Help in battle.

For this example, I will use `cave.ogg` for both musics, the background as `BattleCave.tscn`, the level to 50, and the spawn profile to what we already used for the spawners.

Playtest it by running the scene, dropping level scaling in-game to Disabled, and then fight the Terracooka that spawn. Since this is a wild encounter, their levels can be offset from the value we set, but it should be close to *Battle Level*.

The cave is somewhat sparse though, and is basically just a straight path to the exit. In [the next section](YourFirstCutscene), we'll try to make our first cutscene, the manual way, and cover a lot about this.
