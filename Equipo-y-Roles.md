
<p>Organización vigente a partir del <strong>13/08/2026</strong> (<a href="https://claude.ai/chat/Registro-de-Decisiones">ADR-005</a>).</p>
<p>Principio de fondo: <strong>los siete integrantes desarrollan.</strong> Los roles son dedicación parcial, no puestos exclusivos. Con dos desarrolladores no se sostienen 54 SP en dos semanas; con seis, sí.</p>
<h2>Integrantes</h2>

Integrante | DNI | Rol ágil | Área en Sprint 1
-- | -- | -- | --
Lucas Cenzano | 44661963 | Scrum Master + Product Owner | Infraestructura y Documentación
Mateo Quartin | 44864086 | Validador funcional (excepto su propia área) | Movimientos y Recepción
Gonzalo Villalba | 44444859 | Facilitador de métricas | Catálogo Maestro
Nicolás Salas Farjat | 44494144 | Especialista en BD | Modelo de Datos
Facundo Sanz | 45972002 | Equipo de desarrollo | Consulta en Tiempo Real
Tomás Trogliero | 45261365 | Equipo de desarrollo | Depósitos y Configuración
Carmela Serrano Pérez | 45774284 | Stakeholder en reviews | Valorización y Alertas


<p>Con siete personas y cursada de por medio, el daily sincrónico no funciona. Async escrito, y una sincrónica semanal.</p></body></html># Equipo y Roles

Organización vigente a partir del **13/08/2026** ([[ADR-005](https://claude.ai/chat/Registro-de-Decisiones)](Registro-de-Decisiones)).

Principio de fondo: **los siete integrantes desarrollan.** Los roles son dedicación parcial, no puestos exclusivos. Con dos desarrolladores no se sostienen 54 SP en dos semanas; con seis, sí.

## Integrantes

| Integrante | DNI | Rol ágil | Área en Sprint 1 |
|---|---|---|---|
| Lucas Cenzano | 44661963 | Scrum Master + Product Owner | Infraestructura y Documentación |
| Mateo Quartin | 44864086 | Validador funcional (excepto su propia área) | Movimientos y Recepción |
| Gonzalo Villalba | 44444859 | Facilitador de métricas | Catálogo Maestro |
| Nicolás Salas Farjat | 44494144 | Especialista en BD | Modelo de Datos |
| Facundo Sanz | 45972002 | Equipo de desarrollo | Consulta en Tiempo Real |
| Tomás Trogliero | 45261365 | Equipo de desarrollo | Depósitos y Configuración |
| Carmela Serrano Pérez | 45774284 | Stakeholder en reviews | Valorización y Alertas |

## Áreas del módulo Stock (Sprint 1)

Acuerdo del equipo (13/08/2026): dentro de cada módulo, **una persona es dueña de un área de punta a punta** (BD si aplica, backend, frontend). El módulo sigue siendo uno solo por sprint — Stock en el Sprint 1 — la novedad es cómo se reparte el trabajo *adentro* de ese módulo. Ver [[ADR-006](https://claude.ai/chat/Registro-de-Decisiones)](Registro-de-Decisiones).

| Área | Dueño | Issues | SP | Revisor cruzado |
|---|---|---|---|---|
| Infraestructura y Documentación | Lucas | #2, #3, #4 | — | Nicolás |
| Modelo de Datos | Nicolás | #5 | — | Facundo |
| Catálogo Maestro | Gonzalo | #6, #7, #8, #9 | 15 | Mateo |
| Depósitos y Configuración | Tomás | #10, #11 | 13 | Nicolás |
| Consulta en Tiempo Real | Facundo | #12 | 5 | Tomás |
| Movimientos y Recepción | Mateo | #13, #14 | 13 | Facundo |
| Valorización y Alertas | Carmela | #15, #16 | 8 | Nicolás |

**Por qué quedaron agrupadas así:**
- *Catálogo Maestro* junta artículos con sus tres maestros (categoría, marca, unidad) porque `US-STK-01` depende de que los otros tres existan — separarlos entre dos dueños solo generaría bloqueos cruzados el primer día.
- *Consulta en Tiempo Real* queda sola pese a ser la de menos SP: es la más sensible técnicamente (índices, caché, <500 ms) y conviene en manos de un desarrollador de perfil más técnico.
- *Valorización y Alertas* junta CMP con las alertas de mínimo porque ambas son consecuencias de un movimiento confirmado, no operaciones que el usuario dispara directamente.

**Dependencia obligatoria:** nadie arranca su área hasta que Nicolás entregue el modelo de datos. Es br anterior al reparto, no cambia con esta decisión.

**Excepción de validación:** Mateo es el validador funcional del resto de las áreas, pero no puede validarse a sí mismo. Su área (Movimientos y Recepción) la valida Lucas antes de cerrar esos issues.

## Qué hace cada rol

## Qué hace cada rol en la práctica

**Scrum Master + Product Owner (Lucas)**
Prioriza el backlog y define qué entra en cada sprint. Facilita planning, daily y retro. Mantiene el board y la wiki. Desbloquea al equipo.

> **Salvaguarda:** el PO **no valida sus propias historias**. La verificación de criterios de aceptación queda en Mateo. Es lo que evita que juntar los dos roles debilite el DoD.

**Validador funcional (Mateo)**
Redacta y afina criterios de aceptación. Aprueba o rechaza cada historia antes de cerrarla. Revisor obligatorio en los PRs de lógica de negocio. Es la única firma que cierra un issue.

**Facilitador de métricas (Gonzalo)**
Carga y mantiene Estimate, Iteration y Milestone en el Project. Saca el burndown y la velocidad al cierre de cada sprint. Lleva el registro de riesgos. Además toma historias de desarrollo.

**Stakeholder (Carmela)**
Representa al comitente en las Sprint Reviews: mira el incremento con ojos de Corralón Norte, no de desarrolladora. Interlocutora con la cátedra. Además toma historias de desarrollo.

**Equipo de desarrollo (los siete)**
Cualquiera toma cualquier issue de su capa. Nadie es dueño exclusivo de un archivo.

## Reglas de convivencia

1. **Todos commitean.** La cátedra evalúa el Equipo de Trabajo como factor propio; un integrante sin commits es difícil de defender en la exposición.
2. **Ningún PR se aprueba a sí mismo.** Siempre revisa otra persona.
3. **Máximo 3 issues en `In progress`** para todo el equipo. Si está lleno, se ayuda a cerrar antes de abrir.
4. **Quien toma un issue lo mueve en el board.** El board no lo actualiza el PM por los demás.
5. **Bloqueo mayor a 24 h se avisa.** No se espera al daily.

## Ceremonias

| Ceremonia | Cuándo | Duración | Quiénes |
|---|---|---|---|
| Sprint Planning | Primer día del sprint | 1 h | Todos |
| Daily (async por chat) | Diario | — | Todos: qué hice, qué sigo, qué me bloquea |
| Sprint Review | Último día | 1 h | Todos + cátedra |
| Retrospectiva | Último día, post-review | 30 min | Todos |

Con siete personas y cursada de por medio, el daily sincrónico no funciona. Async escrito, y una sincrónica semanal.