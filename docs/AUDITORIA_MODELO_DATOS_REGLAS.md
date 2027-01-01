# Auditoría estática del modelo de datos y reglas de negocio

**Fecha de inspección:** 2027-01-01  
**Repositorio:** `efra-dev25/agenda`  
**Rama examinada:** `main`  
**Archivo:** `index.html`  
**Blob SHA examinado:** `3a2475f75b3c3918f33706d0afbaed8e09109fb4`  
**Alcance:** rutas de Realtime Database, estructuras de registro observables, operaciones CRUD, reservas, programación PAT, controles JOS/RPA y datos auxiliares de turnos.  
**Método:** lectura estática de código. No se consultó Firebase Console, no se descargaron datos de producción, no se ejecutaron operaciones ni se modificó el sistema.

> **Restricción de producción:** informe documental solamente. No se modificó `index.html`, `main`, Firebase ni GitHub Pages. Los documentos se guardan en `docs/documentacion-inicial`.

## 1. Criterios de lectura

Este informe diferencia:
- **Observado en código:** ruta, campo, función o condición que aparece en el archivo examinado.
- **Inferencia funcional:** interpretación razonable de la finalidad de una estructura, sin afirmar que sea el esquema completo.
- **Pendiente:** requiere reglas desplegadas, datos reales anonimizados, documentación externa o pruebas aisladas.

La inspección no permite confirmar que los datos almacenados en Firebase coincidan siempre con los campos que la interfaz espera. Tampoco permite certificar las reglas de acceso ni la integridad histórica de los registros.

## 2. Mapa de rutas identificadas

| Ruta Realtime Database | Uso observado | Naturaleza / estado |
|---|---|---|
| `agenda_audiencias` | Registros de agenda, audiencias y bloqueos. | Nodo principal; estructura heterogénea por tipo de registro. |
| `agenda_metadata/ultima_carga` | Metadatos de la última carga Excel. | Objeto de metadatos; diccionario completo pendiente. |
| `agenda_auditoria` | Eventos de auditoría añadidos mediante `push()`. | Colección de entradas; retención y reglas pendientes. |
| `agenda_config/administradores` | Mapa de administradores indexado por correo normalizado. | Objeto de roles; autorización efectiva pendiente de reglas. |
| `agenda_config/matriz_programacion` | Referencia a matriz de programación. | Configuración; formato y ciclo de publicación pendientes. |
| `agenda_config/criterios_predictivos` | Reglas, bloques, excepciones y parámetros de programación. | Objeto de configuración versionado/normalizado en cliente. |
| `turnos_magistrados` | Programación de magistrados y excepciones. | Nodo auxiliar; el código serializa la propiedad `programa` como JSON y utiliza `revision`. |
| `turnos_visitas` | Datos de funcionarios y visitas. | Nodo auxiliar; validación parcial de `revision` y `privado`. |
| `turnos_visitas/publicados/{año}` | Programación anual publicada. | Subnodo por año; estructura interna solo parcialmente observada. |

La lista refleja las rutas localizadas en el código y no garantiza que sean todas las rutas existentes en el proyecto Firebase.

## 3. Nodo principal: `agenda_audiencias`

### 3.1 Identificación

Los registros se consultan como un objeto de claves dinámicas de Realtime Database. Para nuevas entradas, el código genera identificadores mediante `agendaRef.push().key`. Las operaciones de edición y eliminación utilizan la clave del registro.

La aplicación mantiene una copia en memoria denominada `eventosCache`, alimentada por un listener `value` sobre el nodo principal.

### 3.2 Tipos de registro observados

El campo discriminador `tipoRegistro` permite distinguir al menos:

| Valor | Significado observado | Tratamiento |
|---|---|---|
| `audiencia` | Audiencia judicial ordinaria. | Se cuenta en cupos si no es control de detención. |
| `bloqueo_jefatura` | Bloqueo o reserva de Jefatura. | Se representa como reserva; puede ser parcial o de jornada completa. |
| `receso_predefinido` | Receso institucional predefinido. | Se excluye de diversos cálculos de audiencia; el receso ordinario también se genera dinámicamente en calendario. |

La existencia del discriminador no prueba que todos los registros antiguos tengan `tipoRegistro`; varios filtros admiten registros sin ese campo como audiencias por compatibilidad.

### 3.3 Campos de audiencia observados

El código lee o escribe los siguientes campos en distintos flujos:

| Campo | Uso observado |
|---|---|
| `rit` | Identificador de causa / RIT. |
| `fecha` | Fecha de la audiencia en formato ISO usado por la aplicación. |
| `inicio` | Hora de inicio. |
| `fin` | Hora de término explícita; puede faltar en ciertos registros JOS. |
| `tipo` | Denominación de la audiencia. |
| `tipoCausa` | Clasificación usada para formatear el RIT. |
| `codigoTipoAudiencia` | Código de tipología PAT/UNIJUD. |
| `color` | Color de presentación. |
| `sala` | Campo utilizado en importación y extracción de hora desde texto; el formulario manual examinado no lo conserva como campo ordinario de sala. |
| `creadoPor`, `creadoEn` | Datos de creación. |
| `modificadoPor`, `modificadoEn` | Datos de última modificación. |

No todos los campos están presentes en todas las entradas ni se ha comprobado una validación de esquema del lado servidor.

### 3.4 Campos adicionales de reservas

Para bloqueos/reservas se observaron, entre otros:

- `tipoRegistro: "bloqueo_jefatura"`
- `reservaJefatura`
- `jornadaCompleta`
- `fecha`, `inicio`, `fin`
- `tipo` (motivo o descripción)
- `sala` (nota u observación)
- `rit: "JEFATURA"`
- `color`
- `creadoPor`, `creadoEn`, `modificadoPor`, `modificadoEn`

Una reserva de jornada completa utiliza el intervalo 00:00–23:59 y marca `jornadaCompleta`. Una reserva parcial utiliza inicio y término definidos por el usuario. La operación de guardar/editar reserva utiliza una transacción sobre la entrada y comprueba que el registro siga siendo una reserva al editarlo.

### 3.5 Campos de privacidad

Se observó un conjunto `camposPrivacidadAgenda` que se elimina al guardar registros mediante el flujo transaccional de audiencia. También existe una función de análisis/depuración de campos identificativos. El listado completo de campos y la cobertura sobre todos los caminos de escritura requieren una revisión específica; no se afirma que toda la base esté anonimizada.

## 4. Metadatos de última carga

La ruta `agenda_metadata/ultima_carga` se consulta para mostrar el período de audiencias y datos de procedencia. Se observaron referencias a:

- `desde` y `hasta` para el período.
- `ultimaCargaExcelEn` para fecha/hora de carga.
- `ultimoArchivoExcel` para nombre de archivo.
- `origen` para identificar el origen.
- `actualizadoPor` para identificar al usuario que actualizó el metadato.

La estructura completa, política de retención y relación transaccional con las audiencias no se han verificado. Los metadatos se actualizan después de las operaciones principales de importación; por ello no son una prueba autónoma de que cada lote se haya completado íntegramente.

## 5. Bitácora: `agenda_auditoria`

El código añade entradas mediante `push()`. La función de registro construye los siguientes campos:

| Campo | Contenido |
|---|---|
| `timestamp` | Fecha/hora ISO de la acción. |
| `usuario` | Correo de la sesión actual. |
| `accion` | Tipo de operación, por ejemplo CREACION, EDICION o ELIMINACION. |
| `rit` | RIT, referencia o guion si no aplica. |
| `fechaAudiencia` | Fecha asociada a la audiencia o guion. |
| `horaAudiencia` | Hora asociada o guion. |
| `detalle` | Texto explicativo de la operación. |

El panel consulta como máximo los últimos 1.500 registros. El código también contempla operaciones masivas y depuración de registros históricos. No se ha acreditado que la bitácora sea inmutable, que el usuario que genera un evento sea verificable desde el servidor ni que todas las escrituras de negocio queden registradas.

**Hallazgo:** varias operaciones CRUD ejecutan la escritura principal y llaman después a la función de auditoría, sin que ambas formen una transacción conjunta. Una falla en la segunda operación puede dejar un cambio de agenda sin su correspondiente entrada de bitácora.

## 6. Configuración administrativa

### 6.1 Administradores

La ruta `agenda_config/administradores` se interpreta como un mapa indexado por `emailKey(email)`: correo en minúsculas, sin espacios y con puntos reemplazados por comas.

La entrada creada por la interfaz incluye:
- `email`
- `asignadoPor`
- `asignadoEn`

La aplicación compara la clave del correo autenticado con las entradas de este nodo y establece la variable cliente `esUsuarioAdmin`. La interfaz oculta o muestra funciones administrativas según ese resultado. El código impide revocar al último administrador desde la interfaz.

**Límite de seguridad:** este mecanismo es un control de interfaz. Sin examinar las reglas desplegadas de Realtime Database no puede afirmarse que un usuario no administrador esté impedido de leer o escribir las rutas administrativas directamente.

### 6.2 Criterios predictivos

La ruta `agenda_config/criterios_predictivos` se normaliza mediante `normalizarCriteriosPredictivos`. El objeto normalizado incluye, entre otros:

- `versionMatriz`, con versión reconocida `PAT_2027_ANEXO_3_v1`.
- `diasHabiles`.
- `bloques15LJInicio` y `bloques15LJFin`.
- `horizonteSinPlazoDias`.
- `bloquesPermitidos`.
- `autoConversionP90`.
- `maxAudienciasAlerta`.
- `bloquesPat`.
- `excepcionesAdmin`.
- `reglas`.
- `equivalenciasPAT`.
- `historicoCarga`.
- `pat2`.
- `rpaLiberadas`.
- `proteccionLegal`.

El normalizador aplica valores por defecto y filtra/transforma determinados campos. Por tanto, el objeto que utiliza la interfaz puede diferir del objeto persistido. La estructura completa y sus reglas de versionado deben validarse con una copia anonimizada del nodo.

### 6.3 Matriz de programación

La ruta `agenda_config/matriz_programacion` se inicializa como referencia independiente. La inspección confirma su uso como configuración relacionada con programación, pero no permite definir el esquema completo, el formato de archivo ni las condiciones exactas de publicación.

## 7. Datos auxiliares de turnos

### 7.1 `turnos_magistrados`

El módulo valida que el nodo contenga una propiedad `programa` serializada como JSON y una propiedad `revision` entera. El JSON decodificado contempla:
- `people`: arreglo de tres cadenas.
- `turns`: arreglo de turnos.
- `overrides`: arreglo de excepciones.

Las entradas de turnos/excepciones validan rol, nombre, fechas y, para el rol de audiencia específica, RIT y horas. El código mantiene una revisión de formulario y detecta si otra modificación cambia la revisión antes de guardar. No se ha inspeccionado la operación completa de publicación ni las reglas de acceso del nodo.

### 7.2 `turnos_visitas`

Se identifica un nodo de datos de funcionarios y una ruta anual `turnos_visitas/publicados/{año}`. En el nodo de funcionarios se comprueban parcialmente `revision` y `privado`; la interfaz informa errores de formato o de acceso. El formato completo, la clasificación de datos privados y el mecanismo de publicación anual requieren revisión específica.

## 8. Reglas de negocio observadas

### 8.1 Jornada y calendario

- La programación predictiva ordinaria se limita a lunes a jueves.
- Sábados, domingos y feriados se excluyen de la programación predictiva ordinaria.
- El receso institucional se representa de lunes a jueves a las 10:45–11:00, excluyendo feriados, como evento generado por la aplicación.
- Se utiliza una capacidad diaria de 255 minutos en cálculos de carga.
- Se identifica un máximo diario PAT de 17 audiencias en el cálculo de alertas.
- Los límites por bloque y tipología dependen de la configuración activa.

Estos valores aparecen en código/configuración por defecto; deben cotejarse con la matriz operativa aprobada y con los criterios actualmente almacenados en Firebase.

### 8.2 Cupos y bloques PAT

El sistema cuenta como ocupación PAT los registros que no son bloqueos de Jefatura, recesos predefinidos ni controles de detención. Calcula ocupación por día y por bloque, y puede aplicar reducciones administrativas de cupos por período, día de semana y bloque.

Las alertas de cupo pueden solicitar confirmación excepcional. Antes de guardar, el código vuelve a leer la agenda y ejecuta una transacción que recalcula las condiciones; si el estado relevante cambió, no confirma la operación.

### 8.3 Bloqueos de Jefatura

Los bloqueos de Jefatura generan advertencias de cruce, pero el aviso de cruce ordinario se presenta como no bloqueante. El flujo de reserva JOS puede aplicar una restricción adicional y requerir confirmación excepcional. La reserva de Jefatura es administrada desde el panel correspondiente y dispone de transacciones para crear, editar y levantar la reserva.

### 8.4 RPA

La función `esDiaReservadoRPA` identifica el último miércoles del mes, salvo que ese día sea feriado. En modo PAT2, una fecha RPA puede quedar protegida y requerir liberación administrativa para programar otras tipologías. La configuración contempla `rpaLiberadas` y excepciones relacionadas.

### 8.5 JOS

Se observan reglas específicas para Juicio Oral Simplificado:
- La regla predictiva se asocia al bloque B6.
- La duración se calcula mediante una fórmula de 30 minutos por cada interviniente adicional, más 30 minutos base.
- La evaluación especial limita la duración a múltiplos de 30 minutos, dentro de la capacidad diaria.
- El horario ordinario debe terminar a las 13:15 y comenzar dentro de la jornada, evitando el receso.
- Los horarios excepcionales requieren confirmación.
- El sistema coteja cruces con otras audiencias/reservas JOS y utiliza una firma de los cruces para comprobar que no cambiaron antes de confirmar.

Las reglas deben contrastarse con la norma y matriz institucional vigente; este informe solo describe su implementación visible.

### 8.6 Duración efectiva cuando falta término

`calcularFinEfectivo` utiliza, en este orden:
1. Término explícito válido posterior al inicio.
2. Para bloqueo Jefatura, una hora desde el inicio cuando no hay término explícito.
3. Hora de término extraída desde texto de sala/tipo.
4. Duraciones predeterminadas según texto de tipología: 60 minutos para juicio oral simplificado/juicio oral, 45 para preparación, 30 para abreviado/formalización/control de detención y 15 minutos por defecto.

Este cálculo es una regla de visualización/cómputo de término efectivo; no significa necesariamente que el campo `fin` se escriba en la base de datos.

## 9. Operaciones y consistencia

| Operación | Mecanismo observado | Observación |
|---|---|---|
| Crear/editar audiencia o bloqueo desde formulario | Transacción sobre `agenda_audiencias` completa, con revalidación de cupos y cruces. | Comprueba cambios concurrentes relevantes para esa función. |
| Mover/redimensionar evento | Reutiliza el flujo transaccional de guardado. | Registra auditoría después. |
| Crear/editar reserva de Jefatura | Transacción sobre la entrada individual. | Comprueba que el registro siga siendo reserva al editar. |
| Levantar reserva Jefatura | Transacción que elimina si no cambió el sello `modificadoEn`. | Controla modificación concurrente. |
| Eliminar registro ordinario desde detalle/formulario | `remove()` directo sobre el hijo. | No se observa transacción ni comprobación de versión previa en ese flujo. |
| Importación/sincronización | Actualizaciones por lotes. | Revisadas en el informe específico de importación. |
| Depuración selectiva de bajas | Transacción con revalidación de coincidencias. | Requiere reglas Firebase compatibles. |
| Bitácora | Escritura independiente mediante `push()`. | No es atómica con la operación principal. |

## 10. Hallazgos y riesgos priorizados

| ID | Nivel | Hallazgo | Qué debe verificarse |
|---|---|---|---|
| DAT-01 | Alto | El nodo principal mezcla entidades distintas (audiencia, bloqueo y potencial receso persistido) en una misma colección. | Integridad del discriminador, compatibilidad de registros antiguos y filtros en cada operación. |
| DAT-02 | Alto | Los controles de administrador dependen de una variable calculada en cliente desde `agenda_config/administradores`. | Reglas del servidor para cada ruta y pruebas de acceso directo con cuenta no administradora. |
| DAT-03 | Alto | La eliminación ordinaria utiliza `remove()` directo, a diferencia de otros flujos transaccionales. | Cambios concurrentes, permisos y registro de auditoría. |
| DAT-04 | Medio-alto | Bitácora y operación de negocio no se escriben como una transacción conjunta. | Fallos de red entre escritura de agenda y escritura de bitácora. |
| DAT-05 | Medio-alto | El esquema es flexible y no se observa validación integral de tipos/campos del lado servidor. | Reglas y validaciones de datos de Realtime Database. |
| DAT-06 | Medio | El cálculo de término efectivo puede inferir duración cuando falta `fin`. | Identificar registros sin término y validar tipología, duración y reportes derivados. |
| DAT-07 | Medio | Reglas PAT y parámetros combinan valores por defecto con configuración remota normalizada. | Coherencia entre matriz aprobada, configuración remota y comportamiento efectivo. |
| DAT-08 | Medio | Los módulos de turnos tienen estructuras separadas y validaciones propias, pero su esquema completo no está documentado. | Datos anonimizados, publicación y reglas de acceso de cada nodo. |

## 11. Plan de verificación recomendado

En un entorno separado, con exportaciones anonimizadas y reglas equivalentes a las de producción:

1. Obtener una exportación de estructura de cada nodo, sin datos personales, para contrastar el esquema observado.
2. Crear un diccionario completo de campos y tipos de `agenda_audiencias`, incluyendo registros antiguos y variantes.
3. Verificar invariantes: fecha ISO, hora válida, fin posterior al inicio cuando sea obligatorio, discriminador válido, RIT y tipología coherentes.
4. Probar concurrencia entre edición, eliminación, importación y reserva.
5. Simular fallos al registrar bitácora después de una operación exitosa.
6. Probar accesos con usuario no autenticado, autenticado no administrador y administrador, sin utilizar cuentas ni datos productivos.
7. Comparar la configuración PAT remota con la matriz institucional vigente y documentar diferencias.
8. Inspeccionar separadamente turnos de magistrados y visitas, incluidos datos publicados y privados.
9. Definir política de retención y recuperación para agenda, metadatos y bitácora.

## 12. Conclusiones

- El esquema principal es flexible y heterogéneo; el discriminador `tipoRegistro` resulta importante para separar audiencias, bloqueos y otros elementos.
- Las funciones transaccionales de guardado de audiencia y reservas revalidan ciertas condiciones frente a cambios concurrentes, pero no todas las operaciones utilizan el mismo nivel de control.
- La bitácora se escribe de forma independiente y no garantiza por sí sola la trazabilidad completa de cada cambio.
- La variable administrativa del cliente no demuestra que Firebase impida accesos no autorizados.
- Los parámetros PAT/JOS/RPA constituyen reglas operativas sustantivas y deben contrastarse con la matriz institucional vigente, no modificarse sobre la base de esta lectura.
- No es posible certificar el esquema real ni la seguridad sin revisar datos anonimizados y reglas desplegadas de Firebase.

**Resultado:** auditoría estática documentada. No se ejecutaron pruebas, no se consultaron datos productivos ni se modificó el sistema operativo.
