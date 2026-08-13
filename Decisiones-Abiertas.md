<p>Cuestiones sin resolver que están generando inconsistencias en la documentación. <strong>Cada una necesita un dueño y una fecha.</strong> Cuando se cierra, se mueve al <a href="https://claude.ai/chat/Registro-de-Decisiones">Registro de Decisiones</a>.</p>
<hr>
<h2>D-001 · Numeración duplicada de historias de usuario</h2>
<p><strong>Problema:</strong> el informe del sprint y la planilla usan los mismos IDs para historias distintas.</p>

ID | Según el informe del Sprint 1 | Según la planilla
-- | -- | --
US-STK-01 | Consulta de stock en tiempo real | Alta de artículos
US-STK-02 | Gestión de stock multi-depósito | Gestión de categorías


<p><strong>Impacto:</strong> trazabilidad rota entre GitHub, el backlog y la documentación entregada a la cátedra.</p>
<p><strong>Propuesta:</strong> adoptar la numeración de la planilla (tiene criterios de aceptación redactados) y corregir el informe.</p>
<p><strong>Dueño:</strong> Mateo Quartin (Analista Funcional) · <strong>Estado:</strong> abierta</p>
<hr>
<h2>D-002 · Velocidad comprometida vs. alcance real</h2>
<p><strong>Problema:</strong> el informe declara 29 SP de velocidad; la planilla asigna las 14 historias de Stock (74 SP) al Sprint 1; el alcance cargado en GitHub son 54 SP.</p>
<p><strong>Opciones:</strong></p>
<ul>
<li><strong>A</strong> — GitHub refleja el informe: dejar en Sprint 1 solo las 5 historias del informe y mover los maestros a un <code>Sprint 0 – Maestros</code></li>
<li><strong>B</strong> — Mantener los 54 SP y corregir la velocidad declarada en el informe</li>
</ul>
<p><strong>Dueño:</strong> Gonzalo Villalba (PM) · <strong>Estado:</strong> abierta</p>
<hr>
<h2>D-003 · Totales del backlog inconsistentes</h2>
<p><strong>Problema:</strong> la planilla suma 120 US / 606 SP; el Product Backlog v2 (docx) declara 104 US / 548 SP.</p>
<p><strong>Impacto:</strong> los porcentajes por épica del documento entregado no cierran con el backlog real.</p>
<p><strong>Dueño:</strong> Mateo Quartin · <strong>Estado:</strong> abierta</p>
<hr>
<h2>D-004 · Dónde vive el cálculo del costo medio ponderado</h2>
<p><strong>Problema:</strong> el pliego especifica el CMP en Compras (<code>RF-CMP-02</code>) y en Stock (<code>RF-STK-05</code>). La cátedra lo marcó como inconsistencia crítica: dos módulos reclaman la misma función sin fuente de verdad definida.</p>
<p><strong>Decisión provisoria:</strong> implementado como issue de Stock (#15), disparado por el evento de recepción de Compras.</p>
<p><strong>Dueño:</strong> Nicolás Salas Farjat · <strong>Estado:</strong> provisoria, falta formalizar como ADR</p>
<hr>
<h2>D-005 · Alcance del módulo Personal</h2>
<p><strong>Problema:</strong> la sección 2.4 del pliego declara fuera de alcance la liquidación de sueldos, el control de presentismo y la gestión de licencias, pero el Módulo Personal (E17) las incluye como requisitos de prioridad Alta.</p>
<p><strong>Dueño:</strong> Carmela Serrano Pérez · <strong>Estado:</strong> abierta</p>
<hr>
<h2>D-006 · Ubicación del módulo Seguridad en el cronograma</h2>
<p><strong>Problema:</strong> la planilla marca las 6 historias de Seguridad (29 SP) como "Entrega 1", pero el informe del Sprint 1 no las incluye.</p>
<p><strong>Dueño:</strong> Gonzalo Villalba · <strong>Estado:</strong> abierta</p>
<hr>
<h2>D-007 · Duplicación de alertas de stock mínimo</h2>
<p><strong>Problema:</strong> las alertas están descritas en tres lugares del pliego (Módulo 15, <code>RF-BI-06</code> y <code>RF-BI-07</code>) sin jerarquía entre el enfoque reactivo y el predictivo.</p>
<p><strong>Dueño:</strong> Mateo Quartin · <strong>Estado:</strong> abierta</p></body></html># Decisiones Abiertas

Cuestiones sin resolver que están generando inconsistencias en la documentación. **Cada una necesita un dueño y una fecha.** Cuando se cierra, se mueve al [[Registro de Decisiones](https://claude.ai/chat/Registro-de-Decisiones)](Registro-de-Decisiones).

---

## D-001 · Numeración duplicada de historias de usuario

**Problema:** el informe del sprint y la planilla usan los mismos IDs para historias distintas.

| ID | Según el informe del Sprint 1 | Según la planilla |
|---|---|---|
| `US-STK-01` | Consulta de stock en tiempo real | Alta de artículos |
| `US-STK-02` | Gestión de stock multi-depósito | Gestión de categorías |

**Impacto:** trazabilidad rota entre GitHub, el backlog y la documentación entregada a la cátedra.

**Propuesta:** adoptar la numeración de la planilla (tiene criterios de aceptación redactados) y corregir el informe.

**Dueño:** Mateo Quartin (Analista Funcional) · **Estado:** abierta

---

## D-002 · Velocidad comprometida vs. alcance real

**Problema:** el informe declara 29 SP de velocidad; la planilla asigna las 14 historias de Stock (74 SP) al Sprint 1; el alcance cargado en GitHub son 54 SP.

**Opciones:**
- **A** — GitHub refleja el informe: dejar en Sprint 1 solo las 5 historias del informe y mover los maestros a un `Sprint 0 – Maestros`
- **B** — Mantener los 54 SP y corregir la velocidad declarada en el informe

**Dueño:** Gonzalo Villalba (PM) · **Estado:** abierta

---

## D-003 · Totales del backlog inconsistentes

**Problema:** la planilla suma 120 US / 606 SP; el Product Backlog v2 (docx) declara 104 US / 548 SP.

**Impacto:** los porcentajes por épica del documento entregado no cierran con el backlog real.

**Dueño:** Mateo Quartin · **Estado:** abierta

---

## D-004 · Dónde vive el cálculo del costo medio ponderado

**Problema:** el pliego especifica el CMP en Compras (`RF-CMP-02`) y en Stock (`RF-STK-05`). La cátedra lo marcó como inconsistencia crítica: dos módulos reclaman la misma función sin fuente de verdad definida.

**Decisión provisoria:** implementado como issue de Stock (#15), disparado por el evento de recepción de Compras.

**Dueño:** Nicolás Salas Farjat · **Estado:** provisoria, falta formalizar como ADR

---

## D-005 · Alcance del módulo Personal

**Problema:** la sección 2.4 del pliego declara fuera de alcance la liquidación de sueldos, el control de presentismo y la gestión de licencias, pero el Módulo Personal (E17) las incluye como requisitos de prioridad Alta.

**Dueño:** Carmela Serrano Pérez · **Estado:** abierta

---

## D-006 · Ubicación del módulo Seguridad en el cronograma

**Problema:** la planilla marca las 6 historias de Seguridad (29 SP) como "Entrega 1", pero el informe del Sprint 1 no las incluye.

**Dueño:** Gonzalo Villalba · **Estado:** abierta

---

## D-007 · Duplicación de alertas de stock mínimo

**Problema:** las alertas están descritas en tres lugares del pliego (Módulo 15, `RF-BI-06` y `RF-BI-07`) sin jerarquía entre el enfoque reactivo y el predictivo.

**Dueño:** Mateo Quartin · **Estado:** abierta