# ADR-0002 · Modelo de datos relacional centrado en turnos y registros de peso

**Estado:** aceptado  
**Fecha:** 2026-06-20

## Contexto y fuerza

El valor del MVP depende de **cadena recepción → rendimiento** con cifras exactas *(mvp-canvas)*. Los requisitos exigen:

- Peso por caja con fecha, turno y número de caja *(R-01, US-01)*
- Totales por turno y día *(R-02, US-02)*
- Diferencia peso proveedor vs. interno por recepción *(R-03, US-03)*
- Ratio lomo/materia prima en turno *(R-04, US-04)*
- Registros de lomo acumulables sin sobrescribir *(US-10)*
- Unidad única kilogramos *(R-10)*
- Reporte consolidado por turno *(R-09, US-06)*

Sin modelo coherente, persiste el riesgo de “rendimiento incierto por entrada no confiable” *(mvp-canvas, recepcion.md)* y las inconsistencias de la hoja Excel *(jefe-produccion.md)*.

## Decisión

Persistir en **base de datos relacional** (normalizada, transaccional) con estas entidades núcleo:

| Tabla / agregado | Campos clave (conceptuales) | Trazabilidad |
|------------------|----------------------------|--------------|
| **Turno** | id, fecha, nombre/código turno, estado (abierto/cerrado) | R-02, US-02, US-04 |
| **Recepción** | id, turno_id, proveedor, peso_declarado_kg, peso_medido_total_kg, diferencia_kg (calculada), timestamp | R-01, R-03, US-01, US-03 |
| **CajaRecepción** | id, recepcion_id, numero_caja, peso_kg, timestamp | R-01, US-01 |
| **RegistroLomo** | id, turno_id, kg_lomo, timestamp, supervisor (referencia) | US-10, R-04, R-10 |
| **RendimientoTurno** | turno_id, kg_materia_prima, kg_lomo, ratio, calculado_en | R-04, US-04 — materializado o vista |
| **ConfiguracionAlerta** | umbral_ratio, activo, actualizado_por | R-05, US-05 |
| **AlertaTurno** | id, turno_id, ratio_en_disparo, umbral, disparada_en, registro_origen_id | R-05, US-05 |

**Reglas de dominio:**

1. `peso_medido_total_kg` de recepción = suma de `CajaRecepción.peso_kg` *(R-02)*; `diferencia_kg = peso_medido_total_kg - peso_declarado_kg` *(R-03)*.
2. `kg_materia_prima` del turno = suma de pesos medidos de recepciones del turno.
3. `kg_lomo` del turno = suma de todos los `RegistroLomo.kg_lomo` del turno *(US-10: acumular, no sobrescribir)*.
4. `ratio = kg_lomo / kg_materia_prima` cuando kg_materia_prima > 0 *(R-04)*.
5. Todos los campos de peso son `DECIMAL` en kg; API rechaza otras unidades *(R-10)*.

**Reporte turno (US-06, R-09):** consulta agregada sobre turno cerrado desde estas tablas; export PDF/Excel desde la misma fuente.

## Alternativas consideradas

- **Document store (NoSQL) por recepción** — rechazado: relaciones turno↔recepción↔cajas y agregaciones por turno/día son naturales en SQL; reporte R-09 requiere joins predecibles.
- **Un solo registro de lomo por turno (sobrescribir)** — rechazado: contradice US-10 (varios avances en el turno).
- **Excel como fuente de verdad** — rechazado: origen del dolor actual *(hoja-calculo-inconsistente)*.
- **Modelo con inventario PT y pallets** — rechazado en MVP: R-06…R-08 fuera de alcance *(ADR-0004)*.

## Consecuencias

**Positivas:**

- Trazabilidad auditable recepción→ratio→alerta→reporte.
- Totales por turno/día son consultas deterministas *(US-02)*.
- Historial de diferencias por proveedor recuperable *(US-03)*.

**Costos aceptados:**

- Gestión explícita de turnos (apertura/cierre) necesaria para US-06 “turno cerrado”.
- “Kilos procesados” en R-09 no tienen entidad de registro dedicada en historias MVP — queda **open question** en `architecture.md` hasta definición operativa.
- Migraciones de esquema acopladas al monolito *(coherente con ADR-0001)*.
