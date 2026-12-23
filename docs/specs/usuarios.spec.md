# Spec — Módulo `usuarios` (piloto)

- **Estado**: BORRADOR
- **Versión**: 0.1.1
- **Contrato**: `contracts/usuarios.contract.json`
- **Carpetas**: `design/usuarios_diseno/` · `frontend/usuarios_frontend/` · `backend/usuarios_backend/`

Módulo piloto: define la plantilla que seguirán el resto de los módulos (spec → contrato → diseño → frontend/backend).

## 1. Objetivo

Gestionar las cuentas de los 10–20 usuarios internos de Emotron y su asignación de roles, base del RBAC de toda la aplicación.

## 2. Roles

| Código | Nombre | Descripción |
|---|---|---|
| `ADMIN` | Admin | Gestiona usuarios, roles y configuración |
| `PROYECTOS` | Proyectos / Ingeniería | Proyectos, BOM, solicitudes de materiales |
| `VENTAS` | Ventas | Cotizaciones y traspaso a proyecto |
| `COMPRAS` | Compras | Solicitudes de compra, OC, proveedores |
| `GERENCIA` | Gerencia | Aprobación de OC, visibilidad global |
| `BODEGA` | Bodega | Stock, recepción contra OC, salida a proyecto |

- [INFERENCIA] Un usuario puede tener **uno o más roles** (ej: Compras + Bodega en equipo pequeño). Validar (P-007).

## 3. Matriz de permisos del módulo

| Acción | ADMIN | PROYECTOS | VENTAS | COMPRAS | GERENCIA | BODEGA |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Ver propio perfil (`GET /usuarios/me`) | Sí | Sí | Sí | Sí | Sí | Sí |
| Listar / ver usuarios | Sí | No | No | No | No | No |
| Crear usuario | Sí | No | No | No | No | No |
| Editar usuario / roles | Sí | No | No | No | No | No |
| Desactivar / reactivar | Sí | No | No | No | No | No |
| Ver catálogo de roles | Sí | No | No | No | No | No |

- Denegación por defecto: toda acción no listada → `403 FORBIDDEN`.
- [INFERENCIA] `GERENCIA` podría requerir ver listado de usuarios en solo lectura. No habilitado hasta confirmar.

## 4. Endpoints

Base: `/api/v1`. Detalle de esquemas en el contrato.

| Método | Ruta | Operación | Roles | Éxito |
|---|---|---|---|---|
| GET | `/usuarios` | Listar (paginado, filtros `q`, `rol`, `activo`, `orden`) | ADMIN | 200 |
| POST | `/usuarios` | Crear | ADMIN | 201 |
| GET | `/usuarios/{id}` | Obtener | ADMIN | 200 |
| PATCH | `/usuarios/{id}` | Actualizar parcial (`nombre`, `cargo`, `roles`) | ADMIN | 200 |
| DELETE | `/usuarios/{id}` | Desactivar (baja lógica) | ADMIN | 204 |
| POST | `/usuarios/{id}/reactivar` | Reactivar | ADMIN | 200 |
| GET | `/usuarios/me` | Perfil + permisos efectivos | Todos | 200 |
| GET | `/roles` | Catálogo de roles | ADMIN | 200 |

**Registro de rutas (backend)**: `/usuarios/me` debe registrarse **antes** que `/usuarios/{id}`. Si no, el router interpreta `me` como `id` y responde `404`/`400` en vez del perfil.

**Autenticación**: [INFERENCIA] sesión vía cookie `emotron_sesion` (HttpOnly + Secure). Mecanismo definitivo (local vs. SSO) pendiente en P-007.

## 5. Reglas del módulo

1. **Email único** (comparación sin distinguir mayúsculas). Duplicado → `409 EMAIL_DUPLICADO`.
2. **Al menos un rol** por usuario.
3. **Sin borrado físico**: `DELETE` desactiva (`activo = false`) para preservar auditoría y trazabilidad de OC/aprobaciones.
4. Usuario desactivado no puede iniciar sesión; sus sesiones activas se invalidan.
5. [INFERENCIA] **Último admin**: no se puede desactivar ni quitar `ADMIN` al último administrador activo → `409 ULTIMO_ADMIN`. Validar en P-007.
6. [INFERENCIA] **Auto-desactivación**: un admin no puede desactivarse a sí mismo → `409 AUTO_DESACTIVACION`. Validar en P-007.
7. **Concurrencia optimista**: `PATCH` acepta `If-Match: "<etag>"` (ETag string derivado de `version`); si no coincide → `409 CONFLICTO_VERSION`.
8. `email` no editable tras creación. [INFERENCIA] Validar si se requiere cambio de email.
9. `permisos` en `/usuarios/me` se calculan en servidor; el frontend solo los usa para UI.

## 6. Estados de error

Formato único: `{ "error": { "code", "message", "details?", "trace_id?" } }`.

| HTTP | `code` | Cuándo | UI esperada |
|---|---|---|---|
| 400 | `VALIDATION_ERROR` | Campos inválidos/faltantes; `details` por campo | Error inline por campo |
| 401 | `UNAUTHENTICATED` | Sin sesión o expirada | Redirigir a login |
| 403 | `FORBIDDEN` | Rol sin permiso | Estado "Sin permiso" |
| 404 | `USUARIO_NO_ENCONTRADO` | `id` inexistente | Mensaje + volver al listado |
| 409 | `EMAIL_DUPLICADO` | Email ya registrado | Error inline en email |
| 409 | `CONFLICTO_VERSION` | Editado por otro usuario | Aviso + recargar datos |
| 409 | `ULTIMO_ADMIN` | Quitar/desactivar último admin | Mensaje bloqueante |
| 409 | `AUTO_DESACTIVACION` | Admin se desactiva a sí mismo | Mensaje bloqueante |
| 500 | `INTERNAL_ERROR` | Error inesperado; incluye `trace_id` | Estado "Error" + reintentar |

## 7. Auditoría

Eventos registrados por este módulo (quién, cuándo, qué, antes/después):

| Evento | Endpoint |
|---|---|
| `USUARIO_CREADO` | `POST /usuarios` |
| `USUARIO_ACTUALIZADO` | `PATCH /usuarios/{id}` |
| `USUARIO_ROLES_CAMBIADOS` | `PATCH /usuarios/{id}` (solo si cambia `roles`) |
| `USUARIO_DESACTIVADO` | `DELETE /usuarios/{id}` |
| `USUARIO_REACTIVADO` | `POST /usuarios/{id}/reactivar` |

**Diferidos**: `SESION_INICIADA` y `SESION_FALLIDA` pasan a un futuro módulo/contrato de autenticación (depende de P-007). No forman parte de `contracts/usuarios.contract.json`.

## 8. Modelo de datos (referencial, backend)

Tablas sin sufijos de capa:
- `usuarios` (id uuid, nombre, email único, cargo, activo, password_hash nullable, ultimo_acceso_en, version, creado_en, actualizado_en)
- `usuario_roles` (usuario_id, rol) — PK compuesta
- `auditoria` (compartida entre módulos)

Índices: `lower(email)` único, `activo`, `nombre` (búsqueda), `usuario_roles(rol)`.

## 9. Estados de UI (para `design/usuarios_diseno/`)

- **Vacío**: "Aún no hay usuarios" + botón crear (solo ADMIN).
- **Cargando**: skeleton de tabla.
- **Error**: mensaje + reintentar.
- **Sin permiso**: no mostrar datos parciales.

## 10. Criterios de aceptación

- Dado un usuario `ADMIN`, cuando crea un usuario con email nuevo y un rol, entonces recibe `201` y queda auditado `USUARIO_CREADO`.
- Dado un usuario `COMPRAS`, cuando llama `GET /usuarios`, entonces recibe `403 FORBIDDEN`.
- Dado un único admin activo, cuando intenta quitarse el rol `ADMIN`, entonces recibe `409 ULTIMO_ADMIN`.
- Dado un listado con 20 usuarios, cuando se busca por `q`, entonces responde en < 2 s paginado.

## 11. Pendientes del módulo

- P-007: múltiples roles por usuario, cookie de sesión vs. SSO (Microsoft/Google), reglas `ULTIMO_ADMIN` y `AUTO_DESACTIVACION`, lectura de usuarios para `GERENCIA`.
