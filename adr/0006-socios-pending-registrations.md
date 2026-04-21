# ADR 0006 — Registro de Socios con tenant diferido

- **Estado:** Aceptado
- **Fecha:** en redacción
- **Deciders:** Jorge Sánchez

> **Nota:** este ADR está en redacción.

## Resumen de la decisión

Cuando un hotelero inicia registro en yaReserva Socios, **no se crea un tenant inmediatamente**. Se crea un registro en `socios_pending_registrations` (con TTL de 7 días) y el tenant se crea solo al completar las cuatro etapas de onboarding.

La decisión responde a un problema operativo: registros abandonados a medio completar generan tenants huérfanos que contaminan el sistema y obligan a scripts de limpieza periódicos. Diferir la creación del tenant mueve el costo al lugar correcto.

## Contenido completo

(En redacción)
