# Diálogos — Módulo `usuarios`

Patrón común: modal centrado, título, texto breve, botón principal a la derecha. Esc y click fuera = cancelar (excepto en diálogos bloqueantes, que solo cierran con su botón). Foco inicial en el botón menos destructivo.

## 1. Confirmar desactivación

Disparador: acción "Desactivar" en listado o detalle (`desactivarUsuario`).

```
┌──────────────────────────────────────────────────┐
│ ¿Desactivar a Ana Pérez?                         │
│                                                  │
│ No podrá iniciar sesión y sus sesiones activas   │
│ se cerrarán. Su historial se conserva y puedes   │
│ reactivarla cuando quieras.                      │
│                                                  │
│                    [ Cancelar ] [ Desactivar ]   │
└──────────────────────────────────────────────────┘
```

- Botón "Desactivar" en estilo de peligro (rojo + texto, no solo color).
- Mientras procesa: botón con indicador "Desactivando…", ambos botones bloqueados.
- Éxito: cierra diálogo, actualiza estado, toast "Usuario desactivado. Ya no puede iniciar sesión."
- `ULTIMO_ADMIN` o `AUTO_DESACTIVACION`: cierra este diálogo y abre el bloqueante correspondiente.
- `USUARIO_NO_ENCONTRADO`: toast "El usuario ya no existe." + volver al listado.
- `INTERNAL_ERROR`: mensaje dentro del diálogo "No pudimos desactivar al usuario." + `[Reintentar]`.

## 2. Confirmar reactivación

Disparador: acción "Reactivar" (`reactivarUsuario`).

```
┌──────────────────────────────────────────────────┐
│ ¿Reactivar a María Rojas?                        │
│                                                  │
│ Podrá volver a iniciar sesión con sus roles      │
│ actuales: [Proyectos].                           │
│                                                  │
│                     [ Cancelar ] [ Reactivar ]   │
└──────────────────────────────────────────────────┘
```

- Éxito: toast "Usuario reactivado."
- Errores: mismo manejo que desactivación (sin diálogos bloqueantes).

## 3. Bloqueante — Último administrador `[INFERENCIA P-007.c]`

Disparador: respuesta del servidor con `code = ULTIMO_ADMIN` al desactivar o al quitar el rol Admin.

```
┌──────────────────────────────────────────────────┐
│ ⚠ No se puede completar la acción                │
│                                                  │
│ Este es el último administrador activo. Debe     │
│ existir al menos uno para gestionar usuarios.    │
│ Asigna el rol Admin a otra persona primero.      │
│                                                  │
│                                   [ Entendido ]  │
└──────────────────────────────────────────────────┘
```

- **Sin cálculo en cliente**: la UI no cuenta administradores ni deshabilita acciones por anticipado. Solo reacciona al código del servidor.
- Al editar: tras "Entendido" se vuelve al formulario con los cambios intactos para que el admin vuelva a marcar el rol.
- Si P-007.c se rechaza, este diálogo se elimina.

## 4. Bloqueante — Auto-desactivación `[INFERENCIA P-007.d]`

Disparador: respuesta del servidor con `code = AUTO_DESACTIVACION`.

```
┌──────────────────────────────────────────────────┐
│ ⚠ No puedes desactivarte a ti mismo              │
│                                                  │
│ Pide a otro administrador que realice esta       │
│ acción si es necesario.                          │
│                                                  │
│                                   [ Entendido ]  │
└──────────────────────────────────────────────────┘
```

- **Sin cálculo en cliente**: la acción "Desactivar" sigue visible en la fila propia; el servidor decide.
- Si P-007.d se rechaza, este diálogo se elimina.

## 5. Conflicto de versión

Disparador: `code = CONFLICTO_VERSION` al guardar el formulario de edición.

```
┌──────────────────────────────────────────────────┐
│ Este usuario fue modificado por otra persona     │
│                                                  │
│ Mientras editabas, alguien guardó cambios en     │
│ este usuario. Recarga para ver la versión        │
│ actual. Tus cambios no guardados se perderán.    │
│                                                  │
│          [ Descartar cambios ] [ Recargar datos ] │
└──────────────────────────────────────────────────┘
```

- "Recargar datos": vuelve a cargar el usuario en el formulario (nueva versión).
- "Descartar cambios": vuelve al detalle.
- No se intenta fusionar cambios automáticamente.

## 6. Salir sin guardar

Disparador: cancelar o navegar fuera del formulario con cambios pendientes.

```
┌──────────────────────────────────────────────────┐
│ ¿Salir sin guardar?                              │
│ Se perderán los cambios.                         │
│                     [ Seguir editando ] [ Salir ] │
└──────────────────────────────────────────────────┘
```
