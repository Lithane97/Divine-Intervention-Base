# Maintaining Divine Intervention

Start with the [feature inventory](FEATURE_INVENTORY.md) for the player workflow. The [window registry](gui/scripted_widgets/DI_scripted_widgets.txt) maps each window to its GUI file. The [launcher](gui/DI_main.gui) shows what runs when the player opens it.

## Opening a tab from another window

Keep a tab's selection, resets and list loaders together in [DI_tab_actions.gui](gui/DI_window_templates/DI_tab_actions.gui). The tab button uses its `DI_Tab_*` template. An external shortcut can combine it with window preparation and visibility in a `DI_Workspace_Open_*` template. Keep target-specific choices on the calling card. For windows that initialize asynchronously, reuse their request controller, as Province Management and Faith Conversion do.

For example, the Stat Modifiers button uses `DI_Tab_Modifiers_Stats`, which runs the generated `DI_mc_stats_open` loader. The launcher uses `using:DI_Workspace_Open_Modifier_Stats` in the updater's `di_updater/interface/feature_search.csv` to prepare pins, enter Modifiers, run that same tab action and show the editor. Regenerate Feature Search after changing a route. Test from a fresh game and again with a different tab already open.

## Highlighting a result in a scrollbox

Keep the `DI_UI_Focus_Frame` on the real control. When a row starts below the visible area, place a [DI_UI_Focus_Slide](gui/DI_window_templates/DI_focus_frame.gui) after the scrollbox's `scrollbox_content` block, outside its scrolling layout. Give the preview the same focus ID and localization key as the row. It shows the direction to scroll without changing the scroll position. Add `using = DI_Focus_Replay_On_Show` to that window's `_show` state, beside its fade-in, so the slide also plays when the search opens the window from closed. Use one preview per focus ID per visible list, even when several controls share a highlight.

Size the preview to fit inside the scrollbar. Set `di_focus_slide_distance` to the final Y position, usually the viewport height minus the row height and an 8-pixel inset. Check Direct and Bulk separately because a row can move into view or disappear entirely. Repeat the same search while the highlight is still active and check that it restarts. Test new labels in both menu color schemes.

## Find the edit point

For a button, follow its `onclick` and `enabled` expressions. Search for the name passed to `GetScriptedGui` in `common/scripted_guis/`. If the GUI calls a macro, expand it in `data_binding/` first. Follow the scripted GUI's effects and triggers to the files below.

| Feature | UI or entry point | Logic to inspect |
| --- | --- | --- |
| Player changes | [On-actions](common/on_action/DI_on_actions.txt) | [Menu ownership](common/scripted_effects/DI_player_switch_effects.txt), [settings defaults](common/story_cycles/DI_misc_variables_story.txt), [trait defaults](common/story_cycles/DI_trait_story.txt) |
| Pin groups | [Character interactions](common/character_interactions/DI_character_interaction.txt) | [Membership, selection and succession](common/scripted_effects/DI_pinned_character_effects.txt), [player hooks](common/on_action/DI_pinned_character_on_actions.txt) |
| Roster and currencies | [Window](gui/DI_pinned_characters.gui), [bindings](data_binding/DI_pinned_character_bindings.txt) | [List actions](common/scripted_guis/DI_pinned_character_list_sgui.txt), [filters](common/scripted_triggers/DI_pinned_character_triggers.txt), [currency cache](common/scripted_effects/DI_pinned_currency_summary_effects.txt) |
| Modifier editing | [Modifiers tab](gui/DI_character_editor_templates/DI_ce_modifiers_tab.gui), [row bindings](common/scripted_guis/DI_modifier_scale_sgui.txt) | [Scale edits](common/scripted_effects/DI_modifier_scale_effects.txt), [scale display](gui/DI_modifier_templates/DI_modifier_catalog.gui), [copy and cap values](common/script_values/DI_modifier_scale_values.txt) |
| Title Manager | [Window](gui/DI_title_manager.gui), [templates](gui/DI_title_manager_templates/) | [Shared actions](common/scripted_guis/DI_title_manager_sgui.txt). Check the Buildings, County stats and Domicile buildings updater stages for generated controls. |
| Artifact Creator | [Window](gui/DI_artifact_creator.gui), [shared actions](common/scripted_guis/DI_artifact_sgui.txt) | The Artifact catalog stage uses `artifacts/artifact_catalog.py`, `artifact_creator_generator.py` and `artifact_feature_picker.py`. |
| Dynasty Explorer | [Launcher](gui/DI_main.gui), [window](gui/DI_dynasty_explorer.gui), [actions](common/scripted_guis/DI_dynasty_explorer_sgui.txt) | [Roster and creation](common/scripted_effects/DI_dynasty_explorer_effects.txt), [parent checks](common/scripted_triggers/DI_dynasty_explorer_triggers.txt). Read vanilla pins directly so the living-only DI roster never prunes historical parents. |
| Dynasty Legacies | [Window](gui/DI_dynasty_legacies.gui), [shared actions](common/scripted_guis/DI_dynasty_legacies_sgui.txt) | Generate track rows and perk handlers together in `characters/dynasty_legacies_updater.py`. |
| Trade Goods | [Window](gui/DI_trade_goods.gui), [actions](common/scripted_guis/DI_trade_goods_sgui.txt) | [Scale logic](common/scripted_effects/DI_trade_goods_effects.txt). Generate matching row IDs and effects in `buildings/trade_goods_updater.py`. |

## Check generator ownership

The DI Updater Tool lives in a separate repository. Run these PowerShell commands from its source directory with `$mod` set to the folder containing this mod's `descriptor.mod`.

```powershell
python -m di_updater.maintenance.file_owners "$mod" DI_title_manager.gui
python -m di_updater.maintenance.file_owners "$mod" --check --report
```

The first command lists matching stage handlers in `di_updater/tasks.py`. The second writes `file_ownership.json` to the updater's reports directory. A stage may generate an entire file, patch one marked section or clean up retired keys. Inspect every listed handler before editing. For an unclassified file, search the updater source for its filename and any region markers.

Edit generated content in the generator. Review the regenerated diff and rerun generation with unchanged inputs to catch unstable output. Keep temporary files and reports outside the Workshop folder.

## Preserve state across saves

| State | Owner and lifetime |
| --- | --- |
| `DI_misc_variables_story` | The player carries menu settings through character changes. The character variable points to the active story. An ordinary title transfer does not change its owner. |
| `DI_traits_story` | The story holds the player's pinned traits. The character's `DI_pinned_traits` list mirrors it for display. An empty story is repopulated with the custom traits by `DI_seed_default_pinned_traits_effect`. |
| `pinned_characters` | The character owns the roster. A living switch keeps separate rosters. Succession transfers living entries and clears the selection. |
| `DI_selected_pinned_characters` | Checked subset of the roster. Adding an existing pin preserves its check state. Filters affect visibility and can hide checked pins. |
| `DI_pin_filtered_roster` | Derived display list. Rebuild it after a batch or update individual rows when they change. Invalidate affected currency and stats summaries once per batch. |
| `DI_modifier_copy_scale` | The player supplies the value. Each edit target owns its own modifier scales. Group edits store medians in the player's `DI_scale_pins_*` variables. The minimum, maximum and generation stamp are per row. All rows in a generation share the target count. Invalidate it when the selection or target set changes. The editor no longer migrates legacy stacks. |

Keep existing identifiers and file paths stable for saves and compatibility patches. For new symbols, use `DI_` and match the feature's existing prefix, including case. Examples include `DI_ce_`, `DI_pins_`, `DI_tm_`, `DI_AS_`, `DI_AC_`, `DI_fe_` and `DI_dl_`. Use a lowercase prefix for a new feature. Keep new helpers in the corresponding CK3 folder alongside the feature they serve.

## Verify a change

1. Add English labels and synchronize all nine languages. Preserve existing translations. Use UTF-8 with one BOM, LF and a final newline for CK3 text assets.
2. Run `python -m di_updater.maintenance.validate_mod "$mod"` from the updater and `git diff --check` in each changed repository.
3. For updater changes, run `./run_tests.ps1` from the updater's PowerShell prompt.
4. Restart CK3 in debug mode and exercise the affected workflow. For roster changes, import overlapping groups twice with one existing pin unchecked. Try a filter, **Edit Selection**, a living switch and succession.
5. Run `python -m di_updater.maintenance.state_audit "$mod" --log "$mod/../../logs/error.log" --details`. Review the full log for other errors. Hot reload can retain obsolete flag names.

For a state warning, check the identifier type and its actual reads and writes. A variable and a flag with the same spelling are distinct. The updater's `maintenance/state_exceptions.py` holds the reviewed cases where CK3 cannot see a GUI or localization reference or an old save supplies the value. Base DI's generated event uses those exceptions. Older patches still depend on `DI_fix_variable_error`.
