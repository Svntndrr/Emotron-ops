# Constitución del MVP — emotron-ops

Documento rector. Si una decisión contradice este documento, se cambia primero este documento (con ADR).

## 1. Propósito

Digitalizar el flujo operativo de Emotron que ocurre **antes** de Laudus ERP —cotización, proyecto, BOM, stock, compra, aprobación, recepción y salida— y sincronizar con Laudus solo lo que corresponde contable/tributariamente.

## 2. Principios

1. **Laudus es la fuente contable y tributaria.** La app no emite documentos tributarios ni duplica contabilidad.
2. **Capa operativa, no ERP paralelo.** Solo lo necesario para operar el flujo y alimentar a Laudus.
3. **Cero reglas inventadas.** Lo no aprobado va a `PENDIENTES.md`.
4. **Contrato primero.** Diseño, frontend y backend se coordinan vía `contracts/`.
5. **Seguridad en servidor.** RBAC, umbrales y stock se deciden solo en backend.
6. **Trazabilidad total.** Toda escritura queda auditada (quién, cuándo, qué).
7. **Integración resiliente.** Laudus caído no detiene la operación: Outbox + reintentos.
8. **Simplicidad.** 10–20 usuarios: monolito modular, una base de datos, despliegue simple.

## 3. Requisitos no funcionales (NFR)

| ID | Requisito | Criterio |
|---|---|---|
| NFR-01 | Rendimiento de búsquedas | < 2 s en listados/búsquedas, con paginación server-side e índices en campos de filtro |
| NFR-02 | Transporte seguro | HTTPS obligatorio en todos los entornos expuestos |
| NFR-03 | Respaldo | Respaldo diario automático de base de datos y PDFs; restauración probada |
| NFR-04 | Auditoría | Registro append-only de toda escritura: usuario, timestamp UTC, entidad, acción, antes/después |
| NFR-05 | Autenticación | Contraseñas con hash robusto (argon2/bcrypt), sesiones con expiración |
| NFR-06 | Autorización | RBAC con denegación por defecto, validado en servidor |
| NFR-07 | Disponibilidad de integración | Fallas de Laudus no bloquean el flujo; eventos en Outbox con reintentos |
| NFR-08 | Concurrencia | Movimientos de stock transaccionales con bloqueo de filas |
| NFR-09 | Idioma | UI y documentación en español |

## 4. Flujo ideal end-to-end

1. **Ventas** registra cotización aceptada y la traspasa a proyecto.
2. **Proyectos/Ingeniería** crea el proyecto y carga el **BOM** (posible importación desde Excel).
3. **Bodega** (o el sistema) valida stock del BOM: disponible → se reserva; faltante → genera necesidad de compra. *(Definición de reservas: P-001.)*
4. **Compras** agrupa faltantes, selecciona proveedor y arma la **Orden de Compra** en borrador.
5. **Gerencia** recibe notificación y **aprueba en 1 clic** (o rechaza con motivo). *(Seguridad del enlace: P-003.)*
6. Al aprobar, el backend:
   - genera el **PDF oficial** `Orden de Compra [N°] - [PROVEEDOR].pdf`;
   - registra evento en **Outbox** para sincronizar la OC con **Laudus** vía API REST.
7. **Bodega** registra la **recepción contra OC** (total o parcial). *(Diferencias: P-004.)*
8. **Bodega** registra la **salida a proyecto** de los materiales.
9. Todo el recorrido queda auditado y trazable desde el proyecto.

## 5. Fuera de alcance del MVP

- Facturación, contabilidad, tributación (Laudus).
- App móvil nativa.
- Portal de proveedores.
- Multiempresa.

## 6. Módulos

`usuarios` (piloto) · `proyectos` · `bodega` · `compras` · `aprobaciones` · `integraciones`.
