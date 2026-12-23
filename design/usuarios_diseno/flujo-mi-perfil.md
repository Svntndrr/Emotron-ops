# Flujo — Mi perfil (todos los roles)

- **Actores**: `ADMIN`, `PROYECTOS`, `VENTAS`, `COMPRAS`, `GERENCIA`, `BODEGA`
- **Pantalla**: `pantalla-mi-perfil.md`
- **Operación del contrato**: `obtenerPerfil`

## Diagrama

```mermaid
flowchart TD
    A[Cualquier pantalla] --> B[Menú avatar → Mi perfil]
    B --> C["/mi-perfil"]
    C --> S{¿Sesión válida?}
    S -- No / UNAUTHENTICATED --> LG[Redirigir a login<br/>conservando /mi-perfil como destino]
    S -- Sí --> K[Estado: Cargando]
    K --> R{Respuesta}
    R -- OK --> V[Ver perfil en solo lectura]
    R -- INTERNAL_ERROR --> E[Estado: Error + Reintentar]
    E -->|Reintentar| K
    V -->|Volver| A
```

## Notas

- No hay "Sin permiso": los 6 roles pueden ver su propio perfil (spec §3).
- No hay edición propia: el contrato no tiene operación para eso. Cambios de nombre/cargo/roles los hace un `ADMIN`.
- Texto de ayuda al pie: "Si necesitas cambiar tus datos o roles, contacta a un administrador."
- Pantalla de login: fuera de alcance, depende de P-007.b `[INFERENCIA P-007.b]`.
