# DayZ Retexture Studio — Manual de usuario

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

Este manual cubre los flujos principales. Para los detalles de todos los controles y la compatibilidad histórica, consulta el [manual completo en inglés](USER_MANUAL.md). Usa solo recursos DayZ/Workshop autorizados.

## 1. Instalación e idiomas
**Windows 10/11 x64:** Descarga el ZIP portátil desde las [versiones oficiales](https://github.com/arminfelkel/DayZRetextureStudio-Downloads/releases). Extrae todo el ZIP en una carpeta local con permiso de escritura y ejecuta `Run-DayZRetextureStudio.cmd`. Conserva juntos EXE, DLL, plugins, Python integrado y `odol_helper`. Comprueba la descarga y haz una copia de seguridad de tus proyectos antes de probar.
Ajustes / Idioma ofrece inglés, alemán, francés, español, ruso y chino tradicional. La elección se guarda. No se traducen identificadores, archivos ni valores del proyecto. Los mensajes no catalogados pueden seguir en inglés.

## 2. Biblioteca y auditoría
Detecta Steam, añade carpetas necesarias o vuelve a escanear. Filtra por origen, categoría y extensión *.p3d. Los archivos del juego no se modifican. Un modelo puede tener varias ranuras de color y materiales.
La auditoría de fondo verifica los modelos seleccionados, los próximos 25 o todos los resultados. Consulta iconos, información al pasar el ratón, informes, cancelación y reanudación. Después de indexar de nuevo, vuelve a auditar los resultados conservados. Un modelo visible no garantiza que sea exportable como mod.

## 3. Modelos, variantes originales y UV
Elige la ranura de color adecuada y una clase de origen con asignación de texturas verificada. Prefiere una variante uniforme CB/RG para reducir el patrón residual. El origen de vista previa es distinto del de exportación en la pestaña 03. Inspecciona UV, modelo y materiales. Las texturas funcionales (p. ej. luces) permanecen protegidas.

## 4. Biblioteca de recursos
Cinco categorías: patrones, texturas, máscaras, calcomanías y materiales. Importa imágenes, organiza carpetas, mueve varios recursos entre categorías, busca, usa favoritos y tamaños de miniaturas. Los patrones repetibles usan mosaico; logotipos y carteles usan ajuste completo o relleno. Las máscaras deben coincidir con el tamaño UV. Mapas normales/ambientales son solo para vista previa.

## 5. Retexturizado
Elige modo inteligente, reemplazo completo, teñido original, basado en material o conservación de tejido. Ajusta tamaño, rotación, desplazamientos, intensidad, brillo, contraste, saturación, tejido y costuras, protección de detalle oscuro y supresión de patrón original. Una edición puede activar el modo compatible automáticamente; no modifica los preajustes antiguos guardados.
Voltea horizontal/verticalmente o gira para corregir parches y carteles; comprueba UV compartidos. PBR, proyección triplanar, iluminación y escenas no se integran en el PAA exportado.

## 6. Máscaras y color de componentes

**Navegación (.18):** Clic izquierdo inicia una selección; Mayús+clic añade más superficies a la misma vista previa cian. Arrastra con el botón izquierdo (con o sin Mayús) para girar; derecho para desplazar; rueda para zoom. El ángulo o modo recalcula todas las selecciones. Desactiva el aislamiento para elegir zonas ocultas. Aplica la selección una vez y guarda. Las herramientas clásicas no cambian.

**Detalle 3D mejorado (.18):** Muestra la textura original, mapas normales y ambientales disponibles, sombras aclaradas y máscara translúcida. La iluminación neutra y la textura original siguen disponibles. Zoom al cursor hasta 12×; Ajustar modelo restablece la vista. Mostrar aristas; Superficie fina respeta ángulos y costuras UV, Triángulo individual selecciona caras exactas. Usa Pincel / borrador en 3D o UV para detalles integrados en mapas. Geometría, mapas y exportación sin cambios. **Guardar proyecto** junto a Abrir, en Menú o Ctrl+S guarda primero los cambios verificados y luego el archivo actual o solicita un nombre.

**Enmascarado 3D inteligente avanzado (.15):** En Protection → Edit component protection mask…, elige el enmascarado 3D inteligente avanzado o la máscara UV clásica. Carga el modelo y la ranura de textura de color activa. La iluminación neutra muestra las superficies oscuras. Pulsa la geometría y selecciona por ángulo, geometría conectada, isla UV o material completo. Cian = selección pendiente; rojo = protección. Aísla la selección, ajusta los bordes UV, suma, resta o reemplaza, aplica y guarda. Ambos editores comparten la misma máscara y el historial. Las UV compartidas pueden afectar a otras superficies; se omiten triángulos UV fuera de rango o degenerados.
Abre el editor de protección; rojo = protegido. Pinta o usa borrador, lazo libre/poligonal, selector de color y deshacer. UV a la izquierda y controles desplazables a la derecha. Rueda para zoom, arrastre con botón derecho para mover, Mayús+arrastre izquierdo para orbitar.
Las tolerancias de color y brillo son independientes. Elige textura completa o componente conectado, alcance y expansión de bordes. Añade, resta, reemplaza o invierte la máscara. Comprueba ambos lados con UV compartidos.
Color/detalle de componente: original, negro cercano a #171717, personalizado o coincidencia con patrón. Activa conservación de textura para mantener pliegues y costuras. Controla intensidad, detalle, tejido fino y protección de zonas oscuras. Compara máscara roja, apariencia del componente y textura original; guarda y aplica.

## 7. Calcomanías independientes
Añade PNG transparentes o imágenes de biblioteca a la ranura de color seleccionada. Nombra las capas (pecho, manga, espalda), colócalas en UV o modelo 3D. Ajusta posición, tamaño, giro, opacidad, mezcla y orden. Los tiradores redimensionan proporcionalmente. Duplica o refleja para otra manga; UV compartidos pueden repetir el logotipo. Guarda elemento y proyecto. Las capas se componen en la textura de color, no en un RVMAT independiente.

## 8. Preajustes y almacenamiento
.dzpreset: ajustes de textura reutilizables. .dzcollection: proyecto de mod con variantes, modelos, ajustes UV, jugabilidad y diseños. El formato binario usa PNG deduplicados, escritura atómica y caché de disco; sin límite fijo de 1 GB, pero requiere memoria y espacio. Los proyectos JSON antiguos se abren; el primer guardado conserva .legacy.dzcollection. Las versiones antiguas no leen el nuevo formato.
Exportar PNG/TGA/PAA individual no crea un mod. Conserva copias.

## 9. Asistente de colecciones

**Variantes grandes y renombrado seguro (.20):** En el asistente, pestaña 05, selecciona el duplicado y pulsa **Renombrar variante seleccionada…**. También puedes cargarlo, cambiar su nombre y guardar la variante. Se conservan modelos, máscaras, fuentes, ajustes y valores de juego. El nombre de textura aplicado es independiente. Se rechazan nombres existentes. Para crear otra variante, usa Duplicar o Añadir a colección. La importación de imágenes y preparación de máscaras nuevas se realiza en segundo plano con progreso. Guarda el proyecto después de cada cambio; prueba con una copia.

**Colecciones seguras (.19):** clic derecho → añadir a la variante activa, otra variante, todas (confirmación) o crear una nueva. Se conservan los modelos, ajustes, fuentes, gráficos, jugabilidad y máscaras integradas existentes; se omiten duplicados. Los modelos nuevos usan los ajustes base de la variante de destino. Las máscaras nuevas se guardan por separado y se integran para UV verificados; si cambia la fuente, editar y guardar el elemento nuevo en Studio. Elegir variante activa en el menú o asistente. Ctrl+S guarda; Guardar como crea una copia. Cada reemplazo conserva la versión anterior completa en `<nombre>.dzcollection.history` (Menú → Historial). No se elimina el historial automáticamente; si la copia falla no se reemplaza el archivo original. La cola permanece al cerrar el asistente. Confirmar borradores y eliminaciones.

1. Configuración: nombre del mod, identificador, prefijo de clase, autor, versión, carpeta.
2. Equipamiento: buscar, añadir, eliminar y reordenar modelos; selección múltiple. Carga una variante guardada antes de editar un modelo.
3. Ajustes: diseño, nombre de variante, clase original y ajustes individuales de ranura; máscaras y orígenes dependen del UV.
4. Jugabilidad: HP, aislamiento, ancho/alto de inventario. 0 u Original hereda del origen. Aplica solo propiedades marcadas a todo el grupo. Animales e infectados usan perfiles verificados; preferencias no compatibles se guardan sin cambios de juego. Vehículos informativos.
5. Colección/exportación: guardar, duplicar, reordenar y ver. Copia ajustes actuales a la ranura elegida, diseño opcional, sin reemplazar máscara ni clase original. Al duplicar se pueden mantener/reemplazar/eliminar logotipos nombrados y base de forma independiente.

## 10. Exportación y validación

**Exportación por textura (.23):** En el asistente, pestaña 05 Export, abra la vista previa del equipo. Las PAA con máscara UV guardada se marcan y priorizan. Elija Automático, Retexturizar o Conservar original. Conservar las demás ranuras no asignadas no elimina ajustes ni máscaras guardados. Guarde el proyecto. Solo se conservan automáticamente referencias no asignadas y no configuradas cuando se verifica la clase exportada; las ranuras ambiguas o editadas sin verificar siguen bloqueando el modelo. La caché compartida reutiliza fuentes, máscaras automáticas, análisis y PAA idénticas. El informe detalla los tiempos por fase.


**Compatibilidad y RAM (.22):** Se lee la RAM disponible de Linux mediante procfs y se muestra en el informe. Las texturas originales decodificadas se reutilizan entre modelos solo para una entrada de archivo idéntica e inequívoca. Una textura que no figura en ningún conjunto de selecciones verificado conserva su ruta original. Una configuración ambigua/incompleta o cambios guardados en una ranura no editable siguen bloqueando el modelo; debe exportarse al menos una textura verificada. Se conservan las máscaras guardadas al cambiar ajustes; el informe distingue máscaras manuales, vacías/desactivadas, automáticas y obligatorias ausentes. La economía vanilla usa weapons para accesorios de armas verificados y CfgMagazines.

**Exportación acelerada (.21):** En Export Mod selecciona el perfil de rendimiento (por defecto el de Ajustes). Ligero: un worker y hasta 128 MiB de caché; Equilibrado: aproximadamente la mitad de las CPU lógicas (hasta 12) y 1 GiB; Alta calidad: todas menos una (hasta 32) y 6 GiB. El caché real se limita a un tercio de la RAM disponible tras reservar 512 MiB. La resolución completa, máscaras, codificación PAA y validación de clases son iguales. Se reutilizan índice de configuración, texturas originales y metadatos. El informe registra workers, caché y duración; fotografías, disco y empaquetado PBO son fases separadas.
Prefijo ASCII con letras, dígitos y guiones bajos; no empieza por un dígito. Elige documentación, uso de economía central y respaldo. Conserva si necesitas PNG finales previos a PAA y fuentes sin empaquetar. Las familias verificadas se empaquetan en @ModName/Addons; exclusiones permanecen en el proyecto y Extras/Export_Report.txt. Revisa PAA, config.cpp, types.xml, nombres de clases, dependencias, collages, PBO e informe. Compara hashes de píxeles UV si están disponibles. Prueba en DayZ con sus dependencias.

## 11. Espacio Studio y solución de problemas
Temas claro/oscuro/sistema: distribución coherente, barra de comandos adaptable, herramientas de escena, fondo, luz y cámara. Si una vista no coincide con la exportación, revisa modo UV, clase original, ranura, máscara, ajustes guardados e informe. Con proyectos grandes comprueba disco y memoria. En Windows extrae todo y actualiza controladores.
El filtro de triángulos auxiliares ODOL de .12 modifica solo la vista previa. Para comparar, usa DAYZ_STUDIO_SHOW_HELPER_FACES=1. El Mountain Backpack real todavía requiere prueba.
## 12. Lista de comprobación
Haz una copia de la colección, verifica cada ranura, origen y logotipo, ejecuta la auditoría, revisa el informe y prueba en el juego. Distribuye solo contenido autorizado. Esta versión alfa necesita validación en equipos reales.
