# Arquitectura — Control de Rendimiento Pesquero

> Delivery: `rendimientopescado`  
> Fecha: 2026-06-20  
> Fuentes: `inbox/` · épicas E-01…E-04 · historias US-01…US-06, US-10

---

## Propósito arquitectónico

Sostener el **outcome del MVP**: que el jefe de producción conozca el ratio lomo/materia prima **durante el turno** y pueda actuar antes del cierre *(mvp-canvas, persona J., R-04)*. La forma más simple que cumple esto es una **aplicación web responsive** usada en recepción, línea y panel del jefe, respaldada por un **backend monolítico** con persistencia relacional y cálculo de rendimiento en servidor.

No se diseña infraestructura de producción ni stack concreto de lenguaje hasta validar el piloto; las decisiones registradas en ADR fijan **patrones** (monolito, REST, RDBMS, recálculo en servidor) trazables a requisitos.

---

## Vista de componentes

```mermaid
flowchart TB
  classDef client fill:#00897B,color:#fff,stroke:#00695C;
  classDef core fill:#00897B,color:#fff,stroke:#00695C;
  classDef deferred fill:#7B1FA2,color:#fff,stroke:#4A148C;

  subgraph clientes["Clientes web (responsive · R-12)"]
    UI_REC["UI Recepción<br/>US-01, US-02, US-03 · E-01"]:::client
    UI_LIN["UI Línea / Supervisor<br/>US-10 · E-02"]:::client
    UI_JEF["UI Panel Jefe<br/>US-04, US-05 · E-02, E-03"]:::client
    UI_REP["UI Reporte<br/>US-06 · E-04"]:::client
  end

  subgraph backend["Backend monolítico (ADR-0001)"]
    API["API REST<br/>registros · consultas · export"]:::core
    DOM["Dominio rendimiento<br/>ratio turno · alertas · R-10"]:::core
    EXP["Generador reportes<br/>PDF / Excel · R-09"]:::core
  end

  DB[("Base de datos relacional<br/>turnos · recepciones · pesos · alertas<br/>ADR-0002")]:::core

  UI_REC --> API
  UI_LIN --> API
  UI_JEF --> API
  UI_REP --> API

  API --> DOM
  API --> EXP
  DOM --> DB
  EXP --> DB

  FASE2["Fuera MVP: bodega PT, ERP, offline-first<br/>US-07…09 · R-06…08 · ADR-0004"]:::deferred
```

*Teal: componentes del MVP · Morado: capacidades explícitamente diferidas.*

---

## Flujo de datos principal

```mermaid
sequenceDiagram
  participant R as Operador recepción
  participant S as Supervisor línea
  participant API as API monolítica
  participant DOM as Motor rendimiento
  participant J as Jefe producción

  R->>API: POST peso caja (US-01, R-01)
  API->>DOM: Recalcular kg MP del turno
  S->>API: POST kg lomo (US-10, R-04)
  API->>DOM: Recalcular ratio + evaluar umbral (R-05)
  Note over DOM: Disponible en <60 s (R-11, ADR-0003)
  J->>API: GET panel rendimiento (US-04)
  API-->>J: ratio, totales kg, última actualización
  alt ratio < umbral
    DOM-->>J: alerta visible (US-05)
  end
```

---

## Modelo conceptual (resumen)

Detalle en **ADR-0002**. Entidades trazadas al inbox:

| Entidad | Rol | Origen |
|---------|-----|--------|
| **Turno** | Agrupa recepciones y registros de lomo por ventana operativa | R-02, US-02, US-04 |
| **Recepción** | Evento de descarga; peso declarado proveedor vs. medido (R-03) | R-01, R-03, US-01, US-03 |
| **CajaRecepción** | Peso por caja en kg (R-10) | R-01, US-01 |
| **RegistroLomo** | Avances acumulables de kg lomo en turno (R-10, R-11) | US-10, R-04 |
| **ConfiguraciónAlerta** | Umbral configurable de rendimiento | R-05, US-05 |
| **AlertaTurno** | Señal cuando ratio cae bajo umbral | R-05, US-05, mvp:metrica-exito |
| **ReporteTurno** | Vista/export consolidada por turno cerrado | R-09, US-06 |

**Unidad única:** todos los pesos en kilogramos; validación en API y persistencia *(R-10)*.

**Cálculo de rendimiento:** `kg_lomo_turno / kg_materia_prima_turno` *(R-04, US-04)*, recalculado en servidor tras cada registro de peso *(ADR-0003)*.

---

## Mapeo épicas → capacidades técnicas

| Épica | Capacidad | Componentes |
|-------|-----------|-------------|
| E-01 | Registro digital recepción, totales, diferencia proveedor | UI Recepción, API, tablas Recepción/Caja |
| E-02 | Panel ratio en tiempo real, registro lomo en línea | UI Línea, UI Panel Jefe, Motor rendimiento |
| E-03 | Alerta por umbral | Motor rendimiento, UI Panel Jefe (notificación visible) |
| E-04 | Reporte exportable para gerencia | Generador reportes, UI Reporte |

---

## Requisitos no funcionales — cómo se sostienen

| Requisito | Enfoque arquitectónico |
|-----------|------------------------|
| **R-10** (solo kg) | Tipo/unidad fija en modelo y validación API; UI sin selector de unidades |
| **R-11** (<60 s) | Recálculo síncrono al persistir registro + panel con auto-refresh ≤30 s *(ADR-0003)* |
| **R-12** (frío/humedad, guantes) | UI web responsive con targets táctiles amplios; hardware pendiente *(open question)* |

---

## Decisiones registradas (ADRs)

| ADR | Decisión |
|-----|----------|
| [ADR-0001](adr/ADR-0001-monolito-web-rest.md) | Aplicación web responsive + backend monolítico REST |
| [ADR-0002](adr/ADR-0002-modelo-datos-turnos-pesos.md) | Modelo relacional turnos · recepciones · pesos · alertas |
| [ADR-0003](adr/ADR-0003-tiempo-real-alertas-servidor.md) | Recálculo en servidor + polling corto para cumplir R-11 y alertas |
| [ADR-0004](adr/ADR-0004-alcance-mvp-exclusiones.md) | Exclusiones MVP: bodega PT, ERP, offline-first completo |

---

## Lo que deliberadamente NO hacemos en MVP

Ver **ADR-0004**. Resumen:

- Inventario bodega PT *(R-06, R-07, R-08 · US-07…09 · mvp:fuera-de-alcance)*
- Integración ERP o conciliación automática con proveedores *(mvp-canvas)*
- Microservicios, colas dedicadas, WebSockets complejos, offline-first completo
- Identificación física de pallets ni notificaciones producción→bodega *(fase 2)*

---

## Preguntas abiertas (no decididas como hecho)

Registradas en `backlog.json` · `stories.md`; **no** tienen ADR aceptado:

1. **Hardware R-12:** ¿qué dispositivo resistirá frío/humedad en recepción y línea? *(recepcion.md, R-12)*
2. **Disciplina operativa:** ¿está validado que supervisores registrarán lomo con la misma disciplina que hoy el Excel? *(mvp:riesgos-supuestos, jefe-produccion.md)*
3. **Dispositivo supervisores:** tablet, PC de planta o estación fija — sin evidencia en entrevistas *(backlog open_questions_delivery)*
4. **Kilos procesados en reporte:** R-09/US-06 mencionan “kilos procesados” además de materia prima y lomo; no hay historia de registro dedicada en el MVP. Pendiente definir si se derivan de otra fuente o se agrega registro en fase posterior *(R-09, US-06)*.

---

## Justificación de valor y simplicidad

1. **Un solo despliegue** (monolito + una BD) minimiza operación en planta piloto y acelera las épicas E-01→E-04 sin coordinación entre servicios.
2. **Web responsive** cubre recepción, línea y jefe con una base de UI *(R-12)* sin apps nativas múltiples.
3. **Cálculo centralizado** garantiza un único ratio por turno, coherente con R-10 y evita inconsistencias de la hoja Excel *(persona J., hoja-calculo-inconsistente)*.
4. **Polling corto** cumple R-11 (<60 s) sin infraestructura push; suficiente para consulta activa y alertas visibles en panel *(US-04, US-05)*.
5. **Exclusiones explícitas** protegen el outcome del piloto: rendimiento en turno antes que bodega o ERP *(mvp-canvas)*.
