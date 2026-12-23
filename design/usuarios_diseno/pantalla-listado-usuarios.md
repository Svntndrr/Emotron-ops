# Pantalla — Listado de usuarios

- **Ruta**: `/admin/usuarios`
- **Roles**: `ADMIN` (lectura para `GERENCIA` no habilitada `[INFERENCIA P-007.e]`)
- **Operación del contrato**: `listarUsuarios`

## Wireframe

```
┌──────────────────────────────────────────────────────────────────────────┐
│ Administración › Usuarios                              [+ Nuevo usuario] │
├──────────────────────────────────────────────────────────────────────────┤
│ [🔍 Buscar por nombre o email......]  Rol [Todos ▾]  Estado [Activos ▾]  │
│                                       Orden [Nombre A→Z ▾]  Limpiar filtros │
├──────────────────────────────────────────────────────────────────────────┤
│ Nombre          Email                 Cargo        Roles           Estado    Último acceso     │
│ ──────────────────────────────────────────────────────────────────────── │
│ Ana Pérez       ana@emotron.cl        Jefa compras [Compras][Bodega] ● Activo  20-12-2026 09:14 ⋮ │
│ Luis Soto       luis@emotron.cl       Gerente      [Gerencia]        ● Activo  22-12-2026 18:02 ⋮ │
│ María Rojas     maria@emotron.cl      —            [Proyectos]       ○ Inactivo —               ⋮ │
├──────────────────────────────────────────────────────────────────────────┤
│ Mostrando 1–20 de 23                               ‹ Anterior  1 [2]  Siguiente › │
└──────────────────────────────────────────────────────────────────────────┘
                                              Menú ⋮ por fila:
                                              ┌───────────────┐
                                              │ Ver           │
                                              │ Editar        │
                                              │ Desactivar    │ (o "Reactivar" si inactivo)
                                              └───────────────┘
```

Varias etiquetas de rol por fila: `[INFERENCIA P-007.a]`.

## Filtros

| Filtro | Campo contrato | Control | Valores | Default |
|---|---|---|---|---|
| Búsqueda | `q` | Texto, búsqueda al dejar de escribir (~300 ms) | Nombre o email, máx. 100 caracteres | vacío |
| Rol | `rol` | Selector | Todos + 6 roles | Todos |
| Estado | `activo` | Selector | Activos (`true`) · Inactivos (`false`) · Todos (sin filtro) | Activos |
| Orden | `orden` | Selector | Nombre A→Z (`nombre`) · Nombre Z→A (`-nombre`) · Más recientes (`-creado_en`) · Más antiguos (`creado_en`) | Nombre A→Z |

- Los filtros se reflejan en la URL (`?q=&rol=&activo=&orden=&pagina=`) para poder compartir y volver atrás.
- Cambiar un filtro vuelve a la página 1.
- "Limpiar filtros" visible solo si hay algún filtro distinto del default.

## Columnas

| Columna | Campo | Formato |
|---|---|---|
| Nombre | `nombre` | Texto; click abre detalle |
| Email | `email` | Texto |
| Cargo | `cargo` | Texto o "—" si vacío |
| Roles | `roles` | Etiquetas con nombre legible |
| Estado | `activo` | "● Activo" / "○ Inactivo" (texto + ícono, no solo color) |
| Último acceso | `ultimo_acceso_en` | `dd-mm-aaaa hh:mm` o "—" si nunca |
| Acciones | — | Menú ⋮ |

## Acciones por fila

| Acción | Visible cuando | Destino |
|---|---|---|
| Ver | Siempre | `/admin/usuarios/:id` |
| Editar | Siempre | `/admin/usuarios/:id/editar` |
| Desactivar | `activo = true` | Diálogo de confirmación (`dialogos.md`) |
| Reactivar | `activo = false` | Diálogo de confirmación (`dialogos.md`) |

"Desactivar" se muestra también en la fila propia del admin. Si el servidor lo rechaza, aparece el diálogo `AUTO_DESACTIVACION` `[INFERENCIA P-007.d]`. El cliente no oculta ni deshabilita la acción por cálculo propio.

## Paginación

- 20 por página (`tamano = 20`), controlada por el servidor.
- Texto "Mostrando X–Y de N" con `total`.
- Botones Anterior/Siguiente + números de página.

## Estados obligatorios

### Vacío — Sin resultados con filtros (caso principal)
```
┌──────────────────────────────────────────────┐
│        No hay usuarios que coincidan          │
│        con los filtros aplicados.             │
│                                               │
│              [ Limpiar filtros ]              │
└──────────────────────────────────────────────┘
```
Se mantienen visibles la barra de filtros y el botón "Nuevo usuario".

### Vacío — Aún no hay usuarios (caso teórico)
Quien ve esta pantalla siempre es un `ADMIN` activo, por lo que la lista sin filtros nunca debería estar vacía. Se define solo por completitud:
"Aún no hay usuarios." + `[+ Nuevo usuario]`.

### Cargando
- Primera carga: esqueleto de tabla con 5 filas grises.
- Cambio de filtro o página: tabla actual atenuada + indicador fino superior; no se borra el contenido.

### Error (`INTERNAL_ERROR` o red)
```
┌──────────────────────────────────────────────┐
│   No pudimos cargar los usuarios.             │
│   [ Reintentar ]                              │
│   Código de soporte: a1b2c3                   │
└──────────────────────────────────────────────┘
```
`VALIDATION_ERROR` en filtros (raro): restablecer filtros al default y mostrar aviso "Algunos filtros no eran válidos y se restablecieron."

### Sin permiso (`FORBIDDEN`)
Pantalla completa "No tienes acceso a esta sección." + `[Ir al inicio]`. No se muestran filtros, columnas ni conteos.

## Accesibilidad

- Tabla con encabezados reales; menú ⋮ con etiqueta "Acciones para {nombre}".
- Estado comunicado con texto, no solo color.
- Navegable con teclado (Tab, Enter, Esc para cerrar menú).
