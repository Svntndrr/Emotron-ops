# Guía para levantamiento de requerimientos

Para el referente de levantamiento. Objetivo: entregar requerimientos que se puedan implementar **sin adivinar**.

## Flujo de documentos

1. `docs/levantamiento/01-inbox-entrevistas/` — notas crudas de entrevistas. Nombre: `AAAA-MM-DD-<area>-<persona>.md`.
2. `docs/levantamiento/02-borradores/` — requerimiento ordenado con la plantilla de abajo.
3. `docs/levantamiento/03-aprobados/` — validado por el responsable de Emotron. **Solo esto se implementa.**

## Reglas de oro

- **Separar hechos de supuestos.** Lo que dijo/mostró Emotron = hecho confirmado. Lo que tú deduces = `[INFERENCIA]`.
- **Pedir ejemplos reales**, no descripciones:
  - Excel de BOM real (aunque sea anonimizado).
  - PDF de una OC emitida actualmente.
  - Listado de códigos de proveedores y productos como están en Laudus.
  - Correos o planillas de aprobación actuales.
- **Preguntar por las excepciones**: "¿Qué pasa cuando…?" (falta stock, proveedor no responde, llega menos de lo pedido).
- **Cuantificar**: volúmenes, montos, frecuencias, cantidad de usuarios por rol.
- Toda duda sin respuesta → `PENDIENTES.md`.

## Plantilla de requerimiento

```markdown
# REQ-<dominio>-<NNN> · <Título corto>

- **Dominio**: usuarios | proyectos | bodega | compras | aprobaciones | integraciones
- **Fuente**: <persona, cargo, fecha de entrevista>
- **Estado**: BORRADOR | EN VALIDACIÓN | APROBADO
- **Validado por**: <nombre Emotron> · <fecha>

## Situación actual (cómo se hace hoy)
<Proceso actual, herramientas (Excel, correo, Laudus), dolores.>

## Hechos confirmados
- <Hecho dicho o mostrado por Emotron, con evidencia.>

## Inferencias
- [INFERENCIA] <Supuesto propio, pendiente de validar.>

## Requerimiento
Como <rol>, quiero <acción>, para <beneficio>.

## Reglas de negocio
- <Regla confirmada, con números concretos: montos, plazos, tolerancias.>

## Casos de excepción
- ¿Qué pasa si…? → <respuesta confirmada o [PENDIENTE]>

## Ejemplos reales adjuntos
- [ ] Excel BOM
- [ ] PDF de OC
- [ ] Códigos de proveedores/productos
- [ ] Otro: <…>

## Criterios de aceptación
- Dado <contexto>, cuando <acción>, entonces <resultado verificable>.

## Preguntas abiertas
- <Pregunta> → registrada en PENDIENTES.md como P-XXX
```
