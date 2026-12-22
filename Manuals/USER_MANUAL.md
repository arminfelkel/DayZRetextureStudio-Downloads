# DayZ Retexture Studio - Complete User Manual

**.40 — targeted named-slot recovery:** the two models still excluded by .39 now have a source-class/geometry-verified repair path. Separate duplicate texture references by their complete named surfaces, preserve inherited unedited texture entries, and expose the verified missing body section only when its texture is selected. Review, export and photography use the same physical UV mapping. Existing collection records and PAA encoding remain unchanged; check the exported models in DayZ.

**.39 export recovery and collage performance:** the read-only review and exporter recover the exact shared-folder body map and verified one-to-one source-class UV aliases. Existing stored masks, slot presets, settings and explicit slot choices are not migrated. Known conflicting selections still block export with physical texture diagnostics and verified alternate source classes, if available. Collages reuse the export model/configuration index, cache preview images and render smaller tiles for large collections; full-resolution PAA exports are unchanged.

**.38 selective export:** saved texture assignments and individually authored numbered masks are recovered without rewriting projects. Review and export both check the named surface mapping before recolouring. Known conflicting mappings are blocked; unavailable selection geometry is explicitly unverified. The export report lists original and replacement paths by configuration index.

## Vehicle Collection Wizard (.37 Alpha — experimental Windows feature)

Use **Add to vehicle collection** in Vehicle Paint Studio or import a saved .dzvehicle from the wizard. Open **Vehicle Collection Wizard** from the main menu. Save a separate .dzvehiclecollection file, duplicate variants without replacing earlier items, choose new artwork and inspect chassis, zone and panel HP. Resolve source classes before using the read-only 3D preview and export all variants into one PBO. Export options include screenshots/collage, types (nominal 0), descriptions, dependencies, classnames, project backup, optional source/PNG and CPU performance. Existing masks and settings are retained by design; native and in-game testing is pending.

## Vehicle export review, mask editing and project saving (.35)

Click **Review / export preview…** or **Export vehicle mod…** to open the read-only vehicle review. Inspect the final verified 3D result, painted draft, original, red protection masks and selected UV texture. Filter verified, blocked or original surfaces; select a surface for its exact source class, paths and blocking reason. Use **Resolve source classes…** to choose exact chassis and panel classes in one dialog. A verified missing texture array can be recovered from unanimous original P3D references; unknown inheritance or conflicting paths are still blocked. Shared hidden selections require an identical complete override. Explicitly enable verified-only export to omit blocked edits (the report lists each omitted edit); otherwise resolve all blocked surfaces before packaging. Draft edits remain saved. The final view and packer share the same verified plan; PAA encoding, game lighting and damage states can differ.

**Save vehicle project** updates the named file after the first save; **Save as…** creates a different file and makes it the active project. The project name and unsaved status are visible at the top; Ctrl+S / Ctrl+Shift+S work. The 3D mask editor offers enhanced texture detail, neutral lighting, original texture, triangle edges, fit, zoom, surface emphasis and isolation. Click a UV surface to switch targets, Shift-click regions of the same surface, apply the selection, then choose another surface. Save commits only edited masks; Cancel discards the session. Existing equipment collections and export engine are unchanged. Native DayZ asset testing is still required.

## Vehicle project recovery & click-to-place decals (.34)

Open a saved .dzvehicle directly from the main Open project menu. The loader verifies the original P3D SHA-256, tolerates moved archives, renamed Workshop labels and duplicate cache rows, and asks you to select among distinct verified sources. If the original is not indexed, use **Locate original model…** to select its PBO or P3D. A changed checksum or incompatible surface identity is not silently accepted. Saved surfaces, masks, paint and logos are preserved; upgraded/relinked projects get a backup before overwriting. In Vehicle Paint Studio, choose a logo from the library or import it, then click the desired visible 3D surface. Drag to orbit, right-drag to pan, wheel to zoom, Esc to cancel. **Place selected decal on 3D model** repositions an existing logo, including another surface with confirmation. A new logo on untouched bodywork preserves the original colour; size, rotation and opacity remain editable. Older project versions continue to load; use .34 or newer for the new decal-only mode.

## Exterior panel loading and paint selection (.33)

The .33 hotfix resolves qualified exterior proxy references using the selected chassis archive, including legacy or missing PBO prefixes. If a model is absent from the index, it checks that PBO directly. Duplicate or invalid mappings are not guessed. The header reports the loaded panels; **Panel diagnostics** shows/copies the precise unresolved path, transform, or model error. Click **Select exterior / chassis**, then choose a paint colour or texture/pattern from the library to apply it to the loaded doors, hood, trunk and chassis exterior together, excluding recognised cabin, engine, glass, lights, wheels and decals. Existing project settings, masks and decals stay attached to their exact saved surfaces; newly resolved panels start with their original appearance. Use **Find vehicle classes** and verify the classes for export. Test on real vehicle assets is still required.

## Assembled vehicle panels & direct project opening (.32)

The Vehicle Paint Studio now reads the chassis P3D’s actual door, hood/bonnet and trunk/boot proxy references and transformation matrices. After loading, the header reports the resolved panel count and any unresolved references. The panels get independent selectable texture/material surfaces, so **Select exterior / chassis** can also include confidently identified exterior panel surfaces. Paint, patterns, decals and masks remain individually editable. Use **Find vehicle classes** and choose the vehicle source class; the active panel source-class selector lets you resolve an ambiguous panel variant. Verified painted panels export as separate inherited classes in the same PBO; attach the generated parts in DayZ or configure server spawnable types. Wheels and unknown proxies are not assembled. Exact proxy placement, texture seams and damage states need testing in DayZ. Main **Open project** shows both `.dzcollection` and `.dzvehicle` and switches directly to Vehicle Paint Studio for vehicle projects, automatically resolving the exact original P3D and saved classes. Older vehicle projects retain their original settings, decals and masks; newly found panels start unedited and a pre-assembly backup is created before overwriting a legacy project. Missing or changed saved model identities are rejected without modifying the file.

## Exterior paint & resource library (.31)

Select **Find vehicle classes** and choose your source variant first. Click **Select exterior / chassis** to select confidently identified paintable bodywork (roof, fenders and other named exterior panels), excluding known engine, cabin, glass, light and wheel surfaces. Review the highlighted panels; Ctrl-click in the list or model to add/remove a surface and Shift-click in the list to select a range. **Select all surfaces** includes functional parts. Paint colour, mode, finish, patterns and individual UV adjustments affect the selected panels; controls display the active panel values. Use **Choose texture / pattern from library…** or **Choose logo from library…** to browse the existing categories, folders, favourites and thumbnails without importing duplicates. Decals and protection masks remain individual to the active panel. Select a single panel to refine it. Shared hidden selections export only if every linked surface has the same verified override; otherwise the group remains preview-only. UVs are per surface, so pattern seams may not align. No changes to existing collection files, masks or the equipment export engine.

## Startup fix & review status (.30)

The .29 Vehicle Studio build failure is fixed by giving the surface renderer a distinct qualified name. Collection & Export Review now uses gray (not reviewed), green (preview checks passed), blue (informational automatic assignment or retained mask), orange (review warning), and red (export blocked in preview). Hover an item or texture status for the specific reason; filter information, warnings and blocked items separately. A blue model-matched primary assignment needs no mandatory change if the preview is correct. Existing items, settings, masks and export engine remain unchanged; final export verification still runs.


## Vehicle Paint Studio (.29)

Select a vehicle P3D and open **Model / texture slot → Vehicle Paint Studio…** or **Menu → Vehicle Paint Studio…**. Click **Find vehicle classes** and select the source class before editing. Select a surface by clicking or from the list; left-drag orbits. Material tint supports procedural hull colour and experimental matte/satin/gloss. UV mode adds imported patterns, adjustments, layered logos with 3D placement, brush and intelligent Shift-click protection masks. Save or duplicate a separate `.dzvehicle` project. Export PNG/PAA artwork or a verified, unsigned vehicle PBO; unverified surfaces block mod export. The original equipment project, masks, collection variants and export engine stay unchanged. Material tint is approximate, detached proxy assembly and matching damage-state materials are pending; damage may revert to vanilla. Validate in DayZ.

## Body-only texture intent (.28)

On multi-texture weapons/attachments, the Automatic scope no longer interprets every stored protection mask as a paint assignment. With multiple legacy records and a unique matching model/body colour path, the primary texture is selected and secondary masks and presets remain stored but inactive. Explicit Retexture choices may add other targets. When no exact primary exists, saved individual texture edits or a single identifiable assignment can be used; ambiguous mask-only records are flagged and not packed until a choice is made. **Enable explicit slot edits → Retexture selected texture only** sets a reversible, separate exclusive selection, overriding earlier choices without deleting or changing them. Returning to Automatic, Assigned slots only (includes legacy mask records), or All configured slots restores the chosen scope. The **Texture assignment review (reviewed)** filter lists already reviewed items needing a decision. Original retained slots may still have saved protection masks; they remain available for later use. Preview and export share the same path/intent plan, PAA preparation and saved mask lookup. Packing, collisions and in-game lighting remain separate. Back up your project and test new exports before publishing.

## Texture-slot accuracy and mask recovery (.27)

Review and export now resolve the same saved per-item texture assignments, full PAA paths and mask priority. On a multi-texture weapon/attachment with exactly one identifiable item-specific assignment, Automatic scope retextures only the assigned slots and retains unassigned original textures. With no identifiable assignment or multiple assignments, the previous configured-slot behavior remains; the review warns if no assignment is found. Under **Enable explicit slot edits**, select **Assigned slots only** or **All configured slots**, or set individual slots to **Retexture this texture** / **Keep original texture**. Changes require confirmation and a project save; original records are not deleted. A saved mask is preferred over a local item draft, a verified matching UV mask, or the exact original-pixel library mask. The mask overlay also shows saved protection on unresolved slots. If a valid local draft/library mask is found, **Embed recovered mask** saves it without replacing an embedded mask. A missing mask cannot be recreated automatically. The final preview uses the export's pre-PAA rendering, not a guarantee of packing or in-game lighting. If no deployable mapping can be verified, final view shows the original model with a warning. Back up your project and local mask folders before testing.

## Collection & Export Review (.26)

Open **Collection Wizard → 05 Export → Review collection / export preview…**. Select an item from the searchable list. Rotate, pan and zoom the saved 3D model; switch between final export preview, original model, red applied protection mask, UV texture and side-by-side variant comparison. Cyan highlights the selected PAA surface. The inspector lists original, manual mask, automatic mask, disabled mask and warnings; select a row to inspect its full path and applied artwork. Filters and counts reflect only items already reviewed in this session; models load on demand. The review is read-only by default. Enable explicit slot edits only when you intend to change a saved choice, confirm the change, then save the project. The existing masks, adjustments and export engine are not migrated or modified by browsing. The view uses pre-PAA rendering and is not proof of in-game lighting or export validity; unresolved mappings are flagged. Export Mod still runs the existing verification.

**Version 0.9.9.9.40 Alpha | 23 December 2026**

For DayZ mod makers, retexture artists, server operators and maintainers of equipment collections. Covers the Bazzite/Linux source build and Windows x64 installer-free package. The editor includes no DayZ or Workshop assets. Use only assets you have permission to modify and distribute.

**Release status:** Alpha documentation for 0.9.9.9.35; Windows public package pending. Desktop and actual DayZ asset verification required.

**Language:** Open Settings / Language and select English, German / Deutsch, French / Français, Spanish / Español, Russian / Русский or Traditional Chinese (zh-TW). The preference is saved; the displayed UI is translated where catalogued. Untranslated diagnostics and technical identifiers remain English; asset paths, classnames, project data, PAA/PBO and gameplay values are not translated. If Chinese glyphs are missing on Linux, install a Traditional Chinese-capable system font (for example Noto Sans CJK TC); Windows needs a Chinese-capable system font. Switch back to English at any time.

## 1. Overview and terminology

Studio indexes locally installed game and Workshop resources, displays supported P3D/OBJ models, decodes PAA textures, applies artwork, preserves protected UV components and generates experimental DayZ mod outputs. A good preview is not proof of a correct export.

- **Asset:** model (P3D), texture (PAA), material description (RVMAT), configuration or other indexed source in installed game/mod archives.
- **Texture slot / UV:** a model's material/texture reference and its mapping of surface coordinates to image pixels. Belt and fabric may have different slots.
- **Pattern / resource:** imported artwork or a reusable texture, mask, decal or preview material map. The library contains copies, not replacements for game files.
- **Protection mask:** defines UV regions to preserve or separately recolour; kept locally or with saved collection item settings.
- **Preset (.dzpreset):** reusable image and adjustment settings. **Project (.dzcollection):** editable master containing named sets, equipment, gameplay and mod metadata.
- **Set / variant:** equipment sharing one configured pattern, with possible item/slot overrides. Distinct artworks should normally use distinct sets inside the same project.
- **Mod export:** generated textures, configuration, reports and (when successfully packed) PBO. The PBO is not an editable Studio project.

## 2. Install Windows x64 portable

**Windows 10/11 x64:** Check the [official releases](https://github.com/arminfelkel/DayZRetextureStudio-Downloads/releases) page for the portable ZIP. Extract the entire ZIP to a writable local folder and launch `Run-DayZRetextureStudio.cmd`. Keep the EXE, DLLs, plugins, embedded Python and `odol_helper` together. No separate installation is intended. Verify the download and back up projects before testing.

1. Download the portable Windows ZIP from the official Releases page when available.
2. Extract the entire portable ZIP to a writable local folder, for example C:\DayZRetextureStudio\.
3. Run Run-DayZRetextureStudio.cmd. Keep the executable, Qt DLLs/plugins (including platforms and sqldrivers), python, odol_helper and notices together. Do not run from a ZIP or move only the EXE.
4. No separate Python, Qt, OpenCV or MSYS2 installation should be required for the successfully built CI bundle. The embedded Python 3.14.11 runtime is shipped alongside the application. Other source/local builds may require Python 3.
5. Let the initial asset scan finish. Add your DayZ/Workshop folder if automatic discovery misses it.

Compare the SHA-256 checksum published with the release when available.

**Portable scope:** installer-free runtime, not a fully self-contained USB profile. Settings, asset index and imported resources still use platform user data (AppData on Windows; Qt's application data location on Linux). A moved custom backdrop may fall back to the studio gradient. Back up resources and projects separately.

Physical GPU verification is still required. Qt requests desktop OpenGL 3.3 Core; a successful CI build does not establish live rendering, compositor behaviour, offscreen collages or complete DayZ exports. Test a real PC, current GPU driver, a small model and a small export.

## 4. First launch, scanning and asset discovery

The left **Studio Tools** accordion includes **Asset Library / Search**. Studio attempts to discover Steam, DayZ and Workshop directories and maintains a SQLite asset index. Scanning is intended to be read-only.

1. After changing installed mods, use Rescan. For custom or missed directories use Menu / Assets / Add asset folder; choose the authorized source folder.
2. Begin with All sources and All categories. Search for billboard, cargo, crye or *.p3d; filter by source, category and asset type.
3. Pick the exact model and source mod. Use Show 1000 more results when available or narrow the query.
4. Select multiple equipment entries using Ctrl/Shift where supported and Add to collection. Verify _M/_F/_G family members and order rather than assuming all were included.

A model may load geometry but lack a decoded original texture. Confirm source archive, model slot and original texture independently; never guess an unrelated source class. The bottom path strip shows the actual asset container/member and texture path; hover an elided path for its full value.

**Compatibility audit (before export):** after upgrading from older versions, Rescan once to include configuration headers. Filter to 3D models and optionally a particular source or export status. Open Audit and select selected models, next 25 unchecked, or all matching models. The all-library operation runs in background; its button/tooltip and status bar show checked/total, elapsed time and phase. .96 reuses one config index and avoids full mesh construction, but large libraries can still take time. Cancel retains completed results; continue unchecked models later.

Audit classifications: Mod-ready candidate (verified model/class/selection and readable editable colour textures), Texture only, Needs model/material route, Unverified, and Not yet checked. Hover icons for class names and detailed reasons. Cached icons survive rescans for matching asset identities but become stale; re-audit before relying on them. When finished or cancelled, the summary shows counts and offers Save Report; the report includes cached results. An audit is not proof of in-game compatibility. The bounded fast scan can miss references, so unresolved assets may warrant manual inspection.

## 5. Models, source variants and texture slots

Open a supported P3D (experimental ODOL support or editable MLOD) or OBJ. In **Texture Properties / Model / texture slot**, read the source path and select the actual texture slot. The viewport **Materials** button opens this inspector and its existing slot selector; if no slot exists, select a supported asset first. Using it in fullscreen restores the workspace.

1. Select the visible colour slot and choose Preview original source variant. Inspect available verified classes/colour variants.
2. Choose a suitable solid base (e.g. CB/KHK or RG when actually available) to avoid Multicam raster bleed-through. Show original source colour compares the selected source PAA.
3. Apply artwork and inspect all relevant model surfaces. Different belt and fabric slots require independent masks and settings.
4. When editing a saved item, use the Wizard's preview browser to enter the correct item context. Save current item changes before switching context, then Save project. Close project clears active project editing, not indexed assets.

The texture rail includes output, source, normal, ambient and most recently rendered mask swatches. A dash indicates an unavailable map; it is not evidence of a missing export.

**Original variant mapping (.96+):** the MilitaryCap BDU/Desert/Woodland case now uses canonical paths, named hidden selections and verified texture families, including collapsed aliases for a verified single colour surface. A single editable surface with one distinct candidate colour may be offered as a preview-only fallback; it does not authorize a packed class or transfer a mask. Multi-surface ambiguity is not guessed. Compatible masks are retained only when UV/component identity agrees. If a source selection fails, save the displayed texture path and selected classname with the report.

## 6. Advanced resource library and image import

The center-bottom **Resource library** retains the original patterns directory and saved project artwork. Categories have separate folder trees:

- **Patterns:** click to apply the pattern; use the existing collection pattern chooser for variants.
- **Textures:** double-click or Apply selected to use an image as artwork without replacing the verified source UV.
- **Masks:** select a mask of the exact source image dimensions. The protection editor opens for review; explicitly Save and apply. Save current mask creates a reusable library copy.
- **Decals:** use fit-entire-image artwork mode; or use the independent, positionable Decal layers editor.
- **Materials:** apply a chosen normal or ambient/occlusion map for the viewport only, not an exported material replacement.

Use Add images or drag/drop into the category/folder. PNG, JPEG, BMP, WebP, TGA and PAA are recognized; optional formats depend on Qt plugins. Imports are copied/normalized to PNG; originals remain untouched. Use Ctrl/Shift for multi-select. Folder creation, rename/delete, moving and resource renaming are available; review selected items before removing them. Search by filename, folder or dimensions. Use All resources, Favourites, Recently used, star toggle and View (grid/list and three thumbnail sizes). Favorites and recent entries are stored per category/relative path. Large galleries generate thumbnails in batches.

For collection artwork use Choose artwork from resource library on Wizard tab 3, or import an external image. From .99 this picker and Duplicate selected set on tab 5 browse all five tabs with their own folder trees, search and tooltips. The initial category follows the main resource library. Empty categories show an import hint. Patterns and Textures become shared colour artwork using current settings; Decals set fit-entire-image. Masks and Materials can be selected as ordinary colour artwork only after explicit confirmation; to apply an actual UV protection mask or preview normal/ambient map, use the dedicated Studio tools. When duplicating variants, select multiple images in the active category. Give the applied texture a meaningful name that can influence classname generation.

Existing Patterns live under Qt AppDataLocation/patterns; other categories under resource_library alongside it. There is no migration needed for existing pattern PNG files. Before deleting/renaming resources, verify project references and embedded artwork; independently back up original images, project files, masks and custom backdrop files.

**Category management (.98):** hover any of the five tabs for its available translated explanation. Move to folder changes the resource's folder within its category; Move to category changes its functional category and optionally the destination folder (existing folder or root). Select one or more images, then use the button or context menu. Choose the destination, confirm, and optionally open it. Both commands use the theme-aware Studio dialog. Duplicate filenames are skipped, not overwritten; failed moves stay visible in the source and are reported. Favourites and recent-use identities follow successful moves. Image bytes and existing saved projects are unchanged. In .99 the Wizard picker browses all categories, including a moved image in its new folder. Materials in the library are preview maps, not generated RVMAT definitions.

![Five resource tabs in an earlier application capture; current builds also support category moves and the full Wizard picker.](screenshots/resource-tabs.jpg)

## 7. Texture editing modes and adjustments

- **Smart retexture (experimental):** camouflage with preserved perceived folds; old source raster can bleed through.
- **Full replacement:** crisp patch, logo or sign graphics; baked material detail may be lost.
- **Tint original (legacy):** changes colour but retains the original pattern character.
- **Material-based retexture:** reduces reliance on colour-derived details, sometimes flattening fabric.
- **Fabric-preserving retexture (experimental):** heuristic retention of folds and stitching while reducing old camouflage features.

Use Texture Properties / Artwork / import; choose pattern or Solid colour. Pattern / adjustments controls scale, rotation, replacement strength and fit; the colour/detail/graphics/mask inspector includes brightness, contrast, saturation, gamma, detail strength, fine fabric/stitching, dark detail, original raster suppression, offsets and protections. 0% replacement shows the original; increasing it exposes more artwork. Scale and rotation modify the UV image, not model geometry.

Fit texture to object offers tiling, fit-entire-artwork and fill/crop. For signs and patches start with Full replacement, fit-entire-image and verify the actual UV. Normal strength and studio lighting are preview controls, not regenerated exported _nohq.paa or a physical material definition. Use the source comparison before deciding a render is correct.

**Live editing and export fidelity (0.9.9.9.0+):** UV adjustments return from wireframe/triplanar to UV editing preview. Explicit detail controls select Fabric-preserving where required; colour/protection edits leave clean-artwork mode, fitted size/rotation switches to tiling. Check the visibly changed mode. Loading a preset restores its values without these automatic switches. Pending edits to a verified active collection slot commit before leaving it or opening Wizard/export; a failed save stops the action. Save project to persist. PBR, normal strength, lighting and triplanar remain preview-only.

![Pattern and adjustment controls (cropped earlier application screenshot). From .0 onward UV changes use the export renderer.](screenshots/texture-adjustments.jpg)

![Detail and orientation controls (cropped earlier application screenshot). Values can vary per UV slot.](screenshots/texture-details.jpg)

**Independent decals (.5–.6):** open Decal layers from Artwork / import for the selected colour UV slot. Add image or select an imported image in the Decal resource library and Add decal. Transparent PNG is useful for logos. Give each layer a stable name (e.g. Chest, LeftSleeve, RightSleeve, Back). Click the UV canvas or Place on 3D model and click a visible surface. Adjust Horizontal UV, Vertical UV, Logo size (% of UV width), Rotation and Opacity; drag blue corner handles to resize. Choose Printed logo, Fabric-preserving print or Raised thread (approximation). Duplicate layer and move it to another sleeve; Flip UV position X mirrors position, not necessarily the artwork. Flip artwork horizontally/vertically as needed. Move up/down controls compositing order; remove or hide a layer independently. Shared/mirrored UVs can repeat a logo or reverse it; verify from all sides. The scrollable right inspector remains accessible on smaller windows. Save current item changes and the project: decal images, position and settings become part of the slot preset and are composed into the export, not separate RVMAT modifications.

## 8. Generic texture orientation: signs and patches

A readable imported text image may appear reversed on a particular P3D face. Orientation is model-and-slot-specific, never a universal patch or billboard rule.

1. Select the actual artwork slot; import an asymmetric, readable image.
2. Open Texture orientation in the right inspector or locate horizontal/vertical flip controls near offsets.
3. Flip only as needed; adjust angle, size and offset separately. Use the remember/save orientation command for this model/slot; recheck with a second image.
4. Save collection item changes, set and project, then inspect the export and the actual in-game face.

Generic per-model/slot profiles replaced the old implicit FOG patch-flip convention; an old project may need explicit recalibration. Opposing UV layouts may not both be fixable with a single slot flip. Do not confuse texture orientation with 3D camera orientation. A readable thumbnail or collage is not proof of correct in-game UVs.

## 9. Protection masks and recolouring

**Mouse navigation (.18):** Left-click starts a selection; Shift-click adds more surfaces to the same cyan preview. Left-drag (with or without Shift) rotates; right-drag pans; wheel zooms. Change angle or selection mode to recalculate all picks. Turn off isolation to pick hidden areas. Apply selection once for the combined region, then Save and apply. Classic tools are unchanged.

**Enhanced 3D detail (.18):** The Advanced editor starts with Enhanced surface detail: original colour, available normal and ambient maps, lifted shadows and translucent masking. Neutral geometry lighting and Original texture remain selectable. Wheel zoom targets the cursor (up to 12×), Fit model resets it; Show triangle edges reveals true polygon boundaries. Fine surface stops at angle limits and UV seams; Single triangle selects exact faces, including Shift-click additions. For bolts, seams or grooves baked into texture or normal maps, use Brush / eraser on the close-up 3D model or UV tab. Maps, mesh and export are unchanged. **Save project** is available next to Open project, directly in Menu, and via Ctrl+S; an existing project is saved to its current path, a new project asks for a filename, and pending verified item edits are saved first.

**Advanced Intelligent 3D Masking (.15):** Open **Protection → Edit component protection mask…** and choose **Advanced Intelligent 3D Masking** (or **Classic UV / Colour Masking** for the original editor). Select a colour texture slot and a loaded 3D model. Neutral geometry lighting reveals dark surfaces. Click a visible triangle: **Smart surface (angle)** follows adjoining faces until a sharp edge; **Connected geometry** follows edge-connected faces, **UV island** stops at UV seams, and **Entire material slot** selects the active slot. Cyan previews the pending region, including connected hidden faces; Isolate selection hides other geometry for inspection. Change the angle, grow/shrink UV edges, and choose Add, Subtract or Replace. Click Apply selection, inspect the red protection overlay or UV tab, then Save and apply. Undo/redo and classic tools use the same saved mask. Shared UV pixels can still affect other surfaces; out-of-range/tiled and degenerate UV triangles are skipped. This is geometry-assisted selection, not semantic AI.

Protection masks retain or deliberately recolour UV components such as knee pads, velcro, straps, pockets, belt, zippers and stitching. Exact dimensions alone do not establish mask compatibility.

1. Choose the actual slot and open Component protection mask. Use brush/eraser, lasso or polygon selection; mouse wheel zooms, supported drag pans. Use Undo/Redo.
2. Close polygons at the first point, Enter or double-click where offered. Review source UV and the visible model; preserve the intended components only.
3. Save and apply. When editing a stored item, also use Collection edit / Save current item changes, then Save project.
4. Use Recolour masked components for controlled colour changes without altering mask geometry. Select the intended colour/preservation behaviour and inspect.
5. Library Masks can load a same-size mask for explicit review; saving a library copy does not by itself persist the collection's active slot mask.

Compatible source variants may share a mask when original UV family/component and dimensions agree. Cloth and belt on known Gen3 pants remain separate. If the report uses a fallback/auto mask, inspect it even when packing succeeds. In Wizard tab 5, Recolour masked components in selected collection changes the selected variant's protected appearance; deliberate synchronization is a separate multi-set operation.

**Colour picker and mask operations (.6–.9):** in Component protection, the UV texture / 3D model tabs are on the left; the right inspector scrolls. The 3D tab samples original UV colours using a software preview, not a second OpenGL context. Use Colour picker and click the colour you want to protect. Colour tolerance controls tint similarity; Brightness tolerance controls lighter/darker shades independently. For a black shirt panel, pick a mid-tone black, keep colour tolerance low and increase brightness tolerance until folds/highlights are included but olive fabric is excluded. Whole texture covers every matching UV island; Connected component follows local edges and Component reach limits spill (percentage of the shorter texture side). For a belt, pads and zippers, add one component at a time. Use a small brush for zippers and fine stitching. Edge growth expands the selection slightly; use 0 for precise edges.

**Add to mask / Subtract from mask / Replace mask:** choose the operation before picking. To protect everything except a plain fabric colour, select Replace mask, pick the fabric, inspect the red selection and click Reverse mask. Reverse inverts only visible-pixel coverage; Undo reverses the last change. Red means protected. Lasso/polygon editing is on the UV tab; left click/drag adds, middle erases, right drag pans, wheel zooms. In 3D, Shift+left drag rotates. Save and apply writes the full-resolution UV mask; variants sharing that exact original texture may use the same mask. Recheck source UV identity before reusing it.

**Component colour and detail (.10):** click Component colour / detail… to open appearance controls. Keep original, Black (near-black #171717), custom or automatic pattern match as appropriate; enable Preserve texture detail when recolouring to retain fabric shading. Recolour strength, Texture detail, Fine fabric and stitching and Dark detail protection control only protected areas. Use Mask overlay (red), Component appearance or Original texture to compare; the component appearance preview uses the original source as its base, while Studio shows the full combination with the pattern and decals. Legacy settings are unchanged until the enhanced mode is enabled. Save and apply, save current item changes, and Save project. Compare the exported pre-PAA PNG and report; the shared renderer applies the same slot appearance during export.

## 10. Presets and single-texture export

Save reusable .dzpreset settings in Presets / Save texture preset; Apply texture preset restores them. In Wizard tab 3, Load .dzpreset or Use current editor settings captures the preset and sliders for a set. Confirm pattern, adjustments and source context before saving.

Under Reset / export tools, export PNG/TGA or experimental PAA for an individual texture; a texture alone is not an installable mod. Export retexture source generates source rather than a packed mod. Check prefix, variant, config category, original/new class, display name, CfgPatches dependencies, hidden selection texture path order and export parent folder. The .88 form scrolls while OK/Cancel remain in the fixed footer. Verify proposed detected values; an ambiguous class must not be invented.

## 11. Collection Wizard: all five tabs

Open Collection Wizard in the adaptive command bar or Studio Tools. A project contains independent named sets. The Wizard is movable but modal: it is not a simultaneous separate live edit workspace.

- **01 Mod setup:** mod display name, classname prefix, author, version, description and destination. Keep identifiers stable for types.xml, trader files and existing deployments.
- **02 Equipment:** search and add/remove P3Ds, verify model families and selection order. Drag/reorder or use Up/Down where offered; check collage ordering. Edit a saved item only in its owning set context.
- **03 Set settings:** variant and applied texture names, pattern chooser, preset or current editor settings, verified source variants, per-item texture overrides as needed. One set shares its configured pattern.
- **04 Gameplay:** choose Clothing & Gear, Infected / Zombies, Animals or Vehicles. Individual and bulk gameplay settings belong here; .97 removes clothing-only defaults from tab 3. See section 14 for scope and inheritance.
- **05 Export:** select a saved set to preview/edit its items, duplicate, load for editing, synchronize equipment and compatible masks, recolour protected components, add/save or remove variants, save/open project and export mod.

Saving is staged: Save current item changes updates a stored item when applicable; Add/save variant updates the in-memory set; Save project writes .dzcollection. Verify by reopening a copy. The prominent Export Mod toolbar button is available again and opens the export workflow; Wizard tab 5 remains another entry point.

**Reorder and review saved variants (0.9.9.9.3–.4):** in tab 05 select one or more variants (Ctrl/Shift). Move selected up/down changes project and export ordering without changing contents. Save project. Select one variant and open Review collection / export preview. The small up/down arrows at the bottom left browse previous/next variants in the saved order. The counter shows position/total; the arrows disable at the boundaries (no wrap). Title, equipment, UV slot, artwork and preview update. The same equipment and UV slot stay selected when available, otherwise the first/default slot is used.

**Copy Studio adjustments:** select the equipment and original colour/UV slot. Use current editor settings copies current adjustments (mode, fit, scale, colour, orientation, detail and component colour) to that slot only. Include editor artwork is off by default to retain the target motif; tick only to replace it too. This resets when navigating. Target mask pixels, source class, gameplay and other variants remain intact. Refresh preview renders the saved UV image again; applying settings refreshes automatically. Edit selected item in Studio opens the displayed variant/slot. Save project after edits. The review includes 3D and UV modes; enable explicit slot edits before changing settings.

![Wizard tab 05 (actual 0.9.9.9.1 capture). Select a variant here; .3 and later add Move selected up/down below the list.](screenshots/collection-export-991.jpg)

![Actual collection preview in 0.9.9.9.3. The marked lower-left area is where .4 adds the arrows and position counter; those new controls are not shown here.](screenshots/collection-preview-993.jpg)

**Large projects (0.9.9.9.2+):** .dzcollection is a self-contained binary container with compact metadata and deduplicated lossless PNG artwork/masks. No fixed 1 GB or item limit; disk space, RAM, image dimensions and OS/Qt limits still apply. Images stream into a cache and decode on demand; saves show progress and are atomic. Keep space for the old project, temporary output and cache.

Old JSON projects still open. Saving over a legacy file first creates a uniquely named .legacy.dzcollection backup. New binary projects cannot be opened by older builds; preserve this backup and test migration on a copy. Legacy loading needs sufficient RAM. The .dzpreset format is unchanged.

## 12. Add, edit, replace and remove equipment

**Safe collection editing (.19):** Right-click an asset or use Add to collection to append to the active variant, another variant, all variants (confirmed), or create a new named variant. Existing model records, artwork, source choices, slot overrides, gameplay and embedded masks are retained; duplicates are skipped. New equipment uses the target variant's base settings. Newly painted masks are staged separately and embedded for verified matching original UV slots; if the source differs, reopen the new item in Studio and save its item changes. Explicitly edit a saved item to change its settings; adding a duplicate does not update it. To select the active variant use Menu → Active variant or load it in the wizard. The header shows project / variant, unsaved changes and pending queue. Ctrl+S saves the project, Save project as… saves a separate copy. Each overwrite first writes the previous complete project in the sibling `<filename>.dzcollection.history` directory (Menu → Project history…). History is not automatically deleted; ensure sufficient disk space. If a backup fails, the original is not replaced. Close Wizard keeps queued models; commit deliberate draft edits via Add / save variant. Confirm any intentional removals or replacements. Opening another project or exiting with unsaved work prompts for confirmation.

**Edit a saved item:** tab 5, select set, Preview/edit items in selected collection, choose model/slot, View/edit in Studio. Change source, pattern settings, orientation or protection as intended. Save current item changes, then save project and verify the saved slot and mask.

**Replace/remove:** in the intended set, remove the old item in tab 2 and add replacement if needed. Revalidate parent class, source slot, masks and gameplay; save variant and project. Removing an item from one set does not automatically remove it from others.

## 13. Duplicate variants and update collections

**Large variants and safe renaming (.20):** In Collection Wizard, tab 05, select the duplicate and click **Rename selected variant…**. Or load it, change Variant name in Set settings and click Add / save variant. Both rename the existing record in place, preserving its models, mask data, source choices, overrides and gameplay; the applied texture name remains separate. An existing name is rejected. Use Duplicate selected set or Add to collection → Create new variant to create another variant. Duplication imports artwork in the background and does not reopen the item editor; new-item mask preparation reports progress. Save project after any rename or duplication. Test on a backup copy first.

Finish the master variant's membership, class/source selection, masks and gameplay. Save variant and project. In tab 5 select Duplicate selected set and choose new patterns/names. Inspect a clone: equipment and compatible item settings should be retained while artwork and naming change. Export a small sample first.

To revise a single set, load that variant, change its pattern in tab 3, verify name and save. Put distinct artwork (e.g. billboard vs clothing) in separate sets. Synchronize equipment and UV masks to other variants only on purpose, after confirming scope and compatibility; it can change multiple sets. Keep a backup and inspect each clone.

**Duplicate base and logos independently:** in tab 05 select the saved master and Duplicate selected set. Choose Replace base from resource library (multiple variants), Keep existing base or Restore original source colour. For each named decal choose Keep logo, Replace logo (Choose artwork…) or Remove logo. Matching names across slots are affected; placements, masks and gameplay are retained. Name separate sleeve logos differently if they need independent replacements. Save and inspect every new variant before exporting.

## 14. Gameplay settings and class configuration

All new gameplay editing is on 04 Gameplay. The horizontally scrollable category selector separates Clothing & Gear, Infected / Zombies, Animals and Vehicles. Values belong to the current collection variant and model family; save the variant and project to persist them.

**Clothing & Gear:** HP is durability. Original (0 HP) inherits source health; it does not assign zero health. Insulation offers Original (omit override), Worst (0.00), Low (0.25), Normal (0.50), High (0.75) and Best (1.00). Worst is an explicit value, not inheritance. Cargo requires both dimensions positive or both Original; slots equal width x height. The compact grid previews the size. Inspect the generated itemsCargoSize[] and heatIsolation. Nested DamageSystem fields must retain verified source inheritance.

**Bulk settings (.97):** select a row and Copy selected row to populate the bulk controls. Enable only the HP, insulation or cargo fields that should change; select values, then Apply to all. Changes affect the current variant's clothing/gear rows only, not another variant or asset group. Individual edits remain possible; Reset restores Original. Untouched rows in older projects still resolve their saved clothing-wide defaults. An explicitly selected Original now overrides a legacy default in that row. Both cargo dimensions must be valid before apply/save.

**Infected / Zombies:** choose a model family and Original, Slow Walker, Fast Runner, Elite or Boss, or customize the settings. Global HP is absolute (0 = Original). Zone HP, walk/run/sprint, sight/night sight, hearing, alert sensitivity and attack damage are percentages of verified source values (100% = Original). Presets are editing suggestions, not official DayZ statistics. Attack range, cooldown and frequency are saved preferences only. Copy the selected profile to all infected model families in the current variant with the group apply action.

**Animals:** absolute global HP, zone HP, sight/night sight, hearing, alert sensitivity and attack damage may be exported where the source mapping is verified. Walk/run/sprint and fleeing behavior are saved-only; species-specific behavior is not implemented. Apply a selected profile to all animal families in the current variant if desired.

**Vehicles:** informational page; no invented engine, fuel, cargo or component-health overrides. Source colours can sometimes be inspected without verified geometry/selection mapping. Do not assume these are deployable vehicle retextures.

The exporter preserves verified nested DamageSystem inheritance and creates unique AI/ammo copies with verified dependencies and numeric source properties, not changes to original DayZ classes. Unsupported creature preferences are listed in Export_Report.txt; verified texture classes may still pack with original behavior. Review actual configs and test health, damage, inventory and AI on a test server. Creature classes require appropriate spawning/events, not automatic inventory-loot entries in types.xml. Configure the CE usage/category for verified applicable loot only. Classname prefix and applied texture name must form valid unique classnames.

## 15. PAA/PBO export, reports and collages

**Per-texture export (.23):** In Collection Wizard → 05 Export → Review collection / export preview, select a model and its original PAA. Slots with assigned UV masks are marked and preferred. Choose Automatic / saved settings, Retexture this texture or Keep original texture. Keep unassigned original retains the other unassigned surfaces without replacing their saved edited slots, source settings or masks. Save project. Automatic mode retains unassigned, unconfigured references only if the exported class independently verifies its original array; ambiguous or explicitly edited unresolved slots still block export. Existing projects default to Automatic; no masks or settings are migrated or deleted. With larger performance profiles, the total export cache is shared among decoded sources, automatic masks, source analysis and identical final PAA encoding. The report distinguishes stages (configuration, decode, masks, rendering, encoding, writes, PBO, photography, backup).


**Export compatibility and RAM fix (.22):** High Quality now reads available Linux RAM from procfs, displays the detected budget in the report, and shares decoded original textures across models only for an unambiguous identical archive member. A colour surface not present in any fully verified selection array can retain its original path; no new texture or guessed override is created. Ambiguous classes, incomplete configurations, or explicit saved edits to a non-editable slot still block that model, and at least one verified texture must export. Saved masks are retained on settings-only saves; the report differentiates manual masks, intentionally disabled or empty masks, automatic fallback, and missing required masks. Vanilla Central Economy uses weapons for verified weapon attachments and CfgMagazines; other unknown categories remain warnings.

**Faster mod export (.21):** In Export Mod choose the export performance profile (defaults to Settings → Performance profile). Lightweight uses one pixel/compression worker and up to 128 MiB of decoded texture cache; Balanced uses about half the logical CPUs (up to 12) and up to 1 GiB; High Quality uses all but one logical CPU (up to 32) and up to 6 GiB. The real cache allocation is capped at one third of currently available RAM after a 512 MiB reserve; it can be smaller or zero. These are performance settings, not texture quality settings: full resolution, masks, PAA encoding and verified class rules are unchanged. One configuration scanner reuses the parsed index where possible, with the old verification fallback; original decoded textures and material metadata are reused during the export. Export_Report.txt includes worker/cache usage, scan reuse, cache hits and elapsed time. GPU photography, disk I/O and final PBO packing remain separate; actual speed depends on assets and hardware.

Before export, save and back up the .dzcollection. Review names, applied textures, equipment, verified source classes/slots, masks, orientation, dependencies, gameplay, classname prefix and free disk space. Keep previous successful outputs separate.

Start Export Mod from the pinned command or Wizard tab 5. Confirm export destination/options. Studio attempts to resolve source PAA, apply set artwork and per-slot masks, encode PAA, generate config and pack the addon. A packed output normally has an @ModName folder with Addons and Extras; inspect actual output and selected keep-source options. Source-only/texture-only results are not necessarily deployable mods.

- **Extras/Export_Report.txt:** source class/texture, mask type, effective adjustments, orientation, generated paths, warnings, failures, verified equipment vs texture-only outcomes and PBO packed count.
- **config.cpp / types.xml / classnames:** verify dependencies, identifiers, cargo, insulation, damage and CE usage. Model/material-only output can lack a resolved gameplay class. Protected functional light/glow/beam/emission textures retain their original references.
- **PAA / PBO:** verify existence and intended images. If source is incomplete or PBO count is zero, the export is not ready to deploy.
- **Screenshots / collages:** compare visible masks, source variant and text orientation per set; preview-only normals, environment and wireframe do not control the separate neutral full-resolution collection photo render.

From .91, Export Mod automatically packs the complete verified subset without asking whether to omit failures. Independent unresolved classes are excluded; entries sharing a generated class are evaluated together. Excluded models remain in the saved project. Successful texture-only files are retained in Extras/ModelMaterialTextures; PAAs of excluded classes in Extras/FailedModelTextures. If no verified classes survive, no empty PBO is created; a staging/packing failure is not reported as success. Review the report’s package status, actual verified classes, exclusions and detailed reasons. A deliberately reviewed, tested verified subset may be usable even if some attempted models failed. Test locally in DayZ with required original Workshop dependencies; packaging does not sign or publish the mod.

Export photography prioritizes verified source variants. If a correct 3D photo is unavailable, inspect the clearly marked UV texture tile and the diagnostic rather than treating an inaccurate render as proof. Preview-only PBR, environment, material maps and triplanar projection do not bake into exported PAA/PBO. Static objects, animals, and vehicles without a verified class texture override still need an authorized model/material export route; the scanner does not create one.

The export report records effective preset origin (slot, variant or legacy override), application settings and final pre-PAA RGBA8 SHA-256. A saved Studio UV digest is compared when available; investigate differences, including shared-mask or source changes. Optional final PNG before PAA enables visual comparison. PAA compression can be lossy; preview-only material/triplanar parameters are not baked.

## 16. Workspace, themes and enhanced 3D studio

**Layout:** top brand/menu; left Studio Tools accordion including search; center responsive command bar and Retexture Workspace, 3D preview with side tool rails, wizard/export/library shortcuts and Resource library beneath; right Texture Properties accordion; bottom full-width project/asset/texture/collection paths and Ready/Loading.

Export Mod remains pinned; width, dock resizing, font/language and action state determine which commands fit. Overflow commands appear under ... and reappear when space returns; the brand Menu retains all commands. Paths use the full available width and tooltips show complete elided values. Dark, Light and System share geometry and palette-aware roles for dock headings, disabled/selected text, gallery and dialogs; System follows the OS where supported. No GPU/VRAM meters.

**Viewport View menu and orientation cube:** Fit/perspective, Front, Rear, Left, Right, Top, Bottom; rotate/zoom with view controls. Render mode: Textured, Wireframe or PBR material preview. Preview lighting: Standard studio, Soft, Side. Environment: Studio gradient, Woodland, Desert, Urban, Winter or Custom image backdrop. The four environments are procedural low-poly 3D scenes with fog, ground and camera parallax; fallback artwork remains available. They are not exact DayZ scenes, HDRI or shadow/IBL rendering.

UV inspector overlays selected-slot UV triangle edges on the current texture and can save a PNG; dense meshes are sampled (about 100,000 triangles), UVs outside the 0-1 area are clipped. Save viewport screenshot writes the live framebuffer PNG. It is distinct from collection photography.

F11 toggles Fullscreen viewport; Esc or F11 returns. .88 preserves dock visibility/navigation and the GL widget, addresses blank sidebar on exit, and refits the workspace. The Materials command opens the current slot selector. Test on each desktop/OS. Ctrl+K focuses search, Ctrl+Shift+I floats inspector, Ctrl+Shift+W opens Wizard; Ctrl+1 Studio, Ctrl+2 expands Asset Library. Workspace menus control dock layouts.

**Profiles:** Lightweight (up to 1024 px GL preview), Balanced (2048), High Quality (uncapped preview). They tune live responsiveness/cache, not export texture resolution. Resize Qt dialogs using the larger palette-aware 26 x 26 logical-pixel grip where resizable; fixed-size messages/progress dialogs are excluded. Export source has a scrollable form and independent action footer. Native windows, DPI, blur and dialog placement vary across desktop environments.

**PBR surface settings:** roughness (8–100%) and metalness (0–100%) adjust the microfacet preview using available normal/ambient maps. This is a studio approximation, not the game's RVMAT shader or baked material export. Standard textured mode remains available.

**Texture projection / Triplanar (Preview):** repeating artwork projects along three object-space axes, with blend sharpness, repeat, orientation, offset and opacity. Applies to the selected geometry-backed slot; retains UV alpha/normal/ambient and protected components. Fitted decals and original-source artwork are not projected. No UV baking: the exported UV image follows the original editing pipeline, not the triplanar display.

**Native glass (experimental):** Menu / Settings, off by default. Windows 11 22H2+ may show a native DWM acrylic frame while the Qt client stays opaque. KDE optional build uses -DDZ_ENABLE_KDE_GLASS=ON and KF6 WindowSystem; requires compositor support. GNOME/Bazzite Wayland, unsupported OS and ordinary portable builds use the readable opaque style. Applies to newly opened dialogs. GPU/VRAM monitoring has been permanently excluded by design.

## 17. Testing, publishing and backups

1. On a fresh target OS, launch, scan, load a vanilla P3D and authorized mod model; rotate, switch source/slot, check Materials and use F11/Esc repeatedly.
2. Test Dark/Light/System, English/German/French/Spanish/Russian/Traditional Chinese, narrow/wide command bar, full bottom paths, resource category operations, mask import, dialog resize and file picker scaling.
3. Export a small representative set; examine PAA, protected clothing components, text patch/sign, report and collage. Test all three: source image, visible model, exported output.
4. Install required dependencies and the new mod in a dedicated DayZ testing profile. Verify classnames, inventory grid, insulation, durability, UV details and client/server logs.
5. Review signatures, keys, Workshop metadata and redistribution permissions before publishing. Studio does not sign PBOs or publish to Steam automatically.

Keep versioned project backups, artwork, masks, resource folders, reports and a known-good source/package archive. Open a copied .dzcollection when testing a new alpha. Do not redistribute original DayZ or Workshop assets or third-party code without permission; retain bundled license notices.

## 18. Troubleshooting and compatibility


- **Blank Windows app/viewport:** a white screen was seen on one machine but not reproduced on another. Cause remains unresolved. Extract all DLLs and qwindows.dll, test an actual current GPU/driver and local folder (not RDP). Determine whether the whole GUI or only viewport is blank; record OS/GPU/driver and startup-<version>.log in Qt AppData. Separately test offscreen exports.
- **Python/helper missing:** in the Windows bundle use the launcher and keep python/python.exe and odol_helper beside the EXE. For source builds install Python 3 or set DAYZ_STUDIO_PYTHON. Check report for exact errors.
- **Empty index / duplicated paths:** verify Steam/Workshop folders, rescan and avoid redundant canonical aliases.
- **Grey model / missing slot:** verify P3D, RVMAT, config hiddenSelections and chosen source class/path. Do not accept unrelated texture. If source ambiguous, review manually.
- **Mirrored patch:** remember the verified model/slot orientation; compare model, PAA, collage and game.
- **Wrong pattern on other items:** check shared set membership; independent artworks need separate sets.
- **Missing protected colours / G3 cloth vs belt:** check actual UV component, saved mask and report; matching dimensions are insufficient.
- **Edits absent on export:** Save current item changes, Add/save variant where needed, Save project, reopen.
- **Clipped dialogs / sidebar after fullscreen:** test .88 grip, scrollable form, F11/Esc and OS scaling. Record screenshot; platform interaction still needs verification.
- **PBO missing:** inspect Export_Report for unresolved class, source slot, PAA encoder or packing errors; a verified subset may be deployable only after review and testing; texture-only files are not a mod.
- **Wizard blocks Studio:** modal workflow is expected. Resume Studio editing through the saved-item browser.
- **Moved resources/backdrop:** restore original path or reimport; custom scene returns to gradient if missing. Keep independent backups of projects and local library data.

P3D/ODOL, mods and texture mapping are not universally supported; do not extrapolate FOG-specific family handling to all mods. macOS/other operating systems and Linux standalone binary distribution are not yet validated.

- **Audit seems stuck:** watch checked/total, phase and elapsed time. Rescan once for newly indexed headers. Cancel safely, retain results and resume unchecked models; report the phase and elapsed time if the helper fails.
- **MilitaryCap original variant:** verify the selected class and exact material family. .96+ resolves named and qualifying single-colour slots; preview-only fallback is not export proof.
- **Bulk gameplay edits missing:** check the current variant, asset group, enabled fields and paired cargo dimensions. Save the variant and project. Original explicitly inherits; Worst is a zero insulation override.
- **Resource category move skipped:** a duplicate name at the destination is never overwritten. Choose another folder/name; check the report and source category.

- **Project will not open:** binary projects require 0.9.9.9.2 or newer. Check disk space and load error; use legacy backup with older builds. Do not overwrite original.

**Backpack triangle (.12):** the ODOL preview now excludes a detached, oversized, untextured/materialless helper triangle only when the section, bone membership and geometry jointly justify it. The diagnosis came from vanilla mountain_m.p3d LODs 0 and 1. No source model, texture, slot, config or exported mod data is modified. If necessary, set DAYZ_STUDIO_SHOW_HELPER_FACES=1 before launch to compare. Actual Mountain Backpack appearance still needs a live retest. The .11 spinbox arrow update restores visible numeric up/down arrows in both colour themes; physical Windows/DPI testing remains required.

## 19. Production checklist and glossary

- Back up editable project, local resources and original artwork.
- Rescan modified sources. Confirm real model, class, material slot and source texture.
- Apply pattern, confirm fit, colour, UV orientation and protection.
- Save item, variant and project; separate distinct motifs into distinct sets.
- Export, read every warning, inspect PAA/PBO/config/types/classnames and collages.
- Test in DayZ client/server, validate dependencies and sign/publish only intended authorized files. Archive release evidence.

**Glossary:** P3D = model format; ODOL/MLOD = model representations; PAA = game texture; PBO = packed addon; RVMAT = material definition; UV = surface-to-texture coordinates; hidden selection = config-defined texture selection, not necessarily P3D slot order; source class = original config class used for inheritance; .dzpreset = reusable texture settings; .dzcollection = editable multi-set project; variant = set with shared artwork and equipment.

## 20. Release status and original mockup

The original mockup's functional layout is substantially implemented: adaptive commands, docks, resource categories, themes and enhanced 3D preview. .89 introduced scenes, approximate PBR, triplanar preview and optional glass. GPU/VRAM monitoring is permanently excluded. .90–.96 improved export, audits and source classes; .97–.99 improved gameplay and resource library.

0.9.9.9.0 improved live UV/export fidelity; .1 lifted the earlier 256 MiB restriction, .2 replaced the 1 GiB cutoff with scalable binary storage, .3 added ordering and slot settings copy, .4 added preview navigation.

**Windows 10/11 x64:** Check the [official releases](https://github.com/arminfelkel/DayZRetextureStudio-Downloads/releases) page for the portable ZIP. Extract the entire ZIP to a writable local folder and launch `Run-DayZRetextureStudio.cmd`. Keep the EXE, DLLs, plugins, embedded Python and `odol_helper` together. No separate installation is intended. Verify the download and back up projects before testing.

Revision: 23 December 2026 — Windows distribution documentation, 0.9.9.9.40 Alpha.
