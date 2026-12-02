# Divine Intervention - Base

About
-----
Divine Intervention - Base is a mod for Crusader Kings III that provides the foundational files and shared assets used by the Divine Intervention mod family. It contains the core scripts, localization, and data required by the Divine Intervention sub-mods and is intended to be installed alongside any mod that depends on it.

Installation
------------
These instructions assume Crusader Kings III is installed and that you are installing the mod from this repository or a release ZIP.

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
