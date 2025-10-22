# 📋 Especificación de Requisitos Funcionales

## 🛍️ Cliente (Front-Office)

### 🎯 Navegación y Búsqueda
- **📋 Explorar carta** de productos
- **🔍 Buscar producto** por nombre o categoría
- **👀 Consultar detalles** de producto (descripción, precio, imagen)

### 🛒 Gestión de Pedidos
- **🎨 Personalizar producto** antes de añadir al carrito
- **✏️ Modificar pedido** (editar cantidades o eliminar productos)
- **🚀 Realizar pedido** con opción de personalización
- **🧮 Calcular total** del pedido (subtotal + envío + impuestos)

### 💳 Proceso de Pago
- **💰 Realizar pago** con opciones:
  - 💳 Pago con tarjeta
  - 📄 Pago con cheque

### 📊 Seguimiento y Gestión
- **📦 Seguir pedido** con estados:
  ```mermaid
  graph LR
    A[📥 Recibido] --> B[👨‍🍳 En preparación] --> C[🚚 En reparto] --> D[✅ Entregado]

## 🏢 Módulo de Administrador (Back-Office)

### 🔐 Acceso y Seguridad

| Funcionalidad | Descripción | Icono |
|---------------|-------------|-------|
| **Login Administrativo** | Acceso seguro al panel de control | 🔑 |
| **Registro de Staff** | Crear nuevas cuentas de administrador | 👥 |
| **Gestión de Permisos** | Control de acceso por roles | 🛡️ |

### 📊 Gestión de Contenido

### 🗂️ Categorías
```mermaid
graph TD
    A[Gestión Categorías] --> B[Crear Nueva]
    A --> C[Editar Existente]
    A --> D[Eliminar]
    A --> E[Activar/Desactivar]
    style A fill:#e3f2fd


<img width="736" height="821" alt="caso de uso" src="https://github.com/user-attachments/assets/917d85c6-dcbd-4cb3-8cd3-8e5ed88cb8fa" />
