# Pantalla — Formulario de usuario (crear / editar)

- **Rutas**: `/admin/usuarios/nuevo` (crear) · `/admin/usuarios/:id/editar` (editar)
- **Roles**: `ADMIN`
- **Operaciones del contrato**: `crearUsuario`, `obtenerUsuario`, `actualizarUsuario`, `listarRoles`

## Wireframe — Crear

```
┌──────────────────────────────────────────────────────────────────┐
│ Administración › Usuarios › Nuevo usuario                        │
├──────────────────────────────────────────────────────────────────┤
│  Nombre *                                                        │
│  [__________________________________________]                    │
│                                                                  │
│  Email *                                                         │
│  [__________________________________________]                    │
│                                                                  │
│  Cargo                                                           │
│  [__________________________________________]                    │
│                                                                  │
│  Roles *  (selecciona uno o más)       [INFERENCIA P-007.a]      │
│  [ ] Admin            Gestiona usuarios y configuración          │
│  [ ] Proyectos / Ing. Proyectos, BOM, solicitudes                │
│  [ ] Ventas           Cotizaciones y traspaso a proyecto         │
│  [ ] Compras          Solicitudes de compra, OC, proveedores     │
│  [ ] Gerencia         Aprobación de OC, visibilidad global       │
│  [ ] Bodega           Stock, recepción, salida a proyecto        │
│                                                                  │
│  ⓘ El acceso inicial del usuario se definirá según el mecanismo  │
│    de autenticación (pendiente).          [INFERENCIA P-007.b]   │
├──────────────────────────────────────────────────────────────────┤
│                                   [ Cancelar ] [ Crear usuario ] │
└──────────────────────────────────────────────────────────────────┘
```

## Wireframe — Editar

```
┌──────────────────────────────────────────────────────────────────┐
│ Administración › Usuarios › Ana Pérez › Editar                   │
├──────────────────────────────────────────────────────────────────┤
│  Nombre *        [Ana Pérez_________________________]            │
│  Email           ana@emotron.cl   🔒 No editable  [INFERENCIA]   │
│  Cargo           [Jefa de compras___________________]            │
│  Roles *         [x] Compras  [x] Bodega  [ ] ...                │
├──────────────────────────────────────────────────────────────────┤
│                                [ Cancelar ] [ Guardar cambios ]  │
└──────────────────────────────────────────────────────────────────┘
```

## Campos

| Campo | Contrato | Crear | Editar | Validación de conveniencia (UX) | Marca |
|---|---|---|---|---|---|
| Nombre | `nombre` | Obligatorio | Editable | 2–120 caracteres | — |
| Email | `email` | Obligatorio | Solo lectura | Formato email, máx. 254 | `[INFERENCIA]` no editable al editar |
| Cargo | `cargo` | Opcional | Editable | Máx. 120 | — |
| Roles | `roles` | Al menos 1 | Editable, al menos 1 | Mínimo una casilla marcada | `[INFERENCIA P-007.a]` selección múltiple |
| Contraseña | — | **No existe** | **No existe** | — | `[INFERENCIA P-007.b]` |

- Opciones de roles: catálogo de `listarRoles` (código, nombre, descripción).
- Validaciones del cliente son solo ayuda; el servidor revalida y su respuesta manda.
- Botón principal deshabilitado mientras haya errores visibles o se esté guardando.
- En editar, solo se envían los campos modificados. Sin cambios → botón "Guardar cambios" deshabilitado.

## Control de versión y conflicto

- Al abrir "Editar", la pantalla guarda la versión del usuario cargado y la envía al guardar (ETag en `If-Match`).
- Si otro admin modificó el registro entre medio, el servidor responde `CONFLICTO_VERSION` → diálogo de conflicto (`dialogos.md`): "Recargar datos" o "Descartar cambios".
- Quitar el rol Admin puede generar `ULTIMO_ADMIN` → diálogo bloqueante `[INFERENCIA P-007.c]`. El cliente no calcula si es el último admin.

## Salida sin guardar

Si hay cambios sin guardar y se pulsa "Cancelar" o se navega fuera:
"¿Salir sin guardar? Se perderán los cambios." `[Seguir editando]` `[Salir]`.

## Mapeo de errores

| `code` | Presentación |
|---|---|
| `VALIDATION_ERROR` | Error en línea bajo cada campo de `details[].campo` con `details[].motivo` |
| `EMAIL_DUPLICADO` | Bajo email: "Ya existe un usuario con este email." |
| `CONFLICTO_VERSION` | Diálogo de conflicto |
| `ULTIMO_ADMIN` | Diálogo bloqueante `[INFERENCIA P-007.c]` |
| `USUARIO_NO_ENCONTRADO` | Estado "El usuario no existe" + volver al listado |
| `INTERNAL_ERROR` | Aviso superior + "Reintentar"; los datos escritos se conservan |

## Estados obligatorios

### Vacío
- Crear: formulario limpio, ningún rol marcado, foco en "Nombre".
- Editar: no aplica; si el usuario no existe → "El usuario no existe." + `[Volver al listado]`.

### Cargando
- Editar (carga inicial): esqueleto de 4 campos.
- Catálogo de roles cargando: esqueleto de 6 casillas.
- Guardando: botón principal con indicador y texto "Guardando…"; campos bloqueados.

### Error
- Carga fallida (editar o catálogo de roles): "No pudimos cargar el formulario." + `[Reintentar]` + código de soporte.
- Guardado fallido: ver mapeo de errores; nunca se borran los datos escritos.

### Sin permiso (`FORBIDDEN`)
Pantalla completa "No tienes acceso a esta sección." + `[Ir al inicio]`. No se muestran campos.
