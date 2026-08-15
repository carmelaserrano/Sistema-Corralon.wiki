
<p>Referencia rápida de endpoints. El detalle completo de cada uno (request, response, casos de error) vive en el cuerpo de su issue — acá está el mapa para no tener que abrir los 15 issues a buscar una ruta.</p>
<blockquote>
<p>Los tipos de dato (UUID, etc.) son un supuesto de trabajo hasta que Nicolás cierre el esquema en [[Modelo-de-Datos]]. Si el esquema cambia, esta página y los issues afectados se actualizan en el mismo PR.</p>
</blockquote>
<h2>Catálogo Maestro</h2>

Método | Ruta | Historia
-- | -- | --
POST/GET/PUT/PATCH | /api/articulos | US-STK-01
POST/GET/PUT/DELETE | /api/categorias | US-STK-02
POST/GET/PUT/DELETE | /api/marcas | US-STK-03
POST/GET/PUT | /api/unidades-medida | US-STK-04


<h2>Convenciones comunes a todos los endpoints</h2>
<ul>
<li>Prefijo <code>/api</code>, recursos en plural, JSON en request y response</li>
<li>Errores de validación → <code>400</code>, conflicto de negocio (duplicado, supera disponible, ya confirmado) → <code>409</code>, referencia inexistente → <code>404</code>, sin permiso → <code>403</code></li>
<li>Ninguna búsqueda vacía devuelve <code>404</code>: siempre <code>200</code> con <code>items: []</code></li>
<li>Toda acción que impacta <code>stock</code> pasa por <code>movimiento_stock</code> — ningún endpoint escribe la tabla <code>stock</code> directamente</li>
</ul>
<h2>Eventos internos</h2>
<p>No son endpoints, pero varias historias se disparan entre sí por evento y conviene tenerlos mapeados:</p>
<pre><code>movimiento confirmado ──&gt; invalida caché de consulta (US-STK-07)
recepcion confirmada  ──&gt; recalcula CMP (US-STK-13)
movimiento confirmado ──&gt; evalúa umbral mínimo → alerta (US-STK-15)
toma aprobada          ──&gt; genera ajuste (US-STK-12)
</code></pre></body></html>