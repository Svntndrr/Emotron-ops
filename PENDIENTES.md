# Pendientes — brechas abiertas

Dudas de negocio o técnicas que **bloquean o condicionan** la implementación. Ninguna se resuelve con supuestos: se valida con Emotron y/o Laudus.

Formato: `ID · Tema · Pregunta · Impacto · Responsable · Estado`.
Estados: `ABIERTO` | `EN VALIDACIÓN` | `RESUELTO` (con enlace a doc en `docs/levantamiento/03-aprobados/` o ADR).

---

## P-001 · Stock físico vs. comprometido/reservado vs. disponible
- **Pregunta**: ¿Cómo define Emotron cada tipo de stock? ¿Se reserva al aprobar BOM, al crear solicitud o al aprobar OC? ¿Laudus maneja reservas o solo físico?
- **Impacto**: modelo de inventario (`bodega`), validación de stock, salidas a proyecto.
- **Responsable**: Bodega + Proyectos. **Estado**: ABIERTO

## P-002 · Multimoneda y tipo de cambio (CLP/USD/EUR)
- **Pregunta**: ¿En qué monedas se emiten OC? ¿Qué tipo de cambio se usa (dólar observado, fecha OC, fecha factura)? ¿Quién lo fija: la app o Laudus? ¿Umbrales de aprobación en CLP?
- **Impacto**: compras, aprobaciones, payload hacia Laudus.
- **Responsable**: Compras + Gerencia + contabilidad. **Estado**: ABIERTO

## P-003 · Seguridad de aprobación en 1 clic
- **Pregunta**: ¿Aprobación por enlace en correo? ¿Token de un solo uso y expiración (¿24 h?)? ¿Requiere sesión activa? ¿Existe delegación (vacaciones/ausencia) y quién la configura? ¿Montos que requieren doble aprobación?
- **Impacto**: módulo `aprobaciones`, auditoría, seguridad.
- **Responsable**: Gerencia + TI. **Estado**: ABIERTO

## P-004 · Diferencias en recepción contra OC
- **Pregunta**: ¿Cómo se tratan faltantes (recepción parcial), sobrantes y cambios de precio vs. OC? ¿Tolerancias? ¿Quién autoriza la diferencia? ¿Se refleja en Laudus?
- **Impacto**: `bodega`, `compras`, sincronización Laudus.
- **Responsable**: Bodega + Compras. **Estado**: ABIERTO

## P-005 · API REST de Laudus
- **Pregunta**: Endpoints reales (proveedores, productos, OC, recepciones), credenciales sandbox, autenticación, límites de tasa, soporte de idempotencia y códigos de error.
- **Impacto**: `integraciones` (`HttpLaudusClient`), diseño del Outbox.
- **Responsable**: TI Emotron + soporte Laudus. **Estado**: ABIERTO

## P-006 · Alojamiento y ruta de PDFs
- **Pregunta**: ¿Nube o servidor local? ¿Dónde se guardan los PDF de OC (carpeta de red, almacenamiento en nube, adjunto en Laudus)? ¿Política de respaldo?
- **Impacto**: infraestructura, backend PDF, NFR de respaldo diario.
- **Responsable**: TI Emotron + Gerencia. **Estado**: ABIERTO

## P-007 · Usuarios: roles múltiples y autenticación
- **Pregunta**: ¿Un usuario puede tener varios roles (ej: Compras + Bodega)? ¿Login con contraseña local o SSO (Microsoft 365 / Google Workspace)? ¿GERENCIA necesita ver usuarios en solo lectura?
- **Impacto**: módulo `usuarios` (contrato asume roles múltiples y cookie de sesión como `[INFERENCIA]`).
- **Responsable**: Gerencia + TI Emotron. **Estado**: ABIERTO
