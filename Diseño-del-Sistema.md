
<img width="5740" height="5835" alt="diagrama_de_contexto" src="https://github.com/user-attachments/assets/1fba12a8-12b2-48dc-99f4-bd2549aeb89c" />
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


## Diagrama de contexto

Este diagrama (Nivel 1 del modelo C4) define los límites del sistema software, situando a la **App de Pedidos Web** como el nodo central de la operación. Muestra las interacciones con los distintos perfiles de usuario y las dependencias con sistemas externos.

- **Actores (Usuarios)**:
    - **Cliente**: Inicia el flujo realizando pedidos (delivery/takeaway).
    - **Gestión**: El **Administrador** y el **Encargado** configuran el sistema y supervisan el negocio.
    - **Operativa**: El **Operario** gestiona la caja y mostrador, el **Cocinero** recibe comandas en pantalla (KDS) y el **Repartidor** consulta rutas.
- **Sistemas Externos**:
    - **Pasarela de Pagos**: Procesa las transacciones económicas online.
    - **Google Maps API**: Provee geolocalización y cálculo de distancias para el reparto.
    - **Servicios de Infraestructura**: Envío de correos electrónicos (notificaciones) y conexión con **Impresoras** para tickets físicos.

El sistema orquesta el flujo de información entre la sala, la cocina y la logística de reparto.

<img width="5740" height="5835" alt="diagrama_de_contexto" src="https://github.com/user-attachments/assets/587b0a54-970c-4fc4-8316-ddfe8d2be72a" />




