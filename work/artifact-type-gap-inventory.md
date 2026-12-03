# Artifact Creator type inventory

The installed CK3 files define **69 artifact types**. DICM exposes **27 creation choices** covering **24 native types**, leaving **45 native types** absent from the picker. Small and medium boxes both use `box`. Cabinet, divan, and table all use `cabinet`. The crown uses `helmet`, and the two shield choices use `wall_shield` and `wall_shield_special`.

| Area | Missing | Options and native type IDs |
| --- | ---: | --- |
| Weapons | 4 | Longbow (`longbow`), composite bow (`composite`), bow (`bow`), crossbow (`crossbow`) |
| Personal artifacts | 9 | Simple crown (`helmet_simple`), simple regalia (`regalia_simple`), Seal of Investiture (`seal_of_investiture`), generic trinket (`miscellaneous`), court-to-inventory fallback artifact (`miscellaneous_when_not_court`), badge (`badge`), ring (`ring`), animal trinket (`animal_trinket`), bird feather (`bird_feather`) |
| Books and libraries | 4 | Court book (`book`), chronicle (`chronicle`), inventory journal (`journal`), library item (`library_item`) |
| Pedestal displays | 9 | Court Seal of Investiture (`seal_of_investiture_court`), jug (`jug`), display brooch (`brooch_pedestal`), display necklace (`necklace_pedestal`), bowl (`bowl`), plate (`plate`), urn (`urn`), display scepter (`scepter_pedestal`), generic pedestal display (`pedestal`) |
| Court furniture and sculptures | 4 | Sculpture (`sculpture`), scientific apparatus (`scientific_apparatus`), tun barrel (`tun_barrel`), special throne (`throne_special`) |
| Wall displays and trophies | 7 | Animal skull (`animal_skull`), small hide (`animal_hide`), large hide (`animal_hide_big`), generic large wall display (`wall_big`), generic small wall display (`wall_small`), large religious icon (`wall_icon_court_large`), small religious icon (`wall_icon_court_small`) |
| Alchemy | 3 | Elixir (`elixir`), panacea (`panacea`), philosopher’s stone (`philosophers_stone`) |
| Tournaments | 3 | Pas d’armes token (`pas_darmes_token`), pas d’armes spurs (`pas_darmes_spurs`), tournament favor (`tournament_favor`) |
| Domicile artifacts | 2 | Creature (`creature`), curio (`curio`) |

## Implementation notes

- The four bow types, ring, bowl, plate, urn, pedestal jewelry, books, and hunting trophies have vanilla creation examples. DICM also retains a debug-only large hide constructor. The hide is absent from the current picker.
- Banners and wall-mounted weapons are example visuals for the generic wall display types. Reliquaries and gemstones are example visuals for generic pedestal displays. A single native type can support several useful picker options.
- The simple crown and regalia types omit the feature requirements of their regular counterparts. Special thrones omit the regular throne’s required materials. The court-to-inventory type exists as a fallback for court artifacts, so it can be handled by the corresponding artifact’s creation logic.
- Creature, curio, and library item have dedicated slot types. Check their ownership and display conditions when adding them. A registered type alone does not establish availability for every character or DLC setup.
- Named artifacts are a separate expansion. For example, Excalibur has its own creation effect even though the Creator already supports generic swords. The 45-type count excludes named historical artifacts and extra visual variants of supported types.

## Source files

- DICM `common/scripted_guis/DI_artifact_sgui.txt` and `common/scripted_effects/DI_artifact_effects.txt` contain the current picker and creation routes.
- Installed CK3 `common/artifacts/types/00_types.txt` contains the native types, slots, and required features.
- Installed CK3 `common/scripted_effects/00_ep1_artifact_creation_effects.txt`, `01_ep1_court_artifact_creation_effects.txt`, and `01_exp1_historical_artifacts_creation_effect.txt` contain examples of personal, court, and named-artifact creation.
- Installed CK3 `common/artifacts/visuals/00_court_artifacts.txt` and `domicile_artifacts.txt` contain relevant visual variants.
