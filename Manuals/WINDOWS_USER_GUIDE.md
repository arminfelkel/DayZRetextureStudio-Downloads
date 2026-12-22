# DayZ Retexture Studio — Windows User Guide

**.40 — improved texture-slot verification:** Review, collage and export share the same validated mappings; existing project content, masks and settings are retained. See the [complete manual](USER_MANUAL.md).

**Vehicle Paint Studio:** See the [complete user manual](USER_MANUAL.md) for current vehicle painting and preview workflows.

**Per-texture export (.23):** In Collection Wizard → 05 Export → Preview / edit items in set, select a model and its original PAA. Slots with assigned UV masks are marked and preferred. Choose Automatic / saved settings, Retexture this texture or Keep original texture. Keep other unassigned slots original retains the other unassigned surfaces without replacing their saved edited slots, source settings or masks. Save project. Automatic mode retains unassigned, unconfigured references only if the exported class independently verifies its original array; ambiguous or explicitly edited unresolved slots still block export. Existing projects default to Automatic; no masks or settings are migrated or deleted. With larger performance profiles, the total export cache is shared among decoded sources, automatic masks, source analysis and identical final PAA encoding. The report distinguishes stages (configuration, decode, masks, rendering, encoding, writes, PBO, photography, backup).


**Export compatibility and RAM fix (.22):** High Quality now reads available Linux RAM from procfs, displays the detected budget in the report, and shares decoded original textures across models only for an unambiguous identical archive member. A colour surface not present in any fully verified selection array can retain its original path; no new texture or guessed override is created. Ambiguous classes, incomplete configurations, or explicit saved edits to a non-editable slot still block that model, and at least one verified texture must export. Saved masks are retained on settings-only saves; the report differentiates manual masks, intentionally disabled or empty masks, automatic fallback, and missing required masks. Vanilla Central Economy uses weapons for verified weapon attachments and CfgMagazines; other unknown categories remain warnings.


**Faster mod export (.21):** In Export Mod choose the export performance profile (defaults to Settings → Performance profile). Lightweight uses one pixel/compression worker and up to 128 MiB of decoded texture cache; Balanced uses about half the logical CPUs (up to 12) and up to 1 GiB; High Quality uses all but one logical CPU (up to 32) and up to 6 GiB. The real cache allocation is capped at one third of currently available RAM after a 512 MiB reserve; it can be smaller or zero. These are performance settings, not texture quality settings: full resolution, masks, PAA encoding and verified class rules are unchanged. One configuration scanner reuses the parsed index where possible, with the old verification fallback; original decoded textures and material metadata are reused during the export. Export_Report.txt includes worker/cache usage, scan reuse, cache hits and elapsed time. GPU photography, disk I/O and final PBO packing remain separate; actual speed depends on assets and hardware.


**Large variants and safe renaming (.20):** In Collection Wizard, tab 05, select the duplicate and click **Rename selected variant…**. Or load it, change Variant name in Set settings and click Add / save variant. Both rename the existing record in place, preserving its models, mask data, source choices, overrides and gameplay; the applied texture name remains separate. An existing name is rejected. Use Duplicate selected set or Add to collection → Create new variant to create another variant. Duplication imports artwork in the background and does not reopen the item editor; new-item mask preparation reports progress. Save project after any rename or duplication. Test on a backup copy first.


**Safe collection editing (.19):** Right-click an asset or use Add to collection to append to the active variant, another variant, all variants (confirmed), or create a new named variant. Existing model records, artwork, source choices, slot overrides, gameplay and embedded masks are retained; duplicates are skipped. New equipment uses the target variant's base settings. Newly painted masks are staged separately and embedded for verified matching original UV slots; if the source differs, reopen the new item in Studio and save its item changes. Explicitly edit a saved item to change its settings; adding a duplicate does not update it. To select the active variant use Menu → Active variant or load it in the wizard. The header shows project / variant, unsaved changes and pending queue. Ctrl+S saves the project, Save project as… saves a separate copy. Each overwrite first writes the previous complete project in the sibling `<filename>.dzcollection.history` directory (Menu → Project history…). History is not automatically deleted; ensure sufficient disk space. If a backup fails, the original is not replaced. Close Wizard keeps queued models; commit deliberate draft edits via Add / save variant. Confirm any intentional removals or replacements. Opening another project or exiting with unsaved work prompts for confirmation.


[Documentation index — all six languages](../README.md)

**Windows package status:** 0.9.9.9.40 Alpha Windows portable; hardware and in-game smoke testing remain necessary.

**Large collections:** there is no fixed project size or model count cutoff. Projects use a single self-contained binary container, with raw deduplicated PNGs and compact metadata. Older JSON projects open and are preserved as a .legacy.dzcollection backup on first save. Earlier Studio versions cannot read the new binary file. Opening and saving large projects requires adequate free disk space for a temporary cache and atomic save; migrating a legacy JSON file also needs enough memory for its existing JSON representation.

**Language:** Open Settings / Language and select English, German / Deutsch, French / Français, Spanish / Español, Russian / Русский or Traditional Chinese (zh-TW). The preference is saved; the displayed UI is translated where catalogued. Untranslated diagnostics and technical identifiers remain English; asset paths, classnames, project data, PAA/PBO and gameplay values are not translated. If Chinese glyphs are missing on Linux, install a Traditional Chinese-capable system font (for example Noto Sans CJK TC); Windows needs a Chinese-capable system font. Switch back to English at any time.

## Live editor and export verification
- All texture adjustment controls remain available. Editing a fabric detail control selects Fabric-preserving mode when the current mode does not generate detail; editing colour, strength or masks exits clean-artwork mode. Changing size or rotation of fitted artwork selects tiling. These are explicit edit-time transitions, not changes to previously saved presets.
- Changes to an active verified collection item are saved before opening the collection/export workflow or moving to another asset/slot. If the save fails, the workflow stops rather than using stale settings.
- The export report lists each texture's effective preset, mode, fitting, UV orientation and the final pre-PAA SHA256. Saved item previews are compared when available. For visual inspection, enable **Keep final pre-PAA texture previews (PNG)**.
- Studio lighting, custom normal and ambient maps, PBR lighting and triplanar remain viewport-only; original DayZ material references are retained until a verified exportable material pipeline exists.


## Requirements

- Windows 10 or 11 (x64), current graphics drivers and hardware/driver support for the application's OpenGL requirements.
- DayZ assets and any installed Workshop content you are permitted to retexture.
- Bundled Python, Qt, OpenCV and runtime DLLs; no separate installation intended.
- The portable Windows ZIP from the official Releases page.

## Installation

1. Download the portable ZIP from [official releases](https://github.com/arminfelkel/DayZRetextureStudio-Downloads/releases) .
2. Extract the entire portable ZIP to a writable local folder.
3. Keep all bundled runtime folders and DLLs with the executable.
4. Run `Run-DayZRetextureStudio.cmd`. Windows SmartScreen warnings may appear for an unsigned alpha; do not bypass warnings unless you trust the source and build.
5. Allow the asset-index loading window to finish. If nothing is indexed, add DayZ/Workshop folders from Assets and use **Rescan**.

## Interface — 2026 workspace

The left **Studio Tools** column contains asset search and project navigation. The middle column has the command bar, the main 3D viewport, model/texture thumbnails, and the **Pattern Library** below. The right **Texture Properties** inspector has expandable sections for the selected model, texture slot, pattern, colouring, masking and export. The bottom information strip shows project, selected asset, texture slot, collection state and Ready/Loading; it does not display GPU or VRAM telemetry.

**Main commands:** Open Project loads a saved collection; Collection Wizard manages items/variants; Add to Collection queues or saves the current edit as appropriate; Rescan refreshes asset discovery; Studio Lighting controls the preview; Export Mod opens the packaging workflow. More Tools holds secondary options.

## Advanced 3D studio (.89)

Use **View → Environment** to choose a procedural 3D environment or the existing gradient/custom image. **Render mode → PBR material preview** uses existing normal/ambient maps and adjustable global roughness/metalness. **Texture projection → Triplanar (Preview)** projects an imported repeating pattern on the selected material in object space. These effects are live preview only and not exported to DayZ. The normal UV result remains authoritative.

**Settings → Native glass (experimental)** requests the Windows 11 22H2+ system backdrop for workflow-dialog frames while keeping the Qt client opaque. Windows 10 and unsupported configurations retain the ordinary readable glass style. Default is off; open a new dialog after changing the setting.

## Typical retexture workflow

1. Search for a `.p3d` model in **Asset Library** and select it.
2. Select the correct source material/variant (`CB`, `RG`, or another supplied variant, if present) in **Texture Properties**. Preview the original source before applying a pattern.
3. Use the **Pattern Library** to import or select a camouflage PNG/JPG/BMP, then adjust scale, rotation, offsets and detail preservation.
4. For Velcro, pockets, zippers and other regions to preserve or recolour, use **Component Protection**. Brush/erase or use lasso/polygon tools; right mouse drag pans the image when zoomed, mouse wheel zooms. For a garment with separate belt, pads and zippers, use **3D model** in the mask editor. Choose **Colour picker → Connected component**, click each component, and adjust reach/range if the selection spills. Use **Brush / eraser** for narrow zippers; left drag protects, middle drag erases, Shift+left drag rotates. The UV tab retains exact lasso editing. For black, grey or other colours use **Colour picker**, **Whole texture** or **Connected component**, and independently adjust colour and brightness tolerances. Increase brightness tolerance to include shadows/highlights; reduce it for a specific grey. Use **Replace mask** then **Reverse mask** to protect everything except the selected colour. Review the red overlay, then save/apply the mask.
5. For mirrored patch lettering, use **Mirror final texture for DayZ UV / patch text** only on the affected texture slot, check both editor preview and exported DayZ result. The in-game patch UV direction is not fully verified across all models.
6. Open **Collection Wizard** to add items, set classnames, variants, insulation/durability/inventory settings and save the `.dzcollection` project.
7. Export Mod generates supported mod outputs; verify `config.cpp`, classnames, `types.xml`, any generated PBO, report and generated images. **Packing is not signing or Steam Workshop publishing.** Test the mod on a local DayZ server/client before release.

## Troubleshooting

**White or blank 3D viewport:** This was observed on one Windows PC and was *not* reproduced on another; the cause is unresolved. Update graphics drivers, check that the app runs on the intended GPU, confirm `platforms/qwindows.dll` is present, try a normal local directory rather than a network folder, and record the Windows version, GPU model, driver version, OpenGL renderer/version (if logged) and any terminal/log output. Do not assume this is a general Windows bug or that it is resolved.

**Missing Qt DLL or "platform plugin could not be initialized":** Extract the entire ZIP, including `platforms/`, `sqldrivers/` and runtime DLLs. Don't copy only the EXE.

**Python not found / ODOL helper fails / no PBO:** Run the bundled launcher; confirm `python/python.exe` and `odol_helper` exist next to the EXE. Inspect the export report for additional errors.

**Asset library empty or stale:** Check the source directories and run Rescan. The cache is saved under the user's application data directory.

**Dialog clipped, blank or poorly scaled:** Try Windows display scaling 100–150%; check text readability, scrollbars and DPI on all monitors. Record a screenshot for diagnosis.

**Manual package validation checklist:** Fresh Windows 10/11 extraction, launch, scan status, asset selection, 3D rotate/pan/zoom, material source preview, pattern import, mask editor, Collection Wizard, collection preview, return to editor, PBO export test, and closing/reopening the application.

## Notes

The glass-themed interface is implemented primarily with Qt styling. Native Windows 11 Mica/Acrylic compositor blur is **not** a dependency and isn't guaranteed. Only the startup loading overlay uses true window translucency where supported.

### Automatic verified-subset export (.91)

Export Mod automatically packs verified classes without asking for partial-export confirmation. Read Extras/Export_Report.txt for packed and excluded models. Texture-only outputs and failed-class PAAs remain under Extras; they are not included in the PBO. No empty PBO is created when no verified classes survive.

### Export compatibility audit (.92–.94)

In Asset Library / Search, select P3D models or enter a source/category/search filter. Use **Audit** to check selected models, the next 25 unchecked results, or all matching models in cancellable background batches. Statuses are cached in the existing asset database. Asset rescans retain matching previous icons, but mark their results for re-audit; changed model identities need a new audit. Hover over the icon for a plain-language compatibility explanation. After upgrading to .94, rescan once to index configuration header files, then re-audit. Previous icons are retained but marked for re-audit due to the new parser. Use the export status filter or save a compatibility report. When the entire audit finishes, a summary dialog offers Save Report or Close. Cancelled audits show their partial totals. Save Report includes all cached audit results. Mod-ready means a qualified class with named selections and a decodable editable texture set was found; the final export still validates the selected variant, masks and gameplay. Functional light images are preserved during collection export. When no verified 3D collage is available, the actual exported UV texture may be shown as a labelled fallback.

## Gameplay categories and bulk editing (.97)

Open Collection Wizard → 04 Gameplay. Tab 03 Set Settings now contains only texture/set controls. Select Clothing & Gear, Infected / Zombies, Animals or Vehicles. Select an equipment row, optionally Copy selected row, tick HP, Insulation or Cargo, and Apply to all to update only those fields in the current group. Original explicitly inherits the source class; legacy clothing defaults remain effective for rows not edited. For cargo, both dimensions must be positive or both Original. Select a creature model and use the preset or individual values; Apply to all in this group copies its current profile only to matching creatures. HP 0 and multipliers of 100% inherit original values. Add/save the variant and save the project. Export Report identifies unverified or saved-only parameters. Creature mods require in-game testing and appropriate server spawn configuration. Vehicles have no speculative gameplay override.

## Resource categories (.98)

Hover over Patterns, Textures, Masks, Decals or Materials for a description of the category's actual action. Use Ctrl/Shift-click for multiple resources, then Move to folder (within the category) or Move to category (choose category and an existing destination folder). Moves do not overwrite same-name images; skipped resources stay in their original location and favourites/recent history follows successful moves. All five categories are available in the Collection Wizard artwork selector; saved project textures remain embedded. Materials currently affect only the 3D preview.

## Component protection (0.9.9.9.23)

The original UV texture is on the left; mask controls are in the scrollable right inspector. Select **3D model** for a simplified software preview. Use Colour picker and Connected component for a local belt or pad, adjust independent colour/brightness tolerances and reach, then Add/Subtract/Replace. Use **Reverse mask** to invert the visible-pixel mask and Undo to revert it. Save and apply persists the full-resolution UV mask. Lasso tools remain on UV texture. The main Studio viewport retains OpenGL; the mask window uses no additional GL context.

## Collection controls (0.9.9.9.23)

In Collection Wizard → 05 Export, select one or more variants and use **Move selected up/down**. In **Preview / edit items in selected collection**, choose the equipment and original colour UV slot, then **Use current editor settings** to copy the current Studio adjustments into that slot. Enable **Include editor artwork** only when you want to replace the saved pattern as well. The preview refreshes automatically, or click **Refresh preview** to regenerate it from saved settings. Save the project to keep the changes.

The small up/down arrows in the bottom-left of the collection preview move to the previous or next saved variant. The counter indicates your place in the list. Your model and UV slot remain selected if the same model and slot exist there. Save the project after applying changes to any variant.

## Decals, component appearance and preview geometry (.5–.12)

Use Decal layers for independent artwork on the selected UV slot; add from the Decal resource library, place on UV or 3D surface, resize using the Logo size control or corner handles, rotate, blend, duplicate or mirror placement, and replace artwork independently of the base pattern when duplicating a collection. Shared UVs can repeat logos. In Component Protection, use Component colour / detail… to opt into texture-aware Black/custom/pattern-match recolouring, and adjust texture detail, fine fabric and dark-detail protection. Save and apply and save the project. Preview and export use the same texture settings. The .11 spinbox arrows are restored across themes. .12 hides only strongly verified detached helper triangles in ODOL previews (including the reported Mountain Backpack candidate); source geometry/export is unchanged. The real asset and physical Windows GUI still require user testing. If necessary, set DAYZ_STUDIO_SHOW_HELPER_FACES=1 before launching to compare.


## Advanced Intelligent 3D Masking

Open **Protection → Edit component protection mask…** and choose **Advanced Intelligent 3D Masking** (or **Classic UV / Colour Masking** for the original editor). Select a colour texture slot and a loaded 3D model. Neutral geometry lighting reveals dark surfaces. Click a visible triangle: **Smart surface (angle)** follows adjoining faces until a sharp edge; **Connected geometry** follows edge-connected faces, **UV island** stops at UV seams, and **Entire material slot** selects the active slot. Cyan previews the pending region, including connected hidden faces; Isolate selection hides other geometry for inspection. Change the angle, grow/shrink UV edges, and choose Add, Subtract or Replace. Click Apply selection, inspect the red protection overlay or UV tab, then Save and apply. Undo/redo and classic tools use the same saved mask. Shared UV pixels can still affect other surfaces; out-of-range/tiled and degenerate UV triangles are skipped. This is geometry-assisted selection, not semantic AI.

**Mouse navigation (.18):** Left-click starts a selection; Shift-click adds more surfaces to the same cyan preview. Left-drag (with or without Shift) rotates; right-drag pans; wheel zooms. Change angle or selection mode to recalculate all picks. Turn off isolation to pick hidden areas. Apply selection once for the combined region, then Save and apply. Classic tools are unchanged.

**Enhanced 3D detail (.18):** The Advanced editor starts with Enhanced surface detail: original colour, available normal and ambient maps, lifted shadows and translucent masking. Neutral geometry lighting and Original texture remain selectable. Wheel zoom targets the cursor (up to 12×), Fit model resets it; Show triangle edges reveals true polygon boundaries. Fine surface stops at angle limits and UV seams; Single triangle selects exact faces, including Shift-click additions. For bolts, seams or grooves baked into texture or normal maps, use Brush / eraser on the close-up 3D model or UV tab. Maps, mesh and export are unchanged. **Save project** is available next to Open project, directly in Menu, and via Ctrl+S; an existing project is saved to its current path, a new project asks for a filename, and pending verified item edits are saved first.

## Vehicle Collection Wizard (experimental)
Add your vehicle design from Vehicle Paint Studio, or import a saved .dzvehicle project. Open or save a .dzvehiclecollection from the main project menu. Resolve exact vehicle and panel classes, set verified damage values, duplicate variants, inspect the read-only 3D export review, and export the verified collection with the selected documentation and collage options. Original projects and existing masks are not rewritten by import. Test with a backup. TIFF images are not supported by this Windows package; convert them to PNG before importing.
