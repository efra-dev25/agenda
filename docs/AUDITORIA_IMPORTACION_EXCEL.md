# Auditoría estática de importación y conciliación Excel

**Fecha de inspección:** 2027-01-01  
**Repositorio:** `efra-dev25/agenda`  
**Rama examinada:** `main`  
**Archivo:** `index.html`  
**Blob SHA:** `3a2475f75b3c3918f33706d0afbaed8e09109fb4`  
**Rango principal examinado:** líneas 6046–7178, además de las referencias de interfaz y funciones auxiliares relacionadas.  
**Método:** lectura estática del código alojado en GitHub. No se ejecutó el sistema, no se cargaron archivos reales y no se realizaron escrituras en Firebase.

> **Restricción de producción:** este informe no autoriza ni implica cambios en el código. No se modificó `index.html`, la rama `main`, Firebase ni GitHub Pages. Los cambios de documentación se guardan únicamente en `docs/documentacion-inicial`.

## 1. Alcance y grado de certeza

Se revisaron los dos flujos principales de importación, la selección de hoja, el reconocimiento de encabezados, la normalización de fechas y horas, la consolidación de filas, la detección de duplicados, la conciliación, la depuración selectiva, las operaciones por lotes y el registro de metadatos/auditoría.

Los hallazgos describen lo que está implementado en el código leído. No acreditan el comportamiento efectivo de las reglas de Firebase, la calidad de archivos de origen ni el resultado de una ejecución productiva. Los niveles de riesgo son una priorización técnica para pruebas posteriores, no una declaración de incidentes ocurridos.

## 2. Arquitectura de los flujos identificados

### 2.1 Lectura común del archivo

La función `leerArchivoExcel(file, callback)` crea un `FileReader`, lee el archivo como `ArrayBuffer`, construye un `Uint8Array`, procesa el libro con `XLSX.read`, convierte la hoja seleccionada a una matriz y entrega el resultado de `parsearPlanillaUnijud`.

La selección de hoja busca primero una hoja cuyo nombre normalizado sea `reporte` y cuya fila 8 (rango A8:P8) contenga los encabezados específicos del reporte por causa. Si no encuentra esa combinación, utiliza la primera hoja del libro. La lectura común no muestra una selección manual de hoja por parte del usuario.

### 2.2 Reconocimiento de encabezados del formato general

El parser examina como máximo las primeras 25 filas y busca una fila que contenga un encabezado RIT y, además, una referencia a fecha o a hora. Luego identifica columnas mediante nombres exactos y algunos fragmentos.

Las columnas obligatorias del formato general son RIT, fecha, horario y audiencia. El estado es opcional: cuando existe, solo se procesan las filas cuyo estado normalizado sea `programada`; cuando no existe, el código no aplica ese filtro de estado.

Se reconocen alias para hora de término, duración, tipo de causa y año. La presencia de alias no equivale a una validación de que los encabezados sean semánticamente correctos.

### 2.3 Reporte UNIJUD por causa

La detección específica se realiza sobre la fila 8. Requiere exactamente una aparición de cada encabezado normalizado: `rit`, `tipo_audiencia`, `fecha_audiencia_programada`, `hora_ini_programada`, `hora_term_programada` y `estado_audiencia`. Si falta alguno o está duplicado, el parser devuelve un error.

En este formato:
- Se incorporan al análisis como audiencias las filas con estado `programada`.
- Las filas con otros estados se separan para revisión de bajas; no se tratan automáticamente todas como eliminaciones.
- Las filas programadas requieren RIT, tipología, fecha válida, hora de inicio válida y, salvo el tratamiento especial JOS, hora de término posterior al inicio.
- Los registros JOS sin término se separan como pendientes. El sistema intenta conservar la hora de término que ya existe en la agenda cuando encuentra una coincidencia inequívoca por RIT, fecha e inicio y el registro existente también es JOS.
- Si no encuentra esa coincidencia, no incorpora la fila a la lista ordinaria de audiencias y la deja pendiente de revisión.

## 3. Normalización y validación de datos

### 3.1 Fechas

`normalizarFechaExcel` admite valores numéricos tratados como seriales de Excel y cadenas con patrones día/mes/año o año-mes-día. En el flujo general, el resultado se comprueba principalmente por su presencia; en el bloque de validación de filas no se observa una comprobación calendario equivalente a la que sí se aplica expresamente al formato por causa.

En el formato por causa, el código verifica que la fecha normalizada pueda convertirse en fecha y que su representación ISO coincida exactamente con el valor normalizado.

**Hallazgo para pruebas:** comprobar fechas imposibles o fuera de rango en el formato general (por ejemplo, días inexistentes de un mes), fechas con componentes de un dígito, fechas con sufijos de texto y seriales de Excel anómalos. No se afirma que estos casos hayan producido registros incorrectos en producción; la diferencia de validación estática justifica probarlos.

### 3.2 Horas

`normalizarHoraExcel` convierte números a minutos del día y cadenas mediante una expresión que extrae un patrón de hora y minuto. La validación estricta `horaValidaJOS` existe, pero no se aplica de forma uniforme en la condición general que admite una fila: allí se verifica que exista un valor de inicio, no que esté dentro del rango horario válido.

El formato por causa sí aplica `horaValidaJOS` a la hora de inicio y exige un término válido y posterior al inicio para audiencias que no sean JOS.

**Hallazgo para pruebas:** contrastar valores numéricos fuera del rango de un día, horas como 24:00, 25:90, texto que contenga una hora válida junto a otros caracteres y términos anteriores o iguales al inicio. El código de normalización y los controles de aceptación no tienen el mismo nivel de restricción en ambos formatos.

### 3.3 RIT, tipología y duración

El parser general normaliza el RIT mediante `formatearRitVisual`, combina el año cuando existe una columna separada y obtiene la identidad de tipología mediante `datosTipoPAT`. La fila se descarta si no consigue RIT, fecha, inicio o tipo. La comprobación estricta del patrón RIT es más explícita en el flujo por causa.

Para audiencias no JOS, el término puede proceder de la columna de término, de un rango horario en una celda o de una duración convertida a minutos. Si no se obtiene un término explícito, el código llama a `calcularFinEfectivo`. Para JOS no se infiere automáticamente una duración estándar.

**Pendiente:** documentar la tabla de equivalencias de tipologías y los valores por defecto que aplica `calcularFinEfectivo`, así como probar duraciones decimales, formatos con segundos y horarios próximos al cierre de jornada.

## 4. Consolidación de filas y criterio de duplicidad

El parser mantiene un mapa de audiencias. En el formato general, la clave de consolidación se construye con RIT normalizado, fecha e inicio. En el reporte por causa se añade la tipología normalizada para distinguir audiencias simultáneas de distinta tipología.

Cuando dos filas generan la misma clave, el código consolida el registro en vez de crear dos elementos independientes. En ciertos casos conserva la identidad JOS y puede reemplazar el término por uno posterior.

En el flujo de importación, la detección de duplicados vuelve a comparar cada audiencia contra las claves de los registros ya cargados en `eventosCache` y agrega cada clave nueva al conjunto para evitar duplicados dentro del mismo archivo.

**Límite identificado:** el cotejo del flujo de altas utiliza la fotografía local `eventosCache`; no se observa una transacción de Firebase que vuelva a comprobar la inexistencia de la clave inmediatamente antes de insertar. La protección frente a dos cargas simultáneas o frente a cambios concurrentes depende, por tanto, de controles que no quedan garantizados por ese cotejo local.

## 5. Flujo A: importar solo nuevas audiencias

El controlador `excel-input-append`:
1. Exige que la interfaz considere al usuario administrador y que exista sesión.
2. Rechaza el inicio si ya hay una operación masiva en curso.
3. Lee y analiza el archivo.
4. Si hay JOS pendientes, solicita confirmación para cargar únicamente las audiencias válidas; de lo contrario cancela o deriva al flujo de conciliación.
5. Compara claves con `eventosCache` y con las filas ya procesadas del propio archivo.
6. Genera claves nuevas con `agendaRef.push().key`.
7. Guarda las altas mediante `ejecutarUpdatesEnLotes`, con tamaño predeterminado de 150 entradas.
8. Actualiza metadatos de última carga y registra una acción de auditoría.
9. Refresca el calendario.

Este flujo no elimina ni actualiza registros existentes. Las coincidencias se cuentan como duplicadas y se omiten.

**Riesgo operativo:** cada lote se envía como una actualización independiente. Si un lote posterior falla, los lotes anteriores pueden haber quedado guardados. El código muestra el proceso como interrumpido, pero no se observa una reversión automática de los lotes ya confirmados. Además, los metadatos y la bitácora se ejecutan después de las escrituras, por lo que una interrupción previa puede dejar datos cargados sin el cierre normal de esos registros de control.

## 6. Flujo B: repoblar y conciliar

### 6.1 Comparación previa

El sistema toma las fechas detectadas en el Excel y compara las audiencias del archivo con los registros de `eventosCache` correspondientes a esas fechas. Los bloqueos de Jefatura se excluyen de la comparación.

Clasifica los registros en:
- **Nuevas en Excel:** no existe coincidencia en agenda.
- **Con diferencias:** coincide la clave, pero hay diferencias de tipología/código o término.
- **Coincidentes:** coincide la clave y los campos comparados.
- **Sobrantes en sistema:** existen en agenda dentro de las fechas del archivo, pero no aparecen en la lista de audiencias del Excel.
- **Pendientes JOS:** filas JOS sin término que no pudieron completarse con una coincidencia inequívoca.
- **Bajas candidatas:** filas con estados expresamente reconocidos en el reporte por causa y una coincidencia exacta y única en agenda.

La comparación de diferencias no modifica la fecha ni la hora de inicio: estas forman parte de la clave de cotejo. El código compara principalmente tipología/código y término. La variable de diferencia de sala se establece en falso en el bloque inspeccionado.

### 6.2 Sincronización parcial

El modo de sincronización parcial agrega las nuevas audiencias y actualiza las que presentan diferencias. No elimina los registros sobrantes ni las bajas marcadas en el panel de depuración.

Las actualizaciones de registros existentes incluyen RIT, tipo de causa, término cuando corresponde, tipología, código, color y datos de modificación. Las altas incluyen los datos de audiencia y los metadatos de creación.

La operación se ejecuta mediante actualizaciones por lotes (el flujo de sincronización solicita 300 entradas por lote). No se observa una transacción única que englobe todas las altas y modificaciones del proceso. Una interrupción puede dejar una sincronización parcial aplicada.

### 6.3 Reemplazo total del período

El modo `replace` solicita confirmación expresa e informa que la selección de bajas no limita el reemplazo. El código:
1. Construye un conjunto de eliminaciones con todos los registros de agenda de las fechas detectadas, excepto los bloqueos de Jefatura.
2. Ejecuta esas eliminaciones por lotes.
3. Inserta las audiencias programadas del archivo en lotes separados.
4. Actualiza metadatos, bitácora y calendario.

**Hallazgo de riesgo alto:** la eliminación y la inserción son fases independientes, no una única transacción. Si falla la inserción después de que una o más tandas de eliminación hayan sido confirmadas, el período puede quedar incompleto o sin parte de sus audiencias anteriores. No se observa una rutina de rollback automático que restaure los registros eliminados.

**Punto adicional para prueba:** el filtro de registros del reemplazo excluye explícitamente bloqueos de Jefatura, pero no contiene en esa misma expresión una exclusión explícita de `esRecesoPredefinido`. Debe verificarse si existen registros persistidos de ese tipo dentro de `agenda_audiencias` y, de ser así, si deben conservarse.

### 6.4 Depuración selectiva de bajas del reporte por causa

La depuración selectiva utiliza estados expresamente reconocidos: invalidado/a, reprogramada, deja/dejada sin efecto. El sistema compara RIT, fecha, hora de inicio y tipología, y solo propone eliminar cuando encuentra una coincidencia única y no ambigua. Los casos sin coincidencia, con coincidencias múltiples, datos inválidos o contradicciones se muestran como omitidos.

Antes de guardar, exige selección manual y confirmación. La función `depurar213` ejecuta una transacción sobre `agenda_audiencias`, vuelve a calcular las coincidencias y comprueba una firma de los datos y de la matriz de criterios para evitar aplicar el plan si detecta cambios respecto de la revisión.

Este es un control más robusto frente a cambios concurrentes que el cotejo local de los flujos de altas y sincronización. No obstante, la eficacia final de la operación sigue dependiendo de las reglas de Firebase y no se ha probado en un entorno de pruebas.

## 7. Escritura por lotes, sesión y trazabilidad

La función `ejecutarUpdatesEnLotes`:
- Comprueba que el usuario sea considerado administrador y tenga sesión.
- Guarda el UID al inicio.
- Antes de cada lote vuelve a comprobar el privilegio y que el UID de la sesión siga siendo el mismo.
- Ejecuta `agendaRef.update(lote)`.
- Actualiza el progreso y cede el hilo de interfaz entre lotes.

El control de sesión entre lotes es positivo como defensa de interfaz. No sustituye la autorización del servidor: la variable administrativa se calcula en el cliente y las reglas reales de Realtime Database no fueron revisadas.

Los metadatos de última carga y las acciones de auditoría se registran después de las operaciones principales. En consecuencia, no debe asumirse que una entrada de bitácora o metadato siempre representa una operación completa si hubo errores o interrupciones; es necesario comprobar el comportamiento de cada función auxiliar y sus promesas.

## 8. Hallazgos priorizados

| ID | Nivel | Hallazgo estático | Consecuencia que debe probarse |
|---|---|---|---|
| IMP-01 | Alto | El reemplazo total elimina los registros del período en lotes y después inserta el contenido nuevo en lotes separados. | Una interrupción entre fases puede dejar el período incompleto; no se observa rollback. |
| IMP-02 | Alto | La importación y la sincronización parcial realizan escrituras por lotes independientes. | Una falla intermedia puede dejar una operación parcialmente aplicada y sin metadatos/bitácora de cierre. |
| IMP-03 | Medio-alto | El cotejo de duplicados de la importación se basa en `eventosCache` y no se observa una transacción de inserción que revalide la clave. | Posibles duplicados ante cargas simultáneas o cambios concurrentes; requiere prueba controlada. |
| IMP-04 | Medio | La validación de fecha/hora del formato general es menos estricta que la validación específica del reporte por causa. | Valores anómalos podrían superar la primera condición de aceptación; probar fechas imposibles y horas fuera de rango. |
| IMP-05 | Medio | La hoja se elige automáticamente: hoja `reporte` con encabezados en fila 8 o, en su defecto, primera hoja. | Un libro con varias hojas o una plantilla desplazada puede analizar una hoja distinta a la esperada. |
| IMP-06 | Medio | En el formato general el estado es opcional. | Si el archivo no incluye esa columna, el código no filtra por estado programado. Confirmar que sea compatible con los archivos oficiales utilizados. |
| IMP-07 | Medio | El lector no muestra manejadores explícitos `onerror` de FileReader ni un bloque de captura alrededor de la lectura común y el parseo. | Errores de lectura o parseo pueden no presentarse mediante un mensaje controlado en el flujo que inicia la carga. |
| IMP-08 | Medio | El reemplazo excluye expresamente bloqueos de Jefatura, pero no excluye explícitamente `esRecesoPredefinido` en el filtro de selección. | Verificar si existen registros persistidos de recesos y si deben preservarse. |

## 9. Casos de prueba propuestos

Las pruebas deben realizarse con archivos ficticios o anonimizados y en un proyecto Firebase separado. No ejecutar estos casos en producción.

### 9.1 Estructura y selección de hoja
- Archivo con hoja `reporte` válida en fila 8 y otra hoja con datos diferentes.
- Archivo sin hoja `reporte`, con la hoja correcta como primera hoja y luego como segunda hoja.
- Encabezados desplazados una fila antes o después de la fila 8.
- Encabezados duplicados, ausentes, con espacios o variantes de acentos.
- Libro vacío, hoja vacía y archivo corrupto con extensión `.xlsx` o `.xls`.

### 9.2 Tipos y validación de campos
- Fechas válidas en serial Excel, DD/MM/AAAA y AAAA-MM-DD.
- Fechas imposibles, año bisiesto, día/mes intercambiados y fecha con texto adicional.
- Horas como texto, número decimal Excel, con segundos, 24:00 y valores fuera de rango.
- Término anterior o igual al inicio.
- Duración en minutos, formato HH:MM y duración decimal.
- RIT con año separado, RIT con sufijo decimal de Excel, espacios y formatos incorrectos.
- Tipologías equivalentes, desconocidas y simultáneas.
- Filas en blanco, incompletas y duplicadas dentro del mismo archivo.

### 9.3 Estados y JOS
- Estado Programada, Invalidada, Reprogramada, Deja sin efecto y estados desconocidos.
- Reporte por causa con filas no programadas sin coincidencia, con coincidencia única y con coincidencia múltiple.
- JOS sin término con una coincidencia previa inequívoca, sin coincidencia y con más de una coincidencia.
- JOS con término igual o anterior al inicio.

### 9.4 Integridad de operaciones
- Importación de altas inferior, igual y superior a 150 registros.
- Sincronización parcial superior a 300 operaciones.
- Simulación de pérdida de conexión después de confirmar un lote.
- Cambio de sesión o revocación de privilegios entre lotes.
- Dos importaciones simultáneas del mismo archivo.
- Modificación de agenda entre la vista previa y la confirmación.
- Reemplazo total con cero registros previos, con registros previos y con bloqueos de Jefatura.
- Interrupción después de la fase de eliminación y antes de completar la inserción.
- Verificación de metadatos y bitácora cuando la operación termina correctamente y cuando falla.

## 10. Conclusiones y siguientes pasos

1. Los dos flujos tienen objetivos distintos: altas sin borrado y conciliación/reemplazo del período. Deben mantenerse claramente diferenciados en manuales y procedimientos.
2. La depuración selectiva de bajas tiene controles de coincidencia, selección y transacción que no se observan con el mismo alcance en la importación ordinaria y en la sincronización parcial.
3. El reemplazo total es la operación de mayor riesgo para la integridad del período porque elimina y repuebla en fases separadas.
4. La validación de fechas y horas del formato general debe someterse a casos de prueba específicos antes de considerar su cobertura suficiente.
5. Las escrituras por lotes y la comprobación de sesión no acreditan autorización efectiva del lado servidor.
6. Antes de cualquier cambio de código, conviene validar estos hallazgos en un entorno de pruebas aislado, con copias anonimizadas de plantillas reales y un procedimiento de recuperación probado.
7. La revisión de reglas Firebase sigue pendiente y es necesaria para evaluar quién puede ejecutar estas operaciones y sobre qué rutas.

**Resultado:** auditoría estática documentada. No se ejecutaron pruebas funcionales ni operaciones en producción y no se modificó el archivo operativo.
