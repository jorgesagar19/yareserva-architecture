# ADR 0004 — Internacionalización sin prefijos en la URL

- **Estado:** Aceptado
- **Fecha:** en redacción
- **Deciders:** Jorge Sánchez

> **Nota:** este ADR está en redacción.

## Resumen de la decisión

El frontend OTA (Next.js 15 App Router) usa **next-intl en modo "without i18n routing"**. El locale se almacena en cookie (`ya_locale`) y no aparece en la URL.

Las URLs son limpias: `yareserva.com/hoteles/cancun`, no `yareserva.com/es/hoteles/cancun`. Esta decisión tiene implicaciones en SEO, cache edge, y UX que se documentan aquí.

## Contenido completo

(En redacción)
