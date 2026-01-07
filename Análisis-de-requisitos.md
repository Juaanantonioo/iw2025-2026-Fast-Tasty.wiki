# Especificación de Requisitos Funcionales

##  Cliente (Front-Office)

###  Navegación y búsqueda
- Explorar carta de productos disponibles
- Buscar producto por nombre o categoría
- Consultar detalles del producto:
  - Nombre
  - Descripción
  - Precio
  - Imagen

###  Gestión de pedidos
- Hacer pedido seleccionando uno o varios productos
- Personalizar producto del pedido:
  - Ingredientes
  - Acompañamientos
- Modificar pedido antes de su confirmación:
  - Editar cantidades
  - Eliminar productos
- Calcular total del pedido:
  - Subtotal
  - Envío
  - Impuestos
- Cancelar pedido mientras esté en estado "Recibido"

### 💳 Proceso de pago
- Realizar pago al confirmar el pedido
- Métodos de pago:
  - Tarjeta
  - Cheque

### 📦 Seguimiento y cuenta
- Registro / Login del cliente
- Seguimiento del pedido (ver estado actual)
- Estados del pedido:
  - Recibido
  - En preparación
  - En reparto
  - Entregado

## 🏢 Administrador (Back-Office)

### 🔐 Acceso y autenticación
- Login / Registro de administrador
- Acceso seguro al panel de control

### 📂 Gestión de catálogo
- **Gestionar categorías:**
  - Crear
  - Editar
  - Eliminar
  - Activar/desactivar
- **Gestionar productos:**
  - Alta
  - Edición
  - Activación/desactivación
  - Actualización de precio
  - Actualización de imagen
- Gestionar menú del restaurante (productos visibles o no en la carta)

### 📋 Gestión de pedidos
- Visualizar pedidos recibidos en tiempo real
- Visualizar pedido concreto con sus detalles
- Actualizar estado del pedido:
  - Recibido → En preparación → En reparto → Entregado

### 🕒 Configuración del negocio
- Configurar horarios de apertura y recepción de pedidos

## ⚙️ Funciones del sistema (automáticas)
- Calcular total del pedido (subtotal + envío + impuestos)
- Validar datos de entrada en formularios (cliente y administrador)
- Control de sesión para usuarios y administradores

## 🎭 Diagrama de casos de uso

![Diagrama de casos de uso](https://github.com/user-attachments/assets/917d85c6-dcbd-4cb3-8cd3-8e5ed88cb8fa)