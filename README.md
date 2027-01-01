# Agenda de Audiencias - JG Illapel

Aplicación web de programación y control diario de audiencias en intervalos de 15 minutos, con sincronización en tiempo real, autenticación mediante Firebase y carga masiva desde planillas Excel.

## Funcionalidades principales

- **Grilla de calendario:** visualización diaria, semanal y mensual, con bloques simultáneos, creación por selección de rango, arrastrar/soltar y ajuste de duración.
- **Autenticación:** integración con Firebase Authentication para el acceso de usuarios autorizados.
- **Sincronización:** integración con Firebase Realtime Database para actualización de información en tiempo real.
- **Importación Excel:** carga de archivos `.xlsx` y `.xls`. El README y la implementación deben contrastarse para precisar validaciones y formato definitivo.
- **Análisis de duración UNIJUD:** el historial reciente del repositorio registra una vista de detalles por tipología, con promedio, percentiles P75 y P90, y reporte imprimible. La descripción funcional detallada se encuentra pendiente de completar.

## Documentación

La documentación técnica y operativa se encuentra en la carpeta [docs](docs/README.md).

Documentos principales:

- [Arquitectura técnica](docs/ARQUITECTURA.md)
- [Inventario funcional](docs/INVENTARIO_FUNCIONAL.md)
- [Servicios Firebase](docs/FIREBASE.md)
- [Modelo de datos](docs/BASE_DATOS.md)
- [Seguridad](docs/SEGURIDAD.md)
- [Importación Excel](docs/IMPORTACION_EXCEL.md)
- [Instalación y desarrollo](docs/INSTALACION.md)
- [Despliegue](docs/DESPLIEGUE.md)
- [Respaldo y recuperación](docs/RESPALDO_RECUPERACION.md)
- [Manual de usuario](docs/MANUAL_USUARIO.md)
- [Manual de administración](docs/MANUAL_ADMINISTRADOR.md)
- [Historial de cambios](CHANGELOG.md)

## Acceso en línea

Disponible en GitHub Pages: https://efra-dev25.github.io/agenda/

## Estado de la documentación

La documentación se está construyendo por etapas. Los documentos iniciales distinguen los antecedentes verificados de las descripciones declaradas y de los puntos que requieren auditoría del código o revisión de Firebase Console. En particular, las reglas de seguridad y el esquema completo de datos deben verificarse antes de considerar cerrada la documentación técnica.

No incluir en este repositorio contraseñas, tokens, claves privadas, datos personales reales ni exportaciones de producción.
