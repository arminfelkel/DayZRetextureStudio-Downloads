# DayZ Suite — User guide and reference

**Edition 0.9.9.9.85 Alpha · 26 December 2026.** This guide describes the Linux/Bazzite development source package. The last public Windows portable release is .40; its interface is different. No Windows .85 build or in-game verification is claimed.

## Quick start

1. Install the required Qt 6 Widgets/OpenGL/SVG/SQL/Concurrent, OpenCV, C++20 compiler, CMake, Ninja and Python 3 development/runtime dependencies in your build environment. Extract the complete `DayZSuite-0.9.9.9.85-alpha.zip` into a writable directory.
2. On Bazzite use your configured `dayz-dev` distrobox. Build and run from the extracted source directory:

   ```bash
   distrobox enter dayz-dev
   cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
   cmake --build build --parallel 4
   ./build/DayZRetextureStudio
   ```

   On a smaller machine reduce the parallel build count. The source ZIP is not an executable distribution.
3. Start on **Home**. Use **Rescan** to discover installed DayZ and Workshop archives; add an asset folder if required. Only use game/mod material you are authorized to edit. Choose Retexture Studio, Item Studio or Vehicle Studio from the upper tabs. The left Asset Library and bottom Resource Library are shared; properties and wizard tools live in the right-hand dock.
4. Open **Collection Wizard → Mod setup**. Create or open a unified `.dzcollection`, enter mod identifier, display name, author, version, description, master classname prefix and export destination. Choose a performance profile suitable for your RAM. Use **Save project** to save the unified file, and **Save as…** for a separate copy.
5. Under **Collections**, choose **Retexture**, **Item configuration** or **Vehicles**, add/import a saved collection or select an existing entry. The right-hand **Collection Wizard Tools** change with the selected studio. Do not confuse a complete set with one item in it.
6. Complete the collection tools, save each editor's changes and save the master project. Under **Export settings**, choose the output files and delivery options. Under **Review & export**, resolve warnings, acknowledge saved-revision export and click **Export Mod**. Inspect the actual report and test the mod in DayZ.

## Retexture Studio

- Find a P3D by source, category and capability; the model may have several original colour variants and texture slots. A visible preview alone does not establish a valid class override.
- Choose the actual original texture slot and colour reference. Import a pattern, texture or solid colour as artwork; use smart retexture to preserve UV details, or full replacement deliberately. Adjust scale, rotation, offsets, opacity, brightness, contrast and detail. Keep normal/ambient maps and functional textures where needed.
- Use component masks to protect zippers, straps, buckles, kneepads or other details. Edit masks on the UV or 3D view, use brush or polygon selection, inspect protected pixels, apply recolour to masked components and save. Use undo or cancel to recover a draft.
- To create another camouflage set from an existing one: **Collections → Retexture → select set → right Tools → Duplicate selected set…**. Name it, choose **Set settings → Choose / replace artwork…**, review its equipment/UV masks, select the desired texture and **Add / save variant**. Save the master project. **Gameplay** controls the selected set's supported item settings.
- To configure a retextured item, select its saved appearance and choose **Configure in Item Studio**. It must link to the same verified generated classname; do not make an unrelated second class by accident.

## Item Studio

- Select the original class/model in the shared Asset Library, or link a saved Retexture appearance. Verify the source and use **Link retextured item** when the matching generated appearance is available. **Create inventory-only variant…** produces a different inherited item in its original colour; pending recolour plans do not bypass export verification.
- At **Edit slots… → New slot / icon**, choose a single compatible item, a compatibility group or an installed native slot. Enter a slot suffix, inventory label and count. Choose **Internal inventory slot** for a container slot. Add slots, review the proposed inventory, and save. Distinct new slots get unique IDs; use the Slots tab to edit existing ones.
- One-click groups include pills/tablets and bottles, injection pens, blood/saline bags, bandages, and tools. Installed Workshop items are candidates only after their server source/configuration is available and verified. Native slots can already accept a modded item that declares the matching inventory slot (for example, knife sheath or tool slots). Review the actual compatible class list, not just its group name.
- Set **Apply settings to** to the selected item, linked retextures or the entire verified family. The last option includes original installed colour siblings and linked appearances. **Family settings → Apply all inventory settings to family…** copies slots, compatibility, icons and dimensions from the chosen representative after confirmation. Check the affected class count.
- From the **Slots** tab use **Fill missing icons…** to review decoded installed icon suggestions. Existing explicit icons stay unchanged. Manually assign any unresolved icon by browsing the installed icons, then save both the module and unified project.

## Vehicle Studio

- Choose the source model and open the vehicle or its collection. Verify the chassis and detachable panels; use **Resolve source classes…** and diagnostics for unclear sources. Select **Select exterior / chassis** only for identified paintable geometry.
- Paint surfaces with colour or UV artwork and protect details with masks. Apply decals to the intended surface and verify orientation and scale. Factory overlays, glass, lights and other functional sections should remain original unless the mapping is independently verified.
- Open **Review / export preview…**. Compare **Final export preview**, **Painted draft (all edits)**, **Original model**, masks and **Shared UV coverage**. Resolve a shared hidden selection using common verified paint/decal layers or **Transfer overlay artwork…** to a verified writable surface, with explicit review. A possible shared-selection warning is not proof of a conflict.
- Save the design to its collection, then export from the master wizard. A partial verified vehicle may include base paint while an incompatible decal remains omitted; inspect the per-surface report. Do not treat the presence of a vehicle PBO as proof that every surface was included.

## Export and verification

- **Export settings** is the single menu for mod descriptions, classnames/dependencies/types.xml, item/vehicle details, collages, project backup, unpacked PBO source, final pre-PAA PNGs, combined types, vehicle verified-only policy, economy usage, optional attachment/spawnable drafts, Workshop ZIP, versioned delivery folder, server addon list and optional signing. Review details only when needed.
- The table **Collection names and PBO filenames** allows independent names. Double-click the collection title or PBO filename to rename it; the Item configuration default is `inventory.pbo`. Existing custom aliases are retained. Internal addon IDs, slot IDs, references and classname prefix strategy do not change when a PBO filename changes.
- In **Review & export**, check readable modules, saved host counts, missing/default icons and vehicle review hints. Double-click an actionable warning to open its host/slot or vehicle surface. After making changes, save again. Family coverage is finally verified against installed source classes at export.
- Select the saved-revision acknowledgement. Choose verified subsets only if you accept and inspect the omitted edits. A module failure, cancellation, missing required class, conflicting classname or unsafe export blocks combined publication; existing mods are never overwritten. Do not weaken a validator to force inclusion.
- A successful export creates `@ModName/addons/*.pbo` and selected `Extras` files. Confirm actual PBOs, generated classes, linked item identities, economy entries, required addon dependencies, validation/report details and signing status. Install with the original required dependencies and verify gameplay, inventory, textures, vehicle damage states and economy in DayZ before distributing.

