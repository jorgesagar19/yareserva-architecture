# Architecture Decision Records

Un ADR (Architecture Decision Record) es un documento que registra una decisión arquitectónica significativa, su contexto, y sus consecuencias.

Los ADRs de este repositorio siguen las siguientes reglas:

1. **Son inmutables una vez aceptados.** Si una decisión cambia, se escribe un ADR nuevo que reemplaza al anterior. El ADR viejo queda como registro histórico.

2. **Capturan el "por qué", no el "cómo".** El código ya dice cómo está hecho el sistema. El ADR dice por qué se tomó esa decisión en ese momento, con esa información.

3. **Documentan las alternativas rechazadas.** Un ADR sin alternativas consideradas es una declaración, no una decisión.

4. **Tienen estados.** Propuesto, Aceptado, Obsoleto, Reemplazado. Un ADR reemplazado enlaza al ADR que lo sustituye.

5. **Numeración secuencial.** No se reutilizan números. Si un ADR se retira antes de aceptarse, su número queda vacante.

## Índice

- [0001 — Go como lenguaje de backend](./0001-go-over-java.md)
- [0002 — Arquitectura hexagonal estricta](./0002-hexagonal-architecture.md)
- [0003 — SQL explícito con sqlc sobre ORM](./0003-sqlc-over-orm.md)
- [0004 — Internacionalización sin prefijos en la URL](./0004-next-intl-without-routing.md)
- [0005 — KYC pertenece al back-office, no al checkout](./0005-kyc-out-of-ota-checkout.md)
- [0006 — Registro de Socios con tenant diferido](./0006-socios-pending-registrations.md)

## Plantilla

Los ADRs siguen aproximadamente este esqueleto:

```markdown
# ADR XXXX — Título declarativo

- Estado: Propuesto | Aceptado | Obsoleto | Reemplazado por ADR YYYY
- Fecha: YYYY-MM-DD
- Deciders: nombres

## Contexto
Qué situación motiva esta decisión. Qué hechos, restricciones, o requisitos
son relevantes. El contexto debe ser suficiente para que un lector futuro
entienda la decisión sin información adicional.

## Decisión
Qué se decide. Una sola frase principal, seguida de los detalles necesarios.

## Consecuencias
Qué implica esta decisión. Positivas, negativas, y consecuencias no resueltas
que pueden requerir ADRs futuros.

## Alternativas consideradas
Qué otras opciones se evaluaron y por qué se rechazaron.

## Referencias
Enlaces a documentación, ADRs relacionados, discusiones previas.
```

## Lectura recomendada

- Michael Nygard, [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (2011)
- ADR GitHub organization: [adr.github.io](https://adr.github.io)
