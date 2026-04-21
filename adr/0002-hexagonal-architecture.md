# ADR 0002 — Arquitectura hexagonal estricta

- **Estado:** Aceptado
- **Fecha:** en redacción
- **Deciders:** Jorge Sánchez

> **Nota:** este ADR está en redacción.

## Resumen de la decisión

El backend adopta **arquitectura hexagonal (ports and adapters)** de manera estricta, no "hexagonal-inspirada". El dominio no conoce HTTP, ni SQL, ni Kafka. Los adaptadores son reemplazables.

La decisión es costosa en disciplina pero barata en mantenimiento a largo plazo. Se documenta aquí por qué ese tradeoff vale la pena para un sistema de este tamaño y expectativa de vida.

## Contenido completo

(En redacción)
