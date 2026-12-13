# Divine Intervention Feature Inventory

This inventory is organized by the way a player reaches each feature in game. It covers the character interactions exposed through the Divine Intervention interaction category and the GUI features reached from the skull button menu.

## 1. Access Points

### Skull Button

The mod adds a round skull/execute-style button near the bottom right of the HUD. Pressing it toggles the **Divine Intervention Cheat Menu**.

The button is hidden while the pause menu, observer mode, right-side windows, the barbershop, or the royal court view are active. A character interaction can also toggle whether this button is shown.

### Main Cheat Menu

The main menu is a movable workspace launcher with Overview, Characters, Realm, Dynasty, Culture & Faith, Creation, and Calamities in the sidebar. Dynasty holds Dynasty Explorer and Dynasty Legacies, and Calamities holds the Death Manager. Overview offers direct shortcuts to Modifiers, Title Explorer, and Character Spawner. Characters, Realm, Culture & Faith, and Creation open with a **Quick Access** ribbon of shortcuts into their tools' tabs: Languages, Rite Knowledge, and Traits; Wars, Family, and Province Management; Innovations, Acceptance, and Faith Conversion; and the Character Spawner's Court and Councillors tabs plus Tracked Armies. Pinned Characters and Utilities are available in the footer. The launcher remembers its last workspace when reopened.

- **Character Editor**: Opens presents, skills, perk points, modifiers, traits, sexuality, culture, religion, languages, and stats tools. Target the player, all pinned characters, or the checked characters in Pinned Characters.
- **Pinned Characters**: Manage the roster, filter and select characters, adjust currencies in bulk, and open the Character Editor for the current selection.
- **Dynasty Explorer** lists dynasties by renown, including those without a head. Filter by living or extinct dynasties, your own dynasty, or characters pinned in CK3's outliner. Multiple pins from one dynasty share a row. Refresh after changing pins. Narrow the results by a living member's title rank, renown level, unlocked legacies, or the founder's region.
  - Select a parent from Living, Deceased or Vanilla pins. Open Character Spawner to configure count, age, sex, culture, faith, traits and optional DNA. These settings are shared with normal spawns. The selected parent supplies the default origin and optional DNA. Return to Dynasty Explorer and choose **Create offspring**. Newborn overrides the age for this explorer only.
  - Children join the selected parent's house with the other parent unknown. Parents must be at least 16 and older than their children. For deceased parents, age at death counts. **Court** lets you choose your court or a local court. Local uses the current holder of the parent's primary title or the nearest held de jure liege title. For an unlanded living parent it uses their employer. Your court is the fallback.
  - For a dynasty with zero living and zero deceased members, choose an existing house and use **Create member**. New members join your court with no recorded parents. Your character supplies the default origin and optional DNA. Dynasties without a house cannot accept new members. The last character created is shown after a batch.
- **Dynasty Legacies**: Unlocks or removes legacy perks for the selected character's dynasty, with trait choices where a perk offers them and Renown restored after unlocking. The DI Updater Tool generates the tracks from the game's legacies, or a compatch target's, and sorts them into collapsible categories such as Standard, Expansions and Regional, or a mod's own families like Vampire Clans, Fae and Garou. Tracks it cannot place join a category named after their shared trait, or Other. **Matches target** shows only the legacies the game itself would offer that dynasty.
- **Death Manager**: Kills a character chosen from the pinned roster or all checked pinned characters by a method chosen from eight categories. The DI Updater Tool generates the methods from the game's death reasons, or a compatch target's: a curated set plus every other reason with its own wording, leaving out duplicates, broken text and text written for one event. The killer can be nobody, you, a chosen pinned character, or a random independent ruler. Hidden methods can leave the killer a murder secret. Killing needs a second click to confirm, and you are only included when **Include me** is ticked.
- **Title Manager**: Opens the pinned-title manager for title, de jure, culture, religion, province, holding, and building actions.
- **Event Manager**: Debug-only proof-of-concept event window.
- **Character Spawner**: Opens a tool for generating family members, councillors, courtiers, commanders, knights, and court-position characters.
- **Army Spawner**: Opens a tool for spawning men-at-arms and special units in configurable amounts.
- **Diplomacy Manager**: Opens a multi-character diplomacy tool for relations, treaties, wars, and family actions.
- **Artifact Creator**: Opens artifact creation and artifact list tools for a selected character.
- **Cultural Editor**: Opens culture overview, pillar, tradition, innovation, and conversion tools.
- **Faith Editor**: Opens faith doctrine and tenet editing tools.
- **Clear All Pins**: Clears pinned characters and pinned-title state.
- **Test Window**: Test/debug utility currently used to create/load a pinned trait list.
- **Debug Mode**: Runs the `debug_mode` console command. This disables achievements.
- **Instant Build** requires debug mode. It toggles instant construction and men-at-arms reinforcement. Using the command disables achievements for the playthrough.

## 2. Character Interactions

### Enabling the Interaction Set

Before most Divine Intervention character interactions appear, use the **(DI) Interactions On** character interaction. This sets the internal cheat-menu flag for the player.

After it is enabled, **(DI) Interactions Off** becomes available and hides the expanded DI interaction set again.

### Pinning Targets

**(DI) Pin Characters for Edit** adds characters to the mod's pinned-character list. The selected option controls who is pinned:

- Pin only the selected character.
- Pin all vassals.
- Pin all courtiers.
- Pin all councillors.
- Pin all members of the selected character's house.
- Pin all members of the selected character's dynasty.
- Pin all lovers and soulmates.
- Pin all members of the selected character's house bloc/confederation.
- Pin all close family members.
- Pin all extended family members.
- Pin all living members of the selected character's faith.
- Pin all living members of the selected character's culture.

**(DI) Pin Titles for Edit** adds titles to the Title Manager. It can pin:

- All titles personally held by the selected character.
- All vassal titles.
- All sub-realm titles.
- All realm titles.

### Character Identity and Player Control

- **Switch Character**: Switches the player to the selected AI character.
- **Change Name**: Opens a rename event for the selected character.
- **Convert Religion**: Converts the selected character to the player's faith.
- **Convert Culture**: Converts the selected character to the player's culture.
- **Change Dynasty**: Moves the selected character into the player's house.
- **Change House Name**: Opens an event to rename the selected character's house.
- **Make House Head**: Makes the selected character the head of their house.
- **Change House Attribute** opens an event to choose tier I, II, or III after selecting a Powerful Family Attribute for the character's administrative house.
- **Create Cadet Branch**: Creates a cadet branch for the selected character.
- **Change Weight**: Adds or removes character weight.
- **Toggle Showing Menu Button**: Hides or restores the skull menu button.
- **Reset Story Variables**: Resets the mod's internal menu variables if windows or options misbehave.

### Religion, Culture, Realm, and Government

- **Change Cultural Acceptance**: Increases or decreases cultural acceptance between the player's culture and the selected character's culture.
- **Learn Language**: Learns the selected character's language.
- **Change Every County**: Applies county-wide effects in the selected character's sub-realm: max control, max development, convert county faith, or convert county culture.
- **Change Government**: Converts the selected character's government to feudal, clan, tribal, administrative, republic, theocracy, or full feudal/clan/tribal variants.
- **Change Government Extended**: Adds DLC/expanded government types such as nomad, landless adventurer, herder, celestial, Japanese administrative, Japanese feudal, Wanua, Mandala, steppe administrative, and meritocratic.
- **Change Succession**: Sets succession to primogeniture or ultimogeniture.

### Family, Marriage, and Pregnancy

- **Arrange Marriage**: Opens a marriage interaction using the selected character as a candidate. It supports normal CK3 marriage options such as matrilineal marriage, hooks, grand wedding promises, piety/influence options where available, and related acceptance tools.
- **Break Betrothal**: Breaks the selected character's betrothal.
- **Force Divorce**: Divorces the selected character.
- **Designate Heir**: Sets the selected character as the player's heir.
- **Adopt**: Adopts the selected character as the player's child and changes them to the player's dynasty.
- **Disown**: Makes the selected character lowborn and removes them from succession.
- **Remove Child**: Removes the selected character as the player's child.
- **Add Concubine**: Makes the selected character the player's concubine.
- **Impregnate**: Starts a pregnancy between the player and selected character. Options include one child, twins, triplets, or spouse-attributed versions of those pregnancies.
- **Sleep With**: Triggers a sex interaction event.
- **Contraceptive**: Makes the selected character unable to have children.
- **End Pregnancy**: Ends the selected character's pregnancy.
- **Take Hostage**: Takes the selected character as hostage.
- **Release Hostage**: Releases a hostage.

### Opinions, Relationships, Hooks, and Secrets

- **Change Opinion**: Sets the selected character's opinion toward the player to love, like, dislike, or hate.
- **Make Friend/Rival/Lover**: Adds or removes relationship states. Supported states are potential friend, potential rival, potential lover, friend, rival, lover, best friend, nemesis, soulmate, bully, and victim.
- **Add Hook**: Adds a weak hook, strong hook, or loyalty hook on the selected character.
- **Remove Hook**: Removes the player's hook on the selected character.
- **Add Secrets**: Adds random, every, incest, deviant, cannibal, non-believer, or homosexual secrets.
- **Reveal Secrets**: Reveals random or every secret.
- **Remove Secrets**: Removes random, every, incest, deviant, cannibal, non-believer, or homosexual secrets.
- **Antagonize Court**: Applies large negative opinion toward the selected character from vassals, courtiers/guests, present family, or all of those groups.

### War, Title, Vassal, and Realm Actions

- **Modify Vassal Contract**: Opens vassal contract modification with normal restrictions bypassed. There are versions for modifying a vassal's contract and for modifying the player's contract with their liege.
- **Claim Title**: Opens a title selection menu for claiming a title held by the selected character.
- **Take Title**: Opens a title selection menu to take one of the selected character's titles.
- **Take All Titles**: Takes the selected character's personal titles or sub-realm titles. Only county-tier and above are considered.
- **Remove Claims On Me**: Removes the selected character's claims on the player.
- **Remove All Claims**: Removes all removable claims the selected character has.
- **Vassalize**: Makes the selected character the player's vassal when government and tier rules allow it.
- **Make Independent**: Makes the selected character independent.
- **Make Tributary**: Makes the selected character a tributary.
- **Add to Court/Add to Camp**: Forces the selected character to join the player's court or camp and moves them to the player's current location.
- **End Wars**: Ends the selected character's wars using options such as white peace all wars, lose all wars, win all wars, lose wars to player, white peace with player, or white peace with player vassals.

### Health, Death, Imprisonment, and Flags

- **Murder**: Kills the selected character, with options for random slayer, no slayer, or player/actor slayer.
- **Imprison**: Imprisons the selected character.
- **Excommunicate**: Excommunicates the selected character.
- **Remove Excommunicated**: Removes excommunication.
- **Commit Suicide**: Makes the player character commit suicide.
- **Abdicate**: Deposes the player or a selected landed AI ruler, resolving succession without killing the character.
- **Permanent Health**: Toggles a flag that yearly removes bad health flags, modifiers, and traits, similar to the Character Editor's Eliminate Health Issues present.
- **Add Character Flags**: Adds flags such as used lifetime invasion, declared major religious war, and conqueror.
- **Remove Character Flags**: Removes those same flags.

### Diarchy and Power Sharing

- **Start Diarchy**: Starts a regency/diarchy for the selected character. Options allow the player or an NPC to become regent.
- **End Diarchy**: Ends the selected character's regency/diarchy.
- **Swing Scales**: Sets diarchy power scales to 0, 50, or 100 power for the player or NPC side.

### Artifacts, Inspirations, Legends, Travel, and Schemes

- **Take Artifact**: Takes an artifact from the selected character, with options such as giving it to the player or a random neighbor depending on context.
- **Inspire Inspiration**: Gives the selected character an inspiration. Types include weapon, armor, book, weaver, adventure, artisan, smith, and alchemy.
- **Sponsor Inspiration**: Sponsors the selected character's inspiration.
- **Spawn Legend**: Creates a heroic, holy, or legitimizing legend for the selected character.
- **Make Laamp**: Converts/deposes the character into a landless adventurer setup.
- **Move Domicile**: Moves the player's domicile to the selected character's capital province, optionally using travel if the player is a landless adventurer.
- **Populate Contracts**: Populates the selected location with contracts.
- **Infinite Schemes**: Adds or clears modifiers for infinite hostile, contract, personal, or all schemes.
- **Buff Schemes**: Changes schemes owned by the selected character: clear opportunities, add one or many opportunities, add agent slots that improve success chance/growth/max chance/speed/secrecy, set progress to one day, set progress to half, or reset progress.

## 3. GUI: Character Editor

Open the skull button menu, then select **Character Editor**.

The Character Editor defaults to the player. The **Player** and **Pinned** buttons select the target for bulk-capable edits. The **Personal** tab contains Skills, Perk Points, and Sexuality. **Identity** contains Culture, Religion, and Languages. Presents and Traits use left-side category lists, with Clear All Traits in the footer.

### Presents Tab

Presents are quick bundled effects that help or harm edited characters.

- **Lifestyle Presents**: Adds or removes complete lifestyle perk sets and lifestyle completion traits/modifiers.
- **Health Presents**: Eliminate health issues, add or remove good genes, add or remove bad genes, lock or unlock stress, lock or unlock tyranny, and lock or unlock dread.
- **Trait Presents**: Randomize personality, clear personality, add/remove special mod traits, add/remove commander traits, add/remove all education traits, boost education, add/remove aggressive personality traits, add/remove timid personality traits, correct negative personality traits into broadly positive alternatives, make characters giant, make characters dwarf/midget, or make characters ghostly/albino-looking.
- **Law Presents**: Apply gender equality, invert gender norms, apply female-dominated laws/doctrines, apply male-dominated laws/doctrines, or set the player as temporal head of faith.

### Skills Tab

Allows direct editing of the six character skills:

- Diplomacy
- Martial
- Stewardship
- Intrigue
- Learning
- Prowess

Left-click a skill name to set its base value to that skill's target. Right-click it to add the target amount to its current base, up to the active cap for that skill. Each skill has its own target with - and + buttons (Shift: 5, Ctrl: 10). Each skill's target starts at the shared target at the top; changing the shared target afterwards doesn't move them.
Left-click a skill's target number to copy the shared target to it. Right-click the number to make it the shared target. **Set All** copies the shared target to every skill.

### Stats Tab

Uses the shared **Player**, **Pinned**, and **List** target row. Player shows the player's current values. Pinned applies actions to all living pins, and List applies actions to checked living pins. Pinned displays a dash. List shows the current value for one eligible checked character, or the median across eligible checked characters. Hover over a median to see the lowest and highest values. Right-click **List** to choose the checked targets in Pinned Characters.

The stress, dread, tyranny and legitimacy buttons apply exact amounts. They measure how much the character's gain and loss modifiers scale each change and correct for it, so presets land on their value and steps move by the stated amount. A note under the target row explains the locks: a lock is a modifier that blocks all gains and losses, it takes effect after the game runs for one tick, and a locked stat cannot be changed with these buttons either.

Stress uses 0 / 200 / 300 presets, 1-point steps (Shift: 10, Control: 50), and its existing stress-lock modifier.

Legitimacy uses 0 / 600 / 1,500 presets, 1-point steps (Shift: 10, Control: 100), and a 10,000 editor ceiling for increases. The **«** and **»** buttons on either side of its value move each target down or up one whole legitimacy level, using that character's own thresholds. They ignore gain and loss modifiers, so they also work while legitimacy is locked. Its lock button applies or removes the existing legitimacy lock modifier. Stat adjustments require a character who uses legitimacy.

Each stat has an icon, name, live gold-colored value, and minimum / decrease / midpoint / increase / preset controls:

- **Age**: minimum 1, with 50 and 100 presets and one-year steps with no editor maximum.
- **Immortal Visual Age**: minimum 1, midpoint 50, and a 100 preset; one-year steps with no editor maximum. Controls are disabled for mortal characters.
- **Dread**: 0 to 100; midpoint 50; one-point steps.
- **Tyranny**: 0 to 1,000; midpoint 500; one-point steps.

The single-arrow controls use one-point steps normally, five with Shift, or ten with Control. Control takes precedence when both keys are held. Steps stop at the stat bounds. Age and visual age have no editor maximum.

### Perk Points Tab

Adds or removes perk points for:

- Diplomacy
- Martial
- Stewardship
- Intrigue
- Learning
- Wandering, where supported

It also supports finishing or clearing individual lifestyle trees, and finishing or clearing all lifestyle trees.

### Modifiers Tab

Choose **Player** for your character, **Pinned** for every living pin, or **List** for the checked pins. Only the modifier list scrolls, so the target, category buttons, and clear action remain available.

To give two characters the same modifier, check both in **Pinned Characters**, click **Edit Selection**, and open **Modifiers**. Confirm the target reads **List (2)**. Under **Stat Modifiers**, set **Copy Scale** to 3, then left-click the multiplier on a scalable row. Both characters now have that modifier at ×3. Right-clicking the multiplier clears it for both.

- **Presets** groups fixed-strength modifiers into Trade, Military, Economy & Realm, Character, Politics & Faith, Travel, and Dynasty. Each row shows `0` when inactive, `1` when active, or **Mixed** when pinned targets differ. Use **+** to apply or **−** to remove a preset.
- **Stat Modifiers** and **Men-at-Arms** use the same steps for row scales and Copy Scale. Click **+** or **-** for 1, hold Shift for 5, Ctrl for 10, or Ctrl+Shift for 100. Left-click a row's multiplier to apply Copy Scale to every target. On/off modifiers stay at 1. Right-click the multiplier to clear the modifier.
- In **Pinned** and **List** modes, the multiplier shows the median scale after you edit that row. Hover over it to see the minimum, maximum and number of characters included. Characters at zero count too. For example, scales of 0 and 3 give a median of 1.5. A dash means the row has no current group summary. Changing the roster or selection clears summaries until you edit each row again. Use Copy Scale to give everyone the same value.
- Each editor modifier uses one scaled instance. The editor no longer converts old stacks automatically. If a legacy bonus has no saved scale, use Copy Scale to set the intended value explicitly.

Modifier categories include:

- Prestige
- Piety
- Income
- Opinion
- Health
- Intrigue
- Authority
- Provincial
- Governing
- Military
- Learning

Presets include Space Marines, Ultra Build, Money Printer, Amazon, and the other trade presets. Hover over a preset name to see its effects.

Additional custom modifiers include **Permanent Health Cleanup**, which runs the existing health cleanup once per year for characters with the modifier without increasing Health, and **Rapid Levy Reinforcement**, which adds 10,000% levy reinforcement rate. Ultra Build also reduces herd construction costs. The cleanup check includes unlanded characters and uses the modifier itself as its marker.

**Clear DI modifiers** asks for confirmation before removing DI character modifiers from the selected target. Dynasty presets are removed from their own rows.

### Traits Tab

Adds, removes, pins, and tracks traits. Left-click adds a trait, right-click removes it. In the Tracked category, XP bars and controls are visible beneath each trait. Traits are grouped by the number of tracks.

Trait categories include:

- Physical
- Education
- Commander
- Lifestyle
- Personality
- Fame
- Other
- Tracked
- Pinned

The mod also adds custom traits: NNN Challenger, Divine Builder, Watch Spiff, Lawyer Army, Stat Boost, 100 Stat Man, and Immortal. Immortal stops aging and death from old age.

The trait tab of the character editor can be right-clicked into a larger movable view.

### Sexuality Tab

Sets edited characters to:

- Homosexual
- Heterosexual
- Bisexual
- Asexual

### Culture Tab

Converts edited characters to another culture. It includes quick actions to change pinned characters to the player's culture and to convert pinned characters' counties to the player's culture.

### Religion Tab

The tab has two sub-categories on the left.

- **Convert**: converts edited characters to another faith. It includes quick actions to change pinned characters to the player's faith and to convert pinned characters' counties to the player's faith.
- **Learn Rites**: teaches a rite's tenets and doctrines without converting. Click a rite to learn it, or right-click a faith to learn all its rites. Each rite shows how much of it your character knows, rounded down to 10%; a check marks a rite every target knows completely, a faded check one that is partly known. The footer has **Teach My Rite** (pinned targets learn the player's rite) and **Learn Every Rite**. The game has no way to forget rite knowledge, and only playable characters can learn other rites. The main menu's Characters section opens it from its **Quick Access** ribbon (**Rite Knowledge**).

### Languages Tab

Lists every language, including those added by the target mod. Left-click a language to learn it and right-click to forget it. A check marks a language every edit target knows; a faded check marks one only some of them know. Characters never forget the language of their own culture. The footer has **Teach My Languages** (pinned targets learn every language the player knows), **Learn All**, and **Forget All**. The main menu's Characters section opens this tab from its **Quick Access** ribbon.

## 4. GUI: Pinned Characters

Open the skull button menu, then select **Pinned Characters**.

This window lists the characters pinned through character interactions or through the mod's pin helpers. New pins start checked. Adding the same character again keeps their current check state, even when several groups overlap.

**Switching characters and succession**

Menu settings and pinned traits follow you when you change characters. Removing the last pinned trait restores all of DI's custom traits, including Hereditary Health. Each living character keeps their own pinned-character roster when you switch. On death, the successor receives the previous character's living pins with the selection cleared. Losing a title alone does not transfer your settings to the new title holder.

Major features:

- Filter by **Culture**, **Rite**, or **Relationship** above the roster. Culture and Rite list values found among your pins. Relationship covers courtiers, direct vassals, sub-realm, realm, councillors, house, dynasty, close family, and extended family. Sub-realm starts at the player. Realm starts at the player's top liege. Both include courts and hosted guests.
- A pinned character must match at least one selected option in every active dropdown. Empty dropdowns impose no restriction. Filters keep existing checks, including checked characters hidden by a filter.
- Check individual characters, use **Select Visible** to add matches, or use **Select Only Matches** to replace the selection. The action panel shows matching and selected counts.
- Rows show a head portrait, full name, age, and available title, house, or court details, plus culture and rite. Click the portrait or name to open the character sheet.
- Unpin individuals, clear the roster, import the base game's pins, or pin all living characters. **Pin Player** pins your current character and checks them.
- Adjust gold, prestige, piety, renown, influence, provisions, herd, barter goods, treasury, and merit rank for eligible checked characters. Hold Shift for ×2, Ctrl for ×5, or both for ×10 the currency increment. Renown applies once per dynasty and merit rank changes one level at a time.
- Check one character to use the **Quick Actions** panel:
  - House arrest, imprison, or release them. Right-click **Execute** to kill them.
  - **Play As** switches you to that character. Your pinned list stays with your current character.
  - **Make House Head** makes them the head of their house. **Make My Heir** designates one of your own children as your heir. **Rename** opens the naming event.
  - **Set as Primary** or **Set as Secondary** opens the Diplomacy Manager with that character selected. Setting a primary also makes their spouse the tertiary character.
  - **Edit Selection** opens the Character Editor in **List** mode with that character.
- Age, stress, and legitimacy are in the Character Editor's **Stats** tab, and titles are in the Title Manager.
- On the **Currencies** tab, use **Edit Selection** to open the Character Editor in **List** mode for the checked characters. Right-click **List** in the editor to change the selection.
- Both **Edit Selection** buttons open the editor on the tab you last used, or on **Presents** the first time.
- **Editor Links** opens tools alongside Pinned Characters. You can change the checked selection while the tool is open and close either window independently.

## 5. GUI: Title Manager

In **Title Explorer**, combine Tier, Properties, Area, Type and Region filters. Region uses the title's capital or, if it has no capital, its own location. Area uses kingdoms and empires selected in Title Manager. The selected count includes titles outside the current results. Selecting all matches replaces the existing selection, and clearing all pins also affects hidden titles.

Open the skull button menu, then select **Title Manager**. Titles are normally loaded by using the **(DI) Pin Titles for Edit** character interaction first.

### Title List and Filters

The manager tracks pinned titles and selected titles separately. Selected titles are the action target for most operations.

- Pick one or more ranks to show matching titles. Changing ranks leaves the checked titles as they are.
- Select Visible adds the visible rows to the selection. Select Only Matches replaces the selection with those rows. Clear Selection clears the checks.
- Use the footer to pin titles held by pinned characters, sort by rank, unpin selected titles, or clear all pinned titles.
- Sort by Rank cycles through off, ascending, and descending. Active sorting stays in effect as pins change. Turning it off shows the underlying pin order.

### Quick Actions Tab

Applies direct title actions:

- Claim selected titles.
- Take selected titles.
- Destroy selected titles.
- Create de jure liege titles above selected titles.
- Create de jure vassal titles below selected titles.
- Create the entire de jure tree above and below selected titles.

### Conversion Tab

Converts selected or pinned title data:

- Convert title religion using a faith picker.
- Convert title culture using a culture picker.
- Convert selected titles to a chosen de jure title.
- Choose whether actions prioritize selected titles or the full pinned-title list.

### County Stats Tab

- Supply Limit (+100%) and Plague Resistance (+100): permanent, non-stacking county modifiers; left-click applies to filtered counties and right-click removes.

Edits the deduplicated counties resolved from selected titles. Primary titles include the holder's subrealm; other higher titles include de jure counties within that holder's subrealm.

- Show all eligible counties or combine filters for control below 100, prosperity below 100, and the player's personal domain.
- Show affected / total eligible counties and refresh the selection on demand.
- Adjust control/development to 0, 50, or 100, or by 1 (Shift: 5, Control: 10). Buttons disable when every affected county is already at the relevant value or limit.
- Apply permanent, non-stacking +100 popular opinion, +50% taxes, or +50% levies. Right-click removes that DI modifier.
- Filters and counts refresh after stat changes; actions rebuild the eligible county list before applying effects.

### Province Manager Tab

Works on provinces/holdings belonging to selected titles:

- Filter loaded provinces by county capital, holding type, or empty holdings. Multiple choices show provinces matching any chosen option.
- Select action provinces with individual checkboxes or the bulk selection buttons.
- Opening Province Manager with an empty list checks all provinces loaded from the selected titles. Reloading a populated list retains existing checks, adds newly eligible provinces unchecked, and removes provinces outside the selected titles.
- Make a barony the county capital where valid.
- Move the realm capital to a county capital personally held by the independent top liege; the current realm capital is excluded.
- Remove holdings, except protected county capitals.
- Add building slots. This is warned as irreversible.
- Set holding type after choosing a holding type.
- Remove buildings.
- Max all building upgrades.
- Let AI generate/upgrade buildings.
- Construct a specific building chain.
- Add trade goods production from the **Trade Goods** window. Each trade good has its own scaled province modifier adding 10 production per step, and **All Trade Goods** adds 100 of every good per step. Each row keeps one scale and gives every checked province with a holding exactly that scale, so the selection stays even. Left-clicking a row's scale sets that good to the window's **Copy Scale**, removing its old modifiers from the checked provinces first; right-clicking sets it to 0. **Zero All** removes every trade good modifier from the checked provinces and resets every scale to 0. The DI Updater Tool generates the rows and modifiers from the game's trade goods, or a compatch target's.

Building construction uses a level selector and supports left-click build, right-click destroy behavior. Building categories are based on the building files within the game/mod files. 

## 6. GUI: Character Spawner

Open the skull button menu, then select **Character Spawner**.

The spawner creates characters related to a selected character. It has global options for:

- Female
- No traits
- 100 Stat Man
- Good Traits
- Immortal
- Spawn age
- Spawn count

### Family Tab

Creates family members:

- **Parent**: Spawns one parent for the selected character. Parent replacement can have family side effects.
- **Child**: Spawns children. Multiple children spawned at once are treated as twins.
- **Sibling**: Spawns siblings with the same parents. Multiple siblings spawned at once are treated as twins.
- **Spouse**: Spawns one spouse for the selected character.

### Councillors Tab

Spawns court councillors:

- Marshal
- Chancellor
- Steward
- Spymaster
- Chaplain

### Court Tab

Spawns court/camp characters:

- Commander
- Knight
- Courtier with generated house
- Lowborn courtier without a house

It also supports spawning court-position characters, including Court Physician, Cultural Emissary, Keeper of Swans, Chief Qadi, Garuda, Court Gardener, Chief Eunuch, Lady in Waiting, Antiquarian, Court Tutor, Food Taster, Master of Horse, Master of Hunt, Royal Architect, High Almoner, Seneschal, Cupbearer, Court Jester, Court Poet, Court Musician, Bodyguard, Champion, Executioner, and Artificer.

Dynamic court-position generation is grouped by county, duchy, kingdom, empire or greater, landless adventurer, and other positions.

## 7. GUI: Army Spawner

Open the skull button menu, then select **Army Spawner**.

This window spawns men-at-arms or special units for the player. It includes:

- A count increment controlling how many units to spawn.
- Lists of men-at-arms by type.
- An **Other** category for nonstandard/special units.
- An **Inheritable** checkbox under the composition. Checked, spawned troops pass to the recipient's heir; unchecked (the default), they disappear when the recipient dies.
- An **As Regiment** checkbox beside it. Checked, Spawn gives each target ruler the one selected men-at-arms type as a permanent regiment (rounded to whole sub-regiments, filled to full strength) instead of raising an army. It allows exactly one men-at-arms type and no levies, and disables Inheritable and Name Army.
- A warning that spawned special-unit levies can affect the military screen's levy balance until those units die off.

## 8. GUI: Diplomacy Manager

Open the skull button menu, then select **Diplomacy Manager**.

The manager works with a primary, secondary, and tertiary character. Characters can be selected from pinned characters and cleared individually. Choose an action category from the tabs below the title. Switch between **Direct** and **Bulk** beside the window title.

### Relations Tab

Controls relationship states between selected characters:

- Potential friend
- Potential rival
- Potential lover
- Friend
- Rival
- Lover
- Best friend
- Nemesis
- Soulmate
- Crush
- Bully
- Victim

It can reset or apply selected relationship states between the primary and secondary character, between the primary character and all pinned characters, or between all pinned characters.

### Political Tab

- Add the secondary character to the primary character's court/camp and move them to that character's current location. The recipient must be a free, non-hostage non-ruler, and the primary must be playable.
- Abdicate the primary landed ruler (player or AI), allowing the game to resolve succession.
- **Make Merchant** founds a merchant company for an eligible unlanded character with a house.
- **Make Patrician** brings an existing merchant into the Primary character's republic, retaining the company. Existing merchant charters end, and debts owed to the merchant are forgiven.
- Both actions require **Silk & Silver** and support **Character**, **Pinned**, and **List** targets in Bulk mode.

### Treaties Tab

Controls diplomatic bindings:

- Form or break treaties between primary and secondary characters.
- Form or break alliances between primary and secondary characters.
- Vassalize the secondary character under the primary character when the title-tier condition is valid.
- Make the secondary ruler a tributary of the primary ruler. Both must be independent landed rulers, the secondary cannot already be a tributary, and the relationship cannot form a tributary cycle.
- Take selected titles for the primary character.
- Make every pinned character form or break a treaty with the primary character.
- Make every pinned character form or break an alliance with the primary character.
- Make every pinned character form or break treaties/alliances with every other pinned character.
- Toggle whether generated treaties are permanent using the checkbox beside Treaty.

### Wars Tab

Controls war actions:

- Declare war: the primary character attacks the secondary character with DI's **Conquest** war type, which needs no claim. Victory hands the target titles, with their vassals, to the attacker.
- Check titles in the Title Manager (**Select Titles**) to make them targets. Only titles in the defender's realm count, up to 20; a status line shows how many of the checked titles qualify.
- **Declare War** is disabled until both characters are living rulers, different, not already at war with each other, and at least one checked title qualifies; its tooltip lists what is missing.
- Use the dynamically named Show Character's Wars button at the top of the scrollbox to open a popup listing every current war of the primary character; no secondary selection is required.
- End one listed war in white peace, victory for the primary character's side, or defeat for that side.
- Win all, white-peace all, or lose all wars of the primary character, using quick actions in the Wars scrollbox or the popup.
- The bottom-bar peace buttons affect all pinned characters. Shared wars are processed once; win/lose actions skip wars with pinned characters on both sides, while white peace handles those wars as well.
- Refresh the list after changing the primary character. Finished wars are removed after DI peace actions, and stale selections are checked before applying an outcome.

The separate All Declare War and Every Pinned Wars controls remain unfinished.

The available casus belli window currently includes County Conquest, described as a debug war CB.

### Family Tab

Controls family and marriage links:

- Set the primary character (and optionally the tertiary character) as parents of the secondary character, preserving the child's existing house or lowborn status. Parents must be older than the child; two selected parents must be distinct and of opposite sexes. House changes remain a separate action.
- Change a character's house.
- Create a cadet branch.
- Start a pregnancy.
- Force pregnancy gender to male or female.
- Set or reset real father.
- Marry.
- Marry matrilineally.
- Divorce.
- Arrange betrothal.
- Arrange matrilineal betrothal.
- Break betrothal.
- Make characters siblings.
- Make the primary character the guardian of the selected children under 16 in Direct or Bulk mode, replacing any previous guardian.

### Focus Tab

Sets lifestyle and education focuses. Direct mode targets the Secondary Character and shows their current focus. Bulk mode uses the Secondary **Character**, **Pinned** or **List** targets.

- **Education**: five education focuses for living children aged 6 to 15. Adults and younger children are skipped.
- **Lifestyle**: one row per lifestyle for living adults. Each row shows only the focuses that fit the target's government (merchant and landless adventurer focuses replace the standard ones). The Wandering row needs **Roads to Power**.
- Switching an education focus converts accumulated education progress at the vanilla rate, as it does when changed by hand.

## 9. GUI: Artifact Creator

Open the skull button menu, then select **Artifact Creator**.

This window has a selected character, artifact creation controls, and an artifact list.

### Creation

Artifact creation includes dropdowns for:

- Category
- Subtype
- Quality

Quality options are Common, Masterwork, Famed, and Illustrious.

Artifact categories include pedestal, furniture, ornament, alchemy, armor, books, regalia, throne, tournament, trinkets, and weapons.

Subtypes include many artifact shapes and slots such as animal hides, skulls, trinkets, armor variants, axe, bow, book, brooch, cabinet, chest, chronicle, crossbow, dagger, elixir, goblet, hammer, helmet, journal, longbow, mace, necklace, panacea, philosopher's stone, plate, regalia, ring, scientific apparatus, sculpture, seal of investiture, spear, sword, tapestry, throne, tournament favor, urn, wall icons/shields, and other display variants.

### Artifact modifiers

**Stat Modifiers** and **Men-at-Arms** use the same numeric stats and filters as the Character Editor. The two on/off penalties stay in the Character Editor. In either editor, open **Character → Skills** for flat and percentage changes to all six skills. Choose **Prowess (No portrait change)** for a flat bonus or penalty that leaves the portrait unchanged.

In **Stat Modifiers**, **All DLC** shows all modifiers available with the host's enabled DLC. Both editors hide unavailable packs, their modifiers and filter choices that depend entirely on those packs. Pick a pack to narrow the results or **No DLC tag** for stats without a feature requirement in CK3's modifier formats. For example, with All Under Heaven enabled, choose **All Under Heaven → Character → Skills by level → Stewardship** to find Stewardship per Merit Level.

Select a row to add it to **Selected Modifiers**. You can switch tabs and change filters without losing your selection. Adjust each slot from ×1 to ×10,000. Shift changes the scale by 5, Ctrl by 10 and Ctrl+Shift by 100. Right-click the multiplier to remove that slot.

### Artifact List

The artifact list loads artifacts for the selected character and supports:

- Viewing the artifact list.
- Taking artifacts.
- Destroying artifacts.

## 10. GUI: Cultural Editor

Open the skull button menu, then select **Cultural Editor**.

The editor works with a **Culture to Edit** character and a **Culture to Copy** character.

### Overview and Pillars

The culture overview exposes culture pillars and related editors:

- Ethos
- Heritage
- Martial Customs
- Language

It also shows traditions and includes controls to open vanilla hybridization and divergence windows, edit/replace traditions, and view all traditions.

### Innovations

The innovations view supports:

- All innovations view.
- Innovations by era.
- Add all innovations.
- Remove all innovations.
- Add or remove Tribal innovations.
- Add or remove Early Medieval innovations.
- Add or remove High Medieval innovations.
- Add or remove Late Medieval innovations.

### Conversion

Culture conversion is divided into people, counties, sub-realm, and realm tools:

- Convert selected character to the copy culture.
- Convert all pinned characters to the copy culture.
- Convert all pinned characters to player culture.
- Convert every courtier of Culture to Edit to Culture to Copy.
- Convert every vassal of Culture to Edit to Culture to Copy.
- Convert counties of Culture to Edit to Culture to Copy.
- Convert pinned characters' counties to Culture to Copy.
- Convert pinned characters' counties to player culture.
- Convert pinned characters' counties to their own cultures.
- Convert an entire realm to Culture to Copy.
- Convert all pinned characters' realms to Culture to Copy.
- Convert all pinned characters' realms to player culture.
- Quick convert the player realm to player culture.
- Convert a sub-realm to Culture to Copy.
- Convert all pinned sub-realms to Culture to Copy.
- Convert all pinned sub-realms to player culture.
- Quick convert the player sub-realm to player culture.

### Acceptance Tab

Two lower panels compare the primary and secondary cultures side by side: name, player relationship, player-relative acceptance/change, heritage, language, current era, discovered innovations, and fascination icon/progress.

Uses the two existing selected characters' current cultures. Cultural acceptance is one shared value between the cultures, displayed live as a percentage.

- Set acceptance to 0%, 50%, or 100%.
- Increase/decrease by 1 percentage point, Shift for 5, or Control for 10 (Control takes precedence).
- Clamp steps to 0–100; disable controls at their relevant limits or preset value.
- Require two different cultures; show a selection prompt or same-culture explanation otherwise.


## 11. GUI: Faith Editor

Open the skull button menu, then select **Faith Editor**.

The Faith Editor displays the selected faith's beliefs and lets the user change doctrine groups.

Features include:

- View current core tenets.
- Replace existing tenets/doctrines by selecting a replacement doctrine.
- Add additional tenets beyond the normal amount.
- Right-click/remove doctrines where supported by the scripted GUI.
- Browse selectable doctrines grouped as core tenets, main doctrines, marriage doctrines, crime doctrines, clergy doctrines, and other doctrines.

## 12. GUI: Event Manager

Open the skull button menu, then select **Event Manager** in debug mode.

This is labeled as proof of concept/placeholder. Current visible event categories include:

- Example Event
- Pregnancy
- Harm

## 13. By God Alone Additions

These features need the By God Alone DLC and are hidden without it (except Study Rite, which only needs the base game's Study Faith scheme).

### Character Interactions

- **Study Rite**: Fires a copy of the game's Study Faith success event (`study_faith_outcome.1000`, reusing its texts) for the selected character's rite. The player learns every tenet and doctrine of that rite, discovers the matching syncretism tenet, and chooses between only learning or learning and converting (the conversion uses the game's normal consequences). Unlike the scheme, it also works for other rites of the player's own faith. The player must be a playable character.
- **Cardinalate**: Appoints the selected character as a cardinal through the game's cardinalate effect, or removes their cardinalate. The game's own eligibility rules still apply and are shown as failure reasons.
- **Change Government**: New **Ecclesiastical** option, applied to the character and their vassals above baron tier, like Theocracy.

### Character Editor

- **Stats tab - Spiritual Fulfillment**: -100 / 0 / 100 presets and 1-point steps (Shift: 5, Control: 10). Only playable characters have spiritual fulfillment. The game scales fulfillment changes by the character's gain/loss modifiers, so the editor measures each change and corrects it until the value is within 1 point of the target. The lock button grants or removes **Divine Grace**.
- **Modifiers tab - Divine Grace**: New custom modifier. No spiritual fulfillment is ever lost while it is active, which also blocks decreases made from the editor.

### Faith Editor

- **Personal Tenets**: Add Personal Tenet opens the tenet picker and adds any tenet as a personal tenet of the selected character (if no slot is free, the game replaces the worst one). Remove Personal Tenet lists only the character's current personal tenets and removes the one clicked.

