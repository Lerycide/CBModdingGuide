---
id: your-first-room
title: Your First Room
layout: default
nav_order: 1
---

# Your First Room

Welcome to modding. For the rest of this guide we will be using one of the template mods from the modding jam. How it works is: in the player's home, there is a spherical crystal thing that, when interacted, will allow you to warp into a new location. But we'll get to that later in this guide.

Here are some good tips to keep in mind.

* Take advantage of already existing assets or templates, as that's less work for us.
* Game development is all about smokes and mirrors, on giving the illusion of something happening even though that's not how they actually work behind the scenes.

With that out of the way, let's try to make a simple interior room, just to learn the basics. It won't be that fancy, but it will cover several concepts at once so it's worth at least following through this guide. For this, we'll learn about the following:

* Setting up a new room from premade templates
* Using the GridMap
* Adding in decorative objects
* Adding interactable elements
* Adding NPCs
* Setting up warps
* Exporting the mod (optional)

While we could create our new map from scratch, it's far more economical to instead grab some scenes that already exist in the game and work from there. I would recommend using the following as starting points:

* `BasicHouseTemplate.tscn`  for interiors (which we'll be using for this section),
* `BaseGenericCave1.tscn` or `BaseGenericCave2.tscn` for caves,
* `BasePlatform.tscn` for Archangel Station Platform B.

To follow along, on the file system dock search for `BasicHouseTemplate.tscn`. Right click > Duplicate, rename it to something new (like `InteriorRoom`, and select Duplicate. Clear the search bar, locate the new scene we just created, and move it to our mod folder (right click > Move to).

{: .highlight }

> If possible, use scene inheritance instead of duplicating. To do so, instead of duplicating, choose New Inherited Scene, and save this new scene in our mod folder. This results in drastically lower file sizes and is more in-line with the modding guidelines since we're only adding in new things that are necessary. However, the disadvantage is we can't delete already existing nodes or reorder the node structure.

Open the new `InteriorRoom` scene, and double-check that this one is in our mod folder. We should be greeted by the following in the main screen / viewport:

![](assets\02-interiorview.png)

{: .highlight } 

> You can get more space to view on the main screen by hiding the bottom panel. Do this by clicking on the currently highlighted tab at the very bottom.

Over on the Scene dock, we can see the scene structure. Here's an overview of the concept of [nodes and scenes](https://docs.godotengine.org/en/3.5/getting_started/introduction/first_look_at_the_editor.html), but to summarize, the topmost node is called the root. Here's a simplified scene structure based on our current scene:

```
BasicHouseTemplate
|_ DirectionalLight
|_ EntranceWarp
   |_ PlayerTarget
   |_ PartnerTarget
```

`DirectionalLight` is a child of `BasicHouseTemplate`. `BasicHouseTemplate` is the parent of `DirectionalLight`. `DirectionalLight` and `EntranceWarp` are siblings of each other. `EntranceWarp` has two children nodes, `PlayerTarget` and `PartnerTarget`, while its parent node is `BasicHouseTemplate`. As the root, `BasicHouseTemplate` has no parent node.

To avoid confusion, let's rename the root scene. Right click the `BasicHouseTemplate` node and rename it to `InteriorRoom`. Alternatively, select this node and press F2 to rename it.

Let's make a very simple change to the grid map for now. Select the node named `GridMap2` (I don't know why it's named like that), and there should be a new dock that appears next to the inspector:

<img src="assets\02-gridmapdock.png"/>

If you need a review of the shortcuts, in the toolbar above the main scene select `Grid Map` and you'll see a dropdown list with the shortcuts. I'll list the most important ones:

* Left click: Place down "tile"
* Right click: Clear "tile"
* Q: Increase current floor by 1 (move up if editing along Y axis)
* E: Decrease current floor by 1 (move down if editing along Y axis)
* X: Edit along Y axis
* S: rotate along the Y axis
* W: reset orientation

Let's change the interior floor to something a bit different. In this dock, select one that looks like a floor tile, move to Floor 0, and replace the floor tiles.

{: .highlight } 

> We can also select a rectangular region to do this quickly. Hold down shift, and drag to cover the entire floor (note that floor tiles are at the very top of the selected region), then press Ctrl + F to fill the whole region with that tile.

Once done, press Escape so we don't accidentally place random tiles where we don't want.

{: .highlight } 

> If you're feeling adventurous with messing with GridMaps and decide to expand the house, make sure to delete the following nodes under `StaticBody`: `WallN`, `WallE`, and `WallW`. They're invisible walls and are mostly not necessary, since the grid map automatically provides collision for the most part.

Our interior looks a bit barren at the moment, so let's do something about the furnishing. On the scene dock, click the + icon to add a new node, and choose Spatial. Rename this new node to `Props`. This is not necessary but it helps to be organized now.

In the file system dock, search for `interior_props` and clear the search; alternatively, navigate to

``` 
world > objects > interior_props
```

and select a scene to add, like `InteriorLowTable.tscn`. Drag this to the `Props` node in the scene dock to add that scene. Select this new scene and move it around to where you want. Make sure that in the toolbar above the main screen, Select Mode is enabled. To keep it aligned with the grid, hold down Ctrl when moving or rotating them around.

Let's add in a book on top of this table that the player can interact with. In the file system dock, search for `OpenBook.tscn` and add it into the scene. Align it so that it's on top of the table; it may not be aligned properly with the grid so we'll have to adjust it manually.

This `OpenBook` scene is already set up for adding interactions, so let's add in a new child node. Select `OpenBook`, add in a new `Cutscene` node as child, either by clicking + while it's selected, or by right clicking and selecting Add Child Node, or using the shortcut `Ctrl + A`.

**Very important:** Rename it to `InteractionBehavior`, as it will not work if it has the wrong node name. Add a new `MessageDialogAction` node as child to this. The hierarchy for `OpenBook` should look like this:

```
OpenBook
|_ InteractionBehavior
   |_ MessageDialogAction
```

Select the `MessageDialogAction` node, and in the inspector, on the `messages` property add a new message by clicking on the `Array` to its right, increasing the size, and adding in some text. At this point we're not worrying about translation strings yet, so just put in whatever message you want.

For now let's try out our scene and see if the book interaction works. Press F6 or click the Play Scene icon at the top right to play the current scene.

![](assets\02-runscene.png)

Now let's add in a human NPC. Search for `HumanNPC.tscn` in the file system dock and drag them onto the scene. Upon doing so the output may start printing a bunch of errors, but you can ignore these cries for help. Over on the inspector for this node, there are a bunch of properties we can set, but the most important one for now is `initial_direction`, the direction the NPC will be facing. This does not update in the editor and only shows in-game, so try changing the direction and running the scene to see the direction take effect in-game.

Let's change up our NPC's appearance. over in the inspector, under World Human Layers, expand the Human Part Names and change the components to your liking. We can also change the colors of each individual component under Human Colors, but they won't update in the editor so let's leave it as is for now.

{: .highlight } 

> Check the NPCs page to learn more about tinkering with NPCs, as I made a script you can add in to make it so the colors update in real time in the editor.

Time to make this NPC do something. Since we're just learning the basics for now, we'll use a built-in template to achieve this. While doing so limits what we can do, using them helps a lot with streamlining NPCs who don't need complex behavior. So, for this guide, let's make this NPC give an item when we talk to them. In the file system dock, search for `MerchantNPCBehavior.tscn` and add it into the scene as a child of this NPC node. Notice how, upon placing, this node is already named `InteractionBehavior`. Over on the inspector, set a unique ID so that this NPC will only give this item the first time we interact with them. A suggested format would be based on your mod's id and an identifier that you can easily understand, like `modname_interior_room_gift_npc`.

Set the dialogue, and pick the appropriate item to give. By default, it's set to Pulp, but we can change it to something else, like an Upgrape, which we can do by searching for `upgrape.tres` in the file system dock, and dragging this onto the item property over the default `pulp.tres` one. The after dialogue is the message the NPC says after they've given us an item.

Now let's set up some warps. For this one, find `BaseGenericCave1.tscn`, duplicate it, and move the duplicated scene into our mod folder. Rename this to something like `CaveRoom`.

This will be our second room, which we'll decorate in the next guide. For now, return to `InteriorRoom`. We already have a built-in warp in the scene called `EntranceWarp`, so let's take advantage of that.

Over on the inspector, there are three properties: Warp Target Scene, Warp Target Name, and Warp Target Chunk. For Warp Target Scene, we want to put in the file path to the `InteriorRoom`, either by clicking the folder icon to the right, or by searching for it in the file system dock and copying the path and pasting it in. Warp Target Name is the name of the `WarpTarget` in the target scene where the player and partner will appear in upon entry. This is optional but it helps sell the illusion of going through doors or corridors, as otherwise it will put the player and partner somewhere in the scene. Set it to `EntranceWarp` since there's already a warp target with that name in `CaveRoom`, to make it look like exiting this house leads to the cave. If we want to, we can change the size `x`, `y`, and `z` values to resize this region. Note that one grid map tile is 2 units wide.

{: .highlight } 

> If you rename any files, make sure to double-check that the warps lead to the right location, as the warp paths can fail to update automatically.

If we then play the `InteriorRoom` scene, the warp brings us to `CaveRoom`. Let's now add in a way from `CaveRoom` to `InteriorRoom`, and from `CaveRoom` back to the player's home, so do the same thing. This time, use the path for the `InteriorRoom`; the Warp Target Name is conveniently the same.

The last thing we need is a way to return back to the player's room, so we're not trapped in this pocket dimension. While in the `CaveRoom` scene, duplicate the `EntranceWarp` node and rename it to something like `PlayerHomeWarp`. The arrow points in the direction you will face when you use the warp. For convenience, set the Fill Black property on.

Set up the warp target scene path to the player home scene, which is `res://world/maps/interiors/PlayerHome.tscn`. Leave it blank since we're supposed to return somewhere in the middle of the room and not via the door, just so we can find it easily later.

Optionally, we can also add in two `WarpTarget` nodes as child nodes to `PlayerHomeWarp`. Rename them `PlayerTarget` and `PartnerTarget` respectively. The scene structure for this node should like this:

```
PlayerHomeWarp
|_ PlayerTarget
|_ PartnerTarget
```

You can look at `InteriorRoom` as an example of this.

Finally, we want to set up the warp to move from the player room to `InteriorRoom`. View the mod's `metadata.tres` in the inspector. Under Warp Target Scene, fill in the file path to `InteriorRoom`, and for Warp Target Name use `EntranceWarp`. 

Now that the loop is complete, we can test it out by going to the player home scene. Interact with the orb thing that appears. If it doesn't show up, walk out of the player home and then back in.

Congratulations, you just finished your very first room! Head on over to [the next section](YourSecondRoom) and we'll do something about that very blank `CaveRoom` we just made.

### Exporting the mod (optional)

Let's try exporting what we made and seeing it run in the actual game. 

View the mod's metadata in the inspector. In the modified files property, add in the player's home. As before, the fastest way is to search for `PlayerHome.tscn` and copying and pasting the path. This tells the exporter to include this scene and overwrite the default scene when loading the mod.

Now, let's go ahead and export the mod.  Go to Project > Tools > Export mod, and a new pop-up will appear asking you to choose the mod's `metadata.tres` file. Afterwards, it will ask for you to choose where you want to export the mod, which is a `.pck` file. Once done, [follow this guide to install the mod manually](https://wiki.cassettebeasts.com/wiki/Modding:Mod_User_Guide#Manual_Mod_Installation_.28Epic_Games_Store.2C_Microsoft_Store.29) and check it out in game.

