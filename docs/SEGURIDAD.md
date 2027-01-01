# Seguridad de la aplicación

**Estado:** documento de control inicial. No constituye certificación ni auditoría de seguridad.

## 1. Controles identificados

- El README declara autenticación mediante Firebase Authentication.
- El código consultado contiene operaciones de inicio de sesión y observación del estado de autenticación.
- La aplicación utiliza Firebase Realtime Database según la documentación del proyecto.

Estos antecedentes no permiten concluir, sin revisar las reglas desplegadas, que todos los datos estén correctamente protegidos.

## 2. Principio fundamental

La seguridad de los datos debe imponerse en el servicio que los almacena. Ocultar botones o secciones en la interfaz no reemplaza las reglas de autorización de Firebase Realtime Database.

## 3. Verificaciones obligatorias

- [ ] Revisar reglas vigentes de Realtime Database.
- [ ] Confirmar que un usuario no autenticado no pueda leer ni escribir datos protegidos.
- [ ] Confirmar que un usuario autenticado sin autorización no pueda acceder a funciones o datos administrativos.
- [ ] Revisar cómo se determina la condición de administrador.
- [ ] Verificar permisos de lectura y escritura por cada ruta.
- [ ] Revisar registros de auditoría y su posibilidad de alteración.
- [ ] Comprobar que no existan credenciales privadas en el repositorio.
- [ ] Revisar dependencias y bibliotecas de terceros.
- [ ] Probar escenarios de sesión expirada y cierre de sesión.

## 4. Gestión de incidentes

Ante un incidente:

1. Registrar fecha, hora, alcance y evidencia disponible.
2. Evitar publicar datos personales o credenciales en incidencias públicas.
3. Revocar o restablecer credenciales comprometidas.
4. Revisar reglas y registros de acceso.
5. Documentar las medidas correctivas.
6. Verificar la recuperación y conservar evidencia pertinente.

## 5. Información sensible

No utilizar datos reales de audiencias, usuarios o causas en ejemplos, capturas públicas, documentación de desarrollo ni pruebas compartidas.

## 6. Hallazgos de la lectura estática del código

La auditoría funcional estática del `index.html` identificó controles administrativos en JavaScript que consultan `agenda_config/administradores` y condicionan la visibilidad/ejecución de acciones en la interfaz. Esto no acredita autorización en el servidor. También se identificaron operaciones sensibles de importación por lotes, conciliación/repoblación, depuración, administración de usuarios y cambios de criterios. Las reglas reales de Realtime Database no fueron inspeccionadas; por tanto, no es posible concluir que estas operaciones estén protegidas correctamente.

La revisión detallada se encuentra en [Auditoría funcional estática](AUDITORIA_FUNCIONAL.md).

## 7. Pendiente de aprobación

Este documento debe actualizarse después de revisar las reglas efectivamente desplegadas en Firebase y ejecutar pruebas de acceso autorizado y no autorizado.
