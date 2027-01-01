# Modelo de datos

**Estado:** inventario parcial de rutas identificadas en el código consultado. No constituye un esquema completo ni sustituye las reglas de Firebase.

## 1. Servicio

El proyecto declara Firebase Realtime Database como servicio de almacenamiento y sincronización.

## 2. Rutas identificadas

En el código se encontraron referencias a los siguientes nodos:

| Ruta | Uso aparente según su denominación | Estado |
|---|---|---|
| `agenda_audiencias` | Datos de audiencias. | Ruta identificada; estructura interna pendiente. |
| `agenda_metadata/ultima_carga` | Metadato relacionado con la última carga. | Ruta identificada; campos pendientes. |
| `agenda_auditoria` | Registro de auditoría. | Ruta identificada; eventos y estructura pendientes. |
| `agenda_config/administradores` | Configuración o identificación de administradores. | Ruta identificada; permisos y estructura pendientes. |
| `agenda_config/matriz_programacion` | Configuración de matriz de programación. | Ruta identificada; estructura pendiente. |
| `agenda_config/criterios_predictivos` | Configuración de criterios predictivos. | Ruta identificada; estructura pendiente. |

La descripción funcional de cada nodo es provisional y debe confirmarse leyendo las operaciones de escritura y lectura asociadas.

## 3. Diccionario de datos pendiente

Para cada nodo se debe registrar:

- Ruta completa.
- Tipo de dato (objeto, arreglo, texto, número, booleano, etc.).
- Campos y tipos.
- Identificador primario o clave utilizada.
- Relaciones con otros nodos.
- Operaciones de lectura y escritura.
- Validaciones.
- Política de retención.
- Regla de acceso aplicable.

## 4. Datos de producción

No incorporar registros reales, nombres, identificadores de causas ni información personal en esta documentación. Para ejemplos se deben utilizar datos ficticios.
