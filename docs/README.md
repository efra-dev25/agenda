# Documentación del proyecto Agenda

Esta carpeta reúne la documentación técnica y operativa de **Agenda de Audiencias - JG Illapel**.

## Documentos

- [Arquitectura](ARQUITECTURA.md): componentes y relaciones técnicas conocidas.
- [Inventario funcional](INVENTARIO_FUNCIONAL.md): funcionalidades identificadas y aspectos pendientes de comprobación.
- [Auditoría funcional estática](AUDITORIA_FUNCIONAL.md): hallazgos de lectura del código de producción, sin modificaciones.
- [Auditoría de importación y conciliación Excel](AUDITORIA_IMPORTACION_EXCEL.md): análisis estático de lectura, validación, duplicados, conciliación, depuración y escritura por lotes.
- [Auditoría del modelo de datos y reglas de negocio](AUDITORIA_MODELO_DATOS_REGLAS.md): rutas, campos observados, operaciones CRUD, reglas PAT/JOS/RPA y riesgos de consistencia.
- [Auditoría de reglas operativas y consistencia de programación](AUDITORIA_REGLAS_OPERATIVAS.md): contraste estático de jornada, bloques, cupos, cruces, Jefatura, RPA, JOS/PJOS y plazos; requiere validación con la práctica institucional.
- [Firebase](FIREBASE.md): servicios Firebase utilizados y configuración que debe documentarse.
- [Modelo de datos](BASE_DATOS.md): nodos de Realtime Database identificados y diccionario parcial.
- [Seguridad](SEGURIDAD.md): controles conocidos y verificaciones pendientes.
- [Importación Excel](IMPORTACION_EXCEL.md): descripción técnica del proceso de carga y sus límites conocidos.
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

La documentación se completa progresivamente mediante inspección estática del código y, cuando exista un entorno aislado, pruebas controladas. Los informes estáticos no certifican por sí solos el comportamiento en producción ni la seguridad de Firebase. El código operativo de `main` debe permanecer intacto durante esta etapa.
