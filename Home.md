# Hospital Service Desk - Documentación General

Bienvenido al Wiki oficial del **Hospital Service Desk API**, un sistema de gestión de soporte técnico diseñado para entornos hospitalarios.  
Aquí encontrarás información clave sobre arquitectura, entidades, flujos, endpoints y configuración del sistema.

---

# Propósito del Sistema

El **Hospital Service Desk API** es una plataforma diseñada para gestionar tickets de soporte técnico dentro de un entorno hospitalario.  
El sistema permite:

- Crear y gestionar tickets de soporte.
- Aplicar y monitorear **SLA** por área.
- Registrar acciones mediante un sistema de **auditoría inmutable**.
- Administrar usuarios, workflows y adjuntos asociados a los tickets.

---

# Arquitectura Principal

El proyecto implementa **Clean Architecture**, respetando dependencias unidireccionales:


### Capas del sistema

#### Domain
- Entidades puras sin dependencias externas  
  *(ej. Ticket, User, Area)*

#### Application
- Casos de uso
- Reglas de negocio
- Puertos (interfaces de comunicación)

#### Infrastructure
- Implementaciones concretas:  
  - Repositorios Prisma  
  - Event bus  
  - Adaptadores externos  

#### Interfaces
- Controladores HTTP  
- Rutas  
- Middleware  
- Validaciones  

---

# Stack Tecnológico

El sistema está construido con:

- **Node.js + TypeScript** (runtime y lenguaje)
- **Express** como servidor HTTP
- **Prisma ORM + PostgreSQL** para persistencia
- **Zod** para validaciones de DTOs y schemas
- **JWT** para autenticación
- **Swagger/OpenAPI** para documentación pública de endpoints

---

# Características Principales

### Gestión de Ciclo de Vida de Tickets
Máquina de estados configurable por área, controlando transiciones válidas.

### Monitoreo de SLA
Objetivos de respuesta y resolución establecidos por área.

### Workflows por Área
Define transiciones de estado y campos requeridos.

### Auditoría Inmutable
Cada acción queda registrada con usuario, entidad, acción y timestamp.

### Autenticación y Autorización
Sistema basado en JWT con control de roles:

- **ADMIN**
- **AGENT**
- **TECH**
- **REQUESTER**

### Comentarios y Adjuntos
Comunicación interna y adjuntos para cada ticket.

---

# Modelo de Datos Principal

Las entidades principales definidas en la base de datos:

### User
Usuarios del sistema con roles y permisos.

### Area
Unidades organizacionales con configuración de SLA y workflow.

### Ticket
Solicitudes de soporte con ciclo de vida completo.

### SLA
Tiempo máximo de respuesta y resolución por área.

### Workflow
Reglas de transición de estado aplicadas a tickets de un área.


