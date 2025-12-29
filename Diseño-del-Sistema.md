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

Un Usuario realiza uno o más Perdidos.
Un Pedido tiene una Factura.
Un Operario cierra una caja pero una Caja la pueden cerrar entre varios Operarios.
Un Admin crea un Cliente (cliente en el diagrama se denota como restaurante particular).
Una LineaPedido pide un Producto pero un Producto puede ser Pedido por más de una LineaPedido.
Un Producto pertenece a una Categoría.
Un Producto puede tener más de un Alergeno.


**Atributos derivados:**

- **/Importe** = Cantidad * Precio (Clase LineaPedido)
- **/TotalProd** = Suma del atributo Cantidad de todos los objetos LineaPedido del Pedido (Clase Pedido)
- **/Total** = Suma del atributo /Importe de la clase LineaPedido de todos los objetos de LineaPedido del Pedido (Clase Pedido)





