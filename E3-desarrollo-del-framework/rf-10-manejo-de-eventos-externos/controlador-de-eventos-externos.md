# Controlador de eventos externos

- **Tipo:** tarea
- **Objetivo:** OE-2
- **Categoría:** framework
- **Prioridad:** heredada de RF-10 (could)
- **Esfuerzo:** M
- **Etapa:** 4
- **Estado:** hecho
- **Pertenece a:** RF-10 Manejo de eventos externos
- **Restricciones:** sin acks explícitos; sin request/reply.

**Historia de usuario**

Como usuario del framework, quiero procesar mensajes externos con los mismos handlers y
reintentos que los internos, para no duplicar la lógica de consumo.

**Descripción técnica**

Controlador `Controller::EventHandler` con `source = EventSource::Nats`. Los handlers se
resuelven por subject y los grupos de cola reparten la carga entre instancias. El
resultado del handler se registra y no se confirma a la fuente.

**Justificación**

El consumidor de NATS necesita la misma declaración y el mismo tratamiento de errores
que el resto de los controladores.

**Criterios de aceptación**

- [ ] un controlador procesa mensajes de NATS core
- [ ] los grupos de cola reparten la carga entre instancias
- [ ] el resultado del handler se registra en el log
- [ ] el framework no expone ack ni request/reply
