---
id: localization
title: Localization
layout: default
parent: Miscellaneous
---

# Localization

Even if we're only going to be working in one language, it's best to write the mod expecting it to be localized. Even though this adds extra work for us, it makes it easier to update text if we change our mind later down the line.

It is generally not advisable to directly type in text in the Inspector when handling dialogues and the like, because it becomes tedious trying to track down a specific line of dialogue if we want to change it later. So instead let's make a separate `.csv` file for localization and store all the text there instead.

{: .highlight }

> I would suggest using LibreOffice Calc for this over Microsoft Excel, because Excel really thinks it's special and uses its own formatting for CSV files that can cause issues regarding importing.

In the mod folder, create a new `.csv` file called `translations.csv` or whatever you want to call it. It just needs to have two columns, with the first row being `keys` and the second row being `en`. Then, on subsequent rows, the left column will be the key uniquely identifying a given string of text: this is what we put in the inspector or wherever else we need the text to appear in-game. Typically keys are in uppercase with no spaces, and prefixed with the mod's name so as to avoid conflicts with other mods. The right column (under `en`) will then be the actual text in English. As an example, after doing your first room, the table may look like this:

| keys               | en                     |
| ------------------ | ---------------------- |
| MODGUIDE_NPC_GIFT1 | You want an Upgrape?   |
| MODGUIDE_NPC_GIFT2 | One per customer only. |

Save the `.csv` file and wait for Godot to read it. Once done, it should generate a `.en.translation` file automatically. Now view  `metadata.tres` in the Inspector, add drag it into the *Translations* property so that the new translation files will be included.

If you (or another contributor) wants to support more languages, just add more columns. The locale code helps identify what language this is for; in our example `en` is the locale code corresponding to English. The following locale codes are supported by Cassette Beasts:

| Locale                                         | Code  |
| ---------------------------------------------- | ----- |
| German (Germany)                               | de    |
| English                                        | en    |
| Esperanto (Dummy Text, not actually supported) | eo    |
| Spanish (Spain)                                | es_ES |
| Spanish (Mexico)                               | es_MX |
| French (France)                                | fr_FR |
| Italian (Italy)                                | it_IT |
| Japanese (Japan)                               | ja_JP |
| Korean                                         | ko_KR |
| Portuguese (Brazil)                            | pt_BR |
| Chinese (China)                                | zh_CN |

