# 1. Definición del Producto

El sistema es una plataforma SaaS tipo marketplace orientada a pequeños emprendimientos que venden principalmente por redes sociales y requieren estructurar su operación digital. La aplicación permite a cada vendedor crear su propia tienda dentro de la plataforma, gestionar catálogo, pedidos y pagos, mientras los clientes pueden navegar, comparar y comprar productos desde una única interfaz web.

El objetivo principal es centralizar la operación comercial en un solo sistema para reducir procesos manuales, errores de registro y dependencia de mensajería informal. La solución funciona bajo modelo donde múltiples negocios operan en una misma infraestructura pero con separación lógica de datos.

## 2. User Story Mapping

El Story Mapping representa el flujo de trabajo de los usuarios en la plataforma, organizado por actividades principales y tareas específicas.

### 2.1 Backbone del Story Map

| Registro | Gestión de Catálogo | Proceso de Venta | Administración |
|-----------|----------------------|------------------|----------------|
| Crear cuenta vendedor | Crear producto | Buscar productos | Dashboard admin |
| Crear cuenta cliente | Subir imágenes | Ver catálogo | Gestionar usuarios |
| Iniciar sesión | Gestionar inventario | Agregar al carrito | Reportes ventas |
| Recuperar contraseña | Categorizar productos | Realizar pedido | Configuración sistema |
| Configurar perfil | Gestionar precios | Procesar pago | Aprobar vendedores |
| Verificar email | Ofertas y descuentos | Confirmar pedido | Gestionar comisiones |
| Configurar métodos de pago | Actualizar stock | Seguimiento envío | Soporte técnico |
|  | Eliminar productos | Calificar vendedor | Auditoría sistema |

# 3. Arquitectura del Sistema

## 3.1 Alcance del MVP
El MVP (Minimum Viable Product) de Gol90Store_Ecommerce incluye las funcionalidades esenciales para que la plataforma pueda operar de forma básica como marketplace SaaS.

### Funcionalidades incluidas

-   Registro e inicio de sesión de usuarios (cliente y vendedor)
-   Creación y gestión de tiendas por vendedor
-   CRUD de productos
-   Visualización de catálogo
-   Carrito de compras
-   Creación de pedidos
-   Registro de pago básico
-   Panel administrativo simple
    

### Funcionalidades fuera del MVP

-   App móvil nativa
-   Analítica avanzada
-   Recomendaciones
-   Integración logística automática
-   Escalamiento automático en la nube

# 4. Dimensiones del Sistema y Requisitos No Funcionales

## 4.1 Dimensiones del Sistema 

Como proyecto académico con proyección real:

-   Vendedores iniciales: 10 – 20
-   Clientes registrados: 100 – 150
-   Usuarios concurrentes estimados: 20 – 50
-   Productos promedio por tienda: 20 – 50
-   Total estimado de productos en el sistema: 200 – 250
-   Peticiones promedio por segundo: < 5 rps

## 4.2 Requisitos No Funcionales

### Rendimiento

-   Tiempo de respuesta menor a 500 ms en consultas simples.
-   Paginación obligatoria en listados.

### Seguridad

-   Autenticación con Django Auth.
-   Contraseñas hasheadas.
-   Separación de datos por rol.
-   Protección CSRF.
    

### Disponibilidad

-   Disponibilidad mínima del 99% mensual.
-   Backups periódicos de base de datos.
    

### Escalabilidad

-   Arquitectura desacoplada (frontend + backend API).
-   Posibilidad de escalar horizontalmente la capa de aplicación.
    

### Usabilidad

-   Interfaz responsive. 
-   Navegación intuitiva.  
-   Validaciones en frontend y backend.

# 5. Modelado del Dominio

<img width="531" height="599" alt="DomainModel_Gol90Store drawio" src="https://github.com/user-attachments/assets/02849f49-9938-4a82-a81b-baf79a3ee80f" />

# 6. Descripción de Componentes

## 6.1 Frontend

-   HTML
-   CSS
-   React
-   JavaScript

## 6.2 Backend

-   Django
-   Django REST Framework
 
Responsabilidades:
-   Lógica de negocio
-   Autenticación y autorización
-   Gestión de roles
-   Gestión multi-tenant básica
-   Procesamiento de pedidos

## 6.3 Base de Datos

-   PostgreSQL

## 6.4 Infraestructura

-   VPS en la nube
-   Docker 

# 7. Diagrama de Componentes del Sistema
