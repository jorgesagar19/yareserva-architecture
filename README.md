# yareserva-architecture

Caso de estudio público sobre el diseño de **yaReserva**, una plataforma SaaS Tier 1 para la industria hotelera con motor OTA integrado.

Este repositorio no contiene código ejecutable. Contiene decisiones.

---

## Por qué existe este repositorio

La mayoría de los sistemas en producción están mal documentados. No porque sus autores sean descuidados, sino porque documentar arquitectura requiere un esfuerzo que no paga dividendos visibles hasta años después, cuando alguien tiene que modificar algo y no sabe por qué se construyó así.

Este repositorio es mi intento de hacer lo contrario: documentar las decisiones arquitectónicas de un sistema real, en producción, mientras se construye. No diagramas bonitos. Decisiones con contexto, consecuencias, y alternativas rechazadas.

Si eres arquitecto, ingeniero de plataforma, o inversionista técnico, acá vas a encontrar cómo se piensa un sistema multi-tenant de este tamaño antes de escribir la primera línea de código.

## Qué es yaReserva

Una plataforma SaaS multi-tenant para la industria hotelera que combina dos productos normalmente separados:

1. **Un motor de distribución OTA** — el sitio público donde los huéspedes buscan y reservan.
2. **Un PMS / back-office para hoteles** — el panel donde los hoteleros operan su propiedad.

Unificarlos en una sola plataforma tiene consecuencias arquitectónicas no triviales. Buena parte de este repositorio trata sobre ellas.

### Números gruesos

- Backend Go con arquitectura hexagonal estricta
- PostgreSQL 16 con ~382 tablas distribuidas en siete niveles de dominio
- Aislamiento multi-tenant vía Row Level Security
- Mensajería sobre Kafka para flujos event-driven
- Búsqueda sobre Elasticsearch
- Cache y colas efímeras sobre Redis
- Seis superficies frontend: dos Next.js, dos React + Vite, dos Flutter
- Tres sistemas de autenticación independientes para tres audiencias distintas

## Cómo leer este repositorio

Hay dos tipos de documentos:

**[`docs/`](./docs)** — Documentos de arquitectura. Describen el sistema como es. Siguen vagamente el modelo C4 (contexto → contenedores → dominios) con capítulos adicionales para temas que no caben en C4.

**[`adr/`](./adr)** — Architecture Decision Records. Registran decisiones puntuales, con el contexto que las motivó, las alternativas consideradas, y las consecuencias conocidas. Cada ADR es inmutable una vez aceptado; si una decisión se revierte, se escribe un ADR nuevo que la sustituye.

Si eres nuevo al repositorio, el orden sugerido es:

1. [`docs/01-context.md`](./docs/01-context.md) — qué es el sistema y qué no es
2. [`docs/02-containers.md`](./docs/02-containers.md) — cómo se descompone físicamente
3. Los ADRs en orden numérico — el razonamiento detrás de cada decisión

## Índice

### Documentos de arquitectura

- `01-context.md` — Contexto del sistema (C4 nivel 1)
- `02-containers.md` — Contenedores y superficies (C4 nivel 2)
- `03-domains.md` — Los siete niveles del modelo de dominio
- `04-multi-tenancy.md` — Estrategia de aislamiento de tenants
- `05-auth-architecture.md` — Tres sistemas de autenticación para tres audiencias
- `06-event-driven.md` — Flujos asíncronos sobre Kafka
- `07-ota-engine.md` — Cómo un motor OTA habla con hoteles

### Architecture Decision Records

- [`0001-go-over-java.md`](./adr/0001-go-over-java.md) — Elección del lenguaje de backend
- [`0002-hexagonal-architecture.md`](./adr/0002-hexagonal-architecture.md) — Adopción de arquitectura hexagonal
- [`0003-sqlc-over-orm.md`](./adr/0003-sqlc-over-orm.md) — SQL explícito sobre ORM
- [`0004-next-intl-without-routing.md`](./adr/0004-next-intl-without-routing.md) — Internacionalización sin prefijos en la URL
- [`0005-kyc-out-of-ota-checkout.md`](./adr/0005-kyc-out-of-ota-checkout.md) — KYC pertenece al back-office, no al checkout
- [`0006-socios-pending-registrations.md`](./adr/0006-socios-pending-registrations.md) — Registro con tenant diferido

## Estado del repositorio

Este es un documento vivo. Los capítulos se publican conforme se redactan. Los ADRs se agregan conforme se toman (o reconstruyen, cuando son retroactivos).

## Quién escribe esto

[Jorge Sánchez](https://github.com/jorgesagar19) — arquitecto y product architect de yaReserva.

Contacto: [jesg190899@gmail.com](mailto:jesg190899@gmail.com) · [LinkedIn](https://www.linkedin.com/in/jesanchezg/)

## Licencia

Contenido bajo licencia MIT. Ver [`LICENSE`](./LICENSE). El código descrito en este repositorio es propiedad de Grupo Mogataurus S.A.P.I. de C.V. y no se distribuye aquí.
