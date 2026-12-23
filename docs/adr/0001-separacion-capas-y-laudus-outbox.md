# ADR 0001 — Separación de capas por carpeta e integración Laudus vía Outbox

- **Estado**: Aceptado
- **Fecha**: 2026-12-23
- **Decisores**: Tech lead emotron-ops

## Contexto

- Equipo pequeño, trabajo asistido por IA (Cursor) y requerimientos aún en levantamiento.
- Riesgo alto de mezclar responsabilidades: lógica crítica en el cliente, SQL en documentos de diseño, reglas de negocio inventadas.
- Laudus ERP es la fuente contable/tributaria; su API REST aún no está confirmada (endpoints, sandbox, idempotencia — `PENDIENTES.md` P-005).
- Una caída o lentitud de Laudus no debe detener la operación interna (aprobar, recibir, despachar).

## Decisión 1 — Carpetas por capa con sufijo de dominio

Estructura `design/<dominio>_diseno/`, `frontend/<dominio>_frontend/`, `backend/<dominio>_backend/`, coordinadas por `contracts/<dominio>.contract.json`.

**Motivos**
- Las reglas de Cursor (`.cursor/rules/*.mdc`) se aplican por `glob`: cada capa recibe instrucciones y prohibiciones distintas de forma automática.
- El sufijo hace explícita la capa en cualquier ruta, búsqueda o diff; evita ambigüedad entre `compras` de diseño y de backend.
- Permite trabajar diseño, frontend (contra mocks) y backend en paralelo con el contrato como único punto de acuerdo.
- Facilita revisar cambios: un PR que toca `contracts/` es visible y requiere explicitación previa.

**Restricción**: los sufijos son solo de carpeta. Tablas SQL, columnas y endpoints **nunca** llevan `_frontend`/`_backend`/`_diseno`.

## Decisión 2 — `LaudusClient` + `MockLaudusClient` + patrón Outbox

- Toda interacción con Laudus pasa por una interfaz `LaudusClient`.
- Implementación inicial `MockLaudusClient` (respuestas deterministas, simulación de errores); luego `HttpLaudusClient` cuando P-005 se resuelva.
- **Outbox transaccional**:
  1. La operación de negocio (ej: aprobar OC) y la inserción del evento en `laudus_outbox` ocurren en la **misma transacción**.
  2. Un worker lee eventos `PENDIENTE`, llama a `LaudusClient` y marca `ENVIADO` o `ERROR`.
  3. Reintentos con backoff exponencial; tras N fallos → `ERROR` visible para Admin/Compras con reintento manual.
  4. Cada evento lleva `idempotency_key` para evitar duplicados en Laudus.

**Motivos**
- Desacopla el desarrollo de la disponibilidad/definición de la API real: se avanza con el mock.
- Garantiza consistencia: no existe OC aprobada sin su evento de sincronización, ni evento sin OC.
- Resiliencia: Laudus caído no bloquea al usuario; la cola se drena al recuperar.
- Testeable: el mock permite pruebas automatizadas sin red ni credenciales.

## Alternativas descartadas

- **Monorepo por feature sin separación de capa**: no permite reglas de Cursor por capa.
- **Llamada síncrona a Laudus dentro de la transacción**: acopla latencia/fallas externas y deja estados inconsistentes ante timeouts.
- **Broker de mensajería (RabbitMQ/Kafka)**: sobredimensionado para 10–20 usuarios; la tabla Outbox basta.

## Consecuencias

- (+) Límites claros por capa, menor riesgo de lógica crítica en cliente.
- (+) Integración Laudus desarrollable y testeable desde el día 1.
- (−) Sincronización eventual: la OC puede tardar segundos/minutos en aparecer en Laudus; la UI debe mostrar estado de sincronización.
- (−) Requiere monitoreo de la cola Outbox y procedimiento de reintento manual.
