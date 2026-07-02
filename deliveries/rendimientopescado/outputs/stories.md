# Historias refinadas — Control de Rendimiento Pesquero

> Delivery: `rendimientopescado`  
> Refinadas: 2026-06-20 · Gate DoR/INVEST: aprobado  
> Fuente: `backlog.json` · trazabilidad al `inbox/`

---

## E-01 · Recepción digital confiable

### US-01 · Registro digital de peso por caja   ·   épica E-01   ·   5 pts

**Como** operador de recepción de materia prima, **quiero** registrar digitalmente el peso de cada caja al descargar el camión, **para** eliminar la planilla de papel y evitar pérdida o deterioro de los datos.

Criterios de aceptación (Gherkin):
- Dado un camión en descarga, cuando ingreso el peso de una caja en el sistema, entonces el registro queda guardado con fecha, turno y número de caja sin depender de papel.
- Dado que el entorno es húmedo y frío, cuando uso la pantalla de recepción, entonces puedo completar el registro con interfaz legible y usable en planta pesquera.

Origen: US-01, R-01, R-12

---

### US-02 · Total de kilos por turno y día   ·   épica E-01   ·   3 pts

**Como** operador de recepción de materia prima, **quiero** ver el total de kilos ingresados por día y por turno al cerrar la recepción, **para** dejar de entregar estimados al jefe de producción.

Criterios de aceptación (Gherkin):
- Dado que he registrado todas las cajas de una recepción, cuando consulto el resumen del turno, entonces veo el total exacto en kilogramos, no un aproximado.
- Dado un día con varias recepciones, cuando consulto el acumulado del día, entonces veo la suma de kilos de todas las recepciones registradas.

Origen: US-02, R-02 · Depende de: US-01

---

### US-03 · Diferencia peso proveedor vs. interno   ·   épica E-01   ·   3 pts

**Como** operador de recepción de materia prima, **quiero** registrar la diferencia entre el peso declarado por el proveedor y el peso medido internamente en cada recepción, **para** poder demostrar discrepancias con datos, no con suposiciones.

Criterios de aceptación (Gherkin):
- Dado una recepción con peso declarado por el proveedor, cuando ingreso el total medido internamente, entonces el sistema calcula y muestra la diferencia en kilogramos.
- Dado una recepción con diferencia registrada, cuando consulto el historial, entonces puedo recuperar el detalle por proveedor y fecha.

Origen: US-03, R-03 · Depende de: US-01

---

## E-02 · Visibilidad de rendimiento en tiempo real

### US-10 · Registro de lomo en línea   ·   épica E-02   ·   5 pts

**Como** supervisor de turno, **quiero** registrar digitalmente los kilos de lomo limpio producidos en línea durante el turno, **para** que el jefe de producción pueda calcular el rendimiento en tiempo real sin esperar al cierre ni depender de la hoja Excel inconsistente.

Criterios de aceptación (Gherkin):
- Dado un turno en curso, cuando el supervisor registra kilos de lomo limpio en el sistema, entonces el registro queda asociado al turno y fecha con unidad exclusiva en kilogramos (R-10).
- Dado un registro de lomo en línea, cuando el jefe consulta el panel, entonces esos kilos están disponibles para el cálculo de rendimiento en menos de 60 segundos (R-11).
- Dado el entorno de planta pesquera (frío/humedad), cuando uso la pantalla de registro en línea, entonces puedo completar el registro con interfaz legible y usable en planta (R-12).
- Dado un turno en curso con varios avances de producción, cuando registro lomo en más de un momento del turno, entonces cada registro se acumula en el total del turno sin sobrescribir registros anteriores.

Origen: mvp:riesgos-supuestos, US-04, R-04, R-10, R-11, personas:supervisores-de-turno

> **Nota de refinamiento:** Las preguntas sobre dispositivo específico y validación operativa del supuesto de disciplina quedaron en `open_questions_delivery` del backlog — no bloquean la DoR de esta historia porque los criterios son verificables con R-10/R-11/R-12.

---

### US-04 · Panel de rendimiento en tiempo real   ·   épica E-02   ·   5 pts

**Como** jefe de producción, **quiero** consultar el rendimiento del turno (kilos de lomo limpio / kilos de materia prima) en tiempo real, **para** tomar decisiones sobre calidad, línea o corte antes del cierre de turno.

Criterios de aceptación (Gherkin):
- Dado kilos de materia prima registrados en recepción y kilos de lomo reportados en línea, cuando consulto el panel de rendimiento, entonces veo el ratio actualizado en menos de 60 segundos desde el último registro.
- Dado un turno en curso, cuando abro el panel, entonces todos los pesos se muestran únicamente en kilogramos, sin mezcla de unidades.

Origen: US-04, R-04, R-10, R-11, mvp:funcionalidades-minimas-3 · Depende de: US-01, US-10

---

## E-03 · Alertas proactivas

### US-05 · Alerta por umbral de rendimiento   ·   épica E-03   ·   3 pts

**Como** jefe de producción, **quiero** recibir una alerta cuando el rendimiento cae por debajo de un umbral configurable, **para** corregir calidad de pescado, línea o corte antes de que sea tarde.

Criterios de aceptación (Gherkin):
- Dado un umbral de rendimiento configurado, cuando el ratio acumulado del turno cae por debajo de ese umbral, entonces recibo una notificación visible sin esperar al cierre de turno.
- Dado que recibo la alerta, cuando reviso el panel, entonces veo el rendimiento acumulado y la hora del último registro que disparó la caída.

Origen: US-05, R-05, mvp:funcionalidades-minimas-4, mvp:metrica-exito · Depende de: US-04

---

## E-04 · Reporte consolidado para gerencia

### US-06 · Reporte de rendimiento por turno   ·   épica E-04   ·   3 pts

**Como** jefe de producción, **quiero** generar un reporte de rendimiento por turno con kilos de materia prima, kilos procesados y kilos de lomo obtenidos, **para** presentar cifras exactas a gerencia.

Criterios de aceptación (Gherkin):
- Dado un turno cerrado con registros completos, cuando genero el reporte, entonces incluye kilos ingresados, kilos de lomo y rendimiento porcentual en una sola vista.
- Dado el reporte generado, cuando lo exporto, entonces los datos provienen de los registros digitales del turno, no de estimados manuales.

Origen: US-06, R-09, mvp:funcionalidades-minimas-5 · Depende de: US-01, US-10

---

## Resumen

| Historia | Épica | Pts | Prioridad | Estado DoR |
|----------|-------|-----|-----------|------------|
| US-01 | E-01 | 5 | 1 | Lista |
| US-02 | E-01 | 3 | 2 | Lista |
| US-03 | E-01 | 3 | 3 | Lista |
| US-10 | E-02 | 5 | 4 | Lista |
| US-04 | E-02 | 5 | 5 | Lista |
| US-05 | E-03 | 3 | 6 | Lista |
| US-06 | E-04 | 3 | 7 | Lista |

**Total:** 7 historias · **27 puntos**

### Preguntas abiertas a nivel delivery (no bloquean DoR por historia)

1. ¿Qué hardware específico soportará frío/humedad en recepción y línea (R-12)?
2. ¿El supuesto de disciplina de registro de lomo por supervisores está validado operativamente?
3. ¿Qué dispositivo usarán los supervisores en línea (tablet, PC de planta, estación fija)? — no hay evidencia en entrevistas; MVP asume pantalla usable en planta (R-12).
