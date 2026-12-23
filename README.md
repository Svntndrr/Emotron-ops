# emotron-ops

Aplicación web interna de **Emotron** (10 a 20 usuarios) que opera como **capa operativa previa y complementaria al ERP Laudus**. Laudus sigue siendo la fuente contable y tributaria; `emotron-ops` ordena el trabajo operativo que hoy ocurre antes de llegar al ERP.

## Flujo principal

```
Ventas / Cotizaciones
   → Proyectos / Ingeniería y BOM
      → Validación de stock en Bodega
         → Compras + Aprobación Gerencial en 1 clic
            → PDF oficial de OC + sincronización API REST con Laudus
               → Recepción contra OC y Salida a Proyecto
```

## Estado

Fase 0: estructura base, reglas de Cursor y documentación. **Sin lógica de negocio ni stack definido aún.**

## Mapa de carpetas

| Ruta | Propósito |
|---|---|
| `.cursor/rules/` | Reglas de Cursor: global, diseño, frontend, backend |
| `docs/00-constitucion-mvp.md` | Principios, NFRs y flujo end-to-end |
| `docs/adr/` | Decisiones de arquitectura (ADR) |
| `docs/specs/` | Especificaciones funcionales por módulo |
| `docs/levantamiento/` | Entrevistas → borradores → aprobados |
| `contracts/` | Contratos API por módulo (acuerdo diseño/frontend/backend) |
| `design/<dominio>_diseno/` | UX, flujos, wireframes, estados de UI |
| `frontend/<dominio>_frontend/` | UI que consume contratos y mocks tipados |
| `backend/<dominio>_backend/` | API, RBAC, inventario, auditoría, PDF, Laudus |
| `PENDIENTES.md` | Brechas abiertas a validar con Emotron/Laudus |
| `CONTRIBUTING-REQUERIMIENTOS.md` | Plantilla para levantar requerimientos |

Dominios: `usuarios`, `proyectos`, `bodega`, `compras`, `aprobaciones`, `integraciones`.

## Roles

| Rol | Código | Responsabilidad principal |
|---|---|---|
| Admin | `ADMIN` | Gestión de usuarios, roles y configuración |
| Proyectos / Ingeniería | `PROYECTOS` | Proyectos, BOM, solicitudes de materiales |
| Ventas | `VENTAS` | Cotizaciones y traspaso a proyecto |
| Compras | `COMPRAS` | Solicitudes de compra, OC, proveedores |
| Gerencia | `GERENCIA` | Aprobación de OC en 1 clic, visibilidad global |
| Bodega | `BODEGA` | Stock, recepción contra OC, salida a proyecto |

Permisos detallados por módulo en `docs/specs/*.spec.md`. El RBAC real vive solo en backend.

## Cómo trabajar por módulo

Orden recomendado para cada dominio (piloto: `usuarios`):

1. **Levantamiento**: notas en `docs/levantamiento/01-inbox-entrevistas/` → borrador en `02-borradores/` → validado con Emotron en `03-aprobados/`.
2. **Spec**: `docs/specs/<dominio>.spec.md` (reglas, permisos, estados de error).
3. **Contrato**: `contracts/<dominio>.contract.json` (endpoints, DTOs, errores). Cambios siempre explícitos.
4. **Diseño**: `design/<dominio>_diseno/` (flujos, pantallas, estados vacío/cargando/error/sin permiso).
5. **Frontend** (contra mocks del contrato) y **Backend** (contra la spec) en paralelo.
6. Dudas no resueltas → `PENDIENTES.md`. Nunca inventar reglas.

## Reglas clave

- Laudus = fuente contable/tributaria. Integración solo vía `LaudusClient` + Outbox.
- Tablas SQL sin sufijos `_frontend` / `_backend`.
- Nada de lógica crítica (RBAC, umbrales, stock) en el cliente.
