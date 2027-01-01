# Respaldo y recuperación

**Estado:** política propuesta; no se ha verificado una rutina automática de respaldo.

## 1. Alcance

La aplicación declara utilizar Firebase Realtime Database. La copia del archivo `index_respaldo_2812.html` en el repositorio es un respaldo de código, no un respaldo de los datos almacenados en Firebase.

## 2. Separación de respaldos

Se deben distinguir:

- **Código fuente:** historial Git y copias controladas de los archivos del repositorio.
- **Datos:** exportaciones o respaldos de Firebase Realtime Database.
- **Configuración:** reglas, dominios autorizados y configuración relevante de Firebase, documentados sin secretos.

## 3. Política por definir

La administración debe establecer y registrar:

- Frecuencia de respaldo.
- Responsable.
- Ubicación segura.
- Retención.
- Cifrado y control de acceso.
- Procedimiento de restauración.
- Pruebas periódicas de recuperación.

No se afirma que exista actualmente una programación automática de respaldos.

## 4. Restauración

Antes de restaurar datos:

1. Identificar el incidente y el punto de recuperación requerido.
2. Obtener autorización del responsable.
3. Conservar una copia del estado actual.
4. Restaurar en un entorno de prueba cuando sea posible.
5. Verificar integridad y consistencia.
6. Registrar fecha, responsable y resultado.

## 5. Prueba de recuperación

Una copia de seguridad solo debe considerarse útil después de comprobar que puede restaurarse y que los datos recuperados son legibles y coherentes.
