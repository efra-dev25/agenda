# Importación de planillas Excel

**Estado:** descripción inicial basada en el README; pendiente de contrastar con la implementación y la plantilla descargable.

## 1. Formatos declarados

El README indica que la aplicación admite archivos:

- `.xlsx`
- `.xls`

## 2. Encabezados mencionados

El README identifica los siguientes campos de entrada:

| Campo | Descripción |
|---|---|
| RIT/Año | Identificador de la causa y año, según el formato utilizado por el sistema. |
| Día | Fecha de la actividad. |
| Hora inicio | Hora de inicio. |
| Hora término | Hora de término. |
| Tipo audiencia | Tipología de audiencia. |
| Sala | Sala asignada. |

Las descripciones y formatos exactos deben confirmarse con la plantilla oficial y el código.

## 3. Validación de duplicados

El README declara que existe validación de duplicados. No se documenta aquí el criterio de comparación porque debe determinarse a partir del código.

## 4. Procedimiento de uso

El procedimiento detallado —selección del archivo, vista previa, confirmación, tratamiento de errores y resultado— queda pendiente de una prueba guiada de la interfaz.

## 5. Pruebas que deben documentarse

- Archivo válido.
- Archivo vacío.
- Encabezados faltantes o alterados.
- Fecha u hora con formato inválido.
- Hora de término anterior o igual a la de inicio.
- Registros duplicados.
- Filas incompletas.
- Archivo con extensión admitida pero contenido inválido.
- Importación interrumpida o error de conexión.

No asumir que todas estas validaciones existen: son casos de prueba propuestos.
