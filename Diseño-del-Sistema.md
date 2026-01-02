## Diagrama de código UML

Este diagrama muestra la estructura del código siguiendo una separación por capas:

- **Views (Vaadin)**: contienen la interfaz y la navegación. Desde aquí se invocan operaciones de negocio.
- **Service**: implementa la lógica de negocio (gestión de pedidos, usuarios, menú, caja, etc.). Actúa como intermediario entre la vista y el acceso a datos.
- **Repository (Spring Data JPA)**: encapsula el acceso a la base de datos mediante interfaces, evitando que las vistas accedan directamente a persistencia.

Las flechas representan dependencias de uso. En la parte inferior se incluyen ejemplos concretos de flujo para las vistas más relevantes como son los pedidos, stock, etc.

También añadir que he incluido lo más relevante del proyecto en este diagrama.

## Diagrama
![Diagrama sin título (1)](https://github.com/user-attachments/assets/213c7285-9283-4148-ab74-6771b2f7dd15)



## Diagrama de clases del dominio

<img width="1760" height="1360" alt="Clase UML (1)" src="https://github.com/user-attachments/assets/9936284f-e8f1-4e68-b024-2d84c93dd54f" />


**Suposiciones del diagrama:**

Un Usuario realiza uno o más Pedidos.

Un Pedido tiene una Factura.

Un Operario cierra una Caja pero una Caja la pueden cerrar entre varios Operarios.

Un Admin crea un Cliente (cliente en el diagrama se denota como restaurante particular).

Una LineaPedido pide un Producto pero un Producto puede ser pedido por más de una LineaPedido.

Un Producto pertenece a una Categoría.

Un Producto puede tener más de un Alergeno.



**Atributos derivados:**

- **/Importe** = Cantidad * Precio (Clase LineaPedido)
- **/TotalProd** = Suma del atributo Cantidad de todos los objetos LineaPedido del Pedido (Clase Pedido)
- **/Total** = Suma del atributo /Importe de la clase LineaPedido de todos los objetos de LineaPedido del Pedido (Clase Pedido)


## **Diagrama de arquitectura física**

En este diagrama se representa el despliegue físico de la aplicación y la comunicación entre sus componentes principales.

- **Cliente**: el usuario accede desde un **navegador web**, consumiendo la interfaz construida con **Vaadin**.  
- **Servidor**: la aplicación se ejecuta como un servicio **Java (Spring Boot + Vaadin)**. La autenticación y autorización se gestionan con **Spring Security**. La lógica de negocio se organiza en **servicios**  y el acceso a datos se realiza mediante **repositorios (Spring Data JPA)**.  
- **Base de datos**: persistencia en **MySQL**, donde se almacenan entidades como pedidos, usuarios, cierres de caja, productos, etc.

### **Comunicación**
- **Cliente → Servidor**: petición web **HTTP** (en nuestro despliegue la aplicación expone el servicio en el **puerto 5000**).  
- **Servidor → MySQL**: conexión a base de datos mediante **JDBC** (a través del datasource y JPA/Hibernate).


<img width="1340" height="486" alt="image" src="https://github.com/user-attachments/assets/c58c6f75-a905-49e2-ac94-a7e8cecf2871" />


## Diagrama de contexto C4

Este diagrama (Nivel 1 del modelo C4) define los límites del sistema software, situando a la **App de Pedidos Web** como el nodo central de la operación. Muestra las interacciones con los distintos perfiles de usuario y las dependencias con sistemas externos.

- **Actores (Usuarios)**:
    - **Cliente**: Inicia el flujo realizando pedidos (delivery/takeaway).
    - **Gestión**: El **Administrador** y el **Encargado** configuran el sistema y supervisan el negocio.
    - **Operativa**: El **Operario** gestiona la caja y mostrador, el **Cocinero** recibe comandas en pantalla (KDS) y el **Repartidor** consulta rutas.
- **Sistemas Externos**:
    - **Pasarela de Pagos**: Procesa las transacciones económicas online.
    - **Google Maps API**: Provee geolocalización y cálculo de distancias para el reparto.
    - **Servicios de Infraestructura**: Envío de correos electrónicos (notificaciones) y conexión con **Impresoras** para tickets físicos.

<img width="1760" height="1360" alt="image" src="https://github.com/user-attachments/assets/47a3445a-8b75-4617-84ff-ecdea65f3482" />


## Diagrama de Contenedores C4

Diagrama de arquitectura que muestra los componentes ejecutables (contenedores) del sistema Fast&Tasty, sus responsabilidades y cómo se comunican entre sí.

###  Contenedores Principales

####  1. Interfaz Fast&Tasty (Frontend Web)    
**Responsabilidades**:
- Interfaces específicas para cada rol de usuario
- Comunicación con backend
- Gestión de sesiones en el cliente
- Diseño responsive (móvil/tablet/desktop)

####  2. Backend Fast&Tasty (Backend Web)  
**Responsabilidades**:
- Procesar toda la lógica de negocio
- Autenticación y autorización por roles
- Comunicación con base de datos
- Integración con servicios externos

**Endpoints principales**:
 - Login y registro
 - Gestión de pedidos
 - Catálogo de productos
 - Gestión de usuarios

####  3. Fast&Tasty_ID (Base de Datos) 
**Tecnología**: MySQL 
**Almacena**:
- Información de usuarios y permisos
- Historial completo de pedidos
- Catálogo de productos y precios
- Inventario y existencias
- Reportes y estadísticas

###  Sistemas Externos Integrados

####  1. Sistema de Pago (Simulación)
- Procesamiento de pagos con tarjeta
- Gestión de reembolsos y devoluciones
- Seguridad PCI-DSS compliant
- **API REST** con autenticación por tokens

####  2. Google Maps API
- Visualización de ubicación del restaurante
- Tiempos estimados de entrega

####  3. Servicio de Notificaciones
- Envío de emails de confirmación
- Envío de emails con datos del pedido o de reserva

![Diagrama de contenedores](https://github.com/user-attachments/assets/02fb35d7-4899-4482-9b98-1b7c525a7a1e)

## Diagrama de componentes C4

Este documento presenta el Diagrama de Componentes C4 del sistema Fast&Tasty. El diagrama describe la estructura interna del Backend Spring Boot y la Interfaz de Usuario Vaadin, descomponiendo cada contenedor en sus componentes de software fundamentales, sus responsabilidades y las relaciones clave entre ellos.

### Contenedores del Sistema
El sistema se compone de dos partes principales:

#### Backend Spring Boot
- **Tecnología**: Java, Spring Boot
- **Función**: Lógica de negocio, datos y API
- **Componentes**: Servicios, Repositorios, Entidades

```mermaid
graph TB
    subgraph "Backend Fast&Tasty (Contenedor: Aplicación Spring Boot)"
        subgraph L1_Services["Capa de Servicio"]
            OrderService[OrderService]
            ProductService[ProductService]
            UserService[UserService]
            MenuService[MenuService]
            BookingService[BookingService]
            CartService[CartService]
            CashService[CashService]
            FoodTypeService[FoodTypeService]
            EmailService[EmailService]
            TwoFactorService[TwoFactorService]
        end
        
        subgraph L2_Repositories["Capa de Repositorio"]
            OrderRepository[OrderRepository]
            ProductRepository[ProductRepository]
            UserRepository[UserRepository]
            FoodTypeRepository[FoodTypeRepository]
            AllergenRepository[AllergenRepository]
            CashClosureRepository[CashClosureRepository]
        end
        
        subgraph L3_Model["Modelo de Dominio"]
            UserEntity[User]
            ProductEntity[Product]
            OrderEntity[Order]
            OrderItem[OrderItem]
            FoodType[FoodType]
            Allergen[Allergen]
            Booking[Booking]
            CashClosure[CashClosure]
            EmailConfig[EmailConfig]
            OrderType[OrderType]
        end
    end
    
    subgraph Ext["Externos"]
        Database[(MySQL Database)]
        SMTP_Server[SMTP Server]
        FrontendVaadin[Frontend Vaadin]
    end
    
    FrontendVaadin --> OrderService
    FrontendVaadin --> UserService
    FrontendVaadin --> ProductService
    FrontendVaadin --> MenuService
    
    OrderService --> OrderRepository
    ProductService --> ProductRepository
    UserService --> UserRepository
    MenuService --> ProductRepository
    MenuService --> FoodTypeRepository
    BookingService --> OrderRepository
    CartService --> ProductRepository
    CartService --> OrderRepository
    CashService --> CashClosureRepository
    CashService --> OrderRepository
    FoodTypeService --> FoodTypeRepository
    EmailService --> EmailConfig
    TwoFactorService --> UserRepository
    
    OrderService --> CartService
    OrderService --> EmailService
    CartService --> ProductService
    CashService --> OrderService
    
    OrderRepository --> OrderEntity
    ProductRepository --> ProductEntity
    UserRepository --> UserEntity
    FoodTypeRepository --> FoodType
    AllergenRepository --> Allergen
    CashClosureRepository --> CashClosure
    
    OrderEntity --> Database
    ProductEntity --> Database
    UserEntity --> Database
    FoodType --> Database
    Allergen --> Database
    CashClosure --> Database
    Booking --> Database
    
    EmailService --> SMTP_Server
```

#### Frontend Vaadin
- **Tecnología**: Vaadin (Java para web)
- **Función**: Interfaz de usuario web
- **Componentes**: Vistas por rol, utilidades

```mermaid
graph TB
    subgraph "Interfaz Fast&Tasty (Contenedor: Aplicación Vaadin)"
        subgraph L2_Core["Componentes Núcleo"]
            AppShell[AppShell]
            MainLayout[MainLayout]
            FastFoodManager[FastFoodManager]
            DataLoader[DataLoader]
        end
        
        subgraph L3_Views["Vistas por Rol"]
            subgraph L3_1_Auth["Autenticación"]
                LoginView[LoginView]
                RegisterView[RegisterView]
                WelcomeView[WelcomeView]
            end
            
            subgraph L3_2_Client["Cliente"]
                CartaView[CartaView]
                CarritoView[CarritoView]
                ProductView[ProductView]
                MyOrdersView[MyOrdersView]
                ProfileView[ProfileView]
                ClientOrdersView[ClientOrdersView]
            end
            
            subgraph L3_3_Admin["Administrador"]
                AdminHomeView[AdminHomeView]
                AdminUsersView[AdminUsersView]
                AdminManagersView[AdminManagersView]
                AdminFoodTypeView[AdminFoodTypeView]
            end
            
            subgraph L3_4_Manager["Encargado"]
                ManagerHomeView[ManagerHomeView]
                ManagerUsersView[ManagerUsersView]
            end
            
            subgraph L3_5_Operator["Operario"]
                OperatorHomeView[OperatorHomeView]
                OperatorOrdersView[OperatorOrdersView]
                OperatorCashView[OperatorCashView]
                OperatorStockView[OperatorStockView]
                OperatorStatsView[OperatorStatsView]
            end
            
            subgraph L3_6_Cook["Cocinero"]
                CookHomeView[CookHomeView]
                CookOrdersView[CookOrdersView]
            end
            
            subgraph L3_7_Delivery["Repartidor"]
                DeliveryHomeView[DeliveryHomeView]
                DeliveryOrdersView[DeliveryOrdersView]
            end
        end
        
        subgraph L4_Utils["Utilidades"]
            CartSession[CartSession]
            CashUiUtil[CashUiUtil]
        end
    end
    
    subgraph Ext["Externos"]
        VaadinFramework[Vaadin Framework]
        SpringBackend[Backend Spring]
        Browser[Navegador Web]
    end
    
    Browser --> FastFoodManager
    FastFoodManager --> AppShell
    AppShell --> MainLayout
    
    LoginView --> MainLayout
    RegisterView --> MainLayout
    CartaView --> MainLayout
    AdminHomeView --> MainLayout
    ManagerHomeView --> MainLayout
    OperatorHomeView --> MainLayout
    CookHomeView --> MainLayout
    DeliveryHomeView --> MainLayout
    
    CarritoView --> CartSession
    OperatorCashView --> CashUiUtil
    
    CartaView --> SpringBackend
    MyOrdersView --> SpringBackend
    AdminUsersView --> SpringBackend
    OperatorOrdersView --> SpringBackend
    CookOrdersView --> SpringBackend
    DeliveryOrdersView --> SpringBackend
    
    MainLayout --> VaadinFramework
    AppShell --> VaadinFramework
    
    DataLoader --> SpringBackend

```
