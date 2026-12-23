# Inferencias P-007 — Impacto en el diseño

Supuestos del diseño de `usuarios` pendientes de validar con Emotron (`PENDIENTES.md` P-007). Cada fila indica qué asume hoy el diseño y qué cambia según la respuesta.

## Matriz de impacto

| ID | Pregunta | Supuesto actual del diseño | Si se confirma | Si se rechaza | Archivos afectados |
|---|---|---|---|---|---|
| P-007.a | ¿Un usuario puede tener varios roles? | Casillas de selección múltiple; varias etiquetas de rol por usuario | Sin cambios | Selector de opción única (radio); una sola etiqueta; "Mis roles" pasa a "Mi rol" | formulario, listado, detalle, mi-perfil |
| P-007.b | ¿Contraseña local + cookie o SSO corporativo? | Sin campo de contraseña; login y recuperación fuera de alcance; aviso informativo en "crear" | Local: diseñar flujo de acceso inicial (invitación o contraseña temporal) en módulo de autenticación | SSO: el email debe ser la cuenta corporativa; ayuda bajo email "Usa el correo corporativo"; sin flujos de contraseña | formulario, mi-perfil, flujo-mi-perfil, README |
| P-007.c | ¿Se bloquea quitar/desactivar al último admin? | Diálogo bloqueante solo ante respuesta `ULTIMO_ADMIN` | Sin cambios | Eliminar diálogo 3 de `dialogos.md` y su rama en el flujo | dialogos, formulario, flujo-gestion-usuarios |
| P-007.d | ¿Se impide que un admin se desactive a sí mismo? | Diálogo bloqueante solo ante respuesta `AUTO_DESACTIVACION`; acción visible en fila propia | Sin cambios | Eliminar diálogo 4 y su rama en el flujo | dialogos, listado, flujo-gestion-usuarios |
| P-007.e | ¿Gerencia ve usuarios en solo lectura? | No habilitado: Gerencia ve "Sin permiso" | Listado y detalle visibles para `GERENCIA` sin "Nuevo usuario", "Editar", "Desactivar" ni "Reactivar"; menú "Administración → Usuarios" visible | Sin cambios | listado, detalle, README |

## Inferencia adicional (fuera de P-007)

| Pregunta | Supuesto actual | Si se rechaza | Archivos afectados |
|---|---|---|---|
| ¿El email es editable después de crear el usuario? `[INFERENCIA]` | Solo lectura en "editar" con ícono de candado | Campo editable con aviso "Cambiar el email puede afectar el acceso del usuario" (y, si P-007.b = SSO, validación de dominio corporativo) | formulario |

## Reglas para resolver

1. Al cerrarse un sub-punto en `PENDIENTES.md`, actualizar esta matriz con la decisión y la fecha.
2. Quitar la marca `[INFERENCIA P-007.x]` de cada pantalla afectada.
3. Si la decisión cambia campos u operaciones, coordinar primero el cambio de contrato (no se modifica desde diseño).
