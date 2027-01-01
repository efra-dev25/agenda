# Arquitectura técnica

**Estado:** versión inicial; pendiente de auditoría completa del código y de la configuración de Firebase.

## 1. Descripción general

Agenda de Audiencias - JG Illapel es una aplicación web identificada en el repositorio como una herramienta de programación y consulta de actividades judiciales. El repositorio publica la aplicación mediante GitHub Pages.

El archivo principal de la aplicación es `index.html`. En la raíz también se encuentra `favicon.svg` y una copia de respaldo denominada `index_respaldo_2812.html`.

## 2. Componentes identificados

| Componente | Función conocida | Estado de verificación |
|---|---|---|
| Interfaz web | Presenta la aplicación al usuario en el navegador. | Verificado por la existencia de `index.html`. |
| FullCalendar | Biblioteca de calendario incluida en el archivo principal; la cabecera identifica FullCalendar Standard Bundle 6.1.15. | Verificado en el código consultado. |
| Firebase Authentication | Servicio de autenticación mencionado por el README y utilizado por el código. | Identificado; falta documentar configuración y flujo completo. |
| Firebase Realtime Database | Servicio de datos y sincronización en tiempo real declarado por el README. | Identificado; falta verificar reglas y esquema completo. |
| GitHub Pages | Alojamiento web indicado en el README. | Declarado en el repositorio. |
| Importación Excel | Carga de planillas `.xlsx` y `.xls` descrita en el README. | Declarada; falta inspección detallada de validaciones. |

## 3. Flujo general conocido

1. El usuario accede a la aplicación publicada.
2. La aplicación se ejecuta en el navegador.
3. La autenticación se realiza mediante Firebase Authentication.
4. La aplicación utiliza Firebase Realtime Database para acceder a información y sincronizar cambios, según la descripción del proyecto.

Este flujo es una descripción de alto nivel. No representa un diagrama exhaustivo de llamadas, permisos ni transacciones.

## 4. Estructura del repositorio observada

- `README.md`: descripción general.
- `index.html`: aplicación web.
- `index_respaldo_2812.html`: archivo de respaldo.
- `favicon.svg`: icono.

## 5. Aspectos pendientes

- Identificar todos los módulos y funciones JavaScript.
- Identificar bibliotecas y versiones adicionales incluidas en `index.html`.
- Documentar los flujos de autenticación, lectura y escritura.
- Verificar el esquema completo de Realtime Database.
- Obtener y revisar las reglas de seguridad de Firebase.
- Documentar la configuración de GitHub Pages y el procedimiento de publicación.
- Determinar si existen dependencias, servicios o procesos externos adicionales.

No debe interpretarse esta versión inicial como una auditoría de seguridad ni como una especificación completa de la arquitectura.
