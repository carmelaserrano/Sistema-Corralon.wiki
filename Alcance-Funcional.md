<p>El sistema se organiza en <strong>19 módulos</strong> (20 épicas en el backlog, con E11 Productos absorbida por E14 Stock a partir de la versión 2).</p>
<h2>Orden de implementación</h2>
<p>El pliego prioriza el núcleo operativo del negocio. Los módulos de los primeros sprints son:</p>
<p><strong>Stock → Compras → Proveedores → Tesorería → Ventas</strong></p>
<p>Luego se completa el resto de la solución integral.</p>
<h2>Mapa de módulos</h2>

Épica | Módulo | Prioridad de implementación
-- | -- | --
E14 | Stock (incluye Productos) | Sprint 1
E07 | Compras | Sprint 2
E13 | Proveedores | Sprint 3
E05 | Tesorería | Posterior
E02 | Ventas | Posterior
E01 | Seguridad | A definir (ver decisión abierta)
E03 | Impuestos (AFIP) | Posterior
E04 | Acopio | Posterior
E06 | Finanzas | Posterior
E08 | Logística | Posterior
E09 | E-commerce | Posterior
E10 | Analítica / BI | Posterior
E12 | Clientes | Posterior
E15 | Integraciones | Posterior
E16 | Fideicomiso | Posterior
E17 | Personal | Posterior
E18 | Reportes | Posterior
E19 | Configuración | Posterior
E20 | Contable | Posterior


<h2>Contexto operativo</h2>
<ul>
<li><strong>Depósitos:</strong> Casa Central, Depósito A, Depósito B</li>
<li><strong>Volumen estimado:</strong> ~30 usuarios, ~500 transacciones diarias</li>
<li><strong>Sistema legacy:</strong> base DBF, con migración de datos y período de coexistencia</li>
<li><strong>Base de datos:</strong> PostgreSQL, esquema normalizado en 3FN</li>
</ul>
<h2>Fuera de alcance</h2>
<p>Según la sección 2.4 del pliego: liquidación de sueldos, control de presentismo y gestión de licencias.</p>
<blockquote>
<p>⚠️ El Módulo Personal (E17) incluye esas mismas funciones como requisitos de prioridad Alta. Es una contradicción señalada por la cátedra y <strong>está sin resolver</strong>. Ver <a href="https://claude.ai/chat/Decisiones-Abiertas">Decisiones Abiertas</a>.</p>
</blockquote>
<h2>Documento completo</h2>
<p><a href="https://drive.google.com/file/d/11d5YuUn_jyKazcxvgqjpSlYpWHjud0Lp/view">Alcance Funcional del Sistema (Drive)</a> · <a href="https://drive.google.com/file/d/1iCeGWXlDUTcTGfravWQxGVKiJK9wiMcV/view">Pliego de Condiciones Técnicas (Drive)</a></p></body></html># Alcance Funcional

El sistema se organiza en **19 módulos** (20 épicas en el backlog, con E11 Productos absorbida por E14 Stock a partir de la versión 2).

## Orden de implementación

El pliego prioriza el núcleo operativo del negocio. Los módulos de los primeros sprints son:

**Stock → Compras → Proveedores → Tesorería → Ventas**

Luego se completa el resto de la solución integral.

## Mapa de módulos

| Épica | Módulo | Prioridad de implementación |
|---|---|---|
| E14 | **Stock** (incluye Productos) | Sprint 1 |
| E07 | **Compras** | Sprint 2 |
| E13 | **Proveedores** | Sprint 3 |
| E05 | Tesorería | Posterior |
| E02 | Ventas | Posterior |
| E01 | Seguridad | A definir ([[ver decisión abierta](https://claude.ai/chat/Decisiones-Abiertas)](Decisiones-Abiertas)) |
| E03 | Impuestos (AFIP) | Posterior |
| E04 | Acopio | Posterior |
| E06 | Finanzas | Posterior |
| E08 | Logística | Posterior |
| E09 | E-commerce | Posterior |
| E10 | Analítica / BI | Posterior |
| E12 | Clientes | Posterior |
| E15 | Integraciones | Posterior |
| E16 | Fideicomiso | Posterior |
| E17 | Personal | Posterior |
| E18 | Reportes | Posterior |
| E19 | Configuración | Posterior |
| E20 | Contable | Posterior |

## Contexto operativo

- **Depósitos:** Casa Central, Depósito A, Depósito B
- **Volumen estimado:** ~30 usuarios, ~500 transacciones diarias
- **Sistema legacy:** base DBF, con migración de datos y período de coexistencia
- **Base de datos:** PostgreSQL, esquema normalizado en 3FN

## Fuera de alcance

Según la sección 2.4 del pliego: liquidación de sueldos, control de presentismo y gestión de licencias.

> ⚠️ El Módulo Personal (E17) incluye esas mismas funciones como requisitos de prioridad Alta. Es una contradicción señalada por la cátedra y **está sin resolver**. Ver [[Decisiones Abiertas](https://claude.ai/chat/Decisiones-Abiertas)](Decisiones-Abiertas).

## Documento completo

[[Alcance Funcional del Sistema (Drive)](https://drive.google.com/file/d/11d5YuUn_jyKazcxvgqjpSlYpWHjud0Lp/view)](https://drive.google.com/file/d/11d5YuUn_jyKazcxvgqjpSlYpWHjud0Lp/view) · [[Pliego de Condiciones Técnicas (Drive)](https://drive.google.com/file/d/1iCeGWXlDUTcTGfravWQxGVKiJK9wiMcV/view)](https://drive.google.com/file/d/1iCeGWXlDUTcTGfravWQxGVKiJK9wiMcV/view)