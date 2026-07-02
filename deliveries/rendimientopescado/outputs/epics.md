# Épicas — Control de Rendimiento Pesquero

> Delivery: `rendimientopescado`  
> Fuente: `inbox/` (mvp-canvas, user-stories, requisitos, personas, evidence-map)  
> Alcance MVP: US-01 a US-06 · R-01 a R-05, R-09, R-10, R-11, R-12  
> Fuera de alcance: US-07, US-08, US-09 (fase 2 — bodega PT)

---

## Orden de prioridad (por valor, no por facilidad)

| Prioridad | Épica | Justificación |
|-----------|-------|---------------|
| 1 | E-01 · Recepción digital confiable | Sin entrada confiable de materia prima el rendimiento calculado sigue siendo incierto *(mvp-canvas, riesgo recepcion.md)*; desbloquea toda la cadena. |
| 2 | E-02 · Visibilidad de rendimiento en tiempo real | Núcleo del outcome: el jefe deja de enterarse horas después y puede intervenir **durante el turno** *(métrica de éxito: 3 turnos con acción correctiva)*. |
| 3 | E-03 · Alertas proactivas | Amplifica E-02: convierte consulta pasiva en señal que empuja corrección antes del cierre *(R-05, jefe-produccion.md)*. |
| 4 | E-04 · Reporte consolidado para gerencia | Cierra el ciclo con cifras exactas para stakeholders indirectos; valor alto pero posterior al loop operativo en turno *(R-09)*. |

---

## E-01 · Recepción digital confiable

**Valor (outcome):** La recepción deja de entregar estimados y puede demostrar diferencias con proveedores con datos exactos; la materia prima queda trazada por turno/día sin depender de papel.

**Origen:** R-01, R-02, R-03, R-12 · US-01, US-02, US-03 · `mvp:funcionalidades-minimas-1`, `mvp:funcionalidades-minimas-2`, `mvp:funcionalidades-minimas-6` · persona R.

**Prioridad:** 1

**Historias:** US-01, US-02, US-03

---

## E-02 · Visibilidad de rendimiento en tiempo real

**Valor (outcome):** El jefe de producción conoce el ratio lomo/materia prima **durante el turno** (no horas después) y puede decidir sobre calidad, línea o corte mientras aún es posible corregir.

**Origen:** R-04, R-10, R-11 · US-04 · US-10 (candidata — supuesto canvas) · `mvp:funcionalidades-minimas-3` · persona J. · `mvp:metrica-exito`

**Prioridad:** 2

**Historias:** US-10, US-04

> **Nota:** US-10 cubre el hueco del MVP: el panel (US-04) requiere “kilos de lomo reportados en línea” pero no existe user story dedicada; el canvas asume que supervisores registrarán en digital *(mvp:riesgos-supuestos)*.

---

## E-03 · Alertas proactivas

**Valor (outcome):** El jefe recibe señal visible cuando el rendimiento cae bajo umbral, sin esperar al cierre, habilitando acción correctiva documentada motivada por alerta *(métrica de éxito del piloto)*.

**Origen:** R-05 · US-05 · `mvp:funcionalidades-minimas-4` · persona J.

**Prioridad:** 3

**Historias:** US-05

---

## E-04 · Reporte consolidado para gerencia

**Valor (outcome):** Gerencia recibe cifras exactas de rendimiento por turno (materia prima, procesado, lomo) en lugar de estimados manuales.

**Origen:** R-09 · US-06 · `mvp:funcionalidades-minimas-5` · stakeholder Gerencia *(personas.md)*

**Prioridad:** 4

**Historias:** US-06

---

## Diagrama del backlog

```mermaid
flowchart TB
  classDef epic fill:#00897B,color:#fff,stroke:#00695C;
  classDef story fill:#00897B,color:#fff,stroke:#00695C;
  classDef refine fill:#7B1FA2,color:#fff,stroke:#4A148C;

  E01["E-01 · Recepción digital confiable"]:::epic
  E02["E-02 · Visibilidad rendimiento tiempo real"]:::epic
  E03["E-03 · Alertas proactivas"]:::epic
  E04["E-04 · Reporte consolidado gerencia"]:::epic

  US01["US-01 · Registro peso por caja"]:::story
  US02["US-02 · Total kg por turno/día"]:::story
  US03["US-03 · Diferencia peso proveedor"]:::story
  US10["US-10 · Registro lomo en línea"]:::refine
  US04["US-04 · Panel rendimiento tiempo real"]:::story
  US05["US-05 · Alerta umbral rendimiento"]:::story
  US06["US-06 · Reporte por turno"]:::story

  E01 --> US01
  E01 --> US02
  E01 --> US03
  E02 --> US10
  E02 --> US04
  E03 --> US05
  E04 --> US06

  US01 -.-> US02
  US01 -.-> US04
  US10 -.-> US04
  US04 -.-> US05
  US01 -.-> US06
  US10 -.-> US06
```

*Teal: épicas e historias trazadas al inbox · Morado: US-10 candidata con preguntas abiertas (supuesto del canvas, sin US de discovery).*
