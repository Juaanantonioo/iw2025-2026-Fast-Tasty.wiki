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


## Modelo de Interfaz de Usuario

### **Estructura General de Navegación**

| Rol | Vista | Ruta | Descripción |
|-----|-------|------|-------------|
| **Público** | | | |
| | `LoginView` | `/login` | Página de inicio de sesión |
| | `RegisterView` | `/register` | Página de registro |
| **Cliente** | | | |
| | `WelcomeView` | `/` | Página de inicio |
| | `CartaView` | `/carta` | Catálogo de productos |
| | `ProductView` | `/producto/{id}` | Detalles del producto |
| | `MenuView` | `/menu` | Menús especiales |
| | `CarritoView` | `/carrito` | Carrito de compras |
| | `MyOrdersView` | `/mis-pedidos` | Historial de pedidos |
| | `ClientOrdersView` | `/pedido/{id}` | Detalle de pedido |
| | `ProfileView` | `/perfil` | Perfil del usuario |
| | `RatingView` | `/valoraciones` | Valoraciones |
| **Administrador** | | | |
| | `AdminHomeView` | `/admin` | Dashboard administrativo |
| | `AdminWelcomeView` | `/admin/welcome` | Bienvenida admin |
| | `AdminUsersView` | `/admin/usuarios` | Gestión de usuarios |
| | `AdminManagersView` | `/admin/encargados` | Gestión de encargados |
| | `AdminFoodTypeView` | `/admin/categorias` | Gestión de categorías |
| | `AdminAllergenView` | `/admin/alergenos` | Gestión de alérgenos |
| | `AdminOffersView` | `/admin/ofertas` | Gestión de ofertas |
| **Encargado** | | | |
| | `ManagerHomeView` | `/manager` | Dashboard encargado |
| | `ManagerUsersView` | `/manager/usuarios` | Gestión de usuarios |
| **Operario** | | | |
| | `OperatorHomeView` | `/operator` | Dashboard operario |
| | `OperatorOrdersView` | `/operator/pedidos` | Gestión de pedidos |
| | `OperatorStockView` | `/operator/stock` | Gestión de stock |
| | `OperatorCashView` | `/operator/caja` | Gestión de caja |
| | `OperatorStatsView` | `/operator/estadisticas` | Estadísticas |
| **Cocinero** | | | |
| | `CookHomeView` | `/cook` | Dashboard cocinero |
| | `CookOrdersView` | `/cook/pedidos` | Pedidos en cocina |
| **Repartidor** | | | |
| | `DeliveryHomeView` | `/delivery` | Dashboard repartidor |
| | `DeliveryOrdersView` | `/delivery/pedidos` | Pedidos asignados |


## Especificación de Casos de Uso Detallada y Casos de Uso

###  Casos de Uso del Cliente

<img width="912" height="598" alt="image" src="https://github.com/user-attachments/assets/b9d7fd62-10a7-4664-9f6f-d08946869d21" />


#### **CU-01: Mostrar Carta**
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

#### **CU-03: Mostrar detalles** *(Extensión de CU-01)*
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

#### **CU-04: Crear Pedido**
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


#### **CU-05: Registro/Login del cliente** *(Incluido en CU-04, CU-06, CU-07 y CU-08)*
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

#### **CU-06: Modificar pedido** *(Incluido en CU-04)*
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

#### **CU-07: Cancelar pedido**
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

#### **CU-08: Mostrar Seguimiento**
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


---

###  Casos de Uso del Administrador

<img width="958" height="607" alt="image" src="https://github.com/user-attachments/assets/ac43a428-ac90-4d72-a7ec-564e1967f8c9" />

#### **CU-10: Login Administrador**
**Actor:** Administrador  
**Descripción:** El administrador accede al panel de control del sistema  
**Precondiciones:** El administrador tiene credenciales válidas  
**Flujo principal:**
1. El administrador accede a la URL del panel de administración
2. El sistema muestra formulario de login seguro
3. El administrador ingresa credenciales
4. El sistema valida y autentica
5. El sistema registra la sesión y muestra panel de control
6. Fin del caso de uso

---

#### **CU-11: Mostrar pedidos**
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

**Extensión:** CU-12: Mostrar pedido concreto

---

#### **CU-12: Mostrar pedido concreto** *(Extensión de CU-11)*
**Actor:** Administrador  
**Descripción:** El administrador visualiza detalles específicos de un pedido  
**Punto de extensión:** El administrador pulsa "Ver detalles" en CU-11  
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

#### **CU-13: Actualizar estado del pedido** *(Incluido en CU-12)*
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

#### **CU-14: Crear producto**
**Actor:** Administrador  
**Descripción:** El administrador registra un nuevo producto en el catálogo  
**Precondiciones:** Administrador autenticado  
**Flujo principal:**
1. El administrador selecciona "Productos" → "Nuevo producto"
2. El sistema muestra formulario con:
   - Nombre
   - Descripción
   - Precio
   - Categoría
   - Opción de subir imágenes
   - Lista de ingredientes
   - Opciones de personalización
   - Estado (activo/inactivo)
3. El administrador completa y guarda
4. El sistema valida y crea producto
5. Fin del caso de uso

**Opciones adicionales:**
- Editar producto existente
- Activar/desactivar producto
- Actualizar precio
- Cambiar imágenes

---

#### **CU-15: Crear menú**
**Actor:** Administrador  
**Descripción:** El administrador controla qué productos son visibles en la carta  
**Precondiciones:** Existen productos en el sistema  
**Flujo principal:**
1. El administrador accede a "Gestión de Menú"
2. El sistema muestra estructura del menú actual
3. El administrador puede:
   - Arrastrar productos entre categorías
   - Ocultar/mostrar productos individualmente
   - Crear/eliminar secciones especiales
   - Establecer productos destacados
4. El sistema guarda cambios automáticamente
5. Fin del caso de uso

---

#### **CU-16: Configurar horario**
**Actor:** Administrador  
**Descripción:** El administrador establece horarios de apertura y recepción de pedidos  
**Precondiciones:** Administrador autenticado  
**Flujo principal:**
1. El administrador accede a "Configuración" → "Horarios"
2. El sistema muestra calendario semanal
3. Para cada día, el administrador configura:
   - Horario de apertura/cierre
   - Horario para recepción de pedidos
   - Excepciones (festivos, vacaciones)
4. El sistema valida que no haya conflictos
5. El administrador guarda cambios
6. El sistema aplica restricciones automáticamente
7. Fin del caso de uso

---

#### **CU-17: Crear encargado**
**Actor:** Administrador  
**Descripción:** El administrador registra nuevo usuario con permisos administrativos  
**Precondiciones:** Administrador autenticado con permisos suficientes  
**Flujo principal:**
1. El administrador selecciona "Gestionar Personal" → "Nuevo Encargado"
2. El sistema muestra formulario de registro:
   - Nombre completo
   - Email institucional
   - Teléfono de contacto
   - Rol/permisos (selección múltiple)
   - Foto (opcional)
3. El administrador completa datos
4. El sistema genera credenciales temporales
5. El sistema envía email de activación al nuevo encargado
6. El sistema registra el nuevo usuario
7. Fin del caso de uso

---

#### **CU-18: Crear alérgenos**
**Actor:** Administrador  
**Descripción:** El administrador registra nuevos alérgenos para asociar a productos  
**Precondiciones:** Administrador autenticado  
**Flujo principal:**
1. El administrador selecciona "Gestión de Seguridad" → "Alérgenos"
2. El sistema muestra lista de alérgenos existentes
3. El administrador selecciona "Nuevo Alérgeno"
4. El sistema muestra formulario:
   - Nombre del alérgeno
   - Icono representativo
   - Descripción
   - Nivel de severidad (Bajo/Medio/Alto)
   - Información para clientes
5. El administrador guarda alérgeno
6. El sistema valida que no exista duplicado
7. El sistema registra alérgeno y lo hace disponible para productos
8. Fin del caso de uso

---

#### **CU-19: Crear categorías**
**Actor:** Administrador  
**Descripción:** El administrador crea nuevas categorías para organizar productos  
**Precondiciones:** Administrador autenticado  
**Flujo principal:**
1. El administrador selecciona "Catálogo" → "Categorías"
2. El sistema muestra árbol de categorías existentes
3. El administrador selecciona "Nueva Categoría"
4. El sistema muestra formulario:
   - Nombre de categoría
   - Categoría padre (opcional)
   - Descripción
   - Imagen representativa
   - Orden de visualización
   - Visibilidad (Activa/Inactiva)
5. El administrador guarda categoría
6. El sistema actualiza estructura del menú
7. Fin del caso de uso

---

#### **CU-20: Crear ofertas**
**Actor:** Administrador  
**Descripción:** El administrador crea promociones y descuentos especiales  
**Precondiciones:** Existen productos activos  
**Flujo principal:**
1. El administrador selecciona "Marketing" → "Ofertas"
2. El sistema muestra calendario de ofertas activas
3. El administrador selecciona "Nueva Oferta"
4. El sistema muestra formulario:
   - Tipo de oferta (% descuento, 2x1, precio especial)
   - Productos/categorías aplicables
   - Período de validez
   - Código promocional (si aplica)
   - Límite de usos por cliente
   - Imagen promocional
   - Términos y condiciones
5. El administrador configura oferta
6. El sistema valida que no haya conflictos con ofertas existentes
7. El sistema publica oferta según programación
8. Fin del caso de uso

---

#### **CU-21: Modificar página**
**Actor:** Administrador  
**Descripción:** El administrador edita contenido de páginas informativas del sitio  
**Precondiciones:** Administrador autenticado  
**Flujo principal:**
1. El administrador selecciona "Contenido" → "Páginas"
2. El sistema muestra lista de páginas editables:
   - Inicio
   - Sobre nosotros
   - Contacto
   - Términos y condiciones
   - Política de privacidad
3. El administrador selecciona página a modificar
4. El sistema abre editor WYSIWYG con:
   - Título
   - Contenido (texto, imágenes, videos)
   - SEO: meta título, descripción, palabras clave
   - Versión para móviles (opcional)
5. El administrador edita y guarda
6. El sistema crea versión de respaldo automática
7. Los cambios se publican inmediatamente o según programación
8. Fin del caso de uso

---

#### **CU-22: Eliminar encargado**
**Actor:** Administrador  
**Descripción:** El administrador elimina o desactiva cuenta de encargado  
**Precondiciones:** 
- Administrador autenticado
- Encargado existe en el sistema
- Encargado no tiene operaciones pendientes

**Flujo principal:**
1. El administrador accede a lista de encargados
2. Selecciona encargado a eliminar
3. El sistema muestra confirmación con datos del usuario
4. El administrador confirma eliminación
5. El sistema:
   - Desactiva la cuenta (soft delete)
   - Revoca permisos inmediatamente
   - Registra la acción en bitácora
   - Notifica al encargado eliminado
6. El sistema confirma eliminación
7. Fin del caso de uso

**Flujos alternativos:**
- 5a. Encargado tiene asignaciones activas: el sistema sugiere reasignación primero
- 5b. Administrador cancela: vuelve a lista de encargados


### Casos de Uso del Encargado

<img width="770" height="452" alt="image" src="https://github.com/user-attachments/assets/d6da8e88-9656-45f4-af2f-b417dd607f37" />

#### **CU-23: Login Usuario/Encargado**
**Actor:** Usuario, Encargado  
**Descripción:** El usuario o encargado inicia sesión en el sistema  
**Precondiciones:** El usuario/encargado tiene credenciales válidas registradas  
**Flujo principal:**
1. El usuario/encargado accede al sistema
2. El sistema muestra formulario de login con dos opciones:
   - Acceso como Usuario
   - Acceso como Encargado
3. El usuario/encargado selecciona tipo de acceso e ingresa:
   - Email/Usuario
   - Contraseña
4. El sistema valida credenciales y tipo de usuario
5. El sistema redirige al dashboard correspondiente:
   - Usuario: Panel de cliente con opciones de pedidos
   - Encargado: Panel de administración
6. Fin del caso de uso

**Flujos alternativos:**
- 4a. Credenciales incorrectas: el sistema muestra "Usuario o contraseña incorrectos"
- 4b. Usuario bloqueado: el sistema muestra "Cuenta temporalmente bloqueada"
- 4c. Tipo de acceso incorrecto: el sistema sugiere cambiar tipo de acceso

---

#### **CU-24: Crear Usuario**
**Actor:** Sistema, Encargado  
**Descripción:** Registro de nuevo usuario en el sistema  
**Precondiciones:** 
- Para registro público: ningún requisito
- Para registro por encargado: encargado autenticado

**Flujo principal (Registro público):**
1. El usuario selecciona "Registrarse" desde la página principal
2. El sistema muestra formulario de registro:
   - Nombre completo
   - Email
   - Contraseña
   - Confirmación de contraseña
   - Teléfono
   - Dirección (opcional)
3. El usuario completa y envía el formulario
4. El sistema valida datos (email único, contraseña segura)
5. El sistema envía email de verificación
6. El usuario verifica su email
7. El sistema crea la cuenta con estado "Activo"
8. El sistema inicia sesión automáticamente
9. Fin del caso de uso

**Flujo principal (Registro por encargado):**
1. El encargado accede a "Gestionar Usuarios" → "Nuevo Usuario"
2. El sistema muestra formulario de registro:
   - Nombre completo
   - Email
   - Teléfono
   - Dirección
   - Tipo de usuario (Cliente regular/Cliente VIP)
   - Notas internas (opcional)
3. El encargado completa datos
4. El sistema genera contraseña temporal
5. El sistema envía credenciales al email del usuario
6. El sistema crea cuenta con estado "Pendiente activación"
7. Fin del caso de uso

---

#### **CU-25: Eliminar Usuario**
**Actor:** Encargado  
**Descripción:** El encargado elimina o desactiva una cuenta de usuario  
**Precondiciones:** 
- Encargado autenticado con permisos suficientes
- Usuario existe en el sistema
- Usuario no tiene pedidos activos pendientes

**Flujo principal:**
1. El encargado accede a "Gestionar Usuarios"
2. El sistema muestra lista de usuarios con filtros de búsqueda
3. El encargado selecciona usuario a eliminar
4. El sistema muestra detalles del usuario:
   - Información personal
   - Historial de pedidos
   - Estado de la cuenta
   - Última conexión
5. El encargado selecciona "Eliminar Usuario"
6. El sistema muestra diálogo de confirmación con advertencia
7. El encargado confirma la eliminación
8. El sistema realiza las siguientes acciones:
   - Cambia estado a "Eliminado" (soft delete)
   - Anonimiza datos personales según política
   - Mantiene historial de pedidos para registro
   - Envía notificación al usuario (opcional)
9. El sistema confirma eliminación exitosa
10. Fin del caso de uso

**Flujos alternativos:**
- 8a. Usuario tiene pedidos activos: el sistema solicita reasignación o cancelación primero
- 8b. Usuario tiene saldo pendiente: el sistema solicita liquidación primero
- 8c. Encargado cancela: vuelve a lista de usuarios

---

### Casos de Uso del Cocinero

<img width="712" height="215" alt="image" src="https://github.com/user-attachments/assets/b9c9228e-41cd-45ee-8c05-92ad74115cfd" />

#### **CU-26: Login Cocinero**
**Actor:** Cocinero  
**Descripción:** El cocinero accede al sistema de gestión de cocina  
**Precondiciones:** El cocinero tiene credenciales válidas asignadas  
**Flujo principal:**
1. El cocinero accede a la terminal de cocina
2. El sistema muestra formulario de login específico para cocina
3. El cocinero ingresa:
   - Usuario o ID de empleado
   - Contraseña
4. El sistema valida credenciales y rol de cocinero
5. El sistema muestra dashboard de cocina con:
   - Pedidos pendientes
   - Pedidos en preparación
   - Tiempos estimados
   - Alertas prioritarias
6. Fin del caso de uso

**Flujos alternativos:**
- 4a. Credenciales incorrectas: el sistema muestra "Acceso denegado" y registra intento
- 4b. Cocinero no tiene turno activo: el sistema muestra "Fuera de turno asignado"
- 4c. Terminal bloqueada: el sistema requiere desbloqueo por supervisor

---

#### **CU-37: Modificar Pedido** *(Para Cocinero)*
**Actor:** Cocinero  
**Descripción:** El cocinero realiza modificaciones a pedidos durante la preparación  
**Precondiciones:** 
- Cocinero autenticado
- Pedido en estado "En preparación" asignado al cocinero
- Modificación justificada y autorizada

**Flujo principal:**
1. Desde el dashboard de cocina, el cocinero selecciona un pedido en preparación
2. El sistema muestra detalles completos del pedido:
   - Productos solicitados
   - Personalizaciones
   - Tiempo transcurrido
   - Notas especiales del cliente
3. El cocinero selecciona "Marcar a Listo"
4. Una vez autorizado, el sistema:
   - Actualiza el pedido con las modificaciones para los operarios
   - Notifica al cliente (si configurado)
   - Registra la modificación en bitácora
5. El sistema confirma la modificación exitosa
6. Fin del caso de uso

---

### Casos de Uso del Operario

<img width="785" height="637" alt="image" src="https://github.com/user-attachments/assets/fb7c8c1c-e970-4106-b57d-b8f91d71bcbf" />


#### **CU-38: Login Operario**
**Actor:** Encargado  
**Descripción:** El encargado accede al sistema para gestionar operaciones diarias  
**Precondiciones:** El operario tiene credenciales válidas y turno activo  
**Flujo principal:**
1. El encargado accede al sistema desde terminal de encargado
2. El sistema muestra formulario de login con validación de turno
3. El operario ingresa:
   - ID de empleado
   - Contraseña
   - Turno actual (mañana/tarde/noche)
4. El sistema valida credenciales y horario de turno
5. El sistema muestra dashboard operativo con:
   - Resumen del día
   - Alertas pendientes
   - Tareas prioritarias
   - Estado del personal
6. Fin del caso de uso

**Flujos alternativos:**
- 4a. Turno incorrecto: sistema muestra "No está asignado a este turno"
- 4b. Encargado ya registrado: sistema muestra "Ya hay una sesión activa"
- 4c. Sistema en mantenimiento: sistema muestra "Sistema no disponible temporalmente"

---

#### **CU-39: Asignar Repartidor**
**Actor:** Operario  
**Descripción:** El operario asigna pedidos a repartidores disponibles  
**Precondiciones:** 
- Operario autenticado
- Pedido tiene que ser del tipo 'delivery'
- Repartidores disponibles con turno activo

**Flujo principal:**
1. El Operario accede a "Gestión dePedido" → "Asignar Repartidores"
2. El sistema muestra:
   - Lista de pedidos listos para entrega con:
     - Dirección de entrega
     - Tiempo de preparación
     - Prioridad (normal, express, VIP)
     - Tipo de pago
   - Lista de repartidores disponibles con:
     - Estado (disponible, en ruta, próximo a regresar)
     - Capacidad de carga actual
     - Zona de cobertura
     - Calificación promedio
3. El operario selecciona pedido y repartidor
4. El sistema sugiere rutas optimizadas y tiempo estimado
5. El encargado confirma asignación
6. El sistema:
   - Asigna pedido al repartidor
   - Cambia estado del pedido a "En reparto"
   - Notifica al repartidor (app/terminal)
   - Proporciona código de entrega
   - Actualiza ruta del repartidor
7. El sistema registra asignación con timestamp
8. Fin del caso de uso

**Flujos alternativos:**
- 3a. Repartidor rechaza asignación: sistema muestra razón y sugiere alternativo
- 3b. Pedido requiere vehículo especial: sistema filtra repartidores con equipamiento adecuado
- 3c. Zona de riesgo: sistema requiere confirmación adicional del encargado

**Reglas de negocio:**
- Repartidores pueden tener máximo 5 entregas simultáneas
- Pedidos VIP se asignan a repartidores con mayor calificación
- Zonas lejanas requieren pedido mínimo o costo adicional
- Asignación automática disponible para pedidos estándar

---

#### **CU-40: Enviar Pedido a Cocina**
**Actor:** Operario
**Descripción:** El operario envía o prioriza pedidos al área de cocina  
**Precondiciones:** 
- operario autenticado
- Pedido en estado "Recibido" o "Confirmado"
- Cocina operativa

**Flujo principal:**
1. El operario accede a "Pedidos" → "Pendientes de Cocina"
2. El sistema muestra lista de pedidos recibidos ordenados por:
   - Hora de recepción
   - Prioridad del cliente
   - Tipo de pedido (rápido/complejo)
   - Tiempo estimado de preparación
3. El operario selecciona pedido(s) para enviar a cocina
4. El sistema muestra:
   - Tiempo estimado total
   - Cocinero(s) recomendado(s) según especialidad
   - Posibles cuellos de botella en cocina
5. El operario confirma envío
6. El sistema:
   - Cambia estado a "En preparación"
   - Asigna a estación de cocina correspondiente
   - Notifica a cocineros asignados
   - Inicia temporizador de preparación
   - Actualiza tablero de cocina en tiempo real
7. El sistema muestra confirmación con:
   - Número de pedido
   - Cocinero asignado
   - Tiempo estimado de salida
8. Fin del caso de uso

**Flujos alternativos:**
- 5a. Cocina en capacidad máxima: sistema sugiere "Retrasar envío" o "Dividir pedido"
- 5b. Ingredientes faltantes: sistema alerta y sugiere alternativas o comunicación con cliente
- 5c. Pedido especial/complejo: sistema requiere confirmación de chef supervisor

---

#### **CU-41: Crear Caja del Día**
**Actor:** Operario 
**Descripción:** El operario abre, gestiona y cierra la caja registradora del día  
**Precondiciones:** 
- Operario autenticado con permisos de caja
- Turno recién iniciado o por finalizar
- Sistema de punto de venta operativo

**Flujo principal (Apertura de caja):**
1. Al inicio del turno, el operario selecciona "Caja" → "Abrir Caja"
2. El sistema solicita:
   - Número de caja (si hay múltiples)
   - Turno (mañana/tarde/noche)
   - Fondo inicial (efectivo verificado)
3. El operario ingresa fondos iniciales y confirma
4. El sistema:
   - Registra apertura con timestamp
   - Asigna número de cierre único
   - Bloquea cajas no autorizadas
   - Imprime ticket de apertura (opcional)
5. Caja queda disponible para operaciones

**Flujo principal (Cierre de caja):**
1. Al final del turno, el encargado selecciona "Caja" → "Cerrar Caja"
2. El sistema muestra resumen preliminar:
   - Ventas totales por tipo de pago
   - Número de transacciones
   - Devoluciones/anulaciones
   - Propinas recibidas
3. El operario ingresa:
   - Efectivo contado
   - Verificación de otros medios de pago
   - Observaciones (faltantes/sobrantes)
4. El sistema calcula:
   - Diferencia vs sistema (faltante/sobrante)
   - Total teórico vs real
   - Porcentaje de variación permitida
5. Si dentro de márgenes, el operario confirma cierre
6. El sistema:
   - Genera reporte detallado
   - Bloquea operaciones en esa caja
   - Registra cierre con firma digital
   - Envía reporte a administración
   - Imprime comprobante de cierre
7. Fin del caso de uso

**Reporte de cierre incluye:**
- Ventas por categoría de producto
- Métodos de pago desglosados
- Impuestos aplicados
- Descuentos otorgados
- Transacciones anuladas con motivo
- Firma digital del encargado

---

#### **CU-42: Modificar Stock**
**Actor:** Operario 
**Descripción:** El operario actualiza niveles de inventario y gestiona reposición  
**Precondiciones:** 
- Operario autenticado con permisos de inventario
- Acceso al área de almacén o sistema de inventario

**Flujo principal (Ajuste manual de stock):**
1. El operario accede a "Inventario" → "Gestión de Stock"
2. El sistema muestra:
   - Productos con stock bajo (alerta)
   - Productos próximos a vencer
   - Movimientos recientes de inventario
   - Valor total de inventario
3. El operario selecciona producto a modificar
4. El sistema muestra detalles actuales:
   - Stock actual según sistema
   - Stock físico (último conteo)
   - Mínimos y máximos establecidos
   - Proveedor principal
   - Costo unitario
5. El operario realiza ajuste indicando:
   - Cantidad nueva
   - Motivo (recepción, pérdida, ajuste, devolución)
   - Lote o fecha de caducidad (si aplica)
   - Ubicación en almacén
6. El sistema valida:
   - No valores negativos no justificados
   - Cantidades dentro de rangos razonables
   - Autorización para ajustes mayores
7. El operario confirma modificación
8. El sistema:
   - Actualiza niveles de stock
   - Registra movimiento en bitácora
   - Recalcula punto de reposición
   - Notifica si se activa orden de compra
   - Actualiza disponibilidad en menú digital
9. Fin del caso de uso

**Flujos alternativos:**
- **Recepción de mercancía:** Escanear productos recibidos vs orden de compra
- **Conteo cíclico:** Sistema guía por secciones del almacén
- **Transferencia entre sucursales:** Mover stock a otra ubicación
- **Baja por daño/vencimiento:** Registrar pérdidas justificadas

**Tipos de ajustes:**
- **Recepción:** Entrada de productos nuevos
- **Salida:** Por venta o uso en cocina
- **Ajuste:** Corrección de diferencias
- **Transferencia:** Movimiento entre ubicaciones
- **Devolución:** Retorno a proveedor

---

#### **CU-43: Mostrar Estadísticas**
**Actor:** Operario 
**Descripción:** El operario consulta reportes y métricas de desempeño del negocio  
**Precondiciones:** Operario autenticado con permisos de visualización  
**Flujo principal:**
1. El operario accede a "Reportes" → "Estadísticas"
2. El sistema muestra panel de control con pestañas:

   **Ventas del Día**
   - Ventas por día (gráfico)
   - Comparativa vs día anterior/mismo día semana pasada
   - Ticket promedio

3. El operario puede:
   - Filtrar por fechas específicas
   - Comparar períodos

4. El sistema actualiza datos en tiempo real (para métricas del día)
5. El encargado selecciona métricas relevantes para toma de decisiones
6. Fin del caso de uso

**Reportes disponibles para exportación:**
- Reporte diario de ventas
- Análisis de productividad del personal
- Control de inventario y mermas
- Satisfacción del cliente mensual
- Rentabilidad por producto/categoría
- Cumplimiento de metas establecidas

**Alertas configurables:**
- Ventas por debajo del objetivo
- Productos con stock crítico
- Tiempos de espera excedidos
- Quejas recurrentes
- Desviaciones en costos

### Casos de Uso del Repartidor

<img width="912" height="542" alt="image" src="https://github.com/user-attachments/assets/85352762-0758-451d-af56-356f32faeb79" />


#### **CU-44: Login Repartidor**
**Actor:** Repartidor  
**Descripción:** El repartidor accede a la aplicación móvil de entregas  
**Precondiciones:** El repartidor tiene credenciales válidas y está asignado a un turno activo  
**Flujo principal:**
1. El repartidor abre la aplicación móvil de entregas
2. El sistema muestra pantalla de login con opción de huella digital/facial
3. El repartidor ingresa:
   - Usuario o ID de repartidor
   - Contraseña
   - O utiliza autenticación biométrica
4. El sistema valida:
   - Credenciales correctas
   - Turno activo del repartidor
   - Estado del vehículo/equipo asignado
5. El sistema muestra dashboard de repartidor con:
   - Entregas asignadas
   - Rutas optimizadas
   - Estado de conexión GPS
   - Alertas importantes
6. Fin del caso de uso

**Flujos alternativos:**
- 4a. Sin conexión a internet: sistema permite login offline con validación local
- 4b. Vehículo no verificado: sistema solicita confirmación de vehículo asignado
- 4c. Licencia próxima a vencer: sistema muestra advertencia y documentación requerida


---

#### **CU-45: Mostrar Detalles Entrega**
**Actor:** Repartidor  
**Descripción:** El repartidor consulta información detallada de una entrega asignada  
**Precondiciones:** 
- Repartidor autenticado
- Tiene al menos una entrega asignada
- Conexión estable a internet

**Flujo principal:**
1. Desde el dashboard, el repartidor selecciona una entrega
2. El sistema muestra pantalla de detalles dividida en secciones:

   **Sección 1: Información del Pedido**
   - Número de pedido
   - Cliente (nombre y apellido inicial)
   - Hora de preparación estimada
   - Prioridad (normal, express, VIP)
   - Valor total del pedido
   - Tipo de pago (efectivo/tarjeta/pago online)

   **Sección 2: Detalles de Entrega**
   - Dirección completa con mapa interactivo
   - Piso/departamento (si aplica)
   - Instrucciones de acceso especiales
   - Punto de referencia cercano
   - Foto del lugar (si disponible)
   - Restricciones de horario de entrega

   **Sección 3: Productos a Entregar**
   - Lista de productos con cantidades
   - Productos fríos/calientes identificados
   - Empaques especiales requeridos
   - Accesorios incluidos (cubiertos, servilletas, etc.)
   - Notas del cliente sobre la entrega

   **Sección 4: Información del Cliente**
   - Teléfono de contacto (parcialmente oculto)
   - Historial de entregas previas
   - Preferencias de entrega conocidas
   - Nivel de cliente (regular, VIP, nuevo)
   - Instrucciones de no llamar/llamar antes

3. El repartidor puede interactuar con:
   - Llamar al cliente (botón directo)
   - Enviar mensaje predefinido
   - Ver ruta en Google Maps/Waze
   - Marcar problemas con la entrega
   - Tomar foto del lugar para futuras referencias
4. Fin del caso de uso

**Información sensible protegida:**
- Número de teléfono completo solo visible después de intento de entrega fallido
- Dirección exacta revelada progresivamente según proximidad
- Historial de pagos y datos financieros ocultos
- Comentarios negativos del cliente filtrados

---

#### **CU-46: Crear Entrega**
**Actor:** Repartidor  
**Descripción:** El repartidor inicia el proceso de entrega y actualiza su estado  
**Precondiciones:** 
- Repartidor autenticado
- Entrega asignada por el encargado
- GPS activado y funcionando

**Flujo principal:**
1. El repartidor selecciona "Iniciar Entrega" en una entrega asignada
2. El sistema solicita confirmaciones:
   - Verificación de productos (checklist visual)
   - Estado de equipos de transporte (termo, bolsas, etc.)
   - Documentación requerida (facturas, recibos)
3. El sistema:
   - Cambia estado a "En camino"
   - Inicia temporizador de entrega
   - Activa seguimiento GPS en tiempo real
   - Notifica al cliente que el repartidor salió
   - Proporciona estimación de llegada al cliente
4. Durante el trayecto, el sistema:
   - Monitorea ruta y sugiere alternativas por tráfico
   - Notifica al cliente cuando el repartidor está cerca (5-10 min)
   - Permite al repartidor enviar actualizaciones de estado
5. Al llegar al destino, el repartidor selecciona "Entregado"
6. El sistema manda correo de confirmación de entrega al cliente
7. Fin del caso de uso

**Flujos alternativos:**
- **Entrega con código:** Sistema genera código único que cliente debe proporcionar
- **Entrega sin contacto:** Sistema guía para dejar en lugar designado y tomar foto como comprobante
- **Entrega a recepción/portería:** Sistema permite registrar persona que recibe y firma digital


### Reglas de Negocio

#### 1. REGLAS GENERALES DEL SISTEMA

##### 1.1. Acceso y Seguridad
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RG-01** | Autenticación obligatoria | Todo acceso al sistema requiere autenticación válida | Sistema completo |
| **RG-02** | Roles bien definidos | Cada usuario tiene un rol específico con permisos limitados | Todos los actores |
| **RG-03** | Sesión de 30 minutos | Sesiones inactivas expiran después de 30 minutos | Todos los usuarios |
| **RG-04** | Bloqueo por intentos | 3 intentos fallidos bloquean cuenta por 15 minutos | Login |
| **RG-05** | HTTPS obligatorio | Todas las comunicaciones deben ser encriptadas | Sistema completo |
| **RG-06** | Auditoría de acciones | Todas las acciones críticas se registran en bitácora | Sistema completo |

##### 1.2. Horarios y Disponibilidad
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RG-07** | Horario de operación | Sistema solo acepta pedidos en horario configurado | Pedidos |
| **RG-08** | Cierre automático | Pedidos se desactivan 30 min antes del cierre | Pedidos |
| **RG-09** | Días festivos | Horarios especiales para días festivos configurados | Sistema completo |
| **RG-10** | Mantenimiento programado | Sistema notifica con 24h de anticipación mantenimientos | Sistema completo |

---

#### 2. REGLAS DEL CLIENTE

##### 2.1. Registro y Cuenta
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RC-01** | Email único | No pueden existir dos cuentas con el mismo email | Registro |
| **RC-02** | Verificación obligatoria | Cuenta activa solo después de verificar email | Registro |
| **RC-03** | Contraseña segura | Mínimo 8 caracteres con mayúscula, minúscula y número | Registro |
| **RC-04** | Edad mínima | Clientes deben ser mayores de 18 años o tener autorización | Registro |
| **RC-05** | Dirección válida | Dirección debe ser verificable y dentro de zona de cobertura | Registro/Pedidos |

##### 2.2. Pedidos y Pagos
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RC-06** | Pedido mínimo | Pedidos deben superar el mínimo establecido (ej: $5.00) | Crear pedido |
| **RC-07** | Propina estándar | Propina sugerida del 10%, modificable por cliente | Finalizar pedido |
| **RC-08** | Cancelación gratuita | Cancelación gratis hasta 5 minutos después del pedido | Cancelar pedido |
| **RC-09** | Cancelación con costo | Después de 5 minutos, cancelación tiene costo del 20% | Cancelar pedido |
| **RC-10** | No cancelación | Pedidos en preparación no pueden cancelarse | Cancelar pedido |
| **RC-11** | Pago anticipado | Pedidos mayores a $50 requieren pago anticipado | Finalizar pedido |
| **RC-12** | Límite de pedidos | Máximo 3 pedidos activos simultáneos por cliente | Crear pedido |
| **RC-13** | Tiempo máximo espera | Pedidos cancelados automáticamente después de 60 min sin pago | Sistema |

##### 2.3. Descuentos y Promociones
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RC-14** | Un código por pedido | Solo un código promocional aplicable por pedido | Finalizar pedido |
| **RC-15** | No acumulable | Descuentos no son acumulables entre sí | Finalizar pedido |
| **RC-16** | Validez limitada | Códigos expiran en fecha establecida | Finalizar pedido |
| **RC-17** | Uso único | Códigos de un solo uso no pueden reutilizarse | Finalizar pedido |
| **RC-18** | Restricción horaria | Algunas promociones solo en horarios específicos | Finalizar pedido |

---

#### 3. REGLAS DEL ADMINISTRADOR/ENCARGADO

##### 3.1. Gestión de Personal
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RA-01** | Jerarquía de permisos | Permisos escalonados según nivel de acceso | Gestión personal |
| **RA-02** | Auto-exclusión | Administrador no puede eliminarse a sí mismo | Eliminar encargado |
| **RA-03** | Mínimo un admin | Siempre debe haber al menos un administrador activo | Sistema |
| **RA-04** | Contraseña temporal | Contraseñas temporales expiran en 24 horas | Crear encargado |
| **RA-05** | Turnos superpuestos | Empleados no pueden tener turnos superpuestos | Gestión horarios |

##### 3.2. Gestión de Productos
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RA-06** | Precio mínimo | Productos no pueden costar menos del costo + 20% | Crear producto |
| **RA-07** | Stock mínimo | Alertas cuando stock baja del 10% del máximo | Modificar stock |
| **RA-08** | Cambio de precio histórico | Cambios de precio mayores al 15% requieren aprobación | Modificar producto |
| **RA-09** | Productos descontinuados | Productos descontinuados no aparecen en menú activo | Gestionar menú |
| **RA-10** | Categorías obligatorias | Todo producto debe pertenecer a al menos una categoría | Crear producto |

##### 3.3. Caja y Finanzas
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RA-11** | Fondo inicial verificado | Fondo inicial debe ser verificado por dos personas | Crear caja |
| **RA-12** | Margen de error | Diferencia máxima permitida en cierre: ±0.5% de ventas | Cerrar caja |
| **RA-13** | Reporte diario obligatorio | Cierre de caja debe generar reporte diario | Cerrar caja |
| **RA-14** | Anulaciones justificadas | Anulaciones requieren motivo y aprobación | Operaciones caja |
| **RA-15** | Devoluciones documentadas | Devoluciones requieren evidencia y firma del cliente | Operaciones caja |

##### 3.4. Estadísticas y Reportes
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RA-16** | Privacidad de datos | Datos personales anonimizados en reportes públicos | Mostrar estadísticas |
| **RA-17** | Retención de datos | Datos conservados por mínimo 2 años para auditoría | Sistema |
| **RA-18** | Métricas críticas | 5 métricas críticas monitoreadas diariamente | Mostrar estadísticas |
| **RA-19** | Alertas automáticas | Sistema genera alertas cuando métricas caen bajo umbral | Sistema |

---

#### 4. REGLAS DEL COCINERO

##### 4.1. Preparación de Pedidos
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RK-01** | Tiempo estándar | Tiempo máximo de preparación: 20 min por pedido estándar | Preparar pedido |
| **RK-02** | Prioridad VIP | Pedidos VIP tienen prioridad absoluta | Asignar pedido |
| **RK-03** | Capacidad máxima | Máximo 5 pedidos simultáneos por cocinero | Asignar pedido |
| **RK-04** | Secuencia FIFO | Pedidos procesados en orden de llegada (excepto VIP) | Preparar pedido |
| **RK-05** | Verificación final | Todo pedido verificado antes de marcar como listo | Marcar pedido listo |

##### 4.2. Gestión de Ingredientes
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RK-06** | Reporte inmediato | Falta de ingredientes debe reportarse inmediatamente | Reportar problema |
| **RK-07** | Sustitución autorizada | Solo sustituciones pre-aprobadas permitidas | Modificar pedido |
| **RK-08** | Control de calidad | Productos con calidad deficiente no deben usarse | Preparar pedido |
| **RK-09** | Medidas estándar | Recetas deben seguir medidas estándar exactas | Consultar receta |
| **RK-10** | Temperaturas seguras | Alimentos deben mantenerse en temperaturas seguras | Preparar pedido |

##### 4.3. Turnos y Productividad
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RK-11** | Eficiencia mínima | 85% de eficiencia requerida (tiempo real vs estimado) | Cerrar turno |
| **RK-12** | Limpieza verificada | Área debe ser verificada limpia antes de cerrar turno | Cerrar turno |
| **RK-13** | Equipo verificado | Equipo verificado funcionando al inicio de turno | Login cocinero |
| **RK-14** | Especialidades | Solo cocineros certificados pueden preparar platos especiales | Asignar pedido |

---

#### 5. REGLAS DEL REPARTIDOR

##### 5.1. Entrega de Pedidos
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RR-01** | Tiempo máximo entrega | Máximo 45 minutos desde salida hasta entrega | Crear entrega |
| **RR-02** | Verificación obligatoria | Verificar pedido completo antes de salir | Crear entrega |
| **RR-03** | GPS activo | GPS debe estar activo durante toda la entrega | Sistema |
| **RR-04** | Contacto con cliente | Intentar contacto 2 veces antes de marcar fallido | Reportar problema |
| **RR-05** | Espera en domicilio | Máximo 5 minutos de espera en domicilio | Confirmar entrega |

##### 5.2. Pagos y Cobranza
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RR-06** | Cambio exacto | Solo se da cambio exacto, repartidor no lleva efectivo | Confirmar entrega |
| **RR-07** | Pago verificado | Pagos en efectivo verificados con cliente | Confirmar entrega |
| **RR-08** | Recibo obligatorio | Entregar recibo en todas las transacciones | Confirmar entrega |
| **RR-09** | Límite de efectivo | Máximo $50 en efectivo por repartidor | Sistema |
| **RR-10** | Depósito diario | Efectivo depositado al final de cada turno | Cerrar turno |

##### 5.3. Seguridad y Vehículos
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RR-11** | Vehículo asegurado | Vehículo debe tener seguro vigente | Login repartidor |
| **RR-12** | Licencia vigente | Licencia de conducir vigente requerida | Login repartidor |
| **RR-13** | Equipo de seguridad | Casco (motociclistas) y chaleco reflectante obligatorio | Sistema |
| **RR-14** | Mantenimiento preventivo | Vehículo verificado semanalmente | Sistema |
| **RR-15** | Ruta optimizada | Sistema optimiza rutas para eficiencia | Mostrar detalles |

##### 5.4. Atención al Cliente
| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RR-16** | Protocolo de entrega | Saludo estándar y verificación de identidad | Confirmar entrega |
| **RR-17** | Uniforme obligatorio | Uniforme completo y limpio durante entregas | Sistema |
| **RR-18** | Calificación mínima | Calificación promedio mínima de 4.0/5.0 requerida | Sistema |
| **RR-19** | Quejas limitadas | Máximo 2 quejas justificadas por mes | Sistema |
| **RR-20** | Reincidencia positiva | Clientes recurrentes reciben trato preferencial | Sistema |

---

#### 6. REGLAS DE INVENTARIO Y STOCK

| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RI-01** | Rotación mínima | Productos con rotación menor a 0.5 se revisan | Modificar stock |
| **RI-02** | Caducidad próxima | Productos con 7 días a caducar se descuentan | Sistema |
| **RI-03** | Conteo cíclico | Conteo físico semanal de productos críticos | Modificar stock |
| **RI-04** | Pérdidas máximas | Pérdidas mayores al 2% requieren investigación | Modificar stock |
| **RI-05** | Reorden automático | Reorden cuando stock llega al punto de reposición | Sistema |

---

#### 7. REGLAS DE FACTURACIÓN E IMPUESTOS

| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RF-01** | Facturación electrónica | Facturación electrónica obligatoria para ventas > $100 | Sistema |
| **RF-02** | Retención de IVA | Retención aplicada según normativa vigente | Sistema |
| **RF-03** | Comprobantes numerados | Comprobantes deben ser secuenciales y auditables | Sistema |
| **RF-04** | Archivo digital | Comprobantes archivados digitalmente por 5 años | Sistema |
| **RF-05** | Reportes SAT | Reportes generados automáticamente según calendario | Sistema |

---

#### 8. REGLAS DE CALIDAD Y SATISFACCIÓN

| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RCAL-01** | Tiempo de respuesta | Quejas atendidas en máximo 24 horas | Sistema |
| **RCAL-02** | Garantía de satisfacción | Reemplazo o devolución si cliente no satisfecho | Sistema |
| **RCAL-03** | Encuesta post-venta | Encuesta enviada automáticamente después de entrega | Sistema |
| **RCAL-04** | Programa lealtad | Clientes recurrentes reciben beneficios escalonados | Sistema |
| **RCAL-05** | Estándares de servicio | Protocolos de servicio estandarizados para consistencia | Sistema |

---

#### 9. REGLAS DE ESCALAMIENTO Y EXCEPCIONES

| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RE-01** | Aprobación niveles | Cambios críticos requieren aprobación por niveles | Sistema |
| **RE-02** | Excepciones documentadas | Todas las excepciones deben documentarse | Sistema |
| **RE-03** | Límite de excepciones | Máximo 5 excepciones por día por encargado | Sistema |
| **RE-04** | Escalamiento automático | Problemas no resueltos en 15 min escalan automáticamente | Sistema |
| **RE-05** | Registro de incidentes | Todos los incidentes registrados con seguimiento | Sistema |

---

#### 10. REGLAS DE PRIVACIDAD Y PROTECCIÓN DE DATOS

| ID | Regla | Descripción | Aplicación |
|---|---|---|---|
| **RP-01** | GDPR/LOPD compliance | Cumplimiento con regulaciones de protección de datos | Sistema |
| **RP-02** | Anonimización | Datos personales anonimizados después de 2 años | Sistema |
| **RP-03** | Consentimiento explícito | Consentimiento explícito para marketing requerido | Sistema |
| **RP-04** | Derecho al olvido | Clientes pueden solicitar eliminación de sus datos | Sistema |
| **RP-05** | Encriptación de datos | Datos sensibles encriptados en reposo y tránsito | Sistema |

---

#### TABLA RESUMEN DE PRIORIDADES

| Prioridad | Reglas | Impacto | Frecuencia de aplicación |
|-----------|---------|---------|--------------------------|
| **Crítica** | RG-01, RG-05, RC-01, RC-03, RA-01, RA-11, RR-11, RF-01, RP-01 | Alto - Bloquea operaciones | Constante |
| **Alta** | RG-04, RC-06, RC-10, RA-06, RA-12, RK-01, RK-03, RR-01, RR-06 | Medio - Afecta calidad | Diaria |
| **Media** | RG-07, RC-08, RC-16, RA-08, RA-16, RK-06, RK-11, RR-16, RI-01 | Bajo - Mejora procesos | Semanal |
| **Baja** | RC-17, RA-18, RK-14, RR-18, RCAL-03, RE-03 | Mínimo - Optimización | Mensual |