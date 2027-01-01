# Manual de administración

**Estado:** estructura inicial; requiere comprobar la interfaz administrativa y la configuración externa.

## 1. Alcance

El repositorio contiene referencias a una configuración denominada `agenda_config/administradores`. La existencia de esta ruta no basta para determinar cómo se asignan, revocan o verifican privilegios administrativos.

## 2. Tareas administrativas que deben documentarse

- Alta y baja de usuarios autorizados.
- Restablecimiento de acceso.
- Asignación y revocación de privilegios.
- Administración de parámetros de programación.
- Revisión de registros de auditoría.
- Gestión de importaciones.
- Respaldo y recuperación.

No ejecutar estas operaciones basándose únicamente en esta plantilla: los procedimientos deben completarse después de verificar el código y Firebase Console.

## 3. Controles mínimos

- Aplicar el principio de mínimo privilegio.
- Revisar periódicamente las cuentas habilitadas.
- Revocar accesos que ya no correspondan.
- No compartir cuentas administrativas.
- Registrar cambios relevantes.
- Probar las reglas de acceso desde cuentas de prueba.

## 4. Pendiente

Identificar la interfaz administrativa real, los roles existentes, las rutas afectadas y las reglas de autorización efectivas.
