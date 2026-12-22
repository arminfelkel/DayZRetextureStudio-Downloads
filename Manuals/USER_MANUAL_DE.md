# DayZ Retexture Studio - Vollständiges Benutzerhandbuch

**.40 — Gezielte Korrektur benannter Texturflächen:** Die zwei in .39 noch ausgeschlossenen Modelle können anhand der exakt verifizierten Quellklasse und Geometrie wiederhergestellt werden. Doppelte Texturpfade werden nach den benannten Flächen getrennt; unveränderte Originaleinträge bleiben erhalten. Eine fehlende Körperfläche wird nur bei ausgewählter Textur ergänzt. Vorschau, Export und Collage verwenden dieselbe UV-Zuordnung. Projekte, Masken und PAA-Kodierung bleiben unverändert; im Spiel testen.

**.39 — Texturzuordnung und schnellere Collagen:** Eindeutige Haupttexturen in gemeinsamen Modellordnern und nachgewiesene UV-Zuordnungen werden beim Prüfen und Exportieren wiederhergestellt. Gespeicherte Masken, Einstellungen und Projekte bleiben unverändert. Widersprüchliche Selektionen werden weiterhin gesperrt und genauer gemeldet. Collagen verwenden den Exportindex, begrenzte Zwischenspeicher und passende Vorschauauflösungen; die exportierten PAA-Dateien bleiben in voller Auflösung.

## Fahrzeug-Kollektionsassistent (.37 Alpha — experimentelle Windows-Funktion)

Über **Add to vehicle collection** im Vehicle Paint Studio oder den Import einer .dzvehicle-Datei gelangen Fahrzeuge in den Assistenten. Separate .dzvehiclecollection-Projekte, unabhängige Varianten, Masken, Lackierung, Chassis-, Zonen- und Anbauteil-HP, 3D-Exportprüfung und ein gemeinsames PBO pro Mod werden unterstützt. Exportoptionen umfassen Bilder/Collagen, types.xml (nominal 0), Beschreibungen, Abhängigkeiten, Klassennamen, Projektsicherung, optionale Quelldateien/PNG und CPU-Profil. Quellklassen prüfen; nativer Build und Spieltest stehen noch aus.

## Fahrzeug-Exportprüfung, Maskierung und Speichern (.35)

**Review / export preview…** oder **Export vehicle mod…** öffnet die schreibgeschützte 3D-Exportprüfung. Sie zeigt die verifizierte Vorschau, den Entwurf, das Original, rote Schutzmasken und die ausgewählte UV-Textur. Filter zeigen geprüfte, blockierte und unveränderte Flächen samt Gründen. Mit **Resolve source classes…** lassen sich die exakten Fahrzeug- und Anbauteilklassen auswählen. Fehlende Texturarrays werden nur aus eindeutig verifizierten P3D-Referenzen rekonstruiert; gemeinsame Auswahlen benötigen eine identische vollständige Zuweisung. Optional nur verifizierte Flächen exportieren; blockierte Änderungen bleiben gespeichert und werden im Bericht aufgeführt. Vorschau und Export verwenden denselben Prüfplan; PAA-Codierung, Beleuchtung und Schadenszustände können abweichen.

**Save vehicle project** speichert nach der ersten Benennung in die aktuelle Datei; **Save as…** erstellt eine andere Datei und aktiviert sie. Projektname und ungespeicherte Änderungen sind sichtbar; Strg+S / Strg+Umschalt+S. Die 3D-Maskierung bietet verbesserte Texturdetails, neutrale Beleuchtung, Originaltextur, Dreieckskanten, Zoom, Hervorhebung und Isolation. Klick wechselt zur UV-Fläche, Umschalt-Klick fügt Bereiche derselben Fläche hinzu. Auswahl anwenden, dann weitere Flächen wählen. Speichern übernimmt nur bearbeitete Masken; Abbrechen verwirft die Sitzung. Bestehende Ausrüstungskollektionen und deren Export bleiben unverändert. Ein Test in DayZ ist weiterhin erforderlich.

## Fahrzeugprojekte wiederherstellen und Logos per Mausklick platzieren (.34)

Öffne .dzvehicle über Open project. Die Original-P3D-Prüfsumme wird überprüft; verschobene Archive, umbenannte Workshop-Titel und doppelte Indexeinträge werden berücksichtigt. Bei mehreren bestätigten Quellen wähle das richtige Archiv. **Locate original model…** ermöglicht die manuelle Wahl von PBO oder P3D. Bei geänderter Prüfsumme oder unpassenden Flächen wird nicht geraten. Bestehende Einstellungen, Masken und Logos bleiben erhalten; vor dem Überschreiben aktualisierter Projekte wird eine Sicherung erstellt. Logo aus der Bibliothek wählen oder importieren, dann auf die gewünschte sichtbare 3D-Fläche klicken. Ziehen dreht, Rechtsziehen verschiebt, Mausrad zoomt, Esc bricht ab. **Place selected decal on 3D model** verschiebt ein vorhandenes Logo, bei anderer Fläche mit Bestätigung. Unlackierte Originalflächen behalten ihre Farbe. Größe, Winkel und Deckkraft bleiben einstellbar. Für den neuen reinen Logo-Modus .34 oder neuer verwenden.

## Karosserieteile laden und gemeinsam lackieren (.33)

Der Hotfix .33 löst qualifizierte Proxy-Referenzen im Archiv der ausgewählten Karosserie auf, auch bei fehlendem oder älterem PBO-Präfix. Fehlt ein Modell im Index, wird das PBO direkt geprüft. Mehrdeutige Zuordnungen werden nicht geraten. **Panel diagnostics** zeigt die genaue Ursache und erlaubt das Kopieren des Berichts. **Select exterior / chassis** wählt die erkannten Außenflächen der Karosserie, Türen, Motorhaube und Kofferraumdeckel gemeinsam; danach Farbe oder Textur/Muster aus der Bibliothek wählen. Innenraum, Motor, Glas, Leuchten, Räder und erkannte Aufkleber bleiben ausgenommen. Gespeicherte Einstellungen, Masken und Logos bleiben erhalten; neue Teile bleiben zunächst original. Für den Export **Find vehicle classes** verwenden und die Klassen prüfen. Ein Test mit echten Fahrzeugdaten steht noch aus.

## Montierte Karosserieteile und direktes Öffnen (.32)

Die Fahrzeuglackierung lädt Türen, Motorhaube und Kofferraumdeckel anhand der tatsächlichen P3D-Proxyreferenzen und Transformationsmatrizen. Die Kopfzeile zeigt geladene und nicht aufgelöste Teile. **Select exterior / chassis** kann erkannte Außenflächen der Anbauteile mit auswählen; Farbe, Muster, Logos und Masken bleiben individuell bearbeitbar. Mit **Find vehicle classes** Quellfahrzeug und bei Bedarf die Quellklasse des aktiven Anbauteils wählen. Verifizierte lackierte Teile werden als eigenständige geerbte Klassen im selben PBO exportiert; in DayZ montieren oder serverseitig Spawnable Types konfigurieren. Räder und unbekannte Proxys bleiben ausgeschlossen; Positionen, UV-Nähte und Schadenszustände im Spiel prüfen. **Open project** zeigt `.dzcollection` und `.dzvehicle` und öffnet Fahrzeugprojekte direkt mit exakt aufgelöstem Quellmodell und gespeicherten Klassen. Ältere Fahrzeugprojekte behalten Einstellungen, Logos und Masken; neue Teile bleiben unbearbeitet. Vor dem Überschreiben eines älteren Projekts wird eine Sicherung erstellt. Fehlende oder geänderte Modellidentitäten werden ohne Dateiänderung abgelehnt.

## Karosserielackierung und Ressourcenbibliothek (.31)

Zuerst **Find vehicle classes** verwenden und eine Quellvariante wählen. **Select exterior / chassis** markiert eindeutig erkannte Karosserieflächen (Dach, Kotflügel und weitere Außenflächen), ohne bekannte Motor-, Innenraum-, Glas-, Licht- und Radflächen. Hervorhebung prüfen; Strg-Klick in Liste oder Modell fügt Flächen hinzu oder entfernt sie, Umschalt-Klick in der Liste wählt einen Bereich. **Select all surfaces** umfasst auch Funktionsflächen. Farbe, Modus, Finish, Muster und einzelne UV-Einstellungen wirken auf die gewählten Flächen; die Anzeige zeigt die Werte der aktiven Fläche. **Choose texture / pattern from library…** bzw. **Choose logo from library…** nutzt vorhandene Kategorien, Ordner, Favoriten und Vorschaubilder ohne erneuten Import. Logos und Schutzmasken bleiben flächenspezifisch. Gemeinsame Hidden Selections sind nur exportierbar, wenn alle zugehörigen Flächen dieselbe verifizierte Änderung erhalten; sonst nur Vorschau. Musterübergänge können wegen einzelner UVs sichtbar sein. Bestehende Kollektionen, Masken und der Ausrüstungsexport bleiben unverändert.

## Startkorrektur und Prüfstatus (.30)

Der Build-Fehler der Fahrzeuglackierung (.29) wurde durch einen eindeutigen Funktionsnamen korrigiert. Die Kollektions-/Exportprüfung verwendet Grau (ungeprüft), Grün (Vorschauprüfung bestanden), Blau (automatische Zuordnung oder beibehaltene Maske), Orange (Prüfwarnung) und Rot (Export in der Vorschau blockiert). Beim Überfahren eines Objekts oder Texturstatus wird der Grund angezeigt; Hinweise, Warnungen und blockierte Objekte sind separat filterbar. Bei korrekter Vorschau ist kein Bestätigen eines blauen Hinweises erforderlich. Bestehende Objekte, Einstellungen, Masken und Export bleiben unverändert.


## Fahrzeuglackierung (.29)

Fahrzeug-P3D auswählen und **Modell / Textur-Slot → Fahrzeuglackierung…** oder **Menü → Fahrzeuglackierung…** öffnen. Vor der Bearbeitung **Fahrzeugklassen suchen** und eine Quellklasse wählen. Oberfläche anklicken oder in der Liste wählen; mit gedrückter linker Maustaste drehen. Materialfarbe unterstützt prozedurale Karosseriefarben und experimentelle matte, seidenmatte und glänzende Oberflächen. Der UV-Modus bietet Musterimport, Anpassungen, Logo-Ebenen mit 3D-Platzierung sowie Pinsel und intelligente Schutzmasken mit Shift-Klick. Separates `.dzvehicle`-Projekt speichern oder duplizieren. PNG/PAA-Grafik oder verifiziertes, unsigniertes Fahrzeug-PBO exportieren; nicht verifizierte Flächen blockieren den Mod-Export. Bestehende Ausrüstungsprojekte, Masken und Export bleiben unverändert. Materialvorschau ist annähernd; Anbauteile und passende Schadensmaterialien sind noch nicht vollständig unterstützt. Beschädigte Flächen können zur Originalfarbe zurückkehren. In DayZ testen.
## Texturabsicht nur Haupttextur (.28)

Bei Waffen/Zubehör mit mehreren Texturen bedeutet eine gespeicherte Schutzmaske nicht automatisch eine Farbzuordnung. Bei eindeutiger, zum Modell passender Haupttextur und mehreren alten Einträgen wird die Haupttextur gewählt; weitere Masken und Einstellungen bleiben gespeichert, aber inaktiv. Explizites Retexture kann weitere Slots hinzufügen. Ohne eindeutige Haupttextur gelten gespeicherte Einzeltexturbearbeitungen oder eine einzelne erkennbare Zuordnung; mehrdeutige reine Maskeneinträge werden zur Prüfung markiert und nicht gepackt, bis eine Auswahl festgelegt ist. **Slot-Bearbeitung freigeben → Nur ausgewählte Textur färben** speichert eine separate, rückgängig zu machende Einzelauswahl ohne frühere Einstellungen zu ändern. Automatischer Umfang, nur zugewiesene oder alle konfigurierten Slots stellen den gewünschten Umfang wieder her. Der Filter zur Texturzuordnungsprüfung umfasst bereits geprüfte Objekte. Vorschau und Export verwenden dieselbe Zuordnung und Maskenlogik. PBO-Prüfung, Klassennamenskonflikte und Spielbeleuchtung bleiben separat. Vor dem Test Projekt sichern.

## Texturzuordnung und Maskenwiederherstellung (.27)

Vorschau und Export verwenden dieselben gespeicherten Einzeltextur-Zuordnungen, vollständigen PAA-Pfade und Maskenprioritäten. Bei Waffen/Zubehör mit mehreren Texturen und genau einer erkannten objektspezifischen Zuordnung bleiben nicht zugewiesene Texturen im Original. Ohne oder mit mehreren Zuordnungen bleibt das bisherige Verhalten erhalten; fehlende Zuordnungen werden angezeigt. Nach Freigabe der Slot-Bearbeitung kann der Texturumfang explizit gewählt werden (nur zugewiesene oder alle konfigurierten Slots); einzelne Slots können im Original bleiben. Änderungen bestätigen und das Projekt speichern. Bestehende Einträge bleiben erhalten. Gespeicherte Masken haben Vorrang vor lokalen Entwürfen, passenden UV-Masken und der Originalpixel-Bibliothek. Eine wiedergefundene lokale Maske kann mit **Embed recovered mask** übernommen werden, ohne eine eingebettete Maske zu überschreiben. Fehlende Masken sind nicht automatisch rekonstruierbar. Bei nicht verifizierter Exportzuordnung zeigt die Endvorschau das Original mit Warnung. Die Vorschau vor PAA-Kodierung garantiert weder PBO-Packung noch Spielbeleuchtung. Vor dem Test Projekt und lokale Maskenordner sichern.

## Kollektion und Exportprüfung (.26)

Öffne **Collection Wizard → 05 Export → Kollektion / Exportvorschau prüfen…**. Wähle ein Objekt aus der durchsuchbaren Liste. Drehe, verschiebe und zoome das gespeicherte 3D-Modell; wechsle zwischen Exportvorschau, Originalmodell, roter Schutzmaske, UV-Textur und Variantenvergleich. Cyan markiert die gewählte PAA-Fläche. Der Inspektor zeigt Original, manuelle/automatische/deaktivierte Masken und Warnungen sowie Pfad und Muster. Filter und Zähler beziehen sich nur auf in dieser Sitzung geprüfte Objekte; Modelle werden bei Bedarf geladen. Die Prüfung ist standardmäßig schreibgeschützt. Nur für beabsichtigte Änderungen die Slot-Bearbeitung freigeben, bestätigen und Projekt speichern. Bestehende Masken, Einstellungen und Exportlogik bleiben beim Prüfen unverändert. Die Vorschau vor PAA-Kodierung ist keine Spiel- oder Exportvalidierung; unklare Zuordnungen werden markiert. Export Mod prüft wie bisher.

**Version 0.9.9.9.40 Alpha | 23. Dezember 2026**

Für DayZ-Modder, Texturdesigner, Serverbetreiber und Entwickler umfangreicher Ausrüstungskollektionen. Beschreibt das installationsfreie Windows-x64-Paket. Die Anwendung enthält keine DayZ- oder Workshop-Assets. Nur Dateien bearbeiten und weitergeben, für die eine entsprechende Erlaubnis besteht.

**Freigabestatus:** Alpha-Dokumentation für 0.9.9.9.35; öffentliches Windows-Paket ausstehend. Desktop- und DayZ-Asset-Tests erforderlich.

**Sprache:** Settings / Language (Einstellungen / Sprache) öffnen und English, German / Deutsch, French / Français, Spanish / Español, Russian / Русский oder Traditional Chinese (zh-TW) wählen. Die Einstellung wird gespeichert. Erfasste Oberflächentexte werden übersetzt; nicht erfasste Diagnosen und technische Bezeichnungen bleiben Englisch. Asset-Pfade, Klassennamen, Projektdaten, PAA/PBO und Gameplay-Werte werden nicht übersetzt. Bei fehlenden chinesischen Zeichen unter Linux eine passende Schrift installieren (z. B. Noto Sans CJK TC); Windows benötigt ebenfalls eine chinesischfähige Systemschrift. Englisch ist jederzeit wieder auswählbar.

## 1. Überblick und Begriffe

Studio erfasst lokale Spiel- und Workshop-Ressourcen, zeigt unterstützte P3D-/OBJ-Modelle, decodiert PAA-Texturen, bringt Grafiken auf, schützt ausgewählte UV-Komponenten und erzeugt experimentelle DayZ-Mod-Ausgaben. Eine korrekte Vorschau beweist noch keinen korrekten Export.

- **Asset:** Modell (P3D), Textur (PAA), Materialbeschreibung (RVMAT), Konfiguration oder weitere erfasste Quelle in installierten Spiel-/Mod-Archiven.
- **Textur-Slot / UV:** Material-/Texturbezug eines Modells und Zuordnung von Oberflächenkoordinaten zu Bildpixeln. Gürtel und Stoff können getrennte Slots besitzen.
- **Muster / Ressource:** importierte Grafik, wiederverwendbare Textur, Maske, Decal oder Vorschau-Material-Map. Die Bibliothek enthält Kopien; Spieldateien werden nicht ersetzt.
- **Schutzmaske:** definiert erhaltende oder gesondert umfärbbare UV-Bereiche; lokal bzw. mit gespeicherten Elementdaten abgelegt.
- **Preset (.dzpreset):** wiederverwendbare Bild- und Reglerwerte. **Projekt (.dzcollection):** bearbeitbare Masterdatei mit Sets, Ausrüstung, Gameplay und Mod-Metadaten.
- **Set / Variante:** Ausrüstung mit gemeinsamem Muster, ggf. mit Einzel-/Slot-Overrides. Unterschiedliche Motive sollten in getrennten Sets desselben Projekts liegen.
- **Mod-Export:** generierte Texturen, Konfiguration, Berichte und bei erfolgreichem Packing eine PBO. Eine PBO ersetzt kein bearbeitbares Studio-Projekt.

## 2. Windows x64 Portable installieren

**Windows 10/11 x64:** Laden Sie die portable ZIP-Datei unter [Releases](https://github.com/arminfelkel/DayZRetextureStudio-Downloads/releases) herunter. Entpacken Sie die gesamte ZIP-Datei in einen beschreibbaren lokalen Ordner und starten Sie `Run-DayZRetextureStudio.cmd`. EXE, DLLs, Plugins, eingebettetes Python und `odol_helper` zusammenlassen. Prüfen Sie den Download und sichern Sie Ihre Projekte vor dem Test.

1. Laden Sie das portable Windows-ZIP unter Releases herunter, sobald es verfügbar ist.
2. Portables Windows-ZIP vollständig in einen beschreibbaren Ordner entpacken, z. B. C:\DayZRetextureStudio\.
3. Run-DayZRetextureStudio.cmd starten. EXE, Qt-DLLs/Plugins (inkl. platforms und sqldrivers), python, odol_helper und Lizenzhinweise zusammenlassen. Nicht aus dem ZIP starten und nicht nur die EXE verschieben.
4. Für das erfolgreich erstellte CI-Paket sollte keine separate Python-, Qt-, OpenCV- oder MSYS2-Installation nötig sein. Python 3.14.11 ist eingebettet. Andere Quellcode-/lokale Builds können Python 3 benötigen.
5. Den ersten Asset-Scan abwarten; falls erforderlich DayZ-/Workshop-Ordner manuell hinzufügen.



**Portable-Umfang:** installationsfreie Laufzeit, kein vollständig autarkes USB-Benutzerprofil. Einstellungen, Asset-Index und importierte Ressourcen liegen weiterhin in plattformspezifischen Benutzerdaten (AppData unter Windows; Qt-Anwendungsdatenpfad unter Linux). Bei verschobenem eigenen Hintergrundbild kann der Studio-Verlauf erscheinen. Ressourcen und Projekte separat sichern.

Echte GPU-Tests bleiben erforderlich. Qt fordert Desktop OpenGL 3.3 Core; ein erfolgreicher CI-Build bestätigt weder Live-Rendering noch Compositor, Offscreen-Collagen oder vollständige DayZ-Exporte. Auf echtem PC mit aktuellem Grafiktreiber zunächst ein kleines Modell und einen kleinen Export testen.

## 4. Erster Start, Scannen und Asset-Erkennung

Links im **Studio Tools**-Akkordeon befindet sich **Asset Library / Search** (Asset-Bibliothek/Suche). Studio versucht Steam-, DayZ- und Workshop-Verzeichnisse automatisch zu erkennen und pflegt einen SQLite-Index. Der Scan soll nur lesend erfolgen.

1. Nach Mod-Änderungen Rescan (erneut scannen) verwenden. Fehlende oder eigene Ordner über Menü / Assets / Add asset folder hinzufügen; berechtigten Quellordner wählen.
2. Mit All sources und All categories beginnen. Nach billboard, cargo, crye oder *.p3d suchen; Quelle, Kategorie und Asset-Typ filtern.
3. Exaktes Modell und Quell-Mod wählen. Bei begrenzter Liste Show 1000 more results oder präzisere Suche verwenden.
4. Mehrere Ausrüstungseinträge, soweit unterstützt, mit Strg/Umschalt und Add to collection auswählen. _M/_F/_G-Familien und Reihenfolge prüfen.

Ein P3D kann geometrisch angezeigt werden, obwohl die Originaltextur nicht decodiert wurde. Quellarchiv, Modell-Slot und Originaltextur einzeln prüfen; keine fremde Quellklasse erraten. Die untere Pfadleiste zeigt Asset-Container/Datei und Texturpfad; bei gekürztem Wert zeigt der Tooltip den vollständigen Pfad.

**Kompatibilitätsprüfung (Audit) vor dem Export:** Nach Upgrade einmal Rescan ausführen, um auch Konfigurations-Header zu erfassen. Auf 3D-Modelle und bei Bedarf Quelle oder Exportstatus filtern. Audit öffnen: ausgewählte Modelle, die nächsten 25 ungeprüften oder alle passenden Modelle prüfen. Die Gesamtprüfung läuft im Hintergrund; Button/Tooltip und Statusleiste zeigen geprüft/gesamt, Laufzeit und Phase. Ab .96 wird ein persistenter Config-Index genutzt, ohne vollständige Mesh-Erzeugung. Große Bibliotheken können weiterhin Zeit benötigen. Abbrechen behält fertige Ergebnisse; später ungeprüfte Modelle fortsetzen.

Status: Mod-ready-Kandidat (bestätigte Modell-/Klassen-/Selection-Zuordnung und lesbare Farbtexturen), nur Textur, Modell-/Material-Route erforderlich, nicht verifiziert oder noch ungeprüft. Über Icons fahren für Klassennamen und Gründe. Beim Rescan bleiben Icons passender Assets erhalten, gelten jedoch als veraltet; erneut prüfen. Abschluss-/Abbruchdialog zeigt Zähler und bietet Save Report (Bericht speichern) an; der Bericht enthält gespeicherte Ergebnisse. Ein Audit ist kein In-Game-Nachweis. Die schnelle, begrenzte Prüfung kann Referenzen übersehen; ggf. manuell untersuchen.

## 5. Modelle, Quellvarianten und Textur-Slots

Unterstütztes P3D (experimentelle ODOL-Unterstützung oder bearbeitbares MLOD) bzw. OBJ öffnen. Unter **Texture Properties / Model / texture slot** (Textur-Eigenschaften) Quellpfad lesen und wirklichen Slot wählen. Die Schaltfläche **Materials** im Viewport öffnet diesen Inspektor und die direkte Slot-Auswahl; bei fehlendem Slot zuerst ein unterstütztes Asset wählen. Im Vollbild wird dazu die Arbeitsfläche wiederhergestellt.

1. Sichtbaren Farbtextur-Slot wählen und mit Preview original source variant geprüfte Klassen/Farbvarianten ansehen.
2. Geeignete einfarbige Basis (z. B. CB/KHK oder RG, sofern tatsächlich vorhanden) wählen, um Multicam-Durchscheinen zu vermeiden. Show original source colour vergleicht die gewählte Original-PAA.
3. Motiv aufbringen und alle relevanten Flächen kontrollieren. Gürtel- und Stoff-Slots benötigen ggf. eigene Masken und Werte.
4. Gespeicherte Elemente über den Vorschaubrowser des Wizards im richtigen Kontext öffnen. Vor Wechsel Save current item changes und danach Save project verwenden. Close project löscht den aktiven Projektbearbeitungszustand, nicht den Index.

Die Texturleiste zeigt Output, Source, Normal, Ambient und zuletzt gerenderte Maske. Ein Strich bedeutet, dass keine Map verfügbar ist; das ist kein Beweis für einen fehlgeschlagenen Export.

**Originalvarianten ab .96:** MilitaryCap BDU/Desert/Woodland nutzt kanonische Pfade, benannte Hidden Selections und verifizierte Texturfamilien, auch zusammengefasste Aliase eindeutig einfarbiger Oberflächen. Wenn nur eine bearbeitbare Oberfläche und eine eindeutige Farbtextur vorhanden sind, ist ggf. eine reine Vorschau möglich; diese erlaubt weder Klassenexport noch Maskenübertragung. Unklare Mehrflächen-Zuordnungen werden nicht geraten. Nur bei passender UV-/Komponentenidentität bleiben Masken erhalten. Bei Fehler Texturpfad und ausgewählten Klassennamen mit Bericht sichern.

## 6. Erweiterte Ressourcenbibliothek und Bildimport

Die **Resource library** (Ressourcenbibliothek) unten in der Mitte behält den bisherigen Musterordner und gespeicherte Projektgrafiken. Kategorien haben eigene Ordnerbäume:

- **Patterns / Muster:** einmal klicken, um ein Muster anzuwenden; der bisherige Musterwähler bleibt für Varianten nutzbar.
- **Textures / Texturen:** Doppelklick oder Apply selected, um ein Bild als Grafik zu verwenden, ohne die geprüfte Original-UV zu ersetzen.
- **Masks / Masken:** Maske mit exakt gleichen Quellbildabmessungen wählen. Der Schutzmaskeneditor öffnet zur Prüfung; ausdrücklich Save and apply. Save current mask erzeugt eine wiederverwendbare Bibliothekskopie.
- **Decals / Grafiken:** Motiv im Modus Fit-entire-image verwenden; oder den separat positionierbaren Decal-Ebeneneditor nutzen.
- **Materials / Materialien:** gewählte Normal- oder Ambient-/Occlusion-Map nur für die Vorschau, nicht als exportierter Materialersatz.

Add images oder Drag-and-drop in Kategorie/Ordner verwenden. PNG, JPEG, BMP, WebP, TGA und PAA werden erkannt; optionale Formate hängen von Qt-Plugins ab. Importierte Bilder werden kopiert bzw. in PNG normalisiert; Originale bleiben unverändert. Mehrfachauswahl mit Strg/Umschalt. Ordner erstellen, umbenennen/löschen, Bilder verschieben und umbenennen; Auswahl vor dem Entfernen kontrollieren. Nach Name, Ordner oder Abmessungen suchen. All resources, Favourites, Recently used, Stern-Umschalter sowie View (Raster/Liste, drei Vorschaugrößen) verwenden. Favoriten und zuletzt verwendete Einträge werden je Kategorie/relativem Pfad gespeichert. Große Galerien erzeugen Vorschaubilder schrittweise.

Für Sets Choose artwork from resource library in Wizard-Registerkarte 3 oder externes Bild nutzen. Ab .99 zeigen dieser Wähler und Duplicate selected set in Registerkarte 5 alle fünf Kategorien mit eigenen Ordnerbäumen, Suche und Tooltips. Startkategorie folgt der Hauptbibliothek. Leere Kategorien zeigen einen Importhinweis. Muster/Texturen werden mit aktuellen Werten als Farbgrafik genutzt; Decals werden eingepasst. Masken/Materialien nur nach ausdrücklicher Bestätigung als normale Farbgrafik wählen. Echte UV-Schutzmasken und Vorschau-Normal-/Ambient-Maps über die eigenen Studio-Werkzeuge anwenden. Beim Duplizieren mehrere Bilder in der aktiven Kategorie wählen. Aussagekräftigen Applied texture name vergeben; er kann Klassennamen beeinflussen.

Bisherige Muster liegen unter Qt AppDataLocation/patterns, andere Kategorien daneben unter resource_library. Bestehende Muster-PNGs benötigen keine Migration. Vor Löschen/Umbenennen Projektreferenzen und eingebettete Grafiken prüfen; Originalbilder, Projekte, Masken und eigene Hintergründe separat sichern.

**Kategorien verwalten (.98):** Beim Überfahren der fünf Registerkarten erscheint eine Erklärung auf der gewählten Oberflächensprache. Move to folder verschiebt innerhalb derselben Kategorie; Move to category ändert die Funktionskategorie und optional den Zielordner (vorhandener Ordner oder Wurzel). Ein oder mehrere Bilder auswählen, Schaltfläche oder Kontextmenü nutzen. Ziel wählen, bestätigen und optional Ziel öffnen. Beide Befehle verwenden den Theme-gerechten Studio-Dialog. Gleichnamige Zieldateien werden übersprungen, nicht überschrieben. Fehlgeschlagene Dateien bleiben sichtbar und werden gemeldet. Favoriten und zuletzt verwendete Einträge folgen erfolgreichen Verschiebungen. Bilddaten und bestehende gespeicherte Projekte bleiben unverändert. Ab .99 durchsucht der Wizard-Wähler alle Kategorien, auch verschobene Bilder in ihrem neuen Ordner. Materialien sind Vorschau-Maps, keine generierten RVMAT-Definitionen.

![Fünf Ressourcen-Kategorien in einer früheren Originalaufnahme; aktuelle Builds unterstützen auch Kategorie-Verschiebungen und den vollständigen Wizard-Auswahldialog.](screenshots/resource-tabs.jpg)

## 7. Texturbearbeitung und Einstellungen

- **Smart retexture (experimental):** Tarnmuster mit wahrgenommenen Falten; altes Raster kann durchscheinen.
- **Full replacement:** klare Patch-, Logo- oder Schildgrafiken; gebackene Materialdetails können verloren gehen.
- **Tint original (legacy):** ändert Farbe, behält Originalmustercharakter.
- **Material-based retexture:** reduziert aus Farbe abgeleitete Details, Stoff kann flach wirken.
- **Fabric-preserving retexture (experimental):** heuristischer Erhalt von Falten/Nähten bei Reduktion alter Tarnmerkmale.

Texture Properties / Artwork / import öffnen; Muster oder Solid colour wählen. Pattern / adjustments enthält Skalierung, Rotation, Ersetzungsstärke und Fit; Farb-/Detail-/Grafik-/Maskenbereich enthält Helligkeit, Kontrast, Sättigung, Gamma, Detailstärke, Stoff-/Nahtfeinheiten, Dunkeldetails, Rasterunterdrückung, Versatz und Schutz. 0 % Replacement strength zeigt das Original; höhere Werte stärker das neue Motiv. Skalierung/Rotation verändern das UV-Bild, nicht die Modellgeometrie.

Fit texture to object bietet Kacheln, ganzes Motiv einpassen und füllen/zuschneiden. Für Schilder und Patches mit Full replacement, Fit-entire-image beginnen und UV prüfen. Normalstärke und Studiobeleuchtung sind Vorschauwerte, keine neu exportierten _nohq.paa oder physikalische Materialdefinition. Vor Bewertung des Ergebnisses mit der gewählten Quelle vergleichen.

**Live-UV-Bearbeitung und Exporttreue (0.9.9.9.0+):** UV-Änderungen wechseln von Wireframe/Triplanar zur UV-Bearbeitungsvorschau. Detailregler wählen bei Bedarf Fabric-preserving; Farb-/Schutzänderungen verlassen Clean-artwork, Größen-/Drehänderungen eingepasster Grafiken schalten auf Kachelung um. Sichtbar geänderten Modus prüfen. Preset-Laden stellt Werte ohne diese Automatismen wieder her. Offene Änderungen am verifizierten Kollektions-Slot werden vor Slotwechsel bzw. Wizard/Export übernommen; Speicherfehler stoppt die Aktion. Projekt speichern. PBR, Normalstärke, Beleuchtung und Triplanar bleiben Vorschau.

![Muster- und Anpassungsregler (Ausschnitt einer früheren Originalaufnahme). In .12 nutzen UV-Änderungen den Export-Renderer.](screenshots/texture-adjustments.jpg)

![Detail- und Ausrichtungsregler (Ausschnitt einer früheren Originalaufnahme). Werte können pro UV-Slot variieren.](screenshots/texture-details.jpg)

**Unabhängige Decals (.5–.6):** Decal layers unter Artwork / import für den gewählten Farb-/UV-Slot öffnen. Add image oder Grafik in der Decal resource library auswählen und Add decal. Transparente PNGs eignen sich für Logos. Jede Ebene eindeutig benennen (z. B. Chest, LeftSleeve, RightSleeve, Back). UV-Bild anklicken oder Place on 3D model und sichtbare Oberfläche anklicken. Horizontal UV, Vertical UV, Logo size (% der UV-Breite), Rotation und Opacity einstellen; blaue Eckgriffe ziehen zur Größenänderung. Printed logo, Fabric-preserving print oder Raised thread (Näherung) wählen. Duplicate layer für zweiten Ärmel; Flip UV position X spiegelt die Position, nicht zwingend die Grafik. Grafik bei Bedarf horizontal/vertikal spiegeln. Move up/down regelt Ebenenreihenfolge; einzelne Ebenen entfernen oder ausblenden. Geteilte/gespiegelte UVs können Logos wiederholen oder spiegeln; von allen Seiten überprüfen. Der rechte scrollbare Inspektor bleibt bei kleinen Fenstern erreichbar. Elementänderungen und Projekt speichern: Decal-Grafiken, Position und Werte gehören zum Slot-Preset und werden in die Exporttextur eingerechnet, nicht als separate RVMAT-Änderung.

## 8. Allgemeine Texturausrichtung: Schilder und Patches

Eine lesbare importierte Grafik kann auf einer P3D-Fläche rückwärts erscheinen. Ausrichtung ist modell- und slotbezogen, keine allgemeine Regel für Patches oder Billboards.

1. Wirklichen Bildtextur-Slot wählen; asymmetrisches, lesbares Motiv importieren.
2. Texture orientation rechts im Inspektor öffnen oder horizontale/vertikale Spiegelung bei den Versatzwerten suchen.
3. Nur bei Bedarf spiegeln; Winkel, Größe und Versatz getrennt anpassen. Orientierung über Merk-/Speicherfunktion für Modell/Slot sichern und mit zweitem Bild prüfen.
4. Einzeländerungen, Set und Projekt speichern; Export sowie die tatsächliche Fläche im Spiel kontrollieren.

Generische Modell-/Slot-Profile ersetzen die alte implizite FOG-Patch-Spiegelung; alte Projekte benötigen ggf. erneute Kalibrierung. Gegensätzliche UV-Layouts sind nicht zwangsläufig mit einer Spiegelung pro Slot korrigierbar. Texturausrichtung und Kamerarotation unterscheiden. Lesbare Galerie oder Collage beweist keine korrekten In-Game-UVs.

## 9. Schutzmasken und Umfärben

**Mausnavigation (.18):** Linksklick startet eine Auswahl; Umschalt+Klick fügt weitere Flächen zur gemeinsamen cyanfarbenen Vorschau hinzu. Links ziehen (mit oder ohne Umschalt) dreht; rechts ziehen verschiebt; Mausrad zoomt. Winkel oder Auswahlmodus berechnen alle gewählten Flächen neu. Isolierung für verborgene Flächen ausschalten. Auswahl einmal anwenden, dann speichern. Klassische Werkzeuge bleiben unverändert.

**Erweiterte 3D-Details (.18):** Die Detailansicht zeigt Originaltextur, verfügbare Normal-/Umgebungsmaps, aufgehellte Schatten und transparente Masken. Neutrale Geometriebeleuchtung und Originaltextur bleiben wählbar. Mausrad zoomt zum Cursor (bis 12×); Modell einpassen setzt zurück. Dreieckskanten anzeigen; Feine Fläche beachtet Winkel und UV-Nähte, Einzeldreieck wählt exakte Flächen. Für eingebackene Details Pinsel / Radierer in 3D oder UV nutzen. Mesh, Maps und Export bleiben unverändert. **Projekt speichern** neben Öffnen, im Menü und mit Strg+S speichert zuerst geprüfte offene Bearbeitungen, in die bestehende Datei oder fragt nach einem Dateinamen.

**Erweiterte intelligente 3D-Maskierung (.15):** Unter **Protection → Edit component protection mask…** entweder die erweiterte intelligente 3D-Maskierung oder die bisherige klassische UV-/Farbmaskierung wählen. Ein Modell und den Farbtextur-Slot laden. Neutrale Beleuchtung macht dunkle Flächen sichtbar. Eine Fläche anklicken: Winkelauswahl stoppt an scharfen Kanten, zusammenhängende Geometrie folgt gemeinsamen Kanten, UV-Insel stoppt an UV-Nähten, Material-Slot wählt alle zugehörigen Flächen. Cyan zeigt die ausstehende Auswahl, Rot die Schutzmaske. Auswahl isolieren, UV-Kanten erweitern/verkleinern, hinzufügen, abziehen oder ersetzen, Auswahl anwenden und speichern. Beide Editoren verwenden dieselbe Maske und Undo/Redo. Gemeinsame UVs können andere Flächen betreffen; gekachelte, ungültige und degenerierte UV-Dreiecke werden übersprungen.

Schutzmasken erhalten oder färben bestimmte UV-Komponenten kontrolliert um: Knieschoner, Velcro, Gurte, Taschen, Gürtel, Reißverschlüsse und Nähte. Gleiche Abmessungen allein bedeuten keine kompatible Maske.

1. Tatsächlichen Slot auswählen und Component protection mask öffnen. Pinsel/Radierer, Lasso oder Polygon verwenden; Mausrad zoomt, unterstütztes Ziehen verschiebt. Rückgängig/Wiederholen nutzen.
2. Polygone am Startpunkt, mit Enter oder Doppelklick schließen, soweit angeboten. UV-Quelle und sichtbares Modell prüfen; nur gewünschte Komponenten schützen.
3. Save and apply. Bei gespeichertem Element zusätzlich Collection edit / Save current item changes und danach Save project verwenden.
4. Recolour masked components für kontrollierte Farbänderungen ohne Änderung der Maskengeometrie. Gewünschte Farbe/Erhalt wählen und prüfen.
5. Library Masks lädt eine gleich große Maske zur ausdrücklichen Prüfung; eine Bibliothekskopie allein speichert nicht die aktive Slotmaske des Sets.

Kompatible Farbvarianten können Masken teilen, wenn UV-Familie/Komponente und Abmessungen stimmen. Stoff und Gürtel bekannter Gen3-Hosen bleiben getrennt. Bei Fallback-/Auto-Maske im Bericht besonders prüfen, auch bei erfolgreichem Packing. In Wizard-Registerkarte 5 verändert Recolour masked components in selected collection die geschützte Darstellung der ausgewählten Variante; Synchronisieren mehrerer Sets ist ein separater Vorgang.

**Farbwahl und Maskenoperationen (.6–.9):** in Component protection befinden sich UV-Textur und 3D-Modell links; der rechte Inspektor ist scrollbar. Die 3D-Ansicht liest Original-UV-Farben über eine Software-Vorschau ohne zweiten OpenGL-Kontext. Colour picker wählen und gewünschte Schutzfarbe anklicken. Colour tolerance regelt Farbton-Ähnlichkeit, Brightness tolerance unabhängig hellere/dunklere Schattierungen. Bei schwarzen Shirt-Bereichen einen mittleren Schwarzton wählen, Farbtoleranz niedrig halten und Helligkeitstoleranz erhöhen, bis Falten und Glanzstellen erfasst, olivfarbene Stoffe aber ausgeschlossen sind. Whole texture erfasst passende UV-Inseln; Connected component folgt lokalen Kanten, Component reach begrenzt die Ausbreitung (Prozent der kürzeren Texturseite). Gürtel, Knieschoner und Reißverschlüsse einzeln hinzufügen; feine Details mit kleinem Pinsel bearbeiten. Edge growth erweitert die Auswahl geringfügig, 0 bleibt präzise.

**Add to mask / Subtract from mask / Replace mask:** Operation vor dem Farbklick wählen. Um alles außer einer einfarbigen Stofffläche zu schützen, Replace mask wählen, Stoff anklicken, rote Auswahl prüfen und Reverse mask drücken. Umkehr betrifft sichtbare Pixel; Undo macht den letzten Schritt rückgängig. Rot bedeutet geschützt. Lasso/Polygon in der UV-Ansicht: links hinzufügen, mittlere Taste radieren, rechts ziehen verschiebt, Mausrad zoomt. In 3D mit Umschalt+Linkszug drehen. Save and apply speichert die UV-Maske in Originalauflösung; Varianten mit exakt dieser Originaltextur können dieselbe Maske verwenden. UV-Zuordnung vor Wiederverwendung prüfen.

**Komponentenfarbe und Details (.10):** Component colour / detail… öffnet die Darstellungseinstellungen. Original erhalten, Black (fast schwarz #171717), eigene Farbe oder automatische Musterfarbe wählen. Bei Umfärbung Preserve texture detail aktivieren. Recolour strength, Texture detail, Fine fabric and stitching und Dark detail protection beeinflussen ausschließlich geschützte Bereiche. Mask overlay (red), Component appearance oder Original texture vergleichen. Die Komponenten-Vorschau verwendet die Originaltextur; Studio zeigt die vollständige Kombination mit Muster und Decals. Alte Einstellungen bleiben bis zur Aktivierung des erweiterten Modus unverändert. Save and apply, aktuelle Elementänderungen speichern und Save project. Pre-PAA-PNG und Export-Bericht vergleichen; derselbe Renderer übernimmt Slot-Einstellungen beim Export.

## 10. Presets und Einzeltextur-Export

Wiederverwendbare .dzpreset-Werte über Presets / Save texture preset speichern; Apply texture preset lädt sie. In Registerkarte 3 übernehmen Load .dzpreset oder Use current editor settings Preset und Reglerwerte. Muster, Einstellungen und Quellkontext vor dem Speichern prüfen.

Unter Reset / export tools einzelne PNG/TGA oder experimentelle PAA ausgeben. Eine Textur allein ist keine installierbare Mod. Export retexture source generiert Quellen statt gepackter Mod. Präfix, Variante, Config-Kategorie, Original-/neue Klasse, Anzeigename, CfgPatches-Abhängigkeiten, Reihenfolge der Hidden-Selection-Texturpfade und exportierenden Elternordner prüfen. Das .88-Formular scrollt, während OK/Cancel in der festen Fußzeile bleiben. Erkannte Werte kontrollieren; mehrdeutige Klassen nicht erraten.

## 11. Collection Wizard: alle fünf Registerkarten

Collection Wizard in der adaptiven Symbolleiste oder Studio Tools öffnen. Ein Projekt verwaltet unabhängige benannte Sets. Der Wizard ist verschiebbar, bleibt aber modal: kein zweiter gleichzeitig bearbeitbarer Live-Arbeitsbereich.

- **01 Mod setup:** Mod-Anzeigename, Klassenpräfix, Autor, Version, Beschreibung und Zielpfad. Bezeichner für types.xml, Händlerdateien und bestehende Installationen stabil halten.
- **02 Equipment:** P3Ds suchen, hinzufügen/entfernen, Modellfamilien und Reihenfolge prüfen. Ziehen/sortieren oder Auf-/Ab-Schaltflächen nutzen, soweit angeboten; Collagenreihenfolge prüfen. Gespeichertes Element im zugehörigen Set bearbeiten.
- **03 Set settings:** Variant name und Applied texture name, Musterwähler, Preset oder aktuelle Editorwerte, geprüfte Quellvarianten und Einzel-Overrides nach Bedarf. Ein Set verwendet sein gemeinsames Muster.
- **04 Gameplay:** Clothing & Gear, Infected / Zombies, Animals oder Vehicles wählen. Einzel- und Sammelwerte gehören hierhin; .97 entfernt reine Kleidungs-Standardwerte aus Registerkarte 3. Umfang und Vererbung siehe Abschnitt 14.
- **05 Export:** gespeichertes Set auswählen, Elemente ansehen/bearbeiten, duplizieren, zum Bearbeiten laden, Ausrüstung und kompatible Masken synchronisieren, Schutzbereiche umfärben, Variante speichern/entfernen, Projekt öffnen/speichern und Mod exportieren.

Speichern erfolgt in Stufen: Save current item changes aktualisiert bei Bedarf das gespeicherte Einzelteil, Add/save variant das Set im Speicher, Save project schreibt .dzcollection. Kopie neu öffnen und kontrollieren. Die hervorgehobene Schaltfläche Export Mod der Symbolleiste ist wieder verfügbar und öffnet den Export-Workflow; Registerkarte 5 bleibt als Alternative.

**Varianten sortieren und prüfen (0.9.9.9.3–.4):** Unter 05 Export eine/mehrere Varianten mit Strg/Umschalt wählen. Move selected up/down ändert Projekt-/Exportreihenfolge, nicht die Inhalte. Projekt speichern. Eine Variante wählen und Review collection / export preview öffnen. Die kleinen Auf-/Ab-Pfeile unten links wechseln zur vorherigen/nächsten Variante in gespeicherter Reihenfolge. Der Zähler zeigt Position/Gesamtzahl; am Rand sind die Pfeile deaktiviert (kein Umlauf). Titel, Modelle, UV-Slot, Grafik und Vorschau aktualisieren sich. Gleiches Modell und gleicher UV-Slot bleiben gewählt, sofern vorhanden; sonst erstes Modell/Standard-Slot.

**Studioeinstellungen übernehmen:** Modell und Original-Farb-/UV-Slot wählen. Use current editor settings kopiert aktuelle Anpassungen (Modus, Einpassung, Größe, Farbe, Ausrichtung, Details und Komponentenfarbe) nur auf diesen Slot. Include editor artwork ist standardmäßig aus, damit das Zielmotiv erhalten bleibt; nur aktivieren, um auch das Motiv zu ersetzen. Beim Wechsel wird es zurückgesetzt. Schutzmaskenpixel des Ziels, Quellklasse, Gameplay und andere Varianten bleiben unverändert. Refresh preview rendert gespeicherte UV-Grafik erneut; Übernahme aktualisiert automatisch. Edit selected item in Studio öffnet angezeigte Variante/Slot. Änderungen mit Save project sichern. Vorschau ist ein UV-Bild, keine 3D-Ansicht.

![Wizard-Registerkarte 05 (Originalaufnahme 0.9.9.9.1). Variante hier wählen; ab .3 stehen unter der Liste Schaltflächen zum Hoch-/Runterschieben zur Verfügung.](screenshots/collection-export-991.jpg)

![Originalaufnahme der Kollektionsvorschau in 0.9.9.9.3. Im markierten Bereich unten links ergänzt .4 die Pfeile und den Positionszähler; diese neuen Bedienelemente sind hier noch nicht sichtbar.](screenshots/collection-preview-993.jpg)

**Große Projekte (0.9.9.9.2+):** .dzcollection ist ein eigenständiger Binärcontainer mit kompakten Metadaten und deduplizierten verlustfreien PNG-Grafiken/-Masken. Keine feste 1-GB- oder Objektgrenze; Speicherplatz, RAM, Bildabmessungen und OS-/Qt-Grenzen bleiben. Bilder werden in den Cache gestreamt und bei Bedarf decodiert; Speichern zeigt Fortschritt und erfolgt atomar. Platz für alte Datei, temporäre Ausgabe und Cache einplanen.

Alte JSON-Projekte bleiben lesbar. Beim Überspeichern wird zuerst eine eindeutig benannte .legacy.dzcollection-Sicherung erstellt. Neue Binärprojekte sind mit älteren Builds nicht lesbar. Sicherung behalten und Migration an einer Kopie testen. Altes JSON-Laden braucht ausreichend RAM. .dzpreset bleibt unverändert.

## 12. Ausrüstung hinzufügen, bearbeiten, ersetzen, entfernen

**Sichere Kollektionsbearbeitung (.19):** Rechtsklick → Zur aktiven Variante hinzufügen, zu anderer Variante, zu allen Varianten (mit Bestätigung) oder neue Variante erstellen. Vorhandene Modelle, Grafiken, Quellen, UV-Einstellungen, Gameplay und eingebettete Masken bleiben erhalten; Duplikate werden übersprungen. Neue Modelle nutzen die Grundeinstellungen der Zielvariante. Neue Masken werden separat zwischengespeichert und für verifizierte UV-Texturen eingebettet; bei abweichender Quelle das neue Objekt in Studio öffnen und speichern. Aktive Variante im Menü oder Assistenten wählen. Die Kopfleiste zeigt Projekt, Variante und ungespeicherte Änderungen. Strg+S speichert; Projekt speichern unter… erstellt eine Kopie. Vor jedem Überschreiben wird die vollständige vorherige Datei im Nachbarordner `<Dateiname>.dzcollection.history` gesichert (Menü → Projektverlauf…). Sicherungen werden nicht automatisch gelöscht. Bei Sicherungsfehler bleibt die Originaldatei unverändert. Vorgemerkte Modelle bleiben beim Schließen des Assistenten erhalten; Entwürfe erst mit Variante speichern übernehmen. Entfernen/Ersetzen nur nach Bestätigung.

**Alternativer Assistenten-Workflow:** Projekt sichern; neues P3D über normale Asset-Bibliothek laden, nicht im alten Bearbeitungskontext. Originalklasse, Slot und Maske bestätigen. Ziel-Set auf Registerkarte 5 zur Bearbeitung laden/auswählen, Modell in Registerkarte 2 hinzufügen oder mit Add to collection übernehmen; gemeinsame Mitgliedschaft prüfen. Add/save variant, beabsichtigtes Überschreiben bestätigen und Save project. Neu öffnen und Mitgliedschaft vor Export kontrollieren.

**Gespeichertes Element bearbeiten:** Registerkarte 5, Set wählen, Preview/edit items in selected collection, Modell/Slot wählen, View/edit in Studio. Quelle, Musterparameter, Orientierung oder Schutz nach Bedarf ändern. Save current item changes, Projekt speichern, gespeicherten Slot und Maske bestätigen.

**Ersetzen/entfernen:** im gewünschten Set altes Element in Registerkarte 2 entfernen und ggf. Ersatz hinzufügen. Elternklasse, Quell-Slot, Masken und Gameplay erneut prüfen. Variante und Projekt speichern. Entfernen aus einem Set löscht das Element nicht automatisch aus anderen Sets.

## 13. Sets duplizieren und Kollektionen aktualisieren

**Große Varianten und sicher umbenennen (.20):** Im Kollektion-Assistenten, Reiter 05, das Duplikat wählen und **Ausgewählte Variante umbenennen…** anklicken. Alternativ laden, den Variantennamen ändern und Variante hinzufügen / speichern. Dabei bleiben Modelle, Masken, Quellen, individuelle Einstellungen und Spielwerte erhalten. Der angewendete Texturname bleibt separat. Vorhandene Namen werden abgelehnt. Für neue Varianten Duplizieren oder Zu Kollektion hinzufügen → Neue Variante verwenden. Bildimport beim Duplizieren und Maskenprüfung neuer Objekte laufen im Hintergrund mit Fortschrittsanzeige. Danach Projekt speichern; zuerst mit einer Sicherungskopie testen.

Mitgliedschaft, Klasse/Quelle, Masken und Gameplay der Mastervariante fertigstellen; Variante und Projekt speichern. In Registerkarte 5 Duplicate selected set und neue Muster/Namen wählen. Kopie prüfen: Ausrüstung und kompatible Einzelwerte sollten erhalten bleiben, Motiv und Benennung sich ändern. Zunächst kleinen Testexport erstellen.

Für Änderung eines Sets Variante laden, Muster auf Registerkarte 3 ändern, Namen prüfen und speichern. Unterschiedliche Motive (z. B. Billboard und Kleidung) in getrennten Sets verwalten. Ausrüstung und UV-Masken nur bewusst nach geprüfter Kompatibilität und bestätigtem Umfang über Varianten synchronisieren; dies kann mehrere Sets ändern. Sicherung behalten und Kopien einzeln prüfen.

**Basis und Logos unabhängig duplizieren:** in Registerkarte 05 gespeichertes Masterset wählen und Duplicate selected set. Replace base from resource library (mehrere Varianten), Keep existing base oder Restore original source colour wählen. Je benannter Decal-Ebene Keep logo, Replace logo (Choose artwork…) oder Remove logo wählen. Gleichnamige Ebenen in Slots sind betroffen; Positionen, Masken und Gameplay bleiben erhalten. Ärmel-Logos unterschiedlich benennen, wenn sie unabhängig ersetzt werden sollen. Neue Varianten vor Export speichern und prüfen.

## 14. Gameplay-Einstellungen und Klassenkonfiguration

Neue Gameplay-Werte werden ausschließlich unter 04 Gameplay bearbeitet. Der horizontal scrollbare Gruppenwähler trennt Kleidung/Ausrüstung, Infizierte/Zombies, Tiere und Fahrzeuge. Werte gelten je Modellfamilie in der aktuellen Variante; Variante und Projekt zum Speichern sichern.

**Kleidung und Ausrüstung:** HP entspricht Haltbarkeit. Original (0 HP) übernimmt die Quellgesundheit und setzt nicht null Lebenspunkte. Isolation: Original (kein Override), Worst (0,00), Low (0,25), Normal (0,50), High (0,75), Best (1,00). Worst ist ein expliziter Wert, keine Vererbung. Cargo: beide Abmessungen positiv oder beide Original; Slots = Breite x Höhe. Die kompakte Rastervorschau zeigt die Größe. Generiertes itemsCargoSize[] und heatIsolation prüfen. Verschachteltes DamageSystem muss bestätigte Quellvererbung erhalten.

**Sammelwerte (.97):** Zeile auswählen und Copy selected row verwenden, um die Sammelwerte zu füllen. Nur gewünschte HP-, Isolations- oder Cargo-Felder aktivieren, Werte wählen und Apply to all. Geändert werden nur Kleidungs-/Ausrüstungszeilen der aktuellen Variante, keine anderen Varianten oder Gruppen. Einzelwerte bleiben bearbeitbar; Reset setzt auf Original. Unveränderte Zeilen älterer Projekte nutzen weiterhin deren gespeicherte Kleidungs-Standardwerte. Explizites Original überschreibt nun alte Standardwerte je Zeile. Vor Anwenden/Speichern beide Cargo-Abmessungen validieren.

**Infizierte / Zombies:** Modellfamilie auswählen und Original, Slow Walker, Fast Runner, Elite oder Boss wählen, oder Werte selbst einstellen. Globale HP sind absolut (0 = Original). Zonen-HP, Geh-/Lauf-/Sprinttempo, Sicht/Nachtsicht, Gehör, Alarmsensitivität und Angriffsschaden sind Prozentwerte der bestätigten Quelle (100 % = Original). Presets sind Vorschläge, keine offiziellen DayZ-Statistiken. Angriffsreichweite, Abklingzeit und Häufigkeit werden nur gespeichert. Profil mit Gruppen-Anwenden auf alle infizierten Modellfamilien der aktuellen Variante übertragen.

**Tiere:** absolute globale HP, Zonen-HP, Sicht/Nachtsicht, Gehör, Alarmsensitivität und Angriffsschaden können bei bestätigter Quellzuordnung exportiert werden. Geh-/Lauf-/Sprinttempo und Fluchtverhalten werden nur gespeichert; artspezifische Verhaltenslogik ist nicht implementiert. Gewähltes Profil bei Bedarf auf alle Tierfamilien der aktuellen Variante anwenden.

**Fahrzeuge:** Informationsseite ohne geratene Motor-, Kraftstoff-, Cargo- oder Bauteil-HP-Overrides. Quellfarben sind ggf. ohne bestätigte Geometrie-/Selection-Zuordnung sichtbar. Das beweist keinen einsatzfähigen Fahrzeug-Retexture-Mod.

Der Export erhält bestätigte verschachtelte DamageSystem-Vererbung und erstellt eindeutige AI-/Ammo-Kopien mit bestätigten Abhängigkeiten und numerischen Quellwerten, statt originale DayZ-Klassen zu ändern. Nicht unterstützte Präferenzen stehen im Export_Report.txt; bestätigte Texturklassen können mit Originalverhalten gepackt werden. Config, Leben, Schaden, Inventar und KI auf einem Testserver prüfen. Kreaturen benötigen passende Spawn-/Event-Konfiguration statt automatischer Loot-Einträge in types.xml. CE-Usage/Kategorie nur für passende bestätigte Loot-Klassen setzen. Klassenpräfix und Applied texture name müssen gültige eindeutige Namen erzeugen.

## 15. PAA/PBO-Export, Berichte und Collagen

**Textur-Slot-Export (.23):** Im Collection Wizard → 05 Export → Vorschau/Bearbeiten eines Sets das Modell und die PAA wählen. Zugewiesene UV-Masken sind markiert und werden bevorzugt. Automatisch / gespeicherte Einstellungen, Textur neu färben oder Originaltextur behalten wählen. Andere nicht zugewiesene Slots im Original belassen ändert keine gespeicherten Masken oder Einstellungen. Projekt speichern. Automatik behält nicht zugewiesene, nicht konfigurierbare Referenzen nur bei unabhängig verifizierter exportierter Klasse; mehrdeutige oder ausdrücklich bearbeitete ungeklärte Slots bleiben ausgeschlossen. Alte Projekte beginnen im Automatikmodus. Der Cache wird bei größeren Profilen auf Quelltexturen, automatische Masken, Quellanalyse und identische PAA-Kodierung verteilt. Der Bericht misst die einzelnen Exportphasen.


**Export-Kompatibilität und RAM-Korrektur (.22):** Verfügbarer Linux-RAM wird korrekt aus procfs gelesen und im Bericht angezeigt. Dekodierte Originaltexturen werden nur bei identischem, eindeutig aufgelöstem Archiv-Eintrag modellübergreifend wiederverwendet. Nachweislich nicht überschreibbare Farbtexturen behalten den Originalpfad; keine Klasse oder Texturzuordnung wird geraten. Mehrdeutige oder unvollständige Konfigurationen und gespeicherte Änderungen nicht bearbeitbarer Slots blockieren weiterhin das Modell. Mindestens eine verifizierte Textur muss exportiert werden. Eingebettete Masken bleiben beim Speichern von Einstellungen erhalten; der Bericht unterscheidet manuelle, bewusst leere/deaktivierte, automatische und fehlende erforderliche Masken. Die Vanilla-Ökonomie verwendet weapons für verifizierte Waffenanbauteile und CfgMagazines.

**Schneller Mod-Export (.21):** Beim Mod-Export das Export-Leistungsprofil wählen (Standard: Einstellungen → Leistungsprofil). Ressourcenschonend nutzt einen Worker und bis zu 128 MiB Texturcache, Ausgewogen etwa die Hälfte der logischen CPUs (bis 12) und bis zu 1 GiB, Hohe Qualität alle bis auf eine (bis 32) und bis zu 6 GiB. Der tatsächliche Cache ist auf ein Drittel des aktuell verfügbaren RAM nach 512 MiB Reserve begrenzt. Auflösung, Masken, PAA-Kodierung und Klassenprüfung bleiben gleich. Konfigurationen werden möglichst einmal eingelesen; Originaltexturen und Materialdaten werden wiederverwendet. Export_Report.txt enthält Worker, Cache, Prüfungen und Laufzeit. Fotografie, Datenträger und PBO-Packen können weiterhin begrenzen.

Vor Export die .dzcollection speichern und sichern. Namen, angewandte Texturen, Ausrüstung, bestätigte Quellklassen/-Slots, Masken, Ausrichtung, Abhängigkeiten, Gameplay, Klassenpräfix und freien Speicherplatz kontrollieren. Bisherige funktionierende Ausgaben separat aufbewahren.

Export Mod über feste Schaltfläche oder Wizard-Registerkarte 5 starten. Ziel und Optionen bestätigen. Studio versucht Quell-PAA zu ermitteln, Set-Motiv/Slot-Masken anzuwenden, PAA zu kodieren, Config zu erzeugen und Addon zu packen. Eine gepackte Ausgabe enthält normalerweise @ModName mit Addons und Extras; tatsächlichen Inhalt und Option zum Behalten der Quellen prüfen. Nur-Quellcode-/Nur-Textur-Ausgaben sind nicht zwingend einsatzfähige Mods.

- **Extras/Export_Report.txt:** Quellklasse/Textur, Maskentyp, effektive Werte, Orientierung, Zielpfade, Warnungen, Fehler, bestätigte Ausrüstung gegenüber Nur-Textur-Ausgabe sowie Anzahl gepackter PBOs.
- **config.cpp / types.xml / Klassennamen:** Abhängigkeiten, Bezeichner, Cargo, Isolation, Schaden und CE-Usage prüfen. Reine Modell-/Materialtexturen können ohne bestätigte Gameplay-Klasse entstehen. Funktionale Licht-/Leucht-/Beam-/Emissions-Texturen behalten Originalreferenzen.
- **PAA / PBO:** Vorhandensein und passende Bilder prüfen. Bei unvollständigen Quellen oder null PBOs ist der Export nicht einsatzbereit.
- **Screenshots / Collagen:** Masken, Quellvarianten und Schriftorientierung je Set vergleichen. Vorschau-Maps, Hintergrund und Wireframe steuern nicht die separate neutrale Collection-Fotografie mit voller Auflösung.

Ab .91 packt Export Mod automatisch die vollständige bestätigte Teilmenge ohne Rückfrage zum Weglassen. Unabhängige unaufgelöste Klassen werden ausgeschlossen; Einträge derselben erzeugten Klasse werden gemeinsam bewertet. Ausgelassene Modelle bleiben im Projekt. Erfolgreiche Nur-Textur-Dateien liegen in Extras/ModelMaterialTextures, PAAs ausgeschlossener Klassen in Extras/FailedModelTextures. Ohne bestätigte Klasse entsteht keine leere PBO. Staging-/Packing-Fehler gelten nicht als Erfolg. Paketstatus, tatsächlich bestätigte Klassen, Ausschlüsse und Gründe im Bericht prüfen. Eine bewusst geprüfte und getestete Teilmenge kann trotz anderer Fehlschläge verwendbar sein. Lokal im DayZ-Client/-Server mit erforderlichen Workshop-Abhängigkeiten testen. Packing signiert und veröffentlicht die Mod nicht.

Export-Fotografie bevorzugt bestätigte Quellvarianten. Wenn kein korrektes 3D-Foto möglich ist, erscheint eine klar gekennzeichnete UV-Texturkachel mit Diagnose statt eines irreführenden Renders. PBR, Umgebung, Vorschau-Maps und Triplanar werden nicht in PAA/PBO gebacken. Statische Modelle, Tiere und Fahrzeuge ohne bestätigtes Klassen-Override benötigen weiterhin eine autorisierte Modell-/Material-Export-Route; der Scanner erzeugt diese nicht.

Der Exportbericht nennt wirksame Preset-Quelle (Slot, Variante oder alter Override), Werte und SHA-256 der finalen RGBA8-Pixel vor PAA. Gespeicherter Studio-UV-Hash wird, falls vorhanden, verglichen; Abweichungen (z. B. gemeinsame Maske/Quellenwechsel) prüfen. Optional finale PNG vor PAA für Sichtvergleich ausgeben. PAA-Kompression kann verlustbehaftet sein; reine Material-/Triplanar-Vorschau wird nicht gebacken.

## 16. Arbeitsoberfläche, Themes und erweitertes 3D-Studio

**Layout:** oben Branding/Menü; links Studio Tools-Akkordeon mit Asset-Suche; mittig adaptive Symbolleiste und Retexture Workspace, 3D-Vorschau mit seitlichen Werkzeugleisten, Wizard-/Export-/Bibliothekszugänge und Resource library darunter; rechts Texture Properties-Akkordeon; unten volle Breite für Projekt-, Asset-, Textur- und Collection-Pfad sowie Ready/Loading.

Export Mod bleibt fest sichtbar; Fenster-/Dockbreite, Schrift, Sprache und Aktionszustand bestimmen die übrigen Schaltflächen. Nicht passende Befehle wandern unter ... und erscheinen bei mehr Platz wieder; im Branding-Menü bleiben alle erreichbar. Tooltip zeigt vollständigen gekürzten Pfad. Dark, Light und System nutzen gemeinsame Geometrie und palettengerechte Farben für Dock-Titel, deaktivierte/ausgewählte Texte, Galerie und Dialoge. System folgt soweit unterstützt dem OS. Keine GPU-/VRAM-Anzeige.

**Viewport-View-Menü und Orientierungswürfel:** Fit/perspective, Front, Rear, Left, Right, Top, Bottom; mit Viewport-Steuerung drehen/zoomen. Render mode: Textured, Wireframe oder PBR material preview. Preview lighting: Standard studio, Soft, Side. Environment: Studio gradient, Woodland, Desert, Urban, Winter oder Custom image backdrop. Die vier Umgebungen sind prozedurale Low-Poly-3D-Szenen mit Nebel, Boden und Kameraparallaxe; Ersatzgrafiken bleiben verfügbar. Keine exakten DayZ-Szenen, HDRI, Schatten oder IBL.

Der UV Inspector überlagert Dreieckskanten des ausgewählten Slots auf der aktuellen Textur und kann ein PNG speichern. Dichte Meshes werden gesampelt (ca. 100.000 Dreiecke), UVs außerhalb 0-1 abgeschnitten. Save viewport screenshot schreibt aktuelles Framebuffer-PNG; getrennt von Collection-Fotografie.

F11 schaltet Fullscreen viewport; Esc oder F11 beendet ihn. .88 erhält Dock-Sichtbarkeit/Navigationsbereich und OpenGL-Widget, korrigiert die leere Seitenleiste nach Vollbild und passt Layout erneut an. Materials öffnet Slot-Auswahl. Auf jedem Desktop/OS prüfen. Strg+K fokussiert Suche, Strg+Umschalt+I löst Inspektor, Strg+Umschalt+W öffnet Wizard; Strg+1 Studio, Strg+2 Asset Library aufklappen. Workspace-Menüs steuern Dock-Layouts.

**Profile:** Lightweight (GL-Vorschau bis 1024 px), Balanced (2048), High Quality (keine Vorschau-Begrenzung). Sie beeinflussen Live-Reaktion/Cache, nicht Exportauflösung. Bei veränderbaren Qt-Dialogen den palettengerechten größeren Griff (26 x 26 logische Pixel) in der Ecke ziehen; feste Meldungen/Fortschrittsdialoge sind ausgenommen. Quellenexport hat scrollbares Formular und separate Schaltflächen-Fußzeile. Native Fenster, DPI, Unschärfe und Platzierung variieren je Desktop.

**PBR surface settings:** Roughness (8–100 %) und Metalness (0–100 %) steuern die Mikrofacetten-Vorschau mit verfügbaren Normal-/Ambient-Maps. Studio-Näherung, kein DayZ-RVMAT-Shader oder gebackener Materialexport. Klassische Texturansicht bleibt verfügbar.

**Texture projection / Triplanar (Preview):** Wiederholmuster werden entlang drei Objektachsen projiziert; Mischschärfe, Wiederholung, Ausrichtung, Versatz und Deckkraft sind einstellbar. Gilt für den gewählten geometriegestützten Slot; UV-Alpha, Normal/Ambient und Schutzkomponenten bleiben erhalten. Einpassgrafiken und Originalquellbilder werden nicht projiziert. Kein UV-Baking: ausgegebene UV-Bilder nutzen den bisherigen Bearbeitungspfad.

**Native glass (experimental):** Menü / Settings, standardmäßig aus. Windows 11 22H2+ kann native DWM-Acryl-Rahmen anzeigen, während der Qt-Inhalt undurchsichtig bleibt. Optionaler KDE-Build mit -DDZ_ENABLE_KDE_GLASS=ON und KF6 WindowSystem erfordert Compositor-Unterstützung. GNOME/Bazzite Wayland, nicht unterstützte OS und gewöhnliche Portable-Builds nutzen den lesbaren undurchsichtigen Stil. Gilt für neu geöffnete Dialoge. GPU-/VRAM-Monitoring ist dauerhaft ausgeschlossen.

## 17. Testen, Workshop-Veröffentlichung, Sicherungen

1. Auf frischem Zielsystem starten, scannen, ein Vanilla-P3D und erlaubtes Mod-Modell laden; drehen, Quelle/Slot wechseln, Materials prüfen und F11/Esc wiederholt testen.
2. Dark/Light/System, Deutsch/Englisch/Französisch/Spanisch/traditionelles Chinesisch, schmale/breite Symbolleiste, volle Fußpfade, Ressourcen-Kategorien, Maskenimport, Dialoggröße und Dateidialog-Skalierung testen.
3. Repräsentatives kleines Set exportieren, PAA, geschützte Kleidungsbereiche, Text-Patch/Schild, Bericht und Collage prüfen. Quelle, sichtbares Modell und exportierte Ausgabe getrennt testen.
4. Benötigte Abhängigkeiten und Mod in einem getrennten DayZ-Testprofil installieren. Klassen, Inventar, Isolation, Schaden, UV-Details und Client-/Server-Logs prüfen.
5. Signaturen, Schlüssel, Workshop-Metadaten und Nutzungsrechte vor Veröffentlichung prüfen. Studio signiert PBOs nicht und lädt sie nicht automatisch auf Steam hoch.

Versionierte Projektsicherungen, Grafiken, Masken, Ressourcenordner, Berichte und funktionierende Quell-/Paketversion archivieren. Neue Alpha zunächst mit kopierter .dzcollection testen. Keine fremden DayZ-/Workshop-Assets oder fremden Code ohne Erlaubnis weitergeben; Lizenzhinweise erhalten.

## 18. Fehlerbehebung und Mod-Kompatibilität


- **Leere Windows-Anwendung/Vorschau:** Weißbild trat auf einem Rechner auf, auf einem anderen nicht reproduzierbar; Ursache ungeklärt. Alle DLLs und qwindows.dll entpacken, echte aktuelle GPU/Treiber und lokalen Ordner statt RDP testen. Ganze GUI oder nur Viewport betroffen? OS/GPU/Treiber und startup-<Version>.log in Qt-AppData dokumentieren. Offscreen-Exporte separat prüfen.
- **Python/Helfer fehlt:** Windows-Launcher nutzen; python/python.exe und odol_helper neben der EXE belassen. Bei Quell-Builds Python 3 installieren oder DAYZ_STUDIO_PYTHON setzen. Bericht lesen.
- **Leerer Index / doppelte Pfade:** Steam-/Workshop-Ordner prüfen, erneut scannen und doppelte kanonische Alias-Pfade vermeiden.
- **Graues Modell / leerer Slot:** P3D, RVMAT, Config-HiddenSelections und gewählte Quellklasse/Pfad prüfen. Keine falsche Textur akzeptieren; unklare Quelle manuell prüfen.
- **Gespiegelter Patch:** geprüfte Modell-/Slot-Orientierung merken; Modell, PAA, Collage und Spiel vergleichen.
- **Falsches Motiv bei anderen Teilen:** gemeinsame Set-Mitgliedschaft prüfen; getrennte Motive benötigen getrennte Sets.
- **Fehlende Schutzfarben / G3-Stoff vs Gürtel:** tatsächliche UV-Komponente, gespeicherte Maske und Bericht prüfen; Maße allein genügen nicht.
- **Änderungen fehlen im Export:** Save current item changes, ggf. Add/save variant, Save project, neu öffnen.
- **Dialog abgeschnitten / Seitenleiste nach Vollbild leer:** .88-Griff, Scrollformular, F11/Esc und OS-Skalierung prüfen. Screenshot dokumentieren; native Interaktion bleibt zu testen.
- **Kein PBO:** Export_Report auf unaufgelöste Klasse, Quell-Slot, PAA-Kodierung oder Packing-Fehler prüfen. Bestätigte Teilmenge erst nach Prüfung/Test einsetzen; Nur-Textur-Dateien sind keine Mod.
- **Wizard blockiert Studio:** modaler Workflow ist beabsichtigt. Über Browser für gespeicherte Elemente zur Studio-Bearbeitung wechseln.
- **Ressourcen/Hintergrund verschoben:** Pfad wiederherstellen oder erneut importieren; bei fehlender eigener Szene erscheint der Verlauf. Projekte/lokale Bibliothek separat sichern.

P3D/ODOL, Mods und Texturzuordnungen sind nicht universell unterstützt; FOG-spezifische Familienlogik nicht auf alle Mods übertragen. macOS/weitere OS und eigenständige Linux-Binärverteilung sind noch nicht validiert.

- **Audit dauert lange:** Fortschritt, Phase und Laufzeit prüfen. Nach Upgrade einmal Rescan für Header ausführen. Sicher abbrechen, Ergebnisse behalten und ungeprüfte Modelle fortsetzen. Phase und Laufzeit bei Helferfehler melden.
- **MilitaryCap-Quellvariante:** ausgewählte Klasse und Texturfamilie prüfen. .96+ löst benannte und passende Einfarben-Slots; reine Vorschau ist kein Exportnachweis.
- **Sammelwerte fehlen:** aktuelle Variante, Gruppe, aktivierte Felder und beide Cargo-Maße prüfen. Variante und Projekt speichern. Original erbt explizit; Worst setzt Isolation null.
- **Kategorie-Verschiebung übersprungen:** gleichnamige Datei am Ziel wird nicht überschrieben. Anderen Ordner/Namen wählen; Bericht und Quellkategorie prüfen.

- **Projekt öffnet nicht:** Binärprojekt erfordert 0.9.9.9.2 oder neuer. Speicherplatz und Ladefehler prüfen; bei älterem Build Legacy-Sicherung verwenden. Original nicht überschreiben.

**Rucksack-Dreieck (.12):** ODOL-Vorschau filtert ein abgetrenntes, übergroßes, textur-/materialloses Hilfsdreieck nur bei gemeinsam eindeutigen Sektions-, Knochen- und Geometriedaten. Diagnose anhand des Vanilla-Modells mountain_m.p3d (LOD 0/1). Quellmodell, Texturen, Slots, Config und Mod-Export bleiben unverändert. Bei Bedarf vor Start DAYZ_STUDIO_SHOW_HELPER_FACES=1 zum Vergleich setzen. Live-Nachtest am Mountain Backpack steht aus. Das .11-Update stellt sichtbare Auf-/Ab-Pfeile numerischer Felder in beiden Themes wieder her; echte Windows-/DPI-Tests bleiben nötig.

## 19. Produktionscheckliste und Glossar

- Bearbeitbares Projekt, lokale Ressourcen und Originalbilder sichern.
- Geänderte Quellen erneut scannen. Modell, Klasse, Slot und Quelltextur bestätigen.
- Motiv anwenden, Fit, Farbe, UV-Ausrichtung und Schutz kontrollieren.
- Element, Variante und Projekt speichern; unterschiedliche Motive in getrennten Sets halten.
- Export, jede Warnung lesen, PAA/PBO/config/types/Klassennamen und Collagen prüfen.
- Im DayZ-Client/-Server testen, Abhängigkeiten verifizieren und nur erlaubte Mod-Dateien signieren/veröffentlichen. Freigabebelege archivieren.

**Glossar:** P3D = Modellformat; ODOL/MLOD = Modellrepräsentationen; PAA = Spieltextur; PBO = gepacktes Addon; RVMAT = Materialdefinition; UV = Oberflächen-zu-Textur-Koordinaten; Hidden selection = konfigurationsdefinierte Texturauswahl, nicht zwingend P3D-Slot-Reihenfolge; Source class = ursprüngliche Config-Klasse für Vererbung; .dzpreset = wiederverwendbare Texturwerte; .dzcollection = bearbeitbares Projekt mit mehreren Sets; Variante = Set mit gemeinsamem Motiv und Ausrüstung.

## 20. Versionsstatus und ursprünglicher Designentwurf

Der ursprüngliche Mockup ist funktional weitgehend umgesetzt: adaptive Befehle, Docks, Ressourcen-Kategorien, Themes und erweiterte 3D-Vorschau. .89 ergänzte Szenen, PBR-Näherung, Triplanar-Vorschau und optionales Glas. GPU-/VRAM-Monitoring bleibt dauerhaft ausgeschlossen. .90–.96 verbesserten Export, Audit und Quellklassen; .97–.99 Gameplay und Ressourcenbibliothek.

0.9.9.9.0 verbesserte Live-UV-/Exporttreue; .1 hob die frühere 256-MiB-Grenze an, .2 ersetzte die 1-GiB-Grenze durch skalierbare Binärspeicherung, .3 ergänzte Variantenreihenfolge und Slot-Übernahme, .4 die Vorschau-Navigation.

**Windows 10/11 x64:** Laden Sie die portable ZIP-Datei unter [Releases](https://github.com/arminfelkel/DayZRetextureStudio-Downloads/releases) herunter. Entpacken Sie die gesamte ZIP-Datei in einen beschreibbaren lokalen Ordner und starten Sie `Run-DayZRetextureStudio.cmd`. EXE, DLLs, Plugins, eingebettetes Python und `odol_helper` zusammenlassen. Prüfen Sie den Download und sichern Sie Ihre Projekte vor dem Test.

Dokumentstand: 23. Dezember 2026. Aktualisiert für .25: Textur-Slot-Export, Projektschutz und manuelle Windows-Pakete.
