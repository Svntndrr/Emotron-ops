# Diseño — Módulo `usuarios`

- **Estado**: BORRADOR
- **Trazabilidad**: `docs/specs/usuarios.spec.md` v0.1.1 · `contracts/usuarios.contract.json` v0.1.1
- **Pendientes que condicionan este diseño**: P-007 (a–e) en `PENDIENTES.md`
- **Figma** (opcional): _[enlace pendiente]_

## Alcance

Incluye:
- Gestión de usuarios por `ADMIN`: listar, ver, crear, editar, desactivar y reactivar.
- Perfil propio en solo lectura para los 6 roles.
- Estados de UI obligatorios: vacío, cargando, error, sin permiso.

Fuera de alcance:
- Pantalla de login y recuperación de acceso (futuro módulo de autenticación, depende de P-007.b).
- Historial de auditoría por usuario (no existe operación en el contrato).
- Edición del perfil propio (no existe operación en el contrato).

## Índice

| Archivo | Contenido |
|---|---|
| `flujo-gestion-usuarios.md` | Flujo completo del Admin |
| `flujo-mi-perfil.md` | Flujo de cualquier rol hacia su perfil |
| `pantalla-listado-usuarios.md` | `/admin/usuarios` |
| `pantalla-detalle-usuario.md` | `/admin/usuarios/:id` |
| `pantalla-formulario-usuario.md` | `/admin/usuarios/nuevo` y `/admin/usuarios/:id/editar` |
| `pantalla-mi-perfil.md` | `/mi-perfil` |
| `dialogos.md` | Confirmaciones y diálogos bloqueantes |
| `inferencias-p007.md` | Impacto en el diseño de cada respuesta de P-007 |

## Mapa de rutas UI

| Ruta | Pantalla | Roles | Operación del contrato |
|---|---|---|---|
| `/admin/usuarios` | Listado | `ADMIN` | `listarUsuarios` |
| `/admin/usuarios/nuevo` | Formulario (crear) | `ADMIN` | `crearUsuario`, `listarRoles` |
| `/admin/usuarios/:id` | Detalle | `ADMIN` | `obtenerUsuario`, `desactivarUsuario`, `reactivarUsuario` |
| `/admin/usuarios/:id/editar` | Formulario (editar) | `ADMIN` | `obtenerUsuario`, `actualizarUsuario`, `listarRoles` |
| `/mi-perfil` | Mi perfil | Los 6 roles | `obtenerPerfil` |

> **Orden de rutas en el router frontend**: registrar `/admin/usuarios/nuevo` **antes** que `/admin/usuarios/:id`; de lo contrario `nuevo` se interpreta como `:id`.

## Navegación global

```
┌──────────────────────────────────────────────────────────────┐
│ EMOTRON OPS   Proyectos  Bodega  Compras  Administración ▾  (FP)▾ │
│                                          └ Usuarios         └ Mi perfil
│                                                               └ Cerrar sesión
└──────────────────────────────────────────────────────────────┘
```

- "Administración → Usuarios" visible solo si `permisos` (de `obtenerPerfil`) incluye `usuarios:gestionar`. Es ayuda visual: el permiso real lo valida el servidor.
- "Mi perfil" visible para todos los roles en el menú del avatar.

## Convenciones del paquete

- Nombres de campos = nombres del contrato (`nombre`, `email`, `cargo`, `roles`, `activo`, `ultimo_acceso_en`, `version`).
- Errores se mapean por `code` del contrato, nunca por el texto de `message`.
- Supuestos marcados en línea como `[INFERENCIA P-007.x]` o `[INFERENCIA]`.
- Fechas en formato local `dd-mm-aaaa hh:mm` (zona horaria de Chile).
- Roles mostrados con su nombre legible: Admin, Proyectos / Ingeniería, Ventas, Compras, Gerencia, Bodega.

## Estados comunes

| Estado | Patrón |
|---|---|
| Vacío | Ilustración simple + texto + acción sugerida |
| Cargando | Esqueleto con la forma del contenido; nunca pantalla en blanco |
| Error | Mensaje en lenguaje simple + botón "Reintentar" + `trace_id` pequeño para soporte |
| Sin permiso | Pantalla completa "No tienes acceso a esta sección" + botón "Ir al inicio"; sin datos parciales |
| Sin sesión (401) | Redirigir a login conservando la ruta de destino |
