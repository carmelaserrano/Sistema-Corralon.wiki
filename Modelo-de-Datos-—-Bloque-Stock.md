PostgreSQL, esquema normalizado en 3FN.

## Entidades

```text
categorias ──1:N──┐
marcas ──────1:N──┼──> productos ──1:N──> stock_x_deposito <──N:1── depositos
unidades_medida 1:N┘       │                  │
                           │                  └── configuracion_stock
                           │
                           └── detalle_movimiento <── movimientos_stock
                                                    │
tipos_movimiento ───────────────────────────────────┘

tipos_deposito ──1:N──> depositos

depositos ──> movimientos_stock como depósito origen y destino
```

## Tablas

| Tabla | Rol | Notas |
|---|---|---|
| categorias | Maestro | Clasificación de productos |
| marcas | Maestro | Marca asociada al producto |
| unidades_medida | Maestro | Unidad de medida del producto |
| tipos_deposito | Maestro | Clasificación de depósitos |
| depositos | Maestro | Depósitos físicos |
| productos | Maestro | SKU único, código de barras, estado y costo medio ponderado |
| stock_x_deposito | Operativa | Stock físico y comprometido por producto/depósito |
| configuracion_stock | Operativa | Mínimo y máximo por producto/depósito |
| tipos_movimiento | Maestro | Tipos de movimiento de stock |
| movimientos_stock | Operativa | Cabecera del movimiento con depósito origen, destino y estado |
| detalle_movimiento | Operativa | Productos y cantidades correspondientes a cada movimiento |

## Decisiones de diseño

**1. `stock_x_deposito` persiste el stock físico.**

El stock físico se almacena en `cantidad` y no se calcula sumando el historial completo de movimientos.

El stock comprometido se almacena en `comprometido`.

El stock disponible se calcula como:

`cantidad - comprometido`

**2. `movimientos_stock` posee depósito de origen y depósito de destino.**

Se utilizan `deposito_origen_id` y `deposito_destino_id`, permitiendo representar correctamente ingresos, egresos y transferencias.

## Requisitos técnicos

- Índices para búsquedas por producto y depósito.
- `configuracion_stock` almacena `min_stock` y `max_stock` por producto/depósito.
- `productos` contiene `codigo_barras`, `estado_producto` y `costo_medio_ponderado`.
- `movimientos_stock` contiene `estado_movimiento`.
- Para usuarios `authenticated`, `movimientos_stock` y `detalle_movimiento` permiten `SELECT` e `INSERT`.
- No existen policies `UPDATE` ni `DELETE` para usuarios `authenticated` sobre esas tablas.

## Migraciones

Las modificaciones del esquema están versionadas en `supabase/migrations/`.

La migración `0002_completar_modelo_stock.sql` completa el modelo actual y fue aplicada y verificada en Supabase.

## DER

El Diagrama Entidad-Relación actualizado se encuentra versionado en:

- `docs/der.md` — versión editable en Mermaid.
- `docs/der-stock.svg` — versión gráfica.