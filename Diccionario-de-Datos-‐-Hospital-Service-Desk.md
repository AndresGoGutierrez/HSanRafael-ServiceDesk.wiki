# Diccionario de Datos

Este documento describe todos los modelos y sus campos utilizados en el sistema.

# Area
Entidad que representa las áreas o departamentos del hospital que gestionan tickets.
Campo        | Tipo     | Obligatorio | Descripción
-------------|----------|-------------|----------------------------------------------
id           | UUID     | Sí          | Identificador único del área.
name         | String   | Sí          | Nombre del área.
description  | String   | No          | Descripción del área.
createdAt    | DateTime | Sí          | Fecha de creación.
updatedAt    | DateTime | Sí          | Fecha de última actualización.

# Ticket
Entidad central que representa incidencias o solicitudes.
Campo        | Tipo     | Obligatorio | Descripción
-------------|----------|-------------|---------------------------------------------------------------
id           | UUID     | Sí          | Identificador único del ticket.
title        | String   | Sí          | Título del ticket.
description  | String   | Sí          | Descripción detallada del problema.
status       | Enum     | Sí          | Estado del ticket (OPEN, ASSIGNED, IN_PROGRESS, RESOLVED, CLOSED, CANCELLED).
priority     | Enum     | Sí          | Prioridad (LOW, MEDIUM, HIGH, URGENT).
creatorId    | UUID     | Sí          | Usuario que creó el ticket.
assigneeId   | UUID     | No          | Usuario asignado para resolverlo.
areaId       | UUID     | Sí          | Área responsable del ticket.
workflowId   | UUID     | No          | Flujo de trabajo asociado.
createdAt    | DateTime | Sí          | Fecha de creación.
updatedAt    | DateTime | Sí          | Última actualización.
resolvedAt   | DateTime | No          | Fecha de resolución.
cancelledAt  | DateTime | No          | Fecha de cancelación.

# Usuario
Representa usuarios del sistema.
Campo        | Tipo     | Obligatorio | Descripción
-------------|----------|-------------|----------------------------------------------
id           | UUID     | Sí          | Identificador único del usuario.
name         | String   | Sí          | Nombre del usuario.
email        | String   | Sí (único)  | Correo electrónico.
password     | String   | Sí          | Contraseña encriptada.
role         | Enum     | Sí          | Rol (ADMIN, AGENT, USER).
createdAt    | DateTime | Sí          | Fecha de creación.
updatedAt    | DateTime | Sí          | Última actualización.

# Workflow
Define los pasos y reglas para gestionar el ciclo de vida de un ticket dentro de un área.
Campo           | Tipo     | Requerido | Descripción
----------------|----------|-----------|---------------------------------------------------------------
id              | UUID     | Sí        | Identificador único del workflow.
areaId          | UUID     | Sí        | Área a la que pertenece.
transitions     | JSON     | Sí        | Reglas de transición entre estados.
requiredFields  | JSON     | Sí        | Campos requeridos por transición o estado.
createdAt       | DateTime | Sí        | Fecha de creación.
updatedAt       | DateTime | Sí        | Última actualización.

# Comentario
Representa comentarios dentro de un ticket.
Campo        | Tipo     | Obligatorio | Descripción
-------------|----------|-------------|----------------------------------------------
id           | UUID     | Sí          | Identificador del comentario.
ticketId     | UUID     | Sí          | Ticket al que pertenece.
authorId     | UUID     | Sí          | Usuario que escribió el comentario.
message      | String   | Sí          | Texto del comentario.
createdAt    | DateTime | Sí          | Fecha del comentario.

# Adjunto
Campo        | Tipo     | Obligatorio | Descripción
-------------|----------|-------------|----------------------------------------------
id           | UUID     | Sí          | Identificador del archivo.
ticketId     | UUID     | Sí          | Ticket al que pertenece.
fileName     | String   | Sí          | Nombre del archivo original.
filePath     | String   | Sí          | Ruta de almacenamiento.
mimeType     | String   | Sí          | Tipo MIME.
size         | Int      | Sí          | Tamaño en bytes.
createdAt    | DateTime | Sí          | Fecha de subida.

# Auditoria
Registro de acciones realizadas en el sistema.
Campo        | Tipo     | Obligatorio | Descripción
-------------|----------|-------------|----------------------------------------------
id           | UUID     | Sí          | Identificador del evento.
userId       | UUID     | Sí          | Usuario que realizó la acción.
action       | String   | Sí          | Descripción de la operación.
entity       | String   | Sí          | Entidad afectada (Ticket, User, etc.).
entityId     | UUID     | No          | ID de la entidad modificada.
timestamp    | DateTime | Sí          | Momento del evento.


# SLA
Reglas de tiempo de respuesta y resolución.
Campo        | Tipo     | Obligatorio | Descripción
-------------|----------|-------------|----------------------------------------------
id           | UUID     | Sí          | Identificador del SLA.
areaId       | UUID     | Sí          | Área aplicable.
priority     | Enum     | Sí          | Prioridad asociada.
responseTime | Int      | Sí          | Tiempo máximo de respuesta (minutos).
resolveTime  | Int      | Sí          | Tiempo máximo de resolución (minutos).
createdAt    | DateTime | Sí          | Fecha de creación.
updatedAt    | DateTime | Sí          | Última actualización.


