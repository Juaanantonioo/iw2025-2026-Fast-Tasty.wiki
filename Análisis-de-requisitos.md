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

###  Proceso de pago
- Realizar pago al confirmar el pedido
- Métodos de pago:
  - Tarjeta
  - Cheque

###  Seguimiento y cuenta
- Registro / Login del cliente
- Seguimiento del pedido (ver estado actual)
- Estados del pedido:
  - Recibido
  - En preparación
  - En reparto
  - Entregado

##  Administrador (Back-Office)

###  Acceso y autenticación
- Login / Registro de administrador
- Acceso seguro al panel de control

###  Gestión de catálogo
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

###  Gestión de pedidos
- Visualizar pedidos recibidos en tiempo real
- Visualizar pedido concreto con sus detalles
- Actualizar estado del pedido:
  - Recibido → En preparación → En reparto → Entregado

###  Configuración del negocio
- Configurar horarios de apertura y recepción de pedidos

##  Funciones del sistema (automáticas)
- Calcular total del pedido (subtotal + envío + impuestos)
- Validar datos de entrada en formularios (cliente y administrador)
- Control de sesión para usuarios y administradores

##  Diagrama de casos de uso

![Diagrama de casos de uso](https://github.com/user-attachments/assets/917d85c6-dcbd-4cb3-8cd3-8e5ed88cb8fa)

## Especificación de Casos de Uso Detallada

###  Casos de Uso del Cliente

#### **CU-01: Explorar carta de productos**
**Actor:** Cliente  
**Descripción:** El cliente navega por los productos disponibles en el menú del restaurante  
**Precondiciones:** El sistema está operativo  
**Flujo principal:**
1. El cliente accede a la sección "Carta" o "Menú"
2. El sistema muestra la lista de categorías de productos
3. El cliente selecciona una categoría
4. El sistema muestra los productos de esa categoría con:
   - Nombre del producto
   - Imagen
   - Precio
   - Breve descripción
5. Fin del caso de uso

**Flujos alternativos:**
- 3a. El cliente puede usar filtros adicionales (precio, popularidad)
- 3b. El cliente puede volver a la vista de todas las categorías

---

#### **CU-02: Buscar producto**
**Actor:** Cliente  
**Descripción:** El cliente busca productos específicos por nombre o categoría  
**Precondiciones:** El cliente está en la sección de productos  
**Flujo principal:**
1. El cliente ingresa en el campo de búsqueda
2. El sistema muestra sugerencias en tiempo real
3. El cliente completa la búsqueda
4. El sistema muestra los resultados coincidentes
5. Fin del caso de uso

**Flujos alternativos:**
- 4a. No se encuentran resultados: el sistema muestra mensaje "No se encontraron productos"
- 4b. El cliente puede refinar la búsqueda con filtros adicionales

---

#### **CU-03: Consultar detalles del producto** *(Extensión de CU-01)*
**Actor:** Cliente  
**Descripción:** El cliente visualiza información detallada de un producto específico  
**Punto de extensión:** El cliente pulsa "Detalles" en CU-01  
**Precondiciones:** El cliente está visualizando un producto  
**Flujo principal:**
1. El cliente selecciona "Ver detalles" en un producto
2. El sistema muestra:
   - Nombre completo del producto
   - Descripción detallada
   - Precio
   - Imágenes (galería si aplica)
   - Ingredientes
   - Alérgenos
   - Valor nutricional (si disponible)
3. Fin del caso de uso

---

#### **CU-04: Hacer pedido**
**Actor:** Cliente  
**Descripción:** El cliente crea un nuevo pedido con uno o varios productos  
**Precondiciones:** Cliente autenticado o en modo invitado  
**Flujo principal:**
1. El cliente selecciona "Añadir al carrito" en un producto
2. El sistema añade el producto al carrito temporal
3. El cliente puede continuar añadiendo productos
4. El cliente selecciona "Ver carrito"
5. El sistema muestra el resumen del pedido
6. El cliente selecciona "Continuar con el pedido"
7. Fin del caso de uso

**Incluye:** 
- CU-05: Personalizar producto (opcional)
- CU-06: Registro/Login (si no está autenticado)

---

#### **CU-05: Personalizar producto** *(Extensión de CU-04)*
**Actor:** Cliente  
**Descripción:** El cliente modifica las opciones de un producto antes de añadirlo al carrito  
**Punto de extensión:** El cliente pulsa "Personalizar" en CU-04  
**Precondiciones:** El cliente está añadiendo un producto al carrito  
**Flujo principal:**
1. El sistema muestra opciones de personalización:
   - Tamaño (pequeño, mediano, grande)
   - Ingredientes a añadir/eliminar
   - Acompañamientos disponibles
   - Notas especiales para la cocina
2. El cliente selecciona las opciones deseadas
3. El sistema actualiza el precio según las selecciones
4. El cliente confirma la personalización
5. El producto personalizado se añade al carrito
6. Fin del caso de uso

---

#### **CU-06: Registro/Login del cliente** *(Incluido en CU-04 y CU-09)*
**Actor:** Cliente  
**Descripción:** El cliente se registra o inicia sesión en el sistema  
**Precondiciones:** El cliente intenta realizar una acción que requiere autenticación  
**Flujo principal (Login):**
1. El sistema muestra formulario de login
2. El cliente ingresa email y contraseña
3. El sistema valida credenciales
4. Si son válidas, el sistema inicia sesión
5. Fin del caso de uso

**Flujo principal (Registro):**
1. El cliente selecciona "Registrarse"
2. El sistema muestra formulario de registro:
   - Nombre completo
   - Email
   - Contraseña
   - Confirmación de contraseña
   - Teléfono (opcional)
   - Dirección (opcional)
3. El cliente completa y envía el formulario
4. El sistema valida los datos
5. El sistema envía email de verificación
6. El cliente verifica su email
7. El sistema crea la cuenta
8. Fin del caso de uso

---

#### **CU-07: Modificar pedido**
**Actor:** Cliente  
**Descripción:** El cliente modifica un pedido antes de su confirmación final  
**Precondiciones:** El cliente tiene productos en el carrito  
**Flujo principal:**
1. El cliente accede al carrito
2. Para cada producto, el cliente puede:
   - Aumentar/disminuir cantidad
   - Eliminar producto
   - Personalizar (vuelve a CU-05)
3. El sistema recalcula el total en tiempo real
4. El cliente confirma los cambios
5. Fin del caso de uso

---

#### **CU-08: Cancelar pedido**
**Actor:** Cliente  
**Descripción:** El cliente cancela un pedido que está en estado "Recibido"  
**Precondiciones:** 
- El cliente está autenticado
- Tiene un pedido en estado "Recibido"
  
**Flujo principal:**
1. El cliente accede a "Mis pedidos"
2. Selecciona el pedido a cancelar
3. El sistema muestra detalles del pedido y botón "Cancelar pedido"
4. El cliente confirma la cancelación
5. El sistema:
   - Cambia estado a "Cancelado"
   - Notifica al administrador
   - Si ya se pagó, inicia proceso de reembolso
6. El sistema confirma la cancelación al cliente
7. Fin del caso de uso

---

#### **CU-09: Seguimiento del pedido**
**Actor:** Cliente  
**Descripción:** El cliente consulta el estado actual de su pedido  
**Precondiciones:** Cliente autenticado con pedidos activos  
**Flujo principal:**
1. El cliente accede a "Mis pedidos"
2. El sistema lista pedidos recientes
3. El cliente selecciona un pedido
4. El sistema muestra:
   - Estado actual (Recibido/En preparación/En reparto/Entregado)
   - Hora estimada de entrega
   - Detalles del repartidor (si aplica)
   - Mapa de seguimiento (si aplica)
5. Fin del caso de uso

**Incluye:** CU-06 si no está autenticado

---

###  Casos de Uso del Administrador

#### **CU-10: Login/Registro administrador**
**Actor:** Administrador  
**Descripción:** El administrador accede al panel de control  
**Precondiciones:** El administrador tiene credenciales válidas  
**Flujo principal:**
1. El administrador accede a la URL del panel de administración
2. El sistema muestra formulario de login seguro
3. El administrador ingresa credenciales
4. El sistema valida y autentica
5. El sistema registra la sesión y muestra panel de control
6. Fin del caso de uso

---

#### **CU-11: Visualizar pedidos**
**Actor:** Administrador  
**Descripción:** El administrador visualiza todos los pedidos recibidos  
**Precondiciones:** Administrador autenticado  
**Flujo principal:**
1. El administrador accede a "Pedidos"
2. El sistema muestra lista de pedidos con:
   - ID del pedido
   - Cliente
   - Estado
   - Hora de recepción
   - Total
3. El administrador puede filtrar por:
   - Estado
   - Fecha
   - Cliente
4. Los pedidos nuevos aparecen en tiempo real
5. Fin del caso de uso

**Extensión:** CU-12: Visualizar pedido concreto

---

#### **CU-12: Visualizar pedido concreto** *(Extensión de CU-11)*
**Actor:** Administrador  
**Descripción:** El administrador visualiza detalles específicos de un pedido  
**Punto de extensión:** El administrador pulsa "Concreto" en CU-11  
**Precondiciones:** El administrador está visualizando lista de pedidos  
**Flujo principal:**
1. El administrador selecciona un pedido específico
2. El sistema muestra detalles completos:
   - Información del cliente
   - Productos pedidos con personalizaciones
   - Precios individuales y totales
   - Dirección de entrega
   - Método de pago
   - Historial de estados
   - Notas especiales
3. El administrador puede tomar acciones desde esta vista
4. Fin del caso de uso

---

#### **CU-13: Actualizar estado del pedido**
**Actor:** Administrador  
**Descripción:** El administrador cambia el estado de un pedido en el flujo  
**Precondiciones:** Pedido en estado válido para transición  
**Flujo principal:**
1. Desde CU-12, el administrador selecciona "Cambiar estado"
2. El sistema muestra estados disponibles según estado actual
3. El administrador selecciona nuevo estado
4. El sistema:
   - Actualiza estado del pedido
   - Registra la transición con timestamp
   - Notifica al cliente (si configurado)
5. El sistema confirma el cambio
6. Fin del caso de uso

**Reglas de negocio:**
- Recibido → En preparación
- En preparación → En reparto
- En reparto → Entregado
- Solo se puede retroceder con autorización especial

---

#### **CU-14: Gestionar producto**
**Actor:** Administrador  
**Descripción:** El administrador realiza operaciones CRUD sobre productos  
**Precondiciones:** Administrador autenticado  
**Flujo principal (Alta):**
1. Administrador selecciona "Nuevo producto"
2. Sistema muestra formulario con:
   - Nombre
   - Descripción
   - Precio
   - Categoría
   - Subir imágenes
   - Ingredientes
   - Opciones de personalización
   - Estado (activo/inactivo)
3. Administrador completa y guarda
4. Sistema valida y crea producto
5. Fin del caso de uso

**Opciones adicionales:**
- Editar producto existente
- Activar/desactivar producto
- Actualizar precio
- Cambiar imágenes

---

#### **CU-15: Gestionar menú**
**Actor:** Administrador  
**Descripción:** El administrador controla qué productos son visibles en la carta  
**Precondiciones:** Existen productos en el sistema  
**Flujo principal:**
1. Administrador accede a "Gestión de Menú"
2. Sistema muestra estructura del menú actual
3. Administrador puede:
   - Arrastrar productos entre categorías
   - Ocultar/mostrar productos individualmente
   - Crear/eliminar secciones especiales
   - Establecer productos destacados
4. Sistema guarda cambios automáticamente
5. Fin del caso de uso

---

#### **CU-16: Configurar horario**
**Actor:** Administrador  
**Descripción:** El administrador establece horarios de apertura y recepción de pedidos  
**Precondiciones:** Administrador autenticado  
**Flujo principal:**
1. Administrador accede a "Configuración" → "Horarios"
2. Sistema muestra calendario semanal
3. Para cada día, administrador configura:
   - Horario de apertura/cierre
   - Horario para recepción de pedidos
   - Excepciones (festivos, vacaciones)
4. Sistema valida que no haya conflictos
5. Administrador guarda cambios
6. Sistema aplica restricciones automáticamente
7. Fin del caso de uso

---

###  Casos de Uso del Sistema

#### **CU-17: Calcular total del pedido** *(Automático)*
**Actor:** Sistema  
**Descripción:** El sistema calcula automáticamente el total de un pedido  
**Trigger:** Cualquier modificación en el carrito  
**Proceso:**
1. Sistema obtiene subtotal de productos:
   - Precio base × cantidad
   - Ajustes por personalizaciones
2. Sistema aplica impuestos según ubicación
3. Sistema calcula costo de envío (si aplica)
4. Sistema suma: Subtotal + Impuestos + Envío
5. Sistema muestra total actualizado
6. Fin del caso de uso

---

#### **CU-18: Validar datos de entrada** *(Automático)*
**Actor:** Sistema  
**Descripción:** El sistema valida todos los datos ingresados en formularios  
**Trigger:** Envío de cualquier formulario  
**Proceso:**
1. Para cada campo:
   - Valida formato (email, teléfono, etc.)
   - Valida longitud y caracteres permitidos
   - Valida unicidad (cuando aplica)
2. Si hay errores:
   - Muestra mensajes específicos
   - Destaca campos problemáticos
   - Previene el envío
3. Si todo es válido:
   - Permite el procesamiento
4. Fin del caso de uso

---

#### **CU-19: Control de sesión** *(Automático)*
**Actor:** Sistema  
**Descripción:** El sistema gestiona la autenticación y autorización de usuarios  
**Procesos:**
1. **Inicio de sesión:**
   - Valida credenciales
   - Genera token de sesión
   - Establece timeout
2. **Validación de acceso:**
   - Verifica token en cada solicitud
   - Comprueba permisos para cada acción
3. **Cierre de sesión:**
   - Invalida token
   - Limpia datos de sesión
4. **Timeout automático:**
   - Detecta inactividad
   - Cierra sesión automáticamente
   - Redirige a login
5. Fin del caso de uso

---

### 📋 Matriz de Dependencias

| Caso de Uso | Depende de | Extiende a | Incluye |
|-------------|------------|------------|---------|
| CU-03 | CU-01 | - | - |
| CU-05 | CU-04 | - | - |
| CU-06 | - | - | CU-04, CU-09 |
| CU-07 | CU-04 | - | - |
| CU-08 | CU-06 | - | - |
| CU-09 | CU-06 | - | - |
| CU-12 | CU-11 | - | - |
| CU-13 | CU-12 | - | - |

### Reglas de Negocio

1. **RN-01:** Solo clientes autenticados pueden hacer pedidos
2. **RN-02:** Pedidos solo cancelables en estado "Recibido"
3. **RN-03:** Estados de pedido siguen secuencia estricta
4. **RN-04:** Precios actualizados afectan solo pedidos futuros
5. **RN-05:** Horarios configurados afectan disponibilidad en tiempo real