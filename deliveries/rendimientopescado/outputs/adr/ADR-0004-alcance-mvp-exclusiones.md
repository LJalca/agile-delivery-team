# ADR-0004 · Exclusiones deliberadas del MVP (bodega PT, ERP, offline-first)

**Estado:** aceptado  
**Fecha:** 2026-06-20

## Contexto y fuerza

El **mvp-canvas** delimita el núcleo: rendimiento en turno conectando recepción y producción. Incluir flujos adyacentes diluiría el piloto. Fuerzas explícitas:

- **Fuera de alcance:** inventario bodega PT *(R-06, R-07, R-08)*, identificación de pallets, notificaciones producción→bodega — fase 2 *(bodega-producto-terminado.md, mvp:fuera-de-alcance)*.
- **Sin evidencia:** integración ERP, conciliación automática con proveedores *(mvp-canvas)*.
- **Riesgo aceptado:** bodega sigue con Excel en piloto; no bloquea métrica de éxito de 3 turnos con acción correctiva *(mvp:riesgos-supuestos)*.
- **Supuesto con conectividad:** hardware y red en planta *(recepcion.md)*; no hay requisito de operación sin red en entrevistas.

Las épicas priorizadas (E-01…E-04) cubren solo US-01…US-06 y US-10; US-07…US-09 quedan excluidas *(backlog.json mvp_scope)*.

## Decisión

**No construir en MVP:**

| Exclusión | Referencia | Motivo |
|-----------|------------|--------|
| Módulo bodega producto terminado | R-06, R-07, R-08, US-07…09, persona B. | Flujo distinto al ratio recepción→lomo *(mvp-canvas)* |
| Integración ERP | mvp:fuera-de-alcance | Sin requisito en entrevistas |
| Conciliación automática proveedores | mvp-canvas, recepcion.md (dolor manual) | Valor futuro; US-03 cubre registro de diferencia sin automatizar conciliación |
| Microservicios | — | Simplicidad piloto *(ADR-0001)* |
| Offline-first / sync conflict resolution | mvp:riesgos-supuestos (conectividad) | Complejidad desproporcionada; fallo de red = error claro y reintento |
| Push externo (SMS/email) para alertas | — | US-05 pide notificación **visible** en panel; canal extra no requerido |
| WebSockets como requisito | — | Polling suficiente para R-11 *(ADR-0003)* |

**Sí construir:** registro recepción, lomo en línea, panel, alerta en UI, reporte exportable PDF/Excel desde datos registrados *(R-09, US-06)*.

**Extensión futura (no diseñada ahora):** API estable de recepciones podría alimentar conciliación o ERP; esquema sin tablas PT evita deuda prematura.

## Alternativas consideradas

- **Incluir bodega PT en MVP** — rechazado: dolor real *(persona B.)* pero prioridad inferior y flujo independiente; canvas lo excluye explícitamente.
- **Offline-first en recepción** — rechazado: R-12 habla de entorno húmedo, no de ausencia de red; supone conectividad *(mvp:riesgos-supuestos)*; sync offline añadiría semanas sin fuerza en métrica de éxito.
- **ERP como fuente de turnos/proveedores** — rechazado: no hay evidencia; aumenta dependencia externa en piloto.

## Consecuencias

**Positivas:**

- Equipo enfocado en outcome “corregir durante el turno” *(mvp:metrica-exito)*.
- Menor superficie de prueba para 4 semanas de piloto.
- Arquitectura monolítica permanece coherente.

**Costos aceptados:**

- Persona B. y clientes mantienen dolores de stock *(bodega-producto-terminado.md)* hasta fase 2.
- Conciliación con proveedores sigue manual fuera del sistema (US-03 entrega datos, no workflow automático).
- Caída de red impide registro hasta restablecer conectividad — riesgo operativo a monitorear en piloto.
