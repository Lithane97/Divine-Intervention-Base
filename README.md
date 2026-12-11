# Divine Intervention Cheat Menu

About
-----
Divine Intervention adds a cheat menu and character interactions to Crusader Kings III. Edit characters, manage titles, change cultures and faiths, create artifacts, or apply changes to a group of pinned characters. This repository contains the playable base mod. Compatibility patches can extend it for other mods.

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2986538297) · [Feature inventory](FEATURE_INVENTORY.md) · [Contributor guide](CONTRIBUTING.md)

Getting started
---------------

1. Enable **Divine Intervention Cheat Menu** in your launcher playset. Check [descriptor.mod](descriptor.mod) for the supported game version.
2. Load a game and click the gold hand button on the right side of the HUD. If the button is hidden, close other windows and leave the pause menu.
3. For character actions, right-click your character and choose **(DI) Interactions On**. Use **(DI) Pin Characters for Edit** to build a roster.
4. Open **Pinned Characters**, check the characters you want to edit, then click **Edit Selection**. The Character Editor opens in **List** mode. Check the count before applying a change. Filters can hide checked characters.

**Player** edits your character. **Pinned** edits the entire living roster. **List** edits only checked characters. The [Pinned Characters guide](FEATURE_INVENTORY.md#4-gui-pinned-characters) explains selection, filters, and what happens when you switch characters.

Installation
------------
Subscribe on the Steam Workshop or follow the manual steps for a clone or release ZIP. Enable only one copy of the base mod in a playset.

Manual install
- Locate your CK3 mods folder:
  - Windows: %USERPROFILE%\Documents\Paradox Interactive\Crusader Kings III\mod
  - Linux: ~/.local/share/Paradox Interactive/Crusader Kings III/mod
  - macOS: ~/Documents/Paradox Interactive/Crusader Kings III/mod
- Extract the ZIP (or use your clone). Place the folder that directly contains `descriptor.mod` inside the CK3 `mod` folder. You can rename this extracted folder to `Divine-Intervention`.
- Copy `descriptor.mod` from that exact download into the CK3 `mod` folder and rename the copy to `Divine-Intervention.mod`. Keep the original `descriptor.mod` inside the extracted folder.
- Open the external `Divine-Intervention.mod` in a text editor. Add a `path` line, or replace the existing one, to match the extracted folder name exactly. For a folder named `Divine-Intervention`, use `path="mod/Divine-Intervention"`. If you keep the mod elsewhere, use its absolute folder path. Save the copy with the `.mod` extension.
- Start the Paradox Launcher, add the mod to your intended playset, and select that playset before launching the game.

Troubleshooting
- If changes are not visible after editing files, fully exit CK3 and the Paradox Launcher, then relaunch.
- Make sure the folder name and `.mod` descriptor path match exactly.
- Confirm the mod is enabled in the playset you selected in the Paradox Launcher.
- If a dependent sub-mod is failing to show changes, ensure this base mod appears earlier/higher in the playset load order and the sub-mod appears later/lower.

License and Contact
- No formal licence file is included in this repository. The mod is published for use with Crusader Kings III under the terms and allowances provided by Paradox Interactive to the modding community; consult Paradox Interactive's EULA and modding policies if you need explicit legal guidance.
- For issues, questions, or help installing, open an issue in this repository or contact the maintainer via GitHub: @Lithane97.
