# Pantalla — Mi perfil

- **Ruta**: `/mi-perfil`
- **Roles**: los 6 (`ADMIN`, `PROYECTOS`, `VENTAS`, `COMPRAS`, `GERENCIA`, `BODEGA`)
- **Operación del contrato**: `obtenerPerfil`
- **Modo**: solo lectura, sin edición propia

## Wireframe

```
┌──────────────────────────────────────────────────────────────────┐
│ Mi perfil                                                        │
├──────────────────────────────────────────────────────────────────┤
│   (AP)  Ana Pérez                                                │
│         ana@emotron.cl                                           │
├──────────────────────────────────────────────────────────────────┤
│  Mis roles                                                       │
│  [Compras] [Bodega]                         [INFERENCIA P-007.a] │
│                                                                  │
│  Lo que puedo hacer                                              │
│  • Gestionar solicitudes de compra y órdenes de compra           │
│  • Registrar recepciones y salidas de bodega                     │
│  • ...                                                           │
├──────────────────────────────────────────────────────────────────┤
│  ⓘ Si necesitas cambiar tus datos o roles, contacta a un         │
│    administrador.                                                │
└──────────────────────────────────────────────────────────────────┘
```

## Campos

| Etiqueta | Campo contrato | Formato |
|---|---|---|
| Iniciales | derivado de `nombre` | Círculo con 2 letras |
| Nombre | `nombre` | Título |
| Email | `email` | Subtítulo |
| Mis roles | `roles` | Etiquetas con nombre legible |
| Lo que puedo hacer | `permisos` | Lista en lenguaje simple |

- `permisos` llega calculado desde el servidor. La pantalla solo traduce cada código a una frase (ej: `usuarios:gestionar` → "Gestionar usuarios y roles"). Código sin traducción conocida → se muestra tal cual.
- No se muestran `cargo`, `ultimo_acceso_en` ni fechas: el perfil del contrato no los incluye.

## Sin edición propia

No hay botones de edición ni campos editables. El contrato no tiene operación para editar el perfil propio. Cambio de contraseña: fuera de alcance `[INFERENCIA P-007.b]`.

## Estados obligatorios

### Vacío
No aplica: un usuario autenticado siempre tiene perfil y al menos un rol. Si `permisos` viene vacío: "Aún no tienes permisos asignados. Contacta a un administrador."

### Cargando
Esqueleto: círculo de iniciales, dos líneas de texto, 2 etiquetas y 3 líneas de lista.

### Error (`INTERNAL_ERROR` o red)
"No pudimos cargar tu perfil." + `[Reintentar]` + código de soporte.

### Sin permiso
No aplica `FORBIDDEN`: los 6 roles tienen acceso. Equivalente para esta pantalla: **sin sesión** (`UNAUTHENTICATED`) → redirigir a login conservando `/mi-perfil` como destino.
