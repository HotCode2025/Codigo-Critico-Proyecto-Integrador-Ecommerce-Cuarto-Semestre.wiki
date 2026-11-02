# Modelo de datos

El esquema vive en [`prisma/schema.prisma`](https://github.com/HotCode2025/Codigo-Critico-Proyecto-Integrador-Ecommerce-Cuarto-Semestre/blob/main/prisma/schema.prisma) y cada cambio queda versionado como migración en `prisma/migrations/`. El diagrama completo y las decisiones de diseño están en [`docs/modelo-de-datos.md`](https://github.com/HotCode2025/Codigo-Critico-Proyecto-Integrador-Ecommerce-Cuarto-Semestre/blob/main/docs/modelo-de-datos.md).

| Tabla | Para qué sirve |
|---|---|
| `usuarios` | Cuentas de clientes y administradores (contraseña hasheada con bcrypt). |
| `productos` | Catálogo de vinos, con su ficha y el stock. |
| `carrito_items` | Carrito persistente: una fila por usuario y producto. |
| `pedidos` | Compra con su estado (pendiente, pagado, enviado o cancelado), total, envío y dirección. |
| `pedido_items` | Detalle de cada pedido, con el precio del momento de la compra. |
| `facturas_pedido` | PDF de la factura emitida en ARCA que el administrador adjunta a un pedido pagado o enviado. |

El dinero usa `Decimal`, el stock se descuenta recién cuando el pago se confirma, y la factura va en una tabla aparte para que el PDF no viaje en cada listado de pedidos.
