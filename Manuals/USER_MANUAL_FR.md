# DayZ Suite — Guide et manuel utilisateur
**0.9.9.9.85 Alpha · 26 décembre 2026.** Outil communautaire indépendant. La version Windows .85 nécessite une compilation et vérification distinctes.

## Démarrage
- Depuis Home, utilisez Rescan pour détecter DayZ et les mods Workshop installés. Utilisez uniquement les ressources autorisées. Sous Linux/Bazzite, extrayez les sources, ouvrez distrobox dayz-dev et lancez les commandes de compilation ci-dessous.
- Choisissez Retexture Studio, Item Studio ou Vehicle Studio en haut. La bibliothèque est partagée ; les outils du studio apparaissent dans le panneau droit, flottant ou ancré.
- Dans Collection Wizard → Mod setup (Configuration du mod), créez ou ouvrez le projet .dzcollection. Renseignez identifiant, nom, auteur, version, préfixe de classes, destination et profil de performance. Enregistrez.
- Dans Collections, choisissez Retexture, Item configuration ou Vehicles, puis importez une collection ou choisissez un ensemble. Les outils correspondants sont à droite.
- Export settings (Paramètres d’export) rassemble toutes les options. Dans Review & export (Vérifier et exporter), corrigez les avertissements, confirmez les révisions enregistrées et exportez. Testez en jeu.

## Retexture Studio
Choisissez le modèle, sa classe et sa texture d’origine ; importez un motif ou une couleur, ajustez échelle, rotation, opacité et détails. Protégez les fermetures et sangles avec les masques. Dans Collections → Retexture → Tools, dupliquez un ensemble, remplacez le motif dans Set settings puis Add / save variant. Gameplay gère les propriétés prises en charge. Configure in Item Studio relie une apparence à sa classe générée vérifiée.

## Item Studio
Choisissez l’objet hôte et les objets compatibles. Dans Edit slots → New slot / icon, sélectionnez un article, groupe ou emplacement natif. Les groupes couvrent comprimés, flacons, injecteurs, poches de sang/sérum, bandages. Les classes des mods doivent être détectées et vérifiées ; un emplacement natif accepte les objets déclarant son identifiant. Définissez le nombre, libellé et icône.
Pour tous les sacs Mountain ou pantalons Cargo, choisissez Entire item family et confirmez les classes concernées. Family settings → Apply all inventory settings to family couvre les variantes originales et retexturées vérifiées. Vérifiez tailles, capacité et icônes. Fill missing icons propose uniquement des icônes installées et préserve les icônes explicites.

## Vehicle Studio
Choisissez véhicule et panneaux, résolvez les classes sources et appliquez couleur, motif, masques et autocollants. Dans Review / export preview, comparez le brouillon et le résultat final, notamment les UV partagés. Un PBO vérifié peut omettre une surface ou un autocollant incompatible : consultez le rapport.

## Export
Dans Export settings, choisissez descriptions, classes, dépendances, types.xml, détails, collages, sauvegarde, sources PBO, PNG, économie, pièces de véhicules, ZIP Workshop, versions et signature. Collection names and PBO filenames permet de renommer la collection ou le fichier ; inventory.pbo est le nom d’inventaire par défaut. Les identités internes et classes restent inchangées.


```bash
distrobox enter dayz-dev
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 4
./build/DayZRetextureStudio
```

## Référence et dépannage
Enregistrez modules et projet principal avant l’export. Close project depuis Home permet d’enregistrer, abandonner ou annuler sans supprimer les fichiers. .dzcollection, .dzitems et .dzvehiclecollection restent compatibles. Un préfixe principal vide conserve les anciens préfixes ; le nom de variante distingue les apparences. Le nom du PBO ne change ni classes ni emplacements.
Pour réparer une famille, ouvrez l’avertissement depuis Review & export, sélectionnez le représentant puis appliquez tous les paramètres. Pour une icône manquante, ouvrez l’emplacement précis, choisissez une icône installée et enregistrez. Une apparence liée exige une classe générée valide ; retirez le lien avant de supprimer l’apparence. Les positions personnalisées ne sont que des aperçus ; aucune nouvelle géométrie n’est créée.
Contrôlez classes, dépendances, Extras/Validation_Summary.json et Release_Manifest.json. Si un module échoue, rien n’est publié ; les mods existants ne sont jamais écrasés. Examinez les omissions des sous-ensembles vérifiés et les brouillons cfgspawnabletypes.xml avant fusion. Testez en jeu. La signature est locale ; ne partagez jamais la clé privée.
