# Flujo — Gestión de usuarios (Admin)

- **Actor**: `ADMIN`
- **Pantallas**: listado, detalle, formulario, diálogos
- **Spec**: §3 permisos, §5 reglas, §6 errores

## Diagrama

```mermaid
flowchart TD
    A[Menú: Administración → Usuarios] --> P{¿Permiso usuarios:gestionar?}
    P -- No --> SP[Estado: Sin permiso]
    P -- Sí --> L[Listado /admin/usuarios]

    L -->|Nuevo usuario| FC[Formulario crear /admin/usuarios/nuevo]
    L -->|Click fila / Ver| D[Detalle /admin/usuarios/:id]
    L -->|Editar| FE[Formulario editar /admin/usuarios/:id/editar]
    L -->|Desactivar| DD[Diálogo confirmar desactivación]
    L -->|Reactivar| DR[Diálogo confirmar reactivación]

    FC -->|Guardar OK| D
    FC -->|EMAIL_DUPLICADO / VALIDATION_ERROR| FC
    FC -->|Cancelar| L

    D -->|Editar| FE
    D -->|Desactivar| DD
    D -->|Reactivar| DR

    FE -->|Guardar OK| D
    FE -->|VALIDATION_ERROR| FE
    FE -->|CONFLICTO_VERSION| DC[Diálogo conflicto de versión]
    FE -->|ULTIMO_ADMIN| DB1[Diálogo bloqueante último admin]
    FE -->|Cancelar| D

    DD -->|Confirmar OK| D
    DD -->|ULTIMO_ADMIN| DB1
    DD -->|AUTO_DESACTIVACION| DB2[Diálogo bloqueante auto-desactivación]
    DD -->|Cancelar| D

    DR -->|Confirmar OK| D
    DR -->|Cancelar| D

    DC -->|Recargar| FE
    DC -->|Descartar| D
    DB1 -->|Entendido| D
    DB2 -->|Entendido| D
```

`DB1` y `DB2` dependen de reglas `[INFERENCIA P-007.c/d]`: solo aparecen si el servidor responde con esos códigos. El cliente no los anticipa.

## Pasos principales

### Crear usuario
1. Admin pulsa "Nuevo usuario" en el listado.
2. Completa `nombre`, `email`, `cargo` (opcional) y al menos un rol `[INFERENCIA P-007.a]`.
3. Guarda. Éxito → detalle del usuario + aviso "Usuario creado".
4. Email repetido → error en línea en el campo email.
5. Acceso inicial del nuevo usuario: fuera de este flujo, depende de P-007.b.

### Editar usuario
1. Desde listado o detalle, pulsa "Editar".
2. Modifica `nombre`, `cargo` o `roles`. `email` en solo lectura `[INFERENCIA]`.
3. Guarda. Éxito → detalle + aviso "Cambios guardados".
4. Otro usuario modificó el registro → diálogo de conflicto.

### Desactivar / reactivar
1. Pulsa "Desactivar" (o "Reactivar") en listado o detalle.
2. Confirma en el diálogo.
3. Éxito → estado actualizado + aviso.
4. Rechazo del servidor (`ULTIMO_ADMIN`, `AUTO_DESACTIVACION`) → diálogo bloqueante.

## Avisos de éxito (toast)

| Acción | Texto |
|---|---|
| Crear | "Usuario creado." |
| Editar | "Cambios guardados." |
| Desactivar | "Usuario desactivado. Ya no puede iniciar sesión." |
| Reactivar | "Usuario reactivado." |
