
Decisiones técnicas y de producto ya tomadas. Cada una queda registrada para que nadie la vuelva a discutir sin contexto nuevo.

Formato: **contexto → decisión → consecuencias**.

---

## ADR-001 · La tabla `stock` se persiste, no se calcula

**Contexto:** el stock disponible podría derivarse sumando el historial completo de `movimiento_stock`.

**Decisión:** `stock` es una tabla contador propia, actualizada con cada movimiento confirmado.

**Consecuencias:** consultas en tiempo real por debajo de 500 ms para Ventas y E-commerce. A cambio, hay que garantizar consistencia entre el contador y el historial mediante transacciones ACID, y prever un job de reconciliación.

---

## ADR-002 · `movimiento_stock` es inmutable

**Contexto:** el pliego exige trazabilidad total y logs que ningún usuario pueda alterar.

**Decisión:** la tabla es INSERT-only. Sin UPDATE ni DELETE, tampoco para administradores. Las correcciones se hacen con movimientos de ajuste.

**Consecuencias:** auditoría garantizada. Los errores no se borran, se compensan.

---

## ADR-003 · La toma de inventario no ajusta stock directamente

**Contexto:** el conteo físico podría impactar el inventario de forma inmediata.

**Decisión:** la toma compara teórico vs. real, calcula diferencias y requiere aprobación explícita. Recién entonces genera un movimiento de ajuste.

**Consecuencias:** `US-STK-11` depende de `US-STK-12`. Ningún conteo modifica el inventario sin autorización.

---

## ADR-004 · El alcance del Sprint 1 son 54 story points

**Contexto:** existían tres cifras distintas para el mismo sprint. El informe entregado a la cátedra declaraba 29 SP con las 5 historias funcionales; la planilla asignaba las 14 historias de Stock (74 SP) a la Entrega 1; los issues cargados en GitHub sumaban 54 SP.

**Decisión:** el alcance del Sprint 1 son **54 SP**, correspondientes a los issues #6 a #16. Las cuatro historias restantes de Stock (historial, inventario físico, ajuste manual y reportes, 23 SP) quedan en el milestone `Sprint 1B – Control de inventario`.

El criterio es que los maestros del catálogo y la gestión de depósitos son prerrequisito técnico de las 5 historias funcionales del informe: no se puede consultar stock en tiempo real sin artículos ni depósitos cargados. Contarlos como trabajo del sprint refleja el esfuerzo real.

**Consecuencias:**
- El *Documento de SPRINTS* debe actualizarse: la tabla de resultado pasa de 29 a 54 SP y suma las historias de maestros.
- La velocidad de referencia para planificar el Sprint 2 es **54 SP**, no 29. Planificar Compras con la cifra vieja subestimaría la capacidad del equipo a la mitad.
- La planilla mantiene las 14 historias como "Sprint 1"; hay que corregir el campo Sprint de las cuatro diferidas a `1B`.

**Fecha:** 2026-08-13 · **Decisión de:** Gonzalo Villalba (PM)

---

## Plantilla para nuevos ADR

```markdown
## ADR-00N · Título en una línea

**Contexto:** qué situación obliga a decidir.

**Decisión:** qué se resolvió, en presente.

**Consecuencias:** qué se gana, qué se pierde, qué queda condicionado.

**Fecha:** AAAA-MM-DD · **Participantes:** ...
```