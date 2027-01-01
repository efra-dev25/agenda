# Documentación del proyecto Agenda

Esta carpeta reúne la documentación técnica y operativa de **Agenda de Audiencias - JG Illapel**.

## Documentos

- [Arquitectura](ARQUITECTURA.md): componentes y relaciones técnicas conocidas.
- [Inventario funcional](INVENTARIO_FUNCIONAL.md): funcionalidades identificadas y aspectos pendientes de comprobación.
- [Auditoría funcional estática](AUDITORIA_FUNCIONAL.md): hallazgos de lectura del código de producción, sin modificaciones.
- [Firebase](FIREBASE.md): servicios Firebase utilizados y configuración que debe documentarse.
- [Modelo de datos](BASE_DATOS.md): nodos de Realtime Database identificados.
- [Seguridad](SEGURIDAD.md): controles conocidos y verificaciones pendientes.
- [Importación Excel](IMPORTACION_EXCEL.md): descripción inicial del proceso de carga.
- [Instalación y desarrollo](INSTALACION.md): preparación y ejecución local.
- [Despliegue](DESPLIEGUE.md): publicación y actualización.
- [Respaldo y recuperación](RESPALDO_RECUPERACION.md): criterios operativos para proteger los datos.
- [Manual de usuario](MANUAL_USUARIO.md): guía de uso, en elaboración.
- [Manual de administración](MANUAL_ADMINISTRADOR.md): administración, en elaboración.

## Criterio documental

Los documentos distinguen entre:

1. **Verificado:** respaldado por archivos, código o metadatos consultados del repositorio.
2. **Declarado:** descrito en el README o en mensajes de cambios, pero todavía no contrastado íntegramente con el código.
3. **Pendiente:** requiere inspección del código completo o acceso a la consola/configuración del servicio externo.

No se deben incorporar credenciales, tokens, claves privadas, datos personales reales ni exportaciones de producción.

## Estado

Esta primera versión establece la estructura documental. Los detalles de implementación, reglas de seguridad, esquema completo de datos y procedimientos de operación deben completarse mediante revisión técnica y pruebas.
