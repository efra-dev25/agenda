# Modelo de datos

**Estado:** inventario estático ampliado a partir de la lectura de `index.html` en `main`. No constituye un esquema completo validado contra Firebase ni reemplaza las reglas de seguridad desplegadas.

## 1. Servicio

La aplicación inicializa Firebase Realtime Database y utiliza referencias directas a nodos de datos. El código mantiene listeners de valor y una caché local de agenda (`eventosCache`).

## 2. Rutas identificadas

| Ruta | Uso observado | Estado |
|---|---|---|
| `agenda_audiencias` | Audiencias y bloqueos/reservas; colección principal de agenda. | Estructuras parciales identificadas; falta exportación anonimizada y validación de esquema. |
| `agenda_metadata/ultima_carga` | Metadatos de última carga Excel. | Campos observados: `desde`, `hasta`, `ultimaCargaExcelEn`, `ultimoArchivoExcel`, `origen`, `actualizadoPor`. |
| `agenda_auditoria` | Bitácora de acciones. | Campos observados: `timestamp`, `usuario`, `accion`, `rit`, `fechaAudiencia`, `horaAudiencia`, `detalle`. |
| `agenda_config/administradores` | Mapa de administradores por correo normalizado. | Entrada observada: `email`, `asignadoPor`, `asignadoEn`. |
| `agenda_config/matriz_programacion` | Referencia de matriz de programación. | Estructura completa y publicación pendientes. |
| `agenda_config/criterios_predictivos` | Parámetros y reglas de programación. | Se identifican bloques, reglas, equivalencias, excepciones, histórico y versión PAT. |
| `turnos_magistrados` | Programación de magistrados. | Se observan propiedades `programa` (JSON serializado) y `revision`; contenido incluye `people`, `turns`, `overrides`. |
| `turnos_visitas` | Configuración de funcionarios/visitas. | Validación parcial de `revision` y `privado`; esquema completo pendiente. |
| `turnos_visitas/publicados/{año}` | Programación anual publicada. | Ruta por año observada; estructura interna pendiente. |

La lista no garantiza que sean todas las rutas existentes en el proyecto Firebase.

## 3. Estructura de `agenda_audiencias`

El nodo se maneja como un objeto de identificadores dinámicos, normalmente generados con `push().key`. El campo `tipoRegistro` permite identificar al menos:

- `audiencia`: audiencia judicial.
- `bloqueo_jefatura`: reserva o bloqueo de Jefatura.
- `receso_predefinido`: tipo contemplado en filtros y cálculos; el receso ordinario también se genera dinámicamente en calendario.

Campos observados en distintos flujos:

| Campo | Uso |
|---|---|
| `rit` | RIT o identificador/referencia. |
| `fecha` | Fecha del registro. |
| `inicio`, `fin` | Horario; el término puede faltar en ciertos registros JOS. |
| `tipo` | Tipología o descripción. |
| `tipoCausa` | Clasificación de causa. |
| `codigoTipoAudiencia` | Código de tipología. |
| `color` | Presentación visual. |
| `sala` | Nota/campo auxiliar y origen posible de hora de término extraída desde texto. |
| `creadoPor`, `creadoEn` | Auditoría de creación. |
| `modificadoPor`, `modificadoEn` | Auditoría de modificación. |

Para reservas de Jefatura también se observan `reservaJefatura`, `jornadaCompleta`, `sala` como observación y `tipoRegistro`. No todos los campos están presentes en todos los registros. No se ha verificado validación de esquema del lado servidor.

## 4. Configuración de reglas

La configuración `agenda_config/criterios_predictivos` se normaliza en el cliente y puede contener:

- `versionMatriz`
- `diasHabiles`
- `bloquesPermitidos` y `bloquesPat`
- `reglas`
- `excepcionesAdmin`
- `equivalenciasPAT`
- `historicoCarga`
- `pat2`
- `rpaLiberadas`
- `proteccionLegal`
- otros parámetros de duración, cupos y horizonte predictivo.

La estructura y sus valores efectivos deben contrastarse con una exportación anonimizada del nodo y la matriz institucional vigente.

## 5. Limitaciones

- Los campos se identificaron mediante lectura de código, no mediante inspección de todos los registros almacenados.
- Los tipos y obligatoriedad pueden variar según el flujo y la antigüedad del registro.
- Las reglas desplegadas de Firebase no se han inspeccionado.
- Los recesos pueden ser generados en memoria; no asumir que cada receso visual tiene una entrada persistida.
- Los documentos no deben incluir registros reales, nombres, RIT ni datos personales.

## 6. Auditoría detallada

Consultar [Auditoría estática del modelo de datos y reglas de negocio](AUDITORIA_MODELO_DATOS_REGLAS.md), que documenta campos observados, operaciones, reglas PAT/JOS/RPA, riesgos y pruebas pendientes.

## 7. Diccionario pendiente de completar

Para cada nodo se debe registrar:
- Ruta completa.
- Tipo de dato.
- Campos y tipos.
- Clave/identificador.
- Relaciones.
- Operaciones de lectura/escritura.
- Validaciones de cliente y servidor.
- Retención y respaldo.
- Reglas de acceso aplicables.
