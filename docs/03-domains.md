# 03 — Los siete niveles del modelo de dominio

> **Estado:** en redacción.

El esquema PostgreSQL de yaReserva está organizado en siete niveles de dominio (Nivel 0–7), con ~382 tablas distribuidas. Este documento describe los límites entre niveles, las reglas de dependencia, y por qué el modelo se organizó así.

## Contenido planeado

- Los siete niveles y su responsabilidad
- Reglas de dependencia entre niveles
- Dominios transversales (identidad, auditoría, facturación)
- Por qué no microservicios: cómo modularidad estricta puede reemplazar separación física
