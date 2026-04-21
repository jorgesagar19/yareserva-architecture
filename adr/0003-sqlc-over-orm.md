# ADR 0003 — SQL explícito con sqlc sobre ORM

- **Estado:** Aceptado
- **Fecha:** en redacción
- **Deciders:** Jorge Sánchez

> **Nota:** este ADR está en redacción.

## Resumen de la decisión

yaReserva no usa ORM. Las queries se escriben en SQL puro, se versionan como código, y se generan bindings tipados con **sqlc**.

La decisión responde a una convicción: los ORM ocultan el costo real de las queries. En un sistema con ~382 tablas y queries complejas sobre multi-tenancy con RLS, esa opacidad no es un tradeoff aceptable.

## Contenido completo

(En redacción)
