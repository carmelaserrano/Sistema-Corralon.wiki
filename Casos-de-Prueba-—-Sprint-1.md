<p>Matriz consolidada. Se llena a medida que cada historia cierra — ver [[Convenciones-de-GitHub]] y el issue <em>Matriz de casos de prueba</em> para el proceso completo.</p>
<h2>Convención</h2>
<ul>
<li>ID: <code>TC-STK-&lt;número de historia, dos dígitos&gt;-&lt;número de caso&gt;</code> → ej. <code>TC-STK-01-01</code></li>
<li>Un caso de prueba por cada criterio de aceptación (camino feliz) + los casos de error ya documentados en [[Contratos-de-API]]</li>
<li>Estados: <code>Pendiente</code> → <code>Pasó</code> / <code>Falló</code></li>
<li>Quien valida es siempre Mateo, salvo en Movimientos y Recepción (área propia), donde valida Lucas</li>
</ul>
<h2>Plantilla por historia</h2>
<pre><code class="language-markdown">| ID | Precondición | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|
| TC-STK-XX-01 | ... | ... | ... | Pendiente |
</code></pre>
<h2>Estado de la matriz</h2>

Historia | Issue | Casos cargados | Casos validados
-- | -- | -- | --
US-STK-01 Alta de artículos | #6 | 0 | 0
US-STK-02 Categorías | #7 | 0 | 0
US-STK-03 Marcas | #8 | 0 | 0
US-STK-04 Unidades de medida | #9 | 0 | 0
US-STK-05 Depósitos | #10 | 0 | 0
US-STK-06 Configuración mín/máx | #11 | 0 | 0
US-STK-07 Consulta en tiempo real | #12 | 0 | 0
US-STK-08 Movimientos | #13 | 0 | 0
US-STK-09 Recepción | #15 | 0 | 0
US-STK-13 Valorización y CMP | #16 | 0 | 0
US-STK-15 Alertas de stock mínimo | #17 | 0 | 0


<blockquote>
<p>Lucas actualiza esta tabla copiando cada matriz cerrada desde su issue. Antes de la Sprint Review, exportar como CSV para la entrega a la cátedra.</p>
</blockquote>
<h2>Por qué la mitad ya está escrita</h2>
<p>Los "Casos de error" que se agregaron a cada issue junto con el contrato de API (ver [[Contratos-de-API]]) son, en la práctica, los casos de prueba negativos: cada código <code>400</code>/<code>409</code>/<code>404</code> documentado es un caso de prueba con precondición y resultado esperado ya definidos. Convertirlos a la tabla de arriba es transcribir, no inventar de cero. Lo que falta redactar es el camino feliz de cada criterio de aceptación.</p></body></html>