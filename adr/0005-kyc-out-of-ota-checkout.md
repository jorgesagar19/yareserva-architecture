# ADR 0005 — KYC pertenece al back-office, no al checkout

- **Estado:** Aceptado
- **Fecha:** 2026-01-15
- **Deciders:** Jorge Sánchez (arquitecto)
- **Contexto técnico:** yaReserva OTA frontend (`yareserva.com`), flujo de reserva con pago

---

## Contexto

yaReserva opera como motor de distribución OTA integrado con un PMS. El flujo del huésped es el estándar de la industria: busca disponibilidad, selecciona habitación, introduce datos, paga, recibe confirmación.

Una parte importante de las reservas son de alto valor: suites, estadías largas, grupos corporativos, eventos. Para transacciones de alto monto, la regulación mexicana (Ley Federal para la Prevención e Identificación de Operaciones con Recursos de Procedencia Ilícita, LFPIORPI) y la práctica de la industria hotelera exigen verificación de identidad del titular —lo que en la industria se conoce como KYC (Know Your Customer).

La pregunta arquitectónica no es *si* se hace KYC. Es *dónde* se hace, *quién* lo hace, y *cuándo* en el flujo.

### La opción obvia (que rechazamos)

La opción obvia —y la que muchas plataformas adoptan— es incrustar KYC directamente en el checkout de la OTA. El huésped, antes de poder pagar, sube identificación, se le hace verificación en vivo, y hasta que pasa el control, se procesa el cobro.

Esta opción es la que implementamos inicialmente. La retiramos.

### Por qué la retiramos

1. **Destrucción de conversión.** El checkout es el punto más frágil de cualquier OTA. Cada fricción adicional cuesta reservas. KYC en el checkout no es una fricción menor: implica cámara, documento físico, espera. Una proporción no trivial de huéspedes abandona antes de terminar.

2. **Confusión de responsabilidades.** El KYC no existe para proteger al huésped ni para protegernos a nosotros como OTA. Existe para proteger al **hotel** como entidad que recibe el pago y provee el servicio. El hotel es el sujeto obligado ante la autoridad. Poner el control en el flujo de la OTA desplaza una responsabilidad legal del hotel hacia nosotros, sin transferir la obligación regulatoria.

3. **Reversibilidad nula en el momento equivocado.** Si el KYC falla en el checkout, el huésped queda bloqueado. No hay margen para resolución humana: el flujo está automatizado y el hotel no ha sido notificado. La decisión de aceptar o rechazar una reserva dudosa queda en un algoritmo que no conoce al cliente, no tiene el contexto operativo del hotel, y no puede pedir documentos adicionales sin volver a romper el flujo.

4. **Fricción a quienes no la necesitan.** La gran mayoría de reservas no son de alto valor. Imponer KYC universal para proteger una minoría de transacciones obliga al 100% a pagar el costo de UX para resolver el caso del 5%.

5. **Contradicción con la arquitectura de responsabilidades.** En yaReserva, el huésped es cliente del hotel, no nuestro. Nosotros somos la plataforma; el hotel es el operador. Meter KYC en nuestro flujo invierte esa relación y nos convierte en un intermediario con obligaciones que no podemos cumplir correctamente sin contexto del hotel.

## Decisión

**El flujo de checkout de la OTA (`yareserva.com`) no contiene verificación KYC de ningún tipo.**

- No hay paso de captura de identificación.
- No hay umbral de monto que dispare verificación.
- No hay bloqueo de pago por validación de identidad.
- El huésped paga con tarjeta como en cualquier otra OTA del mercado.

La verificación de identidad para transacciones que la requieran es responsabilidad del **hotel**, mediante el panel del PMS (yaReserva Socios), como parte de su flujo operativo interno de pre-check-in y check-in.

El backend de yaReserva provee al hotel las herramientas para ejecutar esa verificación (módulos de documentos, validación asistida, registro de evidencias), pero no la inicia ni la exige desde el flujo del huésped.

## Consecuencias

### Positivas

- El checkout recupera la simplicidad y tasa de conversión del estándar de la industria.
- La responsabilidad regulatoria queda donde debe estar: en el hotel, que es el sujeto obligado.
- El hotel tiene flexibilidad para decidir, caso por caso, el nivel de verificación apropiado para cada reserva según su tipo de cliente, su categoría, y su perfil de riesgo.
- La plataforma es vendible a hoteles con políticas de compliance muy distintas sin tener que parametrizar el flujo del huésped.
- El código del frontend OTA se simplifica notablemente. Pantallas, estados, y tests que existían para KYC desaparecieron.

### Negativas

- Un hotel que no verifique identidad cuando debía puede recibir una reserva fraudulenta y llegar al check-in sin haber ejecutado controles. La responsabilidad es del hotel, pero la plataforma tiene el incentivo de minimizar esos casos porque afectan la reputación del marketplace.
- Debemos educar activamente al hotel sobre cuándo la regulación le exige verificar y cómo usar nuestras herramientas para hacerlo. Esa educación es trabajo de onboarding y de producto, no es gratis.
- Los contratos con hoteles deben ser explícitos: la responsabilidad de KYC y de reportes a la autoridad es 100% del operador, no de la plataforma. Esa cláusula existe hoy y debe mantenerse.

### Consecuencias no resueltas

- ¿En qué momento del ciclo de vida de una reserva el hotel debería ejecutar la verificación? Nuestra hipótesis operativa es "antes del pre-check-in", pero no se ha formalizado. Posible ADR futuro.
- ¿Deberíamos ofrecer señales automáticas al hotel sobre reservas de riesgo (monto, país, patrón de compra)? Sí, pero como *señal*, no como *bloqueo*. Esto requiere un ADR propio.

## Alternativas consideradas

### Alternativa A — KYC universal en el checkout

Rechazada por las razones del contexto. Fue la primera implementación y se retiró.

### Alternativa B — KYC condicional por umbral de monto

Ejecutar KYC solo cuando la reserva supere un monto X. Rechazada porque:

- El umbral no es universal: depende del hotel, de la categoría, y de la jurisdicción.
- Parametrizarlo en el checkout obliga a la OTA a conocer políticas internas de cada tenant, lo cual rompe el aislamiento multi-tenant del flujo público.
- Sigue desplazando la responsabilidad legal hacia la plataforma.

### Alternativa C — KYC asíncrono post-reserva

Cobrar primero, luego, en un flujo aparte, pedir documentación al huésped vía email antes del check-in. Rechazada como *implementación de la OTA*, pero aceptada como **responsabilidad del hotel**. Es decir: el hotel puede ejecutar esto si quiere, pero no es la OTA quien lo orquesta.

### Alternativa D — KYC delegado a un tercero (proveedor especializado)

No se rechaza en absoluto. El hotel puede integrar un proveedor externo de KYC desde el panel de Socios, y yaReserva ofrece puntos de integración para hacerlo. Lo que rechazamos es que la OTA sea quien orqueste esa integración en el flujo público.

## Referencias

- Ley Federal para la Prevención e Identificación de Operaciones con Recursos de Procedencia Ilícita (México)
- Documentación interna del módulo Socios PMS (privada)
- ADR 0002 — Hexagonal Architecture (para el marco de separación de responsabilidades entre bounded contexts)
