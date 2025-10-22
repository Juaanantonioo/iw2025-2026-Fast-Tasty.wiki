Requisitos funcionales
👤 Cliente (Front-office)

Explorar carta de productos.

Buscar producto por nombre o categoría.

Consultar detalles de un producto (descripción, precio, imagen).

Personalizar producto del pedido antes de añadirlo al carrito.

Modificar pedido (editar cantidades o eliminar productos).

Realizar pedido con opción de personalización y detalles adicionales.

Realizar pago, con opciones:

Pago con cheque.

Pago con tarjeta.

Seguir pedido (estado: recibido → en preparación → en reparto → entregado).

Cancelar pedido mientras esté en estado “recibido”.

Registro / Login de usuario (opcional).

Calcular total del pedido (subtotal + envío + impuestos).

🧑‍💼 Administrador / Staff (Back-office)

Login / Registro admin para acceder al panel de control.

Gestionar categorías (crear, editar, eliminar, activar/desactivar).

Gestionar productos (crear, editar, eliminar, precio, imagen).

Gestionar menú general del restaurante.

Actualizar estado de pedido (recibido → preparación → reparto → entregado).

Visualizar pedidos en tiempo real.

Visualizar pedido concreto (detalle del pedido).

Configurar horario de atención y recepción de pedidos.

⚙️ Sistema (Automático)

Calcular total (subtotal + envío + impuestos).

🧩 Relaciones del diagrama

<<include>> — “Realizar pago” incluye las opciones “Pago con cheque” y “Pago con tarjeta”.

<<extend>> — “Consultar detalles” y “Personalizar producto” extienden el caso “Hacer pedido”.

<<extend>> — “Visualizar pedido concreto” extiende “Visualizar pedidos”.


<img width="736" height="821" alt="caso de uso" src="https://github.com/user-attachments/assets/917d85c6-dcbd-4cb3-8cd3-8e5ed88cb8fa" />
