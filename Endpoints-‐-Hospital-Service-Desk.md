# Áreas

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET    | /areas | Lista todas las áreas del sistema. |
| POST   | /areas | Crea una nueva área dentro del sistema. |
| PUT    | /areas/{id} | Actualiza un área existente. |
| PATCH  | /areas/{id}/deactivate | Desactiva un área existente. |


# Tickets

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET    | /areas/{id}/tickets | Lista todos los tickets pertenecientes a un área. |
| POST   | /tickets | Crea un nuevo ticket. |
| GET    | /tickets | Lista todos los tickets. |
| GET    | /tickets/{id} | Obtiene un ticket por ID. |
| POST   | /tickets/{id}/assign | Asigna un ticket a un agente de soporte. |
| POST   | /tickets/{id}/transition | Cambia el estado del ticket según el workflow. |
| POST   | /tickets/{id}/close | Cierra un ticket con un resumen de resolución. |
| GET    | /tickets/{id}/export | Exporta el historial completo del ticket. |


# Adjuntos

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST   | /tickets/{ticketId}/attachments | Adjunta un archivo a un ticket. |
| GET    | /tickets/{ticketId}/attachments | Lista los archivos adjuntos de un ticket. |
| DELETE | /tickets/{ticketId}/attachments/{attachmentId} | Elimina (soft delete) un archivo adjunto. |


# Auditoría

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET    | /tickets/{ticketId}/audit | Obtiene el historial de auditoría del ticket. |


# Autenticación

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST   | /auth/login | Autentica a un usuario y genera un token JWT. |


# Comentarios

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST   | /tickets/{ticketId}/comments | Crea un nuevo comentario en un ticket. |
| GET    | /tickets/{ticketId}/comments | Lista los comentarios asociados al ticket. |


# Métricas

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET    | /metrics/sla | Obtiene métricas de cumplimiento de SLA. |


# SLA

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST   | /areas/{id}/sla | Configura o actualiza el SLA de un área. |


# Usuarios

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST   | /users | Crea un nuevo usuario. |
| GET    | /users | Lista todos los usuarios. |
| PUT    | /users/{id} | Actualiza la información de un usuario. |
| PATCH  | /users/{id}/deactivate | Desactiva un usuario existente. |


# Workflow

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| PUT    | /areas/{id}/workflow | Configura el workflow de un área. |
