#  Sistema de Gestión Integral para Restaurantes y Comida Rápida  
**Proyecto de Ingeniería Web – Curso 2025-2026**  
**Universidad de Cádiz · Grado en Ingeniería Informática**  

---

##  Equipo de Desarrollo
| Nombre | Roles Principales |
|--------|-------------------|
| **Juan Antonio Salvado García** | Administrador de sistema, Programador, Tester, Diseñador UI/UX |
| **David Conde Salado** | Analista de datos, Arquitecto software, Programador, Tester |
| **Juan Edriss Bueno Smidi** | Diseñador UI/UX, Programador, Product Owner, Tester |
| **Elías Berbel Cuéllar** | Arquitecto software, Scrum Master, Programador, Tester |

---

##  Resumen Ejecutivo
Este proyecto forma parte de la asignatura **Ingeniería Web** y tiene como objetivo desarrollar una **aplicación web completa** para la gestión de restaurantes y establecimientos de comida rápida, aplicando metodologías ágiles y buenas prácticas de ingeniería del software.

El desarrollo sigue la metodología **SCRUM** con iteraciones semanales, entregando incrementos funcionales hasta alcanzar la versión final. La solución será desplegada en un servidor web, acompañada de documentación completa y código fuente disponible bajo licencia open source.

---

##  Contexto y Justificación del Proyecto

###  Contexto Empresarial
El proyecto simula el desarrollo para una *start-up tecnológica* especializada en soluciones digitales para el sector de la restauración, con foco en pequeños y medianos negocios locales.

###  Propuesta de Valor Única
- **Solución Todo-en-Uno**: Integra gestión de pedidos, inventario, clientes y análisis en una única plataforma
- **Modelo Freemium**: Versión básica gratuita con funcionalidades premium escalables
- **Arquitectura Modular**: Diseño extensible con soporte para plugins y personalizaciones
- **Enfoque Open Source**: Transparencia, colaboración comunitaria y reducción de costos de licencia
- **Responsive Design**: Accesible desde cualquier dispositivo (web y móvil)

---

##  Objetivos del Sistema

###  Objetivos Front-Office (Cliente Final)
1. **Experiencia de Usuario Mejorada**
   - Carta digital interactiva con imágenes y descripciones
   - Sistema de búsqueda y filtrado intuitivo
   - Proceso de pedido simplificado (3 pasos máximo)

2. **Gestión de Pedidos Eficiente**
   - Carrito de compras en tiempo real
   - Personalización de productos
   - Seguimiento en tiempo real del estado del pedido

3. **Múltiples Opciones de Pago**
   - Integración con pasarelas de pago principales
   - Opciones tradicionales (efectivo, tarjeta, cheque)
   - Pago online seguro

###  Objetivos Back-Office (Administración)
1. **Gestión Operativa**
   - Panel de control unificado
   - Gestión de pedidos en tiempo real
   - Actualización de estados automatizada

2. **Administración de Contenidos**
   - Gestión dinámica de menús y categorías
   - Control de inventario básico
   - Configuración de horarios y disponibilidad

3. **Análisis y Reportes**
   - Métricas básicas de ventas
   - Reportes de productos más vendidos
   - Análisis de tendencias por horario

---

##  Stack Tecnológico Propuesto

###  Arquitectura
- **Arquitectura**: MVC (Modelo-Vista-Controlador)
- **Patrones de Diseño**: Singleton, Factory, Observer, Strategy

###  Backend
| Componente | Tecnología | Justificación |
|------------|------------|---------------|
| **Lenguaje** | Java 17/21 | Madurez, comunidad, rendimiento |
| **Framework** | Spring Boot 3.x | Productividad, ecosistema completo |
| **Seguridad** | Spring Security | Autenticación y autorización robusta |
| **API REST** | Spring Web MVC | Arquitectura RESTful estándar |
| **Base de Datos** | MySQL 8.x (prod) / H2 (dev) | Relacional, ACID, amplia adopción |
| **ORM** | Spring Data JPA | Abstracción de persistencia |
| **Validación** | Bean Validation | Validación declarativa |

###  Frontend
| Componente | Tecnología | Justificación |
|------------|------------|---------------|
| **Framework** | Vaadin 24+ | Componentes ricos, Java full-stack |
| **Estilos** | CSS3, Vaadin Theme | Personalización de interfaz |
| **Responsive** | Diseño mobile-first | Compatibilidad multi-dispositivo |

###  Herramientas de Desarrollo
| Categoría | Herramientas |
|-----------|--------------|
| **Control Versiones** | Git, GitHub |
| **Gestión Dependencias** | Apache Maven |
| **IDE/Editores** | VS Code, IntelliJ IDEA |
| **Testing** | JUnit 5, Mockito, Selenium |
| **CI/CD** | GitHub Actions |
| **Documentación** | Swagger/OpenAPI, JavaDoc |

###  Despliegue y Operaciones
| Entorno | Configuración |
|---------|---------------|
| **Desarrollo** | Local con H2 database |
| **Testing** | Entorno aislado con datos de prueba |
| **Producción** | Servidor cloud con MySQL y SSL |

---

##  Metodología de Desarrollo

###  SCRUM - Configuración del Equipo
- **Sprint Duration**: 2 semanas
- **Daily Standups**: Lunes, miércoles y viernes (15 minutos)
- **Sprint Planning**: Inicio de cada sprint
- **Sprint Review**: Presentación de incremento
- **Sprint Retrospective**: Mejora continua del proceso

###  Gestión del Proyecto
- **GitHub Projects**: Tablero Kanban para gestión de tareas
- **Milestones**: Hitos de entrega definidos
- **Issues**: Historias de usuario y bugs
- **Wiki**: Documentación viva del proyecto
- **Labels**: Clasificación de tareas (bug, feature, enhancement)

###  Dinámica de Equipo
- **Reuniones Semanales**: Coordinación general (1 hora)
- **Comunicación Asíncrona**: Discord/Telegram para consultas rápidas
- **Repositorio Compartido**: Google Drive para documentos colaborativos
- **Pair Programming**: Para componentes críticos
- **Code Reviews**: Obligatorios antes de merge

---

##  Entregables Principales

###  Entregable 1: Aplicación Funcional
- Archivo `.jar` ejecutable
- Base de datos poblada con datos de prueba
- Manual de instalación y configuración

###  Entregable 2: Código Fuente
- Repositorio GitHub público
- Estructura de proyecto Maven estándar
- Código documentado con JavaDoc
- Scripts de despliegue y configuración

###  Entregable 3: Documentación Técnica (GitHub Wiki)
1. **Planificación del Proyecto**
   - Plan de trabajo detallado
   - Cronograma con hitos
   - Distribución de tareas

2. **Análisis de Requisitos**
   - Especificación funcional completa
   - Diagramas de casos de uso
   - Modelo de dominio

3. **Diseño del Sistema**
   - Diagramas de arquitectura
   - Diseño de base de datos (ERD)
   - Diseño de interfaces de usuario

4. **Implementación**
   - Guías de desarrollo
   - Estándares de codificación
   - Estructura de paquetes

5. **Pruebas**
   - Plan de pruebas
   - Casos de prueba
   - Resultados de testing

6. **Despliegue**
   - Guía de instalación
   - Configuración de entorno
   - Mantenimiento operativo

---

##  Cronograma de Hitos

| Hito | Fecha | Objetivos | Entregables |
|------|-------|-----------|-------------|
| **H0 - Kickoff** | 16 Oct 2025 | Definición inicial del proyecto | Documento de visión, roles |
| **H1 - Sprint 1** | 30 Oct 2025 | Setup técnico y requisitos | Stack configurado, análisis inicial |
| **H2 - Sprint 2** | 13 Nov 2025 | Diseño arquitectura y UI | Mockups, diseño BD, estructura |
| **H3 - Sprint 3** | 27 Nov 2025 | Core funcional (login, catálogo) | Módulo auth, CRUD productos |
| **H4 - Sprint 4** | 11 Dic 2025 | Gestión pedidos y carrito | Flujo completo cliente |
| **H5 - Sprint 5** | 25 Dic 2025 | Panel administración | Dashboard, gestión pedidos admin |
| **H6 - Testing** | 2 Ene 2026 | Pruebas y refinamiento | Suite pruebas, optimizaciones |
| **H7 - Final** | 8 Ene 2026 | Entrega completa | App desplegada, documentación |

---

##  Criterios de Evaluación

###  Rúbrica de Evaluación (Basada en Campus Virtual)

| Categoría | Peso | Criterios |
|-----------|------|-----------|
| **Funcionalidad** | 40% | Cumplimiento requisitos, calidad implementación |
| **Tácticas** | 35% | Estructura, requisitos no funcionales, buenas prácticas |
| **Documentación** | 10% | Completa, clara, bien estructurada |
| **Gestión** | 15% | Gestión de hitos y tareas, Control de versiones, Gestión de entregas |


###  Objetivos de Calidad
- **Cobertura de pruebas**: >80% del código core
- **Cumplimiento requisitos**: 100% funcionalidades obligatorias
- **Performance**: Respuesta <2 segundos en operaciones principales
- **Disponibilidad**: 99% uptime en entorno de demostración
- **Seguridad**: Autenticación robusta, protección contra inyecciones SQL/XSS

---

##  Acceso y Despliegue

###  Entorno de Producción
- **URL de Acceso**: [Por definir - dominio del proyecto]
- **Credenciales Admin**: user: admin / pass: [generar aleatorio]
- **Credenciales Demo**: user: demo / pass: demo123
