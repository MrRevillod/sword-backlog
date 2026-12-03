# [RF-10] Manejo de eventos externos

- **Tipo:** requerimiento · **ID:** RF-10
- **Objetivo:** OE-2
- **Categoría:** framework
- **Prioridad:** could
- **Esfuerzo:** L
- **Etapa:** 4
- **Estado:** hecho
- **Depende de:** RF-09
- **Restricciones:** cada fuente se integra mediante su crate; el modelo de handlers no cambia con la fuente; sin acknowledgements explícitos; sin request/reply.

**Relación con los objetivos específicos**

OE-2 — Extiende el manejo de eventos a fuentes externas bajo el mismo modelo.

**Historia de usuario**

Como usuario del framework, quiero consumir eventos de un broker externo, como Kafka,
Iggy, RabbitMQ o NATS, con el mismo modelo que los internos, para integrar mensajería
sin cambiar la forma de procesar.

**Descripción técnica**

Controladores de eventos para fuentes de mensajería y streaming, integradas mediante
sus crates. La fuente se declara con un atributo y la suscripción conserva la misma
forma, así que cambiar de transporte no obliga a reescribir el handler.

NATS core es la integración implementada: suscripciones por subject y grupos de cola.
JetStream, con persistencia, reanudación y replay, queda como extensión planificada
para la Etapa 4 y no forma parte del alcance cerrado de este requerimiento.

**Justificación**

El trabajo diferido fuera del proceso necesita una fuente externa que entregue los
eventos al mismo modelo de controladores, sin atar la aplicación a un broker concreto.

**Criterios de aceptación**

- [ ] un controlador declara la fuente externa con un atributo y no conoce el transporte
- [ ] un controlador procesa eventos de NATS core
- [ ] los grupos de cola reparten la carga entre instancias
- [ ] la API no expone ack ni request/reply
- [ ] la entrega puede duplicarse y la idempotencia queda en la aplicación
