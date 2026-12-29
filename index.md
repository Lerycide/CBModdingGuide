---
title: Introduction
layout: home
layout: default
nav_order: 0
---

# Cassette Beasts Modding Guide

This guide is mainly catered towards creating new content (specifically adding new maps/areas/rooms to explore) along with some extra things you can add to them, though some of the concepts discussed here can also carry over to general modding principles. In particular, this is catered towards guiding newer modders towards the unofficial modding jam that I host. We'll limit the scope of this guide mainly to focus on foundations and ideas rather than getting lost in the details regarding implementation. No coding knowledge is required to follow along.

Make sure to have everything set up first. Check the [guide from the Cassette Beasts wiki](https://wiki.cassettebeasts.com/wiki/Modding:Mod_Developer_Guide#Creating_your_mods) on how to do so. Now, because we're adding new content to the game, we need a way to get to said new content. Here are a couple ways to do so:

* **Recommended**: The modding jam uses a template folder that already has the warps set up, so download it and use it as a base.
* Mod Utils has a hub area through the [Mod Club Station](https://github.com/Yukitty/CassetteBeasts-modutils/wiki/Mod-Club-Station). This requires adding mod utils in the project folder, which you can get through [here](https://github.com/Yukitty/CassetteBeasts-modutils/wiki/Getting-started). Note that you'll have to do some coding to set up your mod to support this.
  * If you need help navigating GitHub, here's a direct link [to the releases](https://github.com/Yukitty/CassetteBeasts-modutils/releases). In the latest release version, download the `Source code (zip)` by clicking that option.
  * There aren't that many mods that use this as of writing. I'll one day get to writing about this.
* If you want to add in an entrance to the new content in an already-existing location (like the Overworld or some random cave), you can start from scratch.

For the first few guides we'll be following option 1 just because it reduces the number of dependencies needed, plus it's already set up. In the decompiled project directory, make a new folder called `mods`.

Next, head to [this link](https://drive.google.com/drive/folders/1zhmu8fOmISu9nEhs7ZjBx4qBcuObK1Ds?usp=sharing) and download `Template.zip`, then extract the contents. DO NOT rename this folder yet. Move the folder named `modjam_modguide` inside the `mods` folder we made earlier. 

If you're new to Godot, look at [this guide from the documentation](https://docs.godotengine.org/en/3.5/getting_started/introduction/first_look_at_the_editor.html) to familiarize yourself with the editor. I'll be using terminology introduced there, so make sure you read through it to follow along.

Open Godot and open the decompiled project folder. It will take a while to load, so leave it untouched for a bit. Once it's done you should see the splash screen of Bytten Studio. Look at the FileSystem dock (usually at the left panel) and make sure the mod folder structure is set up correctly:

* Under the root directory (`res://`), there should be a `mods` folder.
* Inside this `mods` folder should be a folder named `modjam_modguide`, and
  * Inside your mod folder there should be a mod metadata file, `metadata.tres` as well as its script file, `mod.gd`. There should also be another folder in it called `scene_injector`.

Since we'll be focusing on adding new things into the game rather than editing already-existing files, any new thing we add in has to be put somewhere inside our mod folder; otherwise it won't be exported along with the mod.

{: .highlight }

>Optionally, you might want to keep save files separated, especially since opening any save file via the editor will mark it as cheated.  Go to Project > Project Settings > General > Config and set *Custom User Dir Name* to something. The game will now read save files from that folder, so you can copy over save files as necessary. Check the following link [from the wiki](https://wiki.cassettebeasts.com/wiki/Modding:Mod_User_Guide#Backing_up_save_files) regarding finding where the save files are stored.

Now that everything is set up, we can start off with adding new content. In [the next section](YourFirstRoom) we'll walk you through creating your very first new map/room/area.
