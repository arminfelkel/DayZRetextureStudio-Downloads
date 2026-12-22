# Third-party runtime source information — 0.9.9.9.40 Windows Alpha

The corresponding third-party library sources for these exact runtime versions are available as separate assets on the .37 release. They are intentionally reused rather than duplicated for .40. The normal portable ZIP contains the runtime, launcher, manuals, and license notices; no source download is needed to run the Studio. It does not contain DayZ Retexture Studio's proprietary C++ sources. The Windows binary uses dynamically linked Qt and other runtime libraries. The separate ODOL helper contains source and notices already included in the app bundle.

## Source recipes and corresponding source

MSYS2 UCRT64 package records list the exact package versions and links to source recipes. The source-only MSYS2 packages include packaging instructions and patches; a complete source archive must also include the upstream downloads referenced by the recipe. The release provides complete source bundles prepared from the listed versioned recipes using MSYS2 makepkg --allsource with source checksums verified. See BUILD-PACKAGES.txt in the portable ZIP.

| Package | Version | Source recipe archive |
|---|---|---|
| Qt Base | 6.12.1-3 | https://mirror.msys2.org/mingw/sources/mingw-w64-qt6-base-6.12.1-3.src.tar.zst |
| Qt SVG | 6.12.1-1 | https://mirror.msys2.org/mingw/sources/mingw-w64-qt6-svg-6.12.1-1.src.tar.zst |
| Qt Image Formats | 6.12.1-1 | https://mirror.msys2.org/mingw/sources/mingw-w64-qt6-imageformats-6.12.1-1.src.tar.zst |
| GLib | 2.90.3-1 | https://mirror.msys2.org/mingw/sources/mingw-w64-glib2-2.90.3-1.src.tar.zst |
| libiconv | 1.19.1-1 | https://mirror.msys2.org/mingw/sources/mingw-w64-libiconv-1.19.1-1.src.tar.zst |
| gettext runtime | 1.0-1 | https://mirror.msys2.org/mingw/sources/mingw-w64-gettext-1.0-1.src.tar.zst |
| GCC runtime | 16.2.0-7 | https://mirror.msys2.org/mingw/sources/mingw-w64-gcc-16.2.0-7.src.tar.zst |
| XZ (if bundled) | 5.8.5-1 | https://mirror.msys2.org/mingw/sources/mingw-w64-xz-5.8.5-1.src.tar.zst |

LZOkay (MIT): https://github.com/AxioDL/lzokay/tree/3827d2139dae9c962fec388ba6bb64fc3d263169

The relevant runtime DLLs and Qt plugins are ordinary replaceable files next to the executable. Users may replace them with ABI-compatible modified versions; this distribution does not restrict modifications to LGPL libraries or reverse engineering needed to debug those modifications. Save copies of original DLLs, close the Studio, replace matching DLLs/plugins, then restart via the launcher. Rebuild libraries using the corresponding MSYS2 package recipes and matching UCRT64 toolchain. Preserve all third-party licenses.

## Downloads

See the [corresponding source release assets](https://github.com/arminfelkel/DayZRetextureStudio-Downloads/releases/tag/v0.9.9.9.37-alpha):

- `ThirdParty-QtBase-6.12.1-3-Source.zip`
- `ThirdParty-GCC-16.2.0-7-Source.zip`
- `ThirdParty-OtherRuntimeSources-0.9.9.9.37.zip`

SHA256 hashes are provided with the release.
