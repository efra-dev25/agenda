# Auditoría funcional estática de `index.html`

**Fecha de inspección:** 2027-01-01  
**Archivo inspeccionado:** `index.html` de la rama `main`  
**Blob SHA observado:** `3a2475f75b3c3918f33706d0afbaed8e09109fb4`  
**Método:** lectura estática del archivo desde GitHub. No se ejecutó la aplicación ni se realizaron pruebas sobre Firebase o el entorno productivo.

> **Protección de producción:** esta auditoría no modifica `index.html`, `main`, Firebase ni GitHub Pages. Los cambios documentales se guardan únicamente en `docs/documentacion-inicial`. Los hallazgos describen el código leído y no certifican el comportamiento en producción.

## 1. Alcance y limitaciones

El archivo contiene aproximadamente 5.829.677 caracteres y 10.638 líneas. Incluye bibliotecas JavaScript incorporadas directamente en el HTML y lógica propia de la agenda. La inspección se centró en la lógica posterior a la inicialización de Firebase y en las secciones identificables por nombres de funciones, referencias de datos y controladores.

La revisión es estática y parcial. No equivale a una prueba funcional completa, revisión de reglas Firebase, auditoría de seguridad dinámica ni validación de datos reales. El SHA permite identificar exactamente la versión examinada; debe volver a comprobarse antes de cualquier revisión posterior.

## 2. Bibliotecas y tecnologías identificadas

| Componente | Evidencia en el archivo | Estado |
|---|---|---|
| FullCalendar Standard Bundle | Versión 6.1.15 incorporada en el HTML. | Verificado en código. |
| SheetJS | Versión 0.18.5 incorporada para lectura de planillas. | Verificado en código. |
| jsPDF | Versión 2.5.1 incorporada. | Verificado en código. |
| jsPDF AutoTable | Versión 3.8.2 incorporada. | Verificado en código. |
| Firebase | SDK Compat 10.14.1 para App, Authentication y Realtime Database. | Verificado en referencias de carga del SDK. |
| Persistencia local del navegador | Uso de `localStorage` para preferencias de interfaz y estado de algunos paneles. | Verificado en código. |

La presencia de estas bibliotecas no demuestra por sí sola que todos sus módulos o funciones estén activos en cada flujo.

## 3. Módulos funcionales identificados

Los nombres y comportamientos siguientes se observaron en el código. La existencia de una función no acredita que todas sus condiciones de uso hayan sido probadas.

### 3.1 Autenticación y sesión

- Inicio de sesión mediante `signInWithEmailAndPassword`.
- Recuperación de contraseña mediante una función dedicada.
- Observación del estado de sesión mediante `auth.onAuthStateChanged`.
- Cierre de sesión mediante `auth.signOut()`.
- Comprobación del estado de verificación del correo electrónico y posibilidad de solicitar verificación.
- Al iniciar sesión, la aplicación activa la interfaz, configura privilegios, inicializa el calendario y conecta los listeners de datos.
- Al perder la sesión, limpia cachés de la interfaz y vuelve a mostrar la pantalla de acceso.

**Pendiente:** probar expiración de sesión, errores de autenticación, recuperación, verificación y revocación de sesión en un entorno controlado.

### 3.2 Calendario y navegación

- Inicialización de FullCalendar con idioma español.
- Vista inicial diaria (`timeGridDay`).
- Vistas identificadas: día, semana, semana laboral, mes y vistas de lista diaria/semanal.
- Intervalos de grilla de 15 minutos.
- Selección de rangos, edición visual y configuración de eventos editables.
- Navegación, mini calendario, selección de día y controles de vista.
- Renderizado de feriados y reglas de días reservados.
- Tratamiento visual de bloques y reservas de Jefatura.

### 3.3 Audiencias y bloqueos de Jefatura

- Funciones identificadas para crear, editar y eliminar audiencias.
- Validación de sesión y conectividad antes de guardar.
- Validación de campos obligatorios, orden horario y formato de RIT para audiencias.
- Distinción de registros de audiencia y bloqueos de Jefatura mediante `tipoRegistro`.
- Registro de usuario y marcas temporales de creación/modificación.
- Verificación de cruces y reservas especiales antes de guardar.
- Operaciones de arrastre/ajuste horario con validación de jornada.
- Reservas de Jefatura con transacciones de Realtime Database y comprobación de cambios concurrentes.

**Pendiente:** recorrer todos los caminos de creación, edición, eliminación, arrastre y excepciones con usuarios de prueba.

### 3.4 Roles y administración

- La lista de administradores se consulta desde `agenda_config/administradores`.
- La función `configurarControlPrivilegios` observa ese nodo y determina `esUsuarioAdmin` a partir de una clave derivada del correo.
- La interfaz muestra u oculta controles administrativos según esa variable.
- Se identifican funciones para agregar y revocar administradores.
- El código impide desde la interfaz revocar al último administrador.
- La administración incluye paneles de auditoría, importación, reglas predictivas y otras configuraciones.

**Hallazgo de seguridad relevante:** las comprobaciones `esUsuarioAdmin` observadas son controles implementados en JavaScript del cliente. No prueban que Firebase imponga las mismas restricciones en el servidor. La autorización efectiva depende de las reglas desplegadas de Realtime Database, que no fueron consultadas.

### 3.5 Registro de auditoría

- Escritura de eventos en `agenda_auditoria` mediante inserción de registros.
- Los campos observados incluyen marca temporal, correo del usuario, acción, RIT, fecha, hora y detalle.
- La consulta del panel administrativo limita la lectura a los últimos 1.500 registros.
- Se identifican filtros, tabla de auditoría y exportación a Excel.
- Se identifican acciones de creación, edición y eliminación en distintos flujos.

**Pendiente:** determinar exhaustividad de los eventos registrados, protección contra modificación/borrado y retención real mediante reglas y pruebas.

### 3.6 Importación y conciliación Excel UNIJUD

- Lectura de archivos mediante `FileReader` y `XLSX.read`.
- Conversión de hojas a matrices y análisis mediante `parsearPlanillaUnijud`.
- Detección de encabezados y normalización de fechas y horas.
- Validación de RIT, tipología, fecha y hora.
- Identificación de registros pendientes o con condiciones especiales de término JOS.
- Flujo A: agregar nuevas audiencias, cotejando duplicados con los registros existentes.
- Flujo B: repoblar/conciliar datos, detectando registros nuevos, diferencias y sobrantes del sistema.
- Escrituras masivas por lotes, con tamaño predeterminado de 150 entradas, actualización de progreso y cesión periódica del hilo de interfaz.
- La función de escritura por lotes vuelve a comprobar el privilegio administrativo y la identidad de sesión entre lotes.

**Precaución operativa:** el flujo de conciliación/repoblación puede proponer cambios masivos. No se ejecutó ni se probó con datos de producción durante esta auditoría.

### 3.7 Programación predictiva y reglas

Se identifican funciones de búsqueda predictiva de cupos, evaluación de disponibilidad, cálculo de rangos, reglas por tipología, excepciones administrativas y almacenamiento de criterios en Firebase. Se observa una referencia específica a `agenda_config/criterios_predictivos` y funciones para cargar, normalizar y guardar criterios.

También se identifican cálculos de carga diaria/ponderada, bloques PAT y reglas relacionadas con programación.

**Pendiente:** documentar formalmente cada criterio, precedencia, valores por defecto y efectos en la programación con pruebas reproducibles.

### 3.8 Plazos procesales

Se identifican funciones para abrir el panel de plazos, establecer fecha base, determinar días inhábiles judiciales, calcular fechas de vencimiento y presentar rangos o plazos individuales.

**Pendiente:** validar reglas de cómputo, feriados, días inhábiles y casos especiales con especificación jurídica aprobada.

### 3.9 Reportes, PDF y análisis

- Generación de PDF en formato Oficio mediante jsPDF y AutoTable.
- Exportación de auditoría a Excel.
- Funciones de análisis de sobrecarga y reportes PDF.
- Funciones de historial y análisis estadístico, incluyendo percentiles.
- Módulos de análisis de tiempos y normalización de tipologías PAT.

**Pendiente:** comprobar el contenido exacto de cada reporte, filtros, cálculos y resultados frente a casos de referencia.

### 3.10 Datos auxiliares y otros módulos

- Carga de feriados de Chile desde una fuente API y respaldo local en el código.
- Nodos de datos para turnos de magistrados y turnos de visitas.
- Funciones de consulta, publicación y sincronización de turnos/visitas.
- Preferencias de interfaz guardadas en `localStorage`.

Los módulos auxiliares requieren inspección separada para determinar sus perfiles, estructura de datos, reglas de publicación y alcance de acceso.

## 4. Rutas de Realtime Database identificadas

Las siguientes rutas aparecen como referencias literales o se construyen directamente en el código:

| Ruta | Uso observable |
|---|---|
| `agenda_audiencias` | Registros de audiencias y bloqueos; lectura en tiempo real y operaciones de escritura. |
| `agenda_metadata/ultima_carga` | Metadatos de la última carga Excel. |
| `agenda_auditoria` | Registro y consulta de eventos de auditoría. |
| `agenda_config/administradores` | Lista de administradores. |
| `agenda_config/matriz_programacion` | Matriz de programación. |
| `agenda_config/criterios_predictivos` | Criterios y reglas predictivas. |
| `turnos_magistrados` | Datos de turnos de magistrados. |
| `turnos_visitas` | Datos de turnos/visitas. |
| `turnos_visitas/publicados/` | Ruta específica utilizada por el módulo de publicación. |

Esta lista no constituye un esquema completo: no describe todos los campos, índices, reglas, tamaños, validaciones del servidor ni posibles rutas dinámicas.

## 5. Observaciones de seguridad y continuidad

1. El cliente contiene lógica de autorización administrativa basada en una lista de administradores de Firebase.
2. Las operaciones sensibles incluyen importaciones masivas, conciliación/repoblación, depuración de datos, administración de usuarios y cambios de criterios.
3. La presencia de validaciones en la interfaz no reemplaza reglas de seguridad del servicio.
4. Se identifican operaciones de eliminación y actualización; su alcance debe comprobarse antes de documentar procedimientos operativos.
5. No se revisaron reglas de Realtime Database, configuración del proyecto Firebase, cuentas autorizadas, registros de acceso ni respaldos.
6. No se ejecutaron operaciones de escritura, eliminación, importación ni depuración.

## 6. Matriz de estado de auditoría

| Área | Resultado de lectura estática | Trabajo pendiente |
|---|---|---|
| Bibliotecas y SDK | Verificado en código. | Revisar vulnerabilidades, licencias y versiones actuales. |
| Autenticación | Flujos y llamadas identificados. | Pruebas de sesión y recuperación. |
| Roles administrativos | Nodo y controles de interfaz identificados. | Reglas Firebase y pruebas de acceso directo. |
| Calendario | Configuración y funciones identificadas. | Pruebas de interacción completas. |
| CRUD de audiencias | Funciones y validaciones principales identificadas. | Casos límite y concurrencia. |
| Auditoría | Escritura, lectura limitada y exportación identificadas. | Integridad, cobertura y retención. |
| Importación Excel | Dos flujos y procesamiento por lotes identificados. | Pruebas con planillas anonimizadas y casos de regresión. |
| Reglas predictivas | Funciones y nodo de configuración identificados. | Especificación y validación de reglas. |
| Plazos | Funciones de cálculo identificadas. | Validación jurídica de reglas de cómputo. |
| Reportes | Funciones de exportación identificadas. | Verificación de cálculos y formatos. |
| Turnos y visitas | Rutas y funciones auxiliares identificadas. | Auditoría de permisos y modelo de datos. |
| Firebase Rules | No inspeccionadas. | Acceso de solo lectura a configuración y pruebas controladas. |
| Producción | No se realizaron pruebas ni escrituras. | Mantener un entorno de pruebas separado. |

## 7. Próximas etapas recomendadas

1. Completar la lectura estática de las secciones aún no desglosadas, especialmente conciliación, depuración, turnos y visitas.
2. Obtener una copia de solo lectura de las reglas vigentes de Realtime Database y contrastarlas con cada ruta y operación.
3. Elaborar un mapa de permisos por función y ruta.
4. Preparar casos de prueba con datos ficticios o anonimizados en un proyecto Firebase separado.
5. Actualizar manuales y especificaciones únicamente después de validar cada flujo.
6. Mantener intacto el `index.html` operativo. Toda eventual corrección futura debe tratarse como un cambio separado, con respaldo, pruebas de regresión y aprobación expresa.

---
**Conclusión provisional:** el código contiene una aplicación integrada con múltiples módulos operativos, no solo una agenda de calendario. Las áreas de mayor impacto operativo son la administración de privilegios, importación/conciliación masiva, depuración de datos y programación predictiva. Antes de emitir conclusiones sobre seguridad o comportamiento productivo, es imprescindible revisar las reglas reales de Firebase y ejecutar pruebas controladas fuera del entorno de producción.
