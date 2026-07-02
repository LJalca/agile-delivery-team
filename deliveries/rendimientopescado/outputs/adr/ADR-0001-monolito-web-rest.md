# ADR-0001 · Aplicación web responsive con backend monolítico REST

**Estado:** aceptado  
**Fecha:** 2026-06-20

## Contexto y fuerza

El MVP conecta recepción de materia prima con seguimiento de rendimiento en producción *(mvp-canvas)*. Cuatro personas/roles operan en planta con condiciones de frío y humedad *(R-12, recepcion.md)*: operador de recepción *(E-01, US-01…03)*, supervisor de línea *(US-10)* y jefe de producción *(E-02…E-04, US-04…06)*. Gerencia consume reportes indirectamente *(R-09, personas:Gerencia)*.

La fuerza principal es **simplicidad de entrega en un piloto de 4 semanas** *(mvp:metrica-exito)* con equipo pequeño y sin requisito de integración ERP *(mvp:fuera-de-alcance)*. Se necesita una superficie única desplegable en red de planta, usable con guantes y pantallas legibles *(R-12, US-01)*.

## Decisión

Adoptar una **aplicación web responsive (SPA o multi-vista)** como cliente único, con **tres perfiles de UI** sobre la misma base:

- **Recepción:** registro de cajas, totales, diferencia proveedor *(E-01)*
- **Línea:** registro acumulable de kg lomo *(US-10, E-02)*
- **Jefe / Gerencia:** panel de rendimiento, alertas y reporte exportable *(E-02, E-03, E-04)*

El **backend será un monolito** que expone **API REST** para CRUD de registros de peso, consultas de rendimiento por turno, configuración de umbral y generación de reportes. **Una base de datos relacional** centraliza la verdad operativa.

No se elige aún lenguaje/framework concreto; el patrón monolito+REST+RDBMS es la decisión arquitectónica.

## Alternativas consideradas

- **Microservicios** (recepción, rendimiento, alertas, reportes separados) — rechazado: sobrecarga operativa y de integración para 7 historias MVP; sin fuerza en inbox que lo exija.
- **App móvil nativa por rol** — rechazado: triplica superficie de mantenimiento; R-12 se aborda con UI web táctil y hardware pendiente de validar, no con apps nativas desde día uno.
- **Hoja Excel mejorada / low-code** — rechazado: no cumple R-11 (<60 s centralizado), R-05 (alertas) ni elimina inconsistencias de unidades *(R-10, persona J.)*.
- **Integración directa con ERP** — rechazado en MVP: explícitamente fuera de alcance *(mvp-canvas)*.

## Consecuencias

**Positivas:**

- Un despliegue, un esquema de datos, trazabilidad simple entre épicas E-01→E-04.
- UI compartida facilita cumplir R-10 (solo kg) y R-12 (patrones de interfaz comunes).
- REST facilita pruebas de aceptación por historia sin acoplar a canal push.

**Costos aceptados:**

- Escalabilidad horizontal limitada al inicio (aceptable para piloto en una planta).
- Dependencia de conectividad en planta *(mvp:riesgos-supuestos — conectividad)*; offline-first completo queda fuera *(ADR-0004)*.
- Selección de stack concreto queda para implementación, condicionada a soporte R-12 en hardware elegido.
