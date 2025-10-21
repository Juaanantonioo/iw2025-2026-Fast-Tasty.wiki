# Planteamiento del problema

## ✅ Requisitos funcionales (MVP)

### Front-office (cliente)

- **Explorar carta** por categorías y **buscar** productos.
- **Ver detalle de producto** con descripción y precio
- **Añadir al carrito**, editar cantidades y eliminar.
- **Calcular total** (subtotal + envío).
- **Checkout** con:
    - Datos de contacto y **dirección de entrega**.
    - **Franja horaria** u “ahora”.
    - **Método de pago**: contra reembolso o **simulado ( Ya que no meteremos tarjetas reales)**.
- **Confirmación de pedido** y **seguimiento de estado**: Recibido → En preparación → En reparto → Entregado.
- **Cuenta opcional** (registro/login) o **checkout como invitado**.
- **Cancelar pedido** por el cliente mientras esté en estado “Recibido”.

### Back-office (negocio)

- **Autenticación** de **ADMIN/STAFF**.
- **Gestión de catálogo**:
    - Categorías: alta/edición/activación (marcar visible o no visible en la carta).
    - Productos: alta/edición/activación, precio, imagen.
- **Gestión de pedidos**:
    - Listado en tiempo real.
    - Cambio de estado y tiempo estimado.
    - Búsqueda por fecha/estado.
- **Configuración del local**:
    - Horarios de apertura/recepción de pedidos.
    - Radio de reparto / códigos postales.
    - Gastos de envío e impuestos.
- **Métricas básicas**: nº de pedidos, ticket medio, top productos (día/semana).

### Evolutivos (opcionales)

- Pago real (Stripe/PayPal).
- Notificaciones (email/SMS) por cambio de estado.
- Multi-tienda y roles por tienda.
- Cupones y programa de fidelización.

---

## 🛡️ Requisitos no funcionales

- **Tecnología**: Java 25 , Spring Boot 3, Vaadin 24+, MySQL (prod), Maven, IntelliJ.
- **Rendimiento**:
- **Disponibilidad**:
- **Seguridad**:
    - **Autenticación de doble factor**
    - **Contraseñas robustas**
    - **Validación de entrada** y control de sesión (cookies).
- **Persistencia**:
- **Calidad**:
- **Usabilidad**: responsive; flujo de compra ≤ **4 pantallas**; accesibilidad básica (labels, foco, contraste).
- **Observabilidad**: logs estructurados (JSON o MDC con correlation-id) y métricas simples.
- **Internacionalización**: textos externalizados (es/en) preparado, aunque MVP en **es**.
- **Licencia**: **MIT**; repo público y documentación mínima en Wiki.
- **Privacidad**: datos personales solo para la entrega y comunicación del pedido; no compartir con terceros.

# 🎭 Diagrama de casos de uso (Mermaid)

> Pega tal cual en Notion dentro de un bloque ```mermaid
> 

```mermaid
flowchart LR
    %% Actores
    Cliente["Cliente"];
    Admin["Admin/Staff"];
    Pago["Pasarela de Pago"];
    Notif["Sistema de Notificaciones"];

    %% Sistema dividido para mayor claridad
    subgraph Sistema_FastFood ["Sistema FastFood"]
        direction LR

        %% Bloque Front-Office
        subgraph FrontOffice ["Front-Office"]
            direction LR
            UC_Carta((Explorar carta));
            UC_Buscar((Buscar productos));
            UC_Detalle((Personalizar producto));
            UC_Carrito((Gestionar carrito));
            UC_Total((Calcular total));
            UC_Checkout((Checkout));
            UC_Pago((Pago simulado));
            UC_Confirm((Confirmación de pedido));
            UC_Tracking((Seguimiento de pedido));
            UC_Login((Registro/Login opcional));
            UC_Cancel((Cancelar pedido));
        end

        %% Bloque Back-Office
        subgraph BackOffice ["Back-Office (Admin)"]
            direction LR
            UC_AdminLogin((Login back-office));
            UC_Cat((Gestionar categorías));
            UC_Prod((Gestionar productos));
            UC_Mod((Gestionar modificadores));
            UC_Pedidos((Ver/filtrar pedidos));
            UC_UpdateEstado((Actualizar estado));
            UC_Config((Configurar horarios y reparto));
            UC_Tasas((Gastos envío e impuestos));
            UC_Metricas((Métricas básicas));
        end
    end

    %% Conexiones Cliente
    Cliente --> UC_Carta;
    Cliente --> UC_Buscar;
    Cliente --> UC_Detalle;
    Cliente --> UC_Carrito;
    Cliente --> UC_Total;
    Cliente --> UC_Checkout;
    Cliente --> UC_Confirm;
    Cliente --> UC_Tracking;
    Cliente --> UC_Login;
    Cliente --> UC_Cancel;

    %% Pago simulado
    UC_Checkout --> UC_Pago;
    Pago --> UC_Pago;

    %% Conexiones Admin
    Admin --> UC_AdminLogin;
    Admin --> UC_Cat;
    Admin --> UC_Prod;
    Admin --> UC_Mod;
    Admin --> UC_Pedidos;
    Admin --> UC_UpdateEstado;
    Admin --> UC_Config;
    Admin --> UC_Tasas;
    Admin --> UC_Metricas;

    %% Relaciones adicionales
    UC_UpdateEstado -. "envía aviso" .-> Notif;
    UC_Confirm -. "envía aviso" .-> Notif;

    %% Inclusiones / Extensiones
    UC_Carrito -. "incluye" .-> UC_Total;
    UC_Checkout -. "incluye" .-> UC_Total;
    UC_Cancel -. "extiende" .-> UC_Pedidos;

```

---