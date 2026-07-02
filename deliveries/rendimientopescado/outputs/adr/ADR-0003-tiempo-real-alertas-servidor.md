# ADR-0003 · Recálculo en servidor y polling corto para tiempo real y alertas

**Estado:** aceptado  
**Fecha:** 2026-06-20

## Contexto y fuerza

**R-11** exige que datos de recepción y línea estén disponibles para consulta en **menos de 60 segundos** desde el registro *(jefe-produccion.md)*. **R-04 / US-04** piden panel de rendimiento “en tiempo real” durante el turno. **R-05 / US-05** exige notificación **visible** cuando el ratio cae bajo umbral configurable, sin esperar cierre de turno — habilitando acción correctiva documentada en el piloto *(mvp:metrica-exito)*.

Hoy el dolor es retraso de **horas** *(persona J., rendimiento-sin-dato-tiempo-real)*. La arquitectura debe cerrar esa brecha con el mínimo mecanismo posible, sin asumir infraestructura push no evidenciada en planta.

## Decisión

Implementar **tiempo casi real** con dos piezas en el monolito:

### 1. Recálculo síncrono al escribir

Tras persistir `CajaRecepción` o `RegistroLomo`:

1. Recalcular agregados del turno (`kg_materia_prima`, `kg_lomo`, `ratio`) en la misma transacción o inmediatamente después.
2. Evaluar umbral de `ConfiguracionAlerta`; si `ratio < umbral`, crear o actualizar `AlertaTurno` *(R-05)*.
3. Responder API con totales actualizados.

Así, cualquier lectura posterior refleja el último estado sin batch nocturno.

### 2. Polling corto en panel del jefe

La UI del jefe *(US-04, US-05)* consulta `GET /turnos/{id}/rendimiento` cada **30 segundos** (configurable ≤45 s) mientras el panel está abierto. Combina con recálculo al escribir garantiza **<60 s** incluso si el registro lo hizo otro rol *(R-11)*.

**Alertas visibles:** el panel muestra banner/badge persistente cuando existe `AlertaTurno` activa para el turno; incluye ratio acumulado y timestamp del registro que disparó la caída *(US-05)*. No se asume SMS, email ni push móvil — no hay requisito en inbox.

**Registro en línea:** tras POST de lomo, la UI de supervisor puede mostrar confirmación inmediata; el jefe no depende de WebSocket.

## Alternativas consideradas

- **WebSockets / SSE dedicados** — rechazado en MVP: añade capa de conexiones persistentes y reconexión en planta; R-11 se cumple con polling ≤30 s + recálculo al escribir.
- **Cola de eventos + worker asíncrono** — rechazado: latencia adicional y operación extra; volumen de registros por turno es bajo (cajas + avances lomo).
- **Cálculo solo en cliente** — rechazado: riesgo de ratios divergentes y violación de R-10; contradice necesidad de fuente única frente a Excel inconsistente.
- **Batch cada N minutos** — rechazado: no cumple R-11 ni outcome de corrección durante el turno.

## Consecuencias

**Positivas:**

- Cumplimiento verificable de R-11 (<60 s) con implementación simple.
- Alertas derivadas del mismo motor de ratio — coherencia con US-04/US-05.
- Sin dependencia de broker de mensajes en piloto.

**Costos aceptados:**

- Tráfico HTTP periódico en panel abierto (bajo para un jefe por turno).
- Latencia percibida hasta 30 s en el peor caso de polling (dentro de R-11).
- Si conectividad cae, registros en recepción/línea fallan hasta recuperar red — offline-first no incluido *(ADR-0004)*.
