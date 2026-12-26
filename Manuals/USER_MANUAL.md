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



## Detailed reference

### Project management and interface

The Home Close project command closes the open master project using the same save/discard/cancel guard as the three editors. It does not remove saved files. If disabled, finish the current operation or open a project. Do not close or force-stop the application while an export is writing its staging files.

The four master tabs are **Mod setup**, **Collections**, **Export settings** and **Review & export** (no numbered step labels and no separate delivery/export wizard). Under Collections the submenus are **Retexture**, **Item configuration** and **Vehicles**. Retexture's right tools are Equipment, Set settings, Gameplay and Tools; Item configuration has Items / rules, Inventory slots, Dimensions, Family settings and Tools; Vehicles has Vehicles, Paint settings, Gameplay and Tools. Click a heading or a saved item to enable its matching actions. The Properties dock can float or dock; restore the Resource Library when choosing artwork. Wizard tab, columns and per-studio dock preferences can be restored. A disabled action's tooltip explains the required selection or operation.

Unified collections embed native modules and cached resources. Legacy `.dzcollection`, `.dzitems`, `.dzvehiclecollection` and supported vehicle projects can still be imported/opened. Keep originals and backups. Removing a retextured appearance with a linked inventory configuration requires removing its linked configuration first; deletion never silently drops rules. Rename collection display names independently from source addon identifiers. Classname prefix is set once in Mod setup; use a stable unique prefix and variant names, e.g. `RC_MountainBag_Winter`. Existing module prefixes are retained when the master field is blank. Renaming classes requires rechecking economy entries and dependencies; filename aliases do not rename classes.

### Retexture editing and review

Use the original source variant chooser to avoid retaining unwanted camouflage from a different base. A P3D can have ground, male/female, worn and separate functional slots. A texture slot may correspond to more than one hidden selection; preserve original textures unless a verified override is known. Normal/ambient/material lighting and 3D scenes are preview aids; the colour texture is the exported artwork unless an independently supported material route is selected. A preview-only feature is not an export guarantee.

Use the library tabs Patterns, Textures, Masks, Decals and Materials. Organize files in folders; import an image rather than replacing the actual original PAA unless replacement is intended. The UV view is useful for text and badge orientation, seamless repeats and edge details; the 3D view is useful for fit and protected components. Decal layers have placement, scale, rotation and opacity; check all model variants before applying a set-wide change. Keep a separate backup before syncing all variants or masks. Preview-only helper-triangle cleanup never modifies original mesh/export evidence; use model diagnostics when a Gorka or other garment looks incorrect.

Set settings control the selected set; per-item or texture-slot overrides may remain more specific. In Gameplay review inherited durability, insulation, footprint and cargo dimensions where supported, rather than blindly applying a value to incompatible assets. Inspect the original versus proposed inventory. Check export previews and optional final PNGs for texture differences, mask retention and orientation; PAA compression can change appearance.

### Inventory configuration reference

Host = item receiving an attachment; compatible child = item accepted in the slot; native slot = a named installed CfgSlots definition; dedicated slot = a new unique named slot added by the export. Each internal dedicated slot accepts one item at a time. Extra visual 3D positions remain preview-only unless there is an existing verified proxy; no new mesh is generated. A slot whitelist is based on verified class configuration or native slot identity, not arbitrary model filenames. Installed source list must match the server's actual dependencies. New/updated Workshop content may require rescan, group review and reapplication before export.

For mountain backpacks or cargo pants, open a representative, choose the entire family and confirm the affected class list. This intentionally patches the original installed colour variants in the generated mod as well as eligible retextures, not the installed game files. For a retaining-only override choose the linked-retexture scope instead. When validation reports family settings differ or a new sibling, select the intended representative and reapply all settings; check the number of affected classes and save. Do not use class prefixes as the family definition.

For a first aid kit, create e.g. several Pills, Pens, IV bags and Bandage slots; select the appropriate reviewed compatibility groups, set labels/counts and choose installed icons. Each compatibility group may contain several child classes. Native slots are useful to inherit established compatibility, but an extended native slot may affect all items declaring it. Review source dependencies and do not assume arbitrary new medicine mods auto-match. An explicit group or custom group can be updated as installed types change.

For a protector case, link the saved retexture and verify its original class. Add sewing kit, leather sewing kit, whetstone, cleaning kit, duct tape and battery slots as appropriate. If **Slot already exists** appears, use a unique suffix or edit the existing slot. In .85, **Fill missing icons…** proposes actual decoded installed icons, including representative repair/cooking/medical icons. Confirm them individually. If no compatible installed image is verified, leave the warning visible or manually pick a valid icon; never invent an image reference. FirstAidKit and SmallProtectorCase verified derivatives use the containers economy category; original inventory patches do not automatically create new economy types.

### Vehicle paint reference

Verify the actual vehicle source class, panel classes, source texture and material routes. The original model checksum guards saved paint assignments. A moved archive may be relinked only after model identity is reverified. Chassis panels, detachable doors, hood/bonnet and trunk/boot can share a texture or hidden selection. Paint all linked portions consistently where required. A texture reference alone is insufficient if the configured selection or material route cannot be proven.

Use saved masks to protect trim, lamps and windows. An incompatible decal on shared UVs can be transferred to a verified paint surface or shared as one common layout only after reviewing the overlap. A factory overlay without a writable selection cannot simply be overwritten. Compare UV coverage and final preview; if only base paint is verified, the review lists unresolved decals and retains the draft. .85 improves navigation, not guaranteed automatic recovery of the remaining HMVEE surface. Vehicle assembly/spawnabletypes settings are optional drafts and must be tested with the server's real CE setup.

### Packaging and server checklist

1. Save all modules and the master revision. Confirm the mod identifier is valid and choose a new output folder/name if an existing output would be overwritten.
2. Review unique class and addon identities, the stable prefix, PBO aliases, economy flags and required addon sources. Choose output extras based on your distribution needs, and keep a project backup. Do not use an unknown server addon list as proof of compatibility.
3. For a strict complete export turn off verified-subset acceptance. For a deliberate partial export, record omissions; partial means some paint/items did not pass verification. No failed module is silently published in a combined mod.
4. Read `Extras/Validation_Summary.json`, `Release_Manifest.json`, export reports and any `Export_Failed_*.txt`. If reported as unsigned, sign with a locally configured trusted tool/key if needed; never share private keys. A Workshop ZIP contains runtime files; it does not upload to Steam.
5. Compare expected versus verified generated type names, economy categories, item rules and vehicle surfaces. Inspect missing/default slot icon warnings and PBO count. Check actual file presence, not just the progress percentage.
6. Test loading the mod with its required dependencies, verify RPT logs, loot spawning, attachment behaviour and icons, cargo and item size, texture orientation, vehicle panels/damage, restart persistence and removal. Only after testing should you deploy to your live server.

### Troubleshooting

| Symptom | Next action |
|---|---|
| Cannot link a retextured case or kit | Open the saved Retexture appearance, verify its actual original class/model, hand it to Item Studio, save both modules. A missing generated classname still blocks export. |
| Family member differs | Open the intended representative, apply all inventory settings to the verified entire family, check the class count and save. |
| Missing/default icons | Open the issue in Studio, use the exact slot or Fill missing icons; check the proposed image and choose a valid installed reference. |
| Vehicle surface blocked | Check source class/selection binding and UV coverage in vehicle review. Resolve or accept a specifically documented verified subset. |
| Long export/error report | Use the scrollable Review & export report and Copy/Open failure report; do not dismiss an unverified result as success. |
| Distorted garment / model | Inspect original source, ground/worn model and Model diagnostics. Preview cleanup is deliberately conservative; .85 does not certify a particular Gorka render. |
| No build or source discovery | Check build dependencies, run the native build; make sure DayZ/Workshop archives are installed, rescan and wait for class verification. |
| PBO filename duplicate | In Export settings double-click the offending filename, choose a unique alias, then save. |

### Release validation and limitations

The .85 source ZIP passed archive integrity, 105/119 Python regression scripts (14 pre-existing historical failures), and 20 master packaging/delivery tests. The native C++/Qt build, GUI, installed DayZ asset and runtime tests remain pending. The actual 11 backpack icon assignments, HMVEE shared UV decal and Gorka preview need local verification. No source/model geometry from the game is distributed. DayZ Suite is an independent community tool, not an official Bohemia Interactive application. Use only authorized assets.
