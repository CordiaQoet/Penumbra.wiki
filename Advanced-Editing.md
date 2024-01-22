WIP

## Introduction<br/>
This set of tabs is mostly used for mod authoring, you should fine everything you'd need to make or edit most mods.
Most items have tooltips for more details about what they do.

The tabs "File Redirections", "Meta Manipulations", "File Swaps" and "Import from Screen" have a header allowing one to switch between the different options of the mod.<br/>
![](image/advanced-editing-header.png)<br/>
From left to right:
- Select the default option.
- Refresh the options if you manually edited the json.
- Dropdown to select the option you're currently editing.

## File Redirections<br/>
In this tab, you can tell what game file your mod will replace.<br/>
**⚠ All files need to be put in a subfolder into the mod folder to show here.**

See that [section](Modpacking#little-explanation-about-game-paths) for a game path explanation.

![](image/advanced-editing-redirects.png)<br/>
- The two first items are if your mod folder structure is respecting the game path logic, the number is the amount of folder the "Add paths" will use for the selected files.
- Remove paths will remove path for the selected files.
- Delete selected files is self explanatory, remove the file from your disk.<br/>
**⚠ If you delete a file than have a redirection set, the redirection will not be removed and the tab [Missing files](#Missing-Files) will show up.**
- Apply changes for the current option and save them to the json.
- Reload files if you manually added new files into your mod folder.
- The text input box is for filtering the files shown, and the last buttons are for quick selection shortcut.

![](image/advanced-editing-redirects2.png)<br/>

You can have a file with multiple redirection **but not have multiple files with the same redirection.** See the [Missing files tab](#Missing-Files) if Penumbra doesn't allow you to set a path even though you can't see another file with the game path you're trying to use.<br/>
You can hover the "used x time(s)" on the right to know in which option(s) that file is used.

## Meta Manipulations<br/>
![](image/advanced-editing-meta.png)<br/>
- Apply changes for the current option and save them to the json.
- Revert the current changes.
- Add from Clipboard to add any manipulations you have copied before (if any).
- Same as before, except than remove all manipulations not present in your clipboard (if your clipboard have at least one valid manipulation).
- Store all manipulations for that option to your clipboard.
- Write as a Textools file (.meta).

All sections work on the same idea: select what will be affected, then stage the edit with the "+" icon. That will add a new line than you can now edit.

### Equipment Paremater Edits (EQP)<br/>
![](image/advanced-editing-meta-eqp.png)<br/>
Used for various visibility interaction between piece of gear.<br/>
Set the ID of the item and slot, hover each boxes to know what they do.

### Racial Model Edits (EQDP)<br/>
![](image/advanced-editing-meta-eqdp.png)<br/>
Used to tell the game if it needs to use a dedicated model and/or material for a given race/gender.<br/>
Set the ID of the item, race, gender and the slot.<br/>
Male Midlander should be always ticked.<br/>
If the box is unticked:<br/>
- For male races other than Midlander, the game will use the midlander model/material.
- For female races, the game will use the female midlander model/material, unless female midlander is disabled then will use the male midlander model/material.

### Variant Edits (IMC)<br/>
![](image/advanced-editing-meta-imc.png)<br/>

### Extra Skeleton Parematers (EST)<br/>
![](image/advanced-editing-meta-est.png)<br/>

### Visor/Gimmick Edits (GMP)<br/>
![](image/advanced-editing-meta-gmp.png)<br/>

### Racial Scaling Edits (RSP)<br/>
![](image/advanced-editing-meta-rsp.png)<br/>

## File Swaps<br/>
![](image/advanced-editing-file-swaps.png)<br/>

## Merge Mods<br/>
![](image/advanced-editing-merge.png)<br/>

## Duplicates<br/>
![](image/advanced-editing-duplicate.png)<br/>

## Material Reassignment<br/>
![](image/advanced-editing-material-reassignment.png)<br/>

## Import from Screen<br/>
![](image/advanced-editing-import-from-screen.png)<br/>

## [Models](Model-IO)<br/>

## Materials<br/>
WIP

## Textures<br/>
WIP

## Shaders<br/>
WIP

## Item Swap<br/>
![](image/advanced-editing-item-swaps.png)<br/>

## Missing Files<br/>