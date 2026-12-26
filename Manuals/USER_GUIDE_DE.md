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

