<p>PostgreSQL, esquema normalizado en 3FN.</p>
<h2>Entidades</h2>
<pre><code>Categoria ──1:N──┐
Marca ──────1:N──┼──&gt; Articulo ──1:N──&gt; Stock &lt;──N:1── Deposito
UnidadMedida 1:N─┘         │              │
                           │              ├──1:N──&gt; Reserva
                           ├──1:N──&gt; Movimiento
                           └──1:N──&gt; ListaPrecio
</code></pre>
<h2>Tablas</h2>

Tabla | Rol | Notas
-- | -- | --
categoria | Maestro | No se elimina si tiene artículos asociados
marca | Maestro | Ídem
unidad_medida | Maestro | Incluye factores de conversión
articulo | Maestro | SKU único, código de barras único, atributos logísticos (peso, volumen, fraccionamiento)
deposito | Maestro | Casa Central, Depósito A, Depósito B. No se elimina con stock asociado
stock | Operativa | Tabla intermedia artículo × depósito. Contador persistido
configuracion_stock | Operativa | Mínimo y máximo por artículo/depósito
movimiento_stock | Operativa | INSERT-only. Ingreso, egreso, transferencia, ajuste, devolución
reserva | Operativa | Acopios y fideicomisos. Afecta disponible, no físico
lista_precio | Operativa | Márgenes por categoría y precios vigentes


<h2>Dos decisiones de diseño que no se negocian</h2>
<p><strong>1. <code>stock</code> se persiste, no se calcula al vuelo.</strong>
Consultar el disponible sumando todo el historial de movimientos sería demasiado lento para las consultas en tiempo real que hacen Ventas y E-commerce. La tabla <code>stock</code> es un contador que se actualiza con cada movimiento confirmado.</p>
<p><strong>2. <code>movimiento_stock</code> necesita dos campos de depósito.</strong>
<code>deposito_origen</code> y <code>deposito_destino</code>, no uno solo. Sin eso no se pueden representar transferencias.</p>
<h2>Requisitos técnicos</h2>
<ul>
<li>Índices compuestos sobre (<code>articulo_id</code>, <code>deposito_id</code>) para búsquedas multi-depósito</li>
<li>Transacciones ACID con bloqueo a nivel de registro para movimientos concurrentes sobre el mismo SKU</li>
<li><code>movimiento_stock</code> inmutable: sin UPDATE ni DELETE, ni siquiera para administradores</li>
<li>Tiempo de respuesta de la consulta de stock: <strong>&lt; 500 ms</strong> en condiciones normales</li>
</ul>
<h2>Migraciones</h2>
<p>Todas versionadas y aplicadas por el pipeline automatizado. Nunca se aplican cambios a mano en ningún entorno.</p></body></html>