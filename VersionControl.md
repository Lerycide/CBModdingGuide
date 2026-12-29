---
title: Version Control for Beginners
layout: default
parent: Miscellaneous
---

# Version Control for Beginners

Version control is incredibly useful to have, because if you make a change to a file and want to revert it back, you always have the option to do so.  Even rollback to a much earlier state if something goes wrong.

It is also feels really complicated if you've never done this sort of thing before, but once you get used to it it's a huge lifesaver. So I'll show you how to set up version control even if you don't know what you're doing.

{: .highlight }

> If you're on Linux or are already familiar with version control systems, feel free to skip this one. This is intended for the absolute beginners who would otherwise not touch this stuff.

## Overview

There are multiple types of version control systems, the most popular of which is Git. We'll also need a repository to host our mod's files, and there are a couple available options, but we'll stick to GitHub because its proprietary tool, Github Desktop, allows us to use Git through a GUI instead of typing them in on a console.

First things first, we need to make a [GitHub](https://github.com/) account. It's free and we're not touching anything to do with Copilot AI anyway. You'll need to pick a username and a password, just the usual stuff. Once that's done, download and install [GitHub Desktop](https://github.com/apps/desktop) which is available for Windows or macOS. 

Upon opening this software, we'll want to create add a repository from our local drive. We're doing it this way to make sure the files Git needed are in the correct folder and not one folder up, so that we can have multiple mods on the same project and not have to worry about dealing with them in Git. However, the price for doing so is that we have to remember the mod folder's name.

 Upon doing so, we'll have to sign in to our GitHub account, which we conveniently just made, and it will open a browser tab asking us to authorize this device. Just do all of that to proceed along. Then, it will give us a warning:

> This directory does not appear to be a Git repository. Would you like to create a repository here instead?

Click the highlighted text (create a repository), which will open a new popup menu. Come up with the repository's name and description. We can always change it later if needed. For local path, navigate to our mod folder. Not the `mods` folder, because we want one repository per project. For Git ignore, set it to Godot. This will ignore all `.import` files generated whenever Godot imports a new file. Optionally, pick a license, typically MIT License, and create the repository.

{: .highlight }

> This is also why we want to avoid making changes to project files in general: it will become unmanageable when working with version control systems, and we can't just upload an exact replica of vanilla files. This is why if we want to make changes to these files, we make a copy of it in our mod folder, make changes there, and figure out code to inject these changes only when the game is running.

 We should be greeted with the following:

![](assets/misc-repo.png)

Click Publish repository at the top middle portion of the screen. And now we're set up.

## Committing Changes

Whenever we make changes to anything within this folder, on the left side of the screen, under Changes, there will be a list of file changes, and an associated icon. Green means it's a new file, yellow means the file was changed, and Red means the file was renamed or deleted. Now, we need to push commits to our repository, meaning we will save only the changes to these files. This allows us to revert these changes if we want to.

Select the files that we want to push, typically only select a few at a time that are related edits. Write a brief summary describing what was changed. This summary is mainly helpful for us in the future when reviewing what we changed at this particular commit. Typically describe it as an action, such as: `fixed typo` or `added new NPC` or something similar. If it's too long, the description is generally there to be more detailed about specifics. The, click Commit to main.

Once done, we still need to actually push them to the repository on stored on GitHub's servers, so click Push origin.

{: .highlight }

> Do as I say, not as I do: do this frequently, so that you won't run into issues where you want to revert back to something that was never pushed to the origin. Git only saves changes in a file, so it's not particularly problematic to have lots of commits.

## Fetching Changes

When fetching changes from the repository on GitHub's server to our own local copy, just press the Fetch from Origin button, then Pull origin (in the event there are commits elsewhere like from another device). Make sure to do this before committing, because this will result in conflicts and we have to resolve them by deciding which to keep (or merge both changes).

## Reverting Changes

In the event that we want to revert back to an earlier version, on the left panel click History. It should show a list of all commits made for this repository. Then, pick any entry here; it should then show which files were changed. Right-click this commit, then choose Reset to commit.

## Cloning Repositories

Suppose that we have to move to a new device and continue working on our mod (assuming, of course, that this new device already has a decompiled copy of Cassette Beasts). Before doing so, make sure that this decompiled project folder has a `mods` folder and inside it an empty mod folder with the same name as our repository's mod folder; if we don't do this, links may break when we open the project in Godot.

Go to File > Clone local repository, choose the repository, and set local path to this empty mod folder.

---

These are just the very basics, and indeed there are so many more things we can do even just by sticking to GitHub Desktop, but once you get comfortable with using version control it's going to pay off especially for larger projects.

