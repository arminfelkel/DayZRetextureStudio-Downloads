# DayZ Suite — Benutzerleitfaden und Referenz

**Ausgabe 0.9.9.9.85 Alpha · 26. Dezember 2026.** Diese Dokumentation beschreibt das Linux/Bazzite-Quellpaket. Die letzte veröffentlichte portable Windows-Version ist .40 mit einer anderen Oberfläche. Für .85 gibt es noch keinen bestätigten Windows-Build oder In-Game-Test.

## Schnellstart

1. Installiere die Entwicklungs-/Laufzeitabhängigkeiten Qt 6 (Widgets/OpenGL/SVG/SQL/Concurrent), OpenCV, C++20-Compiler, CMake, Ninja und Python 3. Entpacke `DayZSuite-0.9.9.9.85-alpha.zip` vollständig in ein beschreibbares Verzeichnis.
2. Unter Bazzite verwende die konfigurierte Distrobox `dayz-dev`. Baue im entpackten Quellverzeichnis:

   ```bash
   distrobox enter dayz-dev
   cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
   cmake --build build --parallel 4
   ./build/DayZRetextureStudio
   ```

   Bei wenig Arbeitsspeicher weniger parallele Build-Prozesse wählen. Das ZIP ist kein fertiges Programm.
3. Unter **Home** mit **Rescan** installierte DayZ- und Workshop-Archive einlesen. Verwende nur berechtigte Assets. Über die oberen Tabs Retexture Studio, Item Studio oder Vehicle Studio wählen. Links befindet sich die gemeinsame Asset Library, unten die Resource Library, rechts die andockbaren Eigenschaften und Wizard-Werkzeuge.
4. **Collection Wizard → Mod setup** öffnen. Ein neues oder vorhandenes einheitliches `.dzcollection` wählen. Mod-ID, Anzeigename, Autor, Version, Beschreibung, zentralen Klassenpräfix, Zielordner und Leistungsprofil eingeben. **Save project** speichert, **Save as…** erstellt eine separate Kopie.
5. Unter **Collections** zwischen **Retexture**, **Item configuration** und **Vehicles** wechseln. Sammlungen importieren oder Assets hinzufügen. Set oder Einzelobjekt auswählen; die passenden Werkzeuge erscheinen rechts.
6. Änderungen in den Modulen und im Masterprojekt speichern. Unter **Export settings** Dateien und Lieferoptionen wählen. Unter **Review & export** Hinweise prüfen, Export gespeicherter Revisionen bestätigen und **Export Mod** wählen. Ergebnisbericht lesen und im Spiel testen.

## Retexture Studio

- P3D nach Quelle, Kategorie und Fähigkeit suchen. Das Originalmodell kann verschiedene Farbvarianten und mehrere Textur-Slots besitzen. Eine sichtbare Vorschau allein beweist keinen gültigen Klassen-Override.
- Originale Farbvariante und Textur-Slot wählen. Artwork, Muster oder Vollfarbe importieren. Smart Retexture erhält UV-Details; Full Replacement ersetzt die Textur bewusst vollständig. Skalierung, Rotation, Versatz, Deckkraft, Helligkeit, Kontrast und Details einstellen. Funktionale Texturen und benötigte Normal-/Ambientmaps erhalten.
- Reissverschlüsse, Gurte, Schnallen, Knieschoner und andere Komponenten mit UV-/3D-Masken schützen. Pinsel oder Polygon verwenden, geschützte Pixel kontrollieren, maskierte Komponenten umfärben und speichern. Entwürfe lassen sich rückgängig machen oder abbrechen.
- Für ein neues Tarnmuster: **Collections → Retexture → Set auswählen → Tools → Duplicate selected set…**. Namen festlegen, unter **Set settings → Choose / replace artwork…** Artwork ändern, Ausrüstung und Masken kontrollieren und **Add / save variant** wählen. Masterprojekt speichern. Unter **Gameplay** die Eigenschaften des gewählten Sets prüfen.
- Gespeichertes Retexture-Objekt mit **Configure in Item Studio** an Item Studio übergeben. Der Link muss dieselbe verifizierte generierte Klasse verwenden.

## Item Studio

- Originalklasse und Modell aus der Asset Library wählen oder eine gespeicherte Retexture verknüpfen. **Link retextured item** setzt eine passende verifizierte Klasse voraus. **Create inventory-only variant…** erstellt eine getrennte geerbte Klasse in Originalfarbe; eine ausstehende Retexture ist keine Exportfreigabe.
- **Edit slots… → New slot / icon**: kompatibles Einzelobjekt, Gruppe oder installierten nativen Slot wählen. Slot-Suffix, Label und Anzahl eingeben, für Behälter **Internal inventory slot** wählen. Slots hinzufügen, vorgeschlagenes Inventar prüfen und speichern. Bestehende Slots im Tab Slots bearbeiten; neue IDs müssen eindeutig sein.
- Gruppen umfassen Tabletten/Medikamentenflaschen, Injektionspens, Blut-/Kochsalzbeutel, Bandagen und Werkzeuge. Workshop-Objekte werden nur aus verfügbaren, verifizierten Serverquellen ermittelt. Native Slots wie Messerscheiden können Mod-Messer akzeptieren, sofern deren Konfiguration denselben Slot deklariert. Die tatsächliche Klassenliste prüfen.
- Unter **Apply settings to** Einzelobjekt, verknüpfte Retextures oder gesamte verifizierte Familie wählen. Die gesamte Familie enthält installierte Originalvarianten und passende Retextures. **Family settings → Apply all inventory settings to family…** kopiert nach Bestätigung alle Slots, Kompatibilitäten, Icons und Masse vom gewählten Vertreter. Anzahl betroffener Klassen prüfen.
- Bei fehlenden Icons **Slots → Fill missing icons…** nutzen. Geprüfte installierte Bilder werden vorgeschlagen; vorhandene explizite Icons bleiben erhalten. Nicht auflösbare Symbole im Icon-Browser manuell auswählen. Modul und Masterprojekt speichern.

## Vehicle Studio

- Fahrzeug oder Sammlung öffnen. Chassis und abnehmbare Teile verifizieren; bei Unsicherheit **Resolve source classes…** und Diagnosen nutzen. **Select exterior / chassis** berücksichtigt identifizierte lackierbare Geometrie.
- Flächen mit Farbe oder UV-Artwork lackieren, Details maskieren, Decals platzieren und Ausrichtung kontrollieren. Werkseitige Overlays, Glas und Lichtflächen ohne verifizierten Override nicht verändern.
- **Review / export preview…** öffnen. **Final export preview**, **Painted draft (all edits)**, Original, Masken und **Shared UV coverage** vergleichen. Gemeinsame Lack-/Decal-Ebenen nur nach Kontrolle des UV-Überlapps freigeben; **Transfer overlay artwork…** überträgt Artwork auf eine verifizierte beschreibbare Fläche. Ein gespeicherter Hinweis ist noch kein Konfliktnachweis.
- Design speichern, dann über den Master-Wizard exportieren. Bei einem Teil-Export kann die Basisfarbe enthalten sein, während ein inkompatibles Decal fehlt. Der Fahrzeug-PBO allein beweist nicht, dass alle Flächen exportiert wurden.

## Export und Kontrolle

- **Export settings** bündelt gemeinsame Dateien und Optionen: Beschreibungen, Klassen/Abhängigkeiten/types.xml, Objekt-/Fahrzeugdetails, Collagen, Projektbackup, PBO-Quellen, Pre-PAA-PNG, kombinierte types.xml, Fahrzeug-Teilmenge, Economy-Usage, optionale Attachment-/Spawnable-Entwürfe, Workshop-ZIP, Versionsordner, Server-Addon-Liste und Signierung.
- In **Collection names and PBO filenames** Anzeigename oder PBO-Dateinamen doppelklicken und unabhängig umbenennen. Standard für Item configuration: `inventory.pbo`. Interne Addon-IDs, Slot-IDs, Referenzen und Klassennamensstrategie ändern sich dadurch nicht.
- Unter **Review & export** lesbare Module, konfigurierte Hosts, fehlende Icons und mögliche Fahrzeugprobleme prüfen. Doppelklick öffnet den betroffenen Slot/Host oder Fahrzeugbereich. Nach Änderungen erneut speichern; die endgültige Familien-/Klassenprüfung erfolgt beim Export.
- Revisionen bestätigen. Verifizierte Teilmengen nur bewusst akzeptieren und Auslassungen prüfen. Modulfehler, Abbruch, fehlende Klasse, Namenskonflikt oder unsicherer Export verhindern die Veröffentlichung. Vorhandene Mods werden nicht überschrieben.
- Prüfe in `@ModName/addons` die PBOs sowie die ausgewählten Extras, Klassen, Economy-Einträge, Abhängigkeiten und Signaturstatus. In DayZ mit den tatsächlichen Abhängigkeiten testen.



## Ausführliche Referenz

### Projekte und Bedienung

**Close project** auf Home verwendet die vorhandene Speichern/Verwerfen/Abbrechen-Abfrage; gespeicherte Dateien werden nicht gelöscht. Während eines laufenden Vorgangs ist die Aktion gesperrt. Die vier Haupttabs lauten Mod setup, Collections, Export settings und Review & export. In Collections bietet rechts Retexture: Equipment, Set settings, Gameplay, Tools; Item configuration: Items / rules, Inventory slots, Dimensions, Family settings, Tools; Vehicles: Vehicles, Paint settings, Gameplay, Tools. Ein Modul, Set oder Objekt wählen, um die passenden Aktionen zu aktivieren. Der rechte Dock lässt sich lösen und andocken; Tab, Spaltenbreiten und Dock-Einstellungen bleiben erhalten. Tooltips erklären gesperrte Aktionen.

Einheitliche Projekte enthalten gespeicherte native Module und Ressourcen. Alte `.dzcollection`, `.dzitems`, `.dzvehiclecollection` und unterstützte Fahrzeugprojekte sind importierbar. Originale sichern; zuerst verknüpfte Item-Konfiguration entfernen, bevor eine Retexture gelöscht wird. Der gemeinsame Klassenpräfix gehört in Mod setup (z.B. `RC_MountainBag_Winter` mit Variantenname). Bei leerem Master-Präfix bleiben Modulpräfixe erhalten. Anzeigenamen/Dateialiases sind unabhängig von Klassen- und Addon-IDs.

### Textur- und Gameplay-Einstellungen

Originale Farbvarianten können für verschiedene Ground-, Worn-, Male/Female-Modelle gelten. Verifizierte Slot-Zuordnung vor einem Override prüfen, geschützte Funktionsflächen original lassen. Die Ressourcen-Tabs Patterns, Textures, Masks, Decals und Materials organisieren importierte Bilder. 3D-Vorschau und Normal-/Ambientmaps sind keine Garantie für exportierte Materialeffekte. UV-Vorschau für Textausrichtung, Wiederholung und Ränder prüfen; pro Modell können andere Masken nötig sein. Decal-Position, Grösse, Rotation und Deckkraft kontrollieren. Vor dem Synchronisieren aller Sets oder Masken eine Kopie sichern. Set-Einstellungen gelten für das ausgewählte Set; spezifische Objekt-/Slot-Einstellungen können Vorrang haben. Unter Gameplay unterstützte Haltbarkeit, Isolation, Item-Footprint und Cargo kontrollieren. PAA-Kompression kann vom PNG abweichen. Die Vorschau-Korrektur für isolierte Skelett-Hilfsdreiecke modifiziert keine Export-Geometrie; bei verzerrter Gorka Model diagnostics verwenden.

### Inventar, Familien und kompatible Objekte

Host = Gegenstand mit Slot; kompatibles Kind = zulässiges Objekt; nativer Slot = installierte CfgSlots-Definition; dedizierter Slot = neuer eindeutiger Slot. Ein interner Slot fasst ein Objekt. Externe frei positionierte 3D-Anhänge bleiben Vorschau, sofern kein vorhandener verifizierter Proxy existiert. Keine neuen Meshes. Mod-Kompatibilität beruht auf installierter Konfiguration, nicht bloss Namen/P3D. Serverquellen passend zum realen Server einstellen, bei Mod-Updates neu prüfen.

Für Mountain Backpack oder Cargo Pants gewünschten Vertreter öffnen, gesamte Familie auswählen, alle Einstellungen bestätigen. Das exportierte Addon patcht Original-Farbvarianten und passende Retextures, nicht die installierten Spieldateien. Bei ausschliesslich eigenen Retextures den verknüpften Scope verwenden. Bei „family settings differ“ Vertreter auswählen, alle Regeln und Masse erneut anwenden, Anzahl kontrollieren und speichern. Keine Familienbildung nach Präfix.

Beispiel First Aid Kit: mehrere Pill-, Pen-, IV-Bag- und Bandage-Slots erstellen; Kompatibilitätsgruppen kontrollieren, Labels und Anzahl definieren, installierte Icons auswählen. Ein nativer Slot kann bereits passende Workshop-Objekte akzeptieren; Erweiterungen wirken auch auf andere Klassen mit diesem Slot. Nicht jedes beliebige neue Medikament wird automatisch erkannt. Benutzergruppen mit neuen installierten Typen aktualisieren.

Beispiel Protector Case: Retexture korrekt verknüpfen, z.B. Slots für Sewing Kit, Leather Sewing Kit, Whetstone, Weapon Cleaning Kit, Duct Tape und Battery hinzufügen. Bei doppelter ID anderen Suffix oder existierenden Slot wählen. .85 schlägt tatsächlich lesbare installierte Reparatur-/Koch-/Medizin-Icons vor; Vorschläge bewusst akzeptieren. Keine ungültige Bildreferenz erfinden. Verifizierte FirstAidKit-/SmallProtectorCase-Retextures erhalten die Economy-Kategorie containers; reine Original-Patches erzeugen nicht automatisch neue Economy-Typen.

### Fahrzeugdetails

Chassis-, Panel-, Textur- und Material-Zuordnungen verifizieren. Gespeicherte Mal- und Maskendaten hängen an der geprüften Modellidentität; geänderte oder mehrdeutige Quellen nicht ungeprüft ersetzen. Türen, Haube, Kofferraum und Chassis können dieselbe UV-Textur oder Hidden Selection teilen. Lack konsistent anwenden. Funktionale Originalflächen erhalten. Werkseitige Overlays ohne beschreibbare Selection nicht einfach überschreiben. UV-Coverage und finale Vorschau kontrollieren, gemeinsames Decal-Layout oder Transfer nach Freigabe. Ein verbleibendes HMVEE-Decal wird nicht automatisch repariert; der Entwurf bleibt erhalten und Bericht führt ausgelassene Fläche auf. Fahrzeug-Assembly und Spawnabletypes sind optionale Entwürfe für das konkrete Server-CE.

### Server-Checkliste

1. Module und Master speichern; beim vorhandenen Ausgabeordner neuen Namen/Ordner wählen.
2. Eindeutige Klassen, Addons und PBO-Aliases sowie Präfix, Economy-Usage und tatsächliche Serverabhängigkeiten kontrollieren. Backup behalten.
3. Für vollständigen Export Teilmengen deaktivieren. Bei bewusstem Teil-Export ausgelassene Änderungen dokumentieren. Fehlende/falsche Module werden nicht heimlich veröffentlicht.
4. `Extras/Validation_Summary.json`, `Release_Manifest.json`, Exportbericht oder `Export_Failed_*.txt` lesen. Signierung bei Bedarf lokal mit eigenem Schlüssel; privaten Schlüssel nie teilen. Workshop-ZIP lädt nicht automatisch auf Steam hoch.
5. Verifizierte PBOs, Klassen, Economy-Typen, Inventarregeln, Familienumfang und Fahrzeugflächen mit Erwartungen vergleichen. Fehlende Icons lösen und erneut exportieren.
6. Auf Testserver mit Abhängigkeiten laden: RPT-Logs, Loot-Spawn, Slots/Icons, Cargo/Footprint, Texturen, Fahrzeugteile/Schaden, Neustart und Entfernen prüfen. Erst nach erfolgreichem Test produktiv einsetzen.

### Fehlerbehebung

| Problem | Vorgehen |
|---|---|
| Case/Medkit kann nicht verknüpft werden | Gespeicherte Retexture öffnen, Originalklasse nachweisen, an Item Studio übergeben, beide Module speichern. Fehlende generierte Klasse blockiert Export. |
| Familienmitglieder weichen ab | Gewünschten Vertreter und gesamte verifizierte Familie wählen, alle Einstellungen anwenden, speichern. |
| Fehlendes Icon | Warnung öffnen, exakten Slot auswählen oder Fill missing icons nutzen; installiertes Bild kontrollieren. |
| Fahrzeugfläche blockiert | Quelle/Selection und Shared UV coverage prüfen, Konflikt lösen oder bewusst dokumentierte Teilmenge akzeptieren. |
| Langer Fehlerbericht | Scrollbaren Bericht in Review & export verwenden, Copy/Open failure report. |
| Verzerrtes Modell | Source-Variante/LOD und Model diagnostics prüfen; .85 garantiert keine bestimmte Gorka-Darstellung. |
| PBO-Namen kollidieren | Unter Export settings PBO-Namen doppelklicken, eindeutigen Dateialias speichern. |
| Keine Assets/Build | Build-Abhängigkeiten, installierte Archive, Rescan und Klassenprüfung kontrollieren. |

### Validierung und Grenzen

.85: 105/119 Python-Regressionsskripte (14 historische Fehler), 20 Packaging-/Delivery-Tests bestanden, ZIP-Integrität geprüft. Native Qt/C++-Kompilierung, GUI, tatsächliche installierte Assets und In-Game-Verhalten noch lokal testen. Die 11 Backpack-Icons, das HMVEE-Decal und die Gorka-Darstellung benötigen Kontrolle. Unabhängiges Community-Tool, kein offizielles Produkt von Bohemia Interactive. Nur berechtigte Assets verwenden.
