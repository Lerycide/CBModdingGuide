---
id: your-first-cutscene
title: Your First Cutscene
layout: default
nav_order: 3
---

# Your First Cutscene

For this one we'll continue on with working on `CaveRoom.tscn` and this time add a cutscene. While there are some templates we can use, for educational purposes we'll rip the bandaid off for a little bit, to demonstrate what can be done by what's already available to us.

Here's the plan: once the player enters a rectangular region, an NPC will approach the player, have them say some things, let the player choose a dialogue option. One option will politely move the player away and end the cutscene but without finishing and removing it. The other option will result in the partner responding, and then battle, and the cutscene ends.

This one is somewhat complex, but it touches upon a lot about action nodes that it's worth learning about them now.

As I've mentioned when talking about making your first room, it's all about smoke and mirrors. The NPC itself does nothing; everything about the cutscene will be handled by the region itself.

First add  `HumanNPC.tscn` into the scene and customize as you see fit. We will not do much with this NPC, but just make sure the player can't interact with them normally as that would break the illusion.

Then add a `PlayerDetector.tscn` scene to the tree. Upon doing so, it will have a yellow warning symbol next to it in the scene tree; this detector requires a `CollisionShape` child node to function so let's add just that. In the Inspector, there is a *Shape* property that's empty. Make a new box shape, and adjust its size by dragging around the orange circles that appear. If you want them to be fixed along the grid, on the toolbar just above the viewport, select Transform > Configure Snap, and set Translate snap to 1, or if you want to be "pixel"-perfect, 0.125. Click Ok, then click on the magnet-looking icon tool two spots to to the left of this (it's called Use Snap). Click it again to disable snapping, but you can also hold Shift to achieve the same effect.

{: .highlight }

> If we want to move this one around, it's better to move `PlayerDetector` itself so that there won't be any offset issues by moving `CollisionShape` separately. If you have moved this instead, on the Inspector you can go to Transform and click the undo arrow for translation to revert it to (0, 0, 0).

Make this box shape wide enough and put the NPC in the middle. For this tutorial, I'll make it so that the player home warp is also contained within, meaning we have to engage with this cutscene if we want to go home. Make sure this is tall enough that the player can't skip this cutscene by landing straight into the warp.

![](assets/03-cutscene.png)

Also add in two `WarpTarget` nodes (we can also use `Position3D` nodes for this). Ideally keep this separate and be a child of the root node. Name one `PlayerCutsceneTarget` and the other `PartnerCutsceneTarget`. Place them outside of this region and make sure to put some space between the two.

Returning to `PlayerDetector`, add a `Cutscene` node as a child node. Order does not matter, but it should look something like this:

```
PlayerDetector
|_ CollisionShape
|_ Cutscene
```

This `Cutscene` node is a type of `Action` node, which is the bread and butter for cutscene behavior. `Cutscene` will run every single child node in consecutive order. But sometimes we will need to put actions as children of these children, which would then do whatever these is without clearing its own parent node. But we'll discuss these further another time.

In the inspector, we want to have a One Time Flag here so that this doesn't reactivate once we clear it. This flag will be included in the save file once it's finished, and it needs to be a unique name. Convention suggests that you prefix them with the mod's name, like `mod_name_flag_name`. In this example I'll call it `modguide_cutscene_example`. Don't check the *Always Succeed* property; we don't want this cutscene to proceed and automatically clear itself if certain conditions are not met.

Next, we want our NPC to approach the player. Add a `FollowAction` child node, and in the Inspector set *Always Succeed* to true so that the cutscene will proceed even if the NPC somehow fails to approach the player. Set *Min Distance* to a value of something like 4 so they have some distance from the player.

Add a `GetNode` and a `GetPlayer` node as child of this `FollowAction`, in this order. The tree should now look like this for the `Cutscene` node:

```
Cutscene
|_ FollowAction
   |_ GetNode
   |_ GetPlayer
```

The first child node tells this action who should be moving, and the second child node tells who should be followed/approached (in this case the player). View `GetNode` on the Inspector, and in the *Path* property click assign, then select the `HumanNPC` node.

{: .highlight }

> If you copy/paste any `GetNode` action nodes and then move them around, the path will start showing `../..` things, and this indicates that the path is broken since it operates on relative paths. So, assign this value again and manually navigate to the desired node.

If we playtest this scene, the NPC will approach the player character as soon as we touch the box shape for the `PlayerDetector`. To see the collision shapes when playtesting, go to Debug > Visible Collision Shapes and rerun the project. This, however, does not show up when running the mod on the actual game.

Next, we want this NPC to say something, so let's add a `MessageDialogAction` node as the second child of `Cutscene`. Over in the Inspector, in the *Messages* property we add in the text that this NPC will say. Again, smoke and mirrors, the NPC isn't actually "talking", if anything, it's the player detector "talking", and if you really think about it it's just a text box at the end of the day.

If you haven't yet, set up the [localization file](Localization) just to make this less of a pain later on when the inevitable dialogue rewrite happens.

Some other notable properties would be:

* Portrait: the character portrait that shows alongside this text box
* Audio: a "voice bark" or sound effect that plays alongside the first time the text box appears
* Type Sounds: the sound effect that plays per each character. Only used by Archangels, because this requires a resource file and the sfx played is randomized.
* Title: the name of the "speaker", which is optional.
* Style: the other options here are just for archangels and stuff.

If you want to write dialogue that addresses the player, use `{player}` in the string. This placeholder will be automatically replaced when running the game. Similarly, use `{partner}` to refer to the partner. As an example, I'll use the following text:

```
Sorry, {player}, {partner}, but I can't let you leave this place.
```

Now, we want the player to reply to this. Have one option that, when chosen, will advance the cutscene, while the other forces the player and partner to walk away from this region.

Add a `MenuDialogAction` node as child to the `MessageDialogAction`. We're doing it this way so that the text box still shows while we make our choice. The node structure should now look like this:

```
Cutscene
|_ FollowAction
   |_ GetNode
   |_ GetPlayer
|_ MessageDialogAction
   |_ MenuDialogAction
```

In the Inspector for `MenuDialogAction`, in the *Menu Options* property set one to insist on leaving and one to agree to stay. There are multiple ways to then implement what we want to do:

* Either fully branch out both options, nesting a bunch of child nodes upon child nodes. Generally avoid doing this especially when one of the options is a way to exit out of the cutscene early.
* Have one branch option "fail" the cutscene, so that we are kicked out of it yet the cutscene isn't automatically cleared yet. This is a lot cleaner and flattens the node structure to be more readable, but you have to be very careful about how you order options.

We'll be doing the second option here. By convention, the first option should always advance the cutscene, so we'll stick to this convention: make the "stay" option the second option. Add an `Action` node (I do not mean any action node) and a `Sequence` node as children of `MenuDialogAction`, in that order:

```
Cutscene
|_ FollowAction
   |_ GetNode
   |_ GetPlayer
|_ MessageDialogAction
   |_ MenuDialogAction
      |_ Action
      |_ Sequence
```

The first `Action` node is just filler and will run if we select the first option. The second child node, `Sequence`, will run if we select the second option. Next, we want both the player and partner to walk out for choosing the second option, at the same time. Add a `Parallel` node as child to `Sequence`, and then add two child `FollowAction` nodes. For the first `FollowAction` node, add a `GetPlayer` and `GetNode` node as children nodes, in that order. Then on the second `FollowAction` node, add a `GetPartner` and `GetNode` node as children nodes to it, in that order.

We should get something like this:

```
Sequence
|_ Parallel
   |_ FollowAction
      |_ GetPlayer
      |_ GetNode
   |_ FollowAction2
      |_ Partner
      |_ GetNode
```

Set both `FollowAction` nodes to always succeed and check both *Can Jump* and *Can Fall* just in case. For the first `GetNode` node, select the path to `PlayerCutsceneTarget` and the other to `PartnerCutsceneTarget`. The first `FollowAction` node instructs the player to approach `PlayerCutsceneTarget` (since it has a *Min Distance of 0* by default), and the second the partner to approach `PartnerCutsceneTarget`. Test this out to make sure it works.

You may have noticed that the cutscene will proceed along regardless of which option we choose, and we don't want that for the second option. So, add a `Failer` node and make sure it the second child node of `Sequence` so it looks like this:

```
Sequence
|_ Parallel
   |_ FollowAction
      |_ GetPlayer
      |_ GetNode
   |_ FollowAction2
      |_ Partner
      |_ GetNode
|_ Failer
```

This should result in the cutscene ending once both player and partner go to the specified warp targets.

Now, let's go back to the `Cutscene` node. In the Scene dock, we can collapse the child nodes since we don't really need to mess with them. Add a `MessageDialogAction` as a child node to `Cutscene`, and add some dialogue. Then test this to make sure that choosing the second option won't show this new dialogue, and that we can reapproach the player detector and retrigger the cutscene, while choosing the first option shows the new dialogue.

And now, we want the partner to reply. Problem is, we don't know which partner is currently active, so we have to manually check all cases. So, add a `CheckConditionAction` child node, and add to this node a `MessageDialogAction` child node. Duplicate `CheckConditionAction` 6 times by clicking on it and using `Ctrl + D`. Our node structure should look like this:

```
Cutscene
|_ > Follow Action
|_ > MessageDialogAction
|_ > MessageDialogAction2
|_ CheckConditionAction
   |_ MessageDialogAction
|_ CheckConditionAction2
   |_ MessageDialogAction
|_ CheckConditionAction3
   |_ MessageDialogAction
|_ CheckConditionAction4
   |_ MessageDialogAction
|_ CheckConditionAction5
   |_ MessageDialogAction
|_ CheckConditionAction6
   |_ MessageDialogAction
|_ CheckConditionAction7
   |_ MessageDialogAction
```

This is getting out of hand now, so let's rename these `CheckConditionAction` nodes for clarity. The most transparent name choice would be `IsPartnerKayleigh`, `IsPartnerMeredith`, etc. For each one, in the Inspector, check *Always Succeed* so the cutscene continues on if it does not match the current partner. Set *Require Partner ID* to the partner internal names: `kayleigh`, `meredith`, `felix`, `viola`, `eugene`, `dog`, and `sunny`.

For each child `MessageDialogAction`, set the *Portrait* to the appropriate one corresponding to each partner (search for their internal names in the FileSystem dock to help with this), the *Title* to `KAYLEIGH_NAME`, `MEREDITH_NAME`, `FELIX_NAME`, `VIOLA_NAME`, `EUGENE_NAME`, `DOG_NAME`, or `SUNNY_NAME`, and then add audio and optionally the sfx. Yes this is a lot, but now that we did this we can just copy all of this over for future projects.

{: .highlight }

>You can also just copy a pre-built example, but it is a rite of passage at this point to experience the suffering from doing this manually the first time.

Now, let's immediately start battle after this. Add a `BattleAction` as a child of `Cutscene`. In the Inspector, set *Result on Player Win* as Success and *Result on Player Loss* and *Result On Flee* as Failure. Also check *Disable Fleeing*.

For this `BattleAction` node, we need to add an `EncounterConfig` child node, at least one `CharacterConfig` grandchild node, and at least oe `TapeConfig` great-grandchild node. Here is a minimum example:

```
BattleAction
|_ EncounterConfig
   |_ CharacterConfig
      |_ TapeConfig
```

This will result in a battle with one "form", though since this is a human NPC we need to make sure they're actually a human.

For `EncounterConfig`, in the Inspector add a *Unique ID*, which should be prefixed with the mod internal name, like `mod_name_cave_room_battler`. Note that the flag for beating this is named `encounter_` + the unique ID. Then, disable *Can Flee*. If you want to customize the battle background, modify *Background Override*, same as what we did for the spawn profile in the last section. We can also add our own loot table if we want to, but leaving *Loot Table Override* blank will use the default one.

For `CharacterConfig`, in the Inspector set the character name, *Level Scale Override Key* to `npc` (120 base Max HP) or `npc_boss` (240 base Max HP), and *Base Character* to `generic_npc.tres`. For *Character Sfx* we can choose from a set of options under `res://data/character_sfx`, preferably from the generic npc sfx files, but we can also leave it blank. Set *Character Kind* to human so that this NPC transforms into the tape.

There is an option to *Randomize Human Sprite* which randomizes sfx and appearance, but we don't want that since this NPC should look like the one we see in the Overworld. To do that, for *Copy Human Sprite* click Assign and navigate to the `HumanNPC` node in the scene. If we want to add another character, we can add another `CharacterConfig` and set it to randomize human sprite.

For `TapeConfig`, assign a *Form*, which is the species resource file, like `wyrmaw.tres`. If we leave *Moves Override* as empty, this tape will have the same moveset as a wild Wyrmaw tape, with no attributes in any of them. We can add moves to it as we see fit, by dragging into the array the resource files for the moves. Be aware, however, that the game does not check for compatibility, and the tapes are not limited to 16 slots.

Some moves have unusual names, such as `hp_absorb` for Life Absorb, `resistance_lightning` for Grounded, and so on.

{: .highlight }

> Make sure you're adding in the move resource file and not the vfx file of the same name. This is a common cause of crashes when playtesting.

Feel free to playtest this fight, or use the debug command `win_battle` to win the battle. Upon winning, the NPC is still standing. We have two ways we can approach this:

* Give the NPC a default behavior, like the built-in `DialogueNPCBehavior.tscn` and, since we can assume the player can only interact with this NPC upon defeat, just give dialogue as if the player already won.
* Have the NPC disappear on us.

Let's carry on with the second option. Now, because the cutscene won't look right if we immediately try to remove our NPC, we have to do some layering.

After battle, the screen will fade to black, then unfade. We want to hold that for a bit, so add a `TransitionAction` node as a child to `Cutscene`. Then, in the Inspector, set *Transition* to In. Add to this a child `RemoveActionNode`, which will remove something in this scene and do so with a screen effect. We don't want that, since we're already in the middle of a black screen wading to fade out. So, in the Inspector, set *Animation* to None. Finally, we need to tell this node which node to remove, and we want to remove the NPC, so add to this a `GetNode` child node. We should have something like this:

```
TransitionAction
|_ RemoveNodeAction
   |_ GetNode
```

As before, for `GetNode` assign the *Path* to the human NPC node in the scene. When we run this scene, the NPC would disappear once we fade back in.

## ActionValues, Pawns and Blackboards

This wraps up our first proper cutscene, but there are a few things I want to discuss here. So I'll briefly cover them here more for completeness sake.

`GetPlayer`, `GetPartner`, and `GetNode` are all types of `ActionValue` nodes: action nodes that take in a value and stores data across the actions. One more type of this is `GetPawn`, which retrieves the parent of the topmost action node. As an example, suppose we have an NPC with the following:

```
HumanNPC
|_ InteractionBehavior
   |_ FollowAction
      |_ GetPawn
      |_ GetPlayer
```

(note that the topmost action node has to be renamed to `InteractionBehavior`). Now, `GetPawn` will retrieve the pawn, which in this case is `HumanNPC` because it is the parent of the topmost action node (`InteractionBehavior`). We don't need to set any value, so this is convenient if we want the pawn to do something like move. But in what we did earlier, the `Cutscene` node is a child of `PlayerDetector`, so using `GetPawn` there will give `PlayerDetector`. But we want the NPC node to move, so we had to use `GetNode`.

Lastly, there is a concept of a blackboard, sometimes shortened to `bb`. A blackboard is just a dictionary that is shared by all nodes that have the same topmost node. Dictionaries are mutable in Godot, which means if one node changes this blackboard, all other nodes will get the updated value automatically. As an example, suppose we have the following:

```
Cutscene
|_ MenuDialogAction
   |_ SetBlackboardValues
   |_ SetBlackboardValues
|_ Sequence
   |_ MessageDialogAction
   |_ MessageDialogAction2
```

The `SetBlackboardValues` node will add information to this blackboard, and any node that belongs in this structure, such as `MessageDialogAction` under `Sequence`, can use this value and, say, write custom dialog that acknowledges the choice we made, or something similar.

This is getting complicated though, but blackboard can be very useful when building more complex cutscenes.
