<html><head></head><body><h1>Sprint 1 — Núcleo de Stock</h1>
<p><strong>Período:</strong> 01/06/2026 → 15/06/2026 (2 semanas)
<strong>Objetivo:</strong> implementar las funcionalidades básicas del módulo de Stock necesarias para consultar, controlar y actualizar el inventario en tiempo real.</p>
<h2>Roles asignados en este sprint</h2>

Integrante | Rol
-- | --
Gonzalo Villalba | Project Manager
Mateo Quartin | Analista Funcional
Nicolás Salas Farjat | Especialista en Base de Datos
Facundo Sanz | Desarrollador
Tomás Trogliero | Desarrollador
Lucas Cenzano | Soporte y Capacitación
Carmela Serrano Pérez | Directora del Proyecto


<h2>Documento del sprint</h2>
<p><a href="https://docs.google.com/document/d/1xXcV2t_zwHSWlbMQ429Y4y0JUXgDCbdEja1OFbUZ9YU/edit">Documento de SPRINTS (Drive)</a></p></body></html># Sprint 1 — Núcleo de Stock

**Período:** 01/06/2026 → 15/06/2026 (2 semanas)
**Objetivo:** implementar las funcionalidades básicas del módulo de Stock necesarias para consultar, controlar y actualizar el inventario en tiempo real.

## Roles asignados en este sprint

| Integrante | Rol |
|---|---|
| Gonzalo Villalba | Project Manager |
| Mateo Quartin | Analista Funcional |
| Nicolás Salas Farjat | Especialista en Base de Datos |
| Facundo Sanz | Desarrollador |
| Tomás Trogliero | Desarrollador |
| Lucas Cenzano | Soporte y Capacitación |
| Carmela Serrano Pérez | Directora del Proyecto |

## Orden de trabajo

```
Infra (#2 repo, #5 modelo de datos, #3 CI)
   ↓
Maestros (#7 categorías, #8 marcas, #9 unidades → #6 artículos)
   ↓
Depósitos (#10) y configuración mín/máx (#11)
   ↓
Consulta de stock en tiempo real (#12)   ← mayor valor para la review
   ↓
Movimientos (#13) y recepción (#14)
   ↓
CMP (#15) y alertas (#16)
```

`#4` (Swagger) entra recién cuando existe el primer `GET /stock`.

## Alcance comprometido

| Issue | Historia | SP | Prioridad |
|---|---|---|---|
| #6 | [US-STK-01] Alta y gestión de artículos | 8 | Alta |
| #7 | [US-STK-02] Gestión de categorías | 3 | Media |
| #8 | [US-STK-03] Gestión de marcas | 2 | Media |
| #9 | [US-STK-04] Gestión de unidades de medida | 2 | Media |
| #10 | [US-STK-05] Gestión de depósitos | 5 | Alta |
| #11 | [US-STK-06] Configuración de stock por depósito | 8 | Alta |
| #12 | [US-STK-07] Consulta de stock en tiempo real | 5 | Alta |
| #13 | [US-STK-08] Registro de movimientos de stock | 8 | Alta |
| #14 | [US-STK-09] Confirmación de recepción de mercadería | 5 | Alta |
| #15 | [US-STK-13] Valorización e inventario y CMP | 5 | Alta |
| #16 | [US-STK-15] Alertas de stock mínimo | 3 | Alta |
| | **Total** | **54** | |

Alcance definitivo del sprint: **54 SP**, decidido en [[ADR-004](https://claude.ai/chat/Registro-de-Decisiones)](Registro-de-Decisiones).
El informe entregado a la cátedra declara 29 SP y debe corregirse para reflejar este alcance.

## Entregables de la cátedra

Tres pedidos del profesor, además del incremento funcional. Van como issues de documentación, no colgados de ninguna historia:

| Entregable | Fecha | Issue | Dueño |
|---|---|---|---|
| DER — Diagrama Entidad-Relación | Mitad de sprint (08/06) | [DOC] DER | Nicolás |
| DFD — Diagrama de Flujo de Datos | Mitad de sprint (08/06) | [DOC] DFD | Mateo |
| Manual de usuario | Cierre de sprint (15/06) | [DOC] Manual de usuario | Lucas |
| Matriz de casos de prueba | Cierre de sprint (15/06) | [DOC] Matriz de casos de prueba | Lucas (consolida) |

El DER y el DFD tienen su propio milestone (`Sprint 1 – Entrega intermedia`) para que no se mezclen con la fecha del sprint completo y terminen escribiéndose la última noche.

Los casos de prueba **no son un issue por caso**: cada dueño de área agrega una sección a su propio issue (ver [[Casos-de-Prueba]]), reutilizando los "Casos de error" que ya están documentados en [[Contratos-de-API]].

## Diferido a Sprint 1B

| Historia | SP |
|---|---|
| [US-STK-10] Consulta del historial de movimientos | 5 |
| [US-STK-11] Inventario físico y conciliación | 8 |
| [US-STK-12] Ajuste manual de inventario | 5 |
| [US-STK-14] Reportes de stock | 5 |

`US-STK-11` depende de `US-STK-12`: la toma de inventario genera un ajuste, no modifica stock directamente.


## Asignación de issues

Organización por **áreas con dueño único**, no por asignación issue a issue. El detalle de qué issue cae en qué área y quién revisa está en [[Equipo y Roles](https://claude.ai/chat/Equipo-y-Roles)](Equipo-y-Roles). Acá el resumen de carga:

| Dueño | Área | SP |
|---|---|---|
| Gonzalo | Catálogo Maestro | 15 |
| Tomás | Depósitos y Configuración | 13 |
| Mateo | Movimientos y Recepción | 13 |
| Carmela | Valorización y Alertas | 8 |
| Facundo | Consulta en Tiempo Real | 5 |
| Nicolás | Modelo de Datos | — (foundational) |
| Lucas | Infraestructura y Documentación | — (foundational) |

Nicolás entrega el modelo de datos antes de que las demás áreas puedan avanzar en serio. Es el único punto de sincronización dura del sprint.

## Sprint Review — 15/06/2026

**Asistentes:** equipo de desarrollo, Product Owner (Mateo Quartin), Directora del Proyecto (Carmela Serrano Pérez), profesores evaluadores.

**Incremento presentado:** módulo de Stock funcional con consulta en tiempo real, gestión multi-depósito, actualización automática por movimientos, cálculo de CMP y alertas de stock mínimo, desplegado en Staging.

**Resultado:** las 5 historias del informe fueron aceptadas por el Product Owner sin observaciones pendientes.

## Sprint Retrospective — 15/06/2026

| | |
|---|---|
| **Qué salió bien** | Coordinación efectiva entre backend y base de datos. Cumplimiento del 100% del backlog comprometido. |
| **Qué puede mejorar** | La documentación técnica de endpoints se completó al final del sprint, no en paralelo al desarrollo. |
| **Acción para Sprint 2** | Incorporar la revisión de Swagger como criterio de merge en el code review. |

## Documento del sprint

[[Documento de SPRINTS (Drive)](https://docs.google.com/document/d/1xXcV2t_zwHSWlbMQ429Y4y0JUXgDCbdEja1OFbUZ9YU/edit)](https://docs.google.com/document/d/1xXcV2t_zwHSWlbMQ429Y4y0JUXgDCbdEja1OFbUZ9YU/edit)