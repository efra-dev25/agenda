# Inventario funcional

**Estado:** inventario inicial basado en el README del repositorio y en metadatos de cambios recientes. Requiere contraste con el código y pruebas de uso.

## Funcionalidades descritas por el proyecto

| Funcionalidad | Descripción disponible | Estado |
|---|---|---|
| Agenda de audiencias | Programación y control diario de audiencias en intervalos de 15 minutos. | Declarada en README. |
| Vistas de calendario | Vistas diaria, semanal y mensual. | Declarada en README. |
| Bloques simultáneos | Presentación de actividades que coinciden temporalmente. | Declarada en README. |
| Edición visual | Creación mediante selección de rango, arrastrar/soltar y ajuste de duración. | Declarada en README. |
| Autenticación | Acceso mediante Firebase Authentication para cuentas autorizadas. | Declarada; autorización efectiva pendiente de auditoría. |
| Sincronización | Actualización en tiempo real mediante Firebase Realtime Database. | Declarada en README. |
| Importación Excel | Importación de archivos `.xlsx` y `.xls`, con validación de duplicados y plantilla base. | Declarada; reglas detalladas pendientes. |
| Análisis de duración UNIJUD | Cambio reciente describe detalles seleccionables por tipología, promedio, percentiles P75 y P90, y reporte imprimible. | Identificado en metadatos del último cambio; requiere inspección funcional. |

## Campos de importación mencionados

El README identifica los siguientes encabezados:

- RIT/Año
- Día
- Hora inicio
- Hora término
- Tipo audiencia
- Sala

La lista debe cotejarse con la plantilla real y con el código de importación antes de considerarse una especificación definitiva.

## Ficha que debe completarse para cada módulo

Para cada funcionalidad se documentará:

1. Objetivo.
2. Perfil o tipo de usuario habilitado.
3. Datos de entrada.
4. Operaciones disponibles.
5. Validaciones.
6. Datos que crea, consulta, modifica o elimina.
7. Mensajes de error y recuperación.
8. Evidencia de prueba.

## Funcionalidades adicionales verificadas mediante lectura estática

La lectura del código identificó, además de la agenda básica:

- Administración de roles y panel de auditoría.
- Bloqueos y reservas de Jefatura.
- Importación Excel UNIJUD en dos flujos: agregar nuevas y conciliar/repoblar.
- Programación predictiva y administración de criterios.
- Cálculo de plazos procesales.
- Reportes PDF, exportación Excel y análisis de tiempos/sobrecarga.
- Gestión auxiliar de turnos de magistrados y turnos de visitas.
- Carga de feriados de Chile.

La descripción técnica, rutas identificadas y límites de esta lectura constan en [Auditoría funcional estática](AUDITORIA_FUNCIONAL.md). La identificación de funciones no equivale a pruebas de funcionamiento ni a validación de permisos.

## Pendiente

Completar pruebas controladas de cada flujo y revisar las reglas efectivamente desplegadas de Firebase. No se deben dar por acreditadas las restricciones de acceso solo por existir controles en la interfaz.
