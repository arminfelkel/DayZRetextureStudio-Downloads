# DayZ Retexture Studio — Guía de inicio

**.40 — Corrección específica de selecciones nombradas:** los dos modelos excluidos en .39 pueden recuperarse tras verificar la clase de origen y la geometría. Las referencias duplicadas se separan por superficie y se conservan las texturas no modificadas. Solo se añade una selección ausente cuando se exporta su textura. Vista previa, exportación y collage comparten el mapeo UV. Proyectos, máscaras y codificación PAA sin cambios; comprobar en el juego.

**.39 — Recuperación de asignaciones y collages más rápidos:** se recuperan las texturas principales de carpetas de modelos compartidas y las correspondencias UV verificadas sin modificar el proyecto. Se conservan las máscaras y los ajustes. Las selecciones conflictivas siguen bloqueadas y se detallan en el informe. Los collages reutilizan índices y cachés limitadas; los PAA mantienen su resolución completa.

## Asistente de colecciones de vehículos (.37 Alpha — función experimental de Windows)

Añada vehículos desde Vehicle Paint Studio o importe un archivo .dzvehicle. Las colecciones .dzvehiclecollection conservan máscaras y ajustes, permiten duplicar variantes, configurar la salud del chasis, zonas y piezas, revisar el modelo 3D y exportar un PBO común. Opciones: capturas, collages, types.xml (nominal 0), descripciones, clases, dependencias, copia de seguridad, fuente/PNG y perfil CPU. Pendientes la compilación nativa y las pruebas en el juego.

## Revisión de exportación de vehículos, máscaras y guardado (.35)

**Review / export preview…** o **Export vehicle mod…** abre la revisión 3D de solo lectura, con resultado verificado, borrador, original, máscaras rojas y textura UV. Filtra superficies verificadas, bloqueadas u originales y consulta los motivos. **Resolve source classes…** permite elegir las clases exactas del chasis y paneles. Solo se recuperan matrices de texturas ausentes a partir de referencias P3D originales inequívocas. Una selección compartida requiere una sustitución completa e idéntica. La exportación de solo las superficies verificadas es opcional; las omisiones se registran. La vista y la exportación usan el mismo plan verificado; la codificación PAA, iluminación y daños pueden variar.

**Save vehicle project** actualiza el archivo activo tras guardarlo por primera vez; **Save as…** crea un archivo distinto y lo activa. El nombre y cambios pendientes aparecen arriba; Ctrl+S / Ctrl+Mayús+S. El editor 3D ofrece detalle mejorado, iluminación neutra, textura original, aristas, zoom y aislamiento. Haz clic en una superficie UV; Mayús-clic añade regiones de esa superficie. Aplica la selección antes de cambiar de superficie. Guardar modifica solo las máscaras editadas; Cancelar descarta la sesión. Las colecciones de equipo y su motor de exportación siguen intactos. Es necesario verificar en DayZ.

## Recuperación de proyectos de vehículo y colocación de logos con clic (.34)

Abra .dzvehicle mediante Open project. Se verifica el SHA-256 del P3D original, incluso si el archivo se ha movido o el nombre Workshop ha cambiado. Se ignoran duplicados del índice y se elige entre las fuentes verificadas cuando hay varias. **Locate original model…** permite seleccionar el PBO/P3D original. No se sustituye un modelo incompatible. Se conservan ajustes, máscaras y logos; se crea una copia de seguridad antes de sobrescribir proyectos migrados. Elija o importe un logo y haga clic en una superficie 3D visible. Arrastrar gira, arrastrar con botón derecho desplaza, rueda amplía, Esc cancela. **Place selected decal on 3D model** mueve un logo existente, con confirmación si cambia de superficie. El color original de una superficie sin pintar se conserva; tamaño, rotación y opacidad son ajustables. Use .34 o posterior para el modo solo logo.

## Carga de paneles y pintura exterior (.33)

La corrección .33 resuelve las referencias proxy completas en el archivo del chasis, incluso con prefijos PBO ausentes o antiguos. Si un modelo no está en el índice, comprueba directamente el PBO. No se adivinan coincidencias ambiguas. **Panel diagnostics** muestra y permite copiar el error exacto. Pulse **Select exterior / chassis** y elija un color o textura/patrón de la biblioteca para las superficies exteriores reconocidas del chasis, puertas, capó y maletero. Se excluyen el interior, motor, cristales, luces, ruedas y adhesivos reconocidos. Se conservan los ajustes, máscaras y logotipos existentes; los paneles nuevos conservan su aspecto original. Para exportar, use **Find vehicle classes** y compruebe las clases. Aún se necesitan pruebas con vehículos reales.

## Paneles montados y apertura directa (.32)

El estudio de vehículos carga puertas, capó y maletero mediante las referencias proxy y matrices reales del P3D. La cabecera muestra los paneles resueltos y los no resueltos. **Select exterior / chassis** incluye superficies exteriores identificadas de los paneles; pintura, patrones, logotipos y máscaras siguen siendo independientes. Use **Find vehicle classes** y seleccione la clase base del vehículo y, si hace falta, la del panel activo. Los paneles verificados se exportan como clases heredadas separadas en el mismo PBO; móntelos en DayZ o configure los spawnable types del servidor. No se incluyen ruedas ni proxies desconocidos; compruebe posición, uniones UV y daños en el juego. **Open project** muestra `.dzcollection` y `.dzvehicle` y abre directamente el estudio de vehículos con el modelo exacto y las clases guardadas. Los proyectos antiguos conservan ajustes, logotipos y máscaras; los paneles nuevos quedan sin editar. Se crea una copia de seguridad antes de sobrescribir un proyecto antiguo. Se rechazan modelos ausentes o modificados sin alterar el archivo.

## Pintura de carrocería y biblioteca (.31)

Primero use **Find vehicle classes** y elija la variante de origen. **Select exterior / chassis** selecciona las superficies exteriores identificables (techo, guardabarros, etc.), excluyendo motor, interior, cristales, luces y ruedas identificados. Compruebe el resaltado. Ctrl-clic en la lista o el modelo añade o retira una superficie; Mayús-clic en la lista selecciona un intervalo. **Select all surfaces** incluye piezas funcionales. El color, modo, acabado, patrón y ajustes UV modificados se aplican a las superficies seleccionadas; se muestran los valores de la superficie activa. **Choose texture / pattern from library…** y **Choose logo from library…** permiten usar categorías, carpetas, favoritos y miniaturas existentes sin importar duplicados. Los logotipos y máscaras son individuales. Una selección oculta compartida solo se exporta si todas sus superficies tienen la misma modificación verificada; de otro modo es solo vista previa. Los límites UV pueden mostrar uniones. Colecciones, máscaras y exportación de equipo sin cambios.

## Corrección de compilación y estados de revisión (.30)

Se corrige el fallo de compilación del estudio de vehículos (.29). La revisión utiliza gris (sin revisar), verde (comprobación correcta), azul (asignación automática o máscara conservada), naranja (advertencia) y rojo (exportación bloqueada en la vista previa). Pase el cursor por un elemento o estado de textura para ver la razón; filtre información, advertencias y bloqueos por separado. No es necesario modificar una asignación azul si la vista previa es correcta. Los elementos, ajustes, máscaras y motor de exportación existentes no cambian.


## Estudio de pintura de vehículos (.29)

Seleccione un P3D de vehículo y abra **Modelo / ranura de textura → Estudio de pintura de vehículos…** o **Menú**. Busque las clases y seleccione la clase de origen antes de editar. Haga clic en una superficie o selecciónela de la lista; arrastre para girar. Tinte de material y acabados mate, satinado y brillante experimentales; en modo UV importe patrones, ajuste la colocación, añada logotipos en 3D y use máscaras de protección con pincel o selección inteligente con Mayús-clic. Guarde o duplique un proyecto `.dzvehicle` independiente. Exporte PNG/PAA o PBO sin firmar solo para reemplazos verificados. Los proyectos, máscaras y exportaciones de equipo no cambian. Vista previa de material aproximada; el ensamblaje de piezas desmontables y los materiales de daño siguen pendientes. Los daños pueden recuperar materiales originales. Pruebe en DayZ.
## Asignación de la textura principal (.28)

En armas y accesorios con varias texturas, una máscara de protección guardada no implica automáticamente una asignación de pintura. Si existe una coincidencia única de textura principal con el modelo, se conservan las otras máscaras y ajustes inactivos. Retexture explícito permite añadir más texturas. Sin una textura principal inequívoca, se usan ediciones individuales o una asignación única; las máscaras ambiguas requieren confirmación y se excluyen del empaquetado hasta elegir. Habilite edición explícita y **Retexturizar solo la textura seleccionada** para guardar una selección exclusiva reversible sin alterar las opciones anteriores. Vuelva a Automático, solo asignadas o todas las configuradas para recuperar el alcance. El filtro de asignaciones se aplica a objetos revisados. Vista previa y exportación comparten la lógica; empaquetado e iluminación del juego son independientes. Haga una copia de seguridad antes de probar.

## Correspondencia de texturas y recuperación de máscaras (.27)

La revisión y la exportación usan las mismas asignaciones por objeto, rutas PAA completas y prioridades de máscara. En un arma o accesorio con varias texturas y una sola asignación identificable, las texturas no asignadas se conservan originales. Sin asignaciones o con varias, se mantiene el comportamiento anterior; se avisa si no existe ninguna. Habilite la edición explícita para elegir solo las texturas asignadas o todas las configuradas. Confirme y guarde el proyecto; los registros existentes se conservan. Las máscaras integradas tienen prioridad sobre borradores locales, máscaras UV compatibles y máscaras de los píxeles originales. **Embed recovered mask** guarda una máscara local verificada sin reemplazar una integrada. Una máscara ausente no se puede recrear automáticamente. Si la exportación no se verifica, la vista final muestra el modelo original con aviso. La vista previa anterior a la codificación PAA no garantiza el empaquetado ni la iluminación del juego. Haga una copia de seguridad del proyecto y de las carpetas de máscaras locales antes de probar.

## Revisión de colección y exportación (.26)

Abra **Collection Wizard → 05 Export → Revisar colección / vista previa…**. Seleccione un objeto de la lista con búsqueda. Gire, desplace y amplíe el modelo 3D; alterne entre vista previa de exportación, modelo original, máscara de protección roja, textura UV y comparación de variantes en paralelo. El cian resalta la superficie PAA seleccionada. El inspector muestra original, máscaras manuales, automáticas o desactivadas y advertencias, además de la ruta y el patrón. Los filtros y recuentos solo incluyen objetos revisados en esta sesión; carga bajo demanda. Solo lectura por defecto. Para editar una ranura, habilite los cambios explícitos, confirme y guarde el proyecto. La revisión no modifica ajustes, máscaras ni motor de exportación. La vista es anterior a la codificación PAA y no valida el juego ni la exportación. Se señalan asignaciones dudosas; Export Mod mantiene la verificación existente.

**0.9.9.9.40 Alpha | 23 de diciembre de 2026**

## 1. Instalación e idioma
**Windows 10/11 x64:** Descarga el ZIP portátil desde las [versiones oficiales](https://github.com/arminfelkel/DayZRetextureStudio-Downloads/releases). Extrae todo el ZIP en una carpeta local con permiso de escritura y ejecuta `Run-DayZRetextureStudio.cmd`. Conserva juntos EXE, DLL, plugins, Python integrado y `odol_helper`. Comprueba la descarga y haz una copia de seguridad de tus proyectos antes de probar.

Selecciona Settings / Language → Spanish / Español. La preferencia se guarda. Los datos del proyecto no cambian.

## 2. Escanear y verificar
Detecta Steam o añade una carpeta de recursos. Busca *.p3d, filtra por origen y categoría y ejecuta la auditoría. Un candidato verificado no garantiza el funcionamiento en el juego.

## 3. Retexturizar
Selecciona modelo, ranura UV de color y variante de origen verificada, preferiblemente de color uniforme. Importa patrón o color sólido. Ajusta tamaño, rotación, tono, detalle de tejido y supresión del patrón original. Protege cremalleras y componentes con una máscara: rojo = protegido. Guarda y aplica. Añade logotipos como capas independientes y verifica su posición UV/3D.

**Navegación (.18):** Clic izquierdo inicia una selección; Mayús+clic añade más superficies a la misma vista previa cian. Arrastra con el botón izquierdo (con o sin Mayús) para girar; derecho para desplazar; rueda para zoom. El ángulo o modo recalcula todas las selecciones. Desactiva el aislamiento para elegir zonas ocultas. Aplica la selección una vez y guarda. Las herramientas clásicas no cambian.

**Detalle 3D mejorado (.18):** Muestra la textura original, mapas normales y ambientales disponibles, sombras aclaradas y máscara translúcida. La iluminación neutra y la textura original siguen disponibles. Zoom al cursor hasta 12×; Ajustar modelo restablece la vista. Mostrar aristas; Superficie fina respeta ángulos y costuras UV, Triángulo individual selecciona caras exactas. Usa Pincel / borrador en 3D o UV para detalles integrados en mapas. Geometría, mapas y exportación sin cambios. **Guardar proyecto** junto a Abrir, en Menú o Ctrl+S guarda primero los cambios verificados y luego el archivo actual o solicita un nombre.

**Enmascarado 3D inteligente avanzado (.15):** En Protection → Edit component protection mask…, elige el enmascarado 3D inteligente avanzado o la máscara UV clásica. Carga el modelo y la ranura de textura de color activa. La iluminación neutra muestra las superficies oscuras. Pulsa la geometría y selecciona por ángulo, geometría conectada, isla UV o material completo. Cian = selección pendiente; rojo = protección. Aísla la selección, ajusta los bordes UV, suma, resta o reemplaza, aplica y guarda. Ambos editores comparten la misma máscara y el historial. Las UV compartidas pueden afectar a otras superficies; se omiten triángulos UV fuera de rango o degenerados.

## 4. Crear una colección

**Variantes grandes y renombrado seguro (.20):** En el asistente, pestaña 05, selecciona el duplicado y pulsa **Renombrar variante seleccionada…**. También puedes cargarlo, cambiar su nombre y guardar la variante. Se conservan modelos, máscaras, fuentes, ajustes y valores de juego. El nombre de textura aplicado es independiente. Se rechazan nombres existentes. Para crear otra variante, usa Duplicar o Añadir a colección. La importación de imágenes y preparación de máscaras nuevas se realiza en segundo plano con progreso. Guarda el proyecto después de cada cambio; prueba con una copia.

**Añadir sin reemplazar (.19):** clic derecho para añadir a la variante activa, otra, todas o crear una nueva. Se conservan los elementos existentes; se integran las máscaras verificadas de elementos nuevos. Ctrl+S guarda. Menú → Historial conserva la versión anterior antes de cada reemplazo; Guardar como crea una copia. La cola permanece al cerrar el asistente. Consulta el manual.

Abre el asistente: 01 configuración del mod, 02 equipamiento, 03 textura y variante de origen, 04 ajustes de juego, 05 colección y exportación. Guarda el proyecto .dzcollection; usa vista previa, duplicación y ajustes por ranura para las variantes.

## 5. Exportar y probar

**Exportación por textura (.23):** En el asistente, pestaña 05 Export, abra la vista previa del equipo. Las PAA con máscara UV guardada se marcan y priorizan. Elija Automático, Retexturizar o Conservar original. Conservar las demás ranuras no asignadas no elimina ajustes ni máscaras guardados. Guarde el proyecto. Solo se conservan automáticamente referencias no asignadas y no configuradas cuando se verifica la clase exportada; las ranuras ambiguas o editadas sin verificar siguen bloqueando el modelo. La caché compartida reutiliza fuentes, máscaras automáticas, análisis y PAA idénticas. El informe detalla los tiempos por fase.


**Compatibilidad y RAM (.22):** Se lee la RAM disponible de Linux mediante procfs y se muestra en el informe. Las texturas originales decodificadas se reutilizan entre modelos solo para una entrada de archivo idéntica e inequívoca. Una textura que no figura en ningún conjunto de selecciones verificado conserva su ruta original. Una configuración ambigua/incompleta o cambios guardados en una ranura no editable siguen bloqueando el modelo; debe exportarse al menos una textura verificada. Se conservan las máscaras guardadas al cambiar ajustes; el informe distingue máscaras manuales, vacías/desactivadas, automáticas y obligatorias ausentes. La economía vanilla usa weapons para accesorios de armas verificados y CfgMagazines.

**Exportación acelerada (.21):** En Export Mod selecciona el perfil de rendimiento (por defecto el de Ajustes). Ligero: un worker y hasta 128 MiB de caché; Equilibrado: aproximadamente la mitad de las CPU lógicas (hasta 12) y 1 GiB; Alta calidad: todas menos una (hasta 32) y 6 GiB. El caché real se limita a un tercio de la RAM disponible tras reservar 512 MiB. La resolución completa, máscaras, codificación PAA y validación de clases son iguales. Se reutilizan índice de configuración, texturas originales y metadatos. El informe registra workers, caché y duración; fotografías, disco y empaquetado PBO son fases separadas.
Elige carpeta y opciones de documentación. Se empaquetan automáticamente los elementos verificados; los excluidos permanecen en el proyecto y aparecen en Extras/Export_Report.txt. Comprueba PAA, config.cpp, types.xml, PBO, dependencias y collage. Prueba en el juego y conserva una copia de seguridad.

[Manual español](USER_MANUAL_ES.md) · [Manual completo inglés](USER_MANUAL.md)
