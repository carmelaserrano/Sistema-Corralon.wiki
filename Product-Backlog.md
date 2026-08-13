<h2>⚠️ Antes de usar esta página</h2>
<p>Existen <strong>dos versiones del backlog que no coinciden</strong>. Hasta que se resuelva la <a href="https://claude.ai/chat/Decisiones-Abiertas">decisión D-001</a>, la fuente de verdad para crear issues es la <strong>planilla</strong> (tiene criterios de aceptación redactados).</p>

Fuente | Total US | Total SP | Uso
-- | -- | -- | --
Planilla HISTORIAS DE USUARIO | 120 | 606 | Fuente para issues
Product Backlog v2 (docx) | 104 | 548 | Entregable a la cátedra


<h2>Trazabilidad</h2>
<p>Cada issue de GitHub debe enlazar hacia atrás: <strong>Issue → US → RF del pliego</strong>. El título del issue lleva el ID de la US entre corchetes, y el cuerpo cita el RF correspondiente.</p></body></html># Product Backlog

## ⚠️ Antes de usar esta página

Existen **dos versiones del backlog que no coinciden**. Hasta que se resuelva la [[decisión D-001](https://claude.ai/chat/Decisiones-Abiertas)](Decisiones-Abiertas), la fuente de verdad para crear issues es la **planilla** (tiene criterios de aceptación redactados).

| Fuente | Total US | Total SP | Uso |
|---|---|---|---|
| [[Planilla HISTORIAS DE USUARIO](https://docs.google.com/spreadsheets/d/1sZlALgua3AOPKL19f5GCh9-eoCKW2pFhN-kv53i588I/edit)](https://docs.google.com/spreadsheets/d/1sZlALgua3AOPKL19f5GCh9-eoCKW2pFhN-kv53i588I/edit) | 120 | 606 | **Fuente para issues** |
| [[Product Backlog v2 (docx)](https://drive.google.com/file/d/1-GifDuMNMhbLuCFfVwaKcBTG-uPn-ynd/view)](https://drive.google.com/file/d/1-GifDuMNMhbLuCFfVwaKcBTG-uPn-ynd/view) | 104 | 548 | Entregable a la cátedra |

## Resumen por épica (planilla)

| Épica | Módulo | US | SP |
|---|---|---|---|
| E14 | Stock (incluye Productos) | 14 | 74 |
| E07 | Compras | 12 | 63 |
| E13 | Proveedores | 9 | 42 |
| E05 | Tesorería | 7 | 37 |
| E20 | Contable | 7 | 37 |
| E02 | Ventas | 7 | 33 |
| E03 | Impuestos | 7 | 32 |
| E10 | Analítica / BI | 5 | 31 |
| E01 | Seguridad | 6 | 29 |
| E06 | Finanzas | 5 | 29 |
| E15 | Integraciones | 4 | 29 |
| E09 | E-commerce | 5 | 27 |
| E08 | Logística | 5 | 24 |
| E12 | Clientes | 6 | 24 |
| E17 | Personal | 5 | 24 |
| E04 | Acopio | 3 | 18 |
| E16 | Fideicomiso | 4 | 18 |
| E19 | Configuración | 4 | 18 |
| E18 | Reportes | 5 | 17 |
| **Total** | **19 módulos** | **120** | **606** |

## Convenciones

| Elemento | Formato | Ejemplo |
|---|---|---|
| Épica | `E##` | `E14` |
| Historia de usuario | `US-MOD-##` | `US-STK-07` |
| Requisito funcional (pliego) | `RF-MOD-##` | `RF-STK-01` |
| Story points | Fibonacci | 1, 2, 3, 5, 8, 13 |
| Prioridad | Alta / Media / Baja | Alta = crítico, va al MVP |

## Trazabilidad

Cada issue de GitHub debe enlazar hacia atrás: **Issue → US → RF del pliego**. El título del issue lleva el ID de la US entre corchetes, y el cuerpo cita el RF correspondiente.