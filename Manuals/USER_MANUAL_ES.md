# DayZ Suite — Guía y manual de usuario
**0.9.9.9.85 Alpha · 26 de diciembre de 2026.** Herramienta comunitaria no oficial. La versión Windows .85 requiere una compilación y comprobación independientes.

## Inicio rápido
- Abra Home; use Rescan para detectar DayZ y los mods Workshop instalados. Use únicamente recursos autorizados. En Linux/Bazzite extraiga el ZIP de fuentes, entre en distrobox dayz-dev y ejecute los comandos de compilación indicados abajo.
- Seleccione Retexture Studio, Item Studio o Vehicle Studio en la barra superior. La biblioteca de recursos es compartida; el panel derecho contiene las herramientas del estudio y puede acoplarse o flotar.
- En Collection Wizard → Mod setup (Configuración del mod), cree o abra el proyecto .dzcollection. Defina identificador, nombre, autor, versión, prefijo de clase maestro, destino y perfil de rendimiento. Guarde el proyecto.
- En Collections (Colecciones), elija Retexture, Item configuration o Vehicles. Importe las colecciones guardadas; seleccione un conjunto o artículo. Las herramientas correspondientes aparecen a la derecha.
- Export settings (Ajustes de exportación) agrupa todas las opciones de exportación, economía, vehículos, entrega y firma. En Review & export (Revisar y exportar), resuelva avisos, confirme las revisiones guardadas y exporte el mod. Pruebe siempre en el juego.

## Retexture Studio
Seleccione modelo, clase original y ranura de textura; importe patrones o colores, ajuste escala, rotación, opacidad y detalle. Proteja cremalleras y otros componentes con máscaras. En Collections → Retexture → Tools, duplique un conjunto y cambie su textura en Set settings; guarde con Add / save variant. Gameplay controla las propiedades admitidas. Para usar una apariencia retocada en Item Studio, elija Configure in Item Studio y vincule la clase generada verificada.

## Item Studio
Elija el anfitrión y los elementos compatibles. Use Edit slots → New slot / icon para añadir un artículo, grupo o ranura nativa. Los grupos incluyen pastillas, frascos, inyectores, bolsas de sangre/suero y vendas. Los mods solo se incluyen si se detectan y verifican sus clases; una ranura nativa acepta los objetos que declaran su identificador. Elija nombre, etiqueta, cantidad e icono; guarde.
Para todas las mochilas Mountain o pantalones Cargo, seleccione Entire item family y confirme la lista de clases. Family settings → Apply all inventory settings to family incluye variantes originales y retexturizadas verificadas. Revise el recuento, las dimensiones y los iconos. Fill missing icons propone iconos instalados, sin sustituir los explícitos.

## Vehicle Studio
Seleccione el vehículo y sus paneles; resuelva las clases de origen y aplique color, textura, máscaras y calcomanías. En Review / export preview compare el borrador y el resultado verificado, incluida cobertura UV compartida. Un PBO verificado puede omitir superficies o calcomanías incompatibles. Revise el informe, no solo el número de PBO.

## Exportación
En Export settings seleccione descripciones, listas de clases, dependencias, types.xml, detalles, collages, copia de seguridad, fuentes PBO, PNG, economía, adjuntos de vehículos, ZIP Workshop, versiones y firma. En Collection names and PBO filenames puede cambiar el nombre visible o el archivo independiente; el predeterminado de inventario es inventory.pbo. Los identificadores internos y tipos no cambian.


```bash
distrobox enter dayz-dev
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 4
./build/DayZRetextureStudio
```

## Referencia y resolución de problemas
Guarde los módulos y el proyecto maestro antes de exportar. Close project en Home permite guardar, descartar o cancelar sin borrar archivos. Las extensiones .dzcollection, .dzitems y .dzvehiclecollection siguen admitidas. Un prefijo global vacío conserva los prefijos anteriores; el nombre de variante distingue las apariencias. El cambio de PBO no cambia tipos ni ranuras.
Para reparar una familia, abra la advertencia desde Review & export, seleccione el representante y aplique todos los ajustes. Para iconos faltantes, abra la ranura exacta, elija un icono instalado y guarde. Una configuración de inventario vinculada exige una clase generada válida; elimine el vínculo antes de borrar la apariencia. Las posiciones visuales personalizadas son solo previsualización. No se crean mallas.
Compruebe clases, dependencias y archivos Extras/Validation_Summary.json y Release_Manifest.json. Si falla un módulo, no se publica nada; los mods existentes no se sobrescriben. Los subconjuntos verificados requieren revisión de omisiones. Los borradores cfgspawnabletypes.xml necesitan revisión antes de incorporarse al servidor. Verifique inventario, texturas y daños en DayZ. La firma es local; no comparta claves privadas.
