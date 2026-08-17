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
US-STK-01 Alta de artículos | #6 | 6 | 0
US-STK-02 Categorías | #7 | 5 | 0
US-STK-03 Marcas | #8 | 5 | 0
US-STK-04 Unidades de medida | #9 | 5 | 0
US-STK-05 Depósitos | #10 | 6 | 0
US-STK-06 Configuración mín/máx | #11 | 7 | 0
US-STK-07 Consulta en tiempo real | #12 | 7 | 0
US-STK-08 Movimientos | #13 | 7 | 0
US-STK-09 Recepción | #15 | 5 | 0
US-STK-13 Valorización y CMP | #16 | 6 | 0
US-STK-15 Alertas de stock mínimo | #17 | 5 | 0


<blockquote>
<p>Lucas actualiza esta tabla copiando cada matriz cerrada desde su issue. Antes de la Sprint Review, exportar como CSV para la entrega a la cátedra.</p>
</blockquote>
<h2>Por qué la mitad ya está escrita</h2>
<p>Los "Casos de error" que se agregaron a cada issue junto con el contrato de API (ver [[Contratos-de-API]]) son, en la práctica, los casos de prueba negativos: cada código <code>400</code>/<code>409</code>/<code>404</code> documentado es un caso de prueba con precondición y resultado esperado ya definidos. Convertirlos a la tabla de arriba es transcribir, no inventar de cero. Lo que falta redactar es el camino feliz de cada criterio de aceptación.</p></body></html>

---

## Detalle de casos por historia

Consolidado generado a partir del contenido de cada issue (fuente de verdad). Mismos casos que figuran en `## Casos de prueba` dentro de cada issue, sin modificaciones.

## US-STK-01 — Alta y gestión de artículos (#6)

| ID | Precondición | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|
| TC-STK-01-01 | Usuario autenticado con permisos de gestión de artículos; existen una categoría, una marca y una unidad de medida activas. | 1. Ingresar al módulo Artículos.<br>2. Seleccionar "Nuevo artículo".<br>3. Completar nombre, categoría, marca y unidad de medida (todas existentes y activas) y un código de barras no utilizado.<br>4. Presionar "Guardar". | El artículo se crea con un ID único generado por el sistema, queda con estado Activo por defecto, y sus datos (categoría, marca, unidad de medida, código de barras) se guardan tal como se ingresaron. | Pendiente |
| TC-STK-01-02 | Existe un artículo con estado Activo. | 1. Ingresar a la ficha del artículo.<br>2. Cambiar su estado a Inactivo (PATCH estado).<br>3. Guardar el cambio. | El artículo queda con estado Inactivo y ese cambio se refleja en su ficha y en el listado. | Pendiente |
| TC-STK-01-03 | Usuario en el formulario de alta de artículo, con categoría, marca, unidad de medida y código de barras completos. | 1. Dejar el campo Nombre vacío.<br>2. Presionar "Guardar". | El sistema rechaza la operación (400) e informa que el nombre es obligatorio; el artículo no se crea. | Pendiente |
| TC-STK-01-04 | Usuario en el formulario de alta de artículo, con el nombre completado. | 1. Dejar sin seleccionar la categoría (o, en pruebas equivalentes, la marca o la unidad de medida).<br>2. Presionar "Guardar". | El sistema rechaza la operación (400) e informa que el campo es obligatorio; el artículo no se crea. | Pendiente |
| TC-STK-01-05 | Ya existe un artículo con código de barras "7791234567890". | 1. Completar el formulario de alta de un artículo nuevo con datos válidos.<br>2. Ingresar el mismo código de barras "7791234567890".<br>3. Presionar "Guardar". | El sistema rechaza la operación (409) e informa que el código de barras ya existe en otro artículo; el artículo no se crea. | Pendiente |
| TC-STK-01-06 | Existe una categoría, marca o unidad de medida inactiva (o se dispone de un ID inexistente para alguna de ellas). | 1. Completar el formulario de alta de artículo referenciando esa categoría/marca/unidad de medida inactiva o inexistente.<br>2. Presionar "Guardar". | El sistema rechaza la operación (422) e informa que la referencia no existe o está inactiva; el artículo no se crea. | Pendiente |

## US-STK-02 — Gestión de categorías (#7)

| ID | Precondición | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|
| TC-STK-02-01 | Usuario autenticado; no existe una categoría con el nombre a utilizar. | 1. Ingresar al módulo Categorías.<br>2. Seleccionar "Nueva categoría".<br>3. Completar un nombre válido y no utilizado.<br>4. Guardar. | La categoría se crea correctamente y aparece en el listado. | Pendiente |
| TC-STK-02-02 | Existe una categoría sin artículos asociados. | 1. Seleccionar la categoría.<br>2. Elegir "Eliminar".<br>3. Confirmar la eliminación. | La categoría se elimina correctamente y deja de aparecer en el listado. | Pendiente |
| TC-STK-02-03 | Usuario en el formulario de alta de categoría. | 1. Dejar el campo Nombre vacío.<br>2. Guardar. | El sistema rechaza la operación (400) e informa que el nombre es obligatorio. | Pendiente |
| TC-STK-02-04 | Ya existe una categoría con un nombre determinado. | 1. Intentar crear una nueva categoría usando ese mismo nombre.<br>2. Guardar. | El sistema rechaza la operación (409) e informa que el nombre ya existe. | Pendiente |
| TC-STK-02-05 | Existe una categoría con al menos un artículo asociado. | 1. Seleccionar la categoría.<br>2. Intentar eliminarla. | El sistema rechaza la eliminación (409), informa cuántos artículos la usan, y la categoría no se borra. | Pendiente |

## US-STK-03 — Gestión de marcas (#8)

| ID | Precondición | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|
| TC-STK-03-01 | Usuario autenticado; no existe una marca con el nombre a utilizar. | 1. Ingresar al módulo Marcas.<br>2. Seleccionar "Nueva marca".<br>3. Completar un nombre válido y no utilizado.<br>4. Guardar. | La marca se crea correctamente y aparece en el listado. | Pendiente |
| TC-STK-03-02 | Existe una marca sin artículos asociados. | 1. Seleccionar la marca.<br>2. Elegir "Eliminar".<br>3. Confirmar la eliminación. | La marca se elimina correctamente y deja de aparecer en el listado. | Pendiente |
| TC-STK-03-03 | Usuario en el formulario de alta de marca. | 1. Dejar el campo Nombre vacío.<br>2. Guardar. | El sistema rechaza la operación (400) e informa que el nombre es obligatorio. | Pendiente |
| TC-STK-03-04 | Ya existe una marca con un nombre determinado. | 1. Intentar crear una nueva marca usando ese mismo nombre.<br>2. Guardar. | El sistema rechaza la operación (409) e informa que el nombre ya existe. | Pendiente |
| TC-STK-03-05 | Existe una marca con al menos un artículo asociado. | 1. Seleccionar la marca.<br>2. Intentar eliminarla. | El sistema rechaza la eliminación (409), informa cuántos artículos la usan, y la marca no se borra. | Pendiente |

## US-STK-04 — Gestión de unidades de medida (#9)

| ID | Precondición | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|
| TC-STK-04-01 | Usuario autenticado; no existe una unidad de medida con el nombre a utilizar. | 1. Ingresar al módulo Unidades de medida.<br>2. Seleccionar "Nueva unidad".<br>3. Completar un nombre no utilizado y un factor de conversión mayor a 0 (opcionalmente referenciando una unidad base existente).<br>4. Guardar. | La unidad se crea correctamente y queda registrado su nombre y su factor de conversión. | Pendiente |
| TC-STK-04-02 | Existe una unidad de medida marcada como inactiva. [Ambigüedad: el issue no especifica un endpoint ni un código de estado concreto para este rechazo — ver observaciones.] | 1. Ingresar a una pantalla donde se selecciona una unidad de medida (por ejemplo, alta de artículo o definición de unidad base de otra unidad).<br>2. Buscar la unidad inactiva entre las opciones disponibles. | La unidad inactiva no aparece disponible para selección; solo pueden seleccionarse unidades activas. | Pendiente |
| TC-STK-04-03 | Ya existe una unidad de medida con un nombre determinado. | 1. Intentar crear una nueva unidad usando ese mismo nombre.<br>2. Guardar. | El sistema rechaza la operación (409) e informa que el nombre ya existe. | Pendiente |
| TC-STK-04-04 | Usuario en el formulario de alta de unidad de medida. | 1. Completar el formulario con un factor_conversion igual o menor a 0.<br>2. Guardar. | El sistema rechaza la operación (400) e informa que el factor de conversión debe ser mayor a 0. | Pendiente |
| TC-STK-04-05 | Usuario en el formulario de alta de unidad de medida. | 1. Completar el formulario referenciando un unidad_base_id que no existe.<br>2. Guardar. | El sistema rechaza la operación (422) e informa que la unidad base referenciada no existe. | Pendiente |

**Observaciones:**
- AC "Sólo pueden seleccionarse unidades activas": el issue no define el endpoint/código de estado exacto para el rechazo de una unidad inactiva. TC-STK-04-02 queda redactado al mejor nivel de detalle disponible; señalar al equipo para precisar antes de ejecutar.

## US-STK-05 — Gestión de depósitos (#10)

| ID | Precondición | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|
| TC-STK-05-01 | Usuario autenticado; no existe un depósito con el nombre a utilizar. | 1. Ingresar al módulo Depósitos.<br>2. Seleccionar "Nuevo depósito".<br>3. Completar nombre (no utilizado), dirección, localidad, tipo de depósito y capacidad máxima.<br>4. Guardar. | El depósito se crea correctamente con todos los datos ingresados. | Pendiente |
| TC-STK-05-02 | Existe un depósito sin stock asociado. | 1. Seleccionar el depósito.<br>2. Elegir "Eliminar".<br>3. Confirmar. | El depósito se elimina correctamente. | Pendiente |
| TC-STK-05-03 | Proyecto con la migración/seed inicial aplicada. | 1. Ingresar al listado de depósitos. | Aparecen dados de alta Casa Central, Depósito A y Depósito B. | Pendiente |
| TC-STK-05-04 | Ya existe un depósito con un nombre determinado. | 1. Intentar crear un nuevo depósito usando ese mismo nombre.<br>2. Guardar. | El sistema rechaza la operación (409) e informa que el nombre ya existe. | Pendiente |
| TC-STK-05-05 | Usuario en el formulario de alta de depósito. | 1. Dejar sin completar dirección, localidad o tipo de depósito.<br>2. Guardar. | El sistema rechaza la operación (400) e informa que el campo es obligatorio. | Pendiente |
| TC-STK-05-06 | Existe un depósito con un registro de stock asociado (aunque la cantidad sea 0). | 1. Seleccionar el depósito.<br>2. Intentar eliminarlo. | El sistema rechaza la eliminación (409); el depósito no se borra, aunque la cantidad de stock asociada sea 0. | Pendiente |

## US-STK-06 — Configuración de stock por depósito (mínimo y máximo) (#11)

| ID | Precondición | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|
| TC-STK-06-01 | Usuario autenticado; existen un artículo y un depósito válidos, sin configuración previa para ese par. | 1. Ingresar a la pantalla de configuración de stock por depósito.<br>2. Seleccionar el artículo y el depósito.<br>3. Completar stock mínimo y stock máximo válidos (mínimo ≤ máximo, ambos ≥ 0).<br>4. Guardar. | Se crea la configuración vinculando ese artículo con ese depósito, con el mínimo y el máximo indicados. | Pendiente |
| TC-STK-06-02 | Usuario en la pantalla de configuración de stock por depósito, sobre un artículo/depósito con stock cargado. | 1. Buscar en la pantalla un campo para editar directamente la cantidad de stock. | La pantalla no ofrece un campo editable para la cantidad de stock; solo permite configurar el mínimo y el máximo. | Pendiente |
| TC-STK-06-03 | Existe una configuración de stock mínimo/máximo para un artículo/depósito. | 1. Confirmar un movimiento de stock que haga caer el disponible de ese artículo/depósito por debajo del mínimo configurado. | El sistema detecta que el stock quedó por debajo del mínimo configurado y genera la alerta correspondiente (ver además [[US-STK-15]]). | Pendiente |
| TC-STK-06-04 | Usuario en la pantalla de configuración de stock por depósito. | 1. Completar stock_minimo con un valor mayor a stock_maximo.<br>2. Guardar. | El sistema rechaza la operación (400) e informa que el mínimo no puede ser mayor al máximo. | Pendiente |
| TC-STK-06-05 | Usuario en la pantalla de configuración de stock por depósito. | 1. Completar stock_minimo o stock_maximo con un valor negativo.<br>2. Guardar. | El sistema rechaza la operación (400) e informa que los valores no pueden ser negativos. | Pendiente |
| TC-STK-06-06 | Usuario en la pantalla de configuración de stock por depósito. | 1. Completar el formulario referenciando un articulo_id o deposito_id que no existe.<br>2. Guardar. | El sistema rechaza la operación (404) e informa que el artículo o el depósito no existe. | Pendiente |
| TC-STK-06-07 | Ya existe una configuración de stock para un par artículo/depósito determinado. | 1. Intentar crear (POST) una nueva configuración para ese mismo par artículo/depósito.<br>2. Guardar. | El sistema rechaza la operación (409) e indica que ya existe una configuración para ese par, y que debe usarse PUT para modificarla. | Pendiente |

## US-STK-07 — Consulta de stock en tiempo real (#12)

| ID | Precondición | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|
| TC-STK-07-01 | Existe un artículo con stock físico y stock comprometido cargados en un depósito. | 1. Consultar el stock de ese artículo en ese depósito. | El disponible mostrado es exactamente físico − comprometido. | Pendiente |
| TC-STK-07-02 | Existen varios artículos con stock cargado en distintos depósitos. | 1. Consultar el listado de stock filtrando por un artículo puntual.<br>2. Consultar el listado de stock filtrando por un depósito puntual.<br>3. Consultar el listado usando el buscador con un término presente en el nombre del artículo. | En cada caso, el listado devuelve únicamente los resultados que coinciden con el filtro o la búsqueda aplicados. | Pendiente |
| TC-STK-07-03 | Entorno con el volumen estimado de uso (~500 transacciones/día) y caché de lectura habilitada. | 1. Realizar una consulta de stock en condiciones normales de uso.<br>2. Medir el tiempo de respuesta. | El tiempo de respuesta es menor a 500 ms. | Pendiente |
| TC-STK-07-04 | Existe un artículo con un valor de stock disponible conocido en un depósito. | 1. Confirmar un movimiento de stock sobre ese artículo/depósito.<br>2. Volver a consultar el stock del mismo artículo/depósito inmediatamente después. | La consulta refleja el nuevo valor de stock actualizado, sin necesidad de esperar ni de una acción adicional. | Pendiente |
| TC-STK-07-05 | Requiere que los módulos Ventas, Compras, E-commerce y Chatbot existan e integren la consulta de stock. [Ambigüedad/bloqueo: estos módulos no forman parte del alcance implementado en el Sprint 1 relevado — ver observaciones.] | 1. Desde cada uno de esos módulos, consultar la disponibilidad de un artículo. | La consulta de stock es accesible y devuelve el mismo dato de disponibilidad desde los cuatro módulos. | Pendiente |
| TC-STK-07-06 | Usuario con acceso a la consulta de stock. | 1. Consultar stock enviando un articulo_id o deposito_id con formato inválido (no UUID). | El sistema rechaza la operación (400) e informa que el formato del parámetro es inválido. | Pendiente |
| TC-STK-07-07 | Usuario con acceso a la consulta de stock. | 1. Consultar stock con filtros que no coincidan con ningún artículo/depósito existente. | El sistema responde 200 con items: [] (lista vacía); nunca responde 404 ante una búsqueda sin resultados. | Pendiente |

**Observaciones:**
- TC-STK-07-05 depende de módulos (Ventas, Compras, E-commerce, Chatbot) que, según el relevamiento, todavía no están implementados en este sprint — señalado como bloqueado/no ejecutable hasta que existan, en lugar de asumir su comportamiento.

## US-STK-08 — Registro de movimientos de stock (#13)

| ID | Precondición | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|
| TC-STK-08-01 | Usuario autenticado; existe un artículo con disponible suficiente en el depósito origen y existe el depósito destino. | 1. Ingresar a la pantalla de registro de movimientos.<br>2. Seleccionar tipo "transferencia", artículo, cantidad, depósito origen, depósito destino y número de comprobante.<br>3. Guardar. | El movimiento se registra con fecha, hora y usuario, tipo de movimiento, comprobante, depósito origen y destino, y queda en estado Pendiente. | Pendiente |
| TC-STK-08-02 | Existe un movimiento en estado Pendiente cuya cantidad no supera el disponible del depósito origen. | 1. Confirmar el movimiento (POST /movimientos/{id}/confirmar). | El movimiento pasa a estado Confirmado y se aplica el impacto correspondiente sobre el stock del depósito origen y destino. | Pendiente |
| TC-STK-08-03 | Usuario en la pantalla de registro de movimientos, tipo "transferencia" seleccionado. | 1. Dejar sin completar el depósito origen o el depósito destino.<br>2. Guardar. | El sistema rechaza la operación (400) e informa que faltan los depósitos requeridos para una transferencia. | Pendiente |
| TC-STK-08-04 | Usuario en la pantalla de registro de movimientos. | 1. Completar el formulario con una cantidad igual o menor a 0.<br>2. Guardar. | El sistema rechaza la operación (400) e informa que la cantidad debe ser mayor a 0. | Pendiente |
| TC-STK-08-05 | Existe un artículo cuyo disponible en el depósito origen es menor a la cantidad que se va a transferir. | 1. Registrar una transferencia por una cantidad mayor al disponible del depósito origen.<br>2. Guardar. | El sistema rechaza la operación (409) y bloquea la transferencia por superar el disponible del origen. | Pendiente |
| TC-STK-08-06 | Existe un movimiento que ya está en estado Confirmado o Cancelado. | 1. Intentar confirmar ese movimiento nuevamente (POST /movimientos/{id}/confirmar). | El sistema rechaza la operación (409) e informa que el movimiento ya fue confirmado o cancelado. | Pendiente |
| TC-STK-08-07 | Existe un movimiento en proceso de confirmación sobre un artículo/depósito determinado. | 1. Intentar confirmar, en simultáneo, otro movimiento sobre el mismo artículo y depósito. | El sistema responde 423 e indica que hay otro movimiento en proceso sobre ese artículo/depósito, y que debe reintentarse; no se aplican ambos impactos de forma concurrente sobre el mismo stock. | Pendiente |

## US-STK-09 — Confirmación de recepción de mercadería (#15)

| ID | Precondición | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|
| TC-STK-09-01 | Usuario autenticado; existe un depósito destino y al menos un artículo válido. | 1. Registrar una recepción con uno o más ítems, cada uno con cantidad y costo_unitario mayores a 0.<br>2. Guardar sin confirmar. | La recepción queda registrada y el stock del depósito destino todavía no se modifica. | Pendiente |
| TC-STK-09-02 | Existe una recepción registrada, sin confirmar. | 1. Confirmar la recepción (POST /recepciones/{id}/confirmar). | Se registran el usuario y la fecha de recepción, el stock del depósito destino se actualiza automáticamente según los ítems recibidos, y se dispara el recálculo de CMP del artículo (ver [[US-STK-13]]). | Pendiente |
| TC-STK-09-03 | Usuario en la pantalla de registro de recepción. | 1. Intentar guardar una recepción sin ítems, o con algún ítem con cantidad o costo_unitario igual o menor a 0. | El sistema rechaza la operación (400) e informa el campo inválido; la recepción no se registra. | Pendiente |
| TC-STK-09-04 | Existe una recepción que ya fue confirmada previamente. | 1. Intentar confirmar esa misma recepción nuevamente. | El sistema rechaza la operación (409); el ingreso de stock no se duplica (idempotencia). | Pendiente |
| TC-STK-09-05 | El módulo de Compras ya está integrado y permite validar orden_compra_id. [Condicional: el propio issue aclara que en Sprint 1 este control puede ser opcional si Compras todavía no está integrado — verificar vigencia antes de ejecutar.] | 1. Registrar una recepción referenciando un orden_compra_id que no existe. | El sistema rechaza la operación (404) e informa que la orden de compra no existe. | Pendiente |

**Observaciones:**
- TC-STK-09-05 es condicional: el issue aclara explícitamente que la validación de orden_compra_id puede no aplicar todavía en Sprint 1 si el módulo de Compras no está integrado.

## US-STK-13 — Valorización de inventario y costo medio ponderado (#16)

| ID | Precondición | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|
| TC-STK-13-01 | Existe un artículo con un CMP actual conocido y stock cargado en un depósito. | 1. Confirmar una recepción de ese artículo con una cantidad y un costo_unitario determinados. | El CMP del artículo se recalcula automáticamente aplicando la fórmula CMP_nuevo = (CMP_actual × stock_actual + costo_unitario_recepción × cantidad_recepción) / (stock_actual + cantidad_recepción). | Pendiente |
| TC-STK-13-02 | Existen artículos con CMP calculado en distintas categorías y depósitos. | 1. Consultar la valorización filtrando por artículo.<br>2. Consultar la valorización filtrando por categoría.<br>3. Consultar la valorización filtrando por depósito. | En cada caso, la consulta devuelve los valores de valorización agrupados correctamente según el filtro aplicado. | Pendiente |
| TC-STK-13-03 | Un artículo tuvo al menos una recepción confirmada que modificó su CMP. | 1. Confirmar una nueva recepción del artículo que dispare un recálculo de CMP.<br>2. Consultar el histórico de CMP del artículo (GET /valorizacion/historico). | El histórico incluye la nueva variación de CMP, con fecha y el evento (recepción) que la disparó. | Pendiente |
| TC-STK-13-04 | Requiere que los módulos Ventas y Finanzas existan e integren el costo resultante. [Ambigüedad/bloqueo: estos módulos no forman parte del alcance implementado en el Sprint 1 relevado — ver observaciones.] | 1. Desde Ventas y desde Finanzas, consultar el costo (CMP) vigente de un artículo. | El costo (CMP) vigente está disponible y es consistente al consultarlo desde Ventas y desde Finanzas. | Pendiente |
| TC-STK-13-05 | Usuario con acceso a la consulta de valorización. | 1. Consultar la valorización enviando un filtro con formato inválido. | El sistema rechaza la operación (400) e informa que el formato del filtro es inválido. | Pendiente |
| TC-STK-13-06 | Existe un artículo que nunca tuvo una recepción confirmada. | 1. Consultar la valorización de ese artículo. | El sistema responde 200 con cmp_actual: 0; no se considera un error, es un estado válido para un artículo sin recepciones. | Pendiente |

**Observaciones:**
- TC-STK-13-04 depende de los módulos Ventas y Finanzas, que según el relevamiento no forman parte del alcance implementado en este sprint — señalado como bloqueado/no ejecutable en lugar de asumir su comportamiento.

## US-STK-15 — Alertas de stock mínimo (in-app y email) (#17)

| ID | Precondición | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|
| TC-STK-15-01 | Existe una configuración de stock mínimo/máximo para un artículo/depósito, con el disponible actual por encima del mínimo. | 1. Confirmar un movimiento de stock que haga que el disponible cruce por debajo del mínimo configurado. | En el momento en que se confirma el movimiento que cruza el umbral, se genera una alerta activa para ese artículo/depósito. | Pendiente |
| TC-STK-15-02 | Se genera una alerta activa (ver TC-STK-15-01). | 1. Verificar la bandeja de notificaciones in-app del área de Compras.<br>2. Verificar la casilla de correo configurada para el área de Compras. | El área de Compras recibe la notificación in-app y el correo automático correspondientes a la alerta generada. | Pendiente |
| TC-STK-15-03 | Existe al menos una alerta activa. | 1. Ingresar al dashboard gerencial. | El artículo con alerta activa aparece listado con prioridad en el dashboard gerencial. | Pendiente |
| TC-STK-15-04 | Existe una alerta activa (estado: activa). | 1. Marcar la alerta como atendida (POST /alertas/{id}/atender). | La alerta pasa a estado gestionada/atendida. | Pendiente |
| TC-STK-15-05 | Existe una alerta que ya fue atendida previamente. | 1. Intentar atender esa misma alerta nuevamente. | El sistema rechaza la operación (409) e informa que la alerta ya fue atendida. | Pendiente |
