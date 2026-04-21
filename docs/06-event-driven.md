# 06 — Flujos asíncronos sobre Kafka

> **Estado:** en redacción.

Event-driven no es arquitectura: es herramienta. Este documento describe dónde yaReserva usa mensajería asíncrona, dónde deliberadamente usa llamadas síncronas, y cómo se evita que "event-driven" se convierta en deuda.

## Contenido planeado

- Principios: cuándo un evento es apropiado y cuándo no
- Topología de topics
- Choreography vs orchestration: la regla de decisión
- Idempotencia, dedupe, y manejo de eventos fuera de orden
- Los tres flujos críticos: confirmación de reserva, sincronización con canales, notificaciones
