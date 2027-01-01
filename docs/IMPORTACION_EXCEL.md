# Importación de planillas Excel

**Estado:** flujo principal contrastado mediante lectura estática de `index.html` en `main`. No se han ejecutado pruebas funcionales ni importaciones de producción.

**Informe de auditoría:** [Auditoría estática de importación y conciliación Excel](AUDITORIA_IMPORTACION_EXCEL.md).

## 1. Formatos y lectura

El código utiliza SheetJS (`XLSX.read`) para leer el libro Excel y convierte la hoja seleccionada en una matriz. Los controladores principales aceptan los flujos de importación Excel descritos en la interfaz.

La selección automática de hoja busca una hoja llamada `reporte` con encabezados específicos del reporte por causa en la fila 8; si no encuentra esa combinación, utiliza la primera hoja del libro.

## 2. Encabezados del formato general

El parser busca encabezados dentro de las primeras 25 filas. Los campos obligatorios identificados en el código son:

- RIT (o RIT/Año, según columnas disponibles).
- Fecha o día de audiencia.
- Horario u hora de inicio.
- Audiencia o tipo de audiencia.

También reconoce columnas opcionales para año, tipo de causa, hora de término, duración y estado. Cuando existe la columna estado, el flujo general procesa únicamente filas cuyo estado normalizado sea `programada`. Si la columna no existe, el código no aplica ese filtro.

Los nombres alternativos exactos y las reglas de normalización están documentados en el informe de auditoría.

## 3. Reporte UNIJUD por causa

El código reconoce un formato específico cuando la fila 8 contiene exactamente una vez cada uno de estos encabezados normalizados:

- `rit`
- `tipo_audiencia`
- `fecha_audiencia_programada`
- `hora_ini_programada`
- `hora_term_programada`
- `estado_audiencia`

Las filas Programadas se procesan como audiencias. Los demás estados se separan para una eventual revisión de bajas. Solo algunos estados explícitos se consideran candidatos de depuración selectiva; no se eliminan automáticamente por el solo hecho de no estar Programadas.

## 4. Flujos disponibles

### 4.1 Importar Excel — agregar solo nuevas

El flujo coteja las claves de las audiencias del archivo con los registros presentes en la caché local de agenda y con las filas ya procesadas del propio archivo. Las coincidencias se omiten como duplicadas. Las nuevas se insertan en Firebase mediante actualizaciones por lotes, con tamaño predeterminado de 150 entradas.

Este flujo no elimina ni actualiza registros existentes.

### 4.2 Repoblar / Conciliar Excel

El flujo compara las fechas detectadas en el archivo con los registros de agenda y clasifica altas, diferencias, coincidencias y registros sobrantes. Permite:
- sincronización parcial de altas y modificaciones, sin eliminar sobrantes;
- reemplazo total de las audiencias del período detectado, conservando los bloqueos de Jefatura;
- depuración selectiva de bajas explícitas del reporte por causa, sujeta a revisión y selección manual.

El reemplazo total elimina registros en lotes y posteriormente inserta las audiencias del Excel en lotes separados. No se observa una transacción única ni rollback automático para toda la secuencia. Debe tratarse como una operación de alto impacto y no utilizarse sin respaldo y procedimiento de recuperación comprobado.

### 4.3 Tratamiento de JOS

El código evita inferir automáticamente una duración estándar para los JOS sin término. Intenta conservar el término existente cuando encuentra una coincidencia inequívoca por RIT, fecha e inicio. Si no puede hacerlo, deja el registro pendiente para revisión. El reemplazo total queda deshabilitado mientras existan JOS pendientes.

## 5. Validación y duplicados

La clave general de consolidación utiliza RIT, fecha e inicio. En el reporte por causa se añade la tipología normalizada para distinguir audiencias simultáneas de distinta tipología.

La validación de fechas y horas es más estricta en el formato por causa que en el formato general. La auditoría identificó casos límite que deben probarse, en particular fechas imposibles, horas fuera de rango, valores numéricos de Excel y archivos con varias hojas.

La detección de duplicados del flujo de altas utiliza la caché local de agenda. No se observó una transacción de Firebase que revalide la clave antes de insertar, por lo que la concurrencia de cargas debe probarse en un entorno aislado.

## 6. Escrituras y trazabilidad

Las escrituras se realizan por lotes independientes. El código comprueba el privilegio administrativo y la identidad de sesión entre lotes. Estas comprobaciones son controles de cliente y no sustituyen las reglas de autorización del servidor.

Los metadatos de última carga y los registros de auditoría se actualizan después de las operaciones principales. Si una carga se interrumpe, puede existir una aplicación parcial de datos sin el cierre normal de metadatos o bitácora.

## 7. Pruebas pendientes

Las pruebas deben realizarse únicamente con datos ficticios o anonimizados y en un proyecto Firebase separado:

- formatos de fecha y hora válidos e inválidos;
- encabezados ausentes, duplicados, desplazados y variantes;
- libros con varias hojas;
- RIT, tipologías, duración y estados;
- duplicados dentro del archivo y frente a agenda;
- JOS con y sin término previo;
- lotes superiores a 150 y 300 operaciones;
- interrupción de conexión entre lotes;
- dos importaciones simultáneas;
- reemplazo total interrumpido entre eliminación e inserción;
- integridad de metadatos y bitácora tras éxito y error.

No se debe utilizar producción para estas pruebas. La revisión de reglas de Realtime Database continúa pendiente y es necesaria para evaluar la autorización efectiva de estas operaciones.
