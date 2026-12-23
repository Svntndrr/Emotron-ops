# Pantalla — Detalle de usuario

- **Ruta**: `/admin/usuarios/:id`
- **Roles**: `ADMIN`
- **Operaciones del contrato**: `obtenerUsuario`, `desactivarUsuario`, `reactivarUsuario`

## Wireframe

```
┌──────────────────────────────────────────────────────────────────┐
│ Administración › Usuarios › Ana Pérez                            │
├──────────────────────────────────────────────────────────────────┤
│  Ana Pérez                                   ● Activo            │
│  ana@emotron.cl                                                  │
│                                        [ Editar ] [ Desactivar ] │
├──────────────────────────────────────────────────────────────────┤
│  Cargo            Jefa de compras                                │
│  Roles            [Compras] [Bodega]                             │
│  Último acceso    20-12-2026 09:14                               │
│  Creado           02-12-2026 10:30                               │
│  Actualizado      18-12-2026 16:45                               │
├──────────────────────────────────────────────────────────────────┤
│  ‹ Volver al listado                                             │
└──────────────────────────────────────────────────────────────────┘
```

Usuario inactivo: etiqueta "○ Inactivo", botón "Reactivar" en lugar de "Desactivar" y aviso superior: "Este usuario está desactivado y no puede iniciar sesión."

## Campos

| Etiqueta | Campo contrato | Formato |
|---|---|---|
| Nombre | `nombre` | Título |
| Email | `email` | Subtítulo |
| Estado | `activo` | "● Activo" / "○ Inactivo" |
| Cargo | `cargo` | Texto o "—" |
| Roles | `roles` | Etiquetas `[INFERENCIA P-007.a]` si hay más de una |
| Último acceso | `ultimo_acceso_en` | `dd-mm-aaaa hh:mm` o "Nunca" |
| Creado | `creado_en` | `dd-mm-aaaa hh:mm` |
| Actualizado | `actualizado_en` | `dd-mm-aaaa hh:mm` |

`id` y `version` no se muestran.

## Acciones

| Acción | Visible cuando | Resultado |
|---|---|---|
| Editar | Siempre | `/admin/usuarios/:id/editar` |
| Desactivar | `activo = true` | Diálogo de confirmación |
| Reactivar | `activo = false` | Diálogo de confirmación |
| Volver al listado | Siempre | `/admin/usuarios` conservando filtros previos |

## Historial

**No se incluye** sección de historial ni auditoría: el contrato v0.1.1 no expone esa información. Si se requiere, debe registrarse como pendiente antes de diseñarla.

## Estados obligatorios

### Vacío / No encontrado (`USUARIO_NO_ENCONTRADO`)
```
┌──────────────────────────────────────────────┐
│   El usuario no existe o fue eliminado.       │
│   [ Volver al listado ]                       │
└──────────────────────────────────────────────┘
```
(No hay "vacío" propiamente: un detalle siempre tiene datos o no existe.)

### Cargando
Esqueleto: bloque de título, dos botones grises y 5 filas de campos.

### Error (`INTERNAL_ERROR` o red)
"No pudimos cargar este usuario." + `[Reintentar]` + código de soporte (`trace_id`).

### Sin permiso (`FORBIDDEN`)
Pantalla completa "No tienes acceso a esta sección." + `[Ir al inicio]`. Ni nombre ni email visibles.
