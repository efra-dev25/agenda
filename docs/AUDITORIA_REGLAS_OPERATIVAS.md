# Auditoría de reglas operativas y consistencia de programación

**Repositorio:** `efra-dev25/agenda`  
**Rama inspeccionada:** `main`  
**Archivo operativo inspeccionado:** `index.html`  
**Modalidad:** lectura estática; sin ejecutar operaciones ni modificar producción.  
**Versión visible en el código:** Agenda JG Illapel · PAT 2027 · 2.15.

## 1. Alcance y criterio

Esta revisión examina reglas de programación, cupos, horarios, cruces, excepciones administrativas, RPA, JOS/PJOS, feriados y cálculo de plazos. El sistema está actualmente en uso. Por ello, los comportamientos encontrados se describen como implementación observada y no se proponen cambios correctivos en esta etapa.

La auditoría debe contrastarse con los lineamientos operativos efectivamente aplicados por el tribunal. En los antecedentes disponibles para esta revisión no se encontró un documento o listado de reglas institucionales confirmado por el usuario que permita certificar esa correspondencia. Los comentarios del código (por ejemplo, “Regla Operativa N.° 2” o referencias a una matriz PAT) son evidencia de lo que el código declara, pero no sustituyen la validación institucional.

## 2. Reglas observadas en el código

### 2.1 Jornada y bloques PAT

La configuración predeterminada define seis bloques, de lunes a jueves:

| Bloque | Horario | Cupos configurados |
|---|---:|---:|
| B1 | 08:45–09:15 | 6 |
| B2 | 09:15–10:00 | 4 |
| B3 | 10:00–10:45 | 3 |
| B4 | 11:00–11:45 | 2 |
| B5 | 11:45–12:15 | 1 |
| B6 | 12:15–13:15 | 1 |
| **Total** | | **17** |

Entre B3 y B4 existe una separación de 15 minutos, configurada como receso 10:45–11:00. La suma de cupos de los seis bloques coincide con el máximo diario constante de 17 utilizado por varias validaciones. Referencias: `obtenerBloquesPat2027Default` (líneas 7398–7406), `obtenerCriteriosPredictivosDefault` (7474–7490), `MAX_PAT_DIARIO` (8001).

### 2.2 Días hábiles y feriados

La configuración predeterminada declara `diasHabiles: [1,2,3,4]` (lunes a jueves). Sin embargo, el evaluador de disponibilidad establece también una lista local fija `[1,2,3,4]`, en lugar de consumir `cfg.diasHabiles`. La normalización de la configuración acepta días de lunes a viernes, pero el evaluador observado continúa limitando la programación ordinaria a lunes-jueves. Referencias: normalización de `diasHabiles` (líneas 7860–7895); `evaluarBloquePAT` (8047 en adelante).

El evaluador predictivo rechaza fines de semana y fechas presentes en `feriadosChileMap`. La revisión de esta etapa no certifica la integridad, actualización ni fuente de esa tabla de feriados.

### 2.3 Cupos y controles de detención

La función `cuentaCupo` excluye bloqueos de Jefatura, recesos predefinidos y controles de detención. `ocupacionPAT` cuenta los demás registros de la fecha. El máximo diario usado en `alertaCupos` y en el evaluador es la constante `MAX_PAT_DIARIO = 17`. Referencias: líneas 8001–8004 y 8020–8025.

El flujo predictivo ordinario no propone controles de detención: los deriva a un flujo de urgencias. En el guardado manual, al quedar excluidos de `cuentaCupo`, no consumen el máximo diario ni los cupos de bloque. Esta exclusión puede ser deliberada, pero su alcance operativo debe cotejarse con el procedimiento vigente para urgencias.

### 2.4 Cruces horarios y guardado manual

El formulario manual comprueba campos obligatorios, formato RIT y que la hora de término sea posterior al inicio. No se observa en `guardarAudiencia` una validación general de solapamiento entre dos audiencias ordinarias.

El guardado transaccional sí compara alertas de cupos, restricciones de protección PS/PJO y cruces relacionados con reservas JOS. Los cruces con bloqueos de Jefatura se incorporan a una advertencia confirmable, no a una prohibición absoluta del guardado. Referencias: `guardarAudiencia` (5785–5849), `guardarConReservaJos` (5763–5784), `crucesReservaJos` (5759–5762), `crucesJefatura` y `alertaCupos` (8005–8025).

**Hallazgo de verificación prioritaria:** confirmar si la operación institucional permite audiencias ordinarias simultáneas, bajo qué supuestos y si la validación debe considerar todos los registros o solo determinados tipos. La ausencia de una comprobación general en el flujo manual no demuestra por sí sola un incumplimiento, pero sí impide certificar desde este código que los solapamientos ordinarios estén bloqueados.

### 2.5 Diferencia entre programación predictiva y guardado manual

El evaluador predictivo comprueba día de semana, feriados, cupos, bloqueos de jornada completa y disponibilidad del bloque. El formulario manual no reproduce todas esas comprobaciones: valida campos y horas, y luego pasa por la rutina transaccional de cupos, protección PS/PJO y reservas JOS.

En particular, no se observa en el guardado manual una prohibición general de programar en fines de semana o feriados. Tampoco se observa una validación general que obligue a que la duración completa de cualquier audiencia ordinaria quede dentro de su bloque PAT asignado. El predictor sí comprueba que la duración sugerida quepa en el bloque. La diferencia puede responder a una decisión operativa de permitir excepciones manuales, pero debe quedar expresamente confirmada.

### 2.6 Bloqueos de Jefatura

El código tiene dos comportamientos distintos:
- En el guardado manual, el cruce con Jefatura se informa como advertencia y puede confirmarse.
- En el evaluador predictivo, si un bloqueo se solapa con un bloque PAT, el bloque puede quedar marcado como `bloqueadoTotal`, aunque el comentario indique que los bloqueos son informativos y no reducen cupos.

Referencias: `verificarCruceBloqueoJefatura` (5530–5560), `alertaCupos` (8020–8025), `evaluarBloquePAT` (8047–8175; cálculo de `bloqueadoTotal` al cierre del bloque).

Esta diferencia debe compararse con la práctica real: una reserva de Jefatura podría ser una advertencia, una indisponibilidad parcial del horario o un cierre total del bloque, según su naturaleza y alcance.

### 2.7 RPA

La revisión encuentra lógica de protección de jornadas RPA, liberación administrativa por fecha y tipologías marcadas como exclusivas RPA. En modo PAT2, el guardado impide que usuarios no administradores registren tipologías distintas de RPA en una fecha protegida no liberada. El predictor también rechaza tipologías no RPA en esos días. Referencias: líneas 5763–5765, 7413–7418 y 8047 en adelante.

La regla de identificación del último miércoles y su tratamiento cuando coincide con feriado debe cotejarse con el lineamiento institucional vigente y con la implementación completa de `esDiaReservadoRPA`; esta revisión no certifica todavía todos sus casos de borde.

### 2.8 JOS / PJOS

Se observa una validación de horario ordinario JOS que requiere término a las 13:15, inicio dentro de la jornada y fuera del receso. Un horario distinto requiere confirmación excepcional. Se detectan cruces entre una audiencia JOS y otros eventos del mismo día, con confirmación excepcional y revalidación de la firma de cruces dentro de la transacción.

La duración JOS se calcula como 30 minutos base más 30 minutos por cada interviniente adicional; el evaluador exige duración múltiplo de 30, mínimo 30 y máximo 255 minutos. Referencias: líneas 5763–5784, 5757–5762, 7466–7471, 7921–7947.

Debe cotejarse si la definición operativa de “interviniente adicional”, los límites y las excepciones coinciden exactamente con el procedimiento vigente. El código, por sí solo, no acredita esa definición.

### 2.9 Configuración y parámetros

La normalización acepta `maxAudienciasAlerta`, pero las validaciones examinadas usan `MAX_PAT_DIARIO` como constante de 17. Asimismo, aunque se normaliza `diasHabiles`, el evaluador de bloques usa una lista fija lunes-jueves. Esto significa que, al menos en los caminos examinados, esos parámetros configurables no gobiernan esas decisiones.

La configuración de bloques remotos se acepta cuando contiene seis elementos; esta revisión no valida el contenido de la configuración almacenada en Firebase ni si coincide con los valores predeterminados.

## 3. Hallazgos y nivel de atención

| ID | Nivel | Hallazgo estático | Consecuencia que debe verificarse |
|---|---|---|---|
| REG-01 | Alto | El guardado manual no muestra validación general de solapamiento entre audiencias ordinarias. | Posibilidad de registrar cruces ordinarios si no existe otra restricción efectiva. |
| REG-02 | Alto | El predictor y el guardado manual aplican conjuntos distintos de validaciones de jornada, feriados y bloque PAT. | Excepciones manuales no necesariamente equivalentes a las reglas del predictor. |
| REG-03 | Medio-alto | Jefatura es advertencia confirmable en el guardado manual, pero puede bloquear por completo un bloque en el predictor. | Diferencia de disponibilidad según el canal de programación. |
| REG-04 | Medio | `diasHabiles` se normaliza, pero el evaluador examinado fija lunes-jueves. | Cambiar la configuración podría no cambiar la disponibilidad real del predictor. |
| REG-05 | Medio | `maxAudienciasAlerta` se normaliza, pero el límite examinado utiliza la constante 17. | El parámetro podría no surtir efecto en las validaciones examinadas. |
| REG-06 | Medio | Controles de detención se excluyen de cupos PAT y se derivan a urgencias en el predictor. | Debe cotejarse con el procedimiento operativo de urgencias y sobreagendamiento. |
| REG-07 | Medio | Reglas RPA y JOS tienen excepciones administrativas y confirmaciones que dependen de rol/configuración. | Requiere contraste con autorizaciones y criterios realmente aplicados. |
| REG-08 | Medio | No se ha certificado la tabla de feriados ni todos los casos de borde de fechas RPA. | Posible diferencia de disponibilidad en fechas especiales. |

Los niveles expresan prioridad de revisión técnica, no una declaración de incumplimiento institucional ni una medición de incidentes en producción.

## 4. Cálculo de plazos procesales: observación separada

En `calcularFechaPlazo(baseISO, diasCorridos, trasladarAHabil)`, el parámetro `trasladarAHabil` no se utiliza en el cuerpo visible de la función. El resultado conserva la fecha corrida y declara `trasladada: false`, incluso si la fecha cae en sábado, domingo o feriado. La interfaz también contempla mensajes para fechas trasladadas, pero esta función, por sí sola, no realiza ese traslado. Referencias: líneas 7224–7245 y renderizado asociado de tarjetas de plazo.

Este punto requiere revisar las funciones que llaman a `calcularFechaPlazo` y la regla procesal aplicable a cada tipo de plazo antes de concluir que existe un error funcional. No debe cambiarse la lógica sin esa validación.

## 5. Límites de esta auditoría

- Se inspeccionó estáticamente el código de `main`; no se ejecutaron pruebas funcionales ni se reprodujeron operaciones en producción.
- No se leyeron registros reales de Firebase ni sus reglas de seguridad.
- No se verificó la matriz PAT institucional original ni sus anexos oficiales.
- No se certificaron feriados, calendario RPA, configuración remota ni las excepciones actualmente publicadas.
- Los comentarios del código no se consideran prueba suficiente de una regla institucional vigente.
- No se modificó `index.html`, Firebase, `main` ni el despliegue.

## 6. Validaciones operativas necesarias para cerrar la comparación

La revisión técnica debe cotejarse con la práctica institucional vigente, especialmente en estos puntos:

1. Si se permiten audiencias ordinarias simultáneas y cuáles son las excepciones.
2. Si el guardado manual puede apartarse de lunes-jueves, feriados o bloques PAT y quién autoriza esas excepciones.
3. Si un bloqueo de Jefatura impide todo el bloque, solo el tramo horario o constituye una advertencia.
4. Si los 17 cupos incluyen o excluyen controles de detención y cómo se registra el sobreagendamiento urgente.
5. Cuál es la regla exacta del día RPA cuando el último miércoles coincide con feriado u otra suspensión.
6. Cuáles son los parámetros vigentes para JOS/PJOS, duración, intervinientes y excepciones.
7. Qué regla de cómputo y traslado se aplica a cada tipo de plazo procesal.

Hasta contar con ese contraste, los hallazgos anteriores deben mantenerse como diferencias o riesgos técnicos pendientes de validación, no como instrucciones para alterar el sistema.
