# Registro de Decisiones (ADR)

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

## ADR-005 · Todos desarrollan; los roles son dedicación parcial

**Contexto:** la estructura del pliego declaraba solo dos desarrolladores (Facundo y Tomás) sobre siete integrantes. El Sprint 1 tiene 54 SP: repartidos entre dos personas son 27 SP por cabeza en dos semanas de cursada, inviable. Además, cinco integrantes sin commits son difíciles de sostener ante el factor "Equipo de Trabajo" del modelo de evaluación.

**Decisión:** los siete integrantes forman el equipo de desarrollo. Los roles pasan a ser dedicación parcial. Lucas Cenzano asume **Scrum Master y Product Owner** simultáneamente.

**Consecuencias:**
- La validación de criterios de aceptación queda en Mateo Quartin, no en el PO. Sin esa separación, el PO aprobaría su propia definición de alcance y el DoD perdería sentido.
- El informe del Sprint 1 registra a Mateo como Product Owner aceptando las historias en la Review. Hay que **actualizar ese documento** y dejar constancia del cambio de organización con su fecha, o queda un cambio de rol sin explicar.
- Gonzalo y Carmela toman historias de 2 y 3 SP: son ABMs acotados, apropiados para quien programa menos.
- Los roles del pliego se mantienen en la documentación formal; esta capa ágil se superpone, no los reemplaza.

**Fecha:** 2026-08-13 · **Decisión de:** Lucas Cenzano, a confirmar con Mateo Quartin y Gonzalo Villalba

---

## ADR-006 · Organización por áreas dentro de cada módulo, no por módulos completos en paralelo

**Contexto:** el equipo propuso que cada integrante fuera dueño de "un módulo". Los módulos del pliego se ejecutan en orden secuencial (Stock → Compras → Proveedores...), ya comunicado a la cátedra en el Documento de SPRINTS, y el Sprint 1 es en su totalidad el módulo Stock. Repartir módulos completos en paralelo desde ahora habría significado empezar Compras y Proveedores antes de tiempo, o dejar a la mitad del equipo sin trabajo durante el Sprint 1.

**Decisión:** se mantiene el orden secuencial entre módulos. Dentro de cada módulo se aplica la idea de dueño único a nivel de **área funcional**. Para el Sprint 1 (Stock), las siete áreas son: Infraestructura y Documentación, Modelo de Datos, Catálogo Maestro, Depósitos y Configuración, Consulta en Tiempo Real, Movimientos y Recepción, Valorización y Alertas. La misma lógica se repite dentro de Compras en el Sprint 2 y dentro de Proveedores en el Sprint 3.

**Consecuencias:**
- Se preserva la secuencia de sprints ya entregada a la cátedra; esta decisión no la modifica.
- Mateo Quartin pasa a ser dueño de un área (Movimientos y Recepción) además de validador funcional del resto. Su propia área la valida Lucas Cenzano, para no romper la regla de que nadie aprueba su propio trabajo.
- El modelo de datos (Nicolás) sigue siendo la única dependencia dura antes de que el resto pueda empezar.
- Riesgo de silos: cada área la conoce a fondo una sola persona. Se mitiga con revisor cruzado obligatorio por área y con que la tabla `stock`, compartida por todas las áreas, la mantiene únicamente Nicolás.

**Fecha:** 2026-08-13 · **Decisión de:** equipo completo

---

## ADR-007 · DER, DFD, manual y casos de prueba: cómo se organizan sin inflar el backlog

**Contexto:** la cátedra pidió tres entregables nuevos: DER y DFD a mitad de sprint, manual de usuario al cierre. Además, las historias necesitan casos de prueba formales, no solo criterios de aceptación. Crear un issue por cada caso de prueba (más de 60 issues) habría inflado el board sin agregar trazabilidad real.

**Decisión:**
- DER y DFD son issues de documentación propios, con un milestone nuevo (`Sprint 1 – Entrega intermedia`) separado del cierre del sprint, para que su fecha más temprana no se pierda de vista.
- El manual de usuario es un issue propio, pero se escribe de forma incremental: cada dueño de área redacta el capítulo de su pantalla al cerrar su historia, y Lucas consolida al final.
- Los casos de prueba viven **dentro** de cada issue de historia, como sección nueva, con ID `TC-STK-<historia>-<caso>`. Se consolidan en una página de wiki (`Casos-de-Prueba`) a cargo de Lucas.
- Los "Casos de error" ya documentados junto al contrato de API de cada historia se reutilizan como casos de prueba negativos — no se redactan de nuevo.

**Consecuencias:**
- El board no se infla con issues de un solo caso de prueba.
- El DER, en particular, no se puede dar por bueno hasta que se resuelva si se aplica la migración con los campos faltantes (código de barras, comprometido, configuración mín/máx, estado en movimientos, CMP). Queda como criterio explícito en #5.
- Mateo no suma carga nueva más allá del DFD, que le corresponde por su rol de Analista Funcional; la consolidación de casos de prueba y el manual quedan en Lucas.

**Fecha:** 2026-08-15 · **Decisión de:** equipo completo

---

## Plantilla para nuevos ADR

```markdown
## ADR-00N · Título en una línea

**Contexto:** qué situación obliga a decidir.

**Decisión:** qué se resolvió, en presente.

**Consecuencias:** qué se gana, qué se pierde, qué queda condicionado.

**Fecha:** AAAA-MM-DD · **Participantes:** ...
```