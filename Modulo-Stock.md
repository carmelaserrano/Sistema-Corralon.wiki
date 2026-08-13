<html><head></head><body><h1>Módulo Stock (E14)</h1>
<p>Administra el inventario físico y valorizado en tiempo real en todos los depósitos, y centraliza el catálogo maestro de artículos. Es el módulo de referencia de disponibilidad para POS, E-commerce y Chatbot, y la base de la planificación de compras.</p>
<h2>Requisitos funcionales del pliego</h2>

ID | Nombre | Prioridad
-- | -- | --
RF-STK-01 | Consulta de stock en tiempo real | Alta
RF-STK-02 | Gestión de stock multi-depósito | Alta
RF-STK-03 | Reserva de stock por acopio o fideicomiso | Alta
RF-STK-04 | Actualización automática por movimientos | Alta
RF-STK-05 | Cálculo del costo medio ponderado | Alta
RF-STK-06 | Alertas de stock mínimo | Alta
RF-STK-07 | Transferencia entre depósitos | Media
RF-STK-08 | Ajuste de inventario | Alta
RF-STK-09 | Inventario físico y reconciliación | Media


<h2>Documento de referencia</h2>
<p><a href="https://docs.google.com/document/d/1OpHghrLh5vWFbtE4L8AWbRUSD9lO4aDnHPlw8-T-hAc/edit">Stock — pantallas, flujo y entidades (Drive)</a></p></body></html># Módulo Stock (E14)

Administra el inventario físico y valorizado en tiempo real en todos los depósitos, y centraliza el catálogo maestro de artículos. Es el módulo de referencia de disponibilidad para POS, E-commerce y Chatbot, y la base de la planificación de compras.

## Requisitos funcionales del pliego

| ID | Nombre | Prioridad |
|---|---|---|
| RF-STK-01 | Consulta de stock en tiempo real | Alta |
| RF-STK-02 | Gestión de stock multi-depósito | Alta |
| RF-STK-03 | Reserva de stock por acopio o fideicomiso | Alta |
| RF-STK-04 | Actualización automática por movimientos | Alta |
| RF-STK-05 | Cálculo del costo medio ponderado | Alta |
| RF-STK-06 | Alertas de stock mínimo | Alta |
| RF-STK-07 | Transferencia entre depósitos | Media |
| RF-STK-08 | Ajuste de inventario | Alta |
| RF-STK-09 | Inventario físico y reconciliación | Media |

## Pantallas

**Configuración base**
1. **Catálogo de artículos** — listado maestro de SKUs con buscador y filtros por categoría. Es la pantalla de mayor uso diario.
2. **Ficha de artículo** — alta/edición: SKU, descripción, categoría, unidad de medida y conversiones, atributos logísticos (peso, volumen, fraccionamiento) y margen.

**Núcleo**

3. **Stock por depósito** — la pantalla más importante del módulo. Consulta en tiempo real de físico / comprometido / disponible en Casa Central, Depósito A y Depósito B. Es el "dato de la verdad" que consultan Ventas, E-commerce y Chatbot antes de confirmar una operación.

**Acciones que modifican stock**

4. **Transferencia entre depósitos** — movimiento con estado y trazabilidad origen/destino.
5. **Ajuste de inventario** — carga manual, solo usuarios autorizados, con motivo obligatorio.
6. **Toma de inventario físico** — compara teórico vs. conteo real y requiere aprobación antes de aplicar diferencias.
7. **Reservas de acopio/fideicomiso** — bloquea unidades comprometidas.

**Análisis**

8. **Historial de movimientos** — log completo por artículo con fecha, comprobante y usuario.
9. **Alertas de stock mínimo** — artículos bajo punto de reorden, con acceso directo a generar compra.
10. **Valorización de inventario** — costo medio ponderado y valor total por artículo, categoría, depósito y consolidado.
11. **Listas de precios y márgenes** — márgenes por categoría y listas vigentes.
12. **Reportes de stock** — stock actual, movimientos por período, quiebres, valorización.

## Reglas de negocio críticas

- **Disponible = físico − comprometido.** Estrictamente, sin excepciones.
- **La toma de inventario no ajusta stock directamente.** Compara conteo físico contra teórico y, recién con aprobación, genera un Ajuste.
- **Las reservas no son movimientos físicos.** Bloquean unidades comprometidas: afectan el *disponible* sin tocar el *físico*.
- **La valorización recalcula el CMP** cada vez que Compras recepciona mercadería.
- **Un dato mal cargado en la ficha de artículo rompe el resto del sistema.** Una conversión de unidad incorrecta se propaga a cubicaje en Logística y a precios en Ventas.

## Integraciones

| Módulo | Relación |
|---|---|
| Ventas / E-commerce | Descuentan disponible en tiempo real y validan antes de confirmar |
| Compras | Incrementa físico al recepcionar y recalcula CMP |
| Acopios / Fideicomisos | Reservan unidades comprometidas |
| Logística | Consume peso y volumen para cubicaje |
| Analítica / Finanzas | Consume niveles, rotación y valorización |

## Documento de referencia

[[Stock — pantallas, flujo y entidades (Drive)](https://docs.google.com/document/d/1OpHghrLh5vWFbtE4L8AWbRUSD9lO4aDnHPlw8-T-hAc/edit)](https://docs.google.com/document/d/1OpHghrLh5vWFbtE4L8AWbRUSD9lO4aDnHPlw8-T-hAc/edit)