## Diagrama de código UML

Este diagrama muestra la estructura del código siguiendo una separación por capas:

- **Views (Vaadin)**: contienen la interfaz y la navegación. Desde aquí se invocan operaciones de negocio.
- **Service**: implementa la lógica de negocio (gestión de pedidos, usuarios, menú, caja, etc.). Actúa como intermediario entre la vista y el acceso a datos.
- **Repository (Spring Data JPA)**: encapsula el acceso a la base de datos mediante interfaces, evitando que las vistas accedan directamente a persistencia.

Las flechas representan dependencias de uso. En la parte inferior se incluyen ejemplos concretos de flujo para las vistas más relevantes como son los pedidos, stock, etc.

También añadir que he incluido lo más relevante del proyecto en este diagrama.

## Diagrama
![Diagrama sin título (1)](https://github.com/user-attachments/assets/213c7285-9283-4148-ab74-6771b2f7dd15)
