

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

## Plantilla para nuevos ADR

```markdown
## ADR-00N · Título en una línea

**Contexto:** qué situación obliga a decidir.

**Decisión:** qué se resolvió, en presente.

**Consecuencias:** qué se gana, qué se pierde, qué queda condicionado.

**Fecha:** AAAA-MM-DD · **Participantes:** ...
```