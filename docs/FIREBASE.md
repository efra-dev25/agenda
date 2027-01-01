# Firebase: servicios y configuración

**Estado:** servicios identificados; configuración de proyecto y reglas pendientes de verificación en Firebase Console.

## 1. Servicios identificados

El proyecto declara el uso de:

- **Firebase Authentication:** autenticación de usuarios.
- **Firebase Realtime Database:** almacenamiento y sincronización de información en tiempo real.

El código principal contiene referencias al SDK de Firebase y a operaciones de autenticación. Esta documentación no contiene valores de configuración ni credenciales.

## 2. Configuración que debe registrarse

Completar esta sección desde Firebase Console, sin copiar secretos:

| Dato | Valor/documentación |
|---|---|
| Nombre del proyecto Firebase | Pendiente de verificar. |
| ID del proyecto | Pendiente de verificar. |
| Aplicaciones web registradas | Pendiente de verificar. |
| Métodos de inicio de sesión habilitados | Pendiente de verificar. |
| Dominios autorizados | Pendiente de verificar. |
| Región/ubicación de Realtime Database | Pendiente de verificar. |
| Reglas de Realtime Database | Pendiente de exportar y revisar. |
| Política de respaldo | Pendiente de verificar. |

## 3. Autenticación y autorización

La existencia de Firebase Authentication permite identificar el servicio de inicio de sesión, pero no demuestra por sí sola que los datos estén correctamente protegidos.

La autorización debe comprobarse en las reglas de Realtime Database y, si corresponde, en cualquier lógica adicional del cliente o servicio backend.

## 4. Reglas de seguridad

No se incorporan reglas de ejemplo como si fueran las reglas reales del proyecto. La versión vigente debe obtenerse desde Firebase Console o desde el archivo de reglas efectivamente desplegado.

Antes de aprobar esta sección se debe:

1. Exportar las reglas vigentes.
2. Revisar permisos de lectura y escritura por ruta.
3. Verificar el comportamiento de usuarios no autenticados.
4. Verificar el aislamiento de cuentas o roles, si existe.
5. Probar los casos permitidos y denegados con cuentas de prueba.

## 5. Protección de configuración

No almacenar en el repositorio contraseñas, tokens de acceso, claves privadas ni credenciales de cuentas. Los valores de configuración pública del SDK no sustituyen las reglas de seguridad de la base de datos.

## 6. Pendientes

- Identificar las versiones exactas del SDK de Firebase.
- Documentar el flujo de inicio y cierre de sesión.
- Registrar los métodos de autenticación habilitados.
- Incorporar las reglas reales revisadas.
- Documentar el procedimiento de respaldo y restauración.
