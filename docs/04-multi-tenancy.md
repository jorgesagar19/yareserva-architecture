# 04 — Estrategia de aislamiento multi-tenant

> **Estado:** en redacción.

yaReserva es multi-tenant. Cada hotel es un tenant con sus propios usuarios, reservas, tarifas, y configuración. El aislamiento se ejecuta en la capa de datos mediante Row Level Security de PostgreSQL, no en el middleware.

## Contenido planeado

- Por qué RLS y no pool-per-tenant ni schema-per-tenant
- Cómo se propaga el tenant context desde HTTP hasta la query
- Dominios compartidos (no-tenant) y su política de acceso
- Fallas conocidas y mitigaciones
