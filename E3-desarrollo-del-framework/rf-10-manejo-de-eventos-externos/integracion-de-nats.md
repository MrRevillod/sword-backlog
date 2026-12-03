# Integración de NATS core

- **Tipo:** tarea
- **Objetivo:** OE-2
- **Categoría:** framework
- **Prioridad:** heredada de RF-10 (could)
- **Esfuerzo:** L
- **Etapa:** 4
- **Estado:** hecho
- **Pertenece a:** RF-10 Manejo de eventos externos
- **Restricciones:** sin acknowledgements explícitos; sin request/reply.

**Historia de usuario**

Como usuario del framework, quiero consumir eventos de NATS con el mismo modelo que los
internos, para integrar mensajería sin reescribir el procesamiento.

**Descripción técnica**

Cliente de `async-nats` con suscripciones por subject y grupos de cola opcionales. La
conexión se configura en la sección `[events.nats]` y el consumidor comparte el registro
de handlers con los eventos internos.

**Justificación**

Core NATS cubre la entrega en vivo entre procesos sin agregar persistencia.

**Criterios de aceptación**

- [ ] la conexión y las suscripciones se configuran por separado
- [ ] el procesamiento es el mismo que en los eventos internos
- [ ] los grupos de cola reparten la carga
