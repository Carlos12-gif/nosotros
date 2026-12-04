# Reglas de Negocio - "Nosotros"

Este documento define las reglas lógicas que rigen la plataforma. Ningún programador puede saltarse estas reglas sin autorización.

## 1. Usuarios y Direcciones
- Un usuario se registra con email (único) y contraseña (encriptada).
- **Recuperación de cuenta:** Un usuario puede solicitar el restablecimiento de su contraseña en caso de olvido. El sistema enviará un correo electrónico con un enlace seguro y temporal.
- Un usuario puede tener múltiples direcciones de envío.
- Un usuario solo puede tener **una dirección predeterminada** a la vez.
- El rol por defecto de un usuario es "cliente". (Los "admin" se crean directo en la base de datos por seguridad).

## 2. Carrito de Compras
- Un usuario autenticado tiene un único carrito activo.
- El carrito guarda los productos, pero el precio se calcula al momento de ver el carrito.

## 3. Pedidos e Historial
- Al finalizar la compra, el carrito se vacía y se genera un "Pedido".
- **Historial de Pedidos:** Todo usuario tendrá acceso a un panel de historial donde podrá consultar sus compras pasadas.
- Los pedidos tendrán los siguientes estados visibles para el usuario:
  - `Pendiente / En proceso`: El pedido fue creado pero el pago no se ha verificado.
  - `Pagado`: El pago fue confirmado.
  - `Enviado`: El pedido está en camino.
  - `Entregado / Recibido`: El cliente ya tiene el producto.
  - `Cancelado`: El pedido no se completó o fue anulado.
- **Precios Congelados:** El detalle del pedido guarda el precio del producto al momento de comprar. Si el producto sube de precio luego, el pedido histórico NO cambia.
- **Dirección Congelada:** El pedido guarda una copia de la dirección en texto. Si el usuario borra su dirección luego, el pedido histórico sigue teniendo la dirección a donde se envió.

## 4. Pagos
- El método inicial es "transferencia".
- El pedido queda en estado `pendiente` hasta que el administrador confirme que el dinero llegó (verificación manual).
- Se enviará un comprobante de pedido por email al crearse el pedido.

## 5. Productos
- Si un producto se agota (stock 0), no se elimina de la base de datos; solo se marca como `activo = false` para ocultarlo en la tienda.